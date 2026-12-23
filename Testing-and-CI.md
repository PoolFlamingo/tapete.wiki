# Testing and CI

**English** · [Español](Tests-y-CI)

What is tested, how, and which gate catches what: Vitest for the frontend and Node scripts, `cargo test` for Rust (including image-comparison golden tests for the card designer and the game engine crate `table_engine`), the tests that keep 4.1 data readable, the test vectors shared with the Tapete friends server, the custom check scripts, Knip, the git hook, and the GitHub Actions workflows.

The local gates and CI run the same commands, so a green `pnpm check` plus the three Rust commands predicts a green CI. Setup is in [Development Setup](Development-Setup); conventions that the gates enforce are in [Conventions](Conventions).

## The gates at a glance

```mermaid
flowchart TD
    C["pnpm check"] --> T["check:types: tsc --noEmit"]
    C --> V["test: vitest run"]
    C --> B["check:biome: biome check ."]
    C --> TI["check:title: no-native-title.mjs"]
    C --> TA["check:touch: no-hover-only.mjs"]
    C --> I["i18n: check-translations.mjs"]
    C --> IC["check:icons: bundle-icons.mjs --check"]
    C --> K["check:knip: knip"]
    R1["check:rust-fmt: cargo fmt --check"]
    R2["check:clippy: clippy -D warnings"]
    R3["test:rust: cargo test --workspace"]
    RA["check:clippy-android: clippy for aarch64-linux-android (local only)"]
    O["no OpenSSL: cargo tree -i openssl is empty"]
    CI["CI job 'checks'"] --> C
    CI --> R1
    CI --> R2
    CI --> R3
    CI --> O
```

| Gate | Command | Fails when |
|---|---|---|
| Types | `pnpm check:types` (`tsc --noEmit`) | TypeScript errors, unused locals/parameters (`strict`, `noUnusedLocals`, `noUnusedParameters` in `tsconfig.json`) |
| Unit tests | `pnpm test` (`vitest run`) | A test fails |
| Lint + format | `pnpm check:biome` (`biome check .`) | Lint error or wrong formatting (tabs, quotes, line width 100; see `biome.json`) |
| Native tooltips | `pnpm check:title` | A `.tsx` puts `title=` on an HTML element or a pass-through component |
| Touch | `pnpm check:touch` (`node scripts/no-hover-only.mjs`) | A `.ts`/`.tsx` listens to something that exists only with a mouse (`onPointerEnter`, `onMouseEnter`, `onPointerLeave`, `onMouseLeave`, `onMouseOver`, `onPointerOver`, `onContextMenu`, or `addEventListener` of `mouseenter`, `pointerenter`, `mouseover`, `pointerover`, `contextmenu`) without a `// touch: ...` comment on its line or the three above saying how it is done with a finger (see below) |
| Translations | `pnpm i18n` | A language of `src/lib/languages.ts` has no dictionary, a string passed to `t()` is missing in one, one string is in two area files, placeholders or plural forms do not match (see below) |
| Bundled icons | `pnpm check:icons` (`node scripts/bundle-icons.mjs --check`) | `src/lib/icons/bundled.ts` does not match the icon ids written in `src/` (run `pnpm icons`), or an id names an icon that does not exist in its `@iconify/json` collection (see [Icons](Icons)) |
| Dead code | `pnpm check:knip` (`knip`) | Unused files or dependencies |
| Rust format | `pnpm check:rust-fmt` | `cargo fmt --check` reports differences |
| Rust lints | `pnpm check:clippy` | Any clippy warning (`-D warnings`, all targets, whole workspace), including `unwrap`/`expect` outside tests |
| Rust lints on Android | `pnpm check:clippy-android` | Any clippy warning in the `cfg(mobile)` / `cfg(target_os = "android")` branches, which the ordinary clippy never compiles (`cargo clippy --lib --target aarch64-linux-android -- -D warnings` after `. scripts/android-env.sh`). Not in CI: the workflow has no Android toolchain except in the release; run it before handing over a change that touches `android.rs`, `file_access.rs`, `lifecycle.rs`, `tls.rs` or `plugins/android-extra/` |
| Rust tests | `pnpm test:rust` | Any test fails (this also runs the ts-rs export tests, see [Development Setup](Development-Setup)) |
| No OpenSSL | CI step only | `cargo tree -i openssl` finds the crate |

`pnpm check` runs its parts in the order types, test, biome, title, touch, i18n, icons, knip (`package.json` `scripts.check`); `title`, `touch`, `i18n` and `icons` run with `--silent` so only their own messages show.

## Frontend tests (Vitest)

Config: `vitest.config.ts` uses the `node` environment (no DOM), alias `@` to `src`, `restoreMocks: true`, and picks up `src/**/*.test.ts`, `src/**/*.test.tsx` and `scripts/**/*.test.mjs`. `happy-dom` is a dev dependency but the default environment is `node`.

