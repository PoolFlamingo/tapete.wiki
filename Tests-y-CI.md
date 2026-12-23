# Tests y CI

[English](Testing-and-CI) · **Español**

Qué se prueba, cómo, y qué puerta atrapa cada cosa: Vitest para el frontend y los scripts de Node, `cargo test` para Rust (incluidos los tests dorados por comparación de imágenes del diseñador de cartas y el crate del motor de la mesa, `table_engine`), los tests que mantienen legibles los datos de la 4.1, los vectores de prueba compartidos con el servidor de amigos de Tapete, los scripts de comprobación propios, Knip, el git hook y los workflows de GitHub Actions.

Las puertas locales y CI ejecutan los mismos comandos, así que un `pnpm check` en verde más los tres comandos de Rust predicen un CI en verde. La preparación está en [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo); las convenciones que hacen cumplir las puertas están en [Convenciones](Convenciones).

## Las puertas de un vistazo

```mermaid
flowchart TD
    C["pnpm check"] --> T["check:types: tsc --noEmit"]
    C --> V["test: vitest run"]
    C --> B["check:biome: biome check ."]
    C --> TI["check:title: no-native-title.mjs"]
    C --> TA["check:touch: no-hover-only.mjs"]
    C --> I["i18n: check-translations.mjs"]
    C --> IC["check:icons: bundle-icons.mjs --check"]
    C --> K["check:knip: knip"]
    R1["check:rust-fmt: cargo fmt --check"]
    R2["check:clippy: clippy -D warnings"]
    R3["test:rust: cargo test --workspace"]
    RA["check:clippy-android: clippy para aarch64-linux-android (solo en local)"]
    O["sin OpenSSL: cargo tree -i openssl está vacío"]
    CI["job de CI 'checks'"] --> C
    CI --> R1
    CI --> R2
    CI --> R3
    CI --> O
```

| Puerta | Comando | Falla cuando |
|---|---|---|
| Tipos | `pnpm check:types` (`tsc --noEmit`) | Errores de TypeScript, variables locales o parámetros sin usar (`strict`, `noUnusedLocals`, `noUnusedParameters` en `tsconfig.json`) |
| Tests unitarios | `pnpm test` (`vitest run`) | Falla un test |
| Lint + formato | `pnpm check:biome` (`biome check .`) | Error de lint o formato incorrecto (tabuladores, comillas, ancho de línea 100; véase `biome.json`) |
| Tooltips nativos | `pnpm check:title` | Un `.tsx` pone `title=` en un elemento HTML o en un componente que lo pasa al DOM |
| Táctil | `pnpm check:touch` (`node scripts/no-hover-only.mjs`) | Un `.ts`/`.tsx` escucha algo que solo existe con ratón (`onPointerEnter`, `onMouseEnter`, `onPointerLeave`, `onMouseLeave`, `onMouseOver`, `onPointerOver`, `onContextMenu`, o `addEventListener` de `mouseenter`, `pointerenter`, `mouseover`, `pointerover`, `contextmenu`) sin un comentario `// touch: ...` en su línea o en las tres anteriores que diga cómo se hace con el dedo (véase abajo) |
| Traducciones | `pnpm i18n` | Un idioma de `src/lib/languages.ts` no tiene diccionario, a uno le falta una cadena pasada a `t()`, una cadena está en dos ficheros de área, o no cuadran los marcadores o las formas de plural (véase abajo) |
| Iconos incluidos | `pnpm check:icons` (`node scripts/bundle-icons.mjs --check`) | `src/lib/icons/bundled.ts` no cuadra con los ids de icono escritos en `src/` (`pnpm icons`), o un id nombra un icono que no existe en su colección de `@iconify/json` (véase [Iconos](Iconos)) |
| Código muerto | `pnpm check:knip` (`knip`) | Ficheros o dependencias sin usar |
| Formato de Rust | `pnpm check:rust-fmt` | `cargo fmt --check` informa de diferencias |
| Lints de Rust | `pnpm check:clippy` | Cualquier aviso de clippy (`-D warnings`, todos los targets, todo el workspace), incluidos `unwrap`/`expect` fuera de tests |
| Lints de Rust en Android | `pnpm check:clippy-android` | Cualquier aviso de clippy en las ramas `cfg(mobile)` / `cfg(target_os = "android")`, que el clippy normal nunca compila (`cargo clippy --lib --target aarch64-linux-android -- -D warnings` tras `. scripts/android-env.sh`). No está en el CI: el workflow no tiene la cadena de herramientas de Android salvo en la release; ejecútalo antes de entregar un cambio que toque `android.rs`, `file_access.rs`, `lifecycle.rs`, `tls.rs` o `plugins/android-extra/` |
| Tests de Rust | `pnpm test:rust` | Falla cualquier test (esto también ejecuta los tests de exportación de ts-rs, véase [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)) |
| Sin OpenSSL | Solo un paso de CI | `cargo tree -i openssl` encuentra el crate |

`pnpm check` ejecuta sus partes en el orden types, test, biome, title, touch, i18n, icons, knip (`scripts.check` de `package.json`); `title`, `touch`, `i18n` e `icons` se ejecutan con `--silent` para que solo se vean sus propios mensajes.

## Tests del frontend (Vitest)

Configuración: `vitest.config.ts` usa el entorno `node` (sin DOM), el alias `@` a `src`, `restoreMocks: true`, y recoge `src/**/*.test.ts`, `src/**/*.test.tsx` y `scripts/**/*.test.mjs`. `happy-dom` es una dependencia de desarrollo, pero el entorno por defecto es `node`.

Filosofía: los componentes de React no se renderizan en los tests. El código probado es la lógica que se sacó a propósito de los componentes a módulos y stores planos, a los que se da un `@/lib/ipc` simulado. Patrón típico (véase `src/stores/__tests__/update-store.test.ts`): `vi.mock("@/lib/ipc", ...)` falsea `call` y `on` con un `switch` sobre el nombre del comando y lanza una excepción ante un comando inesperado, y luego comprueba la secuencia de comandos que emitió el store.

