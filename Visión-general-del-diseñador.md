# Visión general del diseñador

[English](Designer-Overview) · **Español**

El diseñador de cartas (la vista «Diseñar», el editor de cartas de la 2.x) convierte los datos mecánicos de una carta real de Magic más unas pocas decisiones temáticas (nombre, texto de ambientación, ilustración, marco, pie) en una carta proxy pintada desde cero. Vive en un motor Rust puro (`proxy-core::diseno`), una capa fina de la app que lo alimenta y una vista React que solo edita los datos y pinta las vistas previas.

Esta página define los conceptos y muestra cómo encajan las piezas. Los detalles se reparten entre [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos), [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador) e [Interfaz del diseñador](Interfaz-del-diseñador).

## Qué es el diseñador (y qué no es)

- **Pinta cartas** a partir de datos: una cara de una carta por llamada, a cualquier ancho en píxeles, en un idioma de diseño dado (cualquiera de los 15 códigos de `DesignLang`; véase la sección «Idiomas de diseño»). La misma llamada sirve para la vista previa en pantalla, las miniaturas, la exportación a PNG y el PDF (véase [Imagen y PDF](Imagen-y-PDF)).
- **No** edita el texto mecánico de la carta. El coste, la línea de tipo, el texto de reglas, la fuerza/resistencia, la rareza y el nombre original son una instantánea de los datos de Scryfall (`CardData`) que el formulario nunca edita. Lo único que escribe el usuario es temático: nombre, ambientación, ilustración, marco, pie. Las reglas se pueden sobrescribir a mano (`FaceTexts.rules_override`), lo que marca la carta como «editada a mano» con un `Aviso::ReglasEditadas`.
- Es **determinista**. Nada lee las letras del sistema; solo se usan las letras cargadas en el motor, así que una carta se renderiza igual en todas las máquinas. `render` es una función pura de sus entradas (`src-tauri/crates/proxy-core/tests/dorados.rs` → `dos_renders_iguales_dan_los_mismos_bytes`).
- Sigue la regla del proyecto «lo pesado vive en Rust»: React nunca maqueta texto ni calcula geometría (véase [Arquitectura](Arquitectura)).

## Conceptos básicos

Todos están definidos en `src-tauri/crates/proxy-core/src/diseno/modelo.rs` y se exportan a TypeScript con `ts-rs` (`src/bindings/`).

| Concepto | Tipo | Qué contiene |
|---|---|---|
| Diseño de carta | `CardDesign` | El diseño completo de una carta: `style`, `estilo_pack` / `variante_pack` opcionales, `frame` propio opcional, un `FaceDesign` por cara, `before` (cómo restaurar la carta original), la instantánea `card`, `footer`, `options`, `emblem`, el id de `collection`, `thumb_key`. Se guarda en `DeckCard.design` (opcional; ausente en las cartas no diseñadas). |
| Instantánea mecánica | `CardData` / `FaceData` | El `layout` de Scryfall, palabras clave, rareza, efectos de marco, colores, identidad de color, `cmc`, edición, número de coleccionista, artista y, por cara: nombre, coste de maná, línea de tipo y reglas **por idioma** (`ByLang<String>`), nombre impreso en español (`printed_name_es`) y en los demás idiomas (`printed_names`), colores, fuerza, resistencia, lealtad, defensa. También `oversized`, modificadores de Vanguard, `meld_arriba`, `sin_texto_es` / `sin_texto` (idiomas sin impresión: su texto es el texto Oracle en inglés), y `externa` en una carta que Scryfall no tiene (una ficha de Cockatrice; entonces `scryfall_id` va vacío y `CardData::clave()` es `cockatrice:<id>`; sin ella no se escribe, así los diseños de antes no cambian de huella). |
| Cara temática | `FaceDesign` / `FaceTexts` / `ArtRef` | Por cara: ilustración opcional (`ArtRef { image, source, framing }`) y textos por idioma (`ByLang<FaceTexts>`: `name`, `flavor`, `rules_override`) y, en las cartas de dos caras impresas, estilo y ajustes propios opcionales (`ajustes: AjustesCara`: `style`, `estilo_pack`, `variante_pack`, `frame`, `emblem`, `options`). |
| Colección | `Collection` | Un aspecto de grupo reutilizable: estilo por defecto, marco, emblema, código de edición, letra de rareza, año, artista, crédito, universo, colocación del nombre original, plantilla de pie por idioma, letra de título/reglas, límites de estrechado del título, grosores de letra, ajustes finos. Se guarda en la tabla `presets` con `kind = collection` (véase el comentario de documentación de `Collection`). |
| Opciones de marco | `FrameOptions` | `pack` (`builtin` o el id de un pack importado), `color` (`FrameColor`: `Auto`, `Palette`, `Gradient`, `Custom`), `crown` (`OnOffAuto`), `rules_box` (`RulesBox`: `Auto`, `Dark`, `Light`, `Tint`). |
| Ajustes finos | `FineTuning` | Desplazamientos en milímetros por texto, opacidad de la caja de reglas, radios de esquina de la ilustración y de la carta, difuminado de abajo de la ilustración, altura de la caja de reglas, multiplicadores de tamaño por texto, multiplicadores de interlineado. Vive en la colección o en la carta. Siempre pasa por `FineTuning::limitado()`. |
| Aviso | `Aviso` | Un informe de problema tipado y neutro respecto al idioma (el texto no cabe, falta una letra, faltan símbolos, el pack no tiene un layout…). Rust nunca escribe prosa; la interfaz traduce según `kind` (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)). |
| Diseño efectivo | `DisenoEfectivo` | El diseño con la colección y los valores de fábrica ya resueltos. Es lo que consume el pintor y con lo que se calcula la huella de renderizado. |

