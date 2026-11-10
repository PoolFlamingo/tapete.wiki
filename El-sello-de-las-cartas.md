# El sello de las cartas

[English](The-Card-Stamp) · **Español**

Toda carta que sale de la app en papel o como fichero de imagen lleva una línea pequeña, «Tapete · No a la venta», en el idioma de la propia carta, y cada hoja del PDF lleva «Hecho con Tapete · No a la venta» en el margen, en el idioma de la app. El sello **no se puede apagar**. Todo vive en `proxy-core::sello` (`src-tauri/crates/proxy-core/src/sello.rs`) y `proxy-core::pdf::sello` (`src-tauri/crates/proxy-core/src/pdf/sello.rs`); la app solo decide dónde pedirlo.

## Por qué existe

- **Ninguna proxy puede pasar por una carta oficial sin que se note.** Una proxy impresa con la app es para jugar en casa y probar; un «no a la venta» visible en la cara de la carta impide que más adelante se venda o se cambie como si fuera auténtica, por descuido o de mala fe.
- **Es la marca que recomienda la comunidad para las proxies.** Marcar las proxies como no auténticas en el anverso es el consejo habitual; una línea bajo el copyright, donde las cartas de verdad llevan la letra pequeña, lo hace sin tapar nada de la carta.
- **Protege a la app.** Una herramienta que hace copias indistinguibles queda expuesta; una cuyo resultado dice siempre de dónde sale y que no se vende, no.

### Por qué no se puede apagar

Un interruptor anularía el sentido: las cartas que más necesitan la marca son justo las de quien la apagaría. No hay ajuste, ni campo en `PrintSettings`, ni parámetro en `export_pdf` o `card_export_image` que lo salte; en `commands/export.rs` toda casilla con imagen recibe un `SelloCasilla` (comentario: «El sello no se puede apagar»), y los tests comprueban que cada carta y cada hoja llevan su texto.

### De qué no protege

Quien edite el PDF o la imagen con otro programa puede quitarlo: en el PDF es texto normal encima de la carta, y en una imagen, unas pocas filas de píxeles. El sello garantiza que una carta hecha con la app no lo pierde **por descuido** (un ajuste olvidado, un fichero compartido sin pensar), no que alguien decidido no pueda borrarlo.

## Qué dice

`src-tauri/crates/proxy-core/assets/sello/textos.json` tiene dos tablas, cada una con los 15 idiomas de la interfaz (`es`, `en`, `fr`, `de`, `it`, `pt`, `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs`, `zht`):

| Tabla | Dónde va | Idioma | Ejemplo (`es`) |
|---|---|---|---|
| `carta` | En cada carta | El de la carta (`sello::idioma_de_carta`) | `Tapete · No a la venta` |
| `hoja` | En el margen de cada página del PDF | El de la app (`export_pdf` recibe `lang`) | `Hecho con Tapete · No a la venta` |

`texto_carta(lang)` y `texto_hoja(lang)` las leen; un idioma que falte sale en inglés y, si el JSON no se pudiera leer, con textos ingleses incrustados. «Tapete» no se traduce nunca. Los textos no están en los diccionarios de `src/i18n/` porque los pinta Rust, y el de la carta sigue a la carta, no a la interfaz.

## Dónde va y dónde no

| Salida | Sello | Cómo | Código |
|---|---|---|---|
| Exportar el PDF | Sí, en toda casilla con imagen (anversos, reversos, cartas grandes) más la línea de la hoja | **Texto vectorial encima de la imagen de la carta** | `pdf::sello::dibujar_sello`, `dibujar_linea_hoja`, llamadas desde `pdf::compose` |
| Miniaturas de las hojas en la vista previa | Sí | Pintado en los píxeles de la miniatura | `slot-view.tsx` manda `PreviewParams.sello = slot.sello`; `spec_de_miniatura` de `render.rs` pone `RenderSpec.sello` |
| Una carta guardada como imagen (clic derecho → «Exportar imagen») | Sí | Pintado | `generar` de `commands/imagen.rs` llama a `sello::pintar` |
| PNG de las cartas diseñadas | Sí, en cada idioma exportado | Pintado | `exportar` de `diseno/png.rs` llama a `sello::pintar(&mut imagen, t.lang)` |
| Hoja de calibración | No (no lleva cartas) | | `PdfMeta.hoja = None` en `pdf/calibration.rs` |
| Mesa de juego, diseñador, listas, rejillas de variantes, demás miniaturas | **Nunca** | | `mesa/preparar.rs` y todos los demás `RenderSpec` ponen `sello: None`; solo `SlotView` pone `sello` en `PreviewParams` |

