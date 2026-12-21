# Motor del diseñador

[English](Designer-Engine) · **Español**

El motor del diseñador es la parte de `tapete-core::design` que convierte un diseño efectivo en píxeles: el modelo de datos, el resolvedor del diseño efectivo y la huella de renderizado, la composición del texto con `parley`, el pintado de glifos con `tiny-skia`, los símbolos y el pintor por cara de `render.rs`. Las cartas de varias piezas (partidas, flip, meld…) se montan encima y se tratan en [Composición del diseñador](Composición-del-diseñador).

Para los conceptos (`CardDesign`, `Collection`, carta > colección > fábrica) lee primero [Visión general del diseñador](Visión-general-del-diseñador).

## Superficie pública

Ruta del crate: `src-tauri/crates/tapete-core/src/design/`.

| Elemento | Dónde | Significado |
|---|---|---|
| `effective(d, collection) -> EffectiveDesign` | `effective.rs` | Resuelve carta > colección > fábrica. En las cartas de dos caras impresas (`printed_faces > 1`), cada cara con `FaceDesign.settings` tiene además su propio `EffectiveDesign` en `faces[i]`: `CardDesign::for_face(i)` pone los `FaceSettings` de la cara (estilo, estilo y variante del pack, marco, emblema, opciones) en lugar de los de la carta y lo resuelve igual, así cada campo sigue cayendo a la colección y a la fábrica. `EffectiveDesign::for_face(i)` lo devuelve (o el de la carta). `render` y `render_overlay` lo llaman justo tras acotar `face`; `fingerprint` calcula solo el diseño efectivo de esa cara (sin los ajustes de las demás, así que cambiar uno no repinta la otra, y los diseños sin ajustes propios conservan sus huellas de antes: los dos campos no se escriben si están vacíos). La app (`paint.rs`) toma también el pack de `for_face(face).frame.pack`. Las maquetaciones compuestas (partidas, Secuela, flip…) son una sola cara impresa y lo ignoran. |
| `fingerprint(e, lang, face, resources) -> String` | `effective.rs` | Clave de renderizado: SHA-256 en hexadecimal. |
| `Engine::factory_default()` | `render.rs` | Estado de composición tipográfica por hilo: `Fonts` (letras) más un `Typesetter`. Carga las letras integradas. |
| `Resources { pack, symbols, images }` | `render.rs` | Lo que toma prestado un renderizado: el `Pack` de marcos, los `Symbols` y un proveedor de `ImageSource`. |
| `trait ImageSource { fn image(&self, blob) -> Option<Arc<RgbaImage>> }` | `render.rs` | El core nunca lee del disco; quien llama aporta las imágenes ya decodificadas. `NoImages` es la implementación vacía. |
| `render(engine, e, face, lang, assets, card, width_px, output) -> Result<Render, DesignError>` | `compose.rs` (reexportada desde `render.rs`) | Pinta una cara impresa. `Render { image: RgbaImage, warnings: Vec<DesignWarning> }`. |
| `render_overlay(...) -> Option<OverlayLayer>` | `compose.rs` | La carta sin su ilustración, sobre transparencia, más el lugar donde va la ilustración. Para arrastrar la ilustración en vivo. |
| `RenderTarget::{Screen, Print}` | `render.rs` | Pantalla: esquinas redondeadas y transparentes. Impresión: opaca, esquinas rectas (la guillotina las redondea; el sangrado repite el borde). |
| `shrunk(img, side)` | `render.rs` | Reduce una ilustración a un máximo de `side` px en el lado largo (la imagen que mueve la vista previa en vivo). |
| `Fonts::{new, load, load_emoji, set_fallbacks, load_cjk, has, has_writing_system}` | `fonts.rs` | Catálogo de letras; `load_emoji` registra la letra de emoji en color como la familia genérica de emoji; `set_fallbacks` y `load_cjk` registran respaldos por escritura (véase más abajo). |
| `engine_texts`, `language_types` | `engine_texts.rs`, `language_types.rs` | Palabras fijas que pinta el motor y líneas de tipo sin red, por idioma de diseño (véase la sección «Idiomas de diseño»). |
| `Symbols`, `CustomSymbols` | `symbols.rs` | SVG de símbolos de Scryfall y símbolos propios del pack. |

Dependencias (`src-tauri/crates/tapete-core/Cargo.toml`): `parley` (maquetación/composición), `skrifa` (contornos de glifos), `tiny-skia` (rasterizador), `resvg` (SVG: marcos y símbolos), `fast_image_resize` (Lanczos3 y reescalado de píxeles), `image`, `regex`, `sha2`.

## La tubería de un vistazo

```mermaid
flowchart TD
  A["effective(): EffectiveDesign"] --> B["compose::render: elegir CardLayout + Body"]
  B --> C["paint_face (render.rs): una cara en un Canvas"]
  C --> C1["elección de color: frame_colors + Tones + vars"]
  C1 --> C2["ajuste del texto de reglas: bodies::fit, caja dinámica"]
  C2 --> C3["capas de fondo, ilustración, window_svg"]
  C3 --> C4["capas del pack: capas con condiciones when"]
  C4 --> C5["textos: coste, título, tipo, etiqueta, emblema, reglas, F/R, pie"]
  C5 --> D["máscara de esquinas, from_pixmap: RgbaImage + warnings"]
```

## `model.rs`: el contrato

Véase [Visión general del diseñador](Visión-general-del-diseñador) para la tabla de tipos. Detalles relevantes para el motor:

- `FineTuning::clamped()` lo limita todo: desplazamientos a +-`MAX_NUDGE_MM` (3 mm); `rules_box_opacity` a 0..1; `art_radius` a 0..20 mm; `card_radius` a 0..6 mm; `art_fade` a 0..`MAX_FADE_MM` (25 mm); `art_fade_extension` a 0..`MAX_FADE_EXTENSION_MM` (35 mm); `rules_box_height` a +-`MAX_BOX_HEIGHT_MM` (10 mm); tamaños de texto (y `cost_size`, los símbolos de maná, que comparten el rango) a `MIN_TEXT_SCALE..MAX_TEXT_SCALE` (0,5..1,6); interlineado a `MIN_LINE_SPACING..MAX_LINE_SPACING` (0,7..1,6). `effective` lo aplica siempre.
- Constantes del estrechado del título: `DEFAULT_SQUEEZE_MIN` 0,65, rango `SQUEEZE_MIN_FLOOR` 0,55 a `SQUEEZE_MIN_CEILING` 0,75, `DEFAULT_SQUEEZE_BASE` 1,0.
- Variantes de `DesignWarning`: `NoOfficialText`, `TextDoesNotFit { slot, excess }`, `TitleShrunk { slot }`, `RulesEdited`, `MissingName`, `FontNotFound`, `MissingSymbols`, `PackWithoutLayout`, `StyleNotInPack`, `UnknownLayout`, `CollectionLost`, `NoRibbon`, `MissingFonts { lang }`.
- Los valores por idioma (`DesignLang`, `ByLang<T>`, `FaceData.printed_names`, `CardData.textless`) se describen en la sección «Idiomas de diseño».
- Los nombres serializados van en inglés desde la 4.1.2. Los que escribía la 4.1 se siguen leyendo con alias de serde (`estiloPack`, `variantePack`, `ajustes`, `sinTexto`, `textoNoCabe`…), y los símbolos de pie `{PINCEL}` y `{ESTRELLA}` se siguen dibujando (`symbols.rs` → `house`).
- Tests: `model.rs` hace ida y vuelta de un diseño de dos caras, comprueba que el mazo de 108 cartas se queda por debajo de 2 MB de JSON (`size_of_a_designed_deck`), comprueba que un JSON de `DeckCard` anterior a la 2.0 se sigue leyendo sin la clave `design` (`a_1x_card_reads_the_same_and_writes_no_design`) y lleva los tests de compatibilidad de idiomas listados más abajo.

## `draft.rs` (core): el texto antes de pintar

No confundir con `src-tauri/src/design/draft.rs` (el constructor de la app que pasa de Scryfall a `CardData`, véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)). El del core es lógica de texto pura:

- `effective_rules(d, face, lang)`: el texto de reglas que se pinta. Un `rules_override` escrito a mano manda, pero el nombre original de la carta se sigue sustituyendo por el temático.
- `substitute_names(text, renames, known, spanish)`: sustituye cada nombre original (primero los nombres completos, del más largo al más corto, luego sus formas cortas, como la parte anterior a la coma) por el nombre temático **de la cara a la que nombra**: el dorso de una carta que se transforma dice «Se transforma de …» con el nombre temático del anverso. Una cara sin nombre temático conserva el original. Una forma corta que también es un trozo del nombre de otra cara («Itlimoc» en «Growing Rites of Itlimoc») no se sustituye, porque dejaría medio nombre. Solo palabras enteras (`replace_word`). Usa caracteres marcadores de uso privado para que un nombre ya sustituido nunca se sustituya dos veces. En español, `drop_articles` quita el artículo delante del nombre sustituido (`del` pasa a `de`, `al` pasa a `a`, se eliminan `el/la/los/las`) porque el nombre temático suele ser el de un personaje, no el de un objeto.
- `original_names(card, face, lang)` da los nombres que se buscan, cada uno con su cara: el inglés, el impreso en ese idioma (`FaceData::printed_name(lang)`) y el deducido. La regla de los artículos solo se aplica con `DesignLang::Es`.
- `deduced_name(card, face, lang)`: Scryfall da en algunas impresiones el nombre en inglés con las reglas traducidas, así que el nombre impreso no está en el texto. Se deduce de las propias reglas, lo que también arregla los diseños ya guardados, y solo cuando no hay duda: el nombre completo aparece al menos dos veces en inglés, una de sus palabras propias aparece las mismas veces en el texto traducido y, al comparar esos sitios, se ve dónde empieza y dónde acaba el nombre. Si no, el texto conserva entero el nombre original.
- `names_depend_on_face(design, lang)`: si alguna cara nombra a otra o tiene un nombre deducido. `effective::fingerprint` añade entonces `|names-by-face`, así que solo se repintan esas cartas.
- `effective_name`: el nombre temático de ese idioma (`FaceDesign::texts(lang)`); si no, el impreso en ese idioma (`FaceData::printed_name(lang)`); si no, el inglés. `original_name_of`: todos los nombres de las caras unidos con ` // `.
- `spanish_type_line(en)` (con la gramática española) y `translated_type_line(en, lang)` (primero `language_types::type_line_in`, que también cubre el español, y después la gramática española; `None` en inglés o si no se saben los tipos) montan una línea de tipo sin red. Un subtipo que no se sabe se queda en inglés («Creature — Eldrazi» pasa a «Criatura — Eldrazi»), porque una línea casi traducida es mejor que una entera en inglés. `fix_types` solo escribe una línea que difiere de la inglesa. `fix_types(card, lang)` rellena el tipo de las caras que aún lo traen en inglés (diseños guardados antes de saber traducirlo); `fix_spanish_types` es el atajo en español.
- `next_number` / `number`: numeración del pie, `0001...` para cartas y `T001...` para fichas, por encima del más alto que ya haya en el mazo.

## `fonts.rs`: letras sin el sistema

`Fonts` envuelve un `parley::FontContext` construido con `CollectionOptions { shared: false, system_fonts: false }`. Solo existen las letras que se pasan a `load(Vec<u8>)` (TTF/OTF, incluidas las variables). Motivo: una carta debe verse igual en todas las máquinas, y una letra del sistema que falte nunca debe cambiar la maquetación en silencio.