| Carpeta | Tests (ficheros) |
|---|---|
| `src/stores/__tests__/` | `deck-store`, `deck-store-open`, `ui-store`, `ui-store-defaults`, `plan-store`, `job-store`, `update-store`, `originals-store` (`withOriginals`), `live-store` (cursores y fantasmas de los demás jugadores), `table-store` (aplica los parches que escribe `crates/table_engine`, véase abajo) |
| `src/lib/__tests__/` | `app-window`, `back`, `cards`, `deck-name`, `deck-ops`, `dialogs`, `errors`, `form-factor`, `keyboard`, `languages` (la tabla de idiomas), `image-url`, `live-image`, `initial-theme`, `installed-themes`, `long-press`, `mobile-section`, `stored-prefs`, `compat-4.1/preferences` (véase abajo), `jobs` (el ayudante de trabajos que escucha antes de lanzar), `close-guard` (la guarda de cierre: `pendingItems` / `hasPendingWork` con cada razón, altas y bajas de diálogos en el registro, varios diálogos a la vez, un mazo que no se pudo guardar) |
| `src/i18n/__tests__/` | `translate` (respaldo idioma, inglés y luego la clave; formas del plural ruso por `n`; un `n` que no es número usa `other`; números con el formato del idioma de la interfaz; `loadDictionary`) |
| `src/components/__tests__/` | `emoji` (la bandera de cada idioma tiene imagen; pintado a texto con `react-dom/server`, sin DOM) |
| `src/components/emoji/__tests__/` | `insert` (`insertAtCursor`: en el cursor, sustituyendo lo seleccionado, al final sin selección, posiciones fuera de rango recortadas, nada si pasaría del máximo; `pickerLanguage`: el chino y el rumano) |
| `src/features/decklist/__tests__/` | `actions` |
| `src/features/export/__tests__/` | `actions` |
| `src/features/library/__tests__/` | `organize` (filtrar, ordenar, agrupar, selección), `deck-games` (porcentaje de victorias), `layout` |
| `src/features/table/__tests__/`, `table/dice/__tests__/`, `table/lists/__tests__/` | La lógica de la pantalla de la mesa de juego (arrastre, atajos, búsqueda, chat, cuentas, daño de comandante, equipos, disposición, sonidos, física y geometría de los dados, elección de lista…); véase [Mesa de juego](Mesa-de-juego) |
| `src/features/table/net/__tests__/`, `src/features/friends/__tests__/` | `code` (códigos de partida y enlaces pegados: cualquiera de los dos esquemas o el enlace `/join/` de la web), `last-seen` (la última conexión como tiempo relativo) |
| `src/features/preview/__tests__/` | `card-actions`, `file-drop`, `touch-menu`, `zoom-gestures` |
| `src/features/variants/__tests__/` | `link` |
| `src/features/card-editor/__tests__/` | `propagate` (aplicar a la carta / copias / todas) |
| `src/features/design/__tests__/` | `styles`, `framing`, `gestures`, `groups`, `height`, `per-face` (estilo y ajustes por cara), `rectangle`, `renumber`, `texts` |
| `src/features/stats/__tests__/` | `texts` |
| `scripts/__tests__/` | `release-notes.test.mjs` (análisis de argumentos, plantilla y limpieza de las notas de la versión, reescritura de las notas de `latest.json`), `check-translations.test.mjs` (`checkLanguage`: claves que faltan, marcadores cambiados, categorías de plural que faltan o son de otro idioma, plural sin `{n}`, avisos, una clave repetida en un fichero, un fichero de área que falta), `no-hover-only.test.mjs` (y las reglas del inglés como fuente en `check-translations`) |

Trampa conocida: el comportamiento del scroll y de las animaciones de la interfaz real **no** lo cubre ningún test automático; hay que probarlo a mano en WebKitGTK (véase [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)).

## Tests de Rust

`pnpm test:rust` ejecuta `cargo test --workspace` para tres crates (`members` en `src-tauri/Cargo.toml`): la app (`tapete`, biblioteca `tapete_lib`), el núcleo puro `tapete-core` y el motor puro de la mesa, `table_engine`. En esta versión hay unas 1.100 funciones `#[test]`/`#[tokio::test]` repartidas en unos 180 ficheros (busca en el árbol para cifras exactas). Dev-dependencies de la app: `tempfile`, `lopdf` (inspecciona los PDF generados) y `tokio` con `test-util`; `tapete-core` tiene `lopdf`.

Reglas visibles en el código:

- **Sin red en la ejecución por defecto.** Todo lo que necesite internet real (Scryfall, GitHub, Google Fonts, MTGJSON, Cockatrice, mtg.io) está en `#[ignore]` y pensado para ejecuciones manuales. Los parsers se prueban contra fixtures guardados: `src-tauri/src/fixtures/` (`archidekt-1.json`, `cockatrice-tokens.xml`, `mtgio-wall-of-kelp.json`, `tweakcn-amethyst-haze.json`) y `src-tauri/src/scryfall/fixtures/`.
- **Estado temporal.** Los tests que necesitan un `AppState` lo construyen sobre un `tempfile::tempdir()` (rutas de datos y de caché), nunca sobre las carpetas reales de la app.
- **Los tests pueden usar unwrap.** `#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` solo se aplica fuera de los tests; los ficheros de tests de integración añaden `#![allow(clippy::unwrap_used, clippy::expect_used)]`.
- **Dónde está el volumen.** La mayoría de los tests están en `tapete-core`: el diseñador (`design/render.rs`, `compose.rs`, `bodies.rs`, `text.rs`, `pack.rs`, `paint.rs`, `structure.rs`), layout (`layout/plan.rs`, `grid.rs`), análisis y exportación de la lista del mazo (`decklist/`), tratamiento de imagen (`imaging/frame.rs`, `corners.rs`, `adjust.rs`) y `stats`. En el crate de la app: `scryfall/resolve.rs`, `commands/cards.rs`, `commands/stats.rs`, `render.rs`, `store/decks.rs`, `package.rs`, `commands/export.rs`, `commands/identify.rs`.

