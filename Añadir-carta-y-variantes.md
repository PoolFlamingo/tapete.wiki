# Añadir carta y variantes

[English](Add-Card-and-Variants) · **Español**

Los diálogos de `src/features/variants/` que meten una sola carta de Scryfall en el mazo («Añadir carta»), cambian la impresión de una carta que ya está en el mazo («Variante») y vinculan una carta con imagen propia a su carta real de Scryfall («Vincular con una carta», una a una o en bloque). Todos comparten una misma rejilla de resultados y una misma función de descarga, y hablan con Rust mediante `card_search`, `card_prints`, `card_fetch` y compañía.

Capturas: ![Añadir carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/add-card.jpg) ![Variantes](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/variants.jpg)

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src/features/variants/add-card-dialog.tsx` | `AddCardDialog`: búsqueda (nombre o sintaxis de Scryfall, autocompletado), elegir una impresión, copias, añadir |
| `src/features/variants/variant-dialog.tsx` | `VariantDialog`: todas las impresiones de una carta, reemplazar esta copia o todas las copias |
| `src/features/variants/card-grid.tsx` | `CardGrid`: la rejilla de miniaturas compartida (también la usan el [Explorador de sets](Explorador-de-sets) y el diálogo de fichas del [Panel de la lista del mazo](Panel-de-la-lista-del-mazo)) |
| `src/features/variants/filters.tsx` | `SearchFilters` (idioma + «Solo alta resolución»; las opciones de idioma son «cualquiera» más `SCRYFALL_LANGUAGES` de `src/lib/languages.ts`, con su nombre propio), `languageForRust` |
| `src/features/variants/fetch-card.ts` | `fetchCard`: resumen -> `DeckCard`, eligiendo el comando de Scryfall o el de la fuente externa |
| `src/features/variants/link.ts` | `link`, `unlink`, `customCardsByImage`, `isLinked` |
| `src/features/variants/link-dialog.tsx` | `LinkDialog`: vincular una carta propia (búsqueda u OCR) |
| `src/features/variants/batch-link.tsx` | `BatchLinkDialog`: vinculación en bloque con revisión |
| `src/features/variants/enlarge-cards.tsx` | `EnlargeCards`: comparación lado a lado de la imagen propia y la carta de Scryfall propuesta |
| `src/features/variants/__tests__/link.test.ts` | Vitest de `link.ts` |

Todos los diálogos se montan una sola vez en `src/App.tsx` y se abren a través del campo `dialog` de `useUi` (`src/stores/ui-store.ts`): `{ kind: "add"; at?: number; slot?: string; change?: string }`, `{ kind: "variant"; id }`, `{ kind: "link"; id }`, `{ kind: "batchLink"; ids?; selectionOnly? }`. Cada componente de diálogo solo renderiza su contenido mientras está abierto, así que su estado local (consulta, resultados, selección) se reinicia cada vez.

## Comandos de Rust usados

Todos en `src-tauri/src/commands/cards.rs` salvo que se indique otra cosa. Los argumentos van en camelCase en el lado de JS (`highresOnly`, `scryfallId`).

| Comando | Argumentos | Devuelve | Qué hace |
|---|---|---|---|
| `card_autocomplete` | `q` | `string[]` | Autocompletado de Scryfall. Devuelve `[]` sin llamar si `q.trim().len() < 2`. |
| `card_search` | `q`, `lang?`, `highresOnly` | `CardSummary[]` | Búsqueda de texto libre / sintaxis de Scryfall, limitada a 50. Añade las fichas de Cockatrice cuando `lang` está vacío o es `en` y no se pide solo alta resolución (`sources::search_cockatrice`, combinadas con `merge_externals`: después de los resultados de Scryfall, o antes si una ficha externa coincide exactamente con el nombre buscado y Scryfall no tiene ninguna con ese nombre). |
| `card_prints` | `name`, `lang?`, `highresOnly` | `CardSummary[]` | Todas las impresiones de un nombre exacto (`!"name"`, quitando las comillas del nombre), `unique=prints` con `include_multilingual`, hasta 175. Un fallo de Scryfall se traga (`unwrap_or_default`): una ficha que Scryfall no tiene no es un error. Añade las entradas de Cockatrice con la misma regla de idioma. |
| `card_fetch` | `scryfallId` | `DeckCard` | Descarga una impresión y la devuelve como carta del mazo (véase abajo). |
| `card_fetch_external` | `source` (`CardSourceKind`), `id` | `DeckCard` | Lo mismo para una carta de otra fuente: una carta propia con su imagen y el vínculo (`sources::cockatrice_card`). |
| `card_link` (`commands/identify.rs`) | `scryfallId` | `CardMeta` | Datos de la carta para vincular: de la caché local si está, si no de Scryfall (y se guardan en la caché para que las estadísticas funcionen sin conexión). |
| `card_link_external` (`commands/identify.rs`) | `source`, `id` | `CardMeta` | Lo mismo para una ficha externa (`NotFound` si el catálogo no la tiene). |
| `card_identify` (`commands/identify.rs`) | `blob`, `hint?`, `ocr` | `CardIdentify` | Propone cartas para una imagen propia (véase [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)). |
| `identify_batch` (`commands/identify.rs`) | `items[{blob, hint}]`, `ocr` | id de trabajo `u32` | Versión en bloque con los eventos `identify://progress` / `identify://done`. |