- Letras integradas (`FACTORY_FONTS` en `render.rs`, con `include_bytes!` desde `assets/fonts/`): Spectral Regular/Italic/SemiBold/Bold y Montserrat (variable). Sus licencias están al lado (`Spectral-LICENSE.txt`, `Montserrat-LICENSE.txt`).
- Letra de emoji (`EMOJI_FONT` en `render.rs`): Noto Color Emoji en COLRv1 (`assets/fonts/Noto-COLRv1.ttf`, el fichero `2D/fonts/Noto-COLRv1.ttf` de `googlefonts/noto-emoji` en un commit fijo cuyo SHA-256 se anota junto a la constante, unos 5 MB; OFL 1.1, licencia en `Noto-COLRv1-LICENSE.txt`). `Engine::factory_default` la carga con `Fonts::load_emoji`, que la deja como `GenericFamily::Emoji`. `parley` ya pide esa familia cuando un clúster es un emoji (secuencias ZWJ, tonos de piel, banderas, `U+FE0F`), después de la familia del texto, así que ninguna letra del texto tiene que traer emoji y una carta nunca muestra un recuadro vacío en su lugar. Va incluida (no se descarga) porque un emoji puede aparecer en cualquier texto de cualquier carta. Caladea está en `assets/fonts/` solo como fixture de tests (tests de `fonts.rs` y `resources.rs`).
- **Respaldo de latín y cirílico.** `Engine::factory_default` llama a `Fonts::set_fallbacks(&["Spectral", "Montserrat"])`, que añade esas familias como respaldos de fontique para las escrituras `Latn` y `Cyrl`. Una letra de un pack o importada sin «ș», «ł» o el alfabeto cirílico toma solo esos caracteres de las letras de la casa en vez de pintar cuadrados; lo que la letra pedida sí tiene no se toca. Las de la casa cubren el latín de todos los idiomas de la app y el cirílico ruso y ucraniano.
- **Letras CJK.** El japonés, el coreano y el chino necesitan letras demasiado grandes para incluirlas (Noto Sans JP/KR/SC/TC, que baja la app; véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)). `Fonts::load_cjk(data, writing_system)` registra una como respaldo de sus escrituras con su idioma (`ja`, `ko`, `zh-Hans`, `zh-Hant`) y también sin idioma, así el mismo ideograma sale con la forma japonesa o china según el locale del texto, y un ideograma suelto en una carta de escritura latina sigue teniendo letra. `has_writing_system(e)` es siempre cierto para `WritingSystem::Latin`/`Cyrillic` y para una escritura CJK en cuanto su letra está cargada; si es falso, el pintor da `DesignWarning::MissingFonts { lang }`.
- Las letras importadas y descargadas las carga la app en el `Engine` de cada hilo (`DesignResources::with_engine` en `src-tauri/src/design/resources.rs`, que se reconstruye cuando cambia el contador de «generación» de letras). Los ids de letra son el SHA-256 del fichero. Véase [Packs de marcos](Packs-de-marcos) para el catálogo OFL descargable.
- Una colección puede pedir otra familia para el título o las reglas (`font_title`, `font_rules`) y otros grosores (`Weights`). Si no está cargada, `DrawnCard::font_without_weight` recurre a la letra del pack y registra `DesignWarning::FontNotFound`.
- Eso se eligió para el pack de la colección. Cuando la carta lleva marco propio con otro pack (`EffectiveDesign::other_pack`, que solo se escribe si es verdadero para que las huellas de antes no cambien), `DrawnCard::font` lo ignora en cada papel cuya letra del pack no es la de la casa (`has_own_font`: Spectral en los textos, Montserrat en el pie). Así una carta Balatro en una colección preparada para los marcos Original usa la letra pixelada del pack, mientras que entre la casa y Original se conservan las letras de la colección, porque los dos packs usan las de la casa.

## `text.rs`: texto enriquecido y maquetación

1. **Análisis a `Paragraph`s** (`Vec<Fragment>`, `Fragment::Text { text, italic }` o `Fragment::Symbol`):
   - `rules(text)`: un párrafo por línea. El texto entre paréntesis va en cursiva (texto recordatorio); `{X}` se convierte en símbolo; `[[word]]` marca un tramo resaltado; la «palabra de habilidad» corta antes de ` — ` al principio de una línea (como mucho 4 palabras, sin `{ : ( . , •`) pasa a cursiva y con color (`ability_word`).
   - `flavor(text)`: texto de ambientación, todo en cursiva.
   - `with_symbols(text)`: solo símbolos (línea de tipo, pie). `plain(text)`: texto plano.
   - Los tramos de resaltado y de palabra de habilidad usan marcadores de uso privado (`HIGHLIGHT`, `ABILITY`), que se quitan en `typeset` y se pintan con los colores `textColors` del pack si los tiene; si no, los marcadores desaparecen y el texto sale del color normal.
2. **`Typesetter::typeset(fonts, paragraph, style, width)`** maqueta un párrafo con `parley`: familia/tamaño/grosor/altura de línea por defecto, numerales alineados forzados (`"lnum"`, más `"smcp"` para versalitas), cursivas como rangos, tramos de color, luego `break_all_lines(width)` y `align`. `width = None` significa una sola línea.
   - Los símbolos son **cajas en línea** de lado `style.size * SYMBOL_SIDE` (0,80), con hueco `SYMBOL_GAP` (0,05), bajadas `SYMBOL_DROP` (0,09) por debajo de la línea base. Los símbolos consecutivos (`{2}{U}{U}:`) forman **una sola caja** con la puntuación final (`: , . ; )`) unida como un `TextBlock` anidado (`SymbolGroup.tail`), de modo que un coste nunca se parte entre líneas.
   - `Typesetter.locale` (`Option<parley::Language>`) se pasa a `parley` como idioma del texto: elige entre las formas japonesas o chinas de los glifos y las formas locales. `compose::prepare` lo pone desde `DesignLang::locale()` solo en los idiomas que no son el español ni el inglés; en esos dos se queda en `None`, así su maquetación (y sus píxeles) siguen exactamente como antes de haber más idiomas.
   - `Typesetter.substitutions` es una lista de pares (carácter, reemplazo) tomada del mapa `substitutions` del pack (`compose::prepare`), para los caracteres que a la letra de un pack le faltan.
