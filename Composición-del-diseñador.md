# Composición del diseñador

[English](Designer-Composition) · **Español**

La composición es la capa de `proxy-core::diseno` que decide *qué tipo de carta* es un diseño y cómo construirlo a partir del pintor de una sola cara: `maquetacion` clasifica la carta, `componer` monta las cartas de varias piezas (partidas, secuela, flip, batalla, meld, cartas grandes), `estructura` convierte el texto de reglas en habilidades/capítulos/niveles y `cuerpos` maqueta y pinta las secciones resultantes con insignias.

Se apoya en el pintor de caras descrito en [Motor del diseñador](Motor-del-diseñador) y depende de los layouts del pack descritos en [Packs de marcos](Packs-de-marcos). Los conceptos están en [Visión general del diseñador](Visión-general-del-diseñador).

## Dos decisiones por carta

Para cada diseño el motor toma dos decisiones independientes, ambas en `src-tauri/crates/proxy-core/src/diseno/maquetacion.rs`:

1. `maquetacion(&CardData) -> (Maquetacion, bool)`: cómo se compone la **carta entera**. El bool dice «layout desconocido» (recurre a `Normal` y el pintor añade `Aviso::LayoutDesconocido`).
2. `cuerpo(&CardData, cara) -> Cuerpo`: qué va **dentro de la caja de reglas de una cara**. Sale de la línea de tipo de esa cara (una carta que se transforma puede ser una saga por delante y un planeswalker por detrás) y, si no, de la carta.

Por qué dos: el `layout` de Scryfall no basta. Las cartas Aftermath, Fuse y Room llegan todas como `split`; las batallas llegan como `transform`; los planeswalkers, las mazmorras y las cartas Station llegan como `normal`. Por eso el código mira las palabras clave, la línea de tipo en inglés y el texto de reglas.

```mermaid
flowchart TD
  CD["CardData (instantánea de Scryfall)"] --> M["maquetacion(): Maquetacion"]
  CD --> C["cuerpo(cara): Cuerpo"]
  M --> R["componer::render"]
  R -->|cara simple| CS["cara_simple"]
  R -->|split / fuse / room| P["partida"]
  R -->|aftermath| S["secuela"]
  R -->|flip| F["flip"]
  R -->|anverso de batalla / plano| A["apaisada"]
  R -->|dorso de meld| MD["meld_dorso"]
  R -->|scheme / vanguard| G["directo, lienzo grande"]
  CS --> PC["render::pintar_cara"]
  P --> PC
  S --> PC
  F --> PC
  A --> PC
  MD --> PC
  G --> PC
  C --> PC
  PC --> CU["cuerpos: contenido, ajustar, pintar_contenido"]
  CU --> ES["estructura: analiza el texto de reglas"]
```

## `Maquetacion` y `maquetacion()`

`Maquetacion` tiene 27 variantes. La correspondencia (de `maquetacion()`):

| `layout` de Scryfall (más regla) | `Maquetacion` | Caras impresas |
|---|---|---|
| `split` + palabra clave `Fuse` | `Fusionar` | 1 |
| `split` + palabra clave `Aftermath` | `Secuela` | 1 |
| `split` + el tipo de una cara contiene la palabra `Room` | `Habitacion` | 1 |
| `split` (en otro caso) | `Partida` | 1 |
| `flip` | `Flip` | 1 |
| `adventure` | `Aventura` (los presagios también la usan) | 1 |
| `transform` o `battle`, el tipo de la primera cara tiene la palabra `Battle` | `Batalla` | 2 |
| `transform` | `Transformable` | 2 |
| `modal_dfc` | `Mdfc` | 2 |
| `meld` | `Meld` | 2 |
| `reversible_card` | `Reversible` | 2 |
| `double_faced_token` con `Dungeon` | `Mazmorra` | 1 |
| `double_faced_token` | `FichaDosCaras` | 2 |
| `leveler`, `class`, `case`, `saga`, `prototype`, `mutate`, `emblem` | `Leveler`, `Clase`, `Caso`, `Saga`, `Prototipo`, `Mutar`, `Emblema` | 1 |
| `planar` / `scheme` / `vanguard` | `Plano` / `Plan` / `Vanguard` | 1 |
| `token` | `Ficha` | 1 |
| `normal` + tipo `Dungeon` | `Mazmorra` | 1 |
| `normal` + tipo `Planeswalker` | `Planeswalker` | 1 |
| `normal` + palabra clave `Station`, o una línea que empieza por `Station (` / `Station.` | `Estacion` | 1 |
| `normal` + `CardData::es_ficha()` | `Ficha` | 1 |
| `normal` (en otro caso) | `Normal` | 1 |
| cualquier otra cosa | `Normal` + indicador de «layout desconocido» | 1 |

