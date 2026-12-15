# State Stores

**English** · [Español](Stores-de-estado)

All frontend state lives in [Zustand](https://github.com/pmndrs/zustand) stores. Seven global stores in `src/stores/` cover the open deck, the page plan, screen state and preferences, the running long job, the app-update state machine, the card being designed with unsaved changes and the game table's view; a handful of area stores live beside their feature. The stores never compute layout or do heavy work: they hold what Rust returned, call Rust through `call()`, and expose actions to the components.

## Overview

| Store (hook) | File | Persistence | One-line role |
|---|---|---|---|
| `useDeck` | `src/stores/deck-store.ts` | Rust (SQLite) via `deck_save`, debounced autosave | The open deck, undo/redo history, save state. |
| `usePlan` | `src/stores/plan-store.ts` | none (derived) | The `PagePlan` computed by Rust for the open deck. |
| `useUi` | `src/stores/ui-store.ts` | `localStorage` key `tapete.preferencias` (preferences subset only) | View, zoom, selection, open dialog, open tutorial, last action, list preferences. |
| `useJob` | `src/stores/job-store.ts` | none | The one long job in flight (resolve a list, export a PDF, complete a design language or prepare the game table). |
| `useUpdate` | `src/stores/update-store.ts` | none | In-app update state machine. |
| `useEditing` | `src/stores/editing-store.ts` | none | The card being designed, when it has unsaved changes, and how to save it. |
| `useTable` | `src/stores/table-store.ts` | none (the game lives in Rust) | The game table's view as Rust sends it, patched in place, plus screen-only selection, hover, inspection and log. |
| `useScreen` | `src/features/table/screen.ts` | none | Game table screen state: open table dialog, target mode, drag in progress, zone under the pointer. |
| `useInstalledThemes` | `src/lib/installed-themes.ts` | `localStorage` key `tapete.temasInstalados` (mirror) | Installed tweakcn themes; see [Themes and Skins](Themes-and-Skins). |
| `useIcons` | `src/stores/icons-store.ts` | none (Rust keeps chosen icons on disk) | Data of the Iconify icons that are not bundled, fetched in batches through `icons_data`; see [Icons](Icons). |
| `useFriends` | `src/stores/friends-store.ts` | none (Rust keeps everything; the state arrives with `friends://state`) | The last `FriendsState` from Rust, whether the "Friends" dialog is open and which conversation, and two hand-overs: `join` (a game code from an accepted invitation or link, picked up by "Join with a code") and `add` (a friend code from a link, picked up by "Add"). `startFriends()` loads and subscribes once; `pendingItems()` counts unread messages plus incoming requests for the badges ([Friends and Messages](Friends-and-Messages)). |
| `useLibrary`, `useLibraryPrefs`, `useLibraryFilters` | `src/features/library/store.ts`, `preferences.ts` | Rust for data; `tapete.biblioteca` for view prefs; filters not persisted | Library data and view; see [Deck Library](Deck-Library). |
| `useOriginalFrames`, `useDownloadablePacks` | `src/features/design/original-frames.ts`, `downloadable-packs.ts` | none | Download status/progress of downloadable frame packs; see [Frame Packs](Frame-Packs). |

Theme and language state are **not** Zustand: they are React contexts (`ThemeProvider`, `LanguageProvider`) backed by `localStorage`; see [Themes and Skins](Themes-and-Skins) and [Internationalization](Internationalization).

## Data flow

```mermaid
flowchart LR
    UI["Components"] -->|"apply / setCards / setSettings"| DS["useDeck (deck-store)"]
    DS -->|"subscribe: version changed"| AG["startAutosave (800 ms)"]
    AG -->|"call deck_save"| R["Rust: SQLite + blobs"]
    DS -->|"subscribe: cards / settings / defaultBack changed"| PS["startPlan (100 ms)"]
    PS -->|"call compute_page_plan"| R
    R -->|"PagePlan"| PL["usePlan"]
    PL --> PV["PreviewPane / footer"]
    UI -->|"select, open, setZoom"| UIS["useUi"]
    UIS -->|"localStorage tapete.preferencias"| LS[("localStorage")]
    UI -->|"start / advance / finish"| TS["useJob"]
    R -->|"events resolve:// export://"| LT["runJob (lib/jobs.ts)"]
    LT --> TS
    UPD["useUpdate"] -->|"call update_check / update_download / update_install"| R
    UPD -->|"saveNow before install"| DS
    DSG["DesignScreen"] -->|"set({ save }) while there are unsaved changes"| ED["useEditing"]
    ED -->|"pending.save()"| DSG
    CC["ConfirmClose / AppShell"] -->|"pendingItems() reads job, step, edition"| TS
    CC --> UPD
    CC --> ED
    CC -->|"game: useTable.isActive"| MS
    R -->|"Channel TableMessage: view / patch"| MS["useTable (table-store)"]
    UI -->|"perform(action): call table_action"| R
    CC -->|"saveNow on close"| DS
```

Two derived loops are started once, from `useInitialDeck()` (`src/features/shell/use-initial-deck.ts`): `startAutosave()` and `startPlan()`. Both subscribe to `useDeck` outside React and return a stop function used on unmount.

## `useDeck`: the open deck (`src/stores/deck-store.ts`)

Shape: `{ deck: Deck | null, saved: SaveState, saveError, version: number, past: Snapshot[], future: Snapshot[] }` plus actions.

`Deck` is the generated type (`src/bindings/Deck.ts`): `id`, `name`, `decklistText`, `cards: DeckCard[]`, `settings: PrintSettings`, `defaultBack`, `schemaVersion` (model details in [Deck Model](Deck-Model)).

`SaveState = "saved" | "saving" | "dirty" | "error"` (rendered by `src/features/shell/save-indicator.tsx`, labels "Saved / Saving… / Unsaved / Couldn't save").

### Actions

| Action | Behaviour |
|---|---|
| `load(deck)` | Replaces the deck and resets `saved: "saved"`, `past/future: []`, `version: 0`. |
| `apply(change)` | **The single mutation path with history.** `change(deck)` returns a `Partial<Deck>`; the previous `Snapshot` (`cards`, `settings`, `defaultBack`) is pushed to `past` (capped at `MAX_HISTORY = 100`), `future` is cleared, `saved = "dirty"`, `version++`. |
| `setCards(f)`, `setSettings(f)` | Convenience wrappers over `apply` for the card list and `PrintSettings`. |
| `setWithoutHistory({ name?, decklistText? })` | Changes that are saved but not undoable (deck name, the list text). Bumps `version`, marks dirty, no snapshot. |
| `refreshCards(before, fresh)` | For system-initiated card updates that are not user edits (re-rendered design thumbnails, `src/features/design/renumber.ts` `rebuildThumbnails`). Replaces only cards whose current object is still the same reference as in `before`, so a user edit made meanwhile wins. No history; marks dirty. |
| `undo()` / `redo()` | Pop from `past` / shift from `future`, swapping with the current snapshot; mark dirty. Do not touch `name` or `decklistText`. |
| `_markSaved(state, error?)` | Internal: used by the autosave and `saveNow`. |

Invariants:

- Never call `deck_save` from a screen. All persistence goes through `startAutosave()` (or `saveNow()` right before leaving the deck).
- Any change must go through `apply`/`setWithoutHistory`/`refreshCards` so `version` increments; both derived loops key off it.
- History holds whole `cards` array references (structural sharing), not deep copies, so 100 entries are cheap. Edits must therefore be immutable (use the pure helpers in `src/lib/deck-ops.ts`: `moveCard`, `moveGroup`, `duplicateCards`, `removeEntries`, `insertCards`, `updateCards`, `emptySlots`).

### Autosave: `startAutosave(delayMs = 800)`

1. Subscribes to `useDeck`; when `version` changed and `saved === "dirty"`, (re)starts an 800 ms timer (debounce).
2. On fire, the save reads `{ deck, version }`; if a save is already in flight it sets `pending = true` and returns (only one `deck_save` in flight).
3. Sets `"saving"`, `await call("deck_save", { deck })`, then sets `"saved"` only if `useDeck.getState().version === version` (no change arrived during the save), else `"dirty"`.
4. On failure: `"error"` with the error kept in `saveError` (the indicator's tooltip shows `message(error)`). The retry happens with the **next** change (the subscriber needs `saved === "dirty"`, which `apply` sets); there is no automatic retry loop.
5. In `finally`: if `pending` or the state is `"dirty"`, schedule another round with the newest version.

Related helpers in the same file:

| Function | Use |
|---|---|
| `openInitialDeck(newName)` | Boot: reads app setting `last_deck_id` (`app_setting_get`), tries `deck_open`, falls back to `deck_create`, writes `last_deck_id`, then `load`. A stale id (deleted deck) silently falls back to a new deck. |
| `saveNow()` | Flushes pending changes immediately (`deck_save`, then `"saved"` if the version did not move). Used before switching deck (`openDeck`), before loading the library (`useLibrary.load`), before installing an update and on every close request of the window (`ConfirmClose`, so a change made inside the 800 ms autosave wait is not lost; a failure there becomes a reason to ask, see [Settings and Shell](Settings-and-Shell)). |
| `openDeck(id)` | `saveNow()` then `deck_open`, remember `last_deck_id`, `load`. |
| `lendDeck(id, { keepExisting })` | Lends the open deck to Rust while Rust writes it (below). Returns `null` if `id` is not the open deck, otherwise the function that gives it back (`ReturnDeck`). |
| `mergeCards(before, currentCards, fromRust)` | Pure: for each card of the screen, Rust's version if the person did not touch it (it is still the same object as in `before`), the person's otherwise. |

### Lending the deck to Rust: `lendDeck`

Some jobs write the **open** deck in the database from Rust: replacing it with a received or imported package ([Deck Sharing](Deck-Sharing), [Deck Package Format](Deck-Package-Format)) and completing its missing images after receiving without proxies. Without coordination the autosave would write the screen's copy over what Rust wrote, and the screen would never show Rust's result. `lendDeck` is that coordination:

1. **Before** Rust starts: it waits for a previous loan to be given back and for a save in flight, then saves what is pending (`saveNow`) and records the loan (`id`, `keepExisting`, the cards and `version` at that moment). Nested loans of the same deck are counted (`times`), and one `keepExisting: false` makes the whole loan a replace.
2. **During** the loan: the autosave does not write that deck (it re-schedules itself), and `saveNow` (closing the window, switching deck) does nothing on a replace and, on a completion, saves the person's changes mixed with what Rust has already written (`mergeCards` over a fresh `deck_open`).
3. **After** (the `ReturnDeck` call, in a `finally`, whether the job went well or not; calling it twice does nothing): `deck_open` again. With `keepExisting: false` (replace) the screen loads Rust's deck **without history**: the old undo steps belong to a deck that no longer exists. With `keepExisting: true` (complete) it loads Rust's deck as is if the person changed nothing meanwhile, and otherwise `refreshCards` mixes: the downloaded images come in and the person's changes stay, outside the undo history. If the deck cannot be read any more, the screen keeps what it has.

Callers: `features/transfer/receive.tsx` (offer answered with "Replace the one here"), `features/transfer/import-dialog.tsx` (importing a `.tapdeck` over an existing deck) and `features/transfer/images.ts` (`keepExisting: true`). Tests in `deck-store-open.test.ts`.

Undo shortcuts (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`) are registered in `useInitialDeck` and skip focused inputs/textareas/contenteditable so text fields keep their own undo.

Persistence side: `deck_save` is the Rust command in `src-tauri/src/commands/library.rs` returning `SaveResult { updatedAt }`; storage is described in [Storage and Blobs](Storage-and-Blobs).

## `usePlan`: the page plan (`src/stores/plan-store.ts`)

Shape: `{ plan: PagePlan | null, error: unknown, deDeck: Deck | null }`. `deDeck` is the exact deck object the plan was computed from, so consumers can map a cell index to the card that existed when Rust computed it.

`startPlan(delayMs = 100)`:

- Subscribes to `useDeck`. If the deck object is the same, nothing. If the deck id changed or it became `null`/non-null, request **immediately** (`schedule(true)`). Otherwise request after 100 ms only if `cards`, `settings` or `defaultBack` changed by reference (name and list text do not affect layout).
- A monotonically increasing `request` counter implements "last request wins": a late response from an older request is dropped. On error only `error` is set; the previous `plan` stays visible.
- Rust command: `compute_page_plan({ deck })` (`src-tauri/src/commands/layout.rs`); geometry is in [Layout Engine](Layout-Engine). Nothing on the screen recomputes positions; `PagePlan` is in millimetres and the preview multiplies by zoom (see [Live Preview](Live-Preview)).

## `useUi`: screen state and preferences (`src/stores/ui-store.ts`)

Two groups of fields in one store.

**Session-only (not persisted):**

| Field | Meaning |
|---|---|
| `view: "deck" \| "library" \| "search" \| "design" \| "table"` / `setView` | Which main view `AppShell` shows. |
| `designing: string \| null` / `design(id)` | Card id being designed; `design(id)` also switches `view` to `"design"`. |
| `showBacks: boolean` / `setShowBacks` | Preview shows card backs. |
| `tutorial: View \| null` / `openTutorial(v)` | The screen whose tutorial is open. `openTutorial(v)` also appends `v` to `seenTutorials` (once) and saves; `openTutorial(null)` closes. See [Tutorials](Tutorials). |
| `selection: string[]`, `anchor: string \| null` / `select(ids, anchor?)` | Selected card ids and the last clicked card (anchor for Shift ranges). |
| `dialog: DialogName \| null` / `open(d)` | The open global dialog, a discriminated union on `kind`: `edit`, `variant`, `link` (each with `id`), `batchLink` (`ids?`, `selectionOnly?`), `add` (`at?` insert position, `slot?` blank slot it replaces, `change?`), `moveTo` (`ids`), `tokens`, `sets`, `stats`, `collections`, `designResources`, `designDeck`, `exportPng`. |
| `lastAction: string \| null` / `announce(text)` | Footer message ("PDF saved (6 pages)"). |

**Preferences (`type Preferences`, persisted):**

| Field | Default | Meaning |
|---|---|---|
| `lang` | `"en"` | Language used to fetch **card printings** (Scryfall language code: `en es fr de it pt ja ko ru zhs zht`, the list `SCRYFALL_LANGUAGES` of `src/lib/languages.ts`). This is *not* the interface language (that is `tapete.lang`, see [Internationalization](Internationalization)). Sent as `ResolveOptions.lang` and used by the add-card dialog. |
| `imagePolicy` | `"withImage"` | `ImagePolicy` = `bestAvailable` / `withImage` / `highresOnly`: which printing is chosen when the list gives no set. |
| `addTokens` | `false` | Add related tokens when resolving a list. |
| `previewQuality` | `488` | Preview thumbnail width (`ThumbnailWidth`; the selector offers 244 / 488 / 672 / 745). Screen only; the PDF always uses export resolution. |
| `confirmOnLoad` | `true` | Ask before replacing existing cards when loading a list. |
| `zoom` | `0.8` | Preview zoom, clamped to `[ZOOM_MIN 0.4, ZOOM_MAX 2.5]` and rounded to 0.01 in `setZoom`. |
| `cardInfo` | `false` | Show per-card info badges in the preview. |
| `autoUpdate` | `true` | Auto-check/download updates (see [Settings and Shell](Settings-and-Shell)). |
| `designCopies` | `false` | In Design, the arrows also go through each card's copies. |
| `seenTutorials` | `[]` | Screens (`View`) whose tutorial has already been shown; `useInitialTutorial` only opens a tour by itself for a screen not in the list. See [Tutorials](Tutorials). |
| `table` | `DEFAULT_TABLE_PREFS` | `TablePreferences`, the game table settings (card size, quality, large view, status panel, animations, shadows, 3D effect, frame counter, sounds of the cards, the turn and the chat, hold-to-open menu, bonus offer, phantom, trackers, live movement online, following the turn in a local game and the layout of the boards per number of players). Changed with `setTableSettings(partial)`; read back merged over `DEFAULT_TABLE_PREFS` so a new field gets its default. See [Game Table](Game-Table). |

Persistence: `readStored()` merges the stored JSON over `DEFAULTS` (after passing it through `upgradeScreenPrefs` of `src/lib/stored-prefs.ts`, which reads the Spanish names and values 4.1 saved), so adding a new preference never breaks older stored objects; `savePrefs()` writes only the `Preferences` keys (never `view`, selection or dialog) and is called by `setZoom`, `setCardInfo`, `setPreference(k, v)`, `setTableSettings` and `openTutorial`. Both are wrapped in `try/catch` (private mode, blocked storage): the app then simply runs on defaults for the session. `setShowBacks` is deliberately not persisted.

Guard: `src/stores/__tests__/ui-store.test.ts` (defaults, merge over stored, broken JSON, blocked storage, zoom clamp, the exact set of persisted keys, a tutorial marked as seen once and remembered while the open one is not, and the table settings merged with their defaults).

## `useJob`: the running long job (`src/stores/job-store.ts`)

`current: JobState | null` where `JobState = { kind: JobKind, jobId: number | null, phase: string, doneCount, total }`. Actions: `start(kind, phase)`, `setId(jobId)`, `advance(phase, completed, total)`, `finish()`. Only one job at a time: `resolveDecklist()` in `src/features/decklist/actions.ts` throws `{ code: "Busy" }` if `current` is set; `phase` is already translated text. The left panel footer and the export button read it; `JobKind` is `"resolve" | "export" | "language" | "table"`; `"table"` is preparing a game (`table_start`, `table_resume`, see [Game Table](Game-Table)); `"language"` is the `design_complete_lang` job started by `completeLanguage` (`src/features/design/renumber.ts`) when the deck switches to a design language its designs lack, or before a PNG export in such a language (see [Designer UI](Designer-UI)). `cancelJob()` (`src/features/decklist/actions.ts`) calls `export_cancel` for `"export"` and `job_cancel` otherwise, with `jobId`. The `jobId` is `null` until `runJob` returns (see [Frontend Architecture](Frontend-Architecture)). On the Rust side the matching guard is `AppState::is_busy()`, which also makes `update_install` return `Busy` so an update never kills a PDF export; it is also true while a game is open on the table.

Other long operations (identify batch, design PNG export, original-frames download) keep their own local progress state instead of `useJob`.

## `useUpdate`: in-app update machine (`src/stores/update-store.ts`)

State: `supported: boolean | null`, `current` (running version), `systemInstalls` (Android: the system installer installs), `step`, `info: UpdateInfo | null`, `progress: number | null` (0 to 100), `error`, `onLeaveTable`.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> checking: search()
    checking --> upToDate: no newer version
    checking --> available: update_check found one
    checking --> idle: error (no info)
    available --> downloading: download()
    downloading --> ready: update_download ok
    downloading --> available: download error
    ready --> installing: install()
    installing --> ready: install error (can retry)
    installing --> [*]: app restarts
```

(`upToDate` is the code value `"up-to-date"`.)

| Action | Behaviour |
|---|---|
| `start()` | Asks Rust once (`update_status`) whether this build can update (`supported` is `false` in dev or when the binary did not come from an installer); errors mean unsupported. |
| `search()` | Ignored while `checking/downloading/installing`. If already `ready` returns the downloaded `info` (no re-download until restart). Calls `update_check`. |
| `download()` | Only from `available`. Subscribes to `update://progress` (`{ done, total }`, `total` 0 = unknown size) to compute `progress`, calls `update_download({ version })`, always unsubscribes. |
| `install()` | Only from `ready`. With the table open (`useTable.isActive`) it only sets `onLeaveTable` (the install runs when the table closes, from `useUpdateNotices`); otherwise `saveNow()` first (flush the deck), then `update_install` (a `Busy` `reason: game_open` also sets `onLeaveTable`); if it succeeds Rust restarts the app and the promise never settles; on error returns to `ready` and rethrows so the caller toasts it. |

The Rust side (`src-tauri/src/updater.rs`, `src-tauri/src/commands/updater.rs`) and the release pipeline are documented in [Releases and Auto Updates](Releases-and-Auto-Updates); the UI consumers (toasts, bar button, dot, Settings section) are in [Settings and Shell](Settings-and-Shell).

## `useEditing`: the card with unsaved changes (`src/stores/editing-store.ts`)

State: `pending: PendingEdit | null` (`{ save: () => Promise<boolean> }`) and the action `set(p)`. It is a tiny registration slot, not a copy of the draft: `DesignScreen` (the Design view) puts a `save` callback in it while its draft has unsaved changes and clears it when they are saved, discarded or the screen unmounts (see [Designer UI](Designer-UI)). `save` returns `false` when saving failed; the failure was already shown to the user, so callers just do not continue.

Why a store: the things that can interrupt Design (changing view in `AppShell`, closing the window in `ConfirmClose`) live elsewhere and must be able to say "Save and continue" without knowing how a card is saved (`design_save`, applying to the other copies, announcing "Design saved"). `pending !== null` is also the signal that there is something to lose: `lib/close-guard.ts` reads it as the `edition` reason. No persistence, no history.

## `useTable`: the game table (`src/stores/table-store.ts`)

The view Rust sends (`table_engine::view::TableView`), normalised by key: `cards` (`Record<CardId, CardView>`), `zones` (by `zoneKey(ZoneRef)`: `"<player>:<zone>"` or `"c:<zone>"`), `players`, `seats` (seat order), `general`, plus `version`, `me`, `format`, `variants`, `options`. Screen-only fields that never travel to Rust: `isActive` (a game is open and the screen is subscribed), `log` (the last `MAX_LOG` = 500 events), `selection`, `over` (the card under the pointer, for the large view and shortcuts) and `inspection`.

| Action | Behaviour |
|---|---|
| `receiveView(v, log?)` | Replaces everything with `fromView(v)`; keeps only the selection and the hovered card that still exist. With `log` (a full view from the channel: subscribing, undo, restart) it also replaces the log with the events that still count; without it (`table_view` after a gap) the log stays. |
| `receivePatch(p, ev)` | `withPatch(m, p)`: only if `p.version === version + 1`; copies just the touched maps and leaves untouched cards as the same objects (their memoised components do not repaint). Returns `false` on a gap, and `connection.ts` then asks for `table_view`. Appends the event to `log` and drops removed cards from selection and hover. |
| `close()` | Back to `EMPTY_TABLE`, `isActive: false`. |
| `select`, `toggle`, `setOver`, `inspect` | Screen state. |

Rules: it never recomputes what Rust decides (who sees what, positions); selectors that may return nothing return the shared `NONE` array (a fresh `[]` would look like a change on every read), and selectors that build a list use `useShallow`. Helpers `cardsIn(m, zone)` and `countIn(m, zone)` read a zone. The subscription itself lives in `src/features/table/connection.ts`. Guard: `src/stores/__tests__/table-store.test.ts`, fed by a fixture the engine writes (`src/stores/__tests__/fixtures/table-patches.json`). See [Game Table](Game-Table).

## Area stores worth knowing

- `useLibrary` (`src/features/library/store.ts`): `decks`, `details` (per-deck computed details), `tags`; every action calls Rust (`deck_tags_set`, `deck_pin`, `deck_lang_set`, `deck_notes_set`, `deck_cover_set`, tag CRUD) and then re-reads (`refresh`). `load()` begins with `saveNow()` so the library never shows stale data for the open deck. Details in [Deck Library](Deck-Library).
- `useLibraryPrefs`: view (`grid`/`list`), sort, direction, grouping, card size, sidebar, favourites-first; persisted under `tapete.biblioteca`. `useLibraryFilters`: filters, intentionally **not** remembered.
- `useScreen` (`src/features/table/screen.ts`): the table's open dialog (`TableDialog`, one at a time), the target mode (`TargetingMode`: `attach`, `arrow` or `note`: pin a note to the next battlefield card clicked), the drag in progress (`Drag`, which the dragged copy follows without waiting for Rust; the large view hides while it is set), the zone under the pointer (so library shortcuts work) and `playmatChanged`, a counter `notifyPlaymat()` raises when the mat dialog saves, so the board reads the mat again, and `resizing`, true while the board is being resized (cleared 200 ms after the last size change) so cards jump to their new place instead of sliding. `askNumber` opens the number prompt.
- `useChat` (`src/stores/chat-store.ts`): the table's chat on this screen only — `muted` (players muted *for me*; the event still travels), `bubbles` (the last message or notice of each player, for `BUBBLE_MS`), `unreadCount` (unread counter of the tab) and `clear()` when the table closes. `useReplay` (`src/stores/replay-store.ts`): the replay in progress (`isActive`: `ReplayView` or `null`) and how its cards animate (`animateMs`, `jumps`; playing and speed are local to the replay bar); while it is set the table is read-only. `useScreen` also keeps the side `panel` (`log`, `chat`, `notes` or none) and `PANEL_WIDTH`.
- `useOriginalFrames` / `useDownloadablePacks`: `info`/`list`, `progress`, and a `version` counter that increments after a successful download so lists of packs re-fetch.

## Persistence keys at a glance

| Where | Key | Owner |
|---|---|---|
| Rust `app_settings` | `last_deck_id` | `deck-store.ts` (`openInitialDeck`, `openDeck`) |
| Rust `app_settings` | `import_folder`, `export_folder` (`carpeta_importar`, `carpeta_exportar` before migration 0014) | `commands/folders.rs` via `lib/dialogs.ts` |
| `localStorage` | `tapete.preferencias` | `useUi` |
| `localStorage` | `tapete.lang` | `LanguageProvider` |
| `localStorage` | `proxybuilder.theme`, `.mode`, `.scale`, `.skin`, `.bg`, `.material`, `.blur`, `.noise`, `.shadow`, `.fxSidebar`, `.heraFiligree`, `.smoothScroll` | `ThemeProvider` |
| `localStorage` | `tapete.temasInstalados` | `lib/installed-themes.ts` |
| `localStorage` | `tapete.biblioteca` | `useLibraryPrefs` |
| `localStorage` | `tapete.paneles`, `tapete.panel-lista`, `tapete.paneles.disenar` | `react-resizable-panels` layouts |
| `localStorage` | `tapete.seccion.<id>` | `FieldSection` collapsed state |
| `localStorage` | `tapete.disenar.coleccion` | last collection used for new design drafts (`features/design/use-draft.ts`) |
| `localStorage` | `tapete.mesa.nombre` | the player name of the game table (`features/table/entry.tsx`) |
| Rust `app_settings` | `table.playmat.<deck id>`, `table.playmat` | the mats of the game table (`src-tauri/src/table/playmat.rs`) |

Rule of thumb: anything a deck depends on goes in the deck (Rust); anything that is a per-machine convenience goes in `localStorage` wrapped in `try/catch`; anything Rust needs to remember across sessions (last deck, last folders) goes in `app_settings`.

The `localStorage` keys moved from `proxybuilder.*` to `tapete.*` in 4.3: `src/lib/storage-keys.ts` moves them once, when the module loads, and a store that reads while loading imports it first. The theme's keep the earlier prefix because they belong to `theme-provider.tsx`, which is read-only. The field names and values inside are English since 4.1.2. Each store passes what it parsed through `src/lib/stored-prefs.ts`, which renames what 4.1 wrote (`src/lib/__tests__/compat-4.1/preferences.test.ts`).

## Tests that guard the stores

`src/stores/__tests__/`: `deck-store.test.ts` (five rapid changes cause one save; undo three times and redo restore exact state; a failed save leaves `error` and retries on the next change; non-history changes are saved but not undoable), `deck-store-open.test.ts` (opening and switching decks, and the loan: a replace saves what is pending, does not save during it and reloads without history; the autosave waits; a completion keeps what the person changed), `plan-store.test.ts` (immediate first request, debounce, last-request-wins with mocked `call`), `ui-store.test.ts`, `job-store.test.ts`, `update-store.test.ts`, `table-store.test.ts` (patches over the first view give the final view, a version gap asks for the view, untouched cards keep their identity, the selection loses removed cards, a view with a log replaces it and one without keeps it). The close guard that reads `useJob`, `useUpdate`, `useEditing` and `useTable` is tested in `src/lib/__tests__/close-guard.test.ts` (see [Testing and CI](Testing-and-CI)). They use fake timers and mock `@/lib/ipc`; `localStorage` is stubbed because Vitest runs in the `node` environment.

## Where to start when extending

- New undoable deck change: call `useDeck.getState().setCards(...)`/`setSettings(...)` with a pure helper; do not mutate. If it is not a user edit, use `refreshCards`.
- New preference: add the key to `Preferences` and `DEFAULTS`, and to the object built in `savePrefs()` of `ui-store.ts`; read with `useUi((s) => s.key)`. A game table setting goes in `TablePreferences` and `DEFAULT_TABLE_PREFS` instead.
- New global dialog: add a `DialogName` variant, mount the component in `src/App.tsx`.
- New long job: use `runJob` and mirror progress into `useJob` if the footer/export button should show it.

## See also

- [Frontend Architecture](Frontend-Architecture), [Settings and Shell](Settings-and-Shell)
- [Deck Model](Deck-Model), [Storage and Blobs](Storage-and-Blobs), [Layout Engine](Layout-Engine)
- [IPC and Error Handling](IPC-and-Error-Handling), [Live Preview](Live-Preview), [Export](Export)
- [Designer UI](Designer-UI), [Game Table](Game-Table), [Testing and CI](Testing-and-CI)