`CardSummary` (`commands/cards.rs`, exportado a `src/bindings/CardSummary.ts`) es la fila ligera que usan todas las rejillas: `id`, `name`, `printedName?`, `lang`, `set`, `setName`, `collectorNumber`, `thumb?`, `highres`, `imageStatus?`, `isDfc`, `typeLine?`, `source?`. `source` solo se rellena en las cartas de otra fuente; en ese caso `id` es el id de esa fuente.

### Miniaturas

`summarize(state, cards)` construye los resúmenes. Por cada carta toma la URL de imagen `normal` (o `small`) de la cara frontal, le calcula el SHA-256 (`url_fingerprint`) y registra `fingerprint -> url` en `AppState.thumbnails` (un mapa protegido por mutex que se vacía cuando supera las 5.000 entradas). La rejilla carga entonces `searchUrl(c.thumb)` = `tapimg://…/t/<fingerprint>`. El manejador del protocolo (`src-tauri/src/protocol.rs`, `Route::Thumbnail`) la sirve desde `app_cache_dir/renders/t/<fingerprint>.jpg` si existe; si no, busca la URL en `thumbnails`, la descarga (las URL de Scryfall con el cliente de Scryfall; cualquier otra URL solo mediante `sources::ExternalFetcher::download` y `sanitize_image`), la escribe en la caché y la devuelve. Motivo: la vista web nunca toca la red (regla del proyecto: toda la red es de Rust). Una huella que no está registrada (por ejemplo tras el reinicio de las 5.000 entradas) da 404 y la carta se muestra sin imagen hasta que se vuelva a buscar.

### Qué devuelve `card_fetch`

`fetch_card` (`commands/cards.rs`, genérica sobre `CardApi` para que los tests usen un Scryfall falso):

1. Obtiene la carta (`NotFound` con `card` = id si no existe) y la guarda en la caché de Scryfall (`cache::save`).
2. Descarga el PNG de la cara frontal (`c.print_url(0)`; si la carta no tiene PNG usa el JPEG grande: `ImageOrigin::ScryfallPng` frente a `ScryfallLarge`) y lo mete en el almacén de blobs (`state.blobs.put_bytes`).
3. Para una carta de doble cara (`c.is_dfc()`) descarga la cara 1 y establece `back = BackSpec::Dfc { image }`; en otro caso, `BackSpec::DeckDefault`.
4. Construye la `DeckCard`: `id` con un UUID nuevo; `source` = `CardSource::Token { scryfall_id }` si el layout es `token` o `double_faced_token`, si no `CardSource::Scryfall { scryfall_id }`; `edits` por defecto, `locked: false`, `meta` de `resolve::meta_of`, `design: None`, `mark: None`. Una carta sin imagen entra con `front: None` y no descarga nada.

