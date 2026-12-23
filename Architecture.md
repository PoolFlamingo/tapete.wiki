# Architecture

**English** · [Español](Arquitectura)

Tapete is a Tauri 2 app, for desktop and Android: a React/TypeScript front end that only draws screens and holds screen state, an app crate (`tapete`) that owns I/O (SQLite, disk, network, Tauri), and a pure crate (`tapete-core`) that owns every deterministic computation (parsing, page geometry, image processing, PDF, statistics, card-design engine). This page is the whole-system view; each box links to the page that goes deep.

## The three layers

| Layer | Where | Owns | Must not |
|---|---|---|---|
| React front end | `src/` | Rendering, screen state (Zustand stores), i18n, themes | Compute geometry, talk to the network, call `invoke` directly |
| App crate `tapete` (lib `tapete_lib`) | `src-tauri/src/` | Tauri wiring, commands, SQLite library, blob store, Scryfall and other sources, caches, jobs, `tapimg://` protocol, updater | Hold pure logic that could be tested without Tauri |
| Core crate `tapete-core` | `src-tauri/crates/tapete-core/src/` | `model`, `decklist`, `layout`, `imaging`, `pdf`, `stats`, `design` (card designer engine), `paper`, `units` | Know about Tauri, the network, the database, or `AppError` |
| Game engine crate `table_engine` | `src-tauri/crates/table_engine/src/` | The game table: model, action catalogue, deterministic randomness, visibility, undo and replay (see [Game Engine](Game-Engine)) | Same as `tapete-core`, plus any clock or outside randomness |
| Tapete friends server (separate project) | Not in this repository; reached over HTTPS by `src-tauri/src/friends/` | Public keys, friendships, end-to-end encrypted messages and game invitations it cannot read (see [Friends and Messages](Friends-and-Messages)) | Carry or arrange the game: games are P2P between the apps with the direct code (see [Online Play](Online-Play)) |

The Rust crates are members of one Cargo workspace declared in `src-tauri/Cargo.toml` (`members = [".", "crates/tapete-core", "crates/table_engine", "plugins/android-extra"]`). `tapete-core` has its own error enums (`LayoutError`, `ImagingError`, `PdfError`, `ProbeError`, `DesignError`, `PackError`, `LineError`) and the app converts them to `AppError` with `From` impls (see [IPC and Error Handling](IPC-and-Error-Handling)).

```mermaid
flowchart TB
    subgraph WV["WebView (React 19, no network)"]
        UI["features/* (decklist, preview, export, variants, library, disenar, ...)"]
        ST["stores/* (deck-store, plan-store, ui-store, job-store, update-store, editing-store)"]
        IPC["lib/ipc.ts: call() and on()"]
        IMG["lib/image-url.ts: tapimg:// URLs"]
        UI --> ST
        UI --> IPC
        UI --> IMG
    end

    subgraph APP["App crate tapete (src-tauri/src)"]
        LIB["lib.rs: run(), plugins, setup, generate_handler!"]
        CMD["commands/*.rs (237 commands)"]
        PROTO["protocol.rs + render.rs (tapimg://)"]
        STATE["state.rs: AppState"]
        STORE["store/*: Db (SQLite), BlobStore, settings, presets"]
        SCRY["scryfall/*: client, cache, resolve, names"]
        SRC["sources/*: ExternalFetcher allow-list, Cockatrice, MTGJSON, MTG.io"]
        DIS["design/*: designer app layer"]
        MISC["package.rs, ocr.rs, originals.rs, themes.rs, updater.rs, library.rs"]
        LIB --> CMD
        LIB --> PROTO
        CMD --> STATE
        PROTO --> STATE
        STATE --> STORE
        STATE --> SCRY
        STATE --> SRC
        STATE --> DIS
    end

    subgraph CORE["Core crate tapete-core (pure)"]
        MODEL["model, units, paper"]
        DL["decklist"]
        LAY["layout: PagePlan"]
        IM["imaging"]
        PDF["pdf"]
        STA["stats"]
        DSN["design: engine"]
    end

    IPC -- "invoke / events" --> CMD
    IMG -- "GET tapimg://localhost/..." --> PROTO
    CMD --> CORE
    PROTO --> CORE
    SCRY -- HTTPS --> NET1["api.scryfall.com, cards.scryfall.io"]
    SRC -- "HTTPS, allow-list only" --> NET2["Cockatrice, MTGJSON, MTG.io, tweakcn, GitHub"]
    STORE --> DISK1[("app_data_dir")]
    PROTO --> DISK2[("app_cache_dir")]
```

