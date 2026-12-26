# User Guide

**English** · [Español](Guía-de-usuario)

Tapete (called Proxy Builder until 4.0.0) turns a pasted Magic: The Gathering deck list into a deck you can study, play and, if you want, print as a PDF of proxy cards. This page walks through every user-facing feature end to end, how to install the app on each OS, and what the Settings dialog controls. Screenshots are taken from the English UI.

Everything heavy (Scryfall lookups, downloads, image processing, PDF, statistics) runs in Rust on your machine; the interface only draws state (see [Architecture](Architecture)). The only network traffic is to Scryfall and a closed list of other sources (see [Scryfall Integration](Scryfall-Integration) and [External Sources](External-Sources)).

![Tapete with a deck loaded](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/main-view.jpg)

## Contents

- [Installation](#installation)
- [The main window](#the-main-window)
- [Tutorials](#tutorials)
- [From list to paper](#from-list-to-paper)
- [Finding and changing cards](#finding-and-changing-cards)
- [Your own images and linking proxies](#your-own-images-and-linking-proxies)
- [Working on the sheets](#working-on-the-sheets)
- [Retouching a card](#retouching-a-card)
- [Exporting a PDF](#exporting-a-pdf)
- [Statistics](#statistics)
- [The deck library](#the-deck-library)
- [Searching for cards (Search tab)](#searching-for-cards-search-tab)
- [The card editor (Design tab)](#the-card-editor-design-tab)
- [Playing a deck (Play tab)](#playing-a-deck-play-tab)
- [Settings](#settings)
- [On a phone or tablet](#on-a-phone-or-tablet)
- [Where your data lives](#where-your-data-lives)
- [Keyboard shortcuts and mouse](#keyboard-shortcuts-and-mouse)
- [Troubleshooting](#troubleshooting)

## Installation

Installers for each version are attached to the repository's *Releases* page. They are produced by the `release` workflow (`.github/workflows/release.yml`) on a GitHub runner per platform; `src-tauri/tauri.conf.json` has `bundle.targets: "all"`, so Tauri builds every format native to the platform it runs on. See [Releases and Auto-Updates](Releases-and-Auto-Updates).

| OS | Installers (what the updater recognises) | Notes |
|---|---|---|
| Linux (x86_64) | `.deb`, `.rpm`, AppImage | Built on Ubuntu 22.04 with WebKitGTK 4.1. Installing an update from a `.deb`/`.rpm` asks for your password (via `pkexec`). |
| Windows (x86_64) | NSIS setup (`.exe`), MSI | The updater runs the installer in `passive` mode (`plugins.updater.windows.installMode`). |
| macOS | `.app` bundle (and the DMG Tauri produces), for Apple Silicon (`aarch64-apple-darwin`) and Intel (`x86_64-apple-darwin`) | Two separate builds, one per architecture. |
| Android (8.0 or newer, 64-bit ARM) | `.apk` | Not in any app store: you download it from the same Releases page. See [On a phone or tablet](#on-a-phone-or-tablet). |

Gotchas that matter to a user:

- **The installers are not code-signed** for the OS. Windows SmartScreen shows "unknown publisher" (More info, then Run anyway); on macOS, Gatekeeper asks you to open the app with right click, then Open, the first time. (They *are* signed for the in-app updater; that is a different signature.) The website always offers the same Windows installer, so that Windows gets to know it; the first time you open Tapete it updates itself to the latest version (without a connection it opens as it is).
- **Self-update** exists from version 2.4.0. Older versions must be replaced by hand once. After that the app checks on start and every 6 hours, downloads quietly and offers to restart.
- The window starts hidden and appears when the page has loaded, so you do not see a white flash.
- The default UI language is **English**. Settings offers 15: Spanish, English, French, German, Italian, Portuguese (Brazil), Romanian, Polish, Dutch, Russian, Ukrainian, Japanese, Korean, Simplified and Traditional Chinese (the choice is remembered). A string not yet translated into your language shows in English.

Building from source is covered in [Development Setup](Development-Setup).

## The main window

The top bar has five tabs and a few buttons:

| Part | What it is |
|---|---|
| **Deck** tab | The working view: three resizable panels (widths are remembered). Left: the card list (`features/decklist`). Centre: the sheets preview (`features/preview`). Right: export settings (`features/export`). The two buttons next to the save indicator hide or show the left and the right panel independently (dragging a separator to the edge hides it too); the app remembers how you left them. |
| **Design** tab | The card editor's "Design" view for creating your own version of a card (`features/design`). |
| **Library** tab | All your saved decks (`features/library`). |
| **Search** tab | Look up any card without touching the deck (`features/search`). See [Searching for cards](#searching-for-cards-search-tab). |
| **Play** tab | The game table: play a deck of the library in solitaire (`features/table`). See [Playing a deck](#playing-a-deck-play-tab). |
| Deck name | Editable in place (Enter confirms, Escape cancels). |
| Save indicator | Decks **save automatically** while you work (`features/shell/save-indicator.tsx`). |
| Update button | Appears only when a new version has been downloaded and is waiting for a restart. |
| Help (question mark) | Opens the [tutorial](#tutorials) of the screen you are on. |
| Settings (gear) | Opens the [Settings](#settings) dialog. A small dot on it shows an update downloading (amber) or ready (accent colour). |

**Closing the app.** Your deck is saved the moment you close, so a change made a split second before is not lost. If nothing is at risk the window just closes. If something would be lost or interrupted, a "Close Tapete?" dialog lists what: a long job running (with its phase), an update downloading or installing, a window with a running process or unsaved changes (designing the whole deck, exporting images, linking in bulk, editing collections), unsaved changes in the card you are designing, a deck that could not be saved, or a game open on the table (it is saved either way and you can continue it later). **Cancel** stays in the app; **Close anyway** cancels the running job and closes; when the card you are designing is unsaved there is also **Save and close**, which saves it first (if saving fails the window stays open). The same happens if you leave the Design tab for another tab with the card unsaved: you can discard or "Save and continue".

The layout is defined in `src/features/shell/app-shell.tsx` (`AppShell`). See [Settings and Shell](Settings-and-Shell) and [Frontend Architecture](Frontend-Architecture).

## Tutorials

Each screen (Play, Library, Deck, Design, Search) has a short guided tour. It opens by itself the first time you enter that screen (unless a dialog is open) and the **help button** (question mark, "Tutorial for this screen") next to Settings replays it at any time. Each step darkens everything except one area, outlines it, and explains it in a card beside it: the deck tour covers the tabs, the deck name, the list box and its options, the preview toolbar and sheets, export and its settings, Settings and the help button; the Design tour, the card list, the toolbar, the preview, the warnings, the editing tabs and the save footer; the Library tour, search and sort, the new/import/space actions, tags and favourites, and the decks; the Search tour, the search field, identifying a card from a photo, the filters and the results; the Play tour, choosing deck and format, the Solo button, playing online, the table bar, the battlefield, the hand, the library, your life and the shortcuts.

Move with **Next** / **Back** or the Left/Right arrow keys (Enter also presses Next); **Finish**, the X or Escape closes it. Which screens you have already seen is remembered. See [Tutorials](Tutorials).

## From list to paper

1. **Paste the list** in the left panel, in whatever form you have it: `4 Lightning Bolt`, `1 Sol Ring (CMM) 410`. Moxfield, Arena and MTGO formats work, and so does a list copied as text from Archidekt (with its `SIDEBOARD` or `#SIDEBOARD` header). You can instead **import an Archidekt deck by URL**, with or without its sideboard. Parsing is done in Rust (`tapete-core::decklist`); see [Decklist Parsing](Decklist-Parsing).
2. **Press "Load list".** The app resolves each card on Scryfall, picks a printing, downloads the images and, if the option is on, automatically adds the **tokens** the deck creates. Progress is shown and the job can be cancelled. See [Decklist Panel](Decklist-Panel).
3. **Check the sheets.** The preview and the PDF come from the same page calculation (`PagePlan`, in millimetres), so what you see is what is printed. See [Layout Engine](Layout-Engine) and [Live Preview](Live-Preview).
4. **Export the PDF**, print at 100 %, cut and play. See [Exporting a PDF](#exporting-a-pdf).

![The deck's sheets, exactly as they will come out on paper](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/sheets.jpg)

Warnings are honest and per slot: card not found, low-resolution image, card not yet scanned by Scryfall. The sections of the pasted list (for example Sideboard) are kept: cards in the Sideboard section arrive already marked as *sideboard*, and Maybeboard (if you include it) as *optional* (see [Card marks](#card-marks)).

### Card language

Pick the language you want printings in. If a card does not exist in that language, it stays in English and the slot says so. **"Reapply language"** re-picks the language for every card that is not pinned.

### Automatic tokens

Tokens, emblems and copies your cards create are appended at the end. **"Detect tokens"** in the list panel looks for the ones an existing deck lacks, including for linked custom cards (`features/decklist/tokens-dialog.tsx`). Tokens that Scryfall does not have (for example Kelp or some Oozes) come from the Cockatrice token catalogue: they show up when linking, in "Add card" and while resolving the list. See [External Sources](External-Sources).

## Finding and changing cards

**Change the printing.** Every card has all its editions one click away, in any language, optionally only high-resolution ones. You can change one copy or all copies at once (`features/variants`, see [Add Card and Variants](Add-Card-and-Variants)).

![Choosing a card's printing](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/variants.jpg)

**Search and add cards** by name (with autocomplete) or with Scryfall syntax: `t:dragon c:r r:m` finds red mythic dragons. Double-click a result to add it. With the cards in your hands, the scan button («Identify from a photo») adds them from photos, or from the camera on a phone, with their printing and copies.

![Searching with Scryfall syntax](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/add-card.jpg)

**Browse whole sets** and load the cards you pick (or the entire set), replacing the list or appending to it (`features/set-browser`, see [Set Browser](Set-Browser)).

![The set browser](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/browse-sets.jpg)

Names in other languages: cards written by a Spanish (or other language) name that Scryfall does not have printed that way are also found. Without the optional names index (Settings) the app asks an online service, more slowly; with it, the lookup is local.

## Your own images and linking proxies

- **Upload custom cards** (alters, scans, cards you made) with the file picker, or **drag them onto the preview**: dropped over a card they replace it, outside they are appended.
- **Back**: choose one for the whole deck or a different one per card. The app ships a generic back of its own.

### Linking a custom image to its real card

A custom image is just an image: the app does not know which card it is. **Linking** it to its Scryfall card leaves the image untouched but makes the card count in the statistics, prices and legality, and the card info shows its real name and edition. Linking is stored as `CardSource::Custom { scryfallId?, external? }` (see [Deck Model](Deck-Model)).

![Unlinked custom proxies](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-before.jpg)

To recognise them the app can run **OCR** locally over the whole card: the title, the type line and the bottom text (where many proxies carry the original name). It matches what it reads against the Scryfall catalogue in any language and proposes a card with a confidence level: exact, probable, or no proposal. It also reads the set, number and language printed at the bottom, so the image's language is recorded. The OCR models are downloaded the first time they are needed and are kept in the app's data folder. See [Card Identification and OCR](Card-Identification-and-OCR).

Three ways to link:

- **One card**: right click, "Link to a card…". The search starts from the file name; "Detect with OCR" reads the card. Cards are always linked on their cheapest playable printing (what it costs to play them); if the OCR reads the set and number in the footer, that printing is kept apart and its price shown as your image's.

  ![Linking one card with OCR](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-one.jpg)

- **Selected cards**: select several with Ctrl or Shift, right click, "Link selected…". The dialog chooses between the selection and the whole deck, and between reading only the missing ones or all of them again.

  ![Linking the selected cards from the menu](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-selection-menu.jpg)

- **The whole deck**: the "Link to a card" button in the left panel reads every custom image in one go, with a progress bar and remaining time. You can stop halfway and review. Each proposal can be changed in its dropdown or unticked before pressing "Link".

  ![Linking the whole deck at once](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-whole-deck.jpg)

The result is the same images with their real card behind them:

![Linked proxies](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-after.jpg)

## Working on the sheets

![Each card's menu](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/card-menu.jpg)

- **Reorder**: drag cards, or use "Move earlier", "Move later" or "Move to position…". Select several with Ctrl or Shift and act on all of them.
- **Pin** a card to its slot so nothing moves it.
- **Auto arrange** groups copies, removes gaps and respects pinned cards.
- **Card info** shows the name and edition of each slot; **"Show backs"** shows the other side of the sheet.
- **Undo / redo**: Ctrl+Z and Ctrl+Shift+Z (the last hundred changes), or the two arrow buttons at the start of the sheets toolbar. Removing cards and "Auto arrange" also show a notice with "Undo".
- **Zoom**: Ctrl + wheel. Sheets that are scrolled out of view unmount their images, so decks of hundreds of cards stay smooth.

![Name and edition of each card](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/card-info.jpg)

### Card marks

The card menu's **"Mark"** submenu tags a card as a **design variant** (another version of a card already in the deck, to pick later), **optional**, or **sideboard** (violet badge). Marked cards are *printed*, but do not count for the deck size, copy limit, statistics, or the exported list (sideboard cards go to the sideboard section). Of the variants of one card, one still counts if it is not marked. This is how a Commander deck with variants still adds up to 100. Source: `DeckCard.mark` and `tapete_core::model::counted` (see [Deck Model](Deck-Model)).

## Retouching a card

"Edit card" offers rotation, zoom, framing and **eleven adjustments**: brightness, exposure, contrast, saturation, warmth, intensity, sharpness, clarity, noise reduction, vignette and fade. The view updates instantly, and the preview is the same render that goes into the PDF.

![Editing a card](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/edit-card.jpg)

Then decide where the change goes:

- **Apply**: only this card.
- **Apply also to its copies**: every card using the same image, with rotation, framing and adjustments (handy for four copies, or all basic lands with the same art).
- **Apply to all cards**: the colour adjustments only, to the whole deck (rotation and framing stay on the card).

![The four Islands retouched at once](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/retouched-copies.jpg)

See [Card Editor Dialog](Card-Editor-Dialog) and [Imaging and PDF](Imaging-and-PDF).

## Exporting a PDF

The right panel holds all print settings. The "Export PDF" button is split (disabled, with a tooltip saying why, while the deck has no cards): the main part exports; the **three-dots menu** next to it copies the deck list for Moxfield, Arena, MTGO or plain text, saves it as an MTGO `.txt`, or saves the deck with its images as `.tapdeck`.

![A sheet from the exported PDF, with cut guides](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/pdf-result.jpg)

| Setting | Options |
|---|---|
| Quality | 300, 600 or 900 DPI; JPEG (adjustable quality) or PNG |
| Paper | A3, A4, A5, Letter, Legal, Tabloid, photo paper (4x6, 5x7, 8x10, 8x12 in); portrait or landscape |
| Card size | Standard Magic (63 x 88 mm), poker (63.5 x 88.9 mm) or 65 x 90 mm, which fills a sleeve exactly (like 1 mm of bleed, but with the whole image scaled instead of a repeated edge; on US Letter it leaves two rows unless you lower the margin to 2.7 mm); margin and spacing |
| Bleed | Repeats the border or mirrors it; also on backs |
| Cut guides | Colour, thickness and length |
| Darken edges | Fixes light borders of old scans (contrast, solid black or threshold); leaves white-border and full-art cards alone |
| Double-sided | One side or duplex (backs always come out upright, mirrored left to right) |
| Split PDF | Every N sheets; the app warns first when the file would be huge and suggests lowering quality |
| Presets | Save all print settings under a name (for example a printer model) and reuse them in any deck |
| Tapete seal | Every printed or exported card carries «Tapete · Not for sale» and it can't be turned off; you choose its look: position (automatic, or fixed on an edge: top, bottom or vertical along a side), size (80-150 %), normal or thin, and always on a dark band. See [The Card Stamp](The-Card-Stamp) |

Factory defaults: 2 mm spacing, 0 bleed, cut guides off, and "Fill corners" off, so transparent corners come out as paper colour.

Other behaviour:

- Exporting shows a progress bar and can be **cancelled** at any time.
- **Duplex alignment**: the **calibration sheet** and **"Align rows"** correct your printer's offset row by row, measured with a ruler (`features/export/align-rows.tsx`).
- **Double-faced cards** print with their real back (duplex) or, for single-sided printers, as **interleaved pairs** (both faces in consecutive slots, to go in the same sleeve). **Large cards** (planes, schemes, Vanguard) go on their own sheets at the end, at their real size.
- Image framing **stretches** the picture to the exact card slot (a slight deformation is accepted) and only crops when the proportions differ by more than 15 %.

![Exporting](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/exporting.jpg)

![Interleaved double-faced pairs and cut guides](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/dfc-pairs-and-guides.jpg)

See [Export](Export), [Imaging and PDF](Imaging-and-PDF) and [Layout Engine](Layout-Engine).

## Statistics

A tabbed dialog, computed entirely in Rust (`tapete-core::stats`) from Scryfall data and prices:

- **Summary**: card count, recommended lands, average cost, estimated price, probability of a good opening hand.
- **Curve and colours**: mana curve by type, colours, colour identity, tokens used.
- **Functions**: ramp, card draw, removal, sweepers, counterspells, tutors, tokens, deduced from each card's rules text, with a button to select them in the deck.
- **Probabilities**: hypergeometric draw calculator, lands in the opening hand, probability of hitting each land drop going first or second.
- **Prices**: euros (Cardmarket) or dollars (TCGplayer), by type, most to least expensive. By default each card is priced on its **cheapest playable printing**, since the printing a deck has is often a promo or a foil-only one: what counts is what the card costs to play. The selector above the figures switches to the chosen printing or the most expensive one; on the chosen printing, a card whose printing has no price counts with the cheapest one (marked) instead of as 0. Each price shows the set code of its printing and marks such as «Foil only», «Collector printing» (borderless, showcase, promo… priced for its look) or «Your image» (what the printing your custom image shows costs, not in the total). Prices are fetched in the background, a little at a time so Scryfall does not block the app; the figures update as they arrive, even if you close the window and open it again. Once fetched, prices are kept: only new cards (or cards that change printing) are fetched by themselves. The date of the prices is shown under the selector, and **Update prices** fetches them all again. The choice also applies to the game list prices and the library.
- **Bracket and formats of each card**, in the same table: in Commander, the «Bracket» column says the lowest bracket each card lets the deck be in (`3+` = bracket 3 or higher); press the header to see first the cards that raise it. Press the label to see why and in which formats the card is legal, banned or restricted. It follows the official limits of December 2026, and the lists (Game Changers, land denial, extra turns, bans) are renewed by themselves once a week; combos are not detected. In other decks the column only has the formats.
- **Bracket** of a Commander deck: which one it is, what decides it (also its two-card combos), which cards to take out to play in a lower one, its power out of 10, on which turn it would win with nobody in the way, and a text to tell the table. A combo you do not mean can be marked so and stops counting. The combos are looked up online with only the identifiers of the cards, and that can be turned off in the same tab. See [Commander Bracket and Combos](Commander-Bracket-and-Combos).
- **Legality** by format; the format is detected or chosen by hand.

If the deck has game lists, a selector at the top chooses what the statistics are about: «Whole deck» (the default) or one of the lists, to see how that build performs and what it costs. A list counts exactly the cards it holds, marked or not.

On the whole deck only cards that count (see [Card marks](#card-marks)) are included. Linked custom cards participate through their link. See [Statistics](Statistics).

![Statistics summary](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/stats-summary.jpg)

![Probability calculator](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/stats-odds.jpg)

![Each card's functions](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/stats-roles.jpg)

![Deck prices](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/stats-prices.jpg)

## The deck library

All saved decks with their cover. You can duplicate, rename, and **export as `.tapdeck`** (a zip with all images, see [Deck Package Format](Deck-Package-Format)) to move a deck to another computer. **"Free up space"** deletes images no deck uses any more (`BlobStore::gc` in `src-tauri/src/store/blobs.rs`: only images older than 24 h, and it refuses with a "busy" error while a long job is active). With no decks yet, "Start a deck" takes you to the Deck tab; after importing a `.tapdeck`, "Open" in the notice opens it. The same dialog can also **optimize the images of the decks you choose**: PNGs without transparency become JPEGs at the same size and the originals are deleted from this device. It often halves the library, it does not show in print, and it asks first because it cannot be undone. When sending or saving a deck to share, "Optimized" does the same to the copy only, leaving your images alone. "Receive" has a field for this device's name, which is how others recognise it in their list.

- **Tags** with a name, a colour and, if you like, an icon (any of the more than 200 Iconify collections, chosen in the tag dialog; once chosen it shows without internet); apply to one or many decks; filter by any or all.
- **Favourites** pinned at the top, per-deck **notes**, and a **cover** chosen from its cards.
- **Search** by deck name, contained cards, notes or tags. **Filters**: colour identity (includes, exactly, at most), class (Commander, constructed, limited), formats it is legal in, card language, designed cards or custom images present. If a deck is really in another language but its cards are linked to English printings, set its **language by hand** from its menu.
- **Sort** by modified, opened or created date, name, cards, price, average cost or colours; **group** by tag, colours, class or language (grouped by tag, a multi-tag deck appears under each).
- Two views: **grid** (three sizes) and **list** (colours, class and bracket, cards and tokens, average cost, price, language, custom images, dates).
- Multi-select (Ctrl+click, Shift+click, Ctrl+A) to tag, favourite or delete together.

![The library](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/library.jpg)

![The library as a list, grouped by tag](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/library-list.jpg)

See [Deck Library](Deck-Library).

## Searching for cards (Search tab)

The **Search** tab looks up any Magic card, with no deck involved. See [Card-Search](Card-Search).

- **What to type.** A name in any language (with suggestions as you type), or Scryfall syntax such as `t:dragon c:r`. Press Enter or **Search**.
- **Filters.** Colours (including them, exactly them, or a colour identity within them), type, rarity, the format it is legal in, mana value, set code, language, and whether to see one result per card, per artwork or every printing. Changing a filter updates the results by itself. On a computer they are in a side panel; on a phone or tablet, behind the **Filters** button.
- **Results.** Sort them by name, release date, mana value, rarity, power or price, up or down. More load as you scroll.
- **Identify from a photo.** The scan button next to **Search** recognises a real card you have in front of you, and its printing. On a computer, drop photos on the window that opens or pick them (one card per photo). On a phone it opens the camera: point at a card, straight on and in good light, hold still a moment and it is recognised by itself; you can scan several in a row, each one goes to the list below and the same card twice counts as two copies. Each row shows your photo beside the printing found and how it was found (exact by the set and number in the footer, by the illustration, or by the name only, when you choose the printing); the selector corrects it. Tapping a row's details button opens its card. See [Identify From a Photo](Identify-From-a-Photo).
- **The card.** Opening a result shows its image (with a button for the other face on a double-faced card), its text, its printing, its price in euros and dollars (foil too), its legality in the main formats, its rulings (Scryfall only has them in English) and its other printings in the same language. **Add to the deck** puts the copies you choose at the end of the open deck.

## The card editor (Design tab)

The **Design** tab (and "Design proxy" in each card's menu) creates your own version of a card with a new frame and translated text. The result prints from its design at export resolution.

- **Text** from the real card in the deck's **design language**: any of the same 15 languages, chosen in the export panel ("Language of designed cards") or above the card preview. Name, type line and rules come from the official printing in that language; Romanian, Polish, Dutch and Ukrainian have no printed cards, so their rules stay in the English Oracle (with a warning) while the fixed words of the frame are translated. Switching to a new language fetches it for the cards already designed (a themed name you typed is kept). For cards with no printing in that language there is a suggested translation built from official phrases.
- **Several copies of one card** can each carry their own design. The **"Copy:"** buttons in the footer pick the copy; with **"Only this copy (there are N)"** ticked the design is saved for that copy alone, otherwise it applies to every copy. "Also step through copies with the arrows" makes the arrow keys go copy by copy. **"Create variant"** (next to the copy buttons, always visible) adds another copy of the card with a copy of the current design, marked as a *design variant* (it prints but does not count towards the deck) and jumps to it so you can change its art, frame or texts; what you had in progress is saved first.
- **Unsaved changes** are never dropped silently: moving to another card (list, arrows or `Alt+←/→`) or leaving the tab asks "Discard the changes?" with a third button, **Save and continue**, that saves the card and then makes the move.
- **Warnings under the card** are sorted in three levels, each with its own counter: errors (something does not fit or a font or symbol is missing), warnings (the frame or text is degraded) and information (no official text in that language, or rules edited by hand). Open a level to see its list.
- **Type line** can be edited for each language. An empty field goes back to the English line.
- **Japanese, Korean and Chinese** need extra fonts (Noto Sans, about 10–18 MB each). They are downloaded the first time you pick one of those design languages; until then the card shows the warning "The {language} fonts are missing…" with a "Download the fonts" button.
- **Art** from Scryfall, uploaded, pasted or cropped from another card, with zoom, framing and rotation (dragging is instant: the art is moved on screen while Rust renders the exact card afterwards).
- **Frames and styles** from a frame pack, with colour, legendary crown and rules box automatic or manual. The rules box can adapt its height to the text (useful for tokens with little or no text) or stay fixed; this is a fine-tuning option, "Height follows the text", for any frame and for the whole collection or a single card. The custom tint colour of the rules box has its own opacity slider. The fine settings also include the **mana symbol size**: smaller symbols leave more room for the title. Besides the house pack there are the **"Original" image frames** (Card Conjurer M15 for the borderless, extended and classic styles, all with the same marble bars and parchment rules box), downloaded on first use rather than shipped. If an update needs new frame images, the app fetches them on its own at start.
- **Free fonts** downloadable from inside the app (classical/medieval/fantasy for titles, very legible ones for rules, plus a pixel font), and per-collection control of how much the title and type line are condensed.
- **Downloadable frame packs**; the first is **Balatro** (pixel art, seven styles: Joker, Planeswalker, Spectral, Tarot, Planet, Voucher, Land) with ready-made backs, tokens and lands to add to the deck. See [Frame Packs](Frame-Packs).
- **Collections** carry a set symbol and numbering so the whole deck looks like one edition.
- Almost every Magic layout: planeswalkers, sagas, classes, cases, levels, adventures, split, aftermath, flip, double-faced, battles, meld, dungeons, large cards. **Dungeons** are drawn as a floor plan like the printed ones (no art and no type line; rooms side by side with walls and doors). Their text is English, because Scryfall has no dungeons in other languages, unless you write the rules yourself. The bottom half of an **aftermath** card is turned like on the printed ones (its title along the card's right edge) and has its own art: in the Art tab, pick "Part 2" at the top (the same selector as above the preview) and upload, paste or crop it there; dragging and the wheel on the preview move it live like any other art. For split, Fuse, Room and aftermath cards, Scryfall's art ("Scryfall art", and "Design the deck") gives each half only its own illustration, cut out of Scryfall's single image that holds both.
- **Design the whole deck** at once (one draft per card, to review) and **export PNGs** at 300/600/900 DPI in the languages you tick (the deck's design language by default), each into its own folder named by its code (`es/`, `en/`, `fr/`…). Languages the cards do not have yet are fetched first.

![The card editor](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/card-editor.jpg)

![The same card in English](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/editor-in-english.jpg)

See [Designer Overview](Designer-Overview), [Designer UI](Designer-UI), [Designer Engine](Designer-Engine).

## Playing a deck (Play tab)

The **Play** tab is a kitchen table for trying a deck in solitaire. There are no programmed rules: you move the cards, tap them, count life and counters, roll dice, and the table keeps a log you can undo without limit.

1. **Choose a deck** from the library (the last one you opened comes selected). The picker works like the Library tab: search, filters, sorting, grouping, tags on the left, and grid or list view, each remembered separately from the Library's; double click a deck to start a solo game. Then choose the format (Commander, 60 cards, Limited, Free; deduced from the deck), the starting life, the mulligan rule (London, London with a free first mulligan, Friendly, Free) and the helpers (draw and untap at the start of your turn, the first player does not draw, commander tax, counters on entering). "This deck's playmat…" picks a background mat: an image of yours or the art of a Scryfall card, per deck or a general one. A line under the preview confirms for a few seconds that the new image was saved. Dim and blur each have an intensity and a radius: at 100 % the effect covers the whole mat; lower, the centre stays clear and the effect only reaches the edges, like a vignette.
   **Game lists.** If the deck has more cards than you play (design variants of the same card, alternatives to test other synergies), make a **game list** with «New game list»: in Commander you pick the commander (the exact copy, so the design variant you want) and 99 more; the deck itself does not change. Cards are grouped by name; picking one variant in Commander removes the others of the same card, and basic lands are chosen by number. The app checks the list as you go: a wrong size, no commander or repeated cards keep you from starting; colour identity only warns. You can save a list half-done and edit it later («Edit game list»), but it needs a name: until it has one, a warning next to the name field says so. Lists can also be made while you build the deck: the **Game lists** section of the Deck tab's left panel, and «Game lists…» in a deck's menu in the Library, open the same editor. A Commander deck with more than 100 cards needs a list before **Solo** is enabled. Game lists travel inside the `.tapdeck`. Each list shows its total price, and so does the editor as you pick cards; press the price to see the breakdown card by card (in euros or dollars).
2. **Solo** prepares the images (the first time it takes a moment with designed cards; the next times it is instant) and deals your opening hand. Keep it or take a mulligan; with London you then choose which cards go to the bottom.
3. **Play.** Drag cards anywhere on the battlefield or to another zone; double click taps a card on the battlefield or plays one from the hand. Right click on a card shows everything you can do to it (counters, power/toughness, labels, attach, arrows, transform, face down, piles…); on the empty battlefield, untap (everything or only creatures, artifacts, a creature type…), organise, create tokens or a marker. Drag on the empty battlefield to select several; dragging them moves them together, and one undo puts them all back. Hover any card to see it large with its status. A click on the library draws; its right-click menu mills, scries, surveils, searches, reveals and casts (discover, cascade…), shuffles and plays the top card, for when a card of yours lets you («Play the top card»: if it is not face up, you see it first and decide). Next to your life (− and +, or the wheel; holding − or + moves it 10 at a time, which also works in the commander damage table) are the pass-turn button and the counters you choose; above it, what you carry: poison, damage from each commander, monarch, initiative and the city's blessing (in red when it reaches the limit). Online, when you look at another player's board, the life on it is theirs (with their name): what you add or take there goes to them. Your life's menu also adds or removes several poison counters at once («Poison…», negative to remove). Right-clicking a player's thumbnail also deals damage, gains life or adds poison to that player, and the other players' pointers show with their name on any board, large or thumbnail. The bar shows a sun or a moon when the game has day and night. The phantom at the top right is the imagined opponent's life and works like a player: its right-click menu deals damage, gains life, adds poison and commander damage, an arrow can target it, and it turns red when it would be out. Cards show small markers for what lasts on them (doesn't untap, phased out, notes).
4. The bar at the top has the turn and its clock, pause, undo/redo, dice and coins, tokens, the game log, the mat, "Table settings" (the table settings without leaving the game; changing your mat there changes it for every player, not only on your screen), the shortcut list, full screen (F11), restart (same list, new game), end the game, edit this deck and leave.
5. **Sparring.** The "Sparring" button on the bar turns on a phantom opponent that answers some of your plays the way a Commander table would: it counters what you cast, removes threats that land and wipes the board when you pass with many creatures. Choose how hard (Off, Light, Realistic, Cutthroat; also when starting and in Settings). When it reacts you see its card, why now and why, and you choose: "Resolve it" (Enter) applies it, "I have an answer" (A) lets it fizzle, "Doesn't apply" (Esc) clears it. It never looks at your hand, of your lands only touches the very strong ones (like Gaea's Cradle) and cannot cast what it could not pay for in that round. Its panel lists the reactions of the game.

   **More ghosts.** To simulate a multiplayer table, choose how many at the entrance ("Ghost opponents", up to 9) or use "Add another ghost" in a ghost's right-click menu (hold it on a phone). Each one has its own life, poison and commander damage and can be attacked with an arrow. They do not bring more reactions: Sparring answers the same.

**Playing with several people.** «Local game…» seats from 2 to 10 players on the same computer, each with a deck of the library: you choose the format, whether teams play (with or without friendly fire and shared life, Two-Headed Giant, or an archenemy against everyone), best of 1, 3 or 5 (there is no sideboard: what you play is the list; if you allow it, each player can switch deck or list between games and the others are told), who starts and the seat order (drag the players or shuffle), and whether everyone draws by themselves at the start of their turn ("Draw at the start of the turn": off, a "Draw" button appears instead; the choice is remembered for the next game, also in the Play tab and online). The player chips in the corner pass the screen from one player to the next, hand included; Settings can do it for you when the turn changes. With several boards a selector arranges them: one board, split in two, a large board with the others as thumbnails, or a grid (with the teammates together when there are teams); the choice is remembered for that number of players. In a game with teams the teammates see each other's hand without asking (the option "Teammates see each other's hand" turns it off); everyone else's hand is always visible as card backs — in the large board and in the thumbnails, with the back of that player's deck even for double-faced cards. Commander games add a commander damage table and tax; Planechase shows the active plane and the planar die; Archenemy gives the archenemy their schemes. Online, the same table is played through «Online…» with a code: the host creates the game and shares the code or its link («Copy link», or «Share» on Android); the others paste it as they received it (a link also works) and press Enter. If the host leaves or drops, another player carries on as host.

**Friends and messages.** «With friends…» (and the people button on the top bar) opens «Friends». The first time it explains what is sent to the Tapete server and asks you to accept; nothing is sent before that, and everything else in the app works without it. Then you get your friend code (`TAP-XXXX-XXXX`), its link and a QR that any phone camera opens; add someone with their code or link (on a phone you can scan their QR). Messages are end-to-end encrypted: the server only stores bytes it cannot read, and deletes them once delivered. While you host an online game that has not started, «Invite to your game» sends your friend the code; they press «Join». «Your status» is what they see of you: «Online» (away by itself after 10 minutes without using the app), «Away», «Do not disturb» (no notifications) or «Invisible» (they see you offline since that moment). You can also write a status message, and while you play they see the type of game instead («Online multiplayer · 2v2»), unless you turn that off. Each friend has a safety number: compare it in person and mark them as verified; if their key changes, the app warns you. You can remove or block someone, report them, get a new code, and leave the service (optionally deleting your data on the server and on this device). See [Friends and Messages](Friends-and-Messages).

![Four players on one table: each board in its player's colour](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/table-grid.jpg)

**Who goes first.** Unless you choose it yourself, a wheel with everyone's names spins while the table is prepared and stops on the player who starts. If someone lost the previous game of a match, they start and there is no wheel. During play, the bar says whose turn it is ("Your turn" online), the player's board has a ring in the app colour, a notice appears when the turn changes, and a flag marks who went first for the whole game. The wheel can be turned off in Settings › "Game table".

**Several commanders.** A deck can have as many as you want (partner, a background, the four Ninja Turtles…): they all start in the command zone and each has its own tax. In a list to play, choose them all in «Commander»; with more than two, it only warns that the official rules do not allow it. With "Share commander tax" (when creating a Commander game, off by default; the app remembers your last choice) they share it: each time one of them goes back to the command zone, casting any of them costs 2 more. If the count is wrong, correct it from the commander's menu ("One more time", "One less time"): it changes for all of them.

**Experimental decks: cards that are not out yet.** In the deck's properties (or its menu in the library), mark it as "Experimental deck". From then on:

- Right-click an image that is not linked › "Card data…" and say which card it is: name, cost, type, text, power and toughness. You can type it, paste the text of a spoiler or read it from the image (the mana cost always has to be typed).
- "New card", in the "Experimental cards" section of the list panel, makes one from scratch and paints its proxy.
- When you load a list, the cards that are not found go in as proxies with their name, ready to fill in.
- The statistics count them (without a price) and you can design them like any other card. In a game they are only played if you turn on "Allow experimental cards" when creating it.
- "Are they out yet?" looks for them on Scryfall and links them without losing your image or design, or changes them for the official card.

**Playing without filling anything in.** If the app does not find some cards of your list, you can still try the deck: turn on "Allow experimental cards" when creating the game (off by default; online, the host decides). The ones that were not found are played with only their name. If you prefer to see them, upload your own image or a proxy with the text written on it, naming the file like the card: it takes the place of the name. Any of them can be the commander (choose it in a list to play, or put its name under "Commander" in the written list), and when it resolves it goes to the battlefield; set its power and toughness by hand. When the card comes out, link the image to it and it gets all its data. In a deck loaded with an earlier version, load the list again so that the app notes which ones are missing.

**What a card gives while it is there.** When a card such as Elvish Archdruid enters, a notice offers what its text says ("+1/+1 to your other Elves") and one tap applies it; nothing is applied without you. Elves that enter later get it too, and when the Archdruid leaves it goes away by itself. You can also do it by hand: "Effects" in the menu of the card that gives it, or "Add counter…" → "Comes from a card" on the one that gets it. It works for Equipment (the bonus follows whoever carries it), for cards exiled until something leaves and for stolen ones. "Effects on the table", in the "⋯" of the bar, pauses or ends any of them with the card still there, and reminds you of the rules that nobody applies but you, like costs or prohibitions. Real counters are separate: they stay. "Give an effect…" does by hand everything the texts can do, and can start from what the card says so you only change what is different.

**Diving.** A diving creature can't be blocked until it deals combat damage while attacking, however many turns that takes. Choose "Dive" in its menu (or accept what the card offers) and attack with an arrow as usual: when you confirm the combat, leave the combat phase or pass the turn, the ones that dealt damage come to the surface by themselves and a notice says so, with "Still diving" in case it was prevented. The ones that did not attack, or dealt nothing, stay under.

**Combat assistance.** It is chosen when the game is created ("Combat assistance", off by default; the app remembers your last choice) and stays for the whole game. Off, combat is just arrows and everyone counts their life by hand. On, attacking (dropping your creatures on a player or with an "Attack / target" arrow) taps your attackers (unless they have vigilance), and the defender blocks with an arrow from their creature to the attacker ("Attack / target" or "Block…" in its menu), with "Block with…" in the combat panel or by dropping the creature on the attacker's row. The panel shows what would happen: the damage each player takes (trample, deathtouch, first and double strike, lifelink, infect, toxic, commander damage…), and the creatures that would die. The defender can correct the totals and confirms with one tap; one undo takes it all back. It reads the keywords of each card, the ones you put by hand (also until end of turn, including marks such as "Deals damage by toughness" or "Can't block"), what Auras and Equipment give, and known cards like Arcades or Furnace of Rath. A Fog or "no creature can block" goes on the player, with "Combat effects…" in their life's menu. It never forbids anything: a block it thinks is illegal is only warned about, and the creatures that would die wait for their controller to send them to the graveyard with one tap.

**Deaths and absentees.** The table never decides that someone is out: when a player reaches 0 life, ten poison counters or 21 damage from one commander, it asks them "Are you out of the game?" (who caused it can be chosen) and tells the others, who may mark it themselves after 15 seconds. When someone loses 5 or more life on another player's turn, the active player is asked whose damage it was with one click. If a player's connection drops, everyone sees it; after 30 seconds the next player can **skip their turn** and, in the mulligan, after a minute the absent player keeps their hand. The host can **expel** a player (from the player's menu on the table or from the lobby): they are eliminated and cannot come back into that game.

**Piles, hand and boards.** Select several cards and use «Pile» › «Pile up the selected cards», or right click the empty battlefield and choose «Pile lands by colour» to group your lands by the mana they make (tapped ones apart). Any pile, of tokens or of different cards, shows «×N» and can be split again from its menu («Take one», «Take several…», «Split»). The small button over your hand sorts it by mana value, type, colour or name, or leave it «As I drag them» and drag a card within the hand to place it. With several players, «Board layout» on the bar also sets the order of the boards. In «Dice and coins» you can flip several coins at once (Yusri, Fortune's Flame) and see how many flips you won and lost; the tokens dialog has buttons to make the tokens larger and, on a computer, to maximise it.

**Controlling another player's turn.** For Mindslaver or Emrakul, the Promised End, right click that player's life and choose «Control their turn» › «Their next turn». When their turn comes, you see their hand and play it on their board (online, the bar chip takes you there), including passing their turn; online, they can only chat or end the control. The violet chip on the bar shows who controls whose turn and ends it.

Almost everything has a key: T taps, G graveyard, H hand, E exile, C counter; over the library D draws and 1–9 draws that many; Ctrl+Z undoes, Ctrl+Enter passes the turn. Press **?** for the full list.

**The log and the chat.** The side panel (button on the bar) has three tabs: Log, Notes and Chat. **Notes**: your reminders (the mana of a sacrificed Treasure, an effect until end of turn), public or private, permanent or deleted when the turn passes. A note can also hang from a card on the battlefield: right click the card ("Add note…"; "Unpin my notes" unpins yours), or right click the empty battlefield ("Add note…") for a free note, shown as a sticky note at the top left; click it and then a card to pin it there. A pinned note comes loose by itself if the card leaves the battlefield. **Log**: one line per thing that happened, with an icon by kind and the time; pass-turn lines say how long the turn took; hover a card's name to see it large; on the latest plays, "To stack" sends a card that went straight to the battlefield through the stack instead; and in solitaire each line has "Undo to here". **Chat**: messages of up to 500 characters and quick notices of one click (Wait, I respond, OK, Pass, Your turn, Thinking: Alt+1…6); Enter opens the chat. Ctrl+Shift+1…4 put a priority signal next to your name (no response, wait, thinking, away); choosing the same one again clears it. Others' messages also pop up as a bubble for a few seconds. You can mute a player **for yourself** only. Spectators can read but not write.

**The end of a game, your history and replays.** When the game ends, a summary shows the winners and how, each player's place (round they fell and who knocked them out), rounds and duration; from there you can look at the table (Escape does it too; "See the result" brings the summary back), **watch the replay**, play another game or leave. The replay moves to any moment of the game: slider, previous/next turn, play with speed from 0.5× to 8×, and "View as" to see it as any player or with everything in view; nothing can be played in it. Every game you finish is kept in the **Games** tab of the deck's properties (library): wins, win rate, rivals, rounds, duration and date, with "Watch replay" and a button to delete it. The **History** button of the Play screen shows all your finished games, from every deck, with the deck and the play list (the cards you chose when the deck has more than fit) each seat played; you can search by deck, list, player or note and filter by result and format. In an online game, the host and every player who followed it from the mulligan keep the whole game with its replay, filed under the deck they played; a guest who came back in the middle keeps only the summary (no replay); spectators keep nothing. The app keeps its own copy of the card images a replay needs, so it still shows every player's cards after the cache is cleared.

**Your game is kept.** Switching to another tab leaves the game open; leaving the table asks whether to end it or keep it for later; closing the app saves it. Next time, the Play tab offers "Resume the game". While a game is open the app does not install updates (it would restart in the middle of the game).

Settings › "Game table" adjusts card size, the large view, image quality, how dice and coins are drawn (3D with physics, a light 3D, 2D or automatic; the result is always the one the app decided, the animation only shows it), the look of your dice and coin (colour, number colour, finish, an image of your own, the coin's metal, with a sample to try) and their sound, the sounds of the cards, the turn and the chat (each with its own switch), animations, shadows, a 3D effect you can turn off (a dragged card lifts off the mat with its shadow and tilts just slightly as you move it, and your hand leans back a little, with depth), a frame counter and a performance mode (if the table runs slowly for two minutes, the app offers it). See [Game Table](Game-Table).

## Settings

The gear opens a dialog (`src/features/settings/settings-dialog.tsx`, `SettingsDialog`) with nine cards, top to bottom:

| Section | Component | What it does |
|---|---|---|
| Language | `SettingsDialog` | A drop-down with the 15 interface languages, each with its flag and its own name (`LanguagePicker`). Remembered in the browser storage key `tapete.lang` (`language-provider.tsx`). Default English. It changes only the interface, not the language of printings or of designed cards. |
| Updates | `settings/updates.tsx` (`Updates`) | "Check now"; a switch to look for and download new versions automatically (on by default; `ui-store` preference `autoUpdate`); shows notes, progress, and "Restart and update". On a copy that did not come from an installer (for example `pnpm tauri dev`) it says updates are only available in the installed app. See [Releases and Auto-Updates](Releases-and-Auto-Updates). |
| System tray (desktop) | `settings/tray.tsx` (`TraySettings`) | Whether closing the window leaves Tapete open in the system tray (on by default). The icon's menu opens it where it was or on one of its tabs, and "Exit Tapete" closes it completely. See [Settings and Shell](Settings-and-Shell). |
| Names in other languages | `settings/language-names.tsx` (`LanguageNames`) | Downloads (the size is shown on the button) an MTGJSON-derived index of card names in every language into a local SQLite database, so foreign-language names resolve offline. Can be updated or removed. |
| Appearance | `settings/appearance.tsx` (`Appearance`) | Light/dark/system; interface size; smooth scrolling; surface style (Flat, Zeus embossed 3D, Hera floating glass) with optional filigree; background (plain or gradient) for the Flat style; card material (solid, glass, matte with grain); effects (blur, grain, shadow strength, whether side panels are included); colour theme (more than forty built in). |
| Game table | `settings/table.tsx` (`TableSettings`) | Play: offer what a card gives when it enters, show the phantom's life, hold the button to open the card menu. Board: size of battlefield cards, size of the large view, status panel, 3D effect and how strong it is (four levels). Performance: image quality, dice and coins, reduce animations, shadows, frame counter, "Performance mode (everything at minimum)". See [Game Table](Game-Table). |
| Frame packs | `settings/frame-packs.tsx` (`FramePackSettings`) | The downloadable frame packs (the "Original" ones and those from the packs repository, such as Balatro), each with its download button, and the extra content of the ones already downloaded. It is the fixed place for them on every form factor. See [Frame Packs](Frame-Packs). |
| Storage | `settings/storage.tsx` (`StorageSettings`) | How much the thumbnail cache takes, with "Clear thumbnail cache" (they are generated again when seen; deck images are not touched), and "Free up space" (images no deck uses any more). |
| About | `settings/about.tsx` (`AboutSettings`) | "Support Tapete" opens a page of the Tapete website in the browser with the ways to help. Tapete is free and stays that way: helping unlocks nothing. |

**"More themes…"** in Appearance opens `settings/tweakcn-themes.tsx`, with the tweakcn community gallery inside: open a theme there, press its share button and paste anywhere in the dialog (Ctrl+V), or paste any tweakcn link or theme id in the field, and Rust (`src-tauri/src/themes.rs`) downloads it, converts it to CSS, and downloads its Google Fonts to the app data folder. Installed themes are appended to the theme list at startup. See [Themes and Skins](Themes-and-Skins).

![Settings](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/settings.jpg)

The same two actions are also in the decklist panel (clear the cache) and the library (free up space): clearing the cache never loses deck images (see [Storage and Blobs](Storage-and-Blobs)).

## On a phone or tablet

Tapete also runs on Android phones and tablets. It is the same app with the same decks, rearranged for a touch screen; everything in this guide applies, with the gestures below instead of the mouse. The reference with the reasons is [Mobile](Mobile).

![Sheets on a phone](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/mobile/sheets.jpg)

### Installing

1. On the phone, open the repository's *Releases* page in the browser and download the `.apk` of the latest version.
2. Open the downloaded file. Android will ask you to allow installing apps from that source (your browser or file manager): allow it once. If it also asks about a security scan, you can continue.
3. Open Tapete. Updates then arrive inside the app: **Settings > Updates** (or the update button) downloads the new version and **Install** hands it to Android, which asks you to confirm and reopens the app.

The app is not on Google Play. Only the official `.apk` installs over an existing copy, and uninstalling the app erases its library, so export your decks as `.tapdeck` files first if you want a copy.

### How the screens change

- **Phone.** The five screens are tabs at the bottom (Play, Library, Deck, Design, Search) with **More** for Settings, the tutorial and updates. In Deck, three tabs: **List**, **Sheets** and **Export**. Dialogs fill the screen. The app always runs full screen on Android (the system bars are hidden; swipe from the edge to see them for a moment), every screen has the same top bar with its main action and a **...** button for the rest, and menus open from the bottom as sheets with a close button at the top right.
- **Tablet.** Deck shows the list and the sheets side by side, and **Export** opens from a button in the top bar. The Design card list opens from a button.
- **Design on a phone** has the same six tabs and options as on a computer. Upright, the card is on top and the form below; on its side, the card fills the height and the form is on its right. Renumbering, designing the whole deck, exporting images, collections and fonts and packs are in the card's "..." menu.
- **Play on a phone** shows one board at a time, with a bar to switch between players, a full-screen **Hand** and a life screen. Turn the phone sideways to play; the game stays open if you go to another app. In **Play**, the decks take the screen and a panel with the name, the format and the list to play sits at the bottom (on the right when the phone is on its side); life, mulligan and the other options are in the **Options** button. Tapping a card on the table shows it whole and large, with the close button next to it.

### Gestures

| Instead of... | On the touch screen |
|---|---|
| Right click | **Hold** (about half a second) |
| Hover to see a hint | A small **i** next to the explanation; hold an icon button to see its name |
| Hover over a card to read it on the table | **Tap** it |
| Ctrl+click to pick several | Hold a deck in the Library to start selecting, then **tap** more |
| Dragging a card on the sheets | Drag it by its **handle** (it shows on the selected card); a **tap** on the selected card opens its menu |
| Ctrl+wheel to zoom the sheets | **Pinch** with two fingers |
| Dragging the artwork in Design | Drag it with one finger; **pinch** to enlarge or shrink it |
| Zoom the table | **Two fingers** on the battlefield |
| Keyboard shortcuts | The buttons and menus; shortcuts shown in menus are hidden |

The first time sheets appear, the zoom fits a sheet to the screen width. The **back** button or gesture closes whatever is open (dialog, menu, sheet), then goes back a screen, and finally asks you to press it again to leave. The app saves your deck and the card you are designing when you leave it, so nothing is lost if Android closes it in the background.

### Files and sharing

- Import and export use Android's own file picker. A PDF split into several files, or PNG images, come out in a single **ZIP**.
- After exporting, **Share** sends the file to another app (a PDF viewer, messages, a printing service). **Open with** a `.tapdeck` from your files app imports it, asking first how.
- To pass a deck to another device, use **Send / Receive** in the Library or **Share...** in a deck's menu: see [Deck Sharing](Deck-Sharing).
- You cannot paste an image from the clipboard or drop files onto the app; use "Upload cards".
- Large PDFs need memory: the app warns before a PDF that might not fit. Lowering the quality to JPEG 90 helps.

## Where your data lives

The app uses the OS-standard per-app folders for the identifier `com.estigio.proxybuilder` (`tauri.conf.json` `identifier`):

| Folder | Contents | Safe to delete? |
|---|---|---|
| App data dir | `library.db` (SQLite: decks, tags, presets, settings), `blobs/` (deck images by SHA-256), fonts (including the downloaded Japanese/Korean/Chinese ones), packs, installed themes, OCR models, `games/current.json.gz` (the game in progress), `games/images/` (the images the replays of your finished games need) | No: decks depend on `blobs/` |
| App cache dir | `renders/` (thumbnails and derivatives), `mesa/` (the card images of the game table), Scryfall name catalogue | Yes: it is rebuilt |
| App log dir | `tapete.log` (every network request is logged, which lets you verify a saved deck downloads nothing) | Yes |

Updating from 4.1 renames the app data folders and files that had Spanish names (such as the game in progress and the replay images) and keeps a copy of the database as it was before, `library.db.before-v13`; the cache folders keep their names. See [Storage and Blobs](Storage-and-Blobs).

Decks are local and private. Moving a deck between computers: export `.tapdeck` from the library or the export menu, import it on the other machine, or pass it directly with **Send / Receive** ([Deck Sharing](Deck-Sharing)). See [Storage and Blobs](Storage-and-Blobs).

## Keyboard shortcuts and mouse

Found in the code (`features/preview/preview-pane.tsx`, `features/shell/use-initial-deck.ts`, `features/library/library-screen.tsx`, `features/design/design-screen.tsx`, `features/tutorial/tutorial.tsx`, `features/table/shortcuts.ts`):

| Where | Keys |
|---|---|
| Deck sheets | Ctrl+Z undo, Ctrl+Shift+Z redo, Ctrl+A select all, Ctrl+D duplicate selection, Delete remove selection, Escape clear selection, Ctrl+wheel zoom |
| Library | Ctrl+F focus search, Ctrl+A select all, Delete delete selection, Escape clear search or selection |
| Design tab | Alt+Left/Alt+Right move between cards |
| Play tab | A card under the pointer (or the selection): T tap, R transform, F face down, C counter, +/− +1/+1, X power/toughness, G graveyard, H hand, E exile (Shift+E face down), S shuffle into the library, B bottom, I inspect, P highlight, A attach, D attack/target. Over the library: D draw, 1–9 draw that many, S scry, U surveil, M mill, V view, T search, L search a land, H shuffle. Anywhere: U untap all, Ctrl+Z / Ctrl+Y undo/redo, Ctrl+Enter pass the turn, Ctrl+A select the battlefield, Escape clear, ? the list |
| Tutorial open | Left/Right arrows (and Enter) move between steps, Escape closes; those keys do not reach the screen underneath |
| Any screen (desktop) | F11 enters or leaves full screen. In full screen the top bar shows minimize, exit full screen and close (closing leaves the app in the system tray or, with that setting off, asks first if something would be lost) |
| Deck name | Enter confirms, Escape reverts |

On macOS the Command key acts as Ctrl (the code checks `metaKey`). Interface text is not selectable except in input fields and copy boxes.

## Troubleshooting

- **Windows 11 blocks Tapete and gives no button to open it**: that is Smart App Control, not the blue SmartScreen screen. It stops unsigned programs that Microsoft does not know yet, also when they are already installed; it does not mean a virus was found. Windows has no exception for one program. The only way to open Tapete there is to turn it off in Windows Security › App & browser control › Smart App Control, and that removes this protection for every program. With Windows up to date it can be turned on again, but then it blocks Tapete again.
- **A card says "not found"**: check the name; try the card search ("Add card") or a different language setting. The slot keeps a warning until fixed.
- **Scryfall works in the browser but not in the app**: the error now says why. "Couldn't connect to the server…" means the app never reached it (firewall, antivirus or a proxy; the system proxy of Windows and macOS is used). "The server refused the request (error 403)…" means Scryfall's Cloudflare refused this network: usually a VPN, a proxy or a blocked or flagged connection; try another network. The `network:` lines in `tapete.log` (Windows: `%LOCALAPPDATA%\com.estigio.proxybuilder\logs\`) carry the full detail.
- **On Android, "Install" opens a settings screen**: Android needs you to allow Tapete to install apps; allow it, go back and tap **Install** again.
- **Update says it is unsupported**: you are running a build that did not come from an installer (dev build), or from a bare binary.
- **Update asks for a password on Linux**: expected for `.deb`/`.rpm` (installed with `pkexec`).
- **I closed the window and Tapete is still open**: it is in the system tray. "Exit Tapete" in the icon's menu closes it completely; to have the window close it, turn off Settings > "System tray".
- **"Close Tapete?" appears when exiting**: something would be lost or interrupted (a running job, an update downloading, unsaved changes in the card or in a window). Read the list: cancel to go back and finish or save, or "Close anyway".
- **"A job is running"**: installing an update or freeing space is refused while a long job (export, resolving, OCR) runs or, for freeing space, while a game is open; wait or cancel it. With a game open on the table the update says "A game is open: finish it or leave the table to update.": end the game or leave the table (keeping it for later) and install.
- **Dialog animations invisible in a VM or on a GPU-less screen**: run with `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1` (see [Development Setup](Development-Setup)).
- **Log file**: `tapete.log` in the app log dir lists what the app did and each request it made.

## See also

- [Documentation](Documentation), [Glossary](Glossary), [Tutorials](Tutorials)
- [Architecture](Architecture), [Frontend Architecture](Frontend-Architecture)
- [Decklist Panel](Decklist-Panel), [Export](Export), [Statistics](Statistics), [Deck Library](Deck-Library)
- [Designer Overview](Designer-Overview), [Frame Packs](Frame-Packs)
- [Game Table](Game-Table), [Game Engine](Game-Engine), [Mobile](Mobile), [Deck Sharing](Deck-Sharing)
- [Releases and Auto-Updates](Releases-and-Auto-Updates), [Development Setup](Development-Setup)