3. **`TextStyle`** (familia, grosor, tamaño en px, `line_spacing`, color, `TextAlign`, `small_caps`, `highlight`, `ability`) es el estilo listo para pintar. `TextBlock` es un párrafo ya maquetado (`width`, `height`, `base`, más `last_line_width()`).
4. **Ajuste**:
   - `fitted_line_with_base` (título y línea de tipo): véase [Estrechado del título y de la línea de tipo](#estrechado-del-título-y-de-la-línea-de-tipo) más abajo.
   - `typeset_rules`: apila los párrafos de reglas y el texto de ambientación con `Spacing { paragraph: 0.32, flavor: 0.75 }` (múltiplos del tamaño de letra) y anota dónde va la línea divisoria entre reglas y ambientación.
   - `fit_rules`: si la caja es demasiado alta, reduce el tamaño de letra con búsqueda binaria en pasos de 0,1 pt (`step`) hasta `min_size`; en el mínimo aprieta la separación (`paragraph 0.12`, `flavor 0.45`) y, si aun así no cabe, devuelve el exceso en `FitResult.excess`.

## `paint.rs`: de glifos a píxeles

`paint_block(canvas, block, x, y, text_paint, symbols)` recorre las líneas de `parley`. Para cada tramo de glifos obtiene el contorno con `skrifa` **sin hinting** (funciona con letras variables mediante coordenadas normalizadas), acumula un camino de `tiny_skia` por tramo con el lápiz de contornos `Pen` y lo rellena con antialiasing. Detalles:

- `TextPaint { x_scale, color }`: `x_scale` es el factor de estrechado horizontal (el texto se condensa escalando x, no cambiando de letra); `color` sustituye el color del texto (se usa para la sombra).
- La cursiva sintética (`synthesis().skew()`) se aplica como una inclinación en el lápiz; la negrita sintética dibuja un trazo extra de `0.035 * size`.
- Las cajas en línea pintan sus símbolos mediante `Symbols::paint`; en modo sombra un símbolo se convierte en un círculo del color de la sombra. Los símbolos que faltan se devuelven como códigos (pintados en gris) y salen como `DesignWarning::MissingSymbols`.
- `paint_text_box` pinta una caja de reglas y el divisor de la ambientación; `has_glyph(data, c)` comprueba si una letra tiene un carácter.
- Glifos en color (emoji): antes de tomar un contorno, cada glifo se ofrece a `emoji::paint_glyph`, que pide a `skrifa` sus capas de color (`color_glyphs`) y las pinta en su sitio con un `ColorPainter` (`GlyphPainter` en `emoji.rs`). Usa la misma línea base, tamaño y `x_scale` que el texto. En modo sombra (`TextPaint.color`) todas las capas toman el color de la sombra.
  - **Pinceles**: colores sólidos de la paleta 0 de CPAL (`0xFFFF` = el color del texto) y degradados lineales, radiales y cónicos como shaders `LinearGradient` / `RadialGradient` / `SweepGradient` de `tiny_skia`. Casi todos los emoji de Noto llevan degradado. Un degradado que tiny-skia no puede construir (degenerado, radio negativo) cae al color medio de sus paradas (`mid`).
  - **Capas compuestas**: `push_layer` abre un `Pixmap` aparte del tamaño del lienzo; los rellenos van a la de arriba; `pop_layer` la funde sobre la de debajo (o el lienzo) con el `BlendMode` que corresponde al `CompositeMode` de COLR (`to_blend_mode`).
  - **Transformación del recorte y del pincel**: un recorte de glifo (`Clip::Glyph`) guarda la transformación que había al abrirlo. Noto mete después otra transformación para el degradado, así que el relleno pinta el contorno con la transformación del recorte y al shader solo le da la diferencia (la actual respecto a la del recorte). Usar la actual para el contorno lo movería.
  - `is_emoji(c)`: si la letra de emoji tiene `c` (y `c >= U+2190`; por debajo, cualquier letra de texto lo trae). Lo usa la huella del render (véase la sección «Huella del render y emoji»).

## `symbols.rs`: símbolos de maná

`Symbols` guarda `usvg::Tree`s ya analizados por código (`"T"`, `"2/U"`, `"W/P"`), con la clave `code()` (sin llaves, en mayúsculas). Los SVG de Scryfall los descarga y los guarda la app (comando `symbols_status`, se refrescan tras 30 días, `SYMBOLS_EXPIRY`); véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador). `Symbols::new()` incluye siempre dos iconos de pie integrados de `assets/icons/`: `{BRUSH}` (pincel) y `{STAR}` (estrella). El texto del pie asigna los caracteres `★` y `✎` a ellos.

`CustomSymbols` es la capa que aporta el pack (SVG o PNG por código, con el indicador `pixel` para escalar por vecino más próximo). `Symbols::with_custom(Arc<CustomSymbols>)` devuelve una vista donde los símbolos propios tapan a los de Scryfall; los códigos que el pack no tiene pasan a Scryfall. Los símbolos PNG se ajustan sin deformarse, centrados en el cuadrado.

## `render.rs`: pintar una cara

`paint_face(engine, e, lang, assets, style, warnings, options) -> Piece` pinta una cara en un `Canvas` (un `tiny_skia::Pixmap` más los factores mm a px `kx`, `ky` y el tamaño del lienzo en mm). Todo se especifica en milímetros sobre una carta de 63 x 88 (o el `size` propio del estilo); el lienzo convierte. Otro tamaño de carta del mazo (63,5 x 88,9 o 65 x 90 mm) solo cambia el lienzo en píxeles, así que la geometría de 63 x 88 se estira a él (`kx` y `ky` difieren en menos de un 1 %). La misma función pinta una carta normal, la mitad de una carta partida, la tira de secuela, un plano apaisado… porque lo que dibujar lo dicen `PieceOptions` (`face`, `body`, `transparent`, `width_px`, `height_px`, `indicator`, `other_face`, `no_footer`, `no_art`, `adventure`) y el `StyleDef` que se le pasa.

### Paso a paso

1. **Canvas.** `Canvas::new(w_mm, h_mm, width_px, height_px)`. Se rellena de negro opaco salvo que `options.transparent`.
2. **Elección de color.** `frame_colors` → `frame_choice`:
   - `FrameColor::Palette` / `Gradient` / `Custom` se toman tal cual.
   - `Auto`: un color de carta da su paleta; dos dan un degradado de los dos (en orden); tres o más dan `gold`; ninguno da `artifact` (el tipo contiene Artifact) o `colorless`. Una **tierra** incolora usa su identidad de color si la tiene (así una tierra dual sale coloreada); si no, la paleta `land`. Los colores de la cara mandan sobre los de la carta.
   - Las paletas (`PaletteDef`) se convierten en `Tones { light, mid, dark, tint, text_box, ink }`; un color propio se convierte en tonos aclarándolo/oscureciéndolo; un degradado mezcla los dos (`Tones::blend`). Una paleta que falta en el pack se renderiza gris.
3. **Modo de la caja de reglas.** Según `FrameOptions.rules_box` (`Auto` usa la `defaultBox` del estilo: `Tint` = tinte del color al 0,80 de opacidad, `Light` = caja clara al 1,0; `Dark` = casi negro 0,85; `Light` = crema 0,92; `Tint{hex}` = 0,80 con un hex de 6 dígitos; un `#rrggbbaa` de 8 dígitos usa su alfa como opacidad). El ajuste fino `rules_box_opacity` empuja la opacidad hacia 1 (el editor ya no lo ofrece: el único control de opacidad es «Opacidad del tinte», junto al color del tinte; un valor guardado antes sigue valiendo hasta «Restablecer todo»). La tinta del texto (`boxInk`) es blanca o la tinta de la paleta según la luminancia percibida de la caja.
4. **Variables SVG.** Un `BTreeMap<String,String>` (`vars`) con `defs` (los degradados) y los colores listados en [Packs de marcos](Packs-de-marcos), ampliado después con la geometría de la caja dinámica.
5. **Primero el texto de reglas.** El cuerpo se maqueta **antes** de pintar nada porque la caja de reglas, al crecer, mueve la barra del título y el borde de la ilustración:
   - `face_content` → un `Content` (texto plano, secciones con insignias o columnas de aventura; véase [Composición del diseñador](Composición-del-diseñador)).
   - **Caja dinámica** (el estilo tiene `text_box`): se prueba la altura «cómoda» (`comfort_height`) dejando que la letra se reduzca hasta el 75 % (`COMFORT_FONT_SCALE`) salvo que el usuario haya fijado un tamaño de reglas; si no cabe, se usa `max_height` con la letra completa y se reduce lo necesario hasta un suelo de 6 pt. Si la última línea chocaría con la caja de fuerza/resistencia, se sube el relleno inferior y se rehace el ajuste. La geometría resultante pasa a ser variables numéricas para las expresiones del pack (`yRules`, `rulesHeight`, `yType`) y variables SVG (`yRules`, `rulesHeight`, `yType`, `yType04`). **Trampa conocida:** `yRules` / `rulesHeight` significan el *área de texto* en las expresiones de hueco (`nums`) pero la *caja entera* en las `vars` de SVG.
   - **Caja fija** (sin `text_box`): se ajusta dentro del hueco `rules` (menos la tira de MDFC); el texto se centra verticalmente (`verticalAlign` puede cambiarlo).
   - Un desbordamiento en el suelo lanza `DesignWarning::TextDoesNotFit { slot: "rules", excess }` (mm).
