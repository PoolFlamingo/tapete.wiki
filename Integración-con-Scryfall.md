# Integración con Scryfall

[English](Scryfall-Integration) · **Español**

Todo el contacto con Scryfall ocurre en Rust, en `src-tauri/src/scryfall/`. El módulo ofrece un único cliente HTTP con límite de ritmo y reintentos, una caché de búsquedas en memoria, una caché persistente de cartas en SQLite y el flujo que convierte una lista parseada en cartas con sus imágenes guardadas en el almacén de blobs. La vista web nunca habla con la red.

Límites: la sintaxis de la lista es [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo); las fuentes que no son Scryfall (fichas de Cockatrice, nombres en otros idiomas) son [Fuentes externas](Fuentes-externas); vincular una imagen propia del usuario con una carta real es [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR).

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src-tauri/src/scryfall/client.rs` | `Scryfall` (la única puerta a `api.scryfall.com`), trait `CardApi`, `Symbol`. |
| `src-tauri/src/scryfall/rate.rs` | `RateLimiter`: separación mínima entre peticiones a la API. |
| `src-tauri/src/scryfall/search_cache.rs` | `SearchCache`: caché en memoria de una hora para los resultados de búsqueda, acotada por la RAM. |
| `src-tauri/src/scryfall/cache.rs` | `save`, `read`, `read_printing`: caché persistente de cartas (tabla `scryfall_cards`). |
| `src-tauri/src/scryfall/models.rs` | `ScryCard`, `CardFace`, `ImageUris`, `Identifier`, `Collection`, `SearchPage`, `SetInfo`... |
| `src-tauri/src/scryfall/resolve.rs` | `resolve()`: el flujo lista -> cartas; trait `ResolveStore`; `ResolveOptions`, `ImagePolicy`. |
| `src-tauri/src/scryfall/auto_tokens.rs` | Detección de fichas mediante `all_parts` (`tokens_of`, `missing_from_deck`). |
| `src-tauri/src/scryfall/tokens.rs` | Tabla de tipo de ficha en español -> nombre de ficha en inglés (la usa la identificación por OCR). |
| `src-tauri/src/scryfall/names.rs` | Catálogo local de todos los nombres de carta y códigos de set (`NameIndex`, `name_index()`, `set_codes()`). |
| `src-tauri/src/scryfall/price_basis.rs` | `PriceBasis`, `Currency`, `PLAYABLE` y los precios de muchas cartas en su impresión jugable más barata o más cara con una sola búsqueda (`prefer:eur-low`…), guardados en `scryfall_price_basis`; `is_collector`; véase [Estadísticas](Estadísticas). |
| `src-tauri/src/scryfall/price_queue.rs` | `PriceQueue`: el único trabajador en segundo plano que pide esos precios, por prioridad, con pausa y esperando tras un 429; `prices://updated`. |
| `src-tauri/src/scryfall/bracket_lists.rs` | `BracketLists`: Game Changers, negación masiva de tierras, turnos extra y prohibidas en Commander, renovadas una vez por semana; véase [Estadísticas](Estadísticas). |
| `src-tauri/src/commands/cards.rs` | Comandos: `resolve_decklist`, `job_cancel`, `card_autocomplete`, `card_search`, `card_prints`, `card_fetch`, `card_fetch_external`, `deck_tokens_detect`, `sets_list`, `set_cards`, `import_archidekt`. |
| `src-tauri/src/state.rs` | `AppState.scryfall: Arc<Scryfall>` (un cliente compartido, un limitador de ritmo compartido). |

## El cliente (`client.rs`)

Reglas documentadas en la cabecera del módulo e implementadas en `Scryfall::send`:

- **Límite de ritmo.** Toda petición a `api.scryfall.com` espera primero a `RateLimiter::wait_turn()`: una marca de tiempo protegida por un mutex; quien llama duerme hasta que pasen al menos 100 ms (`Duration::from_millis(100)` en `Scryfall::new`) desde la petición anterior. Un solo limitador para toda la app, así que los trabajos concurrentes comparten el presupuesto.
- **Límite más estricto para las búsquedas.** `/cards/search`, `/cards/collection`, `/cards/named` y `/cards/random` (`is_heavy`) esperan además a un segundo limitador, con 600 ms entre peticiones (`HEAVY_SPACING`: menos de dos por segundo, con margen para la latencia de la red, porque dos peticiones enviadas con 500 ms de diferencia pueden llegar más juntas). Por qué: a 3–5 búsquedas por segundo Scryfall respondió 429 tras unas 25 y bloqueó la app un minuto, y valorar una biblioteca entera con la impresión más barata ([Estadísticas](Estadísticas)) son muchas búsquedas seguidas; esas van por una cola en segundo plano (`price_queue.rs`) con su propia pausa encima de esta. Tras un 429 en uno de estos endpoints **no se reintenta**: no se les envía nada durante 60 s (`COOLDOWN`, `cooling_down`) y fallan al momento con `RateLimited`. La respuesta de Scryfall pide esperar un minuto y avisa de que insistir acaba en un bloqueo de red; cada llamador ya sigue con lo que tiene (la caché, el precio de la impresión elegida).
- **Las imágenes son distintas.** Las descargas (`CardApi::download`) se saltan el limitador (`rate_limited = false`) porque las imágenes de las cartas las sirve el CDN de Scryfall (`*.scryfall.io`), pero se limitan a 6 a la vez con un semáforo (`CONCURRENT_DOWNLOADS`).
- **Reintentos.** El HTTP 429 y cualquier 5xx se reintentan hasta `MAX_RETRIES = 3` veces, esperando 0,5 s, 1 s, 2 s, o la cabecera `Retry-After` (en su forma de segundos) cuando está presente. Tras el último reintento: 429 -> `ErrorCode::RateLimited`; los demás fallos -> `ErrorCode::Network` de `error::http_status_error` (`reason` y `status`).
- **Los fallos de red dicen el porqué.** Todo error de `reqwest` pasa por `error::network_error`, que pone `reason` (`connection`: no se llegó al servidor, es decir, DNS, cortafuegos, antivirus o proxy; `timeout`: se pasó el plazo; `response`: el cuerpo no se pudo leer ni decodificar; `other`), mete la cadena entera de causas en `detail` (el `Display` de `reqwest::Error` las esconde) y escribe una línea `network: failure` en el registro. Un estado de error que no se reintenta pasa por `error::http_status_error`: 401/403 es `reason: refused` y cualquier otro `reason: status`. Por qué: Scryfall está detrás de Cloudflare, que puede contestar a algunas IP (VPN, direcciones compartidas o marcadas, redes de algunos países) con un reto 403 al instante que el navegador pasa y la app no; antes de separarlos, la persona veía «sin conexión» mientras el navegador funcionaba.
- **Proxy y plazos.** `reqwest` va con `default-features = false` (sin OpenSSL) y `system-proxy`, así que usa el proxy que tenga puesto Windows o macOS, como el navegador (otra dependencia, `tauri-plugin-updater`, ya lo encendía porque Cargo une las funciones de todas; se pide a mano para no depender de ella). El plazo para conectar es de 20 s: en Windows el TLS también pide al sistema el estado de revocación del certificado (hasta 10 s si la red lo frena), y eso cae dentro del plazo de conexión. La petición entera sigue teniendo 30 s.
- **El 404 no es un error.** `send` devuelve `None`; `json()` lo convierte en `Ok(None)` y quienes llaman deciden. Por eso una búsqueda sin resultados (Scryfall responde 404) da una lista vacía, y por eso `card()` devuelve `Option<ScryCard>`.
- **Tiempos de espera.** 30 s en total, 20 s de conexión. User agent `tls::USER_AGENT`: `Tapete/<version> (+https://tapete.zodhub.app)`. Scryfall pide a cada cliente un nombre y una forma de contacto; la misma constante va en todos los clientes HTTP que monta la propia app (Scryfall, `sources`, modelos del OCR, letras, marcos Original), así que todos los sitios ven el mismo nombre.
- **Registro de auditoría.** Cada petición real se registra con `tracing` (`method`, `host`, `path`, `status`, mensaje «network»), de modo que se puede comprobar que abrir un mazo guardado no descarga nada.
- **Punto de inyección para tests.** El resolvedor depende del trait `CardApi` (`collection`, `card`, `card_lang`, `search`, `download`), así que los tests usan un falso (`Fake` en los tests de `resolve.rs`) en lugar de la red.

