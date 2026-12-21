# Formato del paquete de mazo

[English](Deck-Package-Format) · **Español**

Un fichero `.tapdeck` es un ZIP que lleva un mazo junto con todas las imágenes que usa, para poder moverlo a otro ordenador (o hacer una copia de seguridad) sin perder nada. Código: `src-tauri/src/package.rs` (`export`, `import`, `deck_blobs`), comandos `deck_export_package` / `deck_import_package` en `src-tauri/src/commands/library.rs` y, para el diálogo de importar, compartir y pasar decks, `package_read`, `package_import`, `deck_package_info`, `deck_package_save` y `deck_package_share` en `src-tauri/src/commands/transfer.rs`. En Android las rutas son URI `content://` y pasan por `src-tauri/src/file_access.rs`.

El formato es deliberadamente sencillo: un manifiesto JSON más los ficheros de imagen originales, ordenados, para que el ZIP también se pueda abrir a mano. La importación desconfía de todo lo que hay en el fichero. Hasta la 4.2 la extensión era `.pbdeck`: esos ficheros se siguen abriendo (véase «Compatibilidad de versiones»).

## Contenido del ZIP

```
x.tapdeck
├── cards/
│   ├── 001 Sol Ring.jpg
│   └── 002 Fire - Ice.jpg, 002 Fire - Ice (back).jpg
├── tokens/        113 Bird.jpg
├── backs/         Deck back.png, 007 Forest.png
├── art/           001 Sol Ring.png
├── before/        001 Sol Ring.png
├── emblems/       My set.png
└── manifest.json
```

### `manifest.json`

Se serializa desde la struct privada `Manifest` (JSON con sangrado):

| Campo | Tipo | Significado |
|---|---|---|
| `format` | string | Debe ser igual a `FORMAT = "tapete-deck"`. |
| `version` | u32 | Versión del paquete, actualmente `VERSION = 4`. |
| `deck` | `Deck` | El valor completo de [Modelo del mazo](Modelo-del-mazo), como JSON (cartas, ajustes, reverso del mazo, `decklistText`, marcas, diseños...). |
| `collections` | `Vec<Collection>` | Las colecciones del diseñador a las que hacen referencia los diseños del mazo (`design.collection`). `#[serde(default)]`. |
| `library` | opcional | Datos de la biblioteca: `tags` (`[{name, color, icon?}]`; `icon`, un id de Iconify, solo se escribe si la etiqueta tiene uno), `notes` (string), `language` (anulación de idioma opcional), `deckKind` (formato elegido a mano, opcional: `commander`, `constructed` o `limited`; una app anterior lo ignora), `dismissedCombos` (ids de los combos no intencionados; no se escribe si está vacío y una app anterior lo ignora), `lineage`, `updatedAt` y `cover` (ver «Opciones de importación, linaje y «sin proxies»»), `optimized` (ver «Paquetes optimizados»), `gameLists` (las listas para jugar de la mesa de juego, `[GameList]` con ids de copias de este deck; no se escribe si está vacío). `#[serde(default)]`; cada campo interior también tiene valor por defecto. |
| `images` | objeto | Dónde está cada imagen: SHA-256 → ruta dentro del ZIP. Es esto, y no el nombre de los ficheros, lo que lee la importación. |

Ejemplo breve de la forma (abreviado):

```json
{ "format": "tapete-deck", "version": 4,
  "deck": { "id": "...", "name": "...", "cards": [ ... ], "settings": { ... } },
  "collections": [],
  "library": { "tags": [{ "name": "Tournament", "color": "red" }],
               "notes": "", "language": "es" },
  "images": { "<sha256>": "cards/001 Sol Ring.jpg" } }
```

### Qué blobs se empaquetan