6. **Capas de fondo** (`StyleDef.background`): se pintan bajo la ilustración. Se omiten con `no_art` (capa de arrastre en vivo), porque taparían la ilustración que la interfaz coloca debajo.
7. **Ilustración.** `paint_art(l, img, slot, framing)`:
   - Sin rotación: un recorte en un paso más reescalado Lanczos3 (`rescale` con `ResizeOptions::crop`). Zoom >= 1; los desplazamientos en [-1, 1] mueven dentro del margen sobrante de cada eje.
   - Con rotación: se escala hasta cubrir el rectángulo rotado y luego se dibuja con una transformación de rotación bicúbica.
   - Sin imagen: un degradado oscuro neutro (`no_art`), salvo que el estilo tenga capas `background`. El hueco puede usar variables de la caja para que la ilustración llegue hasta la barra de tipo.
   - El resultado se devuelve a quien llama como `Piece.art` (fracciones del lienzo) para `render_overlay`.
8. **Ventana de la ilustración** (`artWindow`): `window_svg` pinta de negro fuera de la ventana, con esquinas redondeadas (radio del estilo, o `FineTuning.art_radius`). Justo antes, el **difuminado de la ilustración** (`FineTuning.art_fade` o el `artFade` del estilo, más la extensión) se pinta encima de la ilustración.
9. **Capas del pack** (`DrawnCard::layers`). Cada `Layer` se omite salvo que su condición `when` se cumpla para los `Facts` (crown/pt/ribbon/emblem se fijan aquí, el resto sale de `facts_of`). Después:
   - Las capas `rulesBoxTint` pintan el tinte de caja pedido en su zona (`box_tint`) y nada más;
   - Las capas PNG (`png_layer`) resuelven `{color}`/`{color1}`/`{color2}` en la ruta (`Layer::png_for`), evalúan las expresiones de zona con las variables de la caja (una zona que referencia una variable que la carta no tiene se omite) y pintan con `png_fragment` (estirado completo; con `from`, solo ese trozo del PNG, en su mismo sitio salvo que `en` diga otro; con `mask`, recortado por el alfa de ese PNG) o `png_sliced` (`spans`: las franjas superior e inferior conservan las proporciones y solo se estira la del medio); la mezcla (`blend`) y la opacidad se aplican mediante `blend_paint`. El resultado a su medida lo guarda `png_images::fragment` (clave: huella del pack, ruta, trozo, máscara, medida y escalado), así que arrastrar el arte no repite el recorte ni la máscara; los efectos de color del marco (degradado, tinte propio) se aplican igual al trozo;
   - Las capas SVG se rellenan (`fill_template`) con las variables y se renderizan con `resvg` sobre todo el lienzo (`Canvas::svg`). Una capa que no se encuentra en el pack recurre a los ficheros del pack integrado.
   - Si el estilo tiene `artWindow.repaint` y el usuario fijó `art_radius`, las capas se dividen en `repaintAfter`: tras el primer grupo, `repaint_window` vuelve a pintar la ilustración (o negro) sobre las zonas donde la imagen del marco dibujó una curva ya cocida, y luego siguen las demás capas. Las zonas se repintan enteras, también junto a la barra de tipo cuando una caja dinámica corta la baja hasta ellas (recortarlas bajo la barra dejaba ahí la curva cocida de la imagen como una cuña negra); por eso el pack pone todas las capas que se mueven con `yType` (barra de tipo, caja) después de `repaintAfter`, y los extremos redondeados de la barra quedan encima.
10. **Textos**, en este orden: coste (`cost`: símbolos alineados a la derecha, con un círculo oscuro detrás de cada uno salvo que el pack tenga símbolos propios; el ancho del título se reduce para quedarse a la izquierda del coste cuando ambos están en la misma fila), indicador de cara (sol/luna/triángulos para transformables y MDFC, empuja el título a la derecha), título, cinta con el nombre original (`ribbon`), línea de tipo (ancho reducido por la etiqueta), etiqueta (`label`: rareza/legendaria/tipo de tierra básica), emblema (`image`, ajustado sin deformarse), símbolo de color de fullArt, contenido de reglas (`paint_content`) o salas de mazmorra (`paint_dungeon`), mano/vida de Vanguard, tira de la otra cara del MDFC (`other_face_strip`), fuerza/resistencia (o lealtad, o defensa; `pt_text`), pie (`footer`).
11. **Avisos** (falta el nombre, reglas editadas a mano, faltan las letras de la escritura, sin texto oficial en el idioma de diseño) se añaden y se devuelve la `Piece`.

Después, `compose::render` elimina los avisos duplicados, añade `MissingSymbols` (excluyendo los iconos integrados) y aplica la máscara de esquinas: `FineTuning.card_radius` cuando está fijado (pantalla e impresión), si no el `radius` del estilo en pantalla y recto en impresión. `from_pixmap` des-premultiplica a `RgbaImage`.

### Estrechado del título y de la línea de tipo

`DrawnCard::line(name, paragraph, max_width, squeeze)` → `fitted_line_with_base`:

1. Se maqueta el texto en una línea. La línea se estrecha siempre al menos hasta `squeeze_base` (el «estrechado mínimo» de la colección/carta, 1,0 = nada, solo para los huecos `title` y `card_type`).
2. Si aun así no cabe, se estrecha horizontalmente (`TextPaint.x_scale`) hasta `squeeze_min` (el límite, 55-75 %).
3. Si ni así cabe, se reduce el tamaño de letra lo justo y se informa `DesignWarning::TitleShrunk { slot }`.

Motivo de la decisión: condensar un poco los glifos conserva el tamaño de letra del pack y el aspecto de la carta; reducir es el último recurso. Los textos auxiliares (`centered_text`, `left_text`, usados por las insignias y la tira de MDFC) usan un límite fijo de 0,6.

