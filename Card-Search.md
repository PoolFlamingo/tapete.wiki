# Card Search

**English** · [Español](Búsqueda-de-cartas)

The **Search** screen (`src/features/search/`) looks up any card with no deck involved: a name or Scryfall syntax, filters, sorted results and a details page. Adding to the deck is one button at the end, not the point of the screen; that is why it is a screen of its own and not a variation of the [Add card](Add-Card-and-Variants) dialog.

## Files

| File | Responsibility |
|---|---|
| `src-tauri/src/commands/search.rs` | `search_cards_page`, `search_card_details`, `search_card_rulings`; builds the query (`build_query`, `query_params`) and the details (`details_of`), with tests. |
| `src-tauri/src/scryfall/client.rs` | `Scryfall::search_page`, `Scryfall::rulings`. |
| `src/stores/search-store.ts` | `useSearch`: filters, results, page, open card. A store because changing tab unmounts the screen and the search must still be there on return. |
| `src/features/search/search-screen.tsx` | The screen: field with suggestions, filters (side panel on desktop, `MenuSheet` otherwise), sort bar and results. |
| `src/features/search/filters-panel.tsx` | The filter controls. |
| `src/features/search/card-details.tsx` | The details dialog (`AdaptiveDialog`). |
| `src/features/search/mana-symbols.tsx` | Mana symbols drawn in CSS inside rules text and costs. |
| `src/features/search/query.ts` | The pure part: factory filters, `hasCriteria`, `countFilters`, `filtersKey`, `splitSymbols`, with tests. |

It reuses `CardGrid` and `useSuggestions` from `features/variants/` and `fetchCard` to add a card. The scan button next to the search field («Identify from a photo») opens [Identify From a Photo](Identify-From-a-Photo) in search mode: the live scanner on a phone, the photo dialog on desktop; each recognised card opens these details.

## Building the query

The query is built in Rust, as all heavy work is. `CardFilters` carries what the screen asked for:

```mermaid
flowchart LR
  P[CardFilters] --> C[build_query: the q parameter]
  P --> X[query_params: order, dir, unique, include_multilingual]
  C --> S[/cards/search + page/]
  X --> S
  S --> R[CardPage: cards, total, hasMore]
```

- `text` goes as written (it may be Scryfall syntax); with `exact`, chosen from the suggestions, it becomes `!"name"`.
- Every other value goes through `only_alphanumeric`, so a filter cannot smuggle in another query.
- Colours: `c>=` (includes), `c=` (exactly) or `id<=` (identity within them, for a commander). Colourless with colours is meaningless, so the colours win.
- `include_multilingual=true` is what makes "rayo" find the Spanish printed name; with no language filter results still come in English. It is dropped only for "all printings" with no language, which would list every printing in every language.

An empty query returns an empty page without calling Scryfall. A query with no matches (a 404 from Scryfall) is also an empty page, not an error.

## Behaviour worth knowing

- **Filters search by themselves, the text does not.** `filtersKey` is the filters without the text: when it changes, a search runs after 350 ms (filters are often changed several in a row). The text waits for Enter, the button or a suggestion, to avoid a request per keystroke. Returning to the screen does not search again.
- **Paging.** Scryfall gives up to 175 cards per page. A sentinel at the end of the grid (`useVisible`, with the `ScrollArea` viewport as root) asks for the next page; if that fails it stops asking and shows "Retry". Pages are not remembered in `search_cache`: the store already keeps them.
- **Stale answers.** `search-store.ts` numbers each request and drops the answer of any but the last.
- **Details.** `details_of` gives one entry per face: split and adventure cards share one image and carry each face's text; double-faced cards have an image per face, and only they get the "other face" button. Printed text wins over Oracle text, so a card in Spanish reads in Spanish.
- **Prices.** Scryfall gives no price to non-English printings, so `search_card_details` asks for the same printing in English; if that fails the details still open, without a price. This is the same rule as [Statistics](Statistics).
- **Printings.** `card_prints` with the language of the open card; Cockatrice rows are dropped because they have no details page. If it fails the details still work.
- **Rulings.** They belong to the card, not to the printing, so they are asked for once per card name, not again when switching printing. Scryfall has them only in English, and the heading says so.
- **Adding.** `fetchCard` plus `insertCards` at the end of the open deck, with a toast as feedback: the deck is not on screen.

## Where to start when extending

- A new filter: a field in `CardFilters` and its piece in `build_query` (with a test), then the control in `filters-panel.tsx` and the count in `countFilters`.
- A new detail: a field in `CardDetails`/`CardDetailsFace` (`ScryCard` may already read it) and its line in `card-details.tsx`.

## See also

- [Add Card and Variants](Add-Card-and-Variants)
- [Identify From a Photo](Identify-From-a-Photo)
- [Set Browser](Set-Browser)
- [Scryfall Integration](Scryfall-Integration)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Mobile](Mobile)
- [Tutorials](Tutorials)
