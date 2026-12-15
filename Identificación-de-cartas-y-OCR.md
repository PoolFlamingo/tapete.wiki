# Identificación de cartas y OCR

[English](Card-Identification-and-OCR) · **Español**

La imagen propia de una carta del usuario (un proxy personalizado, un escaneo, una carta de aficionado) es solo una imagen: la app no sabe qué carta real representa. «Vincular con una carta» responde a eso. Rust propone candidatas a partir del nombre del fichero y, opcionalmente, de una lectura por OCR de la imagen entera de la carta, contrastada con un catálogo local de nombres de Scryfall; el usuario revisa y confirma; la carta conserva su imagen pero gana los datos de la carta real, de modo que cuenta en las estadísticas, en la información de la carta y en la detección de fichas.

Límites: el acceso a Scryfall es [Integración con Scryfall](Integración-con-Scryfall); las reservas de Cockatrice y de otros idiomas que se usan aquí son [Fuentes externas](Fuentes-externas); el modelo de carta es [Modelo del mazo](Modelo-del-mazo).

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src-tauri/src/commands/identify.rs` | Comandos `ocr_ready`, `card_identify`, `identify_batch`, `card_link`, `card_link_external`; el flujo `identify()`, partido en `read_image` (el OCR) y `propose` (la propuesta) para que [Identificar por foto](Identificar-por-foto) los comparta; la puntuación (`score`, `similarity`, `normalize`); el orden de las búsquedas escritas. |
| `src-tauri/src/ocr.rs` | Motor de OCR (`ocrs` + `rten`), descarga de modelos, lectura de líneas, reparto en zonas (`distribute`), heurísticas de pie/tipo/ficha. |
| `src-tauri/src/originals.rs` | Encontrar el nombre *original* en inglés en cualquier parte de la carta (`search`) y leer set / número / idioma del pie (`read_footer`). |
| `src-tauri/src/scryfall/names.rs` | Los índices locales de nombres y de códigos de set que usan esos dos (`NameIndex`, `set_codes`). |
| `src-tauri/src/scryfall/tokens.rs` | Tipo de ficha en español -> nombre de ficha en inglés (`candidates`). |
| `src/features/variants/link.ts` | `link()`, `unlink()`, `customCardsByImage()`, `isLinked()`: la mutación del mazo. |
| `src/features/variants/link-dialog.tsx` | Diálogo de una sola carta «Vincular con una carta». |
| `src/features/variants/batch-link.tsx` | Diálogo en bloque «Vincular en bloque» (fases: elegir, leer, revisar, aplicar). |

## Qué significa «vinculada»

`CardSource::Custom` (`src-tauri/crates/tapete-core/src/model.rs`) tiene dos campos opcionales:

| Campo | Significado |
|---|---|
| `scryfall_id` (JSON `scryfallId`) | Vinculada a una impresión real de Scryfall. |
| `external` (`ExternalRef { source, id }`) | Vinculada a una carta de otra fuente (una ficha de Cockatrice que Scryfall no tiene). |

Ambos ausentes = una imagen propia sin más. Decisiones de diseño:

- **La imagen sigue siendo la del usuario.** Vincular nunca sustituye la imagen. La carta vinculada aporta la identidad: nombre, set, número de coleccionista, línea de tipo, layout, idioma, que alimentan el panel de información, las estadísticas (`scryfall_id_of()` en `commands/stats.rs` devuelve el `scryfall_id` de una carta propia, de modo que se aplican los datos de oracle en caché, los colores, el valor de maná, los precios y las etiquetas de función) y «Detectar fichas» (fichas creadas por las cartas vinculadas).
- **`external` es un campo opcional, no una variante nueva del enum**, de modo que una versión antigua de la app sigue abriendo un mazo así y ve una carta propia normal.
- **`CardMeta.image_lang`** registra el idioma de *la imagen*, que puede diferir del `lang` de la impresión vinculada (un proxy en español vinculado a la impresión en inglés). `link()` lo fija a partir de la lectura del pie cuando el OCR la ofrece; también se puede editar en el menú de la carta; la biblioteca lo usa para los detalles de idioma del mazo (`src-tauri/src/library.rs`).
- **Las copias comparten el vínculo.** `link()` se aplica a la carta elegida y a todas las copias *propias* con el mismo `front.blob`, de modo que una decisión vincula todas las copias de esa imagen. El diálogo en bloque también muestra una fila por imagen distinta (`customCardsByImage`). **Revincular una carta con diseño a otra carta le quita el diseño**: `link()` (con `changesCard`) le aplica antes `removeDesign` (vuelve a su imagen, reverso y retoques de antes del diseño) y después escribe el `source` y el `meta` nuevos. Si no, el diseñador seguía enseñando el diseño hecho con la carta anterior y «Quitar diseño» restauraba `before.source` (el vínculo viejo) sobre el nuevo, dejando `source` y `meta` apuntando a cartas distintas. Con el mismo vínculo, el diseño se conserva.
- **Vincular conserva el estado propio de la imagen.** El nuevo `meta` viene de la carta vinculada, pero `imageStatus` se borra, `highres` se conserva de la carta propia y `langFallback` se reinicia (el estado de la imagen de Scryfall no describe la imagen del usuario).
- **Desvincular** (`unlink`) solo restablece `source` a `{ kind: "custom" }` en la carta y en sus copias con la misma imagen; los metadatos que escribió el vínculo se dejan como están (comprobado en `link.ts`: solo cambia `source`).

### Qué devuelve `card_link`

`card_link(scryfall_id) -> CardMeta`: de la caché local (`cache::read`) si está, y si no de Scryfall, guardando la carta en `scryfall_cards` para que las estadísticas funcionen sin conexión; `NotFound` si Scryfall no la tiene. `card_link_external(source, id) -> CardMeta` lee el catálogo de Cockatrice (`cockatrice_meta`). Después el frontend escribe el resultado en el mazo (`link()` en `link.ts`), de modo que el lado de Rust no muta el mazo.

## Flujo de identificación (`identify`)

Entrada: el hash del blob de la imagen, una *pista* opcional (el nombre del fichero, o lo que escribió el usuario), `ocr: bool`, `typed: bool` («la pista la escribió una persona») y la `currency` (`Currency`, `eur` o `usd`: la elegida para los precios, `useCurrency`). `card_identify` (diálogo individual) siempre pasa `typed = true`; `identify_batch` pasa `false`.

**Una imagen propia se vincula siempre con su impresión jugable más barata.** Una búsqueda por nombre exacto devuelve una carta en la impresión por defecto de Scryfall, que puede ser una promo o una impresión solo foil; vincular con ella valoraría el mazo con esa impresión. Por eso `propose(..., cheapest_in)` añade `prefer:eur-low` (o `prefer:usd-low`) y `price_basis::PLAYABLE` (`game:paper -st:memorabilia -border:gold`) a la búsqueda por nombre exacto: la imagen es propia, así que la impresión con la que se vincula solo importa para el precio, y lo que cuenta es lo que cuesta jugar la carta. **También con el pie**: la impresión que nombra (`card_lang(set, number, "en")`) solo dice qué carta es; esa carta se busca en su impresión jugable más barata (su nombre cuenta entonces como `tried`, para no buscarlo dos veces) y se propone en ella. La impresión del pie vuelve como `CardIdentify.imagePrinting { id, name }` y se guarda en `CardMeta.imagePrinting` de la carta (`link()` de `link.ts`, solo si la carta vinculada tiene ese nombre y no es esa misma impresión; sin una lectura nueva, la que tenía mientras la carta no cambie). Su precio se enseña aparte, como el de la estética de la imagen ([Estadísticas](Estadísticas)). [Identificar por foto](Identificar-por-foto) pasa `None`: la impresión de una carta real la decide su arte.

Salida `CardIdentify { lines, candidates, best, confidence, footer }`.

```mermaid
flowchart TD
    A["hint, blob, ocr, typed"] --> B["hint = ocr::clean_text(hint), len >= 3"]
    B --> C{"¿ocr?"}
    C -- sí --> D["¿modelos presentes? si no, download_models<br/>decodificar blob, spawn_blocking read_card"]
    C -- no --> E
    D --> E["OcrReading: title, footer, rest, kind, token, lines"]
    E --> F["índice de nombres: certain / approximate<br/>(pista exacta, originals::search)"]
    E --> G["read_footer(lines, códigos de set)"]
    G --> H["card_lang(set, number, en) = from_footer"]
    E --> I{"¿token?"}
    I -- sí --> J["tokens::candidates y luego<br/>buscar ! nombre t:token include:extras"]
    F --> K["search hasta 6 textos distintos<br/>nombre exacto o, si no, multilingüe dentro del nombre"]
    H --> K
    J --> K
    K --> L{"¿sin candidatas?"}
    L -- sí --> M["sources::english_names sobre pista/título"]
    K --> N{"¿typed?"}
    N -- sí --> O["búsqueda multilingüe hasta 700<br/>sort_by_typed"]
    K --> P["+ fichas de Cockatrice"]
    P --> Q["score(candidatas, certain + main_texts)"]
    Q --> R["reservas: from_footer o la primera ficha = Probable"]
    R --> S["best movida al índice 0"]