### Ajustes finos (`FineTuning`)

Se aplican dentro de `DrawnCard::slot`, `text_scale`, `slot_text_style`, `paint_face` y `footer`:

| Campo | Efecto |
|---|---|
| `title`, `cost`, `type_line`, `emblem`, `pt`, `footer` (mm) | Se suman a la `y` del hueco (`DrawnCard::slot`). |
| `rules` (mm) | Se suma cuando se pinta el contenido de reglas (el hueco también mide la caja, así que no se mueve en `slot`). |
| `title_size`, `cost_size`, `type_size`, `rules_size`, `pt_size`, `footer_size` | Multiplican el tamaño de letra de ese rol (`text_scale`; la cinta sigue a `title_size`). `cost_size` escala el lado de los símbolos de maná en `DrawnCard::cost`: siguen pegados a la derecha y centrados en la altura del hueco, y el título gana el sitio que liberan (`cost_end`). Con `rules_size` fijado se omite la reducción de altura cómoda: la caja crece lo que haga falta y la letra solo baja si ni la caja máxima basta. |
| `rules_line_spacing`, `footer_line_spacing` | Multiplican la altura de línea / el paso de fila del pie. |
| `rules_box_opacity` | Véase el paso 3. |
| `art_radius`, `card_radius` | Radios de esquina (mm), véanse el paso 8 y la máscara de esquinas. |
| `art_fade` (mm) | Funde con negro el borde de abajo de la ilustración (`fade_bottom`, pintado encima de la ilustración y debajo de las capas del pack: suave al empezar y al acabar, y negro del todo 1,5 mm antes del final porque el marco suele tapar ese filo). `None` usa el `artFade` del estilo (el extendido de la casa: 12 mm con 7 mm de extensión); 0 lo apaga. |
| `art_fade_extension` (mm) | Cuánto sigue la ilustración por debajo de su ventana, perdiéndose (la variable `artExtension`, así que el negro del marco empieza ese tanto más abajo; el difuminado acaba ahí). Con un `art_fade` propio, la extensión es la propia (o ninguna); sin él, la propia si está fijada y, si no, la `artFadeExtension` del estilo. |
| `rules_box_height` (mm) | Sube (positivo) o baja (negativo) el borde de arriba de la caja de reglas; llega a los packs como la variable `boxRaise`. Caja dinámica: `max_height` y `comfort_height` crecen lo positivo, la altura pedida es la natural más el desplazamiento y, con un valor negativo, el texto se vuelve a encajar en la caja más baja (con la letra más pequeña si hace falta, nunca por debajo del relleno + 3 mm). Los marcos fijos (extendido y clásico de la casa) mueven con `boxRaise` su ilustración, su línea de tipo, su emblema y el borde de su caja. Los marcos de imagen lo ignoran, salvo los que declaran `text_box` (el pack Original, ver Packs-de-marcos); Balatro lo ignora. |
| `rules_box_dynamic` | `None` = como el marco: dinámica en el despejado de la casa, fija en el extendido y el clásico de la casa y en los tres estilos del Original (`GrowingBox.fixed_by_default`). `Some(true)`: dinámica en todos; en un marco fijo que usa `boxRaise` la caja se acorta sola cuando el texto es corto (`crop`, como mucho `MAX_BOX_HEIGHT_MM`, 10 mm) escribiendo un `boxRaise` negativo, reevaluando el hueco `rules` y reencajando el texto (se deshace si la caja no encogió de verdad). `Some(false)`: la caja se queda siempre en `max_height` (se salta el ajuste a la altura natural y se ignora `comfort_height`) y el texto de reglas se centra en vertical en ella, como en las cajas fijas (`fixed_growing_box` en `paint_face`; una caja que crece a su altura natural deja el texto arriba). Balatro no cambia. |

### Teñido de color para marcos de imagen (`FrameExtra`)

Los packs basados en imágenes (Original, Balatro) tienen un PNG por color en lugar de un SVG con degradado. Solo para las capas cuya ruta contiene `{color}`:

- `FrameExtra::Gradient(b)`: se pinta el PNG de la primera paleta y después el de la segunda con `fade_in_to_the_right` (rampa alfa del 35 % al 65 % del ancho de la carta).
- `FrameExtra::Tint(color)`: se toma el PNG *neutro* (`colorless`) y se le aplica `tint_image`, una mezcla tipo overlay guiada por la luminancia que conserva luces y sombras.
- `FrameExtra::Unchanged`: el PNG de la paleta elegida. Las cartas de dos colores en `Auto` se quedan en `gold` (`frame_key`), y también las piezas SVG dibujadas del marco (la cinta del nombre original, la cubierta de la corona…): cuando el estilo pinta el marco con un PNG de `{color}` (`is_image_frame`), `frame_colors_for` le da a `paint_face` la paleta `gold` sin segundo color, así que `#frame` no lleva degradado y todo va a juego. Un degradado elegido a mano se sigue fundiendo (el PNG también funde la segunda paleta).

### Cachés de PNG

`render::png_images` mantiene dos listas LRU de todo el proceso (`ORIGINALS`: PNG decodificados; `SIZED`: reescalados al tamaño exacto en píxeles), cada una con un tope de 160 MiB de RGBA. Las claves incluyen `Pack.fingerprint`, así que un pack modificado nunca reutiliza píxeles viejos. Repintar el mismo marco mientras se arrastra la ilustración cuesta, por tanto, solo la ilustración.

### Caja de reglas y ayudas de texto secundarias

`DrawnCard` expone `centered_text`, `left_text`, `symbols_in_row` y `draw_shape` (un fragmento SVG en milímetros que comparte los degradados de la carta). `bodies.rs` los usa para dibujar las insignias ([Composición del diseñador](Composición-del-diseñador)).

## Avisos que produce el motor

| `DesignWarning` | Lo lanza |
|---|---|
| `TextDoesNotFit` | el texto de reglas desborda en el suelo de 6 pt |
| `TitleShrunk` | el título/tipo tuvo que reducirse tras el estrechado |
| `MissingName` | no hay nombre temático para la cara y el idioma |
| `RulesEdited` | hay `rules_override` |
| `NoOfficialText` | el idioma de diseño no tiene impresión (`CardData::is_textless_in(lang)`: el español por `textless_es`, los demás por `textless`; siempre en rumano, polaco, neerlandés y ucraniano, que Scryfall no imprime); las reglas son el Oracle en inglés |
| `MissingFonts { lang }` | la escritura del idioma no tiene letra cargada (`Fonts::has_writing_system` falso: japonés, coreano o chino antes de bajar su letra) |
| `FontNotFound` | la letra de la colección no está cargada |
| `MissingSymbols` | código de símbolo sin SVG/PNG |
| `NoRibbon` | se pidió el nombre original en la cinta y el estilo no tiene hueco `ribbon` |
| `PackWithoutLayout`, `StyleNotInPack`, `UnknownLayout` | véanse [Composición del diseñador](Composición-del-diseñador) y [Packs de marcos](Packs-de-marcos) |
| `CollectionLost` | lo añade la app, no el motor |

