# Conventions

**English** · [Español](Convenciones)

The rules the codebase follows, each with its reason, and how a typical change travels from Rust to the screen. Most rules are enforced by a gate (Biome, clippy, `scripts/*.mjs`, tests); the rest are review conventions marked with the hard-rule emoji convention in source comments.

Where a rule is enforced by tooling, the tool is named so you can see exactly what it will reject. See [Testing and CI](Testing-and-CI) for the gates and [Development Setup](Development-Setup) for how to run them.

## Architecture rules

| Rule | Why | Enforced by |
|---|---|---|
| **Everything heavy lives in Rust**: list parsing, Scryfall, downloads, cache, page geometry, image processing, PDF, statistics. React only draws and keeps screen state. | One implementation, native speed on all cores, deterministic output, and a webview that never touches the network. | Review; the CSP in `src-tauri/tauri.conf.json` allows `connect-src` only to `ipc:`; the capability file has no `fs` permission |
| **One geometry for screen and paper.** `PagePlan` (millimetres) is computed by `tapete-core::layout` and consumed by both the preview and the PDF. The screen never recomputes positions. | What you see must be what prints. A second geometry in TypeScript would drift. | Review; the plan is fetched by `compute_page_plan` into `src/stores/plan-store.ts` |
| **Deck images live in the blob store** (`app_data_dir/blobs/`, addressed by SHA-256), not in the cache. The cache (`app_cache_dir/renders/`) holds only derivatives and can be deleted at any time. | Decks depend on their images; a cache clear must never break a deck. | `BlobStore::gc` (`src-tauri/src/store/blobs.rs`); test `clearing_cache_keeps_deck_images` in `src-tauri/src/commands/library.rs` |
| **The preview unmounts images of pages that are not visible** (IntersectionObserver whose `root` is the viewport of the shared `ScrollArea`). | Decks of hundreds of cards would otherwise hold hundreds of decoded images. | Review; see [Live Preview](Live-Preview) |
| **`tapete-core` is pure**: no Tauri, no network, no database; it has its own error types and the app converts them to `AppError`. | Fast tests (`cargo test -p tapete-core` in seconds), reuse, and a hard boundary against side effects. | `src-tauri/crates/tapete-core/Cargo.toml` simply has no such dependencies |
| **`src-tauri/src/lib.rs` only boots and registers commands**; each area has `src-tauri/src/commands/<area>.rs`. It must not grow. | A previous sibling project's `lib.rs` reached ~12k lines. | Review |
| **Errors are codes, never prose.** Commands return `Result<T, AppError>` (`{ code, params }`); the screen translates with `useLang().message(e)`. Rust never writes user-facing text. | The UI can be in any of its languages; one place (`src/lib/errors.ts`) owns the wording. | Type system: `AppError`/`ErrorCode` in `src-tauri/src/error.rs`; see [IPC and Error Handling](IPC-and-Error-Handling) |
| **Shared types come from Rust**: `#[derive(TS)] #[ts(export)]`, then `pnpm bindings` writes `src/bindings/`. Never hand-edit those files. | A single source of truth for the wire format. | `.cargo/config.toml` (`TS_RS_EXPORT_DIR`); Biome and Knip ignore the folder |
| **The screen talks to Rust only through `src/lib/ipc.ts`** (`call()` and `on()`), never a bare `invoke`. | The `Commands` interface makes the compiler check command names and types. | Review; only `ipc.ts` imports `invoke` |
| **The web view never goes to the internet.** All network is Rust. The one exception is the tweakcn community gallery, shown in an iframe of the themes dialog (`frame-src https://tweakcn.com` in the CSP); the theme itself is still downloaded by Rust. All external downloads go through `sources::ExternalFetcher` (closed host+path allow-list, redirects re-checked, size cap, images always decoded and re-encoded). | Security and privacy; the CSP forbids it anyway. Decoding/re-encoding strips anything hostile from third-party files. | CSP; `src-tauri/src/sources/` (see [External Sources](External-Sources)) |
| **File dialogs only through `src/lib/dialogs.ts`** (`openForImport`, `saveForExport`). | They remember the last import and export folders separately (stored in Rust: `commands/folders.rs`, `app_settings`). | Review |
| **Long jobs follow one pattern** (below). | The UI can show progress, cancel, and block conflicting actions. | `src-tauri/src/jobs.rs`, `src/lib/jobs.ts` |
| **Image framing stretches** to the exact slot (`imaging::frame`) and crops only if the proportion differs by more than 15 % (`MAX_STRETCH`). | Prefer a slight distortion over losing artwork or leaving gaps. | Tests in `imaging/frame.rs` |

