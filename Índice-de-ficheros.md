# Índice de ficheros

[English](File-Index) · **Español**

Dónde vive cada área del repositorio y qué página de la wiki la documenta. Las listas de ficheros salen del árbol de código fuente; para el comportamiento de cada fichero sigue el enlace de la página.

## Raíz del repositorio

| Ruta | Responsabilidad | Página |
|---|---|---|
| `package.json`, `pnpm-workspace.yaml` | Scripts, dependencias, política de pnpm | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |
| `biome.json`, `knip.json`, `lint-staged.config.mjs`, `.husky/` | Lint, código muerto y hooks de commit | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo), [Tests y CI](Tests-y-CI) |
| `vite.config.ts`, `vitest.config.ts`, `tsconfig*.json` | Configuración de build y de tests | [Arquitectura del frontend](Arquitectura-del-frontend) |
| `.github/workflows/ci.yml`, `release.yml`, `audit.yml` | Puertas del CI, canalización de releases y auditoría semanal de dependencias | [Tests y CI](Tests-y-CI), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `scripts/` | `check-translations.mjs`, `no-native-title.mjs`, `release.mjs`, `release-notes.mjs`, `emoji-noto.mjs`, `bundle-icons.mjs` (escribe `src/lib/icons/bundled.ts`, `pnpm icons`), `printed-types.mjs` (las líneas de tipo impresas por idioma), `app-icon.py` (termina el icono de la app después de `pnpm tauri icon`: primer plano y fondo del icono adaptable de Android, quita `icons/ios/`), `generic-back.py` (reverso genérico de carta), `android-env.sh` (el entorno de Android, para cargar con `source`), `i18n-add.py` (añade cadenas a los 15 diccionarios sin pisarse), `seal-fonts.py` (saca con fontTools los recortes CJK de las letras del sello; se vuelve a pasar si cambia un texto del sello en `ja`/`ko`/`zhs`/`zht`), `no-hover-only.mjs` (`pnpm check:touch`), `__tests__/` (`check-translations.test.mjs`, `release-notes.test.mjs`, `no-hover-only.test.mjs`) | [Tests y CI](Tests-y-CI), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `README.md`, `README.es.md`, `docs/screenshots/` | Presentación para el usuario y capturas | [Guía de usuario](Guía-de-usuario) |
| `docs/frame-packs.md` | El formato de los packs de marcos | [Packs de marcos](Packs-de-marcos) |
| `LICENSE` | Texto completo de la GPL v3 (el proyecto es `GPL-3.0-or-later`) | [Licencia](Licencia) |
| `CLAUDE.md` | Instrucciones del proyecto para el asistente de IA | [Convenciones](Convenciones) |

