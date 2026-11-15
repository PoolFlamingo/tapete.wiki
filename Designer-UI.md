# Designer UI

**English** · [Español](Interfaz-del-diseñador)

The React side of the card designer: the "Diseñar" view (third tab of the app, next to "Deck" and "Library") plus its dialogs (collections, fonts/frames/symbols, "Design the deck", "Export images", crop an artwork). It only paints and keeps screen state; every render, hash and file operation is done by Rust ([Designer App Layer](Designer-App-Layer)) and the pure engine ([Designer Engine](Designer-Engine)).

![The designer view](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/presentacion/en/editor-de-cartas.jpg)

## Layout and entry points

`src/features/disenar/disenar-screen.tsx` → `DisenarScreen` is passed to the shell as the `disenar` slot (`src/App.tsx` → `src/features/shell/app-shell.tsx`, a `ToggleGroup` over `useUi.vista = "deck" | "biblioteca" | "disenar"`). The dialogs are mounted once in `src/App.tsx` (`ColeccionesDialog`, `RecursosDialog`, `LoteDialog`, `PngDialog`, `CardEditorDialog`) and opened through `useUi.getState().abrir({ tipo })` with the `Dialogo` kinds `colecciones`, `recursosDiseno`, `disenarDeck`, `exportarPng` (`src/stores/ui-store.ts`).

Ways to enter: the "Diseñar" tab, or the card context menu item "Diseñar proxy" / "Editar diseño" (`src/features/preview/slot-menu.tsx`, enabled when the card has a Scryfall id: `scryfallDe(carta) !== null`), which calls `useUi.disenar(id)` (sets `disenando` and switches `vista`).

```
┌ top bar: ‹ › Alt+←/→ │ Renumber │ Design the deck │ Export images │ Collections │ Letters, frames and symbols
├───────────┬─────────────────────────────┬────────────────────────┐
│ ListaCartas│ VistaPrevia (language, face,│ Formulario (6 tabs)    │
│ (groups)  │ safe margin, art overlay,   │ + footer: remove,      │
│           │ warnings)                   │ discard, Save, Save+next│
└───────────┴─────────────────────────────┴────────────────────────┘
```

The three panels are a `ResizablePanelGroup` (ids `lista`, `vista`, `formulario`); sizes persist in `localStorage` under `proxybuilder.paneles.disenar` (`useDefaultLayout`). Scrolling uses the shared `ScrollArea` (project rule: never `overflow-auto`), lists with ringed items use `p-1` padding.

## File map

