# Amigos y mensajes

[English](Friends-and-Messages) · **Español**

«Amigos» permite que dos instalaciones de Tapete se hagan amigas, se escriban con cifrado de extremo a extremo y se manden invitaciones a una partida en red. Es la única función que identifica al jugador ante el servidor de Tapete (los combos de un mazo se preguntan sin decir quién: [Bracket y combos de Commander](Bracket-y-combos-de-Commander)). La partida nunca pasa por ese servidor: sigue siendo de equipo a equipo con iroh y el código directo (ver [Juego en línea](Juego-en-línea)). El servidor guarda claves públicas, quién es amigo de quién y bytes de mensajes que no puede leer.

Dónde está:

| Parte | Ficheros |
|---|---|
| Lógica en Rust | `src-tauri/src/friends/` (`mod.rs`, `signature.rs`, `encryption.rs`, `client.rs`, `sync_now.rs`, `live.rs`, `presence.rs`, `notifications.rs`, `background.rs`, `server_tests.rs`, `vectors/*.json`) |
| Android, con la app cerrada | `FriendNotificationsWorker.kt` (el `Worker` de WorkManager) y `NativeBridge.kt` en `src-tauri/plugins/android-extra/android/src/main/java/com/estigio/tapete/extra/`, `android::friend_notifications`, `android::request_notification_permission` |
| Almacén local | `src-tauri/src/store/friends.rs`, migraciones `src-tauri/src/store/migrations/0010_amigos.sql` y `0011_amigos_alias.sql` (pasadas a inglés por `0013_english_names.sql`) |
| Comandos | `src-tauri/src/commands/friends.rs` (`friends_*`), y `deep_link_invitation`, `deep_link_friend` en `src-tauri/src/deep_link.rs` |
| Pantalla | `src/features/friends/` (`friends-dialog.tsx`, `consent.tsx`, `friend-list.tsx`, `conversation.tsx`, `names.tsx`, `my-status.tsx`, `presence.tsx`, `activity.ts`, `security.tsx`, `friends-button.tsx`, `links.ts`, `last-seen.ts`), `src/stores/friends-store.ts` |
| Servidor | Un proyecto aparte, Next.js + SurrealDB. Su contrato es su `docs/api.md` (API v1, rutas bajo `/api/v1/`). |

## Primero, el consentimiento

No se manda nada al servidor hasta que la persona abre «Amigos» y acepta. `consent.tsx` dice qué se manda (apodo, la clave pública del equipo, plataforma y versión de la app, con quién se es amigo y cuándo se le vio, el estado y el tipo de partida, los mensajes cifrados) y qué no (el texto de los mensajes ni las invitaciones, decks, cartas, lo que pasa en las partidas, nombre real, correo, contactos), con un enlace a la política de privacidad del servidor (`friends_privacy` abre `<servidor>/privacy` en el navegador del sistema, porque la vista web nunca sale a internet).

Aceptar llama a `friends_enable`, que escribe el ajuste `friends.active = "1"` (`app_settings`), arranca el bucle de sincronización y hace una primera vuelta. Cualquier otro comando que toque el servidor pasa por `require_enabled` y falla con `InvalidInput`, `reason: friends_off` mientras esté apagado. **Por qué:** el resto de la app (decks, PDF, la mesa, incluso jugar en red) funciona sin cuenta ni servidor central; tener amigos es algo que se elige, no un requisito.

## Identidad: una clave para todo

No hay cuenta ni contraseña. La identidad es la clave secreta ed25519 del nodo de iroh (`AppState.net.key()`, guardada en `app_data_dir/identity/key`, sellada con el Android Keystore en Android; la 4.1 la tenía en `identidad/clave`, y la carpeta se mueve al arrancar, ver [Juego en línea](Juego-en-línea)). La misma clave:

- **firma cada petición** al servidor, y
- **da la clave de cifrado** de los mensajes.

**Por qué una sola clave:** exportar e importar la identidad (`net_identity_export`/`net_identity_import`) lo lleva todo, y en Android el sellado del Keystore que ya existe protege también la clave de cifrado; no hay un segundo secreto que guardar, copiar ni sellar.

### Peticiones firmadas

Todas las rutas salvo `GET /healthz` llevan cuatro cabeceras (`signature.rs`):

| Cabecera | Valor |
|---|---|
| `X-Tapete-Key` | Clave pública ed25519, 32 bytes, hex en minúsculas |
| `X-Tapete-Timestamp` | Segundos Unix, en decimal |
| `X-Tapete-Nonce` | 16 bytes aleatorios, hex en minúsculas, uno nuevo por petición |
| `X-Tapete-Signature` | Firma ed25519 (64 bytes), hex en minúsculas |