El comando mantiene la marca de ocupado (`state.start_job()`), la misma que consulta `blob_gc` mediante `state.busy()`, de modo que el recolector de basura no se ejecuta en mitad de una descarga.

## Diálogo «Añadir carta»

Se abre desde cualquier celda vacía de la última hoja (`EmptyCell` en `src/features/preview/page-view.tsx`), desde los estados vacíos de `preview-pane.tsx` y desde una casilla en blanco: un clic izquierdo normal o el elemento «Añadir carta de Scryfall…» de su menú contextual (`addAtBlank` en `card-actions.ts`). Las celdas vacías y la barra añaden al final. Una casilla en blanco fija `at` (su posición) y `slot` (su id): al añadir se quita el hueco (`removeEntries`) y las cartas se insertan en su lugar, de modo que la carta nueva ocupa la casilla en vez de empujarla.

Comportamiento (`add-card-dialog.tsx`):

- Cuadro de búsqueda: 200 ms después de teclear (con al menos 2 caracteres) pide `card_autocomplete` y muestra hasta 8 sugerencias. Enter ejecuta `card_search` con la consulta tal cual (así funciona `t:dragon c:r`); al pulsar una sugerencia se ejecuta `card_prints` con el nombre exacto, de modo que la rejilla lista impresiones, no cartas distintas. `useSuggestions` (`variants/suggestions.ts`) también lo usa [Búsqueda de cartas](Búsqueda-de-cartas), igual que `CardGrid`.
- Filtros (`SearchFilters`): idioma (por defecto el idioma del mazo `useUi.lang`, pero `any` cuando el idioma del mazo es inglés, para que la primera búsqueda no quede restringida) y «Solo alta resolución». `languageForRust` convierte `"any"` en `null`.
- Resultados: `CardGrid`; un clic selecciona, doble clic selecciona y añade. Si llega exactamente un resultado, se autoselecciona. Un error `NotFound` se muestra como «Sin resultados.», cualquier otro error como toast.
- Pie: la impresión seleccionada, un número de «Copias» (1-99) y «Añadir». `add` llama a `fetchCard(c)` una sola vez; las copias posteriores a la primera son clones con un `newId()` nuevo (mismas imágenes, sin descarga extra). Se insertan con `useDeck.getState().setCards((cs) => insertCards(blankSlot ? removeEntries(cs, [blankSlot]) : cs, freshCards, en))` (un solo paso de deshacer) y anuncian «N × carta añadida».
- El diálogo se niega a cerrarse mientras añade (`busy={adding}`).
- «Identificar por foto» (el botón de escanear junto a «Buscar», no en el modo «Cambiar carta») cierra este diálogo y abre [Identificar por foto](Identificar-por-foto) en modo deck con los mismos `at` y `slot`: las cartas reconocidas entran en esa posición, o en lugar de la casilla en blanco, con sus copias.

### Modo «Cambiar carta»

El mismo diálogo abierto con `change` (el id de una carta del mazo) es «Cambiar carta»: el elemento «Cambiar carta…» del menú contextual (`slot-menu.tsx`, solo para una única carta seleccionada con `source.kind` `scryfall` o `token`, como «Cambiar variante»). Sustituye una carta por *otra distinta*, mientras que «Cambiar variante» solo cambia la impresión de la misma carta. Cambian el título y la descripción, desaparece el campo «Copias» y el pie lleva «Cambiar» (esta copia; es lo que hace también el doble clic) y, cuando el mazo tiene más copias de la misma carta (`scryfallIdOf` igual), «Cambiar todas las copias». `substitute` llama a `fetchCard(c)` y conserva de cada copia sustituida su `id`, `locked`, `mark` y un reverso propio (`back.kind === "custom"`); todo lo demás (retoques, diseño) era de la carta anterior y sale de la nueva. Una sola llamada a `setCards`, así que un solo Ctrl+Z lo revierte. Anuncia «Cambiada por {carta}».
## Diálogo de variantes («Variante»)

Se abre desde el menú contextual de la carta (`src/features/preview/slot-menu.tsx`), habilitado solo para una única carta seleccionada cuyo `source.kind` sea `scryfall` o `token`. Las imágenes propias y las cartas diseñadas no pueden cambiar de variante.