Por qué la mesa y el editor quedan limpios: son vistas de trabajo, no algo que se imprime o se comparte, y el sello taparía la parte de abajo de la carta, donde se leen o se editan las líneas del artista y del set.

### Por qué texto vectorial en el PDF

En el PDF la imagen de cada carta no se toca: `spec_de_casilla` pone `sello: None`, así que un JPEG que ya encaja sigue entrando byte a byte (`passthrough`, véase [Imagen y PDF](Imagen-y-PDF)), sin recomprimir, y las copias idénticas se incrustan una sola vez. El sello se dibuja encima con krilla como glifos de un recorte de letra incrustado: sale nítido a cualquier PPP, no añade datos de imagen y se puede buscar y copiar (los glifos llevan su trozo de texto, así que el PDF tiene la correspondencia a Unicode). Pintarlo en los píxeles habría obligado a decodificar y recodificar todas las cartas.

## Dónde, en la carta

```text
 ┌──────────────────────────┐
 │ título              coste│
 │       ilustración        │
 │ línea de tipo            │
 │ texto de reglas          │
 │ artista · set · copyright│  <- la línea de letra pequeña
 │  Tapete · No a la venta  │  <- el sello, centrado, debajo
 └──────────────────────────┘
```

Centrado en la franja de abajo, **por debajo** de la línea del artista y del copyright: las cartas impresas dejan ahí un borde libre de unos 2,5 mm. Alternativas descartadas:

- **Esquina de abajo a la izquierda:** en las cartas sin borde y de arte completo es donde van el número de colección, el código del set y el artista; el sello los taparía.
- **Arriba:** la barra del título y las coronas de los marcos legendarios o especiales llegan al borde de arriba.

### Tamaño y sitios posibles (`SITIOS`)

`TAM = 0.0205` es el cuadratín en fracción del alto de la carta: 1,80 mm (unos 5,1 pt) en una carta de 88 mm, el tamaño del texto de copyright de las cartas impresas. `SITIOS` da cuatro sitios posibles, por orden de preferencia, cada uno un `Sitio { escala, base }` (escala sobre `TAM` y línea base en fracción del alto desde el borde de abajo):

| # | `escala` | `base` | Nota |
|---|---|---|---|
| 0 | 1,00 | 0,0135 | El de siempre |
| 1 | 1,00 | 0,0118 | Algo más abajo |
| 2 | 0,88 | 0,0108 | Más abajo y más pequeño |
| 3 | 0,80 | 0,0100 | Unos 4,1 pt, lo que baja a ~0,5 mm del corte |

Los sitios más bajos existen porque los marcos propios del diseñador y de los packs suelen llevar el pie más abajo que las cartas impresas; el sello baja en vez de subir para no tapar nunca la línea del artista.

### Imágenes propias y cartas diseñadas (`Origen`)

Los sitios de arriba son para una **imagen propia** (o de Scryfall), cuyo pie no se conoce: se queda exactamente así (`Origen::Propia`, lo que hace `colocar`). Una **carta diseñada** (la del editor: su casilla de la hoja, el PDF, la exportación a PNG y «Guardar como imagen» de una cara diseñada) se coloca con `colocar_como(img, linea, Origen::Diseno)`, porque su pie sí se conoce: la primera línea lleva solo el número y la rareza a la izquierda, y la segunda el artista y los derechos. Prueba, por orden, cada uno de estos sitios primero centrado y luego pegado al margen derecho (`Sitio.derecha`, borde derecho al 87,5 % del ancho):

1. `PIE_ALTO` (escala 0,90, línea base 0,0505): en la **primera línea del pie**, a la altura de «0016  R», por encima de la línea del artista y del copyright y por debajo de la línea del marco.
2. Los cuatro `SITIOS` de abajo.

El pie de fábrica pone el artista en el centro-izquierda de las dos líneas y la caja de fuerza/resistencia llega a la primera línea por la derecha, así que ahí el sello acaba abajo a la derecha, sin rozar nada. Una carta diseñada también pasa una prueba de fondo liso más estricta: además de la desviación típica, como mucho `TRAZOS_MAXIMOS` (0,04 %) de los píxeles de la caja de tinta pueden alejarse de la media (`TRAZO`, 28 niveles), lo que aparta el sello de las colas finas de las letras que la desviación sola no nota. La pastilla de último recurso no cambia y va abajo, centrada.

### Elegir sitio y fondo (`colocar`)

`colocar(img, linea)` mira la carta ya recortada a su medida (sin sangrado) y, para cada `Sitio` en orden, mide la luminancia del rectángulo que cubrirá la tinta (`Caja.tinta`). Lo transparente (las esquinas redondeadas) cuenta como papel blanco.