`deck_blobs(deck)` devuelve el conjunto (un `BTreeSet`, de modo que el orden es estable) de hashes de: el reverso del mazo, cada anverso de carta, cada reverso `Dfc`/`Custom` y cada imagen del diseñador (`CardDesign::blobs()`: ilustración, blobs de origen del «recorte», emblema propio, anverso y reverso «antes»). `write` añade el emblema de cada colección exportada. Cada uno se escribe una sola vez, con la extensión del fichero guardado.

### Dónde va cada imagen

`package_layout::paths` (`src-tauri/src/package_layout.rs`) da a cada imagen una carpeta según lo que es y un nombre con la posición de la carta en el mazo (al menos tres cifras, el mismo número en todas las carpetas) y el nombre de la carta:

| Carpeta | Qué lleva |
|---|---|
| `cards/` | Las cartas terminadas. La otra cara de una carta de dos caras va a su lado, con `(back)`. |
| `tokens/` | Lo mismo para fichas y emblemas. |
| `backs/` | El dorso del mazo (`Deck back`) y los elegidos para una sola carta. |
| `art/` | Las ilustraciones de los diseños. |
| `before/` | Lo que era cada carta antes de diseñarla, y las cartas de las que se recortó una ilustración. |
| `emblems/` | Los símbolos de expansión propios, de las colecciones y de las cartas. |
| `other/` | Hoy nada: una imagen que el reparto no conozca iría aquí con su hash, para no perderla nunca. |

Por qué: quien descomprime un paquete encuentra las cartas en orden y separadas de las imágenes fuente, en vez de cientos de ficheros con su hash por nombre. Una imagen usada en varios sitios va una vez, en la primera carpeta que la reclama. Los nombres se limpian para cualquier sistema de ficheros (`file_access::safe_name`), y dos que solo se distinguen por las mayúsculas reciben un número.

### Qué **no** viaja

| No incluido | Consecuencia en el otro ordenador |
|---|---|
| Letras y packs de marcos importados (`app_data_dir/fonts`, `frames/`) | Los diseños recurren a los incluidos (las letras y los packs «de la casa»). |
| Indicador de favorito | No forma parte de `Library`. (La carta de portada elegida sí viaja, como `cover`.) |
| Ids de carta | Se regeneran al importar. |
| Caché de metadatos de Scryfall | No hace falta: `CardMeta` está dentro de cada carta. |

## Compatibilidad de versiones

| `version` del paquete | Qué añade |
|---|---|
| 1 | Mazo + imágenes. |
| 2 | Datos del diseñador (`DeckCard.design`) y las colecciones que usan. |
| 3 | Nombres en inglés en el manifiesto y en el mazo que lleva (4.1.2): `collections`, `library` y los campos de la biblioteca. Las versiones 1 y 2 se siguen leyendo, con alias de serde de los nombres antiguos (`colecciones`, `biblioteca`, `etiquetas`, `nombre`, `icono`, `notas`, `idioma`, `clase`, `listas`, `linaje`, `actualizado`, `portada`, `optimizado`); una app anterior rechaza un paquete de la versión 3. |
| 4 | `format` `tapete-deck`, las imágenes en carpetas e `images` en el manifiesto (4.3). Hasta la versión 3, `format` era `proxy-builder-deck` y cada imagen iba en `blobs/<sha256>.<ext>`: eso se sigue leyendo. Una app hasta la 4.2 rechaza un paquete de la versión 4. |

Los datos de la biblioteca (`library`, llamado `biblioteca` antes de la versión 3: etiquetas, notas y, más tarde, la anulación de idioma, las listas para jugar, el linaje, su hora y la portada) se añadieron **sin subir** `version`: son opcionales, y serde ignora los campos desconocidos en las apps antiguas, que simplemente no los ven. El mismo patrón se usa para campos posteriores de `Deck` (véase [Modelo del mazo](Modelo-del-mazo)).

**Escribir el formato anterior.** `package::Format::Legacy` escribe la versión 3 tal como la hacía la 4.2. Solo lo usa pasar decks, cuando el otro equipo resulta tener la 4.2 o anterior ([Pasar decks](Pasar-decks)); un fichero guardado o compartido va siempre en el formato actual.