Philosophy: React components are not rendered in tests. The tested code is the logic that was deliberately pulled out of components into plain modules and stores, which are given a mocked `@/lib/ipc`. Typical pattern (see `src/stores/__tests__/update-store.test.ts`): `vi.mock("@/lib/ipc", ...)` fakes `call` and `on` with a `switch` on the command name and throws on an unexpected command, then asserts the sequence of commands the store issued.

| Folder | Tests (files) |
|---|---|
| `src/stores/__tests__/` | `deck-store`, `deck-store-open`, `ui-store`, `ui-store-defaults`, `plan-store`, `job-store`, `update-store`, `originals-store` (`withOriginals`), `live-store` (cursors and ghosts of other players), `table-store` (applies the patches written by `crates/table_engine`, see below) |
| `src/lib/__tests__/` | `app-window`, `back`, `cards`, `deck-name`, `deck-ops`, `dialogs`, `errors`, `form-factor`, `keyboard`, `languages` (the language table), `image-url`, `live-image`, `initial-theme`, `installed-themes`, `long-press`, `mobile-section`, `stored-prefs`, `compat-4.1/preferences` (see below), `jobs` (the listen-before-launch job helper), `close-guard` (the close guard: `pendingItems` / `hasPendingWork` with each reason, adding and removing dialogs from the registry, several dialogs at once, a deck that failed to save) |
| `src/i18n/__tests__/` | `translate` (fallback language, English, then the key; Russian plural forms by `n`; non-number `n` uses `other`; numbers formatted in the UI language; `loadDictionary`) |
| `src/components/__tests__/` | `emoji` (every language's flag has an image; rendered to a string with `react-dom/server`, no DOM) |
| `src/components/emoji/__tests__/` | `insert` (`insertAtCursor`: at the cursor, replacing a selection, at the end without a selection, out-of-range positions clamped, nothing when it would exceed the maximum; `pickerLanguage`: Chinese and Romanian) |
| `src/features/decklist/__tests__/` | `actions` |
| `src/features/export/__tests__/` | `actions` |
| `src/features/library/__tests__/` | `organize` (filter, sort, group, selection), `deck-games` (win percentage), `layout` |
| `src/features/table/__tests__/`, `table/dice/__tests__/`, `table/lists/__tests__/` | The game table screen logic (drag, shortcuts, search, chat, counters, commander damage, teams, layout, sounds, dice physics and geometry, list choice...); see [Game Table](Game-Table) |
| `src/features/table/net/__tests__/`, `src/features/friends/__tests__/` | `code` (pasted game codes and links: either scheme or the web `/join/` link), `last-seen` ("last seen" as relative time) |
| `src/features/preview/__tests__/` | `card-actions`, `file-drop`, `touch-menu`, `zoom-gestures` |
| `src/features/variants/__tests__/` | `link` |
| `src/features/card-editor/__tests__/` | `propagate` (apply to card / copies / all) |
| `src/features/design/__tests__/` | `styles`, `framing`, `gestures`, `groups`, `height`, `per-face` (per-face style and settings), `rectangle`, `renumber`, `texts` |
| `src/features/stats/__tests__/` | `texts` |
| `scripts/__tests__/` | `release-notes.test.mjs` (argument parsing, release notes template and cleaning, `latest.json` notes rewriting), `check-translations.test.mjs` (`checkLanguage`: missing keys, changed placeholders, missing or foreign plural categories, plural without `{n}`, warnings, a key repeated in one file, a missing area file, and the rules for English as the source), `no-hover-only.test.mjs` |

Gotcha: the scroll and animation behaviour of the real UI is **not** covered by any automated test; it has to be tried by hand in WebKitGTK (see [Development Setup](Development-Setup)).

## Rust tests

`pnpm test:rust` runs `cargo test --workspace` for three crates (`members` in `src-tauri/Cargo.toml`): the app (`tapete`, library `tapete_lib`), the pure core `tapete-core` and the pure game engine `table_engine`. As of this version there are about 1,100 `#[test]`/`#[tokio::test]` functions spread over some 180 files (grep the tree for exact numbers). Dev-dependencies of the app: `tempfile`, `lopdf` (inspects generated PDFs), and `tokio` with `test-util`; `tapete-core` has `lopdf`.

Rules visible in the code:

- **No network in the default run.** Anything that needs the live internet (Scryfall, GitHub, Google Fonts, MTGJSON, Cockatrice, mtg.io) is `#[ignore]` and meant for manual runs. Parsers are tested against saved fixtures: `src-tauri/src/fixtures/` (`archidekt-1.json`, `cockatrice-tokens.xml`, `mtgio-wall-of-kelp.json`, `tweakcn-amethyst-haze.json`) and `src-tauri/src/scryfall/fixtures/`.
- **Temp state.** Tests that need an `AppState` build one over a `tempfile::tempdir()` (data and cache paths), never the real app folders.
- **Tests may unwrap.** `#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` only applies outside tests; integration test files add `#![allow(clippy::unwrap_used, clippy::expect_used)]`.
- **Where the volume is.** Most tests sit in `tapete-core`: the designer (`design/render.rs`, `compose.rs`, `bodies.rs`, `text.rs`, `pack.rs`, `paint.rs`, `structure.rs`), layout (`layout/plan.rs`, `grid.rs`), decklist parsing and export (`decklist/`), imaging (`imaging/frame.rs`, `corners.rs`, `adjust.rs`) and `stats`. In the app crate: `scryfall/resolve.rs`, `commands/cards.rs`, `commands/stats.rs`, `render.rs`, `store/decks.rs`, `package.rs`, `commands/export.rs`, `commands/identify.rs`.

### Android-specific guards

- `src-tauri/src/tls.rs`: `no_client_or_verifier_outside_tls_rs` walks every `.rs` under `src-tauri/src` and fails on any line outside `tls.rs` that contains `Client::builder()` not wrapped in `tls::reqwest(`, `with_platform_verifier` or `CaTlsConfig::`. Reason: a client built by hand would use the system verifier, which panics on Android and nobody would notice on desktop ([Rust App Layer](Rust-App-Layer)).
- `src-tauri/src/file_access.rs`: path and `content://` logic against a fake `FileAccess` (reading copies into the cache, writing goes through a temporary file, names from Android or from the URI, ZIPs, sharing) so none of it needs a phone.
- `src-tauri/src/open_file.rs`: only `content://` URIs of sane length count; a pending file is delivered once. `commands/system.rs`: full screen without Android is not a failure. `commands/export.rs`: memory estimate and the ZIP of split PDFs.
- `src-tauri/src/updater.rs`: the Android target key (`android-aarch64`), where the downloaded APK goes, and `test_feature_is_never_on_by_default` (below).
- `scripts/__tests__/release-notes.test.mjs` also covers `withAndroid` and `apkName`.
- Screen: `src/lib/__tests__/` for `form-factor`, `back`, `long-press`, `keyboard`, `mobile-section` and the mobile filters of `dialogs`; `features/shell/__tests__/shell-back.test.ts`; the logic of the touch gestures of the table and of Design lives in plain modules (`features/table/gestures.ts`, `features/design/gestures.ts`) so it is tested without a DOM.

What has **no** automated test: the Kotlin plugin, the system installer, the share sheet and the Android WebView. Those were tried by hand in an Android emulator ([Development Setup](Development-Setup#android)) and are listed as not tried on a real phone in [Mobile](Mobile).

### Updater configuration guard

`src-tauri/src/updater.rs` has a test, `updater_configuration_is_valid`, that reads `tauri.conf.json` and asserts `createUpdaterArtifacts` is true, `requireSignedVersion` is true, the only endpoint is the `latest.json` of the `tapete` repository, and the public key decodes to a minisign key with the expected key id. Reason: breaking any of these silently leaves every installed copy without updates. See [Releases and Auto-Updates](Releases-and-Auto-Updates).

A second guard, `test_feature_is_never_on_by_default`, reads `Cargo.toml`, `ci.yml`, `release.yml`, `package.json` and `tauri.conf.json` (`include_str!`) and fails if the `local-update` feature (an updater pointed at a local `latest.json`, for emulators) is enabled by default or mentioned in any of them. Reason: a release built with it would not look for updates on GitHub.

## Golden tests (designer rendering)

Location: `src-tauri/crates/tapete-core/tests/`.

| File | What |
|---|---|
| `goldens.rs` | Base cases per style, each rendered with the real engine and compared to a stored PNG in `tests/goldens/`; also `goldens_in_other_languages` (`language-fr.png`, `language-ru.png`, `language-ro.png`: Latin with diacritics, Cyrillic and a language without printed cards, asserting no `MissingFonts` and `NoOfficialText` only for Romanian) |
| `layouts.rs` | One golden per special Magic layout in `tests/goldens/layouts/` (planeswalker, saga, class, case, split, flip, transform, MDFC, battle, meld, dungeon, plane, vanguard...) using real card data saved in `tests/goldens/layouts/data/*.json` |
| `common/mod.rs` | Shared helpers: synthetic art (`art(seed)`), emblem, symbols drawn locally, and `difference()` |
| `compatibility/design-2.5.9.json` | A design as saved by version 2.5.9, used by the compatibility tests below |
| `frame_packs.rs` | Frame packs of versions 1 to 3 keep painting as 4.1 painted them, and version 4 says the same with English names (see [Data written by 4.1](#data-written-by-41)) |
| `compat_4_1.rs` | Data written by 4.1.1 still reads the same (see [Data written by 4.1](#data-written-by-41)) |

Design points:

- **Test assets are generated in code** (gradient-and-circles art, a blue oval emblem, coloured-circle symbols) so no copyrighted art is committed. Fonts and the house frame pack come from the real `assets/` (the engine constructed by `Engine::factory_default()`).
- **Comparison**: `difference(a, b)` returns the percentage of pixels where any channel differs by more than 8/255; sizes that differ count as 100 %. A case fails at **0.5 % or more** (`goldens_of_base_cases`). On failure the new render is written to the OS temp directory as `<case>-new.png` (`nuevo-<name>` in `layouts.rs`) for inspection, and the test lists all failing cases together.
- **First run creates, later runs compare.** If a golden file does not exist it is written and the case passes.
- **Updating goldens**: `TAPETE_ACTUALIZAR_DORADOS=1 cargo test -p tapete-core --test goldens` (or `--test layouts`) rewrites them. Only do this when the visual change is intended and approved; review the diff in the PNGs before committing.
- **Determinism tests**: `same_renders_give_same_bytes` asserts two renders of one case are byte-identical (the PDF and preview rely on determinism); `changing_a_pack_color_changes_the_golden` proves a pack palette edit changes the output (guards against the pack colours being ignored).
- `large_cards_come_out_at_their_size` checks large cards (planes, schemes, Vanguard) render at their own size.

### Compatibility with older versions (design languages)

Adding languages must not change what Spanish and English designs already are, on disk or on screen. Three tests pin that down:

- `design::effective::tests::spanish_and_english_fingerprints_are_unchanged`: fixed render fingerprints for Spanish and English. If they changed, every existing designed card would be re-rendered (they changed once, with the English names of 4.1.2, so designed cards were repainted once).
- `design::model::tests::old_design_rewrites_with_only_new_names`: `tests/compatibility/design-2.5.9.json` is read and written back **byte for byte but for the names that changed in 4.1.2** (so nothing else of an older design is rewritten).
- In the same module, `other_language_saves_after_es_and_en_and_old_version_reads_it`: a design with another language keeps `es` and `en` first, an older two-field struct still reads it, and an unknown language key is ignored.

See [Designer Engine](Designer-Engine) for `ByLang` and the fingerprint.

### Data written by 4.1

Tapete 4.1.2 moved the stored and exchanged names from Spanish to English, and these tests prove that an installation of 4.1.1 keeps everything and that what it sends is still read. Their fixtures were written by code that still used the 4.1.1 names and are **never regenerated**: a newer version writes other names, and rewriting them would throw the proof away. Rust identifiers do not change when stored names do, so anything that stops being read (and silently takes its default) shows up as a difference against the `expected/` files.

| Test | What it reads |
|---|---|
| `src-tauri/src/compat_4_1.rs` | `src-tauri/tests/compat-4.1/`: a whole data directory (database with every table filled, saved game, identity, themes, fonts, frame packs, friend files…), the identity sealed as on Android, and what travels between devices (`.tapdeck`, identity export, friend messages, deck transfer and game frames, codes) |
| `crates/tapete-core/tests/compat_4_1.rs` | Decks, designs, collections, print settings, frame packs (third-party ones too) and the embedded data files |
| `crates/table_engine/tests/compat_4_1.rs` | Games, events, views, patches, matches, summaries, game lists and the catalogue versions |
| `crates/tapete-core/tests/frame_packs.rs` | Packs of versions 2 and 3 written with the Spanish names, painted against a golden made by the engine that only knew them (`compat-4.1/packs/golden/`), and the same packs in version 4 (`packs-v4/`) |
| `src/lib/__tests__/compat-4.1/preferences.test.ts` | The `localStorage` preferences of 4.1.1 ([State Stores](State-Stores)) |
| `store/db.rs`, `data_folders.rs`, `net/identity.rs` | The database migrations 13 and 14 with their copy, the data folder moves and the identity folder move ([Storage and Blobs](Storage-and-Blobs)) |

### Ignored (manual) tests and their environment variables

Run with `cargo test <path> -- --ignored --nocapture`. They need local data or the network and are never part of CI.

| Variable | Used by | Meaning |
|---|---|---|
| `TAPETE_ACTUALIZAR_DORADOS` | `tests/goldens.rs`, `tests/layouts.rs` | Rewrite goldens instead of comparing |
| `TAPETE_CJK` | `goldens::golden_in_japanese` | Path of a Noto Sans JP font file (the app downloads it apart, so it is not in the repo); compares with `language-ja.png`. Without the font the render carries `MissingFonts`. |
| `TAPETE_BALATRO` | `tests/common` `pack_balatro()`, `layouts::balatro_matrix`, `goldens::balatro_*` | Folder of the Balatro frame pack (the separate packs repository) |
| `TAPETE_SALIDA` | same | Output folder for contact sheets (defaults to a temp dir) |
| `TAPETE_ORIGINAL` | `goldens::original_with_its_images`, `original_colors` | Folder with the downloaded "Original" frame images |
| `TAPETE_GF` | `goldens::free_fonts_by_eye`, `design/free_fonts.rs` | Folder of the free Google Fonts files |
| `TAPETE_AUTOR` | `goldens::balatro_against_the_author` | The pack author's reference renders to compare against |
| `TAPETE_OCR_DATOS`, `TAPETE_OCR_IMG` | `ocr.rs`, `originals.rs` | OCR model folder and a test image |
| `TAPETE_ID_DIR` | `commands/identify.rs` | Folder of images for batch identification |
| `TAPETE_IMG` | `imaging/corners.rs` `live_tests` | An image to measure the corner fill |
| `TAPETE_DB`, `TAPETE_DECK` | `scryfall/auto_tokens.rs` `live_tests` | A copy of a library DB and a deck name for token detection |
| `TAPETE_PDF_DE_PRUEBA` | `commands/export.rs` `end_to_end` | Where to leave the end-to-end PDF |
| `TAPETE_PACKS_LOCAL` | `design/downloadable_packs.rs` | **Debug builds only**: load downloadable packs from a local folder instead of GitHub (not just a test variable) |
| `TAPETE_DATOS`, `TAPETE_CACHE` | `table/sample.rs` `sample_deck`, `big_sample_deck` | The app's data and cache folders: writes a sample deck of designed cards (no Scryfall needed) into that library, to try the game table |
| `TAPETE_SERVER` | `friends/server_tests.rs` | A running Tapete friends server (e.g. `http://127.0.0.1:1530`) for the two-identity test (see [Friends: shared vectors and the server test](#friends-shared-vectors-and-the-server-test)) |

Two more variables are not for ignored tests but rewrite saved data during a normal run: `TAPETE_FIXTURES=1` (the protocol fixtures of `src-tauri/src/net/` and the patches of `crates/table_engine`) and `TAPETE_CATALOGO_ESCRIBIR=1` (the catalogue snapshot of `crates/table_engine`). Both are covered below.

Other `#[ignore]` examples: live downloads (`design/original.rs` `live_tests`, `downloadable_packs.rs`, `sources/mtgio.rs`, `sources/cockatrice.rs`, `sources/mtgjson.rs`, `scryfall/client.rs`, `scryfall/names.rs`, `themes.rs`, `design/translation.rs`, `design/draft.rs`).

`src-tauri/crates/tapete-core/examples/` (`design.rs`, `prototype.rs`) are runnable viewers, not tests: `cargo run --release -p tapete-core --example design -- <symbols> <arts> <out> [width]`.

## Game engine tests (`crates/table_engine`)

Location: `src-tauri/crates/table_engine/tests/`, run with `cargo test -p table_engine` (also part of `pnpm test:rust`). The crate is compiled with `opt-level = 2` in dev so the property tests take seconds.

| File | What |
|---|---|
| `actions.rs` | Every action of the catalogue (before → event → after). An exhaustive `match` plus the `ALL` list fail when a new `Action` variant has no test |
| `property.rs` | 1,000 random intentions (same seed → same fingerprint, rejected ones change nothing), visibility for every viewer after every action with patches equal to the full view, 2,000 arbitrary events that never panic |
| `log.rs` | Undo, redo, undo up to a line, online undo permissions, late guests, replay at any `seq`, mulligan, fingerprint; also greps the sources for `HashMap<`, `SystemTime`, `Instant::`, `rand::` |
| `setup.rs` | Deck sections for the table and dealing |
| `turns.rs` | Turn order by seat from the first player, eliminated players skipped, the round goes up when passing the first player |
| `teams.rs` | Teams: who counts as an opponent, shared life |
| `formats.rs` | Multiplayer formats: factory values, Archenemy, Planechase, commander damage |
| `death.rs` | Who is out of the game (life, poison, commander damage, with team shared life) and that the view says so |
| `matches.rs` | Matches: the score and swapping cards with the sideboard |
| `summary.rs` | The end-of-game summary: places by elimination order, ties, concessions, teams |
| `sparring.rs` | The sparring partner over simulated games (a scripted player: one land a round, the spells its mana allows, pass) with every intensity: each falls in its band, off never reacts, same seed gives the same reactions, resolving then undoing restores everything, basic lands are never removed |
| `catalog.rs` | The catalogue snapshots (see below) |
| `common/mod.rs` | Sample decks and games, a random intention generator and `no_leaks` (the visibility rules written again by hand) |
| `fixtures.rs` | Plays a sample game, checks in Rust that the patches applied to the first view give the final view and, with `TAPETE_FIXTURES=1 cargo test -p table_engine --test fixtures`, writes `src/stores/__tests__/fixtures/table-patches.json` (a first view, 60 patches, the final view). `src/stores/__tests__/table-store.test.ts` applies them in TypeScript and must reach the final view, so Rust and the screen store agree on patches. Nothing compares the saved file with the current Rust output, so rewrite it after changing the view or the patches |

Some engine modules also have unit tests in `src/` (`random.rs`, `list.rs`, `format.rs`, `ids.rs`, `sparring/threat.rs`, `sparring/cards.rs`).

### The catalogue snapshots (`CATALOG_VERSION`)

Events (`Event`, with its `Change`) are what the game log stores, sends to the other players and replays, so a saved replay or game must still read in later versions. The rule, written in `crates/table_engine/src/action.rs`: variants of `Action` and `Change` are never changed or removed, and a new or changed one bumps `CATALOG_VERSION` (currently `9`), because a serde enum rejects a tag it does not know and the network and saved replays compare the version. The one exception was version 9: the same catalogue as 8 under English names, with events written by earlier versions still read through serde aliases.

`tests/catalog.rs` (`events_of_every_version_still_read`) reads every `tests/catalogo/v1.json` … `v<CATALOG_VERSION>.json` and fails if one is missing or no longer parses. So, after bumping the version, write the new snapshot once with `TAPETE_CATALOGO_ESCRIBIR=1 cargo test -p table_engine --test catalog` (about 120 random events of a two-player game plus a chat line, without the full-game restores) and never touch it again. Without that file the test fails, which is the reminder.

`tests/catalogo/` is excluded from Biome (`biome.json`), like `tapete-core/tests/compatibility` and the `compat-4.1/` folders, and so is `src/stores/__tests__/fixtures`. The folder keeps its Spanish name because the 4.1 compatibility tests read it.

The game table app layer and screen have their own tests (`src-tauri/src/table/`, `protocol.rs::table_routes_parse`, `src/features/table/__tests__/`): see [Game Table](Game-Table).

## Online play tests

- `src-tauri/src/net/extra_tests.rs`: in-process games over iroh without relays (local addresses), each player with an in-memory session: three players and 200 random plays end with the same hash; a cut guest comes back with the same game; a wrong code, another version or (as a player) a started game is refused; when the host drops, the next player by seat carries on by itself and the others find it, with two players the one left waits without playing, a host that loses its network stops and then joins the new host as a guest, and a spectator keeps watching with the new host (host handover without a server, `net/succession.rs`, with the time unit at 40 ms); spectators never see hidden identities, and only get the movement of what they can see; own images reach a guest through the host and a wrong hash is dropped; each player knows its latency and whether the path is direct; the host clock is worked out even if the local one is behind; a guest's ghost reaches the host and the others with its name; a player who leaves shows as absent and stops being so on return; the host keeps the hand of an absent player who does not decide; a kicked player is eliminated, cut off and cannot come back.
- `net/protocol.rs`: frame limits, the `Hello` first, every message round-trips, broken JSON and decks, oversized or broken datagrams, and the examples for other clients in `src-tauri/src/net/fixtures/` (`to-host.json`, `from-host.json`, `datagrams.json`), which `TAPETE_FIXTURES=1 cargo test --lib write_fixtures` rewrites.

### Friends: shared vectors and the server test

The Tapete friends server is a separate project ([Friends and Messages](Friends-and-Messages)); it is not involved in the game. What keeps the two sides aligned:

| Test | Checks |
|---|---|
| `friends/signature.rs` `server_vectors_match` | `vectors/signature-v1.json` (format `tapete-signature-v1`): for each valid case the app builds the same canonical string and the same ed25519 signature; the invalid cases (`bad_signature`, `bad_key`) do not verify with `verify_strict` either |
| `friends/encryption.rs` `encryption_key_vectors_match` | `vectors/encryption-key-v1.json`: the HKDF derivation of the X25519 key and its signature, byte for byte |
| `friends/encryption.rs` (other tests) | Seal and open a message, a tampered or foreign one does not open, the size limits, the safety number is the same from both sides |
| `friends/notifications.rs` `notification_has_nickname_never_text` | A notification body has the nickname and never the message |
| `deep_link.rs` | Friend codes and links (`pasted_friend_code`), the web links, the accepted schemes match the registered ones |
| `friends/server_tests.rs`, `#[ignore]` | Against a running server (`TAPETE_SERVER=http://127.0.0.1:1530 cargo test --lib friends::server_tests -- --ignored`): two new identities register, befriend, exchange an encrypted message and an invitation, acknowledge them and see the delivery receipt |

🛑 The JSON files in `src-tauri/src/friends/vectors/` are an exact copy of the server's `tests/vectors/` (same file names). If either side changes them, both must change in the same piece of work, or the app and the server stop understanding each other. CI only sees the app's copy.

## The check scripts

### `scripts/check-translations.mjs` (`pnpm i18n`)

Guards the i18n contract: UI text is written in English inside `t("...")`, and every dictionary (`src/i18n/<code>/<area>.json`, merged by `load.ts`) is keyed by **the English source string**. Because `t()` silently falls back (language, then the English dictionary, then the key itself), a missing translation compiles and renders fine and would only be visible with the app in that language; this script is the way to notice. It:

1. Collects the requested strings: every double-quoted literal in `t("...")` and `markForTranslation("...")` under `src/**/*.ts(x)` (skipping `bindings`, `node_modules`, dot folders, `*.test.ts(x)` and `src/i18n/` itself).
2. Reads the language table from `src/lib/languages.ts`, which is code and so is transpiled with `typescript`. Then it loads each dictionary folder by parsing its `.json` files with `JSON.parse` (plural objects come through as real data), and scans their raw text for a key repeated in the same file, which `JSON.parse` would otherwise hide. Folders starting with `_` (such as `__tests__`) are skipped.
3. For every language, **fails** when: its folder is missing; a requested string has no entry; a key is in two areas (the merge would let the last win silently) or twice in the same file; an area file of the English dictionary is missing; the `{x}` placeholders differ from the source key (also in each plural form); a plural object sits on a key without `{n}`; or a plural lacks, or adds, a category of that language's `Intl.PluralRules(locale)`. A folder that is not a language of the table is also an error. English (the source, `en/`) has one rule more: each value, or the `other` of its plural, must be the key without its `##context`.
4. **Warns** (without failing) about entries nobody requests and values identical to English (ignoring brand names in the script's `ALLOWED_IDENTICAL` and the keys listed in an optional `src/i18n/<code>/identical.json`). `--detail` prints each warning; by default only the count shows.

Its pure parts (`readRequested`, `readLanguageTable`, `readDictionaries`, `checkLanguage`) are exported and tested in `scripts/__tests__/check-translations.test.mjs`.

Gotchas: only double-quoted literals directly inside `t(...)` are seen; a `t(` with a template literal or a variable is not checked. `markForTranslation("...")` (identity function, `src/components/language-provider.tsx`) exists to mark texts that live in data tables and are translated elsewhere (for example `TEXTS` in `src/lib/errors.ts`). See [Internationalization](Internationalization).

### `scripts/no-hover-only.mjs` (`pnpm check:touch`)

Fails if a `.ts`/`.tsx` under `src/` listens to something that exists only with a mouse (the props and `addEventListener` events listed in the gate table) without saying how a finger does it. Every use carries a comment `// touch: ...` (or `{/* touch: ... */}`) on its own line or the three before it, e.g. long press, one tap, a "..." button. `components/ui/` and `components/native-tooltips.tsx` (read-only, inherited) and `__tests__`/`bindings` are skipped. Reason: on a touch screen there is no "mouse over" and no right click, and what could only be reached that way became unreachable. The comment forces the question when the handler is written. Spots still waiting for their touch path say so in the comment until someone resolves them. See [Mobile](Mobile).

### `scripts/i18n-add.py`

Not a gate but the way to add strings: `python3 scripts/i18n-add.py <area>` reads JSON from stdin (`{ "English source": { "es": ..., "fr": ..., ... all 14 other languages } }`, a plural as `{ one, few, many, other }` per language) and appends each string to `src/i18n/<code>/<area>.json` in all 15 languages (English repeats the key unless `"en"` gives its plural). It takes an `flock` on `src/i18n/.lock`, so several people or sessions can add strings to the same area at the same time without overwriting each other; a key that already exists is left alone, and it refuses an entry that lacks a language. Then `pnpm i18n` checks the result ([Internationalization](Internationalization)).

### `scripts/no-native-title.mjs` (`pnpm check:title`)

Fails if a `.tsx` under `src/` sets `title=` on a lowercase HTML tag (except `iframe`/`frame`, where it is the accessible name) or on a component that forwards its props to the DOM (`PASS_TO_DOM`: `Table*`, `Badge`, `Label`, `Button`). Reason: on Linux the native `title` tooltip is drawn by GTK with system colours and looks like a foreign window; swept clean by hand it came back within a day. The right tool is `Tooltip` (`src/components/ui/tooltip.tsx`) or `WithTooltip`. A runtime backstop, `NativeTooltips` (`src/components/native-tooltips.tsx`), converts any that slip through. Own components with a `title` prop (for example `SettingCard`) are not flagged because they do not render a native attribute.

### Knip (`pnpm check:knip`)

Config `knip.json`: entries are `scripts/**/*.{ts,mjs,js}` and `src/**/*.test.{ts,tsx}`; project files `src/**/*.{ts,tsx}` and `scripts/**/*.{ts,mjs,js}`. Unused exports, types, enum members and duplicates are **off** (`rules`), so Knip is about unused *files* and *dependencies*. `src/bindings/**` is ignored; `tw-animate-css` and `tailwindcss` are whitelisted dependencies (consumed from CSS), as is `@iconify/json` (only `scripts/bundle-icons.mjs` reads it, from `node_modules`), and the `rustfmt` binary (lint-staged config) and `inkscape` (`scripts/emoji-noto.mjs`) are whitelisted binaries.

## Git hook (local safety net)

`.husky/pre-commit` runs lint-staged (auto-fix staged files), then, depending on what is staged, `tsc --noEmit` + `i18n` + `check:title` for TypeScript and `check:clippy` for Rust. It is intentionally fast; `vitest`, `knip`, `cargo test` and `check:biome` over the whole repo are left to `pnpm check` and CI. Details in [Development Setup](Development-Setup).

## GitHub Actions

### `ci.yml` (name `ci`)

Triggers: `push` to `main` and every `pull_request`. One job, `checks`, on `ubuntu-22.04`:

1. `actions/checkout` (v4).
2. Install Tauri's Linux libraries (`libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf`) with `awalsh128/cache-apt-pkgs-action@v1`, which caches the `.deb` files: the Ubuntu mirror sometimes drops to about 50 kB/s and those 55 MB took up to 20 minutes, while the rest of CI takes about 3. (`release.yml` still uses a plain `apt-get install`.)
3. `pnpm/action-setup@v4` (version from `packageManager`), `actions/setup-node@v4` (Node 22, pnpm cache).
4. `dtolnay/rust-toolchain@stable` with `clippy` and `rustfmt`, and `swatinem/rust-cache@v2` (workspace `src-tauri -> target`).
5. `pnpm install --frozen-lockfile`.
6. `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy`, `pnpm test:rust`.
7. Step "No OpenSSL in the tree": `! cargo tree --manifest-path src-tauri/Cargo.toml -i openssl 2>/dev/null` passes only when the crate is absent from the tree. Why: networking is `reqwest` with `rustls` (`default-features = false`); OpenSSL would complicate cross-platform builds and installers.

Because the toolchain is *latest stable* (not pinned), a new Rust release can introduce new clippy warnings and fail CI without any code change; the maintainer runs the latest-stable clippy before sending changes.

### `release.yml` (name `release`)

Manual only (`workflow_dispatch`), deliberately not triggered by tags: publishing the draft creates the tag, and a tag trigger rebuilt everything again. Permissions `contents: write`. A matrix with `fail-fast: false`:

| Platform | `args` |
|---|---|
| `ubuntu-22.04` | none |
| `windows-latest` | none |

Each leg: checkout, Linux libs (Linux only), pnpm, Node 22, Rust stable, cache, `pnpm install --frozen-lockfile`, then `tauri-apps/tauri-action@v0` with `tagName: v__VERSION__`, `releaseDraft: true`, and the signing secrets. It does **not** run the test gates: `scripts/release.mjs` waits for the CI run of the release commit before launching it. Full detail in [Releases and Auto-Updates](Releases-and-Auto-Updates).

macOS is built by `release-macos.yml` (`macos-26-intel`, one job per architecture), started at the same time and never waited for; `release-macos-retry.yml` starts it again if GitHub had no machine. At the same time as the matrix runs another job, `android` (`ubuntu-24.04`; it only waits for the draft before uploading): Java 21, Android SDK platform 37, build-tools 36.0.0 and NDK 28.2 through `sdkmanager`, Rust with `aarch64-linux-android`, a signing key written from the secrets `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `ANDROID_KEY_BASE64` (the job fails first if any is missing and deletes the key at the end), `pnpm tauri android build --apk --target aarch64 --ci` (with symbols stripped to cut the library from about 100 MB to 72 MB), checks that the APK is signed (`apksigner verify`) and has the expected `versionCode`, signs it for the updater with `--app-version`, and uploads the APK and its `.sig` to the draft. It does not touch `latest.json`. `ci.yml` never builds Android: only this job does, and only in a release, so its first run in GitHub is the first test of its YAML.

## Dependency audit

`.github/workflows/audit.yml` runs `cargo audit` and `pnpm audit --prod` on Mondays and on demand, **apart from CI**: a new advisory about a dependency does not turn a push red that touched nothing, nor stop a release. Exceptions live in `src-tauri/.cargo/audit.toml`, each with its reason: today the four of `zip` 4, which only `tauri-plugin-updater` pulls in and which only opens packages after checking their minisign signature. They go when the plugin moves on.

All actions are pinned by SHA with the version in a comment (a tag can be moved; a workflow that holds the signing keys should not follow it). `dtolnay/rust-toolchain` then needs `toolchain: stable` written out, because it reads the version from the ref otherwise. `.github/dependabot.yml` proposes the actions monthly, and for cargo and npm only security fixes (which must also be turned on in the repository's settings).

## Where to add tests

| Changing | Add a test in |
|---|---|
| Pure logic (parsing, geometry, imaging, stats, designer) | `src-tauri/crates/tapete-core/src/<module>.rs` (`#[cfg(test)]`), or a golden if it is visual |
| A visual change in card rendering | Update goldens deliberately (see above) |
| A Tauri command or store/DB behaviour | The module's `#[cfg(test)]` in `src-tauri/src/...`, using a temp `AppState` |
| Network parsers | A saved fixture next to the module, plus an `#[ignore]` live test |
| A game table action (`Action`/`Change` variant) | Its case in `crates/table_engine/tests/actions.rs` (the exhaustive `match` will not compile without it), plus a `CATALOG_VERSION` bump and its `tests/catalogo/v<N>.json` |
| A change to how friends requests are signed or the encryption key is derived | The shared vectors in `src-tauri/src/friends/vectors/` **and** the same change in the server's `tests/vectors/` (they must stay identical) |
| Frontend store/lib logic | `__tests__/` next to the code, mocking `@/lib/ipc` |
| Something only a phone does (a `cfg(mobile)` branch, a file as `content://`) | A Rust test against a fake (`FileAccess` in `file_access.rs`), and `pnpm check:clippy-android` for the branch itself; the Kotlin side is tried in the emulator |
| A mouse-only handler | A `// touch: ...` comment (the gate) and a pure function for the gesture, tested with Vitest |
| A new UI string | An entry in the matching `src/i18n/<code>/<area>.json` of every language (the gate will tell you) |

## See also

- [Development Setup](Development-Setup), [Conventions](Conventions)
- [Releases and Auto-Updates](Releases-and-Auto-Updates)
- [Designer Engine](Designer-Engine), [Frame Packs](Frame-Packs), [Internationalization](Internationalization)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Online Play](Online-Play)
- [Mobile](Mobile)
- [Rust App Layer](Rust-App-Layer)
