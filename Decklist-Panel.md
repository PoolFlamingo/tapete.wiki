# Decklist Panel

**English** · [Español](Panel-de-la-lista-del-mazo)

The left panel of the deck screen (`src/features/decklist/`). It owns the text box where the user pastes a card list, the buttons that turn that list into cards (replace or append), the "Detect tokens" dialog, the Archidekt URL import, own-image uploads, and the resolve options (language, image policy, preview quality). Everything heavy (parsing, Scryfall, downloads) runs in Rust; the panel only drives it and paints state.

For the parser itself see [Decklist Parsing](Decklist-Parsing); for the Scryfall side of resolving see [Scryfall Integration](Scryfall-Integration).

![Main view](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/main-view.jpg)

## Files

| File | Responsibility |
|---|---|
| `src/features/decklist/decklist-panel.tsx` | `DecklistPanel` (layout, buttons, options, confirmations) and `PanelFooter` (footer: running job or summary) |
| `src/features/decklist/list-editor.tsx` | `ListEditor`: the text box with line numbers and red marks on lines Rust could not read |
| `src/features/decklist/actions.ts` | Plain functions behind the buttons: `resolveDecklist`, `loadList`, `reapplyLanguage`, `addCustomImages`, `uploadCustomCards`, `uploadCardBack`, `genericCardBack`, `chooseImages`, `cancelJob` |
| `src/features/decklist/tokens-dialog.tsx` | `TokensDialog`: "Detect tokens" review dialog |
| `src/features/decklist/example.ts` | `EXAMPLE`: the sample list behind the "Example" button |
| `src/features/decklist/__tests__/actions.test.ts` | Vitest coverage of `actions.ts` |
| `src-tauri/src/commands/decklist.rs` | `parse_decklist`, `deck_list_text`, `deck_list_save` |
| `src-tauri/src/commands/cards.rs` | `resolve_decklist`, `job_cancel`, `deck_tokens_detect`, `import_archidekt` |

Decision: the button logic lives in `actions.ts`, outside the components. Why: the context menu of a card and the drag-and-drop of files onto the preview reuse the same functions (`src/features/preview/file-drop.ts` imports `addCustomImages`, `IMAGE_EXTENSIONS` from it).

## Layout

`DecklistPanel` is a vertical `ResizablePanelGroup` (`react-resizable-panels`, layout persisted in `localStorage` under `tapete.panel-lista`) with two panels:

1. `list`: the `ListEditor` text box. Its height is user-adjustable through the handle.
2. `options`: a fixed strip (line count, "Load list", "Add", "Add tokens automatically" checkbox, "Detect tokens") and, below it, a shared `ScrollArea` with the collapsible `FieldSection`s: "Import from URL", "Custom images", "Experimental cards" (only where there are, see below), "Game lists" (only with a deck open) and "Options". "Game lists" shows the deck's game lists through `GameListRows` (`features/table/lists/game-lists.tsx`): each one opens the editor of the table (the total price beside it opens the price breakdown), "New game list…" makes one, and it is reread whenever the deck has been saved; see [Game Table](Game-Table).

