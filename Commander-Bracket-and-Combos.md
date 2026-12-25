# Commander Bracket and Combos

**English** · [Español](Bracket-y-combos-de-Commander)

The «Bracket» tab of the [Statistics](Statistics) says which official Commander bracket a deck is in, what decides it (its combos included), what would have to go to be in a lower one, how strong it plays and how fast it wins. The bracket comes only from the official rules; the power score and the turns are estimates of the app and never change it.

## Architecture

```mermaid
flowchart LR
    UI["BracketTab"] -->|"deck_stats(…, combos)"| ST["commands/stats.rs: with_combos"]
    ST --> LOOK["combos::look"]
    LOOK -->|"what is saved"| DB[("deck_combos")]
    LOOK -->|"what is missing"| Q["combos::queue (one at a time)"]
    Q -->|"POST /api/v1/combos"| SRV["Tapete server: lib/combos"]
    Q -.->|"if it does not answer"| SB["Commander Spellbook: estimate-bracket"]
    CS["Commander Spellbook's file"] -->|"every day at 00:00 UTC, or by hand"| SRV
    Q -->|"combos://updated"| UI
    ST --> CORE["tapete-core::stats::{bracket, combos}"]
    UI -->|"deck_bracket_report"| REP["tapete-core::stats::{goldfish, power}"]
```

| Path | What |
|---|---|
| `src-tauri/crates/tapete-core/src/stats/bracket.rs` | The limits of each bracket, the reasons and the cuts (`assess`); each card's own bracket (`card_bracket`) |
| `…/stats/combos.rs` | What a combo achieves and what it means for the bracket |
| `…/stats/goldfish.rs` | A thousand games without opponents in the way: on which turn it wins |
| `…/stats/power.rs` | The score, its margin and how sure it is |
| `src-tauri/src/combos/` | Asking (`client`), the background queue (`queue`) and what is known of a deck (`look`, `leaders`) |
| `src-tauri/src/store/combos.rs` | What is saved (migration 17) |
| `src/features/stats/bracket/` | The tab |

## Which combos count

The official rules bar «two-card combos» from brackets 1 to 3 without defining them, and say that it is the intended ones. So there are three weights (`ComboWeight`), worked out the same whoever gives the combos:

| Weight | When | What it does |
|---|---|---|
| `Counts` | Two cards, with no other need, and either Commander Spellbook's strongest tag (`R`) or a result that is enough by itself (`S`) and wins, loops or locks | The deck is bracket 4 at least |
| `Doubtful` | Any other of two cards (an endless loop that does nothing by itself, a partial lock, «a sacrifice outlet»…); one that asks for a given commander when the deck does not say who leads it; a clear one of the commander and **two** more cards | It is told, without raising the bracket |
| `Larger` | Three cards or more | Only shown: the rules say nothing of them |

- The speed of a combo does not matter: the official rules dropped it.
- The commander is one of the two cards. Commander Spellbook does not count it; here the commander with two more cards is only a warning.
- **«It isn't intended»** takes a clear combo out of the count. It is saved with the deck (`deck_dismissed_combos`, without touching `updated_at`), copied when duplicating it and carried in the `.tapdeck` (`library.dismissedCombos`). The text for the table still names it: the others have to know.
- A combo that denies lands en masse is marked, because only bracket 5 admits that; it counts as a combo, not as land denial, because the official definition is of cards.
- Commander Spellbook's own estimate of the deck is never used: the result has to be the same from both sources.

## Reasons and cuts

`Bracket.reasons` are all the rules that keep the deck out of the bracket below, not only the first. `Bracket.cuts` says, for each lower bracket, what has to go (`remove`) and what can be chosen (`choose`: any N of these). For the combos it is the smallest set of cards that breaks them all (exact up to 12 combos, one after another above that), preferring a card that another rule already wants out and never the commander if there is another way. A test checks on 200 random decks that doing what a cut says always leaves the promised bracket. The app never takes a card out by itself: it selects them in the deck.

## Where the combos come from

