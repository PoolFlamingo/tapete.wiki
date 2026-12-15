# Development Setup

**English** · [Español](Preparación-del-entorno-de-desarrollo)

How to build, run and check Tapete from source: prerequisites, the pnpm policy, every `package.json` script, the repository layout, the ts-rs bindings flow, WebKitGTK notes, git hooks and formatter/linter rules.

For what the checks do in CI see [Testing and CI](Testing-and-CI); for coding rules see [Conventions](Conventions).

## Prerequisites

| Tool | Version | Source of truth |
|---|---|---|
| Node.js | 22 or later | `package.json` `engines.node`; CI uses Node 22 |
| pnpm | 12 or later; the exact version is pinned in `packageManager` (`pnpm@12.14.0`) | `package.json`; npm is **not** supported |
| Rust (stable) | 1.92 or later (`rust-version` in `src-tauri/Cargo.toml`, `crates/tapete-core/Cargo.toml` and `crates/table_engine/Cargo.toml`) | CI uses the latest stable with `clippy` and `rustfmt` |
| Tauri system libraries (Linux) | WebKitGTK 4.1 and friends | see below |
| JDK 21, Android SDK (platform 37, build-tools 36), NDK 28.2 (optional) | Only to build for Android; see [Android](#android) | `scripts/android-env.sh`, `.github/workflows/release.yml` |
| Tauri prerequisites (Windows, macOS) | the standard Tauri 2 ones (WebView2, MSVC build tools / Xcode command line tools) | Inferred from Tauri 2 defaults; the repo does not pin them |

Linux packages (Debian/Ubuntu), from `README.md`:

```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev \
  libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

CI (`.github/workflows/ci.yml`) installs `libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf` on `ubuntu-22.04` (cached, see [Testing and CI](Testing-and-CI)). The app crate links GTK/WebKit, so `cargo test`/`clippy` for the whole workspace need those libraries even though you never open a window; the pure crates alone (`cargo test -p tapete-core`, `cargo test -p table_engine`) do not.

Note: although `libssl-dev` is in the README list (Tauri's usual set), the dependency tree must contain **no OpenSSL**: `reqwest` is built with `default-features = false` and `rustls`, and CI fails if `cargo tree -i openssl` finds anything (see [Testing and CI](Testing-and-CI)).

## Quick start

```bash
pnpm install
pnpm tauri dev
```

`pnpm tauri dev` runs `beforeDevCommand` (`pnpm dev`, i.e. Vite on **port 1520**, `strictPort: true`: it fails instead of picking another port; `build.devUrl` in `tauri.conf.json` points to the same port) and compiles the Rust app. The first Rust build takes several minutes. Vite is told not to watch `src-tauri/` (Cargo handles that); with `TAURI_DEV_HOST` set it listens on that host with HMR on the next port, 1521 (for mobile/remote dev; see `vite.config.ts`). The port is 1520 and not Tauri's default 1420 because 1420 clashes with another project on the same machine. `TAPETE_PUERTO=<port>` changes it (HMR goes to `<port>+1`); Tauri still loads the `devUrl` of `tauri.conf.json`, so pass it too: `TAPETE_PUERTO=1530 pnpm tauri dev --config '{"build":{"devUrl":"http://localhost:1530"}}'`. To see the phone or tablet layout on the desktop without an emulator, start the dev server with `VITE_TAPETE_FORMATO=phone` or `VITE_TAPETE_FORMATO=tablet` (honoured only in development, `import.meta.env.DEV`; `src/lib/form-factor.ts`): the layout is chosen by window width and touch, and the desktop window has a minimum width of 960 px, so without the variable the phone layout could never be seen there.

`pnpm tauri build` produces installers for the current platform (`bundle.targets: "all"` in `src-tauri/tauri.conf.json`); signing for the updater needs the private key in the environment, see [Releases and Auto-Updates](Releases-and-Auto-Updates).

## The pnpm policy

Configuration for pnpm 11+ lives in `pnpm-workspace.yaml`, not in `package.json`:

| Key | Value | Why |
|---|---|---|
| `minimumReleaseAge` | `1440` (minutes) | Only install package versions published at least a day ago. This is pnpm 11's default; it is written down so every machine (cloud sandbox, maintainer's laptop) resolves the same way. A lockfile generated without the delay once contained versions published hours earlier and was rejected by the maintainer's own `pnpm install`. |
| `allowBuilds` | `esbuild: true` | The only dependency allowed to run an install script. |

Rules that follow from this:

- Regenerate `pnpm-lock.yaml` **with the pnpm version in `packageManager`**. A lockfile produced by pnpm 10 skips the age rule and can pull brand-new versions.
- CI installs with `pnpm install --frozen-lockfile` (both `ci.yml` and `release.yml`).
- Biome ignores `pnpm-lock.yaml` and lint-staged excludes it from JSON formatting.

## Scripts

All from `package.json`:

| Script | Runs | Use |
|---|---|---|
| `pnpm dev` | `vite` | Frontend dev server only (Tauri calls it for you) |
| `pnpm build` | `tsc && vite build` | Type-check then bundle into `dist/` (`frontendDist`) |
| `pnpm preview` | `vite preview` | Serve the built bundle |
| `pnpm tauri` | `tauri` | Tauri CLI (`pnpm tauri dev`, `pnpm tauri build`, `pnpm tauri icon`) |
| `pnpm bindings` | `cargo test --manifest-path src-tauri/Cargo.toml --workspace export_bindings` | Regenerate `src/bindings/*.ts` from Rust types (see below) |
| `pnpm check` | `check:types`, `test`, `check:biome`, `check:title`, `check:touch`, `i18n`, `check:icons`, `check:knip` in that order | Everything cheap on the frontend |
| `pnpm check:types` | `tsc --noEmit` | Type check |
| `pnpm test` | `vitest run` | Frontend and script unit tests |
| `pnpm check:biome` | `biome check .` | Lint + format check |
| `pnpm check:title` | `node scripts/no-native-title.mjs` | Fails on native `title=` attributes |
| `pnpm check:touch` | `node scripts/no-hover-only.mjs` | Fails on mouse-only handlers without a `// touch:` comment (see [Testing and CI](Testing-and-CI)) |
| `pnpm i18n` | `node scripts/check-translations.mjs` | Fails if any interface language is missing a translation or has mismatched placeholders/plurals; `node scripts/check-translations.mjs --detail` also lists the warnings (see [Testing and CI](Testing-and-CI)) |
| `pnpm icons` / `pnpm check:icons` | `node scripts/bundle-icons.mjs` (`--check`) | Regenerate `src/lib/icons/bundled.ts` from the Iconify ids written in `src/` / fail if it is stale (see [Icons](Icons)) |
| `pnpm check:knip` | `knip` | Unused files and dependencies |
| `pnpm check:clippy` | `cargo clippy --manifest-path src-tauri/Cargo.toml --workspace --all-targets -- -D warnings` | Rust lints; warnings are errors |
| `pnpm check:clippy-android` | `bash -c '. scripts/android-env.sh && cargo clippy --manifest-path src-tauri/Cargo.toml --lib --target aarch64-linux-android -- -D warnings'` | The same lints on the Android-only branches (needs the Android environment below) |
| `pnpm check:rust-fmt` | `cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check` | Rust format check |
| `pnpm test:rust` | `cargo test --manifest-path src-tauri/Cargo.toml --workspace` | All Rust tests (app, `tapete-core`, `table_engine`) |
| `pnpm format` | `biome format --write .` | Reformat frontend files |
| `pnpm release` | `node scripts/release.mjs` | Cut a release (see [Releases and Auto-Updates](Releases-and-Auto-Updates)) |
| `pnpm prepare` | `husky` | Installs git hooks on `pnpm install` |

## Repository layout

```mermaid
flowchart LR
    root["repo root"] --> src["src/ (React + TypeScript)"]
    root --> st["src-tauri/ (Rust workspace)"]
    root --> sc["scripts/ (Node tooling)"]
    root --> gh[".github/workflows"]
    root --> dc["docs/"]
    st --> app["src/ (app crate: tapete_lib)"]
    st --> core["crates/tapete-core (pure crate)"]
    st --> table["crates/table_engine (pure game engine)"]
    st --> as["assets/ (house frame pack, fonts, JSON manifests)"]
```

| Path | Responsibility |
|---|---|
| `src/features/<area>/` | One folder per UI area: `decklist`, `preview`, `export`, `variants`, `card-editor`, `library`, `stats`, `set-browser`, `settings`, `shell`, `design`, `search`, `recognize`, `tutorial`, `table` (game table), `friends` (friends and messages), `transfer` (send and receive decks between devices) (see [Frontend Architecture](Frontend-Architecture)) |
| `src/stores/` | Zustand stores: `deck-store`, `plan-store`, `ui-store`, `job-store`, `update-store`, `editing-store`, `originals-store`, and for the game table and online play `table-store`, `live-store`, `chat-store`, `replay-store`, `net-store`, `friends-store`, plus `search-store`, `recognize-store`, `icons-store` (see [State Stores](State-Stores)) |
| `src/lib/` | `ipc.ts` (the only door to Rust), `jobs.ts`, `image-url.ts`, `dialogs.ts`, `errors.ts`, `stored-prefs.ts` (the preferences 4.1 saved), themes helpers, and the mobile ones: `form-factor.ts`, `platform.ts`, `back.ts`, `lifecycle.ts`, `keyboard.ts`, `scanner.ts`, `long-press.ts` ([Mobile](Mobile)) |
| `src/components/` | Shared components and the `ui/` primitives (shadcn-style, Radix) |
| `src/i18n/` | Interface dictionaries, one folder per language code with one file per area, plus the translator and the lazy loader (see [Internationalization](Internationalization)) |
| `src/bindings/` | **Generated** TypeScript types from Rust (do not edit; excluded from Biome and Knip) |
| `src/lib/icons/bundled.ts` | **Generated** by `pnpm icons`: the Iconify icons the code writes literally (do not edit; excluded from Biome) |
| `src/themes.css`, `src/index.css`, `src/styles/`, `src/fonts.css` | Theme tokens and global CSS (excluded from Biome) |
| `src-tauri/src/` | App crate: `lib.rs` (bootstrap + command registration only), `commands/<area>.rs`, `store/`, `scryfall/`, `sources/`, `design/`, `recognize/`, `table/` (game table app layer), `net/` (online play: iroh node, protocol, identity, profiles, host handover), `friends/` (friends and messages with the Tapete server), `deep_link.rs` (`tapete://` and `proxybuilder://` links, and the shareable web links), `transfer/` (moving decks between devices), `tls.rs`, `lifecycle.rs`, `android.rs`, `file_access.rs`, `open_file.rs` (the mobile layer), `ocr.rs`, `updater.rs`, `themes.rs`, `error.rs`, `state.rs`, `jobs.rs`, `protocol.rs`, `logging.rs`, `data_folders.rs` (the data folders 4.1 named in Spanish), `compat_4_1.rs` (tests that data written by 4.1.1 still reads) (see [Rust App Layer](Rust-App-Layer)) |
| `src-tauri/crates/tapete-core/` | Pure core: `decklist`, `layout`, `imaging`, `pdf`, `stats`, `design`, `photo`, `seal.rs`, `share.rs`, `icon.rs`, `model.rs`, `paper.rs`, `units.rs`. No Tauri, no network, no database. Has the golden tests in `tests/` |
| `src-tauri/crates/table_engine/` | Pure game engine: the game, its actions, randomness and what each player sees. No Tauri, no network. Tests in `tests/` (see [Testing and CI](Testing-and-CI)) |
| `src-tauri/assets/` | Bundled assets and manifests, e.g. `free-fonts.json`, `downloadable-packs.json`, `cjk-fonts.json` |
| `src-tauri/capabilities/` | Tauri permissions of the main window: `default.json` (including `core:window:allow-destroy`, needed by the close guard; no `fs` permission, all disk access goes through Rust commands), `desktop.json` (desktop-only: window state) and `mobile.json` (phones: the QR camera) |
| `src-tauri/plugins/android-extra/` | The project's own Tauri plugin for what only Android does, with its Kotlin; a workspace member |
| `src-tauri/gen/android/` | The Android project (Gradle), versioned; `keystore.properties` inside it is ignored by git |
| `scripts/` | `check-translations.mjs`, `no-native-title.mjs`, `release.mjs`, `release-notes.mjs`, `printed-types.mjs` (regenerates `crates/tapete-core/assets/printed-types.json` from Scryfall, the printed type lines per language; run by hand when a set adds types, needs network and takes about ten minutes per language because of Scryfall's rate limit), `bundle-icons.mjs` (`pnpm icons`: the bundled Iconify icons, see [Icons](Icons)), `emoji-noto.mjs` (copies the Noto Color Emoji images the UI uses into `src/assets/emoji/`; run by hand, needs network or `--from <clone>`, and `inkscape` on the `PATH` only when an SVG is over 64 KB and must be converted to PNG), `android-env.sh` (the Android environment), `i18n-add.py` (adds strings to the 15 dictionaries without clashes), `no-hover-only.mjs` (`pnpm check:touch`), `__tests__/`, `app-icon.py` (finishes the app icon after `pnpm tauri icon`, see "The app icon") and `generic-back.py` (generates the generic card back with Pillow; run by hand) |
| `docs/` | `frame-packs.md` (frame-pack format) and `screenshots/` (README screenshots; `en/` for the English ones) |
| `.github/workflows/` | `ci.yml`, `release.yml`, `audit.yml` |

`src-tauri/Cargo.toml` defines the workspace (`members = [".", "crates/tapete-core", "crates/table_engine", "plugins/android-extra"]`) and the profiles. The app library is named `tapete_lib` (the `_lib` suffix avoids a name clash with the binary on Windows).

## The app icon

The icon is the app's logo, the same as the website's: a hand playing a card (Iconify `game-icons:card-play`, from game-icons.net under CC BY 3.0, which requires attribution) on a felt-green rounded square. The sources are two SVGs in `src-tauri/icons/`: `logo.svg` (the whole icon) and `logo-foreground.svg` (only the glyph, inside the 66 dp safe zone, for the Android adaptive foreground). Inside the app the same logo is `<Logo>` (`src/components/logo.tsx`), drawn with brand colours that do not follow the theme.

When the design changes, rebuild it by hand in three steps:

```bash
(cd src-tauri && cargo run -p tapete-core --example icon)   # logo-1024.png and logo-foreground-1024.png
pnpm tauri icon src-tauri/icons/logo-1024.png               # every desktop and Android size
python3 scripts/app-icon.py                                     # Android adaptive icon, removes icons/ios/
```

- The `icon` example (`src-tauri/crates/tapete-core/examples/icon.rs`) renders the SVGs with `resvg`, which is already a dependency of `tapete-core`, so the icon does not depend on a system SVG renderer that may handle gradients differently. It un-premultiplies the alpha before saving the PNG.
- `tauri icon` puts the whole icon (with its rounded square) on a white background as the Android adaptive foreground; the launcher's mask would then cut a square inside a white shape. `scripts/app-icon.py` replaces the foreground PNG of each density with the glyph only and sets `ic_launcher_background` to the felt green `#14532D`, so the mask shapes the green. It also deletes `src-tauri/icons/ios/`, which the app does not use.

## The bindings flow (ts-rs)

Types that cross the IPC boundary are Rust structs/enums annotated `#[derive(TS)] #[ts(export)]`. ts-rs generates a test per exported type (named `export_bindings_<Type>`); running those tests writes the `.ts` files.

```mermaid
flowchart LR
    R["Rust type with derive TS and ts(export)"] -->|"pnpm bindings (cargo test ... export_bindings)"| B["src/bindings/Type.ts"]
    B --> I["src/lib/ipc.ts (Commands interface)"]
    I --> S["stores / components via call()"]
```

- The destination comes from `.cargo/config.toml` at the **repo root**: `TS_RS_EXPORT_DIR = { value = "src/bindings", relative = true }`. It lives at the root, not in `src-tauri/.cargo/`, because Cargo reads config relative to the directory it is launched from and the pnpm scripts launch it from the root; in `src-tauri/.cargo/` the types ended up in `src-tauri/bindings/`.
- `pnpm bindings` must be re-run after changing any exported Rust type; commit the result. `pnpm test:rust` also runs those export tests (so they rewrite the files as a side effect), but nothing in CI diffs the result against what is committed. **Inferred:** a stale committed binding is only caught indirectly, when `tsc` in `pnpm check` fails against it.
- `src/bindings/` is never edited by hand and is ignored by Biome and Knip.
- `src/lib/ipc.ts` then declares every command in the `Commands` interface (`args` and `result` types) and every event in `Events`. See [IPC and Error Handling](IPC-and-Error-Handling).

## Running and testing the window in the cloud or headless

- WebKitGTK is the webview on Linux; scroll and animation behaviour must be verified there, not only in Chrome.
- With the NVIDIA proprietary driver the app itself sets `WEBKIT_SKIA_ENABLE_CPU_RENDERING=1` at start (`webkit_env.rs`, see [Rust App Layer](Rust-App-Layer)); set it to anything else beforehand to override. If the window freezes, `coredumpctl list WebKitWebProces` and `coredumpctl info <pid>` show where the web process was stuck (WebKit aborts it a few minutes after the app's process is gone).
- On a machine without a GPU, start the app under a virtual display: `Xvfb :99` and run with `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1`. Without these variables the entrance animations of dialogs do not advance in a GPU-less display, so dialogs stay invisible yet open and swallow clicks. Real desktops do not need them.
- The window starts hidden with a dark background (`tauri.conf.json`: `visible: false`, `backgroundColor`); the app shows it when the page has loaded (`on_page_load` in `src-tauri/src/lib.rs`). The window-state plugin does not persist visibility (`StateFlags::all() & !StateFlags::VISIBLE`).
- Updates only work in an installed build: `supported()` in `src-tauri/src/updater.rs` is false under `debug_assertions` (so never in `pnpm tauri dev`).

## Android

Building for Android is optional and only needed to work on the phone side. Everything else in this page works without it. The mobile layer is described in [Mobile](Mobile) and [Rust App Layer](Rust-App-Layer).

| Piece | Version | Why that one |
|---|---|---|
| JDK | 21 (Temurin) | The Android Gradle plugin's lint is known to crash on 17 (some systems set `JAVA_HOME` to 17, so check it) |
| Android SDK | platform 37, build-tools 36.0.0, platform-tools, command-line tools | The template of the Tauri Android project compiles against 37 |
| NDK | 28.2.13676358 (stable) | Not a beta; r28 aligns the native libraries to 16 KB pages by default, which Android 15 devices with 16 KB pages require |
| Rust targets | `aarch64-linux-android` (releases, real phones) and `x86_64-linux-android` (the emulator) | `rustup target add ...` |
| System image for the emulator | An `x86_64` Google APIs image | Runs with KVM on Linux |

Installing the packages is `sdkmanager --install "platforms;android-37.0" "build-tools;36.0.0" "ndk;28.2.13676358"`, and `.github/workflows/release.yml` does the same, so the two cannot drift apart silently.

`. scripts/android-env.sh` (it has to be sourced, not run) sets `ANDROID_HOME` (edit it if your SDK lives somewhere else), `JAVA_HOME` from the `java` on the `PATH`, `NDK_HOME`/`ANDROID_NDK_HOME`, the NDK clang as compiler, archiver and linker of both Android targets (`CC_*`, `CXX_*`, `AR_*`, `CARGO_TARGET_*_LINKER`, API level 26 like the app's `minSdk`) and adds `platform-tools` and `emulator` to the `PATH`. `pnpm check:clippy-android` sources it itself.

Commands once the environment is set:

| Goal | Command |
|---|---|
| Lints of the Android branches | `pnpm check:clippy-android` |
| APK for the emulator | `pnpm tauri android build --apk --target x86_64 --debug` (add `--ci` outside a terminal) |
| APK for a phone | `pnpm tauri android build --apk --target aarch64` |
| Run in the emulator with live reload | `pnpm tauri android dev` |

A release-profile APK is not installable unless it is signed. For a local signed build create `src-tauri/gen/android/keystore.properties` with `keyAlias`, `password` (one for store and key) and `storeFile` (git ignores that file); without it Gradle prints a warning and produces an unsigned APK. Never commit a key; the real release key and how CI uses it are in [Releases and Auto Updates](Releases-and-Auto-Updates).

### Emulators in dp

The layout depends on the window size in CSS pixels, which on Android are dp, so the virtual devices are defined by their dp size and not by pixels: a phone of about 411 x 914 dp (1080 x 2400 px at 420 dpi) and a tablet of 1280 x 800 dp. Note that the tablet in landscape is 1280 dp wide, which the layout breakpoints count as desktop (on purpose); the tablet layout is tried in portrait, where the short side is 800 dp (a touch device with a short side under 600 dp counts as a phone, like Android's `sw600dp`).

### Running the emulator without a window, and taking screenshots

On a machine without a display (a cloud workstation, a CI-like environment):

```bash
. scripts/android-env.sh
emulator -avd <name> -no-window -no-audio -no-snapshot -gpu swiftshader_indirect -no-boot-anim &
adb wait-for-device
adb shell getprop sys.boot_completed      # repeat until it prints 1
adb install -r path/to/app.apk
adb exec-out screencap -p > screen.png    # a screenshot, to look at with an image viewer
adb shell input tap X Y                   # taps and swipes, for scripted tests
adb emu kill                              # shut the emulator down
```

`-gpu swiftshader_indirect` renders in software (slow, but it needs no GPU). Several people or sessions sharing one machine must not run the emulator and Gradle at once: build and emulator are a shared resource. To test a link, `adb shell am start -a android.intent.action.VIEW -d "proxybuilder://unirse/<code>"`. The emulator's network does not pass multicast and a desktop cannot call into it, so between an emulator and a desktop it is always the emulator that connects (or a fixed port is forwarded with `adb emu redir add udp:...`, or the relay is used); "nearby devices" needs two real devices on the same Wi-Fi.

### Updating in the emulator

To try the in-app update flow without a release, build the emulator APK with the Cargo feature `local-update` and point `TAPETE_ACTUALIZAR_URL` at a `latest.json` served on the machine; never enable that feature elsewhere (see [Releases and Auto Updates](Releases-and-Auto-Updates)).

## Several instances and online play

Debug builds read three variables; a release build ignores them (each check is behind `cfg!(debug_assertions)`):

| Variable | Read in | Effect |
|---|---|---|
| `TAPETE_PERFIL=<name>` | `src-tauri/src/net/profile.rs`, `lib.rs` | A separate instance on the same machine. The name must be letters, digits, `-` or `_`, up to 32 characters, and is lowercased; anything else is ignored. The profile gets its own data, cache and log folders (`perfiles/<name>` inside each app folder), so its own library and iroh identity (`identity/key` lives in the data folder); its own webview data folder (`webview` in its cache, so its own `localStorage`: language, preferences, tutorials seen); the profile in the window title; and no window-state plugin (the instances would overwrite each other's position). The single-instance plugin is also off with a profile, so several windows can be open at once; a `proxybuilder://` link then is not handed to a running copy. Copy `library.db*` and `blobs/` into the profile's data folder to have decks there. |
| `TAPETE_RELAY` | `src-tauri/src/net/node.rs` (`relay_from_env`) | `none` (case-insensitive): no relays, only direct addresses (LAN and tests). A relay URL: only that relay (to try your own). Any other value logs a warning and falls back to the default. Without it: the production setting, which for now is n0's public relays (`OWN_RELAY` is `None` until there is a domain; once set, the own relay and n0's behind it). |
| `TAPETE_SERVER` | `src-tauri/src/friends/client.rs` (`base`) | The base URL of the Tapete friends server, e.g. `http://127.0.0.1:1530` for a local one (a trailing `/` is dropped). Without it: `https://tapete.zodhub.app` ([Friends and Messages](Friends-and-Messages)). |

Other `TAPETE_*` variables are for tests only and are listed in [Testing and CI](Testing-and-CI), except `TAPETE_PACKS_LOCAL` (debug builds load downloadable frame packs from a local folder, see [Frame Packs](Frame-Packs)).

### Friends against a local server

Online play needs no server at all. Only "Friends" talks to one: the Tapete friends server, a separate Next.js project with its own instructions. To try friends between two local instances, run that server locally (it listens on port 1530 in development) and start both instances with `TAPETE_SERVER=http://127.0.0.1:1530`. The ignored test `friends::server_tests` uses the same variable (see [Testing and CI](Testing-and-CI)).

### Several instances

Two profiles are also the way to try moving decks between two desktop installations on one machine ("Receive" in one, "Send" to the nearby device or the code in the other; [Deck Sharing](Deck-Sharing)).

A typical online test on one machine: the main instance with `pnpm tauri dev` (add `TAPETE_RELAY=none` to stay on local addresses, and `TAPETE_SERVER=…` to try friends against a local server), one creates a game with "Online…" and the others join with its code; more instances are started from the debug binary with the same variables plus a profile, e.g. `TAPETE_PERFIL=b src-tauri/target/debug/proxy-builder` and `TAPETE_PERFIL=c …`. On a headless machine run them all on the same `Xvfb` display with the WebKit variables above. **Inferred:** the extra instances load the frontend from Vite's dev server (`devUrl`, port 1520), so `pnpm tauri dev` (or `pnpm dev`) has to be running for them to show anything. See [Online Play](Online-Play).

## Git hooks and automatic fixes

`pnpm install` runs `husky` (`prepare` script) which wires `.husky/pre-commit`:

1. `pnpm exec lint-staged` using `lint-staged.config.mjs`. It **fixes** only staged files:
   - `*.{ts,tsx,js,jsx,mjs,cjs}` run `biome check --write --no-errors-on-unmatched`;
   - `.json`/`.html` (except the pnpm lockfile) run `biome format --write`;
   - `src-tauri/**/*.rs` run `rustfmt --edition 2021`.
2. If any `.ts`/`.tsx` file is staged: `tsc --noEmit`, `pnpm i18n`, `pnpm check:title`.
3. If any `.rs` file is staged and `cargo` is on the `PATH`: `pnpm check:clippy` (with `-D warnings`). The hook prepends `~/.cargo/bin` to `PATH` because GUI git clients do not inherit the interactive shell's `PATH`.

Gotchas:

- Use bare `rustfmt --edition 2021` on staged files, **never** `cargo fmt` in lint-staged: `cargo fmt` reformats the whole crate and would drag untouched files into the commit. The `--edition 2021` flag is mandatory: without it rustfmt assumes edition 2015 and silently leaves the file unchanged.
- A new clippy warning is fixed, or allowed locally with `#[allow(clippy::...)]` plus a comment explaining why; `--no-verify` is not the answer.
- The hook is deliberately cheap (the slow work, `vitest`, `knip`, `cargo test`, is left to `pnpm check` and CI).

## Formatting and lint rules

| Scope | Rule | Where |
|---|---|---|
| TS/TSX/JS/JSON/CSS/HTML | **Tabs** (indent width 2, line width 100), double quotes, semicolons, trailing commas `all` (JSON: none), arrow parens always | `biome.json`, `.editorconfig` |
| Rust | **Four spaces** (rustfmt default) | `.editorconfig` `[*.rs]` |
| Markdown/YAML | Two spaces | `.editorconfig` |
| Biome rules | `recommended` plus a list of explicit relaxations (e.g. `noNonNullAssertion`, `useExhaustiveDependencies`, many `a11y` rules off) | `biome.json` |
| Biome ignores | `node_modules`, `dist`, `dist-ssr`, `tmp`, `src-tauri/target`, `src-tauri/gen`, `pnpm-lock.yaml`, `public`, `src/bindings`, `src/lib/icons/bundled.ts` (generated), saved test data (`src-tauri/crates/tapete-core/tests/compatibility`, `src-tauri/crates/table_engine/tests/catalogo`, the `compat-4.1/` folders of the app, `tapete-core` and `table_engine`, `src/stores/__tests__/fixtures`), `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles`, and a couple of local tool folders; plus everything in `.gitignore` (`vcs.useIgnoreFile`) | `biome.json` `files.includes`, `vcs` |
| Rust lints | Clippy with `-D warnings`; `#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` in `src-tauri/src/lib.rs`, `crates/tapete-core/src/lib.rs` and `crates/table_engine/src/lib.rs` | Tests may use `unwrap`; test files add `#![allow(clippy::unwrap_used, clippy::expect_used)]` |
| TypeScript | `strict`, `noUnusedLocals`, `noUnusedParameters`, alias `@/*` to `src/*` | `tsconfig.json` |

Rust dev profile specifics (`src-tauri/Cargo.toml`): `debug = "line-tables-only"` with `split-debuginfo = "packed"` to keep `target/` small (unpacked debuginfo once grew a sibling project's `target` past 100 GB; run `cargo clean` after touching it), and dependencies are compiled with `opt-level = 2` even in dev because image processing at 600 PPP unoptimised takes seconds and would make the live preview unusable under `tauri dev`. The `table_engine` crate gets `opt-level = 2` in dev too: every action copies and compares the whole game, and its property tests play thousands.

## Where to look when something does not start

| Symptom | Check |
|---|---|
| `pnpm install` rejects the lockfile | Regenerate with the `packageManager` pnpm version; see policy above |
| Port 1520 busy | `strictPort` makes Vite fail; free the port, or use another one with `TAPETE_PUERTO` plus the matching `--config` `devUrl` (see «Quick start») |
| Types in `src/bindings` stale or missing | `pnpm bindings`; confirm `.cargo/config.toml` is at the repo root |
| `cargo` cannot find GTK/WebKit | Install the Linux packages above |
| Dialogs invisible on a headless display | WebKit env variables above |
| Log of what the app did | `tapete.log` in the app log dir (`src-tauri/src/logging.rs`) |

## Automated contributors

The maintainer reviews changes in their own working tree: automated sessions leave edits **uncommitted** and do not push (a push triggers CI and failure emails). Before handing a patch over run the same gates as CI: `pnpm bindings`, `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy` (latest stable toolchain), `pnpm test:rust`, with `biome check --write` and `cargo fmt` applied first (lint-staged would do it at commit time). The project also expects the code-graph index to be refreshed at the end of each phase of work.

## See also

- [Testing and CI](Testing-and-CI), [Conventions](Conventions)
- [Releases and Auto-Updates](Releases-and-Auto-Updates)
- [Architecture](Architecture), [Rust App Layer](Rust-App-Layer), [Frontend Architecture](Frontend-Architecture)
- [IPC and Error Handling](IPC-and-Error-Handling), [File Index](File-Index)
- [Online Play](Online-Play)
- [Mobile](Mobile)