### Endpoints usados

| Método de `Scryfall` | Endpoint de Scryfall | Notas |
|---|---|---|
| `collection(ids)` | `POST /cards/collection` | Cuerpo `{identifiers: [...]}` donde `Identifier` es `Id`, `SetNumber`, `NameSet` o `Name` (serializado sin etiqueta, `untagged`). Máximo 75 por llamada (`BATCH`). |
| `card(id)` | `GET /cards/{id}` | `None` en el 404. |
| `card_lang(set, number, lang)` | `GET /cards/{set}/{number}/{lang}` | Segmentos de ruta codificados con porcentaje (`urlencode`; los números de coleccionista pueden contener `★` o `-`). |
| `search(q, prints, limit)` | `GET /cards/search` | `prints = true` añade `unique=prints&include_multilingual=true`. Sigue `next_page` hasta `limit` (limitado a `SEARCH_CAP = 175`). |
| `search_multilingual(q, limit)` | `GET /cards/search` | Solo `include_multilingual=true` (un resultado por carta, en cualquier idioma); sin tope de 175. |
| `autocomplete(q)` | `GET /cards/autocomplete?include_extras=true` | El comando ignora las consultas de menos de 2 caracteres. |
| `card_names()` | `GET /catalog/card-names` | Alimenta el índice local de nombres. |
| `sets()` | `GET /sets` | Explorador de sets y reconocimiento de códigos de set; se mapea a `SetInfo`. |
| `symbology()` | `GET /symbology` | SVG de los símbolos de maná para el diseñador. |
| `download(url)` | cualquier URL de imagen | Solo bytes; quien llama los almacena. |

### Sintaxis de búsqueda

La app pasa el texto del usuario tal cual a la búsqueda de Scryfall, así que toda la sintaxis de Scryfall funciona en «Añadir carta» (`t:goblin`, `set:neo`, `o:"draw a card"`...). `commands/cards.rs` le añade:

- `search_query`: `<q> lang:<code>` cuando se elige un idioma distinto de `any`, más ` is:hires` para solo alta resolución.
- `printings_query` (variantes / impresiones): `!"<nombre exacto>"` + los mismos filtros. Se quitan las comillas dobles del nombre para que no puedan cerrar la comilla antes de tiempo.
- `set_query`: `e:<code>` más un `t:<type>` opcional; ambos se filtran a alfanuméricos/letras para que el explorador de sets no pueda inyectar sintaxis de consulta adicional.
- El flujo `identify` añade `include:extras -layout:art_series -layout:front_card` (Scryfall oculta las fichas sin `include:extras`; las cartas de arte y las cartas frontales de Jumpstart son ruido).

`card_search` y `card_prints` también añaden resultados del catálogo de fichas de Cockatrice cuando el idioma es `en`/sin definir y la opción de solo alta resolución está desactivada (véase [Fuentes externas](Fuentes-externas)): `card_search` las pone después de los resultados de Scryfall, o primero si una se llama exactamente como la consulta y Scryfall no tiene ninguna; `card_prints` las añade al final. `card_prints` se traga los errores de búsqueda (`unwrap_or_default`) porque una ficha que Scryfall no tiene no es un fallo.

### Cachés

