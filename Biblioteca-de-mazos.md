# Biblioteca de mazos

[English](Deck-Library) · **Español**

La Biblioteca es la pantalla que lista todos los mazos guardados en esta máquina y permite organizarlos: etiquetas, favoritos, notas, una carta de portada elegida, un idioma del mazo manual, búsqueda, filtros, ordenación, agrupación, una vista en cuadrícula y otra en lista, y acciones en bloque. Los datos baratos (nombres, recuentos, etiquetas) se leen directamente de SQLite; los «detalles» costosos de cada mazo (colores, clase de mazo, precio, idiomas, formatos legales) se calculan sin conexión en Rust a partir de los datos de Scryfall en caché y se guardan en memoria.

![Cuadrícula de la biblioteca](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/library.jpg)
![Lista de la biblioteca](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/library-list.jpg)

## La arquitectura de un vistazo

```mermaid
flowchart LR
    subgraph UI["src/features/library"]
        LS["library-screen.tsx LibraryScreen"]
        ST["store.ts useLibrary"]
        PF["preferences.ts useLibraryPrefs / useLibraryFilters"]
        OZ["organize.ts filterDecks / sortDecks / groupDecks"]
    end
    subgraph Cmds["commands/library.rs"]
        DL["deck_list"]
        DD["deck_details"]
        TG["tag_* / deck_tags_set / deck_pin / deck_notes_set / deck_lang_set / deck_cover_set"]
    end
    subgraph Core["Rust"]
        DK["store/decks.rs list, save, duplicate"]
        ET["store/tags.rs"]
        BI["library.rs details, DetailsCache"]
        SC["commands/stats.rs compute_offline"]
    end
    LS --> ST --> DL --> DK
    ST --> DD --> BI --> SC
    BI --> DK
    ST --> TG --> ET
    LS --> OZ
    LS --> PF
```

