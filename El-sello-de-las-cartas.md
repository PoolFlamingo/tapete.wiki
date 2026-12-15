# El sello de las cartas

[English](The-Card-Stamp) · **Español**

Toda carta que sale de la app en papel o como fichero de imagen lleva una línea pequeña, «Tapete · No a la venta», en el idioma de la propia carta, y cada hoja del PDF lleva «Hecho con Tapete · No a la venta» en el margen, en el idioma de la app. El sello **no se puede apagar**; solo se puede elegir **cómo se ve** (tamaño, grosor, posición y pastilla, ver [Cómo se ve](#cómo-se-ve-sealstyle)). Todo vive en `tapete-core::seal` (`src-tauri/crates/tapete-core/src/seal.rs`) y `tapete-core::pdf::seal` (`src-tauri/crates/tapete-core/src/pdf/seal.rs`); la app solo decide dónde pedirlo.

## Por qué existe

- **Ninguna proxy puede pasar por una carta oficial sin que se note.** Una proxy impresa con la app es para jugar en casa y probar; un «no a la venta» visible en la cara de la carta impide que más adelante se venda o se cambie como si fuera auténtica, por descuido o de mala fe.
- **Es la marca que recomienda la comunidad para las proxies.** Marcar las proxies como no auténticas en el anverso es el consejo habitual; una línea bajo el copyright, donde las cartas de verdad llevan la letra pequeña, lo hace sin tapar nada de la carta.
- **Protege a la app.** Una herramienta que hace copias indistinguibles queda expuesta; una cuyo resultado dice siempre de dónde sale y que no se vende, no.

### Por qué no se puede apagar

Un interruptor anularía el sentido: las cartas que más necesitan la marca son justo las de quien la apagaría. No hay ajuste, ni campo en `PrintSettings`, ni parámetro en `export_pdf` o `card_export_image` que lo salte (`PrintSettings.seal` solo cambia cómo se ve, y lo mantiene en el borde de la carta y por encima de un tamaño mínimo); en `commands/export.rs` toda casilla con imagen recibe un `SlotSeal` (comentario: «The seal cannot be turned off»), y los tests comprueban que cada carta y cada hoja llevan su texto.

### De qué no protege

Quien edite el PDF o la imagen con otro programa puede quitarlo: en el PDF es texto normal encima de la carta, y en una imagen, unas pocas filas de píxeles. El sello garantiza que una carta hecha con la app no lo pierde **por descuido** (un ajuste olvidado, un fichero compartido sin pensar), no que alguien decidido no pueda borrarlo.

## Qué dice

`src-tauri/crates/tapete-core/assets/seal/texts.json` tiene dos tablas, cada una con los 15 idiomas de la interfaz (`es`, `en`, `fr`, `de`, `it`, `pt`, `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs`, `zht`):

| Tabla | Dónde va | Idioma | Ejemplo (`es`) |
|---|---|---|---|
| `card` | En cada carta | El de la carta (`seal::card_language`) | `Tapete · No a la venta` |
| `sheet` | En el margen de cada página del PDF | El de la app (`export_pdf` recibe `lang`) | `Hecho con Tapete · No a la venta` |

`card_text(lang)` y `sheet_text(lang)` las leen; un idioma que falte sale en inglés y, si el JSON no se pudiera leer, con textos ingleses incrustados. «Tapete» no se traduce nunca. Los textos no están en los diccionarios de `src/i18n/` porque los pinta Rust, y el de la carta sigue a la carta, no a la interfaz.

## Dónde va y dónde no

| Salida | Sello | Cómo | Código |
|---|---|---|---|
| Exportar el PDF | Sí, en toda casilla con imagen (anversos, reversos, cartas grandes) más la línea de la hoja | **Texto vectorial encima de la imagen de la carta** | `pdf::seal::draw_seal`, `draw_sheet_line`, llamadas desde `pdf::compose` |
| Miniaturas de las hojas en la vista previa | Sí | Pintado en los píxeles de la miniatura | `slot-view.tsx` manda `PreviewParams.seal = slot.seal`; `thumbnail_spec` de `render.rs` pone `RenderSpec.seal` |
| Una carta guardada como imagen (clic derecho → «Exportar imagen») | Sí | Pintado | `generate` de `commands/card_image.rs` llama a `seal::paint_styled` con el aspecto del mazo |
| PNG de las cartas diseñadas | Sí, en cada idioma exportado | Pintado | `export_png` de `design/png.rs` llama a `seal::paint_styled(&mut image, t.lang, Origin::Design, seal)` |
| Hoja de calibración | No (no lleva cartas) | | `PdfMeta.sheet = None` en `pdf/calibration.rs` |
| Mesa de juego, diseñador, listas, rejillas de variantes, demás miniaturas | **Nunca** | | `table/setup.rs` y todos los demás `RenderSpec` ponen `seal: None`; solo `SlotView` pone `seal` en `PreviewParams` |

Por qué la mesa y el editor quedan limpios: son vistas de trabajo, no algo que se imprime o se comparte, y el sello taparía la parte de abajo de la carta, donde se leen o se editan las líneas del artista y del set.

### Por qué texto vectorial en el PDF

En el PDF la imagen de cada carta no se toca: `slot_spec` pone `seal: None`, así que un JPEG que ya encaja sigue entrando byte a byte (`passthrough`, véase [Imagen y PDF](Imagen-y-PDF)), sin recomprimir, y las copias idénticas se incrustan una sola vez. El sello se dibuja encima con krilla como glifos de un recorte de letra incrustado: sale nítido a cualquier PPP, no añade datos de imagen y se puede buscar y copiar (los glifos llevan su trozo de texto, así que el PDF tiene la correspondencia a Unicode). Pintarlo en los píxeles habría obligado a decodificar y recodificar todas las cartas.

## Dónde, en la carta

```text
 ┌──────────────────────────┐
 │ título              cost│
 │       ilustración        │
 │ línea de tipo            │
 │ text de rules          │
 │ artist · set · copyright│  <- la línea de font pequeña
 │  Tapete · No a la venta  │  <- el seal, centrado, below
 └──────────────────────────┘
```

Centrado en la franja de abajo, **por debajo** de la línea del artista y del copyright: las cartas impresas dejan ahí un borde libre de unos 2,5 mm. Alternativas descartadas:

- **Esquina de abajo a la izquierda:** en las cartas sin borde y de arte completo es donde van el número de colección, el código del set y el artista; el sello los taparía.
- **Arriba:** la barra del título y las coronas de los marcos legendarios o especiales llegan al borde de arriba.

Siguen sin ser donde mira el sitio automático. Como el aspecto se puede elegir, quien prefiera una esquina, arriba o un lateral lo escoge como sitio fijo, sabiendo lo que puede tapar ahí.

### Tamaño y sitios posibles (`SPOTS`)

`SIZE = 0.0205` es el cuadratín en fracción del alto de la carta: 1,80 mm (unos 5,1 pt) en una carta de 88 mm, el tamaño del texto de copyright de las cartas impresas. `SPOTS` da cuatro sitios posibles, por orden de preferencia, cada uno un `Position { scale, base, align, side }` (escala sobre `SIZE`; `base`, la línea base en fracción del alto desde el borde; `align`, centrado o pegado a un extremo; `side`, el borde, que en todos estos es el de abajo):

| # | `scale` | `base` | Nota |
|---|---|---|---|
| 0 | 1,00 | 0,0135 | El de siempre |
| 1 | 1,00 | 0,0118 | Algo más abajo |
| 2 | 0,88 | 0,0108 | Más abajo y más pequeño |
| 3 | 0,80 | 0,0100 | Unos 4,1 pt, lo que baja a ~0,5 mm del corte |

Los sitios más bajos existen porque los marcos propios del diseñador y de los packs suelen llevar el pie más abajo que las cartas impresas; el sello baja en vez de subir para no tapar nunca la línea del artista.

### Imágenes propias y cartas diseñadas (`Origin`)

Los sitios de arriba son para una **imagen propia** (o de Scryfall), cuyo pie no se conoce: se queda exactamente así (`Origin::Custom`, lo que hace `place`). Una **carta diseñada** (la del editor: su casilla de la hoja, el PDF, la exportación a PNG y «Guardar como imagen» de una cara diseñada) se coloca con `place_as(img, line, Origin::Design)`, porque su pie sí se conoce: la primera línea lleva solo el número y la rareza a la izquierda, y la segunda el artista y los derechos. Prueba, por orden, cada uno de estos sitios primero centrado y luego pegado al margen derecho (`Position.align = Align::End`, `UPPER_FOOTER_RIGHT` para la primera línea, borde derecho al 87,5 % del ancho):

1. `UPPER_FOOTER` (escala 0,90, línea base 0,0505): en la **primera línea del pie**, a la altura de «0016  R», por encima de la línea del artista y del copyright y por debajo de la línea del marco.
2. Los cuatro `SPOTS` de abajo.

El pie de fábrica pone el artista en el centro-izquierda de las dos líneas y la caja de fuerza/resistencia llega a la primera línea por la derecha, así que ahí el sello acaba abajo a la derecha, sin rozar nada. Una carta diseñada también pasa una prueba de fondo liso más estricta: además de la desviación típica, como mucho `MAX_STROKES` (0,04 %) de los píxeles de la caja de tinta pueden alejarse de la media (`STROKE`, 28 niveles), lo que aparta el sello de las colas finas de las letras que la desviación sola no nota. La pastilla de último recurso no cambia y va abajo, centrada.

### Elegir sitio y fondo (`place`)

`place(img, line)` mira la carta ya recortada a su medida (sin sangrado) y, para cada `Position` en orden, mide la luminancia del rectángulo que cubrirá la tinta (`Rect.ink`). Lo transparente (las esquinas redondeadas) cuenta como papel blanco.

- Gana el **primer sitio con fondo liso** (desviación de la luminancia ≤ `FLAT`, 14 sobre 0–255), y el sello va ahí solo (`Backdrop::Band`), en blanco o en negro, el que más contraste tenga con ese fondo. Sobre un fondo liso, el mejor de los dos da siempre al menos 4,58:1, por encima del 4,5:1 que pide WCAG AA para el texto pequeño.
- Si **ningún sitio es liso** (cartas sin borde o de arte completo, con la ilustración hasta el borde), se usa el que menos varía con una **pastilla oscura semitransparente** detrás del texto blanco (`Backdrop::Pill`, `PILL_OPACITY = 0.62`, elegida para que el blanco mantenga al menos 4,5:1 sobre cualquier fondo).

El resultado es una `Placement { spot, background, weight }`, y `Placement::color()` da el color del texto. `spot.scale` ya lleva el tamaño elegido, así que quien lo dibuja no necesita nada más.

## Cómo se ve (`SealStyle`)

El aspecto se elige en el panel de exportar («Sello de Tapete», `export-panel.tsx`) y se guarda en `PrintSettings.seal` (`seal::SealStyle`), así que va con el mazo, su historial de deshacer y sus presets de impresión. Los mazos y presets de versiones anteriores leen el de fábrica (`#[serde(default)]`).

| Campo | Valores | De fábrica | Qué hace |
|---|---|---|---|
| `size` | porcentaje, `MIN_SIZE`–`MAX_SIZE` (80–150) | 100 | Multiplica cada `Position.scale` (`SealStyle::factor`, que además mete dentro del rango lo que quede fuera). |
| `weight` | `Normal`, `Thin` | `Normal` | Montserrat a `wght` 600 o 400 (`THIN_WEIGHT`). Los recortes CJK tienen un solo peso y se quedan a 600. |
| `position` | `Auto`, `BottomLeft`, `BottomCenter`, `BottomRight`, `TopLeft`, `TopCenter`, `TopRight`, `Left`, `Right` | `Auto` | `Auto` es la búsqueda de arriba. Cualquier otro es un sitio fijo (`SealPosition::spot`): ahí y en ningún otro, con texto blanco o negro por contraste, o con pastilla si el fondo no es liso. |
| `pill` | bool | false | Siempre sobre la pastilla oscura, aunque el borde sea liso. |

Lo que el aspecto no hace nunca, a propósito: **no quita ni esconde el sello**. El tamaño tiene un suelo (80 %, unos 4,1 pt, el menor de `SPOTS`), el color se sigue eligiendo por contraste (un color fijo podría desaparecer sobre un borde del mismo color) y todo sitio fijo está en un **borde** de la carta, nunca hacia el centro, donde taparía el arte o las reglas.

### Bordes y el marco propio del sello

`Position.side` (`Side::Bottom`, `Top`, `Left`, `Right`) es el borde; `Position.align` (`Align::Start`, `Center`, `End`), dónde a lo largo de él. Arriba la línea base se mide para que lo alto de las letras quede a `TOP_GAP` (el 0,9 % del alto) del borde, igual que el hueco que queda bajo los descendentes abajo. En los laterales el sello va **en vertical**, con el pie de las letras hacia fuera: en el izquierdo se lee hacia abajo y en el derecho hacia arriba. El cuadratín sale siempre del alto de la carta, así que el sello mide lo mismo en cualquier borde.

`rect` trabaja en el **marco propio del sello**: la carta girada para que su borde quede abajo, donde la línea siempre es horizontal (arriba y abajo es el marco de la propia carta). `Rect::to_card(u, v)` lleva un punto de ese marco a la carta, `Rect::transform()` da lo mismo como matriz afín (en el orden de `from_row` de tiny-skia), y `ink_on_card` / `box_on_card` dan las cajas ya giradas. Así la prueba del fondo mira los píxeles que tocan en cualquier borde, `seal::draw` pinta la línea en horizontal en un lienzo pequeño y mezcla cada píxel en su sitio girado de la carta, y `pdf::seal::draw_seal` pone esa transformación antes de dibujar los mismos glifos y la misma pastilla. Una sola cuenta, como antes, para todos los bordes.

### Una sola cuenta para pantalla y papel

Como con el `PagePlan` ([Motor de maquetación](Motor-de-maquetación)), la geometría es una:

- `text_line(text, lang)` coloca los glifos: para cada carácter, su id de glifo, su x en cuadratines y su avance, leídos del mapa de caracteres y de las métricas de la letra al peso del sello. **Sin kerning ni maquetación de texto**, a propósito: el pintor de imágenes (tiny-skia) y el escritor del PDF (krilla) dibujan la misma `TextLine`, así que no pueden discrepar por depender de dos maquetadores.
- `rect(line, width, height, spot)` devuelve, en la unidad que use quien llama (píxeles en una imagen, puntos en el PDF), el cuadratín, el comienzo del texto y la línea base, el rectángulo de la pastilla y el de la tinta. Todo es fracción de la medida de la carta, así que una miniatura de 244 px y una impresión a 900 PPP ponen el sello en el mismo sitio relativo.
- `paint(img, lang)` (imágenes) y `pdf::seal::draw_seal` (PDF) dibujan la misma `TextLine` en el mismo `Rect`; la pastilla es el mismo camino de `pill()` (lista de `Stroke`) en los dos.

En el PDF, la colocación se decide al preparar cada imagen: `seal::placements(bytes, width_mm, bleed_mm, langs, origin, style)` decodifica la imagen preparada, le quita el sangrado y pasa `place_styled` una vez por idioma con el `PrintSettings.seal` del mazo. La misma imagen puede salir en casillas de idiomas distintos, y el ancho del texto cambia dónde cabe, así que `RenderOrder.languages` de `commands/export.rs` junta los idiomas de cada clave de imagen. Si para una casilla no hay colocación calculada, la exportación usa `SPOTS[0]` con pastilla, lo seguro sobre cualquier fondo.

`place` mira siempre la carta a la misma medida: antes de medir, reduce la imagen a `LOOK_WIDTH` (400 px de ancho, filtro `Triangle`), le llegue a la resolución que le llegue. Una miniatura (146–745 px) y una imagen de impresión (300–900 PPP) miden así los mismos píxeles y eligen el mismo sitio y el mismo fondo, aunque un fondo esté justo en el umbral de liso. Por qué: es la misma regla que la de una sola geometría para pantalla y papel; la vista previa tiene que enseñar el sello justo donde saldrá impreso, y medir a cada resolución dejaría que pequeñas diferencias de detalle llevaran a las dos a elegir distinto.

### La línea de la hoja

`pdf::seal::sheet_baseline(page)` centra «Hecho con Tapete · No a la venta» (6 pt, gris 120) en el margen de abajo, por debajo del sangrado de todas las cartas y de todas las guías de corte, si ese margen mide al menos 3,2 mm; si no, en el de arriba; si tampoco cabe, la página va sin línea (las cartas siguen llevando su sello). Va en el idioma de la app porque le habla a quien tiene la hoja en la mano, mientras que el sello de la carta sigue a la carta.

## Qué idioma lleva cada carta

`seal::card_language(card, lang_deck)`:

1. Una carta diseñada (`card.design` existe): el idioma de diseño del deck (`PrintSettings.designLang`), el idioma en el que se pinta la carta.
2. Si no, el idioma de la imagen: `CardMeta.imageLang` (las imágenes propias lo dicen aparte) y luego `CardMeta.lang` (el de la impresión).
3. Si no se sabe ninguno, el idioma de diseño del deck.

`seal::language(código)` pasa un código de Scryfall o de la interfaz a `DesignLang`; lo que no es uno de los 15 (latín, hebreo, pirexiano…) va en inglés. `layout::plan` guarda el resultado en `Slot.seal` (las dos caras y el reverso de una carta llevan el idioma de la carta), así que ni la pantalla ni el PDF deciden: `SlotView` pasa `slot.seal` y la exportación usa `slot.seal`. Los PNG de diseños usan el idioma de cada tarea (`t.lang`).

La línea de la hoja usa el idioma de la interfaz: `exportTo` (`src/features/export/actions.ts`) manda `lang: readLanguage()` y `export_pdf` lo convierte en `DesignLang` con `seal::language` (inglés si falta o no se conoce).

## Letras

| Idiomas | Letra | Por qué |
|---|---|---|
| Latín y cirílico (11 idiomas) | Montserrat, la variable que ya va incrustada en `assets/fonts/Montserrat-Variable.ttf`, a peso `WEIGHT = 600` (o `THIN_WEIGHT = 400` con el aspecto fino) | La instancia de fábrica de la variable es la de peso 100, demasiado fina para 5 pt en papel; 300 también se pierde en papel, así que el fino se queda en 400. `location` pone `wght` para métricas y contornos (lo lleva `TextLine.weight`), y el PDF incrusta una instancia por cada peso usado con `Font::new_variable(.., [("wght", w)])` (`pdf::seal::Fonts` las guarda por idioma y peso). |
| Japonés, coreano, chino simplificado y tradicional | `assets/seal/seal-{ja,ko,zhs,zht}.ttf`: recortes de Noto Sans JP/KR/SC/TC, ya a peso 600, de unos 7 KB cada uno | Montserrat no tiene glifos CJK, y las Noto CJK enteras (de 10 a 18 MB cada una) se bajan aparte y solo cuando hacen falta (`cjk_fonts.rs`). El sello tiene que salir siempre, así que van compilados en la app recortes mínimos con solo los caracteres de los textos del sello. |

`scripts/seal-fonts.py` saca los recortes con fontTools: baja las mismas Noto fijadas que `src-tauri/assets/cjk-fonts.json` (commit fijo de google/fonts, con SHA-256 comprobado), las instancia a peso 600, deja solo los caracteres de los textos `card` y `sheet` de ese idioma y escribe `seal-<lang>.ttf` y `Noto-CJK-LICENSE.txt` (OFL). El resultado es reproducible. El uso está en su cabecera:

```sh
python3 -m venv /tmp/ft && /tmp/ft/bin/pip install fonttools==4.55.3
/tmp/ft/bin/python -I scripts/seal-fonts.py <folder deckIds las downloads>
```

**Hay que volver a pasarlo cada vez que cambie un texto `ja`, `ko`, `zhs` o `zht` de `texts.json`**: un carácter nuevo no tendría glifo en el recorte. El test `all_fifteen_languages_have_text_and_glyphs` falla si pasa.

## Cachés y huellas

- `RenderSpec.seal` es `Option<DesignLang>` con `skip_serializing_if = "Option::is_none"`. `RenderSpec::key()` saca la huella del JSON de la especificación, así que una sin sello se serializa igual que antes y conserva su clave: las miniaturas y renders de antes siguen valiendo y `PIPELINE_VERSION` no cambió. Una miniatura de hoja con sello tiene otra clave que la miniatura sin sello de la misma imagen usada en otro sitio (listas, variantes), así que las dos conviven en `app_cache_dir/renders/`.
- Con `seal` puesto, `passthrough()` es falso (cambian los píxeles), y `render_rgba` / `render_from_image` pintan el sello en la carta a su medida de corte **antes** de añadir el sangrado, así que nunca cae en lo que se corta.
- Los diseños no cambian de huella: el sello se pinta después del motor del diseñador, sobre la imagen terminada, y no forma parte del diseño efectivo, así que las vistas previas y las cachés de diseños no se tocan.
- `PreviewParams.seal` es opcional (`#[ts(optional)]`, `serde(default)`), así que las URL `/r/` de antes siguen siendo válidas.
- El aspecto va en `RenderSpec.seal_style` con `skip_serializing_if = "SealStyle::is_factory"`: el de fábrica conserva todas las claves de antes, y otro aspecto tiene sus propias miniaturas. La miniatura de la hoja lo recibe en `PreviewParams.seal_style` (`slot-view.tsx` manda `settings.seal`); `card_image.rs` usa el `PrintSettings.seal` del mazo, y la exportación a PNG de diseños lo recibe como parámetro de `design_export_png` (el del mazo, desde `png-dialog.tsx`).

## Recorrido

```mermaid
flowchart TD
    D["Deck"] --> P["layout::plan"]
    P -->|"seal::card_language"| S["Slot.seal (DesignLang)"]
    S --> SV["SlotView (slot-view.tsx)"]
    SV -->|"PreviewParams.seal"| R["tapimg:// /r/ → AppState::thumbnail"]
    R -->|"thumbnail_spec: RenderSpec.seal = Some"| RR["render_rgba: encuadre, retoques, bordes, seal::paint, sangrado"]
    RR --> TH["miniatura de la hoja con el sello pintado"]
    S --> EX["export_pdf(deck, path, zip?, lang)"]
    EX --> EN["render_order: slot_spec (seal: None) + RenderOrder.languages"]
    EN --> PR["render_for_pdf / render_design_for_pdf (el JPEG puede pasar tal cual)"]
    PR -->|"seal::placements (quita el sangrado, place por idioma)"| CO["Placement por (clave de imagen, idioma)"]
    CO --> CP["pdf::compose: SheetCell { image, seal }"]
    CP --> DS["draw_slot y luego draw_seal (texto vectorial)"]
    CP -->|"PdfMeta.sheet = idioma de la app"| DL["draw_sheet_line"]
    DS --> PDF["PDF"]
    DL --> PDF
```

## Tests

| Test | Fichero | Qué vigila |
|---|---|---|
| `all_fifteen_languages_have_text_and_glyphs` | `tapete-core/src/seal.rs` | Cada idioma tiene los dos textos, llevan «Tapete» y cada carácter tiene glifo con avance en su letra (pilla un recorte CJK desfasado). |
| `fits_a_card_without_squeezing_and_far_from_cut` | `seal.rs` | En cada idioma y cada `Position`: dentro de la carta con margen a los lados, lo que baja a 0,5 mm o más del corte, lo más alto por debajo de la línea del artista, cuadratín nunca por debajo de ~4 pt. |
| `language_of_a_card` | `seal.rs` | Los códigos pasan a `DesignLang`; los desconocidos o ausentes, a inglés. |
| `on_flat_border_goes_alone_with_contrast` | `seal.rs` | Borde oscuro liso → texto blanco; claro → negro; los grises incómodos siguen sin pastilla. |
| `over_art_goes_in_a_pill` | `seal.rs` | Un fondo con detalle lleva pastilla. |
| `low_footer_finds_a_lower_spot` | `seal.rs` | Una raya de texto donde iría el de siempre lo manda a un sitio más bajo que no la toca. |
| `painting_changes_only_the_seal_strip` | `seal.rs` | Pintar solo cambia píxeles dentro de la caja del sello (español, japonés, ruso). |
| `the_factory_look_is_the_default_and_is_not_written` | `seal.rs` | Un `SealStyle` vacío se lee como el de fábrica y el tamaño siempre queda entre el 80 y el 150 %. |
| `every_fixed_spot_stays_on_its_edge_at_every_size` | `seal.rs` | Cada sitio fijo, idioma, peso y tamaño (80, 100, 150 %): dentro de la carta, en el 8 % exterior de su borde, vertical en los laterales y horizontal arriba y abajo. |
| `size_and_weight_change_the_line` | `seal.rs` | El peso fino estrecha la línea latina y deja la CJK como está; el tamaño escala el cuadratín. |
| `a_fixed_spot_and_the_pill_are_kept` | `seal.rs` | Un sitio fijo se respeta, con contraste sobre un borde liso y con pastilla sobre el arte; `pill` obliga a la pastilla. |
| `on_the_sides_only_that_strip_changes` | `seal.rs` | Pintado en un lateral, solo cambia la franja de ese lateral, centrada a lo largo del borde. |
| `the_frame_turns_the_same_for_box_and_transform` | `seal.rs` | `Rect::to_card` y `Rect::transform` coinciden en todos los bordes. |
| `bleed_image_placement_matches_the_card` | `seal.rs` | `placements` quita el sangrado antes de mirar. |
| `same_input_gives_same_pixels` | `seal.rs` | Pintar es determinista. |
| `thumbnail_and_pdf_choose_the_same` | `seal.rs` | Miniaturas de 146, 244, 488 y 745 px de una carta de 1488 px eligen la misma colocación que la carta entera. |
| `with_seal_only_the_bottom_strip_changes` | `tapete-core/src/imaging/pipeline.rs` | Con sello la clave cambia, ya no hay `passthrough` y solo cambia el 4 % de abajo. |
| `each_card_gets_its_seal_and_each_sheet_its_line` | `tapete-core/src/pdf/compose.rs` | Un objeto de texto por casilla más uno por página, el JPEG incrustado igual y una sola vez, «Tapete» se puede extraer, un relleno más por carta con pastilla, bytes deterministas. |
| `sheet_line_sits_in_the_margin` | `pdf/compose.rs` | La línea de la hoja queda en el margen, por debajo de cartas y guías. |
| `seal_goes_on_thumbnail_and_never_into_pdf_image` | `src-tauri/src/render.rs` | `thumbnail_spec` lleva el sello solo si se pide; `slot_spec` nunca lo pinta. |
| `export_twenty_cards_in_duplex` | `src-tauri/src/commands/export.rs` | La exportación de verdad: cada página tiene un texto por casilla (anversos y reversos) más su línea de hoja, y «Tapete» está en el texto. |
| «sends the store snapshot, not what is saved» | `src/features/export/__tests__/actions.test.ts` | La pantalla manda `lang` a `export_pdf`. |

## Por dónde empezar para ampliarlo

- Cambiar un texto: editar `texts.json`; si es de `ja`, `ko`, `zhs` o `zht`, volver a pasar `scripts/seal-fonts.py` y subir los recortes nuevos.
- Cambiar el tamaño o los sitios: `SIZE` y `SPOTS` en `seal.rs`, sin romper `fits_a_card_without_squeezing_and_far_from_cut`. Un sitio fijo nuevo es una variante de `SealPosition` y su `spot()`, sin romper `every_fixed_spot_stays_on_its_edge_at_every_size`. Como la colocación sale de fracciones de la carta, pantalla y PDF siguen solos.
- Una salida nueva que escriba imágenes de cartas para guardar o imprimir tiene que llevar el sello (`seal::paint` sobre la carta recortada, o `RenderSpec.seal`); una vista de trabajo nueva, no.

## Véase también

- [Imagen y PDF](Imagen-y-PDF)
- [Exportación](Exportación)
- [Vista previa en vivo](Vista-previa-en-vivo)
- [Motor de maquetación](Motor-de-maquetación)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [Internacionalización](Internacionalización)
- [Índice de ficheros](Índice-de-ficheros)
