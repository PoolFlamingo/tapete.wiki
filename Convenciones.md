# Convenciones

[English](Conventions) · **Español**

Las reglas que sigue el código, cada una con su motivo, y cómo viaja un cambio típico desde Rust hasta la pantalla. La mayoría de las reglas las hace cumplir una puerta (Biome, clippy, `scripts/*.mjs`, tests); el resto son convenciones de revisión marcadas en los comentarios del código con el emoji de regla dura.

Cuando una regla la hace cumplir una herramienta, se nombra la herramienta para que veas exactamente qué rechazará. Véase [Tests y CI](Tests-y-CI) para las puertas y [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) para saber cómo ejecutarlas.

## Reglas de arquitectura

| Regla | Motivo | La hace cumplir |
|---|---|---|
| **Todo lo pesado vive en Rust**: análisis de la lista, Scryfall, descargas, caché, geometría de página, procesado de imagen, PDF, estadísticas. React solo pinta y guarda el estado de pantalla. | Una sola implementación, velocidad nativa en todos los núcleos, salida determinista y un webview que nunca toca la red. | Revisión; la CSP de `src-tauri/tauri.conf.json` solo permite `connect-src` a `ipc:`; el fichero de capacidades no tiene permiso `fs` |
| **Una sola geometría para pantalla y papel.** `PagePlan` (milímetros) lo calcula `tapete-core::layout` y lo consumen tanto la vista previa como el PDF. La pantalla nunca recalcula posiciones. | Lo que ves tiene que ser lo que se imprime. Una segunda geometría en TypeScript acabaría desviándose. | Revisión; el plan lo trae `compute_page_plan` a `src/stores/plan-store.ts` |
| **Las imágenes de los mazos viven en el almacén de blobs** (`app_data_dir/blobs/`, direccionadas por SHA-256), no en la caché. La caché (`app_cache_dir/renders/`) solo guarda derivados y se puede borrar en cualquier momento. | Los mazos dependen de sus imágenes; vaciar la caché nunca debe romper un mazo. | `BlobStore::gc` (`src-tauri/src/store/blobs.rs`); test `clearing_cache_keeps_deck_images` en `src-tauri/src/commands/library.rs` |
| **La vista previa desmonta las imágenes de las páginas que no se ven** (IntersectionObserver cuyo `root` es el viewport del `ScrollArea` compartido). | Los mazos de cientos de cartas, si no, mantendrían cientos de imágenes decodificadas. | Revisión; véase [Vista previa en vivo](Vista-previa-en-vivo) |
| **`tapete-core` es puro**: sin Tauri, sin red, sin base de datos; tiene sus propios tipos de error y la app los convierte a `AppError`. | Tests rápidos (`cargo test -p tapete-core` en segundos), reutilización y una frontera dura contra los efectos secundarios. | `src-tauri/crates/tapete-core/Cargo.toml` simplemente no tiene esas dependencias |
| **`src-tauri/src/lib.rs` solo arranca y registra comandos**; cada área tiene su `src-tauri/src/commands/<área>.rs`. No debe crecer. | El `lib.rs` de un proyecto hermano anterior llegó a unas 12 000 líneas. | Revisión |
| **Los errores son códigos, nunca prosa.** Los comandos devuelven `Result<T, AppError>` (`{ code, params }`); la pantalla traduce con `useLang().message(e)`. Rust nunca escribe texto para el usuario. | La interfaz puede estar en cualquiera de sus idiomas; un único sitio (`src/lib/errors.ts`) es dueño de la redacción. | Sistema de tipos: `AppError`/`ErrorCode` en `src-tauri/src/error.rs`; véase [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| **Los tipos compartidos vienen de Rust**: `#[derive(TS)] #[ts(export)]`, y luego `pnpm bindings` escribe `src/bindings/`. Nunca se editan esos ficheros a mano. | Una única fuente de verdad para el formato de transmisión. | `.cargo/config.toml` (`TS_RS_EXPORT_DIR`); Biome y Knip ignoran la carpeta |
| **La pantalla habla con Rust solo a través de `src/lib/ipc.ts`** (`call()` y `on()`), nunca con un `invoke` suelto. | La interfaz `Commands` hace que el compilador compruebe los nombres y tipos de los comandos. | Revisión; solo `ipc.ts` importa `invoke` |
| **La vista web nunca sale a internet.** Toda la red es de Rust. La única excepción es la galería de la comunidad de tweakcn, que se ve en un iframe del diálogo de temas (`frame-src https://tweakcn.com` en la CSP); el tema se sigue bajando por Rust. Todas las descargas externas pasan por `sources::ExternalFetcher` (lista cerrada de host+ruta, redirecciones vueltas a comprobar, tope de tamaño, imágenes siempre decodificadas y recodificadas). | Seguridad y privacidad; la CSP lo prohíbe de todos modos. Decodificar y recodificar elimina cualquier cosa hostil de los ficheros de terceros. | CSP; `src-tauri/src/sources/` (véase [Fuentes externas](Fuentes-externas)) |
| **Los diálogos de ficheros solo a través de `src/lib/dialogs.ts`** (`openForImport`, `saveForExport`). | Recuerdan por separado las últimas carpetas de importar y de exportar (guardadas en Rust: `commands/folders.rs`, `app_settings`). | Revisión |
| **Los trabajos largos siguen un único patrón** (abajo). | La interfaz puede mostrar el progreso, cancelar y bloquear acciones que entren en conflicto. | `src-tauri/src/jobs.rs`, `src/lib/jobs.ts` |
| **El encuadre de la imagen estira** al hueco exacto (`imaging::frame`) y recorta solo si la proporción difiere en más de un 15 % (`MAX_STRETCH`). | Es preferible una ligera deformación a perder ilustración o dejar huecos. | Tests en `imaging/frame.rs` |

### El patrón de los trabajos largos

Un comando que tarda más de un instante devuelve de inmediato un `job_id` numérico y trabaja en `spawn_blocking`:

1. `let (job_id, cancelled) = state.jobs.register();` (una bandera de cancelación, `jobs.rs`).
2. Dentro de la tarea, `let _job_guard = state.start_job();` marca la app como **ocupada** mientras viva la guarda (`AppState::is_busy()`).
3. El progreso sale como eventos `area://progress` y el final como `area://done`, ambos con `job_id`; `job_cancel`/`export_cancel` voltea la bandera.
4. El frontend usa `runJob(progressEvent, doneEvent, launch, onProgress)` de `src/lib/jobs.ts`, que **se suscribe antes de lanzar** (un trabajo corto puede terminar antes de que el `invoke` devuelva su id; los eventos tempranos se almacenan en un búfer por id).

Estar ocupado bloquea `update_install` y `blob_gc` con `ErrorCode::Busy`. Ejemplo: `export_pdf` en `src-tauri/src/commands/export.rs`.

## Sistema de diseño (heredado del proyecto hermano)

El sistema de temas, las skins (Hera, Zeus), los materiales, `src/themes.css` (tweakcn), `src/lib/themes.ts` y `src/components/theme-provider.tsx` se han traído sin cambios, así que sus convenciones se aplican:

| Regla | Motivo |
|---|---|
| Radio 14 px, densidad 10 px (`p-2.5`, `gap-2.5`), texto base `text-xs` | Coherencia visual; la app es densa por diseño |
| Todo lo que tiene forma de carta lleva `rounded-card` (`src/index.css`: `border-radius: 5.04% / 3.61%`, una esquina de 3,175 mm sobre 63 × 88 mm), nunca `rounded-[5%]` | Un solo porcentaje es una parte del ancho en horizontal pero del **alto** en vertical, así que la esquina salía de unos 4 mm de alto y se comía el borde de la carta |
| **El scroll siempre usa el `ScrollArea` compartido** (`src/components/ui/scroll-area.tsx`), nunca `overflow-auto` en código nuevo | Barras de scroll coherentes y comportamiento de scroll virtual en WebKitGTK; el `root` del IntersectionObserver es su viewport |
| Las listas cuyos items tienen borde o anillo llevan padding `p-1` | Para que el contenedor de scroll no corte los anillos |
| **Nada de `title=` nativo**; usa `<Tooltip>` o `WithTooltip` (`src/components/ui/with-tooltip.tsx`) | GTK dibuja los tooltips nativos con los colores del sistema. Lo hace cumplir `pnpm check:title` (`scripts/no-native-title.mjs`) |
| **Iconos con `<Icon icon="prefijo:nombre">`** (`src/components/icon.tsx`), nunca `lucide-react` fuera de `src/components/ui/`; tras añadir un id, `pnpm icons` | Un solo componente para los iconos de Iconify propios de la app (incluidos, sin red) y los que elige la persona; `pnpm check:icons` falla si `src/lib/icons/bundled.ts` no está al día. Véase [Iconos](Iconos) |
| `WithTooltip` debe ser el envoltorio **exterior** de otro `*Trigger asChild` de Radix | Si no, se rompe la fusión de refs y manejadores de Slot y el desplegable o popover deja de abrirse (documentado al principio de `with-tooltip.tsx`) |
| Prueba el scroll y las animaciones en **WebKitGTK**, no en Chrome | WebKitGTK es el webview real de Linux y se comporta de otra manera |
| El texto **no se puede seleccionar** (regla en `src/index.css`); solo los campos y los cuadros de copiar llevan `select-text` | Es una app de escritorio, no un documento; WebKit se niega a seleccionar dentro de un input si algún ancestro tiene `user-select: none`, así que se restaura de forma explícita |
| **Los modales son 100 % opacos** con cualquier material o skin (regla al final de `src/index.css`) | Con materiales de cristal o mate y la skin Hera, un diálogo dejaba ver el contenido de detrás y costaba leerlo; la regla del final de `src/index.css` fuerza el color de la tarjeta y quita el desenfoque de fondo de `[data-slot="dialog-content"]` |
| `theme-provider.tsx` es de solo lectura; solo acepta temas presentes en `THEMES`; los temas de tweakcn instalados se añaden al arrancar con `src/lib/installed-themes.ts` | Mantiene intacto el fichero heredado para poder resincronizarlo |
| Un diálogo con un proceso largo o un estado sin guardar propio lo declara con `useCloseGuardState({ inProgress, unsaved })` (`src/lib/open-dialogs.ts`), con los mismos valores que pasa a `DialogContent` como `busy` / `unsavedChanges` | Cerrar toda la app pregunta por esos diálogos ([Ajustes y shell](Ajustes-y-shell)). Es un hook por diálogo porque `DialogContent` no puede informarlo: **los ficheros de `src/components/ui/` son de solo lectura** (heredados), así que no se editan |
| Un **botón desactivado dice por qué** en su tooltip (`WithTooltip` alrededor de un `span`, porque un botón desactivado no recibe eventos del puntero): «Elige un deck.», «El deck está vacío.»… | Un botón gris sin motivo parece roto |
| **Las acciones destructivas o irreversibles confirman** con `ConfirmDialog` (`destructive`): borrar un preset o el índice de nombres, expulsar a alguien de una partida, dejar el servicio de amigos. Los cambios fáciles de deshacer no preguntan, ofrecen «Deshacer» en el aviso (quitar cartas, «Auto ordenar») | Un clic perdido no debe costar trabajo, pero las ediciones de siempre no deben frenarse con diálogos |
| **Las acciones lentas enseñan que están ocupadas**: el botón se desactiva con el icono girando mientras dura (`useBusy` en `src/lib/use-busy.ts`, o estado local), y una carga que puede fallar enseña su error con «Reintentar» en su sitio (`LoadState`) | Sin envíos dobles, y un fallo nunca es un callejón sin salida que obliga a cerrar y abrir el diálogo |
| La ventana arranca oculta con fondo oscuro; se muestra cuando la página ha terminado de cargar (`on_page_load` en `src-tauri/src/lib.rs`) y `main.tsx` también llama a `show()` sobre la ventana | Evita un destello blanco |

Véanse [Temas y skins](Temas-y-skins) y [Arquitectura del frontend](Arquitectura-del-frontend).

## Móvil y táctil

Una sola interfaz que cambia de disposición por formato; nunca hay «pantallas de móvil» aparte y el escritorio no cambia. La referencia es [Móvil](Móvil); estas son las reglas que debe cumplir un cambio:

- **El formato** sale de `useFormFactor()` (`src/lib/form-factor.ts`), y «¿es Android o iOS?» de `src/lib/platform.ts`. Nunca se adivina por el user agent.
- **Nada funciona solo con el ratón.** Todo lo de pasar el ratón por encima o el clic derecho necesita su camino con el dedo (pulsación larga, un toque o un botón «⋯») y lo dice en un comentario `// touch: …`; `pnpm check:touch` falla si no. Un gesto por elemento: un elemento se arrastra **o** abre un menú con la pulsación larga, nunca las dos cosas.
- **Los objetivos táctiles** miden al menos 2,5 rem (unos 43 px con el texto táctil al 108 %) y la disposición respeta las zonas seguras y el teclado (`dvh`, `visualViewport`).
- **Los diálogos** son `AdaptiveDialog` (a pantalla completa en móvil), los paneles son `Sheet`, y un diálogo con secciones usa `SectionList`. El botón «atrás» de Android cierra primero la capa de Radix de arriba; un diálogo con secciones vuelve con `onEscapeKeyDown`.
- **Los tooltips** con información de verdad usan `WithHelp` o `TapHelp`; un botón con solo un icono lleva siempre `aria-label`.
- **Los ficheros** que elige la persona pasan por `src-tauri/src/file_access.rs` (en Android son URIs `content://`); lo que solo hace Android se llama desde Rust por `src-tauri/src/android.rs`.
- **El TLS** se configura solo en `src-tauri/src/tls.rs`.
- Los cambios visuales se comprueban en el emulador, en tamaño de móvil y de tableta ([Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)).

## Internacionalización

- **Todo el texto de la interfaz pasa por `t()` con la cadena fuente en inglés como clave**; cada traducción va en `src/i18n/<código>/<área>.json` de cada idioma de la interfaz (`en/` repite la fuente y lleva las formas de plural del inglés; los términos siguen `src/i18n/GLOSSARY.md`). Cuando un mismo texto inglés necesita dos traducciones, la clave lleva un sufijo `##contexto` (`Storage##counter`), que nunca se muestra. `pnpm i18n` falla si falta alguna, si una clave está duplicada entre ficheros de área o si no cuadran los marcadores o las formas de plural. Las cuentas que se pasan a `t()` son números (sin `toLocaleString`/`toFixed`): `t()` las formatea y elige la forma del plural.
- Los textos que viven en tablas de datos y se traducen en otro sitio se envuelven en `markForTranslation("...")` (función identidad) para que el comprobador los vea (por ejemplo, los textos de error de `src/lib/errors.ts`).
- Las variables usan marcadores `{name}`: `t("Downloading {version}…", { version })`.
- El idioma de fábrica es el inglés (clave de `localStorage` `tapete.lang`); `t()` recurre al inglés (la cadena fuente) cuando no existe traducción, por eso importa la puerta.
- El README está en inglés con una copia en español, `README.es.md`: cualquier cambio va a los dos, con las mismas secciones y capturas (capturas inglesas en `docs/screenshots/en/`, españolas en `docs/screenshots/`).

Detalles: [Internacionalización](Internacionalización).

## Estilo de código

| Aspecto | Convención |
|---|---|
| Sangría | **Tabuladores** en todo el TS/JS/JSON/CSS (Biome, `.editorconfig`); **cuatro espacios** en Rust (rustfmt). Motivo: los tabuladores son un byte por nivel; rustfmt reformatea ficheros enteros con su propio valor por defecto, así que pelearse con él haría que el editor y `cargo fmt --check` se contradijeran |
| Formato de Rust en los hooks | `rustfmt --edition 2021` sobre los ficheros en staged; nunca `cargo fmt` en lint-staged (véase [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)) |
| Lints | Clippy con `-D warnings`. **Nada de `unwrap()`/`expect()` fuera de tests** (`#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` en los dos crates de Rust). Usa `?`, `ok_or_else` o `AppError` |
| Permitir un lint | Solo localmente con `#[allow(clippy::...)]` y un comentario que diga por qué; nunca `--no-verify` |
| Idioma del código | El código va en **inglés**: identificadores, nombres de fichero, comentarios, comentarios de documentación y mensajes de commit, y los nombres que se guardan en disco o se mandan entre equipos. Los nombres que la 4.1 escribía en español se siguen leyendo (alias de serde, módulos `*_legacy.rs`, `src/lib/stored-prefs.ts`, `data_folders.rs`, migraciones 0013 y 0014), y los invariantes que no se renombran nunca (identificador, ALPN, códigos, `.tapdeck`…) se quedan como están. El español solo queda en `src/i18n/es/` y en la documentación en español (`README.es.md` y las páginas españolas del wiki). Los tipos que cruzan la frontera usan camelCase (`#[serde(rename_all = "camelCase")]`), p. ej. `DeckCard`, `PagePlan`, `PrintSettings` |
| Marcador de regla dura | Los comentarios que enuncian una restricción innegociable empiezan con el emoji de señal de stop; búscalo con grep para encontrar las invariantes de un fichero |
| Nombres de comandos | `snake_case`, `<área>_<acción>`: `deck_save`, `card_search`, `update_check`, `design_save` |
| Nombres de eventos | `<área>://progress` y `<área>://done`: `export://progress`, `identify://done`, `update://progress` |
| Stores | Zustand, uno por responsabilidad en `src/stores/`; selectores por campo (`useUi((s) => s.autoUpdate)`) |
| Carpetas de features | `src/features/<área>/`, con la lógica pura separada de los componentes en ficheros `.ts` para que Vitest pueda probarla sin renderizar |
| Alias de rutas del frontend | `@/` es `src/` |
| Código sin usar | Knip falla ante ficheros/dependencias sin usar; `src/bindings/` está exento |
| Valores por defecto que recordar | Valores de impresión de fábrica: 2 mm de separación, sin sangrado, guías de corte apagadas, «rellenar las esquinas» apagado (las esquinas transparentes se imprimen del color del papel; `corners::fill` solo se ejecuta si se activa) |

## Dependencias y plataforma

- **Sin OpenSSL**: `reqwest` usa `rustls` con `default-features = false`; CI falla si `cargo tree -i openssl` encuentra algo.
- **Licencias compatibles con la GPL-3.0**: Tapete es `GPL-3.0-or-later`, así que cada crate o paquete de npm que se distribuye necesita una licencia compatible (MIT, Apache-2.0, BSD, ISC, MPL-2.0…; nunca GPL-2.0-only, SSPL, BUSL, privativa ni CC NC/ND). Cómo comprobarlo, en [Licencia](Licencia).
- **pnpm 12, no npm**, con `minimumReleaseAge: 1440` y `allowBuilds` en `pnpm-workspace.yaml`; regenera el lockfile con la versión de `packageManager`.
- `rusqlite` se compila con SQLite `bundled` para que las tres plataformas se comporten igual. `zip` usa solo deflate (Rust puro). El OCR usa `ocrs` (Rust puro); los modelos se descargan en el primer uso, no se incluyen.
- El contenido que no debe ir en los instaladores (marcos «Original» de Card Conjurer, packs descargables como Balatro, letras libres, letras de los temas de tweakcn) se **descarga bajo demanda con un commit fijado y un SHA-256 por fichero** y se guarda bajo `app_data_dir`. Véase [Packs de marcos](Packs-de-marcos).

## Cómo fluye un cambio típico

Añadir una función que necesita datos de Rust, de abajo arriba:

```mermaid
flowchart TD
    A["1. tapete-core: lógica pura + tests unitarios"] --> B["2. crate de la app: comando en commands/area.rs"]
    B --> C["3. registrarlo en generate_handler de lib.rs"]
    C --> D["4. derive TS en los tipos nuevos, pnpm bindings"]
    D --> E["5. entry en Commands de src/lib/ipc.ts"]
    E --> F["6. acción del store (src/stores) o ayudante puro + vitest"]
    F --> G["7. componente en src/features/area, texto vía t()"]
    G --> H["8. traducciones en src/i18n/codigo/area.json"]
    H --> I["9. pnpm check + puertas de Rust"]
```

1. **Primero, la lógica pura.** Si es determinista (análisis, geometría, estadísticas, imagen), ponla en `src-tauri/crates/tapete-core/src/<módulo>` con tests `#[cfg(test)]` (un dorado si es visual; véase [Tests y CI](Tests-y-CI)). Dale su propio tipo de error.
2. **El comando.** En `src-tauri/src/commands/<área>.rs`: `#[tauri::command]`, recibe `State<'_, AppState>` (y `AppHandle` para los eventos), devuelve `AppResult<T>`. Convierte los errores del núcleo en `AppError` con un código y parámetros `.with("detail", ...)`. Para trabajo largo usa el patrón de trabajos de arriba.
3. **Regístralo** en la lista `tauri::generate_handler![...]` de `src-tauri/src/lib.rs`. Olvidarlo compila, pero falla en tiempo de ejecución con un comando desconocido.
4. **Tipos**: añade `#[derive(Serialize, TS)] #[serde(rename_all = "camelCase")] #[ts(export)]` a los tipos nuevos de petición/respuesta (usa `#[ts(type = "number")]` para los campos `u64`, como hace `UpdateProgressEvent`), y ejecuta `pnpm bindings`.
5. **`src/lib/ipc.ts`**: importa el tipo generado y añade el comando a la interfaz `Commands` (`args`, `result`), y cualquier evento a `Events`.
6. **Estado**: una acción de un store de Zustand que haga `call()` al comando, o un ayudante puro junto a la feature (que se pueda probar con tests). Los errores se guardan como `AppError` en bruto y se traducen en el borde con `message(e)`. Simula `@/lib/ipc` en el test del store, como hace `src/stores/__tests__/update-store.test.ts`.
7. **El componente** en `src/features/<área>/`: primitivas compartidas de `ui/`, densidad y tamaño de texto de las reglas de diseño, `ScrollArea` para el scroll, `WithTooltip` para las ayudas, `t("English text")` para cada cadena.
8. **Traducciones** en el `src/i18n/<código>/<área>.json` correspondiente de cada idioma de la interfaz (también `en/`, con sus formas de plural).
9. **Puertas**: `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy`, `pnpm test:rust`.

Ejemplo trabajado: el actualizador. `src-tauri/src/updater.rs` (lógica y envoltorio del plugin), luego `src-tauri/src/commands/updater.rs` (cuatro comandos, evento de progreso `update://progress`, guarda `Busy`), luego el registro en `lib.rs`, luego las entradas de `src/lib/ipc.ts`, luego `src/stores/update-store.ts`, luego `features/shell/auto-update.tsx` y `features/settings/updates.tsx`, luego las cadenas en `src/i18n/<code>/`. Véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

### Datos persistidos

- Los cambios de esquema van en una nueva migración de SQLite numerada (nombres como `0013_english_names.sql`); algunas columnas por mazo (fijado, notas, portada, idioma a mano) **no tocan `updated_at`** a propósito, para que las ediciones cosméticas no reordenen el orden por «modificado». Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).
- Los campos nuevos en los tipos de mazo guardados son **opcionales** (se añaden como campos opcionales o claves opcionales, no como variantes nuevas de enum) para que las versiones antiguas de la app sigan abriendo mazos más nuevos. Ejemplo: `CardSource::Custom { scryfallId?, external? }`. Véanse [Modelo del mazo](Modelo-del-mazo) y [Formato del paquete de mazo](Formato-del-paquete-de-mazo).
- Las preferencias del usuario viven en `ui-store` (persistido de forma selectiva) o en `app_settings` de Rust (`app_setting_get`/`app_setting_set`); los anchos de los paneles usan el almacenamiento de `react-resizable-panels`.