Ayudas de `Maquetacion`: `caras_impresas()` (2 para las que se transforman, 1 para el resto), `es_grande()` (plano, plan, vanguard), `es_partida()` (split, fuse, room). La función libre `caras_impresas(&CardData)` limita el número a las caras que realmente hay (la carta fusionada de un meld diseñada sola es una cara).

## `Cuerpo` y `cuerpo()`

| `Cuerpo` | Se elige cuando | Contenido |
|---|---|---|
| `Lealtad` | el tipo de la cara tiene la palabra `Planeswalker` | habilidades de lealtad con una insignia de escudo |
| `Capitulos` | `Saga` | capítulos con numerales |
| `Niveles` | `Class` | niveles de clase |
| `Caso` | `Case` | «To solve / Solved» |
| `Mazmorra` | `Dungeon` | salas unidas por flechas |
| `Leveler` | layout `leveler` | rangos de nivel con F/R |
| `Prototipo` | layout `prototype` | caja de prototipo |
| `Estacion` | cara 0 de una carta Station | umbrales `8+ | ...` |
| `Texto` | por defecto | reglas y ambientación |

La coincidencia con la línea de tipo es por palabra entera (`tiene_palabra`), distingue mayúsculas y minúsculas, y se hace sobre la línea de tipo en inglés.

`maquetacion::resumen(design, cara, lang)` produce un `Resumen { maquetacion, caras_impresas, partes: Vec<Parte> }` que muestra el editor («cómo se maquetará esta cara»); cada `Parte` tiene `marca`, `cabecera`, `texto`, `fr`. Vuelve a ejecutar los mismos analizadores de `estructura`, de modo que la interfaz nunca duplica el análisis. Devuelve `partes` vacío cuando el texto no sigue ningún patrón (o tiene menos de dos secciones).

## `componer.rs`: montar cartas

Puntos de entrada: `render(motor, e, cara, lang, rec, card, ancho_px, salida)`, `render_capa(...)` y `medida(e, card)`. Todo se construye con `render::pintar_cara` sobre lienzos de la forma adecuada y se pega rotado (`pegar` con `Giro::{Nada, Izquierda, Media}`; rotación de 90 grados a la izquierda o de 180 grados; un pegado píxel a píxel de una pieza rotada usa el vecino más próximo para no difuminar el texto). «Un motor para todo» es el diseño declarado.

`render` calcula primero `medida`: `medida_grande()` = 88,9 x 127 mm solo cuando la carta es de layout grande **y** `CardData.oversized` es verdadero; en otro caso, el tamaño de carta del mazo. Luego despacha:

| Caso | Función | Cómo se construye |
|---|---|---|
| Normal, fichas, dorso de transform/MDFC/batalla, reversible, saga, clase, planeswalker, aventura… | `cara_simple` | Una sola llamada a `pintar_cara`. Elige el layout del pack con `layout_de_cara` (abajo). Añade un indicador de cara para `Transformable`/`Batalla`/`Meld` (sol = cara 0, luna = cara 1) y `Mdfc` (triángulos de anverso/reverso más la tira de la otra cara con su línea de tipo y su coste). Para `Aventura` pasa `aventura = Some(1)` de modo que la cara 1 (la aventura) se dibuja como una columna de libro dentro de la caja de reglas de la cara 0. |
| Split, Fuse, Room | `partida` | Dos minicartas renderizadas con el estilo normal y rotadas 90 grados a la izquierda en las dos mitades de la carta (la primera mitad abajo, la segunda arriba, de modo que al girar la carta a la derecha se lee de izquierda a derecha). Fuse reserva una tira de 6 mm (`franja_fusionar`, layout del pack `fusionar`, 88 x 6) a la derecha y quita la línea Fuse de las mitades escribiendo un `rules_override` temporal que no se informa como «editado a mano». La línea de Fusionar se reconoce en cualquier idioma de diseño (`textos_motor::es_linea_fusionar`); la franja enseña la línea de Fusionar de la primera mitad o, si no la tiene, `textos_motor::recordatorio_fusionar(lang)`. |
| Aftermath | `secuela` | Mitad superior normal con el layout del pack `secuelaArriba` (63 x 51 mm, sin pie); mitad inferior con `secuelaAbajo` (33 x 63 mm, sin ilustración) rotada a la izquierda; el pie sale de `pie_suelto`. |
| Flip | `flip` | La cara 0 en toda la carta con el layout `flip`; la cara 1 en un lienzo transparente sin ilustración, rotada 180 grados; el pie sale de `pie_suelto`. El layout `flip` del pack solo dibuja la *mitad superior*. |
| Anverso de batalla, plano | `apaisada` | Se pinta apaisada (lienzo intercambiado: ancho = alto de la carta) con el layout `batalla` (88 x 63) o `plano` (127 x 88,9) y luego se rota a la izquierda sobre la carta vertical. |
| Scheme, Vanguard | directo | `pintar_cara` con los layouts `plan` / `vanguard` (88,9 x 127), sin rotación. |
| Dorso de meld | `meld_dorso` | Pinta la carta fusionada (cara 1 del diseño) en un lienzo vertical del doble de alto que de ancho (`fw` = alto de la carta, `fh` = 2 x ancho de la carta), se queda con la mitad superior o inferior según `CardData.meld_arriba` y la rota a la izquierda. |

`pie_suelto` pinta solo el pie clonando el diseño con reglas y ambientación vacías y el layout `pie` del pack (63 x 88). Si el pack no tiene layout `pie` (o `fusionar`), la pieza simplemente se omite. (Ambos existen en el pack integrado.)

### Elegir el layout del pack (`layout_de_cara`)

Para `cara_simple`, el nombre del layout es, por orden:

1. `saga` si el cuerpo es `Capitulos`,
2. `mazmorra` si es `Mazmorra`,
3. `ficha` si la carta es una ficha o la composición es `Emblema` / `FichaDosCaras`,
4. `alto` («caja de reglas más alta») para los cuerpos con secciones: `Lealtad`, `Niveles`, `Caso`, `Leveler`, `Estacion`,
5. ninguno (estilo normal) en otro caso (prototipo, mutar, normal…).

Después `render::estilo_para` resuelve el nombre: un layout del *estilo* (`EstiloDef.layouts`) modifica el estilo; un layout completo del *pack* (`PackDef.layouts`) lo sustituye; si falta, se recurre al layout completo del pack integrado; si no existe en ninguna parte, `Aviso::PackSinLayout` (excepto para `alto`, que es opcional y vuelve en silencio a la caja normal). Un pack sin layout `ficha` para un estilo usa el estilo de ficha del pack integrado sin avisar. Detalles en [Packs de marcos](Packs-de-marcos).

### `render_capa` y la ilustración en vivo

`render_capa` devuelve `None` salvo que la cara sea simple (`es_simple` excluye split/fuse/room, aftermath, flip, plano, plan, vanguard, el anverso de batalla y el dorso de meld). En otro caso pinta la cara con `sin_arte` + `transparente`, aplica la máscara de esquinas y devuelve una `CapaVista { imagen, arte, radio, cara }`. La interfaz coloca la ilustración bajo esta capa y la mueve sin volver a preguntar a Rust (véase [Interfaz del diseñador](Interfaz-del-diseñador)). Las cartas complejas y grandes se pintan siempre enteras.

## `estructura.rs`: analizar el texto de reglas

Todos los patrones aceptan el texto Oracle en inglés y la impresión en español; los niveles de clase, las cabeceras de caso y los rangos de leveler aceptan además todos los demás idiomas impresos (véase la tabla). El texto que no sigue su patrón se queda como texto normal (quien llama comprueba «menos de dos secciones» y recurre a él). `limpiar()` quita antes las líneas que son solo un marcador como `//Level_2//` que Scryfall deja en algunas impresiones.

