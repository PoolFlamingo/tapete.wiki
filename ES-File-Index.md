# Índice de ficheros

[English](File-Index) · **Español**

Dónde vive cada área del repositorio y qué página de la wiki la documenta. Las listas de ficheros salen del árbol de código fuente; para el comportamiento de cada fichero sigue el enlace de la página.

## Raíz del repositorio

| Ruta | Responsabilidad | Página |
|---|---|---|
| `package.json`, `pnpm-workspace.yaml` | Scripts, dependencias, política de pnpm | [Preparación del entorno de desarrollo](ES-Development-Setup) |
| `biome.json`, `knip.json`, `lint-staged.config.mjs`, `.husky/` | Lint, código muerto y hooks de commit | [Preparación del entorno de desarrollo](ES-Development-Setup), [Tests y CI](ES-Testing-and-CI) |
| `vite.config.ts`, `vitest.config.ts`, `tsconfig*.json` | Configuración de build y de tests | [Arquitectura del frontend](ES-Frontend-Architecture) |
| `.github/workflows/ci.yml`, `release.yml` | Puertas del CI y canalización de releases | [Tests y CI](ES-Testing-and-CI), [Versiones y actualizaciones automáticas](ES-Releases-and-Auto-Updates) |
| `scripts/` | `idiomas.mjs`, `sin-title-nativo.mjs`, `release.mjs`, `release-notas.mjs`, ayudantes de iconos e imágenes de reverso | [Tests y CI](ES-Testing-and-CI), [Versiones y actualizaciones automáticas](ES-Releases-and-Auto-Updates) |
| `README.md`, `README.es.md`, `docs/presentacion/` | Presentación para el usuario y capturas | [Guía de usuario](ES-User-Guide) |
| `docs/packs-de-marcos.md` | Documento original del formato de packs | [Packs de marcos](ES-Frame-Packs) |
| `CLAUDE.md` | Instrucciones del proyecto para el asistente de IA | [Convenciones](ES-Conventions) |

## Rust: `src-tauri/` (crate de la aplicación)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/state.rs` | Arranque, registro de comandos, `AppState` | [Capa de aplicación Rust](ES-Rust-App-Layer) |
| `src-tauri/src/error.rs`, `src-tauri/src/jobs.rs`, `src-tauri/src/registro.rs` | `AppError`, trabajos largos, registro | [IPC y manejo de errores](ES-IPC-and-Error-Handling), [Capa de aplicación Rust](ES-Rust-App-Layer) |
| `src-tauri/src/protocol.rs`, `src-tauri/src/render.rs` | Protocolo `pbimg://`, miniaturas y caché de renderizado | [Capa de aplicación Rust](ES-Rust-App-Layer), [Vista previa en vivo](ES-Live-Preview) |
| `src-tauri/src/commands/` (`cards`, `carpetas`, `decklist`, `diseno`, `export`, `fuentes`, `identify`, `layout`, `library`, `sistema`, `stats`, `temas`, `actualizar`) | Comandos de Tauri por área | [IPC y manejo de errores](ES-IPC-and-Error-Handling) |
| `src-tauri/src/store/` (`db`, `decks`, `blobs`, `colecciones`, `etiquetas`, `presets`, `settings`, `migrations/0001…0004`) | Persistencia SQLite y almacén de blobs | [Almacenamiento y blobs](ES-Storage-and-Blobs) |
| `src-tauri/src/package.rs` | Importación/exportación de `.pbdeck` | [Formato del paquete de mazo](ES-Deck-Package-Format) |
| `src-tauri/src/biblioteca.rs` | Detalles de los mazos sin conexión para la biblioteca | [Biblioteca de mazos](ES-Deck-Library) |
| `src-tauri/src/scryfall/` (`client`, `rate`, `cache`, `models`, `resolve`, `busquedas`, `fichas`, `fichas_auto`, `nombres`) | Cliente de Scryfall y resolución | [Integración con Scryfall](ES-Scryfall-Integration) |
| `src-tauri/src/archidekt.rs` | Importación de mazos de Archidekt | [Parseo de la lista del mazo](ES-Decklist-Parsing) |
| `src-tauri/src/fuentes/` (`mod`, `cockatrice`, `mtgio`, `mtgjson`) | Fuentes externas con lista de permitidos | [Fuentes externas](ES-External-Sources) |
| `src-tauri/src/ocr.rs`, `src-tauri/src/originales.rs`, `src-tauri/src/commands/identify.rs` | OCR e identificación del nombre original | [Identificación de cartas y OCR](ES-Card-Identification-and-OCR) |
| `src-tauri/src/diseno/` (`borrador`, `recursos`, `pintar`, `vista`, `arte`, `lote`, `png`, `traduccion`, `portapapeles`, `original`, `descargables`, `letras_libres`) | Lado de aplicación del diseñador | [Capa de aplicación del diseñador](ES-Designer-App-Layer), [Packs de marcos](ES-Frame-Packs) |
| `src-tauri/src/temas.rs` | Instalación de temas de tweakcn | [Temas y skins](ES-Themes-and-Skins) |
| `src-tauri/src/actualizar.rs` | Actualizador dentro de la app | [Versiones y actualizaciones automáticas](ES-Releases-and-Auto-Updates) |
| `src-tauri/tauri.conf.json`, `src-tauri/capabilities/`, `src-tauri/build.rs` | Configuración de Tauri | [Capa de aplicación Rust](ES-Rust-App-Layer) |
| `src-tauri/assets/` (`letras-libres.json`, `packs-descargables.json`, `reverso-generico.png`) | Catálogos fijados y el reverso genérico de carta | [Packs de marcos](ES-Frame-Packs) |