Reglas de importación, en orden (`package::import`, es decir `import_with` con las opciones por defecto):

1. Un ZIP que no se puede leer es `InvalidInput` (`reason = zip`); un error de E/S es `Io`.
2. Sin `manifest.json`, o con uno que no se deserializa a `Manifest`: `InvalidInput`, `reason = manifest`. Ten en cuenta que el análisis ocurre mientras se recorren las entradas, **antes** de comprobar la versión, así que un paquete de una app futura cuyo JSON de `deck` ya no encaja con los tipos actuales informa de `manifest`, no de «no admitido». **Deducido** del orden del código.
3. Un `format` que no sea `tapete-deck` ni el anterior, `proxy-builder-deck`: `InvalidInput`, `reason = format`.
4. `version > VERSION`: `Unsupported` con `params.version`. Así es como una app 1.x rechaza un paquete v2 (si no, perdería los diseños en su siguiente guardado), como una app anterior a la 4.1.2 rechaza uno v3 y como una hasta la 4.2 rechaza uno v4 (su comprobación de `format` ya lo hace).
5. Un paquete con una versión menor se importa con normalidad; los campos nuevos que faltan toman sus valores serde por defecto.

La `version` del paquete es independiente de `DECK_SCHEMA_VERSION` (ahora valen 4 y 2). El `schema_version` del propio mazo dentro del manifiesto no se comprueba al importar; `decks::save` estampa el valor actual.

## Flujo de exportación

```mermaid
flowchart TD
    A["export-menu.tsx / library-screen.tsx: saveNow()"] --> B["saveForExport(): elegir ruta .tapdeck"]
    B --> C["deck_export_package(id, path)"]
    C --> D["decks::open: mazo desde la base de datos"]
    D --> E["package::export"]
    E --> F["write: colecciones + imágenes, luego el manifiesto con etiquetas/notas/idioma"]
    F --> G["por cada hash en deck_blobs + emblemas: BlobStore::locate, leer fichero"]
    G --> H["ZIP escrito en un fichero temporal junto al destino, unas pocas imágenes cada vez"]
    H --> I["sincronizar y renombrar sobre el destino"]
    I --> J["devuelve el tamaño en bytes a la interfaz"]
```

Detalles:

- La pantalla primero vuelca las ediciones pendientes (`saveNow()`), luego pide un destino mediante el ayudante de diálogo compartido `saveForExport` (`src/lib/dialogs.ts`, que recuerda la última carpeta de exportación) y por último llama al comando. Dos puntos de entrada: el menú «...» junto a «Exportar PDF» (`src/features/export/export-menu.tsx`) para el mazo abierto, y la acción por mazo de la pantalla de la biblioteca (`src/features/library/library-screen.tsx`).
- La exportación lee el mazo **de la base de datos** (`decks::open`), no de la pantalla, y por eso el volcado va primero.
- **Un paquete no tiene límite de tamaño, así que nunca se tiene entero en memoria.** El ZIP se escribe en un fichero temporal junto al destino, unas pocas imágenes cada vez, y luego se sincroniza y se renombra; un fallo nunca deja un `.tapdeck` parcial. Al pasar de 4 GiB pasa solo a ZIP64 (`a_package_over_4gb_round_trips`). Un fichero de blob que falta es `NotFound` (`params.blob`).
- Salida determinista: las entradas usan una marca de tiempo fija (`zip::DateTime::default()`) y las imágenes van en el orden del mazo, de modo que exportar dos veces el mismo mazo da ficheros idénticos byte a byte (test `same_deck_gives_same_file`).
- Las imágenes van `Stored` y el manifiesto `Deflated`: las imágenes ya están comprimidas.

## Flujo de importación