### The long-job pattern

A command that takes more than an instant returns a numeric `job_id` immediately and works in `spawn_blocking`:

1. `let (job_id, cancelled) = state.jobs.register();` (a cancel flag, `jobs.rs`).
2. Inside the task, `let _job_guard = state.start_job();` marks the app **busy** for as long as the guard lives (`AppState::is_busy()`).
3. Progress goes out as `area://progress` events and the end as `area://done`, both carrying `job_id`; `job_cancel`/`export_cancel` flips the flag.
4. The frontend uses `runJob(progressEvent, doneEvent, launch, onProgress)` from `src/lib/jobs.ts`, which **subscribes before launching** (a short job can finish before the `invoke` returns its id; early events are buffered by id).

Being busy blocks `update_install` and `blob_gc` with `ErrorCode::Busy`. Example: `export_pdf` in `src-tauri/src/commands/export.rs`.

## Design system (inherited from the sibling project)

The theme system, skins (Hera, Zeus), materials, `src/themes.css` (tweakcn), `src/lib/themes.ts` and `src/components/theme-provider.tsx` are carried over unchanged, so their conventions apply:

| Rule | Why |
|---|---|
| Radius 14 px, density 10 px (`p-2.5`, `gap-2.5`), base text `text-xs` | Visual consistency; the app is dense by design |
| Anything shaped like a card gets `rounded-card` (`src/index.css`: `border-radius: 5.04% / 3.61%`, a 3.175 mm corner on 63 × 88 mm), never `rounded-[5%]` | A single percentage is a share of the width horizontally but of the **height** vertically, so the corner came out about 4 mm tall and ate into the card border |
| **Scroll always uses the shared `ScrollArea`** (`src/components/ui/scroll-area.tsx`), never `overflow-auto` in new code | Consistent scrollbars and virtual-scroll behaviour in WebKitGTK; the IntersectionObserver `root` is its viewport |
| Lists whose items have a border or ring get `p-1` padding | So rings are not clipped by the scroll container |
| **No native `title=`**; use `<Tooltip>` or `WithTooltip` (`src/components/ui/with-tooltip.tsx`) | GTK draws native tooltips with system colours. Enforced by `pnpm check:title` (`scripts/no-native-title.mjs`) |
| **Icons through `<Icon icon="prefix:name">`** (`src/components/icon.tsx`), never `lucide-react` outside `src/components/ui/`; after adding an id, `pnpm icons` | One component for the app's own Iconify icons (bundled, no network) and the ones the user picks; `pnpm check:icons` fails if `src/lib/icons/bundled.ts` is stale. See [Icons](Icons) |
| `WithTooltip` must be the **outer** wrapper around another Radix `*Trigger asChild` | Otherwise Slot ref/handler merging breaks and the dropdown or popover stops opening (documented at the top of `with-tooltip.tsx`) |
| Test scrolling and animations in **WebKitGTK**, not Chrome | WebKitGTK is the real Linux webview and behaves differently |
| Text is **not selectable** (rule in `src/index.css`); only fields and copy boxes carry `select-text` | It is a desktop app, not a document; WebKit refuses to select inside an input if an ancestor has `user-select: none`, so it is restored explicitly |
| **Modals are 100 % opaque** with any material or skin (rule at the end of `src/index.css`) | With glass or matte materials and the Hera skin a dialog let the content behind show through and was hard to read; the rule at the end of `src/index.css` forces the card colour and removes backdrop blur for `[data-slot="dialog-content"]` |
| `theme-provider.tsx` is read-only; it only accepts themes present in `THEMES`; installed tweakcn themes are appended at startup by `src/lib/installed-themes.ts` | Keeps the inherited file untouched so it can be re-synced |
| A dialog with a long process or unsaved state of its own declares it with `useCloseGuardState({ inProgress, unsaved })` (`src/lib/open-dialogs.ts`), using the same values it passes to `DialogContent` as `busy` / `unsavedChanges` | Closing the whole app asks about those dialogs ([Settings and Shell](Settings-and-Shell)). It is a hook per dialog because `DialogContent` cannot report it: **files under `src/components/ui/` are read-only** (inherited), so they are not edited |
| A **disabled button says why** in its tooltip (`WithTooltip` around a `span`, since a disabled button gets no pointer events): "Choose a deck.", "The deck is empty."… | A greyed-out button with no reason looks broken |
| **Destructive or irreversible actions confirm** with `ConfirmDialog` (`destructive`): deleting a preset or the names index, kicking someone from a game, leaving the friends service. Changes that are easy to undo do not ask, they offer "Undo" in the toast instead (removing cards, "Auto arrange") | One stray click must not lose work, but routine edits should not be slowed by dialogs |
| **Slow actions show they are busy**: the button is disabled with a spinning icon while it runs (`useBusy` in `src/lib/use-busy.ts`, or local state), and a load that can fail shows its error with "Retry" in place (`LoadState`) | No double submissions, and a failure is never a dead end that needs closing and reopening the dialog |
| Window starts hidden with a dark background; it is shown when the page has finished loading (`on_page_load` in `src-tauri/src/lib.rs`) and `main.tsx` also calls `show()` on the window | Avoids a white flash |