| Caché | Dónde | Duración | Propósito |
|---|---|---|---|
| Precios en otra impresión | SQLite `scryfall_price_basis`, `price_basis.rs` | Hasta «Actualizar precios» | El precio en euros y en dólares de cada carta (por oracle id) en su impresión más barata o más cara; la biblioteca lo lee sin red. |
| Resultados de búsqueda | memoria, `SearchCache` de `search_cache.rs` | 1 hora (`SEARCH_TTL`) | Reabrir un diálogo o buscar la misma carta en varias listas no repite la petición. Clave = consulta + parámetros extra + límite. Acotada a `cards_for_memory()` cartas (el 0,25 % de la RAM total / 4 KB por carta, limitado a 5 000..50 000); las entradas más antiguas se expulsan primero, y un resultado mayor que el tope no se almacena. Vida corta a propósito: los resultados pueden acabar en la caché persistente con la marca «ahora», y una entrada longeva haría que precios viejos parecieran recientes. |
| Datos de carta | tabla SQLite `scryfall_cards` (`id`, `oracle_id`, `name`, `lang`, `set_code`, `collector_number`, `json`, `fetched_at`; índices por nombre+idioma y por set+número+idioma), escrita por `cache::save` | `TTL_MS` = 7 días para los datos de juego; los precios nunca se renuevan solos, solo con «Actualizar precios» (`commands/stats.rs`) | Permite que las estadísticas, «vincular» y el diseñador funcionen sin conexión. La fila guarda el JSON completo de la carta. |
| Nombres / códigos de set | ficheros en `app_cache_dir` | 7 días | Véase «Catálogo de nombres» más abajo. |

`cache::read_printing` encuentra una impresión por set + número + idioma (la de `fetched_at` más reciente). Los campos añadidos a `ScryCard` con el tiempo son `Option`s donde `None` significa «guardada en la caché antes de que la app leyera este campo» (`keywords`, `full_art`, `oversized`); `ScryCard::complete_for_design()` y la comprobación de frescura de las estadísticas los usan para volver a pedir las filas viejas.

## Resolver una lista (`resolve.rs`)

`resolve(api, save, list, options, cancelled, progress)` es genérico sobre `CardApi` y `ResolveStore`. `ResolveStore` es el punto de inyección de todo lo que no es Scryfall: `save` (almacenar los bytes de la imagen en el almacén de blobs; `InApp` en `commands/cards.rs` llama a `blobs.put_bytes`), `record` (escribir la carta en `scryfall_cards`), `english_name` (nombre en otro idioma -> inglés, mediante [Fuentes externas](Fuentes-externas)), `external_by_name` y `externals_created_by` (fichas de Cockatrice). Los valores por defecto no hacen nada, de modo que los tests pueden implementar solo `save`.

`ResolveOptions { lang, image_policy, add_tokens }`:

- `lang`: un código de idioma de Scryfall (`en`, `es`...) o `any`/vacío para «el mejor disponible».
- `ImagePolicy`: `BestAvailable` (cualquier carta con una URI de imagen), `WithImage` (además rechaza `image_status` `missing`/`placeholder`; el valor por defecto de la interfaz), `HighresOnly` (además exige `highres_image`).
- `add_tokens`: añade también las fichas que crean las cartas.

```mermaid
flowchart TD
    A["ParsedDecklist"] --> B["filtrar Card e included<br/>CardRequest distintas (name, set, collector)"]
    B --> C["1. POST /cards/collection<br/>lotes de 75, coincidencia por matches()"]
    C --> D{"¿sin coincidencia y sin set?"}
    D -- sí --> E["1b. english_name() máx. 20<br/>luego collection por nombre en inglés"]
    D -- no --> F
    E --> F["2-3. por cada carta encontrada"]
    F --> G{"¿quiere otro idioma?"}
    G -- sí --> H["in_language(): card_lang y luego search lang:xx"]
    G -- no --> I
    H --> I["by_policy(): si no, buscar otra impresión"]
    I -- ninguna --> U1["Unresolved NoImage"]
    I -- ok --> J["final_cards (card, lang_fallback)"]
    J --> K{"¿add_tokens?"}
    K -- sí --> L["4. tokens_of() sobre las impresiones en inglés"]
    K -- no --> M
    L --> M["5. record() a la caché<br/>descargar PNG por carta distinta"]
    M --> N["6. construir copias de DeckCard en el orden de la lista"]
    N --> O{"¿carta ausente en Scryfall?"}
    O -- sí --> P["external_by_name() Cockatrice"]
    P -- ninguna --> U2["Unresolved NotFound"]
    N --> Q["añadir fichas, luego fichas externas"]
    Q --> R["ResolveResult { cards, unresolved }"]
```