Header buttons: "Sets" (opens the [Set Browser](Set-Browser) via `useUi.getState().open({ kind: "sets" })`), "Example" (`setWithoutHistory({ decklistText: EXAMPLE })`), "Clear" (empties only the text box; the deck's cards are untouched).

**On a phone** (Deck → List) the panel is another arrangement of the same pieces (`editor`, `loadBlock`, `sections`, `dialogs` are built once and placed by each layout). On top, the phone's usual `TopBar` "Card list" with the set browser as an icon button and a "..." (`MenuButton`) whose rows are "Insert an example list" and "Empty the box (the deck's cards aren't touched)". Below it, **one column that scrolls** inside a `ScrollArea`: the text box at a fixed `38dvh` (at least 10 rem), the load strip and the three sections, and the `PanelFooter` at the bottom. There is no resize handle: with a finger the height is not shared out, and two nested scroll areas would fight over the same gesture. See [Mobile](Mobile).

The footer `PanelFooter` shows either the running job (`useJob` -> `job.phase`, `doneCount/total`, a `Progress` bar and a Cancel button, disabled until `job.jobId` is known) or "N cards · P sheets" (`useDeck` card count and `usePlan` `plan.sheets`), plus a "N marked" count of cards with `DeckCard.mark` and the last action message (`useUi.lastAction`, auto-cleared after 8 s).

## The text box and live parsing

`ListEditor` is a plain `<textarea>` that grows with its content inside the shared `ScrollArea` (so numbers and text scroll together and the project's scroll rules hold). Line height is a constant `LINE_HEIGHT = 20` px shared by the gutter and the textarea.

- 250 ms after the last keystroke it calls `call("parse_decklist", { text })`. A `isCurrent` flag drops stale responses; a failure is ignored because the next keystroke re-parses.
- The result (`ParsedDecklist`: `lines`, `cardCount`, `invalidCount`) goes up through `onParsed` to the panel, which uses `parsed.cardCount` to enable the load buttons and shows "N cards in the list" / "N lines not understood" in red.
- Lines with `kind === "invalid"` get a red gutter number with a tooltip (`REASONS`: one message per `LineError`: `zeroQuantity`, `badQuantity`, `tooMany`, `emptyName`) and a red band behind the text.

`parse_decklist` (`commands/decklist.rs`) is a synchronous, cheap `#[tauri::command]` that just calls `tapete_core::decklist::parse`. The text itself is deck state: `useDeck` -> `deck.decklistText`, written through `setWithoutHistory` (a change that does not enter the undo history but is autosaved; see [State Stores](State-Stores)).

## Flow: "Load list" and "Add"

```mermaid
sequenceDiagram
    participant UI as DecklistPanel
    participant A as actions.ts
    participant R as Rust commands/cards.rs
    participant S as resolve::resolve
    UI->>A: loadList(text, "replace" | "add", t)
    A->>R: parse_decklist(text)
    A->>A: resolveDecklist(list, t)
    A->>R: runJob: resolve_decklist(list, options)
    R-->>A: jobId (spawned task)
    R->>S: resolve(api, InApp, list, options, cancelled, progress)
    S-->>A: event resolve://progress {jobId, progress}
    S-->>A: event resolve://done {jobId, result | error}
    A->>A: deck.apply / setCards(insertCards)
```

Step by step:

1. `pressLoad` checks `hasCards && ui.confirmOnLoad`; if both are true it opens the `ConfirmDialog` dialog ("Replace the deck's cards?" with a "Don't ask again" checkbox that flips the `confirmOnLoad` preference). "Add" never asks.
2. `loadList` re-parses (`parse_decklist`) so it never relies on a stale `parsed`. A list with `cardCount === 0` announces "The list has no cards" and stops.
3. `resolveDecklist` refuses to start if `useJob.getState().current` is set (it throws `{ code: "Busy", params: {} }`), sets `useJob.start("resolve", ...)`, and launches the job with `runJob("resolve://progress", "resolve://done", ...)` from `src/lib/jobs.ts`. The options sent are `{ lang: ui.lang, imagePolicy: ui.imagePolicy, addTokens: ui.addTokens }` (`ResolveOptions` in `src-tauri/src/scryfall/resolve.rs`).
4. `runJob` subscribes to both events **before** invoking the command and buffers events that arrive before the job id is known. Why: a short job can finish before `invoke` returns its id.
5. Progress events carry `ResolvePhase` (`lookup`, `language`, `tokens`, `images`); `PHASES` maps each to a translated label ("Searching cards…", "Searching the language…", "Searching tokens…", "Downloading images…").
6. On `resolve://done`: `error.code === "Cancelled"` -> `resolveDecklist` returns `null` and `loadList` announces "Cancelled: nothing was changed"; any other error is thrown (toast via `message(e)`); otherwise the `ResolveResult` (`cards: DeckCard[]`, `unresolved: Unresolved[]`) is applied.
7. Apply: **replace** -> `deck.apply(() => ({ cards: r.cards }))` and clear the selection (undoable with Ctrl+Z); **append** -> `deck.setCards((c) => insertCards(c, r.cards))` (`src/lib/deck-ops.ts`, inserts at the end).
8. `warnUnresolved` builds the warning "Not found: A, B, C, D, E (+N)" (first five names, then a count) from `r.unresolved`; the panel's `guarded` wrapper shows any returned string as `toast.warning`.
   Before that, `loadList` notes those lines apart from the deck (`deck_missing_note`: name, copies and section; «replace» also forgets the earlier ones), so that a game created with «Allow experimental cards» can play them with only their name (see [Game Table](Game-Table)). In an **experimental** deck, the ones of the main deck, the commander and the companion are not noted: they go in as proxies with their name, to be filled in (`own_cards_from_list`), and the warning says so (see [Experimental Cards](Experimental-Cards)).
9. The `finally` in `resolveDecklist` always calls `useJob.finish()`.

Rust side (`resolve_decklist` in `src-tauri/src/commands/cards.rs`): allocates a job (`state.jobs.register()` -> `(job_id, cancelled)`), spawns an async task that holds the busy marker (`state.start_job()`), runs `resolve::resolve` with `InApp` (an implementation of the `ResolveStore` trait that writes images into the blob store and records card data in the Scryfall cache), emits the two events and deregisters the job (`jobs.unregister`). `InApp` also provides the English-name lookup for non-English lines (`sources::english_names`) and the Cockatrice token catalog fallbacks (`external_by_name`, `externals_created_by`; see [External Sources](External-Sources)).

Section mapping inside the resolver: a `Sideboard` section arrives as `CardMarker::Sideboard` and a `Maybeboard` section as `CardMarker::Optional` (`src-tauri/src/scryfall/resolve.rs`, `Section::Sideboard => Some(CardMarker::Sideboard)`). Marked cards are printed but do not count for deck size, copies or statistics (see [Deck Model](Deck-Model) and [Statistics](Statistics)).

Cancel: `cancelJob` calls `job_cancel { jobId }` (`commands/cards.rs`, returns `bool`), or `export_cancel` when the running job is an export. Cancelling leaves the deck untouched.

## Options section

| Control | Store field (`useUi`) | Notes |
|---|---|---|
| Card language (`LANGUAGES`, built from `SCRYFALL_LANGUAGES` of `src/lib/languages.ts`: en, es, fr, de, it, pt, ja, ko, ru, zhs, zht, each shown by its own name, untranslated) | `lang` | Sent as `ResolveOptions.lang`. If the language does not exist for a card, the resolver falls back to English and marks `meta.langFallback` (badge "↩ EN"). |
| Images | `imagePolicy` (`ImagePolicy`: `withImage`, `bestAvailable`, `highresOnly`) | Which printing is chosen when the list does not give a set. |
| Preview quality | `previewQuality` (244, 488, 672, 745 px) | Screen only; the PDF always uses export resolution. |
| Ask before replacing | `confirmOnLoad` | Default on. |
| Add tokens automatically | `addTokens` | Default off. Tokens come from the English printing's `all_parts`. |

### Reapply language

"Reapply language" -> `reapplyLanguage(t)`:

1. `listToReapply(deck.cards)` (`src/lib/cards.ts`) builds a synthetic `ParsedDecklist` with one line per copy of every card that is **not locked** (`c.locked`), is `source.kind === "scryfall"` and has a name, using its set and collector number, and returns the parallel list of card ids.
2. `resolveDecklist(list, t, { addTokens: false })` runs the normal job (tokens off so the deck does not grow).
3. `applyReapplied(cards, ids, r.cards, unresolved)` pairs new cards with old ones in order, skipping lines whose `lineNo` is in `unresolved`; the new card takes the old `id`, `edits` and `locked`, and keeps a custom back if the old card had one.
4. Result: "Language reapplied to N cards".

If nothing qualifies: "There are no unlocked Scryfall cards" and Rust is not called.

## Detect tokens (`TokensDialog`)

Opened by `useUi.open({ kind: "tokens" })` ("Detect tokens" button, disabled when busy or the deck is empty). It finds tokens that the cards **already in the deck** create and that the deck does not yet have, including own cards linked to Scryfall (see [Card Identification and OCR](Card-Identification-and-OCR)).

1. On open it calls `deck_tokens_detect { cards }` with the current deck cards. Returns `SuggestedToken[]` (`{ card: CardSummary, createdBy: string }`).
2. Rust (`deck_tokens_detect` in `commands/cards.rs`): `scryfall::auto_tokens::missing_from_deck` collects Scryfall ids from the deck, reads each card from the local cache (`cache::read`) and follows the English printings' `all_parts` to find tokens; it excludes tokens already present by id, by the same token from another collection, or by name (also hand-made own cards). Found tokens are written to the Scryfall cache. Then it adds tokens that Scryfall lacks from the Cockatrice catalog (`sources::cockatrice::catalog`, `created_by(name)`) unless a card with that name is already in the deck or in the proposals. Network errors from the Cockatrice catalog are swallowed (`if let Ok(cat)`), so Scryfall results still arrive.
3. The dialog shows the proposals in a `CardGrid` with all of them pre-selected, plus a list "{token}: created by {card}".
4. "Add N tokens" calls `fetchCard(p.card)` for each selected proposal (see [Add Card and Variants](Add-Card-and-Variants)) and appends them with `insertCards(cs, new)`. Announces "N tokens added".

`TokensDialog` passes `unsavedChanges={false}` and refuses to close while adding (`adding`).

## Importing from Archidekt

The "Import from URL" section calls `import_archidekt { url, includeSideboard }` (`commands/cards.rs`). It extracts the deck id with `archidekt::id_from_url`, GETs `https://archidekt.com/api/decks/{id}/` with the shared `tls::USER_AGENT` user agent (`Tapete/<version> (+https://tapete.zodhub.app)`), maps 404/403 to `NotFound` and other non-success statuses to `Network`, then `archidekt::from_json(text, include_sideboard)` returns `ArchidektImport { text, list }`. The panel puts `r.text` into the text box (`setWithoutHistory`) and announces "List imported from Archidekt (N cards)"; it does **not** load the cards: the user still presses "Load list". A bad URL is `InvalidInput` with `reason = "bad_url"`.

Gotcha: this is the one place where Rust talks to a host directly with `reqwest::Client` instead of going through `sources::ExternalFetcher` (see [External Sources](External-Sources)). The panel text states that Moxfield cannot be imported (copy and paste its list instead).

## Experimental cards

The section `ExperimentalRows` (`features/own-card/experimental-rows.tsx`), only in an experimental deck or one that has such cards: «New card» (from nothing), «Are they out yet?» and, if an earlier load noted names that were not found, «Create N proxies». See [Experimental Cards](Experimental-Cards).

## Custom images

- "Upload cards": `chooseImages` opens the system dialog through `openForImport` (`src/lib/dialogs.ts`, remembers the last import folder), filters by `IMAGE_EXTENSIONS` (`png`, `jpg`, `jpeg`, `webp`), copies the files into the blob store with `blob_import_files { paths }` (returns `FaceImage[]`; `commands/library.rs`) and creates one custom card per image with `customCard(img, nameFromFile(path))`. The card name is derived from the file name by `nameFromFile` (strips folder, extension, leading numbering like `0001 - `, `T003 - `, `12. `, and trailing `(1)` / `~2`).
- `addCustomImages(paths, t, en?)` is the same for paths that did not come from the dialog (drag and drop), remembering the folder with `remember("import", ...)` and inserting at position `en`.
- "Upload back": the first image becomes `deck.defaultBack`; "Back to generic back" restores the app's generated back (`blob_generic_back`).
- "Link with a card" opens the batch linking dialog (`kind: "batchLink"`); with more than one card selected it limits itself to the selection by default (`selectionOnly`). Details in [Add Card and Variants](Add-Card-and-Variants) and [Card Identification and OCR](Card-Identification-and-OCR).

Images always go to the blob store (`app_data_dir/blobs/`), never to the cache; see [Storage and Blobs](Storage-and-Blobs).

## Thumbnail cache cleaning

"Clear thumbnail cache" first calls `cache_stats` and shows a `ConfirmDialog` with size and file count (`formatMegabytes()` formats bytes); on confirm `cache_clear` deletes `app_cache_dir/renders/` (`commands/library.rs`, `empty_folder`). It can never touch the blob store, so deck images survive.

## Exporting the list

The list as text is produced by `deck_list_text { deck, format }` and saved by `deck_list_save { deck, format, path }` (`commands/decklist.rs`; `ListFormat`, `tapete_core::decklist::export_list`). They are driven by the three-dot menu of the export button, see [Export](Export). `deck_list_save` requires an absolute path ending in `.txt` (else `InvalidInput`) and writes atomically (`write_atomic`).

## Error handling

All handlers are wrapped by `guarded`, which toasts `message(e)` (see [IPC and Error Handling](IPC-and-Error-Handling)). Codes the panel can surface: `Busy` (a job is already running), `Network` / `RateLimited` (Scryfall, Archidekt), `NotFound` (private or unknown Archidekt deck), `InvalidInput` (bad URL), `Cancelled` (handled silently as a cancel).

## Tests

- `src/features/decklist/__tests__/actions.test.ts`: `resolveDecklist` (options passed, phases, Busy, cancel, error, Rust failing to launch), `loadList` (replace, append, unresolved warning of up to five names, cancel), `reapplyLanguage`, `cancelJob` (per job type), own images and backs.
- Rust: `src-tauri/src/commands/cards.rs` tests (queries, thumbnail registry, `fetch_card` cases) and the resolver tests in `src-tauri/src/scryfall/resolve.rs`.

## Where to start when extending

- New button that adds cards: write the function in `actions.ts` (so menus and drag-and-drop can reuse it) and call `useDeck.getState().setCards(...)`.
- New resolve option: add the field to `ResolveOptions` in Rust, run `pnpm bindings`, add the preference to `src/stores/ui-store.ts` and pass it in `resolveDecklist`.
- Another long job: reuse `runJob` (listen before launching) and `useJob`.

## See also

- [Add Card and Variants](Add-Card-and-Variants)
- [Set Browser](Set-Browser)
- [Decklist Parsing](Decklist-Parsing)
- [Scryfall Integration](Scryfall-Integration)
- [External Sources](External-Sources)
- [State Stores](State-Stores)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Export](Export)