### Guardas específicas de Android

- `src-tauri/src/tls.rs`: `no_client_or_verifier_outside_tls_rs` recorre todos los `.rs` de `src-tauri/src` y falla con cualquier línea fuera de `tls.rs` que contenga `Client::builder()` sin envolver en `tls::reqwest(`, `with_platform_verifier` o `CaTlsConfig::`. Motivo: un cliente construido a mano usaría el verificador del sistema, que entra en pánico en Android y en escritorio nadie lo notaría ([Capa de aplicación Rust](Capa-de-aplicación-Rust)).
- `src-tauri/src/file_access.rs`: la lógica de rutas y `content://` contra un `FileAccess` simulado (leer copia a la caché, escribir pasa por un temporal, nombres de Android o de la URI, ZIP, compartir) para que nada de eso necesite un móvil.
- `src-tauri/src/open_file.rs`: solo cuentan las URI `content://` de largo razonable; un fichero pendiente se entrega una vez. `commands/system.rs`: la pantalla completa sin Android no es un fallo. `commands/export.rs`: la estimación de memoria y el ZIP de los PDF partidos.
- `src-tauri/src/updater.rs`: la clave del objetivo de Android (`android-aarch64`), dónde va el APK bajado y `test_feature_is_never_on_by_default` (abajo).
- `scripts/__tests__/release-notes.test.mjs` cubre también `withAndroid` y `apkName`.
- Pantalla: `src/lib/__tests__/` para `form-factor`, `back`, `long-press`, `keyboard`, `mobile-section` y los filtros móviles de `dialogs`; `features/shell/__tests__/shell-back.test.ts`; la lógica de los gestos táctiles de la mesa y de Diseñar vive en módulos simples (`features/table/gestures.ts`, `features/design/gestures.ts`) para probarla sin DOM.

Lo que **no** tiene test automático: el plugin de Kotlin, el instalador del sistema, la hoja de compartir y el WebView de Android. Eso se probó a mano en un emulador de Android ([Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)) y figura como no probado en un móvil real en [Móvil](Móvil).

### Guarda de la configuración del actualizador

`src-tauri/src/updater.rs` tiene un test, `updater_configuration_is_valid`, que lee `tauri.conf.json` y comprueba que `createUpdaterArtifacts` es true, que `requireSignedVersion` es true, que el único endpoint es el `latest.json` del repositorio `tapete`, y que la clave pública se decodifica como una clave minisign con el id de clave esperado. Motivo: romper cualquiera de estas cosas deja en silencio a todas las copias instaladas sin actualizaciones. Véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

Una segunda guarda, `test_feature_is_never_on_by_default`, lee `Cargo.toml`, `ci.yml`, `release.yml`, `package.json` y `tauri.conf.json` (`include_str!`) y falla si la feature `local-update` (un actualizador apuntado a un `latest.json` local, para emuladores) está activa por defecto o aparece mencionada en cualquiera de ellos. Motivo: una release compilada con ella no buscaría actualizaciones en GitHub.

## Tests dorados (renderizado del diseñador)

Ubicación: `src-tauri/crates/tapete-core/tests/`.