### Paso a paso

0. **Filtro de entrada.** Solo se usan las líneas con `kind == Card && included`. Las líneas se agrupan en `CardRequest { name, set, collector }` distintas; las líneas repetidas se resuelven una vez y se copian `qty` veces al final.
1. **Búsqueda.** Cada `CardRequest` se convierte en un `Identifier`: set + número -> `SetNumber`; solo set -> `NameSet`; si no, `Name`. Para los nombres `A // B` solo se envía la primera cara (`search_name`), porque `/cards/collection` no encuentra el nombre completo de una carta de doble cara. Las peticiones van en lotes de 75. Las respuestas se emparejan con `CardRequest::matches` (set y número sin distinguir mayúsculas, o `ScryCard::answers_to(name)`: nombre completo, nombre impreso o el nombre de cualquier cara) y **nunca por posición**, porque las entradas `not_found` desplazan el orden de la respuesta. Fase de progreso: `Lookup`.
2. **Nombres en otros idiomas (1b).** Las peticiones que no encontraron nada y no tienen set pueden estar escritas en otro idioma («Muro de algas»). El idioma probado es `options.lang`, o el español cuando está vacío, es `any` o `en`. Para un máximo de 20 de esas líneas (`MAX_TRANSLATED`), `ResolveStore::english_name` se ejecuta de forma concurrente (el recurso en línea es lento); cada acierto se busca de nuevo por su nombre en inglés y se empareja con `answers_to`.
3. **Idioma y política de imagen**, por carta encontrada (fase de progreso `Language`):
   - Si el usuario quiere un idioma y el `lang` de la carta es distinto, `in_language` prueba `GET /cards/{set}/{number}/{lang}` y, si falta o está en otro idioma, busca `!"name" lang:xx` entre las impresiones, prefiriendo el mismo set y luego cualquiera. Si no existe nada, la carta se queda como está.
   - `by_policy` comprueba la política. Si la carta no la cumple, se buscan todas las impresiones de ese nombre y se elige la mejor que la cumpla: mismo idioma y set, luego mismo idioma, luego cualquiera. Si ninguna la cumple, la petición es `NoImage`.
   - El indicador `lang_fallback` es `wants_language && final.lang != options.lang`; pasa a `CardMeta.lang_fallback` y se muestra como la insignia «vuelta a EN».
   - Para las fichas se recuerda la impresión original en inglés vista en el paso 1 (`english_cards`), porque las impresiones traducidas llevan `all_parts` incompleto.