```

Paso a paso:

1. **Pista.** `ocr::clean_text` quita símbolos, comillas y letras sueltas finales (los símbolos de maná leídos como letras); menos de 3 caracteres significa que no hay pista.
2. **OCR** (solo si se pide). Si faltan los ficheros de los modelos, se descargan primero (`download_models`). El blob se lee con `AppState::read_blob`, se decodifica a RGBA a resolución completa y `read_card` se ejecuta en `spawn_blocking` (consume mucha CPU y es síncrona). Detalles más abajo.
3. **Prioridad de los textos.** `main_texts` = la pista, luego los nombres del pie (`OcrReading.footer`), luego las líneas del título. El pie va antes que el título porque las cartas propias suelen inventarse el título, mientras que el pie lleva el nombre original en inglés.
4. **Índice local de nombres** (`names::name_index`, sin red después de la primera descarga): para la pista, `exact` y luego `at_start`; para las líneas del OCR, `originals::search` devuelve nombres de carta reales encontrados en cualquier parte, separados en `certain` (aciertos exactos) y `approximate` (encontrados por similitud). Si no se encontró nada en absoluto, el nombre más cercano a la pista pasa a ser un acierto aproximado (una letra mal escrita).
5. **Pie** (`read_footer`): código de set, número de coleccionista e idioma, usando el índice de códigos de set (`set_codes`). Si existen set y número, `card_lang(set, number, "en")` obtiene esa impresión exacta como candidata (`from_footer`).
6. **Fichas.** Si la lectura dice que la carta es una ficha (`OcrReading.token`), `tokens::candidates` convierte la línea de tipo («Ficha de criatura - Guerrero») o un título de una palabra en un nombre de ficha en inglés a partir de la tabla de `scryfall/tokens.rs`, y se busca en Scryfall `!"Warrior" t:token include:extras`. Los resultados de nombre exacto van primero (para que «Dinosaur // Treasure» no preceda a «Treasure»). La primera ficha encontrada se recuerda como `first_token`.
7. **Búsqueda.** Se buscan `certain`, `approximate` y luego `main_texts`; como máximo `MAX_TEXTS = 6` textos normalizados distintos, parando al llegar a `MAX_CANDIDATES = 12` cartas. Cada texto se busca como nombre exacto en inglés (límite 4, con `include:extras -layout:art_series -layout:front_card` y, al vincular, `prefer:eur-low`/`prefer:usd-low`) y, si no da nada, como fragmento de nombre en cualquier idioma (`search_multilingual`, límite 6, un resultado por carta).
8. **Ninguna candidata.** El texto puede ser un nombre impreso en otro idioma de una carta de la que Scryfall no tiene impresión en ese idioma (cartas antiguas en español). Los dos primeros textos (pista, título) pasan por `sources::english_names` usando el idioma del pie (por defecto `es`), y se buscan esos nombres en inglés.
9. **Búsquedas escritas** (`typed`): para cada pista, toda carta con el texto en cualquier parte de su nombre (en cualquier idioma), hasta `MAX_TYPED = 700` (cuatro páginas de Scryfall), ordenadas por `sort_by_typed`: nombre igual, luego nombre que empieza por el texto, luego una palabra que empieza por él, luego el resto; las coincidencias con el nombre completo ganan a las coincidencias con una sola cara («Treasure» antes que «Dinosaur // Treasure»). Así, escribir «waste» lista Wastes, Wasteland, Lay Waste...
10. **Las fichas de Cockatrice** se añaden como candidatas cuando su nombre es igual a algo leído (`certain`, pista, título) y, en las búsquedas escritas, cuando el nombre simplemente contiene la pista.
11. **Puntuación** (`score`): véase más abajo. Los aciertos aproximados no puntúan por sí solos; la propuesta se mide contra lo que realmente se leyó, de modo que una letra mal leída sale como *Probable* y se revisa.
12. **Reservas.** Si la confianza es `None`, la impresión exacta del pie (`from_footer`) pasa a ser la propuesta como `Probable` (un pie puede copiarse de una plantilla, así que nunca `Exact`); si no hay, la primera ficha encontrada pasa a ser `Probable` (existen varias versiones de cada ficha).
13. La propuesta se mueve al principio de `candidates`. `lines` = los nombres del pie seguidos de las líneas del título (se muestran al usuario como «Leído en la carta:»); `footer` es el pie parseado.

### Puntuación y confianza (`score`)

Para cada candidata construye los nombres que comparar: `name` y `printed_name` (nombres «completos») y, para las cartas `A // B`, cada cara (no «completa»). Cada uno se pasa por `normalize` (minúsculas, sin acentos ni puntuación) y se compara con cada texto normalizado de 3+ caracteres usando `similarity`: `1 - Damerau-Levenshtein / max(len)`, donde intercambiar dos letras adyacentes cuenta como un error («Menmarch» por «Memnarch», un error típico al escribir un nombre a mano). Gana la mejor similitud; en caso de empate, una coincidencia con nombre completo gana a una coincidencia con una sola cara («Lightning Bolt» gana a «Emeritus of Conflict // Lightning Bolt»).