## Idiomas de diseño

Un diseño se puede pintar en cualquiera de 15 idiomas. Los códigos son los de Scryfall y los mismos que los de la interfaz (`src/lib/languages.ts`), así el idioma de la pantalla, el de diseño y el de un mazo comparten claves.

| Elemento | Dónde | Significado |
|---|---|---|
| `DesignLang` | `model.rs` | `Es En Fr De It Pt Ro Pl Nl Ru Uk Ja Ko Zhs Zht`. `ALL` los lista en ese orden, que también decide el orden de las claves al guardar un `ByLang` y no se cambia. `code()` / `from_code()` (código de Scryfall), `has_printed_cards()` (falso en `Ro`, `Pl`, `Nl`, `Uk`: Scryfall no tiene cartas en ellos y las reglas salen del Oracle en inglés), `writing_system()` → `WritingSystem` (`Latin`, `Cyrillic`, `Japanese`, `Korean`, `SimplifiedChinese`, `TraditionalChinese`: qué letras hacen falta), `locale()` (BCP-47, p. ej. `zh-Hant-TW`). |
| `ByLang<T>` | `model.rs` | `es` y `en` siempre, más `others: BTreeMap<DesignLang, T>` aplanado en el mismo objeto. Se guarda como `{ "es": …, "en": …, "fr": … }`: `es` y `en` primero y siempre (la 2.5.x los exige e ignora el resto), los demás solo si existen, así un diseño que solo usa español e inglés se guarda byte a byte como antes. El `Deserialize` está escrito a mano y es tolerante: sin `es`/`en`, valores por defecto; un código desconocido (de una versión más nueva) se ignora. `get(lang)` cae al `en`; `get_mut(lang)` crea la entrada; `has(lang)` dice si tiene valor propio. `ts-rs` no sabe aplanar un mapa genérico, así que `others` va con `#[ts(skip)]` y la pantalla lee y escribe las claves de más con `src/lib/by-language.ts`. |
| `FaceDesign::texts(lang)` | `model.rs` | Los textos de la cara en `lang`. Los idiomas que no son el español ni el inglés **no** caen a los textos ingleses: sin textos propios, el nombre es el impreso y las reglas las oficiales (la app copia el nombre temático a un idioma nuevo al elegirlo). `has_manual_rules()`: algún idioma tiene `rules_override`. |
| `FaceData.printed_names` | `model.rs` | Nombre impreso por código en los demás idiomas (`printed_name_es` se queda para el español, así lo sigue leyendo la 2.5.x; el inglés es `name`). Se lee y escribe con `printed_name(lang)` / `set_printed_name(lang, name)`. Vacío no se guarda. |
| `CardData.textless` | `model.rs` | Códigos de los demás idiomas sin impresión (`textless_es` se queda para el español). `is_textless_in(lang)`, `set_textless(lang, without)` (ordenado), `has_language(lang)` (es/en siempre; si no, se sabe que no hay impresión o todas las caras tienen reglas en ese idioma). |

Textos del motor que no son datos de carta:

- `engine_texts.rs`: `level_word(lang)` (la palabra de los niveles de un leveler, «NIVEL», «STUFE», «等级»…), `level_words()` (todas, para reconocer los rangos en cualquier idioma), `fuse_reminder(lang)` / `fuse_word(lang)` / `is_fuse_line(line)` (la palabra clave Fusionar y su recordatorio) y `footer_code(lang)` (el código `{lang}` de la plantilla del pie). En los idiomas con cartas impresas, las palabras salen de cartas reales en Scryfall (anotadas al lado); el rumano, el polaco, el neerlandés, el ucraniano y el Fusionar coreano no tienen fuente oficial. Los códigos del pie se comprobaron en cartas reales (`FR`, `DE`, `IT`, `JP`, `KR`, `CS`, `CT`, `RU`); el español sigue con `ES` aunque las cartas españolas imprimen `SP`, porque cambiarlo cambiaría todas las cartas españolas ya hechas.
- `language_types.rs`: líneas de tipo sin red para todos los idiomas de diseño menos el inglés (`type_line_in(en, lang)`). La línea en inglés siempre tiene un vocabulario cerrado (los catálogos de Scryfall: 7 supertipos, 19 tipos de carta y unos 500 subtipos), así que los datos son una tabla fija, no una petición. Tiene dos capas. (1) `assets/printed-types.json`, generado por `scripts/printed-types.mjs`: por cada idioma con cartas impresas, la parte de tipos entera en inglés → cómo la imprimió Scryfall («Legendary Artifact Creature» → «Criatura artefacto legendaria»; frases enteras, porque el orden, el género y el caso cambian por idioma), y cada subtipo suelto («Elf» → «Elfo»). Se lee una vez (`OnceLock`) y va dentro del binario; la app nunca llama a Scryfall para esto. Los subtipos que ninguna carta trae sueltos («Druid») se deducen de las líneas con varios («Elf Druid»). Hay que repetir el script cuando un set añada tipos: mezcla con el fichero que hay y guarda al acabar cada idioma. (2) Las tablas escritas a mano (`FR`, `DE`, …) con el separador y la unión de subtipos de cada idioma, y cada frase anota la carta real de la que sale; son la única fuente del rumano, el polaco, el neerlandés y el ucraniano (sin cartas impresas ni fuente oficial) y de los tipos que ninguna carta extranjera muestra (Token, Emblem, Dungeon, Conspiracy, Vanguard…). Orden: frase del JSON y luego la de la tabla; por subtipo, tabla, luego JSON y luego la palabra inglesa. El italiano cambia el orden con varios subtipos, así que los que no se saben van en el orden inglés (`joiner: None`). Si los propios tipos no se saben, da `None` (manda la impresión de Scryfall, o el inglés). El español no tiene tabla (`ES` solo da la unión de subtipos); `draft::spanish_type_line` queda como último recurso.
- `structure.rs`: los rangos de nivel (`level_words`), los niveles de clase y las cabeceras de caso («To solve», «À résoudre», «解明条件»…, de *Case of the Shattered Pact*) se reconocen en todos los idiomas impresos, así las secciones e insignias funcionan sea cual sea el idioma de diseño.