4. **Fichas** (`add_tokens`). A partir de la impresión en inglés de cada carta distinta, `tokens_of` devuelve las fichas que crea (véase más abajo); se añaden al final del mazo como `CardSource::Token`.
5. **Imágenes.** Cada carta (y ficha) distinta se escribe en `scryfall_cards` (`record`) y luego se descarga en grupos de 12 con `join_all` (el semáforo del cliente mantiene la concurrencia real en 6). `ScryCard::print_url(face)` elige el PNG (745x1040) cuando existe y, si no, `large`; el origen se registra como `ImageOrigin::ScryfallPng` o `ScryfallLarge`. Una carta de doble cara (`is_dfc`: sin `image_uris` de nivel superior y dos caras con imagen) descarga también la cara 1 y pasa a ser `BackSpec::Dfc`. Fase de progreso `Images`.
6. **Ensamblado**, en el orden de la lista. Cada copia es una `DeckCard` nueva (UUID nuevo, `CardSource::Scryfall { scryfall_id }`, `CardMeta` de `meta_of`). La sección de la línea fija `mark`: `Sideboard` -> `Sideboard`, `Maybeboard` -> `Optional` (véase [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo)). Una petición que Scryfall no encontró se prueba en Cockatrice por nombre (`external_by_name`); si sigue sin aparecer queda como `Unresolved { line_no, name, reason: NotFound }`. Una petición descartada por la política queda como `Unresolved ... NoImage`. Siguen las fichas y después las fichas de otras fuentes que crean las cartas del mazo (`externals_created_by`, sin duplicados por nombre respecto a las fichas de Scryfall).

### Cancelación, eventos, estado de ocupado

`resolve_decklist` devuelve un `job_id` de inmediato y se ejecuta en el runtime asíncrono de Tauri. El progreso sale por el evento `resolve://progress` (`ResolveProgressEvent { jobId, progress: { phase, done, total } }`, fases `lookup`, `language`, `tokens`, `images`) y el final por `resolve://done` (`ResolveDoneEvent { jobId, result, error }`). `state.jobs` (`src-tauri/src/jobs.rs`) reparte ids y un indicador de cancelación `AtomicBool`; `job_cancel(jobId)` lo activa y el resolvedor lo comprueba entre lotes (`check` -> `ErrorCode::Cancelled`, en cuyo caso no se devuelve ninguna carta). El comando mantiene un guard de `state.start_job()`, que hace que el actualizador automático se niegue a ejecutarse (`Busy`) mientras haya un trabajo en marcha.

El frontend usa `runJob` (`src/lib/jobs.ts`), que **escucha antes de lanzar** (un trabajo corto puede terminar antes de que `invoke` devuelva su id) y almacena en un búfer los eventos tempranos. `resolveDecklist()` en `src/features/decklist/actions.ts` construye las opciones a partir del store de la interfaz (`lang`, `imagePolicy`, `addTokens`), muestra las etiquetas de fase a partir de los eventos de progreso y trata `Cancelled` como «no ha cambiado nada». «Reaplicar idioma» (`reapplyLanguage`) construye un `ParsedDecklist` sintético con una línea por cada carta de Scryfall no bloqueada (nombre + su set y número actuales) y llama al mismo flujo con `addTokens: false`; después cambia imágenes y metadatos conservando el id, las ediciones, el bloqueo y lo propio de cada carta (`applyReapplied` en `src/lib/cards.ts`).

## Variantes e impresiones

- `card_prints(name, lang, highres_only)` -> `Vec<CardSummary>`: todas las impresiones de un nombre exacto (hasta 175), usado por el selector de variantes (`variant-dialog.tsx`) y por «Añadir carta» en su modo de nombre exacto (`search(text, exact = true)` en `add-card-dialog.tsx`; en otro caso llama a `card_search`). `lang: null` significa cualquier idioma.
- `card_fetch(scryfall_id)` -> `DeckCard` (`fetch_card`): obtiene una impresión, la guarda en la caché, descarga su PNG (y la cara trasera) y devuelve una carta con origen `Token` si su `layout` es `token`/`double_faced_token`, y `Scryfall` en otro caso. Quien llama la inserta o la usa para sustituir la imagen de otra carta.
- `CardSummary` es la fila ligera para las rejillas: ids, nombres, set, número, una *huella* de miniatura (no una URL), `highres`, `image_status`, `is_dfc`, `type_line` y `source` para las cartas que no son de Scryfall. Miniaturas: `summarize()` registra cada URL de imagen bajo un SHA-256 de la URL en `AppState.thumbnails` (se vacía al pasar de 5 000 entradas) y la vista web pide `tapimg://.../t/<fingerprint>`; el manejador del protocolo (`src-tauri/src/protocol.rs`) resuelve la huella, descarga (con el cliente de Scryfall para `https://cards.scryfall.io/`, y en otro caso con `ExternalFetcher`, que tiene lista de permitidos) y guarda en caché el derivado. Véase [Vista previa en vivo](Vista-previa-en-vivo).
- `sets_list` y `set_cards(code, type_filter)` alimentan el [Explorador de sets](Explorador-de-sets).
- `commands/search.rs` (`search_cards_page`, `search_card_details`, `search_card_rulings`) alimenta [Búsqueda de cartas](Búsqueda-de-cartas). Usa `Scryfall::search_page` (una página de `/cards/search`, sin recordarla en `search_cache` porque la pantalla ya guarda las que tiene) y `Scryfall::rulings` (`/cards/{id}/rulings`).