La cadena que se firma va en UTF-8, con líneas unidas por `\n` y sin salto final (`signature.rs`):

```text
TAPETE-v1
<MÉTODO en mayúsculas>
<ruta?query tal cual viaja, p. ej. /api/v1/sync?since=…>
<timestamp>
<nonce>
<sha256 en hex del cuerpo crudo (de la cadena vacía si no hay cuerpo)>
```

El servidor acepta una hora a ±300 s (si no, `clock_skew`, que la pantalla explica como «ajusta la hora») y recuerda cada nonce 24 h (`replayed_nonce`). Si el sistema no da aleatoriedad, `sign` manda igualmente la petición con el nonce a cero: es mejor que el servidor la rechace que repetir un nonce en silencio.

### La clave de cifrado

`encryption::secret` deriva un secreto X25519 de la semilla ed25519 con HKDF-SHA256 (sal vacía, `info = "tapete/cifrado/v1"`, 32 bytes). Su parte pública se publica en `POST /hello` junto con una firma ed25519 de

```text
TAPETE-v1-cifrado
<clave pública x25519, hex en minúsculas>
```

El servidor comprueba esa firma antes de guardarla, y la app la comprueba **otra vez** (`encryption::friend_key`) antes de cifrar para un amigo o descifrar lo suyo: un servidor que cambiara la clave necesitaría la clave de identidad del amigo para firmar el cambio. Un amigo cuya clave no se verifica sale con `keyValid = false` y no se le puede escribir (`bad_encryption_key`).

## Los mensajes en el cable

Cada mensaje es un `crypto_box` (X25519 + XSalsa20-Poly1305, la caja de libsodium) entre mi secreto derivado y la clave X25519 del amigo, con un nonce aleatorio nuevo de 24 bytes (`encryption::close`). Los bytes son:

```text
[versión = 1][nonce: 24 bytes][caja]
```

y viajan en base64 estándar en `ciphertext`. Dentro de la caja va un JSON pequeño, `Letter`: `{ "type": "text", "text": … }` o `{ "type": "invitation", "code": … }`, y `sentAt` (milisegundos, reloj de quien lo manda). Tapete 4.1 los escribía con nombres en español (`tipo`, `texto`, `invitacion`, `codigo`, `enviado`): se siguen leyendo. Al revés no funciona: una app 4.1 no puede abrir un mensaje de la 4.1.2 (lo apunta en el log, lo salta y aun así lo confirma). El texto tiene un límite de 2000 caracteres (`MAX_TEXT_LENGTH`, el mismo `MAX_MESSAGE` en pantalla) y el mensaje cifrado de 4096 bytes (`MAX_CIPHERTEXT`, el `maxMessageBytes` del servidor). `encryption::open` devuelve `None` con otra versión, una caja alterada o un mensaje de otra clave; el bucle lo apunta en el log y lo salta.

### Lo que no protege

Dicho tal cual, como lo dice el comentario del código:

- **No hay secreto hacia delante.** La clave de la caja es fija para cada pareja. Quien robe la identidad de un equipo puede descifrar los mensajes viejos que haya guardado.
- **El servidor ve los metadatos:** quién es amigo de quién, quién escribe a quién y cuándo, el tamaño de los mensajes, la última conexión (la real, también siendo invisible), el estado, su mensaje y el tipo de partida. Nunca lo que se dice.
- **El país, no la IP.** En cada `hello` y `sync` el servidor busca la IP de la conexión en una base GeoIP local y guarda solo el código del país del jugador, para un globo de jugadores por país en su panel de administración (solo recuentos). La IP no se guarda nunca, la app no envía nada nuevo para ello y los amigos no ven el país. Los detalles, en el `docs/decisions.md` del servidor; la atribución y la explicación están en su página de privacidad, que enlaza la pantalla de consentimiento.

Los mensajes se borran del servidor en cuanto el destinatario los confirma, y allí caducan a los 30 días. Un destinatario puede tener como mucho 500 mensajes sin recoger (`recipient_inbox_full`).

## Número de seguridad y cambios de clave

`encryption::safety_number_of` da a los dos lados las mismas 12 cifras (`1234 5678 9012`): SHA-256 de `tapete/seguridad/v1\n<identidad A>\n<clave de cifrado A>\n<identidad B>\n<clave de cifrado B>` con las dos parejas ordenadas por identidad, y los 8 primeros bytes como entero big-endian módulo 10¹². Si coinciden al compararlas en persona o por otro canal de confianza, nadie se ha metido en medio; la persona marca al amigo como verificado (`friends_verify`, `security.tsx`).

