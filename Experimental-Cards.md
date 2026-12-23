# Experimental Cards

**English** · [Español](Cartas-experimentales)

To try cards that are not out yet (a leak, a preview, one's own invention), which Scryfall does not have. A deck is marked as **experimental** in its properties, and then the person can say which card each unlinked image is (name, cost, type, rules text, power and toughness…), or create cards from nothing. From there that card counts in the statistics, can be designed as a proxy and is played at the table with its data.

## The mark and the data are two things

- **The mark** is `decks.experimental` (migration `0019_experimental_decks.sql`), apart from the deck like its format or its language: it does not touch `updated_at`, it is not undone with Ctrl+Z, it is copied when duplicating the deck and travels in the `.tapdeck` (`Library.experimental`, only applied to a deck that arrives new). `deck_experimental_set(decks, experimental)`, `deck_experimental_get(id)`. On screen: the properties dialog and the menu of the deck in the [Deck Library](Deck-Library), a flask next to the name, and `stores/experimental-store.ts` for the open deck.
- **The data** is `DeckCard.own_data` (`ownData`), a `CardData` like the one the designer uses. It is a field of the card and not part of its design, because an uploaded photo can stay as the image with no design at all.

The mark only opens the door to writing. Taking it off deletes nothing: the cards already written keep counting and can still be edited.

`DeckCard::own()` gives the data **only when the card is custom and linked to nothing**. A link always wins: what a real card is comes from Scryfall.

## The sheet

`features/own-card/own-card-dialog.tsx` (dialog `ownCard`). Everything is text (`OwnSheet` → `OwnFace`), and Rust understands it (`tapete_core::design::own_card`):

| What | How |
|---|---|
| Cost | `normalize_cost`: `1GWU` or `{1}{G}{W}{U}`; the mana value and the colors come from it. A hybrid is written in the order the cards print it (`{U/G}` → `{G/U}`), also in the rules text: Scryfall only has a drawing for that one |
| Type | Buttons with the English words (`type-line.ts`) and a field for the subtypes. A line pasted in any design language is turned into English (`language_types::english_type_line`), which is what the statistics and the table understand |
| Color | Only asked for without a cost (a token, a back face) |
| Power/toughness, loyalty, defense | Only the ones the type has |
| Layout | Normal, two faces, modal double-faced, adventure or split |
| Everything else | `build` deduces it: color identity, keywords, layout of a saga, a class or a token… |

`own_card_summary` says while writing what has been understood (mana value, color identity, keywords), so a mistake is seen before saving.

Three ways to fill it in, which can be mixed (`sheet.ts::fill`: what a reading does not find stays as it was):

1. **By hand.**
2. **Pasting the text** of a spoiler (`own_card_parse`): name with its cost, type, rules, power and toughness; two faces separated by a line.
3. **Reading the image** (`own_card_read_image`, the OCR of [Card Identification and OCR](Card-Identification-and-OCR)). The mana cost is never read: its symbols are drawings.

`own_card::from_lines` puts together what the OCR gives, which arrives in loose pieces and in any order (that is why `OcrLine` says where each one starts, `x`): pieces at the same height are a row, from left to right. The name is the longest piece of the first row (the cost symbols are read as a word like «OcO»); the type line is recognized without its dash and with the set symbol as a few loose letters at the end; the paragraphs of the rules text are told apart by the space between lines; and flavor text in quotes is left out (without quotes it cannot be told from a rule). The result is always reviewed by the person.

Saving (`own_card_write`) applies to the card and its copies: those with the same name or, the first time, with the same image. A photo is kept; a card without one gets its proxy painted. If it already had a design, the design follows the new data and keeps what was chosen by hand. A new name is also changed in the written list, because the section of a card (commander, companion) is known by it.

## Where the cards come from

- **From an image already in the deck**: right click › «Card data…».
- **From nothing** (`own_card_create`): in the list panel, in «Add card» and in the menu of a blank slot.
- **From the list**: in an experimental deck, `loadList` turns what Scryfall does not find in the main deck, the commander and the companion into proxies with only their name (`own_cards_from_list`), one per copy. The rest is noted as in any deck. They go in the order of the list. Decks loaded before being marked have a button for the names that were noted then (`deck_missing_names`).

🛑 **Loading the list again does not empty what was written**: a name that is not found but was already an experimental card of the deck goes on being that card, with its data, its design and its image (`proxiesForList`), even with the mark taken off.

The commands that paint a proxy make sure the mana symbols are downloaded first (`painting` in `commands/own_cards.rs`): otherwise, whoever had never opened the designer would get grey circles.

A card with only its name says «NO DATA» on its sheet; with a type, «EXPERIMENTAL». That badge goes under the title and not over it: the name is what tells which card it is.

A proxy made from nothing has no image but its design (`designIsItsImage`), so «Remove design» is not offered for it. Giving it an image replaces the design.

## In the rest of the app

- **[Statistics](Statistics)**: it counts with its data (curve, colors, types, roles). It has no price and none is invented, and it is left out of the legality of the formats; `DeckStats.unreleased` has the names, and the summary says so.
- **[Designer](Designer-UI)**: designed like any other card. Its copies are grouped by name, and the «Card» tab lets its data be edited.
- **[Game Table](Game-Table)**: only played if the game has «Allow experimental cards», **off by default**. The game list editor always offers them, and «Allow them», next to the start buttons, turns the option on.

## When they come out

«Are they out yet?» (`released-dialog.tsx`, `own_cards_released`) asks Scryfall for the exact names of the experimental cards: nothing is guessed. The ones it has can be:

- **linked keeping the image or the design** (`own_card_release`): the design gets the official data and the written data is removed;
- **changed for the official card**, like «Change card».

Linking one by hand («Link to a card…») does the same as the first.

## See also

- [Game Table](Game-Table)
- [Decklist Panel](Decklist-Panel)
- [Designer UI](Designer-UI)
- [Deck Model](Deck-Model)
