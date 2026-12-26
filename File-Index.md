# File Index

**English** · [Español](Índice-de-ficheros)

Where each area of the repository lives and which wiki page documents it. File lists are taken from the source tree; for per-file behaviour follow the page link.

## Repository root

| Path | Responsibility | Page |
|---|---|---|
| `package.json`, `pnpm-workspace.yaml` | Scripts, dependencies, pnpm policy | [Development-Setup](Development-Setup) |
| `biome.json`, `knip.json`, `lint-staged.config.mjs`, `.husky/` | Lint, dead-code and commit hooks | [Development-Setup](Development-Setup), [Testing-and-CI](Testing-and-CI) |
| `vite.config.ts`, `vitest.config.ts`, `tsconfig*.json` | Build and test configuration | [Frontend-Architecture](Frontend-Architecture) |
| `.github/workflows/ci.yml`, `release.yml`, `audit.yml` | CI gates, release pipeline and weekly dependency audit | [Testing-and-CI](Testing-and-CI), [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `scripts/` | `check-translations.mjs`, `no-native-title.mjs`, `release.mjs`, `release-notes.mjs`, `release-macos.mjs` (adds macOS to `latest.json`), `retry-macos.mjs` (starts again a run without a machine), `emoji-noto.mjs`, `bundle-icons.mjs` (writes `src/lib/icons/bundled.ts`, `pnpm icons`), `printed-types.mjs` (printed type lines per language), `app-icon.py` (finishes the app icon after `pnpm tauri icon`: Android adaptive foreground and background, removes `icons/ios/`), `generic-back.py` (generic card back), `android-env.sh` (the Android environment, to be sourced), `i18n-add.py` (adds strings to the 15 dictionaries without clashes), `seal-fonts.py` (makes the CJK font subsets of the card stamp with fontTools; re-run when a `ja`/`ko`/`zhs`/`zht` stamp text changes), `no-hover-only.mjs` (`pnpm check:touch`), `__tests__/` (`check-translations.test.mjs`, `release-notes.test.mjs`, `no-hover-only.test.mjs`) | [Testing-and-CI](Testing-and-CI), [Releases-and-Auto-Updates](Releases-and-Auto-Updates), [Frontend-Architecture](Frontend-Architecture) |
| `README.md`, `README.es.md`, `docs/screenshots/` | User-facing presentation and screenshots | [User-Guide](User-Guide) |
| `docs/frame-packs.md` | The frame-pack format | [Frame-Packs](Frame-Packs) |
| `LICENSE` | Full text of the GPL v3 (the project is `GPL-3.0-or-later`) | [License](License) |
| `CLAUDE.md` | Project instructions for the AI assistant | [Conventions](Conventions) |

## Rust: `src-tauri/` (application crate)

| Path | Responsibility | Page |
|---|---|---|
| `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/state.rs` | Startup, command registration, `AppState` | [Rust-App-Layer](Rust-App-Layer) |
| `src-tauri/src/error.rs`, `src-tauri/src/jobs.rs`, `src-tauri/src/logging.rs` | `AppError`, long jobs, logging | [IPC-and-Error-Handling](IPC-and-Error-Handling), [Rust-App-Layer](Rust-App-Layer) |
| `src-tauri/src/protocol.rs`, `src-tauri/src/render.rs` | `tapimg://` protocol, thumbnails and render cache | [Rust-App-Layer](Rust-App-Layer), [Live-Preview](Live-Preview) |
| `src-tauri/src/commands/` (`card_image`, `cards`, `decklist`, `design`, `export`, `file_access`, `folders`, `friends`, `icons`, `identify`, `layout`, `library`, `net`, `own_cards`, `recognize`, `search`, `sources`, `stats`, `system`, `table`, `themes`, `transfer`, `updater`) | Tauri commands by area | [IPC-and-Error-Handling](IPC-and-Error-Handling) |
| `src-tauri/src/store/` (`db`, `decks`, `blobs`, `collections`, `tags`, `game_lists`, `games`, `lineage`, `friends`, `combos`, `missing_cards`, `presets`, `settings`, `migrations/0001…0019`) | SQLite persistence and blob store | [Storage-and-Blobs](Storage-and-Blobs) |
| `src-tauri/src/data_folders.rs` | The names of the folders and files under `app_data_dir`; moves the 4.1 ones | [Storage-and-Blobs](Storage-and-Blobs) |
| `src-tauri/src/compat_4_1.rs`, `src-tauri/tests/compat-4.1/` | Tests that an installation of 4.1.1 keeps everything and what it sends is still read | [Testing-and-CI](Testing-and-CI) |
| `src-tauri/src/app_icon.rs`, `app_icon/{win,mac}.rs` | The app icon in the theme colour (window, Linux theme and launchers, Windows shortcuts, macOS Dock and bundle) | [Settings-and-Shell](Settings-and-Shell) |
| `src-tauri/src/package.rs` | `.tapdeck` import/export (with game lists) | [Deck-Package-Format](Deck-Package-Format) |
| `src-tauri/src/package_layout.rs` | The folder and name of each image inside the `.tapdeck` | [Deck-Package-Format](Deck-Package-Format) |
| `src-tauri/linux/proxy-builder` | The script the Linux packages leave under the program's earlier name | [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `src-tauri/src/optimize.rs` | Optimizing deck images in place (and the dialog `src/features/library/free-space-dialog.tsx`) | [Storage-and-Blobs](Storage-and-Blobs) |
| `src-tauri/src/library.rs` | Offline deck details for the library | [Deck-Library](Deck-Library) |
| `src-tauri/src/scryfall/` (`client`, `rate`, `cache`, `models`, `resolve`, `search_cache`, `tokens`, `auto_tokens`, `names`, `price_basis`, `price_queue`, `bracket_lists`) | Scryfall client and resolution; `price_basis`: prices on the cheapest or most expensive playable printing; `price_queue`: the background worker that asks for them; `bracket_lists`: the weekly lists of the Commander brackets | [Scryfall-Integration](Scryfall-Integration), [Statistics](Statistics) |
| `src-tauri/src/archidekt.rs` | Archidekt deck import | [Decklist-Parsing](Decklist-Parsing) |
| `src-tauri/src/sources/` (`mod`, `cockatrice`, `mtgio`, `mtgjson`) | Allow-listed external sources | [External-Sources](External-Sources) |
| `src-tauri/src/ocr.rs`, `src-tauri/src/originals.rs`, `src-tauri/src/commands/identify.rs` | OCR and original-name identification | [Card-Identification-and-OCR](Card-Identification-and-OCR) |
| `src-tauri/src/recognize/` (`mod`, `printing`, `live`), `src-tauri/src/commands/recognize.rs` | Identify a real card from a photo: pipeline, printing by footer or illustration, the live scanner and its JNI entry points | [Identify-From-a-Photo](Identify-From-a-Photo) |
| `src-tauri/src/design/` (`draft`, `resources`, `paint`, `preview`, `art`, `batch`, `png`, `translation`, `clipboard`, `original`, `downloadable_packs`, `free_fonts`, `language`, `cjk_fonts`, `own_cards`) | Designer application side (`language`: complete a design language in a deck; `cjk_fonts`: download the Japanese, Korean and Chinese fonts) | [Designer-App-Layer](Designer-App-Layer), [Frame-Packs](Frame-Packs) |
| `src-tauri/src/themes.rs` | tweakcn theme install | [Themes-and-Skins](Themes-and-Skins) |
| `src-tauri/src/icons.rs`, `src-tauri/src/commands/icons.rs` | Iconify client for the icon picker: catalogue, search, icon data, chosen icons kept offline, SVG sanitising | [Icons](Icons) |
| `src-tauri/src/updater.rs` | In-app updater (desktop installers and the Android APK, feature `local-update` for tests) | [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `src-tauri/src/tls.rs` | The TLS of each platform; the only place that builds an HTTP client or verifier | [Rust-App-Layer](Rust-App-Layer) |
| `src-tauri/src/lifecycle.rs` | Android lifecycle: save when the app goes to the background, reconnect when it comes back; on desktop, the watchdog that closes the app if the screen does not answer the close | [Rust-App-Layer](Rust-App-Layer), [Mobile](Mobile) |
| `src-tauri/src/tray.rs` | The system tray: icon, menu, hiding and showing the window (desktop) | [Settings-and-Shell](Settings-and-Shell) |
| `src-tauri/src/webkit_env.rs` | WebKitGTK's environment before it starts: with the NVIDIA driver, Skia paints on the CPU (the freezes of the web view) | [Rust-App-Layer](Rust-App-Layer) |
| `src-tauri/src/android.rs` and `src-tauri/plugins/android-extra/` (`src/lib.rs`, `src/mobile.rs`, `android/` with the Kotlin `AndroidExtraPlugin`, `permissions/`) | The contract with the own Android plugin: share, install an APK, screen on and full screen, multicast lock, name of a `content://`, files opened from outside, the camera of «Identify from a photo» (`CardScanner`, `NativeBridge`). Only Rust calls it | [Rust-App-Layer](Rust-App-Layer), [Mobile](Mobile) |
| `src-tauri/src/file_access.rs`, `src-tauri/src/open_file.rs`, `src-tauri/src/commands/file_access.rs` | Chosen files as paths or `content://`, ZIPs, sharing; a `.tapdeck` opened from another app | [IPC-and-Error-Handling](IPC-and-Error-Handling), [Export](Export), [Mobile](Mobile) |
| `src-tauri/src/transfer/` (`mod`, `discover`, `receive`, `send`, `images`, `protocol`, `types`, `extra_tests`), `src-tauri/src/commands/transfer.rs`, `src-tauri/src/store/lineage.rs` and `src-tauri/crates/tapete-core/src/share.rs` | Moving decks between devices over the shared iroh node: nearby devices, codes and QR, the offer, the transfer, deck lineage and "without proxies" decks | [Deck-Sharing](Deck-Sharing) |
| `src-tauri/src/deep_link.rs` | Incoming `tapete://` and `proxybuilder://` links (`unirse/<code>`, `amigo/<code>`; `SCHEMES` the ones accepted; deep link, single instance) and the shareable web links (`deep_link_invitation`, `deep_link_friend`) | [Online-Play](Online-Play) |
| `src-tauri/src/table/` (`session`, `setup`, `combat_text`, `linked_text`, `images`, `saved_game`, `history`, `replay`, `playmat`, `dice`, `matches`, `originals`, `unidentified`, `sample`) and `src-tauri/src/commands/table.rs` | Game table session around the `table_engine` crate, deck and image preparation, saved game, history of finished games, replay, mat, look of the dice, `table_*`, `deck_games`, `all_games`, `game_delete` and `replay_*` commands | [Game-Table](Game-Table) |
| `src-tauri/src/net/` (`profile`, `identity`, `node`, `protocol`, `code`, `colors`, `host`, `guest`, `spectator`, `images`, `latency`, `succession`, `rejoin`, `table`, `extra_tests`, `process_tests`, `fixtures/`) and `src-tauri/src/commands/net.rs` | Online play: debug profiles, identity, iroh node, game protocol, direct code, host, guest, spectator, images over the network, `net_*` commands | [Online-Play](Online-Play) |
| `src-tauri/src/friends/` (`signature`, `encryption`, `client`, `sync_now`, `live`, `presence`, `notifications`, `background`, `server_tests`, `vectors/`), `src-tauri/src/store/friends.rs` and `src-tauri/src/commands/friends.rs` | Friends and messages with the Tapete server: signed requests, the derived encryption key, encrypted messages, the sync loop, the status friends see, notifications, `friends_*` commands; `vectors/` must match the server's copy | [Friends-and-Messages](Friends-and-Messages) |
| `src-tauri/src/combos/` (`mod`, `client`, `queue`) | The combos of the decks: asking our server or Commander Spellbook, and the background queue | [Commander-Bracket-and-Combos](Commander-Bracket-and-Combos) |
| `src-tauri/tauri.conf.json`, `src-tauri/tauri.android.conf.json`, `src-tauri/capabilities/` (`default`, `desktop`, `mobile`), `src-tauri/build.rs` | Tauri configuration (the Android file is a merge patch) | [Rust-App-Layer](Rust-App-Layer) |
| `src-tauri/windows/hooks.nsh` | NSIS installer hooks: `NSIS_HOOK_PREINSTALL` silently uninstalls an old "Proxy Builder" install before Tapete goes in, and `NSIS_HOOK_POSTINSTALL` corrects the pinned taskbar button | [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `src-tauri/icons/` (`logo.svg`, `logo-foreground.svg`, the PNG/ICO/ICNS made by `tauri icon`) | The app icon: SVG sources (whole icon and Android adaptive foreground) and the generated sizes | [Development-Setup](Development-Setup) |
| `src-tauri/gen/android/` | The Android (Gradle) project, versioned: manifest with the `proxybuilder://`, `tapete://` and `.tapdeck` intent filters, `FileProvider` paths, `app/build.gradle.kts` with the release signing; the signing key and `keystore.properties` are never in the repository | [Mobile](Mobile), [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `src-tauri/assets/` (`free-fonts.json`, `downloadable-packs.json`, `cjk-fonts.json`, `generic-back.png`) | Pinned catalogues (free fonts, downloadable packs, Noto Sans JP/KR/SC/TC) and the generic card back | [Frame-Packs](Frame-Packs), [Designer-App-Layer](Designer-App-Layer) |

## Rust: `src-tauri/crates/tapete-core/` (pure engine)

| Path | Responsibility | Page |
|---|---|---|
| `src-tauri/crates/tapete-core/src/model.rs` | Deck model and `counted` rule | [Deck-Model](Deck-Model) |
| `src-tauri/crates/tapete-core/src/paper.rs`, `src-tauri/crates/tapete-core/src/units.rs` | Paper sizes and unit conversions | [Layout-Engine](Layout-Engine) |
| `src-tauri/crates/tapete-core/src/layout/` (`plan`, `grid`, `arrange`) | `PagePlan` | [Layout-Engine](Layout-Engine) |
| `src-tauri/crates/tapete-core/src/imaging/` (`frame`, `bleed`, `corners`, `edges`, `adjust`, `blur`, `compact`, `decode`, `encode`, `probe`, `pipeline`, `halves`) | Image processing | [Imaging-and-PDF](Imaging-and-PDF) |
| `src-tauri/crates/tapete-core/src/pdf/` (`compose`, `estimate`, `calibration`, `seal`) | PDF generation (`seal`: the card stamp as vector text and the sheet-margin line) | [Imaging-and-PDF](Imaging-and-PDF), [Export](Export), [The-Card-Stamp](The-Card-Stamp) |
| `src-tauri/crates/tapete-core/src/photo/` (`detect`, `rectify`, `signature`) | A real card in a photo: its corners, straightening it, the illustration fingerprint | [Identify-From-a-Photo](Identify-From-a-Photo) |
| `src-tauri/crates/tapete-core/src/share.rs`, `icon.rs` | Decks without proxies; the app icon painted in given colours | [Deck-Sharing](Deck-Sharing), [Settings-and-Shell](Settings-and-Shell) |
| `src-tauri/crates/tapete-core/src/seal.rs` | The Tapete card stamp: texts, fonts, glyph layout (`text_line`), box (`rect`), placement (`SPOTS`, `place`, `placements`), painting (`paint`), language (`card_language`) | [The-Card-Stamp](The-Card-Stamp) |
| `src-tauri/crates/tapete-core/assets/seal/` (`texts.json`, `seal-ja.ttf`, `seal-ko.ttf`, `seal-zhs.ttf`, `seal-zht.ttf`, `Noto-CJK-LICENSE.txt`) | Stamp texts in the 15 languages (card and sheet line) and the Noto CJK subsets at weight 600 | [The-Card-Stamp](The-Card-Stamp) |
| `src-tauri/crates/tapete-core/src/decklist/` (`mod`, `export_list`) | List parser and exporter | [Decklist-Parsing](Decklist-Parsing) |
| `src-tauri/crates/tapete-core/src/stats/` (`mod`, `roles`, `mana`, `probability`) | Statistics | [Statistics](Statistics), [Commander-Bracket-and-Combos](Commander-Bracket-and-Combos) |
| `src-tauri/crates/tapete-core/src/design/` (`model`, `effective`, `pack`, `pack_legacy`, `text`, `paint`, `render`, `compose`, `layout_engine`, `structure`, `bodies`, `symbols`, `fonts`, `emoji`, `draft`, `engine_texts`, `language_types`, `own_card`) | Designer engine (`engine_texts`: fixed words the engine paints per design language; `language_types`: offline type lines in other languages; `pack_legacy`: reads packs of versions 1 to 3) | [Designer-Engine](Designer-Engine), [Designer-Composition](Designer-Composition), [Frame-Packs](Frame-Packs) |
| `src-tauri/crates/tapete-core/assets/frames/builtin/`, `src-tauri/crates/tapete-core/assets/frames/original/images.json`, `src-tauri/crates/tapete-core/assets/fonts/` | Built-in pack, Original hash manifest, bundled fonts (Spectral, Montserrat, Caladea, and `Noto-COLRv1.ttf` with `Noto-COLRv1-LICENSE.txt` for colour emoji) | [Frame-Packs](Frame-Packs), [Designer-Engine](Designer-Engine) |
| `src-tauri/crates/tapete-core/tests/` (`goldens.rs`, `layouts.rs`, `goldens/`, `common/`, `compatibility/design-2.5.9.json`, `frame_packs.rs`, `packs-v4/`, `compat_4_1.rs`, `compat-4.1/`) | Golden and layout tests, the saved 2.5.9 design, and the 4.1 compatibility tests | [Testing-and-CI](Testing-and-CI), [Designer-Engine](Designer-Engine) |
| `src-tauri/crates/tapete-core/examples/icon.rs` | Renders `logo.svg` and `logo-foreground.svg` to 1024 px PNG with `resvg` for `pnpm tauri icon` | [Development-Setup](Development-Setup) |

## Rust: `src-tauri/crates/table_engine/` (game table engine)

| Path | Responsibility | Page |
|---|---|---|
| `src-tauri/crates/table_engine/src/model.rs`, `format.rs`, `ids.rs`, `error.rs` | The game model (`Game`, `Card`, zones, players), formats and options, ids, `Rejection` | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/setup.rs` | Deck sections for the table and dealing a game (`table_sections`, `list_candidates`, `initialize`) | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/list.rs` | Game lists: `GameList`, `ListCard`, `ListWarning`, `DeckRules`, `check` | [Game-Engine](Game-Engine), [Game-Table](Game-Table) |
| `src-tauri/crates/table_engine/src/action.rs` | The action catalogue (`Action`, `Change`, `Event`, `CATALOG_VERSION`) | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/linked/` (`mod`, `filter`, `amount`, `settle`) | The linked effects: what a card gives and holds while it is there | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/combat/` (`traits`, `effects`, `propose`) and `assets/combat/effects.json` | The combat assistance: the vocabulary of traits and player effects, the catalogue of global effects and the proposal of each combat | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/random.rs` | xoshiro256** randomness | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/resolve.rs`, `apply.rs` | Permissions and randomness; applying events | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/visibility.rs`, `view.rs` | Who sees what; views and patches for the screen | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/log.rs`, `fingerprint.rs` | Event log, undo, redo, replay; game fingerprint | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/summary.rs` | The summary of a game (`summarize`, `GameSummary`, `FieldSpot`): places, rounds and duration counted from the log | [Game-Engine](Game-Engine), [Game-Table](Game-Table) |
| `src-tauri/crates/table_engine/src/legacy.rs` | Reading what 4.1 wrote with its Spanish names | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/death.rs`, `absence.rs`, `matches.rs` | Who is out and why, keeping the hand of an absent player, the best-of scoreboard | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/src/sparring/` (`mod`, `reactions`, `threat`, `cards`) and `src-tauri/crates/table_engine/assets/sparring/cards.json` | The sparring phantom: its data, when and how it reacts, threat weights and its 128 cards | [Game-Engine](Game-Engine) |
| `src-tauri/crates/table_engine/tests/` (`actions.rs`, `property.rs`, `log.rs`, `setup.rs`, `catalog.rs`, `fixtures.rs`, `teams.rs`, `formats.rs`, `turns.rs`, `matches.rs`, `death.rs`, `summary.rs`, `notes.rs`, `protected_battlefield.rs`, `sparring.rs`, `compat_4_1.rs`, `compat-4.1/`, `common/`, `catalogo/v1.json` … `catalogo/v9.json`) | Per-action, property, visibility, undo and compatibility tests; `fixtures.rs` writes the view-and-patches fixture of the screen store test | [Game-Engine](Game-Engine), [Game-Table](Game-Table), [Testing-and-CI](Testing-and-CI) |

## Frontend: `src/`

| Path | Responsibility | Page |
|---|---|---|
| `main.tsx`, `App.tsx` | Entry, providers, window reveal | [Frontend-Architecture](Frontend-Architecture), [Settings-and-Shell](Settings-and-Shell) |
| `bindings/` | Generated TypeScript types (do not edit) | [IPC-and-Error-Handling](IPC-and-Error-Handling) |
| `lib/` (`ipc`, `errors`, `jobs`, `dialogs`, `storage-keys`, `first-update`, `open-dialogs`, `close-guard`, `image-url`, `live-image`, `live-icon`, `deck-ops`, `cards`, `languages`, `by-language`, `themes`, `initial-theme`, `installed-themes`, `stored-prefs`, `app-window`, `mobile-section`, `use-busy`, `icons/bundled` (generated), `SmoothScroll`, `utils`) | Shared helpers (`use-busy`: busy state of slow buttons; `languages`: the table of the 15 languages; `by-language`: `ByLang` beyond `es`/`en`; `stored-prefs`: the preferences 4.1 saved; `close-guard` and `open-dialogs`: what blocks closing the app) | [Frontend-Architecture](Frontend-Architecture), [IPC-and-Error-Handling](IPC-and-Error-Handling) |
| `stores/` (`deck-store`, `plan-store`, `ui-store`, `job-store`, `update-store`, `editing-store`, `table-store`, `chat-store`, `replay-store`, `net-store`, `friends-store`, `icons-store`, `search-store`, `originals-store`, `live-store`, `recognize-store`; `__tests__/fixtures/table-patches.json`) | Screen state | [State-Stores](State-Stores) |
| `lib/` mobile helpers: `form-factor`, `platform`, `back`, `lifecycle`, `keyboard`, `scanner`, `long-press`, `deck-name` and `use-deck-name` (the factory deck name shown in the current language) | Format (desktop, tablet, phone) and touch, "is this a phone?", the Android Back button, saving when the app goes to the background, the on-screen keyboard, the only entry to the QR scanner plugin, long press | [Mobile](Mobile), [Frontend-Architecture](Frontend-Architecture) |
| `components/stacking-toggle-group.tsx` | A group of options in one row if they fit and otherwise in a column | [Frontend-Architecture](Frontend-Architecture) |
| `components/sliding-tabs.tsx`, `lib/tab-slide.ts` | The highlight of the chosen tab that slides from the previous one, and its geometry | [Frontend-Architecture](Frontend-Architecture) |
| `components/` touch pieces: `top-bar`, `menu-sheet`, `menu-toggle`, `sheet`, `adaptive-dialog`, `touch-help`, `tap-help`, `with-help`, `section-list`, `touch-labels`, `long-press`, `resize-handle` | The phone's top bar and menu sheet (`TopBar`, `MenuSheet` and its rows), sheets, dialogs that go full screen on a phone, tooltips that open on tap, sectioned lists, names of icon buttons on long press, resize handles | [Mobile](Mobile), [Frontend-Architecture](Frontend-Architecture) |
| `features/transfer/` | Send and receive decks: the dialog, nearby devices, code and QR, the offer, the image catch-up | [Deck-Sharing](Deck-Sharing) |
| `components/`, `components/ui/` | Shared and base components (including `language-picker.tsx`, `emoji.tsx`, `icon.tsx`, `logo.tsx` (the app logo in the header, brand colours independent of the theme), `icon-picker.tsx`, `contextual-content.tsx`, `load-state.tsx`, `confirm.tsx` and `fields.tsx`) | [Frontend-Architecture](Frontend-Architecture), [Settings-and-Shell](Settings-and-Shell) |
| `components/emoji/` (`emoji-button`, `emoji-picker`, `language`, `insert`) | The chats' emoji button: popover or phone sheet, the lazily loaded EmojiMart picker with the app's colours, its language, inserting at the cursor | [Game-Table](Game-Table) |
| `assets/emoji/` | Noto Color Emoji images for the UI, `sources.json`, `LICENSE.md` | [Frontend-Architecture](Frontend-Architecture) |
| `i18n/` (`<code>/` per language, `load.ts`, `translate.ts`, `types.ts`, `GLOSSARY.md`) | Interface dictionaries by language and area (English, the source, adds the plural forms), lazy loading, translation with plurals, translators' glossary | [Internationalization](Internationalization) |
| `themes.css`, `index.css`, `fonts.css` | Theme tokens, global rules, fonts | [Themes-and-Skins](Themes-and-Skins) |
| `features/decklist/` | Left panel | [Decklist-Panel](Decklist-Panel) |
| `features/search/`, `stores/search-store.ts` | The Search screen and the card details | [Card-Search](Card-Search) |
| `features/recognize/`, `stores/recognize-store.ts` | «Identify from a photo»: dialog, live scanner, tray | [Identify-From-a-Photo](Identify-From-a-Photo) |
| `features/variants/` | Add card, printings, linking | [Add-Card-and-Variants](Add-Card-and-Variants), [Card-Identification-and-OCR](Card-Identification-and-OCR) |
| `features/set-browser/` | Set browser | [Set-Browser](Set-Browser) |
| `features/preview/` | Sheets, slots, menu, drag | [Live-Preview](Live-Preview) |
| `features/export/` | Right panel, presets, list export | [Export](Export) |
| `features/stats/` | Statistics dialog | [Statistics](Statistics), [Commander-Bracket-and-Combos](Commander-Bracket-and-Combos) |
| `features/library/` (including `deck-games`, the "Games" tab of the properties) | Deck library screen | [Deck-Library](Deck-Library) |
| `features/own-card/`, `stores/experimental-store.ts` | Experimental decks: the sheet of a card written by hand, cards from nothing, "Are they out yet?" | [Experimental-Cards](Experimental-Cards) |
| `features/card-editor/` | "Edit card" | [Card-Editor-Dialog](Card-Editor-Dialog) |
| `features/design/` | "Design" view | [Designer-UI](Designer-UI) |
| `features/table/` (`lists/` with `choice`, `game-list-dialog`, `game-lists`, `list-prices-dialog`, `use-list-prices` and `store`, `table-screen`, `entry`, `board`, `board-layout`, `board-order`, `hand-order`, `hold-step`, `combat-panel`, `combat-logic`, `combat-names`, `combat-switch`, `linked/` with `logic`, `names`, `operations`, `offers`, `draft`, `effect-dialog`, `filter-fields`, `ability-picker`, `table-effects`, `menu`, `badges`, `marks` and `access`, `diving`, `diving-ui`, `dialogs/combat-effects`, `hand-sort-menu`, `piles`, `turn-control`, `turn-control-logic`, `drag`, `table-card`, `badges`, `pt`, `card-image`, `faces`, `card-changes`, `card-fx`, `card-plane`, `departures`, `preload`, `large-view`, `ghost-life`, `player-marks`, `notes`, `table-notes`, `note-logic`, `targeting`, `arrows`, `arrow-logic`, `mulligan`, `player-life`, `turn-assists`, `table-bar`, `panel-header`, `exit-transition`, `local-game`, `local-config`, `game-settings`, `room-config`, `viewing`, `boards`, `board-layout-selector`, `mini-board`, `slow-store`, `teams`, `commander-damage`, `active-plane`, `schemes`, `planar`, `matches`, `change-deck-dialog`, `death`, `damage-source`, `death-logic`, `originals`, `live/`, `menus/`, `dialogs/`, `actions`, `operations`, `shortcuts`, `event-texts`, `event-categories`, `log-logic`, `log-panel`, `chat`, `chat-logic`, `event-reactions`, `game-over`, `game-end-logic`, `general-history`, `history-logic`, `replay`, `replay-logic`, `sounds`, `samples`, `audio`, `connection`, `screen`, `fps`, `depth`, `playmat-dialog`, `playmat-look`, `playmat-layers`, `colors`, `counters`, `flip`, `gestures`, `enlarge`, `field-spots`, `library-top`, `seat-buttons`, `privacy`, `share`, `respond`, `top-layer`, `mobile-entry`, `mobile-enlarged-card`, `mobile/` with the seats bar, controls, full-screen hand and life screen) | The "Play" tab: entrance, board, menus, dialogs, shortcuts, side panel with the log and the chat, end summary, replay, sounds | [Game-Table](Game-Table) |
| `features/table/roulette/` (`math`, `state`, `roulette`) and `features/table/turn` | The wheel that shows who goes first, and the turn cues on the table: bar chip, notice and board ring | [Game-Table](Game-Table) |
| `features/table/dice/` (`geometry`, `random`, `physics`, `scene3d`, `css3d`, `flat`, `pieces`, `symbols`, `queue`, `layer`, `appearance`, `level`, `live`, `result`, `textures`, `sounds`) | Dice and coins on the table: the solids, the Rapier physics, the three.js scene, the CSS 3D and 2D levels, the roll queue and its layer, the look of the dice (styles and face backgrounds) and their synthesised sound | [Game-Table](Game-Table) |
| `features/table/sparring/` (`button`, `reaction`, `how-it-works`, `ghost-card`, `ghost-preview`, `texts`) | The sparring on screen: the bar button and panel, the reaction prompt, the explanation and the texts | [Game-Table](Game-Table) |
| `features/table/net/` (`net-dialog`, `net-connection`, `net-status`, `absentees`, `rejoin-net`, `room-choice`, `invite-friends`, `code`, `connection-logic`) | Online by direct code: the "Play online" dialog and lobby, network notices, player chips and the reconnecting notice on the table | [Online-Play](Online-Play) |
| `features/friends/` (`friends-dialog`, `consent`, `friend-list`, `conversation`, `security`, `names`, `my-status`, `presence`, `activity`, `friends-button`, `links`, `last-seen`) | "Friends": consent, my code and QR, add (with camera scan on mobile), requests, conversations with invitations, safety number and reports, leaving; `links` handles incoming `tapete://` links | [Friends-and-Messages](Friends-and-Messages) |
| `features/settings/` (including `table.tsx`, Settings > "Game table", `storage.tsx`, Settings > "Storage", and `about.tsx`, Settings > "About"), `features/shell/` (`app-shell`, `confirm-close`, `tray-menu`, `window-controls`, `save-indicator`, `scroll-per-view`, `use-initial-deck`, `auto-update`, `first-update`, `first-update-run`, and for phones `mobile-bar`, `shell-back`, `table-fullscreen`) | Settings dialog, shell, close guard, updates UI | [Settings-and-Shell](Settings-and-Shell), [Releases-and-Auto-Updates](Releases-and-Auto-Updates) |
| `features/tutorial/` (`steps.ts`, `tutorial.tsx`) | Guided tour of each screen, help button target | [Tutorials](Tutorials) |

## See also

- [Architecture](Architecture)
- [Glossary](Glossary)
- [Documentation](Documentation)
- [Online-Play](Online-Play)
- [Mobile](Mobile)
- [Deck-Sharing](Deck-Sharing)
- [The-Card-Stamp](The-Card-Stamp)
