# Tutorials

**English** · [Español](Tutoriales)

Each of the five screens (Play, Library, Deck, Design, Search) has a short guided tour: it darkens the window except one area, outlines that area and explains it in a card beside it, step by step. It opens by itself the first time the user enters a screen and the help button in the top bar replays it. It is pure frontend (`src/features/tutorial/`): no Rust command, no network, nothing stored in the deck.

## Files

| File | Responsibility |
|---|---|
| `src/features/tutorial/logic.ts` | The pure part: `cardPlacement` (card placement on desktop and tablet), `mobileSide` (top or bottom on a phone), `BaseStep` (the step type, with the optional `touch`) and `applyFormFactor` (picks the touch version of each step). Tested in `__tests__/logic.test.ts`. |
| `src/features/tutorial/steps.ts` | `type Step = BaseStep` (`{ anchor?, title, text, touch? }`) and `STEPS: Record<View, Step[]>`, the steps of each screen. |
| `src/features/tutorial/tutorial.tsx` | `Tutorial` (mounted once), its inner `Tour` (the overlay and card), `useInitialTutorial()` (first-visit opening), and the helper `anchorRect` (measure an anchor); placement comes from `logic.ts`. |
| `src/stores/ui-store.ts` | `tutorial: View \| null` (the open tour), `openTutorial(v)`, and the persisted preference `seenTutorials: View[]`. See [State-Stores](State-Stores). |
| `src/features/shell/app-shell.tsx` | The help button (`lucide:circle-help` icon, tooltip "Tutorial for this screen"), `<Tutorial />` and the `useInitialTutorial()` call. See [Settings-and-Shell](Settings-and-Shell). |
| `src/i18n/<code>/tutorial.json` | The tour's strings, an i18n area of its own in the 15 languages. See [Internationalization](Internationalization). |
| `src/index.css` | `[data-slot="tutorial-card"]` shares the opaque-modal rule. See [Themes-and-Skins](Themes-and-Skins). |

## Steps and anchors

