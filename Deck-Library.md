# Deck Library

**English** · [Español](Biblioteca-de-mazos)

The Library is the screen that lists every deck stored on this machine and lets the user organise them: tags, favourites, notes, a chosen cover card, a manual deck language, search, filters, sorting, grouping, a grid and a list view, and bulk actions. The cheap data (names, counts, tags) is read straight from SQLite; the expensive per-deck "details" (colours, deck class, price, languages, legal formats) are computed offline in Rust from the cached Scryfall data and cached in memory.

![Library grid](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/library.jpg)
![Library list](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/library-list.jpg)

## Architecture at a glance

```mermaid
flowchart LR
    subgraph UI["src/features/library"]
        LS["library-screen.tsx LibraryScreen"]
        ST["store.ts useLibrary"]
        PF["preferences.ts useLibraryPrefs / useLibraryFilters"]
        OZ["organize.ts filterDecks / sortDecks / groupDecks"]
    end
    subgraph Cmds["commands/library.rs"]
        DL["deck_list"]
        DD["deck_details"]
        TG["tag_* / deck_tags_set / deck_pin / deck_notes_set / deck_lang_set / deck_cover_set"]
    end
    subgraph Core["Rust"]
        DK["store/decks.rs list, save, duplicate"]
        ET["store/tags.rs"]
        BI["library.rs details, DetailsCache"]
        SC["commands/stats.rs compute_offline"]
    end
    LS --> ST --> DL --> DK
    ST --> DD --> BI --> SC
    BI --> DK
    ST --> TG --> ET
    LS --> OZ
    LS --> PF
```

Decision: filtering, sorting and grouping happen in the web view (pure functions in `organize.ts`), not in Rust. Why: they only reshuffle data the screen already holds (`DeckSummary` + `DeckDetails`), need instant feedback while typing, and perform no heavy computation; the heavy part (details) is in Rust. This is the one place where the "all heavy work in Rust" rule is satisfied by the details computation, not by the list logic.

## Files

