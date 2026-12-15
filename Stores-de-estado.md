# Stores de estado

[English](State-Stores) · **Español**

Todo el estado del frontend vive en stores de [Zustand](https://github.com/pmndrs/zustand). Siete stores globales en `src/stores/` cubren el mazo abierto, el plan de páginas, el estado de pantalla y las preferencias, el trabajo largo en marcha, la máquina de estados de la actualización de la app, la carta que se diseña con cambios sin guardar y la vista de la mesa de juego; unos cuantos stores de área viven junto a su feature. Los stores nunca calculan maquetación ni hacen trabajo pesado: guardan lo que devolvió Rust, llaman a Rust mediante `call()` y exponen acciones a los componentes.

## Visión general

| Store (hook) | Fichero | Persistencia | Papel en una línea |
|---|---|---|---|
| `useDeck` | `src/stores/deck-store.ts` | Rust (SQLite) mediante `deck_save`, autoguardado con debounce | El mazo abierto, el historial de deshacer/rehacer, el estado de guardado. |
| `usePlan` | `src/stores/plan-store.ts` | ninguna (derivado) | El `PagePlan` que calcula Rust para el mazo abierto. |
| `useUi` | `src/stores/ui-store.ts` | clave de `localStorage` `tapete.preferencias` (solo el subconjunto de preferencias) | Vista, zoom, selección, diálogo abierto, tutorial abierto, última acción, preferencias de la lista. |
| `useJob` | `src/stores/job-store.ts` | ninguna | El único trabajo largo en curso (resolver una lista, exportar un PDF, completar un idioma de diseño o preparar la mesa de juego). |
| `useUpdate` | `src/stores/update-store.ts` | ninguna | Máquina de estados de la actualización dentro de la app. |
| `useEditing` | `src/stores/editing-store.ts` | ninguna | La carta que se diseña, cuando tiene cambios sin guardar, y cómo guardarla. |
| `useTable` | `src/stores/table-store.ts` | ninguna (la partida vive en Rust) | La vista de la mesa de juego tal como la manda Rust, parcheada en el sitio, y lo que es solo de pantalla: selección, carta bajo el ratón, inspección y registro. |
| `useScreen` | `src/features/table/screen.ts` | ninguna | Estado de pantalla de la mesa: el diálogo de la mesa abierto, el modo de elegir objetivo, el arrastre en curso y la zona bajo el ratón. |
| `useInstalledThemes` | `src/lib/installed-themes.ts` | clave de `localStorage` `tapete.temasInstalados` (espejo) | Temas de tweakcn instalados; véase [Temas y skins](Temas-y-skins). |
| `useIcons` | `src/stores/icons-store.ts` | ninguna (Rust guarda los elegidos en disco) | Datos de los iconos de Iconify que no van incluidos, pedidos por tandas con `icons_data`; véase [Iconos](Iconos). |
| `useFriends` | `src/stores/friends-store.ts` | ninguna (Rust lo guarda todo; el estado llega con `friends://state`) | El último `FriendsState` de Rust, si el diálogo «Amigos» está abierto y qué conversación, y dos encargos: `join` (un código de partida de una invitación o un enlace aceptados, que recoge «Unirse con un código») y `add` (un código de amigo de un enlace, que recoge «Añadir»). `startFriends()` carga y se suscribe una vez; `pendingItems()` cuenta los mensajes sin leer y las solicitudes recibidas para los avisos ([Amigos y mensajes](Amigos-y-mensajes)). |
| `useLibrary`, `useLibraryPrefs`, `useLibraryFilters` | `src/features/library/store.ts`, `preferences.ts` | Rust para los datos; `tapete.biblioteca` para las preferencias de vista; los filtros no se persisten | Datos y vista de la biblioteca; véase [Biblioteca de mazos](Biblioteca-de-mazos). |
| `useOriginalFrames`, `useDownloadablePacks` | `src/features/design/original-frames.ts`, `downloadable-packs.ts` | ninguna | Estado y progreso de descarga de los packs de marcos descargables; véase [Packs de marcos](Packs-de-marcos). |

El estado del tema y del idioma **no** es de Zustand: son contextos de React (`ThemeProvider`, `LanguageProvider`) respaldados por `localStorage`; véanse [Temas y skins](Temas-y-skins) e [Internacionalización](Internacionalización).

## Flujo de datos

```mermaid
flowchart LR
    UI["Componentes"] -->|"apply / setCards / setSettings"| DS["useDeck (deck-store)"]
    DS -->|"subscribe: cambió version"| AG["startAutosave (800 ms)"]
    AG -->|"call deck_save"| R["Rust: SQLite + blobs"]
    DS -->|"subscribe: cambió cards / settings / defaultBack"| PS["startPlan (100 ms)"]
    PS -->|"call compute_page_plan"| R
    R -->|"PagePlan"| PL["usePlan"]
    PL --> PV["PreviewPane / pie"]
    UI -->|"select, open, setZoom"| UIS["useUi"]
    UIS -->|"localStorage tapete.preferencias"| LS[("localStorage")]
    UI -->|"start / advance / finish"| TS["useJob"]
    R -->|"eventos resolve:// export://"| LT["runJob (lib/jobs.ts)"]
    LT --> TS
    UPD["useUpdate"] -->|"call update_check / update_download / update_install"| R
    UPD -->|"saveNow antes de instalar"| DS
    DSG["DesignScreen"] -->|"set({ save }) mientras hay cambios sin guardar"| ED["useEditing"]
    ED -->|"pending.save()"| DSG
    CC["ConfirmClose / AppShell"] -->|"pendingItems() lee job, step, edition"| TS
    CC --> UPD
    CC --> ED
    CC -->|"partida: useTable.isActive"| MS
    R -->|"Channel TableMessage: vista / patch"| MS["useTable (table-store)"]
    UI -->|"perform(action): call table_action"| R
    CC -->|"saveNow al cerrar"| DS
```

Hay dos bucles derivados que se arrancan una sola vez, desde `useInitialDeck()` (`src/features/shell/use-initial-deck.ts`): `startAutosave()` e `startPlan()`. Ambos se suscriben a `useDeck` fuera de React y devuelven una función de parada que se usa al desmontar.

## `useDeck`: el mazo abierto (`src/stores/deck-store.ts`)

Forma: `{ deck: Deck | null, saved: SaveState, saveError, version: number, past: Snapshot[], future: Snapshot[] }` más las acciones.

`Deck` es el tipo generado (`src/bindings/Deck.ts`): `id`, `name`, `decklistText`, `cards: DeckCard[]`, `settings: PrintSettings`, `defaultBack`, `schemaVersion` (detalles del modelo en [Modelo del mazo](Modelo-del-mazo)).

`SaveState = "saved" | "saving" | "dirty" | "error"` (lo pinta `src/features/shell/save-indicator.tsx`, con las etiquetas «Guardado / Guardando… / Sin guardar / Error al guardar»).

### Acciones

| Acción | Comportamiento |
|---|---|
| `load(deck)` | Sustituye el mazo y restablece `saved: "saved"`, `past/future: []`, `version: 0`. |
| `apply(change)` | **La única vía de mutación con historial.** `change(deck)` devuelve un `Partial<Deck>`; la `Snapshot` anterior (`cards`, `settings`, `defaultBack`) se empuja a `past` (con tope `MAX_HISTORY = 100`), `future` se vacía, `saved = "dirty"`, `version++`. |
| `setCards(f)`, `setSettings(f)` | Envoltorios de conveniencia sobre `apply` para la lista de cartas y para `PrintSettings`. |
| `setWithoutHistory({ name?, decklistText? })` | Cambios que se guardan pero no se pueden deshacer (el nombre del mazo, el texto de la lista). Incrementa `version`, marca como sucio, sin instantánea. |
| `refreshCards(before, fresh)` | Para actualizaciones de cartas iniciadas por el sistema que no son ediciones del usuario (miniaturas de diseño vueltas a renderizar, `rebuildThumbnails` en `src/features/design/renumber.ts`). Sustituye solo las cartas cuyo objeto actual sigue siendo la misma referencia que en `before`, de modo que una edición del usuario hecha mientras tanto gana. Sin historial; marca como sucio. |
| `undo()` / `redo()` | Sacan de `past` / de `future` (por delante), intercambiando con la instantánea actual; marcan como sucio. No tocan `name` ni `decklistText`. |
| `_markSaved(state, error?)` | Interna: la usan el autoguardado y `saveNow`. |

Invariantes:

- Nunca se llama a `deck_save` desde una pantalla. Toda la persistencia pasa por `startAutosave()` (o `saveNow()` justo antes de abandonar el mazo).
- Todo cambio debe pasar por `apply`/`setWithoutHistory`/`refreshCards` para que `version` se incremente; los dos bucles derivados se guían por ella.
- El historial guarda referencias a arrays `cards` completos (compartición estructural), no copias profundas, así que 100 entradas son baratas. Por tanto, las ediciones deben ser inmutables (usa los helpers puros de `src/lib/deck-ops.ts`: `moveCard`, `moveGroup`, `duplicateCards`, `removeEntries`, `insertCards`, `updateCards`, `emptySlots`).

### Autoguardado: `startAutosave(delayMs = 800)`

1. Se suscribe a `useDeck`; cuando `version` cambió y `saved === "dirty"`, (re)inicia un temporizador de 800 ms (debounce).
2. Al dispararse, el guardado lee `{ deck, version }`; si ya hay uno en vuelo, pone `pending = true` y retorna (solo hay un `deck_save` en vuelo).
3. Pone `"saving"`, hace `await call("deck_save", { deck })` y pone `"saved"` solo si `useDeck.getState().version === version` (no llegó ningún cambio durante el guardado); si no, `"dirty"`.
4. Si falla: `"error"`, con el error guardado en `saveError` (el tooltip del indicador muestra `message(error)`). El reintento ocurre con el **siguiente** cambio (el suscriptor necesita `saved === "dirty"`, que pone `apply`); no hay bucle de reintento automático.
5. En `finally`: si `pending` o el estado es `"dirty"`, programa otra ronda con la versión más reciente.

Helpers relacionados en el mismo fichero:

| Función | Uso |
|---|---|
| `openInitialDeck(newName)` | Arranque: lee el ajuste de la app `last_deck_id` (`app_setting_get`), intenta `deck_open`, recurre a `deck_create`, escribe `last_deck_id` y luego `load`. Un id obsoleto (mazo borrado) recurre en silencio a un mazo nuevo. |
| `saveNow()` | Vuelca al instante los cambios pendientes (`deck_save`, y luego `"saved"` si la versión no se movió). Se usa antes de cambiar de mazo (`openDeck`), antes de cargar la biblioteca (`useLibrary.load`), antes de instalar una actualización y en cada petición de cierre de la ventana (`ConfirmClose`, para que no se pierda un cambio hecho dentro de los 800 ms de espera del autoguardado; si falla, pasa a ser una razón para preguntar, véase [Ajustes y shell](Ajustes-y-shell)). |
| `openDeck(id)` | `saveNow()` y luego `deck_open`, recuerda `last_deck_id`, `load`. |
| `lendDeck(id, { keepExisting })` | Presta el mazo abierto a Rust mientras Rust lo escribe (abajo). Devuelve `null` si `id` no es el mazo abierto y, si lo es, la función que lo devuelve (`ReturnDeck`). |
| `mergeCards(before, currentCards, fromRust)` | Pura: de cada carta de la pantalla, la de Rust si la persona no la tocó (sigue siendo el mismo objeto que en `before`) y, si no, la de la persona. |

### Prestar el mazo a Rust: `lendDeck`

Algunos trabajos escriben desde Rust en la base el mazo **abierto**: reemplazarlo con un paquete recibido o importado ([Pasar decks](Pasar-decks), [Formato del paquete de mazo](Formato-del-paquete-de-mazo)) y completar sus imágenes que faltan tras «Solo cartas originales». Sin coordinarse, el autoguardado escribiría la copia de la pantalla encima de lo que escribió Rust, y la pantalla nunca enseñaría el resultado de Rust. `lendDeck` es esa coordinación:

1. **Antes** de que Rust empiece: espera a que se devuelva un préstamo anterior y a un guardado en vuelo, guarda lo pendiente (`saveNow`) y apunta el préstamo (`id`, `keepExisting`, las cartas y la `version` de ese momento). Los préstamos anidados del mismo mazo se cuentan (`times`), y uno con `keepExisting: false` convierte todo el préstamo en un reemplazo.
2. **Durante** el préstamo: el autoguardado no escribe ese mazo (se vuelve a programar), y `saveNow` (cerrar la ventana, cambiar de mazo) no hace nada en un reemplazo y, en un completado, guarda los cambios de la persona mezclados con lo que Rust ya escribió (`mergeCards` sobre un `deck_open` recién leído).
3. **Después** (la llamada a `ReturnDeck`, en un `finally`, haya ido bien o mal el trabajo; llamarla dos veces no hace nada): otra vez `deck_open`. Con `keepExisting: false` (reemplazar) la pantalla carga el mazo de Rust **sin historial**: los pasos de deshacer antiguos son de un mazo que ya no existe. Con `keepExisting: true` (completar) carga el de Rust tal cual si la persona no cambió nada entretanto y, si cambió algo, `refreshCards` mezcla: entran las imágenes bajadas y se quedan los cambios de la persona, fuera del historial de deshacer. Si el mazo ya no se puede leer, la pantalla se queda con lo que tiene.

Quién lo usa: `features/transfer/receive.tsx` (oferta contestada con «Reemplazar el de aquí»), `features/transfer/import-dialog.tsx` (importar un `.tapdeck` encima de un mazo existente) y `features/transfer/images.ts` (`keepExisting: true`). Tests en `deck-store-open.test.ts`.

Los atajos de deshacer (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`) se registran en `useInitialDeck` y se saltan los inputs/textareas/contenteditable con foco para que los campos de texto conserven su propio deshacer.

Lado de la persistencia: `deck_save` es el comando de Rust de `src-tauri/src/commands/library.rs` que devuelve `SaveResult { updatedAt }`; el almacenamiento se describe en [Almacenamiento y blobs](Almacenamiento-y-blobs).

## `usePlan`: el plan de páginas (`src/stores/plan-store.ts`)

Forma: `{ plan: PagePlan | null, error: unknown, deDeck: Deck | null }`. `deDeck` es el objeto de mazo exacto a partir del cual se calculó el plan, para que los consumidores puedan asociar el índice de una celda con la carta que existía cuando Rust hizo el cálculo.

`startPlan(delayMs = 100)`:

- Se suscribe a `useDeck`. Si el objeto del mazo es el mismo, no hace nada. Si cambió el id del mazo o pasó a `null`/no nulo, pide el plan **de inmediato** (`schedule(true)`). En otro caso lo pide tras 100 ms solo si `cards`, `settings` o `defaultBack` cambiaron por referencia (el nombre y el texto de la lista no afectan a la maquetación).
- Un contador creciente `request` implementa «gana la última petición»: una respuesta tardía de una petición anterior se descarta. Si hay error, solo se fija `error`; el `plan` anterior sigue visible.
- Comando de Rust: `compute_page_plan({ deck })` (`src-tauri/src/commands/layout.rs`); la geometría está en [Motor de maquetación](Motor-de-maquetación). Nada en pantalla recalcula posiciones; `PagePlan` va en milímetros y la vista previa los multiplica por el zoom (véase [Vista previa en vivo](Vista-previa-en-vivo)).

## `useUi`: estado de pantalla y preferencias (`src/stores/ui-store.ts`)

Dos grupos de campos en un mismo store.

**Solo de sesión (no se persisten):**

| Campo | Significado |
|---|---|
| `view: "deck" \| "library" \| "search" \| "design" \| "table"` / `setView` | Qué vista principal muestra `AppShell`. |
| `designing: string \| null` / `design(id)` | Id de la carta que se está diseñando; `design(id)` también cambia `view` a `"design"`. |
| `showBacks: boolean` / `setShowBacks` | La vista previa muestra los reversos de las cartas. |
| `tutorial: View \| null` / `openTutorial(v)` | La pantalla cuyo tutorial está abierto. `openTutorial(v)` además añade `v` a `seenTutorials` (una vez) y guarda; `openTutorial(null)` lo cierra. Véase [Tutoriales](Tutoriales). |
| `selection: string[]`, `anchor: string \| null` / `select(ids, anchor?)` | Ids de las cartas seleccionadas y la última carta pulsada (ancla para los rangos con Shift). |
| `dialog: DialogName \| null` / `open(d)` | El diálogo global abierto, una unión discriminada por `kind`: `edit`, `variant`, `link` (cada uno con `id`), `batchLink` (`ids?`, `selectionOnly?`), `add` (`at?` posición de inserción, `slot?` hueco que sustituye, `change?`), `moveTo` (`ids`), `tokens`, `sets`, `stats`, `collections`, `designResources`, `designDeck`, `exportPng`. |
| `lastAction: string \| null` / `announce(text)` | Mensaje del pie («PDF guardado ({n} páginas)»). |

**Preferencias (`type Preferences`, persistidas):**

| Campo | Valor por defecto | Significado |
|---|---|---|
| `lang` | `"en"` | Idioma con el que se piden las **impresiones de las cartas** (código de idioma de Scryfall: `en es fr de it pt ja ko ru zhs zht`, la lista `SCRYFALL_LANGUAGES` de `src/lib/languages.ts`). *No* es el idioma de la interfaz (ese es `tapete.lang`, véase [Internacionalización](Internacionalización)). Se envía como `ResolveOptions.lang` y lo usa el diálogo de añadir carta. |
| `imagePolicy` | `"withImage"` | `ImagePolicy` = `bestAvailable` / `withImage` / `highresOnly`: qué impresión se elige cuando la lista no indica set. |
| `addTokens` | `false` | Añade las fichas relacionadas al resolver una lista. |
| `previewQuality` | `488` | Ancho de la miniatura de la vista previa (`ThumbnailWidth`; el selector ofrece 244 / 488 / 672 / 745). Solo pantalla; el PDF usa siempre la resolución de exportación. |
| `confirmOnLoad` | `true` | Pregunta antes de sustituir las cartas existentes al cargar una lista. |
| `zoom` | `0.8` | Zoom de la vista previa, limitado a `[ZOOM_MIN 0.4, ZOOM_MAX 2.5]` y redondeado a 0.01 en `setZoom`. |
| `cardInfo` | `false` | Muestra insignias de información por carta en la vista previa. |
| `autoUpdate` | `true` | Comprueba/descarga actualizaciones automáticamente (véase [Ajustes y shell](Ajustes-y-shell)). |
| `designCopies` | `false` | En Diseñar, las flechas pasan también por las copias de cada carta. |
| `seenTutorials` | `[]` | Pantallas (`View`) cuyo tutorial ya ha salido; `useInitialTutorial` solo abre solo el recorrido de una pantalla que no esté en la lista. Véase [Tutoriales](Tutoriales). |
| `table` | `DEFAULT_TABLE_PREFS` | `TablePreferences`, los ajustes de la mesa de juego (tamaño de las cartas, calidad, vista grande, panel de estado, animaciones, sombras, efecto 3D, contador de fotogramas, sonidos de las cartas, del turno y del chat, mantener pulsado para el menú, ofrecer el bono, fantasma, contadores de jugador, movimiento en vivo en red, seguir el turno en una partida local y la disposición de los tableros por número de jugadores). Se cambian con `setTableSettings(parcial)`; al leerse se funden sobre `DEFAULT_TABLE_PREFS`, así un campo nuevo sale con su valor de fábrica. Véase [Mesa de juego](Mesa-de-juego). |

Persistencia: `readStored()` mezcla el JSON guardado sobre `DEFAULTS` (tras pasarlo por `upgradeScreenPrefs` de `src/lib/stored-prefs.ts`, que lee los nombres y valores en español que guardaba la 4.1), así que añadir una preferencia nueva nunca rompe objetos guardados antiguos; `savePrefs()` escribe solo las claves de `Preferences` (nunca `view`, la selección ni el diálogo) y lo llaman `setZoom`, `setCardInfo`, `setPreference(k, v)`, `setTableSettings` y `openTutorial`. Ambas están envueltas en `try/catch` (modo privado, almacenamiento bloqueado): la app simplemente funciona con los valores por defecto durante la sesión. `setShowBacks` deliberadamente no se persiste.

Protección: `src/stores/__tests__/ui-store.test.ts` (valores por defecto, mezcla sobre lo guardado, JSON roto, almacenamiento bloqueado, límites del zoom, el conjunto exacto de claves guardadas, un tutorial que se apunta como visto una vez y se recuerda mientras que el abierto no, y los ajustes de la mesa fundidos con los de fábrica).

## `useJob`: el trabajo largo en marcha (`src/stores/job-store.ts`)

`current: JobState | null`, donde `JobState = { kind: JobKind, jobId: number | null, phase: string, doneCount, total }`. Acciones: `start(kind, phase)`, `setId(jobId)`, `advance(phase, completed, total)`, `finish()`. Solo un trabajo a la vez: `resolveDecklist()` en `src/features/decklist/actions.ts` lanza `{ code: "Busy" }` si `current` está fijado; `phase` ya es texto traducido. El pie del panel izquierdo y el botón de exportar lo leen; `JobKind` es `"resolve" | "export" | "language" | "table"`; `"table"` es preparar una partida (`table_start`, `table_resume`, véase [Mesa de juego](Mesa-de-juego)); `"language"` es el trabajo `design_complete_lang` que lanza `completeLanguage` (`src/features/design/renumber.ts`) cuando el deck pasa a un idioma de diseño que les falta a sus diseños, o antes de exportar PNG en ese idioma (véase [Interfaz del diseñador](Interfaz-del-diseñador)). `cancelJob()` (`src/features/decklist/actions.ts`) llama a `export_cancel` con `"export"` y a `job_cancel` con los demás, con `jobId`. El `jobId` es `null` hasta que `runJob` retorna (véase [Arquitectura del frontend](Arquitectura-del-frontend)). En el lado de Rust, la guarda equivalente es `AppState::is_busy()`, que además hace que `update_install` devuelva `Busy`, de modo que una actualización nunca mate una exportación de PDF; también es verdadera mientras hay una partida abierta en la mesa.

Otras operaciones largas (identificar en bloque, exportar PNG de diseños, descarga de marcos originales) mantienen su propio estado de progreso local en vez de `useJob`.

## `useUpdate`: la máquina de actualización dentro de la app (`src/stores/update-store.ts`)

Estado: `supported: boolean | null`, `current` (versión en ejecución), `systemInstalls` (Android: instala el instalador del sistema), `step`, `info: UpdateInfo | null`, `progress: number | null` (0 a 100), `error`, `onLeaveTable`.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> checking: search()
    checking --> upToDate: sin versión más nueva
    checking --> available: update_check encontró una
    checking --> idle: error (sin info)
    available --> downloading: download()
    downloading --> ready: update_download ok
    downloading --> available: error de descarga
    ready --> installing: install()
    installing --> ready: error de instalación (se puede reintentar)
    installing --> [*]: la app se reinicia
```

(`upToDate` es el valor `"up-to-date"` en el código.)

| Acción | Comportamiento |
|---|---|
| `start()` | Pregunta a Rust una vez (`update_status`) si esta compilación puede actualizarse (`supported` es `false` en desarrollo o cuando el binario no vino de un instalador); los errores significan no soportada. |
| `search()` | Se ignora mientras está en `checking/downloading/installing`. Si ya está en `ready`, devuelve la `info` descargada (sin volver a descargar hasta el reinicio). Llama a `update_check`. |
| `download()` | Solo desde `available`. Se suscribe a `update://progress` (`{ done, total }`, `total` 0 = tamaño desconocido) para calcular `progress`, llama a `update_download({ version })` y siempre cancela la suscripción. |
| `install()` | Solo desde `ready`. Con la mesa abierta (`useTable.isActive`) solo pone `onLeaveTable` (la instalación se hace al cerrarse la mesa, desde `useUpdateNotices`); si no, primero `saveNow()` (vuelca el mazo), luego `update_install` (un `Busy` `reason: game_open` también pone `onLeaveTable`); si tiene éxito, Rust reinicia la app y la promesa nunca se resuelve; si falla, vuelve a `ready` y relanza el error para que quien llama muestre un toast. |

El lado de Rust (`src-tauri/src/updater.rs`, `src-tauri/src/commands/updater.rs`) y el pipeline de releases están documentados en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas); los consumidores de la UI (toasts, botón de la barra, puntito, sección de Ajustes) están en [Ajustes y shell](Ajustes-y-shell).

## `useEditing`: la carta con cambios sin guardar (`src/stores/editing-store.ts`)

Estado: `pending: PendingEdit | null` (`{ save: () => Promise<boolean> }`) y la acción `set(p)`. Es una ranura de registro diminuta, no una copia del borrador: `DesignScreen` (la vista Diseñar) pone en ella un callback `save` mientras su borrador tiene cambios sin guardar y lo quita cuando se guardan, se descartan o la pantalla se desmonta (véase [Interfaz del diseñador](Interfaz-del-diseñador)). `save` devuelve `false` cuando guardar falló; el fallo ya se mostró al usuario, así que quien llama simplemente no continúa.

Por qué un store: lo que puede interrumpir Diseñar (cambiar de vista en `AppShell`, cerrar la ventana en `ConfirmClose`) vive en otro sitio y debe poder decir «Guardar y continuar» sin saber cómo se guarda una carta (`design_save`, aplicarlo a las otras copias, anunciar «Diseño guardado»). `pending !== null` es además la señal de que hay algo que perder: `lib/close-guard.ts` lo lee como la razón `edition`. Sin persistencia ni historial.

## `useTable`: la mesa de juego (`src/stores/table-store.ts`)

La vista que manda Rust (`table_engine::view::TableView`), normalizada por clave: `cards` (`Record<CardId, CardView>`), `zones` (por `zoneKey(ZoneRef)`: `"<jugador>:<zona>"` o `"c:<zona>"`), `players`, `seats` (el orden de los asientos), `general`, y además `version`, `me`, `format`, `variants` y `options`. Campos solo de pantalla que nunca viajan a Rust: `isActive` (hay una partida abierta y la pantalla está suscrita), `log` (los últimos `MAX_LOG` = 500 eventos), `selection`, `over` (la carta bajo el ratón, para la vista grande y los atajos) e `inspection`.

| Acción | Comportamiento |
|---|---|
| `receiveView(v, log?)` | Lo sustituye todo por `fromView(v)`; conserva solo la selección y la carta bajo el ratón que sigan existiendo. Con `log` (una vista entera por el canal: al suscribirse, deshacer o reiniciar) también sustituye el registro por los eventos que siguen contando; sin él (`table_view` tras un salto) el registro se queda. |
| `receivePatch(p, ev)` | `withPatch(m, p)`: solo si `p.version === version + 1`; copia solo los mapas tocados y deja las cartas no tocadas como los mismos objetos (sus componentes memorizados no se repintan). Devuelve `false` si hay un salto, y entonces `connection.ts` pide `table_view`. Añade el evento a `log` y quita las cartas que desaparecen de la selección y de debajo del ratón. |
| `close()` | Vuelve a `EMPTY_TABLE`, `isActive: false`. |
| `select`, `toggle`, `setOver`, `inspect` | Estado de pantalla. |

Reglas: nunca recalcula lo que decide Rust (quién ve qué, posiciones); los selectores que pueden no devolver nada devuelven el array compartido `NONE` (un `[]` nuevo parecería un cambio en cada lectura), y los que construyen una lista usan `useShallow`. Los helpers `cardsIn(m, zone)` y `countIn(m, zone)` leen una zona. La suscripción vive en `src/features/table/connection.ts`. Protección: `src/stores/__tests__/table-store.test.ts`, con unos datos que escribe el motor (`src/stores/__tests__/fixtures/table-patches.json`). Véase [Mesa de juego](Mesa-de-juego).

## Stores de área que conviene conocer

- `useLibrary` (`src/features/library/store.ts`): `decks`, `details` (detalles calculados por mazo), `tags`; cada acción llama a Rust (`deck_tags_set`, `deck_pin`, `deck_lang_set`, `deck_notes_set`, `deck_cover_set`, CRUD de etiquetas) y después vuelve a leer (`refresh`). `load()` empieza con `saveNow()` para que la biblioteca nunca muestre datos obsoletos del mazo abierto. Detalles en [Biblioteca de mazos](Biblioteca-de-mazos).
- `useLibraryPrefs`: vista (`grid`/`list`), orden, dirección, agrupación, tamaño de carta, barra lateral, favoritos primero; se persiste bajo `tapete.biblioteca`. `useLibraryFilters`: filtros, a propósito **no** recordados.
- `useScreen` (`src/features/table/screen.ts`): el diálogo de la mesa abierto (`TableDialog`, uno a la vez), el modo de elegir objetivo (`TargetingMode`: `attach`, `arrow` o `note`: atar una nota a la siguiente carta del campo que se pulse), el arrastre en curso (`Drag`, al que sigue la copia arrastrada sin esperar a Rust; mientras lo hay, la vista grande se oculta), la zona bajo el ratón (para que funcionen los atajos de la biblioteca) y `playmatChanged`, un contador que sube `notifyPlaymat()` cuando el diálogo del tapete guarda, para que el tablero vuelva a leer el tapete, y `resizing`, verdadero mientras el tablero cambia de tamaño (se apaga 200 ms después del último cambio) para que las cartas salten a su sitio nuevo en vez de deslizarse. `askNumber` abre el diálogo de pedir un número.
- `useChat` (`src/stores/chat-store.ts`): el chat de la mesa solo en esta pantalla: `muted` (jugadores silenciados *para mí*; el evento sigue viajando), `bubbles` (el último mensaje o aviso de cada jugador, durante `BUBBLE_MS`), `unreadCount` (contador de la pestaña) y `clear()` al cerrar la mesa. `useReplay` (`src/stores/replay-store.ts`): la repetición en curso (`isActive`: `ReplayView` o `null`) y cómo se animan sus cartas (`animateMs`, `jumps`; reproducir y la velocidad son locales de la barra de la repetición); mientras está puesta la mesa es de solo lectura. `useScreen` guarda además el `panel` lateral (`log`, `chat`, `notes` o ninguno) y `PANEL_WIDTH`.
- `useOriginalFrames` / `useDownloadablePacks`: `info`/`list`, `progress` y un contador `version` que se incrementa tras una descarga correcta para que las listas de packs se vuelvan a pedir.

## Claves de persistencia de un vistazo

| Dónde | Clave | Propietario |
|---|---|---|
| `app_settings` de Rust | `last_deck_id` | `deck-store.ts` (`openInitialDeck`, `openDeck`) |
| `app_settings` de Rust | `import_folder`, `export_folder` (`carpeta_importar`, `carpeta_exportar` antes de la migración 0014) | `commands/folders.rs` mediante `lib/dialogs.ts` |
| `localStorage` | `tapete.preferencias` | `useUi` |
| `localStorage` | `tapete.lang` | `LanguageProvider` |
| `localStorage` | `proxybuilder.theme`, `.mode`, `.scale`, `.skin`, `.bg`, `.material`, `.blur`, `.noise`, `.shadow`, `.fxSidebar`, `.heraFiligree`, `.smoothScroll` | `ThemeProvider` |
| `localStorage` | `tapete.temasInstalados` | `lib/installed-themes.ts` |
| `localStorage` | `tapete.biblioteca` | `useLibraryPrefs` |
| `localStorage` | `tapete.paneles`, `tapete.panel-lista`, `tapete.paneles.disenar` | disposiciones de `react-resizable-panels` |
| `localStorage` | `tapete.seccion.<id>` | estado plegado de `FieldSection` |
| `localStorage` | `tapete.disenar.coleccion` | última colección usada para los borradores de diseño nuevos (`features/design/use-draft.ts`) |
| `localStorage` | `tapete.mesa.nombre` | el nombre del jugador en la mesa de juego (`features/table/entry.tsx`) |
| `app_settings` de Rust | `table.playmat.<id del deck>`, `table.playmat` | los tapetes de la mesa de juego (`src-tauri/src/table/playmat.rs`) |

Regla práctica: lo que dependa de un mazo va en el mazo (Rust); lo que sea una comodidad por máquina va en `localStorage` envuelto en `try/catch`; lo que Rust necesite recordar entre sesiones (último mazo, últimas carpetas) va en `app_settings`.

Las claves de `localStorage` pasaron de `proxybuilder.*` a `tapete.*` en la 4.3: `src/lib/storage-keys.ts` las mueve una vez, al cargarse el módulo, y un store que lee mientras se carga lo importa primero. Las del tema conservan el prefijo anterior porque son de `theme-provider.tsx`, que es de solo lectura. Los nombres de campo y los valores de dentro están en inglés desde la 4.1.2. Cada store pasa lo que ha leído por `src/lib/stored-prefs.ts`, que renombra lo que escribió la 4.1 (`src/lib/__tests__/compat-4.1/preferences.test.ts`).

## Tests que protegen los stores

`src/stores/__tests__/`: `deck-store.test.ts` (cinco cambios rápidos provocan un solo guardado; deshacer tres veces y rehacer restauran el estado exacto; un guardado fallido deja `error` y reintenta con el siguiente cambio; los cambios sin historial se guardan pero no se pueden deshacer), `deck-store-open.test.ts` (abrir y cambiar de mazo, y el préstamo: reemplazar guarda lo pendiente, no guarda durante y recarga sin historial; el autoguardado espera; completar conserva lo que cambió la persona), `plan-store.test.ts` (primera petición inmediata, debounce, gana la última petición con `call` simulado), `ui-store.test.ts`, `job-store.test.ts`, `update-store.test.ts`, `table-store.test.ts` (los parches sobre la primera vista dan la vista final, un salto de versión pide la vista, las cartas no tocadas conservan su identidad, la selección pierde las cartas que desaparecen, una vista con registro lo sustituye y una sin él lo conserva). La guarda de cierre, que lee `useJob`, `useUpdate`, `useEditing` y `useTable`, se prueba en `src/lib/__tests__/close-guard.test.ts` (véase [Tests y CI](Tests-y-CI)). Usan temporizadores falsos y simulan `@/lib/ipc`; `localStorage` se simula porque Vitest corre en el entorno `node`.

## Por dónde empezar para ampliarlo

- Cambio nuevo del mazo que se pueda deshacer: llama a `useDeck.getState().setCards(...)`/`setSettings(...)` con un helper puro; no mutes. Si no es una edición del usuario, usa `refreshCards`.
- Preferencia nueva: añade la clave a `Preferences` y a `DEFAULTS`, y al objeto que se construye en `savePrefs()` de `ui-store.ts`; léela con `useUi((s) => s.key)`. Un ajuste de la mesa de juego va en `TablePreferences` y `DEFAULT_TABLE_PREFS`.
- Diálogo global nuevo: añade una variante de `DialogName` y monta el componente en `src/App.tsx`.
- Trabajo largo nuevo: usa `runJob` y refleja el progreso en `useJob` si el pie o el botón de exportar deben mostrarlo.

## Véase también

- [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell)
- [Modelo del mazo](Modelo-del-mazo), [Almacenamiento y blobs](Almacenamiento-y-blobs), [Motor de maquetación](Motor-de-maquetación)
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Vista previa en vivo](Vista-previa-en-vivo), [Exportación](Exportación)
- [Interfaz del diseñador](Interfaz-del-diseñador), [Mesa de juego](Mesa-de-juego), [Tests y CI](Tests-y-CI)