| Función | Patrón | Salida |
|---|---|---|
| `planeswalker` | la línea empieza por `+1:`, `-2:`, `0:`, `+X:` (el signo puede ser `+ - - – −`; el menos se normaliza al menos tipográfico) | `Vec<Habilidad { coste: Option, texto }>`; las líneas sin coste son habilidades estáticas |
| `saga` | la línea empieza por numerales romanos unidos por comas y luego un guion (`I, II — texto`); las líneas anteriores al primer capítulo son la introducción; las líneas posteriores a un capítulo sin numeral lo continúan | `Saga { intro, capitulos: Vec<Capitulo { numeros, texto }> }` (también `a_romano`) |
| `clase` | una línea `{coste}: Level N` empieza un nivel, con la palabra de nivel de cualquier idioma impreso (`Nivel`, `Niveau`, `Stufe`, `Livello`, `Nível`, `Уровень`, `Рівень`, `Poziom`, `レベル`, `等级`, `等級`; el coreano pone el número delante, `2레벨`; se aceptan cifras de ancho completo y `：`), sacada de *Wizard Class* en cada idioma (`NIVEL_CLASE`); el primer nivel no tiene cabecera | `Vec<Tramo>` |
| `caso` | líneas que empiezan por una cabecera de caso más un guion (`To solve` / `Solved`, `Resolver` / `Para resolver` / `Para resolverlo` / `Resuelto`, `À résoudre` / `Résolue`, `Lösen` / `Gelöst`, `Risolvere` / `Risolto`, `解明条件` / `解明完了`, `侦办` / `侦结`…, de *Case of the Shattered Pact*; el chino usa `～` como guion) | `Vec<Tramo>` |
| `leveler` | la palabra de nivel de cualquier idioma (`textos_motor::palabras_nivel`: `LEVEL`, `NIVEL`, `STUFE`, `等级`…) más `2-6`, u `8+`; una línea `a/b` posterior es la F/R de ese rango | `Vec<Tramo { cabecera, fr, texto }>` |
| `estacion` | `8+ | texto`; el texto con aspecto de `F/R` pasa a ser el `fr` del umbral | `Vec<Tramo>` |
| `prototipo` | `Prototype {1}{B}{B} — 3/3 (...)` o la disposición en español (línea de coste, `Prototipo. (...)`, F/R suelta) | `Prototipo { coste, fr, recordatorio, resto }` |
| `mazmorra` | `Nombre de la sala — texto (Leads to: A, B)` / `(Lleva a: ...)` | `Vec<Sala { nombre, texto, lleva_a }>` |
| `filas_de_mazmorra` | relajación: cada sala va en la fila de su camino **más largo** desde la primera (las mazmorras oficiales son acíclicas) | `Vec<Vec<usize>>` filas de índices de sala |

## `cuerpos.rs`: secciones con insignias

### Modelo

- `Contenido` (qué mostrar): `Texto { reglas, sabor }`, `Secciones { secciones, sabor, repartir, rayas }`, `Aventura { cabecera, tipo, izq, der, sabor }`.
- `Seccion { izq: Option<Insignia>, cabecera, parrafos, fr, banda }`.
- `Insignia`: `Lealtad(String)`, `Capitulos(Vec<u32>)`, `Nivel { etiqueta, valor }`, `Prototipo { coste, fr }`. Cada una tiene un ancho de columna (6,4 / 4,8 / 6,4 / 9,6 mm) y una altura mínima de sección.
- `Hecho` es el mismo contenido maquetado a un tamaño de letra (`Texto(CajaTexto)`, `Secciones { items: Vec<SeccionHecha>, sabor, alto, tam }`, `Aventura { ... }`). `Hecho::fin_ultima_linea()` informa hasta dónde a la derecha llega la última línea para que el pintor pueda esquivar la caja de fuerza/resistencia (una sección con su propia caja de F/R cuenta como si llegara al borde derecho).

### `contenido(cuerpo, reglas, sabor, lang)`

Construye el `Contenido`; lo que no encaja devuelve `Texto` plano.