| Mejor similitud | `Confidence` | Significado |
|---|---|---|
| >= 0.999 | `Exact` | El nombre normalizado es igual a un texto. |
| >= 0.85 (`PROBABLE_THRESHOLD`) | `Probable` | Una letra mal leída, un acento, una diferencia pequeña. |
| menor | `None` | Hay candidatas pero ninguna es cercana; `best = null`. |

## OCR (`ocr.rs`)

- **Motor.** El crate `ocrs`, en Rust puro, sobre el runtime `rten`: sin librerías del sistema. Dos modelos, el de detección y el de reconocimiento de texto (unos 12 MB entre los dos), **no se incluyen en la app**. Se descargan en el primer uso a `app_data_dir/models/` (`download_models`, escritos con `write_atomic`) y se quedan allí. El proyecto `ocrs` dejó de publicar los `.rten` (dan 403) y ahora publica los mismos modelos en ONNX, así que la app baja `text-detection.onnx` y `text-recognition.onnx`, los lee con el cargador ONNX de `rten` (la feature `onnx` de `ocrs`, que trae `rten-onnx`) y solo guarda cada uno si su SHA-256 es el fijado en `MODELS` (si no, `reason: fingerprint`) y pesa menos de 32 MB. Los `.rten` que bajaron las versiones de antes siguen valiendo: `files` prefiere el par `.rten` completo y, si no, el par `.onnx` completo, nunca uno de cada; `models_ready` es cierto con cualquiera de los dos pares completo. Los dos pares leen exactamente el mismo texto. La app no los necesita para nada más. `ocr_ready` (comando) permite que la interfaz avise de la descarga de la primera vez («La primera vez se descargan los modelos del OCR (unos 12 MB). Después funciona sin red.»).
- Trampa conocida: los modelos vienen de un host de almacenamiento de terceros con `reqwest` normal, **no** a través de `sources::ExternalFetcher` ([Fuentes externas](Fuentes-externas)); lo que garantiza el contenido es el SHA-256 fijado. Si upstream los vuelve a mover, `download_models` falla con el estado HTTP y el OCR deja de funcionar en las instalaciones nuevas hasta que se actualice `MODELS`.
- **Un motor por proceso.** `ENGINE: OnceLock<OcrEngine>`; si dos hilos compiten, se inicializa dos veces y un resultado se descarta.
- **Lectura.** `read_card(data, img)` lee la **carta entera a resolución original** (no solo una franja del título: el texto pequeño del pie necesita los píxeles). `text_lines()` ejecuta detectar palabras, encontrar líneas de texto y reconocer texto, y devuelve `OcrLine { text, y, height }`, donde `y` es el centro vertical de la línea y `height` la altura de sus glifos, ambos como fracciones de la altura de la carta (0 = arriba).
- **Zonas** (`distribute`). Constantes `TITLE_BAND = 0.16` y `FOOTER_BAND = 0.94`:
  - `y < 0.16`: candidatas a título (limpiadas, se conservan si `looks_like_name`: al menos 3 letras, una vocal, no una cadena corta toda en mayúsculas, no un amasijo corto de mayúsculas y minúsculas como «OOofC», lo que filtra el ruido de símbolos de maná y de set).
  - `y > 0.94`, o la línea *parece* un pie (`looks_like_footer`: un número de coleccionista de 2+ dígitos seguido de una sola letra mayúscula de rareza, p. ej. `0057 S Menmarch`): pie. `footer_name` quita el número y la rareza, ignora las líneas sin letras minúsculas (código de set e idioma como `RTS ES`) y las líneas de copyright (`wizards`), e ignora un «Token» suelto.
  - todo lo demás: `rest` (texto de reglas, línea de tipo...).
  - La línea de tipo (`type_line`) es la línea entre las dos bandas hecha solo de palabras de tipo (en español e inglés, `TYPE_WORDS`), la más cercana a la mitad de la carta (y = 0.55). `token` se activa cuando la línea de tipo, una línea con aspecto de pie o el principio de una línea dice «Token»/«Ficha»; la palabra «ficha» en el texto de reglas («non-token») se ignora deliberadamente.