- Gana el **primer sitio con fondo liso** (desviación de la luminancia ≤ `LISO`, 14 sobre 0–255), y el sello va ahí solo (`Fondo::Banda`), en blanco o en negro, el que más contraste tenga con ese fondo. Sobre un fondo liso, el mejor de los dos da siempre al menos 4,58:1, por encima del 4,5:1 que pide WCAG AA para el texto pequeño.
- Si **ningún sitio es liso** (cartas sin borde o de arte completo, con la ilustración hasta el borde), se usa el que menos varía con una **pastilla oscura semitransparente** detrás del texto blanco (`Fondo::Pastilla`, `OPACIDAD_PASTILLA = 0.62`, elegida para que el blanco mantenga al menos 4,5:1 sobre cualquier fondo).

El resultado es una `Colocacion { sitio, fondo }`, y `Colocacion::color()` da el color del texto.

### Una sola cuenta para pantalla y papel

Como con el `PagePlan` ([Motor de maquetación](Motor-de-maquetación)), la geometría es una:

- `linea(texto, lang)` coloca los glifos: para cada carácter, su id de glifo, su x en cuadratines y su avance, leídos del mapa de caracteres y de las métricas de la letra al peso del sello. **Sin kerning ni maquetación de texto**, a propósito: el pintor de imágenes (tiny-skia) y el escritor del PDF (krilla) dibujan la misma `Linea`, así que no pueden discrepar por depender de dos maquetadores.
- `caja(linea, ancho, alto, sitio)` devuelve, en la unidad que use quien llama (píxeles en una imagen, puntos en el PDF), el cuadratín, el comienzo del texto y la línea base, el rectángulo de la pastilla y el de la tinta. Todo es fracción de la medida de la carta, así que una miniatura de 244 px y una impresión a 900 PPP ponen el sello en el mismo sitio relativo.
- `pintar(img, lang)` (imágenes) y `pdf::sello::dibujar_sello` (PDF) dibujan la misma `Linea` en la misma `Caja`; la pastilla es el mismo camino de `pastilla()` (lista de `Trazo`) en los dos.

En el PDF, la colocación se decide al preparar cada imagen: `sello::colocaciones(bytes, ancho_mm, sangrado_mm, langs)` decodifica la imagen preparada, le quita el sangrado y pasa `colocar` una vez por idioma. La misma imagen puede salir en casillas de idiomas distintos, y el ancho del texto cambia dónde cabe, así que `Encargo.idiomas` de `commands/export.rs` junta los idiomas de cada clave de imagen. Si para una casilla no hay colocación calculada, la exportación usa `SITIOS[0]` con pastilla, lo seguro sobre cualquier fondo.

`colocar` mira siempre la carta a la misma medida: antes de medir, reduce la imagen a `ANCHO_MIRADA` (400 px de ancho, filtro `Triangle`), le llegue a la resolución que le llegue. Una miniatura (146–745 px) y una imagen de impresión (300–900 PPP) miden así los mismos píxeles y eligen el mismo sitio y el mismo fondo, aunque un fondo esté justo en el umbral de liso. Por qué: es la misma regla que la de una sola geometría para pantalla y papel; la vista previa tiene que enseñar el sello justo donde saldrá impreso, y medir a cada resolución dejaría que pequeñas diferencias de detalle llevaran a las dos a elegir distinto.

### La línea de la hoja

`pdf::sello::base_hoja(page)` centra «Hecho con Tapete · No a la venta» (6 pt, gris 120) en el margen de abajo, por debajo del sangrado de todas las cartas y de todas las guías de corte, si ese margen mide al menos 3,2 mm; si no, en el de arriba; si tampoco cabe, la página va sin línea (las cartas siguen llevando su sello). Va en el idioma de la app porque le habla a quien tiene la hoja en la mano, mientras que el sello de la carta sigue a la carta.

## Qué idioma lleva cada carta

`sello::idioma_de_carta(card, lang_deck)`:

1. Una carta diseñada (`card.design` existe): el idioma de diseño del deck (`PrintSettings.designLang`), el idioma en el que se pinta la carta.
2. Si no, el idioma de la imagen: `CardMeta.imageLang` (las imágenes propias lo dicen aparte) y luego `CardMeta.lang` (el de la impresión).
3. Si no se sabe ninguno, el idioma de diseño del deck.

`sello::idioma(código)` pasa un código de Scryfall o de la interfaz a `DesignLang`; lo que no es uno de los 15 (latín, hebreo, pirexiano…) va en inglés. `layout::plan` guarda el resultado en `Slot.sello` (las dos caras y el reverso de una carta llevan el idioma de la carta), así que ni la pantalla ni el PDF deciden: `SlotView` pasa `slot.sello` y la exportación usa `slot.sello`. Los PNG de diseños usan el idioma de cada tarea (`t.lang`).