| Cuerpo | Resultado |
|---|---|
| `Lealtad` | una sección por habilidad, insignia = coste de lealtad, `banda` alterna, `repartir: true`, sin divisores |
| `Capitulos` | sección de introducción opcional y luego una sección por capítulo con una insignia de numerales; `repartir`, `rayas` |
| `Niveles` / `Caso` | secciones encabezadas por la cabecera del nivel / «Solved» (en negrita, puede contener símbolos); necesita al menos dos secciones |
| `Leveler` | secciones con una insignia `Nivel` (la palabra del idioma de diseño, `textos_motor::palabra_nivel(lang)`) y la F/R del rango; sin `repartir` |
| `Estacion` | como leveler sin la palabra de la etiqueta |
| `Prototipo` | una sección con banda con la caja de prototipo y el recordatorio, más una sección para el resto |
| `aventura(...)` | `Contenido::Aventura`: columna izquierda = aventura (nombre y coste, tipo en cursiva, reglas), derecha = reglas de la criatura y ambientación |

### `ajustar` y `maquetar`

`maquetar` maqueta un `Contenido` a un tamaño; `ajustar` es el bucle compartido de «reducir hasta que quepa»: para `Texto` delega en `texto::ajustar_reglas`; para secciones y aventura reduce el tamaño con búsqueda binaria en pasos de 0,1 pt hasta el mínimo, luego aprieta la separación y, por último, informa del desbordamiento (`sobra`). `render.rs` lo llama con la altura de caja de la caja dinámica del pack o del hueco fijo. Geometría de las secciones: relleno por sección de `0.24 x size`, columna izquierda con el ancho de la insignia más 0,8 mm de hueco, una columna de 7 mm a la derecha cuando la sección tiene F/R, altura mínima según la insignia. El libro de aventura ocupa el 48 % del ancho.

### Pintado (`Carta::pintar_contenido`)

- Las secciones con banda reciben un velo de 22/255 alfa del color de la tinta; los divisores son líneas de tinta de 110/255. Las secciones con `repartir` se reparten por igual la altura sobrante; el texto de ambientación se ancla abajo con un divisor encima.
- Insignias (`Carta::insignia`): la lealtad es un escudo casi pentagonal (flecha hacia arriba para `+`, hacia abajo para el signo menos, plana para 0); los capítulos son pequeños hexágonos apilados por numeral; los niveles son una etiqueta en punta con la etiqueta encima del valor; el prototipo es un rectángulo redondeado con los símbolos del coste y una pequeña caja de F/R. Los colores salen de las `insignias` del pack (`fondo`, `borde`, `texto`), por defecto casi negro con el borde del color del marco y texto blanco; `pngLealtad` sustituye la forma de la lealtad por una imagen.
- Las cajas de F/R de sección (`caja_fr_tramo`) van en el borde derecho.
- El libro de aventura es una página translúcida con borde, con el nombre/coste/tipo de la aventura encima de sus reglas.
- `pintar_mazmorra`: las salas se colocan según `filas_de_mazmorra` (filas con huecos de 1,9 mm, máximo el 72 % del ancho de la caja), primero se dibujan las flechas (línea más punta desde la parte inferior de una sala hasta la superior de su destino), luego los rectángulos de las salas con relleno de tinta al 10 %, nombre en negrita centrado y reglas ajustadas por sala (suelo del 60 % del tamaño). El desbordamiento lanza `Aviso::TextoNoCabe`.

## Cobertura de layouts de carta

Cada layout está cubierto por una imagen dorada y por datos de cartas reales en `src-tauri/crates/proxy-core/tests/dorados/layouts/` (imágenes) y `tests/dorados/layouts/datos/*.json` (instantáneas de cartas en el formato JSON `CardData` de la app, bajadas de Scryfall por el test ignorado `borrador::en_vivo::datos_de_layouts` en `src-tauri/src/diseno/borrador.rs`). `tests/layouts.rs` → `CASOS` renderiza cada una en el estilo indicado y comprueba que no aparezca ningún aviso `PackSinLayout` / `LayoutDesconocido`; las cartas de varias caras producen imágenes `-a`/`-b`.

