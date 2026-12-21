# Capa de aplicación del diseñador

[English](Designer-App-Layer) · **Español**

La mitad del diseñador de cartas que vive en el lado de Tauri («Editor de cartas», la vista «Diseñar»): todo lo que necesita la red, el disco o la base de datos alrededor del motor puro `tapete_core::design`. Construye borradores a partir de Scryfall, es dueña de las letras, los packs y los símbolos instalados, registra los diseños para la vista previa en vivo, pinta las miniaturas del mazo, exporta PNG y alimenta la exportación a PDF con las cartas diseñadas.

El motor de renderizado puro (modelos, diseño efectivo, maquetación, texto, pintado) está documentado en [Motor del diseñador](Motor-del-diseñador) y [Composición del diseñador](Composición-del-diseñador); el formato de los packs de marcos, en [Packs de marcos](Packs-de-marcos). El lado de React está en [Interfaz del diseñador](Interfaz-del-diseñador). Hay una visión general en [Visión general del diseñador](Visión-general-del-diseñador).

## Límites

| Capa | Dónde vive | Qué conoce |
|---|---|---|
| Motor (puro) | `src-tauri/crates/tapete-core/src/design/` | `CardDesign`, `Collection`, `EffectiveDesign`, `render`, `render_overlay`; sin Tauri, sin red, sin base de datos |
| Capa de aplicación (esta página) | `src-tauri/src/design/*.rs`, `src-tauri/src/commands/design.rs` | Scryfall, almacén de blobs, SQLite (`presets`, `blob_refs`), recursos en disco, `tapimg://` |
| Protocolo | `src-tauri/src/protocol.rs` | Rutas `/d/`, `/c/`, `/b/`, `/x/` que llaman a `design::preview` |
| Pantalla | `src/features/design/` | Solo habla con Rust a través de `call()` en `src/lib/ipc.ts` |

`src-tauri/src/design/mod.rs` declara: `art`, `draft`, `downloadable_packs`, `language`, `cjk_fonts`, `free_fonts`, `batch`, `original`, `paint`, `png`, `clipboard`, `resources`, `translation`, `preview`. Los módulos de recursos descargables (`downloadable_packs`, `cjk_fonts`, `free_fonts`, `original`) se resumen más abajo; el formato de pack que instalan está en [Packs de marcos](Packs-de-marcos).

| Fichero | Responsabilidad |
|---|---|
| `design/draft.rs` | Carta de Scryfall (+ impresión en español, + la impresión en el idioma de diseño del deck) a `CardData`, y de ahí a un `DesignDraft` |
| `design/language.rs` | «Completar un idioma de diseño»: baja el idioma que falta en cada carta diseñada del deck, como trabajo cancelable |
| `design/cjk_fonts.rs` | Baja bajo demanda las letras de japonés, coreano y chino (Noto Sans JP/KR/SC/TC) |
| `design/resources.rs` | `DesignResources`: símbolos, letras y packs en disco; un `Engine` por hilo; la caché de imágenes decodificadas |
| `design/paint.rs` | Diseño efectivo, hash de renderizado (`fingerprint_of`), `paint`/`paint_layer`, `DeckDesigns` para el PDF |
| `design/preview.rs` | Registro de la vista previa en vivo, lógica de `design_save`/rerender/renumber, capa superpuesta, ilustración reducida |
| `design/art.rs` | Las cuatro fuentes de ilustración (subida/blob, portapapeles, `art_crop` de Scryfall, recorte de una carta terminada); en las cartas de dos mitades, la mitad pedida del `art_crop` doble de Scryfall (`seam_of`) |
| `design/batch.rs` | «Diseñar todo el mazo»: borradores en bloque como trabajo cancelable |
| `design/png.rs` | Exportar las cartas diseñadas como ficheros PNG |
| `design/translation.rs` | «Traducción sugerida» experimental a cualquier idioma con cartas impresas, buscando frases oficiales idénticas |
| `design/clipboard.rs` | Lee una imagen del portapapeles del sistema (GTK en Linux, `arboard` en el resto) |
| `commands/design.rs` | La capa fina de comandos de Tauri sobre todo lo anterior |

## Comandos

Todos están registrados en `src-tauri/src/lib.rs` y tipados en `src/lib/ipc.ts`. Los errores son `AppError { code, params }` (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)).

### Borradores, colecciones, guardado