## Architecture rules and their rationale

These come from `CLAUDE.md`; each is an invariant that code review and CI enforce or that the layout of the code depends on.

| Decision | Why | Where it shows |
|---|---|---|
| All heavy work lives in Rust: list parsing, Scryfall, downloads, caches, page geometry, image processing, PDF, statistics. React only draws and holds screen state. | One implementation, testable with `cargo test`, and the WebView never blocks on CPU work or touches the network. | `tapete-core` modules; `src/lib/ipc.ts` as the only bridge |
| One geometry for screen and paper. `PagePlan` (millimetres) is computed once by `tapete_core::layout::plan` and consumed by both the preview and the PDF composer. The screen never recomputes positions. | What you see is what prints. A second layout implementation would drift. | `commands/layout.rs` → `compute_page_plan`; `stores/plan-store.ts` → `usePlan`; `commands/export.rs` → `export_pdf` calls `plan(deck)`; `tapete-core/src/pdf/mod.rs` doc: "does not compute positions, it draws the `PagePlan`" |
| One image pipeline for screen and paper. Thumbnails and PDF images go through the same `render()` with a `RenderSpec`. | Same reason; preview fidelity. | `src-tauri/src/render.rs` → `thumbnail_spec`, `slot_spec`; `tapete-core/src/imaging/pipeline.rs` |
| Deck images live in the blob store (`app_data_dir/blobs/`, addressed by SHA-256), never in the cache. The cache (`app_cache_dir/renders/`) holds only derivatives and can be deleted at will. | Decks depend on their images; the OS may clear caches. `cache_clear` must never lose user data. | `store/blobs.rs` → `BlobStore`; `render.rs` → `AppState::renders_dir`; `commands/library.rs` → `cache_clear` (test asserts `renders` is under `paths.cache` and not under `paths.data`) |
| The preview unmounts images of pages that are not visible (IntersectionObserver whose `root` is the `ScrollArea` viewport). | Only visible cards are rendered by Rust and held by WebKit. The document itself never scrolls, so a document-rooted observer would consider everything visible. | `src/features/preview/visibility.tsx` → `useVisible`, `ScrollRootContext` |
| `tapete-core` is pure: no Tauri, no network, no database. | Fast tests (`cargo test -p tapete-core`), clear boundary. | `tapete-core/src/lib.rs` doc comment; `Cargo.toml` of the crate (no `tauri`, `reqwest`, `rusqlite`) |
| `lib.rs` only boots and registers; each area has `commands/<area>.rs`. | An earlier project's `lib.rs` grew to ~12k lines; the file is kept small on purpose. | `src-tauri/src/lib.rs` (about 200 lines, doc comment says so) |
| Commands return `Result<T, AppError>` (`{ code, params }`); the screen translates with `useLang().message(e)`. Rust never writes prose for the user. | Language can change without Rust changes; one place for texts. | `src-tauri/src/error.rs`; `src/lib/errors.ts` |
| Shared types come from Rust: `#[derive(TS)] #[ts(export)]` and `pnpm bindings` write `src/bindings/`. Never edited by hand. | Front/back type drift is impossible to ship silently. | `.cargo/config.toml` sets `TS_RS_EXPORT_DIR` |
| The screen talks to Rust only through `call()` in `src/lib/ipc.ts`. | The `Commands` interface makes the compiler check command names and argument/return types. | `src/lib/ipc.ts` |
| The WebView never goes to the internet; all network is done by Rust. The one exception is the tweakcn community gallery, shown in an iframe of the themes dialog (`frame-src https://tweakcn.com` in the CSP); the theme itself is still downloaded by Rust. | Single place for rate limiting, allow-lists, redaction, logging; strict CSP. | `tauri.conf.json` CSP (`connect-src` is only `ipc:`); `scryfall/client.rs`; `sources::ExternalFetcher` |
| TLS is configured in one file, `src-tauri/src/tls.rs`: no other file builds an HTTP client, a `rustls` verifier or an iroh certificate setup (a test checks it). | Desktop uses the system verifier; Android embeds Mozilla's roots, because the system one panics there without its Kotlin side. | `tls.rs`, [Rust App Layer](Rust-App-Layer) |
| Every command that reads or writes a file the person chose goes through `src-tauri/src/file_access.rs`, never `std::fs` on a dialog path. | On Android a dialog gives a `content://`, not a path; one door keeps desktop behaviour intact and mobile working. | `file_access.rs`, [IPC and Error Handling](IPC-and-Error-Handling) |
| What only Android does (share, install an APK, screen flags, multicast lock, names of `content://`) lives in an own Kotlin plugin, `src-tauri/plugins/android-extra/`, and is called only from Rust through `android.rs`. | The screen keeps talking to Rust only; on desktop those calls are no-ops or `Unsupported`. | `android.rs`, [Rust App Layer](Rust-App-Layer) |
| One iroh node per installation, for the game and for moving decks. | Two nodes would mean two identities, two sets of relay connections and two accept loops fighting for the same connections; the deck protocol (`tapete/deck/1`) is one more ALPN on the node of the table (`tapete/table/1`). | `net/node.rs`, `transfer/`, [Deck Sharing](Deck-Sharing) |
| Everything outside Scryfall is downloaded through `sources::ExternalFetcher`: closed allow-list of site and path, every redirect re-checked, size caps, images always decoded and re-encoded. | Limits the blast radius of a compromised or changed third-party site. | [External Sources](External-Sources) |
| Changes to the maintainer's tree arrive as uncommitted edits; the cloud workflow never pushes. | Process rule, not code. | See [Conventions](Conventions) and [Testing and CI](Testing-and-CI) |