- `OcrReading.lines` conserva todas las líneas sin filtrar, de arriba abajo, para `originals`.

## Encontrar el nombre original (`originals.rs`)

Los autores ponen el nombre original en inglés en muchos sitios: bajo el título, abajo a la izquierda o a la derecha, tras el artista (`NEO • SP ➤ ARTIST | Mirror Box`), entre paréntesis en la línea de tipo, en versalitas o partido en dos líneas. Así que no se da nada por supuesto: **todos los trozos de todas las líneas** se prueban contra el índice local de nombres y cada acierto se puntúa según dónde y cómo aparece.

`search(text_lines, name_index) -> Vec<NameHit { name, score, fuzzy }>`:

1. A cada línea se le asigna una zona: `Title`, `Footer`, `TypeLine` o `Rules` (con los mismos umbrales de arriba). Las líneas adyacentes también se fusionan en un único texto candidato cuando están en la misma zona que no es de reglas, tienen alturas de glifo dentro del 25 % y están cerca (separación de hasta 1,8 alturas de línea): así se atrapan los nombres partidos en dos líneas.
2. Cada texto se corta en los separadores (`SEPARATORS`: `| • · — / ( ) [ ] « » : ; ★ © ➤ ...` y los espacios triples) porque un nombre nunca los atraviesa; los trozos que contienen «wizards» (copyright) se descartan.
3. Para cada trozo, cada ventana de 1..=6 palabras consecutivas se comprueba con `NameIndex::exact_name` (sin distinguir mayúsculas, acentos ni puntuación, con las letras confundibles por el OCR plegadas). Un acierto de una sola palabra cuenta solo si es el trozo entero **y** no está en el texto de reglas (para que «Fog» dentro de una frase no sea el nombre de la carta).
4. Puntos: acierto de varias palabras `3 + 0.5 * palabras`; una palabra `1`; `+1` si la ventana es el trozo entero; bonificación de zona `+2` título o pie, `+1` línea de tipo, `-2` texto de reglas; `+0.5` si los glifos de la línea miden menos del 70 % de la altura del título (letra pequeña). Solo se conservan los aciertos con `>= SURE_SCORE (3.0)`; por nombre se conserva la mejor puntuación.
5. Si no se encontró ningún nombre de varias palabras, una pasada aproximada (`NameIndex::similarity`, similitud >= 0,85) prueba hasta 6 trozos de varias palabras de las zonas de título/pie; estos aciertos llevan 3.0 puntos y `fuzzy = true`.
6. Los resultados se ordenan por puntos, de mejor a peor.

