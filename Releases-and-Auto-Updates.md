# Releases and Auto-Updates

**English** · [Español](Versiones-y-actualizaciones-automáticas)

How a version is cut (`pnpm release`), what the `release` workflow builds (desktop installers and the Android APK), how they are signed, and how the installed app finds, downloads and installs a newer version. The updater lives in Rust (`src-tauri/src/updater.rs`, `commands/updater.rs`); the frontend only drives it and shows progress.

## Overview

```mermaid
sequenceDiagram
    participant M as Maintainer
    participant S as scripts/release.mjs
    participant GH as GitHub (git, Actions, Releases)
    participant A as Installed app

    M->>S: pnpm release patch
    S->>GH: bump 4 files, commit "Version X", push main
    GH-->>S: ci.yml green for that commit
    S->>GH: dispatch release.yml
    GH-->>GH: build + sign installers, upload to DRAFT release vX with latest.json
    GH-->>GH: android job (after the desktop legs): signed APK + its .sig into the same draft
    S->>GH: set notes on draft and in latest.json, add the android-aarch64 entry
    M->>S: confirm publish
    S->>GH: gh release edit --draft=false --latest (creates tag vX)
    A->>GH: GET releases/latest/download/latest.json
    A->>A: compare versions, download package, verify minisign signature
    A->>A: install and restart
```

Key decisions and why:

- **Releases are cut by `scripts/release.mjs` and the `release` workflow is manual-only.** A tag trigger rebuilt everything when the draft was published (publishing creates the tag), so the workflow runs only via `workflow_dispatch`.
- **Drafts do not count for the updater.** The app reads `releases/latest/download/latest.json`; GitHub's "latest" ignores drafts, so installed apps only see a version once the draft is published.
- **No OS code signing** (SmartScreen and Gatekeeper will warn; see [User Guide](User-Guide)). The signature that matters here is the updater's minisign signature.
- **The Android APK is part of the same release.** It is built by the `android` job of the same workflow into the same draft, and listed in the same `latest.json` under `android-aarch64`. Who writes what in `latest.json` is deliberate; see "The Android APK" below.

## The release script

`scripts/release.mjs` (run as `pnpm release <patch|minor|major|X.Y.Z> [options]`, needs `git` and an authenticated `gh`). Options (parsed by `readArgs` in `scripts/release-notes.mjs`):

| Option | Effect |
|---|---|
| `--dry` | Run the checks and print what would happen; problems become warnings instead of aborting |
| `--publish` | Publish the draft without asking |
| `--notes "text"` | Release notes inline |
| `--notes-file PATH` | Release notes from a Markdown file |
| `--no-notes` | Only the fixed text |

Only one of the three notes options may be given. With none, the script writes a template to `tmp/release-notes-v<version>.md` (the template is a comment containing the commit list since the last tag) and opens `$VISUAL`, `$EDITOR`, `nano`/`vi`, or `notepad` on Windows; empty notes abort before anything is touched.

Steps, in order:

1. **Checks**: `gh auth status`; the four version locations agree; the new version differs and is `X.Y.Z`; branch is `main`; working tree clean; no commits behind or ahead of `origin/main`; tag `vX.Y.Z` and a GitHub release of that tag do not exist.
2. **Notes** (as above).
3. **Bump the version** in four places: `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` (the `tapete` package entry). `currentVersion()` refuses to start if they disagree.
4. **Commit `Version X.Y.Z` and push `main`.**
5. **Wait for the CI run** of that commit (`ci.yml`) and fail if it fails (`gh run watch --exit-status`, output streamed so the terminal does not look hung).
6. **Dispatch `release.yml` and `release-macos.yml`** on `main` and wait only for the first (roughly twelve minutes): macOS never holds a version back (see "macOS goes apart" below). A job of `release.yml` that never got a machine is started again by the script (`rerunWithoutRunner`, up to `MAX_RERUNS` = 12 times). If the run fails for any other reason, `waitForRun` (with `tolerateAndroid`) reads its jobs (`gh run view --json jobs`) and classifies them with `releaseFailures` (`scripts/release-notes.mjs`, pure and tested: failed, cancelled or timed-out jobs, split into the one named `android` and the desktop ones). **If only `android` failed** (typically the `ANDROID_KEY_*` secrets are missing) it warns and carries on **without the APK**: `latest.json` gets no `android-aarch64` entry, so phones do not see this version, and a loose `.apk` left in the draft should be deleted before publishing. **If any desktop job failed** it stops as before, naming those jobs. Why: the desktop installers are the main release and should not wait for the phone; a release with a broken desktop build must never go out.
7. **Validate the draft**: it must be a draft, its `targetCommitish` must equal the pushed commit, if the `android` job passed it must contain the APK (`Tapete_<version>_android-arm64.apk`) and its `.sig` (otherwise the `ANDROID_KEY_*` secrets are probably missing) and a `latest.json` asset (otherwise the signing secret is probably missing).
8. **Put the notes** on the draft (`compose(notes)` appends the fixed text) and **rewrite `latest.json`**: its `notes` with the real notes (`updaterNotes`) and, when the `android` job passed, the Android entry (`withAndroid`: key `android-aarch64`, the download URL of the APK in this release and the contents of its `.sig`), then re-upload it with `--clobber`. If macOS is already built, `addMacBuilds` adds it too. The workflow's own `latest.json` carries the fixed text, which means nothing inside the app.
9. **Ask to publish** (`s`/`si`/`sí`/`y`/`yes`), or publish directly with `--publish`. Publishing: `gh release edit vX --draft=false --latest`, which creates the tag. Then `addMacBuilds` once more, and the script says whether macOS went out with the rest or is still building. If you decline, the script prints the command to publish later.