### Estilos

`DesignStyle` tiene cuatro estilos integrados: `Borderless` («despejado»: ilustración sobre toda la carta), `Extended`, `Classic` (ventana de ilustración más marco completo) y `FullArt` (tierras básicas apaisadas). «Ficha» **no** es un estilo sino un layout que todos los estilos saben pintar. Un pack de marcos puede añadir estilos propios con otros ids (`CardDesign.estilo_pack`), que heredan de uno de los cuatro (véase [Packs de marcos](Packs-de-marcos)).

## El diseño efectivo: carta > colección > fábrica

`efectivo(d, coleccion)` en `src-tauri/crates/proxy-core/src/diseno/efectivo.rs` resuelve cada valor sobrescribible en este orden:

1. el valor fijado en la carta (`CardDesign.frame`, `options.*`, `footer.*`, `emblem`),
2. si no, el valor de la colección de la carta (solo si `d.collection` coincide con el id de la colección),
3. si no, el valor de fábrica (constantes en `modelo.rs`: `ESTRECHADO_DEFECTO`, `ESTRECHADO_BASE_DEFECTO`, `PIE_DEFECTO`, `FrameOptions::default()`).

Motivo: cambiar una colección (por ejemplo, el color de su marco) debe reestilizar todas sus cartas a la vez, así que una carta guarda `frame: None` salvo que el usuario le haya dado explícitamente un marco propio. Detalles de la resolución que conviene conocer:

- Los campos del pie se resuelven uno a uno (`number` siempre sale de la carta; `rarity`, `set_code`, `artist`, `credit`, `universe`, `year`: carta > colección > derivado de los datos de Scryfall). La plantilla del pie es por idioma y una vacía recurre a `PIE_DEFECTO`.
- `original_name`: `Auto` en la carta remite a la colección, y `Auto` también allí significa `Footer`. El resultado nunca es `Auto`.
- Estrechado del título (`squeeze_min`, limitado a 55-75 %) y el mínimo que se aplica siempre (`squeeze_base`, limitado entre `squeeze_min` y 1.0).
- Los grosores de letra de la colección se limitan a 100-900.
- Si `d.collection` nombra una colección que ya no existe, se activa `coleccion_perdida` y se usan los valores de fábrica (la app añade `Aviso::ColeccionPerdida` en `src-tauri/src/diseno/vista.rs` → `avisos`).

### La huella de renderizado (`huella`)

`huella(e, lang, cara, recursos)` es un SHA-256 del JSON del diseño efectivo, el idioma, el índice de la cara, una huella en cadena de los recursos (letras, pack, símbolos) y `VERSION_MOTOR` (un entero en `src-tauri/crates/proxy-core/src/diseno/mod.rs`).

- Como lo que se hashea es el diseño *efectivo*, editar una colección cambia la huella de todas las cartas que la usan y nunca se sirve un renderizado obsoleto.
- `efectivo` borra `thumb_key` y pone `status` a `Draft` en su copia, de modo que lo que no cambia píxeles no cambia la huella.
- Subir `VERSION_MOTOR` invalida todos los renderizados en caché y todas las miniaturas guardadas (un `CardDesign.thumb_key` que no coincide dispara `design_rerender`).
- Solo el idioma pintado entra en la huella (`solo_su_idioma`): editar el nombre francés no repinta la carta en español. Si el texto del diseño lleva algún emoji, se añade `|emoji-noto`, así un cambio de letra de emoji solo repinta esas cartas. Véase [Motor del diseñador](Motor-del-diseñador).
- Trampa conocida: un campo opcional nuevo en `CardDesign` debe usar `skip_serializing_if = "Option::is_none"`; si no, cambia el JSON de todos los diseños existentes y con él su huella. Los comentarios de `estilo_pack` y `variante_pack` dicen justo esto.

