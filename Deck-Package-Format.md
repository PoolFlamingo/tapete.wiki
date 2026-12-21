# Deck Package Format

**English** · [Español](Formato-del-paquete-de-mazo)

A `.tapdeck` file is a ZIP that carries one deck together with every image it uses, so it can be moved to another computer (or backed up) without losing anything. Code: `src-tauri/src/package.rs` (`export`, `import`, `deck_blobs`), commands `deck_export_package` / `deck_import_package` in `src-tauri/src/commands/library.rs`, and, for the import dialog, sharing and passing decks, `package_read`, `package_import`, `deck_package_info`, `deck_package_save` and `deck_package_share` in `src-tauri/src/commands/transfer.rs`. On Android the paths are `content://` URIs and go through `src-tauri/src/file_access.rs`.

The format is deliberately boring: a JSON manifest plus the original image files, in order, so that the ZIP can also be opened by hand. Import distrusts everything in the file. Up to 4.2 the extension was `.pbdeck`: those files still open (see «Version compatibility»).

## Contents of the ZIP

```
x.tapdeck
├── cards/
│   ├── 001 Sol Ring.jpg
│   └── 002 Fire - Ice.jpg, 002 Fire - Ice (back).jpg
├── tokens/        113 Bird.jpg
├── backs/         Deck back.png, 007 Forest.png
├── art/           001 Sol Ring.png
├── before/        001 Sol Ring.png
├── emblems/       My set.png
└── manifest.json
```

### `manifest.json`

Serialized from the private `Manifest` struct (pretty-printed JSON):