| Fichero de datos | Carta usada | Layout de Scryfall | Estilo renderizado |
|---|---|---|---|
| `pw-3` / `pw-4` | Liliana of the Veil / Jace, the Mind Sculptor | normal (planeswalker) | Borderless / Extended |
| `saga-urza` / `saga` | Urza's Saga / The Eldest Reborn | saga | Borderless |
| `clase` | Artificer Class | class | Borderless |
| `caso` | Case of the Locked Hothouse | case | Classic |
| `partida` | Fire // Ice | split | Borderless |
| `fusionar` | Turn // Burn | split + Fuse | Borderless |
| `secuela` | Dusk // Dawn | split + Aftermath | Borderless |
| `habitacion` | Bottomless Pool // Locker Room | split (Room) | Borderless |
| `aventura` / `presagio` | Bonecrusher Giant / Bloomvine Regent | adventure | Borderless / Extended |
| `flip` | Akki Lavarunner | flip | Borderless |
| `transform` | Delver of Secrets | transform | Borderless |
| `mdfc` | Valakut Awakening | modal_dfc | Borderless |
| `batalla` | Invasion of Zendikar | transform (battle) | Borderless |
| `meld` | Bruna, the Fading Light | meld | Borderless |
| `reversible` | Ajani Goldmane | reversible_card | Borderless |
| `ficha2` | Angel // Demon token | double_faced_token | Borderless |
| `leveler` | Student of Warfare | leveler | Borderless |
| `prototipo` | Phyrexian Fleshgorger | prototype | Borderless |
| `mutar` | Gemrazer | mutate | Borderless |
| `estacion` | Atmospheric Greenhouse | normal + Station | Borderless |
| `emblema` | Ajani, Adversary of Tyrants Emblem | emblem | Borderless |
| `mazmorra` | Dungeon of the Mad Mage | normal (dungeon) | Borderless |
| `plano` | Akoum | planar (oversized) | Borderless |
| `plan` | All in Good Time | scheme | Borderless |
| `vanguard` | Ashnod | vanguard | Borderless |

También se prueba: `las_cartas_grandes_salen_a_su_medida` renderiza plano, plan y Vanguard a 889 px de ancho y comprueba 889 x 1270 (88,9 x 127 mm), y comprueba que Fire // Ice se clasifica como `Partida`. Los casos base (sin layout) están en `tests/dorados.rs`, véase [Motor del diseñador](Motor-del-diseñador). Los tests unitarios de `maquetacion.rs` (`la_tabla_de_layouts` recorre la tabla de clasificación fila a fila), `componer.rs`, `cuerpos.rs` y `estructura.rs` cubren el resto.

Un test matricial ignorado, `balatro_matriz` en `tests/layouts.rs`, renderiza todos los layouts anteriores con todos los estilos propios y variantes del pack descargable Balatro, en español e inglés, y falla ante cualquier `PackSinLayout`, `LayoutDesconocido` o `EstiloNoEnElPack` (el texto que no cabe solo se cuenta). Necesita `PB_BALATRO=<carpeta del pack>`.

## Cartas grandes y el plan de página

Los planos, planes y Vanguard tienen un tamaño físico de 88,9 x 127 mm (3,5 x 5 in). El diseñador los renderiza a ese tamaño solo si Scryfall los marca como sobredimensionados; la app los coloca entonces en hojas dedicadas (`big_grid`, `big_cells`, `Page.big` en el `PagePlan`). Véase [Motor de maquetación](Motor-de-maquetación).

## Trampas conocidas

- Una composición nueva necesita tres cambios coordinados: la clasificación en `maquetacion()`, una rama en `componer::render` (y `es_simple` si no es una cara simple) y un layout en el pack integrado **y** en cualquier pack que deba soportarla (si no, `PackSinLayout`).
- Como las cartas compuestas llaman a `pintar_cara` varias veces con un diseño clonado, los avisos se deduplican en `render` y las ediciones temporales de `rules_override` no deben filtrar un aviso `ReglasEditadas` (véase el tratamiento de Fuse en `partida`).
- `cuerpo()` es por cara pero `maquetacion()` es por carta; una carta transform puede tener dos cuerpos distintos.
- El análisis de la estructura depende de las palabras clave impresas. Los niveles de clase, las cabeceras de caso y los rangos de leveler conocen todos los idiomas impresos; el prototipo (`Prototipo`) y las salas de mazmorra (`Lleva a`) solo el inglés y el español. Las impresiones con otra redacción recurren a texto plano.

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador)
- [Motor del diseñador](Motor-del-diseñador)
- [Packs de marcos](Packs-de-marcos)
- [Interfaz del diseñador](Interfaz-del-diseñador)
- [Motor de maquetación](Motor-de-maquetación)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