### Huella del render y emoji

`effective::fingerprint` calcula la huella de `own_language_only(e, lang)`: el diseño sin los textos de los idiomas que no se pintan, así editar un idioma nunca repinta otro. En español e inglés el diseño reducido es exactamente el de antes de haber más idiomas (también se quitan los demás), así que añadir idiomas no cambió sus huellas ni sus renders en caché. (Los nombres en inglés de la 4.1.2 sí cambiaron el diseño serializado y con él las huellas: esas cartas se repintaron una vez.) Si el diseño serializado lleva algún emoji (`emoji::is_emoji`), se añade `|emoji-noto` a la huella: cambiar de letra de emoji solo repinta las cartas con emoji, en vez de todas, como pasaría subiendo `ENGINE_VERSION`. El mismo recurso marca otros repintados acotados: `|ficha-estilo-del-pack` (fichas), `|mdfc-sin-pestana` y `|tramos-del-pack` (caras con cuerpo de leveler, estación o prototipo, porque sus cajas de F/R de sección usan ahora la caja del propio pack) y `|piezas-en-oro` (cartas de dos colores con el color del marco en automático, `render::is_auto_two_color`, cuyas piezas dibujadas van en oro en los marcos de imagen; sin él, la caché seguía dando la cinta vieja con degradado).

### Tests de compatibilidad

- `effective::tests::spanish_and_english_fingerprints_are_unchanged`: huellas fijas en español e inglés, para que añadir idiomas (o cualquier cosa que una carta no tenga) no la repinte. Cambiaron una vez, con los nombres de la 4.1.2: esas cartas se repintaron una vez.
- `model::tests::old_design_rewrites_with_only_new_names`: `tests/compatibility/design-2.5.9.json` se lee y se vuelve a escribir con todo lo que tenía, byte a byte salvo los nombres que cambiaron en la 4.1.2 (`sinTextoEs` se escribe `textlessEs`).
- `model::tests::other_language_saves_after_es_and_en_and_old_version_reads_it`: un diseño con otro idioma lo guarda tras `es` y `en`, la estructura antigua de dos campos lo sigue leyendo y una clave de idioma desconocida se ignora.

## Tests dorados

Directorio: `src-tauri/crates/tapete-core/tests/` (`goldens.rs`, `layouts.rs`, `common/mod.rs`) e imágenes de referencia en `tests/goldens/`.

- `goldens.rs` → `goldens_of_base_cases`: 13 casos base (criatura legendaria, variante con cinta, legendaria extended, muro bicolor, título largo, conjuro, criatura en classic, artefacto en borderless y classic, tierra extended, básica full-art, fichas extended y classic) renderizados a `WIDTH` = 420 px con el **pack integrado**, letras integradas, ilustración sintética y símbolos sintéticos (`common`: dibujados a mano para no tener problemas de derechos), salida de impresión. Cada imagen se compara con `tests/goldens/<name>.png`; un caso falla cuando el **0,5 %** de los píxeles difiere en más de 8/255 en algún canal (`common::difference`). El test también comprueba que no haya ningún aviso `MissingSymbols`.
- `same_renders_give_same_bytes`: entradas idénticas dan bytes idénticos; la salida de impresión es opaca; la de pantalla tiene un píxel de esquina transparente; el tamaño póker se renderiza con la proporción correcta.
- `changing_a_pack_color_changes_the_golden`: editar una paleta cambia `Pack.fingerprint` y la imagen.
- `goldens_in_other_languages`: la misma carta en francés, ruso y rumano contra `tests/goldens/language-fr.png`, `language-ru.png` e `language-ro.png`; comprueba que no hay `MissingFonts` y que `NoOfficialText` solo sale en rumano (sin impresión). `golden_in_japanese` (ignorado) compara `language-ja.png`; necesita la letra japonesa bajada: `TAPETE_CJK=<NotoSansJP[wght].ttf> cargo test -p tapete-core --test goldens -- --ignored golden_in_japanese`.
- `tests/layouts.rs` → `goldens_of_layouts`, `large_cards_come_out_at_their_size` (véase [Composición del diseñador](Composición-del-diseñador)).
- Ignorados, se ejecutan a demanda con variables de entorno: `timings` (tiempos), `original_with_its_images` (`TAPETE_ORIGINAL`, carpeta de marcos de Card Conjurer; pinta clásico, extendido y despejado), `original_colors` (los mismos tres estilos con cada color de marco y caja de reglas), `balatro_with_its_images` y `balatro_against_the_author` (`TAPETE_BALATRO`, `TAPETE_AUTOR`, `TAPETE_SALIDA`), `free_fonts_by_eye` (`TAPETE_GF`), `balatro_matrix` en `layouts.rs`. Necesitan recursos externos y son para revisar a ojo, no para el CI.
- Actualizar los dorados: `TAPETE_ACTUALIZAR_DORADOS=1 cargo test -p tapete-core --test goldens` (y `--test layouts`) reescribe las imágenes. Hazlo solo para cambios visuales intencionados y revisa la diferencia; sube también `ENGINE_VERSION` cuando los píxeles cambian a propósito para que las cachés se refresquen.
- Los tests unitarios viven junto al código: `render.rs` (paletas, degradados, estilos, layouts, pies, teñido, tamaños), `compose.rs`, `bodies.rs`, `text.rs`, `paint.rs`, `pack.rs`, `effective.rs`, `engine_texts.rs`, `language_types.rs`, `structure.rs`.

También `src-tauri/crates/tapete-core/examples/design.rs` renderiza cartas de muestra a disco para revisarlas a ojo, y `examples/prototype.rs` es el prototipo inicial que se conserva como referencia (no es código de la app).

## Modos de fallo

| Fallo | Comportamiento |
|---|---|
| Canvas de tamaño imposible | `DesignError::Canvas` (el ancho en píxeles se limita a un mínimo de 16 en `render`; aun así puede fallar la creación del pixmap de tiny-skia) |
| Fichero de letra no válido | `DesignError::InvalidFont` |
| Símbolo corrupto | `DesignError::InvalidSymbol` |
| Falta el fichero de una capa del pack al pintar | la capa se omite en silencio (los packs se validan al cargar, así que esto significa un caso de caída al pack integrado) |
| Falta el estilo en el pack | se usa el estilo del pack integrado; luego el `borderless` del pack; por último `DesignError::Canvas` |

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador)
- [Composición del diseñador](Composición-del-diseñador)
- [Packs de marcos](Packs-de-marcos)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [Imagen y PDF](Imagen-y-PDF)
- [Tests y CI](Tests-y-CI)
