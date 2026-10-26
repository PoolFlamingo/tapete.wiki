# Juego en línea

[English](Online-Play) · **Español**

Jugar a la [Mesa de juego](Mesa-de-juego) con otras personas. La partida es **de igual a igual** sobre [iroh](https://www.iroh.computer/) (QUIC por clave pública, camino directo y relé de respaldo): una app es el **host** y ordena cada evento; las demás son **invitadas**. Un **servidor de salas** pequeño (Node + TypeScript, un repositorio aparte clonado en `server/`) solo junta a la gente: identidad sin cuentas, playgroups, invitaciones, salas, señalización, elegir el host por latencia y nombrar otro si se cae. Además hay un **código directo** (`PB1-…`) que funciona sin servidor.

Código: `src-tauri/src/red/` (red), `src-tauri/src/red/servidor/` (cliente del servidor de salas), `src-tauri/src/commands/{red,salas}.rs`, `src/features/mesa/red/` (código directo y estado de la red en la mesa), `src/features/salas/` (playgroups y salas), `src/stores/{red-store,salas-store}.ts`, y el servidor en `server/` (`src/`, `docs/protocolo.md`, `docs/despliegue.md`).

## Topología y confianza

```mermaid
flowchart LR
  subgraph Partida["Partida (P2P, iroh)"]
    H["App host<br/>ordena los eventos"]
    G1["Invitado"]
    G2["Invitado"]
    S["Espectador"]
    G1 -- "intenciones" --> H
    G2 -- "intenciones" --> H
    H -- "eventos + huella cada 50" --> G1
    H -- "eventos + huella cada 50" --> G2
    H -- "vista de espectador + parches" --> S
  end
  SRV["Servidor de salas<br/>(WebSocket, SQLite)"]
  R["iroh-relay<br/>(propio, con callout)"]
  H -.-> SRV
  G1 -.-> SRV
  G2 -.-> SRV
  R -. "¿dejo pasar esta clave?" .-> SRV
  H <-. "solo sin camino directo" .-> R
```

- **Estrella alrededor del host.** Los invitados mandan *intenciones* (`Accion` con un id); el host las resuelve con el motor (permisos, azar), las aplica y reparte los *eventos* resultantes en orden de `seq`. No hay predicción en el cliente: con 20–100 ms entre amigos no se nota, el arrastre ya es local y la predicción complicaría el azar y el deshacer.
- **Cada jugador guarda la partida entera**, con lo oculto; Rust solo enseña a la pantalla lo que ese jugador puede ver (`mesa::vista` con `Mirador::Jugador`). Así la migración del host es trivial (cualquiera puede seguir) y hay un solo camino de código. Las trampas quedan fuera: un jugador podría leer su copia. Los **espectadores** nunca reciben la partida, solo su vista (`Mirador::Espectador`) y sus parches: la identidad de lo oculto no les llega.
- **El servidor no está en el camino de la partida.** Si cae, las partidas siguen; solo la migración del host espera a que vuelva.
- **Identidad = la clave de iroh de la instalación** (`app_data_dir/identidad/clave`, ed25519). La misma clave identifica al jugador en P2P y en el servidor; el apodo y el avatar van en `app_settings` (`red.apodo`, `red.avatar`).

## El nodo (`red/nodo.rs`, `red/mod.rs`)

`Red` (en `AppState`) guarda la clave, el `Endpoint` (se levanta al hacer falta), el papel P2P de ahora (`Sala::Anfitrion` / `Sala::Invitado`), el cliente del servidor de salas y la sala del servidor en la que se está (`Salon`). ALPN:

| ALPN | Para qué |
|---|---|
| `proxy-builder/mesa/1` | el protocolo de la partida (un stream bidireccional por conexión; los demás streams son peticiones de imágenes) |
| `proxy-builder/img/1` | imágenes, por una conexión directa (la malla) |
| `proxy-builder/ping/1` | la malla de la sala: una conexión ligera solo para medir latencia y camino |

Relés: `Relay::N0` (los públicos de n0), `Relay::Propio(url)` (`RELE_PROPIO` en producción cuando haya dominio) o `Relay::Ninguno` (red local, pruebas). Los certificados del relé se comprueban con las raíces del sistema (`CaTlsConfig::system()`, feature `platform-verifier`), como hacen reqwest y el cliente del servidor. En debug, `PB_RELAY` lo cambia (`none` o una URL).

## El protocolo de la partida (`red/protocolo.rs`)

Tramas de un `u32` big-endian con la longitud y JSON (decisión: JSON basta por tamaño, se depura a simple vista y las mismas formas sirven para los ejemplos y las repeticiones guardadas). Los topes se miran **antes** de leer: 4 KiB para el `Hola` (que va el primero, en 5 s), 64 KiB en general, 2 MiB para una `Preparacion` (un deck preparado, validado por `validar_deck`), 4 MiB para los mensajes con la partida entera. Los datagramas (≤ 1.200 bytes) están definidos para la latencia y el arrastre en vivo (`Latido`, `Eco`, `Fantasma`, `Senal`) pero aún no se usan.

- Al host (`AlHost`): `Hola {protocolo, version_app, version_catalogo, rol, apodo, secreto, ultimo_seq, epoch}`, `Preparacion {deck}`, `Intencion {id, accion}`, `Pide {desde_seq}`, `Adios`.
- Del host (`DelHost`): `Sala {jugadores}`, `Bienvenida {epoch, yo, partida, nodos}`, `Evento {epoch, evento, confirma, huella}`, `Rechazo {id, motivo}`, `VistaEspectador`, `ParcheEspectador`, `Cerrada`.

Los mensajes de ejemplo para otros clientes se generan en `src-tauri/src/red/fixtures/` (`PB_FIXTURES=1`). Las versiones de la app y del catálogo tienen que coincidir o el host contesta `Rechazo {motivo: "version"}`.

Un detalle que dio guerra: los ids del motor (`IdCarta`, `IdJugador`, `IdEquipo`) son claves de mapas dentro de la `Partida`; dentro de un enum etiquetado por dentro (`DelHost`, `Cambio::Restaurar`) serde guarda el JSON en un búfer y esas claves llegan como texto. Por eso los ids se leen de un número **o** de un texto con el número (`mesa::ids`, test `de_clave_de_un_mapa_dentro_de_un_enum_etiquetado`); el formato no cambia.

## Host e invitado (`red/anfitrion.rs`, `red/invitado.rs`, `mesa/sesion.rs`)

- **Host** (`Anfitrion`): deja entrar a quien trae el secreto (código directo) o a los nodos de la sala del servidor (`permitir_solo`); guarda la sala (apodo, papel, deck); limita las intenciones a 30 por segundo y tira los ids repetidos; `difundir` manda cada evento a los jugadores (con `confirma` para la intención de quien la mandó y la huella de la partida cada 50 eventos) y su parche a los espectadores (la vista entera tras un deshacer). El host es el jugador 0 y su sesión es una normal con `ModoDeshacer::UltimaPropia` (deshacer solo la última acción propia, si nadie hizo nada después).
- **Invitado** (`Invitado`): guarda la partida entera desde la `Bienvenida` y aplica los eventos en orden de `seq` (`Sesion::recibir`): un hueco pide los que faltan (`Pide`), un evento que no encaja o una huella distinta pide la partida entera. Las intenciones sin confirmar se reenvían al reconectar (el host tira las que ya aplicó). Si se corta, lo intenta 5 veces (1, 2, 4, 8, 16 s) y la pantalla enseña «Reconectando…»; no guarda la partida (la guarda el host).
- **Espectador** (`red/mirada.rs`, `AppState.mirada`): sin sesión, solo la vista y sus parches; `mesa_accion` contesta `Rejected {motivo: "espectador"}`.

La pantalla no sabe si juega en local o en red: se suscribe al mismo canal (`MensajeMesa`), más `Rechazo {motivo}` para una intención que el host no hizo. Los avisos de la red (`AvisoRed`: sala, empezada, reconectando, conectada, perdida, cerrada, rechazada) llegan como `red://aviso`.

## Imágenes (`red/imagenes.rs`)

- **Las propias** (cartas subidas, retocadas o diseñadas, tapetes, reversos propios) viajan por su SHA-256. El invitado se las pide al host por la misma conexión (un stream por imagen); el host, si no la tiene, se la pide a su dueño y se queda una copia. Nadie necesita la dirección de nadie más que la del host.
- **Las de Scryfall** no viajan: cada app las baja de `cards.scryfall.io` (añadido a `fuentes::PERMITIDOS`), como mucho 4 a la vez.
- Se traen **cuando la pantalla pide** `pbimg://…/m/…` y el fichero no está (el manejador del protocolo llama a `imagenes::asegurar`): lo que está a la vista llega primero.
- Al llegar: tope de tamaño (4 MiB una carta, 8 MiB un tapete), la huella y el saneado con `fuentes::limpiar_imagen_con` (guarda la proporción y siempre JPEG 85; 745 × 1040 para cartas, 2560 × 1600 para tapetes). La saneada va donde iría la propia (`app_cache_dir/mesa/<2 hex>/<sha256>.jpg`) y los bytes recibidos a `app_cache_dir/mesa/r/` (son los que dan la huella, para pasárselos a otro). Solo se sirven imágenes de la partida en curso.

## Código directo (sin servidor)

«En red…» en la entrada de «Jugar» (`red-dialog.tsx`): crear una partida (`red_crear`) y pasar el código, o pegar uno para jugar o mirar (`red_unirse`, un trabajo que antes prepara el deck). El código `PB1-<base64url>` lleva el `EndpointAddr` del host y un secreto de 16 bytes (`red/codigo.rs`, comparación en tiempo constante). El host empieza con los que mandaron deck (`red_empezar`; los que no, rechazados con `sin_deck`; en red no hay sparring). Salir de la mesa es salir de la partida; si sale el host, se cierra para todos.

## El servidor de salas

Repositorio aparte `proxy-builder-server`, clonado dentro del checkout de la app en `server/` e ignorado por ella (`.gitignore`): sus cambios no lanzan el CI de la app. Node ≥ 22.13 (`node:sqlite`), `ws`, `zod`; SQLite en un fichero para jugadores, playgroups e invitaciones; las salas viven en memoria. Protocolo en `server/docs/protocolo.md`: un WebSocket `/v1/ws`, un objeto JSON por mensaje con su tipo en `t`, `id`/`re` para emparejar peticiones y respuestas, 16 KiB por mensaje, 20 mensajes por segundo, tres mensajes mal formados seguidos cierran la conexión.

- **Identidad sin cuentas:** el servidor manda un `reto` de 32 bytes; la app firma `proxy-builder/v1/<nonce>` con su clave de iroh (`hola`). Como mucho 3 conexiones por clave.
- **Playgroups**, solo por invitación: dueño, admins y miembros; dueño y admins invitan (7 días de fábrica, con tope de usos opcional) y expulsan; el dueño pasa el puesto antes de irse (el último que se va borra el grupo). Límites: 100 miembros, 50 playgroups por clave, 20 invitaciones vivas. Los códigos son 10 caracteres en base32 de Crockford (da igual mayúsculas, guiones e `I/L/O`).
- **Salas:** desde un playgroup (sus miembros entran por el id) o sueltas (solo con una invitación de sala); hasta 10 jugadores y 10 espectadores; cada miembro manda su dirección de iroh (`sala_direccion`) y el nombre de su deck preparado (`sala_deck`), y todos reciben `sala_estado`.
- **Elegir host** (`eleccion.ts`, pura): el coste de cada candidato es su **peor** RTT hacia los demás; por relé ×1,5, parejas sin dato 1.000 ms, móvil ×3. Gana el menor; empate por la media y luego por orden de llegada. Se hace al empezar quien creó la sala, con todas las filas de latencia o 5 s después.
- **Migración del host** (`salas.ts`): solo el servidor sube el `epoch`. El host cambia si (a) su WebSocket se cierra y no vuelve en 4 s; (b) al menos la mitad de los demás jugadores avisa `sala_host_caido` con el epoch actual y el host no contesta a un sondeo en 3 s; (c) esa mitad sigue avisando 10 s aunque el host conteste al servidor (perdió iroh pero no el WebSocket). Pasa a host el siguiente de la sucesión que esté en línea; el de antes va al final.
- **Reinicios:** las apps vuelven a registrar sus salas (`sala_unirse` con `registro`) y el servidor adopta el mayor `epoch` que le traigan; nunca lo baja.
- **Callout del relé:** `POST /relay/permitir` (solo desde la propia máquina, con el token del relé si hay `PB_RELAY_TOKEN`) contesta `200 true` si la clave tiene una conexión abierta o está en una sala viva.

Las pruebas de contrato mantienen los dos lados alineados: la app escribe sus mensajes en `src-tauri/src/red/servidor/fixtures/al-servidor.json` (`PB_FIXTURES=1`) y el servidor los valida con sus esquemas zod; la app lee los ejemplos del servidor (`server/test/ejemplos/del-servidor.json`) y comprueba que los entiende. Cada lado se salta lo del otro si no está.

## Las salas en la app (`red/servidor/`, `commands/salas.rs`, `features/salas/`)

- `cliente.rs`: el WebSocket (tokio-tungstenite con rustls y el verificador del sistema), el reto firmado, la reconexión (1, 2, 4… hasta 30 s), un `ping` cada 20 s (nginx corta a los 120 s callado), `pedir` con 10 s de espera (los errores del servidor como `ErrorCode::Server` con `params.code`; sin conexión, `ErrorCode::Network` `sin_servidor`) y `al_volver` (lo que se manda otra vez al reconectar: registrar la sala, la dirección, el deck).
- `sala.rs` (`Salon`): en una sala el nodo lleva su propio **aceptador** (malla, imágenes y, si es host, la partida), una tarea de **malla** que cada 10 s abre una conexión `ping` ligera con cada otro miembro y manda el RTT y el camino (`sala_latencias`, y `salas://enlaces` a la pantalla), y un **vigía** que, mientras el invitado ha perdido al host, manda `sala_host_caido` cada 2 s.
- Con `sala_host`: el elegido abre el `Anfitrion` (solo entran los nodos de la sala) y empieza la partida cuando están todos los jugadores con deck, o a los 20 s; los demás se conectan a él con su deck. Con la partida ya en marcha (otro `epoch`), el host nuevo sigue con su copia (`Anfitrion::desde` con los nodos de los jugadores) y los demás se reconectan con su último `seq`. Límite conocido: si el host viejo mandó un evento solo a algunos, gana la copia del nuevo.
- Pantalla: «Con amigos…» abre «Jugar con amigos» (`salas-dialog.tsx`): playgroups con su punto de en línea, invitar, unirse con un código, sala nueva; la sala de espera (`sala-espera.tsx`) enseña el deck de cada uno y cómo llega esta app a él (ms, directo o por relé). Eventos: `salas://conexion`, `salas://playgroups`, `salas://sala`, `salas://host`, `salas://fuera`, `salas://enlaces`.
- URL del servidor: `red::servidor::url()`: `PRODUCCION` (aún no hay: el diálogo dice que no hay servidor y remite al código directo); en debug, `PB_SERVIDOR` la cambia.

En la mesa, los jugadores (`estado-red.tsx::SelectorTablero`) cambian de tablero (`mesa-store.mirando`, `tableroDe`); la mano de un rival sale como reversos. La barra quita el sparring y, a quien no es host, reiniciar y terminar; los espectadores solo tienen el registro, los atajos, la pantalla completa y salir.

## Despliegue

`server/docs/despliegue.md` (probado en local con nginx, una CA de prueba e `iroh-relay` 1.4.1): unidades de systemd para el servidor (127.0.0.1:8787) y el relé (127.0.0.1:3340, HTTP; nginx hace el TLS), nginx para `juego.DOMINIO` (`/v1/ws`, `/healthz`, `/relay/` denegado) y `relay.DOMINIO`, el token compartido del callout, cortafuegos (solo 80/443) y un timer de copia diaria de SQLite. El descubrimiento de direcciones por QUIC (necesita TLS en el relé) queda apagado.

## Varias instancias en un equipo

Solo en debug: `PB_PERFIL=<nombre>` da a la instancia sus propios datos (`app_data_dir/perfiles/<nombre>`), caché, datos de la vista web e identidad, sin window-state y con el perfil en el título de la ventana. Con `PB_RELAY=none` (red local) y, para las salas, el servidor local (`cd server && pnpm dev`) más `PB_SERVIDOR=ws://127.0.0.1:8787/v1/ws`. Ver [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo).

## Lo que falta

- Fantasmas de arrastre en vivo, cursores y avisos (E7), y la latencia y el desfase de reloj para el temporizador del turno (E10): los datagramas están en el protocolo, nada los manda.
- «Originales en mi idioma» para las cartas de Scryfall de un rival (E9.2–3).
- Pedir imágenes entre invitados por la malla (van por el host).

## Véase también

- [Mesa de juego](Mesa-de-juego)
- [Motor de la mesa](Motor-de-la-mesa)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)
- [Tests y CI](Tests-y-CI)
- [Índice de ficheros](Índice-de-ficheros)