| Fichero | Qué es |
|---|---|
| `goldens.rs` | Casos base por estilo, cada uno renderizado con el motor real y comparado con un PNG guardado en `tests/goldens/`; además `goldens_in_other_languages` (`language-fr.png`, `language-ru.png`, `language-ro.png`: latín con diacríticos, cirílico y un idioma sin cartas impresas; comprueba que no sale `MissingFonts` y que `NoOfficialText` solo sale en rumano) |
| `layouts.rs` | Un dorado por cada maquetación especial de Magic en `tests/goldens/layouts/` (planeswalker, saga, clase, case, split, flip, transform, MDFC, batalla, meld, mazmorra, plano, vanguard...) usando datos reales de cartas guardados en `tests/goldens/layouts/data/*.json` |
| `common/mod.rs` | Ayudantes compartidos: ilustración sintética (`art(seed)`), emblema, símbolos dibujados en local y `difference()` |
| `compatibility/design-2.5.9.json` | Un diseño tal como lo guardaba la versión 2.5.9, para los tests de compatibilidad de abajo |
| `frame_packs.rs` | Los packs de marcos de las versiones 1 a 3 siguen pintando como los pintaba la 4.1, y la versión 4 dice lo mismo con nombres en inglés (véase [Datos escritos por la 4.1](#datos-escritos-por-la-41)) |
| `compat_4_1.rs` | Los datos escritos por la 4.1.1 se siguen leyendo igual (véase [Datos escritos por la 4.1](#datos-escritos-por-la-41)) |

Puntos de diseño:

- **Los recursos de los tests se generan en código** (ilustración de degradado y círculos, un emblema ovalado azul, símbolos de círculos de colores) para no commitear arte con derechos de autor. Las letras y el pack de marcos de la casa salen de los `assets/` reales (el motor se construye con `Engine::factory_default()`).
- **Comparación**: `difference(a, b)` devuelve el porcentaje de píxeles en los que algún canal difiere en más de 8/255; los tamaños distintos cuentan como 100 %. Un caso falla con **0,5 % o más** (`goldens_of_base_cases`). Si falla, el nuevo renderizado se escribe en el directorio temporal del sistema como `<caso>-new.png` (`nuevo-<nombre>` en `layouts.rs`) para inspeccionarlo, y el test lista juntos todos los casos fallidos.
- **La primera ejecución crea, las siguientes comparan.** Si no existe un fichero dorado, se escribe y el caso pasa.
- **Actualizar los dorados**: `TAPETE_ACTUALIZAR_DORADOS=1 cargo test -p tapete-core --test goldens` (o `--test layouts`) los reescribe. Hazlo solo cuando el cambio visual sea intencionado y esté aprobado; revisa la diferencia en los PNG antes de commitear.
- **Tests de determinismo**: `same_renders_give_same_bytes` comprueba que dos renderizados de un mismo caso son idénticos byte a byte (el PDF y la vista previa dependen del determinismo); `changing_a_pack_color_changes_the_golden` demuestra que editar la paleta de un pack cambia el resultado (protege contra que se ignoren los colores del pack).
- `large_cards_come_out_at_their_size` comprueba que las cartas grandes (planos, planes, Vanguard) se renderizan a su propio tamaño.

### Compatibilidad con versiones anteriores (idiomas de diseño)

Añadir idiomas no puede cambiar lo que ya son los diseños en español e inglés, ni en disco ni en pantalla. Lo fijan tres tests:

- `design::effective::tests::spanish_and_english_fingerprints_are_unchanged`: huellas de render fijas en español e inglés. Si cambiaran, se volverían a pintar todas las cartas diseñadas (cambiaron una vez, con los nombres en inglés de la 4.1.2, así que las cartas diseñadas se repintaron una vez).
- `design::model::tests::old_design_rewrites_with_only_new_names`: `tests/compatibility/design-2.5.9.json` se lee y se vuelve a escribir **idéntico byte a byte salvo los nombres que cambiaron en la 4.1.2** (así no se reescribe nada más de un diseño de antes).
- En el mismo módulo, `other_language_saves_after_es_and_en_and_old_version_reads_it`: un diseño con otro idioma deja `es` y `en` primero, una estructura antigua de dos campos lo sigue leyendo y una clave de un idioma desconocido se ignora.

Véase [Motor del diseñador](Motor-del-diseñador) para `ByLang` y la huella.

### Datos escritos por la 4.1

Tapete 4.1.2 pasó del español al inglés los nombres que se guardan y se intercambian, y estos tests demuestran que una instalación de la 4.1.1 lo conserva todo y que lo que envía se sigue leyendo. Sus ficheros de prueba los escribió código que aún usaba los nombres de la 4.1.1 y **nunca se regeneran**: una versión nueva escribe otros nombres, y reescribirlos tiraría la prueba. Los identificadores de Rust no cambian cuando cambian los nombres guardados, así que cualquier cosa que deje de leerse (y tome en silencio su valor por defecto) sale como diferencia contra los ficheros `expected/`.

| Test | Qué lee |
|---|---|
| `src-tauri/src/compat_4_1.rs` | `src-tauri/tests/compat-4.1/`: una carpeta de datos entera (base de datos con todas las tablas llenas, partida guardada, identidad, temas, letras, packs de marcos, ficheros de amigos…), la identidad sellada como en Android y lo que viaja entre equipos (`.tapdeck`, exportación de la identidad, mensajes de amigos, tramas de pasar decks y de la partida, códigos) |
| `crates/tapete-core/tests/compat_4_1.rs` | Decks, diseños, colecciones, ajustes de impresión, packs de marcos (también de terceros) y los datos incrustados |
| `crates/table_engine/tests/compat_4_1.rs` | Partidas, eventos, vistas, parches, encuentros, resúmenes, listas para jugar y las versiones del catálogo |
| `crates/tapete-core/tests/frame_packs.rs` | Packs de las versiones 2 y 3 escritos con los nombres en español, pintados contra un dorado que hizo el motor que solo los conocía (`compat-4.1/packs/golden/`), y los mismos packs en la versión 4 (`packs-v4/`) |
| `src/lib/__tests__/compat-4.1/preferences.test.ts` | Las preferencias de `localStorage` de la 4.1.1 ([Stores de estado](Stores-de-estado)) |
| `store/db.rs`, `data_folders.rs`, `net/identity.rs` | Las migraciones 13 y 14 con su copia, el movimiento de las carpetas de datos y el de la carpeta de identidad ([Almacenamiento y blobs](Almacenamiento-y-blobs)) |

### Tests ignorados (manuales) y sus variables de entorno

Se ejecutan con `cargo test <ruta> -- --ignored --nocapture`. Necesitan datos locales o la red y nunca forman parte de CI.

| Variable | Usada por | Significado |
|---|---|---|
| `TAPETE_ACTUALIZAR_DORADOS` | `tests/goldens.rs`, `tests/layouts.rs` | Reescribir los dorados en vez de compararlos |
| `TAPETE_CJK` | `goldens::golden_in_japanese` | Ruta de un fichero de Noto Sans JP (la app la baja aparte, así que no está en el repo); compara con `language-ja.png`. Sin la letra, el render lleva `MissingFonts`. |
| `TAPETE_BALATRO` | `tests/common` `pack_balatro()`, `layouts::balatro_matrix`, `goldens::balatro_*` | Carpeta del pack de marcos Balatro (el repositorio de packs aparte) |
| `TAPETE_SALIDA` | igual | Carpeta de salida de las hojas de contacto (por defecto, un directorio temporal) |
| `TAPETE_ORIGINAL` | `goldens::original_with_its_images`, `original_colors` | Carpeta con las imágenes de marcos «Original» descargadas |
| `TAPETE_GF` | `goldens::free_fonts_by_eye`, `design/free_fonts.rs` | Carpeta de los ficheros de Google Fonts libres |
| `TAPETE_AUTOR` | `goldens::balatro_against_the_author` | Los renderizados de referencia del autor del pack con los que comparar |
| `TAPETE_OCR_DATOS`, `TAPETE_OCR_IMG` | `ocr.rs`, `originals.rs` | Carpeta de modelos de OCR y una imagen de prueba |
| `TAPETE_ID_DIR` | `commands/identify.rs` | Carpeta de imágenes para la identificación en lote |
| `TAPETE_IMG` | `imaging/corners.rs` `live_tests` | Una imagen con la que medir el relleno de esquinas |
| `TAPETE_DB`, `TAPETE_DECK` | `scryfall/auto_tokens.rs` `live_tests` | Una copia de una base de datos de la biblioteca y un nombre de mazo para la detección de fichas |
| `TAPETE_PDF_DE_PRUEBA` | `commands/export.rs` `end_to_end` | Dónde dejar el PDF de punta a punta |
| `TAPETE_PACKS_LOCAL` | `design/downloadable_packs.rs` | **Solo compilaciones de depuración**: carga los packs descargables desde una carpeta local en vez de GitHub (no es solo una variable de test) |
| `TAPETE_DATOS`, `TAPETE_CACHE` | `table/sample.rs` `sample_deck`, `big_sample_deck` | Las carpetas de datos y de caché de la app: escribe en esa biblioteca un deck de ejemplo con cartas diseñadas (sin Scryfall), para probar la mesa de juego |
| `TAPETE_SERVER` | `friends/server_tests.rs` | Un servidor de amigos de Tapete en marcha (p. ej. `http://127.0.0.1:1530`) para el test de dos identidades (véase «Amigos: vectores compartidos y el test con el servidor», abajo) |

Otras dos variables no son de tests ignorados, sino que reescriben datos guardados en una ejecución normal: `TAPETE_FIXTURES=1` (los fixtures del protocolo de `src-tauri/src/net/` y los parches de `crates/table_engine`) y `TAPETE_CATALOGO_ESCRIBIR=1` (la instantánea del catálogo de `crates/table_engine`). Las dos se explican más abajo.

Otros ejemplos de `#[ignore]`: descargas en vivo (`design/original.rs` `live_tests`, `downloadable_packs.rs`, `sources/mtgio.rs`, `sources/cockatrice.rs`, `sources/mtgjson.rs`, `scryfall/client.rs`, `scryfall/names.rs`, `themes.rs`, `design/translation.rs`, `design/draft.rs`).

`src-tauri/crates/tapete-core/examples/` (`design.rs`, `prototype.rs`) son visores ejecutables, no tests: `cargo run --release -p tapete-core --example design -- <symbols> <arts> <out> [width]`.

## Tests del motor de la mesa (`crates/table_engine`)

Ubicación: `src-tauri/crates/table_engine/tests/`, con `cargo test -p table_engine` (también entra en `pnpm test:rust`). El crate se compila con `opt-level = 2` en desarrollo para que los tests de propiedad tarden segundos.

| Fichero | Qué es |
|---|---|
| `actions.rs` | Cada acción del catálogo (antes → evento → después). Un `match` exhaustivo y la lista `ALL` fallan si una variante nueva de `Action` no tiene test |
| `property.rs` | 1.000 intenciones al azar (misma semilla → misma huella, las rechazadas no cambian nada), la visibilidad para cada mirador tras cada acción con los parches iguales a la vista entera, 2.000 eventos arbitrarios que nunca hacen `panic` |
| `log.rs` | Deshacer, rehacer, deshacer hasta una línea, permisos de deshacer en línea, invitados que entran tarde, repetición en cualquier `seq`, mulligan, huella; además busca en el código `HashMap<`, `SystemTime`, `Instant::`, `rand::` |
| `setup.rs` | Secciones del deck para la mesa y el reparto |
| `turns.rs` | El orden de los turnos por asientos desde el primer jugador, saltando a los eliminados; la ronda sube al pasar por el primero |
| `teams.rs` | Equipos: quién cuenta como oponente, la vida compartida |
| `formats.rs` | Formatos multijugador: los valores de fábrica, Archenemy, Planechase, el daño de comandante |
| `death.rs` | Quién está fuera de juego (vida, veneno, daño de comandante, con la vida compartida de los equipos) y que la vista lo cuente |
| `matches.rs` | Encuentros: el marcador y el cambio de cartas con el banquillo |
| `summary.rs` | El resumen de la partida: puestos por orden de eliminación, empates, concesiones, equipos |
| `sparring.rs` | El sparring con partidas simuladas (un guion de jugadas: una tierra por ronda, los hechizos que dé el maná, pasar) con cada intensidad: cada una cae en su banda, apagado nunca reacciona, la misma semilla da las mismas reacciones, resolver y deshacer lo devuelve todo, nunca quita tierras básicas |
| `catalog.rs` | Las instantáneas del catálogo (véase abajo) |
| `common/mod.rs` | Decks y partidas de ejemplo, un generador de intenciones al azar y `no_leaks` (las reglas de visibilidad escritas otra vez a mano) |
| `fixtures.rs` | Juega una partida de ejemplo, comprueba en Rust que los parches sobre la primera vista dan la vista final y, con `TAPETE_FIXTURES=1 cargo test -p table_engine --test fixtures`, escribe `src/stores/__tests__/fixtures/table-patches.json` (una primera vista, 60 parches y la vista final). `src/stores/__tests__/table-store.test.ts` los aplica en TypeScript y tiene que llegar a la vista final, así Rust y el store de la pantalla coinciden en los parches. Nada compara el fichero guardado con lo que sale ahora de Rust, así que hay que reescribirlo después de cambiar la vista o los parches |

Algunos módulos del motor tienen además tests unitarios en `src/` (`random.rs`, `list.rs`, `format.rs`, `ids.rs`, `sparring/threat.rs`, `sparring/cards.rs`).

### Las instantáneas del catálogo (`CATALOG_VERSION`)

Los eventos (`Event`, con su `Change`) son lo que guarda el registro de la partida, lo que se manda a los demás jugadores y lo que se repite, así que una repetición o una partida guardada tiene que seguir leyéndose en versiones posteriores. La regla, escrita en `crates/table_engine/src/action.rs`: las variantes de `Action` y `Change` nunca se cambian ni se quitan, y una nueva o cambiada sube `CATALOG_VERSION` (ahora `9`), porque un enum de serde rechaza una etiqueta que no conoce y la red y las repeticiones guardadas comparan la versión. La única excepción fue la versión 9: el mismo catálogo que la 8 con nombres en inglés, y los eventos que escribieron las versiones anteriores se siguen leyendo con alias de serde.

`tests/catalog.rs` (`events_of_every_version_still_read`) lee cada `tests/catalogo/v1.json` … `v<CATALOG_VERSION>.json` y falla si falta uno o si ya no se puede leer. Así que, tras subir la versión, se escribe la instantánea nueva una sola vez con `TAPETE_CATALOGO_ESCRIBIR=1 cargo test -p table_engine --test catalog` (unos 120 eventos al azar de una partida de dos jugadores más una línea de chat, sin las restauraciones de la partida entera) y no se vuelve a tocar. Sin ese fichero el test falla, y ese es el recordatorio.

`tests/catalogo/` queda fuera de Biome (`biome.json`), como `tapete-core/tests/compatibility` y las carpetas `compat-4.1/`, y también `src/stores/__tests__/fixtures`. La carpeta conserva su nombre en español porque la leen los tests de compatibilidad de la 4.1.

La capa de la app y la pantalla de la mesa de juego tienen sus propios tests (`src-tauri/src/table/`, `protocol.rs::table_routes_parse`, `src/features/table/__tests__/`): véase [Mesa de juego](Mesa-de-juego).

## Tests del juego en línea

- `src-tauri/src/net/extra_tests.rs`: partidas en el mismo proceso sobre iroh sin relés (direcciones locales), cada jugador con su sesión en memoria: tres jugadores y 200 jugadas al azar acaban con la misma huella; un invitado que se corta vuelve con la misma partida; un código malo, otra versión o (como jugador) una partida empezada se rechazan; si el host se cae, el siguiente jugador por asiento sigue solo y los demás lo encuentran; con dos jugadores, el que queda espera sin jugar; un host que pierde la red se para y luego se une al nuevo como invitado; y un espectador sigue mirando con el host nuevo (traspaso del anfitrión sin servidor, `net/succession.rs`, con la unidad de tiempo a 40 ms); los espectadores nunca ven la identidad de lo oculto, y solo les llega el movimiento de lo que ven; las imágenes propias llegan a un invitado por el host y una huella cambiada se tira; cada jugador sabe su latencia y si va directo; el reloj del host se calcula aunque el de aquí vaya atrasado; el fantasma de un invitado llega al host y a los demás con su nombre; quien se va aparece como ausente y deja de estarlo al volver; el host se queda la mano de un ausente que no decide; un expulsado queda eliminado, se le corta y no puede volver.
- `net/protocol.rs`: topes de las tramas, el `Hello` primero, cada mensaje de ida y vuelta, JSON y decks rotos, datagramas grandes o rotos, y los ejemplos para otros clientes en `src-tauri/src/net/fixtures/` (`to-host.json`, `from-host.json`, `datagrams.json`), que reescribe `TAPETE_FIXTURES=1 cargo test --lib write_fixtures`.

### Amigos: vectores compartidos y el test con el servidor

El servidor de amigos de Tapete es un proyecto aparte ([Amigos y mensajes](Amigos-y-mensajes)); no interviene en la partida. Lo que mantiene alineados los dos lados:

| Test | Comprueba |
|---|---|
| `friends/signature.rs` `server_vectors_match` | `vectors/signature-v1.json` (formato `tapete-signature-v1`): en cada caso válido la app monta la misma cadena canónica y la misma firma ed25519; los no válidos (`bad_signature`, `bad_key`) tampoco se verifican con `verify_strict` |
| `friends/encryption.rs` `encryption_key_vectors_match` | `vectors/encryption-key-v1.json`: la derivación HKDF de la clave X25519 y su firma, byte a byte |
| `friends/encryption.rs` (los demás) | Cerrar y abrir un mensaje, uno alterado o ajeno no se abre, los límites de tamaño, el número de seguridad es el mismo en los dos lados |
| `friends/notifications.rs` `notification_has_nickname_never_text` | El aviso lleva el apodo y nunca el mensaje |
| `deep_link.rs` | Códigos y enlaces de amigo (`pasted_friend_code`), los enlaces de la web, los esquemas aceptados son los registrados |
| `friends/server_tests.rs`, `#[ignore]` | Contra un servidor en marcha (`TAPETE_SERVER=http://127.0.0.1:1530 cargo test --lib friends::server_tests -- --ignored`): dos identidades nuevas se dan de alta, se hacen amigas, se mandan un mensaje y una invitación cifrados, los confirman y ven el acuse de entrega |

🛑 Los JSON de `src-tauri/src/friends/vectors/` son copia exacta de los `tests/vectors/` del servidor. Si un lado los cambia, hay que cambiarlos en los dos en el mismo trabajo, o la app y el servidor dejan de entenderse. El CI solo ve la copia de la app.

## Los scripts de comprobación

### `scripts/check-translations.mjs` (`pnpm i18n`)

Vigila el contrato de i18n: el texto de la interfaz se escribe en inglés dentro de `t("...")`, y cada diccionario (`src/i18n/<código>/<área>.json`, fundido por `load.ts`) se indexa por **la cadena fuente en inglés**. Como `t()` cae en silencio a un respaldo (el idioma, luego el diccionario inglés, luego la propia clave), una traducción que falta compila y se pinta bien y solo se vería con la app en ese idioma; este script es la forma de enterarse. Hace esto:

1. Reúne las cadenas pedidas: cada literal entre comillas dobles de `t("...")` y `markForTranslation("...")` en `src/**/*.ts(x)` (salta `bindings`, `node_modules`, las carpetas que empiezan por punto, los `*.test.ts(x)` y el propio `src/i18n/`).
2. Lee la tabla de idiomas de `src/lib/languages.ts`, que es código y por eso se transpila con `typescript`. Luego carga cada carpeta de diccionario parseando sus `.json` con `JSON.parse` (los plurales llegan como datos reales) y revisa su texto en bruto por si una clave se repite en el mismo fichero, cosa que `JSON.parse` esconde. Las carpetas que empiezan por `_` (como `__tests__`) se saltan.
3. En cada idioma, **falla** si: falta su carpeta; una cadena pedida no tiene entrada; una clave está en dos áreas (al fundir ganaría la última en silencio) o repetida en un mismo fichero; falta un fichero de área del diccionario inglés; los marcadores `{x}` no son los de la clave fuente (también en cada forma de un plural); hay un plural en una clave sin `{n}`; o a un plural le falta, o le sobra, una categoría de `Intl.PluralRules(locale)` de su idioma. Una carpeta que no es de ningún idioma de la tabla también es un error. El inglés (la fuente, `en/`) tiene una regla más: cada valor, o el `other` de su plural, tiene que ser la clave sin su `##contexto`.
4. **Avisa** (sin fallar) de las entradas que nadie pide y de los valores idénticos al inglés (sin contar los nombres de marca de `ALLOWED_IDENTICAL` del script ni las claves de un `src/i18n/<código>/identical.json` opcional). `--detail` lista cada aviso; si no, solo sale cuántos hay.

Sus partes puras (`readRequested`, `readLanguageTable`, `readDictionaries`, `checkLanguage`) se exportan y se prueban en `scripts/__tests__/check-translations.test.mjs`.

Trampas: solo se ven los literales entre comillas dobles directamente dentro de `t(...)`; un `t(` con una plantilla literal o una variable no se comprueba. `markForTranslation("...")` (función identidad, `src/components/language-provider.tsx`) existe para marcar textos que viven en tablas de datos y se traducen en otro sitio (por ejemplo `TEXTS` en `src/lib/errors.ts`). Véase [Internacionalización](Internacionalización).

### `scripts/no-hover-only.mjs` (`pnpm check:touch`)

Falla si un `.ts`/`.tsx` de `src/` escucha algo que solo existe con ratón (las props y los eventos de `addEventListener` de la tabla de puertas) sin decir cómo se hace con el dedo. Cada uso lleva un comentario `// touch: ...` (o `{/* touch: ... */}`) en su línea o en las tres anteriores, p. ej. pulsación larga, un toque, un botón «...». Se saltan `components/ui/` y `components/native-tooltips.tsx` (de solo lectura, heredados) y `__tests__`/`bindings`. Motivo: en una pantalla táctil no hay «ratón encima» ni clic derecho, y lo que solo se alcanzaba así se volvía inalcanzable. El comentario obliga a plantearlo al escribir el manejador. Los sitios que aún esperan su camino táctil lo dicen en el comentario hasta que alguien lo resuelve. Véase [Móvil](Móvil).

### `scripts/i18n-add.py`

No es una puerta sino la forma de añadir cadenas: `python3 scripts/i18n-add.py <área>` lee JSON por stdin (`{ "English source": { "es": ..., "fr": ..., ... los otros 14 idiomas } }`, un plural como `{ one, few, many, other }` por idioma) y añade cada cadena a `src/i18n/<código>/<área>.json` en los 15 idiomas (el inglés repite la clave salvo que `"en"` dé su plural). Toma un `flock` sobre `src/i18n/.lock`, de modo que varias personas o sesiones pueden añadir cadenas a la misma área a la vez sin pisarse; una clave que ya existe se deja como está, y rechaza una entrada a la que le falte un idioma. Después `pnpm i18n` comprueba el resultado ([Internacionalización](Internacionalización)).

### `scripts/no-native-title.mjs` (`pnpm check:title`)

Falla si un `.tsx` bajo `src/` pone `title=` en una etiqueta HTML en minúsculas (salvo `iframe`/`frame`, donde es el nombre accesible) o en un componente que reenvía sus props al DOM (`PASS_TO_DOM`: `Table*`, `Badge`, `Label`, `Button`). Motivo: en Linux el tooltip nativo de `title` lo dibuja GTK con los colores del sistema y parece una ventana ajena; barridos a mano, volvieron en un día. La herramienta correcta es `Tooltip` (`src/components/ui/tooltip.tsx`) o `WithTooltip`. Una red de seguridad en ejecución, `NativeTooltips` (`src/components/native-tooltips.tsx`), convierte los que se cuelen. Los componentes propios con una prop `title` (por ejemplo `SettingCard`) no se señalan porque no renderizan un atributo nativo.

### Knip (`pnpm check:knip`)

Configuración en `knip.json`: las entradas son `scripts/**/*.{ts,mjs,js}` y `src/**/*.test.{ts,tsx}`; los ficheros del proyecto, `src/**/*.{ts,tsx}` y `scripts/**/*.{ts,mjs,js}`. Los exports, tipos, miembros de enum y duplicados sin usar están **desactivados** (`rules`), así que Knip va de *ficheros* y *dependencias* sin usar. `src/bindings/**` se ignora; `tw-animate-css` y `tailwindcss` son dependencias en la lista blanca (se consumen desde CSS), igual que `@iconify/json` (solo la lee `scripts/bundle-icons.mjs`, desde `node_modules`), y los binarios `rustfmt` (configuración de lint-staged) e `inkscape` (`scripts/emoji-noto.mjs`) están en la lista blanca.

## Git hook (red de seguridad local)

`.husky/pre-commit` ejecuta lint-staged (arregla automáticamente los ficheros en staged) y luego, según lo que haya en staged, `tsc --noEmit` + `i18n` + `check:title` para TypeScript y `check:clippy` para Rust. Es rápido a propósito; `vitest`, `knip`, `cargo test` y `check:biome` sobre todo el repo se dejan para `pnpm check` y CI. Detalles en [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo).

## GitHub Actions

### `ci.yml` (nombre `ci`)

Disparadores: `push` a `main` y cada `pull_request`. Un solo job, `checks`, en `ubuntu-22.04`:

1. `actions/checkout`.
2. Instalar las bibliotecas de Linux de Tauri (`libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf`) con `awalsh128/cache-apt-pkgs-action@v1`, que guarda en caché los `.deb`: el mirror de Ubuntu a veces baja a unos 50 kB/s y esos 55 MB tardaban hasta 20 minutos, cuando el resto del CI tarda unos 3. (`release.yml` sigue usando un `apt-get install` normal.)
3. `pnpm/action-setup@v4` (versión tomada de `packageManager`), `actions/setup-node@v4` (Node 22, caché de pnpm).
4. `dtolnay/rust-toolchain@stable` con `clippy` y `rustfmt`, y `swatinem/rust-cache@v2` (workspace `src-tauri -> target`).
5. `pnpm install --frozen-lockfile`.
6. `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy`, `pnpm test:rust`.
7. Paso «No OpenSSL in the tree»: `! cargo tree --manifest-path src-tauri/Cargo.toml -i openssl 2>/dev/null` solo pasa cuando el crate no está en el árbol. Por qué: la red es `reqwest` con `rustls` (`default-features = false`); OpenSSL complicaría las compilaciones multiplataforma y los instaladores.

Como el toolchain es la *última stable* (no fijada), una nueva versión de Rust puede introducir avisos nuevos de clippy y hacer fallar CI sin ningún cambio de código; el mantenedor ejecuta el clippy de la última stable antes de enviar cambios.

### `release.yml` (nombre `release`)

Solo manual (`workflow_dispatch`), a propósito sin disparar por etiquetas: publicar el borrador crea la etiqueta, y un disparador por etiqueta lo reconstruía todo otra vez. Permisos `contents: write`. Una matriz con `fail-fast: false`:

| Plataforma | `args` |
|---|---|
| `ubuntu-22.04` | ninguno |
| `windows-latest` | ninguno |

Cada entrada de la matriz: checkout, bibliotecas de Linux (solo en Linux), pnpm, Node 22, Rust stable, caché, `pnpm install --frozen-lockfile`, y después `tauri-apps/tauri-action@v0` con `tagName: v__VERSION__`, `releaseDraft: true` y los secretos de firma. **No** ejecuta las puertas de tests: `scripts/release.mjs` espera a la ejecución de CI del commit de la versión antes de lanzarlo. Todo el detalle en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

macOS lo compila `release-macos.yml` (`macos-26-intel`, un trabajo por arquitectura), que se lanza a la vez y al que nunca se espera; `release-macos-retry.yml` lo relanza si GitHub no tenía máquina. A la vez que la matriz corre otro trabajo, `android` (`ubuntu-24.04`; solo espera al borrador antes de subir): Java 21, plataforma 37 del SDK de Android, build-tools 36.0.0 y NDK 28.2 con `sdkmanager`, Rust con `aarch64-linux-android`, una clave de firma escrita desde los secretos `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` y `ANDROID_KEY_BASE64` (el trabajo falla antes si falta alguno y borra la clave al final), `pnpm tauri android build --apk --target aarch64 --ci` (con los símbolos recortados para bajar la librería de unos 100 MB a 72 MB), comprueba que el APK está firmado (`apksigner verify`) y lleva el `versionCode` esperado, lo firma para el actualizador con `--app-version` y sube el APK y su `.sig` al borrador. No toca `latest.json`. `ci.yml` nunca compila Android: solo lo hace este trabajo, y solo en una release, así que su primera ejecución en GitHub es la primera prueba de su YAML.

## Auditoría de dependencias

`.github/workflows/audit.yml` pasa `cargo audit` y `pnpm audit --prod` los lunes y a petición, **aparte del CI**: un aviso nuevo de una dependencia no pone en rojo un push que no ha tocado nada ni frena una release. Las excepciones están en `src-tauri/.cargo/audit.toml`, cada una con su motivo: hoy, las cuatro de `zip` 4, que solo trae `tauri-plugin-updater` y que solo abre paquetes tras comprobar su firma minisign. Se quitan cuando el plugin cambie de versión.

Todas las acciones van fijadas por SHA con la versión en un comentario (una etiqueta se puede mover, y un workflow con las claves de firma no debería seguirla). `dtolnay/rust-toolchain` necesita entonces `toolchain: stable` escrito, porque si no saca la versión de la referencia. `.github/dependabot.yml` propone las acciones cada mes y, de cargo y npm, solo arreglos de seguridad (que además hay que activar en los ajustes del repositorio).

## Dónde añadir tests

| Si cambias | Añade un test en |
|---|---|
| Lógica pura (análisis, geometría, imagen, estadísticas, diseñador) | `src-tauri/crates/tapete-core/src/<módulo>.rs` (`#[cfg(test)]`), o un dorado si es visual |
| Un cambio visual en el renderizado de cartas | Actualiza los dorados de forma deliberada (véase arriba) |
| Un comando de Tauri o el comportamiento del store/BD | El `#[cfg(test)]` del módulo en `src-tauri/src/...`, usando un `AppState` temporal |
| Parsers de red | Un fixture guardado junto al módulo, más un test en vivo con `#[ignore]` |
| Una acción de la mesa de juego (variante de `Action`/`Change`) | Su caso en `crates/table_engine/tests/actions.rs` (sin él el `match` exhaustivo no compila), más subir `CATALOG_VERSION` y su `tests/catalogo/v<N>.json` |
| Un cambio en cómo se firman las peticiones de amigos o cómo se deriva la clave de cifrado | Los vectores compartidos de `src-tauri/src/friends/vectors/` **y** el mismo cambio en los `tests/vectors/` del servidor (tienen que ser iguales) |
| Lógica de stores/lib del frontend | `__tests__/` junto al código, simulando `@/lib/ipc` |
| Algo que solo hace un móvil (una rama `cfg(mobile)`, un fichero como `content://`) | Un test de Rust contra un simulado (`FileAccess` en `file_access.rs`) y `pnpm check:clippy-android` para la rama en sí; la parte de Kotlin se prueba en el emulador |
| Un manejador solo de ratón | Un comentario `// touch: ...` (la puerta) y una función pura para el gesto, probada con Vitest |
| Una cadena nueva de la interfaz | Una entrada en el `src/i18n/<código>/<área>.json` correspondiente de cada idioma (la puerta te lo dirá) |

## Véase también

- [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo), [Convenciones](Convenciones)
- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)
- [Motor del diseñador](Motor-del-diseñador), [Packs de marcos](Packs-de-marcos), [Internacionalización](Internacionalización)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Juego en línea](Juego-en-línea)
- [Móvil](Móvil)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
