# Packs de marcos

[English](Frame-Packs) · **Español**

Un pack de marcos le dice al diseñador cómo se ve una carta: dónde va cada pieza, qué colores usa y qué capas se dibujan sobre la ilustración. El pack integrado viaja dentro de la app; «Original» (marcos de imagen) y «Balatro» (pixel art) se descargan a demanda desde fuentes fijadas y comprobadas por hash; los usuarios pueden importar los suyos como carpeta o `.zip`. Esta página documenta el formato de pack (versión 4, con nombres en inglés; las versiones 1 a 3 se siguen leyendo) tal como está implementado en `pack.rs`, los packs que se distribuyen, la maquinaria de descarga, el catálogo de letras libres y el modelo de seguridad.

La descripción del formato para el usuario es `docs/frame-packs.md` (en inglés); esta página la vuelve a exponer contrastada con el código. Véase [Motor del diseñador](Motor-del-diseñador) para saber cómo consume los packs el pintor y [Composición del diseñador](Composición-del-diseñador) para los layouts del pack que usan las cartas de varias piezas.

## Resumen

```mermaid
flowchart LR
  subgraph Sources
    B["builtin: embedded in tapete-core (include_str!)"]
    O["Original: Card Conjurer PNGs, pinned commit"]
    D["Downloadable: tapete-packs repo, pinned commit"]
    U["User import: folder or .zip"]
  end
  B --> P["Pack::factory_default"]
  O --> L["app_data_dir/frames/original/"]
  D --> L2["app_data_dir/frames/id/"]
  U --> L3["app_data_dir/frames/id/"]
  L --> R["resources.rs: read_packs / reload_pack"]
  L2 --> R
  L3 --> R
  P --> R
  R --> V["Pack::load_with_images: validate + fingerprint"]
  V --> E["render::paint_face"]
```

Mapa del código:

| Qué | Dónde |
|---|---|
| Formato, validación, definiciones del integrado y de Original | `src-tauri/crates/tapete-core/src/design/pack.rs` (`Pack`, `PackDef`, `StyleDef`, `Layer`, `Condition`, `FrameSlot`, `PackError`, `PACK_VERSION`, `BUILTIN`, `ORIGINAL`, `ORIGINAL_IMAGES`) |
| Ficheros del pack integrado | `src-tauri/crates/tapete-core/assets/frames/builtin/` (`pack.json` más SVG por estilo y `layouts/`) |
| Definición de Original y lista de PNG | `src-tauri/crates/tapete-core/assets/frames/original/` (`pack.json`, 4 SVG, `images.json`) |
| Carga/importación/borrado, `PackInfo` | `src-tauri/src/design/resources.rs` |
| Descargador de Original | `src-tauri/src/design/original.rs` |
| Packs descargables | `src-tauri/src/design/downloadable_packs.rs`, manifiesto `src-tauri/assets/downloadable-packs.json` |
| Letras libres | `src-tauri/src/design/free_fonts.rs`, catálogo `src-tauri/assets/free-fonts.json` |
| Comandos | `src-tauri/src/commands/design.rs`: `packs_list`, `pack_import`, `pack_remove`, `fonts_list`, `font_import`, `fonts_free_list`, `font_free_download`, `original_info`, `original_download`, `packs_downloadable_list`, `pack_downloadable_download`, `pack_extra_use` |
| Stores de la interfaz | `src/features/design/original-frames.ts`, `src/features/design/downloadable-packs.ts`, `resources-dialog.tsx` |
| Repositorio de creación de packs | `tapete-packs`, un repositorio aparte (véase [más abajo](#el-repositorio-de-creación-de-packs)) |

## El pack en disco

```
my-pack/
  pack.json            required
  <style>/frame.svg    SVG layers (use {{variables}})
  m15/frame{color}.png PNG layers (one per palette)
  symbols/*.png        own mana symbols (optional)
  labels/*.png         label pill backgrounds (optional)
```

Solo se leen los ficheros `.json`, `.svg` y `.png` (`resources.rs` → `content_kind`); los demás se ignoran. Las letras **no** forman parte de un pack: el pack nombra familias de letra y deben cargarse aparte (la descarga de Balatro importa su letra como parte de la descarga del pack).

## Versiones 1 a 3

La versión 4 es la primera con identificadores en inglés. La versión 1 fue el primer formato; la 2 añadió estilos propios, variantes, símbolos, etiquetas, colores de texto, capas de fondo, el escalado `pixel` y las mezclas, y la 3 añadió `from`, `mask` y la condición sobre la caja de reglas. Sus nombres estaban en español. Se siguen leyendo y pintan exactamente igual que antes; no hay que convertir nada, y `version` dice qué nombres usa un pack. La lectura vive en `tapete-core/src/design/pack_legacy.rs` (`ENGLISH_VERSION`):

- Los nombres de campo y los valores se aceptan con los dos nombres (alias de serde en `pack.rs`).
- Los identificadores de un pack de versión 1 a 3 (huecos y roles de letra, nombres de layout, contenidos de etiqueta) se renombran al cargarlo (`upgrade`), así que el motor solo conoce los nombres de la versión 4. Un nombre de la versión 4 usado en un pack así no significaba nada en él, y sigue sin significarlo.
- Sus ficheros no se tocan. Las plantillas se rellenan con los dos nombres de variable (`VARIABLES`), y los SVG de un pack antiguo reciben los degradados con sus ids de antes (`GRADIENTS`).
- Un fichero de la casa que los layouts de la versión 4 renombraron (`HOUSE_FILES`): un pack antiguo con su propio fichero en la ruta antigua sigue ganando al de la casa.
- Los ids de estilo y de variante son del pack y no se renombran, salvo los que cambiaron los packs de Tapete (`STYLES`): en `balatro`, `tierra`, `planeta`, `espectral` y `vale` son ahora `land`, `planet`, `spectral` y `voucher`; en `original`, `ficha` es ahora `token`. Los mazos y las colecciones guardan el id que tuvieran, y los dos ids valen con el pack antiguo y con el nuevo, solo en esos dos packs.

La tabla completa de nombres antiguos y nuevos está en `docs/frame-packs.md`. La compatibilidad la comprueba `tapete-core/tests/frame_packs.rs`.

## Carga y validación

`Pack::load_with_images(files, images)` devuelve un `Pack { def, files, images, fingerprint, symbols }` o un `PackError`:

| `PackError` | Causa |
|---|---|
| `Json` | `pack.json` no se puede analizar; o un `base` de estilo que no es uno de los cuatro estilos integrados; o una capa con ambos o ninguno de `svg` y `png`; o una capa `rulesBoxTint` que no está sola con una zona; o `from`/`mask` en una capa que no es PNG o que lleva `slices`; o un símbolo propio que no se puede analizar |
| `Version` | `version` es 0 o mayor que `PACK_VERSION` (4). Una app más antigua rechaza así un pack más nuevo en lugar de pintarlo mal. El pack integrado, Original y el Balatro actual declaran la versión 4 |
| `MissingFile` | falta el SVG de una capa, el PNG de la `mask` de una capa, un PNG para alguna paleta (se comprueba para cada paleta y, para `{color1}`/`{color2}`, para cada combinación de un solo color), un PNG de fondo de etiqueta, el PNG de lealtad, un fichero de símbolo propio o el propio `pack.json` |
| `MissingSlot` | a un estilo le falta uno de `title`, `type`, `rules`, `footer` (`REQUIRED_SLOTS`) |
| `MissingStyle` | falta el estilo pedido (`Pack::style`) |
| `Color` | un color mal formado (se aceptan `#rgb`, `#rrggbb`, `#rrggbbaa`), o falta una paleta |
| `Expression` | una expresión de hueco no válida |

Las nueve paletas (`W U B R G gold artifact land colorless`) son obligatorias. Los colores de los huecos pueden ser una `{{variable}}`. De los `layouts` de la raíz se comprueban sus capas y colores, pero no los huecos obligatorios. En el lado de la app, `resources.rs::pack_error` convierte cada error en un `AppError` `InvalidInput` con `reason: "invalid_pack"` y parámetros (`missing`, `style`, `slot`, `color`, `version`, `detail`, `expression`), que la interfaz traduce (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)).

`Pack.fingerprint` es un SHA-256 de todos los ficheros de texto y luego de todos los PNG (ordenados por ruta, cada uno seguido de separadores NUL). Entra en la huella de renderizado, así que cambiar cualquier fichero del pack invalida los renderizados en caché, y es la clave de las cachés de PNG en `render::png_images`.

### Dónde viven los packs y cómo se importan

- Directorio: `app_data_dir/frames/<id>/`. `read_packs` carga `builtin` (incrustado) más todos los directorios que haya ahí al arrancar; un directorio que no supera la validación se omite en silencio.
- `DesignResources::import_pack(path)`: lee una carpeta o un `.zip` (`read_zip`: topes por fichero de 8 MiB para json/svg y 32 MiB para png; superar uno falla con `InvalidInput` / `reason: "pack_too_big"`; las entradas con `..` se omiten; si todo está en una única carpeta de primer nivel, ese prefijo se quita; los topes no se aplican a las importaciones de carpeta), valida, **sanea el id** a `[A-Za-z0-9_-]`, rechaza un id vacío o `builtin` (`reason: "pack_id"`), sustituye cualquier directorio existente con ese id, escribe los ficheros de forma atómica (`write_atomic`) y registra el pack. Importar de nuevo el mismo id lo sustituye.
- `remove_pack(id)`: rechaza `builtin` y los ids que contengan `/`, `\` o `.`.
- `PackInfo { id, name, imported, styles, pack_styles, substitutes, origin }` va a la interfaz; `imported` es falso solo para builtin. `pack_styles` lista los estilos propios con sus nombres por código de idioma (`PackStyle.names`), `base` y variantes (`PackVariant.names`), tal como los trae el pack; la interfaz elige el del idioma de la interfaz, si no el inglés, si no el id (`nameInLanguage` en `src/features/design/styles.ts`). `substitutes` asocia cada estilo integrado que le falta al pack con el estilo propio con el que se pinta (`Pack::substitute_for`), para que el selector de estilo enseñe el marco que se dibuja de verdad.

## Unidades, expresiones y variables

Toda la geometría está en **milímetros sobre una carta de 63 x 88**; un estilo o layout puede declarar otro tamaño con `size: [w, h]`. El motor escala a los píxeles de salida, de modo que la vista previa, los PDF a 300/600/900 PPP y la exportación PNG salen del mismo renderizado.

**Expresiones** (`pack::evaluate`, `NumExpr`): cualquier hueco o coordenada de zona de capa es un número o una cadena que es una suma/resta de números y nombres de variable (`"yType+1.6"`, `"80-yType"`). Sin paréntesis, sin multiplicación. Variables disponibles, solo cuando el estilo tiene caja de reglas dinámica (`text_box`): `yRules` (parte superior del **texto** de reglas), `rulesHeight` (altura del texto de reglas), `yType` (parte superior de la barra de tipo). Si falta una variable (caja fija), la coordenada se evalúa a 0: un hueco con ancho/alto cero no se dibuja, y una capa PNG cuya zona no se puede evaluar se omite.

**Variables SVG** (`fill_template`; los nombres desconocidos quedan vacíos): se sustituyen en los SVG de las capas antes de renderizar.

| Variable | Significado |
|---|---|
| `{{defs}}` | definiciones de degradado: `url(#frame)`, `#shine`, `#panel`, `#panelPt`, `#cream`, `#side`, `#veins`, `#bevel`, `#bar` (ponerlas dentro de `<defs>`; véase `render::defs`) |
| `{{light}} {{mid}} {{dark}} {{tint}} {{textBox}}` | colores de la paleta (o la mezcla de dos paletas) |
| `{{boxFill}} {{boxOpacity}} {{boxInk}}` | relleno de la caja de reglas, opacidad y la tinta del texto que se lee sobre ella |
| `{{boxBoost}}` | 0..1, cuánto más opaca se pidió la caja (para marcos de imagen con la caja ya cocida: dibujar debajo un rectángulo negro con esa opacidad) |
| `{{creamInk}} {{ptInk}}` | tinta sobre crema y sobre la caja de F/R |
| `{{yRules}} {{rulesHeight}} {{yType}} {{yType04}}` | geometría de la caja dinámica. En los SVG, `yRules`/`rulesHeight` son la caja entera (parte superior y altura total); en las expresiones de hueco son el área de texto. `yType04` es `yType + 0.4` |
| `{{artExtension}}` | Cuántos mm sigue la ilustración por debajo de su ventana (la extensión del difuminado de los ajustes finos, o la `artFadeExtension` del estilo; 0 de fábrica). El negro de debajo del arte tiene que empezar ese tanto más abajo. |
| `{{boxRaise}}` | Cuántos mm más alta se ha pedido la caja de reglas en los ajustes finos (negativo, más baja; 0 de fábrica). |
| `{{= 56.25 - boxRaise}}` | Una cuenta (sumas y restas) con las variables que son números. Así un marco fijo mueve su barra de tipo y el borde de arriba de su caja. |

Los huecos pueden usar `yRules`, `rulesHeight`, `yType` y `boxRaise` en sumas y restas: `"y": "yType+0.4"`, `"h": "52.5 - boxRaise"`. Un pack que no use `boxRaise` no cambia con ese ajuste; en la caja dinámica, lo pedido simplemente se suma a su altura. El ajuste fino `rulesBoxDynamic` (dinámica / fija / como el marco) vale para todos los marcos: ver `rules_box_dynamic` en Motor-del-diseñador.

## Referencia de `pack.json` (versión 4)

### Raíz (`PackDef`)

| Campo | Tipo | Significado |
|---|---|---|
| `id`, `name`, `version` | string, string, int | identidad; `version` 4 en los packs nuevos (1 a 3 son el formato antiguo en español, que se sigue leyendo) |
| `palettes` | mapa | las nueve paletas obligatorias (abajo) |
| `fonts` | mapa de rol a letra | roles `title type rules pt footer ribbon` (abajo) |
| `styles` | mapa de id a estilo | ids integrados `borderless extended classic fullArt` más ids propios |
| `layouts` | mapa de nombre a estilo completo | layouts completos válidos para cualquier estilo (abajo) |
| `colors` | mapa de paleta a letra | lo que sustituye a `{color}` en las rutas PNG; por defecto `W U B R G`, `gold` a `M`, `artifact` a `A`, `land` a `L`, `colorless` a `C` (letras de Card Conjurer). Balatro las asigna a palabras (`white`, `blue`, …) |
| `origin` | string | de dónde vienen las imágenes, se muestra en la interfaz |
| `scaling` | `smooth` / `pixel` | escalado por defecto de los PNG (abajo) |
| `symbols` | mapa de código a fichero | símbolos de maná propios (SVG o PNG), que tapan a los de Scryfall; los códigos ausentes pasan a Scryfall |
| `labels` | mapa de valor a etiqueta | etiqueta por valor (`common uncommon rare mythic special bonus legendary plains island swamp mountain forest wastes`) |
| `badges` | `{background, border, text, loyaltyPng, level}` | colores de las insignias de sección, un PNG opcional para la insignia de lealtad y `level` (`{background, border, text}`): colores propios solo para las flechas de nivel del leveler y los umbrales de estación, que en las cartas impresas son claras mientras la lealtad y los capítulos son oscuros; lo que no diga, con los colores comunes |
| `textColors` | `{highlight, ability}` | color de los tramos `[[highlight]]` y de las palabras de habilidad en las reglas. Sin él, los marcadores se quitan y todo sale del color normal |
| `substitutions` | mapa de carácter a carácter | caracteres que la letra del pack no tiene y sus reemplazos, aplicados solo con este pack (se pasan a `Typesetter.substitutions`) |
| `footerTemplate` | mapa de código de idioma a plantilla | el pie por defecto del pack por idioma de diseño (recurre a `en`). Se usa solo cuando la plantilla de la colección es la de fábrica (`pack_footer`). Véase la sección «Textos por idioma» |
| `costSpacing` | float | hueco entre los símbolos del coste como fracción del lado del símbolo (por defecto 0,05) |
| `defaultStyle` | string | un estilo propio (tiene que existir y no ser uno de los cuatro ids integrados) que sustituye a un estilo integrado que el pack no define; ver el orden de resolución más abajo |

### Paletas (`PaletteDef`)

Cada una de `W U B R G gold artifact land colorless`: `light`, `mid`, `dark` (luz del marco, cuerpo, sombra; el degradado vertical), `tint` (caja de reglas translúcida), `textBox`, `ink` (caja de reglas clara y su tinta). Elección de color: un color da su paleta; dos dan un degradado de las dos paletas; tres o más dan `gold`; ninguno da `artifact`, `land` o `colorless`. En los marcos de imagen (PNG con `{color}`, como Original y Balatro), una carta de dos colores en automático también va en `gold`, y las piezas dibujadas del marco (la cinta del nombre original, la corona…) van a juego en vez de con el degradado automático (`frame_colors_for`); un degradado elegido a mano se respeta. El usuario puede forzar otro (`FrameColor`).

### Letras (`FontDef`)

`family`, `weight` (por defecto 400), `capHeight`: altura de las mayúsculas dividida por el cuerpo del em. El texto se dimensiona por la altura de las mayúsculas, que es lo que ve el ojo: `tamaño de letra = slot.capHeight(mm) / font.capHeight`. La familia debe estar cargada en el motor.

Una letra de un pack no tiene por qué cubrir todos los idiomas. Lo que le falte del latín («ș», «ł»…) o del cirílico sale de Spectral o Montserrat, registradas como respaldo por escritura (`Fonts::set_fallbacks`), en vez de pintar cuadrados. El japonés, el coreano y el chino salen de Noto Sans JP, KR, SC o TC, que la app baja la primera vez que se elige uno de esos idiomas de diseño (`Fonts::load_cjk`). Véase [Motor del diseñador](Motor-del-diseñador).

### Textos por idioma

`name` y `variants` de los estilos, el `text` de las `labels` y la `footerTemplate` son mapas **código de idioma → texto** (`BTreeMap<String, String>` en `pack.rs`). Los códigos son los de la app (los de Scryfall): `es`, `en`, `fr`, `de`, `it`, `pt` (portugués de Brasil), `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs` (chino simplificado) y `zht` (chino tradicional). Un pack puede traer los que quiera:

- `name` y `variants` se enseñan en el idioma de la **interfaz**; sin él, en inglés; sin inglés, el id.
- `labels` y `footerTemplate` se pintan en el idioma de **diseño** de la carta; sin él, en inglés.
- Una clave que no es de ningún idioma de la app nunca se consulta, así que en la práctica se ignora.
- `{lang}` en la plantilla del pie es el código que llevan las cartas impresas en ese idioma (`engine_texts::footer_code`: `FR`, `DE`, `JP`, `KR`, `CS`, `CT`…; el español sigue como `ES`).

La guía de autores `docs/frame-packs.md` (sección «Textos por idioma») recoge las mismas reglas para quien hace packs.

### Estilos (`StyleDef`)

| Campo | Significado |
|---|---|
| `size` | lienzo `[w, h]` en mm, por defecto 63 x 88 |
| `art` | ventana de la ilustración (un hueco; acepta variables de la caja) |
| `textBox` | caja de reglas dinámica (`GrowingBox`, abajo) |
| `defaultBox` | `tint` (translúcida, del color de la carta, 0,80 de opacidad) o `light` (clara, opaca) |
| `layers` | capas que se pintan sobre la ilustración, en orden |
| `background` | capas que se pintan **bajo** la ilustración (el papel de una carta cuya ilustración no llena la ventana) |
| `slots` | huecos de texto (abajo) |
| `layouts` | sobrescrituras de layout a nivel de estilo (`token`, `tall`, o los ids de las variantes) |
| `radius` | radio de esquina en pantalla en mm (por defecto 3); la impresión es recta salvo que se fije el radio de los ajustes finos |
| `legendaryCrown` | las cartas legendarias reciben la corona automáticamente; por defecto solo en `borderless` |
| `artWindow` | máscara de la ventana de la ilustración: `{x, y, w, h, radius, bottomOnly, repaint, repaintAfter}` |
| `artFade` | mm del borde de abajo de la ilustración que se funden con negro para que no acabe en seco (el extendido de la casa: 12). Los ajustes finos lo pueden cambiar |
| `artFadeExtension` | mm que sigue la ilustración por debajo de su ventana, perdiéndose; va con `artFade` |
| `name` | nombre para mostrar por idioma (estilos propios) |
| `base` | el estilo integrado del que este estilo propio hereda el comportamiento (y al que recurre si falta el pack); por defecto `classic`; debe ser uno de los cuatro |
| `variants` | variantes elegibles por el usuario: id a nombres por idioma |
| `layoutRules` | `[{ "when": {...}, "layout": "id" }]`: layouts elegidos según propiedades de la carta; gana la primera coincidencia |

`GrowingBox` (`textBox`): `bottom` (borde inferior fijo, mm), `minHeight`, `maxHeight`, `typeBar` (altura de la barra de tipo sobre la caja), `padTop`, `padBottom`, `comfortHeight` (altura hasta la que crece la caja antes de que la letra empiece a reducirse, hasta el 75 %), `fixedByDefault` (booleano, falso de serie: la caja mide siempre `maxHeight` salvo que el usuario active «Altura según el texto»; los tres estilos del Original lo ponen). Cuando el texto no cabe ni siquiera con `maxHeight`, la letra baja en pasos de 0,1 pt hasta 6 pt y entonces se lanza un aviso `TextDoesNotFit`.

`artWindow`: negro fuera de la ventana con las esquinas redondeadas a `radius` (o `FineTuning.art_radius`); `bottomOnly` redondea solo las esquinas inferiores; `repaint` es una lista de zonas `[x, y, w, h]` donde una capa de imagen lleva la curva ya cocida, y `repaintAfter` el número de capas tras las cuales esas zonas se repintan con ilustración o negro cuando el usuario fija un radio. Las zonas se repintan enteras: cuando una caja dinámica corta baja la barra de tipo hasta ellas, también se repintan los lados junto a la barra (si no, la curva cocida de la imagen queda ahí como una cuña negra). Por eso las capas que se mueven con `yType` (barra de tipo, caja) tienen que ir después de `repaintAfter`, y los extremos de la barra se pintan encima. La ventana se pinta sobre la ilustración y bajo las capas.

### Capas (`Layer`)

| Campo | Significado |
|---|---|
| `svg` | ruta de un SVG con `{{variables}}`, dibujado sobre todo el lienzo |
| `png` | ruta de un PNG; `{color}` se convierte en la letra de la paleta, `{color1}` / `{color2}` en el primer y el segundo color de la carta en orden WUBRG (la letra de incoloro si no hay; ambos iguales con un solo color), usados para los cuadrados de color cerca del título |
| `area` | zona `{x, y, w, h}` (cada una puede ser una expresión) a la que se estira el PNG; si falta, todo el lienzo |
| `slices` | `[arriba, abajo]` mm: esas franjas (a la escala del ancho de la zona) se dibujan sin deformación y solo se estira la del medio (cajas que crecen con esquinas) |
| `from` | (v3) zona `{x, y, w, h}` en mm (admite expresiones) medida como si el PNG cubriera la carta entera: solo se dibuja ese trozo. Sin `area` va en el mismo sitio de la carta; con `area`, estirado a esa zona. Sirve para tomar una pieza de otro marco (el despejado de Original toma el pergamino de la caja de reglas del clásico) |
| `mask` | (v3) ruta de un PNG del tamaño de la carta cuyo alfa multiplica el de la capa (máscaras de Card Conjurer como `m15MaskType.png`: solo la barra del tipo). Con `from`, se usa el mismo trozo de la máscara. Sin `{color}`: una máscara para todos los colores. Ninguno de los dos se combina con `slices` ni con capas SVG |
| `rulesBoxTint` | `true` con `area` y sin `png`/`svg`: pinta ahí el tinte de caja de reglas pedido cuando el diseño pide una caja oscura, clara o personalizada (los marcos de imagen llevan la caja cocida). El texto de reglas toma entonces la tinta que se lee sobre ese tinte |
| `colors` | sobrescrituras de paleta a letra por capa |
| `when` | condición (abajo) |
| `scaling` | `smooth` o `pixel` para esta capa |
| `blend` | `normal`, `darken` (p. ej. líneas de barrido) o `multiply` |
| `opacity` | 0..1 |

Una capa es SVG o PNG (exactamente uno) o un marcador `rulesBoxTint`. Un fichero de capa que falta en un pack recurre al fichero de la misma ruta del pack integrado al pintar.

### Condiciones (`Condition`, el campo `when`)

Deben cumplirse todas las claves presentes (las ausentes se ignoran). Los hechos los calculan `render::facts_of` y `paint_face`.

| Clave | Verdadera cuando |
|---|---|
| `crown` | la corona está activada (regla de legendaria o forzada) |
| `pt` | la cara tiene fuerza y resistencia |
| `ribbon` | el nombre original va en la cinta |
| `emblem` | hay un emblema fijado |
| `cardType` | alguno de estos (en inglés, minúsculas) aparece entre las palabras de la línea de tipo en inglés: `land`, `creature`, `planeswalker`, `artifact`, `enchantment`, `instant`, `sorcery`, `battle`, `token`… |
| `basic` | tierra básica (la línea de tipo contiene `basic`) o no |
| `legendary` | legendaria (línea de tipo o efecto de marco `legendary`) |
| `colors` | `[min, max]` número de colores de la cara (una tierra incolora usa su identidad) |
| `symbols` | `[min, max]` número de símbolos del coste de maná (`[3, 3]` significa exactamente tres) |
| `variant` | el usuario eligió esa variante |
| `textBox` | (v3) la caja de reglas elegida en el diseño es una de estas: `auto`, `dark`, `light`, `tint` (`Facts.text_box`, de `FrameOptions.rules_box`) |
| `rules` | la cara lleva (o no) texto para la caja: reglas (`draft::effective_rules`) o, si se enseña, sabor, en el idioma que se pinta (`Facts.rules`, que pone `render::facts_of`). Con `layoutRules`, una carta sin texto se queda sin caja (el estilo `token` del Original) |

### Huecos de texto (`FrameSlot`)

Obligatorios en todo estilo: `title`, `type`, `rules`, `footer`. Se usan cuando están: `cost`, `pt`, `ribbon`, `emblem`, `label` (etiqueta de pastilla), `symbol` (símbolo de color de fullArt), `hand` y `life` (Vanguard).

| Campo | Significado |
|---|---|
| `x y w h` | rectángulo en mm (se permiten expresiones) |
| `role` | rol de la letra |
| `capHeight` | altura de las mayúsculas en mm (por defecto 1,78) |
| `color` | `#rrggbb[aa]` o una variable como `{{boxInk}}` |
| `align` | `start`, `center`, `end`; en `cost`, `center` centra los símbolos |
| `shadow` | sombra suave detrás del texto |
| `smallCaps` | versalitas (títulos de fichas) |
| `uppercase` | pone el texto en mayúsculas (los símbolos no se tocan) |
| `verticalAlign` | colocación vertical en una caja fija: `start`, `center` (por defecto), `end` |
| `tabs`, `lineSpacing` | solo el pie: tabuladores (mm) y paso de línea (por defecto 1,6) |
| `content` | en `label`: `rarity` (por defecto), `supertype` («Legendary»), `landSubtype` (tipo de tierra básica) |

El título y la línea de tipo se estrechan horizontalmente antes de reducirse; véase [Motor del diseñador](Motor-del-diseñador). Los pies usan `\n` para las líneas, `\t` para las columnas (con `tabs` cada columna se estrecha hasta su tabulador; si no, las columnas se siguen unas a otras y toda la línea se estrecha hasta la mitad) y todo lo que va después de `{>}` queda pegado a la derecha. Si la parte derecha y el resto no caben juntos, se estrechan con una misma escala (con `tabs`, la parte derecha y la última columna), así que nunca se pisan; si ni a la mitad caben, la parte derecha no se pinta. Si la plantilla no tiene ninguno de `{credit}`, `{universe}`, `{year}`, se añaden después de `{>}` en la última línea (p. ej. «Universe · (c) 2026 Credit»).

### Layouts

Dos tipos:

- **Layouts de estilo** (`StyleDef.layouts[name]`, un `LayoutDef`): `art`, `textBox`, `layers`, `background`, `slots`. Los campos presentes **sustituyen** a los del estilo en bloque (una lista `layers` sustituye la lista entera; un hueco sustituye ese hueco, los demás se quedan).
  - `token`: fichas, emblemas, fichas de dos caras (título centrado en versalitas…).
  - `tall`: caja de reglas más alta para los cuerpos con secciones (planeswalker, clase, caso, leveler, Station). Opcional.
  - el id de una variante de usuario, que se aplica automáticamente cuando se elige.
- **Layouts de pack** (`PackDef.layouts[name]`, `StyleDef`s completos válidos para cualquier estilo): `saga`, `class`, `dungeon`, `aftermathTop` (63 x 51), `aftermathBottom` (33 x 63), `fuse` (88 x 6), `flip`, `battle` (88 x 63), `plane` (127 x 88,9), `scheme` y `vanguard` (88,9 x 127), `footer` (solo el pie). Las mitades de Split, Fuse y Room no necesitan layout propio. Dos de ellos merecen una nota, y el pack integrado, el Original y Balatro los definen así:
  - `dungeon`: como las mazmorras impresas, solo el título (centrado) y el plano. `art` mide 0 x 0, no hay hueco `type` ni `emblem`, y el hueco `rules` ocupa todo, de debajo del título a encima del pie; el motor pinta dentro el plano (salas, paredes, puertas), encima de lo que pinten ahí las capas del layout (véase [Composición del diseñador](Composición-del-diseñador)). Quitar la línea de tipo funciona porque un layout de pack sustituye al estilo entero: no se recurre a los huecos del estilo.
  - `aftermathBottom`: título, una ventana de arte, línea de tipo y reglas, de arriba abajo; la pieza se pega girada a la derecha, así que su título queda a lo largo del borde derecho de la carta, como en las impresas. El motor pinta en esa ventana la ilustración de la segunda cara del diseño, como en las cartas Aftermath impresas. Un pack cuyo `aftermathBottom` siga con el `art` a 0 x 0 deja esa mitad sin ilustración.

Orden de resolución (`render::style_for`): estilo propio del pack (si no, aviso `StyleNotInPack` y el estilo integrado), si no la entrada del pack para el estilo integrado, si no un estilo propio que lo sustituya (`Pack::substitute_for`: entre los estilos propios cuyo `base` es ese estilo integrado, `defaultStyle` si es uno de ellos, si no el primero por id; si ninguno se basa en él, `defaultStyle`), si no la del pack integrado, si no el `borderless` del pack. El paso del sustituto existe para que un pack temático (Balatro, que solo define estilos propios) nunca pinte una carta con el marco de la casa y sus propias letras y símbolos; los packs sin estilos propios (builtin, Original) se lo saltan. Prioridad de la petición de layout: la petición propia de la carta (`token`, `saga`…), luego la variante elegida si el estilo tiene un layout con ese id, luego el primer `layoutRules` que coincida. Una ficha cuyo estilo y pack no traen layout `token` se pinta con el estilo del pack tal cual, en silencio, para que se vea como el resto de cartas del tema; esa petición se descarta antes de mirar la variante y `layoutRules`, así que se aplican a las fichas como a cualquier otra carta; cualquier otro layout que falte recurre al layout completo del pack integrado y, si no existe, se informa `PackWithoutLayout` (no para `tall`).

### Escalado (`Scaling`)

`smooth` (por defecto): Lanczos3, para marcos pintados o fotografiados. `pixel`: al ampliar, vecino más próximo, de modo que cada píxel se repite; al reducir, promedio con filtro de caja (`render::rescale_pixel`, mediante `fast_image_resize`). Se fija a nivel de pack o por capa; los símbolos propios siguen el indicador del pack. Es lo que mantiene nítido el pixel art a 300 hasta 900 PPP.

## El pack integrado

Ubicación: `src-tauri/crates/tapete-core/assets/frames/builtin/`, incrustado con `include_str!` mediante la macro `file!` (lista `BUILTIN` en `pack.rs`), de modo que forma parte del binario. `Pack::factory_default()` lo construye; `Pack::shared_factory_default()` guarda en caché una copia para los recursos de reserva.

- Id `builtin`, versión 4, nueve paletas, letras Spectral (títulos, tipo, reglas, F/R, cinta) y Montserrat (pie).
- Cuatro estilos: `borderless` (ilustración de 63 x 83 con una caja de reglas que crece `bottom 83, minHeight 12, maxHeight 27.4, typeBar 6`, ventana de la ilustración con radio de 6 mm redondeada abajo, corona, cinta, SVG de barra de título y de F/R; layouts `token`, `tall`), `extended` y `classic` (SVG de marco `frame.svg` / `frame-tall.svg`; layouts `token`, `tall`), `fullArt` (tierras básicas apaisadas: franja más símbolo de color, sin layouts).
- Once layouts de pack: `saga`, `dungeon`, `aftermathTop`, `aftermathBottom`, `fuse`, `footer`, `flip`, `battle`, `plane`, `scheme`, `vanguard`.
- Como todos los demás packs recurren a él, debe seguir funcionando como la implementación de referencia del formato.
- Tests que lo protegen: `goldens.rs` (imágenes doradas), `layouts.rs` y los tests unitarios de `pack.rs` y `render.rs` (`old_pack_without_layout_uses_house_one`, `missing_style_comes_from_house_pack`, etc.).

## Marcos «Original» (Card Conjurer)

Decisión: los marcos de imagen M15 del proyecto Card Conjurer **no se distribuyen** en el repositorio ni en los instaladores. Se descargan la primera vez que se usan y se verifican.

- Definición: `tapete-core/assets/frames/original/pack.json` (id `original`, versión 4, `origin` = Card Conjurer), cuatro SVG (`ribbon.svg`, `crown-cover.svg`, `box-boost.svg`, `footer-shadow.svg`; al reescribirla se borran los ficheros en español que dejó en disco una definición anterior) e `images.json`: `{ commit, base, images: { path: sha256 } }`. Actualmente 53 PNG (unos 37 MB) bajo `m15/regular` (8 marcos, 8 de F/R, máscaras `m15MaskTitle.png` y `m15MaskType.png`), `m15/new/extended` (8), `m15/borderless` (9), `m15/crowns` (18), fijados a un commit de 40 hex del repositorio público, base `img/frames/`.
- Tres estilos que comparten las barras de mármol y el pergamino del clásico, para que un mazo se vea coherente use cada carta el estilo que use. Decisión: los marcos extendido y despejado propios de Card Conjurer son más lisos (barra de tipo negra translúcida, placas translúcidas sin grano), así que las piezas que llevan la textura se toman del marco normal con `mask` y `from`:
  - `classic`: marco M15 normal (`m15/regular/m15Frame{color}.png`), `defaultBox: light`.
  - `extended`: `m15/new/extended/{color}.png` (letras `w u b r g m a l`; el incoloro usa `a`, como el clásico usa `A`), ilustración desde y 7,4 mm hasta debajo de la barra del tipo, a todo el ancho; encima, el marco normal con la máscara `m15MaskType.png` para una barra de tipo de mármol; la corona **flotante** (no hay bordes laterales bajo el título donde apoyar la normal); la caja de F/R y los colores de texto del clásico. Con la corona de legendaria (`when.crown`) la pieza de arriba de ese PNG (el borde del marco) asomaría alrededor de la corona, así que los 12 mm de arriba se pintan en trozos: los brillos de los lados (`x` 0–2,3 y 60,7–63), una columna de cada brillo estirada sobre el hueco junto a la corona (`from` de 0,1 mm, `area` de 1,1 mm, para que el brillo siga sin el borde) y el centro (3,4–59,6); la misma capa sin corona (`when.crown: false`) se pinta entera. Sin esto, junto a la corona de las legendarias (sobre todo en los planeswalkers) salían finas rayas verticales y una columna tenue.
  - `borderless`: el marco «showcase» genérico de Card Conjurer (`artWindow` con zonas `repaint` y `repaintAfter: 7`: el trozo del título, la franja de abajo y las tiras de esquina van antes del repintado; la barra de tipo y los trozos de la caja, que se mueven con `yType`, después, y el trozo de la caja empieza en x 4,03 para no devolver la curva de la esquina que el repintado acaba de tapar), con el marco normal recortado por `m15MaskTitle.png` y `m15MaskType.png` para las barras, el interior de la caja de reglas del marco normal puesto sobre la caja del showcase solo con `from` (el hueco entre los bordes de la caja está en el mismo sitio en las dos imágenes, x 4,72–58,38 mm e y 55,2–81,4 mm, así que el trozo va en su sitio sin estirar; un `area` sacado de la zona de `rulesBoxTint` quedaba 0,2 mm desplazado y dejaba un hueco en un lado), la caja de F/R del clásico, texto oscuro y `defaultBox: light`. La capa del pergamino lleva `"when": {"textBox": ["auto", "light"]}`: con una caja oscura o con tinte no se pinta, así que queda la caja translúcida del propio marco con el tinte de `rulesBoxTint` encima, se sigue viendo la ilustración a través de la caja y la opacidad del tinte tiene sentido. El borde de la caja sale siempre del marco.
  - `token` (estilo propio, `base: "borderless"`, «Ficha» en español y «Token» en inglés, un nombre por idioma de la interfaz en `name`): el despejado para fichas. Las esquinas de abajo de la ventana de la ilustración las pinta el motor (`artWindow` con `radius` 3 y sin `repaint`) en vez del PNG, así que se salta las tiras de esquina y la franja de abajo del marco showcase y solo copia el borde de abajo de la caja (`from` x 4,03–58,97, y 80–81,8). Su `layoutRules` `[{"when": {"rules": false}, "layout": "noRules"}]` elige, para una cara sin reglas ni sabor a la vista, un layout sin caja de reglas: la barra del título arriba como en el despejado, la barra de tipo abajo (el trozo de la barra del *título* del showcase `y 3,0–10,3`, cerrada y redondeada por los dos lados, movida a `y 72,63` para que case con el trozo del marco normal con la máscara del tipo, en `y 72,7`; no el trozo de la barra del tipo del showcase, que queda abierto por abajo y trae el arranque de la caja de reglas: su borde blanco a la izquierda y una franja oscura bajo la barra; `type` y `emblem` se mueven con ella) y la caja de F/R en su sitio de siempre. Decisión: una ficha sin texto se ve como una tierra básica pero con el título de criatura arriba; con texto lleva la caja normal. Como una ficha del Original no tiene layout `token`, esto depende de que `style_for` descarte esa petición antes de evaluar `layoutRules`.
  - El clásico, el extendido y el despejado definen una `textBox` con `fixedByDefault`, así que la caja de reglas mide `maxHeight` de serie y sigue la altura del texto, como el despejado de la casa, solo si el usuario activa «Altura según el texto». La caja viene cocida en el PNG con un alto fijo, por lo que el pack la rehace en tres trozos con `from` + `area` y expresiones sobre `yType`: el de arriba (con la barra del tipo) y el de abajo se copian tal cual, y el de en medio se estira entre ellos (despejado: barra `48.5–55.4`, medio `55.4–80` puesto en `yType+6.9` con alto `73.1 - yType`, abajo `80–88`, más tiras de esquina para que los lados no se estiren). `rulesBoxTint` es `area {4.91, "yType+6.55", 53.43, "74.34 - yType"}` y `box-boost.svg` usa `{{yRules}}` / `{{rulesHeight}}`; `artWindow.repaintAfter` vale 7 en el despejado. Las tierras básicas usan el estilo `fullArt` propio del pack: la barra de mármol del título del despejado (el trozo del título del showcase `y 3,0–10,3` más el marco normal con `m15MaskTitle.png`, movida a `y 72,7`) —la del título y no la del tipo, porque el trozo de la barra del tipo queda abierto por abajo, donde se une la caja de reglas— sobre una ventana de ilustración a sangre hasta 81 mm con las esquinas de abajo redondeadas a 3 mm (`artWindow`, sin `repaint` ni tiras de esquina, que son de la caja de reglas), con el nombre centrado en la barra y el símbolo de maná dentro de ella, a la izquierda; sin `fullArt` propio, un pack recurre al de la casa (franja oscura). El pack define todos sus propios `layouts` de pack (saga, class, dungeon, flip, aftermathTop/aftermathBottom, fuse, footer, battle, plane, scheme, vanguard), hechos con trozos de sus PNG (barras en tres trozos a partir de la barra del título, cajas de reglas en nueve trozos del marco normal, con el mismo mármol y los bordes de color), y una variante `tall` en cada estilo (caja de reglas hasta 34,6 mm) para que quepan planeswalkers, casos y leveler (ninguno de los layouts especiales recurre al aspecto de la casa); las clases usan un layout `class` (arte a la izquierda, niveles a la derecha) y, en packs sin él, `tall`. Balatro hace lo mismo con las piezas de su Joker (`balatro/source/layouts.py`, que llama `build.py`). El layout `prepare` de Scryfall (criatura preparada con su hechizo, p. ej. Emérita del conflicto) es `CardLayout::Prepare`: el cuerpo de la aventura con la columna del hechizo a la derecha (`Content::Adventure.book_on_right`). Sus `badges` de la raíz solo ponen `level` (pergamino `#ece4d0`, borde `#4a4032`, texto `#1d1a14`): las flechas de nivel y los umbrales de estación son como los impresos, y la lealtad y los capítulos siguen con el oscuro de serie.
- Descarga (`original.rs`): URL = `https://raw.githubusercontent.com/Investigamer/cardconjurer/<commit>/<base><path>`. `download` reescribe siempre los ficheros de definición con la versión incrustada en la app, lista las imágenes cuyo SHA-256 en disco no coincide (`pending`/`matches_hash`), las baja una a una, **rechaza cualquier fichero cuyo SHA-256 difiera** (`ErrorCode::Network` con `file`), escribe de forma atómica en `app_data_dir/frames/original/`, informa del progreso y llama a `reload_pack("original")`. Evento de progreso: `original://progress` con `{ done, total }`. `info()` devuelve `OriginalInfo { ready, missing, total }`.
- `read_packs` llama a `original::refresh_definition` en cada arranque para que la definición del pack en disco coincida siempre con la versión de la app aunque las imágenes se bajaran hace mucho.
- Una app más nueva puede pedir imágenes que una anterior no bajó (las del extendido). `read_packs` y `reload_pack` cargan este pack con `original::load`: si el pack entero falla, se queda solo con los estilos que cargan por sí solos, así que los que faltan caen al pack integrado en vez de desaparecer todo el pack Original. Al arrancar, `lib.rs` lanza `original::complete`, que baja lo pendiente cuando la carpeta ya tiene un `pack.json` (nunca en una instalación nueva: eso sigue siendo a petición). Sin red solo registra un aviso y lo vuelve a intentar en el siguiente arranque o cuando el usuario elige el pack.
- Tests (`original.rs`): la lista está bien formada (commit de 40 caracteres, base con barra final, más de 40 imágenes, rutas `.png` sin `..`, hashes de 64 caracteres); se rechaza un fichero con otro hash; se reescribe una definición antigua; si no se ha descargado nada, todo está pendiente; sin las imágenes nuevas el pack carga sin el estilo extendido (`without_new_images_loads_without_that_style`). `live_tests` (ignorado) descarga de verdad. En `tapete-core`, `original_pack_is_valid_with_its_images` comprueba que la lista de imágenes es justo la que piden las capas, máscaras incluidas.

## Packs descargables

`downloadable_packs.rs` + `src-tauri/assets/downloadable-packs.json` entregan packs alojados en el repositorio aparte de packs. A diferencia de Original, todo (incluido `pack.json`) viene de ese repositorio.

Forma del manifiesto (`Manifest { repo, packs: Vec<DownloadablePack> }`):

| Campo | Significado |
|---|---|
| `repo` | `https://raw.githubusercontent.com/PoolFlamingo/tapete-packs` |
| `packs[].id`, `name` | id del pack (también el directorio de instalación) y nombre para mostrar |
| `commit` | commit de 40 hex del repositorio de packs; cada URL es `<repo>/<commit>/<folder><path>` |
| `folder` | carpeta del pack dentro del repositorio (`balatro/`) |
| `files` | mapa de ruta relativa a SHA-256: `pack.json`, `layers/`, `symbols/`, `labels/` (128 ficheros para Balatro) |
| `fonts` | letras: `path`, `sha256`, `license`, `license_sha256` |
| `extras` | imágenes extra: `path` (con prefijo `extras/`), `sha256`, `kind` (`back`, `token`, `land`, `card`), `name` (137 para Balatro: 82 cartas listas, 50 tierras, 3 fichas, 2 reversos) |

Comportamiento:

- `list(state)` devuelve `DownloadablePackInfo { id, name, ready, missing, total, bytes, extras }` para cada pack que esté `is_available`: su commit debe ser un hash real de 40 hex (`is_published`) o, solo en compilaciones de depuración (`cfg!(debug_assertions)`), debe estar definida `TAPETE_PACKS_LOCAL`. `ready` significa que todo lo que hay en disco coincide con su hash y el pack está cargado; los `extras` solo se listan cuando está listo.
- `download(state, id, progress)`: calcula las tareas pendientes (ficheros más extras cuyo hash en disco difiere) y las letras que faltan (el id de la letra es el hash del fichero, comparado con las letras importadas), baja cada una mediante `state.external.fetch(url, MAX_IMAGE)` (tope de 15 MiB), verifica el hash (`matches_hash`; un desajuste es `ErrorCode::Network` con `file`), escribe de forma atómica, importa las letras con `import_font_data` y guarda cada licencia en `fonts/licenses/<stem>-LICENSE.txt`, luego `remove_leftovers` borra todo lo que haya en las carpetas del pack y de los extras que el nuevo manifiesto ya no liste (rutas antiguas, restos de `.part`) y, por último, `reload_pack`. Una segunda ejecución sin cambios no baja nada (`total == 0`), así que actualizar a una versión nueva del pack baja solo los ficheros que han cambiado.
- `complete(state)`: se lanza desde `setup` después de `original::complete`. Un pack ya instalado (su `pack.json` está en disco) cuyos ficheros no coinciden con el manifiesto de esta app (los del pack por su hash, los extras por estar) se pone al día con `download`; uno que nunca se bajó no se toca. Sin esto, una versión nueva del pack que llega con una versión nueva de la app se quedaría con los ficheros viejos hasta que la persona volviera a pulsar «Descargar».
- `missing(state, packs)` y `deck_packs(deck, collections)`: un deck que llega de otro equipo (o una colección) puede pedir packs que aquí nunca se bajaron; entonces `snapshot` pinta esas cartas con el pack de la casa sin decir nada. `deck_packs` saca el pack de cada carta diseñada y de cada cara con marco propio (tras la colección, con `effective_of`); `missing` se queda con los que no están cargados y se saben bajar: "original" (`original: true`, se baja con `original_download`) o un pack del manifiesto (`pack_downloadable_download`). Un pack importado a mano en otro equipo no sale, porque no hay de dónde bajarlo. El comando `packs_missing(deck_id)` los devuelve como `MissingPack { id, name, original }` y la pantalla enseña `MissingPacksNotice` (`src/features/design/missing-packs-notice.tsx`): un aviso con un botón «Descargar», encima de la vista previa en Diseñar y entre los botones de empezar de la entrada de la mesa. No se baja nada sin ese toque (datos del móvil); al terminar la descarga sube la `version` de los stores de Original y de los descargables, se vuelven a pedir los packs y las cartas se pintan con su marco.
- Dónde se bajan a mano: la pestaña «Packs de marcos» de «Letras, marcos y símbolos» en Diseñar (tableta y ordenador), el selector «Pack de marcos» de una carta o de una colección (enseña los que faltan como «… (descargar)») y la sección «Packs de marcos» de Ajustes (`src/features/settings/frame-packs.tsx`, `FramePackSettings`), que reutiliza `OriginalsRow` y `DownloadableRows` de `resources-dialog.tsx` y es el sitio fijo en el móvil, donde los diálogos de recursos y de colecciones no se enseñan.
- Ubicaciones: el pack en `app_data_dir/frames/<id>/`, los extras en `app_data_dir/packs-extras/<id>/` (separados para que no se carguen con el pack).
- Extras: `extra_by_index` (bytes que mostrar, hash vuelto a comprobar), `use_extra` / `extra_path` (al almacén de blobs, para que el extra pueda ser un reverso de carta o una carta propia; el comando `pack_extra_use`).
- Sobrescritura para desarrollo: con `TAPETE_PACKS_LOCAL=<carpeta del repositorio de packs>` (solo compilaciones de depuración), los ficheros se leen de esa carpeta en lugar de la red; los hashes se siguen comprobando.
- Eventos: `packs://progress` con `{ id, done, total }`. Interfaz: `src/features/design/downloadable-packs.ts` (`useDownloadablePacks`).
- Tests: `manifest_parses` (forma de la URL del repositorio, `pack.json` presente, hashes de 64 caracteres, y cada URL de fichero supera la lista de permitidos `allowed_url`), `mismatched_hash_is_rejected`, `previous_version_leftovers_are_removed`; el ignorado `balatro_live` descarga y comprueba 7 estilos propios.

### Balatro

El único pack descargable hasta ahora (`id: balatro`, versión 4, `scaling: pixel`). Marcos de pixel art con la temática del juego, construidos a partir de siete plantillas PSD, cada una expuesta como estilo propio: `joker`, `planeswalker`, `spectral`, `tarot`, `planet`, `voucher`, `land` (los nombres para mostrar salen de los mapas `name` por idioma del pack; las versiones 1 a 3 llamaban a cuatro de ellos `tierra`, `planeta`, `espectral` y `vale`, y los mazos guardados pueden usar cualquiera de los dos nombres). Seis heredan de `classic`, `land` de `fullArt`. El `pack.json` del repositorio declara `estiloPorDefecto: joker`, así que una carta que se queda en un estilo integrado se pinta con `joker` (Arte completo, con `land`); con un commit fijado anterior a ese campo se usa el primer estilo basado en el clásico por id (`spectral`). Usa:

- `layouts`: todos los estilos tienen un layout `token`; `land` tiene además `basic`, elegido por `layoutRules` cuando la carta es una tierra básica.
- 31 símbolos propios (`W U B R G C T`, `0` a `20`, `X Y Z`) dibujados como fichas de póker, con `costSpacing` 0,122.
- 13 etiquetas de pastilla (rarezas, `legendary`, tipos de tierra básica) con el texto escrito por el motor en el idioma del diseño. `build.py` (`clean_pill`) quita de cada pastilla el texto inglés de la plantilla: una fila cuyo centro no es todo del color de relleno se cambia por la fila limpia más cercana con el mismo contorno (la sombra de abajo conserva su color), así una palabra traducida nunca se pinta encima de la inglesa.
- Cajas del coste: las cajas de 4, 5 y 6 manás de la plantilla son solo la parte izquierda que alarga la de 3 (acaban rectas debajo de ella), así que la de 3 se pinta con 3 o más símbolos y la pieza larga encima.
- `joker`: la ventana del arte sigue a la línea de tipo (`h` = `yType-15.214`, justo la ventana de la plantilla con la caja más pequeña). Cuando unas reglas largas hacen crecer la caja, dos trozos de `frame__frame.png` suben con la línea de tipo: el oscuro bajo el arte acortado y el borde inferior de la ventana con sus esquinas pixeladas. Con la caja tal como está dibujada coinciden con el marco, así que las cartas cortas salen idénticas píxel a píxel.
- Un hueco `ribbon` en cada estilo (una línea pequeña centrada bajo el título, gris claro en los marcos oscuros y gris en los claros), para que una colección que pone el nombre original en la cinta no lo mande al pie de una sola línea.
- `textColors` (colores de resaltado y de palabra de habilidad), `badges` (incluida `loyaltyPng`), `substitutions` (8 caracteres tipográficos asignados a ASCII para la letra pixel), `footerTemplate` (pie de una sola línea) y una caja de reglas dinámica con `comfortHeight` en seis de los siete estilos (`planeswalker` usa una caja fija).
- La letra `m6x11plus.ttf` (de uso libre con atribución; el fichero de licencia se distribuye y se guarda en la máquina del usuario).
- El formato admite variantes, pero el `pack.json` actual no declara ninguna.
- Extras: dos reversos de carta, fichas, tierras básicas y cartas ya hechas del mazo de ejemplo.

Cuando el manifiesto pasa a un commit nuevo del repositorio de packs, un pack instalado muestra los ficheros cambiados como pendientes (`missing`) hasta que el usuario lo vuelve a descargar desde «Letras, marcos y símbolos»; un cambio que solo toca los layouts es un único fichero, `pack.json`. Deducido: mientras tanto la copia instalada sigue cargando con sus layouts anteriores, porque los packs se leen del disco diga lo que diga el manifiesto.

Los créditos están en el `CREDITS.md` del pack. Las plantillas y las cartas de ejemplo originales son de **u/Poke_Hybrids** ([publicación original](https://www.reddit.com/r/mtg/comments/1fglapq/balatrothemed_mtg_proxy_deck/)); PoolFlamingo las ha integrado en Tapete como este pack, pero no es su creador original. La autorización expresa para redistribuirlas dentro de Tapete está **pendiente de confirmación**, y no consta ninguna licencia para ellas. Balatro pertenece a su editor, y las cartas son proxies para jugar, no para vender.

## El repositorio de creación de packs

El contenido de los packs se construye y se versiona en un repositorio aparte, clonado junto a este (`tapete-app-packs`, publicado como `PoolFlamingo/tapete-packs`; las copias hasta la 4.2 lo descargan por su ruta anterior, `PoolFlamingo/proxy-builder-packs`, que GitHub sigue sirviendo). Tiene sus propias sesiones de trabajo e historial, y la app solo lo ve a través del manifiesto. Estructura del repositorio:

```
tapete-app-packs/
  README.md
  balatro/
    pack.json         the pack definition
    layers/<template>/  PNG layers cropped to the card area (common, joker, land, planeswalker, planet, spectral, tarot, voucher)
    symbols/          mana chips
    labels/           rarity, legendary and land-type pills
    fonts/            m6x11plus.ttf and its licence
    extras/{cards,tokens,backs,lands}/   ready-made images
    extras.json       inventory of extras (kind and display name)
    CREDITS.md
    source/           convert.py, build.py, layouts.py, manifest.py, inventory.json/.md, references.json, views/
```

Las carpetas, los nombres de fichero, los ids de estilo y las claves de JSON están en inglés (versión 4 del formato). Las releases de Tapete hasta la 4.1 no la pueden leer; siguen descargando la versión anterior del commit que fija su manifiesto, y por eso el historial de este repositorio nunca se reescribe.

Flujo de trabajo (del README del repositorio, ejecutado dentro de `balatro/source/` en un virtualenv con `psd-tools`, `pillow` y `numpy`; siempre `python -I`):

1. `convert.py <carpeta con los PSD> ..`: exporta todas las capas de imagen (excepto la ilustración de muestra, el texto y las muestras de color) recortadas al área de carta de un lienzo de 1365 x 1855, con la zona de cada capa en mm, y escribe `inventory.json`/`inventory.md`. Las capas de texto se registran con caja, tamaño, color y alineación. Las capas visibles se recomponen y se comparan con el compuesto del propio PSD como comprobación.
2. `build.py .. <carpeta con los extras originales> <m6x11plus.ttf>`: genera símbolos, etiquetas, las cajas de color de `layers/common`, copia las letras y los extras (recortados sin los 3 mm de sangrado) y escribe `pack.json`. **Borra las capas que no usa**, así que hay que volver a ejecutar `convert.py` antes de repetir este paso.
3. `manifest.py .. <commit>`: imprime la entrada del manifiesto de la app para el pack (el SHA-256 de cada fichero, la lista de letras con licencias, los extras con prefijo `extras/` y hashes). Omite `source/`, `extras/`, `fonts/`, `golden/`, `extras.json`, `README.md`, `CREDITS.md` de `files`.

Publicar una versión nueva del pack:

1. Hacer commit y push de los cambios del pack al repositorio de packs (el commit debe existir en el remoto porque la app descarga por commit).
2. Ejecutar `manifest.py` con ese hash completo de commit y sustituir la entrada del pack en `src-tauri/assets/downloadable-packs.json`.
3. Ejecutar los tests de la app (`manifest_parses`) y, opcionalmente, el ignorado `balatro_live`.
4. Sacar una release de la app; los jugadores reciben los ficheros nuevos la próxima vez que abran la descarga del pack (solo se bajan los ficheros que han cambiado).

Durante el desarrollo, usa `TAPETE_PACKS_LOCAL` con un commit de relleno (que no sea de 40 hex) en el manifiesto para probar antes de hacer push. Los tests del lado del motor que necesitan el contenido del pack (`balatro_with_its_images`, `balatro_matrix`, `balatro_against_the_author`) reciben la carpeta del pack mediante `TAPETE_BALATRO` (véase [Motor del diseñador](Motor-del-diseñador)).

## Catálogo de letras libres

`src-tauri/assets/free-fonts.json` lista 22 familias con licencia OFL del repositorio de Google Fonts, fijadas a un commit, con el SHA-256 y el tamaño de cada fichero y de cada licencia. Se descargan con un botón del diálogo de recursos, no están en el repositorio ni en los instaladores y se importan como cualquier letra del usuario.

Entrada (`FontFamily`): `id`, `family` (el nombre usado en colecciones y packs), `usage` (`FontUse`: `title`, `rules`, `ambos`), `italic` (tiene cursiva, usada para el texto recordatorio y de ambientación), `files: [{ path, sha256, bytes }]`, `license: { path, sha256 }`. Raíz: `commit` y `base` (`ofl/`).

Criterio de selección: legibles a tamaño de carta, sin trazos finos. Familias: Cinzel, Almendra, Uncial Antiqua, Grenze Gotisch, Eczar, Amarante, Metamorphous, Inknut Antiqua, Bitter, Domine (títulos); Grenze, Caudex, Cardo, Vollkorn, Libre Baskerville, Literata, Merriweather, Lora, Pixelify Sans (ambos; Pixelify Sans es la alternativa libre a la letra de Balatro); Crimson Pro, Source Serif 4, PT Serif (reglas). Las imágenes de muestra están en `src/assets/fonts/<id>.png`.

Flujo (`free_fonts.rs`):

- `list(state)`: `FreeFont { id, family, usage, italic, downloaded, bytes }`; `downloaded` cuando el SHA-256 de todos los ficheros ya está entre las letras importadas (el id de la letra es el hash del fichero).
- `download(state, id)`: para cada fichero que aún no está, baja `https://raw.githubusercontent.com/google/fonts/<commit>/ofl/<path>`, exige el SHA-256 fijado, lo importa con `import_font_data(data, "ttf")` (guardado como `fonts/<sha256>.ttf`), luego baja y verifica la licencia y la escribe en `fonts/licenses/<id>-OFL.txt`. Cualquier desajuste aborta con `ErrorCode::Network`.
- Tests: `catalog_is_well_formed` (commit de 40 caracteres, al menos 10 familias, ids únicos, cada ruta empieza por su id y termina en `.ttf` sin `..`, hashes de 64 caracteres, la licencia termina en `OFL.txt`), `before_download_none_is_present`; los ignorados `files_match_the_catalog` (necesita `TAPETE_GF`, una copia local del repositorio de Google Fonts; comprueba los hashes y que cada fichero registra la familia declarada) y `live_tests`.
- Añadir una familia: copiar sus ficheros y su licencia del repositorio de Google Fonts en el commit (el fijado o uno nuevo), calcular el SHA-256 y el tamaño, añadir una entrada, añadir un PNG de muestra, ejecutar el test de hashes ignorado con `TAPETE_GF`. Si el commit cambia, **todas** las entradas deben seguir coincidiendo con ese commit.

## Modelo de seguridad

- **Contenido fijado.** Todo el contenido remoto de los packs se direcciona por un hash de commit completo y se verifica con un SHA-256 guardado en el binario de la app (`images.json`, `downloadable-packs.json`, `free-fonts.json`). Se rechaza una rama sobrescrita a la fuerza, un fichero cambiado o una respuesta manipulada (`ErrorCode::Network`), así que un host comprometido no puede inyectar imágenes ni letras.
- **Escrituras atómicas.** Los ficheros se escriben con `write_atomic` (temporal y luego renombrado), de modo que un fallo no deja ningún fichero a medias que pueda pasar por completo; la siguiente ejecución vuelve a comprobar los hashes.
- **Lista de permitidos para el repositorio de packs.** `downloadable_packs.rs` pasa por `state.external` (`sources::ExternalFetcher`), que solo acepta la lista cerrada `ALLOWED` de `src-tauri/src/sources/mod.rs` (la entrada del repositorio de packs es `raw.githubusercontent.com` con el prefijo de ruta `/PoolFlamingo/tapete-packs/`), vuelve a comprobar cada redirección y limita cada descarga a `MAX_IMAGE` (15 MiB). Un test unitario comprueba que todas las URL del manifiesto superan la lista.
- **Original y letras.** `original.rs`, `free_fonts.rs` y `cjk_fonts.rs` (las letras CJK, catálogo `src-tauri/assets/cjk-fonts.json`, véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)) usan su propio cliente `reqwest` con URL de repositorio fijadas en tiempo de compilación (Card Conjurer, Google Fonts) y los hashes fijados, no la lista de permitidos de `ExternalFetcher`. Sus prefijos de URL no los puede controlar el usuario.
- **Vista web.** El contenido del pack lo baja Rust; la vista web nunca sale a la red (su CSP en `tauri.conf.json` solo permite `connect-src` a los endpoints de IPC), solo muestra imágenes renderizadas mediante `tapimg://`. Véanse [Arquitectura](Arquitectura) y [Fuentes externas](Fuentes-externas).
- **Packs de usuario.** Solo se leen `.json`, `.svg`, `.png`; los topes de tamaño se aplican a los zip; el id se sanea y `builtin` está reservado; las rutas que contienen `..` se omiten. Un pack de usuario es de confianza en la medida en que `resvg` rasteriza sus SVG; **Deducido:** un SVG hostil, como mucho, puede producir píxeles incorrectos o malgastar CPU, ya que no interviene ningún motor de scripts.
- **Licencias.** Las letras descargadas conservan el texto de su licencia junto a ellas en `fonts/licenses/`.

## Notas sobre la documentación existente

`docs/frame-packs.md` es la guía de creación mantenida, en inglés: describe la versión 4 y tiene una sección «Versions 1 to 3» con todos los nombres antiguos. Afirmaciones contrastadas con el código en esta página: reglas de versión del pack, paletas y huecos obligatorios, claves de `when`, nombres y tamaños de los layouts, `TAPETE_PACKS_LOCAL`.

## Por dónde empezar para ampliarlo

| Objetivo | Empezar por |
|---|---|
| Un campo nuevo en `pack.json` | `pack.rs` (añadirlo con `#[serde(default, skip_serializing_if…)]`, subir `PACK_VERSION` solo si una app antigua lo pintaría mal), consumirlo en `render.rs`, documentarlo en `docs/frame-packs.md` y aquí |
| Una condición `when` nueva | `Condition`, `Facts` y `Condition::holds` en `pack.rs`, rellenar `Facts` en `render::facts_of` |
| Un pack descargable nuevo | construirlo en el repositorio de packs, añadir su entrada de manifiesto, asegurarse de que su prefijo de URL está permitido en `ALLOWED` |
| Un layout de pack nuevo | añadirlo al `pack.json` integrado y su SVG, añadir un caso en `tests/layouts.rs` ([Composición del diseñador](Composición-del-diseñador)) |

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador)
- [Motor del diseñador](Motor-del-diseñador)
- [Composición del diseñador](Composición-del-diseñador)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [Interfaz del diseñador](Interfaz-del-diseñador)
- [Fuentes externas](Fuentes-externas)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