## Idiomas de diseño

El idioma de diseño es por mazo (`PrintSettings.design_lang`: inglés en los mazos nuevos; los guardados antes de existir el campo se leen en español por `#[serde(default)]`) e independiente del idioma de la interfaz. `DesignLang` tiene 15 valores con los códigos de Scryfall, en el orden de la tabla de idiomas de la app (`src/lib/idiomas.ts`): `es`, `en`, `fr`, `de`, `it`, `pt` (Brasil), `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs`, `zht`.

- Cada valor por idioma es un `ByLang<T>`: `es` y `en` siempre, los demás solo si existen. Un diseño que solo usa español e inglés se guarda byte a byte como en la 2.5.x, que lo sigue leyendo; los códigos desconocidos de versiones más nuevas se ignoran.
- El español y el inglés se comportan exactamente como antes (mismas huellas, mismos píxeles). Los demás idiomas no toman prestados los textos temáticos ingleses: sin textos propios, la carta enseña el nombre y las reglas impresos oficiales.
- El rumano, el polaco, el neerlandés y el ucraniano no tienen impresiones en Scryfall (`DesignLang::impresas()` es falso): las reglas son el Oracle en inglés y la carta lleva `Aviso::SinTextoOficial`; las líneas de tipo y las palabras fijas del motor salen de tablas sin red.
- El japonés, el coreano y el chino necesitan una letra descargada (Noto Sans JP/KR/SC/TC); mientras no está, la carta lleva `Aviso::FaltanLetras`.
- Elegir un idioma nuevo completa los diseños del mazo (bajando la impresión de cada carta) desde la app; véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador).

Detalles del modelo y del motor: [Motor del diseñador](Motor-del-diseñador).

## Cómo encaja en la app

```mermaid
flowchart LR
  subgraph UI["React: src/features/disenar"]
    Form["formulario.tsx, ajustes-finos.tsx"]
    Prev["vista-previa.tsx, arte-en-vivo.tsx"]
  end
  subgraph App["Tauri app: src-tauri/src/diseno + commands/diseno.rs"]
    Draft["borrador.rs: Scryfall to CardData"]
    Res["recursos.rs: fonts, symbols, packs, per-thread Motor"]
    Paint["pintar.rs / vista.rs: efectivo + huella + render"]
  end
  subgraph Core["proxy-core::diseno (pure)"]
    Eff["efectivo"]
    Rend["render + componer"]
    Txt["texto + pintar + simbolos"]
    PackM["pack"]
  end
  Form -- "call()" --> Draft
  Prev -- "pbimg://.../d/huella/ancho" --> Paint
  Draft --> Eff
  Res --> Rend
  Paint --> Eff --> Rend --> Txt
  Rend --> PackM
  Paint --> PDF["Exportación a PDF (Imaging-and-PDF)"]
```

- **Datos**: una carta diseñada es un `DeckCard` corriente con `design: Some(CardDesign)`. `CardDesign::blobs()` lista todas las imágenes de las que depende el diseño (ilustración, origen del «recorte de la carta», emblema propio, la imagen previa al diseño, un reverso propio) para que la app pueda protegerlas de la recolección de basura de blobs (`blob_refs`; véase [Almacenamiento y blobs](Almacenamiento-y-blobs)). `before` guarda lo necesario para deshacer el diseño (`BeforeDesign`: origen, anverso, reverso, ediciones).
- **Vista previa**: la interfaz pide una imagen por huella y ancho a través del protocolo `pbimg://` (`…/d/<huella>/<ancho>`); la app resuelve la huella a un diseño efectivo registrado y lo renderiza (`src-tauri/src/diseno/vista.rs`). Véase [Vista previa en vivo](Vista-previa-en-vivo).
- **Arrastrar la ilustración** no espera a Rust: la app pinta la carta una vez sin ilustración (`render_capa` → `CapaVista`; en las compuestas, la carta entera con la ventana de esa parte transparente y su giro) y React coloca la ilustración debajo con las mismas cuentas que `pintar_arte`. Véase [Interfaz del diseñador](Interfaz-del-diseñador).
- **PDF**: el exportador pinta cada carta diseñada desde el diseño al tamaño y los PPP pedidos en lugar de incrustar un bitmap. Véase [Imagen y PDF](Imagen-y-PDF) y [Exportación](Exportación).
- **Cartas grandes** (planos, planes, Vanguard) tienen sus propias hojas en el `PagePlan`, porque miden 88,9 x 127 mm (`medida_grande`). Véase [Motor de maquetación](Motor-de-maquetación) y [Composición del diseñador](Composición-del-diseñador).
- **Recursos** (los SVG de símbolos de Scryfall, las letras importadas, los packs de marcos) viven bajo `app_data_dir` (`simbolos/`, `fuentes/`, `marcos/<id>/`, `letras-cjk/`) y los carga `src-tauri/src/diseno/recursos.rs`. Su huella combinada (`Instantanea.huella`) entra en la huella de renderizado. Detalles en [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador).