## The mobile layer

One code base serves desktop, tablet and phone; the phone is not a second app. What differs, and where:

```mermaid
flowchart LR
    subgraph SCREEN["Screen (one React app)"]
        FMT["lib/form-factor.ts: size (desktop, tablet, phone) + touch"]
        COMP["components: Sheet, AdaptiveDialog, touch-help, long-press..."]
        PL["lib/platform.ts: is this a phone?"]
    end
    subgraph RUST["App crate"]
        CMD["commands/*"]
        FI["file_access.rs"]
        AN["android.rs"]
        TLS["tls.rs"]
        CI["lifecycle.rs"]
        PA["transfer/ (shares the iroh node of the table)"]
    end
    KT["plugins/android-extra (Kotlin)"]
    SCREEN -- "call()" --> CMD
    CMD --> FI
    CMD --> AN --> KT
    CI -- "lifecycle://pause / resume" --> SCREEN
```

- **One interface that changes by format**, never separate screens: the hook `useFormFactor()` decides desktop, tablet or phone from the window width in CSS pixels (dp on Android) and from whether the device is touch, and sets attributes on `<html>`; components adapt (full-screen dialogs on a phone, sheets, long press instead of right click). Desktop does not change. See [Mobile](Mobile) and [Frontend Architecture](Frontend-Architecture).
- **Rust still does everything heavy.** A phone runs the same parsing, rendering, PDF and network code; the mobile specifics are only the layer above (file access, lifecycle, TLS, the Kotlin plugin).
- **No "close" on a phone.** Android may freeze or kill the process after the app leaves the screen, so `lifecycle.rs` saves when the app goes to the background and reconnects when it comes back.
- **One node, several protocols.** Playing online and moving decks use the same iroh endpoint, told apart by ALPN; only one accept loop runs at a time, and `transfer::yield_node` hands the node over to whoever is entitled to it.

## Process boundaries

There is one OS process (the Tauri app) with three execution contexts:

1. **Rust main process.** Tauri event loop, plugin handlers, `AppState`. Sync `#[tauri::command]` functions run on the Tauri side; `async` commands run on Tauri's async runtime (tokio). Long work is moved to `tauri::async_runtime::spawn` (network-bound jobs: `resolve_decklist`, `identify_batch`) or `spawn_blocking` (CPU-bound: `export_pdf`). Within a job, rayon thread pools do per-image parallel work (the PDF export builds its own pool of at most 8 threads in `commands/export.rs` → `export_pdf`).
2. **The WebView** (WebKitGTK on Linux, WebView2 on Windows, WKWebView on macOS). Loads `dist/` (or the Vite dev server on port 1520). Its CSP forbids any network except IPC (`connect-src: ipc: http://ipc.localhost`). Images come from the custom `tapimg:` scheme.
3. **Worker threads/pools** inside Rust (rayon, `spawn_blocking`, the `renders` semaphore that bounds concurrent thumbnail renders to the number of cores, `AppState.renders`).

The WebView and Rust communicate through exactly three channels:

| Channel | Direction | Mechanism | Page |
|---|---|---|---|
| Commands | WebView to Rust, request/response | `invoke` wrapped by `call()` | [IPC and Error Handling](IPC-and-Error-Handling) |
| Events | Rust to WebView, fire-and-forget | `app.emit("<job>://progress" \| "<job>://done", payload)` listened by `on()` | [IPC and Error Handling](IPC-and-Error-Handling) |
| Image protocol | WebView to Rust, GET | `tapimg://` (`http://tapimg.localhost/` on Windows), served by `protocol.rs` | [Rust App Layer](Rust-App-Layer) |

## End-to-end flow: paste list, resolve, plan, preview, export

```mermaid
sequenceDiagram
    actor U as User
    participant P as Decklist panel (actions.ts)
    participant IPC as ipc.ts call/on
    participant R as Rust commands
    participant SC as Scryfall client + BlobStore
    participant DS as deck-store
    participant PS as plan-store
    participant PC as tapete-core
    participant PV as Preview (slot-view.tsx)
    participant PR as tapimg protocol

    U->>P: pastes list, presses Load
    P->>IPC: call parse_decklist {text}
    IPC->>R: invoke
    R->>PC: decklist::parse
    PC-->>P: ParsedDecklist
    P->>IPC: runJob(resolve://progress, resolve://done)
    IPC->>R: call resolve_decklist {list, options}
    R-->>P: jobId (immediately)
    R->>SC: /cards/collection batches, language, tokens
    SC->>SC: images to blobs/ (SHA-256)
    R-->>P: event resolve://progress {jobId, progress}
    R-->>P: event resolve://done {jobId, result, error}
    P->>DS: apply(cards)  (history entry, version++)
    DS->>PS: subscribe fires (100 ms debounce)
    PS->>IPC: call compute_page_plan {deck}
    IPC->>R: invoke
    R->>PC: layout::plan(deck)
    PC-->>PS: PagePlan (mm)
    PS-->>PV: pages and slots
    PV->>PV: useVisible(page) true
    PV->>PR: GET tapimg://localhost/r/{blob}/{params}/{width}
    PR->>PC: imaging::pipeline::render (cached in app_cache_dir/renders)
    PR-->>PV: JPEG
    DS->>IPC: call deck_save (800 ms after last change)
    U->>P: Export PDF, picks a path (dialog plugin)
    P->>IPC: runJob(export://progress, export://done)
    IPC->>R: call export_pdf {deck snapshot, path}
    R-->>P: jobId
    R->>PC: layout::plan, render every distinct image (rayon), pdf::compose
    R-->>P: export://progress {phase: prepare / compose / write}
    R-->>P: export://done {jobId, result, error}
```

Key points visible in the diagram:

- `resolve_decklist` and `export_pdf` return a `jobId` at once and finish by event; the front end listens before launching (`src/lib/jobs.ts` → `runJob`) so a fast job cannot finish unseen.
- The export sends the deck snapshot from the store, not the one in SQLite, because autosave may lag by up to 800 ms (`src/features/export/actions.ts` → `exportTo`).
- The preview and the PDF run the same `render()`; the preview asks for a width from `WIDTHS = [146, 244, 488, 672, 745, 1000]`, the PDF asks for the DPI of the chosen quality.

