# Almacenamiento y blobs

[English](Storage-and-Blobs) · **Español**

Todo lo que la app guarda en local se reparte en dos sitios: `app_data_dir` (la biblioteca SQLite `library.db`, el almacén de imágenes direccionado por contenido `blobs/`, los recursos descargados, la partida en curso y la identidad para jugar en red) y `app_cache_dir` (ficheros derivados que se pueden borrar en cualquier momento). Los mazos dependen de `app_data_dir`; nada depende de `app_cache_dir`.

Código: `src-tauri/src/store/` (`db.rs`, `decks.rs`, `blobs.rs`, `tags.rs`, `collections.rs`, `presets.rs`, `settings.rs`, `game_lists.rs`, `games.rs`, `migrations/*.sql`), `src-tauri/src/table/saved_game.rs` (la partida en curso), `src-tauri/src/state.rs` (`Paths`, `AppState::open`), `src-tauri/src/render.rs` (caché de renderizado) y `src/stores/deck-store.ts` (el lado de la pantalla).

## Regla de propiedad de los directorios

Decisión: las imágenes de los mazos viven en el almacén de blobs bajo `app_data_dir/blobs/`, **no** en la caché. Motivo: los mazos referencian las imágenes por SHA-256, así que las imágenes son datos del usuario; el sistema operativo o el usuario pueden vaciar un directorio de caché cuando quieran, y eso nunca debe romper un mazo. La caché (`app_cache_dir/renders/`) solo guarda renderizados *derivados* (miniaturas, vistas previas de diseños) que se recalculan a partir de los blobs cuando hacen falta.

