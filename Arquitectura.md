# Arquitectura

[English](Architecture) · **Español**

Tapete es una aplicación Tauri 2, para escritorio y Android: un frontend React/TypeScript que solo pinta pantallas y guarda el estado de pantalla, un crate de la app (`tapete`) que se encarga de la E/S (SQLite, disco, red, Tauri) y un crate puro (`tapete-core`) que se encarga de todo cálculo determinista (parseo, geometría de página, procesado de imagen, PDF, estadísticas, motor de diseño de cartas). Esta página es la vista de todo el sistema; cada caja enlaza a la página que profundiza en ella.

## Las tres capas

| Capa | Dónde | Se encarga de | No debe |
|---|---|---|---|
| Frontend React | `src/` | Pintado, estado de pantalla (stores de Zustand), i18n, temas | Calcular geometría, hablar con la red, llamar a `invoke` directamente |
| Crate de la app `tapete` (lib `tapete_lib`) | `src-tauri/src/` | Cableado de Tauri, comandos, biblioteca SQLite, almacén de blobs, Scryfall y otras fuentes, cachés, trabajos, protocolo `tapimg://`, actualizador | Contener lógica pura que podría probarse sin Tauri |
| Crate core `tapete-core` | `src-tauri/crates/tapete-core/src/` | `model`, `decklist`, `layout`, `imaging`, `pdf`, `stats`, `design` (motor del diseñador de cartas), `paper`, `units` | Conocer Tauri, la red, la base de datos ni `AppError` |
| Crate del motor de la mesa `table_engine` | `src-tauri/crates/table_engine/src/` | La mesa de juego: modelo, catálogo de acciones, azar determinista, visibilidad, deshacer y repetición (véase [Motor de la mesa](Motor-de-la-mesa)) | Lo mismo que `tapete-core`, y además reloj o azar de fuera |
| Servidor de amigos de Tapete (proyecto aparte) | No está en este repositorio; se le habla por HTTPS desde `src-tauri/src/friends/` | Claves públicas, amistades, mensajes cifrados de extremo a extremo e invitaciones a partidas que no puede leer (ver [Amigos y mensajes](Amigos-y-mensajes)) | Llevar u organizar la partida: las partidas son P2P entre las apps con el código directo (ver [Juego en línea](Juego-en-línea)) |

Los crates de Rust son miembros de un mismo workspace de Cargo declarado en `src-tauri/Cargo.toml` (`members = [".", "crates/tapete-core", "crates/table_engine", "plugins/android-extra"]`). `tapete-core` tiene sus propios enums de error (`LayoutError`, `ImagingError`, `PdfError`, `ProbeError`, `DesignError`, `PackError`, `LineError`) y la app los convierte a `AppError` con implementaciones de `From` (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)).

```mermaid
flowchart TB
    subgraph WV["WebView (React 19, sin red)"]
        UI["features/* (decklist, preview, export, variants, library, disenar, ...)"]
        ST["stores/* (deck-store, plan-store, ui-store, job-store, update-store, editing-store)"]
        IPC["lib/ipc.ts: call() y on()"]
        IMG["lib/image-url.ts: URLs tapimg://"]
        UI --> ST
        UI --> IPC
        UI --> IMG
    end

    subgraph APP["Crate de la app tapete (src-tauri/src)"]
        LIB["lib.rs: run(), plugins, setup, generate_handler!"]
        CMD["commands/*.rs (237 comandos)"]
        PROTO["protocol.rs + render.rs (tapimg://)"]
        STATE["state.rs: AppState"]
        STORE["store/*: Db (SQLite), BlobStore, settings, presets"]
        SCRY["scryfall/*: client, cache, resolve, names"]
        SRC["sources/*: lista permitida ExternalFetcher, Cockatrice, MTGJSON, MTG.io"]
        DIS["design/*: capa de app del diseñador"]
        MISC["package.rs, ocr.rs, originals.rs, themes.rs, updater.rs, library.rs"]
        LIB --> CMD
        LIB --> PROTO
        CMD --> STATE
        PROTO --> STATE
        STATE --> STORE
        STATE --> SCRY
        STATE --> SRC
        STATE --> DIS
    end

    subgraph CORE["Crate core tapete-core (puro)"]
        MODEL["model, units, paper"]
        DL["decklist"]
        LAY["layout: PagePlan"]
        IM["imaging"]
        PDF["pdf"]
        STA["stats"]
        DSN["design: motor"]
    end

    IPC -- "invoke / eventos" --> CMD
    IMG -- "GET tapimg://localhost/..." --> PROTO
    CMD --> CORE
    PROTO --> CORE
    SCRY -- HTTPS --> NET1["api.scryfall.com, cards.scryfall.io"]
    SRC -- "HTTPS, solo lista permitida" --> NET2["Cockatrice, MTGJSON, MTG.io, tweakcn, GitHub"]
    STORE --> DISK1[("app_data_dir")]
    PROTO --> DISK2[("app_cache_dir")]
```