| Field | Type | Meaning |
|---|---|---|
| `format` | string | Must equal `FORMAT = "tapete-deck"`. |
| `version` | u32 | Package version, currently `VERSION = 4`. |
| `deck` | `Deck` | The whole [Deck-Model](Deck-Model) value, as JSON (cards, settings, default back, `decklistText`, marks, designs...). |
| `collections` | `Vec<Collection>` | The designer collections referenced by the designs in the deck (`design.collection`). `#[serde(default)]`. |
| `library` | optional | Library data: `tags` (`[{name, color, icon?}]`; `icon`, an Iconify id, is written only when the tag has one), `notes` (string), `language` (optional language override), `deckKind` (optional format chosen by hand: `commander`, `constructed` or `limited`; an older app ignores it), `dismissedCombos` (ids of the combos that are not intended; omitted when empty, and an older app ignores it), `lineage`, `updatedAt` and `cover` (see «Import options, lineage and «without proxies»»), `optimized` (see «Optimized packages»), `gameLists` (the game table's game lists, `[GameList]` with copy ids of this deck; omitted when empty). `#[serde(default)]`; every inner field also defaults. |
| `images` | object | Where each image is: SHA-256 → path in the ZIP. This, and not the file names, is what import reads. |

Short example of the shape (abridged):

```json
{ "format": "tapete-deck", "version": 4,
  "deck": { "id": "...", "name": "...", "cards": [ ... ], "settings": { ... } },
  "collections": [],
  "library": { "tags": [{ "name": "Tournament", "color": "red" }],
               "notes": "", "language": "es" },
  "images": { "<sha256>": "cards/001 Sol Ring.jpg" } }
```

### Which blobs are packed

`deck_blobs(deck)` returns the set (a `BTreeSet`, so order is stable) of hashes of: the default back, every card front, every `Dfc`/`Custom` back, and every designer image (`CardDesign::blobs()`: art, "crop" source blobs, own emblem, "before" front and back). `write` adds the emblem of each exported collection. Each is written once, with the extension of the stored file.

### Where each image goes

`package_layout::paths` (`src-tauri/src/package_layout.rs`) gives each image a folder by kind and a name made of the card's position in the deck (at least three digits, the same number in every folder) and its name:

| Folder | What |
|---|---|
| `cards/` | The finished cards. The other face of a double-faced card goes next to it, with `(back)`. |
| `tokens/` | The same for tokens and emblems. |
| `backs/` | The deck's back (`Deck back`) and those chosen for a single card. |
| `art/` | The illustrations of the designs. |
| `before/` | What each card was before being designed, and the cards an illustration was cropped from. |
| `emblems/` | The custom set symbols of the collections and of the cards. |
| `other/` | Nothing today: an image the layout does not know goes here by its hash, so that it is never lost. |

Why: whoever extracts a package finds the cards in order and apart from the source images, instead of hundreds of files named by their hash. An image used in several places goes once, in the first folder that claims it. Names are cleaned for every file system (`file_access::safe_name`), and two that only differ in case get a number.

### What does **not** travel

| Not included | Consequence on the other computer |
|---|---|
| Imported fonts and frame packs (`app_data_dir/fonts`, `frames/`) | Designs fall back to the built-in ones ("the house" fonts and packs). |
| Favourite flag | Not part of `Library`. (The chosen cover card does travel, as `cover`.) |
| Card ids | Regenerated on import. |
| Scryfall metadata cache | Not needed: `CardMeta` is inside each card. |

## Version compatibility

| Package `version` | What it adds |
|---|---|
| 1 | Deck + images. |
| 2 | Designer data (`DeckCard.design`) and the collections they use. |
| 3 | English names in the manifest and in the deck it carries (4.1.2): `collections`, `library` and the library's fields. Versions 1 and 2 are still read, through serde aliases of the old names (`colecciones`, `biblioteca`, `etiquetas`, `nombre`, `icono`, `notas`, `idioma`, `clase`, `listas`, `linaje`, `actualizado`, `portada`, `optimizado`); an earlier app rejects a version 3 package. |
| 4 | `format` `tapete-deck`, the images in folders and `images` in the manifest (4.3). Up to version 3 `format` was `proxy-builder-deck` and every image was `blobs/<sha256>.<ext>`: that is still read. An app up to 4.2 rejects a version 4 package. |

The library data (`library`, called `biblioteca` before version 3: tags, notes, and later the language override, the game lists, the lineage, its time and the cover) was added **without** bumping `version`: it is optional, and serde ignores unknown fields in older apps, which simply do not see it. The same pattern is used for later `Deck` fields (see [Deck-Model](Deck-Model)).

**Writing the earlier format.** `package::Format::Legacy` writes version 3 exactly as 4.2 did. Only passing decks uses it, when the other device turns out to have 4.2 or earlier ([Deck Sharing](Deck-Sharing)); a saved or shared file is always the current format.

Import rules, in order (`package::import`, that is `import_with` with the default options):

1. A ZIP that cannot be read is `InvalidInput` (`reason = zip`); an IO error is `Io`.
2. No `manifest.json`, or one that does not deserialize into `Manifest`: `InvalidInput`, `reason = manifest`. Note the parse happens while scanning entries, **before** the version check, so a package from a future app whose `deck` JSON no longer fits the current types reports `manifest`, not "unsupported". **Inferred** from the order in the code.
3. `format` other than `tapete-deck` or the earlier `proxy-builder-deck`: `InvalidInput`, `reason = format`.
4. `version > VERSION`: `Unsupported` with `params.version`. This is how a 1.x app rejects a v2 package (it would otherwise lose the designs on its next save), how an app older than 4.1.2 rejects a v3 one, and how one up to 4.2 rejects a v4 one (its check of `format` already does).
5. A package with a lower version imports normally; missing newer fields take their serde defaults.

The package `version` is independent of `DECK_SCHEMA_VERSION` (4 and 2 now). The deck's own `schema_version` inside the manifest is not checked on import; `decks::save` stamps the current value.

## Export flow

```mermaid
flowchart TD
    A["export-menu.tsx / library-screen.tsx: saveNow()"] --> B["saveForExport(): pick .tapdeck path"]
    B --> C["deck_export_package(id, path)"]
    C --> D["decks::open: deck from the database"]
    D --> E["package::export"]
    E --> F["write: collections + images, then manifest with tags/notes/language"]
    F --> G["for each hash in deck_blobs + emblems: BlobStore::locate, read file"]
    G --> H["ZIP written to a temporary file next to the destination, a few images at a time"]
    H --> I["sync, then rename over the destination"]
    I --> J["returns size in bytes to the UI"]
```

Details:

- The screen first flushes pending edits (`saveNow()`), then asks for a destination through the shared dialog helper `saveForExport` (`src/lib/dialogs.ts`, which remembers the last export folder), then calls the command. Two entry points: the "..." menu next to "Export PDF" (`src/features/export/export-menu.tsx`) for the open deck, and the library screen's per-deck action (`src/features/library/library-screen.tsx`).
- The export reads the deck **from the database** (`decks::open`), not from the screen, which is why the flush comes first.
- **A package has no size limit, so it is never held whole in memory.** The ZIP is written to a temporary file beside the destination, a few images at a time, then synced and renamed; a crash never leaves a partial `.tapdeck`. Past 4 GiB it becomes ZIP64 by itself (`a_package_over_4gb_round_trips`). A missing blob file is `NotFound` (`params.blob`).
- Deterministic output: entries use a fixed timestamp (`zip::DateTime::default()`), images come in the order of the deck, so exporting the same deck twice yields byte-identical files (test `same_deck_gives_same_file`).
- Images are `Stored`, the manifest is `Deflated`: images are already compressed.

## Import flow

```mermaid
flowchart TD
    A["library-screen.tsx: openForImport(.tapdeck)"] --> B["import-dialog.tsx: package_import(path, choice, resolution)"]
    B --> C["package::import_with(reader)"]
    C --> D["for each ZIP entry: read_package, then read_entry"]
    D --> E{"name"}
    E -- "manifest.json" --> F["parse Manifest"]
    E -- "named in images, or blobs/xxxx.ext" --> G["SHA-256 must match"]
    E -- other --> H["ignored"]
    F --> I["check format and version"]
    G --> I
    I --> J["every image the deck needs is in the zip or already local?"]
    J --> K["BlobStore::put_bytes for each image (origin taken from the deck)"]
    K --> L["collections: add those whose id does not exist locally"]
    L --> M["new deck id + new card ids, rename if the name exists"]
    M --> N["decks::save"]
    N --> O["tags, notes, language, game lists"]
    O --> P["returns the new Deck, library reloads"]
```

Step-by-step behaviour:

- **Entries.** `read_package` first walks the ZIP's index without decompressing anything, and reads only the manifest (at most 128 MiB, `MAX_MANIFEST`). The images are read afterwards, **one at a time**, and only those the deck uses and this computer lacks: what is in memory is the largest image, not the deck. Names pass through `ZipFile::enclosed_name`, which rejects `..` and absolute paths (zip-slip), then backslashes are normalised. Unsafe names fail with `InvalidInput` (`reason = path`). An entry the manifest does not name (and that is not in `blobs/`) is silently ignored.
- **Image entries.** Each key of `images` must be a valid 64-hex hash (`is_fingerprint`); in a package of version 3 or earlier the name must be `blobs/<hash>.<ext>` with no extra slash; otherwise `path`. The bytes are hashed and **must equal that hash** or the whole import fails (`reason = fingerprint`, `params.blob`). Images are stored as they pass, so one failing halfway leaves earlier ones in the store with nothing using them; the deck does not exist, and `BlobStore::gc` collects them. The extension in the file name is not trusted: `BlobStore::put_bytes` probes the real format from the bytes.
- **Completeness.** Every hash in `deck_blobs(&deck)` must either be in the ZIP or already exist locally (`blobs.locate`), else `InvalidInput` (`reason = missing_image`). This check does not cover collection emblems; those are verified later by `collections::save` (`blob_missing`).
- **Images.** `put_bytes` stores each image (rejecting non-images with `Unsupported`/`Image` and sides over 12000 px). The origin is looked up in the deck (`deck_image_origin`), so a Scryfall image keeps `ScryfallPng`/`ScryfallLarge` (and therefore edge-darkening behaviour); unknown ones become `Upload`. Existing blobs are deduplicated for free.
- **Collections.** A collection whose `id` already exists locally is **not** replaced: this computer's version wins. Others are saved through `collections::save`, which also writes the emblem into `blob_refs`.
- **Deck identity.** The imported deck always gets a new uuid and every card a new uuid (so importing the same file twice yields two independent decks). If a deck with exactly the same `name` exists, it is renamed to `"<name> (imported)"` (this English suffix is hard-coded in `package.rs`, which departs from the rule that Rust never writes user-facing prose). With `ImportTarget::Replace` no deck is created: the existing one is rewritten and keeps its id and name (see «Import options, lineage and «without proxies»»).
- **Library data.** Tags: each name is created or matched case-insensitively to an existing local tag; an existing tag keeps its local colour and its local icon; the package's icon is only set on a tag that has none. Notes are applied if non-empty. The language override is applied only if it is one of the supported codes (`tags::LANGUAGES`), otherwise ignored. The format chosen by hand (`deckKind`) is applied too. The combos that are not intended (`dismissedCombos`) are applied to a new deck; replacing one keeps those of the deck here. The cards that were not found when loading the list (`missingCards`, `[{id, name, section}]`, not written if empty and ignored by an older app) are always those of the package, with their ids. Game lists are saved again with a new id and their copy ids translated to the new card ids (`new_ids`, the map built while renumbering the cards); ids that are not in the deck are dropped ([Game Table](Game-Table)).
- **Result.** The new `Deck` is returned and the library reloads. The command opens the file with `BufReader`.

## Import options, lineage and «without proxies» (`import_with`, `ImportOptions`)

Since lineage and passing decks ([Deck Sharing](Deck-Sharing)), importing is `package::import_with(reader, blobs, db, &ImportOptions)`; `import` is the same with the defaults. The screen no longer calls a bare import: the library's «Import .tapdeck», a file opened from another app and a package received from another computer all open one dialog (`features/transfer/import-dialog.tsx`) that first **reads** the file without importing (`package_read` → `package::read_summary`: name, card count, whether it carries proxies, what it would weigh without them, lineage, time, and a small cover) and then imports with what the person chose (`package_import`). `deck_import_package` is still registered (**Inferred:** nothing on the screen calls it now).

| Option | Effect |
|---|---|
| `only_originals` | The deck goes through `tapete_core::share::without_proxies` and the collections are dropped; if the deck has no default back, the app's generic one is used. Only the images that remain are stored. |
| `destination: NewDeck` | A new deck (new ids). It keeps the **lineage and time** the package carries (a lineage from outside is only accepted if it is a short id, `valid_lineage`). |
| `destination: KeepBoth` | A new, separate deck: its own lineage, as a duplicate. |
| `destination: Replace(id)` | The deck with that id is rewritten (see below). Its existence is checked before anything is touched. |

Later optional fields of `Library` (all `#[serde(default)]`, written only when present, so adding them did not bump `VERSION` and an older app simply ignores them): `lineage` (the deck's lineage, shared by every copy of the same deck), `updatedAt` (the time in ms of the version's last save, on the computer where it was made) and `cover` (the chosen cover card, by its id in the package). A package without them (from before) imports as a new deck whose lineage is its own id. Which lineage and what «newer» means are explained in [Deck Sharing](Deck-Sharing); the table is `deck_lineage` ([Storage and Blobs](Storage-and-Blobs)).

**Replacing** (`ImportTarget::Replace`) keeps what belongs to this computer and takes the rest from the package:

- Kept: the deck's **id** and **name**, its **tags, favourite, notes, language override and game history**.
- Taken: the cards (with new card ids), the deck's settings and default back, the **game lists** of the package (the local ones pointed at card ids that no longer exist, so they are deleted first) and the **cover** if the package has one (otherwise none). The lineage stays and `updatedAt` becomes the package's.
- The tags, favourite, notes and language of a package are **only applied to a new deck**; a replaced one is not touched.
- **A failed replace undoes itself.** Before rewriting, `import_with` keeps a `LocalCopy` of the local deck (the deck, its play lists, its cover and its lineage); if any step after saving the new content fails, `LocalCopy::restore` writes them back and the error is returned. Why not a transaction: each step (`decks`, `game_lists`, `tags`, `lineage`) asks for the database connection on its own. A new deck that fails halfway is simply deleted.
- **If the replaced deck is the one open**, the screen first lends it to Rust (`lendDeck(id, { keepExisting: false })`, [State Stores](State-Stores)): pending changes are saved, the autosave does not write over what Rust is writing, and afterwards the deck is reloaded from Rust.

Exporting has matching variants: `export_with(…, mode)` (`deck_package_save`, `deck_package_share`), `export_to_file` (writes straight to a file a few images at a time, to send it without holding the ZIP in memory) and `estimated_size` (what it would weigh in a given `Mode`, without building anything, for the offer). `thumbnail` makes the small JPEG cover. The export of a deck now also writes its lineage, time and cover.

### Optimized packages (`Mode::Optimized`)

`qualities_for` lists the images worth trying: only `upload` PNGs (Scryfall's carry transparent corners), at quality 92, and the «before» images of a design (`before.front`, `before.back`), which only serve to remove the design, at 85; an image also used elsewhere keeps the higher one. `tapete_core::imaging::compact::png_to_jpeg` then decides from the bytes: it refuses anything under 64 KiB, any real transparency (corners print in the paper's colour), a changed size from an EXIF orientation, and a result that saves under 10 %. A JPEG is never recompressed, so nothing loses quality twice.

The manifest is written **after** the images because it needs their new hashes (entries are read by name, so order does not matter to any version). `replace_fingerprints` replaces each hash across the whole JSON rather than field by field, so a reference added to the model later cannot be missed. Two PNGs with the same pixels give one JPEG, so each hash is written once. `library.optimized` records it. Optimizing changes neither `format` nor `version`: to an app that reads that version this is an ordinary package with JPEGs in it. The same deck gives the same file. Images are processed in small parallel batches (`MAX_BATCH`), and `advance` returning `false` stops with `Cancelled`.

### Opening a `.tapdeck` from another app (Android)

The `.tapdeck` has no MIME type of its own, so the manifest (`src-tauri/gen/android/app/src/main/AndroidManifest.xml`) has two `VIEW` `intent-filter`s on the main activity:

1. `content` and `file` URIs with `application/zip`, `application/x-zip-compressed` or `application/octet-stream` and a path ending in `.tapdeck` (`pathPattern` only works with a `host`, hence `host="*"`). There are four patterns, with zero to three more dots before `.tapdeck`: Android's `PatternMatcher` does not backtrack, its `.*` stops at the first dot, and a name such as `my.deck.tapdeck` would not match `.*\\.tapdeck` alone. The same four exist for `.pbdeck`.
2. The same types for `content` from the Downloads provider only (`com.android.providers.downloads.documents`): its URIs are numeric (`…/document/msf:1234`) with no file name, so the path pattern cannot match. Side effect: the app appears in «Open with» for any binary in Downloads, and Rust refuses anything that is not a package when reading it.

The `android-extra` plugin collects the URI of the intent and `open_file.rs` stores it and emits `deck-file://opened`; if the app was started by that file, the screen was not listening yet and asks for it once with `deck_file_pending`. When the activity is recreated from Recents after the process died, Android hands over the original intent again; the plugin ignores an intent with `FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY`, so the same file does not open the import dialog a second time. **Nothing is imported at that point**: it opens the import dialog above. The URI is a `content://`, which `file_access.rs` copies to the cache before reading (a ZIP needs `Seek`, and a cloud provider may give a pipe); the copy is deleted afterwards.

## Safety limits and trust model

| Threat | Defence |
|---|---|
| Zip-slip (`../x`, `/etc/passwd`) | `enclosed_name`; rejected with `path` (test `a_dotted_path_is_rejected`). |
| Tampered or swapped image | Hash must match the one declared (tests `a_tampered_image_is_rejected`, `a_manifest_that_swaps_images_is_rejected`). Also protects against mislabelled files. |
| Zip bomb on a single entry | `MAX_ENTRY = 512 MiB` per image and `MAX_MANIFEST = 128 MiB` checked against the declared size, and a read never goes past that declared size; `size` error. |
| Zip bomb across many entries, or a package that does not fit | The declared sizes of the new images are added up and compared with the free disk before storing anything (`BlobStore::fits`, leaving 200 MB free); `no_space` error. Memory stays at one image. |
| A manifest asking for too much | `validate_manifest`, before anything is done with it: at most 100,000 cards, a 500-character name, 1 MiB of notes, 1,000 play lists, tags and collections; otherwise `manifest`. Control characters are removed from the deck's name. |
| A card id that tries to be another path | `Scryfall::card` only asks for ids shaped like a Scryfall id: a deck cannot make the app call another API route. |
| Non-image payload as an image | `probe` in `put_bytes` rejects it. |
| Oversized images | 12000 px side cap in `put_bytes`. |
| Wrong file type | `format` check; test `missing_manifest_or_other_format_is_rejected`. |
| Package from a newer app | `Unsupported`. |
| Deck referencing a missing image | Rejected up front (`missing_image`) and again by `decks::save` (`blob_missing`). |

Known gaps to be aware of (read from the code; **Inferred** where noted as risk):

- There is no fixed cap on the number of entries. A crafted package can make the import work hard (it decompresses up to the free disk), but it can no longer exhaust memory. **Inferred:** the import cannot be cancelled while this runs.
- Import is not transactional across steps. Images and collections are written before the deck is saved, and tags are applied after. If a later step fails, earlier images stay in the blob store as orphans (garbage collection removes them after the 24 h grace period, see [Storage-and-Blobs](Storage-and-Blobs)) and a newly saved collection stays.
- The user sees a generic error text, because the screen translates by error code only (`src/lib/errors.ts`, for example `InvalidInput` becomes "The data isn't valid."); the specific `reason` is not shown. See [IPC-and-Error-Handling](IPC-and-Error-Handling).

## Tests (`src-tauri/src/package.rs`)

| Test | Guards |
|---|---|
| `round_trip_on_a_clean_machine` | Round trip into an empty library, new ids, same blob set, second import renamed "(imported)". |
| `tags_and_notes_travel` | Tags merge with existing ones by name, notes and language. |
| `game_lists_travel_with_new_ids` | A game list travels, follows the new card ids and loses an id that was not in the deck. |
| `a_designed_deck_travels_with_art_and_collection` | Designs, art, emblem and collection survive, and `blob_refs` protects the art from GC on the new machine. |
| `same_deck_gives_same_file` | Deterministic output. |
| `images_go_in_folders_named_after_their_card` | Folders, order and names, and that it imports the same. |
| `the_legacy_format_is_the_one_4_2_reads` | What is sent to a device with 4.2 or earlier. |
| `lineage_round_trips_between_machines` | Export, import elsewhere, export and import back: same lineage and time. |
| `keep_both_and_duplicate_get_new_lineage` | «Keep both» and a duplicate get their own lineage. |
| `a_weird_foreign_lineage_is_ignored` | A crafted lineage is not accepted. |
| `replace_keeps_local_data_and_takes_cards_lists_and_cover` | What replacing keeps and takes. |
| `only_originals_skips_custom_images_and_is_smaller` | Import without proxies. |
| `old_packages_still_import_as_new_decks` | A package from 3.2.3, without lineage, still imports, as a new deck. |
| `old_packages_are_imported` (`src-tauri/src/compat_4_1.rs`) | The packages Tapete 4.1 wrote (fixtures in `src-tauri/tests/compat-4.1/`) still import. |
| `a_tampered_image_is_rejected` | Hash validation. |
| `a_randomly_corrupted_package_never_crashes_or_half_imports`, `a_randomly_corrupted_manifest_never_crashes_or_half_imports`, `a_randomly_corrupted_image_does_not_crash_decoder` | Mutation tests with a fixed seed: a damaged package never panics, an error leaves no deck, and what does get in is whole. 300 rounds in CI, `TAPETE_ITERACIONES` for more. |
| `a_dotted_path_is_rejected` | Zip-slip. |
| `missing_manifest_or_other_format_is_rejected` | Manifest and format checks. |

## Where to start when extending

- Adding data to the package: make it an optional field with `#[serde(default)]` in `Manifest` or `Library`, fill it in `write`, apply it at the end of `import_with`. Bump `VERSION` only when an older app would **lose or misread** data (as designs did); otherwise keep it unchanged so older apps keep importing.
- Adding a new place that holds image hashes: include it in `deck_blobs` (and give it a folder in `package_layout::paths`), otherwise the package will be incomplete and import will fail with `missing_image`.
- Hardening import: add total-size and entry-count caps in the loop of `import_with`.

## See also

- [Deck-Model](Deck-Model)
- [Storage-and-Blobs](Storage-and-Blobs)
- [Deck-Library](Deck-Library)
- [Deck-Sharing](Deck-Sharing)
- [Mobile](Mobile)
- [Export](Export)
- [Designer-App-Layer](Designer-App-Layer)
- [IPC-and-Error-Handling](IPC-and-Error-Handling)