See [Themes and Skins](Themes-and-Skins) and [Frontend Architecture](Frontend-Architecture).

## Mobile and touch

One interface that changes layout by format; there are never separate "mobile screens", and the desktop does not change. The reference is [Mobile](Mobile); these are the rules a change has to follow:

- **Format** comes from `useFormFactor()` (`src/lib/form-factor.ts`), and "is this Android or iOS?" from `src/lib/platform.ts`. Never guess from the user agent.
- **Nothing works only with the mouse.** Anything on hover or right click needs a finger path (long press, a tap, or a "⋯" button) and says so in a `// touch: …` comment; `pnpm check:touch` fails otherwise. One gesture per element: an element is dragged **or** opens a menu on long press, never both.
- **Touch targets** are at least 2.5 rem (about 43 px at the 108 % touch text size) and the layout respects the safe areas and the keyboard (`dvh`, `visualViewport`).
- **Dialogs** are `AdaptiveDialog` (full screen on a phone), panels are `Sheet`, and a dialog with sections uses `SectionList`. Android's back button closes the top Radix layer first; a dialog with sections goes back through `onEscapeKeyDown`.
- **Tooltips** that carry real information use `WithHelp` or `TapHelp`; an icon-only button always has an `aria-label`.
- **Files** the person picks go through `src-tauri/src/file_access.rs` (on Android they are `content://` URIs); anything Android-only is reached from Rust through `src-tauri/src/android.rs`.
- **TLS** is configured only in `src-tauri/src/tls.rs`.
- Visual changes are checked in the emulator in both a phone and a tablet size ([Development Setup](Development-Setup)).

## Internationalization

- **All UI text goes through `t()` with the English source string as key**; each translation goes in `src/i18n/<code>/<area>.json` of every interface language (`en/` repeats the source and carries the English plural forms; the terms follow `src/i18n/GLOSSARY.md`). When the same English text needs two translations, the key takes a `##context` suffix (`Storage##counter`), which is never shown. `pnpm i18n` fails if one is missing, if a key is duplicated across area files, or if placeholders or plural forms do not match. Counts passed to `t()` are numbers (no `toLocaleString`/`toFixed`): `t()` formats them and picks the plural form.
- Texts that live in data tables and are translated elsewhere are wrapped in `markForTranslation("...")` (identity function) so the checker sees them (for example the error texts in `src/lib/errors.ts`).
- Variables use `{name}` placeholders: `t("Downloading {version}…", { version })`.
- The factory language is English (`localStorage` key `tapete.lang`); `t()` falls back to English (the source string) when no translation exists, which is why the gate matters.
- The README is English with a Spanish copy, `README.es.md`: any change goes to both, with the same sections and screenshots (English screenshots in `docs/screenshots/en/`, Spanish in `docs/screenshots/`).

Details: [Internationalization](Internationalization).

## Code style

