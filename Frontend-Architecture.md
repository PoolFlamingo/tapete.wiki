# Frontend Architecture

**English** · [Español](Arquitectura-del-frontend)

The frontend is a React 19 + TypeScript single-page UI served inside the Tauri 2 WebView (WebKitGTK on Linux). It only paints and holds screen state: parsing, Scryfall, layout geometry, image processing, PDF and statistics all live in Rust (see [Architecture](Architecture)). This page describes how the UI is assembled, the shared components, the `src/lib` helpers, the tooling configuration and the UI policies (text selection, scrolling, native tooltips, WebKitGTK workarounds).

## Boundaries and non-negotiable rules

| Rule | Where it is enforced / implemented |
|---|---|
| The UI talks to Rust only through `call()` / `on()`, never a bare `invoke`. | `src/lib/ipc.ts` (`Commands`, `Events`, `call`, `on`). |
| One geometry for screen and paper: positions come from Rust's `PagePlan`, the UI never recomputes them. | `src/stores/plan-store.ts` (`usePlan`), see [Layout Engine](Layout-Engine). |
| The web view never goes to the internet; all network is done by Rust. The one exception is the tweakcn community gallery, shown in an iframe of the themes dialog (`frame-src https://tweakcn.com` in the CSP); the theme itself is still downloaded by Rust. | `src-tauri/tauri.conf.json` CSP (`connect-src: ipc: http://ipc.localhost`); see [External Sources](External-Sources). |
| All user-visible text goes through `t("<English source>")`. | `src/components/language-provider.tsx`, `scripts/check-translations.mjs`; see [Internationalization](Internationalization). |
| Scrolling uses the shared `ScrollArea`, never `overflow-auto`. | `src/components/ui/scroll-area.tsx`. |
| No native `title=` tooltips; use `<Tooltip>` / `<WithTooltip>`. | `scripts/no-native-title.mjs` (`pnpm check:title`) and the runtime net `src/components/native-tooltips.tsx`. |
| Text is not selectable except inside inputs and "copy boxes" (`select-text`). | `src/index.css` (`@layer base`). |
| Shared types come from Rust (`#[derive(TS)]`), generated into `src/bindings/` and never hand-edited. | `pnpm bindings`; see [IPC and Error Handling](IPC-and-Error-Handling). |

## Source map

| Path | Responsibility |
|---|---|
| `src/main.tsx` | Bootstrap: provider tree, pre-mount theme, window show. |
| `src/App.tsx` | Mounts `AppShell` (four views) plus every global dialog; starts the boot hooks. |
| `src/components/` | Shared, non-feature components (providers, `ConfirmDialog`, `LoadState`, `fields.tsx`, `ErrorBoundary`, `NativeTooltips`, `LanguagePicker`, `Emoji`/`Flag`). |
| `src/components/ui/` | shadcn-style primitives on top of `radix-ui` (see table below). |
| `src/lib/` | Pure helpers and the IPC layer (`ipc.ts`, `image-url.ts`, `deck-ops.ts`, `cards.ts`, `jobs.ts`, `dialogs.ts`, `live-image.ts`, `errors.ts`, `languages.ts`, `by-language.ts`, `themes.ts`, `initial-theme.ts`, `installed-themes.ts`, `use-busy.ts`, `SmoothScroll.ts`, `stored-prefs.ts`, `utils.ts`). |
| `src/stores/` | Zustand stores, see [State Stores](State-Stores). |
| `src/features/<area>/` | Screens per area: `decklist`, `preview`, `export`, `variants`, `card-editor`, `library`, `stats`, `set-browser`, `shell`, `settings`, `design`, `search`, `recognize`, `tutorial` (the guided tours, see [Tutorials](Tutorials)), `table` (the game table, see [Game Table](Game-Table)), `friends` (friends, messages and invitations, see [Friends and Messages](Friends-and-Messages)), `transfer` (send and receive decks, see [Deck Sharing](Deck-Sharing)). |
| `src/i18n/` | Interface dictionaries, one folder per language (`<code>/`, one JSON file per area, merged by the loader), the pure translator `translate.ts`, the lazy loader `load.ts`, the types `types.ts` and the translators' glossary `GLOSSARY.md`. See [Internationalization](Internationalization). |
| `src/assets/emoji/` | The Noto Color Emoji images the UI uses (flags of the language picker), with `sources.json` and `LICENSE.md`. See "Emoji and flags" below. |
| `src/bindings/` | Generated TS types from Rust (do not edit). |
| `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles/` | Tailwind 4 entry, theme palettes, local fonts, skins and materials, see [Themes and Skins](Themes-and-Skins). |
| `src/hooks/use-frame-focus.ts` | Returns focus from an `<iframe>`/`<embed>` viewer to the dialog so `Esc` keeps working. |

## Boot sequence

`src/main.tsx` does, in order:

1. In production only (`!import.meta.env.DEV`), a bubbling `contextmenu` listener calls `preventDefault()` unless the event is already `defaultPrevented` (so Radix context menus on cards still work, but the WebView's "Reload / Inspect" menu never shows).
2. `prepareInstalledThemes()` (`src/lib/installed-themes.ts`): injects the CSS of installed tweakcn themes and appends them to `THEMES` **before** React mounts, because `ThemeProvider` only accepts a stored theme that is in `THEMES`.
3. `applyThemeBeforeMount()` (`src/lib/initial-theme.ts`): writes `data-theme`, the `dark` class and the skin/background/material attributes on `<html>` so the very first paint already has the right colours (no white flash).
4. `loadDictionary(readLanguage())` (`src/i18n/load.ts`) and, when it settles (`finally`), `mount()` renders the provider tree (below). Only English is in the main bundle; awaiting the chosen language's chunk before the first render avoids a flash of English text. If it fails to load, the app mounts anyway and the strings fall back to English.
5. Meanwhile (without waiting for the dictionary or a paint) `showWindow()` calls `getCurrentWindow().show()`. The window is created hidden with a dark background in `tauri.conf.json` (`visible: false`, `backgroundColor`), because WebKitGTK gives no animation frames (`requestAnimationFrame`) to a hidden window and waiting for a paint made the window appear ~3 s late. Rust also shows it on `PageLoadEvent::Finished` and a 3-second fallback thread in `src-tauri/src/lib.rs`; the window-state plugin is configured to **not** persist visibility.

```mermaid
flowchart TD
    A["React.StrictMode"] --> B["ErrorBoundary"]
    B --> C["LanguageProvider"]
    C --> D["ThemeProvider"]
    D --> E["SmoothScrollClient"]
    D --> F["TooltipProvider"]
    F --> G["App"]
    F --> H["Toaster (sonner)"]
    F --> I["NativeTooltips"]
    G --> J["AppShell: header + view"]
    G --> K["Global dialogs: AddCard, Variant, Link, CardEditor, Stats, SetBrowser, ..."]
```

Why this order:

- `ErrorBoundary` wraps everything so a render error shows a recovery screen instead of a blank window. Because it sits **outside** `LanguageProvider`, it cannot use `useLang()`; it uses `standaloneTranslation` (same dictionary, reads `tapete.lang` directly).
- `LanguageProvider` is outside `ThemeProvider` because `initial-theme`/theme code needs no language, but any dialog needs both.
- `TooltipProvider` encloses `App` so every `Tooltip` shares one delay (`TOOLTIP_DELAY`, 700 ms, defined only in `src/components/ui/tooltip.tsx`; `skipDelayDuration` is forced to 0 so Radix never opens a second tooltip instantly).

## `App.tsx`: views and global dialogs

`App()` calls three hooks and renders `AppShell` plus the always-mounted dialogs:

- `useInitialDeck()` (`src/features/shell/use-initial-deck.ts`): starts `startAutosave()` and `startPlan()`, opens the last deck (or creates one), re-renders stale design thumbnails when a deck opens (`rebuildThumbnails`), and installs the global `Ctrl/Cmd+Z` / `Ctrl/Cmd+Shift+Z` undo/redo (ignored inside inputs, textareas and `contenteditable`).
- `useAutoUpdate()` and `useUpdateNotices()`: auto-update loop and its toasts (see [Settings and Shell](Settings-and-Shell)).

There is **no router**. `AppShell` (`src/features/shell/app-shell.tsx`) switches on `useUi().view` (`"deck" | "library" | "search" | "design" | "table"`, type `View` in `src/stores/ui-store.ts`):

| `view` | Content |
|---|---|
| `deck` | Three resizable panels: `DecklistPanel` (left, [Decklist Panel](Decklist-Panel)), `PreviewPane` (centre, [Live Preview](Live-Preview)), `ExportPanel` (right, [Export](Export)). |
| `design` | `DesignScreen` ([Designer UI](Designer-UI)). |
| `library` | `LibraryScreen` ([Deck Library](Deck-Library)). |
| `search` | The card search ([Card Search](Card-Search)). |
| `table` | `TableScreen` ([Game Table](Game-Table)): the entrance or the table. The deck name is hidden in the header on this view, as on the Library. Leaving it keeps the game open in Rust and saves it. |

Dialogs (`AddCardDialog`, `VariantDialog`, `LinkDialog`, `BatchLinkDialog`, `CardEditorDialog`, `MoveToDialog`, `TokensDialog`, `StatsDialog`, `SetBrowserDialog`, `CollectionsDialog`, `ResourcesDialog`, `BatchDialog`, `PngDialog`) are mounted once in `App` and driven by `useUi().dialog` (a discriminated union `DialogName` with `kind`), opened with `useUi.getState().open({ kind: ... })`. `SyncThemes` is also mounted here (loads installed themes from Rust). The Settings dialog is local state in `AppShell`.

Because stores and boot hooks live in `App`/`AppShell`-independent modules, switching view does not reset the deck, the plan or the autosave. The one exception to "switching is free" is the Design view: leaving it with the card unsaved asks first, because `DesignScreen` unmounts and its draft would be lost (`changeView` in `AppShell`, [Settings and Shell](Settings-and-Shell)). `AppShell` also mounts `ConfirmClose`, the guard that asks before the window closes.

## Panel layout

`react-resizable-panels` v4 is wrapped by `src/components/ui/resizable.tsx` (`ResizablePanelGroup`, `ResizablePanel`, `ResizableHandle`). Layouts are persisted by `useDefaultLayout({ id, storage: localStorage })`:

| Layout id (localStorage) | Owner |
|---|---|
| `tapete.paneles` | `AppShell` deck view: panels `left` (default 22, min 260 px), `center` (min 360 px), `right` (default 22, min 260 px). |
| `tapete.panel-lista` | Inside `DecklistPanel`. |
| `tapete.paneles.disenar` | `DesignScreen`. |

The panel ids inside those saved layouts were Spanish in 4.1; `upgradePanelLayouts` (`src/lib/stored-prefs.ts`, called by `main.tsx` before the first render) rewrites them, so saved sizes survive the update. The keys themselves are unchanged.

`src/index.css` widens the invisible grab zone of every `[data-slot="resizable-handle"]` to 12 px (the visible line stays 1 px) and keeps the grip dots always visible, so users discover the columns are resizable.

## Shared components (`src/components/ui`)

These are shadcn "new-york" components (config in `components.json`, lucide icons, `@/` alias) customised for the project. This folder is read-only and is the only place that still imports `lucide-react`; everything else draws icons with `<Icon>` (see [Icons](Icons)). All use `data-slot` attributes; the skins and materials in `src/styles/` target those slots.

| Component | Notes |
|---|---|
| `button.tsx` | `cva` variants/sizes (`xs`, `icon-xs`, `icon-sm`...). Defaults `type="button"` so a button inside a `<form>` never submits unless it is the explicit submit button. |
| `dialog.tsx` | `Dialog*` family. `DialogContent` implements the **exit protocol** (see below). `DialogBody` is the scrollable body (uses `ScrollArea`). `DialogForm`, `DialogCancel`, `DialogClose`. |
| `dialog-exit.ts` | `DialogExitContext` context and `useDialogJob(active, interrupt)`: declare a running job inside a dialog. |
| `form.tsx` | `Form`: the only allowed `<form action>`; cancels React 19's automatic `form.reset()` after an action (it would make Radix Checkbox/Switch revert to their mount value). Registers the running action with the dialog and passes an `AbortSignal` as the action's 2nd argument. |
| `scroll-area.tsx` | Radix `ScrollArea` with WebKitGTK fixes (below). Props `viewportClassName`, `viewportStyle`, `onViewportChange(el)`. |
| `tooltip.tsx`, `with-tooltip.tsx` | Tooltip primitives and the `WithTooltip` helper. |
| `resizable.tsx` | Panel group wrapper. |
| `sonner.tsx` | `Toaster`; theme comes from `useTheme().resolvedMode` (no `next-themes`); every toast has an inside close button. |
| `select.tsx`, `dropdown-menu.tsx`, `context-menu.tsx`, `popover.tsx`, `tabs.tsx`, `toggle.tsx`, `toggle-group.tsx`, `switch.tsx`, `slider.tsx`, `checkbox.tsx`, `input.tsx`, `progress.tsx`, `card.tsx`, `empty.tsx` | Standard primitives. `input.tsx` enables spell-check for plain text inputs unless the class contains `font-mono`. |
| `bar-chart.tsx`, `stacked-chart.tsx` | Hand-rolled SVG charts used by [Statistics](Statistics) (no chart library). |

Non-`ui` shared components:

| Component | Purpose |
|---|---|
| `src/components/fields.tsx` | Compact panel controls in house density: `FieldSection` (collapsible, remembers open state in `tapete.seccion.<id>`), `Row` (a label with its control; `help` goes through `WithHelp`, and `stackOnMobile` puts the label above the control on a phone and lets a long label wrap with touch, changing nothing on desktop), `NumberField` (free typing, commit on blur/Enter, clamp + step rounding, arrow keys, Shift = x10), `SwitchRow`, `SelectField`, `SliderRow` (`onDrop` fires on commit for expensive re-renders). |
| `src/components/contextual-content.tsx` | `ContextualContent`: `ContextMenuContent` that ignores `pointerup`/`click` for 250 ms after opening, so the right-click release that opened the menu does not trigger the item under the cursor. The opening time is set by a stable ref callback when Radix mounts the content node, not when the wrapper renders (the wrapper renders with the menu closed). Used by the slot menu, the deck menu and the game table menus. On closing it does not take the focus from whoever already has it: Radix gives it back when the menu unmounts, after its exit animation, and by then the dialog an option opened already has it in its field. `AdaptiveDialog` covers the other half: while the menu closes, its focus trap refuses the focus to an `autoFocus` field in the `focusout`, so the dialog remembers who asked and gives it to that field on opening. A number field uses `lib/select-on-focus.ts`, because on Linux the input method undoes the selection just after the focus. |
| `src/components/confirm.tsx` | `ConfirmDialog`: short confirmation dialog (`destructive` variant, closes itself before calling `onConfirm`). Optional `alternativeAction: { text, onClick }` adds a third, safe button on the right ("Save and continue"): it is the focused one, variant default, and the main action stays in the middle (outline unless `destructive`). `onClick` returns `Promise<boolean> | boolean`, "did it work": on `true` the dialog closes, on `false` it stays open (whoever failed already showed the error). While it runs every button is disabled (spinner on the alternative) and the dialog cannot be dismissed, so a second click or Esc cannot interrupt a save. Used by the Design view and the shell ([Designer UI](Designer-UI), [Settings and Shell](Settings-and-Shell)). |
| `src/components/load-state.tsx` | `LoadState`: what a list shows while it loads (a spinner and "Loading…") or when it failed (`message(error)` and "Retry"); it takes the height through `className` so the content that replaces it does not make the dialog jump. Used by the game history lists. |
| `src/lib/use-busy.ts` | `useBusy()` → `[busy, wrap]`: for buttons that start something slow (create or enter a room, invite, start). `wrap(f)` sets `busy` while `f` runs and ignores a new call until it ends, so a double click does not do it twice. |
| `src/components/error-boundary.tsx` | Class error boundary with "Back" / "Reload window". Tells the user decks are safe in the local library. |
| `src/components/stacking-toggle-group.tsx` | `StackingToggleGroup`: a `ToggleGroup` for options with long texts, in one row if they fit and otherwise in a column (below). |
| `src/components/sliding-tabs.tsx` | `SlidingTabs`: the highlight of the chosen tab slides from the previous one, in every segmented control and tab bar (below). |
| `src/components/native-tooltips.tsx` | Runtime net for native `title` (below). |
| `src/components/smooth-scroll-client.tsx` | Mounts `SmoothScroll` according to the "Smooth scroll" setting. |
| `src/components/theme-provider.tsx`, `language-provider.tsx` | Inherited providers; see [Themes and Skins](Themes-and-Skins) and [Internationalization](Internationalization). |
| `src/components/language-picker.tsx` | `LanguagePicker`: a `Select` of languages (flag + native name, each item with its own `lang` attribute), defaulting to all of `LANGUAGES`. Used for the interface language (Settings) and the design language (export panel, Design preview). |
| `src/components/emoji.tsx` | `Emoji`, `Flag`, `emojiUrl`, `notoName`, `flagOf`: emoji and flags as Noto images (below). |
| `src/components/icon.tsx` | `Icon`: any Iconify icon by id (`lucide:crown`, `game-icons:crossed-swords`), bundled or fetched through Rust; see [Icons](Icons). |
| `src/components/icon-picker.tsx` | `IconPicker`: the Iconify icon picker (collection, "All collections" search, filter, paging); see [Icons](Icons). |

### The dialog exit protocol

`DialogContent` (`src/components/ui/dialog.tsx`) decides whether leaving a dialog needs a confirmation. All four exits (Esc, click on the backdrop, the X, and exit buttons `DialogCancel`/`DialogClose`) go through one function, `requestExit`. It asks "Interrupt what is running?" if:

- a `Form` action inside is running, or a job is declared via `busy` prop / `useDialogJob`; on "yes" the action's `AbortSignal` fires; or
- the user typed something: trusted `input` events and trusted clicks on checkbox/switch/radio inside **this** dialog count, except inside `[data-filter]`, sliders, ranges and `input[type=search]` (searching/moving is not "unsaved data"). Pass `unsavedChanges={false}` for dialogs that stay open after saving or have nothing to lose (e.g. `ConfirmDialog`, the Settings dialog).

Closing because a job *finished* (the action calls `onClose`) is parent state, not a user exit, so it never prompts.

The exit protocol only covers closing **one dialog**. Closing the **whole app** is a separate guard (`ConfirmClose`, [Settings and Shell](Settings-and-Shell)) that needs to know which open dialogs have a running process or unsaved typing. `DialogContent` cannot report that itself: `src/components/ui/` files are read-only (inherited, not edited), so each dialog that cares declares it with `useCloseGuardState({ inProgress, unsaved })` from `src/lib/open-dialogs.ts`, passing the same values it gives `DialogContent` as `busy` / `unsavedChanges`. Convention for a new dialog with a long process or its own unsaved state: pass both to `DialogContent` and call the hook in the component that renders it.

### The highlight that slides between tabs

`SlidingTabs` is mounted once in `main.tsx` and draws nothing by itself. A `MutationObserver` on `aria-checked` and `aria-selected` sees one tab turn off and another turn on in the same change, before it is painted, so every `ToggleGroup` and `TabsList` gets the effect without any code of its own and `components/ui/` stays untouched. A tab bar written by hand asks for it with `data-sliding-tabs` on its group (the deck's tabs on the phone).

- **A lit copy, clipped.** While it slides (220 ms), a copy of the group with all its tabs lit lies on top, and what is animated is its `clip-path`. Moving a background behind the labels was tried first: a label is then for a moment in the colour of the wrong background and cannot be read. With the clip, each letter changes colour where the edge passes.
- **Shape.** In a joined group only the ends are rounded, so on its way the highlight is rounded on all four corners (`cornersOnTheWay`) and takes the shape of the new tab on arriving. It fills only the inside of the tab's frame (`filledBox`), and so the last frame matches the state at rest.
- **At rest there is nothing.** The copy is removed and each tab paints itself with its theme and skin. If the group moves, changes width or goes away meanwhile, the slide ends at once. A new choice half way starts from where the highlight is.
- **Where it does not slide.** If the two tabs are not in the same row or column (`inLine`), the highlight would cross over others, so text and background fade together instead. Nor in the tabs that are separate buttons, each with its own frame (the life screen and the full hand of the phone). The phone's bottom bar has no background to move: its colour fades.
- **Less motion.** Nothing moves if the system asks for reduced motion or, at the table, with "Reduce animations".

The geometry (`src/lib/tab-slide.ts`) is pure and has its own tests.

### One row or a column, never two rows

A group of tabs is never split in two rows: a joined control broken in the middle has loose corners and frames and no longer reads as a single choice. Neither a `ToggleGroup` nor a `TabsList` carries `flex-wrap`. Options with long texts use `StackingToggleGroup`: how to send a deck, whether to receive it and what to do with the one already here ([Deck Sharing](Deck-Sharing)).

- **It measures itself.** Whether the options fit depends on the language, on the size each one shows and on the width of the dialog. So on every render, when its width changes and when a font arrives, it is laid out as a row and measured before painting; if something is left out, it gets `data-stacked`. It always measures the row, never what it is showing, so it goes back to a row when there is room.
- **A column and not a horizontal scroll.** These are decisions: with a scroll, one of the options would be out of sight.
- **Its width does not depend on its content** (`w-0 min-w-full`). Inside a `ScrollArea`, whose inner `div` is a table, the row would widen its container and would always seem to fit.
- **The look** is in `index.css`, with `:where` so that a skin keeps ruling over its corners and frame. Hera also lowers the radius of the group in a column.

## `src/lib` reference

| File | Exports and role |
|---|---|
| `ipc.ts` | `Commands` interface (command name to `{ args, result }`, one entry per `#[tauri::command]`), `call<C>()`, `Events` interface (event name to payload, e.g. `"resolve://progress"`, `"export://done"`, `"update://progress"`) and `on(event, handler)` which lazily imports `@tauri-apps/api/event` and returns the unlisten function. Adding a Rust command means adding its row here; the compiler then checks name and types at every call site. |
| `errors.ts` | `isAppError`, `errorMessage(e, t)`: English source text per `ErrorCode`, translated with `t()` and interpolated with `AppError.params`; `REASONS` gives a text of its own to each known `params.reason` of `Rejected` (game table) and `params.code` of `Server`. See [IPC and Error Handling](IPC-and-Error-Handling). |
| `image-url.ts` | URL builders for the `tapimg://` protocol served by `src-tauri/src/protocol.rs`: `thumbnailUrl` (`r/<blob>/<b64url(PreviewParams)>/<width>`), `searchUrl` (`t/`), `designUrl` (`d/`), `layerUrl` (`c/`), `artUrl` (`b/`), `extraUrl` (`x/`), `tableUrl` (`m/`, game table images; `null` for the generic back, which the screen paints), `protocolRootUrl()` (base used by theme fonts, `f/`). `WIDTHS = [146, 244, 488, 672, 745, 1000]`. The base comes from `convertFileSrc("", "tapimg")` so it is right per platform (`tapimg://localhost/` on Linux/macOS, `http://tapimg.localhost/` on Windows). `encodeParams()` turns `PrintSettings` + `CardEdits` into `PreviewParams`. |
| `stored-prefs.ts` | The preferences 4.1 saved in `localStorage` had Spanish names and values; every reader passes what it parsed through here, which reads the old ones and rewrites them in English (`upgradeScreenPrefs`, `upgradeLibraryPrefs`, `upgradeThemes`, `upgradePanelLayouts`...). Only known names and values are renamed, never what a person typed. |
| `deck-ops.ts` | Pure list operations on `DeckCard[]`: `newId`, `moveCard`, `moveGroup`, `duplicateCards`, `removeEntries`, `insertCards`, `updateCards`, `emptySlots` (blank cards for "Add page"). No React/Tauri so they are unit-tested directly. |
| `cards.ts` | Card helpers: `backImage`, `customCard`, `nameFromFile` (strips folder, extension, numbering like `0001 - `, copy marks like `(1)`/`~2`), `MARKS` (labels of `DeckCard.mark`), `cardBadges(card)` (CUSTOM, `↩ EN`, LOWRES, PLACEHOLDER, MISSING, PROXY/DRAFT design badges), `listToReapply` / `applyReapplied` ("Reapply language"). |
| `jobs.ts` | `runJob(progressEvent, doneEvent, launch, onProgress)`: starts a long Rust job and wires its events (see below). |
| `close-guard.ts` | `pendingItems(unsavedDeck)` / `hasPendingWork(p)`: what would be lost or interrupted by closing the window (running job, update in progress, busy or unsaved dialog, unsaved card, deck that failed to save, a game open on the table). Reads the stores; used by `ConfirmClose`. See [Settings and Shell](Settings-and-Shell). |
| `open-dialogs.ts` | Registry of open dialogs' own state for the close guard: `registerDialog`, `dialogsState`, hook `useCloseGuardState({ inProgress, unsaved })`. |
| `dialogs.ts` | File dialogs that remember folders: `openForImport`, `saveForExport`, `chooseExportFolder`. Only entry point for file dialogs. See [Settings and Shell](Settings-and-Shell). |
| `live-image.ts` | Real-time preview helpers: `LatestLoad` (load one image at a time, only the last requested survives), `useLiveImage`, `useBurst` (is a value changing faster than every 250 ms?), `useThrottled` (throttle with trailing value). See [Live Preview](Live-Preview). |
| `form-factor.ts` | `useFormFactor()` / `currentFormFactor()` → `{ size: "desktop" \| "tablet" \| "phone", touch, horizontal }` and the `data-form-factor` / `data-touch` attributes on `<html>`. See "Format, touch and mobile" below and [Mobile](Mobile). |
| `platform.ts` | `getPlatform()`, `isMobilePlatform()`, `useIsMobile()`: whether this really is Android or iOS (from the `app_platform` command), as opposed to a narrow window. |
| `app-window.ts` | `useAppWindow()` (`complete`), `toggleFullscreen()` (queued), `minimizeWindow()`, `closeWindow()` and `initWindow()` (reads the window, follows its resizes and hooks F11; desktop only): see [Settings and Shell](Settings-and-Shell). |
| `long-press.ts` | The touch equivalent of the right click: `createDetector` (pure) and `useLongPress` (500 ms, 8 px). |
| `back.ts` | Android's back button: `registerBack`, `setDefaultBack`, `goBack()`, `bindBack()`. |
| `mobile-section.ts` | `backOnEscape`: back inside a section of a phone dialog returns to its list. |
| `lifecycle.ts` | `saveAll()` and `hookLifecycle()`: save the deck and the open card when the app goes to the background. |
| `keyboard.ts` | `hookKeyboard()` / `createKeyboardWatcher`: the on-screen keyboard as `--visible-height` and `data-keyboard` on `<html>`. |
| `scanner.ts` | The only entry point to the barcode-scanner plugin (reading the QR of [Deck Sharing](Deck-Sharing)). |
| `themes.ts`, `initial-theme.ts`, `installed-themes.ts` | Theme catalogue and boot-time theme helpers; see [Themes and Skins](Themes-and-Skins). |
| `SmoothScroll.ts` | TypeScript port of "SmoothScroll for websites" (animates native `scrollTop`; not Lenis). Desktop-only gate: enabled for any non-mobile user agent, because the upstream Chrome/Safari check skipped some WebKitGTK user agents. `canScrollY` is exported as a pure function. |
| `languages.ts` | The single table of the 15 languages: `LANGS`, type `Lang`, `LANGUAGES` (`code`, `native`, `country`, `locale`, `printed`), `isLang`, `languageInfo(code)` (unknown code: English), `localeOf(lang)` and `SCRYFALL_LANGUAGES` (the 11 with printed cards, English first, Portuguese with its short name). Codes are Scryfall's (`pt`, `zhs`, `zht`) so interface, design and deck languages share keys; the BCP-47 tag lives in `locale` and is what every `Intl` call and `<html lang>` use. See [Internationalization](Internationalization). |
| `by-language.ts` | Reading and writing Rust's `ByLang<T>` beyond `es`/`en`: `byLanguage` (falls back to `en`, like `ByLang::get`), `hasLanguage`, `withLanguage`, `textsFor` (no English fallback for other languages, like `FaceDesign::texts`) and `lacksTextIn`. Needed because `ts-rs` cannot flatten the generic map, so the binding only shows `es` and `en`. See [Designer Engine](Designer-Engine). |
| `utils.ts` | `cn()` (`clsx` + `tailwind-merge`). |

### Long jobs: `runJob`

`src/lib/jobs.ts` solves a race: a short Rust job can emit its final event **before** the `invoke` that launches it returns its `jobId`. So the helper (1) subscribes to both progress and done events first, (2) launches, (3) buffers any events that arrive while `jobId` is still unknown, then replays/filters them by `jobId`, and (4) returns `{ jobId, fin }` where `fin` resolves with the done payload (also when it carries an error). Callers (`src/features/decklist/actions.ts` `resolveDecklist`, `src/features/export/actions.ts`, `png-dialog.tsx`, `batch-dialog.tsx`, `batch-link.tsx`, `completeLanguage` in `src/features/design/renumber.ts`, `withProgress` in `src/features/table/connection.ts`) mirror progress into `useJob` (see [State Stores](State-Stores)) and cancel with `job_cancel` or `export_cancel`.

## Emoji and flags

The UI never relies on the system emoji font for what it paints itself. `src/components/emoji.tsx` maps an emoji to a Noto Color Emoji image in `src/assets/emoji/` (`import.meta.glob`, file name `emoji_u<codepoints>` without the `U+FE0F` variation selector); `<Emoji>` renders it at 1em, or the plain character if the app does not ship that image; `<Flag country="ES">` builds the flag from two regional indicators. Why images and not a font: WebKit on macOS does not paint COLRv1 fonts, and Windows' Segoe UI Emoji has no flags, so the language picker would show letters instead of flags there.

The images are copied by `scripts/emoji-noto.mjs` (the flags of `src/lib/languages.ts` plus any emoji passed as arguments; `--from <clone>` works offline) from a fixed commit of `googlefonts/noto-emoji`: flags from `third_party/region-flags/waved-svg/` (public domain), the rest from `2D/svg/` (Apache 2.0, `LICENSE.md`). `sources.json` records the commit and each file's source path and SHA-256. An SVG over 64 KB (Spain's flag, because of its coat of arms) is stored as a 128 px wide PNG converted with Inkscape, since at 1em the detail is invisible. Where a symbol is just an icon, an `<Icon>` is used instead (the count of designed cards in the library list carries a `lucide:pencil`, not a `✎` character).

## Format, touch and mobile

One interface that rearranges itself by screen format; the details, with the reasons, are in [Mobile](Mobile). What the frontend foundations add:

- **Format.** `useFormFactor()` (`src/lib/form-factor.ts`) decides `size` (`phone` under 640 px or touch with a short side under 600 dp, `tablet` under 1024, else `desktop`), `touch` (coarse pointer, Android/iOS, or a forced format) and `horizontal`, and writes `data-form-factor` / `data-touch` on `<html>`. `main.tsx` calls `currentFormFactor()` before the first paint so the attributes are there from the start. `VITE_TAPETE_FORMATO=phone|tablet` forces it in development. Components that only depend on room use `size`; those that depend on the finger use `touch`; platform-only features use `isMobile()`. Per event, «finger» is only `pointerType === "touch"`: a pen goes like the mouse (`hasHover`, `thresholdFor`). Whatever was added for touch is gated that way, so desktop with a mouse behaves as before, also in a 960–1023 px window that is `tablet` by width.
- **Touch components** (`src/components/`): `AdaptiveDialog` (full screen on a phone, cancelling any `sm:max-w-*`…`2xl:max-w-*` of the dialog), `Sheet` (a bottom or side sheet), `SectionList` + `SectionBar` (a list that enters sections), `TopBar` (the 3 rem top bar of every phone screen) and `MenuSheet` with its rows (`MenuRow`, `MenuButton` "...", and `SheetItem`/`SubSheet`/`SheetCheckbox` to draw a Radix menu as a sheet; the one pattern of every phone sheet), `LongPress`, `WithHelp` / `TouchHelp` / `TapHelp` (information tooltips that work with a tap; `WithHelp` takes `helpClassName` for the classes of its «i»), `TouchLabels` (a held icon button shows its name; mounted in `main.tsx`) and `ResizeHandle` (a thicker grab zone for panel separators). `components/ui/` stays read-only, so each is a wrapper.
- **Gestures** are counted in pure modules and the hooks stay thin: `preview/zoom-gestures.ts` (pinch zoom of the sheets), `design/gestures.ts` (drag and pinch of the artwork, counted once per animation frame) and `design/rectangle.ts` (crop with a thumb), `table/gestures.ts` (drag threshold, double tap, zoom and pan of the board), `table/enlarge.ts` (read a card large by tap instead of hover) and `table/table-format.ts` (`useMobileTable`).
- **System edges.** `main.tsx` also starts `hookLifecycle()` (on Android and iOS) and `bindBack()` (Android only); `AppShell` starts `hookKeyboard()` (the keyboard counts as open only with a text field focused) and registers the default back action when the format is touch (it does not leave the app while a long job runs or an update downloads). The back button closes only Radix layers (`data-state="open"`) and sends their `Escape` to the focused element.
- **Guardrails.** `pnpm check:touch` (`scripts/no-hover-only.mjs`) fails on a hover or right-click handler without a `// touch:` comment saying how it is done with a finger. In `index.css`, `html[data-touch]` raises the text size to 108 %, makes buttons, inputs, selects and menu rows at least 2.5 rem, pads `#root` with the plain safe areas (0 on Android, where the activity leaves out the notch and the bars), makes every `ScrollArea` of a dialog a grid and the dialog itself `overflow-y: auto`, and hides menu shortcut hints. A global `keydown` handler must treat `e.target` as possibly the `document` (`instanceof Element`), because the synthetic `Escape` of the back button is dispatched on the focused element, or on `document` when nothing has focus.
- **Tests.** `src/lib/__tests__/form-factor.test.ts`, `back.test.ts`, `long-press.test.ts`, `keyboard.test.ts`, `mobile-section.test.ts` and the gesture tests next to each feature (pure logic only, as the environment is `node`).

## WebKitGTK and platform considerations

The Linux build runs on WebKitGTK, which behaves differently from Chrome; scrolling must be tested there. Concrete workarounds in code:

- **`ScrollArea` never re-renders its viewport when children change.** Radix's `Viewport` renders a sibling `<style>` with `dangerouslySetInnerHTML={{ __html }}`; React 19 compares the object identity, so each render rewrote the stylesheet, and in WebKitGTK that forces a document-wide style recalculation (~50 ms), causing stutter when scrolling virtualised content. `ScrollArea` builds the viewport once with `useMemo` and passes real children through a context (`ViewportChildrenContext` / `ViewportContent`); `style` is compared by value to keep the memo stable.
- **`ScrollBar` uses `forceMount`**: Radix would unmount the scrollbar 600 ms after scrolling stops and remount it on the next movement; that state change re-rendered the viewport and rewrote the `<style>` again (a ~120 ms frame on the first wheel tick after a pause). Hidden bars use `data-[state=hidden]:pointer-events-none opacity-0`.
- The viewport has `relative` so absolutely positioned hidden inputs (Radix `Checkbox` form inputs) are measured against the scrolling element, not the non-clipping root (otherwise dialog bodies gained a huge empty scroll area).
- **Max heights go on the viewport** (`viewportClassName`/`viewportStyle`); a `max-height` on the root does nothing because the root does not clip.
- Native tooltips are drawn by GTK with the system theme and look foreign, hence the `title` ban.
- Unlike Chrome, WebKit will not select text inside an input when an ancestor has `user-select: none`; `src/index.css` re-enables selection on `input`, `textarea` and `[contenteditable]`.
- UI scale uses root `font-size` (rem), never CSS `zoom`: `zoom` breaks `position: fixed` and Radix's `getBoundingClientRect` positioning in WKWebView (see [Themes and Skins](Themes-and-Skins)).
- On a GPU-less display (CI/cloud) enter animations of dialogs do not advance and leave them invisible but click-blocking; run the app under Xvfb with `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1` (not needed on a real desktop).

### Scroll policy

Always use the shared `ScrollArea` (`DialogBody` for dialog bodies). The only `overflow-auto` left in `src/` are the error boundary's `<pre>` and Radix menu/select content (which have their own `max-h` rules). Lists whose items have a border or focus ring get `p-1` padding so rings are not clipped by the scroll edge. `ScrollArea.onViewportChange(el)` hands out the real scrolling element; the preview pane, add-card dialog, set browser, library and others put it in the `ScrollRootContext` context, and `useVisible(el)` (`src/features/preview/visibility.tsx`) uses it as the `root` of an `IntersectionObserver` with `rootMargin: "100% 0px"` (one screen above and below). Off-screen pages keep their boxes but unmount their `<img>`, so WebKit releases the bitmaps and Rust only processes what is visible. The root must be the viewport, not the document, because the document itself never scrolls (see [Live Preview](Live-Preview)).

### Text-selection policy

`src/index.css`: `body { user-select: none }` (desktop-app feel); `input`, `textarea`, `[contenteditable]` get `user-select: text`; read-only "copy boxes" add the Tailwind `select-text` class (e.g. the error boundary's message). Interactive elements (`button`, `[role=button]`, `a[href]`, `select`, `summary`, `label[for]`) get `cursor: pointer` because Tailwind preflight sets `cursor: default` on buttons.

### Native `title` ban (two layers)

1. Static: `scripts/no-native-title.mjs` scans every `.tsx` and fails if a lowercase HTML tag, or one of the pass-through components (`Table*`, `Badge`, `Label`, `Button`), has a `title=` attribute. Props like `titulo=` on our own components are fine. Runs in `pnpm check` and in the pre-commit hook.
2. Runtime: `NativeTooltips` (mounted in `main.tsx`) uses a `MutationObserver` on `document.body` to move any `title` into `data-native-title` (and `aria-label` if the element has no accessible name), then shows it with the house `Tooltip` anchored to an invisible fixed `span` positioned over the hovered element, with the same delay. `iframe`/`frame` are exempt (their `title` is the accessible name). In dev it logs a console warning for each conversion.

`Tooltip` also fixes a Radix quirk: with a tooltip open over a modal, the first `Esc` closed only the tooltip. `TooltipContent` re-dispatches the `Escape` to the layer below once the tooltip has really unmounted (`forwardEscape`, only when a dialog/menu/listbox exists).

### `WithTooltip` composition rule

`WithTooltip` renders `<TooltipTrigger asChild>` itself. When combined with another Radix trigger (`DropdownMenuTrigger`, `PopoverTrigger`, `DialogTrigger`...), the tooltip must be the **outer** wrapper (`<WithTooltip><DropdownMenuTrigger asChild><Button/></DropdownMenuTrigger></WithTooltip>`); the reverse breaks ref/handler merging and the menu stops opening. Empty/nullish `content` renders the child untouched.

## Design conventions

Radius 14 px (`--radius` forced in `src/index.css`), density 10 px (`p-2.5` / `gap-2.5`), base text `text-xs`, section titles `text-[11px] uppercase`. Details and the theme/skin system are in [Themes and Skins](Themes-and-Skins); the full convention list is in [Conventions](Conventions). Feedback is `toast` from `sonner` (errors: `toast.error(message(e))`).

## Tooling configuration

| File | Content |
|---|---|
| `package.json` | Scripts (`dev`, `build` = `tsc && vite build`, `check`, `check:types`, `check:biome`, `check:title`, `check:touch`, `i18n`, `icons`, `check:icons`, `check:knip`, `test`, `bindings`, `check:clippy`, `check:rust-fmt`, `test:rust`, `release`). `pnpm@12` pinned in `packageManager`, `engines.node >= 22`. React 19, Vite 7, Vitest 5, Tailwind 4 (`@tailwindcss/vite`), `zustand` 5, `react-resizable-panels` 4, `@dnd-kit/core`, `sonner`, `radix-ui`, `lucide-react` (only in `components/ui/`), `@iconify/utils`; dev `@iconify/json` (read by `scripts/bundle-icons.mjs`). |
| `vite.config.ts` | Plugins `react()` + `tailwindcss()`; alias `@` to `src`; fixed port 1520 (`TAPETE_PUERTO` changes it; not Tauri's default 1420, which another project on the same machine uses) with `strictPort`; ignores `src-tauri/**` in the watcher (Cargo rebuilds it); `clearScreen: false` so Rust errors stay visible; optional `TAURI_DEV_HOST` for HMR over a LAN host (HMR on the next port, 1521). |
| `vitest.config.ts` | `environment: "node"` (no DOM: tests stub `localStorage` themselves), `restoreMocks`, includes `src/**/*.test.ts(x)` and `scripts/**/*.test.mjs`. |
| `tsconfig.json` | `strict`, `noUnusedLocals/Parameters`, `noFallthroughCasesInSwitch`, `jsx: react-jsx`, path alias `@/*`, `include: ["src"]`. `tsconfig.node.json` covers `vite.config.ts`. |
| `biome.json` | Formatter: tabs, line width 100, double quotes, trailing commas. Linter recommended with many a11y rules turned off (this is a desktop app with custom controls) and `useExhaustiveDependencies` off. Ignores `src/bindings`, `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles`, `plans`, `tmp`, `dist`. CSS formatter disabled. |
| `knip.json` | Dead-code check (`pnpm check:knip`): unused files/dependencies/binaries; `exports`/`types` rules off; ignores `src/bindings/**`. |
| `components.json` | shadcn CLI settings (style `new-york`, `cssVariables: true`, aliases). |
| `pnpm-workspace.yaml` | `minimumReleaseAge: 1440` (only versions older than a day) and `allowBuilds: esbuild`. Regenerate the lockfile with the pinned pnpm version, otherwise a different pnpm may resolve brand-new releases that the maintainer's install then rejects. |
| `lint-staged.config.mjs` + `.husky/pre-commit` | On commit: `biome check --write` on TS, `biome format --write` on JSON/HTML, bare `rustfmt --edition 2021` on staged `.rs` files (never `cargo fmt`, which would reformat untouched files); then project-wide `tsc --noEmit`, `pnpm i18n`, `pnpm check:title`, and `pnpm check:clippy` if Rust changed. |

See [Testing and CI](Testing-and-CI) for how these run in CI, and [Development Setup](Development-Setup) for first-time setup.

## Tests that guard the frontend foundations

`src/lib/__tests__/`: `cards.test.ts`, `deck-ops.test.ts`, `dialogs.test.ts`, `errors.test.ts`, `languages.test.ts` (the 15 languages in `LANGS` order, canonical BCP-47 locales, the 11 Scryfall languages, unknown code falls back to English), `live-image.test.ts`, `image-url.test.ts`, `initial-theme.test.ts`, `installed-themes.test.ts`, `jobs.test.ts`. `src/i18n/__tests__/translate.test.ts` covers the fallback chain, plurals and number formatting; `src/components/__tests__/emoji.test.tsx` checks that every language's flag has an image (rendered with `react-dom/server`, no DOM). Store tests are listed in [State Stores](State-Stores). There are no DOM component tests: the Vitest environment is `node`.

## Where to start when extending

- New Rust command: add the row to `Commands` in `src/lib/ipc.ts`, export the types with `#[derive(TS)] #[ts(export)]` and run `pnpm bindings`.
- New Rust event: add it to `Events` in `ipc.ts`; for a long job use `runJob`.
- New dialog: build it from `Dialog*` (`DialogBody` for scrolling, `DialogForm` for forms), add a `DialogName` variant in `ui-store.ts` and mount it in `App.tsx`.
- New text: `t("English source")` plus an entry in every language's dictionary, see [Internationalization](Internationalization).
- New emoji in the UI: `node scripts/emoji-noto.mjs <emoji>` and render it with `<Emoji>`.
- New persisted preference: see [State Stores](State-Stores) for the keys already in use.

## See also

- [Architecture](Architecture), [IPC and Error Handling](IPC-and-Error-Handling)
- [State Stores](State-Stores), [Internationalization](Internationalization), [Themes and Skins](Themes-and-Skins), [Settings and Shell](Settings-and-Shell), [Tutorials](Tutorials)
- [Mobile](Mobile), [Live Preview](Live-Preview), [Game Table](Game-Table), [Conventions](Conventions), [Testing and CI](Testing-and-CI), [Icons](Icons)