| File | Responsibility |
|---|---|
| `src-tauri/src/library.rs` | `DeckDetails`, `details_of`, `details`, `DetailsCache` |
| `src-tauri/src/store/tags.rs` | Tags, favourites, notes, cover, manual language (`Tag`, `COLORS`, `LANGUAGES`, `create`, `update`, `set_icon`, `delete`, `tag_decks`, `of_deck`, `set_pinned`, `set_notes`, `set_language`, `set_cover`) |
| `src-tauri/src/store/decks.rs` | `DeckSummary`, `list`, `open`, `save`, `duplicate`, `delete`, `mark_opened`, `notes_of`, `language_of` |
| `src-tauri/src/store/migrations/0003_biblioteca.sql`, `0004_idioma_deck.sql` | Schema for the library features |
| `src-tauri/src/commands/library.rs` | The Tauri commands (below) |
| `src-tauri/src/package.rs` | `.tapdeck` export/import carrying tags, notes and language |
| `src/features/library/library-screen.tsx` | `LibraryScreen`: composition, selection, keyboard, dialogs, selection bar |
| `src/features/library/decks-area.tsx` | `useOrganized` (filter → sort → group, folded groups) and `DecksArea` (active-filter chips, grouped views, empty states, footer totals), shared by the Library and the Play tab |
| `src/features/library/tags-ui.tsx` | `useTagsUi`: state and dialogs for creating, editing and deleting tags, shared by both screens |
| `src/features/library/store.ts` | `useLibrary` (zustand): decks, details, tags and the actions |
| `src/features/library/preferences.ts` | `useLibraryPrefs` / `usePlayPrefs` (persisted view prefs) and `useLibraryFilters` / `usePlayFilters` (not persisted); `OrganizerContext` says which pair the shared pieces use |
| `src/features/library/organize.ts` | Pure filter/sort/group/selection logic |
| `src/features/library/toolbar.tsx` | Search, sort, group, filters popover (`FilterPanel`), view toggle (takes the screen `title`), active-filter chips (`ActiveFilters`) |
| `src/features/library/sidebar.tsx` | Tag sidebar (`Sidebar`) |
| `src/features/library/grid-view.tsx`, `list-view.tsx` | Grid (`GridView`, `DeckTile`) and table (`ListView`) views |
| `src/features/library/deck-menu.tsx` | Shared deck menu: `DeckMenuButton` (the "..." button with its menu: a dropdown with the mouse, a `MenuSheet` on a phone) and `DeckContextMenu` (right click) over one `Items` component; the right-click one is rendered with `ContextualContent`, which ignores the pointer for 250 ms after opening ([Live Preview](Live-Preview)) |
| `src/features/library/properties-dialog.tsx` | Properties dialog (name, tags, notes, cover, summary) |
| `src/features/library/tag-dialog.tsx` | Create / edit tag dialog |
| `src/features/library/parts.tsx` | Small pieces: tag chips, colour pips, `LANGUAGES` (the native names of `SCRYFALL_LANGUAGES` from `src/lib/languages.ts`, plus a translated "Phyrexian" for `ph`, which is not an app language), `DECK_KINDS`, `FORMATS`, `useDateFormat`, `useTimeAgo`, `useMoney` (dates, relative times and prices formatted with `localeOf(lang)`, the interface language's locale) |
| `src/features/library/layout.ts` | Pure layout counts for the phone and tablet (`gridClasses`, `columnsThatFit`); tested in `__tests__/layout.test.ts` |
| `src/features/library/mobile-sidebar.ts` | `useMobileSidebar`: opens the tag sheet from the toolbar button (also used by the Play tab) |
| `src/features/library/open-deck-file.ts` | `useOpenDeckFile`: a `.tapdeck` opened from another app on Android opens the import dialog |
| `src/features/library/__tests__/organize.test.ts` | Tests for `organize.ts` |

## Data model

### SQLite (`src-tauri/src/store/migrations`)

Migration `0003_biblioteca.sql` adds to `decks`: `pinned INTEGER NOT NULL DEFAULT 0`, `notes TEXT NOT NULL DEFAULT ''`, `opened_at INTEGER`, `cover_card_id TEXT`, and two tables. Migration `0004_idioma_deck.sql` adds `decks.lang_override TEXT` (NULL = computed from the cards), and `0012_clase_deck.sql` adds `decks.kind_override TEXT` (`commander`, `constructed` or `limited` chosen by hand; NULL = deduced by `tapete_core::stats::deduce`), and `0019_experimental_decks.sql` adds `decks.experimental` (see [Experimental Cards](Experimental-Cards)). Migrations are registered in `src-tauri/src/store/db.rs` (`(3, include_str!(...))`, `(4, ...)`); the connection enables `PRAGMA foreign_keys = ON`, which makes the cascades below work.

```mermaid
erDiagram
    decks ||--o{ deck_tags : has
    tags ||--o{ deck_tags : labels
    decks {
        text id PK
        text name
        int updated_at
        int pinned
        text notes
        int opened_at
        text cover_card_id
        text lang_override
        text kind_override
        integer experimental
    }
    tags {
        text id PK
        text name "unique, NOCASE"
        text color
        text icon
        int created_at
    }
    deck_tags {
        text deck_id FK "ON DELETE CASCADE"
        text tag_id FK "ON DELETE CASCADE"
    }
```

`tags_name` is a unique index on `name COLLATE NOCASE`; `deck_tags_tag` indexes `tag_id`.

### Invariant: organising never touches `updated_at`

Decision: favourite, notes, cover, tags and manual language are metadata of the library, not of the deck. `tags::set_pinned/set_notes/set_cover/set_language` update only their own column, and `decks::save` upserts only name, list text, settings, default back, schema version and `updated_at` (its `ON CONFLICT DO UPDATE` list does not name these columns). Why: `updated_at` drives the "Modified" sort, the autosave logic, and the key of the details cache; starring a deck should not make it look edited nor invalidate its computed details. Pinned by the Rust tests `pin_notes_and_cover_keep_date` and `chosen_language_keeps_date_and_can_be_removed` in `store/tags.rs`. (Renaming does update `updated_at`: `decks::rename`.)

### `DeckSummary` (`store/decks.rs`)

Returned by `deck_list` (`decks::list`, ordered by `updated_at DESC`). Fields: `id`, `name`, `cardCount`, `createdAt`, `updatedAt`, `openedAt?`, `thumbnail?` (blob hash of the cover image), `coverName?`, `coverCardId?`, `pinned`, `notes`, `langOverride?`, `tags` (tag ids). The cover is the chosen card if it is still in the deck and has an image, otherwise the first card with an image (one SQL query with `COALESCE`, `json_extract(card_json, '$.meta.name')` for the name).

### `DeckDetails` (`library.rs`)

Returned by `deck_details`. Fields and meaning:

| Field | Meaning |
|---|---|
| `kind` (`DeckKind`) | `commander`, `constructed` or `limited`: the one chosen by hand (`DeckSummary.kindOverride`, applied by `library::details` after the cache, since it does not change `updated_at`) or else the one deduced by `tapete_core::stats::deduce`: fewer than 50 non-token cards is limited; 90 or more with at most two repeated non-basic cards (one more per 50 cards) is Commander, with no upper limit, because a Commander deck with alternatives chosen through a play list goes past 100 and is still singleton, unlike a big constructed deck; otherwise constructed |
| `colorIdentity` | `W U B R G` subset, sorted in WUBRG order; empty = colourless |
| `deckSize`, `lands`, `tokens` | Copies counted by statistics (tokens excluded from `deckSize`) |
| `unknown` | Copies without Scryfall data (unlinked own images, nothing in cache) |
| `averageCmc` | Mean mana value without lands |
| `priceEur`, `priceUsd` | Total from cached prices, on the printing of the chosen `PriceBasis` (the cheapest by default; see [Statistics](Statistics)); `null` when no card has that price |
| `designed`, `designedReady` | Cards with an editor design, and those with status `Ready` |
| `custom`, `customLinked` | Own-image cards, and those linked to Scryfall |
| `dfc` | Double-faced copies |
| `langs` | Languages by use, most used first (ties alphabetical) |
| `legalFormats` | Formats in which all cards are legal |
| `bracket` | Minimum Commander bracket the cards and their saved combos allow (2-5), if any: the same as in the statistics ([Commander Bracket and Combos](Commander-Bracket-and-Combos)) |
| `cardNames` | Unique card names, for "decks containing…" search |

How it is computed (`details_of(db, deck, basis)`):

1. `commands::stats::compute_offline(db, &deck.cards, basis)` runs the normal statistics engine with a `Offline` API, so it reads only the local Scryfall cache and never touches the network. Cards marked as variant/optional/sideboard are left out (`tapete_core::model::counted`), exactly as in the statistics dialog; see [Statistics](Statistics).
2. One pass over the cards: blank slots are skipped; a designed card counts toward `designed` and its language is the deck's `settings.design_lang`; otherwise the language is `deck_card_language(c)`.
3. Decision: for an own-image card (`CardSource::Custom`) the language is `meta.imageLang`, **not** `meta.lang`. Why: a card linked to the English printing but whose image is in Spanish would otherwise make a Spanish deck look English. Own cards with unknown image language do not count (tested in `counts_custom_languages_and_caches`).

### In-memory cache

`DetailsCache` (`AppState.details`, `src-tauri/src/state.rs`) maps `deck id -> ((updated_at, basis, generation), DeckDetails)` behind a mutex. `details(db, cache, ids, basis)` lists the decks (`decks::list`), filters by `ids` (all if empty) and for each deck reuses the entry if its key equals the current one; otherwise opens the deck, computes the details and stores them. `generation` is `price_basis::generation()`, bumped each time prices on another printing are saved, so choosing another printing or receiving those prices recomputes the details.

**Prices on another printing, in the background.** `deck_details` never touches the network, but the cheapest (or most expensive) printing's price has to come from Scryfall. So after loading the details the store calls `deck_prices_warm(basis, currency)` (`library::warm_prices`): it gathers the oracle ids of the cards of every deck (from the Scryfall cache) and **queues** ([Statistics](Statistics), the background queue) only those with nothing saved for that basis, the currency on screen first, behind anything a screen asks for; with `chosen`, only the cards whose printing has no price. Those already saved are refreshed when the statistics or game list prices are computed. It returns how many it queued; if any, the store follows `prices://updated` (`followPrices` in `store.ts`) and counts the library again at most every 5 s and once more when the queue empties.

Gotchas:
- Changes in the Scryfall cache that happen without editing the deck (for example the chosen printing's prices refreshed by the statistics dialog) do not invalidate an entry; the new numbers appear after the deck is next saved or the app restarts. Prices on another printing do invalidate it (the generation).
- The cache lives only in memory. The first library load after launch computes every deck; later loads are cheap.
- Entries of deleted decks are never removed (no removal code in `library.rs`); harmless because lookups are by id from the live list.

## Tauri commands (`src-tauri/src/commands/library.rs`)

| Command | Args | Returns | Notes |
|---|---|---|---|
| `deck_list` | none | `DeckSummary[]` | |
| `deck_details` | `ids` (empty = all), `basis?` (`PriceBasis`, the cheapest if not given) | `DeckDetails[]` | async, offline, memoised |
| `deck_prices_warm` | `basis?`, `currency?` | `number` | Queues in the background the prices on that printing of the library cards that have none saved; how many. They arrive with `prices://updated` |
| `deck_peek` | `id` | `Deck` | Opens a deck for reading (cover picker) **without** setting `opened_at` |
| `deck_open` | `id` | `Deck` | Also calls `decks::mark_opened` (`opened_at = now`) |
| `deck_create` | `name` | `Deck` | Empty deck with the generic back |
| `deck_save`, `deck_rename`, `deck_delete` | | | |
| `deck_duplicate` | `id`, `name` | `Deck` | New card ids; copies tags, notes, cover (remapped to the new card id) and manual language, and the game lists of the game table (with the card ids remapped); **not** the favourite |
| `tag_list` | none | `Tag[]` | Ordered by name, case-insensitive |
| `tag_create` | `name`, `color` | `Tag` | If a tag with that name (any case) exists, returns it unchanged |
| `tag_update` | `id`, `name`, `color` | `Tag` | `InvalidInput` (`reason = "duplicate_tag"`) if another tag has the name; `NotFound` if the id is unknown |
| `tag_icon_set` | `id`, `icon?` | | Sets or clears (`null`) the tag's icon, an Iconify id; `InvalidInput` (`reason = "icon"`) if it is not a valid id (`icons::valid_id`), `NotFound` if the tag is unknown. Separate from `tag_update` so renaming never touches the icon |
| `tag_delete` | `id` | | Cascade removes it from decks; decks are untouched |
| `deck_tags_set` | `decks`, `add`, `remove` | | One transaction; `INSERT OR IGNORE` only if both deck and tag exist |
| `deck_pin` | `decks`, `pinned` | | Favourites (column `pinned`) |
| `deck_notes_set` | `id`, `notes` | | Trimmed at the end, capped at 4000 characters; `NotFound` for an unknown deck |
| `deck_lang_set` | `decks`, `lang?` | | `None` clears; only codes in `tags::LANGUAGES` (`es en fr de it pt ja ko ru zhs zht ph`), else `InvalidInput` with `reason = "language"` |
| `deck_kind_set` | `decks`, `kind?` | | The format chosen by hand (`DeckKind`); `None` goes back to the deduced one. Like the language it does not touch `updated_at` |
| `deck_kind_get` | `id` | `DeckKind?` | The format chosen by hand, if any (the statistics dialog starts from it) |
| `deck_cover_set` | `id`, `card?` | | `None` = first card |
| `deck_export_package`, `deck_import_package` | | | `.tapdeck`, see below |
| `blob_gc` | | `GcReport` | In the "Free up space" dialog: deletes images no deck uses and older than 24 h; fails with `Busy` while a job runs (`state.busy()`) |
| `optimize_decks`, `optimize_estimate`, `optimize_start` | ids | `OptimizableDeck[]`, `OptimizeEstimate`, job id | The optimizing part of the «Free up space» dialog (`free-space-dialog.tsx`); see [Storage and Blobs](Storage-and-Blobs) |

Tag icons (migration `0007_icono_etiqueta.sql`, `Tag.icon`): optional, any Iconify icon chosen with the icon picker (see [Icons](Icons)), stored as its id; the icon data itself is kept by Rust in `app_data_dir/icons/chosen.json` so it shows offline. In the store, `createTag(name, color, icon)` creates the tag and then calls `tag_icon_set` if an icon was chosen (if the tag already existed, only when the icon differs), and `editTag(id, name, color, icon)` calls it only when `icon` is passed (`undefined` leaves it unchanged).

Tag rules (`tags::clean`): the name has whitespace collapsed and is cut to 40 characters; an empty name is `InvalidInput` (`reason = "empty_tag"`); a colour outside `COLORS` (`gray red orange amber green teal sky blue violet pink`) silently becomes `gray`.

## Frontend state

### `useLibrary` (`store.ts`)

Holds `decks` (null until loaded), `details` (record by id), `tags`, `counting`. Actions:

- `load()`: `saveNow()` (flush the open deck's pending autosave so the list is current), then `refresh()` (`deck_list` + `tag_list` in parallel), then `deck_details { ids: [], basis }` for all decks, with `basis` from `usePriceBasis` (the choice shared with the statistics, `features/stats/currency.ts`). `counting` is true while the details are computed, so the list appears immediately and colours/prices fill in later. Then, without waiting, `deck_prices_warm` and, if it queued anything, the details again as the prices arrive. Changing the basis anywhere reloads the library if it was loaded (a `usePriceBasis.subscribe` in `store.ts`).
- `refresh()`: only the list and tags.
- `tag_decks`, `createTag`, `editTag`, `removeTag`, `favorite`, `language`, `notes`, `cover`: call Rust, then `refresh()` (details are **not** recomputed, since none of these change them).

`LibraryScreen` calls `load()` on mount. Creating, duplicating, importing and deleting decks call `reload()` (full `load`). Because the details call is made once for everything, a deck whose details have not arrived yet is handled everywhere: it never passes a filter that needs details, sorts last by detail columns, and groups under "No data" / "Calculating…".

### Preferences (`preferences.ts`)

`useLibraryPrefs` persists in `localStorage` key `tapete.biblioteca` (reads and writes wrapped in try/catch; what 4.1 saved with Spanish names and values is read and rewritten in English, `src/lib/stored-prefs.ts`): `view` (`grid` | `list`), `sort`, `ascending`, `groupBy`, `size` (`s` | `m` | `l`), `sidebar` (sidebar shown), `favoritesFirst` (default true). `useLibraryFilters` holds the filters and is **not** persisted: each visit starts unfiltered. `ascendingByDefault(order)` picks the natural direction (ascending for name, colours, cost; descending for the rest).

**One toolbar, two screens.** The Play tab's deck picker reuses the Library's toolbar, tag sidebar, filters, sort, grouping and grid/list views. The pieces do not name a store: they read the pair of stores from `OrganizerContext` through `usePrefs`, `usePrefsSel` and `useFilters` (default: the Library's). `TableEntry` wraps itself in `PLAY_ORGANIZER`, whose stores (`usePlayPrefs`, key `tapete.jugar`, and `usePlayFilters`) are separate, so each screen remembers its own view, sort and grouping and a filter set in one does not hide decks in the other. The data (`useLibrary`: decks, details, tags) is shared. Tutorial anchors (`library-bar`…) come from `useAnchor`, which returns nothing when the context has no `anchor`, so the Play tab does not repeat them. Deleting a tag removes it from the filters of both screens.

What changes in the Play tab is the `DeckSelectionContext` context it provides: `checkboxes: false` hides the checkboxes (the grid and the list drop the column), `press` picks the deck, `onDoubleClick` starts a solo game (only if the click lands on the deck already picked, no job is running and no list is missing), and `isOpen` is the picked deck (drawn with the ring). `DeckActionsContext` there only offers Open (in the Deck tab), Properties and the tag/language/favourite submenus: `Actions` makes `rename`, `duplicate`, `exportDeck` and `remove` optional and `deck-menu.tsx` hides the items whose action is missing.

## Filter, sort and group (`organize.ts`)

All pure functions; the screen only calls them inside `useMemo`.

**`filterDecks(decks, details, tags, filters)`**:
- Text: words are normalised (`normalize`: NFD, strip diacritics, lower case) and **all** must occur in a haystack made of name, cover card name, notes, tag names and `cardNames`.
- Tags: `allTags` chooses "has all" vs "has any" for the selected tags; `untaggedCount`; `favorites`.
- Panel filters (colours, class, format, language, "with designs", "with own images") require the deck's details; without them the deck is excluded.
- Colours have three modes (`ColorMatchMode`): `includes` (has all the chosen colours; with `C` also requires colourless), `exact` (exactly those), `within` (uses no colour outside them: "can play with these").
- Language uses `deckLanguages(deck, details)`: the manual `langOverride` wins; else the computed `langs`.

**`sortDecks(decks, details, order, ascending, favoritesFirst)`**: orders by `modified`, `created`, `opened`, `name`, `cards`, `price` (EUR, else USD), `cost` (null if the deck has no known non-land cards), `colors` (`colorsKey`: fewer colours first, then WUBRG position). Decks lacking the value go last regardless of direction; ties fall back to the normalised name. With `favoritesFirst`, favourites are first regardless of the sort.

**`groupDecks(decks, details, tags, by)`** returns `Group[]` (`id`, `key: GroupKey`, `decks`). Groupings: none, tag (a deck with several tags appears in **each** group, then "No tag"), colours, class (commander, constructed, limited) and language (manual language needs no details). Groups with no data or no language go last. The screen turns `GroupKey` into a title (`GroupTitle`) and lets the user fold groups.

**Selection**: `updateSelection(current, visibleList, id, anchor, mode)` implements Ctrl-toggle and Shift-range over the on-screen order (`onScreen`, which excludes folded groups); `count(decks)` gives the counts shown in the sidebar.

## UI behavior

- **Opening a deck**: clicking a card/row opens it (`openDeck(id)` from `src/stores/deck-store.ts` saves the current deck first, calls `deck_open`, stores `last_deck_id`, then `useUi.setView("deck")`). With any selection active, a click toggles selection instead (open via the menu, or double click in the list view).
- **Selection and keyboard** (a `window` keydown handler, ignored inside dialogs, menus and text fields): Ctrl+F focuses search, Ctrl+A selects everything visible, Esc clears search text or selection, Delete asks to delete the selection.
- **Shared menu** (`deck-menu.tsx`): a single `Items` component renders against three primitive sets (`DROPDOWN` for the `...` dropdown, `CONTEXTUAL` for right click, `SHEET` for the phone sheet, made of `SheetItem`, `SubSheet`, `SheetCheckbox`... of `components/menu-sheet.tsx`), so all menus are identical. The views use `DeckMenuButton`, which picks the dropdown or, on a phone, a bottom sheet titled with the deck's name. If the clicked deck is part of a multi-selection, the actions (favourite, tags, language, format, delete) apply to all selected decks (`ids`); single-deck actions (open, properties, game lists, rename, duplicate, export `.tapdeck`) are hidden when several are selected. «Game lists…» opens the deck's game lists (`useGameLists.openManager`, the same editor as the Play tab; see [Game Table](Game-Table)). The «Format» submenu fixes the deck's format when the deduction gets it wrong («Automatic (from the cards)», Commander, Constructed, Limited); it is saved and wins in the library, the statistics and the default format of Play. Tags are checkbox items that show an indeterminate state when only some of the selected decks have the tag, and keep the menu open (`preventDefault`) so several can be toggled. «Experimental deck», which is turned on and off among rows with an icon, is a `ToggleItem` (`components/menu-toggle.tsx`; `SheetToggle` in the sheet): its icon is in line with the others, the check goes on the right and, on, the row is lit with the primary colour. The checkbox row with its gap on the left is only for menus where every row is one (tags, language, format).
- **Tag sidebar** (`sidebar.tsx`): "All decks", "Favourites", "No tag" and each tag with its count (its icon in the tag's colour instead of the colour dot when it has one: `parts.tsx::TagDot` takes the same width, so rows stay aligned; the same in the deck menu and the chips); click filters, Ctrl+click picks several; each tag has a menu to edit colour/name or delete. Creating a new deck while exactly one tag filter is active gives the deck that tag.
- **New deck asks for the name first** (`NewDeckDialog` in `library-screen.tsx`, a compact `AdaptiveDialog`): the field starts empty, Enter or «Create» creates it (disabled while the name is blank) and only then `deck_create` runs and the deck opens. Why: a deck created at once was born as «Untitled deck» and had to be renamed afterwards; a deck with a real name from the start is easier to find in the library. Decks the app creates by itself (the first one at startup, or the replacement when the open deck is deleted) still take «Untitled deck» without asking.
- **Tag dialog** (`tag-dialog.tsx`): an icon button (`IconPicker`, clearable) next to the name field, the colour swatches and a live chip preview; creating a tag with a name that exists just applies the existing one to the selected decks; renaming onto another tag's name is blocked (`blocked`).
- **Properties dialog** (`properties-dialog.tsx`): name, tags, notes and cover. It loads cards via `deck_peek` and offers one card per distinct front image as a cover choice; saving only calls the commands whose value changed (`deck_rename`, `deck_notes_set`, `deck_cover_set`; choosing the first card stores `null`). It also shows the summary built from `DeckDetails` (class, colours, lands, average cost, estimated price, languages, own/linked images, designed/ready, double-faced, dates).
- **Games tab** (`deck-games.tsx`, inside the properties dialog): the history of that deck from `deck_games` (phase H) — games, wins and win rate, and one row per game with the result («Win» or the place), the *other seats'* names as rivals («Solo» when there are none), rounds, duration and date; «Watch replay» opens the replay of that game (only if it has a record) and a button deletes the game after confirming. Details in [Game Table](Game-Table#end-of-the-game-history-and-replay).
- **Grid** (`grid-view.tsx`): cover thumbnails through `thumbnailUrl(d.thumbnail, COVER_WIDTH, …)` (neutral edit parameters, 244 or 488 px by card size) mounted only when visible (`useVisible`, with the `ScrollRootContext` of the main `ScrollArea`).
- **List** (`list-view.tsx`): `COLUMNS` (name, colours, class, cards, average cost, price, language, own, modified, opened). The "own" cell also shows the number of designed cards after a pencil icon (`lucide:pencil`). `columnsThatFit(COLUMNS, width, o)` measures the available width with a `ResizeObserver` and drops lower-priority columns (`remove` order) until the rest fit. Clicking a sortable header changes the sort.
- **Footer** (`Footer`): visible deck count ("Showing a of b"), total cards, and an estimated total price (EUR if any deck has it, otherwise USD).
- **Import/export**: "Import .tapdeck" (`deck_import_package`) and per-deck "Export .tapdeck" (`deck_export_package`; file dialogs through `src/lib/dialogs.ts`). While a package is being imported the button is disabled with a spinning icon (a big package takes a while and a second click would import it twice), and the success toast («“{n}” imported») carries an «Open» action that opens the new deck.
- **No decks at all**: `DecksArea` shows «No saved decks» with the hint «Decks save themselves while you work: paste a list or add cards in the “Deck” tab.» and a «Start a deck» button that switches to the Deck view, so an empty library is not a dead end (the same component, and so the same state, appears in the deck picker of «Play»).
- **Sample decks** (`sample-decks.ts`, `sample-lists.ts`, `sample-actions.ts`, `sample-store.ts`, `sample-decks-dialog.tsx`): «Sample decks…» in the library toolbar (and in the phone's «⋯» menu) and in the empty state opens a dialog with ten ready-made Commander decks (id, commander, colours, title and a one-line blurb, translated). «Add to my library» runs `addSampleDeck`: it saves the open deck first (`saveNow`), parses the list in Rust (`parse_decklist`), resolves it through `resolveDecklist` (Scryfall, with the cache), creates the deck (`deck_create`) and saves it with the cards (`deck_save`) **without opening it**, then refreshes the library; cards that Scryfall could not resolve are counted and reported (`missing`). The lists (`LIST_*` constants) are the average decks that EDHREC publishes for each commander, checked against Scryfall's `/cards/collection` when they were written; they are plain text in the source, so regenerating one is editing its constant. Adding the same deck twice makes two decks (nothing is deduplicated).
- **Delete**: if the open deck is deleted, a new empty deck is created and opened.

## On a phone and tablet

The same screen, rearranged (`useFormFactor()`, see [Mobile](Mobile)); the desktop behaviour above does not change.

- **Grid.** On a phone, two columns (one below 360 px of width) whatever the card size; the size buttons are for the desktop. With the phone on its side (600 px or more) it is auto-fill columns of about 170 px, so that two huge covers that do not fit in height are not what comes out. Other formats keep the auto-fill columns (`gridClasses`). The list view keeps only the name and the columns marked `mobile` and, if even those do not fit, only the name (`columnsThatFit`); the "..." button gets a bigger target with the finger.
- **Toolbar.** On top, the phone's usual `TopBar`: the title "Library", the main action **New deck** and a "..." (`MenuButton`) with **Send / Receive**, **Import .tapdeck** and **Free up space** (the `menu` rows that `LibraryScreen` passes to `Toolbar`). Below it, a row with the search field and two icon buttons: **Tags** opens the tag sidebar as a bottom sheet (`SidebarSheet`, a `MenuSheet`, `useMobileSidebar`) and **Filters and sort** opens another `MenuSheet` (`FiltersAndSortSheet`) with the same filters, sort and grouping as the desktop popover; a badge counts the active filters. Why the "...": with all actions as icons in a row, the bar did not fit a phone and the library spilled sideways. In the tag list "Ctrl + click to pick several" becomes "Tap several to combine them" and a tap on a tag always adds to the combination. On its side both rows become one (`inOneRow`), to leave the height to the decks.
- **Selection by long press, and the "one gesture per element" decision.** With a finger, **holding a deck selects it** and enters selection mode; from then on, taps add or remove decks (`enterSelection` → `enterSelection` in `organize.ts`) and the selection bar appears at the bottom (stacked, with icon-only buttons). The deck menu is reached through the "..." button and "Actions", never through the long press. Why: the plan was to put both selection and the menu on the long press, but one element cannot give two meanings to the same gesture; Radix opens a context menu at 700 ms and our selection at 500 ms would fire first and make the menu unreachable. On the Play tab, where decks have no checkboxes, the long press still opens the context menu (`DeckContextMenu` is disabled only when `selectsOnHold`). If the product decision goes the other way, it is a small change in the two views.
- **Send and receive.** A **Send / Receive** button (`TransferButton` on desktop and tablet, a row of the "..." on a phone) opens the dialog to pass decks between devices, and the deck menu (dropdown and context menu, for one or several selected decks) has **Share...**, which opens the same dialog already pointed at those decks ([Deck Sharing](Deck-Sharing)).
- **Importing.** "Import .tapdeck" uses the system file picker on Android. A `.tapdeck` opened from another app (Files, a message) opens the import dialog of Deck Sharing, which asks how to import it instead of importing silently.
- **Dialogs and menus** are `AdaptiveDialog` / `MenuSheet`; touch targets are 2.5 rem; tag swatches are bigger with the finger.
- **Deck names.** The cards, the list, the properties dialog and the deck menu's title show names through `useDeckName()`: a deck still called "Untitled deck" in any language is shown in the current one, and "Duplicate" names the copy from that shown name ([Mobile](Mobile)).

## `.tapdeck` carries tags, notes and language

`src-tauri/src/package.rs` stores a `Library { tags: [{name, color}], notes, language? }` struct in the manifest, together with the format chosen by hand (`deckKind`), the game lists (`gameLists`) and the deck lineage (`lineage`, `updatedAt`) (`#[serde(default)]` everywhere, so older files and older app versions that ignore the field still work). Since package version 3 these are written with English names; the names 4.1 wrote (`etiquetas`, `notas`, `idioma`, `clase`, `listas`, `linaje`, `actualizado`) are still read. On import: tags are matched by name (case-insensitive, via `tags::create`, so an existing local tag keeps its own colour) or created, then attached with `tag_decks`; notes are restored if non-empty; a manual language unknown to this build is ignored. Not carried: favourite, cover, open date. Tested by `tags_and_notes_travel` in `package.rs`. Full format in [Deck Package Format](Deck-Package-Format).

## Failure modes

| Code / situation | Where |
|---|---|
| `InvalidInput` + `reason` `empty_tag` / `duplicate_tag` / `language` | `store/tags.rs`; the screen translates via `message(e)` |
| `NotFound` with `tag` or `deck` param | `tag_update`, `deck_notes_set`, `deck_cover_set` |
| `Db` | any SQLite failure |
| Details not ready | Handled in the UI (see Frontend state); no error |
| Duplicate deck names on import | The importer appends " (imported)" to the name |

## Tests

- `src/features/library/__tests__/layout.test.ts`: the phone grid columns and which list columns fit.
- `src/features/library/__tests__/organize.test.ts`: `filterDecks` (text accent-insensitive across name/cover/notes/tags/cards, tag any/all, colours in the three modes, class, format, language incl. manual override, designs/own), `sortDecks` (dates, name, price, missing values last, favourites first, colours), `groupDecks` (tag, colour, language, class), `count`, `normalize`, `updateSelection`.
- Rust: `library.rs` (`counts_custom_languages_and_caches`), `store/tags.rs` (create returns existing, rename conflicts, bulk tagging and cascade delete, date invariants, language), `store/decks.rs` (`chosen_cover_and_what_a_copy_takes`, `duplicate_rename_and_delete`), `package.rs` (`tags_and_notes_travel`).

## Where to start when extending

- New detail (for example a new badge): add the field to `DeckDetails` in `library.rs`, fill it in `details_of`, run `pnpm bindings`, then use it in `organize.ts` / `list-view.tsx` and add a test.
- New per-deck metadata (like notes): add a column in a new migration (next number in `store/db.rs`), a function in `store/tags.rs` that does **not** touch `updated_at`, a command in `commands/library.rs` registered in `src-tauri/src/lib.rs`, an action in `store.ts`, and decide whether `duplicate` and `.tapdeck` should carry it.
- New filter: add it to `Filters` and `EMPTY_FILTERS`, `filterDecks`, `panelFilterCount`, and the popover in `toolbar.tsx`.

## See also

- [Deck Package Format](Deck-Package-Format)
- [Storage and Blobs](Storage-and-Blobs)
- [Deck Model](Deck-Model)
- [Statistics](Statistics)
- [State Stores](State-Stores)
- [Rust App Layer](Rust-App-Layer)
- [Frontend Architecture](Frontend-Architecture)
- [Mobile](Mobile)
- [Deck Sharing](Deck-Sharing)
- [Icons](Icons)