- Al abrirse (y cada vez que cambian el nombre, el idioma o la alta resolución) llama a `card_prints { name: card.meta.name, lang, highresOnly }`. El filtro de idioma empieza en el `meta.lang` de la propia carta (o `any`). Una bandera `isCurrent` descarta las respuestas obsoletas.
- A la derecha aparece una vista previa grande de la impresión elegida (`searchUrl(chosen.thumb)`), con el nombre del set, el número de coleccionista y el idioma.
- Dos acciones, cada una llamando a `fetchCard(chosen)` una sola vez:
  - **«Reemplazar solo esta»** reemplaza la carta con el mismo `id` que aquella para la que se abrió el diálogo.
  - **«Reemplazar las N copias»** (solo se muestra cuando `copies > 1`): reemplaza todas las cartas cuyo `meta.name` es igual al nombre. La coincidencia es por **nombre**, no por id de Scryfall, así que se reemplazan todas las copias de impresiones distintas de la misma carta.
- `replaceCard(previous, created)` conserva lo que pertenece a la casilla, no a la impresión: `id`, `locked`, `edits` (rotación, filtros, etc.) y un reverso propio (`back.kind === "custom"`); todo lo demás (imágenes, `meta`, `source`, reverso de doble cara) viene de la carta nueva.
- Se aplica con una única llamada a `setCards`, así que un solo Ctrl+Z lo revierte. Anuncia «Variante cambiada» o «Variante cambiada en todas las copias de X».

## Rejilla compartida (`CardGrid`)

Una rejilla CSS (`repeat(auto-fill, minmax(120px, 1fr))`, `p-1.5` para que los anillos no se corten) de botones `CardTile`. Reglas que implementa:

- Decisión: las miniaturas solo existen mientras la carta está cerca del viewport. Motivo: una búsqueda puede devolver 175 cartas y el proyecto solo monta imágenes de los elementos visibles. `CardTile` usa `useVisible(el)` de `src/features/preview/visibility`; el área de scroll que la contiene debe publicar su viewport mediante `ScrollRootContext.Provider` (los diálogos pasan `onViewportChange={setViewport}`). Sin el proveedor no se puede calcular la visibilidad.
- Insignias: código de idioma, `COCKATRICE` (cuando `source` está definida: una ficha que Scryfall no tiene) y `LOWRES` (cuando no es `highres` y no es externa).
- La selección es un `Set<string>` de ids que pertenece al padre; la rejilla solo notifica `onChoose(c, event)` y `onDouble(c)`.

## Vincular cartas propias con Scryfall

Vincular dice qué carta real es una imagen propia, sin cambiar la imagen: la carta recibe nombre, set, tipo y precios para las estadísticas y la información. Se guarda como `CardSource::Custom { scryfallId?, external? }` (`external` es `ExternalRef { source, id }` para una ficha que Scryfall no tiene). `CardMeta.imageLang` sigue siendo el idioma de la imagen en sí. Véase [Modelo del mazo](Modelo-del-mazo).

`link(id, destination, imageLanguage?)` (`link.ts`):

1. Llama a `card_link` (o `card_link_external`) para obtener el `CardMeta`.
2. Establece el nuevo `source` y `meta` en la carta **y en cada copia propia que tenga el mismo blob frontal** (`c.front?.blob === blob`), de modo que un vínculo se aplica a todas las copias de esa imagen. El meta sobrescribe `imageStatus: null`, `langFallback: false`, conserva el `highres` de la carta, y pone `imageLang` al idioma leído por OCR o mantiene el anterior.
3. Si Rust falla no cambia nada (el store solo se toca después del await).
4. `unlink` restablece `source` a `{ kind: "custom" }` para la carta y sus copias con la misma imagen. `customCardsByImage(ids?)` devuelve una carta propia por imagen (opcionalmente dentro de un conjunto de ids); `isLinked(c)` es verdadero para una carta propia con `scryfallId` o `external`.