```mermaid
flowchart TD
    A["library-screen.tsx: openForImport(.tapdeck)"] --> B["import-dialog.tsx: package_import(path, choice, resolution)"]
    B --> C["package::import_with(reader)"]
    C --> D["por cada entrada del ZIP: read_package y luego read_entry"]
    D --> E{"nombre"}
    E -- "manifest.json" --> F["interpretar Manifest"]
    E -- "la nombra images, o blobs/xxxx.ext" --> G["el SHA-256 debe coincidir"]
    E -- otro --> H["ignorado"]
    F --> I["comprobar format y version"]
    G --> I
    I --> J["¿está en el zip o ya en local toda imagen que necesita el mazo?"]
    J --> K["BlobStore::put_bytes por cada imagen (origen tomado del mazo)"]
    K --> L["colecciones: añadir las cuyo id no existe en local"]
    L --> M["id de mazo nuevo + ids de carta nuevos, renombrar si el nombre existe"]
    M --> N["decks::save"]
    N --> O["etiquetas, notas, idioma, listas para jugar"]
    O --> P["devuelve el Deck nuevo, la biblioteca se recarga"]
```

Comportamiento paso a paso:

- **Entradas.** `read_package` recorre primero el índice del ZIP sin descomprimir nada y solo lee el manifiesto (como mucho 128 MiB, `MAX_MANIFEST`). Las imágenes se leen después, **de una en una**, y solo las que el mazo usa y este equipo no tiene: lo que hay en memoria es la imagen más grande, no el mazo. Los nombres pasan por `ZipFile::enclosed_name`, que rechaza `..` y las rutas absolutas (zip-slip), y después se normalizan las barras invertidas. Los nombres inseguros fallan con `InvalidInput` (`reason = path`). Una entrada que el manifiesto no nombra (y que no está en `blobs/`) se ignora sin avisar.
- **Entradas de imagen.** Cada clave de `images` debe ser un hash válido de 64 caracteres hex (`is_fingerprint`); en un paquete de la versión 3 o anterior, el nombre debe ser `blobs/<hash>.<ext>` sin barras de más; si no, `path`. Se calcula el hash de los bytes y **debe ser igual a ese hash**, o falla toda la importación (`reason = fingerprint`, `params.blob`). Las imágenes se guardan a medida que pasan, así que si una falla a medias las anteriores quedan en el almacén sin que nada las use; el mazo no existe, y `BlobStore::gc` las recoge. No se fía de la extensión del nombre del fichero: `BlobStore::put_bytes` detecta el formato real a partir de los bytes.
- **Completitud.** Todo hash de `deck_blobs(&deck)` debe estar en el ZIP o existir ya en local (`blobs.locate`); si no, `InvalidInput` (`reason = missing_image`). Esta comprobación no cubre los emblemas de las colecciones; esos los verifica después `collections::save` (`blob_missing`).
- **Imágenes.** `put_bytes` guarda cada imagen (rechaza lo que no sea imagen con `Unsupported`/`Image` y los lados de más de 12000 px). El origen se busca en el mazo (`deck_image_origin`), de modo que una imagen de Scryfall conserva `ScryfallPng`/`ScryfallLarge` (y por tanto el comportamiento del oscurecimiento de bordes); las desconocidas pasan a `Upload`. Los blobs existentes se deduplican sin coste.
- **Colecciones.** Una colección cuyo `id` ya existe en local **no** se sustituye: gana la versión de este ordenador. Las demás se guardan con `collections::save`, que además escribe el emblema en `blob_refs`.
- **Identidad del mazo.** El mazo importado siempre recibe un uuid nuevo y cada carta uno nuevo (así, importar dos veces el mismo fichero da dos mazos independientes). Si existe un mazo con exactamente el mismo `name`, se renombra a `"<name> (imported)"` (este sufijo en inglés está fijado en `package.rs`, lo que se aparta de la regla de que Rust nunca escribe texto para el usuario). Con `ImportTarget::Replace` no se crea ningún mazo: se reescribe el existente, que conserva su id y su nombre (ver «Opciones de importación, linaje y «sin proxies»»).
- **Datos de la biblioteca.** Etiquetas: cada nombre se crea o se empareja, sin distinguir mayúsculas, con una etiqueta local existente; una etiqueta existente conserva su color y su icono locales; el icono del paquete solo se le pone a una etiqueta que no tiene. Las notas se aplican si no están vacías. La anulación de idioma se aplica solo si es uno de los códigos admitidos (`tags::LANGUAGES`); si no, se ignora. El formato elegido a mano (`deckKind`) también se aplica. Los combos no intencionados (`dismissedCombos`) se aplican a un deck nuevo; al reemplazar uno se quedan los del deck de aquí. Las cartas que no se encontraron al cargar la lista (`missingCards`, `[{id, name, section}]`, no se escribe si está vacío y una app anterior lo ignora) son siempre las del paquete, con sus ids. Las listas para jugar se vuelven a guardar con un id nuevo y con sus ids de copias traducidos a los ids nuevos de las cartas (`new_ids`, el mapa que se hace al renumerarlas); los ids que no están en el deck se quitan ([Mesa de juego](Mesa-de-juego)).
- **Resultado.** Se devuelve el `Deck` nuevo y la biblioteca se recarga. El comando abre el fichero con `BufReader`.