## Reglas de arquitectura y su razón

Vienen de `CLAUDE.md`; cada una es un invariante que la revisión de código y el CI hacen cumplir o del que depende la organización del código.

| Decisión | Motivo | Dónde se ve |
|---|---|---|
| Todo lo pesado vive en Rust: parseo de la lista, Scryfall, descargas, cachés, geometría de página, procesado de imagen, PDF, estadísticas. React solo pinta y guarda el estado de pantalla. | Una sola implementación, probable con `cargo test`, y el WebView nunca se bloquea con trabajo de CPU ni toca la red. | Módulos de `tapete-core`; `src/lib/ipc.ts` como único puente |
| Una sola geometría para pantalla y papel. `PagePlan` (milímetros) lo calcula una vez `tapete_core::layout::plan` y lo consumen tanto la vista previa como el compositor del PDF. La pantalla nunca recalcula posiciones. | Lo que ves es lo que se imprime. Una segunda implementación de la maquetación acabaría divergiendo. | `commands/layout.rs` → `compute_page_plan`; `stores/plan-store.ts` → `usePlan`; `commands/export.rs` → `export_pdf` llama a `plan(deck)`; doc de `tapete-core/src/pdf/mod.rs`: «Este módulo no calcula posiciones: dibuja el `PagePlan`» |
| Una sola canalización de imagen para pantalla y papel. Las miniaturas y las imágenes del PDF pasan por el mismo `render()` con un `RenderSpec`. | El mismo motivo; fidelidad de la vista previa. | `src-tauri/src/render.rs` → `thumbnail_spec`, `slot_spec`; `tapete-core/src/imaging/pipeline.rs` |
| Las imágenes de los mazos viven en el almacén de blobs (`app_data_dir/blobs/`, direccionado por SHA-256), nunca en la caché. La caché (`app_cache_dir/renders/`) solo guarda derivados y se puede borrar sin perder nada. | Los mazos dependen de sus imágenes; el sistema operativo puede vaciar las cachés. `cache_clear` nunca debe perder datos del usuario. | `store/blobs.rs` → `BlobStore`; `render.rs` → `AppState::renders_dir`; `commands/library.rs` → `cache_clear` (un test comprueba que `renders` está bajo `paths.cache` y no bajo `paths.data`) |
| La vista previa desmonta las imágenes de las páginas que no se ven (IntersectionObserver cuyo `root` es el viewport del `ScrollArea`). | Solo las cartas visibles las renderiza Rust y las retiene WebKit. El documento en sí nunca hace scroll, así que un observer con raíz en el documento consideraría visible todo. | `src/features/preview/visibility.tsx` → `useVisible`, `ScrollRootContext` |
| `tapete-core` es puro: sin Tauri, sin red, sin base de datos. | Tests rápidos (`cargo test -p tapete-core`), límite claro. | Comentario de doc de `tapete-core/src/lib.rs`; `Cargo.toml` del crate (sin `tauri`, `reqwest` ni `rusqlite`) |
| `lib.rs` solo arranca y registra; cada área tiene su `commands/<área>.rs`. | El `lib.rs` de un proyecto anterior creció hasta unas 12k líneas; el fichero se mantiene pequeño a propósito. | `src-tauri/src/lib.rs` (unas 200 líneas, su comentario de doc lo dice) |
| Los comandos devuelven `Result<T, AppError>` (`{ code, params }`); la pantalla traduce con `useLang().message(e)`. Rust nunca escribe prosa para el usuario. | El idioma puede cambiar sin tocar Rust; un solo sitio para los textos. | `src-tauri/src/error.rs`; `src/lib/errors.ts` |
| Los tipos compartidos vienen de Rust: `#[derive(TS)] #[ts(export)]` y `pnpm bindings` escriben `src/bindings/`. No se editan a mano. | Es imposible que el desfase de tipos entre frontend y backend llegue sin que se note. | `.cargo/config.toml` define `TS_RS_EXPORT_DIR` |
| La pantalla habla con Rust solo por `call()` de `src/lib/ipc.ts`. | La interfaz `Commands` hace que el compilador compruebe los nombres de comando y los tipos de argumentos y resultado. | `src/lib/ipc.ts` |
| El WebView nunca sale a internet; toda la red la hace Rust. La única excepción es la galería de la comunidad de tweakcn, que se ve en un iframe del diálogo de temas (`frame-src https://tweakcn.com` en la CSP); el tema se sigue bajando por Rust. | Un único sitio para limitar la frecuencia, las listas permitidas, la redacción y el registro; CSP estricta. | CSP de `tauri.conf.json` (`connect-src` es solo `ipc:`); `scryfall/client.rs`; `sources::ExternalFetcher` |
| El TLS se configura en un solo fichero, `src-tauri/src/tls.rs`: ningún otro fichero construye un cliente HTTP, un verificador de `rustls` ni la configuración de certificados de iroh (lo comprueba un test). | Escritorio usa el verificador del sistema; Android incrusta las raíces de Mozilla, porque el del sistema entra en pánico allí sin su parte de Kotlin. | `tls.rs`, [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| Todo comando que lee o escribe un fichero que elige la persona pasa por `src-tauri/src/file_access.rs`, nunca `std::fs` sobre una ruta de diálogo. | En Android un diálogo da un `content://`, no una ruta; una sola puerta mantiene intacto el escritorio y hace que funcione el móvil. | `file_access.rs`, [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| Lo que solo hace Android (compartir, instalar un APK, banderas de pantalla, bloqueo de multicast, nombres de `content://`) vive en un plugin propio de Kotlin, `src-tauri/plugins/android-extra/`, y solo se llama desde Rust por `android.rs`. | La pantalla sigue hablando solo con Rust; en escritorio esas llamadas no hacen nada o dan `Unsupported`. | `android.rs`, [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| Un nodo de iroh por instalación, para la partida y para pasar decks. | Dos nodos serían dos identidades, dos juegos de conexiones a relés y dos bucles de `accept` peleándose por las mismas conexiones; el protocolo de decks (`tapete/deck/1`) es un ALPN más en el nodo de la mesa (`tapete/table/1`). | `net/node.rs`, `transfer/`, [Pasar decks](Pasar-decks) |
| Todo lo que no es Scryfall se descarga por `sources::ExternalFetcher`: lista permitida cerrada de sitio y ruta, cada redirección se vuelve a comprobar, topes de tamaño, imágenes siempre decodificadas y recodificadas. | Limita el radio de daño de un sitio de terceros comprometido o cambiado. | [Fuentes externas](Fuentes-externas) |
| Los cambios al árbol del mantenedor llegan como ediciones sin commit; el flujo en la nube nunca hace push. | Regla de proceso, no de código. | Véanse [Convenciones](Convenciones) y [Tests y CI](Tests-y-CI) |

## La capa móvil

Un solo código sirve a escritorio, tableta y móvil; el móvil no es una segunda app. Qué cambia y dónde:

```mermaid
flowchart LR
    subgraph SCREEN["Pantalla (una sola app React)"]
        FMT["lib/form-factor.ts: tamaño (desktop, tableta, móvil) + tacto"]
        COMP["components: Sheet, AdaptiveDialog, touch-help, long-press..."]
        PL["lib/platform.ts: ¿es un móvil?"]
    end
    subgraph RUST["Crate de la app"]
        CMD["commands/*"]
        FI["file_access.rs"]
        AN["android.rs"]
        TLS["tls.rs"]
        CI["lifecycle.rs"]
        PA["transfer/ (comparte el nodo de iroh de la mesa)"]
    end
    KT["plugins/android-extra (Kotlin)"]
    SCREEN -- "call()" --> CMD
    CMD --> FI
    CMD --> AN --> KT
    CI -- "lifecycle://pause / resume" --> SCREEN
```

- **Una interfaz que cambia por formato**, nunca pantallas aparte: el hook `useFormFactor()` decide escritorio, tableta o móvil por el ancho de la ventana en píxeles CSS (dp en Android) y por si el dispositivo es táctil, y pone atributos en `<html>`; los componentes se adaptan (diálogos a pantalla completa en el móvil, hojas, pulsación larga en vez de clic derecho). El escritorio no cambia. Véanse [Móvil](Móvil) y [Arquitectura del frontend](Arquitectura-del-frontend).
- **Rust sigue haciendo todo lo pesado.** Un móvil ejecuta el mismo código de parseo, renderizado, PDF y red; lo propio del móvil es solo la capa de arriba (acceso a ficheros, ciclo de vida, TLS, el plugin de Kotlin).
- **En el móvil no hay «cerrar».** Android puede congelar o matar el proceso después de que la app salga de la pantalla, así que `lifecycle.rs` guarda al pasar a segundo plano y reconecta al volver.
- **Un nodo, varios protocolos.** Jugar en línea y pasar decks usan el mismo endpoint de iroh, distinguidos por ALPN; solo corre un bucle de `accept` a la vez, y `transfer::yield_node` entrega el nodo a quien le toca.

## Límites de proceso

Hay un único proceso del sistema operativo (la app de Tauri) con tres contextos de ejecución:

1. **Proceso principal de Rust.** Bucle de eventos de Tauri, manejadores de plugins, `AppState`. Las funciones `#[tauri::command]` síncronas se ejecutan en el lado de Tauri; los comandos `async` se ejecutan en el runtime asíncrono de Tauri (tokio). El trabajo largo se pasa a `tauri::async_runtime::spawn` (trabajos limitados por red: `resolve_decklist`, `identify_batch`) o a `spawn_blocking` (limitados por CPU: `export_pdf`). Dentro de un trabajo, los pools de hilos de rayon hacen el trabajo en paralelo por imagen (la exportación a PDF construye su propio pool de como mucho 8 hilos en `commands/export.rs` → `export_pdf`).
2. **El WebView** (WebKitGTK en Linux, WebView2 en Windows, WKWebView en macOS). Carga `dist/` (o el servidor de desarrollo de Vite en el puerto 1520). Su CSP prohíbe cualquier red salvo IPC (`connect-src: ipc: http://ipc.localhost`). Las imágenes vienen del esquema propio `tapimg:`.
3. **Hilos y pools de trabajo** dentro de Rust (rayon, `spawn_blocking`, el semáforo `renders` que limita los renders de miniaturas simultáneos al número de núcleos, `AppState.renders`).

El WebView y Rust se comunican exactamente por tres canales:

| Canal | Dirección | Mecanismo | Página |
|---|---|---|---|
| Comandos | WebView a Rust, petición/respuesta | `invoke` envuelto por `call()` | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| Eventos | Rust al WebView, sin esperar respuesta | `app.emit("<job>://progress" \| "<job>://done", payload)` escuchado por `on()` | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| Protocolo de imagen | WebView a Rust, GET | `tapimg://` (`http://tapimg.localhost/` en Windows), servido por `protocol.rs` | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |

## Flujo de punta a punta: pegar la lista, resolver, planificar, vista previa, exportar

```mermaid
sequenceDiagram
    actor U as Usuario
    participant P as Panel de la lista (actions.ts)
    participant IPC as ipc.ts call/on
    participant R as Comandos de Rust
    participant SC as Cliente de Scryfall + BlobStore
    participant DS as deck-store
    participant PS as plan-store
    participant PC as tapete-core
    participant PV as Vista previa (slot-view.tsx)
    participant PR as protocolo tapimg

    U->>P: pega la lista, pulsa Cargar
    P->>IPC: call parse_decklist {text}
    IPC->>R: invoke
    R->>PC: decklist::parse
    PC-->>P: ParsedDecklist
    P->>IPC: runJob(resolve://progress, resolve://done)
    IPC->>R: call resolve_decklist {list, options}
    R-->>P: jobId (de inmediato)
    R->>SC: lotes de /cards/collection, idioma, fichas
    SC->>SC: imágenes a blobs/ (SHA-256)
    R-->>P: evento resolve://progress {jobId, progress}
    R-->>P: evento resolve://done {jobId, result, error}
    P->>DS: apply(cards)  (entry de historial, version++)
    DS->>PS: se dispara la suscripción (100 ms de espera)
    PS->>IPC: call compute_page_plan {deck}
    IPC->>R: invoke
    R->>PC: layout::plan(deck)
    PC-->>PS: PagePlan (mm)
    PS-->>PV: páginas y casillas
    PV->>PV: useVisible(page) true
    PV->>PR: GET tapimg://localhost/r/{blob}/{params}/{width}
    PR->>PC: imaging::pipeline::render (en caché en app_cache_dir/renders)
    PR-->>PV: JPEG
    DS->>IPC: call deck_save (800 ms tras el último cambio)
    U->>P: Exportar PDF, elige una ruta (plugin dialog)
    P->>IPC: runJob(export://progress, export://done)
    IPC->>R: call export_pdf {deck snapshot, path}
    R-->>P: jobId
    R->>PC: layout::plan, renderiza cada imagen distinta (rayon), pdf::compose
    R-->>P: export://progress {phase: prepare / compose / write}
    R-->>P: export://done {jobId, result, error}
```

Puntos clave que se ven en el diagrama:

- `resolve_decklist` y `export_pdf` devuelven un `jobId` al instante y terminan por evento; el frontend escucha antes de lanzar (`src/lib/jobs.ts` → `runJob`) para que un trabajo rápido no pueda terminar sin que nadie lo vea.
- La exportación envía la instantánea del mazo que hay en el store, no la que hay en SQLite, porque el autoguardado puede ir hasta 800 ms por detrás (`src/features/export/actions.ts` → `exportTo`).
- La vista previa y el PDF ejecutan el mismo `render()`; la vista previa pide un ancho de `WIDTHS = [146, 244, 488, 672, 745, 1000]`, el PDF pide los PPP de la calidad elegida.

Páginas más detalladas: [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo), [Integración con Scryfall](Integración-con-Scryfall), [Motor de maquetación](Motor-de-maquetación), [Vista previa en vivo](Vista-previa-en-vivo), [Imagen y PDF](Imagen-y-PDF), [Exportación](Exportación).

## Ubicación de los datos

La app pide a Tauri los directorios en el `setup` de `lib.rs` y los guarda en `state::Paths { data, cache }`; el directorio de registros viene de `app_log_dir()`.

| Ubicación | Contenido | Origen | ¿Se puede borrar sin perder datos? |
|---|---|---|---|
| `app_data_dir/library.db` | SQLite (WAL): `decks`, `deck_cards`, `blobs`, `blob_refs`, `presets`, `app_settings`, `scryfall_cards`, `tags`, `deck_tags`, `deck_game_lists`, `games`, `game_decks`, `game_images`, `deck_lineage`, `friend_messages`, `friend_keys`, `friend_aliases`, `scryfall_price_basis`, `deck_combos`, `deck_dismissed_combos`, `deck_missing_cards`; migraciones `0001`–`0017` en `src-tauri/src/store/migrations/` (la `0013` renombra las tablas, columnas y valores guardados que la 4.1 escribía en español, y una base de datos anterior se copia antes a `library.db.before-v13`; la `0014` renombra las claves de los ajustes guardados) | `state.rs` → `AppState::open`, `store/db.rs` → `Db` | No |
| `app_data_dir/blobs/<2 hex>/<sha256>.<ext>` | Todas las imágenes que usa un mazo (PNG de Scryfall, subidas, generadas, diseñadas) | `store/blobs.rs` → `BlobStore` | No |
| `app_data_dir/fonts/`, `frames/`, `symbols/` | Recursos del diseñador: letras importadas, packs de marcos (incluidos los packs descargados y los marcos «Original»), símbolos de maná | `design/resources.rs` → `DesignResources` | Se pueden volver a descargar, pero se pierden las importaciones del usuario |
| `app_data_dir/cjk-fonts/` | Noto Sans JP/KR/SC/TC (`<código>.ttf`) y su licencia OFL, bajadas la primera vez que un deck usa el japonés, el coreano o el chino como idioma de diseño | `design/cjk_fonts.rs`, las lee `design/resources.rs` | Sí (se vuelven a bajar y se comprueba su SHA-256) |
| `app_data_dir/models/` | Modelos de OCR, descargados la primera vez que se usa el OCR | `ocr.rs` | Sí (se vuelven a descargar) |
| `app_data_dir/themes/` | Temas de tweakcn instalados (`<id>.json`) y sus letras (`fonts/<hash>.woff2`) | `themes.rs` | Se desinstalan los temas |
| `app_data_dir/games/current.json.gz`, `games/images/` | La partida en curso de la mesa de juego; copias de las imágenes propias que pintan las repeticiones del historial | `table/saved_game.rs`, `table/images.rs` ([Mesa de juego](Mesa-de-juego)) | Se pierde la partida en curso; las repeticiones del historial pierden esas imágenes |
| `app_data_dir/icons/chosen.json`; `app_cache_dir/iconos/` | Iconos de Iconify elegidos por la persona (guardados para verlos sin red); el catálogo del selector, renovado cada semana | `icons.rs` ([Iconos](Iconos)) | La caché sí; los elegidos vuelven a necesitar la red |
| `app_cache_dir/fichero/<uuid>/` | Copias de los ficheros que la persona eligió en Android (un `content://` leído como fichero) y de los ficheros escritos antes de copiarlos a su destino o compartirlos; se barren pasado un día | `file_access.rs` | Sí |
| `app_cache_dir/actualizacion/` | El paquete de actualización de Android una vez bajado | `updater.rs` | Sí |
| `app_cache_dir/renders/` | JPEG de miniaturas con clave `RenderSpec::key()`; `t/` miniaturas de resultados de búsqueda; `b/` ilustración reducida | `render.rs`, `protocol.rs`, `design/preview.rs` | Sí (`cache_clear`) |
| `app_cache_dir/scryfall-card-names.json`, `scryfall-set-codes.json` | Catálogos de nombres y de códigos de set de Scryfall, renovados cada semana | `scryfall/names.rs` | Sí |
| `app_cache_dir/cockatrice-tokens.xml`; `app_cache_dir/mtgjson/nombres.sqlite` | Catálogo de fichas y el índice de nombres en varios idiomas | `sources/cockatrice.rs`, `sources/mtgjson.rs` | Sí |
| `app_log_dir/tapete.log` | Una línea por petición a Scryfall (método, host, ruta, estado) | `logging.rs`, `scryfall/client.rs` | Sí |
| Almacenamiento del navegador (`localStorage`) | Clave del idioma de la interfaz `tapete.lang`, otras comodidades por espectador | `src/components/language-provider.tsx` | Sí |

Las carpetas y ficheros de `app_data_dir` tenían en la 4.1 nombres en español; `data_folders.rs` los mueve a estos nombres al arrancar y sigue usando el nombre antiguo mientras un movimiento no haya salido (véase [Almacenamiento y blobs](Almacenamiento-y-blobs)). Las carpetas de caché conservan sus nombres.

Obsérvese que la caché de datos de cartas de Scryfall **no** está en `app_cache_dir`: es la tabla `scryfall_cards` dentro de `library.db` (`scryfall/cache.rs`, TTL de una semana), de modo que las estadísticas y la biblioteca funcionan sin conexión. Como `cache_clear` solo vacía `renders/`, esa tabla sobrevive.

Véase [Almacenamiento y blobs](Almacenamiento-y-blobs) para las tablas y la recolección de basura.

## Pila tecnológica

Las versiones son los rangos declarados en los manifiestos; donde importa se indican las versiones resueltas de `src-tauri/Cargo.lock`.

| Área | Tecnología | Declarada | Resuelta / nota |
|---|---|---|---|
| Shell | Tauri | `tauri = "2"` | 2.12.3 |
| Plugins | `tauri-plugin-dialog`, `-opener`, `-updater`, `-window-state` | `"2"` | 2.8.2, 2.7.1, 2.14.0, 2.5.0 (window-state solo en escritorio) |
| Plugins del móvil | `tauri-plugin-fs` (solo Rust, `content://`), `tauri-plugin-barcode-scanner` (QR), el propio `tauri-plugin-android-extra` (Kotlin) | | `-fs` y `-barcode-scanner` `"2"`; Android necesita JDK 21, SDK 37 y NDK 28.2 ([Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)) |
| Red local | `iroh`, `iroh-mdns-address-lookup`, `qrcode` | | Juego en línea, equipos cerca y códigos QR ([Juego en línea](Juego-en-línea), [Pasar decks](Pasar-decks)) |
| Tipos | `ts-rs` | `"12"` | 12.0.1 |
| Base de datos | `rusqlite` con SQLite `bundled` | `"0.40"` | 0.40.2 |
| HTTP | `reqwest` (rustls, sin OpenSSL; el CI comprueba que `cargo tree -i openssl` esté vacío) | `"0.13"` | 0.13.5 |
| Asíncrono | `tokio` (`rt`, `sync`, `time`, `macros`) | `"1"` | 1.53.2 |
| Paralelismo | `rayon` | `"1.12"` | |
| PDF | `krilla` (`raster-images`, `simple-text`) | `"0.8.2"` | 0.8.2 |
| Imágenes | `image`, `fast_image_resize` (Lanczos3, SIMD) | `0.25.10`, `6.1.0` | |
| Renderizado de cartas | `parley` (texto), `tiny-skia`, `resvg`, `skrifa` | `0.12`, `0.12`, `0.48`, `0.44` | 0.12.0, 0.12.0, 0.48.1 |
| OCR | `ocrs` + `rten` | `0.13`, `0.26` | 0.13.1, 0.26.0 |
| Paquetes | `zip` (solo deflate) para `.tapdeck` | `"9"` | |
| Registro | `tracing`, `tracing-subscriber` (fmt) | `0.1`, `0.3` | |
| Edición de Rust / MSRV | 2021, `rust-version = "1.92"` | | |
| Frontend | React, React DOM | `^19.1.0` | |
| Estado | Zustand | `^5.0.15` | |
| Kit de UI | Radix UI (`radix-ui ^1.5.0`), `lucide-react ^1.17.0` (solo en `components/ui/`), `@iconify/utils` + `@iconify/json` (véase [Iconos](Iconos)), `sonner ^2.0.7`, `react-resizable-panels ^4.11.2`, `@dnd-kit/core ^6.3.1`, `emoji-mart 5.6.0` + `@emoji-mart/data 1.2.1` (el selector de emojis del chat, véase [Mesa de juego](Mesa-de-juego)) | | |
| Estilos | Tailwind CSS 4 (`@tailwindcss/vite`), `tw-animate-css` | `^4.3.0` | |
| Compilación | Vite `^7.3.6`, TypeScript `~5.8.3` | | |
| Tests / lint | Vitest `^5.0.1` (happy-dom), Biome `2.4.13`, knip `^6.34.0` | | |
| Gestor de paquetes | pnpm `12.14.0` (`packageManager`), `minimumReleaseAge: 1440` en `pnpm-workspace.yaml` | | |
| Node | `>=22` | | |

## Cómo se reparten las piezas en las páginas del wiki

| Asunto | Página |
|---|---|
| Puente, comandos, errores, bindings, trabajos | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `lib.rs`, `AppState`, `tapimg://`, `render.rs`, capabilities, ventana, CSP | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `Deck`, `DeckCard`, `PrintSettings` y compañía | [Modelo del mazo](Modelo-del-mazo) |
| SQLite, almacén de blobs, GC | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| Ficheros `.tapdeck` | [Formato del paquete de mazo](Formato-del-paquete-de-mazo) |
| Parseo de la lista pegada | [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo) |
| Cliente de Scryfall, caché, resolución | [Integración con Scryfall](Integración-con-Scryfall) |
| Cockatrice, MTGJSON, MTG.io, `ExternalFetcher` | [Fuentes externas](Fuentes-externas) |
| OCR y vinculación de cartas propias | [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR) |
| `PagePlan` | [Motor de maquetación](Motor-de-maquetación) |
| Canalización de imagen y PDF | [Imagen y PDF](Imagen-y-PDF) |
| Botón de exportar, presets, calibración | [Exportación](Exportación) |
| Paneles de la vista previa y construcción de URLs `tapimg://` | [Vista previa en vivo](Vista-previa-en-vivo) |
| Diálogo de estadísticas | [Estadísticas](Estadísticas) |
| Diseñador de cartas | [Visión general del diseñador](Visión-general-del-diseñador), [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos), [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador), [Interfaz del diseñador](Interfaz-del-diseñador) |
| Estructura del frontend, stores, i18n, temas, ajustes | [Arquitectura del frontend](Arquitectura-del-frontend), [Stores de estado](Stores-de-estado), [Internacionalización](Internacionalización), [Temas y skins](Temas-y-skins), [Ajustes y shell](Ajustes-y-shell) |
| Los diseños de móvil y tableta, Android, tacto, ciclo de vida | [Móvil](Móvil) |
| Pasar decks entre equipos | [Pasar decks](Pasar-decks) |
| Pantallas de funciones | [Panel de la lista del mazo](Panel-de-la-lista-del-mazo), [Añadir carta y variantes](Añadir-carta-y-variantes), [Explorador de sets](Explorador-de-sets), [Biblioteca de mazos](Biblioteca-de-mazos), [Diálogo Editar carta](Diálogo-Editar-carta) |
| Entorno de desarrollo, CI, releases, convenciones | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo), [Tests y CI](Tests-y-CI), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas), [Convenciones](Convenciones) |

## Por dónde empezar para ampliarlo

- **Una nueva capacidad del backend**: pon la parte pura en `tapete-core` (con su propio enum de error), la parte de E/S en el crate de la app, añade `commands/<área>.rs`, regístralo en el `generate_handler!` de `lib.rs`, añade su firma a `Commands` en `src/lib/ipc.ts` y ejecuta `pnpm bindings`. Lista de comprobación en [IPC y manejo de errores](IPC-y-manejo-de-errores).
- **Un nuevo trabajo largo**: reserva con `state.jobs.register()`, mantén `state.start_job()` durante todo el trabajo, emite `<name>://progress` y `<name>://done`, añade ambos a `Events` en `ipc.ts` y lánzalo desde la pantalla con `runJob`.
- **Una nueva forma de URL de imagen**: amplía `Route` y `parse_route` en `protocol.rs` (con un test de rechazo) y añade un constructor en `src/lib/image-url.ts`.

## Véase también

- [Documentación](Documentación)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Arquitectura del frontend](Arquitectura-del-frontend)
- [Convenciones](Convenciones)
- [Glosario](Glosario)
- [Índice de ficheros](Índice-de-ficheros)
- [Juego en línea](Juego-en-línea)
- [Amigos y mensajes](Amigos-y-mensajes)
- [Móvil](Móvil)
- [Pasar decks](Pasar-decks)
