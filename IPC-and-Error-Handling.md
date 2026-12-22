# IPC and Error Handling

**English** · [Español](IPC-y-manejo-de-errores)

Everything the screen asks of Rust goes through one typed function, `call()` in `src/lib/ipc.ts`; everything Rust pushes back goes through typed events listened to with `on()`. Failures always arrive as an `AppError { code, params }` that the screen turns into a sentence in the current language. This page lists all 241 commands, the error model, the generated TypeScript bindings, the long-job protocol, and the file dialogs.

## The bridge: `call()` and `on()`

`src/lib/ipc.ts` exports:

| Export | Role |
|---|---|
| `interface Commands` | One entry per Rust command: `name: { args: {...}; result: T }`. The compiler checks every `call()` against it. |
| `call<C extends keyof Commands>(cmd, args?)` | Thin wrapper over `invoke` from `@tauri-apps/api/core`. The only place `invoke` is imported (verified by grep: no other file in `src/` calls `invoke`). |
| `interface Events` | Event name to payload type for the events the screen listens to with `on()` (32 entries). The online-play notices (`net://notice`) and `table://originals` are not in it: they are listened to with `listen` directly (see [Events](#events)). |
| `on(event, f)` | Dynamic-imports `listen` from `@tauri-apps/api/event`; returns the unlisten function (as a promise). |

Conventions that bite:

- **Argument names are camelCase on the JS side.** Rust parameters are snake_case; Tauri maps them: `job_id` is `jobId`, `scryfall_id` is `scryfallId`, `type_filter` is `typeFilter`, `highres_only` is `highresOnly`. Struct fields inside payloads follow each struct's `#[serde(rename_all = "camelCase")]`.
- **Unit results become `null`** (`result: null` in `Commands`), and `Option<T>` becomes `T | null`.
- **`Commands` is hand-maintained.** The argument and result types it references are generated (see [ts-rs bindings](#ts-rs-bindings)), but the list itself is not. Adding a Rust command without a `Commands` entry compiles fine and simply cannot be called from typed code. Today the 241 names in `generate_handler!` and the 241 keys of `Commands` match exactly (checked by diffing both lists).
- **Direct Tauri imports outside `ipc.ts`** exist only for non-command APIs: `@tauri-apps/plugin-dialog` (`src/lib/dialogs.ts`), `getCurrentWindow().show()` (`src/main.tsx`), `getCurrentWebview()` for file drops (`src/features/preview/file-drop.ts`), `getVersion()` (`src/features/settings/settings-dialog.tsx`), `convertFileSrc` (`src/lib/image-url.ts`), `getCurrentWindow()` for the close guard (`src/features/shell/confirm-close.tsx`) and full screen (`src/features/table/table-bar.tsx`), the `Channel` class of `@tauri-apps/api/core` (`src/features/table/connection.ts`, see [Channels](#channels-the-game-table)), and `listen` from `@tauri-apps/api/event` for the events that are not in `Events` (`src/features/table/net/net-connection.ts`, `src/features/table/originals.ts`).

## Registration on the Rust side

```rust
// src-tauri/src/lib.rs
.invoke_handler(tauri::generate_handler![
    commands::system::ping,
    commands::folders::folder_remember,
    // ... 241 entries
])
```

Each area is a module in `src-tauri/src/commands/` (`mod.rs` lists them): `card_image`, `cards`, `decklist`, `design`, `export`, `file_access`, `folders`, `friends`, `icons`, `identify`, `layout`, `library`, `net`, `recognize`, `search`, `sources`, `stats`, `system`, `table`, `themes`, `transfer`, `updater`. The three link commands (`deep_link_pending`, `deep_link_invitation`, `deep_link_friend`) live outside that folder, in `src-tauri/src/deep_link.rs`, and so does `deck_file_pending` (`src-tauri/src/open_file.rs`). Commands take `State<'_, AppState>` (see [Rust App Layer](Rust-App-Layer)), sometimes an `AppHandle` (to emit events or use plugins), and return `AppResult<T>` (`Result<T, AppError>`). Some return `T` directly because they cannot fail: cheap lookups (`ping`, `parse_decklist`, `deck_list_text`, `arrange_cards`, `cache_stats`, `themes_installed`, `ocr_ready`, `names_index_info`, `design_structure`, `design_remove`, `update_status`, `net_state`, `friends_state`, `deep_link_pending`, `deep_link_friend`), the cancel commands (`job_cancel`, `export_cancel`), the live-movement datagrams (`table_ghost`, `table_signal`, unit result), and the jobs that only hand back an id and report failures in their `done` event (`resolve_decklist`, `export_pdf`, `identify_batch`, `table_start`, `table_resume`). The jobs `net_join`, `net_start` and `net_deck` return `AppResult<u32>` because they can refuse before starting (`Busy`, a code that does not parse, no room); `design_complete_lang` also returns `AppResult<u32>` but never fails before the id.

### Command reference

Files are under `src-tauri/src/commands/`. "Job" means the command returns a job id at once and reports progress and completion through events (see [Long jobs](#long-jobs-and-progress-events)).

**System** (`system.rs`)

| Command | Purpose |
|---|---|
| `ping` | Returns `"pong"`; proves the bridge works. |
| `ping_error` | Always fails with `InvalidInput`; proves errors cross the bridge and translate. |
| `app_platform` | `Platform` (`desktop`, `android` or `ios`, from `cfg!(target_os)`): the screen asks it once (`src/lib/platform.ts`) to decide touch behaviour and what to hide on a phone ("Show in folder", for instance). |
| `app_exit` | `app.exit(0)`: the Android Back button on the library has no "close", so the screen asks twice ("Press again to exit") and then calls this, after saving its own state. |
| `app_close_seen` | The screen received the window's close request and is alive (`confirm-close.tsx` calls it first thing). Without it, `lifecycle.rs` closes the app by itself after 4 s ([Settings and Shell](Settings-and-Shell)). |
| `support_open` | "Support Tapete" (Settings > "About"): opens the server's `/support` page in the browser (`friends::client::base()`), never a donation platform's own address ([Settings and Shell](Settings-and-Shell)). |
| `app_fullscreen(enabled)` | Hides or shows Android's system bars. The screen no longer calls it: the activity keeps the app full screen all the time ([Mobile](Mobile)). On desktop it does nothing (`Unsupported` from `android.rs` is taken as "nothing to do" by `without_bars_is_ok`; any other error is returned). |
| `app_icon(colors)` | The app icon with the theme's colours (`app_icon.rs`): the screen sends them every time the theme changes (`src/lib/live-icon.ts`). |
| `tray_set(texts)` | The system tray icon with these menu texts, already translated (`TrayTexts`), or no icon with `null` (`tray.rs`; `features/shell/tray-menu.tsx`). On mobile it does nothing. |
| `tray_hide` | Hides the window in the tray; `false` if it cannot (no icon, or a desktop that shows none) and then the screen goes on closing. |
| `tray_show` | Brings the window back and to the front (to ask before exiting). |
| `tray_available` | Whether this system shows tray icons; on mobile, never. |
| `app_share_text(text)` | Shares a text (a game code or invitation link) with another phone app. The plugin only shares files, so the text goes into `invitation.txt` in the cache and is shared as `text/plain`. `Unsupported` outside Android: the screen only offers it there. |

**Folders for dialogs** (`folders.rs`)

| Command | Purpose |
|---|---|
| `folder_remember` | Remembers the folder of a chosen path under `app_settings` key `import_folder` or `export_folder` (`FolderKind`). |
| `folder_initial` | Returns the path to open a dialog at: last folder of that kind (if it still exists), joined with a suggested file name. |

**Files on a phone** (`file_access.rs`, and `deck_file_pending` in `src-tauri/src/open_file.rs`; see [Paths and content URIs](#paths-and-content-uris))

| Command | Purpose |
|---|---|
| `file_temp(name)` | A fresh path inside the cache (`app_cache_dir/fichero/<uuid>/<name>`, name sanitised) where an export is written before sharing it. The copy is kept: `LocalCopy::keep`. |
| `file_share(path)` | Shares a file with another app (`ACTION_SEND`). Only a `content://` or a file **inside `app_cache_dir`** (canonicalised, so `..` or a link cannot leave it); any other path is `InvalidInput`, `reason: share_outside`, so the webview cannot hand the database or the node key to another app (`file_access::for_sharing`). Runs in `spawn_blocking`. `Unsupported` outside Android. |
| `deck_file_pending` | The `content://` of a `.tapdeck` that another app opened with this one (or that started the app), **once** (then `null`). Later ones arrive as the `deck-file://opened` event. Nothing is imported by Rust at that moment: the screen offers it, with the importer's options, and the person confirms. |

**Updater** (`updater.rs`; logic in `src-tauri/src/updater.rs`, see [Releases and Auto Updates](Releases-and-Auto-Updates))

| Command | Purpose |
|---|---|
| `update_status` | Current version, whether this install can update (`supported`) and `systemInstalls` (Android: the system installer asks to confirm and relaunches the app; there is no "restart"). |
| `update_check` | Looks up `latest.json`; returns `UpdateInfo` or `null`. |
| `update_download` | Downloads the found version; emits `update://progress`. |
| `update_install` | Installs the downloaded version and restarts. Refuses with `Busy` while `AppState::is_busy()`. |
| `update_open_release` | Opens the latest release's page in the browser ("Download from GitHub"), for when the in-app update does not work (especially on Android). |

**Decklist text** (`decklist.rs`; see [Decklist Parsing](Decklist-Parsing), [Export](Export))

| Command | Purpose |
|---|---|
| `parse_decklist` | Parses a pasted list into `ParsedDecklist` (`tapete_core::decklist::parse`). Sync and cheap; called while typing. |
| `deck_list_text` | Writes the deck as a list in a `ListFormat` (Moxfield, Arena, MTGO, plain) for copying. |
| `deck_list_save` | Saves that list to an absolute `.txt` path (rejects anything else with `InvalidInput`). |

**Layout** (`layout.rs`; see [Layout Engine](Layout-Engine))

| Command | Purpose |
|---|---|
| `compute_page_plan` | `layout::plan(&deck)` to `PagePlan`. Errors: `InvalidInput` with `reason` `card_does_not_fit` or `invalid_settings`. |
| `arrange_cards` | "Auto arrange": returns the new card id order. |

**Library: decks, tags, blobs, settings, presets, packages** (`library.rs`; see [Deck Library](Deck-Library), [Storage and Blobs](Storage-and-Blobs), [Deck Package Format](Deck-Package-Format))

| Command | Purpose |
|---|---|
| `deck_list` | Summaries of all decks. |
| `deck_create` | New empty deck with the app's generic back. |
| `deck_open` | Loads a deck (and records it as opened). |
| `deck_peek` | Loads a deck without recording it as opened (cover picker). |
| `deck_details` | Colors, class, price, languages, formats of decks (all if `ids` is empty), from the Scryfall cache, no network; the price on the printing of `basis` (`PriceBasis`, the cheapest by default). |
| `deck_prices_warm` | Queues in the background, for the library, the prices on the printing of `basis` of the cards that have none saved (first those of `currency`); how many. They arrive with the `prices://updated` event. |
| `deck_save` | Persists the deck; returns `SaveResult { updatedAt }`. Called by autosave. |
| `deck_rename` / `deck_duplicate` / `deck_delete` | Rename, copy with a new name, delete a deck. |
| `tag_list` / `tag_create` / `tag_update` / `tag_delete` | User tags (`create` returns the existing tag if the name exists). |
| `tag_icon_set` | Sets or clears (`null`) a tag's icon, an Iconify id (`InvalidInput`, `reason: icon`, if it is not one). |
| `deck_tags_set` | Adds and removes tags on several decks at once. |
| `deck_pin` | Favorite flag for several decks. |
| `deck_notes_set` | Notes text of a deck. |
| `deck_cover_set` | Chosen cover card (or `null`). |
| `deck_lang_set` | Manual deck language override (or `null` to compute it). |
| `deck_kind_set` / `deck_kind_get` | Manual deck format override (or `null` to deduce it), and reading it. |
| `blob_import_files` | Copies user-chosen image files into the blob store; returns `FaceImage[]`. The names may be `content://` URIs. |
| `blob_generic_back` | The app's generic card back as a `FaceImage`. |
| `blob_gc` | Deletes unreferenced blobs older than 24 h; `Busy` while a job runs. |
| `optimize_decks`, `optimize_estimate(ids)`, `optimize_start(ids)` | Decks with images to optimize, what it would free, and the job (`optimize://progress`, `optimize://done`; cancelled with `job_cancel`); `Busy` while a job runs or a game is open. |
| `app_setting_get` / `app_setting_set` | Key/value settings in SQLite (`app_settings`). |
| `cache_stats` / `cache_clear` | Size of / deletes `app_cache_dir/renders`. Never touches blobs. |
| `deck_export_package` | Writes a deck with all images to a `.tapdeck`; returns bytes. |
| `deck_import_package` | Imports a `.tapdeck` (new ids, images verified); returns the `Deck`. |
| `preset_list` / `preset_save` / `preset_delete` | Named presets by `PresetKind` (print settings etc.). |

**Cards: Scryfall and lists** (`cards.rs`; see [Scryfall Integration](Scryfall-Integration), [Add Card and Variants](Add-Card-and-Variants), [Set Browser](Set-Browser))

| Command | Purpose |
|---|---|
| `resolve_decklist` | Job. Resolves a `ParsedDecklist` to cards with stored images. Events `resolve://progress`, `resolve://done`. |
| `job_cancel` | Cancels any job started from `AppState::jobs` (same implementation as `export_cancel`). Returns whether the job still existed. |
| `card_autocomplete` | Scryfall autocomplete names. |
| `card_search` | Scryfall syntax search, at most 50 results (`CardSummary[]`); optional language and highres-only. |
| `card_prints` | All printings of a card name (variant picker). |
| `search_cards_page` | One page of the Search screen (`CardFilters`, page from 1) → `CardPage` (`cards`, `total`, `hasMore`). No query or no results is an empty page, not an error. See [Card-Search](Card-Search). |
| `search_card_details` / `search_card_rulings` | The details of a printing (`CardDetails`); its rulings (`CardRuling[]`). |
| `card_fetch` | Downloads one printing and returns it as a `DeckCard`. |
| `card_fetch_external` | Same for a card from a non-Scryfall source (`CardSourceKind`, today Cockatrice tokens). |
| `deck_tokens_detect` | Proposes missing tokens for a deck (`SuggestedToken[]`); adds nothing. |
| `sets_list` / `set_cards` | Set catalogue; cards of a set, optionally by type. |
| `import_archidekt` | Imports a public Archidekt deck by URL. |

**Export** (`export.rs`; see [Export](Export), [Imaging and PDF](Imaging-and-PDF))

| Command | Purpose |
|---|---|
| `export_pdf` | Job. Exports the given deck snapshot to a PDF path or `content://` (several files if the deck splits; on Android, one ZIP). Arguments `deck`, `path`, `zip?` and `lang?` (the interface language, for the «Made with Tapete · Not for sale» line in each sheet's margin; English if missing or unknown; see [The Card Stamp](The-Card-Stamp)). Events `export://progress`, `export://done`. |
| `export_estimate` | Approximate PDF size (`bytes`, `images`, `pages`), how many PDFs (`files`) and the memory warning (`memory`, `lowMemory`); see [Export](Export). |
| `export_calibration` | Writes the duplex calibration sheet; texts come from the screen. |
| `export_cancel` | Cancels the export job. |
| `export_open` / `export_reveal` | Open the file with the system viewer / show it in its folder. Only existing `.pdf` or `.tapdeck` files are accepted (`exported_file()`), else `InvalidInput`. On Android `export_open` shares the file instead and `export_reveal` is `Unsupported`. |

**Single card image** (`card_image.rs`)

| Command | Purpose |
|---|---|
| `card_export_image` | Saves one face of a card (front or back; `deckBack` is the deck's back) as an image, the same one the PDF would print (edits, darkening, designed card), at the PDF quality's DPI and without bleed, always with the Tapete stamp painted in. The format comes from the file extension (PNG if there is none; an unknown one is `InvalidInput` with `reason: format`). Returns the written path. Runs in `spawn_blocking`. |

**Statistics** (`stats.rs`; see [Statistics](Statistics))

| Command | Purpose |
|---|---|
| `deck_stats` | `DeckStats` for cards and an optional `DeckKind`, of the whole deck or of one `GameList`; asks Scryfall `/cards/collection` only for missing data, and queues for the background worker the missing prices on the printing of `prices.basis`, the `prices.currency` on screen first; with `prices.refresh` («Update prices») everything again (see [Statistics](Statistics)). |
| `deck_list_prices` | `Vec<ListPrices>`: the price of each given `GameList` over a saved deck, in the same order; asks Scryfall once for all of them. |

**Identify and link own cards** (`identify.rs`; see [Card Identification and OCR](Card-Identification-and-OCR))

| Command | Purpose |
|---|---|
| `ocr_ready` | Are the OCR models downloaded? |
| `card_identify` | Proposes Scryfall cards for one stored image (hint text and optional OCR). |
| `identify_batch` | Job. Identifies many images; per-item result in `identify://progress`, end in `identify://done`. Cancel with `job_cancel`. |
| `card_link` | Card info for a chosen Scryfall id (cache first, then network, then stored for offline stats). |
| `card_link_external` | Same for an external-source card. |

**Identify from a photo** (`recognize.rs`; the logic in `src-tauri/src/recognize/`, see [Identify From a Photo](Identify-From-a-Photo))

| Command | Purpose |
|---|---|
| `recognize_photo` | Identifies the card in a chosen or dropped photo (a file or, on Android, a `content://`). |
| `recognize_live_open` / `recognize_live_close` / `recognize_live_torch` | The live scanner (Android only): opening it downloads the OCR models if missing and starts the camera, and what is seen and recognized arrives through a `Channel`; close it (also if it was not open); turn the torch on or off (`false` if there is none). |

**Name index and themes** (`sources.rs`, `themes.rs`; see [External Sources](External-Sources), [Themes and Skins](Themes-and-Skins))

| Command | Purpose |
|---|---|
| `names_index_info` / `names_index_download` / `names_index_remove` | Status, download (emits `names://progress`) and removal of the MTGJSON multi-language name index. |
| `themes_catalog` | The tweakcn registry. |
| `theme_fetch` | One theme by id or link, to preview. |
| `theme_install` / `themes_installed` / `theme_remove` | Install (CSS + fonts), list, remove tweakcn themes. |
| `themes_open_community` | Opens the tweakcn community gallery in the browser. |

**Icons** (`icons.rs`; see [Icons](Icons))

| Command | Purpose |
|---|---|
| `icons_collections` | Every visible Iconify collection (`IconCollection { prefix, name, total, category }`), cached a week. |
| `icons_names(prefix)` | The names of one collection, cached a week. |
| `icons_search(text)` | Search by name across every collection (up to 999 ids). |
| `icons_data(ids)` | `{ id: IconData { body, vb } }` for the icons asked for (memory, chosen icons on disk, or the API); unsafe SVG bodies are dropped. |
| `icons_choose(id)` | Stores a chosen icon in `app_data_dir/icons/chosen.json` so it shows offline; `NotFound` if it does not exist. |

**Card designer** (`design.rs`; see [Designer App Layer](Designer-App-Layer), [Designer Engine](Designer-Engine), [Frame Packs](Frame-Packs))

| Command | Purpose |
|---|---|
| `design_draft` | Draft design for a deck card (mechanical snapshot EN/ES, original names, next free footer number). |
| `packs_missing(deckId)` | The downloadable frames the saved deck asks for (with the current collections) that are not on this device: the screen offers a button to download them. |
| `collection_list` / `collection_save` / `collection_delete` | Design collections. |
| `fonts_list` / `font_import` / `font_remove` | Own fonts. |
| `packs_list` / `pack_import` / `pack_remove` | Frame packs. |
| `fonts_free_list` / `font_free_download` | Free (OFL) font catalogue and download. |
| `original_info` / `original_download` | State and download of the "Original" frames (emits `original://progress`). |
| `packs_downloadable_list` / `pack_downloadable_download` | Downloadable packs and download (emits `packs://progress`). |
| `pack_extra_use` | Copies a pack extra (back, token, finished card) into the blob store. |
| `symbols_status` | Mana-symbol status; downloads if missing or stale (`refresh`). |
| `design_register` | Registers the design being edited for `tapimg://…/d/<hash>/<width>`; returns the hash. |
| `design_overlay` | The card without artwork plus the artwork window (`tapimg://…/c/…`), for live artwork moves; `null` for composed or large cards. |
| `design_fit_report` | Warnings: text that does not fit, missing symbols or fonts. |
| `design_structure` | How a face is laid out (layout and split text) for the editor. |
| `design_suggest_translation` | Experimental translation suggestion for a face. |
| `design_drafts_for_deck` | Job. Drafts for all undesigned cards. Events `design://progress`, `design://done`. |
| `design_complete_lang` | Job. Completes a design language on the deck's designed cards: downloads the CJK fonts for Japanese, Korean or Chinese and the printing each card is missing. Each finished card arrives in `designlang://progress`, the end in `designlang://done`; cancel with `job_cancel`. |
| `design_export_png` | Job. Exports designed cards as PNG into a folder, each with the Tapete stamp in its language. Events `designpng://progress`, `designpng://done`. |
| `design_save` / `design_remove` | Apply a design to a card (thumbnail into blob store) / revert the card. |
| `design_rerender` / `design_renumber` | Refresh stale thumbnails / renumber designs by deck order; return the changed cards. |
| `art_from_clipboard` / `art_from_blob` / `art_from_scryfall` / `art_from_card` | Obtain artwork: system clipboard, stored file, Scryfall `art_crop`, crop of an existing card (fractions 0–1). |

**Game table** (`table.rs`; logic in `src-tauri/src/table/`, see [Game Table](Game-Table))

| Command | Purpose |
|---|---|
| `table_start` | Job. Prepares the decks of a `TableConfig` and opens the game. Events `table://progress`, `table://done`. |
| `table_resume` | Job. Resumes the saved game, preparing again any image missing from the cache. Same events. |
| `table_state` | `TableState { open, deckIds, savedGame }`: whether a game is open and, if not, the summary of the saved one. |
| `table_subscribe` | Takes a `Channel<TableMessage>`; sends the whole view and, from then on, one patch per event. |
| `table_view` | The whole `TableView` (when a patch arrives out of order), without the log. |
| `table_action` | Sends an `Action` (optionally `asPlayer`, another local player); the change arrives through the channel, a refusal is `Rejected` (`spectator` for a spectator). |
| `table_view_as` | In a local game of several, shows (and plays as) another player; `Rejected` `online` online. |
| `table_match`, `table_change_deck`, `table_next_game` | The best-of scoreboard (and whether changing deck is allowed), changing a player's deck or list between games and opening the next game. `table_change_deck(player, deckId, list)` is a job (`table://progress`, `table://done`), checked before preparing the deck; in an online game each player changes only their own deck, and a guest sends it to the host and waits up to 10 s (`Network` `no_reply` otherwise). Rejections: `not_yours`, `guest`, `unfinished`, `no_decks`, `deck_change_off`, `match_over`. There is no sideboard. |
| `table_summary` | The `GameSummary` of the open game (places, rounds, duration), counted by `table_engine::summarize` from the log. |
| `deck_games` | `DeckHistory` of a deck: its finished games (`GameRow`), wins and the games' ids. |
| `all_games` | `GeneralHistory`: a page of every finished game of every deck (`limit`, `from`), with the total and the wins. |
| `game_delete` | Deletes a game from the history together with its replay. |
| `replay_open` | Opens a game of the history as a replay in its own session (`ReplayView`); `Rejected` `game_is_open` with a game open, `no_log` without a record, `Unsupported` with `version` if it comes from a newer catalogue. |
| `replay_current`, `replay_seek`, `replay_leave` | Replay the game that has just ended, in place (`Rejected` `unfinished` if it has not ended); go to a point (`pos`, `asPlayer`); leave the replay (back to the finished game or, if it was opened from the history, close the table). While replaying, `table_action` is `Rejected` `replay` except for chat and quick notices; the actions of other players online keep being applied to the live game. |
| `replay_missing_images` | The Scryfall printings of the replay's cards whose own image is not on this device, to show them with their original (empty with a room open) |
| `table_save` | Saves the game now (leaving the tab, closing the window). |
| `table_leave` | Leaves the table: with `save` the game stays saved, without it the file is deleted. |
| `table_card_info` | Rules text of a card the viewer may see ("Inspect"). |
| `table_scryfall_origin` | An `CardOrigin` for a Scryfall card or token not in the deck (downloads its images). |
| `table_sparring_card` | The `CardOrigin` of one of the sparring phantom's cards, by name (only names in its pool; `InvalidInput` otherwise). |
| `table_originals` | Starts "Originals in my language": for the given Scryfall-linked cards (≤ 1,000) looks up the printing in the interface language and answers each through `table://originals`. Screen only. |
| `table_lists` | `DeckGameLists { lists, counted, missing }` of a deck: its game lists, how many cards count without one and the names of the list that were not found. |
| `table_list_cards` | The deck's eligible copies with their data (`ListCard`, from Scryfall or the design) for the editor. |
| `deck_missing_note` | Notes the lines a load did not find, instead of the earlier ones (`replace`) or after them; with no lines and `replace`, forgets them. |
| `table_list_check` | `ListWarning[]` of a list for a format (only warnings or blocking ones, see [Game Table](Game-Table)). |
| `table_list_save` / `table_list_delete` | Save (create or replace; returns it with its id) or delete a game list. `table_start` refuses a deck that needs a list and has none (`InvalidInput`, `reason: missing_list`) or a list that is not valid (`reason: list`). |
| `table_playmat_get` / `table_playmat_set` / `table_playmat_settings` | The mat of a deck (`deck: null` = the general one): read, set or remove, change only veil and blur. Both setting commands take `look: PlaymatLook` (`veil`, `blur`, `veilRadius`, `blurRadius`), clamped by Rust. |
| `table_playmat_in_game` | With a game open, takes the deck's current mat (its own or the general one) into the game with `Action::ChangePlaymat`, so the other players see it; nothing if there is no game or it did not change. Veil and blur do not travel. |
| `table_dice_get` / `table_dice_set` / `table_dice_image` | The look of the player's dice and coin (`DiceLookView`): read, save (colours checked), set or remove the image of their own. |

**Online play with a direct code** (`net.rs`; logic in `src-tauri/src/net/`, see [Online Play](Online-Play))

| Command | Purpose |
|---|---|
| `net_identity` / `net_identity_set` | The `Identity` used online (public key, nickname, avatar); change the nickname and the avatar (a blob hash or none). |
| `net_identity_export` / `net_identity_import` | Save the installation's identity to a file / replace it with one exported before. Importing is `Busy` (`reason: game_open`) with a game, a spectated game or a direct-code room open; it also resets the friends-server state of the old key (`friends::sync_now::key_replaced`); a file that is not an identity is `InvalidInput` `identity`. |
| `net_state` | `NetState { role, code, room, started, canHandOver }`: whether this app hosts, plays or watches, the code to invite (host only), who is in the room (host only; a guest gets it through `net://notice`; each row has an `id` for choosing seats and teams) and, for the host, whether leaving now hands the game over to another player (`canHandOver`) instead of closing it. |
| `net_create` | Opens an online game as host: starts the node, serves whoever comes with the code and returns it (`TP1-…`). `Busy` `game_open` if a game is already open. |
| `net_join` | Job. Joins with a `JoinRequest` (code, nickname, role, deck, list, format): prepares the deck (if playing) and connects. Events `table://progress`, `table://done`; a refusal from the host is `Rejected` with its `reason`. |
| `net_nickname` | Changes this app's name in the waiting room: the host tells everyone at once, a guest asks the host (`ToHost::Nickname`). `NotFound` `no_room` without a room. |
| `net_host_deck` | The host changes the deck name it is seen with in the waiting room (`None`: none). `NotFound` `no_room` if there is no room or it has started. |
| `net_deck` | Job. A guest changes the deck (and list) it plays with in the waiting room: prepares it and sends it to the host. Events `table://progress`, `table://done`. |
| `net_rejoin_info` | The online game this guest dropped out of and can go back to (`Option<RejoinInfo>`: nickname and time), from `net/rejoin.rs`. |
| `net_rejoin_forget` | Forgets that game. |
| `net_rejoin` | Job. Joins that game again with its code, as a player without a deck (the host recognises the node and gives the seat back); also with the table open after losing the connection. `NotFound` `no_rejoin` without one; a `Rejected` from the host forgets it. |
| `net_start` | Job. The host starts the game with those in the room who brought a deck; `config` carries the host first (and their deck) and, after it, what the host chose for each guest (colour and team) in the order of `guests`, the room ids (`RoomMember.id`) by seat; if they are not exactly the players with a deck in the room, `Rejected` `room_changed`. There is no sparring online. Same events. `NotFound` `no_room` without an unstarted room. |
| `net_leave` | Leaves the online game (in the room or started): the host hands it to another player if it can (`Host::leave`) and otherwise closes it for everyone; a guest says goodbye. The table itself is closed by `table_leave`. |
| `net_kick(player)` | The host expels the player in that seat: closes their connection, refuses them from then on and, in a started game, eliminates the seat. `Rejected` `not_host` if this app is not the host, `NotFound` if the seat has no node. |
| `table_ghost`, `table_signal` | Live movement: send a ghost (card or cursor, coordinates 0–10,000) or a 2 s ring as datagrams; the host sets the sender and limits the rate. Without an online game, or as a spectator, they do nothing. |

**Friends and messages** (`friends.rs`; the logic in `src-tauri/src/friends/`, see [Friends and Messages](Friends-and-Messages))

Every command that talks to the server fails with `InvalidInput` `friends_off` until the person accepted (`friends_enable`); the server's own refusals come back as `Server` with `params.code` (see [Error model](#error-model)).

| Command | Purpose |
|---|---|
| `friends_state` | The last known `FriendsState` (no server call). |
| `friends_enable` / `friends_disable(deleteOnServer, deleteLocal)` | Accept using the server (starts the sync loop and syncs once) / stop using it, optionally deleting the key on the server (`DELETE /me`) and the local conversations. |
| `friends_sync` | Sync now; returns the new state. |
| `friends_request(code)` | Ask for friendship with a code (bare `TAP-…`, a web `/friend/` link or `tapete://amigo/`); `pending` or `accepted`. `InvalidInput` `code` if it is not one. |
| `friends_qr` | SVG QR of my friend link (`https://…/friend/<code>`), or `null` before registering. |
| `friends_respond`, `friends_remove`, `friends_block`, `friends_report`, `friends_new_code` | Accept or decline a request, remove a friend, block or unblock, report, get a new friend code. Removing or blocking also forgets the local conversation. |
| `friends_send(key, text)` / `friends_invite(key, code)` / `friends_retry(id)` | Send a text (≤ 2000 characters; `empty`, `message_too_long`), an invitation (the direct code through `relay_only`; `no_relay`) or resend a failed one. They return `SendResult { message, error }`: the message as stored, plus the server's refusal if there was one. |
| `friends_conversation`, `friends_mark_read`, `friends_verify` | Page through a conversation, mark it read, mark the safety number as checked (also clears the key-change flag). |
| `friends_personal(key, alias, note)` | Sets (empty removes) the name I see a friend with and my note about them, only on this device; returns the new state. |
| `friends_typing(key)` | "I am typing" to a friend: the server passes it on at once if they are connected. The screen sends it at most every 3 s while typing; a failure does not matter. |
| `friends_status_set(status)` | What my friends see of me (`MyStatus`: status, message, whether the game is shown); returns the new state. If the server refuses it, it stays as it was; without network it is kept and told later. |
| `friends_activity` | The app is being used (at most every 30 s); after 10 minutes without it, «Away». No server call by itself. |
| `friends_pace(chatOpen)` | 10 s sync while a conversation is open, 60 s otherwise. |
| `friends_texts(texts)` | The translated notification templates (Rust writes no prose). |
| `friends_privacy` | Opens the server's privacy policy in the system browser. |

**Moving decks between devices** (`transfer.rs`; the logic in `src-tauri/src/transfer/`, see [Deck Sharing](Deck-Sharing))

| Command | Purpose |
|---|---|
| `transfer_receive_open` / `transfer_receive_state` / `transfer_receive_close` / `transfer_receive_cancel` | "Receive": open it (starts the shared iroh node if needed; returns the `ReceiverState` with the `TPD1-` code, its QR and the six-digit code), read its state, close it, or cancel what is being received. Changes arrive as the `transfer://receiver` event. |
| `transfer_answer_request(accept)` / `transfer_respond(decisions)` | Accept or refuse a device on the local network that wants to send; answer, deck by deck, what to do with the offer (`TransferDecision`: how much to take, `TransferChoice`, and, if the same deck already exists, `TransferResolution`). |
| `transfer_nearby_search` / `transfer_nearby_stop` | Look for devices nearby that have "Receive" open (mDNS; takes the Wi-Fi multicast lock on Android); the list arrives as `transfer://nearby`. |
| `transfer_share_code(text)` | Offers the "Receive" code to another app through the system's share sheet. The text must be a valid `TPD1-` code. Android only; elsewhere `Unsupported`. |
| `transfer_code_check(text)` | Checks a pasted or scanned `TPD1-` code before sending. A game code (`TP1-`) pasted here is `InvalidInput` with `reason: game_code`; and a deck code pasted where a game code goes (`net_join`) is `deck_code`, which has its own sentence. See [Error model](#error-model). |
| `transfer_name` / `transfer_name_set(name)` | This device's name when passing decks; empty returns to the system's. Async: on Android it asks the Kotlin plugin. |
| `transfer_send(destination, decks, mode)` / `transfer_send_cancel` / `transfer_sender_state` / `transfer_sender_forget` | Send decks to a `TransferTarget` (nearby device or code); returns at once, progress arrives as `transfer://sender`. |
| `transfer_complete(deckId)` | Job (an id, with `transfer://images-progress` and `transfer://images-done`): download the images a deck received as "originals only" is missing. |
| `deck_package_info`, `deck_package_save`, `deck_package_share` | Size of a deck's `.tapdeck` in each `PackageMode` (`original`, `optimized`, `withoutProxies`); save it (a path or `content://`) or share it with another app in one of them. |
| `package_read`, `package_import` | Read a `.tapdeck` without importing it (what it holds and whether the same deck is already here) / import it with what the person chose; `InvalidInput` `choice` if nothing was chosen and `missing_resolution` if the deck already exists and no resolution was given. |

**Invitation links** (`src-tauri/src/deep_link.rs`)

| Command | Purpose |
|---|---|
| `deep_link_pending` | The `IncomingLink` (`join` with a `TP1-` code, or `friend` with a `TAP-` code) of the `tapete://` or `proxybuilder://` link that started the app, once (then `null`). Links that arrive later come as the `link://incoming` event. |
| `deep_link_invitation` | The web invitation link of a direct code (`https://tapete.zodhub.app/join/<code>`, relay only, no IPs: `relay_only`); what "Copy link" and "Share" hand out. `InvalidInput` if the code does not parse or has no relay. |
| `deep_link_friend` | The web friend link of a friend code (`…/friend/<code>`), or `null`. |

### Sync versus async

Plain `fn` commands are synchronous and must be cheap (SQLite lookups, `layout::plan`). `async fn` commands await network or offload work. Heavy CPU work is explicitly offloaded: `export_pdf` uses `tauri::async_runtime::spawn_blocking`; the designer wraps renders in a helper that runs on a separate thread (`commands/design.rs`, `on_thread`). **Inferred:** because Tauri runs plain sync commands on the main thread, keeping them cheap matters for UI responsiveness; check the Tauri docs when adding a heavy sync command.

## Error model

### `AppError`

Defined in `src-tauri/src/error.rs`:

```rust
pub struct AppError { pub code: ErrorCode, pub params: BTreeMap<String, String> }
impl AppError { pub fn new(code) -> Self; pub fn with(self, key, value: impl ToString) -> Self }
pub type AppResult<T> = Result<T, AppError>;
```

It derives `Serialize` and `TS`, so a failed `invoke` rejects with the JSON object `{ code: "InvalidInput", params: { reason: "…" } }`. Rust never writes user-facing prose: `params` carries data for the sentence, not a message.

`ErrorCode` has 14 variants:

| Code | Meaning | Typical sources |
|---|---|---|
| `Network` | No connection or server not answering; with `reason` from `error::network_error` / `error::http_status_error` (HTTP) or `error::non_http_network_error` (iroh, mDNS), a sentence per cause | `error.rs` (`network_error`, `http_status_error`, `non_http_network_error`; the last one used by `transfer/`), used by `scryfall/client.rs`, `sources/mod.rs`, `commands/cards.rs` (Archidekt), `ocr.rs`, `design/{free_fonts,cjk_fonts,original}.rs`; updater (`Reqwest`, `Network`) |
| `RateLimited` | HTTP 429 after retries | `scryfall/client.rs` |
| `NotFound` | Card, deck, blob, theme, update version missing | `render.rs` `read_blob` (`blob` param), `card_link`, `updater.rs` |
| `Io` | Disk read or write | `From<std::io::Error>`, `export_open` failures, a `content://` that cannot be opened (`file_access.rs` `uri_io_error`) |
| `Db` | SQLite error | `From<rusqlite::Error>`, lock poisoning is `Internal` |
| `InvalidInput` | Nonsense from the screen | `From<LayoutError>`, `deck_list_save`, `exported_file()`, `card_export_image` (`reason: format`), game lists (`missing_list`, `list`, `unnamed_list`), online (`code`, `deck`, `identity`), a code of the wrong kind (`deck_code`, `game_code`, `net/code.rs`), moving decks (`choice`, `missing_resolution`, `offer_too_big`, `no_space`, `no_offer`, `fingerprint`, `import`), `file_access.rs` `read_bytes` over its limit (`file_too_big`) and `file_share` with a path outside the cache (`share_outside`) |
| `Cancelled` | The user cancelled | `jobs` flag checks in resolve, export, identify, PNG, design batch; `PdfError::Cancelled`; updater `AuthenticationFailed` |
| `Pdf` | PDF could not be built | `From<PdfError>`, krilla image errors in `export_pdf` |
| `Image` | Image unreadable or too large | `From<ImagingError>`, `From<ProbeError>` |
| `Unsupported` | File format not accepted, or something that exists only on another platform | `ImagingError::Unsupported`, `ProbeError::Unsupported`; `table/saved_game.rs` with `reason: version` for a saved game or replay from a newer catalogue; `android.rs` outside Android (`detail: android`), `export_reveal` on a `content://` (`detail: content`), `chooseExportFolder` on a phone (`detail: folder`, thrown on the screen) and, on Android, `reason: install_permission` when the system does not yet allow this app to install packages (see [Releases and Auto Updates](Releases-and-Auto-Updates)) |
| `Busy` | A job, or a game open on the table, prevents this now (`reason: game_open` when it is the game or an online room) | `blob_gc`, `optimize_start`, `update_install`, `net_create`, `net_join`, `net_rejoin`, `net_identity_import`, and JS-side guards |
| `Internal` | Unexpected (programming error, failed thread pool, poisoned lock) | various `map_err` |
| `Rejected` | The game table refuses that action. `params.reason` is either the engine's `Rejection` (`NotFound`, `NotPermitted`, `EmptyZone`, `OutOfTurn`, `Limit`, `NotAllowed`, written with `{:?}`; the 4.1 spellings are still read through aliases) or a reason of the app layer in snake_case: the session (`replay`, `as_other`, `online`, `missing`, `not_host`), the best-of match (`guest`, `no_match`, `unfinished`, `match_over`, `swap`, `not_yours`, `no_decks`), the replay (`game_is_open`, `no_log`, `unfinished`, `not_a_replay`), a spectator acting (`spectator`), a direct-code host without the majority (`no_majority`), and the host's refusal to a guest (`code`, `version`, `full`, `started`, `no_deck`, `too_fast`, `no_game`, `kicked`, `not_active`…) | `table/session.rs` (`impl From<Rejection> for AppError`), `table/matches.rs`, `table/replay.rs`, `commands/table.rs` (`table_action`, `replay_open`, `replay_current`, `table_card_info`), `net/guest.rs`, `net_kick` |
| `Server` | The Tapete friends server said no; `params.code` is the server's code (`clock_skew`, `friend_code_not_found`, `not_friends`, `recipient_inbox_full`, `rate_limited`, `app_outdated`, `maintenance`…), with the server's `params`; the app also uses it for `not_friends` and `bad_encryption_key` found locally | `friends/client.rs`, `friends/sync_now.rs`, `commands/friends.rs` |

Parameter keys used across the app (counted by grep): `detail` (free-form technical detail, most common), `reason` (machine reason such as `card_does_not_fit`, `invalid_settings`, `too_large`, `corrupt`), `status` (HTTP status), `blob`, `url`, `file`, `deck`, `card`, `token`, plus pack-loading keys (`style`, `slot`, `missing`, `color`, `version`). **Gotcha:** most sentences in `src/lib/errors.ts` contain no `{placeholders}`, so these params are usually not shown to the user; they are for logs, tests and future texts. The exception is `status` in the `Network` `refused` and `status` sentences.

### `tapete-core` errors and conversion

`tapete-core` does not know `AppError`. Each module has a `thiserror` enum and the app converts with `From`:

| Core error | Defined in | Converted in | Becomes |
|---|---|---|---|
| `LayoutError` (`CardDoesNotFit`, `InvalidSettings`) | `tapete-core/src/layout/mod.rs` | `src-tauri/src/error.rs` | `InvalidInput` + `reason` |
| `ImagingError` (`Unsupported`, `Corrupt`, `TooLarge`, `Encode`) | `tapete-core/src/imaging/mod.rs` | `src-tauri/src/render.rs` | `Unsupported`; `Image` + `reason=too_large`; `Image` + `detail` |
| `ProbeError` (`Unsupported`, `Corrupt`) | `tapete-core/src/imaging/probe.rs` | `src-tauri/src/store/blobs.rs` | `Unsupported`; `Image` + `reason=corrupt` |
| `PdfError` (`Geometry`, `Image`, `Write`, `Cancelled`) | `tapete-core/src/pdf/mod.rs` | `src-tauri/src/commands/export.rs` | `Cancelled`; otherwise `Pdf` + `detail` |
| `PackError` | `tapete-core/src/design/pack.rs` | `src-tauri/src/design/resources.rs` → `pack_error` | pack keys (`missing`, `style`, `slot`, `color`, `version`) |
| `DesignError` | `tapete-core/src/design/mod.rs` | designer app layer | **Inferred:** mapped at call sites with `map_err` (not read in full) |
| `LineError` | `tapete-core/src/decklist/mod.rs` | not an error type at the bridge | Serialized inside `ParsedLine`; the screen shows a text per variant |

Also in the app crate: `From<std::io::Error>` (`Io`) and `From<rusqlite::Error>` (`Db`) in `error.rs`; the updater maps `tauri_plugin_updater::Error` in `updater.rs` → `error()`.

Both crates deny `unwrap()`/`expect()` outside tests (`#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]`), so failures must flow into these types.

### Translation in the UI

`src/lib/errors.ts`:

- `TEXTS: Record<ErrorCode, string>` has one English source sentence per code, wrapped in `markForTranslation(...)` so the i18n tooling (`pnpm i18n`) sees it; the other languages come from `src/i18n/<code>/`. The `Record<ErrorCode, …>` type makes the compiler fail if Rust adds a code the screen does not cover (after `pnpm bindings`).
- `isAppError(e)`: object whose `code` is a key of `TEXTS`. Rejections from `invoke` are `unknown`, and a plain JS object such as `{ code: "Busy", params: {} }` qualifies, which is how the front end raises `Busy` itself.
- `REASONS: Partial<Record<ErrorCode, Record<string, string>>>`: a sentence of its own for known reasons of a code, looked up by `params.reason` or, failing that, `params.code`. Today `Rejected` has one per `Rejection` variant plus the host's refusals (see below) and `game_is_open`, `no_log`, `unfinished`, `room_changed`, `not_yours`, `no_decks`, `swap` and `replay` (match, game history and replay); `InvalidInput` has the game list reasons (`missing_list`, `list`, `unnamed_list`) and `code`, `deck`, `identity`, plus the friends reasons (`friends_off`, `message_too_long`, `empty`, `no_relay`); `Unsupported` has `version`, `camera`, `camera_permission` and `install_permission` (Android: "Android needs your permission to install the update: its setting has been opened…"); `InvalidInput` also has `deck_code` (the code of "Receive a deck", `TPD1-`, pasted where a game code goes); `Busy` has `game_open` ("A game is open: finish it or leave the table to update.", written for the update but also shown when an online command is refused for the same reason); and `Server` has one per protocol code. Reasons with no entry (`as_other`, `online`, `missing`, `not_a_replay`, `guest`, `no_match`, `match_over`) show the code's general sentence. An unknown reason falls back to the code's general sentence, so a newer engine never shows a raw reason.
- `errorMessage(e, t)`: `AppError` → `t(REASONS[code][reason] ?? TEXTS[code], params)`; `Error` → its message; anything else → `String(e)`.
- `useLang().message(e)` (`src/components/language-provider.tsx`) is `errorMessage` bound to the active `t`. Screens call `message(e)` in `catch` blocks and show it in a toast or inline.

Guarded by `src/lib/__tests__/errors.test.ts` and the Rust test `error_travels_as_code_and_data` in `error.rs`.

### Errors inside jobs

A job command never rejects for work failures; its `done` event carries `error: AppError | null` next to `result`. The front end checks `d.error` and treats `Cancelled` as a quiet outcome (`src/features/decklist/actions.ts` → `resolveDecklist` returns `null`; `src/features/export/actions.ts` → `exportTo` announces "Export cancelled").

### Online play reasons

The texts of `src/lib/errors.ts::REASONS` also cover online play: `Network` with `reason` `no_reply` or `disconnected`; `NotFound` `no_room`; `InvalidInput` `code` (a direct code that does not parse), `deck` and `identity` (an imported file that is not an identity); `Rejected` from the host (`code`, `version`, `full`, `started`, `no_deck`, `too_fast`, `spectator`, `no_game`, `kicked`, `not_host`, besides the engine's reasons; a refusal of an action sent later reaches a guest as `TableMessage::Rejection`, not as the error of `table_action`); and every code of the friends server under `Server`. `online` and `as_other` (looking or acting as another player online) have no sentence of their own. Network notices go as events (`net://notice`), not errors. See [Online Play](Online-Play).

Plain HTTP failures (Scryfall, Archidekt, external sources, downloads) build their `Network` error with `crate::error::network_error(reqwest::Error)` or `crate::error::http_status_error(StatusCode)`, never by hand, so the screen can tell them apart: `connection` (could not connect: check the connection, firewall or antivirus), `timeout` (timed out), `response` (an answer the app does not understand), `refused` (401/403, shown with `{status}`: usually a VPN, a proxy or a blocked network) and `status` (any other error status, with `{status}`). Both functions also write a `warn` line to `tapete.log` with the host and the full chain of causes, which is what to ask for when someone reports a network problem. Network failures that are not HTTP (the iroh connections and mDNS of [Deck Sharing](Deck-Sharing)) use `crate::error::non_http_network_error(reason, Option<&dyn Error>)` instead: the same `Network` with `reason`, and with an underlying error the same chain of causes in the log and in `detail`; without one (a timeout, a rejection from the other side) only the reason is logged. The code stays `Network`, so retries and `matches!(e.code, ErrorCode::Network | …)` keep working. See [Scryfall Integration](Scryfall-Integration).

## ts-rs bindings

Shared types derive `TS` and carry `#[ts(export)]`; some also `#[serde(rename_all = "camelCase")]`. There are 337 generated files in `src/bindings/` (do not edit; the header says so).

- `pnpm bindings` runs `cargo test --manifest-path src-tauri/Cargo.toml --workspace export_bindings`. ts-rs generates one `export_bindings_<Type>` test per exported type, and running the tests writes the files.
- The output directory is set by `.cargo/config.toml` at the **repo root**: `TS_RS_EXPORT_DIR = { value = "src/bindings", relative = true }`. It must live at the root, not in `src-tauri/.cargo/`, because Cargo reads config from the directory it is launched in, and the pnpm scripts launch from the root.
- `u64`/`i64` fields use `#[ts(type = "number")]` (e.g. `ExportResult.bytes`, `SaveResult.updatedAt`) to avoid `bigint`.
- Doc comments on Rust types are copied into the `.ts` files (see `AppError.ts`).
- `ErrorCode` is a string union; `AppError.params` is `{ [key in string]: string }`.
- CI runs `pnpm check` (which includes `tsc --noEmit`), so a stale binding that no longer matches `Commands` fails the build. See [Testing and CI](Testing-and-CI).

## Long jobs and progress events

### Rust side

`src-tauri/src/jobs.rs` → `Jobs` (field `AppState.jobs`):

| Method | Behaviour |
|---|---|
| `register()` | Allocates the next `u32` id (atomic counter) and an `Arc<AtomicBool>` cancel flag; returns both. |
| `cancel(id)` | Sets the flag; `false` if the job is already gone. |
| `unregister(id)` | Removes the job; the job calls it when done. |

Separately, `AppState::start_job()` returns a `RunningJob` guard (RAII, counter `running_jobs`); `AppState::is_busy()` is true while any guard lives. It is used so blob GC and updater installs never run under a long job. Guards are held by `resolve_decklist`, `export_pdf`, `identify_batch`, `design_drafts_for_deck`, `design_complete_lang`, `design_export_png`, `names_index_download`, `card_fetch`, `card_fetch_external`, `deck_tokens_detect`, `table_start`, `table_resume`, `net_join`, `net_rejoin`, `net_start`, `net_deck` (grep for `.start_job()`). `is_busy()` is also true while a game is open on the table (`AppState::has_game()`), because an update would restart the app in the middle of it.

Canonical job command shape (from `resolve_decklist` and `export_pdf`):

1. `let (job_id, cancelled) = state.jobs.register();`
2. Spawn (`tauri::async_runtime::spawn` or `spawn_blocking`), hold `let _job_guard = state.start_job();`
3. Run, calling `app.emit("<name>://progress", XProgressEvent { job_id, … })`, checking `cancelled.load(...)` between steps and returning `Cancelled`.
4. `state.jobs.unregister(job_id)`, then `app.emit("<name>://done", XDoneEvent { job_id, result, error })`.
5. Return `job_id` immediately.

Cancellation is cooperative: nothing is killed; the worker checks the flag. Both `job_cancel` and `export_cancel` call `jobs.cancel`.

### Events

| Event | Payload (`src/bindings/`) | Emitted by | Listened by |
|---|---|---|---|
| `resolve://progress` / `resolve://done` | `ResolveProgressEvent { jobId, progress }` / `ResolveDoneEvent { jobId, result, error }` | `resolve_decklist` | `features/decklist/actions.ts` via `runJob` |
| `export://progress` / `export://done` | `ExportProgressEvent { jobId, phase (prepare/compose/write), done, total }` / `ExportDoneEvent` | `export_pdf` | `features/export/actions.ts` |
| `identify://progress` / `identify://done` | `IdentifyProgressEvent { jobId, done, total, blob, … }` / `IdentifyDoneEvent { jobId, error }` | `identify_batch` | `features/variants/batch-link.tsx` |
| `design://progress` / `design://done` | `DesignProgressEvent { jobId, done, total, … }` / `DesignDoneEvent { jobId, error }` | `design_drafts_for_deck` (`design/batch.rs`) | `features/design/batch-dialog.tsx` |
| `designlang://progress` / `designlang://done` | The same `DesignProgressEvent` (with the finished `card`) / `DesignDoneEvent` | `design_complete_lang` (`design/language.rs`) | `features/design/renumber.ts` (`useJob` kind `language`) |
| `designpng://progress` / `designpng://done` | `DesignPngProgressEvent`, `DesignPngDoneEvent` | `design_export_png` (`design/png.rs`) | `features/design/png-dialog.tsx` |
| `table://progress` / `table://done` | `TableProgressEvent { jobId, deck, decks, doneCount, total }` / `TableDoneEvent { jobId, error }` | `table_start`, `table_resume`, `net_join`, `net_rejoin`, `net_start`, `net_deck` | `features/table/connection.ts` (`withProgress`, also called from `features/table/net/net-connection.ts`) |
| `original://progress` | `{ done, total }` | `original_download` | `features/design/original-frames.ts` |
| `packs://progress` | `{ id, done, total }` | `pack_downloadable_download` | `features/design/downloadable-packs.ts` |
| `names://progress` | `{ phase, done, total }` | `names_index_download` | `features/settings/language-names.tsx` |
| `update://progress` | `{ done, total }` | `update_download` | `stores/update-store.ts` |
| `lifecycle://pause` / `lifecycle://resume` | none | `lifecycle.rs` (Android only): the app went to the background / came back | `lib/lifecycle.ts` (saves the deck and the card being designed) / `features/table/net/net-connection.ts` (the online game reconnects) |
| `deck-file://opened` | `string` (a `content://`) | `open_file.rs`, when another app opens a `.tapdeck` with this one | `features/library/open-deck-file.ts` |
| `transfer://receiver`, `transfer://sender`, `transfer://nearby` | `ReceiverState`, `SenderState`, `NearbyDevice[]` | `transfer/` | `features/transfer/state.ts` |
| `transfer://images-progress` / `transfer://images-done` | `ImagesProgress` / `ImagesDone` | `transfer_complete` | `features/transfer/images.ts` |
| `link://incoming` | `IncomingLink` (`join` + code, or `friend` + code) | `deep_link.rs`, when a `tapete://` or `proxybuilder://` link reaches the running app | `features/friends/links.ts` (`useIncomingLinks`) |
| `tray://view` | `TrayView` (`table`, `library`, `deck`, `design`, `search`) | `tray.rs`, a tab chosen in the tray menu | `features/shell/tray-menu.tsx` (goes to it) |
| `tray://exit` | none | `tray.rs`, "Exit Tapete" in the tray menu | `features/shell/confirm-close.tsx` (saves, asks if needed and closes) |
| `friends://state` | `FriendsState` (the whole friends state) | `friends/sync_now.rs::publish` after each sync, and after `friends_disable` or an identity import | `stores/friends-store.ts` |
| `friends://messages` | `string[]` (keys of the friends who wrote) | `friends/sync_now.rs` when a sync brought new messages | `features/friends/conversation.tsx` (reloads the open conversation) |

`original://`, `packs://`, `names://` and `update://progress` have no job id: they belong to a single awaited command (the `invoke` itself resolves when the download ends), are not cancelable, and are listened to directly with `on()`.

Some events are not in `Events` and are listened to with `listen` from `@tauri-apps/api/event`, typed at the call:

| Event | Payload | Emitted by | Listened by |
|---|---|---|---|
| `net://notice` | `NetNotice` | `net/table.rs` (online game notices: room, start, connection, links) | `features/table/net/net-connection.ts` |
| `table://originals` | `TableOriginal` (one per card) | `table_originals` (`commands/table.rs`) | `features/table/originals.ts` |

### Channels: the game table

The game table does not use events for its state: `table_subscribe` receives a `tauri::ipc::Channel<TableMessage>` created on the screen (`new Channel()` in `src/features/table/connection.ts`, typed `Channel<TableMessage>` in `Commands`). A channel belongs to one subscriber and delivers in order, which a stream of patches needs (a lost or reordered patch would desynchronise the view). The session keeps it and sends `view { view, log, isNew }` (with the last 500 events that still count, `Log::in_effect()`, `LOG_IN_VIEW` in `table/session.rs`), `patch { patch, event }`, `closed`, or, online, `rejection { reason }` when the host did not accept an intention of this screen (it arrives later, not as the answer of `table_action`); a patch whose version does not follow makes the screen ask `table_view`. Subscribing again (after switching tabs) replaces the channel and starts with a full view. A spectator, who has no session of their own, subscribes to the view it watches (`AppState.spectator`, `net/spectator.rs`). See [Game Table](Game-Table).

### Front end: `runJob`

`src/lib/jobs.ts`:

```ts
runJob(progressEvent, doneEvent, launch: () => Promise<number>, onProgress)
  : Promise<{ jobId: number; fin: Promise<DoneEvent> }>
```

Invariants:

1. **Listen before launching.** A short job may finish before `invoke` returns the id; its final event would be lost. So `on(progress)` and `on(final)` are registered first.
2. Events that arrive before the id is known are buffered (`pendingProgress`, `pendingDone`) and replayed after the id arrives; later events are filtered by `jobId`.
3. `fin` resolves with the done payload (even when it carries an error); both listeners are removed when it does. If `launch()` throws, listeners are removed and the error is rethrown.

Tested in `src/lib/__tests__/jobs.test.ts`.

### `job-store` and the one-at-a-time rule

`src/stores/job-store.ts` → `useJob` holds the running resolve, export, design-language job or game table preparation (`JobKind = "resolve" | "export" | "language" | "table"`): `{ kind, jobId, phase, doneCount, total }` with `start`, `setId`, `advance`, `finish`. The footer of the left panel and the export button read it. `resolveDecklist()` and `exportTo()` throw `{ code: "Busy", params: {} }` if `current` is set: **the one-job-at-a-time rule is enforced in the front end** (Rust only counts running jobs for `is_busy()`; `resolve_decklist` itself does not refuse a second call). `cancelJob()` in `actions.ts` calls `export_cancel` for exports and `job_cancel` otherwise. Designer batch, PNG export and bulk link use `runJob` from their own dialogs without `useJob`.

## File dialogs

Dialogs come from `@tauri-apps/plugin-dialog` (capability `dialog:default`), wrapped only by `src/lib/dialogs.ts`:

| Function | Behaviour |
|---|---|
| `openForImport(options)` | `open()` starting in the last import folder; remembers the folder of the first chosen path. Returns `string[] \| null`. |
| `saveForExport(options, name)` | `save()` starting in the last export folder with the suggested name; remembers the choice. |
| `chooseExportFolder()` | Folder picker for exporting loose images. Not on a phone (`Unsupported`, thrown on the screen): Android has no folder picker. |
| `chooseImagesDestination({ title, name })` | Where to put images that go into per-language folders: a folder on desktop, a ZIP on a phone. |
| `remember(kind, path)` | Fire-and-forget `folder_remember`; also used when files are dragged onto the app. |

On Android the system pickers return a `content://` URI instead of a path, so none of this applies there: nothing is remembered, `defaultPath` is only the proposed name, the filters become MIME types (`mobileOpenFilters`, `mobileSaveFilters`: Android does not know `.tapdeck` or `.ttf`, so an open filter containing an unknown extension is dropped and the person may pick anything, and a save filter with no known type falls back to `application/octet-stream`, with which Android keeps the name as typed) and the asking is `isMobile()` from `src/lib/platform.ts`. The mobile paths are in [Paths and content URIs](#paths-and-content-uris).

Import and export folders are remembered separately by Rust (`commands/folders.rs`, `app_settings` keys `import_folder` and `export_folder`, which migration 0014 renamed from `carpeta_importar` and `carpeta_exportar`) so, for example, exporting a PDF does not move where "import images" opens. `folder_initial` returns the suggested name alone if nothing is stored or the stored folder disappeared; a failing lookup falls back to the plain name. CLAUDE.md requires all file dialogs to go through this module; `src/lib/__tests__/dialogs.test.ts` covers it.

Paths come back to the screen as plain strings (on Android, URIs) and go to Rust commands (`export_pdf`, `deck_export_package`, `font_import`…). Rust re-validates what it opens (`exported_file()` in `export.rs`, `.txt` check in `deck_list_save`), because the WebView is not trusted to name arbitrary files. The capability file grants no `fs` permission at all.

## Paths and content URIs

On desktop the screen hands Rust a path and Rust uses it. On Android a dialog returns a `content://` URI instead: a permission the system gives to that one file, with no folder, often no extension in the URI and sometimes a provider that can only be read as a pipe. The rule is that **every command that reads or writes a file the person chose goes through `src-tauri/src/file_access.rs`**, never `std::fs` on a dialog path, and that on desktop the result is exactly what it was (a path is a path). Format and name come as parameters or from the name Android reports (`DISPLAY_NAME`), never from the URI.

| Function | What it does |
|---|---|
| `is_uri(path)` | `true` for a string that starts with `content://`. |
| `read(app, path, name?)` | Puts the file within `std::fs`'s reach: a path as it is; a URI **copied into the cache** (`app_cache_dir/fichero/<uuid>/`), because the `.tapdeck` is a ZIP and needs `Seek`, which a cloud provider's pipe does not give. The returned `LocalCopy` deletes the folder when dropped. |
| `read_bytes(app, path, cap)` | The whole content; a URI over `cap` bytes is `InvalidInput` with `reason: file_too_big`. |
| `write(app, path, name?, f)` | Gives `f` a local path to write: the real one, or a temporary file in the cache that is then copied to the URI. A URI cannot be renamed, so `write_atomic` (the `.part` then rename) is not available there. |
| `write_bytes`, `copy_to` | Write bytes / copy a local file to a path (in pieces, to a provisional name, then renamed) or to a URI. |
| `temporary(app, name)` | A new empty path in the cache, removed on drop (`LocalCopy::keep` keeps it). Used for exports and for sharing. |
| `for_sharing(app, path)` | Leaves the file where the Android project's `FileProvider` can see it (the cache) and returns the path and the MIME type (`mime_of`); the copy stays until the next sweep. Accepts only a URI or a file already inside the cache (`share_outside` otherwise). |
| `zip_folder`, `zip_list` | Pack files into a ZIP (images, PDFs and ZIPs are stored, the rest deflated). |
| `safe_name`, `destination_name` | A name that can be created in any folder (no separators or control characters, not empty, 120 characters) / the name a write will have, the Android one for a URI. |

Why a copy to the cache and not a streamed read: the importers (`.tapdeck`, ZIP packs, fonts) want a seekable file, and a copy turns the three kinds of source (path, local URI, cloud URI) into one. Why `FileAccess`: the logic runs against the trait `FileAccess { open, name }`, implemented over `tauri-plugin-fs` in the app (`AppAccess`, which opens a URI with `app.fs().open(..)` and gets a real `std::fs::File` from the descriptor the system hands over) and over local files in the tests. `tauri-plugin-fs` is used **only from Rust**: no `fs:` permission is granted to the WebView. The cache folder is swept on use (anything older than 24 hours in `fichero/` goes).

Opening a file from outside (another app, `ACTION_VIEW`) is `src-tauri/src/open_file.rs`: the Android plugin hands over a URI, which is kept (`PENDING`) and announced with `deck-file://opened`; the screen asks `deck_file_pending` once if it was not listening yet. Only `content://` strings of at most 2048 characters count (`is_valid`). Rust does not import anything at that point.

## Adding a command

1. Write `#[tauri::command] pub fn|async fn name(state: State<'_, AppState>, …) -> AppResult<T>` in `src-tauri/src/commands/<area>.rs`; put real logic in a non-command function so tests can call it with an `AppState` built on `tempfile` dirs.
2. Register it in `generate_handler!` in `src-tauri/src/lib.rs`.
3. Add its entry to `Commands` in `src/lib/ipc.ts` (camelCase argument names).
4. Derive `Serialize, TS` with `#[ts(export)]` on any new payload type; run `pnpm bindings`.
5. Return errors as `AppError` with an existing `ErrorCode`; add a code only if the screen needs a distinct sentence (then add its English text to `TEXTS` and its translations to every dictionary).
6. For a long job: follow the five-step shape above, add both events to `Events`, call `runJob` from the screen.
7. Run `pnpm check`, `pnpm check:clippy`, `pnpm test:rust`.

## See also

- [Architecture](Architecture)
- [Rust App Layer](Rust-App-Layer)
- [Frontend Architecture](Frontend-Architecture)
- [State Stores](State-Stores)
- [Internationalization](Internationalization)
- [Export](Export)
- [Scryfall Integration](Scryfall-Integration)
- [Testing and CI](Testing-and-CI)
- [Game Table](Game-Table)
- [Online Play](Online-Play)
- [Friends and Messages](Friends-and-Messages)
- [Mobile](Mobile)
- [Deck Sharing](Deck-Sharing)
- [Releases and Auto Updates](Releases-and-Auto-Updates)
- [The Card Stamp](The-Card-Stamp)
