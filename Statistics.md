# Statistics

**English** · [Español](Estadísticas)

Deck statistics (mana curve, colours, types, functions, draw probabilities, prices, format legality, construction problems, Commander bracket estimate) are computed entirely in Rust. The dialog only paints a `DeckStats` value. The core is pure counting over a list of `StatInput`; the app layer gathers Scryfall data (cache first, network for what is missing or stale) and feeds it in.

Source: `src-tauri/crates/tapete-core/src/stats/` (`mod.rs`, `roles.rs`, `mana.rs`, `probability.rs`), `src-tauri/src/commands/stats.rs`, `src/features/stats/`, and the `counted` rule in `src-tauri/crates/tapete-core/src/model.rs`.

![Statistics summary](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/en/stats-summary.jpg)

## Architecture

```mermaid
flowchart LR
    UI["StatsDialog (8 tabs)"] -->|"call deck_stats(cards, kind, list, prices, combos)"| CMD["commands/stats.rs: compute / compute_list"]
    CMD --> CU["whole deck: model::counted(cards); a list: in_list(cards, list)"]
    CU --> CACHE["scryfall cache (SQLite)"]
    CACHE -->|"missing / no oracle text / «Update prices»"| NET["/cards/collection, 75 per batch"]
    CMD -->|"cheapest / most expensive printing"| PB["scryfall_price_basis; /cards/search prefer:eur-low…, 18 per search"]
    CMD --> IN["Vec<StatInput>"]
    IN --> CORE["tapete_core::stats::stats()"]
    CORE --> DS["DeckStats"]
    DS --> UI
    LIB["library.rs details_of"] -->|"compute_offline (cache only)"| CMD
```

Boundary rule (Decision): the core (`tapete-core`) has no Tauri, no network, no database. `stats()` is a pure function `(&[StatInput], Option<DeckKind>) -> DeckStats`, which makes it trivially testable. Everything impure (cache reads, HTTP, price fallback) is in `commands/stats.rs`.

## The `counted` rule and `setAside`

`model::counted(cards) -> (Vec<&DeckCard>, SetAside)` decides which physical copies count for deck size, copy limits, statistics and the exported deck list. Marks come from `DeckCard.mark` (`CardMarker::{Variant, Optional, Sideboard}`; set in the preview menu, see [Live Preview](Live-Preview)). All marked cards still print; the mark only changes what is counted.

| Mark | Counted? |
|---|---|
| none | yes |
| `Optional` (optional) | no (`optional_ones`) |
| `Sideboard` (sideboard) | no (`sideboard`) |
| `Variant` (design variant) | If a copy of the same card (case-insensitive trimmed name) exists without a mark: none of the variants count. If all copies of that name are variants: exactly one counts (the first). The rest go to `variants`. |

`SetAside { variants, optional_ones, sideboard }` (+ `total()`) is returned and copied into `DeckStats.setAside` by `compute` (`s.set_aside = set_aside`), because `stats()` itself only sees the already-filtered input and leaves `set_aside` at its default. The summary tab shows a notice when `setAside` is non-zero. The same `counted` is used by `tapete_core::decklist::export_list` so the exported list matches the statistics ([Export](Export)). Test: `marked_cards_do_not_count` in `model.rs`, and `marked_cards_do_not_count_for_deck` in `commands/stats.rs`.

## Collecting data (`src-tauri/src/commands/stats.rs`)

Entry points:

- `deck_stats(cards: Vec<DeckCard>, kind: Option<DeckKind>, list: Option<GameList>, prices: Option<PriceOptions>) -> AppResult<DeckStats>` (async Tauri command; uses the real Scryfall client). Without `list`, `compute`; with it, `compute_list` (see [One game list](#one-game-list)). `PriceOptions { basis, currency, refresh }`: the printing prices are taken from (see [Which printing is priced](#which-printing-is-priced); the cheapest by default), the currency on screen (asked for first) and «Update prices».
- `deck_list_prices(deck: String, lists: Vec<GameList>, prices: Option<PriceOptions>) -> AppResult<Vec<ListPrices>>`: the price of each list over the saved deck, in the same order (game list rows and editor).
- `compute_offline(db, cards, basis)` (crate-visible): same computation with `Offline`, a `CardApi` whose every call fails with `Network`, so only the cache is used. The deck library (`library.rs` `details_of`) uses this to compute colours, price and so on without network and quickly ([Deck Library](Deck-Library)).
- `compute(db, api, cards, kind, basis)` is generic over `CardApi` so tests inject a fake Scryfall.

`compute` and `compute_list` share two stages: `card_data(db, api, cards, basis)` gathers the Scryfall data, English prices and the prices on the `PriceBasis` printing (steps 2 to 6) and `count(cards, data, kind, set_aside)` builds the input and calls the core (steps 7 and 8). Steps:

1. `counted(cards)` (a list uses `in_list` instead).
2. For each counted card that links to a Scryfall card (`scryfall_id_of`: `Scryfall` and `Token` sources, and `Custom` with a `scryfallId`; blanks and unlinked customs have none), look it up in the cache (`scryfall::cache::read`). A cached card is used whatever its age; it is asked for again only if `keywords.is_none()` (a marker that the entry was stored before the app kept oracle text) or with `refresh`. Missing ids go into a request list.
3. Request the list through `/cards/collection` in batches of 75 (`PER_BATCH`), saving results back to the cache. On any error (offline) the loop stops with a warning log and the stats are computed from what the cache has: the dialog never fails because of the network.
4. **English price fallback.** Scryfall gives no prices to non-English printings. For each non-English card with neither EUR nor USD (foil prices count, see below) and a known set, look up the English printing with the same set and collector number (`cache::read_printing(set, number, "en")`, any age, otherwise, or with `refresh`, requested by `Identifier::SetNumber`). `stat_input()` then uses the English printing's prices only when the card itself has none (test `own_price_wins_over_english`).
5. Price choice (`price_basis::price_pair()`): `eur` else `eur_foil`, `usd` else `usd_foil` (some printings exist only in foil).
6. **Prices on another printing** (by the cards' `oracle_id`, through the queue; see the next section). For each currency separately, `price_for()` uses that price when there is one and otherwise the deck's printing (`chosen_price()`, steps 4 and 5), and records where it is from (`PriceFrom`). A linked custom image with `imagePrinting` also gets `image_price()`, shown but not added.
7. Build one `StatInput` per counted card that is not a blank: from the Scryfall card (`stat_input()`: colours from the card or its first face, `full_text()` as oracle text, `cost()` as mana cost of the front face, power/toughness fallback to the first face, `game_changer`, legalities...). Tokens: `Token` source, or a linked card whose type line starts with `Token`, or a custom card from an external source with a token type line. Cards without Scryfall data become an empty `StatInput` with only `id`, `name` and `is_token`: counted as "unknown".
8. `stats(&stat_input, kind)`; then set `set_aside`.

## Which printing is priced

The printing a deck holds is often not the one anybody would buy: a list resolved by name gets Scryfall's default printing, which may be a promo or a foil-only printing. A real case: Talon, Gates of Madara on its foil-only `m3c` printing has no normal euro price, so the foil price (87 €) counted, while its cheapest printing is about 16 €. So **by default each card is priced on its cheapest playable printing**, and the person can choose the deck's own printing or the most expensive one instead. What a card costs **to play** always rules the totals; what a printing costs for its look is only shown.

🛑 **A price already got is never asked for again by itself**, however old: only what is missing (a new card, a card that changed printing, so another Scryfall id) goes to Scryfall. Everything is asked for again only when the person presses «Update prices» (`PriceOptions.refresh`), next to the printing selector of `PriceList` (the Prices tab and the game list price breakdown). Why: every automatic refresh was a burst of requests against Scryfall's limit, for figures that barely move from one day to the next. Instead, `Prices.asOf` (the oldest `fetched_at` among the prices counted) is shown as «Prices from <date>», so the person knows when updating is worth it. The library never asks for them again either (`deck_prices_warm` only queues what is missing).

`PriceBasis` (`src-tauri/src/scryfall/price_basis.rs`, exported to TS): `cheapest` (the default), `chosen`, `highest`.

- **One search for many cards.** Scryfall picks the printing itself: `/cards/search` with `unique=cards` and `prefer:eur-low` (`usd-low`, `eur-high`, `usd-high`) returns one card per name on that printing. Cards go by oracle id, `(oracleid:a or oracleid:b …)`, 18 per search (`PER_SEARCH`): Scryfall rejects a query longer than about 1000 characters, with a misleading "unclosed parentheses" error.
- **Only playable printings** (`PLAYABLE`, in every search): `game:paper -st:memorabilia -border:gold`, so Collectors' Edition and the gold-bordered World Championship decks, which cannot be played, never count as "the cheapest". `include:extras` so tokens are priced too.
- **Each currency on its own.** The cheapest printing in euros need not be the cheapest in dollars, so each currency is its own search and its own row: the euro price comes from the `eur-*` printing, the dollar price from the `usd-*` one. Without a normal price, the foil one (`price_in`).
- **The chosen printing never counts as 0.** With `chosen`, a card whose printing has no price in a currency takes its cheapest playable printing's (`PriceWhy::ChosenHasNone`), instead of being left out of the total. Before this, «chosen» could look cheaper than «cheapest» just because it skipped the cards it had no price for (two dual lands, about 300 €).
- **Every price says where it is from.** `StatInput.eur_from`/`usd_from` and `CardPrice.eurFrom`/`usdFrom` are a `PriceFrom { set, why, foil, collector }`: the printing's set code; `why` (`chosen`, `english`, `cheapest`, `highest`, `chosenHasNone`); `foil` (only the foil price); `collector` (`is_collector`: borderless, showcase, extended art, inverted, etched, shattered glass, any promo or `promo_types` such as serialized, non-basic full art). Its price is for its look and scarcity, not for what it does in a game, so it is marked (on screen only where the price is not already the lowest: the cheapest playable printing is sometimes a borderless one, and its price is not inflated by its look).
- **The image's printing, apart.** A linked custom image whose footer named a printing keeps it in `CardMeta.imagePrinting` ([Card Identification and OCR](Card-Identification-and-OCR)). Its price comes as `CardPrice.imagePrice { set, eur, usd, collector }` and is **never added**: it is the price of the image's look or collectability.
- **Cache.** Results are kept in `scryfall_price_basis` (migration 16: `oracle_id`, `pick`, `currency`, `price`, `set_code`, `foil`, `collector`, `fetched_at`; see [Storage and Blobs](Storage-and-Blobs)) and, like every price, never asked for again by themselves. A card no printing prices is saved with `price` `NULL` so it is not asked for again either.
- **Fallback.** With nothing saved yet, without a network or a card without `oracle_id`, the deck's printing is used as before (and `PriceFrom` says so).
- **Generation.** Each save bumps `price_basis::generation()`, part of the library's details cache key ([Deck Library](Deck-Library)).

### The background queue (`scryfall/price_queue.rs`)

No screen asks Scryfall for these prices itself: `deck_stats`, `deck_list_prices` and `deck_prices_warm` put the cards they need (`Key` = pick, currency, oracle id) in `AppState.prices`, a `PriceQueue`, and **one worker** asks for them, one search at a time with a 1.2 s pause (`PAUSE`) on top of the client's own spacing ([Scryfall Integration](Scryfall-Integration)). Why: pricing a whole library is many searches in a row, and at 3 to 5 per second Scryfall answered 429 and blocked the app for a minute.

- **Priority.** The currency on screen (`deck_stats(…, currency)`) goes to the `high` queue; the other currency and the library's warm-up go to `low`. A card asked for again with more priority moves up; a card already queued is never queued twice.
- **It goes on when the dialog closes**; each saved search is announced with `prices://updated { pending }`. `deck_stats` waits up to 4 s (`WAIT_FOR_PRICES`) for the high cards it queued itself, then counts with what there is; `Prices.pending` says how many copies are still coming (`StatInput.price_pending`). The screen (`usePricesArriving`, `features/stats/use-prices-arriving.ts`) counts again as they arrive, at most every 1.5 s and once more when the queue empties; counting again asks Scryfall nothing, since the cards are already queued.
- **429.** The client has already stopped calling those endpoints for a minute; the worker puts the search back at the front and waits 65 s (`AFTER_LIMIT`).
- **No network.** The queue is emptied; it fills again the next time prices are shown.
- The tests use `Fetch::Now` (searches in place with a fake Scryfall) and the library `Fetch::Saved` (only what is saved); the app, `Fetch::Queue`.

On screen the choice is `usePriceBasis` (`features/stats/currency.ts`, remembered in `localStorage` as `tapete.priceBasis`), one for the statistics, the game list prices and the library, chosen with `PriceBasisSelect` above the figures of `PriceList`. Each row shows its origin with `PriceOrigin` (`price-origin.tsx`): the set code and marks with their explanation (`TapHelp`) for English printing, «Your printing has no price», foil only, collector printing and «Your image: SET price». Above the table, notices for the copies still coming, the copies priced on another printing because theirs has none, and what «Your image» means.

## One game list

The statistics can be of one of the deck's game lists ([Game Table](Game-Table)) instead of the whole deck, to see how that particular build performs.

- **What counts** (`in_list`): exactly the copies the list names, commanders included, **whatever their mark** (variant, optional, sideboard): the list is what is played, so `counted` does not apply and `setAside` stays at zero. The exception is a copy marked as «copy» (it acts as a token at the table and does not go with the list). Ids that are no longer in the deck are ignored. Tokens cannot be in a list, so a list has none.
- **Kind**: a list with a commander is Commander (`detectedKind` too), even if it is half made and far from 100; a format chosen by hand still rules. Without a commander it is deduced from the list's cards (`deduce`).
- **Prices** (`list_prices`): `card_data` runs once over the union of all the lists, so Scryfall is asked once however many there are, then each list is counted on its own. `ListPrices { prices, cards, unknownCards }` is what the list rows, the list editor (over the current, unsaved selection) and the price breakdown need; `unknownCards` are the copies without Scryfall data, which are not in the total.

## The core: `stats()` (`tapete-core/src/stats/mod.rs`)

### Input and output

`StatInput` (not exported to TS) holds one copy: `id, name, cmc, mana_cost, colors, color_identity, type_line, oracle_text, keywords, produced_mana, power, toughness, rarity, set, set_name, released_at, price_eur, price_usd, legalities, game_changer, is_token`. `DeckStats` (exported with `#[ts(export)]`, camelCase) is a large struct; the groups:

| Group | Fields |
|---|---|
| Kind and size | `kind`, `detectedKind`, `setAside`, `cards` (copies with data, no tokens), `deckSize` (all non-token copies, including unknown), `lands`, `nonlands`, `tokens`, `unknown`, `unknownCards`, `tokenCards` |
| Curve | `averageCmc` (no lands), `averageCmcWithLands`, `medianCmc`, `totalManaValue`, `curve: CurveBucket[8]` (cmc 0..7+, `byType` in `CURVE_TYPES` order, `permanents`, `spells`) |
| Colours | `colors: ManaColor[6]` (W U B R G C: `cards`, `pips`, `landSources`, `otherSources`), `colorIdentity`, `colorCount` (0..5 colours, non-lands), `xSpells` |
| Types | `types`, `supertypes`, `subtypes` (top 30), `keywords` (top 30), `creatures { count, averagePower, averageToughness, power[0..7+] }`, `rarity`, `sets`, `oldest`, `newest` |
| Functions | `roles: Role[14]` (key, count, cards) |
| Prices | `prices { totalEur, totalUsd, withoutEur, withoutUsd, cards, byType, buckets }` (buckets `<1, 1-5, 5-20, 20-50, 50+` in EUR) |
| Probability | `probability { deckSize, lands, openingLands[0..7], expectedLands, landDrops[1..8], cards, roles }` |
| Construction | `recommendedLands`, `cheapRampDraw`, `legality[9 formats]`, `problems`, `bracket` |

### Rules worth knowing

- **Unknown vs token vs counted.** A token goes to `tokenCards` and is excluded from everything else. A non-token with neither type line nor cmc is `unknown` (counts towards `deckSize` and probabilities, nothing else).
- **Main type** (`main_type`): looks only at the front face and before the em dash, and takes the FIRST match in this priority order: Creature, Planeswalker, Battle, Instant, Sorcery, Artifact, Enchantment, Land, else "Other". Consequences visible in the code: "Artifact Creature" is a Creature; an "Artifact Land" is classified Artifact (so it is not counted as a land by `is_land`, which tests `main_type == "Land"`); a "Land Creature" is a Creature.
- **Curve** excludes lands; costs of 7 or more share the last bucket; permanents are everything that is not Instant or Sorcery.
- **Pips** (`mana.rs` `read`): counts coloured symbols of the front-face cost; hybrid `{U/B}` counts for both colours, Phyrexian `{G/P}` for its colour; `{X}` sets a flag (`xSpells`). Split cards `{1}{R} // {1}{U}` count both halves.
- **Mana sources**: from `produced_mana`, lands go to `landSources`, non-lands to `otherSources`. The "Mana" tab warns when a colour's share of pips exceeds its share of land sources by more than 10 points (`SOURCES_WARNING = 0.1` in `src/features/stats/mana.tsx`).
- **Deck kind** (`deduce`): fewer than 50 non-token cards is Limited; 90 cards or more (no upper limit: a Commander deck carrying alternatives for its play lists goes past 100) where at most two non-basic, non-"any number of copies" names repeat (one more per 50 cards) is Commander; otherwise Constructed. The user can override the detected kind in the dialog (`kind` argument); the choice is saved with the deck (`deck_kind_set`, the same as the library's «Format» submenu) and the dialog starts from it (`deck_kind_get`); `detectedKind` always reports the deduced one.
- **Recommended lands** (`recommended_land_count`): Karsten-style formula. Commander: `31.42 + 3.13 * avgCmc - 0.28 * cheap`; Constructed (60): `19.59 + 1.90 * avgCmc - 0.28 * cheap`; Limited: the 60-card value scaled by 40/60. `cheap` = non-land cards with cmc <= 2 that are ramp or draw (`cheapRampDraw`). Rounded to one decimal.
- **Problems**: `copies` (more than 1 copy in Commander or 4 in Constructed, excluding basic lands and cards with "any number of cards named" or "up to" text, `no_copy_limit`); `size` (Commander must be exactly 100, Constructed at least 60, Limited at least 40).
- **Legality**: for the 9 formats in `FORMATS` (standard, pioneer, modern, legacy, vintage, commander, pauper, historic, brawl) a card is a problem unless its status is `legal` or `restricted`. A format is legal only if there are cards and no offenders; an empty deck is legal in nothing (`empty_deck_is_legal_nowhere`).
- **Prices**: per-name price taken from the first copy; totals sum every copy; list sorted by `count * price` (EUR, else USD). Rounded to cents.
- **Bracket** (Commander only, `stats/bracket.rs`, `Bracket`): the lowest official bracket the cards and combos allow. Level 5 (Unlimited) with any mass land denial, more than 6 Game Changers or more than 3 of permanent fast mana; else 4 (High-Power) with more than 3 Game Changers, any of fast mana or 2 or more extra-turn cards; else 3 (Clash) with any Game Changer; else 2 (Battlecruiser). Bracket 1 (Exhibition) has the limits of 2 and differs only in the deck's theme, so it is never returned. Tutors do not count (the official rules dropped them; the strongest ones are Game Changers). A clear two-card combo needs bracket 4: the combos, the reasons, what to cut, the power score and the turns are in [Commander Bracket and Combos](Commander-Bracket-and-Combos). The names are Wizards' and are not translated (`BRACKETS`, `src/features/stats/texts.ts`).
- **Where the bracket lists come from** (`scryfall/bracket_lists.rs`, `BracketLists`): Game Changers (`is:gamechanger`), mass land denial (`otag:mass-land-denial`), extra turns (`otag:extra-turn`) and what is banned in Commander (`banned:commander`). Not from each card's saved data, which is never asked for again by itself and would go on saying what the rules were the day it was saved; nor from the rules text, whose patterns only caught about a quarter of the cards that deny lands (`roles::roles` keeps them for the sparring). Both tags go without planeswalkers: they only do it with their last ability, and the official definition is of cards that do it regularly. The app ships with them (`assets/bracket-lists.json`) and renews them **once a week** in the background (`refresh_if_old`: four searches through the client's slow limiter, apart from the prices; after a failure, not before an hour), kept in `app_settings` as `scryfall.bracketLists`; the newest of the two is used. An empty list (a renamed tag) or one cut at the search cap is not believed. The permanent fast mana category is not in Scryfall: `FAST_MANA` is written by hand and 🛑 has to be looked at again with each official bracket update, like the limits. `brackets://updated` makes the open dialog count again.
- **Each card's bracket** (`CardPrice.bracket`, `CardBracket { level, why }`, Commander only): the official brackets are the deck's, not the card's, so this is the **lowest bracket the card lets the deck be in by itself**, with the same rules as `Bracket`: 5 `landDenial`, 4 `fastMana`, 3 `gameChanger`, 1 `extraTurn` (one fits anywhere; what counts is having several) or `nothing`; without a level and `notLegal` if it is banned or not legal in Commander, which rules over the rest. What several cards add up to (more Game Changers than fit, two extra turns) is only in the deck's. A game list with a commander counts as Commander in its price breakdown too (`kind_of_list`), and a format chosen by hand rules.
- **Each card's formats** (`CardPrice.legalities`, the 14 of `CARD_FORMATS` in order): Scryfall's `legal`, `not_legal`, `banned` or `restricted`. Both come from the card data already saved, so they ask Scryfall for nothing; like the prices, they are brought up to date with «Update prices», except the bans of Commander, which follow the weekly list.
- `Prices.cards` lists every card with data, also those without a price (at the end): the ones only on Arena have none, and their bracket and formats matter just the same.

### Functions (`roles.rs`)

14 keys in `ROLES`: `ramp, draw, removal, wipe, counter, tutor, protection, recursion, tokens, anthem, lifegain, mill, extraTurn, landDenial`. A card can have several. They are deduced by regular expressions on the English oracle text (`SOURCES`, compiled once in a `LazyLock`), after `normalize` lowercases and strips reminder text in parentheses. It is a heuristic: orientative, like a person classifying by eye.

- `ramp`: non-lands that produce mana (`produced_mana` not empty) or match a ramp pattern (fetch land to battlefield, extra land drop, Treasure, cost reduction). Lands are never ramp.
- `removal` and `wipe` use `someone_else`: a match with the named group `tuyo` ("you control") is ignored, so "exile target creature you control" (a blink) is not removal.
- `tutor` (`is_tutor`): "search your library for" something that is not a land type.
- `lifegain`/`mill` also accept the keywords `Lifelink`/`Mill`.
- `every_pattern_compiles` is a test guard: patterns that fail to compile would be silently dropped (`compile` uses `filter_map`), so keep that test green when adding patterns.

### Probabilities (`probability.rs`)

Hypergeometric distribution with log-binomials (`ln_comb`). `exact_one(total, successes, n, k)` is P(X = k); `at_least` is P(X >= k); `by_views(total, copies)` is P(at least one copy) after 7, 8, ... 7 + `DRAWS` (12) cards seen; values rounded to 4 decimals (`round_off`). `Odds`:

- `openingLands[k]`: P(exactly k lands in the opening 7), k = 0..7. `expectedLands = 7 * lands / deckSize`.
- `landDrops[t]` for turn t = 1..8: P(at least t lands by turn t): `play` (on the play) sees `7 + t - 1` cards, `draw` sees `7 + t`.
- `cards` and `roles`: `bySeen` curves per card name (sorted by name) and per function with at least one card. The calculator in the dialog indexes `bySeen` by turn: `turnIndex(turn, first)` = 0 for the opening hand, `turn - 1` on the play, `turn` on the draw.
- `deckSize` here is every non-token copy (including unknown ones), so unlinked custom cards still shorten the odds correctly. No mulligan is modelled (the UI says so).

## Screen: `src/features/stats/`

`StatsDialog` (`stats-dialog.tsx`) opens when `useUi.dialog?.kind === "stats"` (button in the preview toolbar, disabled for an empty deck). On open (and whenever the deck's cards or the chosen kind change) it calls `deck_stats` with the card list from the deck store; a `isCurrent` flag discards late answers. It shows a spinner (and keeps showing the previous result while refreshing), a deck-kind selector ("Automatic: <detected>", Commander 100, Constructed 60, Limited 40), and a EUR/USD toggle that only affects display (`CurrencyToggle`; the choice is `useCurrency` in `currency.ts`, remembered in `localStorage` as `tapete.currency` and shared with the game list prices). When the deck has game lists there is one more selector, before the format one: «Whole deck» (the default every time the dialog opens) or one of the lists, which is passed to `deck_stats` as `list`; every tab is then about that list. If `deck_stats` fails, the error is shown with «Retry», which repeats the call (an `attempt` counter in the effect's dependencies) instead of forcing the dialog to be closed and opened again.

| Tab | File | Shows |
|---|---|---|
| Summary | `overview.tsx` | Figures (cards, lands vs recommended, average cost, mana value, price, bracket or opening-land odds), `setAside` notice, unknown-card list, copy/size problems, mana curve (by type or permanents vs spells), colours, tokens used |
| Bracket | `bracket/` | Only in Commander: the bracket with its reasons, cuts, combos, power and turns ([Commander Bracket and Combos](Commander-Bracket-and-Combos)) |
| Mana | `mana.tsx` | Pips vs land sources per colour, low-sources warning, colour-count distribution |
| Types | `types.tsx` | Types, rarity, creatures (average power/toughness, power histogram), subtypes, keywords, sets and date range |
| Functions | `roles.tsx` | Count per function with expandable card lists |
| Probabilities | `probabilities.tsx` | Opening-hand land distribution, land drops by turn, draw calculator (function or card, play/draw, turn) |
| Prices | `prices.tsx` | Total, average, most expensive, without price, by type, price buckets, card table sorted by total price or, pressing the column header, by bracket (`PriceList`, also the game lists' price breakdown). The bracket label («3+», `card-bracket.tsx`) opens a popover with why and the card's formats; in a deck that is not Commander the column is «Formats», with an icon. Upright on a phone the price of one copy goes under the total, so that the names fit |
| Legality | `legality.tsx` | Per-format legality with offenders, construction problems |

Shared pieces are in `parts.tsx` (`StatFigure`, `FilterBlock`, `FriendList`, `CardList`). Prices are formatted by `currencyFormat(lang, currency)` (`texts.ts`) and the release dates in `types.tsx` by `toLocaleDateString`, both with `localeOf(lang)` (`src/lib/languages.ts`), so they follow the interface language. `CardList` and the price table have a "select these cards in the deck" button: `selectInDeck(ids, text)` selects those copies in the preview, closes the dialog and announces it (this is why `CardCount`/`CardPrice` carry copy `ids`). `texts.ts` holds the display names and colours (`COLORS`, `TYPES`, `RARITIES`, `ROLES`, `DECK_KIND_NAMES`, `BRACKETS`, `currencyFormat`) and all strings go through `t()`; Rust returns keys, never prose. Screenshots: `docs/screenshots/en/stats-{summary,roles,odds,prices}.jpg`.

## Tests

- Core: `stats/mod.rs` tests (`counts_curve_colors_types_and_price`, `deck_odds`, `deck_kind_and_its_problems`, `karsten_lands`, `the_main_type`, `empty_deck_is_legal_nowhere`), `roles.rs` (`ramp`, `draw_removal_and_wipe`, `tutors_and_the_rest`, `cases_from_a_real_deck`, `every_pattern_compiles`, `unlimited_copies`), `probability.rs` (`the_hypergeometric`, `grows_with_views`, `more_cards_than_there_are`), `mana.rs` (`reads_the_symbols`); those of the bracket, in [Commander Bracket and Combos](Commander-Bracket-and-Combos).
- App: `commands/stats.rs` tests with a fake Scryfall (`requests_only_stale_cards_at_once`, `old_prices_and_old_cache_are_refetched`, `offline_counts_from_cache`, `over_75_cards_go_in_batches`, `a_priceless_printing_uses_the_english_price`, `tokens_custom_cards_and_gaps`, `marked_cards_do_not_count_for_deck`, `an_empty_deck_requests_nothing`, `a_list_counts_exactly_its_cards_marked_or_not`, `several_list_prices_ask_scryfall_once`, `priced_on_the_cheapest_printing_by_default`, `the_chosen_and_the_most_expensive_printing`, `without_a_price_on_any_printing_or_a_network_the_chosen_one`, `each_price_says_where_it_is_from`, `a_chosen_printing_without_a_price_takes_the_cheapest`, `from_the_queue_it_counts_with_what_there_is_and_says_what_is_coming`, `the_image_printing_price_is_shown_but_not_added`); `scryfall/price_basis.rs` (`the_query_fits_and_picks_the_printing`, `only_oracle_ids_go_into_a_query`, `foil_only_when_there_is_no_normal_price`, `collector_printings`); `scryfall/price_queue.rs` (`the_screen_currency_first_and_never_twice`, `a_search_is_one_printing_one_currency_and_at_most_18_cards`, `asked_again_with_priority_it_moves_up`, `waiting_ends_when_they_leave_the_queue`).
- Frontend: `src/features/stats/__tests__/texts.test.ts`.

## Where to start when extending

- New statistic: add the field to `DeckStats` (with `TS` derive), compute it in `stats()` with a test, run `pnpm bindings`, add the UI in the right tab and the strings (English source in `t()`, translations in `src/i18n/<code>/` of every language).
- New function category: add the key to `ROLES`, a pattern list to `SOURCES`/`Patterns`, a `pairs` entry in `roles()`, and an entry in `ROLES` of `texts.ts`.
- New data needed from Scryfall: add it to `StatInput`, fill it in `stat_input()`, and remember that cached cards lacking it must be refetched (see the `keywords.is_some()` freshness marker).

## See also

- [Commander Bracket and Combos](Commander-Bracket-and-Combos)
- [Scryfall Integration](Scryfall-Integration)
- [Deck Model](Deck-Model)
- [Deck Library](Deck-Library)
- [Game Table](Game-Table)
- [Export](Export)
- [Live Preview](Live-Preview)
- [Internationalization](Internationalization)