`read_footer(text_lines, sets) -> Option<FooterReading { set, number, language }>` lee el pie: recorre las líneas con `y > 0.85` o con aspecto de pie; el primer token que es un número de coleccionista (hasta 4 dígitos, opcionalmente `250/302`; se quitan los ceros iniciales) pasa a ser `number`; el primer token en mayúsculas de 2-7 caracteres que es un código de set conocido pasa a ser `set`, y la palabra siguiente es el idioma (`footer_language`: EN, ES o SP, FR, DE, IT, PT, JP o JA, KO o KR, RU, CS->zhs, CT->zht, PH). Una forma pegada como `NEOSP` (el OCR se tragó el punto) se separa. **Se exigen set y número**; uno solo no identifica una impresión, así que el resultado es `None`.

## Comandos y eventos

| Comando | Firma | Notas |
|---|---|---|
| `ocr_ready` | `() -> bool` | ¿Están los modelos de OCR en disco? |
| `card_identify` | `(blob, hint?, ocr, currency?) -> CardIdentify` | Una carta; `typed = true`. Descarga primero los modelos si `ocr` y faltan. |
| `identify_batch` | `(items: [{blob, hint?}], ocr, currency?) -> job_id` | Inicia un trabajo. Eventos: `identify://progress` (`IdentifyProgressEvent { jobId, done, total, blob, result? }`, uno por carta) e `identify://done` (`IdentifyDoneEvent { jobId, error? }`). Se cancela con `job_cancel`. |
| `card_link` | `(scryfall_id) -> CardMeta` | Véase arriba. |
| `card_link_external` | `(source, id) -> CardMeta` | Para las fichas de Cockatrice. |

