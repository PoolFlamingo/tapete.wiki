# Export

**English** · [Español](Exportación)

Exporting turns the deck on screen into one or more print-ready PDFs, and also exports the deck as a text list (Moxfield, Arena, MTGO, plain) or as a `.tapdeck` package. The PDF export is a long, parallel, cancellable background job with progress events that never leaves a half-written file under the final name.

Source: `src-tauri/src/commands/export.rs` (job), `src-tauri/src/jobs.rs` (ids and cancel flags), `src/features/export/` (right panel, row alignment, presets, "more ways to export" menu), `src/lib/jobs.ts` and `src/stores/job-store.ts` (job plumbing on the screen), `src-tauri/crates/tapete-core/src/decklist/export_list.rs` (list text), `src-tauri/src/file_access.rs` and `src-tauri/src/commands/file_access.rs` (where a chosen path may be an Android `content://`, and sharing; see "Export on a phone" below). Settings live in `PrintSettings` (`src-tauri/crates/tapete-core/src/model.rs`).

![Exporting](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/exporting.jpg)

## Public surface

Tauri commands (registered in `src-tauri/src/lib.rs`):

| Command | Where | What it does |
|---|---|---|
| `export_pdf(deck, path, zip?, lang?) -> u32` | `commands/export.rs` | Starts the job in a blocking task and returns the `job_id` immediately. Progress on `export://progress`, result on `export://done`. `path` is a file path or, on Android, a `content://` URI; `zip: true` forces the pieces into a ZIP (see "Export on a phone"). `lang` is the interface language (`exportTo` sends `readLanguage()`), used for the line in each sheet's margin; missing or unknown means English (`seal::language`). |
| `export_cancel(job_id) -> bool` | same | Sets the job's cancel flag (`Jobs::cancel`); `false` if the job no longer exists. |
| `export_estimate(deck) -> ExportEstimate { bytes, images, pages, files, memory, lowMemory }` | same | Rough PDF size, how many PDFs will come out and the memory needed, before exporting (see below). |
| `card_export_image(card, back, settings, deck_back, path) -> String` | `commands/card_image.rs` | Saves one face of a card as an image (right-click → "Export image"): the same image the PDF would hold (retouches, edge darkening, designed cards painted by the engine) at the PDF quality's DPI and without bleed, always with the Tapete stamp painted in the card's language ([The Card Stamp](The-Card-Stamp)). The format comes from the extension (`png`, `jpg`, `webp`, `tif`, `bmp`; none → PNG; other → `InvalidInput`); on Android it comes from the name of the chosen `content://`, which Android supplies. The back is the card's own, the other face of a DFC, or the deck's. |
| `export_calibration(settings, path, texts) -> String` | same | Writes the duplex calibration sheet ([Imaging and PDF](Imaging-and-PDF)); `path` may be a `content://`. |
| `export_open(path)`, `export_reveal(path)` | same | Open an exported file with the system viewer / show it in its folder. Only `.pdf` and `.tapdeck` files that exist are accepted (`exported_file()`), otherwise `InvalidInput`. On Android `export_open` opens the file by sharing it (the system lets the user pick a viewer; `ACTION_VIEW` on a path does not work there) and `export_reveal` answers `Unsupported` (there is no folder to show). |
| `deck_list_text(deck, format) -> String` | `commands/decklist.rs` | The deck as list text for copying. |
| `deck_list_save(deck, format, path)` | same | Writes the list to a `.txt` (path must be absolute and end in `.txt`; a `content://` is written as is, since its name was chosen in the dialog). |
| `file_temp(name) -> String`, `file_share(path)` | `commands/file_access.rs` | The Share path on a phone: a fresh file path inside the cache where the export is written, and the system share sheet for a file (a path or a `content://`). See "Export on a phone". |
| `deck_export_package(id, path) -> u64` | `commands/library.rs` | Saves the `.tapdeck` from the stored deck ([Deck Package Format](Deck-Package-Format)); `path` may be a `content://`. |
| `preset_list / preset_save / preset_delete` | `commands/library.rs`, `store/presets.rs` | Named print presets (see "Presets" below). |