Deeper pages: [Decklist Parsing](Decklist-Parsing), [Scryfall Integration](Scryfall-Integration), [Layout Engine](Layout-Engine), [Live Preview](Live-Preview), [Imaging and PDF](Imaging-and-PDF), [Export](Export).

## Data locations

The app asks Tauri for directories in `lib.rs` setup and stores them in `state::Paths { data, cache }`; the log directory comes from `app_log_dir()`.

| Location | Content | Source | Deletable without data loss? |
|---|---|---|---|
| `app_data_dir/library.db` | SQLite (WAL): `decks`, `deck_cards`, `blobs`, `blob_refs`, `presets`, `app_settings`, `scryfall_cards`, `tags`, `deck_tags`, `deck_game_lists`, `games`, `game_decks`, `game_images`, `deck_lineage` (which tells which decks on different devices are the same one), `friend_messages`, `friend_keys`, `friend_aliases`, `scryfall_price_basis`, `deck_combos`, `deck_dismissed_combos`, `deck_missing_cards`; migrations `0001`–`0019` in `src-tauri/src/store/migrations/` (`0013` renames the tables, columns and stored values that 4.1 wrote in Spanish, and a database from before it is first copied to `library.db.before-v13`; `0014` renames the saved setting keys) | `state.rs` → `AppState::open`, `store/db.rs` → `Db` | No |
| `app_data_dir/blobs/<2 hex>/<sha256>.<ext>` | Every image used by a deck (Scryfall PNGs, uploads, generated, designed) | `store/blobs.rs` → `BlobStore` | No |
| `app_data_dir/fonts/`, `frames/`, `symbols/` | Designer resources: imported fonts, frame packs (including downloaded packs and the "Original" frames), mana symbols | `design/resources.rs` → `DesignResources` | Re-downloadable, but user imports are lost |
| `app_data_dir/cjk-fonts/` | Noto Sans JP/KR/SC/TC (`<code>.ttf`) and their OFL licence, downloaded the first time a deck uses Japanese, Korean or Chinese as design language | `design/cjk_fonts.rs`, read by `design/resources.rs` | Yes (re-downloaded and SHA-256 checked) |
| `app_data_dir/models/` | OCR models, downloaded the first time OCR is used | `ocr.rs` | Yes (re-downloaded) |
| `app_data_dir/themes/` | Installed tweakcn themes (`<id>.json`) and their fonts (`fonts/<hash>.woff2`) | `themes.rs` | Themes uninstalled |
| `app_data_dir/games/current.json.gz`, `games/images/` | The game table's game in progress; copies of the own images that history replays paint | `table/saved_game.rs`, `table/images.rs` ([Game Table](Game-Table)) | The game in progress is lost; history replays lose those images |
| `app_data_dir/icons/chosen.json`; `app_cache_dir/iconos/` | Iconify icons chosen by the user (kept for offline use); the picker's catalogue, renewed weekly | `icons.rs` ([Icons](Icons)) | Cache yes; the chosen ones need the network again |
| `app_cache_dir/fichero/<uuid>/` | Copies of the files the person chose on Android (a `content://` read as a file) and the files written before copying them to their destination or sharing them; swept after a day | `file_access.rs` | Yes |
| `app_cache_dir/actualizacion/` | The Android update package once downloaded | `updater.rs` | Yes |
| `app_cache_dir/renders/` | Thumbnail JPEGs keyed by `RenderSpec::key()`; `t/` search-result thumbnails; `b/` reduced artwork | `render.rs`, `protocol.rs`, `design/preview.rs` | Yes (`cache_clear`) |
| `app_cache_dir/scryfall-card-names.json`, `scryfall-set-codes.json` | Scryfall name and set catalogues, renewed weekly | `scryfall/names.rs` | Yes |
| `app_cache_dir/cockatrice-tokens.xml`; `app_cache_dir/mtgjson/nombres.sqlite` | Token catalogue and the multi-language name index | `sources/cockatrice.rs`, `sources/mtgjson.rs` | Yes |
| `app_log_dir/tapete.log` | One line per Scryfall request (method, host, path, status) | `logging.rs`, `scryfall/client.rs` | Yes |
| Browser storage (`localStorage`) | UI language key `tapete.lang`, other per-viewer conveniences | `src/components/language-provider.tsx` | Yes |