## Detección de fichas (`auto_tokens.rs`)

Se usa dos veces: «añadir fichas» al resolver, y «Detectar fichas» sobre un mazo existente (`deck_tokens_detect`, interfaz en `src/features/decklist/tokens-dialog.tsx`).

- Las fichas figuran en las entradas `all_parts` de una carta con `component == "token"` (excluyendo la propia carta).
- **Por qué solo impresiones en inglés:** Scryfall ofrece `all_parts` completo solo en la impresión en inglés; las impresiones traducidas no lo tienen o lo tienen parcial. Así que, para cada carta que no esté en inglés, `tokens_of` obtiene primero su carta en inglés por nombre (de la cara frontal) mediante `/cards/collection` y lee allí las partes. Si no se encuentra la carta en inglés, se siguen usando las partes de la propia carta traducida.
- Después se piden los ids de las fichas en lotes de 75 por id. Dos fichas cuentan como la misma si su `token_key` coincide: el oracle id, o `name|type_line|power/toughness` cuando no hay, de modo que la misma ficha de distintos sets de fichas aparece una sola vez. Cada resultado recuerda qué carta la creó (`created_by`).
- `missing_from_deck(api, deck, from_cache, cancelled)` quita además las fichas que el mazo ya tiene: el mismo id, la misma ficha de otro set o una ficha con el mismo nombre (también una carta propia con ese nombre). Las cartas salen de la caché local cuando es posible y de Scryfall en otro caso. Después `deck_tokens_detect` añade también las fichas de Cockatrice que crean las cartas del mazo. Solo *propone* (`SuggestedToken { card, created_by }`); el diálogo añade las elegidas con `card_fetch`.

## Catálogo de nombres (`names.rs`)

Un índice local de todos los nombres de carta (unos 30 000 nombres en inglés de `/catalog/card-names`) y de todos los códigos de set (`/sets`), usado para reconocer el texto leído por OCR sin llamadas de red.

- Ficheros en `app_cache_dir`: `scryfall-card-names.json`, `scryfall-set-codes.json`. Se renuevan cuando tienen más de 7 días; si la descarga falla se usa la copia vieja; la caché puede borrarse sin perder nada. Se cargan una vez por sesión en `OnceCell`s (un fallo no se recuerda, así que se reintenta la próxima vez).
- `NameIndex` mantiene dos mapas con clave `normalize(name)` (minúsculas, sin acentos ni puntuación): `exact_names` y `folded_names`, donde se pliegan las letras que el OCR confunde (`l`, `1`, `|` -> `i`; `0` -> `o`; `fold`). Los nombres de cartas de doble cara se indexan enteros y por cada cara.
- Búsquedas: `exact_name(line)`, `at_start(line)` (el nombre más largo con el que empieza la línea, de dos palabras o más para que «Island of the dead» no sea «Island») y `similarity(line)` (la mejor coincidencia aproximada con similitud >= 0,85, recorriendo todo el catálogo y saltándose los candidatos cuya longitud difiere en más de un 15 %; es lenta, así que se usa para un puñado de líneas).
- Consumidores: `commands/identify.rs` y `originals.rs` (véase [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)).