Events (types in `src/bindings/`, declared in `src/lib/ipc.ts`):

- `export://progress`: `ExportProgressEvent { jobId, phase: "prepare" | "compose" | "write", done, total }`.
- `export://done`: `ExportDoneEvent { jobId, result: ExportResult | null, error: AppError | null }`. `ExportResult { paths, pages, sheets, bytes }`.

## End-to-end flow

```mermaid
sequenceDiagram
    participant UI as export-panel.tsx
    participant A as actions.ts (exportTo)
    participant T as runJob
    participant R as export_pdf (Rust)
    participant J as run_export() worker
    UI->>A: askDestination (save dialog)
    UI->>R: export_estimate(deck)
    alt estimate > 500 MB
        UI->>UI: warning dialog (lower to JPEG 90 / 300 dpi / export anyway)
    end
    A->>T: runJob("export://progress","export://done", call export_pdf)
    T->>T: listen first, then launch
    T->>R: export_pdf(deck snapshot, path)
    R-->>T: job_id
    R->>J: spawn_blocking
    J-->>UI: export://progress (prepare n/total)
    J-->>UI: export://progress (compose page/total)
    J-->>UI: export://progress (write)
    J-->>T: export://done
    T-->>A: result or error
    A-->>UI: toast with Open / Show in folder
```

### Screen side (`src/features/export/actions.ts`)