`AppState::open(paths)` (`state.rs`) crea los dos directorios, abre `library.db`, ejecuta `store::decks::backfill_refs` una sola vez, construye `BlobStore::new(data/blobs)` y `DesignResources::open(data)`, y carga (o crea) la clave de identidad para jugar en red con `net::identity::load_or_create(data)`. Antes de abrir la base de datos mueve las carpetas de datos que la 4.1 nombraba en español (`data_folders::migrate`, véase [Nombres movidos desde la 4.1](#nombres-movidos-desde-la-41)). `Paths { data, cache }` se rellena en `src-tauri/src/lib.rs` con `app_data_dir()` / `app_cache_dir()` de Tauri, pasando por `net::profile::folder` (con un perfil de debug, `perfiles/<nombre>/` dentro de cada una).

## SQLite: `library.db`

`Db` (`store/db.rs`) envuelve una única `rusqlite::Connection` en un `Mutex` (rusqlite no es `Sync`; los trabajos largos sueltan el cerrojo entre pasos). Al abrir fija `journal_mode=WAL`, `foreign_keys=ON`, `synchronous=NORMAL` y después ejecuta las migraciones. Una base de datos anterior a la migración 13 se copia antes a `library.db.before-v13` (véase más abajo). `Db::in_memory()` se usa en los tests.

### Migraciones

Las migraciones son ficheros SQL con `include_str!` listados en orden en `MIGRATIONS` (`store/db.rs`) y registrados en `schema_migrations (version, applied_at)` (que se crea con `CREATE TABLE IF NOT EXISTS` antes del bucle). Cada una se ejecuta en su propia transacción, junto con su fila de `schema_migrations`. Regla: las migraciones solo se añaden; una publicada nunca se edita.

| # | Fichero | Añade |
|---|---|---|
| 1 | `0001_init.sql` | `decks`, `deck_cards` (+ índices `deck_cards_orden`, `deck_cards_front`, `deck_cards_back`), `blobs`, `presets` (+ `presets_kind`), `app_settings`, `scryfall_cards` (+ `scryfall_nombre`, `scryfall_impresion`). |
| 2 | `0002_blob_refs.sql` | `blob_refs (owner_kind, owner_id, blob)` + `blob_refs_blob`: referencias a imágenes que no son ni el anverso ni el reverso de una carta (arte del diseñador, emblemas, imágenes «antes»). |
| 3 | `0003_biblioteca.sql` | Organización de la biblioteca: columnas `decks.pinned`, `decks.notes`, `decks.opened_at`, `decks.cover_card_id`; tablas `tags` (+ único `tags_name` sobre `name COLLATE NOCASE`) y `deck_tags` (+ `deck_tags_tag`). |
| 4 | `0004_idioma_deck.sql` | Columna `decks.lang_override` (idioma del mazo elegido a mano; `NULL` significa «calculado a partir de las cartas»). |
| 5 | `0005_listas_juego.sql` | Tabla `deck_listas (deck_id, id, nombre, comandantes, cartas, updated_at)`, clave primaria `(deck_id, id)`, `deck_id` referencia a `decks(id)` con `ON DELETE CASCADE`: las listas para jugar de la mesa de juego ([Mesa de juego](Mesa-de-juego)). |
| 6 | `0006_partidas.sql` | Tablas `partidas` (una fila por partida terminada: hora de inicio y de fin, formato y modo como valores JSON, jugadores y ganadores como JSON, cómo acabó, una nota, rondas, duración, versión del catálogo y `registro`, el registro comprimido o `NULL`) y `partida_decks (partida_id, jugador, deck_id, puesto)`, clave primaria `(partida_id, jugador)`, con `partida_id` referenciando `partidas(id)` `ON DELETE CASCADE`; índices `partidas_terminada` y `partida_decks_deck`: el historial de partidas ([Mesa de juego](Mesa-de-juego)). |
| 7 | `0007_icono_etiqueta.sql` | Columna `tags.icon` (`TEXT`, `NULL` = sin icono): el id de Iconify del icono de una etiqueta de la biblioteca (`game-icons:crown`); véanse [Biblioteca de mazos](Biblioteca-de-mazos) e [Iconos](Iconos). |
| 8 | `0008_partida_imagenes.sql` | Tabla `partida_imagenes (partida_id, sha)`, clave primaria `(partida_id, sha)`, `partida_id` con referencia a `partidas(id)` `ON DELETE CASCADE`, índice `partida_imagenes_sha`: las imágenes propias (por SHA-256) que pinta la repetición de una partida del historial, cuyas copias viven en `app_data_dir/games/images/` (véase [Mesa de juego](Mesa-de-juego)). |
| 9 | `0009_linaje.sql` | Tabla `deck_linaje (deck_id, linaje, actualizado)`, con `deck_id` como clave primaria que referencia `decks(id)` `ON DELETE CASCADE`, índice `deck_linaje_linaje`; la migración da además a cada deck que ya existe su propio id como linaje y su `updated_at` como hora: qué decks de equipos distintos son «el mismo deck» ([Pasar decks](Pasar-decks)). |
| 10 | `0010_amigos.sql` | Tablas `amigos_mensajes` (la conversación descifrada con cada amigo: `amigo` = su identidad en hex, `mio`, `tipo` `texto`/`invitacion`, `texto`, `enviado` = reloj de quien lo escribió, `orden` = reloj de este equipo, `estado`, `id_cliente`, `id_servidor`; índices únicos en `id_cliente` y en `id_servidor` de los recibidos, para que reenviar o perder un `ack` nunca duplique) y `amigos_claves` (de cada amigo: la clave de cifrado vista la última vez, `verificado`, `cambio`, `leido_hasta`). El servidor solo tuvo estos mensajes cifrados ([Amigos y mensajes](Amigos-y-mensajes)). |
| 11 | `0011_amigos_alias.sql` | Tabla `amigos_alias (amigo PRIMARY KEY, alias, nota)`: el nombre que le pongo a un amigo y mi nota privada sobre él, solo en este equipo ([Amigos y mensajes](Amigos-y-mensajes)). |
| 12 | `0012_clase_deck.sql` | Columna `decks.kind_override` (formato del mazo elegido a mano: `commander`, `constructed`, `limited`; `NULL` significa «deducido de las cartas»). Aparte de `updated_at`, como el idioma ([Biblioteca de mazos](Biblioteca-de-mazos)). |
| 13 | `0013_english_names.sql` | Renombra al inglés las tablas, columnas e índices en español de la 4.1 (`deck_listas` a `deck_game_lists`, `partidas`/`partida_decks`/`partida_imagenes` a `games`/`game_decks`/`game_images`, `deck_linaje` a `deck_lineage`, `amigos_mensajes`/`amigos_claves`/`amigos_alias` a `friend_messages`/`friend_keys`/`friend_aliases`), los valores guardados de `kind` y `status` de los mensajes y los dueños de `blob_refs` (`mesa` a `table`, `red` a `net`, `dados` a `dice`). Lo que escribió una persona nunca se toca. |
| 14 | `0014_english_settings.sql` | Renombra las claves de `app_settings` (véase [`app_settings`](#app_settings-clavevalor-en-sqlite)); solo cambian las claves, y gana una clave que ya se hubiera escrito con el nombre nuevo. |
| 15 | `0015_price_basis.sql` | `scryfall_price_basis` como la tenía la 4.2.6: las dos monedas en una fila por carta y base. La sustituye la 16. |
| 16 | `0016_price_basis_by_currency.sql` | Borra y vuelve a crear `scryfall_price_basis`: una fila por carta (oracle id), impresión y moneda, con de dónde sale cada precio; es una caché como `scryfall_cards`, así que no se pierde nada (véase [Estadísticas](Estadísticas)). |
| 17 | `0017_deck_combos.sql` | `deck_combos` (una caché de los combos de una lista de cartas) y `deck_dismissed_combos` (los no intencionados de un mazo); ver [Bracket y combos de Commander](Bracket-y-combos-de-Commander). |
| 18 | `0018_deck_missing_cards.sql` | `deck_missing_cards`: las cartas que la lista de un mazo nombra y no se encontraron al cargarla; ver [Mesa de juego](Mesa-de-juego). |
| 19 | `0019_experimental_decks.sql` | Columna `decks.experimental` (0 o 1): el mazo es para probar cartas que aún no han salido ([Cartas experimentales](Cartas-experimentales)). Aparte de `updated_at`, como el formato. |

Los ficheros de las migraciones 1 a 12 están como se publicaron, así que sus filas de arriba nombran las tablas como se crearon entonces; las tablas de abajo enseñan los nombres de después de la migración 13. El JSON guardado dentro de columnas (`card_json`, `settings_json`, los registros de partidas…) no se reescribe: el código lee las dos grafías.

**La copia previa a la migración 13.** La 4.1 no puede abrir una base de datos renombrada, así que antes de aplicar la 13 a una base de datos que ya tiene historial, `copy_before_renaming` (`store/db.rs`) escribe una copia coherente con `VACUUM INTO` en un fichero `.part`, la comprueba con `PRAGMA quick_check`, la sincroniza y la renombra a `library.db.before-v13`. Sin una copia buena no hay migración: se devuelve el error y la base de datos se queda como estaba. Una base de datos nueva no se copia, y los arranques siguientes no sustituyen la copia.

Tests (`db.rs`): `opening_twice_applies_migration_once` también ejecuta `PRAGMA integrity_check`; `a_4_1_database_is_copied_and_renamed_without_losing_rows` migra una base de datos de la 4.1 con filas en cada tabla (`src-tauri/tests/compat-4.1/data/library.db`) y comprueba la copia y cada fila; `a_new_database_is_not_copied`.

### Tablas

```mermaid
erDiagram
    decks ||--o{ deck_cards : "ON DELETE CASCADE"
    decks ||--o{ deck_tags : "ON DELETE CASCADE"
    tags ||--o{ deck_tags : "ON DELETE CASCADE"
    decks ||--o{ deck_game_lists : "ON DELETE CASCADE"
    decks ||--o| deck_lineage : "ON DELETE CASCADE"
    decks }o--o{ blobs : "default_back_blob"
    deck_cards }o--o{ blobs : "front_blob / back_blob"
    blob_refs }o--|| blobs : "blob"
    decks ||--o{ blob_refs : "owner_kind=deck"
    presets ||--o{ blob_refs : "owner_kind=preset"
    decks ||--o{ blob_refs : "owner_kind=table (tapete de la mesa)"
    games ||--o{ game_decks : "ON DELETE CASCADE"
    games ||--o{ game_images : "ON DELETE CASCADE"
    decks {
        text id PK
        text name
        text decklist_text
        text settings_json
        text default_back_json
        text default_back_blob
        int schema_version
        int created_at
        int updated_at
        int pinned
        text notes
        int opened_at
        text cover_card_id
        text lang_override
        text kind_override
        integer experimental
    }
    deck_cards {
        text id
        text deck_id FK
        int position
        text front_blob
        text back_blob
        text card_json
    }
    blobs {
        text hash PK
        text ext
        text mime
        int width
        int height
        int bytes
        text origin
        int created_at
    }
    blob_refs {
        text owner_kind
        text owner_id
        text blob
    }
    presets {
        text id PK
        text kind
        text name
        text json
        int updated_at
    }
    tags {
        text id PK
        text name
        text color
        text icon
        int created_at
    }
    deck_tags {
        text deck_id
        text tag_id
    }
    deck_listas {
        text deck_id
        text id
        text nombre
        text comandantes
        text cartas
        int updated_at
    }
    app_settings {
        text key PK
        text value
    }
    scryfall_cards {
        text id PK
        text oracle_id
        text name
        text lang
        text set_code
        text collector_number
        text json
        int fetched_at
    }
    scryfall_price_basis {
        text oracle_id PK
        text pick PK
        text currency PK
        text price
        text set_code
        int foil
        int collector
        int fetched_at
    }
    partidas {
        text id PK
        int empezada
        int terminada
        text formato
        text modo
        text jugadores
        text ganadores
        text como
        text nota
        int rondas
        int duracion_ms
        int version_catalogo
        blob registro
    }
    partida_decks {
        text partida_id FK
        int jugador
        text deck_id
        int puesto
    }
    deck_linaje {
        text deck_id PK
        text linaje
        int actualizado
    }
    partida_imagenes {
        text partida_id FK
        text sha
    }
```

Notas sobre las tablas:

- La clave primaria de `deck_cards` es `(deck_id, id)`; `front_blob` / `back_blob` son copias desnormalizadas de los hashes de imagen de la carta, para que el recolector de basura y la biblioteca encuentren las imágenes en uso **sin interpretar `card_json`**. El `DeckCard` completo es `card_json`. Un id de carta duplicado dentro de un mismo mazo se convierte en `InvalidInput` con `reason = duplicate_card_id`.
- `decks.default_back_json` es el `FaceImage` serializado; `default_back_blob` es su hash (por la misma razón).
- `presets.kind` es uno de `frontOffsets`, `backOffsets`, `print` (`store/presets.rs`, se guardan por nombre: mismo tipo y nombre sustituye) o `collection` (`store/collections.rs`, se guarda **por id** para que renombrar no cree una segunda colección; una colección que ya no se deserializa, por ejemplo de una versión futura, la omite `list`).
- `scryfall_cards` es una caché de metadatos (TTL de una semana, `scryfall/cache.rs`; los precios nunca se renuevan solos, solo con «Actualizar precios»). Ten en cuenta que, aunque es una caché, vive dentro de `library.db` en `app_data_dir`, porque las estadísticas y la biblioteca funcionan sin conexión a partir de ella (`commands/stats.rs`, `library.rs`).
- `scryfall_price_basis` (`scryfall/price_basis.rs`) es el mismo tipo de caché: una fila por carta (oracle id), `pick` (impresión jugable `cheapest` o `highest`) y `currency` (`eur` o `usd`, cada una en su propia impresión), con el `price`, el `set_code` de la impresión, si es el precio `foil` y si es una impresión de `collector`; solo se vuelve a pedir con «Actualizar precios». `price` `NULL` = ninguna impresión tiene precio en esa moneda. Borrar sus filas no pierde nada: se vuelven a pedir.
- `deck_combos` (`store/combos.rs`) es otra caché: los combos de una lista de cartas en JSON, por la huella (`fingerprint`) de sus oracle ids y comandantes, con la fecha de los datos (`as_of`) y cuándo se pidió (`fetched_at`); lo que nadie vuelve a pedir en 60 días se borra. `deck_dismissed_combos` no es una caché: `deck_id` y `combo_id` de cada combo no intencionado, que se borran con el deck.
- `deck_missing_cards` (`store/missing_cards.rs`): una fila por copia de una carta que no se encontró al cargar la lista, con su id (`missing:…`), su nombre y su sección (`main`, `commander` o `companion`; el banquillo y el maybeboard no se juegan). Aparte del mazo, como las etiquetas: no toca `updated_at`, se borra con el mazo, se copia al duplicarlo y viaja en el `.tapdeck`. «Cargar lista» las reemplaza y «Añadir» las suma.
- `deck_game_lists` (`store/game_lists.rs`) guarda las listas para jugar de la mesa de juego: `commanders` y `cards` son arrays JSON de ids de copias del deck (`DeckCard.id`). Viven aparte del deck, como las etiquetas, porque `decks::save` reescribe el deck en cada autoguardado y las pisaría; los ids que ya no están en el deck solo se avisan al comprobar la lista. `save` inserta o sustituye por `(deck_id, id)` (un id nuevo si viene vacío) con el nombre limpio y cortado a 60 caracteres.
- `deck_lineage` (`store/lineage.rs`) dice qué decks son el mismo deck en equipos distintos. `lineage` es un id compartido por todas las copias: un deck nuevo toma su propio id (`decks::save` inserta la fila), un duplicado recibe otro, y uno importado o recibido conserva el que traía. `updated_at` (de esta tabla) es la hora (ms) del último guardado de esa versión, en el equipo donde se hizo: la renuevan `decks::save` y `decks::rename`, y viaja en el `.tapdeck` (`Library.lineage` / `updatedAt` en `package.rs`). Un deck sin fila (de antes de la migración, o metido a mano en un test) cuenta con su id como linaje (`lineage::of`, `lineage::decks_of`). Vive aparte del deck como las etiquetas y las listas para jugar, y escribirla **no cambia `updated_at`**.
- `games` y `game_decks` (`store/games.rs`) son el historial de la mesa de juego. `log` es el `SavedGame` de la partida (el mismo JSON comprimido que la partida guardada, `table/saved_game.rs`) o `NULL` cuando quien la guardó nunca tuvo la partida entera (un invitado en red). `game_decks` no tiene clave foránea a `decks` a propósito: borrar un deck deja sus partidas, con el nombre del deck escrito dentro del JSON de los jugadores. Guardar una partida con un id que ya existe la reemplaza (y a sus `game_decks`); jugar nunca toca `decks.updated_at`. Cada jugador del JSON lleva también la lista para jugar usada (`listId`, `listName`, `listCards`; la 4.1 escribía `listaId`, `lista`, `cartasLista`, que se siguen leyendo), escrita desde `deck_game_lists` al guardar la partida; las filas guardadas antes se leen sin ellos.
- `game_images` (`store/games.rs`) apunta, por cada partida con repetición, las huellas de las imágenes propias que pinta (`NewGame.images`). No es un dueño de `blob_refs`: esas imágenes no son blobs sino imágenes de la mesa (JPEG saneados, también las de los demás jugadores), copiadas fuera de la caché a `app_data_dir/games/images/`. `games::delete` borra la partida en una transacción y devuelve las huellas que ya no usa ninguna otra fila, para que el comando borre esas copias; una huella que comparten dos partidas se queda hasta que se va la última.
- `tags.color` es uno de `COLORS` (`gray red orange amber green teal sky blue violet pink`); un color desconocido se queda en gris; los nombres de etiqueta se recortan, se limitan a 40 caracteres, son únicos sin distinguir mayúsculas y `create` devuelve la etiqueta existente si el nombre ya existe. `tags.icon` se pone aparte con `tags::icon` (`tag_icon_set`), que solo acepta un id de Iconify válido (`icons::valid_id`) o `NULL`; `update` lo conserva.
- Las fechas son milisegundos desde 1970 (`store::now_ms`).

### Qué toca `updated_at`

`decks::save` y `decks::rename` fijan `updated_at`. Fijar como favorito, las notas (máx. 4000 caracteres), la carta de portada, el idioma a mano, las etiquetas, las listas para jugar y «abierto en» deliberadamente **no** lo tocan (`tags.rs`, `decks::mark_opened`), para que organizar la biblioteca no la reordene por fecha de modificación. Test: `pin_notes_and_cover_keep_date`.

### Operaciones principales (`store/decks.rs`)

| Función | Comportamiento |
|---|---|
| `create(db, name, default_back)` | Uuid nuevo, `PrintSettings` por defecto, `DECK_SCHEMA_VERSION`, y después `save`. La capa de comandos (`commands/library.rs` `create_deck`) le pasa el reverso genérico. |
| `open(db, id)` | Lee la fila del mazo y todos los `card_json` ordenados por `position`; `NotFound` si no existe, `Db` si el JSON ya no se deserializa. `deck_open` también llama a `mark_opened`; `deck_peek` no. |
| `save(db, deck)` | Una transacción. Primero valida que **toda imagen referenciada existe en `blobs`** (anversos, reversos, reverso del mazo e imágenes del diseñador de `deck_refs`); si falta alguna, `InvalidInput`, `reason = blob_missing`. Después hace upsert de la fila de `decks` (conserva `created_at` y las columnas de la biblioteca), **borra y vuelve a insertar todos los `deck_cards`** en orden, y reescribe los `blob_refs` del mazo. Devuelve la hora de guardado. |
| `list(db)` | Un `DeckSummary` por mazo para la biblioteca: número de cartas, portada (la carta elegida si sigue presente y con imagen; si no, la primera carta con imagen), etiquetas. Ordenado por `updated_at DESC`. |
| `duplicate(db, id, name)` | Lo abre, asigna uuids nuevos al mazo y a cada carta, lo guarda y después copia notas, portada (reasignada al id nuevo de la carta), idioma a mano y etiquetas (no el favorito). Las imágenes se comparten, no se copian. |
| `delete(db, id)` | Borra el mazo (la cascada elimina cartas, etiquetas y listas para jugar), sus `blob_refs` (`owner_kind = 'deck'`), la referencia de su tapete de la mesa de juego (`owner_kind = 'table'`) y el ajuste de ese tapete (`table.playmat.<id>`). Los ficheros de imagen **no** se eliminan; lo hace después la recolección de basura. |
| `backfill_refs(db)` | Relleno único de `blob_refs` a partir de los mazos existentes, protegido por la clave `blob_refs_v1` de `app_settings` (una tabla vacía no es un marcador válido porque un mazo sin diseños la deja vacía). |

Tests: `save_and_reopen_135_cards_matches`, `card_with_missing_image_is_not_saved`, `duplicate_card_id_is_a_clear_error`, `duplicate_rename_and_delete`, `gc_keeps_design_art`, `ref_backfill_runs_once`.

## El almacén de blobs

`BlobStore` (`store/blobs.rs`) es un almacén de imágenes direccionado por contenido.

- Estructura: `app_data_dir/blobs/<first dos caracteres hex>/<sha256>.<ext>` (`BlobStore::path_of`). `ext` es `jpg`, `png` o `webp` (`tapete_core::imaging::probe::Kind`).
- La identidad es el SHA-256 de los bytes del fichero, en hexadecimal minúscula, 64 caracteres (`is_fingerprint` lo valida y se reutiliza para validar rutas que vienen de paquetes y del protocolo de imágenes). Dos mazos con la misma carta comparten un único fichero.
- Fila de metadatos en `blobs`: `ext`, `mime`, `width`, `height`, `bytes`, `origin`, `created_at`.

### API

| Función | Comportamiento |
|---|---|
| `put_bytes(db, bytes, origin) -> FaceImage` | Detecta el formato (`ErrorCode::Unsupported` si no es una imagen admitida; si está corrupta, `ErrorCode::Image` con `reason = corrupt`), rechaza cualquier lado superior a `MAX_SIDE = 12000` px (`Image`, `reason = too_large`), calcula el hash, escribe de forma atómica si no existe y hace `INSERT OR IGNORE` de la fila. Si el blob ya existía, el `origin` devuelto es con el que entró la primera vez. |
| `import_files(db, paths)` | Lee ficheros del usuario y les aplica `put_bytes` como `Upload`. **Copia**, nunca enlaza, así que borrar el original no puede romper un mazo. |
| `generic_back(db)` | Inserta el reverso genérico incluido (`assets/generic-back.png`, 745x1040, origen `Generated`) y guarda su hash en `app_settings` bajo `generic_back_blob`. |
| `locate(db, hash)` | Ruta y `Kind` de un blob conocido (busca `ext` en `blobs`); `None` para hashes mal formados. |
| `gc(db, busy)` | Véase más abajo. |
| `write_atomic(dest, bytes)` | Escribe en un temporal `.part` en la misma carpeta (**su nombre es único en cada escritura**: id del proceso y un contador, porque la preparación de la mesa escribe en paralelo y dos copias de la misma carta, o dos decks que la comparten, escriben el mismo destino a la vez; con un nombre fijo uno renombraba el temporal del otro y fallaba con «no existe el fichero», que se veía como «no se puede escribir en disco»; test `concurrent_writes_to_same_destination_succeed`), hace `sync_all` y renombra; un fallo nunca deja un fichero a medias con el nombre final. Se reutiliza en casi todas las descargas de la app. |

### Recolección de basura

`BlobStore::gc` borra los blobs que nada usa y que tienen más de 24 horas (`GRACE_MS`). Un blob se conserva si se cumple **cualquiera** de estas condiciones:

1. `deck_cards.front_blob` o `back_blob` es igual a su hash.
2. `decks.default_back_blob` es igual a él.
3. Una fila de `blob_refs` apunta a él (arte del diseñador, emblema del diseñador, imágenes «antes», emblemas de colecciones, tapetes de la mesa de juego, la imagen de los dados, el avatar para jugar en red).
4. Es el reverso genérico (`app_settings.generic_back_blob`).
5. Se creó hace menos de 24 horas.

Por qué el periodo de gracia: una imagen puede pertenecer a una descarga cuyo mazo aún no se ha guardado. Por qué `busy`: `gc` devuelve `ErrorCode::Busy` mientras hay un trabajo de resolución o exportación en marcha (`AppState::is_busy()`), porque el trabajo puede tener hashes que ninguna fila de mazo referencia todavía. `is_busy()` también es verdadero mientras hay una partida abierta en la mesa ([Mesa de juego](Mesa-de-juego)). El único que la llama es `blob_gc` (`commands/library.rs`), lanzado desde el diálogo «Liberar espacio» (`src/features/library/free-space-dialog.tsx`); no hay recolección automática. Primero se elimina el fichero (si falta no pasa nada) y después la fila de `blobs`.

Los propietarios de `blob_refs`: `owner_kind = 'deck'` (se reescribe en cada `decks::save` a partir de `CardDesign::blobs()`), `'preset'` (el emblema de una colección, escrito en `collections::save` y eliminado en `collections::delete`) y `'table'` (el tapete de la mesa de juego: `owner_id` es el id del deck o `general`; lo escribe y lo quita `table/playmat.rs`, y se borra con su deck en `decks::delete`; con `owner_id = 'dice'`, la imagen de los dados del jugador, que escribe `table/dice.rs`) y `'net'` (`owner_id = 'avatar'`, el avatar para jugar en red, que escribe y quita `net/identity.rs`). El tapete no puede usar `'deck'` porque `decks::save` reescribe las referencias `'deck'` de un deck en cada guardado y lo borraría. Test: `gc_only_removes_old_orphans`.

Trampa conocida: cualquier lugar nuevo que guarde un hash de blob debe quedar reflejado en una de las cuatro protecciones anteriores, o la recolección acabará borrando la imagen y el mazo fallará al guardarse o imprimirse (`save` se niega a guardar una referencia a un blob inexistente, así que normalmente lo notarás en el siguiente guardado).

### Optimizar las imágenes en el propio equipo (`optimize.rs`)

«Liberar espacio» también puede convertir las imágenes de los decks elegidos, con las reglas de [Formato del paquete de mazo](Formato-del-paquete-de-mazo), y **borrar los originales de este equipo. No se puede deshacer**, así que lo que protege los datos es el orden:

1. Primero se hacen y se guardan todos los JPEG (`optimize`). Ningún deck ha cambiado aún: cancelar o un fallo aquí deja la biblioteca como estaba, y lo que sobre lo recoge `gc`.
2. Cada deck se reescribe en una transacción (`decks::save_images`), que conserva `updated_at` y la hora del linaje: el contenido es el mismo y, si no, otro equipo vería una versión más nueva.
3. `BlobStore::delete_unused` borra un original solo si no lo usa nadie (`uses`: otro deck, una colección, la mesa, el reverso genérico), sin las 24 h de gracia de `gc` porque se sabe que acaban de dejar de hacer falta.

`estimate` cuenta solo lo que se libera de verdad: un original que sigue usando otro deck se queda, y su JPEG ocupa además. Una imagen en la que no compensa (transparencia, colores planos) se apunta en `optimize.dismissed` y no se vuelve a ofrecer, porque saberlo obliga a leerla. Se rechaza con `Busy` durante un trabajo o una partida. La pantalla no lo deja desde la vista Diseñar (una carta en edición tiene sus propias huellas), y un deck abierto pasa por `lendDeck` con `keepExisting: false`, porque deshacer apuntaría a imágenes borradas. Las partidas guardadas no se ven afectadas: la mesa usa sus propias imágenes (`table/images.rs`).

## Caché de renderizado (`app_cache_dir/renders/`)

`AppState::renders_dir()` (`render.rs`) es el único directorio de caché que gestiona la interfaz de la app. Contenido, todo derivado y regenerable bajo demanda:

| Ruta bajo `renders/` | Contenido | Lo escribe |
|---|---|---|
| `<key>.jpg` | Miniaturas de vista previa procesadas (clave de `RenderSpec::key()`) | `AppState::thumbnail` (`render.rs`) |
| `t/<hash>.jpg` | Miniaturas de resultados de búsqueda obtenidas de Scryfall u otras fuentes | `protocol.rs` |
| `d/<hash>-<width>.png` | Vistas previas de cartas del diseñador | `design/preview.rs` `image` |
| `c/<hash>-<width>.png`, `c/<hash>.json` | «Capa sin ilustración» de la carta del diseñador y la información del hueco de la ilustración | `design/preview.rs` `layer` |
| `b/<blob>-<side>.jpg` o `.png` | Ilustración reducida para el arrastre en vivo | `design/preview.rs` `reduced_art` |
| `m/<sha256 o s-<id>-<cara>>-<ancho>.jpg` | Imágenes de la mesa de juego reducidas al ancho que pide la pantalla | `table/images.rs` `serve` |

El renderizado del PDF no tiene caché en disco («pesa demasiado», `render_for_pdf`). Los comandos `cache_stats` / `cache_clear` (`commands/library.rs`) miden y hacen `remove_dir_all` exactamente de esta carpeta; se exponen en el panel de la lista (`src/features/decklist/decklist-panel.tsx`) con un texto de confirmación. Test: `clearing_cache_keeps_deck_images`.

## `app_settings` (clave/valor en SQLite)

Se accede mediante `store/settings.rs` (`get`, `set`, upsert) y, desde la pantalla, los comandos genéricos `app_setting_get` / `app_setting_set` (`src/lib/ipc.ts`). Claves vistas en el código:

| Clave | La escribe | Significado |
|---|---|---|
| `last_deck_id` | `src/stores/deck-store.ts` | Mazo que se abre al arrancar. |
| `generic_back_blob` | `BlobStore::generic_back` | Hash del reverso genérico; lo protege de la recolección. |
| `blob_refs_v1` | `decks::backfill_refs` | Marca que `blob_refs` ya se rellenó. |
| `import_folder`, `export_folder` | `commands/folders.rs` | Última carpeta usada por los diálogos de fichero de importar / exportar (se guardan por separado). |
| `table.playmat.<id del deck>`, `table.playmat` | `table/playmat.rs` | El tapete de la mesa de juego de un deck, o el general: JSON `{ blob, veil, blur, veilRadius, blurRadius }` (los radios valen 100 si faltan, como en los tapetes guardados antes de que existieran). La clave del deck se borra en `decks::delete`. |
| `table.dice` | `table/dice.rs` | El aspecto de los dados y la moneda del jugador (`DiceLook`, JSON). |
| `net.nickname`, `net.avatar` | `net/identity.rs` | El nombre del equipo al pasar decks (vacío: el del sistema, `transfer::device_name`) y la huella del blob del avatar. |
| `friends.status` | `friends/presence.rs` | Lo que mis amigos ven de mí, en JSON: estado, mensaje y si se enseña la partida. Se conserva al salir ([Amigos y mensajes](Amigos-y-mensajes)). |
| `friends.active`, `friends.cursor`, `friends.hello`, `friends.code` | `friends/` | Amigos: si la persona aceptó usar el servidor (`"1"`), el cursor de `sync`, la huella del último `hello` y el código de amigo de este equipo. Los tres últimos se vacían al salir o al importar otra identidad ([Amigos y mensajes](Amigos-y-mensajes)). |

La migración 14 renombró las claves que usaba la 4.1: `app.icono` a `app.icon`, `red.vuelta` a `net.rejoin`, `red.apodo` y `red.avatar` a `net.nickname` y `net.avatar`, `amigos.activo`, `amigos.cursor`, `amigos.hola` y `amigos.codigo` a las `friends.*` de arriba, `mesa.dados` a `table.dice`, `mesa.tapete` y `mesa.tapete.<id del deck>` a `table.playmat` y `table.playmat.<id del deck>`, `mesa.sparring.<nombre>` a `table.sparring.<nombre>`, `optimizar.descartadas` a `optimize.dismissed`, y `carpeta_importar` y `carpeta_exportar` a `import_folder` y `export_folder`.

Otras preferencias de la interfaz (tema, skin, idioma, tamaños de paneles, vista de la biblioteca) **no** están aquí; son claves de `localStorage` con el prefijo `tapete.` (por ejemplo `tapete.lang`, `tapete.theme`, `tapete.preferencias`, `tapete.biblioteca`), véanse [Ajustes y shell](Ajustes-y-shell) y [Temas y skins](Temas-y-skins).

## Autoguardado y deshacer por mazo (`src/stores/deck-store.ts`)

El mazo abierto vive en el store de zustand `useDeck` (`deck`, `saved`, `saveError`, `version`, `past`, `future`). Véase también [Stores de estado](Stores-de-estado).

- **Un único punto de entrada.** Todo cambio del usuario pasa por `apply(change)`: empuja una instantánea (`cards`, `settings`, `defaultBack`; no el nombre ni el texto de la lista) a `past` (con tope `MAX_HISTORY = 100`), vacía `future`, pone `saved = "dirty"` y sube `version`. `setCards` y `setSettings` son envoltorios. Ninguna pantalla llama a `deck_save` por su cuenta.
- **Cambios que no se pueden deshacer.** `setWithoutHistory` (nombre, `decklistText`) marca como sucio sin historial. `refreshCards(before, fresh)` sustituye cartas (por ejemplo miniaturas de diseños regeneradas) sin historial y solo para las cartas que siguen siendo el mismo objeto que en `before`, de modo que una edición concurrente del usuario gana.
- **Deshacer/rehacer.** `undo` / `redo` intercambian instantáneas entre `past` y `future` y marcan como sucio (así que deshacer también se guarda). `load(deck)` reinicia el historial.
- **Autoguardado.** `startAutosave(delayMs = 800)` (se inicia en `src/features/shell/use-initial-deck.ts`) se suscribe a los cambios de `version` mientras está sucio y retarda un temporizador de `800 ms`. Solo hay un guardado en curso a la vez: si llega otro cambio durante el guardado, encadena otro guardado después con el último mazo. Tras guardar, el estado pasa a `"saved"` solo si `version` no se movió entretanto; si no, sigue en `"dirty"`. Si falla, el estado es `"error"` (con `saveError` fijado); el siguiente cambio vuelve a armar el guardado.
- **Volcado inmediato.** `saveNow()` guarda al instante si no está ya guardado; se llama antes de abrir otro mazo, de duplicar o exportar desde la biblioteca y antes de que se instale una actualización de la app.
- **Arranque.** `openInitialDeck(newName)` lee `last_deck_id`, prueba `deck_open` y, si falla, recurre a `deck_create`; después escribe `last_deck_id`.
- **Lado de Rust.** `deck_save` -> `decks::save` reescribe el mazo entero en una transacción (véase más arriba), de modo que un guardado es atómico: o queda el mazo nuevo entero o el anterior.

Tests: `src/stores/__tests__/deck-store.test.ts` (cinco cambios rápidos guardan una sola vez, deshacer x3 restaura y rehacer repite, error y reintento, cambios sin historial), `deck-store-open.test.ts`.

## Nombres movidos desde la 4.1

La 4.1 nombraba en español las carpetas y ficheros de `app_data_dir`. `data_folders.rs` tiene la lista de nombres nuevos y antiguos y los mueve al arrancar, antes de que nada cree una carpeta con su nombre nuevo:

| Nuevo | 4.1 |
|---|---|
| `games/`, `frames/`, `symbols/`, `fonts/`, `cjk-fonts/`, `models/`, `icons/`, `themes/`, `friends/` | `partidas/`, `marcos/`, `simbolos/`, `fuentes/`, `letras-cjk/`, `modelos/`, `iconos/`, `temas/`, `amigos/` |
| `games/current.json.gz`, `games/images/` | `actual.json.gz`, `imagenes/` |
| `symbols/index.json`, `fonts/licenses/` | `indice.json`, `licencias/` |
| `icons/chosen.json`, `themes/fonts/` | `elegidos.json`, `fuentes/` |
| `friends/notification-texts.json`, `friends/notified.json`, `friends/aliases.json` | `textos-avisos.json`, `avisados.json`, `alias.json` |

Nunca se sobrescribe ni se borra nada: un nombre que existe con los dos se queda en los dos sitios (una carpeta que está en ambos, por ejemplo tras volver a ejecutar la 4.1, se funde con lo que a la nueva le falte), y lo que no se puede mover (un fichero abierto en Windows) se queda donde está. Quien lee o escribe pregunta a `data_folders::folder` o `data_folders::entry`, que dan el nombre antiguo mientras sea el único que hay. Las carpetas de caché conservaron sus nombres.

La carpeta de la identidad tiene reglas más estrictas (`net/identity.rs`, `move_old_folder`): `identidad/` (`clave`, `clave.sellada`, `clave.anterior`, `clave.sellada.anterior`, `clave.sellada.ilegible`) se copia a `identity/` (`key`, `key.sealed`, `key.previous`, `key.sealed.previous`, `key.sealed.unreadable`), la copia se vuelve a leer y solo si da la misma clave se borran los ficheros antiguos. Ante cualquier duda se sigue usando la carpeta antigua: una identidad perdida no se recupera. Las reglas de copia de seguridad de Android excluyen las dos carpetas.

## Estructura del directorio de datos

Todo lo que sigue es relativo al `app_data_dir` o `app_cache_dir` de la plataforma (los resuelve Tauri; las rutas no están fijadas en el código). «Se puede borrar» significa que no se pierden datos de mazos; la entrada se recrea o se vuelve a descargar cuando hace falta.

### `app_data_dir`

| Ruta | Contenido | Lo crea | ¿Se puede borrar? |
|---|---|---|---|
| `library.db` (+ `-wal`, `-shm`) | Biblioteca SQLite: mazos, cartas, etiquetas, presets (incluidas las colecciones), ajustes, `scryfall_cards` | `store/db.rs` | **No.** Borrarla borra todos los mazos. Cierra antes la app; copia los tres ficheros juntos. |
| `library.db.before-v13` | La base de datos tal como la dejó la 4.1, copiada antes de que la migración 13 la renombrara (solo en instalaciones que tenían una base de datos de la 4.1) | `store/db.rs` | Sí, cuando ya no quieras volver a la 4.1. |
| `blobs/<xx>/<sha256>.<ext>` | Imágenes de los mazos (direccionadas por contenido) | `store/blobs.rs` | **No.** Los mazos quedarían referenciando imágenes inexistentes. Usa en su lugar «Liberar espacio» de la app. |
| `models/` | Dos modelos de OCR (`text-detection.onnx`, `text-recognition.onnx`, ~12 MB; las versiones de antes dejaron los mismos modelos en `.rten`, que siguen valiendo), descargados la primera vez que se usa el OCR | `ocr.rs` | Sí (se vuelven a descargar cuando se usa el OCR otra vez). |
| `themes/<id>.json`, `themes/fonts/<hash>.woff2` | Temas de tweakcn instalados (convertidos a CSS) y sus Google Fonts | `themes.rs` | Sí, pero esos temas desaparecen hasta que se reinstalen. |
| `symbols/` (`index.json` + SVG) | Símbolos de maná y de sets de Scryfall, renovados cuando el índice tiene más de 30 días | `design/resources.rs` | Sí (se vuelven a descargar). |
| `fonts/<sha256>.<ttf\|otf>`, `fonts/licenses/` | Letras importadas por el usuario o del catálogo de letras libres, con sus licencias | `design/resources.rs`, `design/free_fonts.rs` | Solo si aceptas que los diseños que las usan recurran a otra letra. Las letras importadas por el usuario no se pueden recuperar. |
| `frames/<id>/` | Packs de marcos: `original` (marcos de Card Conjurer, descargado), packs descargables como Balatro y packs importados por el usuario | `design/original.rs`, `design/downloadable_packs.rs`, `design/resources.rs` | Los descargados: sí (se vuelven a descargar y se comprueba su SHA-256). Los packs importados por el usuario: no hay copia en ningún otro sitio. |
| `packs-extras/<id>/` | Contenido extra de los packs descargables (reversos, fichas, cartas hechas), guardado aparte del pack | `design/downloadable_packs.rs` | Sí (se vuelve a descargar). |
| `games/current.json.gz` | La partida en curso de la mesa (`SavedGame`): versión del catálogo, configuración, decks preparados, partida inicial, eventos, hora del guardado y el marcador del «al mejor de», como JSON en gzip escrito de forma atómica. Se escribe al abrir la partida, cada 50 eventos (`EVERY`), a los 20 s con eventos sin guardar (`EVERY_MS`) y cuando se fuerza (`table_save`, que la pantalla llama al salir de la pestaña o cerrar la ventana; `table_leave` con `save`; `table_next_game`). No lo escribe un invitado en red (la partida la guarda el anfitrión) ni durante una repetición. Lo borra `table_leave` sin `save` (no al salir de una repetición). Las partidas terminadas van a la tabla `games` | `table/saved_game.rs`, `commands/table.rs` | Sí, pero se pierde la partida en curso. Un fichero de un catálogo más nuevo se rechaza con `Unsupported` (`reason: version`). |
| `games/images/<xx>/<sha256>.jpg` | Copias de las imágenes propias de la mesa que pintan las repeticiones del historial de partidas (tabla `game_images`), escritas tras guardar una partida terminada; una imagen que falte en la caché (`app_cache_dir/mesa/`) se repone desde aquí | `table/images.rs` (`save_for_history`, `serve`, `forget_from_history`), `store/games.rs` | Solo junto con las partidas del historial: sin ellas esas repeticiones salen con cartas vacías. Cada copia se borra con la última partida que la usa. |
| `identity/key` | La clave de iroh de la instalación (32 bytes, ed25519, permisos 0600, escrita de forma atómica): la identidad del jugador en red y en el servidor de amigos (firma sus peticiones y da la clave de cifrado de los mensajes, ver [Amigos y mensajes](Amigos-y-mensajes)). Al importar una identidad, la clave anterior se queda en `identity/key.previous` (`key.sealed.previous` si va sellada). La 4.1 la guardaba como `identidad/clave`; véase [Nombres movidos desde la 4.1](#nombres-movidos-desde-la-41). En Android va sellada: `identity/key.sealed` guarda la clave cifrada con una clave AES-GCM del Android Keystore (`Vault`, `android::vault`), así que una copia del fichero no sirve fuera del móvil. Una clave que se encuentra sin sellar se sella al arrancar, y el fichero en claro solo se borra tras comprobar que lo sellado se abre y da la misma clave; si el Keystore falla se queda como estaba, para no perder la identidad (los amigos dependen de ella). En el escritorio sigue en un fichero con permisos solo del usuario. | `net/identity.rs` | Solo si aceptas ser un jugador nuevo (los amigos tendrían que volver a añadirte). Expórtala antes (Ajustes > Mesa de juego) para conservarla. |
| `friends/notification-texts.json`, `friends/notified.json` | Solo Android: las plantillas de los avisos que mandó la pantalla la última vez (`friends_texts`) y los ids de los mensajes pendientes ya avisados, para la comprobación con la app cerrada | `friends/background.rs` | Sí: las plantillas vuelven al abrir la app; como mucho, un mensaje pendiente avisa una vez más. |
| `friends/aliases.json` | Solo Android: los nombres puestos a los amigos, para el aviso con la app cerrada | `friends/background.rs` | Sí: se vuelve a escribir con el siguiente cambio de un nombre. |
| `perfiles/<nombre>/` | Otra carpeta de datos entera para una instancia de debug (`TAPETE_PERFIL`; nunca en release) | `net/profile.rs` | Sí. |
| `cjk-fonts/<código>.ttf`, `cjk-fonts/Noto-CJK-OFL.txt` | Noto Sans JP/KR/SC/TC para las cartas diseñadas en japonés, coreano y chino (`ja`, `ko`, `zhs`, `zht`; unos 10–18 MB cada una) y su licencia OFL, bajadas la primera vez que un deck usa uno de esos idiomas de diseño | `design/cjk_fonts.rs`, `design/resources.rs` (`save_cjk`, `read_cjk`) | Sí (se vuelven a bajar y se comprueba su SHA-256 al elegir otra vez el idioma; mientras, esas cartas enseñan el aviso de que faltan letras). |
| `icons/chosen.json` | Los iconos de Iconify que la persona eligió para algo guardado (el icono de una etiqueta), con sus datos SVG, para verlos sin red | `icons.rs` | Sí, pero los iconos elegidos vuelven a necesitar la red para verse. |
| `app-icon/` | Linux y Windows: los PNG (Linux) o los `.ico` (Windows) del icono de la app con los colores del tema a los que apuntan los accesos (la 4.1 los guardaba en `icono/`; los antiguos se quedan y los accesos se reapuntan) | `app_icon.rs` | Sí (se vuelven a pintar al cambiar de tema). |

### `app_cache_dir`

| Ruta | Contenido | Lo crea | ¿Se puede borrar? |
|---|---|---|---|
| `renders/` (+ `t/`, `d/`, `c/`, `b/`, `m/`) | Miniaturas derivadas, vistas previas del diseñador e imágenes reducidas de la mesa de juego | `render.rs`, `protocol.rs`, `design/preview.rs`, `table/images.rs` | Sí (botón en el panel de la lista). |
| `mesa/` (`<xx>/<sha256>.jpg`, `s/<id>-<cara>.jpg`, `i/<clave>.json`) | Caras de las cartas de la mesa de juego preparadas a 745 px (`TABLE_WIDTH`, JPEG 85), impresiones de Scryfall, tapetes reducidos a 1920 px de ancho (`PLAYMAT_WIDTH`, clave del índice `t-<blob>`; el tapete en sí sigue en `blobs/`) y el índice de clave de preparación a imagen | `table/images.rs`, `table/setup.rs`, `table/playmat.rs` | Sí (se vuelven a preparar al empezar o seguir una partida; las de las repeticiones del historial vuelven de `games/images/`). |
| `mesa/s/<id de Scryfall>-<cara>.jpg` | Las caras de Scryfall que enseña «Originales en mi idioma» (y las que una partida en red baja de Scryfall), tal como se bajaron | `table/images.rs`, `table/originals.rs` | Sí (se vuelven a bajar al enseñarlas). |
| `mesa/r/<xx>/<sha256>.jpg` | En una partida en red, los bytes de las imágenes propias de los demás tal como llegaron (los que dan la SHA-256, para pasárselos a otro); la copia saneada que se ve va a `mesa/<xx>/` | `net/images.rs` | Sí (se vuelven a pedir al enseñarlas). |
| `scryfall-card-names.json`, `scryfall-set-codes.json` | Catálogo de nombres de cartas y códigos de sets de Scryfall para el reconocimiento local del OCR, renovado cada semana | `scryfall/names.rs` | Sí (se vuelve a descargar cuando hace falta; requiere red). |
| `reconocer/<id de scryfall>.jpg` | Imágenes `small` de Scryfall de las impresiones que compara «Identificar por foto» (una por ilustración, y hasta 12 del arte ganador para elegir el marco) | `recognize/printing.rs` | Sí (se bajan otra vez al comparar). |
| `cockatrice-tokens.xml` | Base de datos de fichas de Cockatrice (solo se usan las fichas que Scryfall no tiene), renovada cada semana | `sources/cockatrice.rs` | Sí. |
| `pasar/<uuid>/deck.tapdeck` | El paquete que se envía o se recibe mientras dura un intercambio ([Pasar decks](Pasar-decks)); la carpeta se borra al acabar o cancelar, y lo que quede se limpia al abrir «Recibir» o al empezar un envío | `transfer/mod.rs` (`TempFolder`) | Sí. |
| `fichero/` | En Android, copias de los ficheros `content://` que elige la persona (una importación se lee de una copia porque un ZIP necesita `Seek`) y los temporales que se escriben antes de copiar o compartir; una copia se borra al soltarla y lo que tenga más de 24 h se barre | `file_access.rs` | Sí. |
| `actualizacion/` | En Android, el APK que bajó el actualizador antes de entregarlo al instalador del sistema; se borra cuando la app está al día | `updater.rs` | Sí. |
| `iconos/` (`colecciones.json`, `<prefijo>.json`) | El catálogo de Iconify del selector de iconos (la lista de colecciones y los nombres de cada una), renovado a los 7 días | `icons.rs` | Sí (se vuelve a bajar al abrir el selector). |
| `mtgjson/nombres.sqlite` | Nombres de cartas sin conexión en otros idiomas (opcional), construidos a partir de MTGJSON | `sources/mtgjson.rs` | Sí (una acción de Ajustes también lo elimina). |
| `perfiles/<nombre>/` (+ `webview/`) | La caché de una instancia de debug (`TAPETE_PERFIL`), con su propia carpeta de datos de la vista web para que las instancias no compartan `localStorage` | `net/profile.rs`, `lib.rs` (`create_window`) | Sí. |

### Otras ubicaciones

- Fichero de registro `tapete.log` en el `app_log_dir` de Tauri (`logging.rs`): ahí se registra cada petición de red, para poder comprobar que abrir un mazo guardado no descarga nada.
- La geometría de la ventana la guarda `tauri-plugin-window-state` (registrado en `lib.rs`, con el indicador de visibilidad excluido). **Deducido:** escribe en el directorio de configuración de la app; no se lee en este repo.
- La gestión del paquete descargado por el actualizador y de su firma se describe en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

## Pasar decks

De un intercambio no se guarda nada aparte de los decks que crea y su linaje (`deck_lineage`). El código, su secreto y el anuncio en la red local viven en memoria 15 minutos; el paquete en tránsito está en `app_cache_dir/pasar/`. La clave de iroh que usa es la de la instalación (`identity/key`), la misma que en el juego en línea.

## Juego en línea

- `app_settings`: `net.nickname` (apodo) y `net.avatar` (la huella de un blob, protegida con una fila de `blob_refs` de tipo `net`/`avatar`). El aspecto de los dados es `table.dice` (su imagen, `table`/`dice`).
- El servidor de amigos guarda claves públicas, amistades y mensajes cifrados hasta que se confirman; las conversaciones descifradas solo viven en esta base de datos (`friend_messages`, `friend_keys`, creadas por la migración 0010 y renombradas por la 0013). Ver [Amigos y mensajes](Amigos-y-mensajes).

## Modos de fallo

| Situación | Resultado |
|---|---|
| Guardar un mazo cuya carta referencia una imagen que no está en `blobs` | `InvalidInput` (`reason = blob_missing`, `blob = <hash>`); el estado del autoguardado pasa a `"error"`. |
| Dos cartas con el mismo id en un mazo | `InvalidInput` (`reason = duplicate_card_id`). |
| Bytes de imagen no admitidos o corruptos | `Unsupported` / `Image` (`reason = corrupt`). |
| Imagen de más de 12000 px por lado | `Image` (`reason = too_large`). |
| `blob_gc` mientras corre un trabajo o hay una partida abierta | `Busy`. |
| `optimize_start` mientras corre un trabajo o hay una partida abierta | `Busy`; no cambia nada. |
| JSON guardado que ya no se deserializa | `Db` (con `detail`). |
| Mutex de la base de datos envenenado | `Internal`. |

Los códigos de error se definen en `src-tauri/src/error.rs`; véase [IPC y manejo de errores](IPC-y-manejo-de-errores).

## Por dónde empezar para ampliarlo

- Columna persistida nueva: añade el siguiente `00NN_*.sql`, añádelo a `MIGRATIONS` y no edites nunca los ficheros antiguos. Recuerda que el valor por defecto de `ALTER TABLE ... ADD COLUMN` debe valer para las filas existentes.
- Datos nuevos que referencian una imagen: guarda su hash en un lugar protegido (véase la lista de la recolección) y añádelo a `deck_refs` / `CardDesign::blobs()`.
- Recurso descargado nuevo: elige `app_data_dir` si las funciones dependen de que siga ahí, `app_cache_dir` si se puede recrear por completo; escribe con `write_atomic`.

## Véase también

- [Modelo del mazo](Modelo-del-mazo)
- [Formato del paquete de mazo](Formato-del-paquete-de-mazo)
- [Biblioteca de mazos](Biblioteca-de-mazos)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Arquitectura](Arquitectura)
- [Stores de estado](Stores-de-estado)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)
- [Temas y skins](Temas-y-skins)
- [Mesa de juego](Mesa-de-juego)
- [Juego en línea](Juego-en-línea)
- [Amigos y mensajes](Amigos-y-mensajes)
- [Pasar decks](Pasar-decks)
- [Móvil](Móvil)
- [Identificar por foto](Identificar-por-foto)