| Aspect | Convention |
|---|---|
| Indentation | **Tabs** in all TS/JS/JSON/CSS (Biome, `.editorconfig`); **four spaces** in Rust (rustfmt). Why: tabs are one byte per level; rustfmt reformats whole files with its own default, so fighting it would make editor and `cargo fmt --check` contradict each other |
| Rust formatting in hooks | `rustfmt --edition 2021` on staged files; never `cargo fmt` in lint-staged (see [Development Setup](Development-Setup)) |
| Lints | Clippy with `-D warnings`. **No `unwrap()`/`expect()` outside tests** (`#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` in both Rust crates). Use `?`, `ok_or_else`, or `AppError` |
| Allowing a lint | Only locally with `#[allow(clippy::...)]` and a comment saying why; never `--no-verify` |
| Language of code | Code is in **English**: identifiers, file names, comments, doc comments and commit messages, and the names stored on disk or sent between devices. The names 4.1 wrote in Spanish are still read (serde aliases, `*_legacy.rs` modules, `src/lib/stored-prefs.ts`, `data_folders.rs`, migrations 0013 and 0014), and the invariants that must never be renamed (identifier, ALPNs, codes, `.tapdeck`…) stay as they are. Spanish remains only in `src/i18n/es/` and the Spanish documentation (`README.es.md` and the Spanish wiki pages). Wire and domain types that cross the boundary use camelCase (`#[serde(rename_all = "camelCase")]`), e.g. `DeckCard`, `PagePlan`, `PrintSettings` |
| Hard-rule marker | Comments that state a non-negotiable constraint begin with the stop-sign emoji; grep for it to find the invariants of a file |
| Command names | `snake_case`, `<area>_<action>`: `deck_save`, `card_search`, `update_check`, `design_save` |
| Event names | `<area>://progress` and `<area>://done`: `export://progress`, `identify://done`, `update://progress` |
| Stores | Zustand, one per concern in `src/stores/`; selectors by field (`useUi((s) => s.autoUpdate)`) |
| Feature folders | `src/features/<area>/`, with pure logic split from components into `.ts` files so Vitest can test it without rendering |
| Frontend path alias | `@/` is `src/` |
| Unused code | Knip fails on unused files/dependencies; `src/bindings/` is exempt |
| Defaults to remember | Factory print values: 2 mm spacing, no bleed, cut guides off, "fill corners" off (transparent corners print as paper colour; `corners::fill` runs only when enabled) |

## Dependencies and platform

- **No OpenSSL**: `reqwest` uses `rustls` with `default-features = false`; CI fails if `cargo tree -i openssl` finds anything.
- **Licences must be GPL-3.0-compatible**: Tapete is `GPL-3.0-or-later`, so every crate or npm package that ships needs a compatible licence (MIT, Apache-2.0, BSD, ISC, MPL-2.0…; never GPL-2.0-only, SSPL, BUSL, proprietary or CC NC/ND). How to check, in [License](License).
- **pnpm 12, not npm**, with `minimumReleaseAge: 1440` and `allowBuilds` in `pnpm-workspace.yaml`; regenerate the lockfile with the `packageManager` version.
- `rusqlite` is built with `bundled` SQLite so all three platforms behave the same. `zip` uses only deflate (pure Rust). OCR uses `ocrs` (pure Rust); models are downloaded on first use, not shipped.
- Content that should not ship in installers (Card Conjurer "Original" frames, downloadable packs such as Balatro, free fonts, tweakcn theme fonts) is **downloaded on demand with a pinned commit and a SHA-256 per file** and stored under `app_data_dir`. See [Frame Packs](Frame-Packs).

## How a typical change flows

Adding a feature that needs data from Rust, from the bottom up:

```mermaid
flowchart TD
    A["1. tapete-core: pure logic + unit tests"] --> B["2. app crate: commands/area.rs command"]
    B --> C["3. register in lib.rs generate_handler"]
    C --> D["4. derive TS on new types, pnpm bindings"]
    D --> E["5. src/lib/ipc.ts Commands entry"]
    E --> F["6. store action (src/stores) or pure helper + vitest"]
    F --> G["7. component in src/features/area, text via t()"]
    G --> H["8. Translations in src/i18n/code/area.json"]
    H --> I["9. pnpm check + Rust gates"]
```

