# Búsqueda de cartas

[English](Card-Search) · **Español**

La pantalla **Buscar** (`src/features/search/`) consulta cualquier carta sin deck de por medio: un nombre o la sintaxis de Scryfall, filtros, resultados ordenados y una ficha. Añadir al deck es un botón al final, no el objetivo de la pantalla; por eso es una pantalla propia y no una variante del diálogo [Añadir carta](Añadir-carta-y-variantes).

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src-tauri/src/commands/search.rs` | `search_cards_page`, `search_card_details`, `search_card_rulings`; monta la consulta (`build_query`, `query_params`) y la ficha (`details_of`), con tests. |
| `src-tauri/src/scryfall/client.rs` | `Scryfall::search_page`, `Scryfall::rulings`. |
| `src/stores/search-store.ts` | `useSearch`: filtros, resultados, página y carta abierta. Es un store porque cambiar de pestaña desmonta la pantalla y lo buscado tiene que seguir ahí al volver. |
| `src/features/search/search-screen.tsx` | La pantalla: campo con sugerencias, filtros (panel lateral en escritorio, `MenuSheet` en lo demás), barra de orden y resultados. |
| `src/features/search/filters-panel.tsx` | Los controles de los filtros. |
| `src/features/search/card-details.tsx` | El diálogo de la ficha (`AdaptiveDialog`). |
| `src/features/search/mana-symbols.tsx` | Los símbolos de maná, pintados con CSS dentro del texto de reglas y los costes. |
| `src/features/search/query.ts` | La parte pura: filtros de fábrica, `hasCriteria`, `countFilters`, `filtersKey`, `splitSymbols`, con tests. |

Reutiliza `CardGrid` y `useSuggestions` de `features/variants/` y `fetchCard` para añadir una carta. El botón de escanear junto al campo («Identificar por foto») abre [Identificar por foto](Identificar-por-foto) en modo Buscar: el escáner en vivo en el móvil, el diálogo de fotos en el escritorio; cada carta reconocida abre esta ficha.

## Cómo se monta la consulta

La consulta se monta en Rust, como todo lo pesado. `CardFilters` lleva lo que ha pedido la pantalla:

```mermaid
flowchart LR
  P[CardFilters] --> C[build_query: el parámetro q]
  P --> X[query_params: order, dir, unique, include_multilingual]
  C --> S[/cards/search + page/]
  X --> S
  S --> R[CardPage: cards, total, hasMore]
```

- `text` va tal cual (puede ser sintaxis de Scryfall); con `exact`, elegido en las sugerencias, pasa a ser `!"nombre"`.
- Todos los demás valores pasan por `only_alphanumeric`, para que un filtro no pueda colar otra consulta.
- Colores: `c>=` (los incluye), `c=` (exactamente esos) o `id<=` (identidad dentro de ellos, para un comandante). Incolora con colores no tiene sentido, así que mandan los colores.
- `include_multilingual=true` es lo que hace que «rayo» encuentre el nombre impreso en español; sin filtro de idioma, los resultados siguen saliendo en inglés. Solo se quita con «todas las impresiones» y sin idioma, que listaría todas las impresiones en todos los idiomas.

Una consulta vacía devuelve una página vacía sin llamar a Scryfall. Una consulta sin coincidencias (un 404 de Scryfall) también es una página vacía, no un error.

## Comportamiento que conviene saber

- **Los filtros buscan solos, el texto no.** `filtersKey` son los filtros sin el texto: cuando cambia, se busca a los 350 ms (los filtros se suelen cambiar varios seguidos). El texto espera a Enter, al botón o a una sugerencia, para no hacer una petición por cada tecla. Volver a la pantalla no busca otra vez.
- **Páginas.** Scryfall da hasta 175 cartas por página. Un centinela al final de la rejilla (`useVisible`, con el viewport del `ScrollArea` como raíz) pide la siguiente; si falla, deja de pedir y enseña «Reintentar». Las páginas no se recuerdan en `search_cache`: el store ya las guarda.
- **Respuestas viejas.** `search-store.ts` numera cada petición y tira la respuesta de todas menos la última.
- **La ficha.** `details_of` da una entrada por cara: las partidas y las de aventura comparten una imagen y llevan el texto de cada cara; las de doble cara tienen una imagen por cara, y solo ellas llevan el botón de «la otra cara». El texto impreso manda sobre el Oracle, así que una carta en español se lee en español.
- **Precios.** Scryfall no da precio a las impresiones que no están en inglés, así que `search_card_details` pide la misma impresión en inglés; si falla, la ficha se abre igual, sin precio. Es la misma regla que en [Estadísticas](Estadísticas).
- **Impresiones.** `card_prints` con el idioma de la carta abierta; las filas de Cockatrice se quitan porque no tienen ficha. Si falla, la ficha sigue valiendo.
- **Aclaraciones.** Son de la carta, no de la impresión, así que se piden una vez por nombre de carta, no otra vez al cambiar de impresión. Scryfall solo las tiene en inglés, y el título lo dice.
- **Añadir.** `fetchCard` más `insertCards` al final del deck abierto, con un aviso: el deck no está en pantalla.

## Por dónde empezar para ampliarla

- Un filtro nuevo: un campo en `CardFilters` y su trozo en `build_query` (con test), luego el control en `filters-panel.tsx` y la cuenta en `countFilters`.
- Un dato nuevo en la ficha: un campo en `CardDetails`/`CardDetailsFace` (puede que `ScryCard` ya lo lea) y su línea en `card-details.tsx`.

## Véase también

- [Añadir carta y variantes](Añadir-carta-y-variantes)
- [Identificar por foto](Identificar-por-foto)
- [Explorador de sets](Explorador-de-sets)
- [Integración con Scryfall](Integración-con-Scryfall)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Móvil](Móvil)
- [Tutoriales](Tutoriales)