A step points at an area through an **anchor**: the value of a `data-tutorial` attribute on the element to outline. The tour finds it with `document.querySelector('[data-tutorial="…"]')`, so the screens import nothing from the tutorial and the tutorial imports no screen component; moving a panel only needs the attribute to move with it. A step without `anchor` (each tour's introduction) shows its card centred over a fully dimmed window. `title` and `text` are English source strings wrapped in `markForTranslation` (the table lives outside React) and translated with `t()` when shown.

| Screen (`View`) | Anchor | Title (English UI) | Element (file) |
|---|---|---|---|
| `deck` | none | The deck screen | |
| | `deck-name` | The deck's name | `DeckName` input (`shell/app-shell.tsx`) |
| | `list-box` | The card list | list editor panel (`decklist/decklist-panel.tsx`) |
| | `list-options` | Import and options | options panel (`decklist/decklist-panel.tsx`) |
| | `preview-bar` | The preview toolbar | toolbar (`preview/preview-pane.tsx`) |
| | `preview-sheets` | The sheets | sheets area (`preview/preview-pane.tsx`) |
| | `export-button` | Export | export header and button (`export/export-panel.tsx`) |
| | `export-settings` | How the paper comes out | settings sections (`export/export-panel.tsx`) |
| | `settings` | Settings | Settings button (`shell/app-shell.tsx`) |
| | `help` | To go over it again | help button (`shell/app-shell.tsx`) |
| `design` | none | Design: the card editor | |
| | `design-list` | The deck's cards | `CardList` (`design/card-list.tsx`) |
| | `design-bar` | Deck tools | top toolbar (`design/design-screen.tsx`) |
| | `design-view` | The preview | `DesignPreview` (`design/design-preview.tsx`) |
| | `design-issues` | Warnings | `Issues` (`design/issues.tsx`) |
| | `design-form` | What you can change | the form `Tabs` (`design/form.tsx`) |
| | `design-footer` | Save | save footer (`design/design-screen.tsx`) |
| `library` | none | Welcome to Tapete | |
| | `tabs` | Five screens | the view `ToggleGroup` (`shell/app-shell.tsx`) |
| | none | The library | |
| | `library-bar` | Search and sort | `Toolbar` (`library/toolbar.tsx`) |
| | `library-actions` | New, import and space | its actions slot (`library/toolbar.tsx`) |
| | `library-sidebar` | Tags and favourites | `Sidebar` (`library/sidebar.tsx`) |
| | `library-decks` | Your decks | deck area (`library/library-screen.tsx`) |
| `search` | none | Search cards | |
| | `search-field` | What to search for | the search field (`search/search-screen.tsx`) |
| | `identify-photo` | Identify from a photo | the scan button next to Search (`recognize/recognize-button.tsx`); on touch screens its text talks about the camera |
| | `search-filters` | Filters | the side panel, or the Filters button when there is no room (`search/search-screen.tsx`) |
| | `search-results` | The results | the results area (`search/search-screen.tsx`) |
| `table` | none | The game table | |
| | `table-entry` | Choose deck and format | the entrance (`table/entry.tsx`) |
| | `table-solo` | Solo | the «Solo» button (`table/entry.tsx`) |
| | `table-net` | Play online | the «Online…» button (`table/entry.tsx`) |
| | `table-bar` | The table bar | `TableBar` (`table/table-bar.tsx`) |
| | `table-battlefield` | The battlefield | the battlefield layer (`table/board.tsx`) |
| | `table-hand` | The hand | the hand label (`table/board.tsx`) |
| | `table-library` | The library | the library zone (`table/board.tsx`) |
| | `table-life` | Your life | `PlayerLife` (`table/player-life.tsx`) |
| | `table-board` | Shortcuts | the whole board (`table/board.tsx`) |

The texts describe what each area does in the current version (for example the card sizes in "How the paper comes out", or that split, aftermath and double-faced cards have one artwork per part in the Design preview step), so a feature change that alters an area should also update its step.

The Play tour mixes two screens: the entrance (no game open) and the table (a game open). Only the anchors of the one on screen exist, so the others show centred; the tour opens by itself the first time «Play» is entered, which is normally the entrance. Other table anchors exist for future steps or reuse (`table-list`, the game list selector of the entrance, `table-friends`, `table-stack`, `table-ghost`, `table-pass`, `table-graveyard`, `table-exile`, `table-command`, `table-sideboard`). The table elements are described in [Game-Table](Game-Table).

## The overlay (`Tour`)

```mermaid
flowchart LR
  A["useUi().tutorial = view"] --> B["Tutorial: Tour key=view"]
  B --> C["anchorRect(anchor): getBoundingClientRect"]
  C -->|found, at least 4 x 4 px| D["ring + box-shadow dims the rest"]
  C -->|missing or hidden| E["full dim, card centred"]
  D --> F["cardPlacement: right, left, below, above, else centre"]
  E --> F
```

- **Portal** into `document.body`: a `fixed inset-0 z-[100]` layer (`data-tutorial-layer`) that covers the window, so clicks outside the card do nothing.
- **Highlight**: a non-interactive box 6 px (`PADDING`) larger than the area, with a primary ring and a `0 0 0 9999px` black shadow at 60 % that dims everything else. Without an area, a plain 60 % black layer.
- **Card** (`data-slot="tutorial-card"`, `role="dialog"`, `aria-modal`, labelled by its title): 320 px wide (`WIDTH`). `cardPlacement` tries, in order, to the right of the area, to the left, below and above, 14 px away (`GAP`) and at least 16 px from the window edges (`MARGIN`), clamped along the other axis; if no side has room, centred. Its height is measured after each render so the placement uses the real size.
- **Re-measuring**: on every step change, a `ResizeObserver` on the anchored element and the window `resize` event, so dragging the resizable panels or resizing the window moves the outline and the card along.
- **Missing anchor**: if the element is not in the DOM or is smaller than 4 x 4 px (for example a Design panel that is not rendered while no card is selected), the step still shows, centred.
- **Controls**: a "Step {a} of {b}" counter, **Back** (from step 2), **Next** (**Finish** on the last step) and an X ("Close the tutorial"). The main button takes the focus at each step, so Enter advances.
- **Keyboard**: a `keydown` listener on `window` in the **capture** phase handles Escape (close), ArrowRight (next, or close on the last step) and ArrowLeft (back), and calls `preventDefault` + `stopPropagation` for them. Why capture: the screens have their own arrow handlers (Alt+arrows in Design, selection in the sheets) and they must not react while the tour is open. Other keys pass through untouched.
- `Tutorial` renders `Tour` with `key={view}`, so opening another screen's tour starts from step 1.

## Touch and phone (`Step.touch`)

Some steps describe the mouse or the keyboard ("right click on a card", "Ctrl + wheel"). With a finger that text would be wrong, so a step may carry an optional `touch: { anchor?, title?, text? }`, a replacement for exactly the fields that change. `applyFormFactor(steps, touch)` (`logic.ts`) returns the list for the current device: with a mouse the steps are untouched (and the `touch` key is dropped); with touch each step takes its alternative's title and text, and its anchor too if it gives one (`anchor: ""` means "no area", so the card is centred). 16 steps have a touch version today (for example the sheets step says "hold a card" instead of "right click", and the library steps drop "Ctrl + click"). Rule: **a new step that names the mouse or the keyboard carries `touch: { text }`** (the touch texts are also translated, in `tutorial.json`).

On a phone (`size === "phone"`) the card is different, because there is no room beside an area: it spans the full width (16 px margins), sits at the top or the bottom, on the side opposite to the highlighted area (`mobileSide`: the area's middle in the lower half puts the card on top), above the safe areas, and its text scrolls in a `ScrollArea` limited to 36 % of the height. On tablet and phone the highlighted element is scrolled into view before measuring (it may be inside a panel that scrolls). On desktop nothing changes.

An anchor that is not mounted gives a centred card, as before. On a phone this happens more often because the layout shows one thing at a time: for example `export-button` and the `list-*` anchors only exist when their tab (List, Sheets, Export) or sheet is on screen. (`touch.anchor` exists for pointing such a step at another anchor, but no step uses it yet). The phone table adds anchors `table-seats` (the seats bar), `table-life-screen`, `table-full-hand` and `table-pass` (now a round button); they exist only with a game open on a phone. On a phone the "More" tab carries the `settings` anchor, and the `help` step (the help button of the top bar) has no element to outline there, so it shows centred.

## When it opens and what is remembered

- `openTutorial(v)` sets `tutorial` and, when `v` is not null and not yet in `seenTutorials`, appends it; then it saves the preferences. A tour therefore counts as seen as soon as it opens, even if the user closes it at the first step: it is offered once, never nagging. `openTutorial(null)` closes.
- `seenTutorials` is persisted with the other preferences in `localStorage["proxybuilder.preferencias"]`; the open tour (`tutorial`) is session-only.
- `useInitialTutorial()` (called by `AppShell`) watches `useUi().view`. If that screen is not in `seenTutorials` and no tour is open, it waits 700 ms (so the screen is painted and its anchors measurable) and then opens it, but only if the user is still on that screen, no tour opened meanwhile, `useUi().dialog` is empty and no `[role="dialog"]` / `[role="alertdialog"]` is in the DOM. A tour never opens on top of a dialog; if one was open, it is offered again the next time the user enters that screen.
- The help button calls `openTutorial(view)` for the current screen at any time.

## Extending

- **New step**: add `data-tutorial="<id>"` to the element, add a `Step` to `STEPS[view]` at the right position, and add both strings to `tutorial.json` in all 15 languages (`pnpm i18n` fails otherwise). Keep the anchor on an element that is always rendered on that screen, or accept that the step will show centred.
- **New screen** (`View`): `STEPS` is a `Record<View, Step[]>`, so TypeScript requires its steps; `useInitialTutorial` and the help button then work without changes.
- Keep the card opaque: it relies on the opaque-modal rule in `src/index.css` that also covers dialogs.

## Tests

`src/features/tutorial/__tests__/logic.test.ts`: card placement (centred without an area, right of the area, below, never off the bottom), the phone side (opposite to the area, bottom without one) and `applyFormFactor` (mouse leaves the steps alone, touch changes text, title and anchor, an empty anchor means no area).

`src/stores/__tests__/ui-store.test.ts`: opening a tour marks it as seen once and the list is persisted, while the open tour is not (`opening a tutorial records it as seen (once) and is remembered; the open one is not`), and the persisted preference keys include `seenTutorials`. The overlay itself has no automated test (it depends on layout measurements that Vitest's `node` environment does not have).

## See also

- [Settings-and-Shell](Settings-and-Shell)
- [State-Stores](State-Stores)
- [User-Guide](User-Guide)
- [Internationalization](Internationalization)
- [Themes-and-Skins](Themes-and-Skins)
- [Frontend-Architecture](Frontend-Architecture)
- [Game-Table](Game-Table)
- [Mobile](Mobile)