1. **Pure logic first.** If it is deterministic (parsing, geometry, stats, imaging), put it in `src-tauri/crates/tapete-core/src/<module>` with `#[cfg(test)]` tests (a golden if it is visual; see [Testing and CI](Testing-and-CI)). Give it its own error type.
2. **The command.** In `src-tauri/src/commands/<area>.rs`: `#[tauri::command]`, take `State<'_, AppState>` (and `AppHandle` for events), return `AppResult<T>`. Convert core errors into `AppError` with a code and `.with("detail", ...)` params. For long work use the job pattern above.
3. **Register it** in the `tauri::generate_handler![...]` list in `src-tauri/src/lib.rs`. Forgetting this compiles but fails at runtime with an unknown command.
4. **Types**: add `#[derive(Serialize, TS)] #[serde(rename_all = "camelCase")] #[ts(export)]` to new request/response types (use `#[ts(type = "number")]` for `u64` fields, as `UpdateProgressEvent` does), then run `pnpm bindings`.
5. **`src/lib/ipc.ts`**: import the generated type and add the command to the `Commands` interface (`args`, `result`), and any event to `Events`.
6. **State**: a Zustand store action that `call()`s the command, or a pure helper next to the feature (testable). Errors are kept as raw `AppError` and translated at the edge with `message(e)`. Mock `@/lib/ipc` in the store's test, as `src/stores/__tests__/update-store.test.ts` does.
7. **The component** in `src/features/<area>/`: shared `ui/` primitives, density and text size from the design rules, `ScrollArea` for scroll, `WithTooltip` for hints, `t("English text")` for every string.
8. **Translations** in the matching `src/i18n/<code>/<area>.json` of every interface language (`en/` too, with its plural forms).
9. **Gates**: `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy`, `pnpm test:rust`.

Worked example: the updater. `src-tauri/src/updater.rs` (logic and plugin wrapper) then `src-tauri/src/commands/updater.rs` (four commands, progress event `update://progress`, `Busy` guard) then registration in `lib.rs` then `src/lib/ipc.ts` entries then `src/stores/update-store.ts` then `features/shell/auto-update.tsx` and `features/settings/updates.tsx` then strings in `src/i18n/<code>/`. See [Releases and Auto-Updates](Releases-and-Auto-Updates).

### Persisted data

- Schema changes go in a new numbered SQLite migration (names like `0013_english_names.sql`); some per-deck columns (pinned, notes, cover, language override) deliberately **do not touch `updated_at`**, so cosmetic edits do not reorder "modified" sorting. See [Storage and Blobs](Storage-and-Blobs).
- New fields on stored deck types are **optional** (added as optional fields or optional keys, not as new enum variants) so older app versions keep opening newer decks. Example: `CardSource::Custom { scryfallId?, external? }`. See [Deck Model](Deck-Model) and [Deck Package Format](Deck-Package-Format).
- User preferences live in `ui-store` (persisted selectively) or in Rust `app_settings` (`app_setting_get`/`app_setting_set`); layout widths use `react-resizable-panels` storage.

## Review checklist

- [ ] Heavy work is in Rust; the frontend only calls `call()`.
- [ ] No `unwrap`/`expect` outside tests; errors are `AppError` codes.
- [ ] New Rust types exported, `pnpm bindings` re-run, `ipc.ts` updated.
- [ ] Every string in `t()`, entry added in every language, no duplicate key across areas, `pnpm i18n` clean.
- [ ] No `title=`, no `overflow-auto`, no bare `invoke`, no `lucide-react` outside `components/ui/` (`pnpm icons` after a new icon id), lists with rings have `p-1`.
- [ ] Anything that blocks on a long job checks `is_busy()` / handles `Busy`.
- [ ] A new dialog with a long process or unsaved state calls `useCloseGuardState`; a new Tauri window API used from the WebView has its permission in `capabilities/default.json`.
- [ ] Network use goes through `Scryfall` or `sources::ExternalFetcher`.
- [ ] Both READMEs updated if user-facing behaviour changed.
- [ ] Left uncommitted and unpushed when working as an automated contributor.

## See also

- [Architecture](Architecture), [IPC and Error Handling](IPC-and-Error-Handling), [Rust App Layer](Rust-App-Layer)
- [Frontend Architecture](Frontend-Architecture), [State Stores](State-Stores), [Internationalization](Internationalization), [Themes and Skins](Themes-and-Skins), [Icons](Icons)
- [Testing and CI](Testing-and-CI), [Development Setup](Development-Setup), [License](License)
- [Mobile](Mobile), [Deck Sharing](Deck-Sharing)
- [Glossary](Glossary)