La app recuerda la clave de cifrado de cada amigo tal como la vio la última vez (`friend_keys.encryption_key`, `store::friends::record_key`). Si una sincronización posterior trae otra, la fila queda con `changed = 1` y pierde `verified`, y el amigo enseña `keyChanged` hasta que la persona lo mira. **Por qué:** una clave que cambia es o bien una identidad importada de verdad en el equipo del amigo o bien un ataque; solo la persona puede saberlo, así que la app lo marca en vez de decidir.

## El bucle de sincronización

`sync_now::start` lanza una sola tarea en segundo plano (la guarda `Friends.running`); `sync_now::sync_now` es una vuelta, de una en una por `Friends.turn` (el servidor admite solo 3 peticiones a la vez por clave).

En cada vuelta:

1. `POST /hello` solo si cambió el apodo, la versión de la app, la clave de cifrado o la dirección del servidor desde la última (una huella guardada en `friends.hello`) o si aún no hay código de amigo. La respuesta da el código de amigo (`TAP-XXXX-XXXX`, en `friends.code`). El apodo es el nombre del equipo de jugar en red (`transfer::device_name`, hasta 32 caracteres, `Tapete` si está vacío).
2. Decirle al servidor mi estado si ha cambiado (`presence::announce_first`, [más abajo](#estado-lo-que-ven-mis-amigos)).
3. Reintentar los míos que siguen `pending` (escritos sin red), con el mismo `clientId` para que el servidor no los duplique.
4. `GET /sync?since=<cursor>`: amigos (con sus claves, `online` = visto hace menos de 150 s, su estado, `lastSeen`), solicitudes recibidas y enviadas, bloqueados, avisos del servidor, mensajes nuevos y acuses de entrega. Cada mensaje se verifica, se descifra y se guarda, y luego se confirman todos con `POST /messages/ack` (el servidor los borra). Si el servidor dice `moreMessages`, la vuelta vuelve a pedir, hasta 10 páginas.
5. Mandar el estado entero a la pantalla (`friends://state`) y, si alguien escribió, `friends://messages` con sus claves y un aviso del sistema.

Ritmo:

| Situación | Siguiente vuelta |
|---|---|
| Algo cambió en el servidor (`cambio` por `/events`, ver abajo) | Al momento |
| Normal | 60 s (`NORMAL`) |
| Con una conversación abierta (`friends_pace(true)`) y `/events` sin conectar | 10 s (`WITH_CHAT`), y una vuelta en el momento de abrirla |
| App en segundo plano (`lifecycle.rs` llama a `set_background(true)`) | Ninguna llamada; el bucle solo espera. Al volver, una vuelta |
| Fallo del servidor o de la red | 60 s, 120 s, 240 s, 480 s y luego 600 s (`MAX_BACKOFF`) en cada fallo siguiente; el error se ve en el estado y se limpia con la siguiente vuelta buena |

Acciones como mandar, aceptar una solicitud o abrir el diálogo llaman a `Friends::now_please()` para despertar el bucle en vez de esperar.

```mermaid
sequenceDiagram
    participant A as App A (Rust)
    participant S as Servidor de Tapete
    participant B as App B (Rust)
    Note over A: friends_send(key, text)
    A->>A: comprueba la firma de la clave de B, crypto_box, guarda «pending»
    A->>S: POST /messages {to, ciphertext, clientId} (firmada)
    S-->>A: 201 {id}
    A->>A: marca «sent»
    S-->>B: event: cambio (por /events)
    loop al momento, y cada 60 s como red de seguridad
        B->>S: GET /sync?since=cursor (firmada)
        S-->>B: amigos, solicitudes, mensajes, acuses, cursor
        B->>B: comprueba la clave de A, abre la caja, guarda, emite friends://messages
        B->>S: POST /messages/ack {ids}
        Note over S: mensajes borrados, acuse apuntado para A
    end
    A->>S: GET /sync (siguiente vuelta)
    S-->>A: deliveries [clientId]
    A->>A: marca «delivered»
```

Estados de un mensaje (`friend_messages.status`): los míos pasan de `pending` a `sent` y a `delivered`, o a `failed` si el servidor dice que no (no sois amigos, bandeja llena…; un fallo de red los deja `pending`). `friends_retry` vuelve a mandar uno fallido con el mismo `clientId`. Los recibidos son `received`; el índice único de `server_id` evita duplicados si se perdió un `ack`.

## En directo: `/events` (SSE)

Mientras la app está delante, mantiene una conexión abierta con el servidor: `GET /events`, un stream de Server-Sent Events (`friends/live.rs`). Va firmada como las demás peticiones (la firma solo sirve para abrirla) y no lleva datos propios:

| Evento | Qué hace la app |
|---|---|
| `hola` (al conectar) | Despierta el bucle de sincronización para ponerse al día (`Friends::now_please()`) |
| `cambio` | Despierta el bucle: algo mío ha cambiado |
| `escribiendo` `{from}` | Emite `friends://typing` con la clave de ese amigo |
| Comentario `: latido` cada 20 s | Nada; mantiene vivos los proxies (Cloudflare corta tras 100 s sin bytes) y el tope de lectura de 60 s de la app |

El servidor manda `cambio` con un mensaje nuevo, un acuse de entrega, una solicitud de amistad (nueva, aceptada, rechazada o retirada), un amigo que me quita, me bloquea o borra su cuenta, el `hello` de un amigo (apodo o clave de cifrado nuevos), un amigo que cambia de estado y un amigo que se conecta (no si es invisible; para que salga «en línea» al momento: `online` también vale mientras tiene `/events` abierto). **Por qué el evento no lleva datos:** todo sigue pasando por `sync`, con sus firmas, permisos y cifrado; el stream solo dice *cuándo* mirar. Así el camino de los avisos en el servidor es trivial y la lógica de la app sigue en un solo sitio.

Detalles:

- Un lector (`SseReader`, en `client.rs`) corta el stream en eventos, aunque los trozos lleguen partidos por cualquier sitio y con `\r\n`.
- `live_connected` vale mientras está conectado: entonces un chat abierto ya no acelera el bucle a 10 s. La vuelta de 60 s se queda como red de seguridad (y pone al día el «visto»).
- Reconexión: 2 s, doblando hasta 2 min; una conexión que duró más de un minuto reinicia la espera. Un 404 que **no** es un error JSON del API (un servidor viejo sin la ruta) para la escucha y queda solo el `sync` periódico. Un 404 con `{code}` (por ejemplo `not_registered`, cuando el stream se adelanta al primer `hello`) solo se reintenta.
- `Friends.cut_off` (`notify_waiters`, para que un aviso viejo no corte la siguiente conexión) la cierra cuando la app pasa a segundo plano en un móvil, cuando se apagan los amigos y cuando cambia la identidad; además, la conexión comprueba con cada trozo que debe seguir abierta (app delante, amigos activos, misma clave).
- En el servidor, quién escucha vive en la memoria del proceso (`lib/domain/events.ts`); el servidor corre como un solo proceso de PM2. Quien no está conectado no recibe nada y se entera en su siguiente `sync`.

## Escribiendo

Mientras escribo en una conversación, `friends_typing(key)` manda `POST /typing {to}` como mucho cada 3 s (solo con texto en el campo; mandar un mensaje reinicia la cuenta). El servidor lo reenvía como `escribiendo` solo si somos amigos sin bloqueo, y no guarda nada; su respuesta es la misma en los dos casos. La pantalla enseña «Escribiendo…» durante 6 s desde el último aviso (`TYPING_MS`, `useTyping` en `friends-store.ts`) y lo quita en cuanto llega un mensaje de ese amigo. Sale bajo el nombre en la conversación y en la fila del amigo en la lista.

## Estado: lo que ven mis amigos

«Tu estado» (`my-status.tsx`, la segunda sección de la lista) fija tres cosas, guardadas como JSON en el ajuste `friends.status` (`MyStatus`) hasta que se cambien:

| | Qué ven los amigos |
|---|---|
| Estado | «Conectado», «Ausente», «No molestar» o «Invisible» |
| Mensaje de estado | Una línea de hasta 80 caracteres bajo mi nombre, cuando no estoy en una partida |
| «Mostrar cuando estoy en una partida» (encendido de fábrica) | El tipo de partida en lugar del mensaje: «Solitario», «Multijugador local» o «Multijugador en línea», y cómo se reparten los jugadores («1v1», «2v2», «3v3», «Equipos», «Todos contra todos») |

Todo está en `friends/presence.rs`:

- **Ausente por sí solo.** Con «Conectado» elegido, 10 minutos sin usar la app me ponen ausente (`IDLE_MS`, lo habitual en este tipo de apps); al volver a usarla, vuelvo. La pantalla avisa del uso como mucho cada 30 s (`watchActivity` en `activity.ts` → `friends_activity`) y el tiempo lo cuenta Rust. **Por qué:** una vista web oculta o minimizada frena sus propios temporizadores. WebKit repite movimientos del puntero con el ratón quieto cuando cambia lo que tiene debajo (las jugadas de otro en la mesa): esos no cuentan.
- **La partida.** `Playing::of` la lee de la `Session` abierta. Ver la repetición de una partida del historial no es jugar, y mirar como espectador tampoco. Solo se dicen los repartos habituales, nunca cuántos juegan, con quién ni qué partida.
- **Decírselo al servidor.** `announce` lo manda todo entero (`POST /presence`) solo cuando es distinto de lo último que se dijo. `presence::start` mira cada 5 s, sin red, si ha cambiado, así que la mesa no sabe nada de los amigos.
- 🛑 **Antes de aparecer conectado.** `sync` y `/events` son lo que hace que alguien aparezca conectado, así que `announce_first` va antes de los dos. Siendo invisible, si falla, no sale ninguno: abrir la app en invisible no puede verse ni un instante. Con cualquier otro estado, un fallo no frena los mensajes.
- **Servidor sin estados** (404 sin `code`): todos aparecen conectados, como antes, y «Invisible» se rechaza en vez de fingirlo.

**Invisible no se distingue de desconectado.** Quien oculta es el servidor: los amigos reciben `offline`, sin mensaje, sin partida, sin aviso al conectarme, sin «Escribiendo…», y con una última vez que se queda en el último momento en que fui visible. Lo que sí me delata es lo que hago: escribir, o recibir un mensaje (quien lo mandó ve «Entregado»). Lo dice la ayuda bajo el selector.

**No molestar** calla los avisos del sistema, también con la app cerrada en Android: el worker lee `me.presence` en el mismo `sync` y da los mensajes por avisados, para que no salgan todos al quitarlo. Los mensajes llegan y cuentan como no leídos, como siempre.

El estado de un amigo llega en `FriendView.presence`, `statusText` y `game` (`FriendStatus` y `PresenceDot` en `presence.tsx`; cada estado tiene su forma, no solo su color). La partida solo se enseña mientras la app de ese amigo está conectada a `/events`: una app que se cierra no se despide. Mi propia señal está en el botón «Amigos» de la barra superior. **El mensaje de estado no va cifrado**, como el apodo.

## Mi nombre, y el nombre y la nota de un amigo

- **Mi nombre** («Tu nombre», arriba de la lista, `YourName` en `names.tsx`) es el mismo nombre del equipo que se usa al pasar decks (`transfer_name`/`transfer_name_set`, ajuste `net.nickname`; vacío = el del dispositivo). Al guardarlo se despierta el bucle; la huella del `hello` cambió, así que la siguiente vuelta se vuelve a presentar y el servidor se lo cuenta a mis amigos al momento.
- **Nombre y nota de un amigo** («Nombre y nota» en el ⋯ del amigo, `NameAndNote`): un nombre que solo veo yo (hasta 32 caracteres, `alias`) y una nota privada (hasta 500, `note`), como las notas de amigos de algunos juegos en línea. Solo en este equipo (`friend_aliases`, migración 0011), con `friends_personal(key, alias, note)`; vacío quita cada uno. El amigo nunca los ve y el servidor no los sabe. El nombre que le puse sale primero en todas partes (`friendName`: lista, conversación, diálogo de denuncia, avisos del sistema), con el suyo debajo; la nota sale como una barra discontinua arriba de la conversación (al tocarla se edita) y como un icono en la lista. Quitar o bloquear al amigo, o salir de amigos borrando lo local, los olvida también.

## Avisos

`notifications::new_messages` saca un aviso del sistema solo si la ventana principal **no tiene el foco** (en Android basta con bajar la cortina de notificaciones) y no estoy en «No molestar», y su texto es solo «Mensaje de <apodo>» o «<apodo> te invita a una partida», **nunca el texto del mensaje**. Rust no escribe prosa: la pantalla le pasa las plantillas traducidas con `friends_texts` al arrancar y al cambiar de idioma (`FriendNoticeTexts` en `friends-dialog.tsx`), y Rust solo cambia `{nickname}` (y `{apodo}` en un fichero de textos escrito por la 4.1). Sin esos textos no se enseña nada.

En Android el bucle de `sync` se para con la app en segundo plano, así que ese camino solo salta en el escritorio (ventana abierta pero sin el foco).

### Con la app cerrada (Android)

```mermaid
sequenceDiagram
    participant W as WorkManager
    participant K as FriendNotificationsWorker.kt
    participant R as friends::background (Rust, JNI)
    participant S as Servidor de Tapete
    W->>K: cada ~15 min, con red
    K->>K: ¿app delante? ¿sin permiso? → nada
    K->>K: lee identity/key o abre key.sealed (Vault)
    K->>R: NativeBridge.checkNotifications(dataDir, key)
    R->>S: GET /sync (sin cursor, sin ack)
    S-->>R: mensajes pendientes + amigos
    R->>R: descifra solo para distinguir texto e invitación; quita los ids de notified.json
    R-->>K: [{ friend, title, body }]
    K->>K: un aviso por amigo
```

- **Solo mira.** `background::check` llama a `GET /sync` sin `since` y nunca manda `ack` ni toca la base de datos. Los mensajes se quedan en el servidor hasta que la app se abre y su bucle los recoge como siempre, así que un aviso de aquí nunca pierde ni duplica un mensaje en la conversación. Descifra solo para saber si lo último nuevo de cada amigo es un mensaje o una invitación; el texto del aviso es el mismo «Mensaje de <apodo>» / «<apodo> te invita a una partida», nunca el mensaje.
- **Textos.** En Android, `friends_texts` también escribe las plantillas en `app_data_dir/friends/notification-texts.json` (`background::save_texts`): el `Worker` no tiene pantalla. Sin ese fichero no se enseña nada.
- **Sin repetir.** `app_data_dir/friends/notified.json` guarda los ids ya avisados que siguen en el servidor (`background::notifications_for` se queda solo con esos, así la lista nunca crece más que lo pendiente). Un mensaje que nadie recoge no avisa otra vez cada 15 minutos.
- **La clave.** El `Worker` lee la identidad como la elige `net::identity::load_or_create`: la de `identity/key` si está en claro y, si no, `identity/key.sealed` abierta con la misma clave del Keystore (objeto `Vault` de `AndroidExtraPlugin.kt`, alias `proxy-builder-identidad`, compartido con `vaultSeal`/`vaultOpen`). Mientras la app actualizada no haya movido la carpeta, lee `identidad/clave` y `clave.sellada` de la 4.1. 🛑 Nunca escribe, renombra ni borra los ficheros de la identidad: sellar lo que esté en claro lo hace la app al arrancar. Los 32 bytes van a Rust por JNI y se ponen a cero en los dos lados después.
- **Programarlo.** `sync_now::start` (con amigos activo) llama a `android::friend_notifications(Some(app_data_dir))`, que le da la carpeta de datos a Kotlin (`SharedPreferences`) y encola el trabajo periódico único `tapete-friend-notifications` con `KEEP` (programarlo otra vez no lo duplica); `friends_disable` lo cancela (`None`). Al programarlo se cancela además el trabajo de la 4.1, `tapete-avisos-amigos`. Se pasa la carpeta en vez de adivinarla para que valgan también los perfiles de `TAPETE_PERFIL`.
- **Permiso.** Android 13+ pide `POST_NOTIFICATIONS`. `friends_enable` lo pide (`android::request_notification_permission`, solo si aún está «por preguntar») cuando la persona acepta usar el servidor, no antes. Sin él, o con los avisos apagados, el `Worker` no hace nada.
- **Con la app delante, nada.** Si el proceso de la app está en primer plano el `Worker` vuelve enseguida: la app abierta ya sincroniza cada 60 s.
- **Todos los avisos de amigos de Android con el mismo aspecto.** `FriendNotificationsWorker.notifyFriend` (en el companion, al que Rust llega con `android::notify_friend` → `friendNotification` del plugin) lo usan el `Worker` y también `notifications.rs` con la app abierta: `tauri-plugin-notification` saldría con su icono genérico «ⓘ» y, en capas como MIUI que enseñan el aviso expandido, sin texto. El nuestro pone `BigTextStyle` para que el texto siga ahí expandido, `CATEGORY_MESSAGE` y el acento verde. En el escritorio se sigue usando el plugin.
- Canal `default` (el mismo que `tauri-plugin-notification`, así los dos comparten los ajustes del sistema), icono pequeño de un color `res/drawable/ic_tapete_notification.xml` en el plugin, un aviso por amigo (id = hash de la clave: el siguiente sustituye al anterior), y tocarlo abre la app. `consumer-rules.pro` protege `NativeBridge`, `FriendNotificationsWorker` y `AvisosAmigos` de R8. `AvisosAmigos` es una subclase vacía con el nombre de clase que la 4.1 dio a WorkManager, que lo guarda con el trabajo encolado: tiene que seguir mientras una instalación 4.1 pueda actualizarse. Rust exporta `Java_com_estigio_tapete_extra_NativeBridge_checkNotifications` (crate `jni`, dependencia solo de Android, la misma versión que ya usa tao).

**Por qué WorkManager y no un servicio de push:** el push (FCM) necesitaría Google Play Services y un proyecto de Firebase, y daría a un tercero un token de cada dispositivo. Una comprobación cada 15 minutos es lo mínimo que Android permite a un trabajo periódico y basta para mensajes entre amigos; cuesta una petición firmada pequeña cuando hay red y nada si no.

Deducido: Android puede retrasar más el trabajo con el ahorro de batería o en reposo (Doze), y en las versiones de algunos fabricantes quitar la app de «Recientes» cuenta como forzar su cierre (WorkManager lo vuelve a programar al siguiente arranque).

## Invitaciones a una partida

Invitar funciona como en Steam: sin código que copiar.

- **Desde la sala de espera** (solo el anfitrión), «Invitar amigos» (`features/table/net/invite-friends.tsx`) enseña cada amigo con su clave válida, primero los disponibles (luego ausentes, no molestar y desconectados), cada uno con «Invitar» (y luego «Invitado»).
- **Desde una conversación**, «Invitar a una partida» está siempre, salvo si esta app ya está en una partida empezada o es invitada en la de otro. Con una sala de espera mía abierta, manda la invitación al momento («Invitar a tu partida»). Sin ella, pone `useFriends.inviteTo`, cierra «Amigos» y va a «Jugar»: la entrada abre «Jugar en red», que **crea la partida sola** con el deck elegido allí en cuanto está listo, e `InviteFriends` manda la invitación en cuanto hay código (lee y vacía `inviteTo` del store a la vez, así un efecto que corre dos veces no la manda dos veces). Sin deck elegido, un aviso pide uno.

En los dos casos el mensaje es de tipo `invitation` con el código directo de la partida. `friends_invite` pasa el código por `net::code::relay_only`, que deja solo la dirección del relé y quita las IP del anfitrión (y falla con `reason: no_relay` si no hay relé). **Por qué:** ni el servidor ni el equipo del amigo deben saber las direcciones de red del anfitrión; con el relé basta para conectar, e iroh pasa solo a un camino directo. «Unirse», en quien la recibe (`useFriends.requestJoin`), abre «Jugar en red» y **se une al momento como jugador** con el deck y la lista elegidos en «Jugar»: pulsar «Unirse» en la invitación ya es la decisión de la persona, así que no se pide otro toque. Sin deck elegido, el código se queda en «Unirse con un código» con un aviso para elegir uno.

## Enlaces y el QR

| Enlace | Para qué |
|---|---|
| `https://tapete.zodhub.app/friend/<TAP-…>` (`deep_link_friend`) | Se comparte para que te añadan de amigo. El QR de mi código (`friends_qr`) lleva este enlace, así que lo abre cualquier cámara de móvil |
| `https://tapete.zodhub.app/join/<código>` (`deep_link_invitation`) | Se comparte para invitar a una partida; se hace con `relay_only`, así que sin IP. Lo usan «Copiar enlace» y «Compartir» del diálogo de jugar en red |
| `tapete://amigo/<TAP-…>` | Enlace que abre «Amigos» con el código en «Añadir» |
| `tapete://unirse/<código>` (y `proxybuilder://unirse/…`) | Enlace que abre «Jugar en red» con el código puesto |

Los enlaces que se comparten son los de la web porque valen para todos: la web abre la app con el esquema que entienda la versión instalada o lleva a descargarla. Los `tapete://` son los que usa la web (o el sistema) para abrir la app. Un enlace nunca hace nada por sí solo: solo rellena un campo. «Añadir» acepta el código suelto, el enlace de la web o uno `tapete://amigo/` (`deep_link::pasted_friend_code`, que además corrige las letras de Crockford que se confunden, como `O`→`0`); en el móvil puede leer el QR con la cámara (`lib/scanner.ts`). El campo de unirse (`features/table/net/code.ts`) acepta también el enlace `/join/` de la web.

La última conexión se enseña como tiempo relativo en el idioma de la interfaz (`last-seen.ts`, `Intl.RelativeTimeFormat`: «hace 5 minutos»).

Lo secundario de un amigo (número de seguridad, quitar, bloquear, denunciar) es un desplegable en escritorio y una hoja que sube en el teléfono (`FriendMenu` en `conversation.tsx`), como los demás menús del móvil. El diálogo tiene alto fijo solo con la lista o una conversación (para que no salte de una a otra); la pantalla del consentimiento toma el alto de su texto. Con el teléfono de lado y el teclado abierto, el título del diálogo se esconde para que la conversación tenga los ~150 dp que quedan (véase [Móvil](Móvil)).

## Cambiar de identidad

Importar otra identidad (`net_identity_import`) convierte este equipo en otra persona para el servidor: otra clave, otro código, otros amigos y otro cursor. `sync_now::key_replaced` espera a la vuelta que esté en marcha, vacía `friends.code`, `friends.cursor` y `friends.hello`, olvida la lista de amigos en memoria y provoca un `hello` nuevo. Las conversaciones guardadas se quedan en el disco.

## Salir

`friends_disable(deleteOnServer, deleteLocal)` (la parte de salir al final de `friend-list.tsx`):

- `deleteOnServer`: primero `DELETE /me`; el servidor borra la clave con sus amistades, bloqueos, mensajes y acuses (`not_registered` se da por hecho). Se vacían el código, el cursor y la huella de aquí.
- `deleteLocal`: `store::friends::delete_all` borra las conversaciones y lo sabido de las claves en este equipo.
- Siempre: `friends.active = "0"`, y el bucle se para la próxima vez que despierta.

Quitar o bloquear a un amigo (`friends_remove`, `friends_block`) olvida también esa conversación aquí (`store::friends::forget`). El bloqueado no se entera: para él tu código «no existe». `friends_report` manda una denuncia con motivo y una nota opcional, nunca mensajes. `friends_new_code` cambia el código de amigo; el viejo deja de valer.

## Almacén local

La migración `0010_amigos.sql` crea las tablas; `0013_english_names.sql` pone en inglés los nombres de tablas, columnas y valores guardados (abajo):

- `friend_messages`: la conversación descifrada (`friend` = identidad del amigo en hex, `mine`, `kind`, `body`, `sent` = reloj de quien lo escribió, `received_order` = reloj de este equipo, que ordena la conversación, `status`, `client_id`, `server_id`).
- `friend_keys`: de cada amigo, la última clave de cifrado vista, `verified`, `changed` y `read_up_to` (los sin leer).

Migración `0011_amigos_alias.sql`: `friend_aliases` (`friend`, `alias`, `note`), lo que apunto de un amigo, solo para mí. Tabla aparte porque la fila de `friend_keys` nace con la clave de cifrado del amigo, y esto se puede poner antes; una fila sin ninguno de los dos se borra.

Ajustes en `app_settings`: `friends.active`, `friends.cursor`, `friends.hello`, `friends.code`, `friends.status` (los `amigos.activo`, `amigos.cursor`, `amigos.hola` y `amigos.codigo` de la 4.1, renombrados por la migración `0014_english_settings.sql`).

## Errores

Los errores del servidor (`{ code, params }`) llegan a la pantalla como `ErrorCode::Server` con `params.code` = el código del servidor; `src/lib/errors.ts` tiene una frase para cada uno (`clock_skew`, `friend_code_not_found`, `not_friends`, `recipient_inbox_full`, `app_outdated`, `maintenance`…). Los fallos de red van por `error::network_error`/`error::http_status_error` como en todo cliente HTTP, y el cliente sale de `tls.rs`.

## Dirección del servidor

`client::PRODUCTION` es `https://tapete.zodhub.app`. En depuración, `TAPETE_SERVER` la cambia (por ejemplo, un servidor en local en el puerto 1530), leída al arrancar o, como una app de Android nunca ve las variables de quien la lanza, al compilar (`TAPETE_SERVER=http://10.0.2.2:1530 pnpm tauri android dev` llega desde el emulador al servidor del equipo).

## Tests

- `signature.rs` y `encryption.rs` comprueban los vectores compartidos `src-tauri/src/friends/vectors/signature-v1.json` y `encryption-key-v1.json`. **Son copia exacta de los `tests/vectors/` del servidor** (con los mismos nombres de fichero): si un lado los cambia, hay que cambiarlos en los dos, o la app y el servidor dejan de entenderse.
- `server_tests.rs` (`#[ignore]`) lleva dos identidades nuevas contra un servidor de verdad: alta, amistad, un mensaje y una invitación cifrados, confirmación y acuse de entrega. Se lanza con `TAPETE_SERVER=http://127.0.0.1:1530 cargo test --lib friends::server_tests -- --ignored`.
- `server_tests.rs` comprueba también el camino en segundo plano contra el servidor de verdad: un aviso con el apodo, ninguno en la vuelta siguiente y el mensaje aún pendiente para la app.
- `background.rs` comprueba un aviso por amigo sin el texto, que no se repite, que lo recogido por la app sale de la lista, que lo que no se descifra se ignora y que sin los textos de la pantalla no se avisa.
- `client.rs` lee un stream SSE partido por cualquier sitio; `store/friends.rs` pone, quita y olvida el nombre y la nota de un amigo; `background.rs` usa en el aviso el nombre que le puse.
- En el servidor, `lib/domain/events.test.ts` (a quién le llega cada aviso) y `tests/api/live.test.ts` (solicitud, aceptación, mensaje y «escribiendo» llegan por `/events`; «escribiendo» solo de un amigo; en línea mientras está conectado).
- `notifications.rs` comprueba que un aviso lleva el apodo y nunca el texto, también con los textos que guardó la 4.1; `src/features/friends/__tests__/last-seen.test.ts` cubre el tiempo relativo.

## Véase también

- [Juego en línea](Juego-en-línea)
- [Mesa de juego](Mesa-de-juego)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Móvil](Móvil)
- [Stores de estado](Stores-de-estado)