## Lista de comprobación de revisión

- [ ] El trabajo pesado está en Rust; el frontend solo hace `call()`.
- [ ] Nada de `unwrap`/`expect` fuera de tests; los errores son códigos `AppError`.
- [ ] Tipos de Rust nuevos exportados, `pnpm bindings` ejecutado de nuevo, `ipc.ts` actualizado.
- [ ] Cada cadena en `t()`, entrada añadida en todos los idiomas, sin claves duplicadas entre áreas, `pnpm i18n` limpio.
- [ ] Sin `title=`, sin `overflow-auto`, sin `invoke` suelto, sin `lucide-react` fuera de `components/ui/` (`pnpm icons` tras un id de icono nuevo), las listas con anillos llevan `p-1`.
- [ ] Todo lo que bloquee por un trabajo largo comprueba `is_busy()` / gestiona `Busy`.
- [ ] Un diálogo nuevo con un proceso largo o estado sin guardar llama a `useCloseGuardState`; una API nueva de ventana de Tauri usada desde el WebView lleva su permiso en `capabilities/default.json`.
- [ ] El uso de red pasa por `Scryfall` o `sources::ExternalFetcher`.
- [ ] Los dos README actualizados si cambió el comportamiento de cara al usuario.
- [ ] Dejado sin commit y sin push cuando se trabaja como colaborador automático.

## Véase también

- [Arquitectura](Arquitectura), [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Arquitectura del frontend](Arquitectura-del-frontend), [Stores de estado](Stores-de-estado), [Internacionalización](Internacionalización), [Temas y skins](Temas-y-skins), [Iconos](Iconos)
- [Tests y CI](Tests-y-CI), [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo), [Licencia](Licencia)
- [Móvil](Móvil), [Pasar decks](Pasar-decks)
- [Glosario](Glosario)