- **The Tapete server** (`POST /api/v1/combos`, in its `docs/api.md`) keeps Commander Spellbook's data and answers for every app. Commander Spellbook asks to copy its published file instead of going through its API, and to be credited with a link, which the tab and the web do. The server renews it every day at 00:00 UTC, or by hand from its panel. If more than 1 % of the reviewed combos (status `OK`) do not have the expected shape, it takes it that a field changed, keeps the earlier data and tries again every half hour. The others (the examples, `E`) are skipped before looking at their shape: they come half filled in and are never used, so they must not stop a renewal.
- **If it does not answer** (no connection, 404, 5xx, anything that is not the expected JSON), the app asks Commander Spellbook for that deck (`estimate-bracket`, which gives only the whole combos) and leaves the server alone for ten minutes. A 429 waits; a request that is wrong goes to neither. The library, which asks for every deck, never asks Commander Spellbook.
- 🛑 **What goes out** are the oracle ids of the cards and which ones lead the deck: never its name, nor the identity (the request is not signed and does not need Friends). «Look for combos online» (`combos.online`) turns it off; it is on by default because a bracket without combos misleads.
- **What is saved** (`deck_combos`) goes by the fingerprint of the cards and commanders, so equal decks share it. It is good until the next 00:00 UTC (a week for the library); meanwhile the old one counts. Without anything saved the tab says «Not checked: there may be some», never that there are none.
- **Nobody waits for the network**: `deck_stats` counts with what is saved, queues the rest and the dialog counts again with `combos://updated`. A deck that could not be asked for is left alone for five minutes; otherwise, counting again would queue it for ever. A failure in the background does not count for a screen: the library only asks our server, and a screen may also ask Commander Spellbook. So the statistics ask even if the library has just failed, and if they arrive while the library's question is under way and it fails, it is asked again for the screen (`queue.rs`, `failed` and `also_for_screen`).
- **Who leads the deck** (`combos::leaders`): the commanders of the game list being looked at; for the whole deck, those of its written list and, without any, those of its game lists if they all agree.

The bracket is the same in the tab, the Summary and the library because all three go through `with_combos`; the library's saved details are dropped for that deck (`DetailsCache::forget`) when its combos, its format, its game lists or what is not intended change.

## How fast it wins (`goldfish.rs`)

A thousand games of up to 15 turns. Seven cards, a free mulligan and then one card less, down to five, keeping two to five lands. Each turn it plays a land, ramp, what a combo needs, cards that draw or search, the commander and the creatures that hit hardest for their cost, and attacks with everything.

- It counts combat (40 life each), commander damage (21), poison (10) and the deck's winning combos. An endless loop that does not win by itself (infinite mana) is taken to win two turns later.
- Walls only hit with something that lets them (`by_toughness`: Arcades, High Alert).
- What it gives is the middle game and the best one out of twenty. The same cards always give the same numbers, in whatever order: the seed comes from their sorted names.
- It does not play locks, equipment or engines of several cards, and an unknown power (`*`) is 0; `unknownPower` and `unknownCards` say how many. That is why 🛑 it never decides the bracket.

## The power score (`power.rs`)

| Part | Weight |
|---|---|
| How fast it wins | 50 % |
| Interaction (share of the nonland cards) | 15 % |
| Ramp and fast mana | 10 % |
| Tutors | 10 % |
| Card draw | 10 % |
| Average cost | 5 % |

Each part is read from a table of points at the top of the file. They are the app's own figures, set with the decks of `tests/data/power.json` (EDHREC's averages for each bracket, preconstructed ones and the sample decks): preconstructed ones fall between 3.8 and 5.3, average ones between 3.6 and 6.3 and the competitive averages between 7.3 and 8.9. `tests/power.rs` fails if one moves more than 0.3; to look at them all, `cargo test -p tapete-core --release --test power -- --ignored --nocapture`.

- `playsLike`: the bracket of that score (3, 5, 7 and 9 are the borders). «Bracket 4 by the rules, plays like a 3» is the difference between the two.
- The margin grows with how much the games differ, with the cards it does not know and with the combos not checked.
- `confidence`: `low` without the combos or with more than 5 % of the cards without data; `borderline` if counting the doubtful combos would raise the bracket; `firm` otherwise.

## Where to start when extending

- **An official update of the brackets**: the limits (`limits` in `bracket.rs`), the rule of the combos, `BY_TURN` in `power.rs`, the names and texts (`BRACKETS`), and the lists and `FAST_MANA` ([Statistics](Statistics)).
- **Something the games do not follow**: a field in `Card` (`goldfish.rs`), read in `Card::read` and used in `cast` or `start_turn`, with its test; then look at the scores.

## Tests

- Core: `combos.rs` (with nine real combos), `bracket.rs`, `goldfish.rs`, `power.rs` and `tests/power.rs`.
- App: `combos/` (`client` against local servers, also that both sources say the same of a deck and that only identifiers go out; `queue`; `mod`), `store/combos.rs`, and `the_combos_count_the_same_everywhere` in `commands/stats.rs`.
- Frontend: `src/features/stats/bracket/__tests__/texts.test.ts`.

## See also

- [Statistics](Statistics)
- [Scryfall Integration](Scryfall-Integration)
- [Deck Library](Deck-Library)
- [Deck Package Format](Deck-Package-Format)
- [Friends and Messages](Friends-and-Messages)