## Rust: `src-tauri/` (crate de la aplicación)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/state.rs` | Arranque, registro de comandos, `AppState` | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/error.rs`, `src-tauri/src/jobs.rs`, `src-tauri/src/logging.rs` | `AppError`, trabajos largos, registro | [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/protocol.rs`, `src-tauri/src/render.rs` | Protocolo `pbimg://`, miniaturas y caché de renderizado | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Vista previa en vivo](Vista-previa-en-vivo) |
| `src-tauri/src/commands/` (`card_image`, `cards`, `decklist`, `design`, `export`, `file_access`, `folders`, `friends`, `icons`, `identify`, `layout`, `library`, `net`, `recognize`, `search`, `sources`, `stats`, `system`, `table`, `themes`, `transfer`, `updater`) | Comandos de Tauri por área | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `src-tauri/src/store/` (`db`, `decks`, `blobs`, `collections`, `tags`, `game_lists`, `games`, `lineage`, `friends`, `presets`, `settings`, `migrations/0001…0014`) | Persistencia SQLite y almacén de blobs | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| `src-tauri/src/data_folders.rs` | Los nombres de las carpetas y ficheros de `app_data_dir`; mueve los de la 4.1 | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| `src-tauri/src/compat_4_1.rs`, `src-tauri/tests/compat-4.1/` | Tests de que una instalación de la 4.1.1 lo conserva todo y de que lo que envía se sigue leyendo | [Tests y CI](Tests-y-CI) |
| `src-tauri/src/app_icon.rs`, `app_icon/{win,mac}.rs` | El icono de la app con el color del tema (ventana, tema y lanzadores de Linux, accesos de Windows, Dock y paquete de macOS) | [Ajustes y shell](Ajustes-y-shell) |
| `src-tauri/src/package.rs` | Importación/exportación de `.pbdeck` (con las listas para jugar) | [Formato del paquete de mazo](Formato-del-paquete-de-mazo) |
| `src-tauri/src/optimize.rs` | Optimizar las imágenes de los decks en el propio equipo (y el diálogo `src/features/library/free-space-dialog.tsx`) | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| `src-tauri/src/library.rs` | Detalles de los mazos sin conexión para la biblioteca | [Biblioteca de mazos](Biblioteca-de-mazos) |
| `src-tauri/src/scryfall/` (`client`, `rate`, `cache`, `models`, `resolve`, `search_cache`, `tokens`, `auto_tokens`, `names`) | Cliente de Scryfall y resolución | [Integración con Scryfall](Integración-con-Scryfall) |
| `src-tauri/src/archidekt.rs` | Importación de mazos de Archidekt | [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo) |
| `src-tauri/src/sources/` (`mod`, `cockatrice`, `mtgio`, `mtgjson`) | Fuentes externas con lista de permitidos | [Fuentes externas](Fuentes-externas) |
| `src-tauri/src/ocr.rs`, `src-tauri/src/originals.rs`, `src-tauri/src/commands/identify.rs` | OCR e identificación del nombre original | [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR) |
| `src-tauri/src/recognize/` (`mod`, `printing`, `live`), `src-tauri/src/commands/recognize.rs` | Identificar una carta real por una foto: el recorrido, la impresión por el pie o por la ilustración, el escáner en vivo y sus entradas JNI | [Identificar por foto](Identificar-por-foto) |
| `src-tauri/src/design/` (`draft`, `resources`, `paint`, `preview`, `art`, `batch`, `png`, `translation`, `clipboard`, `original`, `downloadable_packs`, `free_fonts`, `language`, `cjk_fonts`) | Lado de aplicación del diseñador (`idioma`: completar un idioma de diseño en un deck; `cjk_fonts`: bajar las letras de japonés, coreano y chino) | [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador), [Packs de marcos](Packs-de-marcos) |
| `src-tauri/src/themes.rs` | Instalación de temas de tweakcn | [Temas y skins](Temas-y-skins) |
| `src-tauri/src/icons.rs`, `src-tauri/src/commands/icons.rs` | Cliente de Iconify del selector de iconos: catálogo, búsqueda, datos de los iconos, elegidos guardados para verlos sin red, limpieza del SVG | [Iconos](Iconos) |
| `src-tauri/src/updater.rs` | Actualizador dentro de la app (instaladores de escritorio y el APK de Android, feature `local-update` para pruebas) | [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/src/tls.rs` | El TLS de cada plataforma; el único sitio que construye un cliente HTTP o un verificador | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/lifecycle.rs` | Ciclo de vida de Android: guardar al pasar a segundo plano, reconectar al volver; en escritorio, el vigilante que cierra la app si la pantalla no responde al cierre | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Móvil](Móvil) |
| `src-tauri/src/webkit_env.rs` | El entorno de WebKitGTK antes de arrancar: con el driver de NVIDIA, Skia pinta en la CPU (las congelaciones de la vista web) | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/android.rs` y `src-tauri/plugins/android-extra/` (`src/lib.rs`, `src/mobile.rs`, `android/` con el `AndroidExtraPlugin` de Kotlin, `permissions/`) | El contrato con el plugin propio de Android: compartir, instalar un APK, pantalla encendida y completa, bloqueo de multicast, nombre de un `content://`, ficheros abiertos desde fuera, la cámara de «Identificar por foto» (`CardScanner`, `NativeBridge`). Solo lo llama Rust | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Móvil](Móvil) |
| `src-tauri/src/file_access.rs`, `src-tauri/src/open_file.rs`, `src-tauri/src/commands/file_access.rs` | Ficheros elegidos como ruta o `content://`, ZIP, compartir; un `.pbdeck` abierto desde otra app | [IPC y manejo de errores](IPC-y-manejo-de-errores), [Exportación](Exportación), [Móvil](Móvil) |
| `src-tauri/src/transfer/` (`mod`, `discover`, `receive`, `send`, `images`, `protocol`, `types`, `extra_tests`), `src-tauri/src/commands/transfer.rs`, `src-tauri/src/store/lineage.rs` y `src-tauri/crates/proxy-core/src/share.rs` | Pasar decks entre equipos por el nodo de iroh compartido: equipos cerca, códigos y QR, la oferta, la transferencia, el linaje de los decks y los decks «sin proxies» | [Pasar decks](Pasar-decks) |
| `src-tauri/src/deep_link.rs` | Enlaces `tapete://` y `proxybuilder://` que llegan (`unirse/<código>`, `amigo/<código>`; `SCHEMES` los que se aceptan; deep link, instancia única) y los enlaces de la web que se comparten (`deep_link_invitation`, `deep_link_friend`) | [Juego en línea](Juego-en-línea) |
| `src-tauri/src/table/` (`session`, `setup`, `images`, `saved_game`, `history`, `replay`, `playmat`, `dice`, `matches`, `originals`, `sample`) y `src-tauri/src/commands/table.rs` | La sesión de la mesa de juego alrededor del crate `table_engine`, la preparación de decks e imágenes, la partida guardada, el historial de partidas terminadas, la repetición, el tapete, el aspecto de los dados y los comandos `table_*`, `deck_games`, `all_games`, `game_delete` y `replay_*` | [Mesa de juego](Mesa-de-juego) |
| `src-tauri/src/net/` (`profile`, `identity`, `node`, `protocol`, `code`, `colors`, `host`, `guest`, `spectator`, `images`, `latency`, `succession`, `rejoin`, `table`, `extra_tests`, `process_tests`, `fixtures/`) y `src-tauri/src/commands/net.rs` | Juego en red: perfiles de debug, identidad, nodo de iroh, protocolo de la partida, código directo, host, invitado, espectador, imágenes por la red, comandos `net_*` | [Juego en línea](Juego-en-línea) |
| `src-tauri/src/friends/` (`signature`, `encryption`, `client`, `sync_now`, `live`, `notifications`, `background`, `server_tests`, `vectors/`), `src-tauri/src/store/friends.rs` y `src-tauri/src/commands/friends.rs` | Amigos y mensajes con el servidor de Tapete: peticiones firmadas, la clave de cifrado derivada, mensajes cifrados, el bucle de sincronización, avisos, comandos `friends_*`; `vectors/` debe ser igual que la copia del servidor | [Amigos y mensajes](Amigos-y-mensajes) |
| `src-tauri/tauri.conf.json`, `src-tauri/tauri.android.conf.json`, `src-tauri/capabilities/` (`default`, `desktop`, `mobile`), `src-tauri/build.rs` | Configuración de Tauri (el fichero de Android es un parche de fusión) | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/windows/hooks.nsh` | Hooks del instalador NSIS: `NSIS_HOOK_PREINSTALL` desinstala en silencio una instalación vieja de «Proxy Builder» antes de poner Tapete | [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/icons/` (`logo.svg`, `logo-foreground.svg`, los PNG/ICO/ICNS que hace `tauri icon`) | El icono de la app: fuentes SVG (icono entero y primer plano adaptable de Android) y los tamaños generados | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |
| `src-tauri/gen/android/` | El proyecto de Android (Gradle), versionado: manifiesto con los `intent-filter` de `proxybuilder://`, `tapete://` y `.pbdeck`, rutas del `FileProvider`, `app/build.gradle.kts` con la firma de release; la clave de firma y el `keystore.properties` nunca están en el repositorio | [Móvil](Móvil), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/assets/` (`free-fonts.json`, `downloadable-packs.json`, `cjk-fonts.json`, `generic-back.png`) | Catálogos fijados (letras libres, packs descargables, Noto Sans JP/KR/SC/TC) y el reverso genérico de carta | [Packs de marcos](Packs-de-marcos), [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador) |

## Rust: `src-tauri/crates/proxy-core/` (motor puro)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/crates/proxy-core/src/model.rs` | Modelo del mazo y regla `counted` | [Modelo del mazo](Modelo-del-mazo) |
| `src-tauri/crates/proxy-core/src/paper.rs`, `src-tauri/crates/proxy-core/src/units.rs` | Tamaños de papel y conversiones de unidades | [Motor de maquetación](Motor-de-maquetación) |
| `src-tauri/crates/proxy-core/src/layout/` (`plan`, `grid`, `arrange`) | `PagePlan` | [Motor de maquetación](Motor-de-maquetación) |
| `src-tauri/crates/proxy-core/src/imaging/` (`frame`, `bleed`, `corners`, `edges`, `adjust`, `blur`, `compact`, `decode`, `encode`, `probe`, `pipeline`, `halves`) | Procesado de imagen | [Imagen y PDF](Imagen-y-PDF) |
| `src-tauri/crates/proxy-core/src/pdf/` (`compose`, `estimate`, `calibration`, `seal`) | Generación del PDF (`seal`: el sello de las cartas como texto vectorial y la línea del margen de la hoja) | [Imagen y PDF](Imagen-y-PDF), [Exportación](Exportación), [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/src/photo/` (`detect`, `rectify`, `signature`) | Una carta real en una foto: sus esquinas, enderezarla, la huella de la ilustración | [Identificar por foto](Identificar-por-foto) |
| `src-tauri/crates/proxy-core/src/share.rs`, `icon.rs` | Decks sin proxies; el icono de la app pintado con unos colores dados | [Pasar decks](Pasar-decks), [Ajustes y shell](Ajustes-y-shell) |
| `src-tauri/crates/proxy-core/src/seal.rs` | El sello de Tapete en las cartas: textos, letras, glifos colocados (`text_line`), caja (`rect`), colocación (`SPOTS`, `place`, `placements`), pintado (`paint`), idioma (`card_language`) | [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/assets/seal/` (`texts.json`, `seal-ja.ttf`, `seal-ko.ttf`, `seal-zhs.ttf`, `seal-zht.ttf`, `Noto-CJK-LICENSE.txt`) | Textos del sello en los 15 idiomas (carta y línea de la hoja) y los recortes de Noto CJK a peso 600 | [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/src/decklist/` (`mod`, `export_list`) | Parser y exportador de listas | [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo) |
| `src-tauri/crates/proxy-core/src/stats/` (`mod`, `roles`, `mana`, `probability`) | Estadísticas | [Estadísticas](Estadísticas) |
| `src-tauri/crates/proxy-core/src/design/` (`model`, `effective`, `pack`, `pack_legacy`, `text`, `paint`, `render`, `compose`, `layout_engine`, `structure`, `bodies`, `symbols`, `fonts`, `emoji`, `draft`, `engine_texts`, `language_types`) | Motor del diseñador (`engine_texts`: las palabras fijas que pinta el motor en cada idioma de diseño; `language_types`: líneas de tipo sin red en otros idiomas; `pack_legacy`: lee los packs de las versiones 1 a 3) | [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos) |
| `src-tauri/crates/proxy-core/assets/frames/builtin/`, `src-tauri/crates/proxy-core/assets/frames/original/images.json`, `src-tauri/crates/proxy-core/assets/fonts/` | Pack incluido, manifiesto de hashes de Original, letras incluidas (Spectral, Montserrat, Caladea y `Noto-COLRv1.ttf` con `Noto-COLRv1-LICENSE.txt` para los emoji en color) | [Packs de marcos](Packs-de-marcos), [Motor del diseñador](Motor-del-diseñador) |
| `src-tauri/crates/proxy-core/tests/` (`goldens.rs`, `layouts.rs`, `goldens/`, `common/`, `compatibility/design-2.5.9.json`, `frame_packs.rs`, `packs-v4/`, `compat_4_1.rs`, `compat-4.1/`) | Tests dorados y de layouts, el diseño guardado por la 2.5.9 y los tests de compatibilidad con la 4.1 | [Tests y CI](Tests-y-CI), [Motor del diseñador](Motor-del-diseñador) |
| `src-tauri/crates/proxy-core/examples/icon.rs` | Pinta `logo.svg` e `logo-foreground.svg` a PNG de 1024 px con `resvg` para `pnpm tauri icon` | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |

## Rust: `src-tauri/crates/table_engine/` (motor de la mesa de juego)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/crates/table_engine/src/model.rs`, `format.rs`, `ids.rs`, `error.rs` | El modelo de la partida (`Game`, `Card`, zonas, jugadores), formatos y opciones, ids, `Rejection` | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/setup.rs` | Secciones del deck para la mesa y el reparto (`table_sections`, `list_candidates`, `initialize`) | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/list.rs` | Listas para jugar: `GameList`, `ListCard`, `ListWarning`, `DeckRules`, `check` | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego) |
| `src-tauri/crates/table_engine/src/action.rs` | El catálogo de acciones (`Action`, `Change`, `Event`, `CATALOG_VERSION`) | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/random.rs` | Azar xoshiro256** | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/resolve.rs`, `apply.rs` | Permisos y azar; aplicar eventos | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/visibility.rs`, `view.rs` | Quién ve qué; vistas y parches para la pantalla | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/log.rs`, `fingerprint.rs` | Registro de eventos, deshacer, rehacer, repetición; huella de la partida | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/summary.rs` | El resumen de una partida (`summarize`, `GameSummary`, `FieldSpot`): puestos, rondas y duración contados del registro | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego) |
| `src-tauri/crates/table_engine/src/legacy.rs` | Leer lo que escribió la 4.1 con sus nombres en español | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/death.rs`, `absence.rs`, `matches.rs` | Quién está fuera y por qué, quedarse con la mano de un ausente, el marcador del «al mejor de» | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/src/sparring/` (`mod`, `reactions`, `threat`, `cards`) y `src-tauri/crates/table_engine/assets/sparring/cards.json` | El rival fantasma del sparring: sus datos, cuándo y cómo reacciona, el peso de las amenazas y sus 128 cartas | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/table_engine/tests/` (`actions.rs`, `property.rs`, `log.rs`, `setup.rs`, `catalog.rs`, `fixtures.rs`, `teams.rs`, `formats.rs`, `turns.rs`, `matches.rs`, `death.rs`, `summary.rs`, `notes.rs`, `protected_battlefield.rs`, `sparring.rs`, `compat_4_1.rs`, `compat-4.1/`, `common/`, `catalogo/v1.json` … `catalogo/v9.json`) | Tests por acción, de propiedad, de visibilidad, de deshacer y de compatibilidad; `fixtures.rs` escribe los datos de vista y parches del test del store de la pantalla | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego), [Tests y CI](Tests-y-CI) |

