# Card Identification and OCR

**English** · [Español](Identificación-de-cartas-y-OCR)

A user's own card image (a custom proxy, a scan, a fan-made card) is just a picture: the app does not know which real card it represents. "Link with a card" answers that. Rust proposes candidates from the file name and, optionally, from an OCR reading of the whole card image matched against a local catalogue of Scryfall names; the user reviews and confirms; the card keeps its own image but gains the real card's data, so it counts in statistics, card info and token detection.

Boundaries: Scryfall access is [Scryfall-Integration](Scryfall-Integration); the Cockatrice/other-language fallbacks used here are [External-Sources](External-Sources); the card model is [Deck-Model](Deck-Model).

## Files

| File | Responsibility |
|---|---|
| `src-tauri/src/commands/identify.rs` | Commands `ocr_ready`, `card_identify`, `identify_batch`, `card_link`, `card_link_external`; the pipeline `identify()`, split into `read_image` (the OCR) and `propose` (the proposal) so [Identify From a Photo](Identify-From-a-Photo) shares them; scoring (`score`, `similarity`, `normalize`); ordering of typed searches. |
| `src-tauri/src/ocr.rs` | OCR engine (`ocrs` + `rten`), model download, line reading, zone split (`distribute`), footer/type/token heuristics. |
| `src-tauri/src/originals.rs` | Finding the *original* English name anywhere on the card (`search`) and reading set / number / language from the footer (`read_footer`). |
| `src-tauri/src/scryfall/names.rs` | The local name and set-code indexes these two use (`NameIndex`, `set_codes`). |
| `src-tauri/src/scryfall/tokens.rs` | Spanish token type -> English token name (`candidates`). |
| `src/features/variants/link.ts` | `link()`, `unlink()`, `customCardsByImage()`, `isLinked()`: the deck mutation. |
| `src/features/variants/link-dialog.tsx` | Single-card dialog "Link with a card". |
| `src/features/variants/batch-link.tsx` | Bulk dialog "Link in bulk" (phases: choose, read, review, apply). |

## What "linked" means

`CardSource::Custom` (`src-tauri/crates/tapete-core/src/model.rs`) has two optional fields:

| Field | Meaning |
|---|---|
| `scryfall_id` (JSON `scryfallId`) | Linked to a real Scryfall printing. |
| `external` (`ExternalRef { source, id }`) | Linked to a card from another source (a Cockatrice token that Scryfall lacks). |

Both absent = a plain custom image. Design decisions:

- **The image stays the user's.** Linking never replaces the picture. The linked card provides identity: name, set, collector number, type line, layout, language, which feed the info panel, the statistics (`scryfall_id_of()` in `commands/stats.rs` returns a custom card's `scryfall_id`, so cached oracle data, colours, mana value, prices and function tags apply) and "Detect tokens" (tokens created by linked cards).
- **`external` is an optional field, not a new enum variant**, so an older app version still opens such a deck and sees a normal custom card.
- **`CardMeta.image_lang`** records the language of *the image*, which may differ from the linked printing's `lang` (a Spanish proxy linked to the English printing). `link()` sets it from the footer reading when OCR provides it; it is also editable in the card menu; the library uses it for deck language details (`src-tauri/src/library.rs`).
- **Copies share the link.** `link()` applies to the chosen card and to every *custom* copy with the same `front.blob`, so one decision links all copies of that image. The bulk dialog also shows one row per distinct image (`customCardsByImage`). **Relinking a designed card to a different card drops its design**: `link()` (via `changesCard`) runs `removeDesign` on it first (back to its pre-design image, back and edits) and then writes the new `source` and `meta`. Otherwise the designer kept showing the design built from the previous card, and "Remove design" restored `before.source` (the old link) over the new one, leaving `source` and `meta` pointing at different cards. The same link keeps the design.
- **Linking keeps the image-specific state.** The new `meta` comes from the linked card but `imageStatus` is cleared, `highres` is kept from the custom card, and `langFallback` is reset (the Scryfall image state does not describe the user's picture).
- **Unlinking** (`unlink`) only resets `source` to `{ kind: "custom" }` on the card and its same-image copies; the metadata that linking wrote is left in place (verified in `link.ts`: only `source` changes).

### What `card_link` returns

`card_link(scryfall_id) -> CardMeta`: from the local cache (`cache::read`) if present, else from Scryfall, saving the card into `scryfall_cards` so statistics work offline; `NotFound` if Scryfall does not have it. `card_link_external(source, id) -> CardMeta` reads the Cockatrice catalogue (`cockatrice_meta`). The front end then writes the result into the deck (`link()` in `link.ts`), so the Rust side does not mutate the deck.

## Identification pipeline (`identify`)

Input: the image blob hash, an optional *hint* (the file name, or what the user typed), `ocr: bool`, `typed: bool` ("the hint was typed by a person") and the `currency` (`Currency`, `eur` or `usd`: the one chosen for prices, `useCurrency`). `card_identify` (single dialog) always passes `typed = true`; `identify_batch` passes `false`.

**A custom image is always linked on its cheapest playable printing.** A search by exact name returns one card on Scryfall's default printing, which may be a promo or a foil-only printing; linking to it would price the deck on that printing. So `propose(..., cheapest_in)` adds `prefer:eur-low` (or `prefer:usd-low`) and `price_basis::PLAYABLE` (`game:paper -st:memorabilia -border:gold`) to the exact-name search: the image is custom, so which printing it is linked to only matters for the price, and what counts is what the card costs to play. **The footer too**: the printing it names (`card_lang(set, number, "en")`) only says which card it is; that card is searched on its cheapest playable printing (its name then counts as `tried`, so it is not searched twice) and proposed on it. The footer's printing is returned as `CardIdentify.imagePrinting { id, name }` and kept in the card's `CardMeta.imagePrinting` (`link()` in `link.ts`, only if the linked card has that name and is not that very printing; without a new reading, the one it had while the card does not change). Its price is shown apart, as the image's look ([Statistics](Statistics)). [Identify From a Photo](Identify-From-a-Photo) passes `None`: a real card's printing is decided by its art.

Output `CardIdentify { lines, candidates, best, confidence, footer }`.

```mermaid
flowchart TD
    A["hint, blob, ocr, typed"] --> B["hint = ocr::clean_text(hint), len >= 3"]
    B --> C{"ocr?"}
    C -- yes --> D["models present? else download_models<br/>decode blob, spawn_blocking read_card"]
    C -- no --> E
    D --> E["OcrReading: title, footer, rest, kind, token, lines"]
    E --> F["name index: certain / approximate<br/>(hint exact, originals::search)"]
    E --> G["read_footer(lines, set codes)"]
    G --> H["card_lang(set, number, en) = from_footer"]
    E --> I{"token?"}
    I -- yes --> J["tokens::candidates then<br/>search ! name t:token include:extras"]
    F --> K["search up to 6 distinct texts<br/>exact name else multilingual in-name"]
    H --> K
    J --> K
    K --> L{"no candidates?"}
    L -- yes --> M["sources::english_names on hint/title"]
    K --> N{"typed?"}
    N -- yes --> O["multilingual search up to 700<br/>sort_by_typed"]
    K --> P["+ Cockatrice tokens"]
    P --> Q["score(candidates, certain + main_texts)"]
    Q --> R["fallbacks: from_footer or first token = Probable"]
    R --> S["best moved to index 0"]
```

Step by step:

1. **Hint.** `ocr::clean_text` strips symbols, quotes and trailing single letters (mana symbols read as letters); fewer than 3 characters means no hint.
2. **OCR** (only if requested). If the model files are missing they are downloaded first (`download_models`). The blob is read with `AppState::read_blob`, decoded to RGBA at full resolution, and `read_card` runs in `spawn_blocking` (it is CPU-heavy and synchronous). Details below.
3. **Priority of texts.** `main_texts` = hint, then footer names (`OcrReading.footer`), then title lines. The footer comes before the title because custom cards often invent their title, while the footer carries the original English name.
4. **Local name index** (`names::name_index`, no network after the first download): for the hint, `exact` then `at_start`; for the OCR lines, `originals::search` returns real card names found anywhere, split into `certain` (exact hits) and `approximate` (found by similarity). If nothing was found at all, the closest name to the hint becomes an approximate hit (one wrongly typed letter).
5. **Footer** (`read_footer`): set code, collector number and language, using the set-code index (`set_codes`). If both set and number exist, `card_lang(set, number, "en")` fetches that exact printing as a candidate (`from_footer`).
6. **Tokens.** If the reading says the card is a token (`OcrReading.token`), `tokens::candidates` turns the type line ("Ficha de criatura - Guerrero") or a one-word title into an English token name from the table in `scryfall/tokens.rs`, and Scryfall is searched with `!"Warrior" t:token include:extras`. Exact-name results go first (so "Dinosaur // Treasure" does not precede "Treasure"). The first token found is remembered as `first_token`.
7. **Search.** `certain`, `approximate`, then `main_texts` are searched; at most `MAX_TEXTS = 6` distinct normalised texts, stopping at `MAX_CANDIDATES = 12` cards. Each text is looked up as an exact English name (limit 4, with `include:extras -layout:art_series -layout:front_card` and, when linking, `prefer:eur-low`/`prefer:usd-low`), and if that is empty, as a name fragment in any language (`search_multilingual`, limit 6, one result per card).
8. **No candidates at all.** The text may be a name printed in another language for a card Scryfall has no printing in that language (old Spanish cards). The first two texts (hint, title) go through `sources::english_names` using the footer's language (default `es`), and those English names are searched.
9. **Typed searches** (`typed`): for each hint, every card with the text anywhere in its name (any language), up to `MAX_TYPED = 700` (four Scryfall pages), ordered by `sort_by_typed`: equal name, then name starting with it, then a word starting with it, then the rest; whole-name matches beat single-face matches ("Treasure" before "Dinosaur // Treasure"). So typing "waste" lists Wastes, Wasteland, Lay Waste...
10. **Cockatrice tokens** are added as candidates when their name equals something read (`certain`, hint, title), and, for typed searches, when the name merely contains the hint.
11. **Scoring** (`score`): see below. Approximate hits do not score on their own; the proposal is measured against what was actually read, so a misread letter comes out as *Probable* and gets reviewed.
12. **Fallbacks.** If confidence is `None`, the exact printing from the footer (`from_footer`) becomes the proposal as `Probable` (a footer can be copied from a template, so never `Exact`); failing that, the first token found becomes `Probable` (several versions of every token exist).
13. The proposal is moved to the front of `candidates`. `lines` = footer names followed by title lines (shown to the user as "Read on the card"); `footer` is the parsed footer.

### Scoring and confidence (`score`)

For each candidate it builds the names to compare: `name` and `printed_name` ("whole" names) and, for `A // B` cards, each face (not "whole"). Each is `normalize`d (lower case, accents and punctuation removed) and compared with every normalised text of 3+ characters using `similarity`: `1 - Damerau-Levenshtein / max(len)`, where swapping two adjacent letters counts as one error ("Menmarch" for "Memnarch", a typical mistake when writing a name by hand). The best similarity wins; on a tie a whole-name match beats a single-face match ("Lightning Bolt" beats "Emeritus of Conflict // Lightning Bolt").

| Best similarity | `Confidence` | Meaning |
|---|---|---|
| >= 0.999 | `Exact` | Normalised name equals a text. |
| >= 0.85 (`PROBABLE_THRESHOLD`) | `Probable` | One misread letter, accent, small difference. |
| lower | `None` | Candidates exist but none is close; `best = null`. |

## OCR (`ocr.rs`)

- **Engine.** The pure-Rust `ocrs` crate on the `rten` runtime: no system libraries. Two models, text detection and text recognition (about 12 MB together), are **not bundled**. They are downloaded on first use to `app_data_dir/models/` (`download_models`, written with `write_atomic`) and stay there. The `ocrs` project stopped publishing the `.rten` files (they answer 403) and now publishes the same models as ONNX, so the app downloads `text-detection.onnx` and `text-recognition.onnx`, reads them with `rten`'s ONNX loader (the `onnx` feature of `ocrs`, which pulls `rten-onnx`), and keeps each one only if its SHA-256 matches the one pinned in `MODELS` (`reason: fingerprint` otherwise) and it is under 32 MB. The `.rten` pair downloaded by older versions still counts: `files` prefers a complete `.rten` pair, else a complete `.onnx` pair, never a mix; `models_ready` is true when either pair is complete. Both pairs read exactly the same text. The app needs them for nothing else. `ocr_ready` (command) lets the UI warn about the first-time download ("about 12 MB, works offline afterwards").
- Gotcha: the models come from a third-party storage host with plain `reqwest`, **not** through `sources::ExternalFetcher` ([External-Sources](External-Sources)); the pinned SHA-256 is what guarantees the content. If upstream moves them again, `download_models` fails with the HTTP status and the OCR stops working for new installs until `MODELS` is updated.
- **One engine per process.** `ENGINE: OnceLock<OcrEngine>`; two threads racing initialise it twice and one result is dropped.
- **Reading.** `read_card(data, img)` reads the **whole card at original resolution** (not just a title strip: small footer text needs the pixels). `text_lines()` runs detect words, find text lines, recognise text, and returns `OcrLine { text, y, height }` where `y` is the line's vertical centre and `height` its glyph height, both as fractions of the card height (0 = top).
- **Zones** (`distribute`). Constants `TITLE_BAND = 0.16` and `FOOTER_BAND = 0.94`:
  - `y < 0.16`: title candidates (cleaned, kept if `looks_like_name`: at least 3 letters, a vowel, not a short all-caps string, not a short mixed-case blob like "OOofC", which filters mana-symbol and set-symbol noise).
  - `y > 0.94`, or the line *looks like* a footer (`looks_like_footer`: a collector number with 2+ digits followed by a single capital rarity letter, e.g. `0057 S Menmarch`): footer. `footer_name` strips the number and rarity, ignores lines with no lowercase letters (set code and language such as `RTS ES`) and copyright lines (`wizards`), and ignores a lone "Token".
  - everything else: `rest` (rules text, type line...).
  - The type line (`type_line`) is the line between the two bands made only of type words (Spanish and English, `TYPE_WORDS`), closest to mid-card (y = 0.55). `token` is set when the type line, a footer-like line, or the start of a line says "Token"/"Ficha"; the word "ficha" in rules text ("non-token") is deliberately ignored.
- `OcrReading.lines` keeps every line unfiltered, top to bottom, for `originals`.

## Finding the original name (`originals.rs`)

Authors put the English original name in many places: under the title, at the bottom left or right, after the artist (`NEO • SP ➤ ARTIST | Mirror Box`), in parentheses on the type line, in small caps, or split over two lines. So nothing is assumed: **all pieces of all lines** are tried against the local name index and each hit is scored by where and how it appears.

`search(text_lines, name_index) -> Vec<NameHit { name, score, fuzzy }>`:

1. Each line gets a zone: `Title`, `Footer`, `TypeLine` or `Rules` (same thresholds as above). Adjacent lines are also merged into one candidate text when they are in the same non-rules zone, have glyph heights within 25 % and are close (gap up to 1.8 line heights): this catches names split over two lines.
2. Each text is cut at separators (`SEPARATORS`: `| • · — / ( ) [ ] « » : ; ★ © ➤ ...` and triple spaces) because a name never spans them; chunks containing "wizards" (copyright) are dropped.
3. For every chunk, every window of 1..=6 consecutive words is checked with `NameIndex::exact_name` (case/accents/punctuation-insensitive, OCR-confusable letters folded). A single-word hit counts only if it is the whole chunk **and** not in the rules text (so "Fog" in a sentence is not the card name).
4. Points: multi-word hit `3 + 0.5 * words`; single word `1`; `+1` if the window is the whole chunk; zone bonus `+2` title or footer, `+1` type line, `-2` rules text; `+0.5` if the line's glyphs are under 70 % of the title height (small print). Only hits with `>= SURE_SCORE (3.0)` are kept; per name the best score is kept.
5. If no multi-word name was found, a fuzzy pass (`NameIndex::similarity`, similarity >= 0.85) tries up to 6 multi-word chunks from title/footer zones; these hits carry 3.0 points and `fuzzy = true`.
6. Results are sorted by points, best first.

`read_footer(text_lines, sets) -> Option<FooterReading { set, number, language }>` reads the footer: it scans lines with `y > 0.85` or footer-looking text; the first token that is a collector number (up to 4 digits, optionally `250/302`; leading zeros removed) becomes `number`; the first all-uppercase 2-7 character token that is a known set code becomes `set`, and the following word is the language (`footer_language`: EN, ES or SP, FR, DE, IT, PT, JP or JA, KO or KR, RU, CS->zhs, CT->zht, PH). A glued form like `NEOSP` (the OCR swallowed the bullet) is split. **Both set and number are required**; one alone does not identify a printing, so the result is `None`.

## Commands and events

| Command | Signature | Notes |
|---|---|---|
| `ocr_ready` | `() -> bool` | Are the OCR models on disk? |
| `card_identify` | `(blob, hint?, ocr, currency?) -> CardIdentify` | One card; `typed = true`. Downloads models first if `ocr` and missing. |
| `identify_batch` | `(items: [{blob, hint?}], ocr, currency?) -> job_id` | Starts a job. Events: `identify://progress` (`IdentifyProgressEvent { jobId, done, total, blob, result? }`, one per card) and `identify://done` (`IdentifyDoneEvent { jobId, error? }`). Cancelled with `job_cancel`. |
| `card_link` | `(scryfall_id) -> CardMeta` | See above. |
| `card_link_external` | `(source, id) -> CardMeta` | For Cockatrice tokens. |

Batch behaviour (`run_batch`): models are downloaded once before the loop; for each item `identify(..., typed = false)` runs; a failure on one item emits a progress event with `result = None` and the job continues; a `Network` error aborts the whole job (no point continuing offline); the cancel flag is checked before each item. The command holds a `state.start_job()` guard like other long jobs.

## Front-end flows

### Single card: `LinkDialog`

Opened from the card menu ("Link with a card..." / "Change the link...", `src/features/preview/slot-menu.tsx`). It shows the card image, a search box pre-filled with the card's name, and a grid of candidates (`CardGrid`). On open it runs a name-only identification when the name has 3+ characters. Buttons: "Search" (name-only `card_identify`, `ocr = false`) and "Detect with OCR" (`ocr = true`, shows a note about the 12 MB first-time download when `ocr_ready` is false). After OCR, the "Read on the card" list shows the lines; clicking one searches for it. The proposal (`best`, else the first candidate) is preselected; double-clicking a candidate links immediately. The footer button "Link with <name>" calls `link(card.id, chosen, footerLanguage)`; "Remove the link" appears when `scryfallId` is set and calls `unlink`. It closes with an announcement "Linked with <card>".

### Bulk: `BatchLinkDialog`

Entry points: the decklist panel button "Link with a card" (whole deck, or the selection when several are selected), and "Link the selected..." in the multi-card menu (`selectionOnly`). Phases:

1. **Choose** (`choose`). If a selection contains own images, a toggle picks "Whole deck (n)" or "Only the selected (n)". Scope: "Only those missing" (not yet linked) or "All again". Checkbox "Read the whole card with OCR (more reliable, about 2 s per card)"; without OCR only the file name is used.
2. **Read** (`reading`). `identify_batch` runs; each result arrives as a row. A progress bar with a remaining-time estimate. "Stop and review what was read" cancels the job but keeps the rows already read.
3. **Review** (`review`). Counters (Exact / Probable / No proposal). Each row has: a checkbox, the own image thumbnail, the text read, a selector of candidates ("Do not link" plus `name · SET number · lang`), a confidence badge, and the candidate's thumbnail; either thumbnail opens a large comparison (`EnlargeCards`). Rows with `exact` or `probable` confidence and a `best` start checked; the rest start unchecked and can be fixed by choosing another candidate (choosing one checks the row, "Do not link" unchecks it). A filter shows all rows or only unchecked ones.
4. **Apply** (`applying`). For each checked row it calls `link(card.id, candidate, outcome.footer?.language)` sequentially (each updates the deck store, so it lands in undo history like other edits; **Inferred** from `useDeck.setCards`), with a "Stop" button. While reading or applying, the dialog is marked busy and closing it interrupts the work; with unsaved review results it asks for confirmation (`unsavedChanges`).

The review step is the safety net: Rust only *proposes*; nothing is linked until the user confirms.

Screenshots (English UI): ![Link a single card](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-one.jpg) ![Link the whole deck](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/link-whole-deck.jpg)

## Failure modes

| Situation | Behaviour |
|---|---|
| First OCR use offline | `download_models` fails with `Network`; the single dialog shows the error toast, the batch ends with an error. |
| Engine/model load failure | `ErrorCode::Internal` with `ocr` param. |
| Blob missing | `NotFound` (`blob`). |
| Scryfall unreachable | `Network`; in a batch it aborts the job, in the single dialog it shows an error toast. |
| Nothing read, nothing matches | `candidates` empty or `confidence = None`; the UI shows "No results" / "No proposal"; the user can type a name. |
| Footer misread | `footer = None`; no exact-printing candidate; the language of the image is not auto-set. |

## Tests

- `src-tauri/src/commands/identify.rs`: `similarity`, exact/probable/none scoring, double-faced matching, whole-card preference, typed-order (`typed_text_sorts_by_similarity`), `normalize`; an `#[ignore]`d live test over a folder.
- `src-tauri/src/ocr.rs`: noise rejection, footer names, token detection only in type line or footer, type lines, `clean`, which model pair is used (old `.rten` or `.onnx`, never a mix), the SHA-256 helper; a live test (`live_tests`, `#[ignore]`d, needs the models via `TAPETE_OCR_DATOS`) that reads a real image.
- `src-tauri/src/originals.rs`: real-case reading of a custom card, original name in each position (footer, under the title, type-line parentheses, small caps, split lines, one wrong letter), rules-text words not counted, footer set/number/language, a speed guard (many lines against 30 000 names in under 500 ms).
- `src-tauri/src/scryfall/names.rs`, `tokens.rs`: the index and token-name table.
- `src/features/variants/__tests__/link.test.ts`: linking all same-image copies, not taking the Scryfall image state, unlink, error leaves the deck unchanged, `customCardsByImage`.

## Where to start when extending

- Better recognition of a new card layout: add a case to `originals.rs` tests with the lines the OCR really produced, then adjust scoring; keep the rule "a single word counts only as a whole chunk outside the rules text".
- A new source of candidates: add them in `identify()` before `score`, as `CardSummary` rows (set `source` if not from Scryfall).
- Changing thresholds: `PROBABLE_THRESHOLD` (identify), `THRESHOLD` (name index fuzzy match), `SURE_SCORE` (originals); the bulk dialog pre-checks both `Exact` and `Probable`, so loosening them affects automatic linking.

## See also

- [Scryfall-Integration](Scryfall-Integration) - search, caches and the name catalogue.
- [External-Sources](External-Sources) - Cockatrice tokens and other-language name sources.
- [Deck-Model](Deck-Model) - `CardSource`, `CardMeta`.
- [Statistics](Statistics) - why linked cards matter.
- [Add-Card-and-Variants](Add-Card-and-Variants) - the sibling dialogs in `features/variants`.
- [Identify From a Photo](Identify-From-a-Photo) - the same OCR and proposal for photos of real cards, with the printing.
- [Settings-and-Shell](Settings-and-Shell), [IPC-and-Error-Handling](IPC-and-Error-Handling)