## Rust: `src-tauri/crates/proxy-core/` (motor puro)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/crates/proxy-core/src/model.rs` | Modelo del mazo y regla `cuentan` | [Modelo del mazo](ES-Deck-Model) |
| `src-tauri/crates/proxy-core/src/paper.rs`, `src-tauri/crates/proxy-core/src/units.rs` | Tamaños de papel y conversiones de unidades | [Motor de maquetación](ES-Layout-Engine) |
| `src-tauri/crates/proxy-core/src/layout/` (`plan`, `grid`, `arrange`) | `PagePlan` | [Motor de maquetación](ES-Layout-Engine) |
| `src-tauri/crates/proxy-core/src/imaging/` (`frame`, `bleed`, `corners`, `edges`, `adjust`, `blur`, `decode`, `encode`, `probe`, `pipeline`) | Procesado de imagen | [Imagen y PDF](ES-Imaging-and-PDF) |
| `src-tauri/crates/proxy-core/src/pdf/` (`compose`, `estimate`, `calibration`) | Generación del PDF | [Imagen y PDF](ES-Imaging-and-PDF), [Exportación](ES-Export) |
| `src-tauri/crates/proxy-core/src/decklist/` (`mod`, `exportar`) | Parser y exportador de listas | [Parseo de la lista del mazo](ES-Decklist-Parsing) |
| `src-tauri/crates/proxy-core/src/stats/` (`mod`, `funciones`, `mana`, `prob`) | Estadísticas | [Estadísticas](ES-Statistics) |
| `src-tauri/crates/proxy-core/src/diseno/` (`modelo`, `efectivo`, `pack`, `texto`, `pintar`, `render`, `componer`, `maquetacion`, `estructura`, `cuerpos`, `simbolos`, `letras`, `borrador`) | Motor del diseñador | [Motor del diseñador](ES-Designer-Engine), [Composición del diseñador](ES-Designer-Composition), [Packs de marcos](ES-Frame-Packs) |
| `src-tauri/crates/proxy-core/assets/marcos/builtin/`, `src-tauri/crates/proxy-core/assets/marcos/original/imagenes.json`, `src-tauri/crates/proxy-core/assets/fuentes/` | Pack incluido, manifiesto de hashes de Original, letras incluidas | [Packs de marcos](ES-Frame-Packs), [Motor del diseñador](ES-Designer-Engine) |
| `src-tauri/crates/proxy-core/tests/` (`dorados.rs`, `layouts.rs`, `dorados/`, `comun/`) | Tests dorados y de layouts | [Tests y CI](ES-Testing-and-CI), [Motor del diseñador](ES-Designer-Engine) |

## Frontend: `src/`

| Ruta | Responsabilidad | Página |
|---|---|---|
| `main.tsx`, `App.tsx` | Entrada, proveedores, mostrar la ventana | [Arquitectura del frontend](ES-Frontend-Architecture), [Ajustes y shell](ES-Settings-and-Shell) |
| `bindings/` | Tipos de TypeScript generados (no editar) | [IPC y manejo de errores](ES-IPC-and-Error-Handling) |
| `lib/` (`ipc`, `errores`, `trabajos`, `dialogos`, `image-url`, `imagen-viva`, `deck-ops`, `cartas`, `themes`, `tema-inicial`, `temas-instalados`, `SmoothScroll`, `utils`) | Ayudantes compartidos | [Arquitectura del frontend](ES-Frontend-Architecture), [IPC y manejo de errores](ES-IPC-and-Error-Handling) |
| `stores/` (`deck-store`, `plan-store`, `ui-store`, `trabajo-store`, `actualizacion-store`) | Estado de la pantalla | [Stores de estado](ES-State-Stores) |
| `components/`, `components/ui/` | Componentes compartidos y base | [Arquitectura del frontend](ES-Frontend-Architecture) |
| `i18n/en/` | Diccionarios en inglés por área | [Internacionalización](ES-Internationalization) |
| `themes.css`, `index.css`, `fonts.css` | Tokens de tema, reglas globales, letras | [Temas y skins](ES-Themes-and-Skins) |
| `features/decklist/` | Panel izquierdo | [Panel de la lista del mazo](ES-Decklist-Panel) |
| `features/variants/` | Añadir carta, impresiones, vinculación | [Añadir carta y variantes](ES-Add-Card-and-Variants), [Identificación de cartas y OCR](ES-Card-Identification-and-OCR) |
| `features/set-browser/` | Explorador de sets | [Explorador de sets](ES-Set-Browser) |
| `features/preview/` | Hojas, casillas, menú, arrastre | [Vista previa en vivo](ES-Live-Preview) |
| `features/export/` | Panel derecho, presets, exportación de la lista | [Exportación](ES-Export) |
| `features/stats/` | Diálogo de estadísticas | [Estadísticas](ES-Statistics) |
| `features/library/` | Pantalla de la biblioteca de mazos | [Biblioteca de mazos](ES-Deck-Library) |
| `features/card-editor/` | «Editar carta» | [Diálogo Editar carta](ES-Card-Editor-Dialog) |
| `features/disenar/` | Vista «Diseñar» | [Interfaz del diseñador](ES-Designer-UI) |
| `features/settings/`, `features/shell/` | Diálogo de Ajustes, shell, interfaz de actualizaciones | [Ajustes y shell](ES-Settings-and-Shell), [Versiones y actualizaciones automáticas](ES-Releases-and-Auto-Updates) |

## Véase también

- [Arquitectura](ES-Architecture)
- [Glosario](ES-Glossary)
- [Home](ES-Home)