The folders and files under `app_data_dir` were named in Spanish by 4.1; `data_folders.rs` moves them to these names at startup and keeps using the old name while a move has not worked (see [Storage and Blobs](Storage-and-Blobs)). The cache folders kept their names.

Note that the Scryfall card data cache is **not** in `app_cache_dir`: it is the `scryfall_cards` table inside `library.db` (`scryfall/cache.rs`, TTL one week), so statistics and the library work offline. Because `cache_clear` only empties `renders/`, that table survives it.

See [Storage and Blobs](Storage-and-Blobs) for tables and garbage collection.

## Technology stack

Versions are the declared ranges in the manifests; the resolved versions in `src-tauri/Cargo.lock` are given where they matter.

| Area | Technology | Declared | Resolved / note |
|---|---|---|---|
| Shell | Tauri | `tauri = "2"` | 2.12.3 |
| Plugins | `tauri-plugin-dialog`, `-opener`, `-updater`, `-window-state` | `"2"` | 2.8.2, 2.7.1, 2.14.0, 2.5.0 (window-state desktop only) |
| Plugins for the phone | `tauri-plugin-fs` (Rust only, `content://`), `tauri-plugin-barcode-scanner` (QR), the project's own `tauri-plugin-android-extra` (Kotlin) | | `-fs` and `-barcode-scanner` `"2"`; Android needs JDK 21, SDK 37 and NDK 28.2 ([Development Setup](Development-Setup)) |
| Local network | `iroh`, `iroh-mdns-address-lookup`, `qrcode` | | Online play, nearby devices and QR codes ([Online Play](Online-Play), [Deck Sharing](Deck-Sharing)) |
| Types | `ts-rs` | `"12"` | 12.0.1 |
| Database | `rusqlite` with `bundled` SQLite | `"0.40"` | 0.40.2 |
| HTTP | `reqwest` (rustls, no OpenSSL; CI asserts `cargo tree -i openssl` is empty) | `"0.13"` | 0.13.5 |
| Async | `tokio` (`rt`, `sync`, `time`, `macros`) | `"1"` | 1.53.2 |
| Parallelism | `rayon` | `"1.12"` | |
| PDF | `krilla` (`raster-images`, `simple-text`) | `"0.8.2"` | 0.8.2 |
| Images | `image`, `fast_image_resize` (Lanczos3, SIMD) | `0.25.10`, `6.1.0` | |
| Card rendering | `parley` (text), `tiny-skia`, `resvg`, `skrifa` | `0.12`, `0.12`, `0.48`, `0.44` | 0.12.0, 0.12.0, 0.48.1 |
| OCR | `ocrs` + `rten` | `0.13`, `0.26` | 0.13.1, 0.26.0 |
| Packages | `zip` (deflate only) for `.tapdeck` | `"9"` | |
| Logging | `tracing`, `tracing-subscriber` (fmt) | `0.1`, `0.3` | |
| Rust edition / MSRV | 2021, `rust-version = "1.92"` | | |
| Front end | React, React DOM | `^19.1.0` | |
| State | Zustand | `^5.0.15` | |
| UI kit | Radix UI (`radix-ui ^1.5.0`), `lucide-react ^1.17.0` (only in `components/ui/`), `@iconify/utils` + `@iconify/json` (see [Icons](Icons)), `sonner ^2.0.7`, `react-resizable-panels ^4.11.2`, `@dnd-kit/core ^6.3.1`, `emoji-mart 5.6.0` + `@emoji-mart/data 1.2.1` (the chat's emoji picker, see [Game Table](Game-Table)) | | |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`), `tw-animate-css` | `^4.3.0` | |
| Build | Vite `^7.3.6`, TypeScript `~5.8.3` | | |
| Tests / lint | Vitest `^5.0.1` (happy-dom), Biome `2.4.13`, knip `^6.34.0` | | |
| Package manager | pnpm `12.14.0` (`packageManager`), `minimumReleaseAge: 1440` in `pnpm-workspace.yaml` | | |
| Node | `>=22` | | |

## How the pieces map to wiki pages

| Concern | Page |
|---|---|
| Bridge, commands, errors, bindings, jobs | [IPC and Error Handling](IPC-and-Error-Handling) |
| `lib.rs`, `AppState`, `tapimg://`, `render.rs`, capabilities, window, CSP | [Rust App Layer](Rust-App-Layer) |
| `Deck`, `DeckCard`, `PrintSettings` and friends | [Deck Model](Deck-Model) |
| SQLite, blob store, GC | [Storage and Blobs](Storage-and-Blobs) |
| `.tapdeck` files | [Deck Package Format](Deck-Package-Format) |
| Parsing the pasted list | [Decklist Parsing](Decklist-Parsing) |
| Scryfall client, cache, resolve | [Scryfall Integration](Scryfall-Integration) |
| Cockatrice, MTGJSON, MTG.io, `ExternalFetcher` | [External Sources](External-Sources) |
| OCR and linking own cards | [Card Identification and OCR](Card-Identification-and-OCR) |
| `PagePlan` | [Layout Engine](Layout-Engine) |
| Image pipeline and PDF | [Imaging and PDF](Imaging-and-PDF) |
| Export button, presets, calibration | [Export](Export) |
| Preview panes and `tapimg://` URL building | [Live Preview](Live-Preview) |
| Statistics dialog | [Statistics](Statistics) |
| Card designer | [Designer Overview](Designer-Overview), [Designer Engine](Designer-Engine), [Designer Composition](Designer-Composition), [Frame Packs](Frame-Packs), [Designer App Layer](Designer-App-Layer), [Designer UI](Designer-UI) |
| Front end structure, stores, i18n, themes, settings | [Frontend Architecture](Frontend-Architecture), [State Stores](State-Stores), [Internationalization](Internationalization), [Themes and Skins](Themes-and-Skins), [Settings and Shell](Settings-and-Shell) |
| The phone and tablet layouts, Android, touch, lifecycle | [Mobile](Mobile) |
| Moving decks between devices | [Deck Sharing](Deck-Sharing) |
| Feature screens | [Decklist Panel](Decklist-Panel), [Add Card and Variants](Add-Card-and-Variants), [Set Browser](Set-Browser), [Deck Library](Deck-Library), [Card Editor Dialog](Card-Editor-Dialog) |
| Dev setup, CI, releases, conventions | [Development Setup](Development-Setup), [Testing and CI](Testing-and-CI), [Releases and Auto Updates](Releases-and-Auto-Updates), [Conventions](Conventions) |

## Where to start when extending

- **A new backend capability**: put the pure part in `tapete-core` (with its own error enum), the I/O part in the app crate, add `commands/<area>.rs`, register it in `lib.rs`'s `generate_handler!`, add its signature to `Commands` in `src/lib/ipc.ts`, run `pnpm bindings`. Checklist in [IPC and Error Handling](IPC-and-Error-Handling#adding-a-command).
- **A new long job**: allocate with `state.jobs.register()`, hold `state.start_job()` for its duration, emit `<name>://progress` and `<name>://done`, add both to `Events` in `ipc.ts`, launch from the screen with `runJob`.
- **A new image URL shape**: extend `Route` and `parse_route` in `protocol.rs` (with a rejection test) and add a builder in `src/lib/image-url.ts`.

## See also

- [Documentation](Documentation)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Rust App Layer](Rust-App-Layer)
- [Frontend Architecture](Frontend-Architecture)
- [Conventions](Conventions)
- [Glossary](Glossary)
- [File Index](File-Index)
- [Online Play](Online-Play)
- [Friends and Messages](Friends-and-Messages)
- [Mobile](Mobile)
- [Deck Sharing](Deck-Sharing)