## Modos de fallo y códigos de error

| Condición | Código | Dónde |
|---|---|---|
| Sin conexión, DNS, TLS, cortafuegos, proxy | `Network` (`reason: connection`, `detail`) | cualquier llamada |
| Tiempo de espera | `Network` (`reason: timeout`, `detail`) | cualquier llamada |
| Cuerpo que no se puede leer ni decodificar | `Network` (`reason: response`, `detail`) | cualquier llamada |
| 401/403 (reto de Cloudflare, VPN, red bloqueada) | `Network` (`reason: refused`, `status`) | `send` |
| 429 tras 3 reintentos (endpoints de búsqueda y colección: al momento, y 60 s sin llamarlos) | `RateLimited` | `send` |
| Otro no 2xx que no sea 404 (p. ej. 400 por una consulta incorrecta) | `Network` (`reason: status`, `status`) | `send` |
| Id de carta no encontrado | `NotFound` (`card`) | `card_fetch`, `card_link` |
| Trabajo cancelado | `Cancelled` | `resolve` |
| Falla la escritura en la base de datos | `Db` | `cache::save` |
| Fallos por línea durante la resolución | no es un error: entradas `Unresolved` en `ResolveResult` | `resolve` |

Todo `resolve` devuelve `Err` (y ninguna carta) si falla una petición de colección o una descarga de imagen; solo hay resultados parciales para los fallos a nivel de nombre.

## Tests

- `src-tauri/src/scryfall/resolve.rs` (`mod tests`, con la API falsa `Fake`): lista de cuatro cartas, marcas de banquillo, doble cara frontal/trasera, idioma de reserva, la política de alta resolución cambiando de impresión, fichas desde la impresión en inglés, fichas añadidas una sola vez, cancelación, más de 75 líneas en lotes, el progreso se completa, nombre en otro idioma mediante fuentes de reserva, reservas de Cockatrice.
- `src-tauri/src/scryfall/{rate,search_cache,cache,tokens,names,auto_tokens,models}.rs`: tiempos del limitador (reloj en pausa), expulsión y caducidad de la caché, ida y vuelta de la caché, tabla de tipos de ficha, índice de nombres aproximado/exacto, deduplicación de fichas, parseo de modelos (fixture `fixtures/dusk-dawn-es.json`).
- `src-tauri/src/commands/cards.rs` (`mod tests`): constructores de consultas, registro de miniaturas, `fetch_card` para normal/DFC/ficha/sin imagen/ausente.
- Los tests en vivo contra la API real están marcados `#[ignore]` (por ejemplo `scryfall_live` en `client.rs`).

## Por dónde empezar para ampliarlo

- Un endpoint nuevo de Scryfall: añádelo a `Scryfall` (usa `self.json(...)` para que se apliquen el límite de ritmo y los reintentos); si el resolvedor o los tests lo necesitan, añádelo a `CardApi` y a los falsos (`Fake` en `resolve.rs`, `Api` en los tests de `commands/cards.rs`, `Offline` en `commands/stats.rs`).
- Un paso nuevo del flujo: respeta la regla «emparejar por identidad, nunca por posición», informa del progreso con una `ResolvePhase` y llama a `check(cancelled)` entre lotes de red.
- Campos de carta nuevos: añádelos a `ScryCard` como `Option` (para que el JSON antiguo de la caché siga deserializándose) y decide si hay que volver a pedir las filas viejas.

## Véase también

- [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo), [Fuentes externas](Fuentes-externas), [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)
- [Añadir carta y variantes](Añadir-carta-y-variantes) - los diálogos que usan la búsqueda, las impresiones y el autocompletado.
- [Almacenamiento y blobs](Almacenamiento-y-blobs) - dónde viven las imágenes descargadas y `scryfall_cards`.
- [Estadísticas](Estadísticas) - consumidor de la caché de cartas; los precios solo se renuevan con «Actualizar precios».
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust)
