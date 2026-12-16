# Estadísticas

[English](Statistics) · **Español**

Las estadísticas del mazo (curva de maná, colores, tipos, funciones, probabilidades de robo, precios, legalidad por formato, problemas de construcción, estimación del bracket de Commander) se calculan por completo en Rust. El diálogo solo pinta un valor `DeckStats`. El core es puro recuento sobre una lista de `StatInput`; la capa de la app reúne los datos de Scryfall (primero la caché, la red para lo que falte o esté caducado) y se los pasa.

Código fuente: `src-tauri/crates/tapete-core/src/stats/` (`mod.rs`, `roles.rs`, `mana.rs`, `probability.rs`), `src-tauri/src/commands/stats.rs`, `src/features/stats/` y la regla `counted` en `src-tauri/crates/tapete-core/src/model.rs`.

![Resumen de estadísticas](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/stats-summary.jpg)

## Arquitectura

```mermaid
flowchart LR
    UI["StatsDialog (8 pestañas)"] -->|"llama a deck_stats(cards, kind, list, prices, combos)"| CMD["commands/stats.rs: compute / compute_list"]
    CMD --> CU["deck entero: model::counted(cards); una lista: in_list(cards, list)"]
    CU --> CACHE["caché de Scryfall (SQLite)"]
    CACHE -->|"falta / sin texto de reglas / «Actualizar precios»"| NET["/cards/collection, 75 por lote"]
    CMD -->|"impresión más barata / más cara"| PB["scryfall_price_basis; /cards/search prefer:eur-low…, 18 por búsqueda"]
    CMD --> IN["Vec<StatInput>"]
    IN --> CORE["tapete_core::stats::stats()"]
    CORE --> DS["DeckStats"]
    DS --> UI
    LIB["library.rs details_of"] -->|"compute_offline (solo caché)"| CMD
```

Regla de frontera (Decisión): el core (`tapete-core`) no tiene Tauri, ni red, ni base de datos. `stats()` es una función pura `(&[StatInput], Option<DeckKind>) -> DeckStats`, lo que la hace trivial de probar. Todo lo impuro (lecturas de caché, HTTP, precio alternativo) está en `commands/stats.rs`.

## La regla `counted` y `setAside`

`model::counted(cards) -> (Vec<&DeckCard>, SetAside)` decide qué copias físicas cuentan para el tamaño del mazo, los límites de copias, las estadísticas y la lista exportada del mazo. Las marcas salen de `DeckCard.mark` (`CardMarker::{Variant, Optional, Sideboard}`; se ponen en el menú de la vista previa, véase [Vista previa en vivo](Vista-previa-en-vivo)). Todas las cartas marcadas se imprimen igualmente; la marca solo cambia lo que se cuenta.

| Marca | ¿Cuenta? |
|---|---|
| ninguna | sí |
| `Optional` (opcional) | no (`optional_ones`) |
| `Sideboard` (banquillo) | no (`sideboard`) |
| `Variant` (variante de diseño) | Si existe sin marca una copia de la misma carta (nombre sin distinguir mayúsculas y recortado): no cuenta ninguna de las variantes. Si todas las copias de ese nombre son variantes: cuenta exactamente una (la primera). El resto va a `variants`. |

`SetAside { variants, optional_ones, sideboard }` (+ `total()`) se devuelve y `compute` lo copia en `DeckStats.setAside` (`s.set_aside = set_aside`), porque el propio `stats()` solo ve la entrada ya filtrada y deja `set_aside` en su valor por defecto. La pestaña de resumen muestra un aviso cuando `setAside` no es cero. El mismo `counted` lo usa `tapete_core::decklist::export_list` para que la lista exportada coincida con las estadísticas ([Exportación](Exportación)). Test: `marked_cards_do_not_count` en `model.rs` y `marked_cards_do_not_count_for_deck` en `commands/stats.rs`.

## Reunir los datos (`src-tauri/src/commands/stats.rs`)

Puntos de entrada:

- `deck_stats(cards: Vec<DeckCard>, kind: Option<DeckKind>, list: Option<GameList>, prices: Option<PriceOptions>) -> AppResult<DeckStats>` (comando de Tauri asíncrono; usa el cliente real de Scryfall). Sin `list`, `compute`; con ella, `compute_list` (ver [Una lista para jugar](#una-lista-para-jugar)). `PriceOptions { basis, currency, refresh }`: la impresión de la que salen los precios (ver [Con qué impresión se calcula el precio](#con-qué-impresión-se-calcula-el-precio); la más barata por defecto), la moneda en pantalla (se pide primero) y «Actualizar precios».
- `deck_list_prices(deck: String, lists: Vec<GameList>, prices: Option<PriceOptions>) -> AppResult<Vec<ListPrices>>`: el precio de cada lista sobre el deck guardado, en el mismo orden (filas de las listas y su editor).
- `compute_offline(db, cards, basis)` (visible en el crate): el mismo cálculo con `Offline`, un `CardApi` cuyas llamadas fallan todas con `Network`, de modo que solo se usa la caché. La biblioteca de mazos (`details_of` de `library.rs`) lo usa para calcular colores, precio, etc. sin red y deprisa ([Biblioteca de mazos](Biblioteca-de-mazos)).
- `compute(db, api, cards, kind, basis)` es genérica sobre `CardApi` para que los tests inyecten un Scryfall falso.

`compute` y `compute_list` comparten dos fases: `card_data(db, api, cards, basis)` reúne los datos de Scryfall, los precios en inglés y los precios en la impresión del `PriceBasis` (pasos 2 a 6) y `count(cards, data, kind, set_aside)` monta la entrada y llama al core (pasos 7 y 8). Pasos:

1. `counted(cards)` (una lista usa `in_list`).
2. Para cada carta contada que enlaza con una carta de Scryfall (`scryfall_id_of`: las fuentes `Scryfall` y `Token`, y `Custom` con un `scryfallId`; las cartas en blanco y las propias sin vincular no lo tienen), la busca en la caché (`scryfall::cache::read`). Una carta cacheada se usa sea cual sea su antigüedad; solo se vuelve a pedir si `keywords.is_none()` (una señal de que la entrada se guardó antes de que la app conservara el texto de reglas) o con `refresh`. Los ids ausentes van a una lista de peticiones.
3. Pide la lista por `/cards/collection` en lotes de 75 (`PER_BATCH`), guardando los resultados de vuelta en la caché. Ante cualquier error (sin conexión) el bucle se detiene con un log de aviso y las estadísticas se calculan con lo que tiene la caché: el diálogo nunca falla por culpa de la red.
4. **Precio alternativo inglés.** Scryfall no da precios a las impresiones que no están en inglés. Para cada carta que no esté en inglés y no tenga ni EUR ni USD (los precios foil cuentan, véase más abajo) y tenga un set conocido, busca la impresión inglesa con el mismo set y número de coleccionista (`cache::read_printing(set, number, "en")`, de cualquier antigüedad; si no, o con `refresh`, se pide por `Identifier::SetNumber`). Entonces `stat_input()` usa los precios de la impresión inglesa solo cuando la propia carta no tiene ninguno (test `own_price_wins_over_english`).
5. Elección del precio (`price_basis::price_pair()`): `eur` y si no `eur_foil`, `usd` y si no `usd_foil` (algunas impresiones existen solo en foil).
6. **Precios en otra impresión** (por el `oracle_id` de las cartas, a través de la cola; véase la sección siguiente). Para cada moneda por separado, `price_for()` usa ese precio cuando lo hay y, si no, la impresión del deck (`chosen_price()`, pasos 4 y 5), y anota de dónde sale (`PriceFrom`). Una imagen propia vinculada con `imagePrinting` recibe además `image_price()`, que se enseña pero no se suma.
7. Construye un `StatInput` por cada carta contada que no sea en blanco: a partir de la carta de Scryfall (`stat_input()`: colores de la carta o de su primera cara, `full_text()` como texto de reglas, `cost()` como coste de maná de la cara frontal, poder/resistencia con la primera cara como alternativa, `game_changer`, legalidades...). Fichas: la fuente `Token`, o una carta vinculada cuya línea de tipo empieza por `Token`, o una carta propia de una fuente externa con una línea de tipo de ficha. Las cartas sin datos de Scryfall se convierten en un `StatInput` vacío con solo `id`, `name` e `is_token`: se cuentan como «desconocidas».
8. `stats(&stat_input, kind)`; después se rellena `set_aside`.

## Con qué impresión se calcula el precio

La impresión que tiene un deck a menudo no es la que alguien compraría: una lista resuelta por nombre recibe la impresión por defecto de Scryfall, que puede ser una promo o una impresión que solo existe en foil. Un caso real: Talon, Gates of Madara en su impresión de `m3c`, solo foil, no tiene precio normal en euros, así que contaba el precio foil (87 €), cuando su impresión más barata cuesta unos 16 €. Por eso **por defecto cada carta se valora con su impresión jugable más barata**, y la persona puede elegir en su lugar la impresión del deck o la más cara. Lo que cuesta **jugar** la carta manda siempre en los totales; lo que vale una impresión por su estética solo se enseña.

🛑 **Un precio ya obtenido nunca se vuelve a pedir solo**, por antiguo que sea: a Scryfall solo va lo que falta (una carta nueva, una carta que cambió de impresión, y por tanto de id de Scryfall). Todo se vuelve a pedir solo cuando la persona pulsa «Actualizar precios» (`PriceOptions.refresh`), junto al selector de impresión de `PriceList` (la pestaña Precios y el desglose de precios de las listas). Por qué: cada renovación automática era una ráfaga de peticiones contra el límite de Scryfall, por unas cifras que apenas cambian de un día a otro. En su lugar, `Prices.asOf` (el `fetched_at` más antiguo de los precios contados) se enseña como «Precios del <fecha>», para que la persona sepa cuándo merece la pena actualizar. La biblioteca tampoco los vuelve a pedir nunca (`deck_prices_warm` solo encola lo que falta).

`PriceBasis` (`src-tauri/src/scryfall/price_basis.rs`, exportado a TS): `cheapest` (el de fábrica), `chosen`, `highest`.

- **Una búsqueda para muchas cartas.** Scryfall elige la impresión él mismo: `/cards/search` con `unique=cards` y `prefer:eur-low` (`usd-low`, `eur-high`, `usd-high`) devuelve una carta por nombre en esa impresión. Las cartas van por oracle id, `(oracleid:a or oracleid:b …)`, 18 por búsqueda (`PER_SEARCH`): Scryfall rechaza una consulta de más de unos 1000 caracteres, con un error engañoso de «paréntesis sin cerrar».
- **Solo impresiones jugables** (`PLAYABLE`, en todas las búsquedas): `game:paper -st:memorabilia -border:gold`, así la Collectors' Edition y las barajas de campeonato con borde dorado, que no se pueden jugar, nunca cuentan como «la más barata». Con `include:extras`, para que también se valoren las fichas.
- **Cada moneda por su lado.** La impresión más barata en euros no tiene por qué ser la más barata en dólares, así que cada moneda es su propia búsqueda y su propia fila: el precio en euros sale de la impresión `eur-*` y el de dólares de la `usd-*`. Sin precio normal, el foil (`price_in`).
- **La impresión elegida nunca cuenta como 0.** Con `chosen`, una carta cuya impresión no tiene precio en una moneda toma el de su impresión jugable más barata (`PriceWhy::ChosenHasNone`) en vez de quedarse fuera del total. Antes, «elegida» podía parecer más barata que «más barata» solo porque se saltaba las cartas sin precio (dos tierras duales, unos 300 €).
- **Cada precio dice de dónde sale.** `StatInput.eur_from`/`usd_from` y `CardPrice.eurFrom`/`usdFrom` son un `PriceFrom { set, why, foil, collector }`: el código del set de la impresión; `why` (`chosen`, `english`, `cheapest`, `highest`, `chosenHasNone`); `foil` (solo precio foil); `collector` (`is_collector`: sin borde, showcase, arte extendido, invertido, etched, cristal roto, cualquier promo o `promo_types` como numerada, arte completo que no sea básica). Su precio se debe a su estética y escasez, no a lo que hace en partida, y por eso se marca (en pantalla solo donde el precio no es ya el más bajo: la impresión jugable más barata a veces es una sin borde, y su precio no está inflado por su estética).
- **La impresión de la imagen, aparte.** Una imagen propia vinculada cuyo pie nombraba una impresión la guarda en `CardMeta.imagePrinting` ([Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)). Su precio llega como `CardPrice.imagePrice { set, eur, usd, collector }` y **nunca se suma**: es el precio de la estética o del coleccionismo de la imagen.
- **Caché.** Lo que vuelve se guarda en `scryfall_price_basis` (migración 16: `oracle_id`, `pick`, `currency`, `price`, `set_code`, `foil`, `collector`, `fetched_at`; ver [Almacenamiento y blobs](Almacenamiento-y-blobs)) y, como todo precio, nunca se vuelve a pedir solo. Una carta a la que ninguna impresión da precio se guarda con `price` `NULL` para no volver a pedirla tampoco.
- **Respaldo.** Sin nada guardado todavía, sin red o con una carta sin `oracle_id`, se usa la impresión del deck como antes (y `PriceFrom` lo dice).
- **Generación.** Cada guardado sube `price_basis::generation()`, parte de la clave de la caché de detalles de la biblioteca ([Biblioteca de mazos](Biblioteca-de-mazos)).

### La cola en segundo plano (`scryfall/price_queue.rs`)

Ninguna pantalla pide estos precios a Scryfall por su cuenta: `deck_stats`, `deck_list_prices` y `deck_prices_warm` ponen las cartas que necesitan (`Key` = impresión, moneda, oracle id) en `AppState.prices`, una `PriceQueue`, y **un único trabajador** las pide, una búsqueda cada vez con una pausa de 1,2 s (`PAUSE`) además del espaciado del propio cliente ([Integración con Scryfall](Integración-con-Scryfall)). Por qué: valorar una biblioteca entera son muchas búsquedas seguidas, y a 3–5 por segundo Scryfall respondió 429 y bloqueó la app un minuto.

- **Prioridad.** La moneda en pantalla (`deck_stats(…, currency)`) va a la cola `high`; la otra moneda y el precalentado de la biblioteca van a `low`. Una carta pedida otra vez con más prioridad sube; una carta ya en cola nunca se encola dos veces.
- **Sigue aunque se cierre el diálogo**; cada búsqueda guardada se anuncia con `prices://updated { pending }`. `deck_stats` espera hasta 4 s (`WAIT_FOR_PRICES`) a las cartas de prioridad alta que encoló él mismo y luego cuenta con lo que hay; `Prices.pending` dice cuántas copias faltan (`StatInput.price_pending`). La pantalla (`usePricesArriving`, `features/stats/use-prices-arriving.ts`) vuelve a contar según llegan, como mucho cada 1,5 s y una vez más cuando la cola se vacía; volver a contar no pide nada a Scryfall, porque las cartas ya están en la cola.
- **429.** El cliente ya ha dejado de llamar a esos endpoints durante un minuto; el trabajador devuelve la búsqueda al principio y espera 65 s (`AFTER_LIMIT`).
- **Sin red.** Se vacía la cola; se vuelve a llenar la próxima vez que se enseñen precios.
- Los tests usan `Fetch::Now` (búsquedas en el momento con un Scryfall falso) y la biblioteca `Fetch::Saved` (solo lo guardado); la app, `Fetch::Queue`.

En pantalla la elección es `usePriceBasis` (`features/stats/currency.ts`, recordada en `localStorage` como `tapete.priceBasis`), una sola para las estadísticas, los precios de las listas para jugar y la biblioteca, y se elige con `PriceBasisSelect` encima de las cifras de `PriceList`. Cada fila enseña su origen con `PriceOrigin` (`price-origin.tsx`): el código del set y marcas con su explicación (`TapHelp`) para impresión inglesa, «Tu impresión no tiene precio», solo foil, impresión de coleccionista y «Tu imagen: SET precio». Encima de la tabla, avisos de las copias que aún faltan, de las que se valoran con otra impresión porque la suya no tiene precio y de qué significa «Tu imagen».

## Una lista para jugar

Las estadísticas pueden ser de una de las listas para jugar del deck ([Mesa de juego](Mesa-de-juego)) en vez del deck entero, para ver cómo rinde esa versión concreta.

- **Qué cuenta** (`in_list`): exactamente las copias que nombra la lista, comandantes incluidos, **tengan la marca que tengan** (variante, opcional, banquillo): la lista es lo que se juega, así que no se aplica `counted` y `setAside` queda a cero. La excepción es una copia marcada como «copia» (en la mesa hace de ficha y no va con la lista). Los ids que ya no están en el deck se ignoran. Una ficha no puede estar en una lista, así que una lista no tiene ninguna.
- **Clase de deck**: una lista con comandante es Commander (también `detectedKind`), aunque esté a medias y lejos de las 100; el formato elegido a mano sigue mandando. Sin comandante se deduce de las cartas de la lista (`deduce`).
- **Precios** (`list_prices`): `card_data` se ejecuta una sola vez sobre la unión de todas las listas, así a Scryfall se le pregunta una vez haya las que haya, y luego cada lista se cuenta aparte. `ListPrices { prices, cards, unknownCards }` es lo que necesitan las filas de las listas, el editor (sobre la selección actual, sin guardar) y el desglose de precios; `unknownCards` son las copias sin datos de Scryfall, que no están en el total.

## El core: `stats()` (`tapete-core/src/stats/mod.rs`)

### Entrada y salida

`StatInput` (no se exporta a TS) contiene una copia: `id, name, cmc, mana_cost, colors, color_identity, type_line, oracle_text, keywords, produced_mana, power, toughness, rarity, set, set_name, released_at, price_eur, price_usd, legalities, game_changer, is_token`. `DeckStats` (exportado con `#[ts(export)]`, camelCase) es una estructura grande; los grupos:

| Grupo | Campos |
|---|---|
| Clase y tamaño | `kind`, `detectedKind`, `setAside`, `cards` (copias con datos, sin fichas), `deckSize` (todas las copias que no son ficha, incluidas las desconocidas), `lands`, `nonlands`, `tokens`, `unknown`, `unknownCards`, `tokenCards` |
| Curva | `averageCmc` (sin tierras), `averageCmcWithLands`, `medianCmc`, `totalManaValue`, `curve: CurveBucket[8]` (cmc 0..7+, `byType` en el orden de `CURVE_TYPES`, `permanents`, `spells`) |
| Colores | `colors: ManaColor[6]` (W U B R G C: `cards`, `pips`, `landSources`, `otherSources`), `colorIdentity`, `colorCount` (0..5 colores, sin tierras), `xSpells` |
| Tipos | `types`, `supertypes`, `subtypes` (los 30 primeros), `keywords` (los 30 primeros), `creatures { count, averagePower, averageToughness, power[0..7+] }`, `rarity`, `sets`, `oldest`, `newest` |
| Funciones | `roles: Role[14]` (key, count, cards) |
| Precios | `prices { totalEur, totalUsd, withoutEur, withoutUsd, cards, byType, buckets }` (tramos `<1, 1-5, 5-20, 20-50, 50+` en EUR) |
| Probabilidad | `probability { deckSize, lands, openingLands[0..7], expectedLands, landDrops[1..8], cards, roles }` |
| Construcción | `recommendedLands`, `cheapRampDraw`, `legality[9 formats]`, `problems`, `bracket` |

### Reglas que conviene conocer

- **Desconocida frente a ficha frente a contada.** Una ficha va a `tokenCards` y se excluye de todo lo demás. Una carta que no es ficha y no tiene ni línea de tipo ni cmc es `unknown` (cuenta para `deckSize` y las probabilidades, para nada más).
- **Tipo principal** (`main_type`): mira solo la cara frontal y lo anterior a la raya larga, y toma la PRIMERA coincidencia en este orden de prioridad: Creature, Planeswalker, Battle, Instant, Sorcery, Artifact, Enchantment, Land, y si no «Other». Consecuencias visibles en el código: una «Artifact Creature» es una Creature; una «Artifact Land» se clasifica como Artifact (así que `is_land`, que comprueba `main_type == "Land"`, no la cuenta como tierra); una «Land Creature» es una Creature.
- **Curva** excluye las tierras; los costes de 7 o más comparten el último tramo; los permanentes son todo lo que no es Instant ni Sorcery.
- **Pips** (`mana.rs` `read`): cuenta los símbolos de color del coste de la cara frontal; el híbrido `{U/B}` cuenta para ambos colores, el fyrexiano `{G/P}` para su color; `{X}` activa un indicador (`xSpells`). Las cartas partidas `{1}{R} // {1}{U}` cuentan ambas mitades.
- **Fuentes de maná**: a partir de `produced_mana`, las tierras van a `landSources` y las que no son tierras a `otherSources`. La pestaña «Maná» avisa cuando la proporción de pips de un color supera su proporción de fuentes de tierra en más de 10 puntos (`SOURCES_WARNING = 0.1` en `src/features/stats/mana.tsx`).
- **Clase de mazo** (`deduce`): menos de 50 cartas que no son ficha es Limited; 90 cartas o más (sin tope: un deck de Commander con alternativas para sus listas para jugar pasa de 100) donde se repiten como mucho dos nombres (uno más por cada 50 cartas) que no sean tierras básicas ni de «cualquier número de copias» es Commander; en otro caso, Constructed. El usuario puede sobrescribir la clase detectada en el diálogo (argumento `kind`); lo elegido se guarda con el mazo (`deck_kind_set`, lo mismo que el submenú «Formato» de la biblioteca) y el diálogo parte de ello (`deck_kind_get`); `detectedKind` siempre informa de la deducida.
- **Tierras recomendadas** (`recommended_land_count`): fórmula al estilo Karsten. Commander: `31.42 + 3.13 * avgCmc - 0.28 * cheap`; Constructed (60): `19.59 + 1.90 * avgCmc - 0.28 * cheap`; Limited: el valor de 60 cartas escalado por 40/60. `cheap` = cartas que no son tierra con cmc <= 2 que son rampa o robo (`cheapRampDraw`). Redondeado a un decimal.
- **Problemas**: `copies` (más de 1 copia en Commander o 4 en Constructed, excluyendo las tierras básicas y las cartas con texto «any number of cards named» o «up to», `no_copy_limit`); `size` (Commander debe ser exactamente 100, Constructed al menos 60, Limited al menos 40).
- **Legalidad**: para los 9 formatos de `FORMATS` (standard, pioneer, modern, legacy, vintage, commander, pauper, historic, brawl) una carta es un problema salvo que su estado sea `legal` o `restricted`. Un formato es legal solo si hay cartas y ninguna infractora; un mazo vacío no es legal en nada (`empty_deck_is_legal_nowhere`).
- **Precios**: el precio por nombre se toma de la primera copia; los totales suman cada copia; la lista se ordena por `count * price` (EUR, y si no USD). Redondeado a céntimos.
- **Bracket** (solo Commander, `stats/bracket.rs`, `Bracket`): el bracket oficial más bajo que permiten las cartas y los combos. Nivel 5 (Unlimited) con cualquier negación masiva de tierras, más de 6 Game Changers o más de 3 de maná rápido permanente; si no, 4 (High-Power) con más de 3 Game Changers, alguno de maná rápido o 2 o más cartas de turno extra; si no, 3 (Clash) con algún Game Changer; si no, 2 (Battlecruiser). El bracket 1 (Exhibition) tiene los límites del 2 y solo se distingue por la temática del mazo, así que nunca se devuelve. Los tutores no cuentan (las reglas oficiales los quitaron; los más fuertes son Game Changers). Un combo claro de dos cartas pide el bracket 4: los combos, los motivos, qué quitar, la nota de potencia y los turnos están en [Bracket y combos de Commander](Bracket-y-combos-de-Commander). Los nombres son los de Wizards y no se traducen (`BRACKETS`, `src/features/stats/texts.ts`).
- **De dónde salen las listas de los brackets** (`scryfall/bracket_lists.rs`, `BracketLists`): Game Changers (`is:gamechanger`), negación masiva de tierras (`otag:mass-land-denial`), turnos extra (`otag:extra-turn`) y lo prohibido en Commander (`banned:commander`). No de los datos guardados de cada carta, que nunca se vuelven a pedir solos y seguirían diciendo lo que eran las reglas el día en que se guardaron; ni del texto de reglas, cuyos patrones solo reconocían más o menos una cuarta parte de las cartas que niegan tierras (`roles::roles` los conserva para el sparring). Las dos etiquetas van sin planeswalkers: solo lo hacen con su última habilidad, y la definición oficial es de cartas que lo hacen regularmente. La app las trae (`assets/bracket-lists.json`) y las renueva **una vez por semana** en segundo plano (`refresh_if_old`: cuatro búsquedas por el limitador lento del cliente, aparte de los precios; tras un fallo, no antes de una hora), guardadas en `app_settings` como `scryfall.bracketLists`; se usa la más nueva de las dos. Una lista vacía (una etiqueta renombrada) o cortada en el tope de la búsqueda no se da por buena. La categoría de maná rápido permanente no está en Scryfall: `FAST_MANA` está escrita a mano y 🛑 hay que revisarla con cada actualización oficial de los brackets, igual que los límites. `brackets://updated` hace que el diálogo abierto vuelva a contar.
- **El bracket de cada carta** (`CardPrice.bracket`, `CardBracket { level, why }`, solo Commander): los brackets oficiales son del mazo, no de la carta, así que esto es el **bracket más bajo en el que la carta, por sí sola, deja estar al mazo**, con las mismas reglas que `Bracket`: 5 `landDenial`, 4 `fastMana`, 3 `gameChanger`, 1 `extraTurn` (una cabe en cualquiera; lo que cuenta es tener varias) o `nothing`; sin nivel y `notLegal` si está prohibida o no es legal en Commander, que manda sobre lo demás. Lo que suman varias cartas (más Game Changers de los que caben, dos turnos extra) solo está en el del mazo. Una lista para jugar con comandante cuenta como Commander también en su desglose de precios (`kind_of_list`), y manda el formato elegido a mano.
- **Los formatos de cada carta** (`CardPrice.legalities`, los 14 de `CARD_FORMATS` en orden): el `legal`, `not_legal`, `banned` o `restricted` de Scryfall. Las dos cosas salen de los datos de carta ya guardados, así que no piden nada a Scryfall; como los precios, se ponen al día con «Actualizar precios», salvo las prohibiciones de Commander, que siguen la lista semanal.
- `Prices.cards` lleva todas las cartas con datos, también las que no tienen precio (al final): las que solo están en Arena no lo tienen, y su bracket y sus formatos importan igual.

### Funciones (`roles.rs`)

14 claves en `ROLES`: `ramp, draw, removal, wipe, counter, tutor, protection, recursion, tokens, anthem, lifegain, mill, extraTurn, landDenial`. Una carta puede tener varias. Se deducen mediante expresiones regulares sobre el texto de reglas en inglés (`SOURCES`, compiladas una vez en un `LazyLock`), después de que `normalize` pase a minúsculas y quite el texto recordatorio entre paréntesis. Es una heurística: orientativa, como una persona clasificando a ojo.

- `ramp`: cartas que no son tierra y producen maná (`produced_mana` no vacío) o coinciden con un patrón de rampa (tierra buscada al campo de batalla, jugada de tierra extra, Treasure, reducción de coste). Las tierras nunca son rampa.
- `removal` y `wipe` usan `someone_else`: una coincidencia con el grupo con nombre `tuyo` («you control») se ignora, así que «exile target creature you control» (un parpadeo) no es eliminación.
- `tutor` (`is_tutor`): «search your library for» algo que no sea un tipo de tierra.
- `lifegain`/`mill` también aceptan las palabras clave `Lifelink`/`Mill`.
- `every_pattern_compiles` es un test de protección: los patrones que no compilan se descartarían en silencio (`compile` usa `filter_map`), así que mantén ese test en verde al añadir patrones.

### Probabilidades (`probability.rs`)

Distribución hipergeométrica con log-binomiales (`ln_comb`). `exact_one(total, successes, n, k)` es P(X = k); `at_least` es P(X >= k); `by_views(total, copies)` es P(al menos una copia) tras ver 7, 8, ... 7 + `DRAWS` (12) cartas; valores redondeados a 4 decimales (`round_off`). `Odds`:

- `openingLands[k]`: P(exactamente k tierras en las 7 iniciales), k = 0..7. `expectedLands = 7 * lands / deckSize`.
- `landDrops[t]` para el turno t = 1..8: P(al menos t tierras en el turno t): `play` (jugando primero) ve `7 + t - 1` cartas, `draw` ve `7 + t`.
- `cards` y `roles`: curvas `bySeen` por nombre de carta (ordenadas por nombre) y por función con al menos una carta. La calculadora del diálogo indexa `bySeen` por turno: `turnIndex(turn, first)` = 0 para la mano inicial, `turn - 1` jugando primero, `turn` robando primero.
- `deckSize` aquí es cada copia que no es ficha (incluidas las desconocidas), así que las cartas propias sin vincular siguen acortando bien las probabilidades. No se modela ningún mulligan (la interfaz lo dice).

## Pantalla: `src/features/stats/`

`StatsDialog` (`stats-dialog.tsx`) se abre cuando `useUi.dialog?.kind === "stats"` (botón de la barra de herramientas de la vista previa, desactivado con un mazo vacío). Al abrirse (y siempre que cambien las cartas del mazo o la clase elegida) llama a `deck_stats` con la lista de cartas del store del mazo; una bandera `isCurrent` descarta las respuestas tardías. Muestra un spinner (y sigue mostrando el resultado anterior mientras se actualiza), un selector de clase de mazo («Automático: <detectado>», «Commander (100)», «Construido (60)», «Limitado (40)») y un interruptor EUR/USD que solo afecta a la visualización (`CurrencyToggle`; la elección es `useCurrency` en `currency.ts`, se recuerda en `localStorage` como `tapete.currency` y la comparten los precios de las listas para jugar). Si el deck tiene listas para jugar hay un selector más, antes del de formato: «Ver completo» (lo que viene al abrir el diálogo) o una de las listas, que se pasa a `deck_stats` como `list`; entonces todas las pestañas son de esa lista. Si `deck_stats` falla, se enseña el error con «Reintentar», que repite la llamada (un contador `attempt` en las dependencias del efecto) en vez de obligar a cerrar y abrir el diálogo.

| Pestaña | Fichero | Muestra |
|---|---|---|
| Resumen | `overview.tsx` | Cifras (cartas, tierras frente a las recomendadas, coste medio, valor de maná, precio, bracket o probabilidad de tierras iniciales), aviso de `setAside`, lista de cartas desconocidas, problemas de copias/tamaño, curva de maná (por tipo o permanentes frente a hechizos), colores, fichas usadas |
| Bracket | `bracket/` | Solo en Commander: el bracket con sus motivos, cortes, combos, potencia y turnos ([Bracket y combos de Commander](Bracket-y-combos-de-Commander)) |
| Maná | `mana.tsx` | Pips frente a fuentes de tierra por color, aviso de pocas fuentes, distribución del número de colores |
| Tipos | `types.tsx` | Tipos, rareza, criaturas (poder/resistencia medios, histograma de poder), subtipos, palabras clave, sets y rango de fechas |
| Funciones | `roles.tsx` | Recuento por función con listas de cartas desplegables |
| Probabilidades | `probabilities.tsx` | Distribución de tierras de la mano inicial, jugadas de tierra por turno, calculadora de robo (función o carta, jugando primero/robando primero, turno) |
| Precios | `prices.tsx` | Total, media, la más cara, sin precio, por tipo, tramos de precio, tabla de cartas ordenada por precio total o, pulsando la cabecera de la columna, por bracket (`PriceList`, también el desglose de precios de las listas para jugar). La etiqueta del bracket («3+», `card-bracket.tsx`) abre un popover con el porqué y los formatos de la carta; en un mazo que no es de Commander la columna es «Formatos», con un icono. En un teléfono en vertical el precio de una copia va debajo del total, para que quepan los nombres |
| Legalidad | `legality.tsx` | Legalidad por formato con infractoras, problemas de construcción |

Las piezas compartidas están en `parts.tsx` (`StatFigure`, `FilterBlock`, `FriendList`, `CardList`). Los precios los formatea `currencyFormat(lang, currency)` (`texts.ts`) y las fechas de salida de `types.tsx`, `toLocaleDateString`, los dos con `localeOf(lang)` (`src/lib/languages.ts`), así que siguen el idioma de la interfaz. `CardList` y la tabla de precios tienen un botón «seleccionar estas cartas en el deck»: `selectInDeck(ids, text)` selecciona esas copias en la vista previa, cierra el diálogo y lo anuncia (por eso `CardCount`/`CardPrice` llevan los `ids` de las copias). `texts.ts` contiene los nombres de visualización y los colores (`COLORS`, `TYPES`, `RARITIES`, `ROLES`, `DECK_KIND_NAMES`, `BRACKETS`, `currencyFormat`) y todas las cadenas pasan por `t()`; Rust devuelve claves, nunca prosa. Capturas: `docs/screenshots/stats-{summary,roles,odds,prices}.jpg`.

## Tests

- Core: tests de `stats/mod.rs` (`counts_curve_colors_types_and_price`, `deck_odds`, `deck_kind_and_its_problems`, `karsten_lands`, `the_main_type`, `empty_deck_is_legal_nowhere`), `roles.rs` (`ramp`, `draw_removal_and_wipe`, `tutors_and_the_rest`, `cases_from_a_real_deck`, `every_pattern_compiles`, `unlimited_copies`), `probability.rs` (`the_hypergeometric`, `grows_with_views`, `more_cards_than_there_are`), `mana.rs` (`reads_the_symbols`); los del bracket, en [Bracket y combos de Commander](Bracket-y-combos-de-Commander).
- App: tests de `commands/stats.rs` con un Scryfall falso (`requests_only_stale_cards_at_once`, `old_prices_and_old_cache_are_refetched`, `offline_counts_from_cache`, `over_75_cards_go_in_batches`, `a_priceless_printing_uses_the_english_price`, `tokens_custom_cards_and_gaps`, `marked_cards_do_not_count_for_deck`, `an_empty_deck_requests_nothing`, `a_list_counts_exactly_its_cards_marked_or_not`, `several_list_prices_ask_scryfall_once`, `priced_on_the_cheapest_printing_by_default`, `the_chosen_and_the_most_expensive_printing`, `without_a_price_on_any_printing_or_a_network_the_chosen_one`, `each_price_says_where_it_is_from`, `a_chosen_printing_without_a_price_takes_the_cheapest`, `from_the_queue_it_counts_with_what_there_is_and_says_what_is_coming`, `the_image_printing_price_is_shown_but_not_added`); `scryfall/price_basis.rs` (`the_query_fits_and_picks_the_printing`, `only_oracle_ids_go_into_a_query`, `foil_only_when_there_is_no_normal_price`, `collector_printings`); `scryfall/price_queue.rs` (`the_screen_currency_first_and_never_twice`, `a_search_is_one_printing_one_currency_and_at_most_18_cards`, `asked_again_with_priority_it_moves_up`, `waiting_ends_when_they_leave_the_queue`).
- Frontend: `src/features/stats/__tests__/texts.test.ts`.

## Por dónde empezar para ampliarlo

- Nueva estadística: añade el campo a `DeckStats` (con el derive `TS`), calcúlalo en `stats()` con un test, ejecuta `pnpm bindings`, añade la interfaz en la pestaña adecuada y las cadenas (fuente en inglés en `t()`, traducciones en `src/i18n/<código>/` de cada idioma).
- Nueva categoría de función: añade la clave a `ROLES`, una lista de patrones a `SOURCES`/`Patterns`, una entrada `pairs` en `roles()` y una entrada en `ROLES` de `texts.ts`.
- Nuevo dato necesario de Scryfall: añádelo a `StatInput`, rellénalo en `stat_input()` y recuerda que las cartas cacheadas que no lo tengan deben volver a pedirse (véase la señal de frescura `keywords.is_some()`).

## Véase también

- [Bracket y combos de Commander](Bracket-y-combos-de-Commander)
- [Integración con Scryfall](Integración-con-Scryfall)
- [Modelo del mazo](Modelo-del-mazo)
- [Biblioteca de mazos](Biblioteca-de-mazos)
- [Mesa de juego](Mesa-de-juego)
- [Exportación](Exportación)
- [Vista previa en vivo](Vista-previa-en-vivo)
- [Internacionalización](Internacionalización)
