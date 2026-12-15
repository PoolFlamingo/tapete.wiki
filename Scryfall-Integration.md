# Scryfall Integration

**English** · [Español](Integración-con-Scryfall)

All contact with Scryfall happens in Rust, in `src-tauri/src/scryfall/`. The module provides one HTTP client with rate limiting and retries, an in-memory search cache, a persistent card cache in SQLite, and the pipeline that turns a parsed decklist into cards with their images stored in the blob store. The web view never talks to the network.

Boundaries: the list syntax is [Decklist-Parsing](Decklist-Parsing); non-Scryfall sources (Cockatrice tokens, other-language names) are [External-Sources](External-Sources); linking a user's own image to a real card is [Card-Identification-and-OCR](Card-Identification-and-OCR).

## Files

| File | Responsibility |
|---|---|
| `src-tauri/src/scryfall/client.rs` | `Scryfall` (the only door to `api.scryfall.com`), trait `CardApi`, `Symbol`. |
| `src-tauri/src/scryfall/rate.rs` | `RateLimiter`: minimum spacing between API requests. |
| `src-tauri/src/scryfall/search_cache.rs` | `SearchCache`: one-hour in-memory cache of search results, bounded by RAM. |
| `src-tauri/src/scryfall/cache.rs` | `save`, `read`, `read_printing`: persistent card cache (table `scryfall_cards`). |
| `src-tauri/src/scryfall/models.rs` | `ScryCard`, `CardFace`, `ImageUris`, `Identifier`, `Collection`, `SearchPage`, `SetInfo`... |
| `src-tauri/src/scryfall/resolve.rs` | `resolve()`: the decklist -> cards pipeline; trait `ResolveStore`; `ResolveOptions`, `ImagePolicy`. |
| `src-tauri/src/scryfall/auto_tokens.rs` | Token detection through `all_parts` (`tokens_of`, `missing_from_deck`). |
| `src-tauri/src/scryfall/tokens.rs` | Spanish token type -> English token name table (used by OCR identification). |
| `src-tauri/src/scryfall/names.rs` | Local catalogue of all card names and set codes (`NameIndex`, `name_index()`, `set_codes()`). |
| `src-tauri/src/scryfall/price_basis.rs` | `PriceBasis`, `Currency`, `PLAYABLE` and the prices of many cards on their cheapest or most expensive playable printing with one search (`prefer:eur-low`…), kept in `scryfall_price_basis`; `is_collector`; see [Statistics](Statistics). |
| `src-tauri/src/scryfall/price_queue.rs` | `PriceQueue`: the one background worker that asks for those prices, by priority, with a pause, waiting after a 429; `prices://updated`. |
| `src-tauri/src/scryfall/bracket_lists.rs` | `BracketLists`: Game Changers, mass land denial, extra turns and Commander bans, renewed once a week; see [Statistics](Statistics). |
| `src-tauri/src/commands/cards.rs` | Commands: `resolve_decklist`, `job_cancel`, `card_autocomplete`, `card_search`, `card_prints`, `card_fetch`, `card_fetch_external`, `deck_tokens_detect`, `sets_list`, `set_cards`, `import_archidekt`. |
| `src-tauri/src/state.rs` | `AppState.scryfall: Arc<Scryfall>` (one shared client, one shared rate limiter). |

## The client (`client.rs`)

Rules documented in the module header and implemented in `Scryfall::send`:

- **Rate limit.** Every request to `api.scryfall.com` first awaits `RateLimiter::wait_turn()`: a mutex-guarded timestamp; the caller sleeps until at least 100 ms (`Duration::from_millis(100)` in `Scryfall::new`) after the previous request. One limiter for the whole app, so concurrent jobs share the budget.
- **Stricter limit for searches.** `/cards/search`, `/cards/collection`, `/cards/named` and `/cards/random` (`is_heavy`) also wait on a second limiter, 600 ms apart (`HEAVY_SPACING`: under two per second, with room for the network's jitter, since two requests sent 500 ms apart can arrive closer). Why: at 3 to 5 searches per second Scryfall answered 429 after about 25 of them and blocked the app for a minute, and pricing a whole library on the cheapest printing ([Statistics](Statistics)) is many searches in a row; those go through a background queue (`price_queue.rs`) with its own pause on top of this. After a 429 on one of these endpoints there is **no retry**: nothing more is sent to them for 60 s (`COOLDOWN`, `cooling_down`), and they fail at once with `RateLimited`. Scryfall's answer asks to wait a minute and warns that insisting ends in a network block; every caller already carries on with what it has (the cache, the chosen printing's price).
- **Images are different.** Downloads (`CardApi::download`) skip the limiter (`rate_limited = false`) because card images are served by Scryfall's CDN (`*.scryfall.io`), but they are bounded to 6 at a time by a semaphore (`CONCURRENT_DOWNLOADS`).
- **Retries.** HTTP 429 and any 5xx are retried up to `MAX_RETRIES = 3` times, waiting 0.5 s, 1 s, 2 s, or the `Retry-After` header (seconds form) when present. After the last retry: 429 -> `ErrorCode::RateLimited`; other failures -> `ErrorCode::Network` from `error::http_status_error` (`reason` + `status`).
- **Network failures say why.** Every `reqwest` error goes through `error::network_error`, which sets `reason` (`connection`: never reached the server, i.e. DNS, firewall, antivirus or proxy; `timeout`: timed out; `response`: the body could not be read or decoded; `other`), puts the whole chain of causes in `detail` (the `Display` of `reqwest::Error` hides them) and writes a `network: failure` line to the log. A non-retried error status goes through `error::http_status_error`: 401/403 is `reason: refused`, anything else `reason: status`. Why: Scryfall sits behind Cloudflare, which can answer some IPs (VPNs, shared or flagged addresses, some countries' networks) with an instant 403 challenge that a browser passes and the app cannot; before this split the user saw "no connection" while the browser worked.
- **Proxy and timeouts.** `reqwest` is built with `default-features = false` (no OpenSSL) plus `system-proxy`, so the proxy configured in Windows or macOS is used like the browser does (another dependency, `tauri-plugin-updater`, already turned it on through Cargo's feature unification; it is listed explicitly so it does not depend on that). The connect timeout is 20 s: on Windows the TLS handshake also asks the system for the certificate's revocation status (up to 10 s when the network slows it down), and that happens inside the connect timeout. The whole request still has 30 s.
- **404 is not an error.** `send` returns `None`; `json()` turns that into `Ok(None)` and the callers decide. This is why a search with zero results (Scryfall answers 404) yields an empty list, and why `card()` returns `Option<ScryCard>`.
- **Timeouts.** 30 s total, 20 s connect. User agent `tls::USER_AGENT`: `Tapete/<version> (+https://tapete.zodhub.app)`. Scryfall asks every client for a name and a way to contact it; the same constant goes in every HTTP client the app builds itself (Scryfall, `sources`, OCR models, fonts, Original frames), so all sites see the same name.
- **Audit log.** Every real request is logged with `tracing` (`method`, `host`, `path`, `status`, message "network"), so one can check that opening a saved deck downloads nothing.
- **Testing seam.** The resolver depends on the trait `CardApi` (`collection`, `card`, `card_lang`, `search`, `download`), so tests use a fake (`Fake` in `resolve.rs` tests) instead of the network.

### Endpoints used

| Method on `Scryfall` | Scryfall endpoint | Notes |
|---|---|---|
| `collection(ids)` | `POST /cards/collection` | Body `{identifiers: [...]}` where `Identifier` is `Id`, `SetNumber`, `NameSet` or `Name` (serialised untagged). Max 75 per call (`BATCH`). |
| `card(id)` | `GET /cards/{id}` | `None` on 404. |
| `card_lang(set, number, lang)` | `GET /cards/{set}/{number}/{lang}` | Path segments percent-encoded (`urlencode`; collector numbers can contain `★` or `-`). |
| `search(q, prints, limit)` | `GET /cards/search` | `prints = true` adds `unique=prints&include_multilingual=true`. Follows `next_page` until `limit` (capped to `SEARCH_CAP = 175`). |
| `search_multilingual(q, limit)` | `GET /cards/search` | `include_multilingual=true` only (one result per card, any language); no 175 cap. |
| `autocomplete(q)` | `GET /cards/autocomplete?include_extras=true` | The command ignores queries shorter than 2 characters. |
| `card_names()` | `GET /catalog/card-names` | Feeds the local name index. |
| `sets()` | `GET /sets` | Set browser and set-code recognition; mapped to `SetInfo`. |
| `symbology()` | `GET /symbology` | Mana symbol SVGs for the designer. |
| `download(url)` | any image URL | Bytes only; the caller stores them. |

### Search syntax

The app passes the user's text straight to Scryfall's search, so all Scryfall syntax works in "Add card" (`t:goblin`, `set:neo`, `o:"draw a card"`...). `commands/cards.rs` adds to it:

- `search_query`: `<q> lang:<code>` when a language other than `any` is chosen, plus ` is:hires` for high-resolution only.
- `printings_query` (variants / prints): `!"<exact name>"` + the same filters. Double quotes inside the name are removed so they cannot close the quote early.
- `set_query`: `e:<code>` plus optional `t:<type>`; both are filtered to alphanumerics/letters so the set browser cannot inject extra query syntax.
- The `identify` flow appends `include:extras -layout:art_series -layout:front_card` (tokens are hidden by Scryfall without `include:extras`; art cards and Jumpstart front cards are noise).

`card_search` and `card_prints` also append results from the Cockatrice token catalogue when the language is `en`/unset and high-res-only is off (see [External-Sources](External-Sources)): `card_search` puts them after Scryfall's results, or first if one is named exactly like the query and Scryfall has none; `card_prints` appends them. `card_prints` swallows search errors (`unwrap_or_default`) because a token Scryfall does not have is not a failure.

### Caches

| Cache | Where | Lifetime | Purpose |
|---|---|---|---|
| Prices on another printing | SQLite `scryfall_price_basis`, `price_basis.rs` | Until «Update prices» | The euro and dollar price of each card (by oracle id) on its cheapest or most expensive printing; read offline by the library. |
| Search results | memory, `search_cache.rs` `SearchCache` | 1 hour (`SEARCH_TTL`) | Reopening a dialog or searching the same card in several lists does not repeat the request. Key = query + extra params + limit. Capped to `cards_for_memory()` cards (0.25 % of total RAM / 4 KB per card, clamped 5 000..50 000); oldest entries are evicted first, and a result larger than the cap is not stored. Short life on purpose: results may end up in the persistent cache stamped "now", and a long-lived entry would make old prices look fresh. |
| Card data | SQLite table `scryfall_cards` (`id`, `oracle_id`, `name`, `lang`, `set_code`, `collector_number`, `json`, `fetched_at`; indexes by name+lang and set+number+lang), written by `cache::save` | `TTL_MS` = 7 days for gameplay data; prices are never refreshed by themselves, only with «Update prices» (`commands/stats.rs`) | Lets statistics, "link" and the designer work offline. The row stores the whole card JSON. |
| Names / set codes | files in `app_cache_dir` | 7 days | See "Names catalogue" below. |

`cache::read_printing` finds a printing by set + number + language (latest `fetched_at`). Fields added to `ScryCard` over time are `Option`s where `None` means "cached before the app read this field" (`keywords`, `full_art`, `oversized`); `ScryCard::complete_for_design()` and the stats freshness check use them to refetch old rows.

## Resolving a list (`resolve.rs`)

`resolve(api, save, list, options, cancelled, progress)` is generic over `CardApi` and `ResolveStore`. `ResolveStore` is the injection point for everything that is not Scryfall: `save` (store image bytes in the blob store, `InApp` in `commands/cards.rs` calls `blobs.put_bytes`), `record` (write the card into `scryfall_cards`), `english_name` (other-language name -> English, via [External-Sources](External-Sources)), `external_by_name` and `externals_created_by` (Cockatrice tokens). The defaults are no-ops, so tests can implement only `save`.

`ResolveOptions { lang, image_policy, add_tokens }`:

- `lang`: a Scryfall language code (`en`, `es`...) or `any`/empty for "best available".
- `ImagePolicy`: `BestAvailable` (any card with an image URI), `WithImage` (also rejects `image_status` `missing`/`placeholder`; the UI default), `HighresOnly` (also requires `highres_image`).
- `add_tokens`: also add tokens the cards create.

```mermaid
flowchart TD
    A["ParsedDecklist"] --> B["filter Card and included<br/>distinct CardRequest (name, set, collector)"]
    B --> C["1. POST /cards/collection<br/>batches of 75, match by matches()"]
    C --> D{"unmatched and no set?"}
    D -- yes --> E["1b. english_name() max 20<br/>then collection by English name"]
    D -- no --> F
    E --> F["2-3. per found card"]
    F --> G{"wants other language?"}
    G -- yes --> H["in_language(): card_lang then search lang:xx"]
    G -- no --> I
    H --> I["by_policy(): else search other printing"]
    I -- none --> U1["Unresolved NoImage"]
    I -- ok --> J["final_cards (card, lang_fallback)"]
    J --> K{"add_tokens?"}
    K -- yes --> L["4. tokens_of() on English printings"]
    K -- no --> M
    L --> M["5. record() to cache<br/>download PNG per distinct card"]
    M --> N["6. build DeckCard copies in list order"]
    N --> O{"card missing on Scryfall?"}
    O -- yes --> P["external_by_name() Cockatrice"]
    P -- none --> U2["Unresolved NotFound"]
    N --> Q["append tokens, then external tokens"]
    Q --> R["ResolveResult { cards, unresolved }"]
```

### Step by step

0. **Input filter.** Only lines with `kind == Card && included` are used. Lines are grouped into distinct `CardRequest { name, set, collector }`; repeated lines resolve once and are copied `qty` times at the end.
1. **Lookup.** Each `CardRequest` becomes an `Identifier`: set + number -> `SetNumber`; set only -> `NameSet`; otherwise `Name`. For `A // B` names only the first face is sent (`search_name`), because `/cards/collection` does not find the full double-faced name. Requests go in batches of 75. Responses are matched with `CardRequest::matches` (set and number case-insensitive, or `ScryCard::answers_to(name)`: full name, printed name, or any face name) and **never by position**, because `not_found` entries shift the response order. Progress phase: `Lookup`.
2. **Other-language names (1b).** Requests that found nothing and have no set may be written in another language ("Muro de algas"). The language tried is `options.lang`, or Spanish when that is empty, `any` or `en`. For at most 20 such lines (`MAX_TRANSLATED`), `ResolveStore::english_name` runs concurrently (the online fallback is slow); each hit is looked up again by English name and matched with `answers_to`.
3. **Language and image policy**, per found card (progress phase `Language`):
   - If the user wants a language and the card's `lang` differs, `in_language` tries `GET /cards/{set}/{number}/{lang}` and, if that is missing or in another language, searches `!"name" lang:xx` over printings preferring the same set, then any set. If nothing exists the card stays as is.
   - `by_policy` checks the policy. If the card fails it, all printings of that name are searched and the best passing one is chosen: same language and set, then same language, then any. If none passes, the request is `NoImage`.
   - The flag `lang_fallback` is `wants_language && final.lang != options.lang`; it becomes `CardMeta.lang_fallback`, shown as the badge "back to EN".
   - For tokens, the original English printing seen in step 1 is remembered (`english_cards`) because translated printings carry incomplete `all_parts`.
4. **Tokens** (`add_tokens`). From the English printing of each distinct card, `tokens_of` returns the tokens it creates (see below); they are appended at the end of the deck as `CardSource::Token`.
5. **Images.** Every distinct card (and token) is written to `scryfall_cards` (`record`), then downloaded in groups of 12 with `join_all` (the client semaphore keeps real concurrency at 6). `ScryCard::print_url(face)` picks the PNG (745x1040) when available, else `large`; the origin is recorded as `ImageOrigin::ScryfallPng` or `ScryfallLarge`. A double-faced card (`is_dfc`: no top-level `image_uris` and two faces with images) downloads face 1 too and becomes `BackSpec::Dfc`. Progress phase `Images`.
6. **Assembly**, in list order. Each copy is a new `DeckCard` (fresh UUID, `CardSource::Scryfall { scryfall_id }`, `CardMeta` from `meta_of`). The line's section sets `mark`: `Sideboard` -> `Sideboard`, `Maybeboard` -> `Optional` (see [Decklist-Parsing](Decklist-Parsing)). A request that Scryfall did not find is tried against Cockatrice by name (`external_by_name`); if still nothing it is `Unresolved { line_no, name, reason: NotFound }`. A request filtered out by the policy is `Unresolved ... NoImage`. Tokens follow, then tokens from other sources created by the deck's cards (`externals_created_by`, de-duplicated by name against Scryfall's tokens).

### Cancellation, events, busy state

`resolve_decklist` returns a `job_id` immediately and runs on the Tauri async runtime. Progress goes out on the event `resolve://progress` (`ResolveProgressEvent { jobId, progress: { phase, done, total } }`, phases `lookup`, `language`, `tokens`, `images`) and the end on `resolve://done` (`ResolveDoneEvent { jobId, result, error }`). `state.jobs` (`src-tauri/src/jobs.rs`) hands out ids and an `AtomicBool` cancel flag; `job_cancel(jobId)` sets it and the resolver checks it between batches (`check` -> `ErrorCode::Cancelled`, in which case no cards are returned). The command holds a `state.start_job()` guard, which makes the auto-updater refuse to run (`Busy`) while a job is running.

The front end uses `runJob` (`src/lib/jobs.ts`), which **listens before launching** (a short job can finish before `invoke` returns its id) and buffers early events. `src/features/decklist/actions.ts` `resolveDecklist()` builds the options from the UI store (`lang`, `imagePolicy`, `addTokens`), shows phase labels from the progress events, and treats `Cancelled` as "nothing changed". "Reapply language" (`reapplyLanguage`) builds a synthetic `ParsedDecklist` with one line per non-locked Scryfall card (name + its current set and number) and calls the same pipeline with `addTokens: false`, then swaps images and metadata while keeping each card's id, edits, lock and custom back (`applyReapplied` in `src/lib/cards.ts`).

## Variants and printings

- `card_prints(name, lang, highres_only)` -> `Vec<CardSummary>`: all printings of an exact name (up to 175), used by the variant picker (`variant-dialog.tsx`) and by "Add card" in its exact-name mode (`search(text, exact = true)` in `add-card-dialog.tsx`; otherwise it calls `card_search`). `lang: null` means any language.
- `card_fetch(scryfall_id)` -> `DeckCard` (`fetch_card`): fetch one printing, store it in the cache, download its PNG (and back face), and return a card with source `Token` if its `layout` is `token`/`double_faced_token`, else `Scryfall`. The caller inserts it or uses it to replace another card's image.
- `CardSummary` is the light row for grids: ids, names, set, number, a thumbnail *fingerprint* (not a URL), `highres`, `image_status`, `is_dfc`, `type_line`, and `source` for non-Scryfall cards. Thumbnails: `summarize()` registers each image URL under a SHA-256 of the URL in `AppState.thumbnails` (cleared when it passes 5 000 entries), and the web view requests `tapimg://.../t/<fingerprint>`; the protocol handler (`src-tauri/src/protocol.rs`) resolves the fingerprint, downloads (Scryfall client for `https://cards.scryfall.io/`, otherwise the allow-listed `ExternalFetcher`) and caches the derivative. See [Live-Preview](Live-Preview).
- `sets_list` and `set_cards(code, type_filter)` feed [Set-Browser](Set-Browser).
- `commands/search.rs` (`search_cards_page`, `search_card_details`, `search_card_rulings`) feeds [Card-Search](Card-Search). It uses `Scryfall::search_page` (one page of `/cards/search`, not remembered in `search_cache` because the screen keeps the pages it has) and `Scryfall::rulings` (`/cards/{id}/rulings`).

## Token detection (`auto_tokens.rs`)

Used twice: "add tokens" while resolving, and "Detect tokens" on an existing deck (`deck_tokens_detect`, UI in `src/features/decklist/tokens-dialog.tsx`).

- Tokens are listed in a card's `all_parts` entries with `component == "token"` (excluding the card itself).
- **Why English printings only:** Scryfall provides complete `all_parts` only on the English printing; translated printings have none or a partial list. So for every card not in English, `tokens_of` first fetches its English card by (front-face) name via `/cards/collection` and reads the parts there. If the English card cannot be found, the translated card's own parts are still used.
- Token ids are then fetched in batches of 75 by id. Two tokens count as the same if their `token_key` matches: the oracle id, or `name|type_line|power/toughness` when there is none, so the same token from different token sets appears once. Each result remembers which card created it (`created_by`).
- `missing_from_deck(api, deck, from_cache, cancelled)` additionally removes tokens the deck already has: same id, same token from another set, or a token with the same name (also a custom card named like it). Cards come from the local cache when possible and from Scryfall otherwise. `deck_tokens_detect` then also adds Cockatrice tokens created by the deck's cards. It only *proposes* (`SuggestedToken { card, created_by }`); the dialog adds the chosen ones with `card_fetch`.

## Names catalogue (`names.rs`)

A local index of every card name (about 30 000 English names from `/catalog/card-names`) and every set code (`/sets`), used to recognise text read by OCR without network calls.

- Files in `app_cache_dir`: `scryfall-card-names.json`, `scryfall-set-codes.json`. Refreshed when older than 7 days; if the download fails the stale copy is used; the cache can be deleted without losing anything. Loaded once per session into `OnceCell`s (a failure is not remembered, so it retries next time).
- `NameIndex` keeps two maps keyed by `normalize(name)` (lower case, no accents or punctuation): `exact_names` and `folded_names`, where the OCR-confusable letters are folded (`l`, `1`, `|` -> `i`; `0` -> `o`; `fold`). Double-faced names are indexed whole and by each face.
- Lookups: `exact_name(line)`, `at_start(line)` (longest name the line starts with, two words or more so "Island of the dead" is not "Island"), and `similarity(line)` (best fuzzy match with similarity >= 0.85, scanning the whole catalogue, skipping candidates whose length differs by more than 15 %; slow, so it is used for a handful of lines).
- Consumers: `commands/identify.rs` and `originals.rs` (see [Card-Identification-and-OCR](Card-Identification-and-OCR)).

## Failure modes and error codes

| Condition | Code | Where |
|---|---|---|
| Offline, DNS, TLS, firewall, proxy | `Network` (`reason: connection`, `detail`) | any call |
| Timeout | `Network` (`reason: timeout`, `detail`) | any call |
| Body that cannot be read or decoded | `Network` (`reason: response`, `detail`) | any call |
| 401/403 (Cloudflare challenge, VPN, blocked network) | `Network` (`reason: refused`, `status`) | `send` |
| 429 after 3 retries (search and collection endpoints: at once, and 60 s without calling them) | `RateLimited` | `send` |
| Other non-2xx, non-404 (e.g. 400 for a bad query) | `Network` (`reason: status`, `status`) | `send` |
| Card id not found | `NotFound` (`card`) | `card_fetch`, `card_link` |
| Job cancelled | `Cancelled` | `resolve` |
| DB write fails | `Db` | `cache::save` |
| Per-line failures during resolve | not an error: `Unresolved` entries in `ResolveResult` | `resolve` |

The whole `resolve` returns `Err` (and no cards) if a collection request or an image download fails; partial results exist only for name-level failures.

## Tests

- `src-tauri/src/scryfall/resolve.rs` (`mod tests`, with fake `Fake` API): four-card list, sideboard marks, DFC front/back, language fallback, high-res policy switching printing, tokens from the English printing, tokens appended once, cancellation, more than 75 lines in batches, progress completes, other-language name via fallback sources, Cockatrice fallbacks.
- `src-tauri/src/scryfall/{rate,search_cache,cache,tokens,names,auto_tokens,models}.rs`: limiter timing (paused clock), cache eviction and expiry, cache round trip, token type table, fuzzy/exact name index, token de-duplication, model parsing (fixture `fixtures/dusk-dawn-es.json`).
- `src-tauri/src/commands/cards.rs` (`mod tests`): query builders, thumbnail registry, `fetch_card` for normal/DFC/token/no-image/missing.
- Live tests against the real API are `#[ignore]`d (for example `scryfall_live` in `client.rs`).

## Where to start when extending

- A new Scryfall endpoint: add it to `Scryfall` (use `self.json(...)` so rate limiting and retries apply); if the resolver or tests need it, add it to `CardApi` and to the fakes (`Fake` in `resolve.rs`, `Api` in `commands/cards.rs` tests, `Offline` in `commands/stats.rs`).
- A new pipeline step: keep the "match by identity, never by position" rule, report progress with a `ResolvePhase`, and call `check(cancelled)` between network batches.
- New card fields: add them to `ScryCard` as `Option` (so older cached JSON still deserialises) and decide whether old rows must be refetched.

## See also

- [Decklist-Parsing](Decklist-Parsing), [External-Sources](External-Sources), [Card-Identification-and-OCR](Card-Identification-and-OCR)
- [Add-Card-and-Variants](Add-Card-and-Variants) - the dialogs that use search, prints and autocomplete.
- [Storage-and-Blobs](Storage-and-Blobs) - where downloaded images and `scryfall_cards` live.
- [Statistics](Statistics) - consumer of the card cache; prices are only refreshed with «Update prices».
- [IPC-and-Error-Handling](IPC-and-Error-Handling), [Rust-App-Layer](Rust-App-Layer)
