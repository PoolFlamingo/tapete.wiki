# Tapete wiki

**English** · [Español](Documentación)

Tapete (called Proxy Builder until 4.0.0; see [Rename to Tapete](Rename-to-Tapete)) is a desktop and Android app (Tauri 2 + Rust + React/TypeScript) to prepare, test and play *Magic: The Gathering* decks: library, statistics, game table, friends, card editor and print-ready PDF. This wiki is the reference for understanding, extending, debugging and rebuilding it. The user-facing presentation is the repository `README.md`.

Every page describes the code as it is now, with real file paths and symbols, and tries to explain **why** things are built the way they are. Anything not verified in the code is marked **Inferred:**.

## Start here

| If you want to… | Read |
|---|---|
| Use the app | [User-Guide](User-Guide) |
| Use it on a phone or tablet | [Mobile](Mobile) |
| Move decks to another device | [Deck-Sharing](Deck-Sharing) |
| Build and run it | [Development-Setup](Development-Setup) |
| Understand the whole system in ten minutes | [Architecture](Architecture) |
| Know the rules every change must follow | [Conventions](Conventions) |
| Look up a term | [Glossary](Glossary) |
| Find which file does what | [File-Index](File-Index) |

## Pages by area

### Project and process
- [Development-Setup](Development-Setup): prerequisites, pnpm policy, commands, bindings, hooks.
- [Testing-and-CI](Testing-and-CI): vitest, cargo tests, golden tests, every `pnpm check*` gate, the CI workflows.
- [Releases-and-Auto-Updates](Releases-and-Auto-Updates): the release script, signing model (including the Android key), the Android APK, in-app updater.
- [Rename-to-Tapete](Rename-to-Tapete): what the change from Proxy Builder to Tapete touched, what stays as it was and why.
- [License](License): GPL-3.0-or-later, where it is declared, what it does not cover and which dependency licences are compatible.
- [Conventions](Conventions): architecture, design-system, i18n and code rules with their rationale.

### Architecture and Rust application
- [Architecture](Architecture): layers, process boundaries, data locations, diagrams.
- [IPC-and-Error-Handling](IPC-and-Error-Handling): every command, `AppError`, bindings, long jobs and events.
- [Rust-App-Layer](Rust-App-Layer): startup, `AppState`, the `tapimg://` protocol, thumbnails, Tauri configuration, and the Android layer (`tls.rs`, `lifecycle.rs`, the Kotlin plugin).

### Data
- [Deck-Model](Deck-Model): `Deck`, `DeckCard`, sources, marks, print settings.
- [Storage-and-Blobs](Storage-and-Blobs): SQLite schema and migrations, blob store, cache, data directories.
- [Deck-Package-Format](Deck-Package-Format): the `.tapdeck` file.
- [Deck-Library](Deck-Library): the deck library (tags, favourites, notes, covers, offline details).
- [Experimental-Cards](Experimental-Cards): cards that are not out yet: written by hand, pasted or read from a photo.

### Getting cards
- [Decklist-Parsing](Decklist-Parsing): accepted list formats, the parser, the list exporter, Archidekt import.
- [Scryfall-Integration](Scryfall-Integration): client, resolution pipeline, languages, search, token detection.
- [External-Sources](External-Sources): the allow-listed non-Scryfall sources (Cockatrice, magicthegathering.io, MTGJSON).
- [Card-Identification-and-OCR](Card-Identification-and-OCR): linking custom images to real cards, OCR, batch linking.
- [Identify-From-a-Photo](Identify-From-a-Photo): recognising real cards and their printing from a photo, or with the live camera scanner on Android.

### Layout, images and PDF
- [Layout-Engine](Layout-Engine): `PagePlan`, the single geometry for screen and paper.
- [Imaging-and-PDF](Imaging-and-PDF): framing, bleed, corners, the PDF writer.
- [Export](Export): the export job, presets, list export.
- [The-Card-Stamp](The-Card-Stamp): the «Tapete · Not for sale» stamp on every printed or exported card, why it cannot be turned off, placement, languages and fonts.
- [Live-Preview](Live-Preview): the sheet preview, slots, drag and drop, image unmounting.
- [Statistics](Statistics): deck statistics, prices, probabilities.
- [Commander-Bracket-and-Combos](Commander-Bracket-and-Combos): the bracket of a deck, its combos, what to cut, the power score and how fast it wins.