Decisión: filtrar, ordenar y agrupar ocurre en la vista web (funciones puras en `organize.ts`), no en Rust. Motivo: solo reordenan datos que la pantalla ya tiene (`DeckSummary` + `DeckDetails`), necesitan respuesta instantánea mientras se escribe y no realizan ningún cálculo pesado; la parte pesada (los detalles) está en Rust. Este es el único sitio donde la regla de «todo lo pesado en Rust» se cumple con el cálculo de los detalles, no con la lógica de la lista.

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src-tauri/src/library.rs` | `DeckDetails`, `details_of`, `details`, `DetailsCache` |
| `src-tauri/src/store/tags.rs` | Etiquetas, favoritos, notas, portada, idioma manual (`Tag`, `COLORS`, `LANGUAGES`, `create`, `update`, `set_icon`, `delete`, `tag_decks`, `of_deck`, `set_pinned`, `set_notes`, `set_language`, `set_cover`) |
| `src-tauri/src/store/decks.rs` | `DeckSummary`, `list`, `open`, `save`, `duplicate`, `delete`, `mark_opened`, `notes_of`, `language_of` |
| `src-tauri/src/store/migrations/0003_biblioteca.sql`, `0004_idioma_deck.sql` | Esquema de las funciones de la biblioteca |
| `src-tauri/src/commands/library.rs` | Los comandos de Tauri (abajo) |
| `src-tauri/src/package.rs` | Exportación/importación de `.tapdeck` con etiquetas, notas e idioma |
| `src/features/library/library-screen.tsx` | `LibraryScreen`: composición, selección, teclado, diálogos, barra de selección |
| `src/features/library/decks-area.tsx` | `useOrganized` (filtrar → ordenar → agrupar, grupos plegados) y `DecksArea` (chips de filtros activos, vistas con grupos, estados vacíos, totales del pie), compartidos por la Biblioteca y la pestaña Jugar |
| `src/features/library/tags-ui.tsx` | `useTagsUi`: estado y diálogos para crear, editar y borrar etiquetas, compartidos por las dos pantallas |
| `src/features/library/store.ts` | `useLibrary` (zustand): mazos, detalles, etiquetas y las acciones |
| `src/features/library/preferences.ts` | `useLibraryPrefs` / `usePlayPrefs` (preferencias de vista persistidas) y `useLibraryFilters` / `usePlayFilters` (sin persistir); `OrganizerContext` dice qué pareja usan las piezas compartidas |
| `src/features/library/organize.ts` | Lógica pura de filtrar/ordenar/agrupar/seleccionar |
| `src/features/library/toolbar.tsx` | Búsqueda, ordenación, agrupación, popover de filtros (`FilterPanel`), alternador de vista (recibe el `title` de la pantalla), chips de filtros activos (`ActiveFilters`) |
| `src/features/library/sidebar.tsx` | Barra lateral de etiquetas (`Sidebar`) |
| `src/features/library/grid-view.tsx`, `list-view.tsx` | Vistas de cuadrícula (`GridView`, `DeckTile`) y de tabla (`ListView`) |
| `src/features/library/deck-menu.tsx` | Menú de mazo compartido: `DeckMenuButton` (el botón «⋯» con su menú: un desplegable con ratón, una `MenuSheet` en el móvil) y `DeckContextMenu` (clic derecho) sobre un único componente `Items`; el de clic derecho se pinta con `ContextualContent`, que ignora el puntero 250 ms tras abrirse ([Vista previa en vivo](Vista-previa-en-vivo)) |
| `src/features/library/properties-dialog.tsx` | Diálogo de propiedades (nombre, etiquetas, notas, portada, resumen) |
| `src/features/library/tag-dialog.tsx` | Diálogo de crear / editar etiqueta |
| `src/features/library/parts.tsx` | Piezas pequeñas: chips de etiqueta, puntos de color, `LANGUAGES` (los nombres propios de `SCRYFALL_LANGUAGES` de `src/lib/languages.ts`, más «Phyrexiano» traducido para `ph`, que no es un idioma de la app), `DECK_KINDS`, `FORMATS`, `useDateFormat`, `useTimeAgo`, `useMoney` (fechas, tiempos relativos y precios con `localeOf(lang)`, el locale del idioma de la interfaz) |
| `src/features/library/layout.ts` | Cuentas puras de la disposición para móvil y tableta (`gridClasses`, `columnsThatFit`); con test en `__tests__/layout.test.ts` |
| `src/features/library/mobile-sidebar.ts` | `useMobileSidebar`: abre la hoja de etiquetas desde el botón de la barra (también lo usa la pestaña Jugar) |
| `src/features/library/open-deck-file.ts` | `useOpenDeckFile`: un `.tapdeck` abierto desde otra app en Android abre el diálogo de importar |
| `src/features/library/__tests__/organize.test.ts` | Tests de `organize.ts` |

## Modelo de datos

### SQLite (`src-tauri/src/store/migrations`)

La migración `0003_biblioteca.sql` añade a `decks`: `pinned INTEGER NOT NULL DEFAULT 0`, `notes TEXT NOT NULL DEFAULT ''`, `opened_at INTEGER`, `cover_card_id TEXT`, y dos tablas. La migración `0004_idioma_deck.sql` añade `decks.lang_override TEXT` (NULL = calculado a partir de las cartas), y `0012_clase_deck.sql` añade `decks.kind_override TEXT` (`commander`, `constructed` o `limited` elegido a mano; NULL = el que deduce `tapete_core::stats::deduce`), y `0019_experimental_decks.sql` añade `decks.experimental` (véase [Cartas experimentales](Cartas-experimentales)). Las migraciones se registran en `src-tauri/src/store/db.rs` (`(3, include_str!(...))`, `(4, ...)`); la conexión activa `PRAGMA foreign_keys = ON`, lo que hace que funcionen las cascadas de abajo.

```mermaid
erDiagram
    decks ||--o{ deck_tags : has
    tags ||--o{ deck_tags : labels
    decks {
        text id PK
        text name
        int updated_at
        int pinned
        text notes
        int opened_at
        text cover_card_id
        text lang_override
        text kind_override
        integer experimental
    }
    tags {
        text id PK
        text name "unique, NOCASE"
        text color
        text icon
        int created_at
    }
    deck_tags {
        text deck_id FK "ON DELETE CASCADE"
        text tag_id FK "ON DELETE CASCADE"
    }
```

`tags_name` es un índice único sobre `name COLLATE NOCASE`; `deck_tags_tag` indexa `tag_id`.

### Invariante: organizar nunca toca `updated_at`

Decisión: favorito, notas, portada, etiquetas e idioma manual son metadatos de la biblioteca, no del mazo. `tags::set_pinned/set_notes/set_cover/set_language` actualizan solo su propia columna, y `decks::save` hace upsert únicamente del nombre, el texto de la lista, los ajustes, el reverso por defecto, la versión del esquema y `updated_at` (su lista de `ON CONFLICT DO UPDATE` no nombra esas columnas). Motivo: `updated_at` gobierna la ordenación por «Modificado», la lógica del autoguardado y la clave de la caché de detalles; marcar un mazo como favorito no debe hacer que parezca editado ni invalidar sus detalles calculados. Lo fijan los tests de Rust `pin_notes_and_cover_keep_date` y `chosen_language_keeps_date_and_can_be_removed` en `store/tags.rs`. (Renombrar sí actualiza `updated_at`: `decks::rename`.)

### `DeckSummary` (`store/decks.rs`)

Lo devuelve `deck_list` (`decks::list`, ordenado por `updated_at DESC`). Campos: `id`, `name`, `cardCount`, `createdAt`, `updatedAt`, `openedAt?`, `thumbnail?` (hash de blob de la imagen de portada), `coverName?`, `coverCardId?`, `pinned`, `notes`, `langOverride?`, `tags` (ids de etiqueta). La portada es la carta elegida si sigue en el mazo y tiene imagen; si no, la primera carta con imagen (una sola consulta SQL con `COALESCE`, `json_extract(card_json, '$.meta.name')` para el nombre).

### `DeckDetails` (`library.rs`)

Lo devuelve `deck_details`. Campos y significado:

| Campo | Significado |
|---|---|
| `kind` (`DeckKind`) | `commander`, `constructed` o `limited`: el elegido a mano (`DeckSummary.kindOverride`, que `library::details` aplica después de la caché, porque no cambia `updated_at`) o, si no, el deducido por `tapete_core::stats::deduce`: menos de 50 cartas que no son fichas es limited; 90 o más con como mucho dos cartas repetidas que no son básicas (una más por cada 50 cartas) es Commander, sin tope por arriba, porque un deck de Commander con alternativas que se eligen con una lista para jugar pasa de 100 y sigue siendo singleton, a diferencia de un construido grande; en otro caso constructed |
| `colorIdentity` | Subconjunto de `W U B R G`, ordenado en orden WUBRG; vacío = incoloro |
| `deckSize`, `lands`, `tokens` | Copias contadas por las estadísticas (las fichas se excluyen de `deckSize`) |
| `unknown` | Copias sin datos de Scryfall (imágenes propias sin vincular, nada en la caché) |
| `averageCmc` | Valor de maná medio sin contar las tierras |
| `priceEur`, `priceUsd` | Total a partir de los precios en caché, con la impresión del `PriceBasis` elegido (la más barata por defecto; ver [Estadísticas](Estadísticas)); `null` cuando ninguna carta tiene ese precio |
| `designed`, `designedReady` | Cartas con un diseño del editor, y las que tienen estado `Ready` |
| `custom`, `customLinked` | Cartas con imagen propia, y las vinculadas a Scryfall |
| `dfc` | Copias de doble cara |
| `langs` | Idiomas por uso, el más usado primero (los empates, por orden alfabético) |
| `legalFormats` | Formatos en los que todas las cartas son legales |
| `bracket` | Bracket mínimo de Commander que permiten las cartas y sus combos guardados (2-5), si lo hay: el mismo que en las estadísticas ([Bracket y combos de Commander](Bracket-y-combos-de-Commander)) |
| `cardNames` | Nombres de carta únicos, para la búsqueda «mazos que contienen…» |

Cómo se calcula (`details_of(db, deck)`):

1. `commands::stats::compute_offline(db, &deck.cards, basis)` ejecuta el motor de estadísticas normal con una API `Offline`, de modo que lee solo la caché local de Scryfall y nunca toca la red. Las cartas marcadas como variante/opcional/banquillo se dejan fuera (`tapete_core::model::counted`), exactamente igual que en el diálogo de estadísticas; véase [Estadísticas](Estadísticas).
2. Una sola pasada por las cartas: se saltan las casillas en blanco; una carta diseñada cuenta para `designed` y su idioma es el `settings.design_lang` del mazo; en otro caso el idioma es `deck_card_language(c)`.
3. Decisión: para una carta con imagen propia (`CardSource::Custom`) el idioma es `meta.imageLang`, **no** `meta.lang`. Motivo: una carta vinculada a la impresión en inglés pero cuya imagen está en español haría que un mazo en español pareciera en inglés. Las cartas propias con idioma de imagen desconocido no cuentan (probado en `counts_custom_languages_and_caches`).

### Caché en memoria

`DetailsCache` (`AppState.details`, `src-tauri/src/state.rs`) asocia `id de mazo -> ((updated_at, basis, generation), DeckDetails)` tras un mutex. `details(db, cache, ids, basis)` lista los mazos (`decks::list`), filtra por `ids` (todos si está vacío) y, para cada mazo, reutiliza la entrada si su clave coincide con la actual; en caso contrario abre el mazo, calcula los detalles y los guarda. `generation` es `price_basis::generation()`, que sube cada vez que se guardan precios en otra impresión, así que elegir otra impresión o recibir esos precios recalcula los detalles.

**Precios en otra impresión, en segundo plano.** `deck_details` nunca toca la red, pero el precio de la impresión más barata (o más cara) tiene que venir de Scryfall. Por eso, tras cargar los detalles, el store llama a `deck_prices_warm(basis, currency)` (`library::warm_prices`): reúne los oracle ids de las cartas de todos los mazos (de la caché de Scryfall) y **encola** ([Estadísticas](Estadísticas), la cola en segundo plano) solo los que no tienen nada guardado para esa base, primero los de la moneda en pantalla, detrás de lo que pida cualquier pantalla; con `chosen`, solo las cartas cuya impresión no tiene precio. Los ya guardados se renuevan al calcular las estadísticas o los precios de las listas. Devuelve cuántas encoló; si alguna, el store sigue `prices://updated` (`followPrices` en `store.ts`) y vuelve a contar la biblioteca como mucho cada 5 s y una vez más cuando la cola se vacía.

Trampas conocidas:
- Los cambios en la caché de Scryfall que ocurren sin editar el mazo (por ejemplo, los precios de la impresión elegida actualizados por el diálogo de estadísticas) no invalidan una entrada; las cifras nuevas aparecen después de guardar el mazo la próxima vez o al reiniciar la app. Los precios en otra impresión sí la invalidan (la generación).
- La caché vive solo en memoria. La primera carga de la biblioteca tras arrancar calcula todos los mazos; las cargas posteriores son baratas.
- Las entradas de los mazos borrados nunca se eliminan (no hay código de eliminación en `library.rs`); es inofensivo porque las búsquedas son por id a partir de la lista viva.

## Comandos de Tauri (`src-tauri/src/commands/library.rs`)

| Comando | Argumentos | Devuelve | Notas |
|---|---|---|---|
| `deck_list` | ninguno | `DeckSummary[]` | |
| `deck_details` | `ids` (vacío = todos), `basis?` (`PriceBasis`, la más barata si no se da) | `DeckDetails[]` | asíncrono, sin conexión, memoizado |
| `deck_prices_warm` | `basis?`, `currency?` | `number` | Encola en segundo plano los precios en esa impresión de las cartas de la biblioteca que no tienen ninguno guardado; cuántas. Llegan con `prices://updated` |
| `deck_peek` | `id` | `Deck` | Abre un mazo para leerlo (selector de portada) **sin** establecer `opened_at` |
| `deck_open` | `id` | `Deck` | También llama a `decks::mark_opened` (`opened_at = now`) |
| `deck_create` | `name` | `Deck` | Mazo vacío con el reverso genérico |
| `deck_save`, `deck_rename`, `deck_delete` | | | |
| `deck_duplicate` | `id`, `name` | `Deck` | Ids de carta nuevos; copia etiquetas, notas, portada (reasignada al id de la carta nueva) e idioma manual, y las listas para jugar de la mesa de juego (con los ids de carta reasignados); **no** el favorito |
| `tag_list` | ninguno | `Tag[]` | Ordenado por nombre, sin distinguir mayúsculas |
| `tag_create` | `name`, `color` | `Tag` | Si ya existe una etiqueta con ese nombre (con cualquier capitalización), la devuelve sin cambios |
| `tag_update` | `id`, `name`, `color` | `Tag` | `InvalidInput` (`reason = "duplicate_tag"`) si otra etiqueta tiene el nombre; `NotFound` si el id es desconocido |
| `tag_icon_set` | `id`, `icon?` | | Pone o quita (`null`) el icono de la etiqueta, un id de Iconify; `InvalidInput` (`reason = "icon"`) si no es un id válido (`icons::valid_id`), `NotFound` si la etiqueta no existe. Aparte de `tag_update`, así renombrar nunca toca el icono |
| `tag_delete` | `id` | | La cascada la quita de los mazos; los mazos no se tocan |
| `deck_tags_set` | `decks`, `add`, `remove` | | Una transacción; `INSERT OR IGNORE` solo si existen tanto el mazo como la etiqueta |
| `deck_pin` | `decks`, `pinned` | | Favoritos (columna `pinned`) |
| `deck_notes_set` | `id`, `notes` | | Recortado por el final, limitado a 4000 caracteres; `NotFound` para un mazo desconocido |
| `deck_lang_set` | `decks`, `lang?` | | `None` lo borra; solo los códigos de `tags::LANGUAGES` (`es en fr de it pt ja ko ru zhs zht ph`), si no `InvalidInput` con `reason = "language"` |
| `deck_kind_set` | `decks`, `kind?` | | El formato elegido a mano (`DeckKind`); `None` vuelve al deducido. Como el idioma, no toca `updated_at` |
| `deck_kind_get` | `id` | `DeckKind?` | El formato elegido a mano, si lo hay (el diálogo de estadísticas parte de él) |
| `deck_cover_set` | `id`, `card?` | | `None` = la primera carta |
| `deck_export_package`, `deck_import_package` | | | `.tapdeck`, véase abajo |
| `blob_gc` | | `GcReport` | En el diálogo «Liberar espacio»: borra las imágenes que ningún mazo usa y de más de 24 h; falla con `Busy` mientras corre un trabajo (`state.busy()`) |
| `optimize_decks`, `optimize_estimate`, `optimize_start` | ids | `OptimizableDeck[]`, `OptimizeEstimate`, id del trabajo | La parte de optimizar del diálogo «Liberar espacio» (`free-space-dialog.tsx`); véase [Almacenamiento y blobs](Almacenamiento-y-blobs) |

Iconos de etiqueta (migración `0007_icono_etiqueta.sql`, `Tag.icon`): opcionales, cualquier icono de Iconify elegido con el selector de iconos (véase [Iconos](Iconos)), guardado como su id; los datos del icono los guarda Rust en `app_data_dir/icons/chosen.json` para que se vea sin red. En el store, `createTag(name, color, icon)` crea la etiqueta y luego llama a `tag_icon_set` si se eligió un icono (si la etiqueta ya existía, solo si el icono es otro), y `editTag(id, name, color, icon)` solo lo llama cuando se pasa `icon` (`undefined` lo deja como está).

Reglas de las etiquetas (`tags::clean`): al nombre se le colapsan los espacios en blanco y se corta a 40 caracteres; un nombre vacío es `InvalidInput` (`reason = "empty_tag"`); un color fuera de `COLORS` (`gray red orange amber green teal sky blue violet pink`) pasa silenciosamente a `gray`.

## Estado del frontend

### `useLibrary` (`store.ts`)

Contiene `decks` (null hasta cargar), `details` (registro por id), `tags`, `counting`. Acciones:

- `load()`: `saveNow()` (vuelca el autoguardado pendiente del mazo abierto para que la lista esté al día), luego `refresh()` (`deck_list` + `tag_list` en paralelo), luego `deck_details { ids: [], basis }` para todos los mazos, con `basis` de `usePriceBasis` (la elección compartida con las estadísticas, `features/stats/currency.ts`). `counting` es true mientras se calculan los detalles, así la lista aparece de inmediato y los colores/precios se rellenan después. Después, sin esperar, `deck_prices_warm` y, si encoló algo, otra vez los detalles según llegan los precios. Cambiar la base en cualquier sitio recarga la biblioteca si estaba cargada (un `usePriceBasis.subscribe` en `store.ts`).
- `refresh()`: solo la lista y las etiquetas.
- `tag_decks`, `createTag`, `editTag`, `removeTag`, `favorite`, `language`, `notes`, `cover`: llaman a Rust y luego a `refresh()` (los detalles **no** se recalculan, porque ninguna de estas acciones los cambia).

`LibraryScreen` llama a `load()` al montarse. Crear, duplicar, importar y borrar mazos llaman a `reload()` (un `load` completo). Como la llamada de detalles se hace una sola vez para todo, un mazo cuyos detalles aún no han llegado se trata en todas partes: nunca pasa un filtro que necesite detalles, va el último al ordenar por columnas de detalle y se agrupa bajo «Sin datos» / «Calculando…».

### Preferencias (`preferences.ts`)

`useLibraryPrefs` persiste en `localStorage` con la clave `tapete.biblioteca` (lecturas y escrituras envueltas en try/catch; lo que guardó la 4.1 con nombres y valores en español se lee y se reescribe en inglés, `src/lib/stored-prefs.ts`): `view` (`grid` | `list`), `sort`, `ascending`, `groupBy`, `size` (`s` | `m` | `l`), `sidebar` (barra lateral visible), `favoritesFirst` (por defecto true). `useLibraryFilters` guarda los filtros y **no** se persiste: cada visita empieza sin filtros. `ascendingByDefault(order)` elige la dirección natural (ascendente para nombre, colores, coste; descendente para el resto).

**Una barra, dos pantallas.** El selector de decks de la pestaña Jugar reutiliza la barra de herramientas de la Biblioteca, la barra lateral de etiquetas, los filtros, la ordenación, la agrupación y las vistas de cuadrícula y lista. Las piezas no nombran un store: leen la pareja de stores de `OrganizerContext` con `usePrefs`, `usePrefsSel` y `useFilters` (por defecto, los de la Biblioteca). `TableEntry` se envuelve en `PLAY_ORGANIZER`, cuyos stores (`usePlayPrefs`, clave `tapete.jugar`, y `usePlayFilters`) son aparte: cada pantalla recuerda su vista, orden y agrupación, y un filtro puesto en una no esconde decks en la otra. Los datos (`useLibrary`: decks, detalles, etiquetas) son los mismos. Las anclas del tutorial (`library-bar`…) salen de `useAnchor`, que no devuelve nada si el contexto no trae `anchor`, así que la pestaña Jugar no las repite. Borrar una etiqueta la quita de los filtros de las dos pantallas.

Lo que cambia en la pestaña Jugar es el contexto `DeckSelectionContext` que da: `checkboxes: false` esconde las casillas (la cuadrícula y la lista quitan la columna), `press` elige el deck, `onDoubleClick` empieza en solitario (solo si el clic cae sobre el deck ya elegido, no hay un trabajo en marcha y no falta una lista) y `isOpen` es el deck elegido (con el anillo). `DeckActionsContext` solo ofrece ahí Abrir (en la pestaña Deck), Propiedades y los submenús de etiquetas, idioma y favorito: en `Actions`, `rename`, `duplicate`, `exportDeck` y `remove` son opcionales y `deck-menu.tsx` esconde las entradas cuya acción falta.

## Filtrar, ordenar y agrupar (`organize.ts`)

Todas son funciones puras; la pantalla solo las llama dentro de `useMemo`.

**`filterDecks(decks, details, tags, filters)`**:
- Texto: las palabras se normalizan (`normalize`: NFD, se quitan los diacríticos, minúsculas) y **todas** deben aparecer en un pajar formado por el nombre, el nombre de la carta de portada, las notas, los nombres de las etiquetas y `cardNames`.
- Etiquetas: `allTags` elige entre «tiene todas» y «tiene alguna» para las etiquetas seleccionadas; `untaggedCount`; `favorites`.
- Los filtros del panel (colores, clase, formato, idioma, «con diseños», «con imágenes propias») requieren los detalles del mazo; sin ellos el mazo queda excluido.
- Los colores tienen tres modos (`ColorMatchMode`): `includes` (tiene todos los colores elegidos; con `C` exige además incoloro), `exact` (exactamente esos), `within` (no usa ningún color fuera de ellos: «se puede jugar con estos»).
- El idioma usa `deckLanguages(deck, details)`: gana el `langOverride` manual; si no, los `langs` calculados.

**`sortDecks(decks, details, order, ascending, favoritesFirst)`**: ordena por `modified`, `created`, `opened`, `name`, `cards`, `price` (EUR, si no USD), `cost` (null si el mazo no tiene cartas conocidas que no sean tierras), `colors` (`colorsKey`: primero los de menos colores, luego la posición en WUBRG). Los mazos que carecen del valor van los últimos sea cual sea la dirección; los empates recurren al nombre normalizado. Con `favoritesFirst`, los favoritos van primero sea cual sea la ordenación.

**`groupDecks(decks, details, tags, by)`** devuelve `Group[]` (`id`, `key: GroupKey`, `decks`). Agrupaciones: ninguna, etiqueta (un mazo con varias etiquetas aparece en **cada** grupo, y luego en «Sin etiqueta»), colores, clase (commander, constructed, limited) e idioma (el idioma manual no necesita detalles). Los grupos sin datos o sin idioma van los últimos. La pantalla convierte `GroupKey` en un título (`GroupTitle`) y deja plegar los grupos.

**Selección**: `updateSelection(current, visibleList, id, anchor, mode)` implementa Ctrl-alternar y Shift-rango sobre el orden en pantalla (`onScreen`, que excluye los grupos plegados); `count(decks)` da los recuentos que se muestran en la barra lateral.

## Comportamiento de la interfaz

- **Abrir un mazo**: pulsar una tarjeta/fila lo abre (`openDeck(id)` de `src/stores/deck-store.ts` guarda primero el mazo actual, llama a `deck_open`, guarda `last_deck_id` y luego `useUi.setView("deck")`). Con cualquier selección activa, un clic alterna la selección en su lugar (se abre desde el menú, o con doble clic en la vista de lista).
- **Selección y teclado** (un manejador de `keydown` en `window`, ignorado dentro de diálogos, menús y campos de texto): Ctrl+F enfoca la búsqueda, Ctrl+A selecciona todo lo visible, Esc borra el texto de búsqueda o la selección, Supr pide borrar la selección.
- **Menú compartido** (`deck-menu.tsx`): un único componente `Items` se renderiza contra tres conjuntos de primitivas (`DROPDOWN` para el desplegable `...`, `CONTEXTUAL` para el clic derecho, `SHEET` para la hoja del móvil, hecha con `SheetItem`, `SubSheet`, `SheetCheckbox`… de `components/menu-sheet.tsx`), así que todos los menús son idénticos. Las vistas usan `DeckMenuButton`, que elige el desplegable o, en el móvil, una hoja de abajo con el nombre del deck de título. Si el mazo pulsado forma parte de una selección múltiple, las acciones (favorito, etiquetas, idioma, formato, borrar) se aplican a todos los mazos seleccionados (`ids`); las acciones de un solo mazo (abrir, propiedades, listas para jugar, renombrar, duplicar, exportar `.tapdeck`) se ocultan cuando hay varios seleccionados. «Listas para jugar…» abre las listas del deck (`useGameLists.openManager`, el mismo editor que en la pestaña Jugar; véase [Mesa de juego](Mesa-de-juego)). El submenú «Formato» fija el formato del mazo cuando la deducción se equivoca («Automático (según las cartas)», Commander, Construido, Limitado); se guarda y manda en la biblioteca, en las estadísticas y en el formato de fábrica de Jugar. Las etiquetas son elementos con casilla que muestran un estado indeterminado cuando solo algunos de los mazos seleccionados tienen la etiqueta, y mantienen el menú abierto (`preventDefault`) para poder alternar varias. «Deck experimental», que se enciende y se apaga entre filas con icono, es un `ToggleItem` (`components/menu-toggle.tsx`; `SheetToggle` en la hoja): su icono va alineado con los demás, el check a la derecha y, encendida, la fila se resalta con el color primario. La fila de casilla con su hueco a la izquierda es solo para los menús en los que todas lo son (etiquetas, idioma, formato).
- **Barra lateral de etiquetas** (`sidebar.tsx`): «Todos los decks», «Favoritos», «Sin etiqueta» y cada etiqueta con su recuento (con su icono en el color de la etiqueta en vez del punto de color cuando tiene uno: `parts.tsx::TagDot` ocupa el mismo ancho, así las filas no se descolocan; igual en el menú del deck y en los chips); un clic filtra, Ctrl+clic elige varias; cada etiqueta tiene un menú para editar el color/nombre o borrarla. Crear un mazo nuevo con exactamente un filtro de etiqueta activo le da esa etiqueta al mazo.
- **«Nuevo deck» pide antes el nombre** (`NewDeckDialog` en `library-screen.tsx`, un `AdaptiveDialog` compacto): el campo empieza vacío, Intro o «Crear» lo crean (desactivado mientras el nombre esté en blanco) y solo entonces se llama a `deck_create` y se abre el mazo. Por qué: un mazo creado al momento nacía como «Deck sin título» y había que renombrarlo después; con su nombre desde el principio se encuentra mejor en la biblioteca. Los mazos que crea la app sola (el primero al arrancar, o el que sustituye al abierto cuando se borra) siguen llamándose «Deck sin título» sin preguntar.
- **Diálogo de etiqueta** (`tag-dialog.tsx`): un botón de icono (`IconPicker`, que se puede quitar) junto al campo del nombre, las muestras de color y una vista del chip en vivo; crear una etiqueta con un nombre que ya existe simplemente aplica la existente a los mazos seleccionados; renombrar sobre el nombre de otra etiqueta está bloqueado (`blocked`).
- **Diálogo de propiedades** (`properties-dialog.tsx`): nombre, etiquetas, notas y portada. Carga las cartas mediante `deck_peek` y ofrece una carta por cada imagen frontal distinta como opción de portada; al guardar solo llama a los comandos cuyo valor cambió (`deck_rename`, `deck_notes_set`, `deck_cover_set`; elegir la primera carta guarda `null`). También muestra el resumen construido a partir de `DeckDetails` (clase, colores, tierras, coste medio, precio estimado, idiomas, imágenes propias/vinculadas, diseñadas/listas, doble cara, fechas).
- **Pestaña de partidas** (`deck-games.tsx`, dentro del diálogo de propiedades): el historial de ese deck a partir de `deck_games` (fase H): partidas, victorias y porcentaje, y una fila por partida con el resultado («Victoria» o el puesto), los nombres de los *otros asientos* como rivales («En solitario» si no hay), rondas, duración y fecha; «Ver repetición» abre la repetición de esa partida (solo si tiene registro) y un botón borra la partida tras confirmar. Detalles en [Mesa de juego](Mesa-de-juego).
- **Cuadrícula** (`grid-view.tsx`): miniaturas de portada mediante `thumbnailUrl(d.thumbnail, COVER_WIDTH, …)` (parámetros de edición neutros, 244 o 488 px según el tamaño de la tarjeta) montadas solo cuando son visibles (`useVisible`, con el `ScrollRootContext` del `ScrollArea` principal).
- **Lista** (`list-view.tsx`): `COLUMNS` (nombre, colores, clase, cartas, coste medio, precio, idioma, propias, modificado, abierto). La celda «propias» enseña además el número de cartas diseñadas tras un icono de lápiz (`lucide:pencil`). `columnsThatFit(COLUMNS, width, o)` mide el ancho disponible con un `ResizeObserver` y descarta las columnas de menor prioridad (orden de `remove`) hasta que el resto caben. Pulsar la cabecera de una columna ordenable cambia la ordenación.
- **Pie** (`Footer`): recuento de mazos visibles («Mostrando a de b»), total de cartas y un precio total estimado (EUR si algún mazo lo tiene, si no USD).
- **Importar/exportar**: «Importar .tapdeck» (`deck_import_package`) y «Exportar .tapdeck» por mazo (`deck_export_package`; diálogos de ficheros mediante `src/lib/dialogs.ts`). Mientras se importa un paquete, el botón se desactiva con el icono girando (un paquete grande tarda y un segundo clic lo importaría dos veces), y el aviso de éxito (««{n}» importado») lleva una acción «Abrir» que abre el deck nuevo.
- **Sin ningún deck**: `DecksArea` enseña «No hay decks guardados» con la pista «Los decks se guardan solos mientras trabajas: pega una lista o añade cartas en la pestaña «Deck».» y un botón «Empezar un deck» que pasa a la vista Deck, para que una biblioteca vacía no sea un callejón sin salida (el mismo componente, y por tanto el mismo estado, sale en el selector de decks de «Jugar»).
- **Mazos de ejemplo** (`sample-decks.ts`, `sample-lists.ts`, `sample-actions.ts`, `sample-store.ts`, `sample-decks-dialog.tsx`): «Mazos de ejemplo…» en la barra de la biblioteca (y en el menú «⋯» del móvil) y en el estado vacío abre un diálogo con diez mazos de Commander ya hechos (id, comandante, colores, título y una línea de descripción, traducidos). «Añadir a mi biblioteca» ejecuta `addSampleDeck`: guarda antes el mazo abierto (`saveNow`), lee la lista en Rust (`parse_decklist`), la resuelve con `resolveDecklist` (Scryfall, con la caché), crea el mazo (`deck_create`) y lo guarda con las cartas (`deck_save`) **sin abrirlo**, y refresca la biblioteca; las cartas que Scryfall no pudo resolver se cuentan y se avisan (`missing`). Las listas (constantes `LIST_*`) son los mazos medios que publica EDHREC para cada comandante, comprobados contra `/cards/collection` de Scryfall al escribirlos; son texto plano en el código, así que regenerar una es editar su constante. Añadir el mismo mazo dos veces crea dos mazos (no se deduplica).
- **Borrar**: si se borra el mazo abierto, se crea y abre un mazo vacío nuevo.

## En el móvil y la tableta

La misma pantalla, reorganizada (`useFormFactor()`, véase [Móvil](Móvil)); el comportamiento de escritorio de arriba no cambia.

- **Cuadrícula.** En el móvil, dos columnas (una por debajo de 360 px de ancho) sea cual sea el tamaño de tarjeta; los botones de tamaño son para el escritorio. Con el teléfono en horizontal (600 px o más) son columnas automáticas de unos 170 px, para que no salgan dos portadas enormes que no caben de alto. Los demás formatos conservan las columnas automáticas (`gridClasses`). La vista de lista se queda con el nombre y las columnas marcadas `mobile` y, si ni así caben, solo el nombre (`columnsThatFit`); el botón «⋯» tiene una zona mayor para el dedo.
- **Barra de herramientas.** Arriba, la `TopBar` de siempre del móvil: el título «Biblioteca», la acción principal **Nuevo deck** y un «⋯» (`MenuButton`) con **Enviar / Recibir**, **Importar .tapdeck** y **Liberar espacio** (las filas de `menu` que `LibraryScreen` le pasa a `Toolbar`). Debajo, una fila con el campo de búsqueda y dos botones de icono: **Etiquetas** abre la barra lateral de etiquetas como hoja de abajo (`SidebarSheet`, una `MenuSheet`, `useMobileSidebar`) y **Filtros y orden** abre otra `MenuSheet` (`FiltersAndSortSheet`) con los mismos filtros, orden y agrupación que el desplegable de escritorio; una insignia cuenta los filtros activos. Por qué el «⋯»: con todas las acciones como iconos en una fila, la barra no cabía en un teléfono y la biblioteca se salía por el lado. En la lista de etiquetas, «Ctrl + clic para elegir varias.» pasa a «Toca varias para combinarlas.» y un toque en una etiqueta siempre suma a la combinación. De lado, las dos filas pasan a una (`inOneRow`), para dejar el alto a los decks.
- **Selección por pulsación larga, y la decisión de «un gesto por elemento».** Con el dedo, **mantener pulsado un deck lo elige** y entra en el modo de selección; desde ahí los toques suman o quitan decks (`enterSelection` → `enterSelection` en `organize.ts`) y abajo sale la barra de selección (apilada, con botones solo de icono). Al menú del deck se llega con el botón «⋯» y «Acciones», nunca con la pulsación larga. Por qué: el plan pedía poner la selección y el menú en la pulsación larga, pero un elemento no puede dar dos sentidos al mismo gesto; Radix abre un menú contextual a los 700 ms y nuestra selección, a los 500 ms, saltaría antes y dejaría el menú inalcanzable. En la pestaña Jugar, donde los decks no tienen casillas, la pulsación larga sigue abriendo el menú contextual (`DeckContextMenu` solo se desactiva con `selectsOnHold`). Si la decisión de producto va en el otro sentido, es un cambio pequeño en las dos vistas.
- **Enviar y recibir.** Un botón **Enviar / Recibir** (`TransferButton` en escritorio y tableta, una fila del «⋯» en el móvil) abre el diálogo para pasar decks entre aparatos, y el menú del deck (desplegable y contextual, para uno o varios decks elegidos) tiene **Compartir…**, que abre el mismo diálogo ya apuntando a esos decks ([Pasar decks](Pasar-decks)).
- **Importar.** «Importar .tapdeck» usa el selector de ficheros del sistema en Android. Un `.tapdeck` abierto desde otra app (Archivos, un mensaje) abre el diálogo de importar de Pasar decks, que pregunta cómo importarlo en vez de importar sin avisar.
- **Diálogos y menús** son `AdaptiveDialog` / `MenuSheet`; los objetivos táctiles miden 2,5 rem; las muestras de color de las etiquetas son mayores con el dedo.
- **Nombres de los decks.** Las tarjetas, la lista, el diálogo de propiedades y el título del menú del deck enseñan los nombres por `useDeckName()`: un deck que aún se llama «Deck sin título» en cualquier idioma se enseña en el de ahora, y «Duplicar» nombra la copia a partir de ese nombre enseñado ([Móvil](Móvil)).

## `.tapdeck` lleva etiquetas, notas e idioma

`src-tauri/src/package.rs` guarda en el manifiesto una estructura `Library { tags: [{name, color}], notes, language? }` (con `#[serde(default)]` en todo, de modo que los ficheros antiguos y las versiones antiguas de la app que ignoran el campo siguen funcionando), junto con el formato elegido a mano (`deckKind`), las listas para jugar (`gameLists`) y el linaje del mazo (`lineage`, `updatedAt`). Desde la versión 3 del paquete se escriben con nombres en inglés; los que escribía la 4.1 (`etiquetas`, `notas`, `idioma`, `clase`, `listas`, `linaje`, `actualizado`) se siguen leyendo. Al importar: las etiquetas se emparejan por nombre (sin distinguir mayúsculas, mediante `tags::create`, así que una etiqueta local existente conserva su propio color) o se crean, y luego se asocian con `tag_decks`; las notas se restauran si no están vacías; un idioma manual desconocido para esta compilación se ignora. No se transportan: favorito, portada, fecha de apertura. Probado por `tags_and_notes_travel` en `package.rs`. El formato completo, en [Formato del paquete de mazo](Formato-del-paquete-de-mazo).

## Modos de fallo

| Código / situación | Dónde |
|---|---|
| `InvalidInput` + `reason` `empty_tag` / `duplicate_tag` / `language` | `store/tags.rs`; la pantalla lo traduce mediante `message(e)` |
| `NotFound` con el parámetro `tag` o `deck` | `tag_update`, `deck_notes_set`, `deck_cover_set` |
| `Db` | cualquier fallo de SQLite |
| Detalles sin preparar | Se trata en la interfaz (véase Estado del frontend); sin error |
| Nombres de mazo duplicados al importar | El importador añade « (imported)» al nombre |

## Tests

- `src/features/library/__tests__/layout.test.ts`: las columnas de la cuadrícula del móvil y qué columnas de la lista caben.
- `src/features/library/__tests__/organize.test.ts`: `filterDecks` (texto sin distinguir acentos entre nombre/portada/notas/etiquetas/cartas, etiqueta alguna/todas, colores en los tres modos, clase, formato, idioma incluida la sobrescritura manual, diseños/propias), `sortDecks` (fechas, nombre, precio, valores ausentes al final, favoritos primero, colores), `groupDecks` (etiqueta, color, idioma, clase), `count`, `normalize`, `updateSelection`.
- Rust: `library.rs` (`counts_custom_languages_and_caches`), `store/tags.rs` (crear devuelve la existente, conflictos al renombrar, etiquetado en bloque y borrado en cascada, invariantes de fecha, idioma), `store/decks.rs` (`chosen_cover_and_what_a_copy_takes`, `duplicate_rename_and_delete`), `package.rs` (`tags_and_notes_travel`).

## Por dónde empezar para ampliarlo

- Un detalle nuevo (por ejemplo, una insignia nueva): añade el campo a `DeckDetails` en `library.rs`, rellénalo en `details_of`, ejecuta `pnpm bindings`, úsalo en `organize.ts` / `list-view.tsx` y añade un test.
- Un metadato nuevo por mazo (como las notas): añade una columna en una migración nueva (el siguiente número en `store/db.rs`), una función en `store/tags.rs` que **no** toque `updated_at`, un comando en `commands/library.rs` registrado en `src-tauri/src/lib.rs`, una acción en `store.ts`, y decide si `duplicate` y `.tapdeck` deben llevarlo.
- Un filtro nuevo: añádelo a `Filters` y `EMPTY_FILTERS`, a `filterDecks`, a `panelFilterCount` y al popover de `toolbar.tsx`.

## Véase también

- [Formato del paquete de mazo](Formato-del-paquete-de-mazo)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
- [Modelo del mazo](Modelo-del-mazo)
- [Estadísticas](Estadísticas)
- [Stores de estado](Stores-de-estado)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Arquitectura del frontend](Arquitectura-del-frontend)
- [Móvil](Móvil)
- [Pasar decks](Pasar-decks)
- [Iconos](Iconos)