1. `askDestination` asks where to save through `saveForExport` from `src/lib/dialogs.ts` (which remembers the last export folder in Rust). Default name: `safeName(deck.name, "pdf")`, which replaces characters that filesystems reject and, if the deck still has the factory name ("Untitled deck" in any of the 15 languages, `visibleName` of `src/lib/deck-name.ts`), uses it in the current language, as on screen.
2. `export-panel.tsx` calls `export_estimate`; above `WARNING_BYTES` (500 MiB) **or** when the estimate says `lowMemory` (`needsWarning` in `actions.ts`) it shows a dialog with three choices: "Lower to JPEG 90", "Lower to 300 dpi" (both change the deck's settings, then export) or "Export anyway".
3. `exportTo(target, t)` reads the deck snapshot from the deck store and throws `{ code: "Busy" }` if `useJob` already has a job. It marks the job as started, then calls `runJob`.
4. On completion: a `Cancelled` error shows "Export cancelled"; any other error is thrown (the caller toasts `message(e)`); success shows a toast with size, path, "Open" (`export_open`) and "Show in folder" (`export_reveal`).

Decision: the deck sent is the in-memory snapshot, not what is in the database. Why: autosave can lag by up to about 800 ms, and a user who changes a setting and exports immediately must get that setting.

`runJob` (`src/lib/jobs.ts`): it subscribes to the progress and final events BEFORE invoking the command, buffers anything that arrives before the `job_id` is known, then replays it filtered by `jobId`. Why: a short job can finish before the `invoke` promise resolves; subscribing afterwards would lose the final event. `useJob` (`job-store.ts`) holds the single running job (`kind: "resolve" | "export" | "language" | "table"`, `jobId`, `phase`, `doneCount`, `total`); the panel shows a spinner, "n/total", a `Progress` bar and a Cancel button (`cancelJob` in `src/features/decklist/actions.ts` calls `export_cancel` for exports). Phase labels: `PHASES` map (`prepare`, `compose`, `write` to "Preparing images...", "Composing pages...", "Writing the PDF...").

### Rust side (`run_export`)

`export_pdf` registers a job (`state.jobs.register()` -> `(job_id, Arc<AtomicBool>)`), marks the app busy with `state.start_job()` (so e.g. the auto-updater will not restart mid-export, see [Releases and Auto Updates](Releases-and-Auto-Updates)), runs `run_export(...)` in `tauri::async_runtime::spawn_blocking` inside `catch_unwind`, always removes the job (`jobs.unregister`) and emits `export://done` with either the result or the `AppError` (a panic becomes `Internal { detail: "panic" }`). Reason: without `export://done` the screen keeps showing the last progress forever and "Cancel" has nothing to stop.

`run_export(state, deck, target, lang_app, cancelled, progress)` does:

1. **Plan.** `plan(deck)` (the same call the preview uses; [Layout Engine](Layout-Engine)).
2. **Designs.** `DeckDesigns::load(state, deck)` (`src-tauri/src/design/paint.rs`) computes the effective design of each designed card (card > collection > factory) once per job.
3. **Order form** (`render_order`). For every occupied slot of every page, build a `RenderSpec` with `render::slot_spec`. If the card has a design, `DeckDesigns::reference` gives a `DesignRef { fingerprint, face, lang }` (which face of the design this slot shows: the front, or face 1 of a designed double-faced card as back or as separate card; see `face_for_slot`), and the spec's `edits` and `edge` are cleared (designed cards get no retouches or edge darkening) and `design` is set. Specs are keyed by `RenderSpec::key()`, so identical slots (e.g. 4 copies of the same card, or the same back on every sheet) are rendered once. `by_slot` maps `(page, slot)` to the key, and `languages` collects, per key, the stamp languages of the slots that use it (`Slot.seal`). The print spec never paints the stamp (`seal: None`).
4. **Prepare.** A rayon pool of `min(available_parallelism, 8)` threads renders each distinct spec: `render_for_pdf` for ordinary images, or `render_design_for_pdf` for designed ones (`paint(...)` with `RenderTarget::Print` at the exact trim pixel size for the chosen dpi, then `render_from_image` for bleed and encoding). Each task checks the cancel flag first (returns `ErrorCode::Cancelled`) and emits `Prepare` progress `(done, total distinct images)`. Each task also decides where the stamp goes on that image for each of its languages: `seal::placements` crops the bleed and runs `seal::place_styled` with the deck's look, `PrintSettings.seal` ([The Card Stamp](The-Card-Stamp)).
5. **Images for krilla.** Rendered bytes become `krilla::image::Image` (`from_jpeg` or `from_png`).
6. **Compose and write**, per output chunk (see splitting): `compose(&sub, &cut_guides, PdfMeta{title: deck.name, document_id: "<hash>-<chunk>", sheet: Some(lang_app)}, |page, slot| …, page_done)`. The callback returns a `SheetCell` with the image and, always, a `SlotSeal { lang: slot.seal, placement }` (the stamp cannot be turned off; if no placement was computed it falls back to `SPOTS[0]` with a pill). `page_done` emits `Compose` progress and returns `!cancelled`. After a chunk is composed, `Write` progress is emitted and `write_atomic` writes it.

`document_id` comes from `document_fingerprint`: SHA-256 of the serialised plan plus the sorted slot-to-spec keys, first 16 bytes in hex. Same deck and settings give byte-identical PDFs.

### Cancellation and atomic writes

- Cancelling sets the shared `AtomicBool`; the prepare tasks and the per-page callback of `compose` observe it and the job returns `PdfError::Cancelled` / `ErrorCode::Cancelled`, which the screen treats as a normal "cancelled" outcome, not a failure.
- `write_atomic` (`src-tauri/src/store/blobs.rs`) writes to `<name>.<ext>.part`, `sync_all`, then renames over the destination. A cancelled or failed export therefore never leaves a half-written file under the real name (test `cancelling_leaves_destination_untouched`).
- Gotcha: progress counters are not perfectly uniform. `Prepare` counts distinct images, `Compose` counts pages across all chunks, `Write` is the chunk index (`t`) over the chunk count, so it never reaches 100 % before `done`.

### Splitting the PDF

`PrintSettings.splitEvery` (`Option<u32>`, UI "Split every N sheets"; empty means a single file). `split_into_files(plan, n)` groups pages by `page.sheet / n`, so the front and back of a sheet always stay in the same file. Output names: `chunk_path` keeps the chosen path when there is one file, otherwise `<stem> (1).pdf`, `<stem> (2).pdf`... next to it. `ExportResult.paths` lists every file written. Test `split_every_two_sheets`. On Android the pieces go into one ZIP instead (below). A cancel after some chunks were written leaves those earlier chunks (each was written atomically); **Inferred** from the loop structure in `run_export`.

### Estimate

`export_estimate` re-runs `plan` and `render_order(.., None)` (no design references, so designed cards are counted by their stored thumbnail blob) and multiplies `pdf::estimate::bytes_per_image(...)` by the number of distinct specs. It is an approximation, used only to warn. Test `estimate_counts_distinct_images`.

It also answers two things for phones. `files` is the number of PDFs that will come out (`split_into_files(plan, splitEvery).len()`), so the screen can ask for a ZIP instead of a PDF before the job starts. `memory` and `lowMemory` are the **memory warning**: `required_memory` adds all the encoded images (krilla keeps them whole until it writes) plus, per worker thread, the decoded card and its working copies (`width x height x 4 x 3` bytes), and `fits_in_memory` says it does not fit when that exceeds 60 % of the free memory that `sysinfo` reports (`free_memory`; 0 means unknown and never warns). Why: on a phone with little memory Android kills the app in the middle of the export, with no error to show, so the warning comes first. It reuses the same dialog as the size warning, with an extra sentence. Tests `required_memory_adds_images_and_per_thread_work` and `a_100_card_png_deck_at_600_ppi_exceeds_2gb_but_not_at_300`.

## Export on a phone (Android)

On Android the save dialog does not return a path but a `content://` URI: a permission the system grants to that one file, with no folder next to it and no extension. Everything that exports goes through `src-tauri/src/file_access.rs` ([IPC and Error Handling](IPC-and-Error-Handling#paths-and-content-uris)) and the desktop behaviour is unchanged (a path is a path).

- **Writing a PDF.** `export_into` (`commands/export.rs`): when `path` is a URI (or `zip` is set) the PDF is composed into a temporary folder in the cache with `file::temporary`, and only then copied to the destination with `file::copy_to`. Reason: a `content://` cannot be renamed, so the atomic write of `write_atomic` (`.part` then rename) does not exist there. The result reports the URI as the only path.
- **Split PDFs and PNG go in a ZIP.** With `splitEvery` set the export would write several files, and one cannot create files next to a `content://`. So the screen asks for a `.zip` (`askDestination` in `actions.ts` calls `willBeSplit`, which reads `files` from `export_estimate`) and `zip_chunks` packs the pieces with `file::zip_list`. The designer's PNG export does the same: Android has no folder picker, so `chooseImagesDestination` (`src/lib/dialogs.ts`) asks for a ZIP and `png_to_zip` (`commands/design.rs`) zips the `es/`, `en/`... folders with `file::zip_folder`. PDFs and images are already compressed, so they are stored as they are (`Stored`), not deflated.
- **Share.** Next to "Save" the phone offers "Share" (in the "more ways" menu of `export-menu.tsx`: share the PDF, the list as text, the `.tapdeck`; and as the action of the "saved" toast, instead of "Open" and "Show in folder"). The screen asks `file_temp` for a path in the cache, exports there (`exportTo(..., { share: true, zip })`, which skips the "saved" toast) and calls `file_share`. Rust copies a file that is not in the cache into it (`for_sharing`: the `FileProvider` of the Android project only sees the cache), works out the MIME type from the extension (`mime_of`) and asks the Android plugin for an `ACTION_SEND` ([Rust App Layer](Rust-App-Layer#android-and-the-mobile-layer)). The copy stays in the cache until the next sweep: the other app reads it when it wants.
- **The panel on a phone** is Deck's "Export" tab, so it drops its own "Export" heading (`export-panel.tsx`); everything else is the same panel.
- **Not on a phone.** "Show in folder" (`export_reveal`) and "Open" with the system viewer do not exist; "Export image" writes to the chosen `content://` like any other file.

The deck's factory print quality is still 600 dpi on a phone (the memory warning is the only protection). **Inferred:** whether a lower default for phones is wanted is still a product decision.

## Settings panel (`src/features/export/export-panel.tsx`)

Every control writes to `deck.settings` through `useDeck.setSettings`, so each change is saved with the deck, is undoable with Ctrl+Z and triggers a plan recompute (100 ms debounce, [Layout Engine](Layout-Engine)). Sections:

| Section | Controls | Setting fields |
|---|---|---|
| PDF | Quality 300/600/900, image format JPEG/PNG, JPEG quality (60-100), split every N sheets | `quality`, `encoding {format, jpegQuality}`, `splitEvery` |
| Double-sided | Off / duplex, interleave DFC pairs, big-card back (only when the plan has a `bigGrid`), calibration sheet | `duplex`, `interleaveDfc`, `bigCardsBack` |
| Page | Paper, landscape, card size (63 x 88, 63.5 x 88.9 or 65 x 90 mm, with a help text about the last one), minimum margin | `paper`, `landscape`, `cardSize`, `minMarginMm` |
| Gap and bleed | Gap, bleed (0-5 mm), bleed fill (repeat edge / mirror), fill corners, bleed on backs | `gapMm`, `bleedMm`, `bleedMode`, `fillCorners`, `bleedOnBacks` |
| Cut guides | Draw guides, colour, width (px), offset from edge, length | `cutGuides {enabled, color, widthPx, offsetMm, lengthMm}` |
| Tapete seal (collapsed) | Position (automatic or fixed on an edge), size (80-150 %), weight normal/thin, always on a dark band. Only the look: the stamp always goes ([The Card Stamp](The-Card-Stamp)) | `seal {position, size, weight, pill}` |
| Darken edges (collapsed) | Mode, amount, band width, auto-detect, apply to Scryfall / uploads / backs | `edgeDarkening` |
| Align rows (collapsed) | Front/back per-row X/Y offsets, measure-and-correct | `rowOffsets` |
| Print presets (collapsed) | Save/load named sets | all of `PrintSettings` |

A footer note reminds the user to print at 100 % (no "fit to page") so the measurements come out exact.

### Factory defaults and why (`impl Default for PrintSettings`)

| Setting | Default | Rationale |
|---|---|---|
| paper / landscape | A4 / portrait | Common case. |
| cardSize | 63 x 88 mm | Official size; the 63.5 x 88.9 option is the 2.5 x 3.5 in poker size, and 65 x 90 fills a sleeve (below). |
| minMarginMm | 5 | Typical unprintable border; the effective margin is `max(min, bleed)`. |
| gapMm | 2 | A white gap, as in the reference tool: each card keeps its exact size (fits sleeves) and bleed does not cover the gap. |
| bleedMm | 0 | Gap instead of bleed by default; bleed stays available. |
| bleedOnBacks | on | Backs match fronts when bleed is used. |
| fillCorners | off | Transparent corners print as paper colour; `corners::fill` only when the user turns it on. |
| cutGuides.enabled | off | Clean sheets by default; colour `#00c853`, 0.5 px, offset 0, length 5 mm when enabled. |
| edgeDarkening | disabled | Only for old scans; amount 80, band 8 %, auto-detect on, applies to Scryfall images only. |
| duplex | off | Most users print single-sided. |
| quality / encoding | 600 dpi / JPEG 95 | Print-quality default with sane size. |
| designLang | `En` (decks saved without it: `Es`) | Language designed cards are painted in (`DesignLang`). Any of the 15 languages; set from the "Language of designed cards" selector (`LanguagePicker`, flag + native name) in the PDF section of the export panel (and the one in the Design preview); a print preset never carries it. Changing it goes through `setDesignLanguage` (`src/features/design/renumber.ts`): for a language other than Spanish and English it first runs `completeLanguage` (job `design_complete_lang`: downloads the Japanese/Korean/Chinese font if needed and the printing of every designed card missing that language), then re-renders the baked thumbnails of designed cards (`design_rerender`), since the sheet shows those. See [Designer App Layer](Designer-App-Layer). |

Test `default_settings_match_fabricard` in `model.rs` pins several of these.

### Card sizes

The selector offers three `CardSize` constants of `src-tauri/crates/tapete-core/src/model.rs` (the panel's `SIZES` map, recognised back by `widthMm`):

| Option | Constant | Use |
|---|---|---|
| 63 x 88 mm | `CardSize::MTG` (default) | The size Wizards publishes. |
| 63.5 x 88.9 mm | `CardSize::POKER` | 2.5 x 3.5 in. |
| 65 x 90 mm | `CardSize::SLEEVE` | Fills a standard sleeve exactly. |

Why 65 x 90: it is the same footprint as 63 x 88 printed with 1 mm of bleed, but the whole image is scaled to that size instead of having its edge repeated or mirrored, which is where bleed shows its artefacts (the repeated border of a scan, a mirrored stripe). The help text under the selector says so ("65 × 90 mm fills a sleeve exactly: like 1 mm of bleed, but with the whole image at that size instead of a repeated edge."). The image is stretched to the cell like any other (`imaging::frame`, see [Imaging-and-PDF](Imaging-and-PDF)): the aspect ratio of 65 x 90 differs from 63 x 88 by under 1 %. Designed cards are rendered at that size from their design (the frame geometry is stretched by the same amount; see [Designer-Engine](Designer-Engine)).

How many fit, with the default 2 mm gap and 5 mm minimum margin ([Layout-Engine](Layout-Engine)):

- A4 portrait: still 3 x 3 (test `a4_portrait_at_sleeve_size_stays_3x3` in `layout/grid.rs`).
- US Letter portrait: only 3 x 2, because three rows need `3 x 90 + 2 x gap + 2 x margin <= 279.4`, that is `margin + gap <= 4.7` mm. Lowering the minimum margin to 2.7 mm (with the 2 mm gap), or the gap to 0 with a margin up to 4.7 mm, gives 3 x 3 again, if the printer can print that close to the edge.

The PDF test `card_in_pdf_has_its_size_in_mm` (`pdf/compose.rs`) checks all three sizes, single- and double-sided.

### Row alignment and the calibration sheet (`align-rows.tsx`)

`AlignRows` shows an X/Y table per row for "Front" and "Back" (range -20..20 mm, step 0.1). Back offsets are entered in the FRONT frame, indexed by front row; Rust applies them before mirroring ([Layout Engine](Layout-Engine)). "Correct with the measured values" opens a dialog where the user types the deviation read on the calibration sheet (right and down positive) per row; `apply` subtracts it from the existing back offsets (rounded to 2 decimals). "Reset" clears both lists. `exportCalibration` saves the sheet from `export_calibration`, passing translated title and four instruction lines (Rust writes no prose; see [Internationalization](Internationalization)).

### Presets (`presets.tsx`) <a id="presets"></a>

`Presets` is a generic "load / save / delete" control over `preset_list`, `preset_save`, `preset_delete`, with `PresetKind` (deleting asks first, «Delete the preset “{n}”?»): `frontOffsets`, `backOffsets` (JSON `Offset[]`) and `print` (JSON of the whole `PrintSettings`). They live in the local library DB (table `presets`, `store/presets.rs`), not in the deck, so they apply to any deck. Loading a print preset merges it over the current settings (`{ ...current, ...s }`) after checking it has a `paper` field; a corrupt JSON shows "That preset is damaged". Gotcha: because it spreads, a preset saved by an older version lacks newer fields and keeps the current values for them.

## Other export formats (`export-menu.tsx`)

With no real card in the deck (blank slots do not count) the "Export PDF" button is disabled and its tooltip says «The deck is empty.»: there is nothing to print. The button is split: the three dots (`ExportMenu`) offer:

| Item | Does |
|---|---|
| Copy: For Moxfield / For Arena / For MTGO / Plain text | `deck_list_text(deck, format)` then clipboard; empty result shows an info toast instead. |
| Download for MTGO (.txt) | Save dialog, then `deck_list_save(deck, "mtgo", path)`. |
| Deck with its images (.tapdeck) | `saveNow()` (flush autosave), save dialog, then `deck_export_package(id, path)`. |

The list text is written by `tapete_core::decklist::export_list` (`ListFormat::{Moxfield, Arena, Mtgo, Text}`):

- Source is the deck's cards (what prints), merging copies of the same printing (name + set + collector number) in order of appearance, not the pasted text.
- Sections (commander, companion, sideboard) are not stored per card, so they are recovered by re-parsing `deck.decklistText` and matching by name (also by front-face name for double-faced cards).
- Tokens (by source or by type line), blank slots and custom cards linked to an external token source are omitted.
- Marks: `counted(&deck.cards)` drops optional cards and extra design variants; sideboard-marked cards go to the sideboard. See [Statistics](Statistics) for the `counted` rule.
- Formats: Moxfield `1 Sol Ring (CMM) 410` with `SIDEBOARD:`; Arena with `Commander` / `Companion` / `Deck` / `Sideboard` headers and front-face names; MTGO `1 Name` with the commander and sideboard after a blank line; plain `1 Name`.

## Failure modes

| Situation | Behaviour |
|---|---|
| Card does not fit paper / invalid settings | `plan` fails: `AppError InvalidInput` with `reason`. |
| Blob missing | `ErrorCode::NotFound` from `read_blob`. |
| Bad image | `ErrorCode::Image` (`reason=too_large` or `detail`). |
| PDF write error | `ErrorCode::Pdf` with `detail`. |
| Cancel | `ErrorCode::Cancelled`, treated by the UI as "Export cancelled". |
| Another job running | UI throws `Busy` before calling Rust. |
| Phone with little free memory | Not a failure: the size dialog adds a sentence (`lowMemory`) and the person decides. |
| Chosen `content://` cannot be opened or written | `ErrorCode::Io` with `detail` (`uri_io_error` logs it). |
| "Show in folder" on Android | `ErrorCode::Unsupported` (`detail: content`). |
| Design lost between planning and render | `ErrorCode::Internal` (`detail: design lost`). |

## Tests

- Rust: `src-tauri/src/commands/export.rs` tests (`export_twenty_cards_in_duplex`, `export_designed_cards`, `a_designed_dfc_puts_each_face_in_place`, `a_designed_plane_prints_large_on_its_sheet`, `cancelling_leaves_destination_untouched`, `split_every_two_sheets`, `estimate_counts_distinct_images`, `calibration_sheet_is_written`, and an end-to-end test), `src-tauri/crates/tapete-core/src/decklist/export_list.rs` tests, `src-tauri/src/jobs.rs`; for the phone, `split_pdf_parts_go_into_a_zip` and the memory tests in `commands/export.rs`, and the `FileAccess` fakes in `file_access.rs`.
- Frontend: `src/features/export/__tests__/actions.test.ts` (mocked event bus).

## Where to start when extending

- New print option: add the field to `PrintSettings` (with `#[serde(default)]` if old decks must still open), regenerate bindings, add a control in `export-panel.tsx`, use it in `layout::plan` or `render::slot_spec`, and add the label to every language dictionary (`src/i18n/<code>/`).
- New list format: add a `ListFormat` variant and a branch in `export_list()`, then an entry in `COPY_FORMATS` in `export-menu.tsx`.

## See also

- [Layout Engine](Layout-Engine)
- [Imaging and PDF](Imaging-and-PDF)
- [Live Preview](Live-Preview)
- [Deck Model](Deck-Model)
- [Deck Package Format](Deck-Package-Format)
- [Decklist Parsing](Decklist-Parsing)
- [Designer App Layer](Designer-App-Layer)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Rust App Layer](Rust-App-Layer)
- [Mobile](Mobile)
- [Deck Sharing](Deck-Sharing)
- [The Card Stamp](The-Card-Stamp)