### Card designer
- [Designer-Overview](Designer-Overview): concepts and how the designer fits in.
- [Designer-Engine](Designer-Engine): the rendering engine (`tapete-core::design`).
- [Designer-Composition](Designer-Composition): multi-face cards, layouts, abilities, bodies.
- [Frame-Packs](Frame-Packs): the pack format, built-in, Original and downloadable packs, free fonts.
- [Designer-App-Layer](Designer-App-Layer): the Tauri side of the designer.
- [Designer-UI](Designer-UI): the "Design" view.
- [Card-Editor-Dialog](Card-Editor-Dialog): "Edit card".

### Game table
- [Game-Engine](Game-Engine): the pure engine of the game table (`crates/table_engine`): model, actions, randomness, visibility, undo and replay, teams, turn order, deaths, best-of encounters and the summary of a game.
- [Game-Table](Game-Table): the "Play" tab: the session around the engine, image preparation, saving and resuming, mat, board, several players (local game, layouts, teams, formats, deaths), drag, menus, shortcuts, the log and the chat, the end summary, history and replay, sounds and settings.
- [Online-Play](Online-Play): online games: iroh P2P with a host and guests, the direct code and its links, host handover without a server, images over the network, absentees and expelling, relays.
- [Friends-and-Messages](Friends-and-Messages): friends, end-to-end encrypted messages and game invitations through the Tapete server: consent, signed requests, the encryption key, the safety number, the sync loop, links and the QR.

### Mobile and moving decks
- [Mobile](Mobile): the phone and tablet layouts, touch rules, the Back button, the life cycle, files and sharing on Android, TLS, limits and what has not been tried.
- [Deck-Sharing](Deck-Sharing): sending and receiving decks between devices: nearby devices, the code and the QR, the offer, with or without proxies, replacing a deck that already exists.

### Frontend
- [Frontend-Architecture](Frontend-Architecture): structure, shared components, build config.
- [State-Stores](State-Stores): the zustand stores and their data flow.
- [Internationalization](Internationalization): `t()`, dictionaries, the three kinds of language.
- [Themes-and-Skins](Themes-and-Skins): themes, skins, materials, tweakcn themes.
- [Icons](Icons): Iconify icons, the generated bundle (`pnpm icons`), the icon picker and its Rust client.
- [Settings-and-Shell](Settings-and-Shell): the app shell and the settings dialog.
- [Tutorials](Tutorials): the guided tour of each screen and the help button.
- [Decklist-Panel](Decklist-Panel), [Add-Card-and-Variants](Add-Card-and-Variants), [Set-Browser](Set-Browser): the card-getting dialogs and panels.
- [Card-Search](Card-Search): the Search screen, looking up any card without a deck.

## Languages

English is the reference language. Every page also exists in Spanish under its translated title (for example [User-Guide](User-Guide) is [Guía de usuario](Guía-de-usuario)); a language bar under each title and the paired links in the sidebar switch between them. Spanish index: [Documentación](Documentación).

## Keeping the wiki current

The wiki is part of the definition of done: any change that adds, modifies or removes a feature, command, setting, format, migration, architecture rule or release step updates the affected pages in the same piece of work. Page conventions:

- Flat files named `Page-Name.md`; links written `[Text](Page-Name)` without `.md`.
- Each page starts with a one-to-three sentence summary and ends with a `## See also` list.
- Paths and symbols in backticks, checked against the code; uncertain claims marked **Inferred:**.
- Mermaid for diagrams. No secrets, no local absolute paths, no dates or personal names.
- New pages are linked from this page and from the sidebar, in every language, and every change is applied to all language versions.