| File | Role |
|---|---|
| `disenar-screen.tsx` | Screen shell: selection, design language, face, resources, keyboard shortcut, save buttons |
| `use-borrador.ts` | The editing hook: loads/creates the design, registers previews, warnings, save/remove |
| `use-resumen.ts` | Debounced `design_structure` (layout kind and how text splits) |
| `por-cara.ts` | Style and settings per face: `proyectar`, `cambiarEnCara`, `conAjustesPropios`, `tieneAjustes` |
| `grupos.ts` | Grouping of deck cards by Scryfall card; `aplicarAlDeck`, `quitarDiseno`, `antesDe`, `numerosUsados` |
| `lista-cartas.tsx` | Left list with status badges and search |
| `vista-previa.tsx` | Centre: the card image, language selector and face toggle, live artwork dragging |
| `incidencias.tsx` | The errors / warnings / information strip under the card, with its hover popover |
| `arte-en-vivo.tsx` | The overlay compositor used while dragging artwork |
| `gestos.ts` | Pure finger gestures on the card (`crearGestos`, `cambioDeGesto`): one pointer drags, two drag and pinch |
| `rectangulo.ts` | Pure maths of the crop rectangle for a finger (`agarreEn`, `arrastrar`) |
| `use-alto-visible.ts`, `altura.ts` | The visible height with the on-screen keyboard open (`useAltoVisible`, pure `altoVisible`, `altoCarta`, `esCampoDeTexto`) |
| `encuadre.ts` | Framing maths shared with Rust (`moverEncuadre`, `geometriaArte`, `claveCapa`) |
| `formulario.tsx` | Right panel, 6 tabs; also exports `EditorMarco` (reused by collections) |
| `ajustes-finos.tsx` | Fine-tuning controls (`AjustesFinos`, `AJUSTES_CERO`, `hayAjustes`) used by the form and collections |
| `estilos.ts` | Built-in styles and pack-specific styles in one selector; `nombreEnIdioma` picks a pack name in the interface language |
| `renumerar.ts` | `renumerar`, `rehacerMiniaturas`, `ponerIdiomaDiseno` (change the deck's design language) and `completarIdioma` (the `design_complete_lang` job) |
| `textos.ts` | Label tables (styles, palettes, rarities, layouts) and `textoAviso`/`esGrave` |
| `traduccion.tsx` | "Suggested translation" panel |
| `colecciones-dialog.tsx` | Collections manager |
| `recursos-dialog.tsx` | Fonts, frame packs (including downloadable), symbols |
| `lote-dialog.tsx` | "Design the deck" |
| `png-dialog.tsx` | "Export images" |
| `recortar-dialog.tsx` | Draw a rectangle on a finished card to use as artwork |
| `renumerar.ts` | `renumerar`, `rehacerMiniaturas`, `aplicarCambiadas` |
| `marcos-originales.ts`, `packs-descargables.ts` | Small zustand stores for download state of "Original" frames and downloadable packs |
| `src/lib/imagen-viva.ts` | Real-time image loading utilities (also used by [Card Editor Dialog](Card-Editor-Dialog)) |

## State model

There is no dedicated designer store. State is split by lifetime:

| State | Where | Lifetime |
|---|---|---|
| The deck (cards, each with an optional `design`) | `useDeck` (`src/stores/deck-store.ts`) | The truth; undoable via `setCartas` |
| Which card is being designed (`disenando`), current tab (`vista`), open dialog | `useUi` | App session |
| `cara` (face index), `soloEsta`, `colecciones`, `packs`, `simbolos`, `versionLetras` | `useState` in `DisenarScreen` | While the view is mounted |
| `design`, `original`, `huella`, `avisos`, `cargando`, `guardando` | `useBorrador` | Per selected card |
| Remembered collection for new drafts | `localStorage` key `proxybuilder.disenar.coleccion` (`coleccionRecordada`/`recordarColeccion`) | Per machine, wrapped in try/catch |
| Download progress of Original / downloadable packs | `useMarcosOriginales`, `usePacksDescargables` | App session |

`DisenarScreen` reads `lang` straight from `deck.settings.designLang` (it is not screen state), so what the designer shows is what the PDF prints (see [Designer App Layer](Designer-App-Layer#how-the-pdf-paints-designed-cards)). The language selector of the preview calls `ponerIdiomaDiseno(lang)` (`renumerar.ts`), the same function as the selector in the export panel: it writes `designLang` with `setAjustes`, and for any language other than Spanish and English runs `completarIdioma` (the `design_complete_lang` job, job type `"idioma"`: downloads the Japanese/Korean/Chinese font if needed and fetches the printing of every designed card missing that language; see [Designer App Layer](Designer-App-Layer)), then `rehacerMiniaturas()`. When it finishes `versionLetras` is bumped; it is part of the resources key, so the preview is requested again (a newly downloaded CJK font changes the image without changing anything else the screen knows about).

### Groups

`agrupar(cartas)` (`grupos.ts`) groups deck cards by Scryfall id (`s:<id>`), including tokens and custom cards linked to Scryfall (`scryfallDe`); custom cards linked to a token Scryfall does not have (Cockatrice, `externaDe`) group by that token (`e:cockatrice:<id>`) and are designable too (`Grupo.vinculada`, `disenable`, also used by the sheet's context menu); blank slots are skipped; custom cards without a link go alone (`c:<cardId>`) and cannot be designed (disabled row with a tooltip pointing to "Link with a card…"). A design applies to all copies in a group unless "Solo esta copia (hay N)" is ticked. The copy being edited is the card that `ui-store.disenando` names (its position in the group is `copia`, which `useBorrador` takes as `grupo.cartas[copia]`), so a group with several copies shows a "Copia:" row of numbered buttons in the footer to pick one; picking a copy ticks "Solo esta copia" and asks before discarding unsaved changes. "Remove design" follows the same box (this copy only, or the whole group). The state of a group is that of its first copy (`estadoDe`): `sinVincular`, `sinDiseno`, `borrador`, `listo` (`design.status`).

## `useBorrador`: the editing loop

```mermaid
flowchart TD
  Sel["selected group changes"] --> Has{"principal.design?"}
  Has -->|yes| Load["design = original = principal.design"]
  Has -->|no| Draft["call design_draft(card, usados, collection)"]
  Draft --> Set["design = original = draft.design; avisos = draft.avisos"]
  Load --> Edit
  Set --> Edit["cambiar(f): setDesign(f(d))"]
  Edit --> Reg["effect: call design_register (one in flight, last wins)"]
  Edit --> Warn["effect: 400 ms debounce, design_fit_report"]
  Edit --> Struct["use-resumen: 200 ms debounce, design_structure"]
  Reg --> Hash["huella -> pbimg d/huella/ancho"]
  Edit --> Save["guardar: design_save -> aplicarAlDeck -> setCartas"]
```

Key behaviours (all in `use-borrador.ts`):

- **Turn counter** (`turno` ref): responses from a previous card never overwrite the current one.
- **Unsaved draft vs original**: `cambiado = JSON.stringify(design) !== JSON.stringify(original)`. A fresh draft counts as unchanged ("Discard" returns to it). Choosing another card (list, arrows, `Alt+←/→`) while `cambiado` asks a `Confirmar` dialog ("Discard the changes?") with a third, focused button **"Save and continue"** (`accionAlternativa` of `Confirmar`): it saves through `guardarCarta()` and then runs the pending move, so there is no cancel, save, repeat dance. If saving fails the dialog stays open (the error was already shown). "Discard" stays in the middle and Cancel on the left; while saving, all three buttons are disabled and the dialog cannot be dismissed.
- **Registration for other screens** (`stores/edicion-store.ts`, `useEdicion`): while `cambiado` is true, `DisenarScreen` calls `useEdicion.poner({ guardar })` (an effect that clears it with `poner(null)` on cleanup, so it vanishes when the changes are saved or discarded or the screen unmounts). `guardar` goes through a ref to the latest `guardarCarta`, so the registered callback never goes stale. The shell uses it to offer the same "Save and continue" when leaving the Design tab and when closing the app, without knowing how a card is saved ([Settings and Shell](Settings-and-Shell)).
- **External changes**: if the deck's design for this card changes from outside (bulk drafts, undo, renumber, re-thumbnailing) and nothing is unsaved here, the new design is adopted.
- **Real-time registration**: every change calls `design_register` as soon as the previous call finishes; if several arrive meanwhile only the last runs (`registro.enVuelo/pendiente`). No timer: the preview follows typing and sliders. The response is stored as `{ h, de: design }`; `alDia = huella.de === design` tells the preview whether the hash belongs to the design as of now.
- **Resources signal**: `useBorrador(..., recursos)` takes an opaque `recursos` value (`{ colecciones, packs, simbolos }`); when it changes (collections edited, packs downloaded, symbols fetched) the design is re-registered and warnings recomputed even though the design is identical.
- **Warnings** (`design_fit_report`) wait 400 ms because Rust renders every face to compute them.
- **Save** (`guardar(todas, listo?)`): calls `design_save` with the deck's `designLang`, applies the result with one `setCartas(aplicarAlDeck(...))` so undo works, remembers the design's collection for the next drafts, and resets `design`/`original` to the saved design. With `todas = true` the other copies get the same design with their own `before` preserved (`antesDe`).
- **Create variant**: the "Create variant" button (`lucide:copy-plus` icon, in the footer on the same row as the "Copy:" buttons, shown whenever a card is chosen) runs `crearVariante` in `disenar-screen.tsx`. If the draft has unsaved changes it first calls `guardar(false)` (this copy only) so the variant starts from them; then `duplicar` (`lib/deck-ops.ts`) inserts a copy right after the current one with a new id and the same design, that copy gets `marca: "variante"` (printed, but left out of deck size, copies and statistics by `proxy_core::model::cuentan`), "only this copy" is switched on and `ui-store.disenar(id)` selects it. The group keeps the same Scryfall id, so the list does not gain a row; the "Copy: 1 2…" buttons appear because the group now has several copies. The footer line with the copy buttons is only shown with more than one copy; the button row is always there.
- **Remove**: the "Remove design" button (trash icon plus label, in the footer, shown only when the card has a design) calls `quitar`, which uses the local `quitarDiseno(cartas, ids)` (restores `design.before`) and bumps a `recarga` counter (a dependency of the card-change effect) so the editor asks for a fresh draft instead of keeping the removed design on screen; the Rust command `design_remove` is registered but not used by the UI.

`DisenarScreen` extras:

- Auto-selects the first designable card when entering with none selected.
- `Alt+←` / `Alt+→` (window `keydown`) move to the previous/next designable group (wrap-around); also the chevron buttons. Both go through `pasarConAviso`, which asks the discard dialog above when the draft has unsaved changes (they used to call `pasar` directly and dropped the changes silently). With the preference `ui-store.disenarCopias` (box "Recorrer también las copias con las flechas", off by default, remembered), the arrows and "Guardar y siguiente" go copy by copy instead (`vecina` in `grupos.ts` computes the target), and saving applies to the current copy only ("Solo esta copia" is ticked on entering each copy), so every copy of a card can carry its own design.
- "Save and next" saves then `pasar(1)`. `pasar` is the unguarded move on purpose: it only runs after a successful save, so there is nothing left to ask about.
- On entering, `symbols_status({ refresh: false })` is called once: the first time it downloads Scryfall mana symbols (needs a connection), then bumps `simbolos` so the preview repaints; with 0 loaded it shows a warning toast.
- Collections and packs lists are re-read when a dialog opens/closes or when a download finishes (`versionOriginales`, `versionDescargables`).

## Preview (`vista-previa.tsx`)

The card shown is whatever Rust paints for the registered hash: `<img src={urlDiseno(huella, ancho)}>`.

- **Resolution**: a `ResizeObserver` on the frame picks 1000 / 745 / 488 px from `clientWidth × devicePixelRatio` (>760, >500, else).
- **Burst mode**: `useRafaga(huella)` is true while the hash changes more often than every 250 ms; the URL then asks for at most 488 px so it follows the cursor, and the full resolution comes when the burst ends.
- **Never blank**: `useImagenViva` keeps showing the last loaded image until the next one has finished loading.
- **Controls**: the language selector (`SelectorIdioma` from `src/components/selector-idioma.tsx`: the 15 languages with flag and native name), face toggle when the design has more than one face ("Face n" for printed faces, "Part n" for split/adventure parts, using `resumen.carasImpresas`), and a "Safety margin" switch drawing a dashed rectangle inset 3 mm from each edge (`3/63`, `3/88` percentages).
- **Incidences strip** under the card (`incidencias.tsx` → `Incidencias`, always rendered at a fixed height so the preview never jumps when a warning appears or goes away): one counter per level, even at 0 — errors, warnings and information — from `nivelAviso(a)` in `textos.ts` (`esGrave` = error: text does not fit, missing symbols, missing fonts; `sinTextoOficial` and `reglasEditadas` = information; everything else, where the frame or text degrades, = warning). Hovering (or focusing) a counter opens a popover (`Popover` with `PopoverAnchor`, controlled, closing 150 ms after the pointer leaves so it can be entered) listing its messages, or "no errors/warnings/information to show" when empty. `textoAviso(a, t)` maps each `Aviso` variant to translated text (languages by their native name). The `faltanLetras` error carries a "Download the fonts" button, which simply selects that language again, so `completarIdioma` downloads the font.

### Live artwork dragging

Problem: moving the artwork with a full Rust render per mouse move is too slow. Solution (Decision: render the card once without artwork and move the artwork with CSS):

```mermaid
sequenceDiagram
  participant U as Pointer / wheel
  participant VP as VistaPrevia
  participant R as Rust
  U->>VP: pointerenter / down / wheel
  VP->>R: design_overlay(design, cara, lang, ancho)
  R-->>VP: CapaInfo { huella, arte[x,y,w,h], radio, cara, giro }
  VP->>VP: ArteEnVivo mounts: art img (/b/blob/1000|2000) + overlay img (/c/huella/ancho)
  U->>VP: move (dx, dy) / wheel (zoom)
  VP->>VP: moverEncuadre -> vivo (CSS, instant)
  VP-->>VP: onEncuadre pushed to design every 100 ms
  U->>VP: release / 200 ms after last wheel tick
  VP->>R: normal design_register path renders the exact card
```

How it fits together:

- `claveCapa(design, cara, lang)` (`encuadre.ts`) is the JSON of the design with the `framing` of the artwork being moved (`cara`) nulled; the other parts' framing counts, because a composed card's layer paints them. While the key is unchanged the overlay layer stays valid; on a change of anything else (text, frame, language, the other part's framing) a new layer is requested lazily. `pedida` ref (`"<clave>|<ancho>"`) prevents duplicate requests and discards stale answers. A change of `recursos` clears the layer.
- The layer is requested ahead of time, 500 ms after the card stops changing (`CAPA_ANTES_MS`), and also on `pointerenter`, `pointerdown`, `wheel` and when the framing changes through the form's sliders (`framingClave` effect). Why ahead of time: before, the first drag waited for the layer, and its first steps went through whole-card renders (noticeable on sagas, whose render is heavier).
- `ArteEnVivo` (`arte-en-vivo.tsx`) is always mounted while a valid layer exists, so both images are already loaded when needed; `visible` toggles it. Structure: black rounded container (`borderRadius` from `capa.radio` as percentages) → the artwork `<img>` inside a box positioned at `capa.arte` (percentages of the card) with `width/height/transform: translate(...) rotate(...)` computed by `geometriaArte` → the overlay `<img>` on top. It reports `onLista(true)` when both images are loaded.
- In a rotated piece (`capa.giro` = ±90: aftermath bottom half, split halves) the artwork goes in an unrotated box the size of the hole as the artwork sees it (`huecoSinGirar`: the hole's sides swapped), centred in the hole and turned with CSS `rotate(giro)`; the fade extension is not used there. A drag is turned into the piece's frame (`arrastreEnLaPieza`) before `moverEncuadre`, so the artwork still follows the pointer. A harness check against the Rust render of an aftermath bottom half with zoom, offsets and rotation matched pixel for pixel apart from resampling.
- `moverEncuadre(framing, change, hole)` (in mm: hole = `capa.arte` × 63×88 mm, or `HUECO_TIPICO` = `[0.08, 0.12, 0.84, 0.45]` if no layer yet) returns the new framing: zoom clamped to 1–3, offsets in [-1, 1] scaled by the slack on each axis so that the artwork follows the pointer 1:1 until it reaches an edge, regardless of zoom or rotation. `geometriaArte` re-implements the artwork placement used by the engine's `pintar_arte` (same cover-the-hole maths with rotated bounding box); the unit tests in `__tests__/encuadre.test.ts` pin the geometry in TypeScript only (no cross-language parity test).
- While dragging: `vivo` (local framing) is applied instantly; `onEncuadre` pushes it to the design at most every `EMPUJE_MS = 100`; on release (or `FIN_RUEDA_MS = 200` ms after the last wheel tick) `acabar()` flushes the final value. During the drag the displayed URL is frozen (`congelada` ref) so intermediate Rust renders are not shown; `componer = enVivo && (vivo !== null || mostrada !== exacta)` keeps the overlay visible until the exact render (`urlDiseno(huella, ancho)` of the up-to-date hash) is on screen.
- Plain wheel zooms by ±0.04 per tick (Ctrl+wheel is ignored). Dragging is disabled when the face has no artwork.
- **With fingers** (`gestos.ts`, `vista-previa.tsx`): the card frame is `touch-none`, so the browser does not scroll or zoom the page. One finger drags the artwork and two fingers drag and pinch it (zoom). Because a two-finger move delivers one `pointermove` per finger, the gesture is not applied per event: `gestos.mover` only records where each finger is and the change is taken **once per animation frame** (`gestos.tomar`, scheduled with `requestAnimationFrame`); counting each event separately made the centre "dance" and shifted the artwork during a straight pinch. When a finger enters or leaves, the measurement restarts from zero so the artwork does not jump. A third finger changes nothing. `cambioDeGesto` turns the pixels into the fractions `moverEncuadre` expects (movement over the frame size; zoom as `zoomActual * (escala - 1)`). With no hover on touch, the overlay layer is requested on `pointerdown`, before the drag starts. The result goes through the same `vivo` / `onEncuadre` / `acabar` path as the mouse, so the card keeps the same fingerprint.
- The artwork that moves is that of `caraArte`: the selected part, or part 1 when the selected part has no artwork of its own (`resumen.artePropio === false`: part 2 of a flip or adventure shows part 1's). Faces without artwork, and the meld back, get `null` and use the old path (each change repaints through `/d/`).

### `src/lib/imagen-viva.ts`

| Export | Behaviour |
|---|---|
| `CargaUltima` | Loads one image at a time; if more arrive meanwhile, only the last is kept; reports busy/idle |
| `useImagenViva(url)` | Keeps the last successfully loaded URL (`mostrada`) until the new one loads; `cargando` flag |
| `useRafaga(valor, ms=250)` | `true` while the value changes faster than every `ms` |
| `useAlRitmo(valor, ms=60)` | Passes a value through at most every `ms`, always delivering the last |
| `cargarEnNavegador` | Default loader (an `Image` object warms the browser cache) |

Tests: `src/lib/__tests__/imagen-viva.test.ts` (`CargaUltima`).

## The form (`formulario.tsx`)

Six tabs in a `Tabs` component; `cambiar(d => d')` is the only way to edit the design. All labels go through `t()` with Spanish source strings.

| Tab | Content |
|---|---|
| Carta (Card) | Read-only original data (name, cost, type, P/T, rarity, set/number, detected layout via `MAQUETACIONES`), `Partes` (how the text splits), style selector, variant selector (pack styles with `variantes`), collection selector + "Manage collections…", "Ready to print" switch (`status`) |
| Textos (Texts) | Two blocks: the deck's design language and, below it, English (the original); with English as design language, English and Spanish. Each has themed name, the type line (every language except English; edits `typeLine` of the card data for that language, an empty field goes back to the English line on blur; the placeholder is the English line), flavour text, rules (official text shown read-only; "Write by hand" sets `rulesOverride`; "Restore the official" clears it); `TraduccionSugerida`. Texts are read and written with `textosDe`/`conIdioma` from `src/lib/por-idioma.ts`, because the generated `ByLang` type only declares `es` and `en` (see [Frontend Architecture](Frontend-Architecture)); a language other than Spanish or English shows empty fields rather than the English texts, matching `FaceDesign::textos` in Rust. "Show flavour text" switch (`options.showFlavor`); any text may contain emoji, painted in colour by the engine (see [Designer-Engine](Designer-Engine)) |
| Arte (Art) | Upload image / Paste / Scryfall art / Crop from a card; source and size; warning under 900 px width; sliders for zoom (1–3), horizontal/vertical offset (-1..1), rotation (-180..180); "Initial framing" |
| (Texts and Art) | Both tabs start with the part selector (`SelectorParte`) when the design has more than one face: «Cara n» / «Parte n» plus the face's name, the same state as the preview's selector, so the second artwork of an aftermath or split card is set right where the artwork is edited. In Art, a part without artwork of its own (`resumen.artePropio === false`) shows «Esta parte no lleva ilustración propia…» and an «Ir a la parte 1» button instead of the controls. |
| Marco (Frame) | "Own frame for this card" switch (`design.frame`), `EditorMarco`, emblem (collection's / none / own), custom title squeeze |
| Pie (Footer) | Collection number (typing sets `numberManual`), rarity letter, set code, artist, credit, universe, year, "original name" placement; empty means "from the collection" (placeholder shows the inherited value) |
| Ajustes finos (Fine tuning) | Own fine-tuning for this card, or the collection's; "Use these settings for the whole collection" |

Details worth knowing:

- **Artwork sources** (`PestanaArte`): "Upload" opens the native file dialog through `abrirParaImportar` (`src/lib/dialogos.ts`), imports it with `blob_import_files`, then `art_from_blob`. "Paste" calls `art_from_clipboard` (Rust reads the clipboard because WebKitGTK denies `navigator.clipboard.read()`). "Scryfall art" calls `art_from_scryfall` for the card's `scryfallId` and current face (disabled for a card Scryfall does not have, such as a Cockatrice token: its `scryfallId` is empty). "Crop from a card…" opens `RecortarDialog`. Sliders and the preview drag write the same `framing`.
- **Styles** (`estilos.ts`): the selector merges built-in `ESTILOS` (Borderless, Extended, Classic, Full art) with the pack's own styles, named with `nombreEnIdioma(nombres, lang, id)`: the pack's name in the interface language, else English, else the id (the same for variants). A pack style is stored as `style` (its built-in base, used as fallback if the pack lacks it) + `estiloPack` (its id), and shown as the value `pack:<id>`; `elegirEstilo` converts back. `packEfectivo(design, colecciones)` = card frame pack, else collection's, else `"builtin"`. Changing the frame pack in the Marco tab clears `estiloPack` if the new pack lacks it. With no `estiloPack`, `valorEstilo(style, estiloPack, pack)` shows the pack's stand-in (`PackInfo.sustitutos[style]`) when the pack lacks the built-in style, so a Balatro card on Classic shows (and draws) `joker`; the variant selector follows that shown style. After removing a pack in Letters, frames and symbols, the downloadable list is reloaded, so a removed downloadable pack (Balatro) is offered for download again.
- **Frame editor** (`EditorMarco`, exported and reused by collections): pack selector, colour (auto / one palette colour / gradient / custom hex), legendary crown (auto/on/off), rules box (auto/dark/light/tint). Packs not yet installed appear as "Original (download)" and "<Pack> (download)"; picking one starts the Rust download with a progress bar and then applies the pack.
- **Fine tuning** (`ajustes-finos.tsx` → `AjustesFinos`): size of title/mana symbols/type/rules/P-T/footer (50–160 %), rules and footer line spacing (70–160 %), per-element vertical offset in mm (-3..3), own radius for the artwork window and for the card corners. A 100 % size is stored as `undefined`; for rules, `rulesSize === undefined` means "automatic" (the toggle "Rules: automatic size"). `hayAjustes` reports whether anything differs from `AJUSTES_CERO`. "Own settings for this card" copies the collection's fine tuning as a starting point. Under "Rules box": "Rules box height" (-10..10 mm in 0.5 steps; 0 = as the frame, stored as `undefined`) and "Height follows the text", a three-way `Selector` (`alturaDe`/`AlturaCaja`: "By frame" = `undefined`, "Dynamic" = `true`, "Fixed" = `false`) that writes `rulesBoxDynamic`. In the frame editor (`EditorMarco`) the custom-tint box colour comes with a "Tint opacity" slider (`FilaDeslizador`), the only rules-box opacity control (fine tuning used to have a second one, "more opaque rules box background", which was removed because it did the same): the native colour input has no alpha, so the opacity is stored as the alpha pair of an 8-digit hex (`opacidadDe`/`alfaHex`) and preserved when the colour changes. Under the art: a "Custom art fade" switch that stores `artFade: 12, artFadeExtension: 7` (the extended frame's values) and shows the sliders "Art fade" (0–25 mm) and "Fade extension" (0–35 mm); switching it off clears both. `hayAjustes` also counts `artFade`, `artFadeExtension`, `rulesBoxHeight` and `rulesBoxDynamic`.
- **Pass to collection**: `PestanaAjustes.pasarAColeccion` saves the card's fine tuning into its collection (`collection_save`), clears the card's own, and calls `rehacerMiniaturas()` so other cards' thumbnails update.
- **Style and settings per face** (`por-cara.ts`, `AjustesDeCara` in `formulario.tsx`): on cards with two printed faces (`resumen.carasImpresas > 1`) the Card, Frame and Fine tuning tabs start with the face selector and, from face 2 on, a switch "Style and settings of its own for this face". Off, the face follows the card (face 1) and the tab is shown dimmed and not editable; on, `conAjustesPropios` gives it a copy of the card's style, variant, frame, emblem and options (`faces[i].ajustes`). The tabs know nothing about faces: they receive the projected design (`proyectar(design, cara)`) and a `cambiar` wrapped by `cambiarEnCara`, which sends what changes in style, frame, emblem and options to the face's `ajustes` and everything else (collection, status) to the card. Footer, texts and artwork keep their own per-face or per-card logic. Tests in `__tests__/por-cara.test.ts`.
- **Suggested translation** (`traduccion.tsx`): works on the deck's design language. Hidden for English and for the languages without printed cards (`idioma(lang).impresas` false); otherwise shown only when that language has no official text (`sinTextoEn(card, lang)` from `por-idioma.ts`) or its type line equals the English one. "Search official phrases" calls `design_suggest_translation(design, cara, lang)` (slow: one Scryfall search per sentence); the result shows found sentences (`traducida`, green) vs. left in English (amber), with "Use" for the type line and "Use as rules in {idioma}" (sets `rulesOverride` on that language's text). The response is dropped if the card/face changed meanwhile (`claveActual` ref).

## Tablet and phone

`DisenarScreen` is one screen that changes with `useFormato()` ([Mobile](Mobile)); the desktop layout above is untouched.

- **Tablet** (`tamano === "tableta" && tactil`, or a phone: `listaEnHoja`): three panels do not fit, so the card list moves into a sheet (`Hoja`, opened by a "Cards of the deck" button in the toolbar) and the panels are two (`proxybuilder.paneles.disenar2`). With touch the toolbar may wrap onto several rows, and touch targets are 44 px; the «i» of `ConAyuda` next to the toolbar's bigger buttons is bigger too (`claseAyuda={AYUDA_GRANDE}`). Why only with touch: a desktop window of 960–1023 px with a mouse is `tableta` by width, and it keeps the three-panel layout it always had.
- **Phone**: the same form and the same options as on desktop, arranged differently. Upright: a bar (previous card, the current card's name and the deck's, which open the card list as a bottom sheet, next card, the save indicator and a "..."), the live card (`VistaPrevia` with `compacta`), then `Formulario` and a footer with discard and save. The card takes 44 % of the visible height, 22 % while a field is being typed in, so the field fits above the keyboard. On its side: the card at full height in its own column (`anchoColumnaCarta`, the card's width plus room for its controls) and the bar, the form and the footer on the right. Why: every stacked row costs height, and with about 360 dp on its side the previous arrangement left no room for the card at all. Both orientations are one grid, not two trees: otherwise rotating the phone remounted the form and went back to its first tab. The footer hides while the keyboard is open (`data-teclado`), and on its side the bar and the tabs too, so what is being typed stays visible.
- **`VistaPrevia` with `compacta`**: no rows above or below the card. What desktop keeps there floats beside it, in the space the card's proportion leaves free (`CONTROLES_CARTA` on each side): the design language (`SelectorIdioma` with `soloBandera`) and the faces or parts on the left, the safety margin and the warnings on the right (`Incidencias` with `compacta`: in a column, and only the levels that have something). The card's height is what this buys.
- **The "..." sheet** (`HojaMenu`, "Opciones de la carta"): the copies, «Crear variante» and «Quitar diseño», and below them what desktop has in the toolbar: «Renumerar», «Diseñar el deck», «Exportar imágenes», «Colecciones» and «Letras, marcos y símbolos». Those four dialogs open as they are on any format; «Colecciones» is list then editor on a phone (`BarraSeccion`, which replaces the title in the editor, and `volverConEscape` for Back), since the two columns do not fit. The six tabs share one row: each measures what its text does (`PESTANA`) and a long label wraps.
- **Keyboard.** `useAltoVisible(movil)` measures the visible height from `visualViewport` (the WebView does not shrink `100%` or `dvh`; `altoVisible` is the pure maths) and whether a field is being typed in; the screen's box is cut to that height and the focused field is scrolled into view once the keyboard is up. Moving from one field to another does not shrink and stretch the card (a short delay absorbs the focus change).
- **Incidences** (`incidencias.tsx`): with a finger or a pen the counters open their popover with a tap, as there is no hover, and it stays open while read; with the mouse, entering and leaving still open and close it (`conRaton`).
- **Cropping artwork** (`recortar-dialog.tsx`, `rectangulo.ts`): with a finger or a pen, the rectangle is grabbed by the corner nearest to the finger (radii in px, as a finger covers more than a mouse), by its inside to move it or by the outside to draw a new one, and a second finger does not change what the first one grabbed; corner handles are bigger with touch. **With the mouse it is as always**: every press draws a new zone (`raton` → `agarre = "nuevo"`). All in fractions of the card.
- **Leaving with an unsaved card**: on a phone the card is saved and then the screen changes; there is no "discard" question ([Settings and Shell](Settings-and-Shell)). Android's back button from Design returns to Deck.

Tests: `__tests__/gestos.test.ts`, `rectangulo.test.ts` and `altura.test.ts` (pure logic only).

## Dialogs

| Dialog | File | Commands | Notes |
|---|---|---|---|
| Collections | `colecciones-dialog.tsx` | `collection_list/save/delete`, `fonts_list`, `packs_list`, `blob_import_files` | Sidebar list with per-row menu (duplicate, delete); editor sections General, Frame, Emblem, Fonts (title/rules family, weights 400–900), Footer (set code, rarity letter, artist, credit, universe, year, Spanish and English footer templates plus one for the deck's design language when it is another ("Footer template ({idioma})", written with `conIdioma`), with tokens `{num} {rarity} {original} {set} {lang} {artist} {credit} {universe} {year} {brush} {star}`, tab = column, newline = row, text after `{>}` right-aligned), Fine tuning. Closing with unsaved changes asks for confirmation (`cambiosSinGuardar`). On close, if anything was saved or deleted, `rehacerMiniaturas()` runs. |
| Letters, frames and symbols | `recursos-dialog.tsx` | `fonts_list/import/remove`, `fonts_free_list`, `font_free_download`, `packs_list/import/remove`, `original_*`, `packs_downloadable_*`, `pack_extra_use`, `symbols_status` | Tabs Letters / Frame packs / Symbols. Imports `.ttf/.otf`, pack from folder or `.zip`; free OFL fonts catalogue with PNG samples from `src/assets/letras/`; downloadable pack rows with a "Contents" panel whose extras (backs, tokens, basic lands, finished cards) can be set as the deck back (`useDeck.aplicar({ defaultBack })`) or inserted as a custom card (`cartaPropia` + `insertar`). On close, `rehacerMiniaturas()` if anything changed. |
| Design the deck | `lote-dialog.tsx` | `design_drafts_for_deck`, `job_cancel`, events `design://progress/done` | Scope all/selection, collection selector, progress bar, cancel. Results collected and applied to the deck in one `setCartas` even when cancelled. Network/rate-limit errors abort; per-card failures are counted and reported. |
| Export images | `png-dialog.tsx` | `design_export_png`, `design_complete_lang` (via `completarIdioma`), `job_cancel`, events `designpng://progress/done` | 300/600/900 dpi; "Languages": a checkbox per language of the 15 (flag + native name), the deck's design language ticked by default; folder via `elegirCarpetaParaExportar`. Before exporting, each chosen language other than Spanish and English is completed on the chosen cards, then thumbnails are redone, because Rust paints whatever data the design has. Languages are sent in table order; each lands in a folder named by its code. Copies export once. |
| Crop artwork | `recortar-dialog.tsx` | `art_from_card` | Lists deck cards that have an image and are not already designed, one per blob; drag a rectangle (initial guess `x .08, y .11, w .84, h .45`); must be at least 5 % per side; the result is a PNG blob. |

All long jobs use `lanzarTrabajo` (`src/lib/trabajos.ts`): it subscribes to the progress and done events **before** launching so a fast job cannot lose its final event, and buffers events until the `jobId` is known.

### Renumber and re-thumbnail (`renumerar.ts`)

- `renumerar(t, mensaje)` → `design_renumber` → `aplicarCambiadas` (one history step) and an announcement ("N cards renumbered" / "Numbering already up to date").
- `rehacerMiniaturas()` → `design_rerender` → `useDeck.refrescarCartas(antes, nuevas)`: replaces only cards that are still identical to what was sent, marks the deck dirty without a history entry (it is not a user edit; if the user changed the card meanwhile their change wins). Called when a deck opens (`src/features/shell/use-deck-inicial.ts`) and when the collections/resources dialogs close, and after "pass to collection". Errors are swallowed (it will retry next time).

## Internationalisation

Rules from the project: all text through `t("Spanish source string")`; each language's translation in `src/i18n/<code>/disenar.json` (an object keyed by the Spanish string); label tables that live outside components use `paraTraducir("…")` (a no-op marker so `pnpm idiomas` sees the literal) and are translated with `t()` where rendered (`textos.ts`, `GROSORES`, `TIPOS_EXTRA`). `pnpm idiomas` (`scripts/idiomas.mjs`) fails when a requested string is missing, and a string must not appear in two area files. Rust never writes user prose: warnings arrive as `Aviso` variants and are turned into text by `textoAviso`; errors by `useLang().mensaje(e)`. See [Internationalization](Internationalization).

## Tests

| File | Covers |
|---|---|
| `src/features/disenar/__tests__/encuadre.test.ts` | `moverEncuadre` (1:1 following, bounds, zoom 1–3), `claveCapa` (ignores framing only), `geometriaArte` (centered, edges, aspect-only, 90° rotation), `huecoSinGirar` and `arrastreEnLaPieza` (rotated pieces) |
| `.../estilos.test.ts` | built-in + pack styles in one selector; `elegirEstilo` |
| `.../grupos.test.ts` | `scryfallDe`, `agrupar` (also Cockatrice tokens), `estadoDe`, `antesDe`, `numerosUsados`, `aplicarAlDeck`, `quitarDiseno` |
| `.../renumerar.test.ts` | `aplicarCambiadas`, `renumerar`, `rehacerMiniaturas` (errors, concurrent edits) |
| `.../textos.test.ts` | every `Aviso` variant has text, languages named by their native name (`faltanLetras`, `reglasEditadas`, `faltaNombre`), `esGrave`, unique layout names |
| `src/lib/__tests__/imagen-viva.test.ts` | `CargaUltima` |

There are no component tests for the form or the preview; the live behaviour is checked by running the app. Run with `pnpm check` ([Testing and CI](Testing-and-CI)).

## Gotchas

- Do not compute card geometry in the screen. The only geometry here is artwork placement during a drag, and it deliberately mirrors the engine's own computation; a final Rust render always replaces it.
- `design`/`original` comparison is `JSON.stringify`, so key order matters: always spread existing objects rather than rebuilding them.
- `useBorrador`'s effects intentionally omit some dependencies (they key on card id/group key); adding them would reload the draft on every deck change.
- Per-face state: `cara` resets to 0 when the selected group changes. In split/aftermath layouts the "faces" are parts of one printed face (`carasImpresas === 1`, the selector says "Part N"); each part still has its own artwork, so the Art tab with "Part 2" selected sets the art of an aftermath card's bottom half, and its "Scryfall art" button fetches only the second half's illustration (`art_from_scryfall` with `cara = 1`, see [Designer-App-Layer](Designer-App-Layer)).
- A `huella` from before the latest edit may arrive late; always check `alDia` before treating it as exact.
- `WithTooltip` instead of native `title=` (checked by `pnpm check:title`); modals are fully opaque.

## Where to start when extending

- New form field: add the field to the Rust model (`CardDesign`/`DesignOptions`/`FooterOptions`, `#[derive(TS)]`), regenerate bindings (`pnpm bindings`), add a control in the right `Pestana…` function using `cambiar`, make sure the engine reads it (otherwise the hash will not change visibly), write the Spanish source strings and add their translation to every language's `disenar.json` (`pnpm idiomas` fails otherwise).
- New dialog: add a `Dialogo` kind in `ui-store.ts`, mount it in `src/App.tsx`, reuse `lanzarTrabajo` for jobs.
- New warning: add the `Aviso` variant in Rust, a case in `textoAviso` (**Inferred:** the `switch` has no `default`, so the compiler should flag the missing case), and a test line in `textos.test.ts`.

On a phone the form rows put the label above the control: `Fila` of `src/components/campos.tsx` with `apilarEnMovil`.

## See also

- [Designer Overview](Designer-Overview), [Designer Engine](Designer-Engine), [Designer Composition](Designer-Composition), [Frame Packs](Frame-Packs)
- [Designer App Layer](Designer-App-Layer), [Card Editor Dialog](Card-Editor-Dialog)
- [Mobile](Mobile), [Settings and Shell](Settings-and-Shell), [Frontend Architecture](Frontend-Architecture), [State Stores](State-Stores), [IPC and Error Handling](IPC-and-Error-Handling), [Internationalization](Internationalization), [Live Preview](Live-Preview)