## Opciones de importación, linaje y «sin proxies» (`import_with`, `ImportOptions`)

Desde el linaje y el pasar decks ([Pasar decks](Pasar-decks)), importar es `package::import_with(lector, blobs, db, &ImportOptions)`; `import` es lo mismo con los valores por defecto. La pantalla ya no llama a una importación a pelo: el «Importar .tapdeck» de la biblioteca, un fichero abierto desde otra app y un paquete recibido de otro equipo abren un mismo diálogo (`features/transfer/import-dialog.tsx`) que primero **lee** el fichero sin importarlo (`package_read` → `package::read_summary`: nombre, número de cartas, si trae proxies, cuánto pesaría sin ellas, linaje, hora y una portada pequeña) y luego importa con lo que eligió la persona (`package_import`). `deck_import_package` sigue registrado (**Deducido:** ya nada de la pantalla lo llama).

| Opción | Efecto |
|---|---|
| `only_originals` | El mazo pasa por `tapete_core::share::without_proxies` y se descartan las colecciones; si el mazo no tiene reverso por defecto, se usa el genérico de la app. Solo se guardan las imágenes que quedan. |
| `destination: NewDeck` | Un mazo nuevo (ids nuevos). Conserva el **linaje y la hora** que trae el paquete (un linaje de fuera solo vale si es un id corto, `valid_lineage`). |
| `destination: KeepBoth` | Un mazo nuevo y aparte: linaje propio, como un duplicado. |
| `destination: Replace(id)` | Se reescribe el mazo con ese id (abajo). Se comprueba que existe antes de tocar nada. |

Campos opcionales posteriores de `Library` (todos `#[serde(default)]`, solo se escriben si hay valor, así que añadirlos no subió `VERSION` y una app anterior simplemente los ignora): `lineage` (el linaje del mazo, el mismo en todas las copias del mismo mazo), `updatedAt` (la hora en ms del último guardado de esa versión, en el equipo donde se hizo) y `cover` (la carta elegida como portada, por su id en el paquete). Un paquete sin ellos (de antes) se importa como un mazo nuevo cuyo linaje es su propio id. Qué es el linaje y qué significa «más reciente» se explica en [Pasar decks](Pasar-decks); la tabla es `deck_lineage` ([Almacenamiento y blobs](Almacenamiento-y-blobs)).

**Reemplazar** (`ImportTarget::Replace`) conserva lo que es de este equipo y toma el resto del paquete:

- Se conserva: el **id** y el **nombre** del mazo, sus **etiquetas, favorito, notas, idioma a mano e historial de partidas**.
- Se toma: las cartas (con ids de carta nuevos), los ajustes y el reverso por defecto del mazo, las **listas para jugar** del paquete (las de aquí apuntaban a ids de carta que ya no existen, así que se borran antes) y la **portada** si el paquete trae una (si no, ninguna). El linaje se queda y `updatedAt` pasa a ser el del paquete.
- Las etiquetas, el favorito, las notas y el idioma de un paquete **solo se aplican a un mazo nuevo**; uno reemplazado no se toca.
- **Un reemplazo que falla se deshace.** Antes de reescribir, `import_with` guarda una `LocalCopy` del mazo de aquí (el mazo, sus listas para jugar, su portada y su linaje); si algún paso tras guardar el contenido nuevo falla, `LocalCopy::restore` los vuelve a escribir y se devuelve el error. Por qué no una transacción: cada paso (`decks`, `game_lists`, `tags`, `lineage`) pide la conexión a la base por su cuenta. Un mazo nuevo que falla a medias simplemente se borra.
- **Si el mazo reemplazado es el abierto**, la pantalla antes se lo presta a Rust (`lendDeck(id, { keepExisting: false })`, [Stores de estado](Stores-de-estado)): se guarda lo pendiente, el autoguardado no escribe encima de lo que escribe Rust y al acabar el mazo se vuelve a cargar de Rust.

La exportación tiene variantes a juego: `export_with(…, mode)` (`deck_package_save`, `deck_package_share`), `export_to_file` (escribe directamente en un fichero unas pocas imágenes cada vez, para enviarlo sin tener el ZIP entero en memoria) y `estimated_size` (lo que pesaría en un `Mode`, sin construir nada, para la oferta). `thumbnail` hace la portada pequeña en JPEG. La exportación de un mazo escribe ahora también su linaje, su hora y su portada.

### Paquetes optimizados (`Mode::Optimized`)

`qualities_for` lista las imágenes que merece la pena intentar: solo los PNG `upload` (los de Scryfall llevan las esquinas transparentes), con calidad 92, y las imágenes de «antes» de un diseño (`before.front`, `before.back`), que solo sirven para quitarlo, con 85; una imagen que también se usa en otro sitio se queda con la más alta. Después `tapete_core::imaging::compact::png_to_jpeg` decide por los bytes: rechaza lo que no llega a 64 KiB, cualquier transparencia real (las esquinas salen del color del papel), un cambio de medidas por una orientación EXIF y un resultado que ahorra menos de un 10 %. Un JPEG nunca se vuelve a comprimir, así que nada pierde calidad dos veces.

El manifiesto se escribe **después** de las imágenes porque necesita sus huellas nuevas (las entradas se leen por su nombre, así que el orden le da igual a cualquier versión). `replace_fingerprints` cambia cada huella en todo el JSON y no campo a campo, así que no se puede escapar una referencia que se añada al modelo más adelante. Dos PNG con los mismos píxeles dan un solo JPEG, así que cada huella se escribe una vez. `library.optimized` lo deja apuntado. Optimizar no cambia ni `format` ni `version`: para una app que lea esa versión es un paquete normal con JPEG dentro. El mismo deck da el mismo fichero. Las imágenes se procesan en lotes pequeños en paralelo (`MAX_BATCH`), y si `advance` devuelve `false` se para con `Cancelled`.

### Abrir un `.tapdeck` desde otra app (Android)

El `.tapdeck` no tiene tipo MIME propio, así que el manifiesto (`src-tauri/gen/android/app/src/main/AndroidManifest.xml`) lleva dos `intent-filter` `VIEW` en la actividad principal:

1. URI `content` y `file` con `application/zip`, `application/x-zip-compressed` o `application/octet-stream` y una ruta que acabe en `.tapdeck` (`pathPattern` solo funciona con un `host`, de ahí `host="*"`). Son cuatro patrones, con cero a tres puntos más antes de `.tapdeck`: el `PatternMatcher` de Android no reintenta, su `.*` se para en el primer punto y un nombre como `mi.deck.tapdeck` no casaría solo con `.*\\.tapdeck`. Hay otros cuatro iguales para `.pbdeck`.
2. Los mismos tipos para `content` solo del proveedor de Descargas (`com.android.providers.downloads.documents`): sus URI son numéricas (`…/document/msf:1234`) y no llevan el nombre del fichero, así que el patrón de ruta no puede coincidir. Efecto secundario: la app sale en «Abrir con» para cualquier binario de Descargas, y Rust rechaza al leerlo todo lo que no sea un paquete.

