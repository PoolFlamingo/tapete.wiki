# Storage and Blobs

**English** · [Español](Almacenamiento-y-blobs)

Everything the app persists locally is split in two places: `app_data_dir` (the SQLite library `library.db`, the content-addressed image store `blobs/`, downloaded resources, the game in progress and the online identity) and `app_cache_dir` (derived files that can be deleted at any time). Decks depend on `app_data_dir`; nothing depends on `app_cache_dir`.

Code: `src-tauri/src/store/` (`db.rs`, `decks.rs`, `blobs.rs`, `tags.rs`, `collections.rs`, `presets.rs`, `settings.rs`, `game_lists.rs`, `games.rs`, `migrations/*.sql`), `src-tauri/src/table/saved_game.rs` (the game in progress), `src-tauri/src/state.rs` (`Paths`, `AppState::open`), `src-tauri/src/render.rs` (render cache) and `src/stores/deck-store.ts` (the screen side).

## Directory ownership rule

Decision: deck images live in the blob store under `app_data_dir/blobs/`, **not** in the cache. Why: decks reference images by SHA-256, so the images are user data; the operating system or the user may clear a cache directory whenever they like, and that must never break a deck. The cache (`app_cache_dir/renders/`) only holds *derived* renders (thumbnails, design previews) that are recomputed from blobs on demand.