`LinkDialog` (se abre desde el menú de la carta «Vincular con una carta…» / «Cambiar el vínculo…»; lo segundo si la carta está vinculada, a Scryfall o a una ficha de Cockatrice: `isLinked`, que también da a la casilla su insignia «CUSTOM ↔» en `lib/cards.ts::cardBadges`): el cuadro de búsqueda empieza con el nombre actual de la carta y ejecuta `card_identify` con `hint` y `ocr: false`; el botón «Detectar con OCR» lo ejecuta con `ocr: true`, lo que puede descargar primero los modelos de OCR, y muestra las líneas leídas más el idioma leído del pie. El mejor candidato queda preseleccionado; «Quitar el vínculo» llama a `unlink`.

`BatchLinkDialog`: fases `choose` -> `reading` -> `review` -> `applying`. Lanza `identify_batch` mediante `runJob("identify://progress", "identify://done", …)` con un `{ blob, hint: c.meta.name }` por cada imagen propia, recibe un resultado por imagen (`p.result: CardIdentify`, `confidence`: `exact` | `probable` | `none`) y muestra filas con la propuesta premarcada para las coincidencias exactas y probables. El usuario revisa, puede cambiar el candidato, comparar en `EnlargeCards`, y luego «Aplicar» ejecuta `link` secuencialmente para cada fila marcada (cancelable). Con una selección puede trabajar sobre la selección o sobre todo el mazo (`selectionOnly`, `ids` de `useUi`). Cancelar la lectura usa `job_cancel`.

## Modos de fallo

| Situación | Comportamiento |
|---|---|
| Scryfall inaccesible | Error `Network` -> toast; la rejilla muestra «Sin resultados.» con `results` vacío |
| Límite de peticiones de Scryfall | `RateLimited` tras los reintentos del cliente |
| `card_fetch` para un id que Scryfall no conoce | `NotFound` con el parámetro `card` |
| Carta sin imagen en Scryfall | Entra con `front: null` (la insignia MISSING / PLACEHOLDER viene de `meta.imageStatus`) |
| Huella de miniatura no registrada | 404 desde `tapimg://…/t/…`, casilla vacía |
| Sin resultados en una búsqueda de variantes | «No hay impresiones con esos filtros.» |

## Tests

- `src/features/variants/__tests__/link.test.ts`: vincular se aplica a las copias con la misma imagen, toma la información pero no el estado de la imagen, conserva la imagen y los edits, una carta propia sin imagen solo se vincula a sí misma, desvincular, revincular, un fallo de Rust deja el mazo sin cambios, `customCardsByImage`, `isLinked`.
- `src-tauri/src/commands/cards.rs` (`mod tests`): filtro de idioma, constructores de consultas de búsqueda e impresiones (comillas quitadas), registro de miniaturas y su tope de 5.000, `fetch_card` para una carta normal (PNG + reverso del mazo), respaldo al grande cuando no hay PNG, DFC (dos caras), las fichas entran como `CardSource::Token`, carta sin imagen, una carta desconocida es `NotFound`.

## Por dónde empezar para ampliarlo

- Un filtro de búsqueda nuevo: amplía `SearchFilters` y los constructores de consultas `search_query` / `printings_query` en `commands/cards.rs`, y luego pasa el argumento nuevo en `add-card-dialog.tsx` y `variant-dialog.tsx`.
- Una fuente externa de cartas nueva: añade una variante de `CardSourceKind` y trátala en `card_fetch_external`, `card_link_external` y `fetchCard` (véase [Fuentes externas](Fuentes-externas)).
- Cualquier cosa que deba mirar imágenes en la rejilla de un diálogo: reutiliza `CardGrid` y proporciona `ScrollRootContext`.

## Véase también

- [Panel de la lista del mazo](Panel-de-la-lista-del-mazo)
- [Explorador de sets](Explorador-de-sets)
- [Integración con Scryfall](Integración-con-Scryfall)
- [Fuentes externas](Fuentes-externas)
- [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)
- [Identificar por foto](Identificar-por-foto)
- [Diálogo Editar carta](Diálogo-Editar-carta)
- [Vista previa en vivo](Vista-previa-en-vivo)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