El plugin `android-extra` recoge la URI del intent y `open_file.rs` la guarda y emite `deck-file://opened`; si la app arrancó con ese fichero, la pantalla aún no escuchaba y lo pide una sola vez con `deck_file_pending`. Cuando la actividad se vuelve a crear desde Recientes tras morir el proceso, Android entrega otra vez el intent original; el plugin ignora un intent con `FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY`, así que el mismo fichero no vuelve a abrir el diálogo de importar. **No se importa nada en ese momento**: se abre el diálogo de importar de arriba. La URI es un `content://`, que `file_access.rs` copia a la caché antes de leerla (un ZIP necesita `Seek`, y un proveedor en la nube puede dar una tubería); la copia se borra después.

## Límites de seguridad y modelo de confianza

| Amenaza | Defensa |
|---|---|
| Zip-slip (`../x`, `/etc/passwd`) | `enclosed_name`; se rechaza con `path` (test `a_dotted_path_is_rejected`). |
| Imagen manipulada o cambiada | El hash debe coincidir con el declarado (tests `a_tampered_image_is_rejected`, `a_manifest_that_swaps_images_is_rejected`). También protege contra ficheros mal etiquetados. |
| Bomba zip en una sola entrada | `MAX_ENTRY = 512 MiB` por imagen y `MAX_MANIFEST = 128 MiB` comprobados contra el tamaño declarado, y una lectura nunca pasa de ese tamaño declarado; error `size`. |
| Bomba zip en muchas entradas, o un paquete que no cabe | Se suman los tamaños declarados de las imágenes nuevas y se comparan con el disco libre antes de guardar nada (`BlobStore::fits`, dejando 200 MB libres); error `no_space`. La memoria se queda en una imagen. |
| Un manifiesto que pide demasiado | `validate_manifest`, antes de hacer nada con él: como mucho 100.000 cartas, un nombre de 500 caracteres, 1 MiB de notas y 1.000 listas para jugar, etiquetas y colecciones; si no, `manifest`. Al nombre del mazo se le quitan los caracteres de control. |
| Un id de carta que intenta ser otra ruta | `Scryfall::card` solo pide ids con forma de id de Scryfall: un mazo no puede hacer que la app llame a otra ruta de la API. |
| Contenido que no es imagen puesto como imagen | `probe` en `put_bytes` lo rechaza. |
| Imágenes demasiado grandes | Tope de 12000 px por lado en `put_bytes`. |
| Tipo de fichero equivocado | Comprobación de `format`; test `missing_manifest_or_other_format_is_rejected`. |
| Paquete de una app más nueva | `Unsupported`. |
| Mazo que referencia una imagen que falta | Se rechaza de entrada (`missing_image`) y de nuevo en `decks::save` (`blob_missing`). |

Lagunas conocidas que conviene tener presentes (leídas del código; **Deducido** donde se indica como riesgo):

- No hay tope fijo al número de entradas. Un paquete manipulado puede hacer trabajar mucho a la importación (descomprime hasta el disco libre), pero ya no puede agotar la memoria. **Deducido:** la importación no se puede cancelar mientras tanto.
- La importación no es transaccional entre pasos. Las imágenes y las colecciones se escriben antes de guardar el mazo, y las etiquetas se aplican después. Si falla un paso posterior, las imágenes anteriores quedan en el almacén de blobs como huérfanas (la recolección de basura las elimina tras el periodo de gracia de 24 h, véase [Almacenamiento y blobs](Almacenamiento-y-blobs)) y una colección recién guardada permanece.
- El usuario ve un texto de error genérico, porque la pantalla traduce solo por código de error (`src/lib/errors.ts`, por ejemplo `InvalidInput` pasa a «Los datos no son válidos.»); el `reason` concreto no se muestra. Véase [IPC y manejo de errores](IPC-y-manejo-de-errores).