La línea de la hoja usa el idioma de la interfaz: `exportarA` (`src/features/export/acciones.ts`) manda `lang: leerIdioma()` y `export_pdf` lo convierte en `DesignLang` con `sello::idioma` (inglés si falta o no se conoce).

## Letras

| Idiomas | Letra | Por qué |
|---|---|---|
| Latín y cirílico (11 idiomas) | Montserrat, la variable que ya va incrustada en `assets/fuentes/Montserrat-Variable.ttf`, a peso `PESO = 600` | La instancia de fábrica de la variable es la de peso 100, demasiado fina para 5 pt en papel. `ubicacion` pone `wght` a 600 para métricas y contornos, y el PDF la incrusta con `Font::new_variable(.., [("wght", 600)])`. |
| Japonés, coreano, chino simplificado y tradicional | `assets/sello/sello-{ja,ko,zhs,zht}.ttf`: recortes de Noto Sans JP/KR/SC/TC, ya a peso 600, de unos 7 KB cada uno | Montserrat no tiene glifos CJK, y las Noto CJK enteras (de 10 a 18 MB cada una) se bajan aparte y solo cuando hacen falta (`letras_cjk.rs`). El sello tiene que salir siempre, así que van compilados en la app recortes mínimos con solo los caracteres de los textos del sello. |

`scripts/sello-letras.py` saca los recortes con fontTools: baja las mismas Noto fijadas que `src-tauri/assets/letras-cjk.json` (commit fijo de google/fonts, con SHA-256 comprobado), las instancia a peso 600, deja solo los caracteres de los textos `carta` y `hoja` de ese idioma y escribe `sello-<lang>.ttf` y `Noto-CJK-LICENSE.txt` (OFL). El resultado es reproducible. El uso está en su cabecera:

```sh
python3 -m venv /tmp/ft && /tmp/ft/bin/pip install fonttools==4.55.3
/tmp/ft/bin/python -I scripts/sello-letras.py <carpeta para las descargas>
```

**Hay que volver a pasarlo cada vez que cambie un texto `ja`, `ko`, `zhs` o `zht` de `textos.json`**: un carácter nuevo no tendría glifo en el recorte. El test `los_quince_idiomas_tienen_texto_y_todos_sus_glifos` falla si pasa.

## Cachés y huellas

- `RenderSpec.sello` es `Option<DesignLang>` con `skip_serializing_if = "Option::is_none"`. `RenderSpec::key()` saca la huella del JSON de la especificación, así que una sin sello se serializa igual que antes y conserva su clave: las miniaturas y renders de antes siguen valiendo y `PIPELINE_VERSION` no cambió. Una miniatura de hoja con sello tiene otra clave que la miniatura sin sello de la misma imagen usada en otro sitio (listas, variantes), así que las dos conviven en `app_cache_dir/renders/`.
- Con `sello` puesto, `passthrough()` es falso (cambian los píxeles), y `render_rgba` / `render_desde_imagen` pintan el sello en la carta a su medida de corte **antes** de añadir el sangrado, así que nunca cae en lo que se corta.
- Los diseños no cambian de huella: el sello se pinta después del motor del diseñador, sobre la imagen terminada, y no forma parte del diseño efectivo, así que las vistas previas y las cachés de diseños no se tocan.
- `PreviewParams.sello` es opcional (`#[ts(optional)]`, `serde(default)`), así que las URL `/r/` de antes siguen siendo válidas.

## Recorrido

```mermaid
flowchart TD
    D["Deck"] --> P["layout::plan"]
    P -->|"sello::idioma_de_carta"| S["Slot.sello (DesignLang)"]
    S --> SV["SlotView (slot-view.tsx)"]
    SV -->|"PreviewParams.sello"| R["pbimg:// /r/ → AppState::miniatura"]
    R -->|"spec_de_miniatura: RenderSpec.sello = Some"| RR["render_rgba: encuadre, retoques, bordes, sello::pintar, sangrado"]
    RR --> TH["miniatura de la hoja con el sello pintado"]
    S --> EX["export_pdf(deck, path, zip?, lang)"]
    EX --> EN["encargo: spec_de_casilla (sello: None) + Encargo.idiomas"]
    EN --> PR["render_para_pdf / render_diseno_para_pdf (el JPEG puede pasar tal cual)"]
    PR -->|"sello::colocaciones (quita el sangrado, colocar por idioma)"| CO["Colocacion por (clave de imagen, idioma)"]
    CO --> CP["pdf::compose: Casilla { imagen, sello }"]
    CP --> DS["dibujar_casilla y luego dibujar_sello (texto vectorial)"]
    CP -->|"PdfMeta.hoja = idioma de la app"| DL["dibujar_linea_hoja"]
    DS --> PDF["PDF"]
    DL --> PDF
```