## Mapa de módulos (`src-tauri/crates/proxy-core/src/diseno/`)

| Módulo | Responsabilidad | Página |
|---|---|---|
| `modelo.rs` | `CardDesign`, `CardData`, `Collection`, `FineTuning`, `Aviso`, constantes | esta página |
| `efectivo.rs` | `efectivo`, `DisenoEfectivo`, `huella` | esta página |
| `borrador.rs` | utilidades de texto puras: sustitución del nombre en las reglas, nombre/reglas efectivos, numeración del pie | [Motor del diseñador](Motor-del-diseñador) |
| `letras.rs` | catálogo de letras (`Letras`) sin letras del sistema; respaldos de latín/cirílico y CJK | [Motor del diseñador](Motor-del-diseñador) |
| `texto.rs` | texto enriquecido, composición/maquetación con `parley`, ajuste a la caja | [Motor del diseñador](Motor-del-diseñador) |
| `pintar.rs` | contornos de glifos a píxeles con `tiny-skia` | [Motor del diseñador](Motor-del-diseñador) |
| `simbolos.rs` | SVG de símbolos de maná y símbolos propios del pack | [Motor del diseñador](Motor-del-diseñador) |
| `render.rs` | pinta una cara en un lienzo de cualquier tamaño (`pintar_cara`) | [Motor del diseñador](Motor-del-diseñador) |
| `pack.rs` | formato de pack de marcos, validación, definiciones de los packs integrado y Original | [Packs de marcos](Packs-de-marcos) |
| `componer.rs` | partidas, secuela, flip, batalla, meld, cartas grandes | [Composición del diseñador](Composición-del-diseñador) |
| `maquetacion.rs` | layout de Scryfall a `Maquetacion` / `Cuerpo` | [Composición del diseñador](Composición-del-diseñador) |
| `estructura.rs` | convierte el texto de reglas en habilidades, capítulos, niveles (palabras de nivel y cabeceras en todos los idiomas impresos), y el plano de las mazmorras | [Composición del diseñador](Composición-del-diseñador) |
| `textos_motor.rs` | palabras fijas que pinta el motor por idioma de diseño (palabra de nivel, recordatorio de Fusionar, código de idioma del pie) | [Motor del diseñador](Motor-del-diseñador) |
| `tipos_idiomas.rs` | líneas de tipo sin red en los idiomas que no son el español | [Motor del diseñador](Motor-del-diseñador) |
| `emoji.rs` | pintado de emoji en color (Noto COLRv1) | [Motor del diseñador](Motor-del-diseñador) |
| `cuerpos.rs` | cuerpos de secciones con insignias, columnas de aventura, plano de la mazmorra | [Composición del diseñador](Composición-del-diseñador) |

Tipo de error público: `DisenoError` (`LetraNoValida`, `SimboloNoValido`, `Lienzo`). Constantes: `VERSION_DISENO` (1, formato de `CardDesign`), `VERSION_MOTOR` (versión del motor), `MM_POR_PT`.

`proxy-core` sigue siendo puro (sin Tauri, sin red, sin base de datos), y por eso el motor recibe las imágenes a través del trait `Imagenes` y los símbolos, letras y packs como valores ya cargados.

## Por dónde empezar para ampliarlo

| Objetivo | Empezar por |
|---|---|
| Un campo nuevo en un diseño | `modelo.rs` (añadirlo con `#[serde(default, skip_serializing_if…)]`), luego `efectivo.rs` si puede heredarse de una colección, luego `render.rs`; ejecutar `pnpm bindings`. |
| Un layout de carta nuevo | `maquetacion.rs::maquetacion`, `componer.rs::render`, los layouts del pack y un caso en `tests/layouts.rs`. Véase [Composición del diseñador](Composición-del-diseñador). |
| Un aspecto de marco nuevo | un pack, no código. Véase [Packs de marcos](Packs-de-marcos). |
| Píxeles cambiados a propósito | subir `VERSION_MOTOR` y refrescar las imágenes doradas. |

## Véase también

- [Motor del diseñador](Motor-del-diseñador)
- [Composición del diseñador](Composición-del-diseñador)
- [Packs de marcos](Packs-de-marcos)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [Interfaz del diseñador](Interfaz-del-diseñador)
- [Diálogo Editar carta](Diálogo-Editar-carta)
- [Modelo del mazo](Modelo-del-mazo)
- [Arquitectura](Arquitectura)