Helpers in `scripts/release-notes.mjs` (unit-tested by `scripts/__tests__/release-notes.test.mjs`, which needs neither git nor gh): `readArgs`, `cleanNotes` (strips `<!-- -->` comments and collapses blank lines), `template`, `compose` (notes plus `FIXED_TEXT`, the text `release.yml` also sets), `updaterNotes` (throws if the JSON is not for the expected version or has no `platforms`), `failedJobs` and `hadNoRunner` (which jobs failed, and whether it was for lack of a machine), `apkName(version)` (the APK name; it must match the name `release.yml` gives the APK, because the `android-aarch64` URL in `latest.json` is built from it) and `withAndroid(json, version, repo, signature)` (throws if the JSON is not that version's or the signature is empty or not base64; leaves everything already there untouched).

Resuming a cut release: because every step after the push is a separate `gh` operation, an interrupted release can be finished by hand from the draft; the script has no resume flag. It is needed if the script itself is interrupted or a desktop job fails for a passing reason (the network) that is not the lack of a machine. Then: (1) wait for the run to finish (a job cannot be re-run while its run is in progress); (2) `gh run rerun <run-id> --failed`, which re-runs only the failed jobs and adds their files to the same draft; (3) with every job of `release.yml` green, do by hand the script's "Draft ready" steps with its own helpers from `scripts/release-notes.mjs`: check that the draft is still a draft and its `targetCommitish` is the `Version X` commit, that the APK, its `.sig` and `latest.json` are there, put `compose(notes)` into the draft (`gh release edit --notes-file`) and upload `latest.json` rewritten with `updaterNotes` and `withAndroid` (`--clobber`); (4) check that every platform entry of `latest.json` names a file that exists in the draft, with a signature; (5) publish with `gh release edit vX --draft=false --latest` and run `node scripts/release-macos.mjs`, which adds macOS if it was already built. Do not re-run `pnpm release`: the version commit is already pushed and the draft already exists, so its checks refuse. The lockfile must be in the same commit as the `packageManager` change, per the repository's release practice.

Release notes are written in English ("What's changed since X").

## The `release` workflow

`.github/workflows/release.yml`; the `build` job is a matrix over two legs (`fail-fast: false`), and the `android` job runs at the same time. macOS has its own workflow:

| Leg | Produces |
|---|---|
| `ubuntu-22.04` | `.deb`, `.rpm`, AppImage (Tauri bundle targets `all`) |
| `windows-latest` | NSIS and MSI installers |
| `release-macos.yml`: `macos-26-intel` with `--target aarch64-apple-darwin` | Apple Silicon `.app` bundle (and DMG) |
| `release-macos.yml`: `macos-26-intel` with `--target x86_64-apple-darwin` | Intel `.app` bundle (and DMG) |

### macOS goes apart

GitHub is short of arm64 Macs (`macos-latest`), above all on weekday afternoons in Europe, when the working day starts in America. A job that gets no machine in 15 minutes is **cancelled without running any step**, with the annotation `The job was not acquired by Runner of type hosted even after multiple attempts`. It is not a code problem, and it used to keep whole releases waiting for hours. So:

- **Both macOS builds run on Intel Macs** (`macos-26-intel`), which are other machines and are not the ones in short supply; the Apple Silicon bundle is cross-compiled there. Do not go back to `macos-latest`: it is arm64. GitHub retires one macOS version a year (15 in November 2027); 26 has no date yet and is the last macOS that runs on Intel, so when it is retired both builds have to go back to an arm64 image. The Rust cache has one key per architecture: with a shared one only the first to finish would keep its own.
- **They have their own workflow**, `release-macos.yml`, started at the same time as `release.yml`. `pnpm release` does not wait for it: with Linux, Windows and Android ready, the version is published. When macOS finishes later, `tauri-action` adds its files to the published release (it finds it by its tag) and the `updater` job adds its entries to `latest.json`. All of that happens in GitHub: the maintainer's computer can be off.
- **Who writes `latest.json`.** `tauri-action` does not (`includeUpdaterJson: false`): it would replace the notes with the fixed text. `scripts/release-macos.mjs` (`addMacBuilds`, with the pure `withMac`) adds the four `darwin-*` entries and leaves everything else alone. Two callers share the work: `release.mjs`, right before and right after publishing, and the `updater` job, only if the release is no longer a draft. If the job sees a draft, publishing comes later and finds the files; if it sees a published release, it adds them itself: macOS is never left out. Both may write at once, so it reads the file again after writing and repeats if something is missing.
- **`release-macos-retry.yml`** runs when `release-macos` ends badly and starts again the jobs that had no machine (`scripts/retry-macos.mjs`, at most 20 attempts). It is another workflow because a run can only be started again once it has finished. It looks at the annotation (`hadNoRunner`): a job cancelled by hand while queued looks identical in the run (`cancelled`, no steps), but its annotation says who cancelled it, and it stays cancelled. A real failure is not repeated either.

While macOS is missing, an installed Mac app finds a newer version without a package for it. `updater.rs::not_for_this_system` treats that as "nothing new" instead of an error; versions up to 4.3.2 show the error if the user checks by hand. The website only hides the macOS button until the files are there.

`tauri-apps/tauri-action@v0` builds each leg and uploads to a **draft** release named `Tapete v__VERSION__` (body: the fixed text "Tapete installers (https://tapete.zodhub.app). No code signing: see the README.", the same string as `FIXED_TEXT`) with tag `v__VERSION__`. Environment: `GITHUB_TOKEN`, `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (the key has no password; the secret may be empty). Without the private key secret `tauri build` fails, because `bundle.createUpdaterArtifacts` is `true`.

### The Android APK

The `android` job runs on `ubuntu-24.04`, in parallel with `build` and on purpose without `needs: build`, so that it does not start when the others end. The APK is uploaded to the draft release that `tauri-action` creates in `build`, so before uploading, the step "Wait for the draft" waits for it to exist (20 minutes at most; it never creates it, because there would be two). Steps: Java 21 (Temurin), the Android SDK (`android-actions/setup-android`) with platform 37, build-tools 36.0.0 and the stable NDK 28.2 installed through `sdkmanager` (`NDK_HOME` set from it), Node, Rust with the `aarch64-linux-android` target, `pnpm install --frozen-lockfile`, then:

1. **The signing key.** The secrets `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `ANDROID_KEY_BASE64` (the `.jks` in base64) are written as `keystore.properties` in `src-tauri/gen/android/`, read by `app/build.gradle.kts` (one `password` for both store and key). If any is missing the job fails on purpose before compiling (an unsigned APK is not installable). Without the file, a local build still works but produces `app-universal-release-unsigned.apk`. A last step (`if: always()`) deletes the key and the properties file.
2. **Build:** `pnpm tauri android build --apk --target aarch64 --ci` with `CARGO_PROFILE_RELEASE_STRIP=symbols` set only on this step. Why: without it the Rust library weighs about 100 MB and the arm64 release APK about 102 MB; stripped symbols bring the library to about 72 MB, and the APK stores it uncompressed, so the APK shrinks by about the same 28 MB. Desktop binaries are not affected (the variable is set on this step only). Only `aarch64` is built for releases (x86_64 is for the emulator).
3. **Name, sign and check.** There must be exactly one release APK, not `*unsigned*`; it is copied to `Tapete_<version>_android-arm64.apk`; `apksigner verify` must pass; `aapt dump badging` must show a `versionCode` of `major*1000000 + minor*1000 + patch` (what Tauri derives from the version; it has to grow with each release or Android refuses to update); and the updater signature is made with `pnpm tauri signer sign --app-version <version>` using the same updater key as the desktop installers, giving the `.sig`. `--app-version` is needed because `requireSignedVersion` expects the version inside the signature.
4. **Upload** the APK and the `.sig` to the draft with `gh release upload --clobber`. It does **not** touch `latest.json`.

Why the job does not edit `latest.json`: the desktop legs of `build` rewrite that file in parallel (each merges its entries) and a fourth writer would overwrite or be overwritten. Instead `scripts/release.mjs` adds `android-aarch64` at the end, once every job has finished, from the `.sig` it downloads.

The expected files in the complete release are **19** (13 while macOS is missing): nine installers and bundles, seven `.sig`, `latest.json`, plus the APK and its `.sig` (it was 17 before Android). If a job fails because of the network, re-run only the failed jobs of that run and publish with those jobs green.

### Desktop installers and `latest.json`

With `createUpdaterArtifacts`, each installer gets a minisign `.sig` file, and tauri-action merges one entry per installer into `latest.json`, with keys like `linux-x86_64-deb`, `windows-x86_64-nsis`, `darwin-aarch64-app` (named in the workflow comment). The updater picks the entry that matches the installer type the running binary came from.

### From Proxy Builder to Tapete (4.0.0)

From 4.0.0 the visible name of the app is **Tapete**: `productName` and the window titles (`tauri.conf.json`, `tauri.android.conf.json`), the Android `app_name` (`res/values/strings.xml`), `index.html`, the strings of the interface that name the app, the release title and text, the APK file name, the PDF metadata, the `.tapdeck` filter name in file dialogs, the exported identity file name (`tapete-identity.json`) and the HTTP User-Agent (`tls::USER_AGENT`, see [Rust-App-Layer](Rust-App-Layer)).

The **technical identity did not change then**, on purpose (4.3 renamed most of it, see below): it is what keeps an installed copy updating over itself and finding its data.

| Kept as it was | Why |
|---|---|
| `identifier` `com.estigio.proxybuilder` | The data folders, the Android application id and the Windows registry keys derive from it; changing it would start every user with an empty library, and Android would refuse to install the APK over the old one |
| Data folders | Same data for the old and the new name |
| `proxybuilder://` links (still accepted; the app now shares the web links `https://tapete.zodhub.app/join/…`, and `tapete://` is accepted since 3.6.0) | Links already sent keep opening the app, and a 3.5 or earlier copy only understands `proxybuilder://` |
| Android Keystore alias | It seals the identity key, and a new alias could not open it |

### The technical names (4.3)

4.3 renamed what still said `proxy-builder`; the full table is in [Rename to Tapete](Rename-to-Tapete). What matters when updating is that **the program is now `tapete`** (it comes from the package name in `Cargo.toml`):

- **Linux**: an app up to 4.2 reopens itself after updating by the path it was started from, `/usr/bin/proxy-builder`. The `.deb` and the `.rpm` therefore install there a script that runs `/usr/bin/tapete` (`src-tauri/linux/proxy-builder`, `bundle.linux.*.files`); without it the app would close and not come back. The same script keeps old launchers working, and `app_icon` corrects the desktop shortcuts. An AppImage is replaced in place and is not affected.
- **Windows**: the Tauri template deletes the old `.exe` and corrects the Start menu and desktop shortcuts, but not the pinned taskbar button: `NSIS_HOOK_POSTINSTALL` (`hooks.nsh`) does that one. **Inferred** from the template: it has not been run on Windows yet.
- **macOS**: Tauri reads the program's name from the new `Info.plist` when restarting.
- **Android**: the application id does not change. WorkManager keeps the worker's class name, so the old ones stay as empty subclasses (`LegacyWorkers.kt`).

### Replacing a copy with the old visible name

Because `productName` changes, the installers would otherwise leave **two apps** installed side by side (the install folder, the Windows "Uninstall" entry and the Linux package name all come from it). Each installer therefore replaces the old one:

- **`.deb`**: `bundle.linux.deb` declares `conflicts`, `replaces` and `provides: proxy-builder`, so `dpkg`/`apt` removes the old package when the new one goes in.
- **`.rpm`**: `bundle.linux.rpm` declares `conflicts` and `obsoletes: proxy-builder`.
- **Windows (NSIS)**: `bundle.windows.nsis.installerHooks` points to `src-tauri/windows/hooks.nsh`. Its `NSIS_HOOK_PREINSTALL` looks up the old "Proxy Builder" entry under `HKCU` (Tauri's default `currentUser` mode; the install folder is read from `Software\<publisher>\Proxy Builder`, the publisher coming from the `identifier`) and, if it exists in a folder other than the new one, runs its `uninstall.exe` with `/S _?=<folder>` and then deletes `uninstall.exe` and the folder.
  - **PREINSTALL, not later:** the old uninstaller deletes the registry entries of the links (`proxybuilder://`, `tapete://`); the new installer writes them afterwards, so they survive.
  - **`/S`**: silent, so the "delete the app data" checkbox stays unticked. The data is shared by both names because it derives from the unchanged `identifier`. Without `/UPDATE`, so the old shortcuts with the old name go too.
  - **`_?=`**: runs the uninstaller in place so the installer can wait for it; that is why `uninstall.exe` and the folder are removed by hand afterwards.
- **AppImage and macOS**: nothing to declare. Inferred: the updater writes the new bundle where the old one was, so there is no second copy.

These installer rules have not yet been tried on real systems; the first 4.0.0 install on each one is the test.

## The English names of 4.1.2

4.1.2 moved the names the app stores and sends from Spanish to English. Updating over 4.1.1 keeps everything:

- The database is renamed by migrations 0013 and 0014, after a copy is made as `library.db.before-v13` ([Storage and Blobs](Storage-and-Blobs)). 4.1 cannot open the renamed database; going back means restoring that copy.
- The data folders are moved to English names, and the identity folder `identidad/` to `identity/` only after the copy is proven to give the same key ([Storage and Blobs](Storage-and-Blobs)).
- The `localStorage` preferences are rewritten as each screen reads them ([State Stores](State-Stores)).

What travels between devices is written in English from 4.1.2 on and read in both spellings, so what 4.1 sends is still read, but **4.1 cannot read what 4.1.2 sends**:

| Format | 4.1 | 4.1.2 |
|---|---|---|
| `.tapdeck` manifest (`package.rs` `VERSION`) | 2 | 3 ([Deck Package Format](Deck-Package-Format)) |
| Exported identity file (`net/identity.rs`) | 1 | 2 |
| Deck transfer (`transfer/protocol.rs` `VERSION`) | 1 | 2; a version 1 sender is told the versions do not match ([Deck Sharing](Deck-Sharing)) |
| Network game (`net/protocol.rs` `PROTOCOL`) | 9 | 10; an older guest is refused with a rejection written as it can read it ([Online Play](Online-Play)) |
| Action catalogue (`CATALOG_VERSION`) | 8 | 9 ([Game Engine](Game-Engine)) |
| Friend messages | Spanish names | English names, 4.1 ones still read ([Friends and Messages](Friends-and-Messages)) |
| Frame pack format (`PACK_VERSION`) | 3 | 4; packs of versions 1 to 3 are still read ([Frame Packs](Frame-Packs)) |

So every device a person plays or shares with should update, and the compatibility tests keep the reading side from breaking ([Testing and CI](Testing-and-CI)).

## Signing model

- A **private minisign key** signs every bundle at build time. It lives only on the maintainer's machine and in the repository secret `TAURI_SIGNING_PRIVATE_KEY`.
- The matching **public key** is embedded in `src-tauri/tauri.conf.json` at `plugins.updater.pubkey` (base64 of the minisign public key file).
- **Consequence:** if the private key is lost, installed versions will reject every future update, because they only trust that public key. Treat it as irreplaceable and back it up.
- **The Android signing key is a second, separate secret** and just as irreplaceable. Android only installs an update if it is signed with the same key as the installed app; with another key the install fails (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`) and the only way out is uninstalling, which deletes the app's data (the library). It lives in a keystore kept by the maintainer outside the repository and in the repository secrets `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `ANDROID_KEY_BASE64`. Never replace it; keep copies in two places. The APK therefore carries two signatures with different jobs: Android's (who may update it) and the updater's minisign `.sig` (a second barrier checked by the app before handing the file to the system).
- `requireSignedVersion: true` makes the signature embed the version (written by `tauri build`). An attacker therefore cannot announce a newer version while serving an older signed package.
- The Rust test `updater_configuration_is_valid` (`src-tauri/src/updater.rs`) pins these settings, see [Testing and CI](Testing-and-CI).

## Updater configuration

From `src-tauri/tauri.conf.json`:

| Key | Value |
|---|---|
| `bundle.createUpdaterArtifacts` | `true` |
| `plugins.updater.endpoints` | `https://github.com/PoolFlamingo/tapete/releases/latest/download/latest.json` |
| `plugins.updater.pubkey` | minisign public key (base64) |
| `plugins.updater.requireSignedVersion` | `true` |
| `plugins.updater.windows.installMode` | `passive` |
| `bundle.android.minSdkVersion` (`tauri.android.conf.json`) | `26` |

**One endpoint.** Up to 4.2 there was a second one, with the repository's earlier name (`PoolFlamingo/proxy-builder`), to cover the moment of the rename. The repository is already `PoolFlamingo/tapete`; GitHub redirects the earlier URL, which is what installed copies that only know that one depend on. The test `updater_configuration_is_valid` pins the URL. 🛑 Never create a repository under the earlier name: GitHub would drop the redirect.

The plugin is registered in `src-tauri/src/lib.rs` (`tauri_plugin_updater::Builder::new().build()`) and the `AppUpdater` state is `.manage`d there. It is **not** exposed to the webview: `src-tauri/capabilities/default.json` has no updater permission, so the page cannot call the plugin, only the four app commands. This follows the rule that all network work is done by Rust ([Architecture](Architecture)).

## Rust side

### Module `src-tauri/src/updater.rs`

| Item | Role |
|---|---|
| `AppUpdater` | Managed state: `Mutex<Option<PendingUpdate>>`, where `PendingUpdate { update: Update, downloaded: Option<DownloadedPackage> }` holds the found update and, once downloaded, the package: `DownloadedPackage::Memory(Vec<u8>)` on desktop (kept in memory until installed) or `DownloadedPackage::Apk(PathBuf)` on Android (the APK written in `app_cache_dir/actualizacion/`: it weighs tens of MB and the system installer reads it from a file) |
| `current_state(app)` → `UpdateStatus { supported, current, systemInstalls }` | `supported()` is `!cfg!(debug_assertions) && (bundle_type().is_some() || is_android())`: false in dev builds and for binaries that do not come from an installer (Android has no bundle type: the APK is its only package). `systemInstalls` is true on Android: the system installer asks for confirmation and relaunches the app, there is no "restart" |
| `search(app, state)` → `Option<UpdateInfo>` | Builds the updater (with an `on_before_exit` hook that saves the window state), on Android sets the target `android-<arch>` (`std::env::consts::ARCH`, so `android-aarch64`), calls `check()`, stores the pending update; when already up to date on Android it deletes a previously downloaded APK. Returns `ErrorCode::Unsupported` if unsupported. `UpdateInfo { version, current, notes, date, needs_permission }`; `needs_permission` is true when the bundle type is `Deb` or `Rpm` |
| `download(state, cache, version, on_progress)` | Downloads the package for that exact version (`AppUpdater::update(version)` returns `NotFound` if a later check replaced it) while reporting `(done, total)`; the plugin verifies the signature during download. On Android the bytes are then written to `app_cache_dir/actualizacion/Tapete_<version>.apk` (`apk_path`) after emptying that folder (only one APK fits) |
| `install(app, state, version)` | Takes the package, runs `update.install` inside `spawn_blocking` (a `.deb`/`.rpm` install waits for the `pkexec` password), restores the pending update on failure so the user can retry (e.g. cancelled password), and on success calls `app.request_restart()` so exit events run and the window-state plugin saves the window |
| `install_android` (private) | Android's `install`: looks for the downloaded APK of that version, **checks the minisign signature again** (`update.verify`) and hands it to `android::install_apk`. No restart. The package stays if the person cancels the system installer, so they can press Install again. If the system does not yet let the app install packages, the plugin opens the "install unknown apps" setting of the app and Rust answers `Unsupported` with `reason: install_permission`: the person allows it, comes back and presses Install again |
| `error(e)` | Maps plugin errors: network errors to `Network`; `ReleaseNotFound`/`TargetNotFound`/`TargetsNotFound` to `NotFound` (no `latest.json` on the latest release, or no package for this installer type); `AuthenticationFailed` to `Cancelled`; `Io` to `Io`; the rest to `Internal` |

Install method per installer type: the module documents that it downloads the package of the installer the app was installed with (`.deb`, `.rpm`, AppImage, NSIS, MSI or `.app`) and verifies its signature. `.deb`/`.rpm` are installed through `pkexec` (system password prompt; `needs_permission`), and on Windows the installer closes the app itself and relaunches it (hence the `on_before_exit` window-state save). **Inferred:** AppImage and macOS `.app` are replaced in place by `tauri-plugin-updater`; the exact mechanics live inside that plugin, not in this repository. On Android the plugin looks up and downloads (with the signature checked) but does not install: that is the system installer's job, as above.

### Testing the updater in an emulator: `local-update`

The only Cargo feature of the app crate. With it, the updater reads the `latest.json` at the URL in `TAPETE_ACTUALIZAR_URL` (at run time or, failing that, the value present when compiling) instead of GitHub's, so an emulator (x86_64, hence the `android-x86_64` target) can update from a file served on the development machine. 🛑 It is never turned on by default, by CI, by the workflow or by `package.json`: a test (`test_feature_is_never_on_by_default`) reads `Cargo.toml`, `ci.yml`, `release.yml`, `package.json` and `tauri.conf.json` and fails if the feature or a `default = [` appears. Without it an update URL cannot be changed in a release build.

### Commands `src-tauri/src/commands/updater.rs`

| Command | Behaviour |
|---|---|
| `update_status` | Returns `UpdateStatus` |
| `update_check` | Returns `Option<UpdateInfo>` |
| `update_download(version)` | Emits `update://progress` with `UpdateProgressEvent { done, total }` (`total` is 0 when the server does not say) |
| `update_install(version)` | **Busy guards**, both before doing anything. First the game: if `AppState::has_game()` (a session in `AppState.table`, even if the user is on another tab) it returns `Busy` with `params.reason = "game_open"`, which `src/lib/errors.ts` (`REASONS.Busy.game_open`) shows as "A game is open: finish it or leave the table to update.". Then `AppState::is_busy()`: true while any `RunningJob` guard from `AppState::start_job()` is alive (export, resolving a list, OCR batch, design batch, downloads, game preparation; see `commands/export.rs`, `cards.rs`, `identify.rs`, `design.rs`, `sources.rs`, `table.rs`, `net.rs`) or a game is open; that `Busy` has no `reason` and shows the general "A job is running; wait for it to finish.". Test `app_is_busy_with_a_game`. Why: restarting in the middle of a PDF export would lose it, and in the middle of a game would close it under the player (it is saved, but the session ends) |

The four commands are registered in `src-tauri/src/lib.rs` and typed in `src/lib/ipc.ts` (`update_status`, `update_check`, `update_download`, `update_install`; event `update://progress`). `UpdateInfo`, `UpdateStatus` and `UpdateProgressEvent` are exported to `src/bindings/` by ts-rs.

## Frontend side

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> checking: search()
    checking --> upToDate: no update
    checking --> available: found
    checking --> idle: error (no info)
    available --> downloading: download()
    downloading --> ready: package downloaded
    downloading --> available: error
    ready --> installing: install()
    installing --> ready: error (retry)
    installing --> [*]: app restarts
```

(`upToDate` is the step `"up-to-date"`.)

### `src/stores/update-store.ts` (`useUpdate`)

State: `supported: boolean | null`, `current`, `step` (`"idle" | "checking" | "up-to-date" | "available" | "downloading" | "ready" | "installing"`), `info`, `progress` (0-100 or `null`), `error` (a raw `AppError`, translated by `message`).

| Action | Details |
|---|---|
| `start()` | Asks `update_status` once and caches; any failure means unsupported |
| `search()` | No-op while busy (`checking`, `downloading`, `installing`); if already `ready`, returns the info without searching again (a downloaded package is kept until restart); otherwise calls `update_check` |
| `download()` | Only from `available`. Subscribes to `update://progress` **before** calling `update_download`, converts to a percentage, and unsubscribes in `finally` |
| `install()` | Only from `ready`. Calls `saveNow()` (flush the deck autosave) **then** `update_install`. With the table open it only sets `onLeaveTable` and returns (see "Updating with a game open" below). If it returns after `update_install`, it failed: the step returns to `ready` and the error is thrown. On success the app restarts and this never returns |

### `src/features/shell/auto-update.tsx`

| Export | Behaviour |
|---|---|
| `useAutoUpdate()` | Mounted once in `src/App.tsx`. If the `autoUpdate` preference is on (default `true`, in `ui-store`), waits 8 s after start (`FIRST_CHECK_MS`, so the app is fully up), then runs a round (`start`, `search`, `download`) and repeats every 6 h (`CHECK_EVERY_MS`). No network or no release means silence |
| `useUpdateNotices()` | Mounted once in `App`. Subscribes to the store and shows a toast with id `update`: a loading toast with the percentage while downloading, a persistent success toast with a "Restart" action when ready (text differs when a password will be asked), and an error toast if the download fails. Works for automatic and manual downloads |
| `UpdateButton()` | Top-bar button visible only when a version is `ready` or `installing` |
| `UpdateDot()` | Dot on the Settings button: amber and pulsing while downloading, accent colour when ready |
| `useSettingsNotice()` | Tooltip text for the Settings button |

### Android

The same store and screens serve Android, with `systemInstalls` changing the words and one step: "Install" instead of "Restart" (toast action, Settings button), and no restart, so after `update_install` returns the step goes back to `ready` (the system installer is on screen; if the person cancels it they can press Install again). The first time, `Unsupported` with `install_permission` shows its own sentence ("Android needs your permission to install the update: its setting has been opened. Allow installing apps from Tapete, come back and tap "Install" again"). Installing with the game table open still waits until the table is left (see below); Rust also answers `Busy` there.

The flow, end to end: check (the target `android-aarch64` of `latest.json`) → download to `app_cache_dir/actualizacion/` with the minisign signature checked → Install → signature checked again → system installer (after the "install unknown apps" setting the first time) → Android verifies that the signing key and a higher `versionCode` match → the app is replaced and relaunched. Android requires the same signing key and a larger `versionCode`; the minisign signature is a second barrier. Library, lists, history and network identity survive an update (they live in the app's data folder).

### The fixed Windows installer (`src/lib/first-update.ts`, `src/features/shell/first-update.tsx`)

The website always offers the `.exe` of **one** version, not of the latest. The installers are not signed for Windows, and SmartScreen ("Windows protected your PC") trusts an unsigned file only by how many people have run that exact file, so every release started from zero. The app makes up for the old version: `FirstUpdateGate` wraps `<App />` in `main.tsx` and, on Windows, updates it **before** mounting it.

| Case (`decideFirstUpdate`) | When | What happens |
|---|---|---|
| `fresh` | Nothing of ours in `localStorage` (`FRESH_INSTALL`, looked at in `storage-keys.ts` because it is the first module to run) | It checks, downloads and installs without asking. "Open without updating", no connection or any failure open the app as it is, and the usual loop goes on |
| `older` | `tapete.lastVersion` is newer than this version: somebody uninstalled, kept the data and installed the fixed `.exe` again | The same, but if it cannot update it does **not** open by itself: this version does not know what a newer one wrote and would save the decks without it. "Try again" or "Open anyway" |
| `none` | Everything else, and every other system | The app opens at once |

- While it lasts `App` is not mounted: no deck is opened and the autosave does not run.
- `runFirstUpdate` (`first-update-run.ts`) never waits for ever: 10 s for the check, 30 s without the percentage moving, 60 s for the installer to close the app (`LIMITS`). If the app is opened meanwhile, the download goes on and ends in the usual "Restart" notice.
- `tapete.firstUpdateAttempt` notes the version about to be installed: if the app starts again without having it, it does not try by itself a second time (it would restart for ever).
- An older version never lowers `tapete.lastVersion`.

### Smart App Control: what the fixed installer does not solve

Smart App Control (some Windows 11 computers) is another block. It asks Microsoft's cloud about each program and, if it is not known, only lets it run with a valid signature from a trusted certificate authority. There is no button to go on and no exception for one program.

- The fixed installer gathers reputation only for that file. Once Tapete updates itself, its executable is a new file nobody knows, so an installed copy can be blocked too.
- Only a code-signing certificate ends it. It has to sign the executable and the uninstaller inside the installer, not only the installer.
- 🛑 Whoever adds the signing: Tauri writes the kind of installer into the executable just before packing it, which breaks a signature made earlier, and `updater::supported()` depends on that mark (`bundle_type()`). So it is signed after the mark, or the app stops updating itself. The updater's `.sig` is made last, over the installer already signed.

🛑 What this asks of every release: the fixed version must be able to jump straight to the latest one. So the signing key and the address of `latest.json` cannot change, and **a migration must not stop an earlier version from opening the database** (`AppState::open` runs before the screen: if it fails, the app never gets to update itself). Before a big release, try the jump from the fixed installer.

Which version is fixed is said by `WINDOWS_INSTALLER_VERSION` on the server; it has to be one that carries this code.

### Interaction with closing the window

Closing the window while an update is `downloading` or `installing` asks for confirmation (`ConfirmClose`, reason "An update is being downloaded or installed."; an update that is only available or already `ready` does not count). In the other direction, the close guard does not block updating: "Restart and update" saves the deck itself and restarts from Rust with `request_restart`, which does not go through the window close request. Inferred: from Tauri's behaviour; not exercised end to end. See [Settings and Shell](Settings-and-Shell).

### Updating with a game open

The install does not refuse and give up: it waits for the player to leave the table and then runs by itself.

- `install()` does not call `update_install` while the table is open (`useTable.isActive`): it sets `onLeaveTable` and returns, with no error and no restart. `useUpdateNotices` toasts "It will be installed when you leave the table." and `UpdateButton` stays disabled, with that same text as its tooltip. The same happens when the screen did not know about the game and Rust refuses with `Busy` `reason: game_open`: the store takes that refusal as «wait» (`waitsForGame`), not as a failure.
- When the table closes (`useTable.isActive` goes from true to false: `leave()` in `features/table/connection.ts` after `table_leave`, both "Save it for later" and "End it", or the host closing the game for a guest), the same hook calls `install()` again: it saves the deck, installs and restarts. If that fails it is toasted like any other install error.
- Checking and downloading are not blocked: with auto-update on, the new version is downloaded during the game and only the install waits.
- The Rust guard stays as a safety net (`update_install` still returns `Busy` with `reason: game_open`, test `app_is_busy_with_a_game`): the app never restarts under a game, even if the screen asked at the wrong time.
- A replay opened from the history also lives in `AppState.table`, so it also holds the install back. Watching an online game as a spectator lives in `AppState.spectator`, which `has_game()` does not look at, so it does not.
- Inferred: a game that has just ended but is still on the table keeps the install waiting, because the table only closes when the player leaves it.

### `src/features/settings/updates.tsx`

`Updates` (card in the Settings dialog): "Check now" (manual check; if `autoUpdate` is on it also downloads), the auto-update switch, a status line, "Download {version}" when `available`, "Restart and update" when `ready`, a progress bar, the translated error, and the release notes in a `ScrollArea`. If `supported === false` it explains that updates exist only in the installed app. `RestartToUpdate` repeats the restart button in the dialog header. Tested by `src/stores/__tests__/update-store.test.ts`.

## Operational checklist and gotchas

| Situation | What to know |
|---|---|
| First updater-enabled version | Versions before 2.4.0 have no updater; users install 2.4.0 by hand once |
| `latest.json` missing from the draft | Secrets `TAURI_SIGNING_PRIVATE_KEY` absent or the build failed; `release.mjs` aborts at step 7 |
| Draft not published | Installed apps see nothing (GitHub "latest" ignores drafts) |
| Update on Linux packages | `.deb`/`.rpm` need `pkexec` and show the password prompt on restart |
| Updating during an export or with a game open | `update_install` returns `Busy` (with a game, `reason: game_open` and its own message); with the table open the screen does not even ask: the install waits and runs when the player leaves the table (see "Updating with a game open" above, [Game Table](Game-Table)) |
| Dev builds | `supported` is false; Settings says updates are available only in the installed app |
| Changing the key or endpoint | Breaks all installed copies; the guard test fails first |
| Four version files | Keep them in sync; only `release.mjs` should change them |
| Files in the release | 19 with macOS, 13 without it; `release.mjs` aborts if the APK or its `.sig` is missing |
| Android key lost or changed | Nobody can update over an installed app; reinstalling deletes the library. Keep the keystore and its password in two places |
| `android` job failing the first time | It had only been run locally before: SDK package names, Gradle cache or the secrets are the usual causes. Re-run only the failed job and read its log first. `pnpm release` itself goes on without the APK when only that job fails (step 6) |
| Android and unknown sources | The first update asks for "install unknown apps" for the app (Tapete from 4.0.0, Proxy Builder before); some manufacturers put the setting elsewhere, and Play Protect may say "app not recognised": Install anyway |
| Installing 4.0.0 over Proxy Builder | The installers remove the old package or installation (see "From Proxy Builder to Tapete"); data, identity and links stay. Check it on each system the first time |
| Lockfile and `packageManager` | Commit the lockfile with the `packageManager` it was generated by, or the release CI install (`--frozen-lockfile`) fails |
| macOS jobs cancelled without steps | GitHub had no Mac free; `release-macos-retry.yml` starts them again by itself (see "macOS goes apart") |
| A published version without macOS | Normal for a while: it is added when it finishes. If `release-macos` failed for real, fix it for the next version; Macs stay on the one they have |
| Re-running failed jobs | Transient network failures in matrix legs can be re-run in GitHub Actions; the draft collects whatever legs have uploaded |

## See also
- [Rename to Tapete](Rename-to-Tapete)

- [Testing and CI](Testing-and-CI), [Development Setup](Development-Setup)
- [Settings and Shell](Settings-and-Shell), [State Stores](State-Stores)
- [IPC and Error Handling](IPC-and-Error-Handling), [Rust App Layer](Rust-App-Layer)
- [User Guide](User-Guide), [Game Table](Game-Table), [Online Play](Online-Play)
- [Mobile](Mobile)