Comportamiento del lote (`run_batch`): los modelos se descargan una sola vez antes del bucle; para cada elemento se ejecuta `identify(..., typed = false)`; un fallo en un elemento emite un evento de progreso con `result = None` y el trabajo continúa; un error `Network` aborta todo el trabajo (no tiene sentido seguir sin conexión); el indicador de cancelación se comprueba antes de cada elemento. El comando mantiene un guard de `state.start_job()` como otros trabajos largos.

## Flujos del frontend

### Una carta: `LinkDialog`

Se abre desde el menú de la carta («Vincular con una carta…» / «Cambiar el vínculo…», `src/features/preview/slot-menu.tsx`). Muestra la imagen de la carta, un cuadro de búsqueda rellenado con el nombre de la carta y una rejilla de candidatas (`CardGrid`). Al abrirse ejecuta una identificación solo por nombre cuando el nombre tiene 3+ caracteres. Botones: «Buscar» (`card_identify` solo por nombre, `ocr = false`) y «Detectar con OCR» (`ocr = true`, muestra una nota sobre la descarga de 12 MB de la primera vez cuando `ocr_ready` es falso). Tras el OCR, la lista «Leído en la carta:» muestra las líneas; al pulsar una se busca. La propuesta (`best`, o si no la primera candidata) queda preseleccionada; el doble clic en una candidata vincula de inmediato. El botón del pie «Vincular con {carta}» llama a `link(card.id, chosen, footerLanguage)`; «Quitar el vínculo» aparece cuando `scryfallId` está definido y llama a `unlink`. Se cierra con un aviso «Vinculada con {carta}».

### En bloque: `BatchLinkDialog`

Puntos de entrada: el botón «Vincular con una carta» del panel de la lista (todo el mazo, o la selección cuando hay varias seleccionadas) y «Vincular las seleccionadas…» en el menú de varias cartas (`selectionOnly`). Fases:

1. **Elegir** (`choose`). Si una selección contiene imágenes propias, un interruptor elige entre «Todo el deck ({n})» y «Solo las seleccionadas ({n})». Alcance: «Solo las que faltan» (aún sin vincular) o «Todas otra vez». Casilla «Leer la carta entera con OCR (más fiable, unos 2 s por carta)»; sin OCR solo se usa el nombre del fichero.
2. **Leer** (`reading`). Se ejecuta `identify_batch`; cada resultado llega como una fila. Una barra de progreso con una estimación del tiempo restante. «Parar y revisar lo leído» cancela el trabajo pero conserva las filas ya leídas.
3. **Revisar** (`review`). Contadores (Exactas / Probables / Sin propuesta). Cada fila tiene: una casilla, la miniatura de la imagen propia, el texto leído, un selector de candidatas («No vincular» más `nombre · SET número · idioma`), una insignia de confianza y la miniatura de la candidata; cualquiera de las dos miniaturas abre una comparación grande (`EnlargeCards`). Las filas con confianza `exact` o `probable` y un `best` empiezan marcadas; el resto empiezan sin marcar y se pueden arreglar eligiendo otra candidata (elegir una marca la fila, «No vincular» la desmarca). Un filtro muestra todas las filas o solo las no marcadas.
4. **Aplicar** (`applying`). Para cada fila marcada llama a `link(card.id, candidate, outcome.footer?.language)` de forma secuencial (cada una actualiza el store del mazo, así que entra en el historial de deshacer como otras ediciones; **deducido** de `useDeck.setCards`), con un botón «Parar». Mientras se lee o se aplica, el diálogo queda marcado como ocupado y cerrarlo interrumpe el trabajo; con resultados de revisión sin guardar pide confirmación (`unsavedChanges`).