## Tests (`src-tauri/src/package.rs`)

| Test | Qué protege |
|---|---|
| `round_trip_on_a_clean_machine` | Ida y vuelta a una biblioteca vacía, ids nuevos, mismo conjunto de blobs, la segunda importación se renombra «(imported)». |
| `tags_and_notes_travel` | Las etiquetas se fusionan por nombre con las existentes, notas e idioma. |
| `game_lists_travel_with_new_ids` | Una lista para jugar viaja, sigue los ids nuevos de las cartas y pierde un id que no estaba en el deck. |
| `a_designed_deck_travels_with_art_and_collection` | Los diseños, la ilustración, el emblema y la colección sobreviven, y `blob_refs` protege la ilustración de la recolección en la máquina nueva. |
| `same_deck_gives_same_file` | Salida determinista. |
| `images_go_in_folders_named_after_their_card` | Carpetas, orden y nombres, y que se importa igual. |
| `the_legacy_format_is_the_one_4_2_reads` | Lo que se envía a un equipo con la 4.2 o anterior. |
| `lineage_round_trips_between_machines` | Exportar, importar en otro sitio, exportar y volver a importar: mismo linaje y hora. |
| `keep_both_and_duplicate_get_new_lineage` | «Guardar los dos» y un duplicado tienen linaje propio. |
| `a_weird_foreign_lineage_is_ignored` | Un linaje manipulado no se acepta. |
| `replace_keeps_local_data_and_takes_cards_lists_and_cover` | Qué conserva y qué toma reemplazar. |
| `only_originals_skips_custom_images_and_is_smaller` | Importar sin proxies. |
| `old_packages_still_import_as_new_decks` | Un paquete de la 3.2.3, sin linaje, se sigue importando, como mazo nuevo. |
| `old_packages_are_imported` (`src-tauri/src/compat_4_1.rs`) | Los paquetes que escribió Tapete 4.1 (los ficheros de `src-tauri/tests/compat-4.1/`) se siguen importando. |
| `a_tampered_image_is_rejected` | Validación del hash. |
| `a_randomly_corrupted_package_never_crashes_or_half_imports`, `a_randomly_corrupted_manifest_never_crashes_or_half_imports`, `a_randomly_corrupted_image_does_not_crash_decoder` | Pruebas de mutación con semilla fija: un paquete dañado nunca revienta, un error no deja ningún mazo y lo que entra está entero. 300 vueltas en el CI, y `TAPETE_ITERACIONES` para más. |
| `a_dotted_path_is_rejected` | Zip-slip. |
| `missing_manifest_or_other_format_is_rejected` | Comprobaciones del manifiesto y del formato. |

## Por dónde empezar para ampliarlo

- Añadir datos al paquete: hazlos un campo opcional con `#[serde(default)]` en `Manifest` o `Library`, rellénalo en `write` y aplícalo al final de `import_with`. Sube `VERSION` solo cuando una app antigua **perdería o malinterpretaría** datos (como pasó con los diseños); si no, déjala igual para que las apps antiguas sigan importando.
- Añadir un lugar nuevo que guarde hashes de imagen: inclúyelo en `deck_blobs` (y dale carpeta en `package_layout::paths`); si no, el paquete quedará incompleto y la importación fallará con `missing_image`.
- Endurecer la importación: añade topes de tamaño total y de número de entradas en el bucle de `import_with`.

## Véase también

- [Modelo del mazo](Modelo-del-mazo)
- [Almacenamiento y blobs](Almacenamiento-y-blobs)
- [Biblioteca de mazos](Biblioteca-de-mazos)
- [Pasar decks](Pasar-decks)
- [Móvil](Móvil)
- [Exportación](Exportación)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