| Comando | Para qué sirve |
|---|---|
| `design_draft(card, used, collection, lang?)` | Construye un `DesignDraft` para una carta del mazo; `lang` (de fábrica, español) es el idioma de diseño del deck, cuya impresión también se baja (`draft::full_data`) y cuyos textos se rellenan (`draft::fill_texts`). Una carta propia vinculada a una ficha que Scryfall no tiene (`draft::external_ref`, una ficha de Cockatrice) saca su instantánea del catálogo de Cockatrice (`draft::cockatrice_data`: nombre, tipo con «Token», texto y F/R en inglés; el español y los demás idiomas, marcados como sin texto oficial; `scryfall_id` vacío y `CardData.external` puesto). Falla con `InvalidInput { reason: "unlinked" }` si la carta no tiene ninguna de las dos (`draft::linked_scryfall_id`). `used` = números de pie que ya hay en el mazo, para poder elegir el siguiente libre. |
| `collection_list` / `collection_save` / `collection_delete` | CRUD de colecciones, guardadas en `presets` (`kind = 'collection'`) por `src-tauri/src/store/collections.rs`. |
| `design_save(card, design, lang)` | Pinta la(s) miniatura(s), las guarda en el almacén de blobs y devuelve la nueva `DeckCard`. **No** escribe el mazo; lo aplica la pantalla. |
| `design_remove(card)` | Restaura la carta desde `design.before`. Está registrado, pero la pantalla usa ahora su propio `removeDesign` en `src/features/design/groups.ts` (misma lógica), así que la interfaz no usa este comando. |
| `design_rerender(cards, lang)` | Vuelve a pintar las miniaturas cuyo `thumb_key` ya no coincide con el hash de renderizado actual; devuelve solo las cartas que cambian. |
| `design_renumber(cards, lang)` | Renumera los números de pie según el orden del mazo; devuelve solo las cartas que cambian (ya con la miniatura rehecha). |
| `design_drafts_for_deck(...)` | Trabajo: borradores de todas las cartas sin diseñar (véase [Borradores en bloque](#borradores-en-bloque-diseñar-el-deck)). Devuelve un `job_id`. |
| `design_complete_lang(cards, lang)` | Trabajo: completa el idioma de diseño `lang` en las cartas diseñadas (véase [Completar un idioma de diseño](#completar-un-idioma-de-diseño-languagers)). Devuelve un `job_id`. |
| `design_export_png(...)` | Trabajo: exportación a PNG. Devuelve un `job_id`. |

### Vista previa, estructura y avisos

| Comando | Para qué sirve |
|---|---|
| `design_register(design, face, lang)` | Registra el diseño que se está editando; devuelve el hash de renderizado que se usa en `tapimg://…/d/<hash>/<width>`. |
| `design_overlay(design, face, lang, width)` | La carta **sin** su ilustración más el hueco de la ilustración (`LayerInfo`), o `None`. Rechaza con `InvalidInput` los anchos que no estén en `protocol::WIDTHS`. |
| `design_fit_report(design, lang)` | Lista de `DesignWarning` (el texto no cabe, faltan símbolos o letras, colección perdida, ...). |
| `design_structure(design, face, lang)` | `tapete_core::design::layout_engine::summary`: tipo de maquetación y cómo se reparte el texto (habilidades, capítulos, niveles). Síncrono y puro. |
| `design_suggest_translation(design, face, lang)` | `translation::suggest` para una cara, al idioma `lang`. Se rechaza con `InvalidInput { reason: "language" }` en inglés y en los idiomas sin cartas impresas (`DesignLang::has_printed_cards()` falso: rumano, polaco, neerlandés y ucraniano), donde no hay nada con lo que comparar. |

### Recursos

| Comando | Para qué sirve |
|---|---|
| `fonts_list`, `font_import(path)`, `font_remove(id)` | Letras del usuario (`.ttf`/`.otf`), identificadas por el SHA-256 del fichero. |
| `packs_list`, `pack_import(path)`, `pack_remove(id)` | Packs de marcos desde una carpeta o un `.zip`. |
| `fonts_free_list`, `font_free_download(id)` | El catálogo OFL de `src-tauri/assets/free-fonts.json` (`design/free_fonts.rs`). |
| `original_info`, `original_download` | Marcos «Original» (capas de Card Conjurer), descargados bajo demanda; el progreso va por el evento `original://progress` (`design/original.rs`). |
| `packs_downloadable_list`, `pack_downloadable_download(id)`, `pack_extra_use(id, path)` | Packs del repositorio de packs (Balatro), manifiesto `src-tauri/assets/downloadable-packs.json`; el progreso va por `packs://progress` (`design/downloadable_packs.rs`). `pack_extra_use` copia un extra (reverso, ficha, carta terminada) al almacén de blobs y devuelve una `FaceImage`. |
| `packs_missing(deck_id)` | Los packs conocidos (Original, los del manifiesto) que pide el deck guardado y no están instalados, como `MissingPack`; la pantalla avisa con un botón para descargarlos (`downloadable_packs::missing`). Ver [Packs de marcos](Packs-de-marcos). |
| `symbols_status(refresh)` | Se asegura de que los símbolos de maná de Scryfall estén presentes (los descarga si faltan, si tienen más de 30 días o si `refresh`) y devuelve `SymbolsInfo { loaded, date }`. |

### Ilustración

| Comando | Fuente (`ArtSource`) |
|---|---|
| `art_from_blob(blob)` | `Upload`: un fichero ya importado con `blob_import_files` (la pantalla importa primero el fichero elegido). |
| `art_from_clipboard` | `Upload`: imagen del portapapeles del sistema, leída por Rust porque WebKitGTK rechaza `navigator.clipboard.read()`; `None` si el portapapeles no tiene imagen. |
| `art_from_scryfall(scryfallId, face)` | `ScryfallArtCrop { url }`: el `art_crop` de la cara, con la de la carta entera como alternativa y después la cara 0; `NotFound { reason: "no_art" }` si no hay ninguna. En una carta de dos mitades (`layout: "split"` de Scryfall: partidas, Fusionar, Habitaciones, Secuelas) cuya cara no tiene `art_crop` propio, la imagen de la carta trae las dos ilustraciones una al lado de la otra, así que `design::art::from_scryfall` recorta la mitad pedida (`face` 0 o 1) con `imaging::halves::half` y la guarda como blob PNG; el origen sigue siendo `ScryfallArtCrop { url }`. `seam_of` elige la costura: `AFTERMATH_SEAM` en las Secuelas (palabra clave `Aftermath`, o una cara cuyo texto Oracle empieza por «Aftermath»), `SPLIT_SEAM` en las demás; véase [Imagen y PDF](Imagen-y-PDF). Las flip, las aventuras y Preparar no son `split`, así que cada cara recibe la imagen entera. Test en vivo ignorado `halves_live` (Fire // Ice, Dusk // Dawn, Akki Lavarunner). |
| `art_from_card(blob, x, y, w, h)` | `CardCrop { blob }`: recorta un rectángulo en fracciones de una imagen de carta terminada; los recortes de menos de 8 px por lado fallan con `InvalidInput { reason: "empty_crop" }`. |

Toda `ArtRef` empieza con `ArtFraming::default()` (zoom 1, desplazamientos 0, rotación 0). La imagen nueva va al almacén de blobs con `ImageOrigin::Upload`.

### El trabajo pesado fuera del runtime asíncrono

`commands/design.rs` → `on_thread(app, f)` ejecuta closures en `spawn_blocking` con el `AppState`, porque los renderizados consumen mucha CPU. Los comandos del camino de la vista previa (`design_register`, `design_overlay`, `design_fit_report`, `design_save`, `design_rerender`, `design_renumber`, el paso de decodificación de `art_from_clipboard`, `art_from_card`) pasan por ahí. Los que dependen de la red (`design_draft`, `art_from_scryfall`, `design_suggest_translation`) son `async` simples.

## Borradores (`draft.rs`)

```mermaid
flowchart LR
  A["design_draft"] --> B["full_card (caché o Scryfall)"]
  B --> C["spanish_printing"]
  B --> D["melded (solo meld)"]
  C --> E["data_of -> CardData"]
  D --> F["with_melded"]
  E --> F
  F --> L["printing(lang) + add_language (solo otros idiomas)"]
  L --> G["assemble_draft -> DesignDraft"]
  G --> T["fill_texts(lang)"]
```

- `full_card(db, api, id)` lee la caché de Scryfall y solo la usa si `ScryCard::complete_for_design()`; si no, vuelve a pedir la carta y la vuelve a cachear (las entradas antiguas de la caché no tenían campos como `full_art`).
- `printing(db, api, card, lang)` devuelve la impresión en `lang` que se usa como fuente del texto oficial de ese idioma; `spanish_printing` es la misma llamada en español (se mantiene porque los datos en español se bajan siempre, como antes de haber más idiomas). Devuelve `None` sin buscar en inglés (el Oracle ya es el texto inglés) y en los cuatro idiomas sin cartas impresas. Orden en el código (`find_printing`): la propia carta si su `lang` ya es ese código; si no, **la impresión más reciente** encontrada con `oracleid:<id> lang:<código>` que tenga texto impreso (la redacción actual, que corrige plantillas antiguas); si no, el mismo set + número de coleccionista (caché, luego `card_lang`). Si no hay ninguna, el borrador recurre al texto Oracle. Si esa impresión trae el nombre en inglés con las reglas traducidas (Growing Rites of Itlimoc en LCI), `borrow_printed_names` toma el nombre de otra impresión de la misma búsqueda, porque las reglas usan el traducido. Algunas impresiones españolas traen el texto impreso pero no `printed_type_line` (Scryfall la deja vacía, p. ej. las de Final Fantasy Commander); `complete_type_line` rellena entonces cada línea que falta con la de otra carta del mismo idioma cuyo `type_line` en inglés sea idéntico (`translation::translate_type_line`), para que una tierra no salga como «Land». Sin red, o sin ninguna carta así, la línea sale de `tapete_core::design::draft::translated_type_line(en, lang)`: el español usa `spanish_type_line` (un único tipo de carta con Basic/Legendary y subtipos conocidos) y los demás idiomas, las tablas de frases enteras de `tapete_core::design::language_types` (véase [Motor del diseñador](Motor-del-diseñador)); las dos devuelven `None` cuando algo no se sabe (criaturas, fichas, tipos mezclados), y entonces se queda la línea en inglés. Los diseños guardados con la línea en inglés en un hueco traducido los reparan `fix_spanish_types` y `fix_types(card, lang)` cuando `preview::rerender` corre al abrir un deck. Pruebas: `printing_without_type_line_borrows_it_from_same_type`, `french_searches_french_printing_and_romanian_nothing`, `name_left_in_english_comes_from_another_printing`.
- `data_of(en, es, now)` construye `CardData`: una cara por cada entrada de `card_faces` para las maquetaciones de `has_separate_faces` (`split`, `flip`, `transform`, `modal_dfc`, `adventure`, `meld`, `battle`, `double_faced_token`, `reversible_card`) cuando hay al menos dos caras; si no, una sola cara. La línea de tipo, las reglas y el nombre en español salen de los campos `printed_*` de la impresión en español; si falta el español, se recurre al texto en inglés. `textless_es` es verdadero cuando no hay impresión en español o no tiene texto impreso mientras que el Oracle sí tiene texto.
- `add_language(card_data, en, lang, printing)` añade un idioma más (nunca el español ni el inglés, que hace `data_of`) a un `CardData` existente: por cara, la línea de tipo impresa (o `translated_type_line`, o la inglesa), las reglas impresas (sin impresión el idioma no tiene reglas propias y `ByLang::get` cae al Oracle) y el nombre impreso (`FaceData::set_printed_name`); luego `CardData::set_textless(lang, …)` con la misma regla que `textless_es`. La cara fundida de un meld se queda en inglés. Solo se añade el idioma de diseño del deck, no los 15: cada idioma es una búsqueda más en Scryfall por carta.
- `full_data(db, api, en, lang)` es la instantánea completa que usan `design_draft` y los borradores en bloque: inglés, español, la carta fundida de un meld y, si `lang` es otro idioma, ese idioma.
- `fill_texts(design, lang)` da a un diseño los `FaceTexts` de un idioma nuevo (ni español ni inglés) en las caras que no los tienen: si se escribió un nombre temático en inglés o en español (distinto del oficial), se copia; si no, el nombre impreso en `lang`, o el inglés. El sabor se copia del inglés, o del español. Motivo: una carta temática renombrada conserva su nombre cuando el deck cambia de idioma; las reglas nunca se copian, así que salen de la impresión oficial.
- Trampas conocidas resueltas en `face_of`/`strip_mdfc_tab`: algunas impresiones ponen el nombre completo de la carta (`"Dusk // Dawn"`) en el `printed_name` de cada cara (se ignora); las impresiones MDFC en español añaden la pestaña de tipo de la otra cara a las reglas de cada cara (se elimina, porque el motor pinta la pestaña él mismo).
- Meld: `melded` obtiene la parte `meld_result` y `with_melded` la añade como segunda cara y fija `CardData.meld_top` (si esta parte lleva la mitad de arriba; se decide comparando números de coleccionista como `15a`/`15b`).
- `assemble_draft(card, data, collection, used)` produce el `CardDesign` inicial:
  - `style`: `FullArt` para las cartas «Basic Land»; si no, el `default_style` de la colección; si no, `Borderless`. `pack_style` sale del `default_pack_style` de la colección salvo en las tierras básicas.
  - Una `FaceDesign` por cara con el nombre rellenado en español e inglés (el español usa `printed_name_es`); después `design_draft` llama a `fill_texts` para cualquier otro idioma de diseño.
  - `before` guarda una instantánea de `source/front/back/edits` de la carta del mazo para que «Quitar diseño» pueda restaurarla.
  - `footer.number` = `tapete_core::design::draft::next_number(used, is_token)` (`0001…`, fichas `T001…`).
  - `options.show_flavor = true`, `status = Draft`, `thumb_key = None`.
  - Se añade `DesignWarning::NoOfficialText` cuando `data.textless_es`.

### `draft::live_tests` (tests de red ignorados)

`#[cfg(test)] mod live_tests` contiene tests `#[ignore]` que necesitan red:

- `data_for_layouts` descarga una lista fija de ~28 cartas reales (Liliana of the Veil, Urza's Saga, Fire // Ice, Bonecrusher Giant, Valakut Awakening, Invasion of Zendikar, Bruna the Fading Light, planos, un vanguard, una mazmorra, un emblema, ...) y escribe su JSON de `CardData` en `src-tauri/crates/tapete-core/tests/goldens/layouts/data/`. Esos ficheros alimentan los tests dorados de maquetación del motor. Se ejecuta con `cargo test --lib draft::live_tests::data_for_layouts -- --ignored` desde `src-tauri/`.
- `progenitus_and_arcades_in_spanish` comprueba en vivo la búsqueda de impresiones en español; `llanowar_elves_in_german`, el nombre y la línea de tipo en alemán.

## Recursos (`resources.rs`)

`DesignResources` (guardado como `AppState.design`) se abre una sola vez desde `app_data_dir` con `DesignResources::open`, leyendo solo el disco (sin red).

Las carpetas tenían nombres en español hasta la 4.1; `data_folders::migrate` las mueve a estos nombres al arrancar, y mientras solo está la antigua es la que se usa.

| En disco (`app_data_dir`) | Contenido |
|---|---|
| `symbols/` | Un SVG por símbolo de Scryfall más `index.json` (`{ date, symbols: code -> file }`). Nombre de fichero = código saneado + 8 hex de su SHA-256. |
| `fonts/<sha256>.<ext>` | Letras importadas (`ttf`/`otf`), id = SHA-256 del contenido del fichero. |
| `frames/<id>/` | Una carpeta por cada pack importado o descargado (`pack.json`, capas SVG y PNG). |
| `cjk-fonts/<código>.ttf` | Letras de japonés, coreano y chino bajadas (`ja`, `ko`, `zhs`, `zht`), más `Noto-CJK-OFL.txt`. |

Internos:

- El estado es un `RwLock<ResourceState>` con los símbolos (`Arc<Symbols>` + un hash del contenido), los packs (`BTreeMap<String, Arc<Pack>>`) y las letras. El pack integrado (`"builtin"`) sale de `Pack::factory_default()` y no se puede quitar ni sobrescribir (`InvalidInput { reason: "pack_id" }`).
- `snapshot(pack)` devuelve una `ResourceSnapshot { symbols, pack, fingerprint, generation, cjk_fingerprints }`. Un id de pack desconocido recurre en silencio a `builtin` (avisar es responsabilidad de quien llama; el motor emite `DesignWarning::StyleNotInPack`/otros). Los símbolos propios del pack, si los hay, se superponen a los de Scryfall (`Symbols::with_custom`). `fingerprint` = `pack.fingerprint | symbols-hash | ids de letras separados por comas` y entra en el hash de renderizado, así que cambiar una letra, un pack o el conjunto de símbolos invalida todos los renderizados en caché. Las letras CJK **no** entran a propósito en `fingerprint`: `ResourceSnapshot::fingerprint_for(lang)` añade `|cjk:<hash>` solo en el idioma de esa letra, así que bajar la japonesa vuelve a pintar solo las cartas en japonés (que salían con cuadrados) y deja intactos el hash y el renderizado en caché de todas las demás.
- `generation` (un `AtomicU64`) se incrementa cada vez que cambian las letras. El `Engine` de texto/pintado se guarda en un `thread_local!` (`ENGINES`, una pequeña pila de motores por hilo); `with_engine` saca uno, descarta los de otra generación, construye uno nuevo si no queda ninguno (volviendo a cargar todas las letras del usuario y todas las letras CJK bajadas, `Fonts::load_cjk` con la `WritingSystem` del idioma) y lo devuelve a la pila tras el render. El motor sale de la celda mientras pinta porque el motor reescala con `fast_image_resize` sobre rayon: mientras un hilo del pool de la exportación espera ese reescalado, rayon puede darle otra carta del mismo trabajo, que vuelve a llamar a `with_engine` en el mismo hilo. Tener el `RefCell` prestado durante el render convertía eso en un pánico `RefCell already borrowed` que dejaba la exportación colgada; ahora el render de dentro usa un segundo motor, que se guarda para después. `read_cjk` carga `cjk-fonts/<código>.ttf` al arrancar; `save_cjk` escribe una nueva de forma atómica, la añade al estado e incrementa `generation`, para que el motor de cada hilo la recoja. Motivo: el motor mantiene un estado mutable de letras que no se puede compartir entre hilos a bajo coste.
- `ensure_symbols(api, force)`: se salta la descarga si el índice tiene menos de 30 días y no está vacío (`SYMBOLS_EXPIRY`); sin red registra un aviso y conserva lo que haya (nunca da error). Las escrituras son atómicas (`store::blobs::write_atomic`).
- `import_pack(path)` acepta una carpeta o un `.zip` (`read_zip` quita una única carpeta envolvente localizando `pack.json`; solo lee `.json`/`.svg` de hasta 8 MiB y `.png` de hasta 32 MiB por fichero, y se salta las rutas con `..`; pasarse de tamaño da `InvalidInput { reason: "pack_too_big" }`). El pack se valida antes con `Pack::load_with_images`; cualquier `PackError` se convierte en `InvalidInput { reason: "invalid_pack", ... }` con el detalle en los parámetros (`pack_error`). El id se sanea a `[A-Za-z0-9_-]`.
- `read_packs` vuelve a aplicar en cada carga la definición actual de los marcos «Original» (`original::refresh_definition`) para que las posiciones y capas coincidan con esta versión de la app aunque las imágenes las haya descargado una versión anterior. Ese pack se carga con `original::load` (aquí y en `reload_pack`): si aún no están en disco imágenes que pide la definición nueva, se queda con los estilos completos en vez de fallar, y `original::complete` (lanzado desde `setup`) baja el resto. Justo después, `downloadable_packs::complete` pone un pack descargable ya instalado (Balatro) en los ficheros del manifiesto de esta app. Ver [Packs de marcos](Packs-de-marcos).
- `remove_font` / `remove_pack` borran ficheros y luego actualizan el estado; las cartas que los usaban recurren a los recursos de la casa (y muestran un aviso).
- `StoreImages { db, blobs, cache }` implementa el trait `ImageSource` del motor: `hash de blob -> Arc<RgbaImage>` mediante `BlobStore::locate`, decodificando con `tapete_core::imaging::decode::decode`. `ImageCache` guarda las últimas 12 imágenes decodificadas (`MAX_CACHE`), con expulsión FIFO, porque las ilustraciones son grandes.

`PackInfo` (expuesto a la pantalla) lista `styles` y `pack_styles: Vec<PackStyle>` — los estilos propios del pack (los que no están en `tapete_core::design::pack::STOCK_STYLES`) con `id`, `names`, un estilo integrado `base` y `variants` (`PackVariant { id, names }`). `names` es el mapa código de idioma -> nombre del pack, tal cual; la pantalla elige el del idioma de la interfaz, luego el inglés y luego el id (`nameInLanguage` en `src/features/design/styles.ts`). `substitutes` asocia cada estilo integrado que le falta al pack con el estilo propio con el que se pinta (`Pack::substitute_for`). Véase [Packs de marcos](Packs-de-marcos).

## Pintado y hash de renderizado (`paint.rs`)

- `collections_by_id(state)` carga todas las colecciones una vez por trabajo; `effective_of(design, cols)` resuelve un diseño contra su colección (`tapete_core::design::effective::effective`). Una colección borrada da valores de fábrica y `collection_lost = true`.
- `fingerprint_of(state, e, face, lang)` = `effective::fingerprint(e, lang, face, inst.fingerprint_for(lang))`: SHA-256 del diseño efectivo serializado, el idioma, la cara, el hash de recursos y la versión del motor `ENGINE_VERSION`. Es la identidad de «cómo se ve este renderizado».
- `paint(...)` toma la `ResourceSnapshot`, construye `Resources { pack, symbols, images }` y llama al `render` del motor dentro de `with_engine`; cualquier error del motor se convierte en `ErrorCode::Image { detail }`. `paint_layer` hace lo mismo para `render_overlay`.
- `RenderTarget::Screen` da esquinas redondeadas transparentes (vista previa); `RenderTarget::Print` da esquinas rectas opacas (miniaturas, PDF, PNG). Un radio de esquina de carta propio (`FineTuning.card_radius`) se aplica a ambas salidas (`compose.rs`).

## Vista previa en vivo y URL `tapimg://` (`preview.rs` + `protocol.rs`)

Diseño: ningún byte de imagen cruza el IPC. La pantalla registra el diseño que se está editando, recibe un hash y pone un `<img src="tapimg://…/d/<hash>/<width>">`. WebKit cachea por URL y la respuesta del protocolo lleva `Cache-Control: max-age=31536000, immutable`, lo cual es seguro porque la URL contiene todo lo que cambia la imagen.

| Ruta | Manejador | Contenido |
|---|---|---|
| `/d/<fingerprint>/<width>` | `preview::image` | PNG del diseño registrado, `RenderTarget::Screen` |
| `/c/<fingerprint>/<width>` | `preview::layer_image` | PNG de la carta sin ilustración (capa superpuesta) |
| `/b/<blob>/<side>` | `preview::reduced_art` | Ilustración reducida a `side` px en su lado largo (`ART_SIDES = [1000, 2000]`) |
| `/x/<pack>/<n>` | `downloadable_packs::extra_by_index` | Una imagen extra de un pack descargable |
| `/r/…`, `/t/…`, `/f/…` | otros módulos | No forman parte del diseñador |

- Los anchos permitidos son `protocol::WIDTHS = [146, 244, 488, 672, 745, 1000]` (replicados en `WIDTHS` de `src/lib/image-url.ts`); cualquier otro es un 400. Los hashes se validan con `is_fingerprint` (64 caracteres hex). El frontend construye las URL con `designUrl`, `layerUrl`, `artUrl` en `src/lib/image-url.ts`.
- Cada petición toma un permiso de `AppState.renders` (un `Semaphore` de tokio) para que muchas peticiones `<img>` en paralelo no saturen la CPU, y luego renderiza en `spawn_blocking`.
- `PreviewRegistry` es un mapa FIFO `hash -> (EffectiveDesign, face, lang)` limitado a `MAX = 64` entradas. `register` lo guarda; `/d/` busca el hash. Un hash desconocido devuelve `NotFound` (HTTP 404). Por eso el registro es la razón de que una URL `tapimg://…/d/` solo funcione mientras el diseño esté registrado en este proceso.
- Caché en disco: `app_cache_dir/renders/d/<hash>-<width>.png`, `renders/c/…`, `renders/b/…`. Es una caché derivada y se puede borrar en cualquier momento (regla de arquitectura: la caché solo guarda derivados). No se invalida de forma explícita: entradas nuevas implican un hash nuevo.

```mermaid
sequenceDiagram
  participant UI as use-draft
  participant C as design_register
  participant V as PreviewRegistry (64 entradas)
  participant P as tapimg:// /d/
  participant R as paint + Engine
  UI->>C: design, face, lang (tan rápido como acaba la última llamada)
  C->>V: insert(fingerprint, (effective, face, lang))
  C-->>UI: fingerprint
  UI->>P: img src = /d/fingerprint/width
  P->>V: get(fingerprint)
  P->>R: render RenderTarget::Screen
  R-->>P: PNG (en caché bajo renders/d)
  P-->>UI: bytes
```

### Mover la ilustración sin esperar a Rust: `design_overlay` + `render_overlay`

Arrastrar la ilustración costaría, si no, un renderizado completo por cada movimiento del ratón. En su lugar:

1. `preview::layer(state, design, face, lang, width)` restablece el `ArtFraming` de **la cara que se mueve** (`face`) a su valor por defecto en el diseño efectivo antes de calcular el hash, así que la capa sigue valiendo mientras solo cambia ese encuadre. Las demás caras conservan el suyo: en una compuesta, la capa de una parte lleva pintada la ilustración de la otra, y restablecerlo hacía que la parte 1 volviera a su encuadre inicial mientras estaba elegida la parte 2.
2. Registra ese diseño en `PreviewRegistry` (para que `/c/<hash>/<w>` pueda pintarlo) y, si existen `renders/c/<hash>-<w>.png` y `renders/c/<hash>.json`, devuelve el `LayerInfo` en caché.
3. Si no, `paint_layer` llama al `render_overlay` del motor («la carta pintada una vez sin la ilustración de esa parte, más el sitio donde va la ilustración»; `render_overlay` en `src-tauri/crates/tapete-core/src/design/compose.rs`). Las compuestas y las grandes también tienen capa (la carta entera con la ventana de arte de esa parte transparente, véase [Composición del diseñador](Composición-del-diseñador)); devuelve `None` solo si la parte no tiene ilustración propia (la parte 2 de una flip o una aventura), en el dorso de un meld o cuando la cara no tiene ilustración. En los demás casos la app escribe el PNG y el JSON. La huella lleva la parte pedida, así que las dos partes de una partida nunca comparten capa en la caché.
4. `LayerInfo { fingerprint, art: [x, y, w, h], extension, background, radius: [rx, ry], face, rotation }` va en fracciones de la carta: el hueco de la ilustración tal como se ve en la carta, los radios de las esquinas y `rotation`, el giro de la ilustración dentro del hueco en grados (`90` en la mitad de abajo de una Secuela, `-90` en las mitades de una partida; `#[serde(default)]`, así que las capas guardadas antes se leen como `0`).

La composición en el frontend (véase [Interfaz del diseñador](Interfaz-del-diseñador)): una caja negra de esquinas redondeadas, la ilustración `<img src=/b/<blob>/<1000|2000>>` colocada en el hueco con CSS usando las mismas cuentas que el `paint_art` del motor (`artGeometry` en `src/features/design/framing.ts`), y encima el `<img src=/c/<hash>/<w>>` de la capa. Cuando se deja de arrastrar, el renderizado exacto de Rust lo sustituye.

## Avisos (`design_fit_report`)

`preview::notices` pinta cada cara (`0..faces.len()`) con `RenderTarget::Print` a 300 de ancho y fusiona los `warnings` de cada renderizado sin duplicados, añadiendo `DesignWarning::CollectionLost` si la colección se borró. Renderiza sin caché, y por eso la pantalla lo retrasa 400 ms.

## Guardar, rehacer miniaturas y renumerar (`preview.rs`)

`apply(state, card, design, lang)`:

1. Resuelve el diseño efectivo; `key = fingerprint_of(.., face 0, ..)`.
2. Pinta la cara 0 a `THUMBNAIL_WIDTH = 1000` px con `RenderTarget::Print`, la codifica en JPEG con calidad 92 y la guarda con `ImageOrigin::Designed`.
3. Si la maquetación imprime dos caras (`d.faces.len() >= 2 && layout_engine(&d.card).0.printed_faces() == 2`), pinta también la cara 1 y pone `back = BackSpec::Dfc { image }`. Si no, conserva `d.before.back`, salvo que un antiguo reverso DFC de Scryfall pasa a `BackSpec::DeckDefault`.
4. Devuelve un clon de la carta con `source = CardSource::Custom { scryfall_id: Some(..), external: None }` (en el diseño de una carta de otra fuente, `CardData.external` con `scryfall_id` vacío, `Custom { scryfall_id: None, external }`, para que siga vinculada a su ficha), `front = miniatura`, `edits = default`, `meta.is_dfc` actualizado y `design = Some(design con thumb_key = clave)`.

El mazo en sí no se escribe: la pantalla cambia la carta con un único `setCards` para que el deshacer funcione.

- Consecuencia: una carta diseñada se comporta en el mazo como una carta propia cuya imagen es la miniatura de 1000 px. La maquetación, las estadísticas y la vista previa no necesitan ningún caso especial; solo el PDF vuelve a pintar desde el diseño.
- `thumb_key` guarda el hash que produjo la miniatura. `rerender` lo compara con el hash actual (así, un cambio de colección, letra, pack, conjunto de símbolos o versión del motor provoca rehacer la miniatura) y solo vuelve a aplicar las que no coinciden. La pantalla llama a `rebuildThumbnails()` al abrir un mazo y al cerrar los diálogos de colecciones y recursos.
- `renumber` recorre el mazo en orden, se salta los diseños con `footer.number_manual`, asigna `0001…` a las cartas y `T001…` a las fichas (`CardData::is_token`), y da el mismo número a las copias (misma `CardData::key()`: el id de Scryfall o `cockatrice:<id>`). Solo vuelve a aplicar las cartas cuyo número cambia.
- `remove(card)` restaura `source/front/back/edits` desde `design.before`. `with_status` (pone `Ready`/`Draft`) existe pero no tiene llamadas.

## Borradores en bloque: «Diseñar el deck»

`design_drafts_for_deck(cards, used, collection, lang)` reserva un trabajo (`state.jobs.register()` → `(job_id, cancelled)`), lanza una tarea asíncrona que mantiene el guard `state.start_job()` (marca que hay un trabajo largo en marcha, lo que bloquea p. ej. `blob_gc` con `Busy`) y devuelve el `job_id`. Después `batch::make_drafts`, en el orden del mazo:

- Se detiene con `Cancelled` si la bandera está activa (`job_cancel`).
- Para cada carta sin diseño y con id de Scryfall: construye el borrador con `draft_for` (la misma tubería que `design_draft` más la ilustración `art_crop` de Scryfall pedida para cada índice de cara: las mitades de partidas, Fusionar, Habitaciones y Secuelas se quedan cada una con su trozo, y las caras de flip y aventura reciben la misma imagen porque Scryfall solo tiene una; en los meld, la segunda cara no tiene ilustración propia), lo aplica con `preview::apply` en `spawn_blocking` y emite `design://progress` (`DesignProgressEvent { jobId, done, total, card?, failed }`).
- Las copias de la misma carta de Scryfall reutilizan el primer borrador (mapa `finished`) para compartir diseño y número; `used` crece con cada número nuevo.
- Los errores `Network` y `RateLimited` abortan todo el trabajo; los demás errores por carta se registran, se notifican como `failed: true` y el trabajo continúa.
- Al final se emite `design://done` (`DesignDoneEvent { jobId, error? }`).

El diálogo `src/features/design/batch-dialog.tsx` recoge todas las `card` y las aplica en un único `setCards` (incluso si se cancela), de modo que un solo deshacer las quita todas. `src/lib/jobs.ts` → `runJob` escucha antes de lanzar para que los trabajos cortos no pierdan su evento final.

## Completar un idioma de diseño (`language.rs`)

Un diseño guarda siempre el español y el inglés, y además solo los idiomas en los que se ha enseñado (`ByLang.others`, véase [Motor del diseñador](Motor-del-diseñador)). Cuando el idioma de diseño del deck pasa a un tercer idioma, las cartas ya diseñadas no tienen ni los datos oficiales de ese idioma ni sus textos, así que `design_complete_lang(cards, lang)` los rellena como trabajo (el mismo patrón `jobs.register()` + `state.start_job()` que los borradores en bloque):

1. Si el idioma necesita una letra que se baja aparte (`cjk_fonts::needs`: `ja`, `ko`, `zhs`, `zht`), `cjk_fonts::download` va **primero**, para que las miniaturas que se pintan después no salgan con cuadrados. En español e inglés no se hace nada más.
2. Solo se tratan los diseños para los que `language::lacks_language(design, lang)` es cierto: `!card.has_language(lang)` (sin datos de impresión y sin saber que no la hay) o alguna cara sin `texts` en ese idioma.
3. `complete`: si faltan los datos, `draft::full_card` + `draft::printing(lang)` + `draft::add_language`; luego `draft::fill_texts`. El resultado se aplica con `preview::apply` (miniatura nueva en ese idioma) en `spawn_blocking`.
4. Las copias que comparten diseño (el mismo JSON) se completan una vez (`finished`).
5. Cada carta se emite por `designlang://progress` (`DesignProgressEvent`, la misma forma que en los borradores en bloque); el final, por `designlang://done` (`DesignDoneEvent`). Los errores `Network` y `RateLimited` paran el trabajo (se puede volver a lanzar más tarde; mientras, las cartas se quedan con el inglés de respaldo y el aviso); los demás errores de una carta se registran y se informan como `failed: true`. `job_cancel` lo para con `Cancelled`.

En pantalla es `completeLanguage` en `src/features/design/renumber.ts` (tipo de trabajo `"language"` en `job-store`), que aplica las cartas devueltas sin historial, aunque se cancele. Lo llaman `setDesignLanguage` (los selectores de idioma de diseño) y el diálogo de PNG. Test: `missing_until_it_has_language_data_and_texts`.

## Letras de japonés, coreano y chino (`cjk_fonts.rs`)

Las letras de la casa cubren el latín y el cirílico, pero no el CJK. Noto Sans JP, KR, SC y TC (OFL) pesan entre unos 9,6 y 17,8 MB cada una, así que no van en el instalador: se bajan la primera vez que un deck elige uno de esos idiomas de diseño (o desde el aviso de que faltan letras, que vuelve a elegir el idioma).

- Catálogo `src-tauri/assets/cjk-fonts.json`: un commit fijo del repositorio `google/fonts`, la base `ofl/` y, por idioma, su familia, su ruta (`notosansjp/NotoSansJP[wght].ttf`…), su SHA-256 y su tamaño, más el fichero de licencia y su SHA-256. Solo la Sans: la Serif doblaría el tamaño.
- `download(state, lang)` no hace nada en un idioma sin entrada o cuya letra ya está en disco; si no, la baja de `raw.githubusercontent.com` (con los corchetes escapados en la URL), leyendo por partes con un tope de 32 MiB (`CAP`), y rechaza todo lo que no tenga el SHA-256 del catálogo (`Network { reason: "fingerprint" }`). La licencia va a `cjk-fonts/Noto-CJK-OFL.txt` y la letra a `cjk-fonts/<código>.ttf` mediante `DesignResources::save_cjk` (dentro de `app_data_dir`, véase [Almacenamiento y blobs](Almacenamiento-y-blobs)).
- El motor registra cada letra como respaldo de su escritura y su locale, así que el mismo ideograma sale con la forma japonesa o la china según el idioma de la carta (véase [Motor del diseñador](Motor-del-diseñador)). Sin la letra, el renderizado lleva `DesignWarning::MissingFonts { lang }`.
- Tests: `catalog_has_the_four_asian_languages`; test en vivo ignorado `downloads_japanese_font`.

## Exportación a PNG (`png.rs`)

`design_export_png(cards, folder, card_size, dpi, langs)` solo acepta 300, 600 o 900 ppp y un `langs` no vacío (`InvalidInput { reason: "png" }`); luego se ejecuta en `spawn_blocking` como un trabajo que emite `designpng://progress` y `designpng://done` (`files`, `error?`).

- `tasks` construye la lista de trabajo. Dos copias con el mismo diseño cuentan una vez: la clave es el JSON del diseño con `thumb_key`, `status` y `before` neutralizados. Hay una tarea por cada idioma y cada cara impresa (`printed_faces`).
- Tamaño: `compose::size_mm(&effective, card_size)` da milímetros; ancho en px = `mm / 25.4 * dpi`. Se pinta con `RenderTarget::Print` exactamente a la medida de corte y luego `seal::paint(&mut image, t.lang)` añade el sello de Tapete en el idioma de esa tarea antes de codificar ([El sello de las cartas](El-sello-de-las-cartas)). El sello se pinta sobre la imagen terminada, fuera del motor, así que no cambia la huella del diseño.
- Disposición en disco: una carpeta por idioma, con su código (`<folder>/es/`, `<folder>/en/`, `<folder>/fr/`…, `folder`); nombre de fichero `"<number> - <name>.png"` (`file_name_for` sustituye `" // "` por `" - "` y los caracteres no válidos del sistema operativo por `-`); las cartas de varias caras añaden ` (1)`, ` (2)`; las colisiones reciben ` ~2`, ` ~3`.
- El test `png_has_exact_size_and_is_deterministic` fija 744×1039 px a 300 ppp para 63×88 mm, reexportaciones idénticas byte a byte y un tercer idioma en su carpeta.
- Rust pinta los datos que tenga el diseño: un idioma que nunca se completó cae al inglés. Por eso el diálogo de PNG (`src/features/design/png-dialog.tsx`) lanza antes `completeLanguage` para cada idioma elegido que no sea el español ni el inglés, y solo después la exportación.

## Cómo pinta el PDF las cartas diseñadas

```mermaid
flowchart TD
  X["commands/export.rs run_export"] --> D["DeckDesigns::load(state, deck)"]
  D --> E["render_order(): RenderSpec por casilla"]
  E -->|"reference() devuelve DesignRef"| S["spec.design = Some; edits por defecto; edge None"]
  S --> R["render_design_for_pdf"]
  R --> P["paint(RenderTarget::Print, width = px de corte)"]
  P --> B["render_from_image: sangrado + codificación"]
```

- `DeckDesigns::load` calcula el diseño efectivo de cada carta diseñada (cargando las colecciones solo si alguna carta tiene diseño) y registra `deck.settings.design_lang`.
- `face_for_slot(card, slot)` dice qué cara va en una casilla: `Front` -> cara 0; `DfcFace`/`Back` -> cara 1 solo si la carta tiene `BackSpec::Dfc` y el diseño tiene dos caras; si no, `None` (el reverso por defecto del mazo no forma parte del diseño, y el reverso de un DFC con un diseño de una sola cara no se vuelve a pintar).
- `reference` produce un `DesignRef { fingerprint, face, lang }` para el `RenderSpec.design` de la casilla, de modo que los diseños/caras idénticos se deduplican mediante `RenderSpec::key()` y se renderizan una sola vez.
- `render_design_for_pdf` pinta al ancho de **corte** en píxeles para los ppp de exportación (`trim_px(spec.card, spec.target)`), y después `render_from_image` añade el sangrado y codifica. La miniatura del mazo no se usa para imprimir; el JPEG de 1000 px solo sirve para pantallas.
- Las cartas diseñadas se saltan los retoques del usuario y el oscurecimiento de bordes (`spec.edits = default`, `spec.edge = None`). Sin embargo, la vista previa del mazo pide la miniatura por `/r/…` con `card.edits` (`src/features/preview/slot-view.tsx`, `thumbnail_spec`), así que un retoque hecho con «Editar carta» ([Diálogo Editar carta](Diálogo-Editar-carta)) sobre una carta diseñada se ve en pantalla pero nunca llega al PDF.
- El idioma que se usa es el `settings.design_lang` del mazo (inglés en los decks nuevos, español en los guardados sin él; viaja en el `.tapdeck`). Lo escriben el selector «Idioma de las cartas diseñadas» del panel de exportación y el selector de idioma de la vista previa de Diseñar, los dos con `setDesignLanguage` (`src/features/design/renumber.ts`), que completa el idioma y rehace las miniaturas del deck.

Más sobre la tubería del PDF en [Imagen y PDF](Imagen-y-PDF) y [Exportación](Exportación).

## Traducción sugerida (`translation.rs`)

Experimental, nunca se aplica automáticamente. Para una cara sin impresión en el idioma pedido (cualquiera con cartas impresas; el código llega como `code`):

1. `sentences(text)` divide el texto Oracle por líneas en frases, cortando en un punto seguido de un espacio, fuera de paréntesis y comillas; un texto recordatorio entero entre paréntesis es una sola frase. El japonés y el chino acaban las frases en 「。」 (y usan paréntesis de ancho completo), así que ese carácter también cierra frase, y al volver a juntarlas en `ja`, `zhs` y `zht` se unen sin espacio.
2. El nombre de la carta (y su nombre corto de legendaria, de `tapete_core::design::draft::short_name`) se sustituye por `~` para que las búsquedas coincidan con otras cartas.
3. Para cada frase, `translate_sentence` busca en Scryfall `o:"<sentence without final period>" lang:<código> order:released` (30 resultados), se queda con las impresiones en ese idioma con texto impreso, de la más nueva a la más antigua, y `align` toma la frase del mismo índice en el texto impreso de esa carta. La alineación solo vale cuando los textos Oracle e impreso se dividen en el mismo número de frases.
4. Una lista simple de palabras clave («Vigilance, reach») que no encuentra nada se traduce palabra por palabra.
5. La línea de tipo se busca como `t:"<type>" lang:<código>`; el resultado debe tener una línea de tipo en inglés idéntica.
6. Salida `Suggestion { kind?, rules, sentences: [{ en, translated? }], translated, total }` (`SuggestedSentence.translated` es la frase en el idioma pedido); las frases sin traducir se quedan en inglés y la interfaz las marca. Las respuestas 4xx del analizador de consultas de Scryfall se tratan como «no encontrado» para esa frase.

Coste: una búsqueda por cada frase distinta (memoizada en `completed`), así que es lento. Tests: `sentences_split_outside_parens_and_quotes`, `keyword_lists`, `name_becomes_tilde`, `aligns_by_position`, `french_searches_in_french`, `japanese_ends_sentences_with_its_period` y un `twenty_cards_without_spanish` en vivo.

## Proteger las imágenes de la recolección de basura (`blob_refs`)

El almacén de blobs borra las imágenes huérfanas en `BlobStore::gc` (comando `blob_gc`, rechazado con `Busy` mientras corre un trabajo largo). Un blob es huérfano si tiene más de 24 h (`GRACE_MS`) y no lo referencia ningún `deck_cards.front_blob/back_blob`, ni `decks.default_back_blob`, ni el ajuste de reverso genérico, **ni ninguna fila de `blob_refs`**. Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

Los diseños referencian imágenes que no son ni el frente ni el reverso de una carta, así que la tabla `blob_refs (owner_kind, owner_id, blob)` (migración `src-tauri/src/store/migrations/0002_blob_refs.sql`) las registra:

| `owner_kind` | `owner_id` | Lo escribe | Blobs |
|---|---|---|---|
| `deck` | id del mazo | `store/decks.rs` en cada guardado del mazo (`deck_refs` -> `write_refs`) | `CardDesign::blobs()` de cada carta diseñada: la imagen de ilustración de cada cara, el blob de origen de una ilustración `CardCrop`, un emblema propio y las imágenes `before.front` / `before.back` |
| `preset` | id de la colección | `store/collections.rs` `save` | el emblema de la colección |

Detalles e invariantes:

- El guardado del mazo rechaza el guardado entero con `InvalidInput { reason: "blob_missing", blob }` si algún blob referenciado no existe; el guardado de una colección hace lo mismo con su emblema.
- Las referencias se reescriben desde cero dentro de la transacción de guardado (`DELETE` y luego `INSERT OR IGNORE`), y se eliminan al borrar el mazo o la colección.
- `backfill_refs` rellena la tabla una sola vez a partir de los mazos ya guardados, controlado por la clave `blob_refs_v1` de `app_settings` (comprobar «¿está vacía la tabla?» sería incorrecto, porque un mazo sin diseños la deja vacía).
- El paquete `.tapdeck` incluye el mismo conjunto de blobs (`src-tauri/src/package.rs` usa `d.blobs()`); véase [Formato del paquete de mazo](Formato-del-paquete-de-mazo).
- La ilustración nueva tiene 24 h de gracia (se importa antes de guardar la carta), así que los borradores sobreviven un tiempo mientras se editan sin que un mazo los referencie.
- Las miniaturas del diseñador se guardan como blobs `front` normales de la carta, así que las referencias normales del mazo las protegen.

## Modos de fallo

| Situación | Resultado |
|---|---|
| Carta no vinculada (ni a Scryfall ni a otra fuente) | `InvalidInput { reason: "unlinked" }` desde `design_draft` |
| Sin red al construir un borrador | `Network`; el trabajo en bloque aborta, una carta suelta muestra un aviso de error |
| Hash de renderizado desconocido en `/d/` o `/c/` | `NotFound` -> HTTP 404 (el diseño fue expulsado del registro de 64 entradas o nunca se registró) |
| Ancho/lado fuera de las listas permitidas | `InvalidInput` (comando) o HTTP 400 (protocolo) |
| Error de renderizado del motor | `Image { detail }` |
| Pack no válido | `InvalidInput { reason: "invalid_pack" }` + parámetros con el detalle |
| Letra que no es `.ttf`/`.otf` o que no se puede leer | `Unsupported` |
| Faltan símbolos y no hay red | Sin error; el renderizado muestra `DesignWarning::MissingSymbols` |
| Idioma de diseño CJK sin su letra | El renderizado muestra `DesignWarning::MissingFonts { lang }` (cuadrados en vez de texto); volver a elegir el idioma la baja |
| Descarga de una letra CJK corrupta o demasiado grande | `Network { reason: "fingerprint" }` / `Network { reason: "size" }`; no se escribe nada |
| Sin red al completar un idioma de diseño | `Network`; el trabajo se para y las cartas se quedan con el inglés de respaldo y `DesignWarning::NoOfficialText` |
| Traducción sugerida al inglés o a un idioma sin cartas impresas | `InvalidInput { reason: "language" }` |
| El portapapeles no tiene imagen | `art_from_clipboard` devuelve `null` (la pantalla muestra un aviso informativo) |

## Tests que protegen esta capa

- `src-tauri/src/design/draft.rs`: `spanish_dusk_dawn_gives_two_aftermath_faces`, `missing_spanish_printing_warns`, `basic_land_goes_full_art`, `printing_without_type_line_borrows_it_from_same_type`, `french_searches_french_printing_and_romanian_nothing`.
- `src-tauri/src/design/language.rs`: `missing_until_it_has_language_data_and_texts`; `src-tauri/src/design/cjk_fonts.rs`: `catalog_has_the_four_asian_languages`.
- `src-tauri/src/design/preview.rs`: `preview_save_and_remove`, `layer_for_moving_the_art`, `deck_numbers_and_renumbering`.
- `src-tauri/src/design/paint.rs`: correspondencia casilla-cara, búsqueda del diseño efectivo, sensibilidad del hash (`fingerprint_changes_with_face_and_language`), `DeckDesigns`, `painting_a_face_gives_requested_width`.
- `src-tauri/src/design/png.rs`, `art.rs` (`paste_and_crop`; ignorado `halves_live`), `resources.rs` (`imported_fonts_and_packs`), `translation.rs`.
- `src-tauri/src/protocol.rs`: `good_route_parses`, `odd_routes_are_rejected` y otros.
- Los tests de `src-tauri/src/commands/export.rs` comprueban que las cartas diseñadas reciben un `DesignRef` por cara en el plan de exportación.
- `src-tauri/src/store/collections.rs`: renombrar conserva el id, y se rechazan el nombre vacío o el emblema inexistente.

Se ejecutan con `pnpm test:rust` (véase [Tests y CI](Tests-y-CI)).

## Por dónde empezar para ampliarlo

- Nueva fuente de ilustración: añade una función en `design/art.rs` que devuelva `ArtRef` con una variante nueva de `ArtSource` (en `tapete-core`), un comando en `commands/design.rs`, regístralo en `src-tauri/src/lib.rs`, añádelo a `src/lib/ipc.ts` y después un botón en `ArtTab` (`src/features/design/form.tsx`). Recuerda que `CardDesign::blobs()` debe listar cualquier blob nuevo para que quede protegido.
- Cualquier cosa que cambie el aspecto de una carta: tiene que formar parte del diseño efectivo o de `ResourceSnapshot.fingerprint`; si no, las cachés y `thumb_key` no se invalidarán.
- Nueva ruta de vista previa: añádela a `protocol::Route`, `parse_route` (valida hashes y tamaños) y `handle`.

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador), [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos)
- [Interfaz del diseñador](Interfaz-del-diseñador), [Diálogo Editar carta](Diálogo-Editar-carta)
- [Almacenamiento y blobs](Almacenamiento-y-blobs), [Capa de aplicación Rust](Capa-de-aplicación-Rust), [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Integración con Scryfall](Integración-con-Scryfall), [Imagen y PDF](Imagen-y-PDF), [Exportación](Exportación), [Vista previa en vivo](Vista-previa-en-vivo), [El sello de las cartas](El-sello-de-las-cartas)