El paso de revisión es la red de seguridad: Rust solo *propone*; nada se vincula hasta que el usuario confirma.

Capturas (interfaz en español): ![Vincular una carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-one.jpg) ![Vincular todo el mazo](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-whole-deck.jpg)

## Modos de fallo

| Situación | Comportamiento |
|---|---|
| Primer uso del OCR sin conexión | `download_models` falla con `Network`; el diálogo individual muestra el aviso de error y el lote termina con un error. |
| Falla la carga del motor/modelos | `ErrorCode::Internal` con el parámetro `ocr`. |
| Falta el blob | `NotFound` (`blob`). |
| Scryfall inaccesible | `Network`; en un lote aborta el trabajo, en el diálogo individual muestra un aviso de error. |
| No se lee nada, nada coincide | `candidates` vacío o `confidence = None`; la interfaz muestra «Sin resultados.» / «Sin propuesta»; el usuario puede escribir un nombre. |
| Pie mal leído | `footer = None`; no hay candidata de impresión exacta; el idioma de la imagen no se fija automáticamente. |

## Tests

- `src-tauri/src/commands/identify.rs`: `similarity`, puntuación exacta/probable/ninguna, coincidencia de doble cara, preferencia por la carta entera, orden de lo escrito (`typed_text_sorts_by_similarity`), `normalize`; un test en vivo `#[ignore]` sobre una carpeta.
- `src-tauri/src/ocr.rs`: rechazo de ruido, nombres del pie, detección de fichas solo en la línea de tipo o en el pie, líneas de tipo, `clean`, qué par de modelos se usa (los `.rten` de antes o los `.onnx`, nunca uno de cada), la huella SHA-256; un test en vivo (`live_tests`, `#[ignore]`, necesita los modelos mediante `TAPETE_OCR_DATOS`) que lee una imagen real.
- `src-tauri/src/originals.rs`: lectura de un caso real de carta propia, nombre original en cada posición (pie, bajo el título, paréntesis de la línea de tipo, versalitas, líneas partidas, una letra equivocada), palabras del texto de reglas que no cuentan, set/número/idioma del pie, una protección de velocidad (muchas líneas contra 30 000 nombres en menos de 500 ms).
- `src-tauri/src/scryfall/names.rs`, `tokens.rs`: el índice y la tabla de nombres de ficha.
- `src/features/variants/__tests__/link.test.ts`: vincular todas las copias de la misma imagen, no tomar el estado de imagen de Scryfall, desvincular, un error deja el mazo sin cambios, `customCardsByImage`.

## Por dónde empezar para ampliarlo

- Mejor reconocimiento de un nuevo layout de carta: añade un caso a los tests de `originals.rs` con las líneas que el OCR produjo de verdad y luego ajusta la puntuación; mantén la regla «una sola palabra cuenta solo como trozo entero fuera del texto de reglas».
- Una nueva fuente de candidatas: añádelas en `identify()` antes de `score`, como filas `CardSummary` (pon `source` si no son de Scryfall).
- Cambiar umbrales: `PROBABLE_THRESHOLD` (identify), `THRESHOLD` (coincidencia aproximada del índice de nombres), `SURE_SCORE` (originals); el diálogo en bloque premarca tanto `Exact` como `Probable`, así que aflojarlos afecta al vínculo automático.

## Véase también

- [Integración con Scryfall](Integración-con-Scryfall) - búsqueda, cachés y el catálogo de nombres.
- [Fuentes externas](Fuentes-externas) - fichas de Cockatrice y fuentes de nombres en otros idiomas.
- [Modelo del mazo](Modelo-del-mazo) - `CardSource`, `CardMeta`.
- [Estadísticas](Estadísticas) - por qué importan las cartas vinculadas.
- [Añadir carta y variantes](Añadir-carta-y-variantes) - los diálogos hermanos en `features/variants`.
- [Identificar por foto](Identificar-por-foto) - el mismo OCR y la misma propuesta para fotos de cartas reales, con la impresión.
- [Ajustes y shell](Ajustes-y-shell), [IPC y manejo de errores](IPC-y-manejo-de-errores)