`AppState::open(paths)` (`state.rs`) creates both directories, opens `library.db`, runs `store::decks::backfill_refs` once, builds `BlobStore::new(data/blobs)` and `DesignResources::open(data)`, and loads (or creates) the online identity key with `net::identity::load_or_create(data)`. Before opening the database it moves the data folders 4.1 named in Spanish (`data_folders::migrate`, see [Names moved from 4.1](#names-moved-from-41)). `Paths { data, cache }` is filled in `src-tauri/src/lib.rs` from Tauri's `app_data_dir()` / `app_cache_dir()`, through `net::profile::folder` (with a debug profile, `perfiles/<name>/` inside each).

## SQLite: `library.db`

`Db` (`store/db.rs`) wraps a single `rusqlite::Connection` in a `Mutex` (rusqlite is not `Sync`; long jobs release the lock between steps). On open it sets `journal_mode=WAL`, `foreign_keys=ON`, `synchronous=NORMAL`, then runs migrations. A database from before migration 13 is first copied to `library.db.before-v13` (see below). `Db::in_memory()` is used by tests.

### Migrations

Migrations are `include_str!` SQL files listed in order in `MIGRATIONS` (`store/db.rs`) and tracked in `schema_migrations (version, applied_at)` (created with `CREATE TABLE IF NOT EXISTS` before the loop). Each runs in its own transaction, together with its `schema_migrations` row. Rule: migrations only ever append; a published one is never edited.

| # | File | Adds |
|---|---|---|
| 1 | `0001_init.sql` | `decks`, `deck_cards` (+ indexes `deck_cards_orden`, `deck_cards_front`, `deck_cards_back`), `blobs`, `presets` (+ `presets_kind`), `app_settings`, `scryfall_cards` (+ `scryfall_nombre`, `scryfall_impresion`). |
| 2 | `0002_blob_refs.sql` | `blob_refs (owner_kind, owner_id, blob)` + `blob_refs_blob`: image references that are neither a card front nor back (designer art, emblems, "before" images). |
| 3 | `0003_biblioteca.sql` | Library organisation: columns `decks.pinned`, `decks.notes`, `decks.opened_at`, `decks.cover_card_id`; tables `tags` (+ unique `tags_name` on `name COLLATE NOCASE`) and `deck_tags` (+ `deck_tags_tag`). |
| 4 | `0004_idioma_deck.sql` | Column `decks.lang_override` (deck language chosen by hand; `NULL` means "computed from the cards"). |
| 5 | `0005_listas_juego.sql` | Table `deck_listas (deck_id, id, nombre, comandantes, cartas, updated_at)`, primary key `(deck_id, id)`, `deck_id` referencing `decks(id)` `ON DELETE CASCADE`: the game table's game lists ([Game Table](Game-Table)). |
| 6 | `0006_partidas.sql` | Tables `partidas` (one row per finished game: start and end times, format and mode as JSON values, players and winners as JSON, how it ended, a note, rounds, duration, catalogue version and `registro`, the compressed record or `NULL`) and `partida_decks (partida_id, jugador, deck_id, puesto)`, primary key `(partida_id, jugador)`, `partida_id` referencing `partidas(id)` `ON DELETE CASCADE`; indexes `partidas_terminada` and `partida_decks_deck`: the game history ([Game Table](Game-Table#end-of-the-game-history-and-replay)). |
| 7 | `0007_icono_etiqueta.sql` | Column `tags.icon` (`TEXT`, `NULL` = no icon): the Iconify id of a library tag's icon (`game-icons:crown`), see [Deck Library](Deck-Library) and [Icons](Icons). |
| 8 | `0008_partida_imagenes.sql` | Table `partida_imagenes (partida_id, sha)`, primary key `(partida_id, sha)`, `partida_id` referencing `partidas(id)` `ON DELETE CASCADE`, index `partida_imagenes_sha`: the own images (by SHA-256) a history replay paints, whose copies live in `app_data_dir/games/images/` (see [Game Table](Game-Table)). |
| 9 | `0009_linaje.sql` | Table `deck_linaje (deck_id, linaje, actualizado)`, `deck_id` the primary key and referencing `decks(id)` `ON DELETE CASCADE`, index `deck_linaje_linaje`; the migration also gives every existing deck its own id as lineage and its `updated_at` as time: which decks on different computers are «the same deck» ([Deck Sharing](Deck-Sharing)). |
| 10 | `0010_amigos.sql` | Tables `amigos_mensajes` (the decrypted conversation with each friend: `amigo` = their identity in hex, `mio`, `tipo` `texto`/`invitacion`, `texto`, `enviado` = sender's clock, `orden` = this device's clock, `estado`, `id_cliente`, `id_servidor`; unique indexes on `id_cliente` and on `id_servidor` of received ones, so a resend or a lost `ack` never duplicates) and `amigos_claves` (per friend: the encryption key last seen, `verificado`, `cambio`, `leido_hasta`). The server only ever held these messages encrypted ([Friends and Messages](Friends-and-Messages)). |
| 11 | `0011_amigos_alias.sql` | Table `amigos_alias (amigo PRIMARY KEY, alias, nota)`: the name I give a friend and my private note about them, only on this device ([Friends and Messages](Friends-and-Messages)). |
| 12 | `0012_clase_deck.sql` | Column `decks.kind_override` (deck format chosen by hand: `commander`, `constructed`, `limited`; `NULL` means "deduced from the cards"). Separate from `updated_at` like the language ([Deck Library](Deck-Library)). |
| 13 | `0013_english_names.sql` | Renames the Spanish tables, columns and indexes of 4.1 to English (`deck_listas` to `deck_game_lists`, `partidas`/`partida_decks`/`partida_imagenes` to `games`/`game_decks`/`game_images`, `deck_linaje` to `deck_lineage`, `amigos_mensajes`/`amigos_claves`/`amigos_alias` to `friend_messages`/`friend_keys`/`friend_aliases`), the stored message `kind` and `status` values, and the `blob_refs` owners (`mesa` to `table`, `red` to `net`, `dados` to `dice`). Text a person wrote is never touched. |
| 14 | `0014_english_settings.sql` | Renames the keys of `app_settings` (see [`app_settings`](#app_settings-keyvalue-in-sqlite)); only the keys change, and a key already written under the new name wins. |
| 15 | `0015_price_basis.sql` | `scryfall_price_basis` as 4.2.6 had it: both currencies in one row per card and basis. Replaced by 16. |
| 16 | `0016_price_basis_by_currency.sql` | Drops and recreates `scryfall_price_basis`: one row per card (oracle id), printing and currency, with where each price is from; a cache like `scryfall_cards`, so nothing is lost (see [Statistics](Statistics)). |
| 17 | `0017_deck_combos.sql` | `deck_combos` (a cache of the combos of a list of cards) and `deck_dismissed_combos` (the ones that are not intended in a deck); see [Commander Bracket and Combos](Commander-Bracket-and-Combos). |
| 18 | `0018_deck_missing_cards.sql` | `deck_missing_cards`: the cards a deck's list names and were not found when loading it; see [Game Table](Game-Table). |
| 19 | `0019_experimental_decks.sql` | Column `decks.experimental` (0 or 1): the deck is for trying cards that are not out yet ([Experimental Cards](Experimental-Cards)). Separate from `updated_at`, like the format. |

The files of migrations 1 to 12 are as they shipped, so their rows above name the tables as they were created then; the tables below show the names after migration 13. JSON stored inside columns (`card_json`, `settings_json`, the game records…) is not rewritten: the code reads both spellings.

**The copy before migration 13.** 4.1 cannot open a renamed database, so before applying 13 to a database that already has a history, `copy_before_renaming` (`store/db.rs`) writes a consistent copy with `VACUUM INTO` to a `.part` file, checks it with `PRAGMA quick_check`, syncs it and renames it to `library.db.before-v13`. Without a good copy there is no migration: the error is returned and the database stays as it was. A new database is not copied, and later starts do not replace the copy.

Tests (`db.rs`): `opening_twice_applies_migration_once` also runs `PRAGMA integrity_check`; `a_4_1_database_is_copied_and_renamed_without_losing_rows` migrates a 4.1 database with rows in every table (`src-tauri/tests/compat-4.1/data/library.db`) and checks the copy and every row; `a_new_database_is_not_copied`.

### Tables

```mermaid
erDiagram
    decks ||--o{ deck_cards : "ON DELETE CASCADE"
    decks ||--o{ deck_tags : "ON DELETE CASCADE"
    tags ||--o{ deck_tags : "ON DELETE CASCADE"
    decks ||--o{ deck_game_lists : "ON DELETE CASCADE"
    decks ||--o| deck_lineage : "ON DELETE CASCADE"
    decks }o--o{ blobs : "default_back_blob"
    deck_cards }o--o{ blobs : "front_blob / back_blob"
    blob_refs }o--|| blobs : "blob"
    decks ||--o{ blob_refs : "owner_kind=deck"
    presets ||--o{ blob_refs : "owner_kind=preset"
    decks ||--o{ blob_refs : "owner_kind=table (game table mat)"
    games ||--o{ game_decks : "ON DELETE CASCADE"
    games ||--o{ game_images : "ON DELETE CASCADE"
    decks {
        text id PK
        text name
        text decklist_text
        text settings_json
        text default_back_json
        text default_back_blob
        int schema_version
        int created_at
        int updated_at
        int pinned
        text notes
        int opened_at
        text cover_card_id
        text lang_override
        text kind_override
        integer experimental
    }
    deck_cards {
        text id
        text deck_id FK
        int position
        text front_blob
        text back_blob
        text card_json
    }
    blobs {
        text hash PK
        text ext
        text mime
        int width
        int height
        int bytes
        text origin
        int created_at
    }
    blob_refs {
        text owner_kind
        text owner_id
        text blob
    }
    presets {
        text id PK
        text kind
        text name
        text json
        int updated_at
    }
    tags {
        text id PK
        text name
        text color
        text icon
        int created_at
    }
    deck_tags {
        text deck_id
        text tag_id
    }
    deck_game_lists {
        text deck_id
        text id
        text name
        text commanders
        text cards
        int updated_at
    }
    app_settings {
        text key PK
        text value
    }
    scryfall_cards {
        text id PK
        text oracle_id
        text name
        text lang
        text set_code
        text collector_number
        text json
        int fetched_at
    }
    scryfall_price_basis {
        text oracle_id PK
        text pick PK
        text currency PK
        text price
        text set_code
        int foil
        int collector
        int fetched_at
    }
    games {
        text id PK
        int started
        int finished
        text format
        text mode
        text players
        text winners
        text how
        text note
        int rounds
        int duration_ms
        int catalog_version
        blob log
    }
    game_decks {
        text game_id FK
        int player
        text deck_id
        int placing
    }
    deck_lineage {
        text deck_id PK
        text lineage
        int updated_at
    }
    game_images {
        text game_id FK
        text sha
    }
```

Notes on the tables:

- `deck_cards` primary key is `(deck_id, id)`; `front_blob` / `back_blob` are denormalised copies of the card's image hashes so the garbage collector and the library can find used images **without parsing `card_json`**. The full `DeckCard` is `card_json`. A duplicate card id inside one deck becomes `InvalidInput` with `reason = duplicate_card_id`.
- `decks.default_back_json` is the serialized `FaceImage`; `default_back_blob` is its hash (for the same reason).
- `presets.kind` is one of `frontOffsets`, `backOffsets`, `print` (`store/presets.rs`, saved by name: same kind and name replaces) or `collection` (`store/collections.rs`, saved **by id** so a rename does not create a second collection; a collection that no longer deserializes, for example from a future version, is skipped by `list`).
- `scryfall_cards` is a metadata cache (TTL one week, `scryfall/cache.rs`; prices are never refreshed by themselves, only with «Update prices»). Note that despite being a cache it lives inside `library.db` in `app_data_dir`, because statistics and the library work offline from it (`commands/stats.rs`, `library.rs`).
- `scryfall_price_basis` (`scryfall/price_basis.rs`) is the same kind of cache: one row per card (oracle id), `pick` (`cheapest` or `highest` playable printing) and `currency` (`eur` or `usd`, each on its own printing), with the `price`, the printing's `set_code`, whether it is the `foil` price and whether it is a `collector` printing; asked for again only with «Update prices». `price` `NULL` = no printing has a price in that currency. Deleting its rows loses nothing: they are asked for again.
- `deck_combos` (`store/combos.rs`) is another cache: the combos of a list of cards as JSON, by the `fingerprint` of its oracle ids and commanders, with the date of the data (`as_of`) and when it was got (`fetched_at`); what nobody asks for again in 60 days is deleted. `deck_dismissed_combos` is not a cache: `deck_id` and `combo_id` of each combo the person does not mean, deleted with the deck.
- `deck_missing_cards` (`store/missing_cards.rs`): one row per copy of a card that was not found when loading the list, with its id (`missing:…`), its name and its section (`main`, `commander` or `companion`; the sideboard and the maybeboard are not played). Apart from the deck, like the tags: it does not touch `updated_at`, it is deleted with the deck, copied when duplicating it and carried in the `.tapdeck`. «Load list» replaces them, «Add» adds to them.
- `deck_game_lists` (`store/game_lists.rs`) keeps the game lists of the game table: `commanders` and `cards` are JSON arrays of copy ids of the deck (`DeckCard.id`). They live apart from the deck, like tags, because `decks::save` rewrites the deck on every autosave and would overwrite them; ids no longer in the deck are only warned about when the list is checked. `save` upserts by `(deck_id, id)` (a new id when empty) with the name trimmed and capped at 60 characters.
- `deck_lineage` (`store/lineage.rs`) says which decks are the same deck on different computers. `lineage` is an id shared by every copy: a new deck takes its own id (`decks::save` inserts the row), a duplicate gets another one, and one imported or received keeps the one it came with. `updated_at` (of this table) is the time (ms) of the version's last save, on the computer where it was made: `decks::save` and `decks::rename` refresh it, and it travels in the `.tapdeck` (`Library.lineage` / `updatedAt` in `package.rs`). A deck with no row (from before the migration, or inserted by hand in a test) counts as having its own id as lineage (`lineage::of`, `lineage::decks_of`). It lives apart from the deck like tags and game lists, and writing it **does not change `updated_at`**.
- `games` and `game_decks` (`store/games.rs`) are the history of the game table. `log` is the `SavedGame` of the game (the same gzip JSON as the saved game, `table/saved_game.rs`) or `NULL` when whoever saved it never had the whole game (a guest online). `game_decks` has no foreign key to `decks` on purpose: deleting a deck keeps its games, with the deck name written inside the players' JSON. Saving a game with an id that exists replaces it (and its `game_decks`); playing never touches `decks.updated_at`. Each player in the JSON also carries the play list used (`listId`, `listName`, `listCards`; 4.1 wrote `listaId`, `lista`, `cartasLista`, still read), written from `deck_game_lists` when the game is saved; rows saved before that read without them.
- `game_images` (`store/games.rs`) lists, per game with a replay, the hashes of the own images it paints (`NewGame.images`). It is not a `blob_refs` owner: these images are not blobs but table images (sanitised JPEGs, other players' included), copied out of the cache to `app_data_dir/games/images/`. `games::delete` deletes the game in one transaction and returns the hashes that no other row still uses, so the command can delete those copies; a hash shared by two games stays until the last one goes.
- `tags.color` is one of `COLORS` (`gray red orange amber green teal sky blue violet pink`); an unknown colour falls back to gray; tag names are trimmed, capped at 40 characters, unique case-insensitively, and `create` returns the existing tag if the name already exists. `tags.icon` is set apart with `tags::icon` (`tag_icon_set`), which only accepts a valid Iconify id (`icons::valid_id`) or `NULL`; `update` keeps it.
- Dates are milliseconds since 1970 (`store::now_ms`).

### What touches `updated_at`

`decks::save` and `decks::rename` set `updated_at`. Pin, notes (max 4000 chars), cover card, language override, tags, game lists and "opened at" deliberately **do not** (`tags.rs`, `decks::mark_opened`), so organising the library does not reorder it by modification date. Test: `pin_notes_and_cover_keep_date`.

### Key operations (`store/decks.rs`)

| Function | Behaviour |
|---|---|
| `create(db, name, default_back)` | New uuid, default `PrintSettings`, `DECK_SCHEMA_VERSION`, then `save`. The command layer (`commands/library.rs` `create_deck`) passes the generic back. |
| `open(db, id)` | Reads the deck row and all `card_json` ordered by `position`; `NotFound` if missing, `Db` if JSON no longer deserializes. `deck_open` also calls `mark_opened`; `deck_peek` does not. |
| `save(db, deck)` | One transaction. First validates that **every referenced image exists in `blobs`** (fronts, backs, default back, and designer images from `deck_refs`); a miss is `InvalidInput`, `reason = blob_missing`. Then upserts the `decks` row (keeps `created_at` and the library columns), **deletes and reinserts all `deck_cards`** in order, and rewrites the deck's `blob_refs`. Returns the save time. |
| `list(db)` | `DeckSummary` per deck for the library: card count, cover (chosen card if still present with an image, otherwise the first card with an image), tags. Ordered by `updated_at DESC`. |
| `duplicate(db, id, name)` | Opens, assigns new uuids to the deck and every card, saves, then copies notes, cover (remapped to the new card id), language override and tags (not the favourite). Images are shared, not copied. |
| `delete(db, id)` | Deletes the deck (cascade removes cards, tags and game lists), its `blob_refs` (`owner_kind = 'deck'`), its game table mat reference (`owner_kind = 'table'`) and its mat setting (`table.playmat.<id>`). Image files are **not** removed; garbage collection does that later. |
| `backfill_refs(db)` | One-time backfill of `blob_refs` from existing decks, guarded by the `app_settings` key `blob_refs_v1` (an empty table is not a valid marker because a deck without designs leaves it empty). |

Tests: `save_and_reopen_135_cards_matches`, `card_with_missing_image_is_not_saved`, `duplicate_card_id_is_a_clear_error`, `duplicate_rename_and_delete`, `gc_keeps_design_art`, `ref_backfill_runs_once`.

## The blob store

`BlobStore` (`store/blobs.rs`) is a content-addressed image store.

- Layout: `app_data_dir/blobs/<first two hex chars>/<sha256>.<ext>` (`BlobStore::path_of`). `ext` is `jpg`, `png` or `webp` (`tapete_core::imaging::probe::Kind`).
- Identity is the SHA-256 of the file bytes, lowercase hex, 64 chars (`is_fingerprint` validates this and is reused to validate paths coming from packages and the image protocol). Two decks with the same card share one file.
- Metadata row in `blobs`: `ext`, `mime`, `width`, `height`, `bytes`, `origin`, `created_at`.

### API

| Function | Behaviour |
|---|---|
| `put_bytes(db, bytes, origin) -> FaceImage` | Probes the format (`ErrorCode::Unsupported` if it is not a supported image; corrupt gives `ErrorCode::Image` with `reason = corrupt`), rejects any side above `MAX_SIDE = 12000` px (`Image`, `reason = too_large`), hashes, writes atomically if absent, `INSERT OR IGNORE`s the row. If the blob already existed, the returned `origin` is the one it first entered with. |
| `import_files(db, paths)` | Reads user files and `put_bytes` them as `Upload`. It **copies**, never links, so deleting the original cannot break a deck. |
| `generic_back(db)` | Inserts the bundled generic back (`assets/generic-back.png`, 745x1040, origin `Generated`) and records its hash in `app_settings` under `generic_back_blob`. |
| `locate(db, hash)` | Path and `Kind` for a known blob (looks up `ext` in `blobs`); `None` for malformed hashes. |
| `gc(db, busy)` | See below. |
| `write_atomic(dest, bytes)` | Writes to a `.part` temp in the same folder (**its name is unique per write**: process id and a counter, because the table preparation writes in parallel and two copies of the same card, or two decks sharing it, write the same destination at once; with a fixed name one renamed the other's temp and failed with «no such file», shown as «cannot write to disk»; test `concurrent_writes_to_same_destination_succeed`), `sync_all`, then renames; a crash never leaves a half file under the final name. Reused for most downloads in the app. |

### Garbage collection

`BlobStore::gc` deletes blobs that nothing uses and that are older than 24 hours (`GRACE_MS`). A blob is kept if **any** of these holds:

1. `deck_cards.front_blob` or `back_blob` equals its hash.
2. `decks.default_back_blob` equals it.
3. A row in `blob_refs` points to it (designer art, designer emblem, "before" images, collection emblems, game table mats, the dice image, the online avatar).
4. It is the generic back (`app_settings.generic_back_blob`).
5. It was created less than 24 hours ago.

Why the grace period: an image may belong to a download whose deck has not been saved yet. Why `busy`: `gc` returns `ErrorCode::Busy` while a resolve/export job is running (`AppState::is_busy()`), because the job may hold hashes that no deck row references yet. `is_busy()` is also true while a game is open on the table ([Game Table](Game-Table)). The only caller is `blob_gc` (`commands/library.rs`), triggered from the "Free up space" dialog (`src/features/library/free-space-dialog.tsx`); there is no automatic GC. The file is removed first (a missing file is fine), then the `blobs` row.

`blob_refs` owners: `owner_kind = 'deck'` (rewritten on every `decks::save` from `CardDesign::blobs()`), `'preset'` (a collection's emblem, written in `collections::save`, removed in `collections::delete`) and `'table'` (the game table mat: `owner_id` is the deck id or `general`; written and removed by `table/playmat.rs`, and removed with its deck in `decks::delete`; with `owner_id = 'dice'`, the image of the player's dice, written by `table/dice.rs`) and `'net'` (`owner_id = 'avatar'`, the online avatar, written and removed by `net/identity.rs`). The mat cannot use `'deck'` because `decks::save` rewrites a deck's `'deck'` references on every save and would drop it. Test: `gc_only_removes_old_orphans`.

Gotcha: any new place that stores a blob hash must be reflected in one of the four protections above, or GC will eventually delete the image and the deck will fail to save or print (`save` refuses to store a reference to a missing blob, so you will usually notice at the next save).

### Optimizing images in place (`optimize.rs`)

"Free up space" can also convert the images of chosen decks, with the rules of [Deck Package Format](Deck-Package-Format), and **delete the originals from this device. It cannot be undone**, so the order is what protects the data:

1. Every JPEG is made and stored first (`optimize`). No deck has changed yet: cancelling or a failure here leaves the library as it was, and what is left over is collected by `gc`.
2. Each deck is rewritten in one transaction (`decks::save_images`), which keeps `updated_at` and the lineage time: the content is the same, and otherwise another device would see a newer version.
3. `BlobStore::delete_unused` deletes an original only if nothing uses it (`uses`: another deck, a collection, the table, the generic back), without `gc`'s 24 h grace because these are known to have just stopped being needed.

`estimate` counts only what really frees up: an original another deck still uses stays, and its JPEG takes space too. An image where it does not pay off (transparency, flat colours) is recorded in `optimize.dismissed` and not offered again, because finding out means reading it. It refuses with `Busy` during a job or a game. The screen does not allow it from the Design view (a card being edited holds hashes of its own), and an open deck goes through `lendDeck` with `keepExisting: false`, since undo would point at deleted images. Saved games are unaffected: the table uses its own images (`table/images.rs`).

## Render cache (`app_cache_dir/renders/`)

`AppState::renders_dir()` (`render.rs`) is the only cache directory managed by the app UI. Contents, all derived and regenerated on demand:

| Path under `renders/` | Content | Written by |
|---|---|---|
| `<key>.jpg` | Processed preview thumbnails (key from `RenderSpec::key()`) | `AppState::thumbnail` (`render.rs`) |
| `t/<hash>.jpg` | Search-result thumbnails fetched from Scryfall or other sources | `protocol.rs` |
| `d/<hash>-<width>.png` | Designer card previews | `design/preview.rs` `image` |
| `c/<hash>-<width>.png`, `c/<hash>.json` | Designer card "layer without art" and the art-slot info | `design/preview.rs` `layer` |
| `b/<blob>-<side>.jpg` or `.png` | Downscaled art for live dragging | `design/preview.rs` `reduced_art` |
| `m/<sha256 or s-<id>-<face>>-<width>.jpg` | Game table images reduced to the width the screen asks for | `table/images.rs` `serve` |

PDF rendering has no disk cache ("it weighs too much", `render_for_pdf`). The commands `cache_stats` / `cache_clear` (`commands/library.rs`) measure and `remove_dir_all` exactly this folder; they are exposed in the decklist panel (`src/features/decklist/decklist-panel.tsx`) with a confirmation text. Test: `clearing_cache_keeps_deck_images`.

## `app_settings` (key/value in SQLite)

Accessed through `store/settings.rs` (`get`, `set`, upsert) and, from the screen, the generic commands `app_setting_get` / `app_setting_set` (`src/lib/ipc.ts`). Keys seen in the code:

| Key | Written by | Meaning |
|---|---|---|
| `last_deck_id` | `src/stores/deck-store.ts` | Deck opened at start-up. |
| `generic_back_blob` | `BlobStore::generic_back` | Hash of the generic back; protects it from GC. |
| `blob_refs_v1` | `decks::backfill_refs` | Marks that `blob_refs` was backfilled. |
| `import_folder`, `export_folder` | `commands/folders.rs` | Last folder used by import / export file dialogs (kept separately). |
| `table.playmat.<deck id>`, `table.playmat` | `table/playmat.rs` | The game table mat of a deck, or the general one: JSON `{ blob, veil, blur, veilRadius, blurRadius }` (the radii default to 100 when missing, as in mats saved before them). The deck key is removed in `decks::delete`. |
| `table.dice` | `table/dice.rs` | The look of the player's dice and coin (`DiceLook`, JSON). |
| `net.nickname`, `net.avatar` | `net/identity.rs` | The device's name when passing decks (empty: the system's, `transfer::device_name`) and the avatar blob hash. |
| `friends.status` | `friends/presence.rs` | What my friends see of me, as JSON: status, message and whether the game is shown. Kept on leaving ([Friends and Messages](Friends-and-Messages)). |
| `friends.active`, `friends.cursor`, `friends.hello`, `friends.code` | `friends/` | Friends: whether the person accepted using the server (`"1"`), the `sync` cursor, the fingerprint of the last `hello` and this device's friend code. The last three are emptied on leaving or importing another identity ([Friends and Messages](Friends-and-Messages)). |

Migration 14 renamed the keys 4.1 used: `app.icono` to `app.icon`, `red.vuelta` to `net.rejoin`, `red.apodo` and `red.avatar` to `net.nickname` and `net.avatar`, `amigos.activo`, `amigos.cursor`, `amigos.hola` and `amigos.codigo` to the `friends.*` ones above, `mesa.dados` to `table.dice`, `mesa.tapete` and `mesa.tapete.<deck id>` to `table.playmat` and `table.playmat.<deck id>`, `mesa.sparring.<name>` to `table.sparring.<name>`, `optimizar.descartadas` to `optimize.dismissed`, and `carpeta_importar` and `carpeta_exportar` to `import_folder` and `export_folder`.

Other UI preferences (theme, skin, language, panel sizes, library view) are **not** here; they are `localStorage` keys with the prefix `tapete.` (for example `tapete.lang`, `tapete.theme`, `tapete.preferencias`, `tapete.biblioteca`), see [Settings-and-Shell](Settings-and-Shell) and [Themes-and-Skins](Themes-and-Skins).

## Per-deck autosave and undo (`src/stores/deck-store.ts`)

The open deck lives in the zustand store `useDeck` (`deck`, `saved`, `saveError`, `version`, `past`, `future`). See also [State-Stores](State-Stores).

- **Single entry point.** Every user change goes through `apply(change)`: it pushes a snapshot (`cards`, `settings`, `defaultBack`; not the name or list text) onto `past` (capped at `MAX_HISTORY = 100`), clears `future`, sets `saved = "dirty"` and bumps `version`. `setCards` and `setSettings` are wrappers. No screen calls `deck_save` itself.
- **Changes that are not undoable.** `setWithoutHistory` (name, `decklistText`) marks dirty without history. `refreshCards(before, fresh)` replaces cards (for example regenerated design thumbnails) without history and only for cards that are still the same object as in `before`, so a concurrent user edit wins.
- **Undo/redo.** `undo` / `redo` swap snapshots between `past` and `future` and mark dirty (so undo is also saved). `load(deck)` resets history.
- **Autosave.** `startAutosave(delayMs = 800)` (started in `src/features/shell/use-initial-deck.ts`) subscribes to `version` changes while dirty and debounces an `800 ms` timer. One save in flight at a time: if another change arrives mid-save, it chains another save afterwards with the latest deck. After a save, the state is `"saved"` only if `version` did not move meanwhile, otherwise it stays `"dirty"`. On failure the state is `"error"` (`saveError` set); the next change re-arms the save.
- **Flushing.** `saveNow()` saves immediately if not already saved; it is called before opening another deck, duplicating/exporting from the library and before an in-app update installs.
- **Start-up.** `openInitialDeck(newName)` reads `last_deck_id`, tries `deck_open`, and falls back to `deck_create`; then writes `last_deck_id`.
- **Rust side.** `deck_save` -> `decks::save` rewrites the whole deck in one transaction (see above), so a save is atomic: either the whole new deck or the previous one.

Tests: `src/stores/__tests__/deck-store.test.ts` (five quick changes save once, undo x3 restores and redo replays, error then retry, no-history changes), `deck-store-open.test.ts`.

## Names moved from 4.1

4.1 named the folders and files under `app_data_dir` in Spanish. `data_folders.rs` holds the list of new and old names and moves them at startup, before anything creates a folder under its new name:

| New | 4.1 |
|---|---|
| `games/`, `frames/`, `symbols/`, `fonts/`, `cjk-fonts/`, `models/`, `icons/`, `themes/`, `friends/` | `partidas/`, `marcos/`, `simbolos/`, `fuentes/`, `letras-cjk/`, `modelos/`, `iconos/`, `temas/`, `amigos/` |
| `games/current.json.gz`, `games/images/` | `actual.json.gz`, `imagenes/` |
| `symbols/index.json`, `fonts/licenses/` | `indice.json`, `licencias/` |
| `icons/chosen.json`, `themes/fonts/` | `elegidos.json`, `fuentes/` |
| `friends/notification-texts.json`, `friends/notified.json`, `friends/aliases.json` | `textos-avisos.json`, `avisados.json`, `alias.json` |

Nothing is ever overwritten or deleted: a name that exists under both keeps both (a folder that is in both places, for example after running 4.1 again, is merged with what the new one lacks), and what cannot be moved (a file held open on Windows) stays where it is. Whoever reads or writes asks `data_folders::folder` or `data_folders::entry`, which give the old name while it is the only one there. The cache folders kept their names.

The identity folder has stricter rules (`net/identity.rs`, `move_old_folder`): `identidad/` (`clave`, `clave.sellada`, `clave.anterior`, `clave.sellada.anterior`, `clave.sellada.ilegible`) is copied to `identity/` (`key`, `key.sealed`, `key.previous`, `key.sealed.previous`, `key.sealed.unreadable`), the copy is read back, and only if it gives the same key are the old files deleted. On any doubt the old folder stays in use: a lost identity cannot be recovered. The Android backup rules exclude both folders.

## Data directory layout

Everything below is relative to the platform's `app_data_dir` or `app_cache_dir` (resolved by Tauri; the paths are not hard-coded). "Safe to delete" means no deck data is lost; the entry is recreated or re-downloaded when needed.

### `app_data_dir`

| Path | Content | Created by | Safe to delete? |
|---|---|---|---|
| `library.db` (+ `-wal`, `-shm`) | SQLite library: decks, cards, tags, presets (including collections), settings, `scryfall_cards` | `store/db.rs` | **No.** Deleting it deletes every deck. Quit the app first; copy the three files together. |
| `library.db.before-v13` | The database as 4.1 left it, copied before migration 13 renamed it (only for installations that had a 4.1 database) | `store/db.rs` | Yes, once you do not want to go back to 4.1. |
| `blobs/<xx>/<sha256>.<ext>` | Deck images (content-addressed) | `store/blobs.rs` | **No.** Decks would reference missing images. Use the in-app "free unused images" instead. |
| `models/` | Two OCR models (`text-detection.onnx`, `text-recognition.onnx`, ~12 MB; older versions left the same models as `.rten`, which still count), downloaded on first OCR use | `ocr.rs` | Yes (re-downloaded when OCR is used again). |
| `themes/<id>.json`, `themes/fonts/<hash>.woff2` | Installed tweakcn themes (converted to CSS) and their Google Fonts | `themes.rs` | Yes, but those themes disappear until reinstalled. |
| `symbols/` (`index.json` + SVGs) | Scryfall mana/set symbols, renewed when the index is older than 30 days | `design/resources.rs` | Yes (re-downloaded). |
| `fonts/<sha256>.<ttf\|otf>`, `fonts/licenses/` | Fonts imported by the user or from the free-fonts catalogue, with their licences | `design/resources.rs`, `design/free_fonts.rs` | Only if you accept designs that use them falling back to another font. User-imported fonts are not recoverable. |
| `frames/<id>/` | Frame packs: `original` (Card Conjurer frames, downloaded), downloadable packs such as Balatro, and packs imported by the user | `design/original.rs`, `design/downloadable_packs.rs`, `design/resources.rs` | Downloaded ones: yes (re-downloaded and SHA-256 checked). User-imported packs: no backup elsewhere. |
| `packs-extras/<id>/` | Extra content of downloadable packs (backs, tokens, ready-made cards), kept apart from the pack | `design/downloadable_packs.rs` | Yes (re-downloaded). |
| `games/current.json.gz` | The game in progress on the table (`SavedGame`): catalogue version, config, prepared decks, initial game, events, save time and the best-of score, as gzip JSON written atomically. Written when the game opens, every 50 events (`EVERY`), after 20 s with unsaved events (`EVERY_MS`) and when forced (`table_save`, which the screen calls when leaving the tab or closing the window; `table_leave` with `save`; `table_next_game`). Not written by a guest online (the host keeps the game) or during a replay. Deleted by `table_leave` without `save` (not when leaving a replay). Finished games go to the `games` table instead | `table/saved_game.rs`, `commands/table.rs` | Yes, but the game in progress is lost. A file from a newer catalogue is refused with `Unsupported` (`reason: version`). |
| `games/images/<xx>/<sha256>.jpg` | Copies of the own table images that the replays of the game history paint (table `game_images`), written after a finished game is saved; a missing cache image (`app_cache_dir/mesa/`) is restored from here | `table/images.rs` (`save_for_history`, `serve`, `forget_from_history`), `store/games.rs` | Only together with the history games: without them those replays show empty cards. Each copy is deleted with the last game that uses it. |
| `identity/key` | The installation's iroh key (32 bytes, ed25519, mode 0600, written atomically): the player's identity online and on the friends server (it signs its requests and derives the message encryption key, see [Friends and Messages](Friends-and-Messages)). Importing an identity keeps the previous key in `identity/key.previous` (`key.sealed.previous` when sealed). 4.1 kept it as `identidad/clave`; see [Names moved from 4.1](#names-moved-from-41). On Android it is sealed instead: `identity/key.sealed` holds the key encrypted with an AES-GCM key from the Android Keystore (`Vault`, `android::vault`), so a copy of the file is useless off the phone. A key found unsealed is sealed at startup, and the plain file is deleted only after checking that what was sealed opens and gives the same key; if the Keystore fails it stays as it was rather than losing the identity (friends depend on it). The desktop keeps the file with user-only permissions. | `net/identity.rs` | Only if you accept being a new player (friends would have to add you again). Export it first (Settings > Game table) to keep it. |
| `friends/notification-texts.json`, `friends/notified.json` | Android only: the notification templates the screen last sent (`friends_texts`) and the ids of pending messages already notified, for the background check with the app closed | `friends/background.rs` | Yes: the templates come back when the app opens; at worst a pending message is notified once more. |
| `friends/aliases.json` | Android only: the names given to friends, for the notification with the app closed | `friends/background.rs` | Yes: it is written again with the next change of a name. |
| `perfiles/<name>/` | A whole separate data directory for a debug instance (`TAPETE_PERFIL`; never in release) | `net/profile.rs` | Yes. |
| `cjk-fonts/<code>.ttf`, `cjk-fonts/Noto-CJK-OFL.txt` | Noto Sans JP/KR/SC/TC for designed cards in Japanese, Korean and Chinese (`ja`, `ko`, `zhs`, `zht`; about 10–18 MB each) and their OFL licence, downloaded the first time a deck uses one of those design languages | `design/cjk_fonts.rs`, `design/resources.rs` (`save_cjk`, `read_cjk`) | Yes (re-downloaded and SHA-256 checked when the language is chosen again; meanwhile those cards show the missing-fonts warning). |
| `icons/chosen.json` | The Iconify icons the user chose for something stored (a tag icon), with their SVG data, so they show offline | `icons.rs` | Yes, but chosen icons need the network again to show. |
| `app-icon/` | Linux and Windows: the PNGs (Linux) or `.ico` files (Windows) of the app icon in the theme's colours that the shortcuts point to (4.1 kept them in `icono/`; the old files stay and the shortcuts are repointed) | `app_icon.rs` | Yes (painted again when the theme changes). |

### `app_cache_dir`

| Path | Content | Created by | Safe to delete? |
|---|---|---|---|
| `renders/` (+ `t/`, `d/`, `c/`, `b/`, `m/`) | Derived thumbnails, designer previews and reduced game table images | `render.rs`, `protocol.rs`, `design/preview.rs`, `table/images.rs` | Yes (button in the decklist panel). |
| `mesa/` (`<xx>/<sha256>.jpg`, `s/<id>-<face>.jpg`, `i/<key>.json`) | Game table card faces prepared at 745 px (`TABLE_WIDTH`, JPEG 85), Scryfall prints, mats reduced to 1920 px wide (`PLAYMAT_WIDTH`, index key `t-<blob>`; the mat itself stays in `blobs/`), and the index from preparation key to image | `table/images.rs`, `table/setup.rs`, `table/playmat.rs` | Yes (prepared again when a game starts or is resumed; the images of history replays come back from `games/images/`). |
| `mesa/s/<scryfall id>-<face>.jpg` | Scryfall faces shown by "Originals in my language" (and the ones an online game downloads from Scryfall), as downloaded | `table/images.rs`, `table/originals.rs` | Yes (downloaded again when shown). |
| `mesa/r/<xx>/<sha256>.jpg` | In an online game, the bytes of other players' own images as received (the ones whose SHA-256 matches, to pass on); the sanitised copy shown on screen goes to `mesa/<xx>/` | `net/images.rs` | Yes (asked for again when shown). |
| `scryfall-card-names.json`, `scryfall-set-codes.json` | Catalogue of Scryfall card names and set codes for local OCR matching, renewed weekly | `scryfall/names.rs` | Yes (re-downloaded when needed; needs network). |
| `reconocer/<scryfall id>.jpg` | Scryfall `small` images of the printings compared by "Identify from a photo" (one per illustration, plus up to 12 of the winning art to choose the frame) | `recognize/printing.rs` | Yes (downloaded again when compared). |
| `cockatrice-tokens.xml` | Cockatrice token database (only the tokens Scryfall lacks are used), renewed weekly | `sources/cockatrice.rs` | Yes. |
| `pasar/<uuid>/deck.tapdeck` | The package being sent or received while an exchange runs ([Deck Sharing](Deck-Sharing)); the folder is deleted when the exchange ends or is cancelled, and what is left is removed when "Receive" opens or a send starts | `transfer/mod.rs` (`TempFolder`) | Yes. |
| `fichero/` | On Android, copies of the `content://` files the person picks (an import is read from a copy because a ZIP needs `Seek`) and the temporary files written before copying or sharing; a copy is deleted when released and anything older than 24 h is swept | `file_access.rs` | Yes. |
| `actualizacion/` | On Android, the APK the updater downloaded before handing it to the system installer; removed when the app is up to date | `updater.rs` | Yes. |
| `iconos/` (`colecciones.json`, `<prefix>.json`) | The Iconify catalogue for the icon picker (collection list and the names of each collection), renewed after 7 days | `icons.rs` | Yes (re-downloaded when the picker opens). |
| `mtgjson/nombres.sqlite` | Optional offline card names in other languages, built from MTGJSON | `sources/mtgjson.rs` | Yes (a Settings action also removes it). |
| `perfiles/<name>/` (+ `webview/`) | The cache of a debug instance (`TAPETE_PERFIL`), with its own WebView data directory so instances do not share `localStorage` | `net/profile.rs`, `lib.rs` (`create_window`) | Yes. |

### Other locations

- Log file `tapete.log` in Tauri's `app_log_dir` (`logging.rs`): every network request is logged there so you can check that opening a saved deck downloads nothing.
- Window geometry is kept by `tauri-plugin-window-state` (registered in `lib.rs`, with the visibility flag excluded). **Inferred:** it writes into the app config directory; not read in this repo.
- The updater's downloaded package and signature handling are described in [Releases-and-Auto-Updates](Releases-and-Auto-Updates).

## Passing decks

Nothing about an exchange is stored apart from the decks it creates and their lineage (`deck_lineage`). The code, its secret and the nearby announcement live in memory for 15 minutes; the package in transit is in `app_cache_dir/pasar/`. The iroh key it uses is the installation's (`identity/key`), the same as online play.

## Online play

- `app_settings`: `net.nickname` and `net.avatar` (a blob hash, protected by a `blob_refs` row of kind `net`/`avatar`). The look of the dice is `table.dice` (its image, `table`/`dice`).
- The friends server keeps public keys, friendships and encrypted messages until they are acknowledged; the decrypted conversations live only in this database (`friend_messages`, `friend_keys`, created by migration 0010 and renamed by 0013). See [Friends and Messages](Friends-and-Messages).

## Failure modes

| Situation | Result |
|---|---|
| Saving a deck whose card references an image not in `blobs` | `InvalidInput` (`reason = blob_missing`, `blob = <hash>`); the autosave state becomes `"error"`. |
| Two cards with the same id in one deck | `InvalidInput` (`reason = duplicate_card_id`). |
| Unsupported or corrupt image bytes | `Unsupported` / `Image` (`reason = corrupt`). |
| Image larger than 12000 px on a side | `Image` (`reason = too_large`). |
| `blob_gc` while a job runs or a game is open | `Busy`. |
| `optimize_start` while a job runs or a game is open | `Busy`; nothing changes. |
| Stored JSON that no longer deserializes | `Db` (with `detail`). |
| Poisoned DB mutex | `Internal`. |

Error codes are defined in `src-tauri/src/error.rs`; see [IPC-and-Error-Handling](IPC-and-Error-Handling).

## Where to start when extending

- New persisted column: add the next `00NN_*.sql`, append it to `MIGRATIONS`, never edit old files. Remember the `ALTER TABLE ... ADD COLUMN` default must satisfy existing rows.
- New data that references an image: store its hash in a protected place (see GC list) and add it to `deck_refs` / `CardDesign::blobs()`.
- New downloaded resource: choose `app_data_dir` if features depend on it staying, `app_cache_dir` if it is purely re-creatable; write with `write_atomic`.

## See also

- [Deck-Model](Deck-Model)
- [Deck-Package-Format](Deck-Package-Format)
- [Deck-Library](Deck-Library)
- [Rust-App-Layer](Rust-App-Layer)
- [Architecture](Architecture)
- [State-Stores](State-Stores)
- [Designer-App-Layer](Designer-App-Layer)
- [Themes-and-Skins](Themes-and-Skins)
- [Game-Table](Game-Table)
- [Online Play](Online-Play)
- [Friends and Messages](Friends-and-Messages)
- [Deck Sharing](Deck-Sharing)
- [Mobile](Mobile)
- [Identify From a Photo](Identify-From-a-Photo)