## Frontend: `src/`

| Ruta | Responsabilidad | Página |
|---|---|---|
| `main.tsx`, `App.tsx` | Entrada, proveedores, mostrar la ventana | [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell) |
| `bindings/` | Tipos de TypeScript generados (no editar) | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `lib/` (`ipc`, `errors`, `jobs`, `dialogs`, `open-dialogs`, `close-guard`, `image-url`, `live-image`, `live-icon`, `deck-ops`, `cards`, `languages`, `by-language`, `themes`, `initial-theme`, `installed-themes`, `stored-prefs`, `app-window`, `mobile-section`, `use-busy`, `icons/bundled` (generado), `SmoothScroll`, `utils`) | Ayudantes compartidos (`use-busy`: el estado ocupado de los botones lentos; `languages`: la tabla de los 15 idiomas; `by-language`: `ByLang` más allá de `es`/`en`; `stored-prefs`: las preferencias que guardó la 4.1; `close-guard` y `open-dialogs`: lo que impide cerrar la app) | [Arquitectura del frontend](Arquitectura-del-frontend), [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `stores/` (`deck-store`, `plan-store`, `ui-store`, `job-store`, `update-store`, `editing-store`, `table-store`, `chat-store`, `replay-store`, `net-store`, `friends-store`, `icons-store`, `search-store`, `originals-store`, `live-store`, `recognize-store`; `__tests__/fixtures/table-patches.json`) | Estado de la pantalla | [Stores de estado](Stores-de-estado) |
| `lib/` del móvil: `form-factor`, `platform`, `back`, `lifecycle`, `keyboard`, `scanner`, `long-press`, `deck-name` y `use-deck-name` (el nombre de fábrica del deck, en el idioma de ahora) | Formato (escritorio, tableta, móvil) y tacto, «¿es un móvil?», el botón «atrás» de Android, guardar al pasar a segundo plano, el teclado en pantalla, la única entrada al plugin del escáner de QR, la pulsación larga | [Móvil](Móvil), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `components/` táctiles: `top-bar`, `menu-sheet`, `sheet`, `adaptive-dialog`, `touch-help`, `tap-help`, `with-help`, `section-list`, `touch-labels`, `long-press`, `resize-handle` | La barra de arriba y la hoja de menú del móvil (`TopBar`, `MenuSheet` y sus filas), hojas, diálogos que pasan a pantalla completa en el móvil, tooltips que se abren al tocar, listas con secciones, nombres de botones de icono con pulsación larga, asas para redimensionar | [Móvil](Móvil), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `features/transfer/` | Enviar y recibir decks: el diálogo, equipos cerca, código y QR, la oferta, las imágenes que faltan | [Pasar decks](Pasar-decks) |
| `components/`, `components/ui/` | Componentes compartidos y base (entre ellos `language-picker.tsx`, `emoji.tsx`, `icon.tsx`, `logo.tsx` (el logo de la app en la cabecera, con los colores de la marca, independientes del tema), `icon-picker.tsx`, `contextual-content.tsx`, `load-state.tsx`, `confirm.tsx` y `fields.tsx`) | [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell) |
| `components/emoji/` (`emoji-button`, `emoji-picker`, `language`, `insert`) | El botón de emojis de los chats: popover u hoja del móvil, el selector de EmojiMart cargado aparte con los colores de la app, su idioma, meter el emoji en el cursor | [Mesa de juego](Mesa-de-juego) |
| `assets/emoji/` | Imágenes de Noto Color Emoji para la interfaz, `sources.json`, `LICENSE.md` | [Arquitectura del frontend](Arquitectura-del-frontend) |
| `i18n/` (`<código>/` por idioma, `load.ts`, `translate.ts`, `types.ts`, `GLOSSARY.md`) | Diccionarios de la interfaz por idioma y área (el inglés, la fuente, añade las formas de plural), carga perezosa, traducción con plurales, glosario de los traductores | [Internacionalización](Internacionalización) |
| `themes.css`, `index.css`, `fonts.css` | Tokens de tema, reglas globales, letras | [Temas y skins](Temas-y-skins) |
| `features/decklist/` | Panel izquierdo | [Panel de la lista del mazo](Panel-de-la-lista-del-mazo) |
| `features/search/`, `stores/search-store.ts` | La pantalla Buscar y la ficha de una carta | [Búsqueda de cartas](Búsqueda-de-cartas) |
| `features/recognize/`, `stores/recognize-store.ts` | «Identificar por foto»: el diálogo, el escáner en vivo, la bandeja | [Identificar por foto](Identificar-por-foto) |
| `features/variants/` | Añadir carta, impresiones, vinculación | [Añadir carta y variantes](Añadir-carta-y-variantes), [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR) |
| `features/set-browser/` | Explorador de sets | [Explorador de sets](Explorador-de-sets) |
| `features/preview/` | Hojas, casillas, menú, arrastre | [Vista previa en vivo](Vista-previa-en-vivo) |
| `features/export/` | Panel derecho, presets, exportación de la lista | [Exportación](Exportación) |
| `features/stats/` | Diálogo de estadísticas | [Estadísticas](Estadísticas) |
| `features/library/` (con `deck-games`, la pestaña «Partidas» de las propiedades) | Pantalla de la biblioteca de mazos | [Biblioteca de mazos](Biblioteca-de-mazos) |
| `features/card-editor/` | «Editar carta» | [Diálogo Editar carta](Diálogo-Editar-carta) |
| `features/design/` | Vista «Diseñar» | [Interfaz del diseñador](Interfaz-del-diseñador) |
| `features/table/` (`lists/` con `choice`, `game-list-dialog`, `game-lists` y `store`, `table-screen`, `entry`, `board`, `board-layout`, `board-order`, `hand-order`, `hold-step`, `hand-sort-menu`, `piles`, `turn-control`, `turn-control-logic`, `drag`, `table-card`, `badges`, `pt`, `card-image`, `preload`, `large-view`, `ghost-life`, `player-marks`, `notes`, `table-notes`, `note-logic`, `targeting`, `arrows`, `arrow-logic`, `mulligan`, `player-life`, `turn-assists`, `table-bar`, `panel-header`, `exit-transition`, `local-game`, `local-config`, `game-settings`, `room-config`, `viewing`, `boards`, `board-layout-selector`, `mini-board`, `slow-store`, `teams`, `commander-damage`, `active-plane`, `schemes`, `planar`, `matches`, `change-deck-dialog`, `death`, `damage-source`, `death-logic`, `originals`, `live/`, `menus/`, `dialogs/`, `actions`, `operations`, `shortcuts`, `event-texts`, `event-categories`, `log-logic`, `log-panel`, `chat`, `chat-logic`, `event-reactions`, `game-over`, `game-end-logic`, `general-history`, `history-logic`, `replay`, `replay-logic`, `sounds`, `samples`, `audio`, `connection`, `screen`, `fps`, `depth`, `playmat-dialog`, `playmat-look`, `playmat-layers`, `colors`, `counters`, `flip`, `gestures`, `enlarge`, `field-spots`, `library-top`, `seat-buttons`, `privacy`, `share`, `respond`, `top-layer`, `mobile-entry`, `mobile-enlarged-card`, `mobile/` con la barra de asientos, los controles, la mano a pantalla completa y la pantalla de vida) | La pestaña «Jugar»: entrada, tablero, menús, diálogos, atajos, panel lateral con el registro y el chat, resumen del final, repetición y sonidos | [Mesa de juego](Mesa-de-juego) |
| `features/table/roulette/` (`math`, `state`, `roulette`) y `features/table/turn` | La ruleta que enseña quién empieza y las señales de turno en la mesa: distintivo de la barra, aviso y aro del tablero | [Mesa de juego](Mesa-de-juego) |
| `features/table/dice/` (`geometry`, `random`, `physics`, `scene3d`, `css3d`, `flat`, `pieces`, `symbols`, `queue`, `layer`, `appearance`, `level`, `live`, `result`, `textures`, `sounds`) | Dados y monedas en la mesa: los sólidos, la física de Rapier, la escena de three.js, los niveles CSS 3D y 2D, la cola de tiradas y su capa, el aspecto de los dados (estilos y fondos de las caras) y su sonido sintetizado | [Mesa de juego](Mesa-de-juego) |
| `features/table/sparring/` (`button`, `reaction`, `how-it-works`, `ghost-card`, `ghost-preview`, `texts`) | El sparring en pantalla: el botón y el panel de la barra, la reacción, la explicación y los textos | [Mesa de juego](Mesa-de-juego) |
| `features/table/net/` (`net-dialog`, `net-connection`, `net-status`, `absentees`, `rejoin-net`, `room-choice`, `invite-friends`, `code`, `connection-logic`) | Red por código directo: el diálogo «Jugar en red» y su sala, los avisos de la red, los jugadores y el aviso de reconexión en la mesa | [Juego en línea](Juego-en-línea) |
| `features/friends/` (`friends-dialog`, `consent`, `friend-list`, `conversation`, `security`, `names`, `friends-button`, `links`, `last-seen`) | «Amigos»: consentimiento, mi código y su QR, añadir (con la cámara en el móvil), solicitudes, conversaciones con invitaciones, número de seguridad y denuncias, salir; `links` atiende los enlaces `tapete://` que llegan | [Amigos y mensajes](Amigos-y-mensajes) |
| `features/settings/` (con `table.tsx`, Ajustes > «Mesa de juego», y `storage.tsx`, Ajustes > «Almacenamiento»), `features/shell/` (`app-shell`, `confirm-close`, `window-controls`, `save-indicator`, `scroll-per-view`, `use-initial-deck`, `auto-update`, y para móviles `mobile-bar`, `shell-back`, `table-fullscreen`) | Diálogo de Ajustes, shell, guarda de cierre, interfaz de actualizaciones | [Ajustes y shell](Ajustes-y-shell), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `features/tutorial/` (`steps.ts`, `tutorial.tsx`) | Recorrido guiado de cada pantalla, lo que abre el botón de ayuda | [Tutoriales](Tutoriales) |

## Véase también

- [Arquitectura](Arquitectura)
- [Glosario](Glosario)
- [Documentación](Documentación)
- [Juego en línea](Juego-en-línea)
- [Móvil](Móvil)
- [Pasar decks](Pasar-decks)
- [El sello de las cartas](El-sello-de-las-cartas)