## Tests

| Test | Fichero | Qué vigila |
|---|---|---|
| `los_quince_idiomas_tienen_texto_y_todos_sus_glifos` | `proxy-core/src/sello.rs` | Cada idioma tiene los dos textos, llevan «Tapete» y cada carácter tiene glifo con avance en su letra (pilla un recorte CJK desfasado). |
| `cabe_en_una_carta_sin_estrecharse_y_lejos_del_corte` | `sello.rs` | En cada idioma y cada `Sitio`: dentro de la carta con margen a los lados, lo que baja a 0,5 mm o más del corte, lo más alto por debajo de la línea del artista, cuadratín nunca por debajo de ~4 pt. |
| `el_idioma_de_una_carta` | `sello.rs` | Los códigos pasan a `DesignLang`; los desconocidos o ausentes, a inglés. |
| `sobre_un_borde_liso_va_solo_y_con_contraste` | `sello.rs` | Borde oscuro liso → texto blanco; claro → negro; los grises incómodos siguen sin pastilla. |
| `sobre_la_ilustracion_va_en_pastilla` | `sello.rs` | Un fondo con detalle lleva pastilla. |
| `si_el_pie_llega_abajo_busca_un_sitio_mas_bajo` | `sello.rs` | Una raya de texto donde iría el de siempre lo manda a un sitio más bajo que no la toca. |
| `pintar_solo_cambia_la_franja_del_sello` | `sello.rs` | Pintar solo cambia píxeles dentro de la caja del sello (español, japonés, ruso). |
| `la_colocacion_de_una_imagen_con_sangrado_es_la_de_la_carta_sin_el` | `sello.rs` | `colocaciones` quita el sangrado antes de mirar. |
| `dos_veces_lo_mismo_da_los_mismos_pixeles` | `sello.rs` | Pintar es determinista. |
| `la_miniatura_y_el_pdf_eligen_lo_mismo` | `sello.rs` | Miniaturas de 146, 244, 488 y 745 px de una carta de 1488 px eligen la misma colocación que la carta entera. |
| `con_sello_ya_no_va_tal_cual_y_solo_cambia_la_franja_de_abajo` | `proxy-core/src/imaging/pipeline.rs` | Con sello la clave cambia, ya no hay `passthrough` y solo cambia el 4 % de abajo. |
| `cada_carta_lleva_su_sello_y_cada_hoja_su_linea_sin_tocar_la_imagen` | `proxy-core/src/pdf/compose.rs` | Un objeto de texto por casilla más uno por página, el JPEG incrustado igual y una sola vez, «Tapete» se puede extraer, un relleno más por carta con pastilla, bytes deterministas. |
| `la_linea_de_la_hoja_va_en_el_margen_fuera_de_las_cartas_y_las_guias` | `pdf/compose.rs` | La línea de la hoja queda en el margen, por debajo de cartas y guías. |
| `el_sello_va_en_la_miniatura_y_nunca_pintado_en_la_imagen_del_pdf` | `src-tauri/src/render.rs` | `spec_de_miniatura` lleva el sello solo si se pide; `spec_de_casilla` nunca lo pinta. |
| `exportar_veinte_cartas_en_duplex` | `src-tauri/src/commands/export.rs` | La exportación de verdad: cada página tiene un texto por casilla (anversos y reversos) más su línea de hoja, y «Tapete» está en el texto. |
| «manda la instantánea del store, no lo guardado» | `src/features/export/__tests__/acciones.test.ts` | La pantalla manda `lang` a `export_pdf`. |

## Por dónde empezar para ampliarlo

- Cambiar un texto: editar `textos.json`; si es de `ja`, `ko`, `zhs` o `zht`, volver a pasar `scripts/sello-letras.py` y subir los recortes nuevos.
- Cambiar el tamaño o los sitios: `TAM` y `SITIOS` en `sello.rs`, sin romper `cabe_en_una_carta_sin_estrecharse_y_lejos_del_corte`. Como la colocación sale de fracciones de la carta, pantalla y PDF siguen solos.
- Una salida nueva que escriba imágenes de cartas para guardar o imprimir tiene que llevar el sello (`sello::pintar` sobre la carta recortada, o `RenderSpec.sello`); una vista de trabajo nueva, no.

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
