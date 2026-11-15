# Capa de aplicación del diseñador

[English](Designer-App-Layer) · **Español**

La mitad del diseñador de cartas que vive en el lado de Tauri («Editor de cartas», la vista «Diseñar»): todo lo que necesita la red, el disco o la base de datos alrededor del motor puro `proxy_core::diseno`. Construye borradores a partir de Scryfall, es dueña de las letras, los packs y los símbolos instalados, registra los diseños para la vista previa en vivo, pinta las miniaturas del mazo, exporta PNG y alimenta la exportación a PDF con las cartas diseñadas.

El motor de renderizado puro (modelos, diseño efectivo, maquetación, texto, pintado) está documentado en [Motor del diseñador](Motor-del-diseñador) y [Composición del diseñador](Composición-del-diseñador); el formato de los packs de marcos, en [Packs de marcos](Packs-de-marcos). El lado de React está en [Interfaz del diseñador](Interfaz-del-diseñador). Hay una visión general en [Visión general del diseñador](Visión-general-del-diseñador).

## Límites

| Capa | Dónde vive | Qué conoce |
|---|---|---|
| Motor (puro) | `src-tauri/crates/proxy-core/src/diseno/` | `CardDesign`, `Collection`, `DisenoEfectivo`, `render`, `render_capa`; sin Tauri, sin red, sin base de datos |
| Capa de aplicación (esta página) | `src-tauri/src/diseno/*.rs`, `src-tauri/src/commands/diseno.rs` | Scryfall, almacén de blobs, SQLite (`presets`, `blob_refs`), recursos en disco, `pbimg://` |
| Protocolo | `src-tauri/src/protocol.rs` | Rutas `/d/`, `/c/`, `/b/`, `/x/` que llaman a `diseno::vista` |
| Pantalla | `src/features/disenar/` | Solo habla con Rust a través de `call()` en `src/lib/ipc.ts` |

`src-tauri/src/diseno/mod.rs` declara: `arte`, `borrador`, `descargables`, `idioma`, `letras_cjk`, `letras_libres`, `lote`, `original`, `pintar`, `png`, `portapapeles`, `recursos`, `traduccion`, `vista`. Los módulos de recursos descargables (`descargables`, `letras_cjk`, `letras_libres`, `original`) se resumen más abajo; el formato de pack que instalan está en [Packs de marcos](Packs-de-marcos).

| Fichero | Responsabilidad |
|---|---|
| `diseno/borrador.rs` | Carta de Scryfall (+ impresión en español, + la impresión en el idioma de diseño del deck) a `CardData`, y de ahí a un `DesignDraft` |
| `diseno/idioma.rs` | «Completar un idioma de diseño»: baja el idioma que falta en cada carta diseñada del deck, como trabajo cancelable |
| `diseno/letras_cjk.rs` | Baja bajo demanda las letras de japonés, coreano y chino (Noto Sans JP/KR/SC/TC) |
| `diseno/recursos.rs` | `Recursos`: símbolos, letras y packs en disco; un `Motor` por hilo; la caché de imágenes decodificadas |
| `diseno/pintar.rs` | Diseño efectivo, hash de renderizado (`huella_de`), `pintar`/`pintar_capa`, `DisenosDelDeck` para el PDF |
| `diseno/vista.rs` | Registro de la vista previa en vivo, lógica de `design_save`/rerender/renumber, capa superpuesta, ilustración reducida |
| `diseno/arte.rs` | Las cuatro fuentes de ilustración (subida/blob, portapapeles, `art_crop` de Scryfall, recorte de una carta terminada); en las cartas de dos mitades, la mitad pedida del `art_crop` doble de Scryfall (`costura_de`) |
| `diseno/lote.rs` | «Diseñar todo el mazo»: borradores en bloque como trabajo cancelable |
| `diseno/png.rs` | Exportar las cartas diseñadas como ficheros PNG |
| `diseno/traduccion.rs` | «Traducción sugerida» experimental a cualquier idioma con cartas impresas, buscando frases oficiales idénticas |
| `diseno/portapapeles.rs` | Lee una imagen del portapapeles del sistema (GTK en Linux, `arboard` en el resto) |
| `commands/diseno.rs` | La capa fina de comandos de Tauri sobre todo lo anterior |

## Comandos

Todos están registrados en `src-tauri/src/lib.rs` y tipados en `src/lib/ipc.ts`. Los errores son `AppError { code, params }` (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)).

### Borradores, colecciones, guardado

| Comando | Para qué sirve |
|---|---|
| `design_draft(card, usados, collection, lang?)` | Construye un `DesignDraft` para una carta del mazo; `lang` (de fábrica, español) es el idioma de diseño del deck, cuya impresión también se baja (`borrador::datos_de`) y cuyos textos se rellenan (`borrador::poner_textos`). Una carta propia vinculada a una ficha que Scryfall no tiene (`borrador::ref_externa`, una ficha de Cockatrice) saca su instantánea del catálogo de Cockatrice (`borrador::datos_cockatrice`: nombre, tipo con «Token», texto y F/R en inglés; el español y los demás idiomas, marcados como sin texto oficial; `scryfall_id` vacío y `CardData.externa` puesto). Falla con `InvalidInput { motivo: "sin_vincular" }` si la carta no tiene ninguna de las dos (`borrador::id_scryfall`). `usados` = números de pie que ya hay en el mazo, para poder elegir el siguiente libre. |
| `collection_list` / `collection_save` / `collection_delete` | CRUD de colecciones, guardadas en `presets` (`kind = 'collection'`) por `src-tauri/src/store/colecciones.rs`. |
| `design_save(card, design, lang)` | Pinta la(s) miniatura(s), las guarda en el almacén de blobs y devuelve la nueva `DeckCard`. **No** escribe el mazo; lo aplica la pantalla. |
| `design_remove(card)` | Restaura la carta desde `design.before`. Está registrado, pero la pantalla usa ahora su propio `quitarDiseno` en `src/features/disenar/grupos.ts` (misma lógica), así que la interfaz no usa este comando. |
| `design_rerender(cards, lang)` | Vuelve a pintar las miniaturas cuyo `thumb_key` ya no coincide con el hash de renderizado actual; devuelve solo las cartas que cambian. |
| `design_renumber(cards, lang)` | Renumera los números de pie según el orden del mazo; devuelve solo las cartas que cambian (ya con la miniatura rehecha). |
| `design_drafts_for_deck(...)` | Trabajo: borradores de todas las cartas sin diseñar (véase [Borradores en bloque](#borradores-en-bloque-diseñar-el-deck)). Devuelve un `job_id`. |
| `design_complete_lang(cards, lang)` | Trabajo: completa el idioma de diseño `lang` en las cartas diseñadas (véase [Completar un idioma de diseño](#completar-un-idioma-de-diseño-idiomars)). Devuelve un `job_id`. |
| `design_export_png(...)` | Trabajo: exportación a PNG. Devuelve un `job_id`. |

### Vista previa, estructura y avisos

| Comando | Para qué sirve |
|---|---|
| `design_register(design, cara, lang)` | Registra el diseño que se está editando; devuelve el hash de renderizado que se usa en `pbimg://…/d/<hash>/<width>`. |
| `design_overlay(design, cara, lang, ancho)` | La carta **sin** su ilustración más el hueco de la ilustración (`CapaInfo`), o `None`. Rechaza con `InvalidInput` los anchos que no estén en `protocol::ANCHOS`. |
| `design_fit_report(design, lang)` | Lista de `Aviso` (el texto no cabe, faltan símbolos o letras, colección perdida, ...). |
| `design_structure(design, cara, lang)` | `proxy_core::diseno::maquetacion::resumen`: tipo de maquetación y cómo se reparte el texto (habilidades, capítulos, niveles). Síncrono y puro. |
| `design_suggest_translation(design, cara, lang)` | `traduccion::sugerir` para una cara, al idioma `lang`. Se rechaza con `InvalidInput { motivo: "idioma" }` en inglés y en los idiomas sin cartas impresas (`DesignLang::impresas()` falso: rumano, polaco, neerlandés y ucraniano), donde no hay nada con lo que comparar. |

### Recursos

| Comando | Para qué sirve |
|---|---|
| `fonts_list`, `font_import(path)`, `font_remove(id)` | Letras del usuario (`.ttf`/`.otf`), identificadas por el SHA-256 del fichero. |
| `packs_list`, `pack_import(path)`, `pack_remove(id)` | Packs de marcos desde una carpeta o un `.zip`. |
| `fonts_free_list`, `font_free_download(id)` | El catálogo OFL de `src-tauri/assets/letras-libres.json` (`diseno/letras_libres.rs`). |
| `original_info`, `original_download` | Marcos «Original» (capas de Card Conjurer), descargados bajo demanda; el progreso va por el evento `original://progress` (`diseno/original.rs`). |
| `packs_downloadable_list`, `pack_downloadable_download(id)`, `pack_extra_use(id, ruta)` | Packs del repositorio de packs (Balatro), manifiesto `src-tauri/assets/packs-descargables.json`; el progreso va por `packs://progress` (`diseno/descargables.rs`). `pack_extra_use` copia un extra (reverso, ficha, carta terminada) al almacén de blobs y devuelve una `FaceImage`. |
| `packs_missing(deck_id)` | Los packs conocidos (Original, los del manifiesto) que pide el deck guardado y no están instalados, como `PackFaltante`; la pantalla avisa con un botón para descargarlos (`descargables::faltan`). Ver [Packs de marcos](Packs-de-marcos). |
| `symbols_status(refresh)` | Se asegura de que los símbolos de maná de Scryfall estén presentes (los descarga si faltan, si tienen más de 30 días o si `refresh`) y devuelve `SimbolosInfo { cargados, fecha }`. |

### Ilustración

| Comando | Fuente (`ArtSource`) |
|---|---|
| `art_from_blob(blob)` | `Upload`: un fichero ya importado con `blob_import_files` (la pantalla importa primero el fichero elegido). |
| `art_from_clipboard` | `Upload`: imagen del portapapeles del sistema, leída por Rust porque WebKitGTK rechaza `navigator.clipboard.read()`; `None` si el portapapeles no tiene imagen. |
| `art_from_scryfall(scryfallId, cara)` | `ScryfallArtCrop { url }`: el `art_crop` de la cara, con la de la carta entera como alternativa y después la cara 0; `NotFound { motivo: "sin_arte" }` si no hay ninguna. En una carta de dos mitades (`layout: "split"` de Scryfall: partidas, Fusionar, Habitaciones, Secuelas) cuya cara no tiene `art_crop` propio, la imagen de la carta trae las dos ilustraciones una al lado de la otra, así que `diseno::arte::desde_scryfall` recorta la mitad pedida (`cara` 0 o 1) con `imaging::mitades::mitad` y la guarda como blob PNG; el origen sigue siendo `ScryfallArtCrop { url }`. `costura_de` elige la costura: `COSTURA_SECUELA` en las Secuelas (palabra clave `Aftermath`, o una cara cuyo texto Oracle empieza por «Aftermath»), `COSTURA_PARTIDA` en las demás; véase [Imagen y PDF](Imagen-y-PDF). Las flip, las aventuras y Preparar no son `split`, así que cada cara recibe la imagen entera. Test en vivo ignorado `mitades_en_vivo` (Fire // Ice, Dusk // Dawn, Akki Lavarunner). |
| `art_from_card(blob, x, y, w, h)` | `CardCrop { blob }`: recorta un rectángulo en fracciones de una imagen de carta terminada; los recortes de menos de 8 px por lado fallan con `InvalidInput { motivo: "recorte_vacio" }`. |

Toda `ArtRef` empieza con `ArtFraming::default()` (zoom 1, desplazamientos 0, rotación 0). La imagen nueva va al almacén de blobs con `ImageOrigin::Upload`.

### El trabajo pesado fuera del runtime asíncrono

`commands/diseno.rs` → `en_hilo(app, f)` ejecuta closures en `spawn_blocking` con el `AppState`, porque los renderizados consumen mucha CPU. Los comandos del camino de la vista previa (`design_register`, `design_overlay`, `design_fit_report`, `design_save`, `design_rerender`, `design_renumber`, el paso de decodificación de `art_from_clipboard`, `art_from_card`) pasan por ahí. Los que dependen de la red (`design_draft`, `art_from_scryfall`, `design_suggest_translation`) son `async` simples.

## Borradores (`borrador.rs`)

```mermaid
flowchart LR
  A["design_draft"] --> B["carta_completa (caché o Scryfall)"]
  B --> C["impresion_es"]
  B --> D["fundida (solo meld)"]
  C --> E["datos -> CardData"]
  D --> F["con_fundida"]
  E --> F
  F --> L["impresion(lang) + anadir_idioma (solo otros idiomas)"]
  L --> G["montar -> DesignDraft"]
  G --> T["poner_textos(lang)"]
```

- `carta_completa(db, api, id)` lee la caché de Scryfall y solo la usa si `ScryCard::completa_para_disenar()`; si no, vuelve a pedir la carta y la vuelve a cachear (las entradas antiguas de la caché no tenían campos como `full_art`).
- `impresion(db, api, card, lang)` devuelve la impresión en `lang` que se usa como fuente del texto oficial de ese idioma; `impresion_es` es la misma llamada en español (se mantiene porque los datos en español se bajan siempre, como antes de haber más idiomas). Devuelve `None` sin buscar en inglés (el Oracle ya es el texto inglés) y en los cuatro idiomas sin cartas impresas. Orden en el código (`buscar_impresion`): la propia carta si su `lang` ya es ese código; si no, **la impresión más reciente** encontrada con `oracleid:<id> lang:<código>` que tenga texto impreso (la redacción actual, que corrige plantillas antiguas); si no, el mismo set + número de coleccionista (caché, luego `card_lang`). Si no hay ninguna, el borrador recurre al texto Oracle. Algunas impresiones españolas traen el texto impreso pero no `printed_type_line` (Scryfall la deja vacía, p. ej. las de Final Fantasy Commander); `completar_tipo` rellena entonces cada línea que falta con la de otra carta del mismo idioma cuyo `type_line` en inglés sea idéntico (`traduccion::traducir_tipo`), para que una tierra no salga como «Land». Sin red, o sin ninguna carta así, la línea sale de `proxy_core::diseno::borrador::tipo_traducido(en, lang)`: el español usa `tipo_en_espanol` (un único tipo de carta con Basic/Legendary y subtipos conocidos) y los demás idiomas, las tablas de frases enteras de `proxy_core::diseno::tipos_idiomas` (véase [Motor del diseñador](Motor-del-diseñador)); las dos devuelven `None` cuando algo no se sabe (criaturas, fichas, tipos mezclados), y entonces se queda la línea en inglés. Los diseños guardados con la línea en inglés en un hueco traducido los reparan `arreglar_tipos_es` y `arreglar_tipos(card, lang)` cuando `vista::rehacer` corre al abrir un deck. Pruebas: `una_impresion_sin_linea_de_tipo_la_toma_de_otra_carta_con_el_mismo_tipo`, `en_frances_se_busca_la_impresion_francesa_y_en_rumano_nada`.
- `datos(en, es, ahora)` construye `CardData`: una cara por cada entrada de `card_faces` para las maquetaciones de `por_caras` (`split`, `flip`, `transform`, `modal_dfc`, `adventure`, `meld`, `battle`, `double_faced_token`, `reversible_card`) cuando hay al menos dos caras; si no, una sola cara. La línea de tipo, las reglas y el nombre en español salen de los campos `printed_*` de la impresión en español; si falta el español, se recurre al texto en inglés. `sin_texto_es` es verdadero cuando no hay impresión en español o no tiene texto impreso mientras que el Oracle sí tiene texto.
- `anadir_idioma(card_data, en, lang, impresion)` añade un idioma más (nunca el español ni el inglés, que hace `datos`) a un `CardData` existente: por cara, la línea de tipo impresa (o `tipo_traducido`, o la inglesa), las reglas impresas (sin impresión el idioma no tiene reglas propias y `ByLang::get` cae al Oracle) y el nombre impreso (`FaceData::poner_printed_name`); luego `CardData::poner_sin_texto(lang, …)` con la misma regla que `sin_texto_es`. La cara fundida de un meld se queda en inglés. Solo se añade el idioma de diseño del deck, no los 15: cada idioma es una búsqueda más en Scryfall por carta.
- `datos_de(db, api, en, lang)` es la instantánea completa que usan `design_draft` y los borradores en bloque: inglés, español, la carta fundida de un meld y, si `lang` es otro idioma, ese idioma.
- `poner_textos(design, lang)` da a un diseño los `FaceTexts` de un idioma nuevo (ni español ni inglés) en las caras que no los tienen: si se escribió un nombre temático en inglés o en español (distinto del oficial), se copia; si no, el nombre impreso en `lang`, o el inglés. El sabor se copia del inglés, o del español. Motivo: una carta temática renombrada conserva su nombre cuando el deck cambia de idioma; las reglas nunca se copian, así que salen de la impresión oficial.
- Trampas conocidas resueltas en `cara_de`/`sin_pestana_mdfc`: algunas impresiones ponen el nombre completo de la carta (`"Dusk // Dawn"`) en el `printed_name` de cada cara (se ignora); las impresiones MDFC en español añaden la pestaña de tipo de la otra cara a las reglas de cada cara (se elimina, porque el motor pinta la pestaña él mismo).
- Meld: `fundida` obtiene la parte `meld_result` y `con_fundida` la añade como segunda cara y fija `CardData.meld_arriba` (si esta parte lleva la mitad de arriba; se decide comparando números de coleccionista como `15a`/`15b`).
- `montar(card, datos, coleccion, usados)` produce el `CardDesign` inicial:
  - `style`: `FullArt` para las cartas «Basic Land»; si no, el `default_style` de la colección; si no, `Borderless`. `estilo_pack` sale del `estilo_pack_defecto` de la colección salvo en las tierras básicas.
  - Una `FaceDesign` por cara con el nombre rellenado en español e inglés (el español usa `printed_name_es`); después `design_draft` llama a `poner_textos` para cualquier otro idioma de diseño.
  - `before` guarda una instantánea de `source/front/back/edits` de la carta del mazo para que «Quitar diseño» pueda restaurarla.
  - `footer.number` = `proxy_core::diseno::borrador::siguiente_numero(usados, es_ficha)` (`0001…`, fichas `T001…`).
  - `options.show_flavor = true`, `status = Draft`, `thumb_key = None`.
  - Se añade `Aviso::SinTextoOficial` cuando `datos.sin_texto_es`.

### `borrador::en_vivo` (tests de red ignorados)

`#[cfg(test)] mod en_vivo` contiene tests `#[ignore]` que necesitan red:

- `datos_de_layouts` descarga una lista fija de ~28 cartas reales (Liliana of the Veil, Urza's Saga, Fire // Ice, Bonecrusher Giant, Valakut Awakening, Invasion of Zendikar, Bruna the Fading Light, planos, un vanguard, una mazmorra, un emblema, ...) y escribe su JSON de `CardData` en `src-tauri/crates/proxy-core/tests/dorados/layouts/datos/`. Esos ficheros alimentan los tests dorados de maquetación del motor. Se ejecuta con `cargo test --lib borrador::en_vivo::datos_de_layouts -- --ignored` desde `src-tauri/`.
- `progenitus_y_arcades_en_espanol` comprueba en vivo la búsqueda de impresiones en español; `llanowar_elves_en_aleman`, el nombre y la línea de tipo en alemán.

## Recursos (`recursos.rs`)

`Recursos` (guardado como `AppState.diseno`) se abre una sola vez desde `app_data_dir` con `Recursos::abrir`, leyendo solo el disco (sin red).

| En disco (`app_data_dir`) | Contenido |
|---|---|
| `simbolos/` | Un SVG por símbolo de Scryfall más `indice.json` (`{ fecha, simbolos: code -> file }`). Nombre de fichero = código saneado + 8 hex de su SHA-256. |
| `fuentes/<sha256>.<ext>` | Letras importadas (`ttf`/`otf`), id = SHA-256 del contenido del fichero. |
| `marcos/<id>/` | Una carpeta por cada pack importado o descargado (`pack.json`, capas SVG y PNG). |
| `letras-cjk/<código>.ttf` | Letras de japonés, coreano y chino bajadas (`ja`, `ko`, `zhs`, `zht`), más `Noto-CJK-OFL.txt`. |

Internos:

- El estado es un `RwLock<Estado>` con los símbolos (`Arc<Simbolos>` + un hash del contenido), los packs (`BTreeMap<String, Arc<Pack>>`) y las letras. El pack integrado (`"builtin"`) sale de `Pack::de_fabrica()` y no se puede quitar ni sobrescribir (`InvalidInput { motivo: "pack_id" }`).
- `instantanea(pack)` devuelve una `Instantanea { simbolos, pack, huella, generacion, huellas_cjk }`. Un id de pack desconocido recurre en silencio a `builtin` (avisar es responsabilidad de quien llama; el motor emite `Aviso::EstiloNoEnElPack`/otros). Los símbolos propios del pack, si los hay, se superponen a los de Scryfall (`Simbolos::con_propios`). `huella` = `pack.huella | symbols-hash | ids de letras separados por comas` y entra en el hash de renderizado, así que cambiar una letra, un pack o el conjunto de símbolos invalida todos los renderizados en caché. Las letras CJK **no** entran a propósito en `huella`: `Instantanea::huella_para(lang)` añade `|cjk:<hash>` solo en el idioma de esa letra, así que bajar la japonesa vuelve a pintar solo las cartas en japonés (que salían con cuadrados) y deja intactos el hash y el renderizado en caché de todas las demás.
- `generacion` (un `AtomicU64`) se incrementa cada vez que cambian las letras. El `Motor` de texto/pintado se guarda en un `thread_local!` (`MOTORES`, una pequeña pila de motores por hilo); `con_motor` saca uno, descarta los de otra generación, construye uno nuevo si no queda ninguno (volviendo a cargar todas las letras del usuario y todas las letras CJK bajadas, `Letras::cargar_cjk` con la `Escritura` del idioma) y lo devuelve a la pila tras el render. El motor sale de la celda mientras pinta porque el motor reescala con `fast_image_resize` sobre rayon: mientras un hilo del pool de la exportación espera ese reescalado, rayon puede darle otra carta del mismo trabajo, que vuelve a llamar a `con_motor` en el mismo hilo. Tener el `RefCell` prestado durante el render convertía eso en un pánico `RefCell already borrowed` que dejaba la exportación colgada; ahora el render de dentro usa un segundo motor, que se guarda para después. `leer_cjk` carga `letras-cjk/<código>.ttf` al arrancar; `guardar_cjk` escribe una nueva de forma atómica, la añade al estado e incrementa `generacion`, para que el motor de cada hilo la recoja. Motivo: el motor mantiene un estado mutable de letras que no se puede compartir entre hilos a bajo coste.
- `asegurar_simbolos(api, forzar)`: se salta la descarga si el índice tiene menos de 30 días y no está vacío (`CADUCA_SIMBOLOS`); sin red registra un aviso y conserva lo que haya (nunca da error). Las escrituras son atómicas (`store::blobs::escribir_atomico`).
- `importar_pack(ruta)` acepta una carpeta o un `.zip` (`leer_zip` quita una única carpeta envolvente localizando `pack.json`; solo lee `.json`/`.svg` de hasta 8 MiB y `.png` de hasta 32 MiB por fichero, y se salta las rutas con `..`; pasarse de tamaño da `InvalidInput { motivo: "pack_grande" }`). El pack se valida antes con `Pack::cargar_con_imagenes`; cualquier `PackError` se convierte en `InvalidInput { motivo: "pack_invalido", ... }` con el detalle en los parámetros (`de_pack`). El id se sanea a `[A-Za-z0-9_-]`.
- `leer_packs` vuelve a aplicar en cada carga la definición actual de los marcos «Original» (`original::definicion_al_dia`) para que las posiciones y capas coincidan con esta versión de la app aunque las imágenes las haya descargado una versión anterior. Ese pack se carga con `original::cargar` (aquí y en `recargar_pack`): si aún no están en disco imágenes que pide la definición nueva, se queda con los estilos completos en vez de fallar, y `original::completar` (lanzado desde `setup`) baja el resto. Justo después, `descargables::completar` pone un pack descargable ya instalado (Balatro) en los ficheros del manifiesto de esta app. Ver [Packs de marcos](Packs-de-marcos).
- `quitar_letra` / `quitar_pack` borran ficheros y luego actualizan el estado; las cartas que los usaban recurren a los recursos de la casa (y muestran un aviso).
- `ImagenesDelAlmacen { db, blobs, cache }` implementa el trait `Imagenes` del motor: `hash de blob -> Arc<RgbaImage>` mediante `BlobStore::locate`, decodificando con `proxy_core::imaging::decode::decode`. `CacheImagenes` guarda las últimas 12 imágenes decodificadas (`MAX_CACHE`), con expulsión FIFO, porque las ilustraciones son grandes.

`PackInfo` (expuesto a la pantalla) lista `estilos` y `estilos_propios: Vec<EstiloPropio>` — los estilos propios del pack (los que no están en `proxy_core::diseno::pack::ESTILOS_DE_SERIE`) con `id`, `nombres`, un estilo integrado `base` y `variantes` (`VariantePack { id, nombres }`). `nombres` es el mapa código de idioma -> nombre del pack, tal cual; la pantalla elige el del idioma de la interfaz, luego el inglés y luego el id (`nombreEnIdioma` en `src/features/disenar/estilos.ts`). `sustitutos` asocia cada estilo integrado que le falta al pack con el estilo propio con el que se pinta (`Pack::propio_para`). Véase [Packs de marcos](Packs-de-marcos).

## Pintado y hash de renderizado (`pintar.rs`)

- `colecciones_por_id(state)` carga todas las colecciones una vez por trabajo; `efectivo_de(design, cols)` resuelve un diseño contra su colección (`proxy_core::diseno::efectivo::efectivo`). Una colección borrada da valores de fábrica y `coleccion_perdida = true`.
- `huella_de(state, e, cara, lang)` = `efectivo::huella(e, lang, cara, inst.huella_para(lang))`: SHA-256 del diseño efectivo serializado, el idioma, la cara, el hash de recursos y la versión del motor `VERSION_MOTOR`. Es la identidad de «cómo se ve este renderizado».
- `pintar(...)` toma la `Instantanea`, construye `Recursos { pack, simbolos, imagenes }` y llama al `render` del motor dentro de `con_motor`; cualquier error del motor se convierte en `ErrorCode::Image { detalle }`. `pintar_capa` hace lo mismo para `render_capa`.
- `Salida::Pantalla` da esquinas redondeadas transparentes (vista previa); `Salida::Impresion` da esquinas rectas opacas (miniaturas, PDF, PNG). Un radio de esquina de carta propio (`FineTuning.card_radius`) se aplica a ambas salidas (`componer.rs`).

## Vista previa en vivo y URL `pbimg://` (`vista.rs` + `protocol.rs`)

Diseño: ningún byte de imagen cruza el IPC. La pantalla registra el diseño que se está editando, recibe un hash y pone un `<img src="pbimg://…/d/<hash>/<width>">`. WebKit cachea por URL y la respuesta del protocolo lleva `Cache-Control: max-age=31536000, immutable`, lo cual es seguro porque la URL contiene todo lo que cambia la imagen.

| Ruta | Manejador | Contenido |
|---|---|---|
| `/d/<huella>/<ancho>` | `vista::imagen` | PNG del diseño registrado, `Salida::Pantalla` |
| `/c/<huella>/<ancho>` | `vista::imagen_capa` | PNG de la carta sin ilustración (capa superpuesta) |
| `/b/<blob>/<lado>` | `vista::arte_reducido` | Ilustración reducida a `lado` px en su lado largo (`LADOS_ARTE = [1000, 2000]`) |
| `/x/<pack>/<n>` | `descargables::extra_por_indice` | Una imagen extra de un pack descargable |
| `/r/…`, `/t/…`, `/f/…` | otros módulos | No forman parte del diseñador |

- Los anchos permitidos son `protocol::ANCHOS = [146, 244, 488, 672, 745, 1000]` (replicados en `ANCHOS` de `src/lib/image-url.ts`); cualquier otro es un 400. Los hashes se validan con `es_huella` (64 caracteres hex). El frontend construye las URL con `urlDiseno`, `urlCapa`, `urlArte` en `src/lib/image-url.ts`.
- Cada petición toma un permiso de `AppState.renders` (un `Semaphore` de tokio) para que muchas peticiones `<img>` en paralelo no saturen la CPU, y luego renderiza en `spawn_blocking`.
- `Vistas` es un mapa FIFO `hash -> (DisenoEfectivo, cara, lang)` limitado a `MAX = 64` entradas. `registrar` lo guarda; `/d/` busca el hash. Un hash desconocido devuelve `NotFound` (HTTP 404). Por eso el registro es la razón de que una URL `pbimg://…/d/` solo funcione mientras el diseño esté registrado en este proceso.
- Caché en disco: `app_cache_dir/renders/d/<hash>-<width>.png`, `renders/c/…`, `renders/b/…`. Es una caché derivada y se puede borrar en cualquier momento (regla de arquitectura: la caché solo guarda derivados). No se invalida de forma explícita: entradas nuevas implican un hash nuevo.

```mermaid
sequenceDiagram
  participant UI as use-borrador
  participant C as design_register
  participant V as Vistas (64 entradas)
  participant P as pbimg:// /d/
  participant R as pintar + Motor
  UI->>C: design, cara, lang (tan rápido como acaba la última llamada)
  C->>V: meter(huella, efectivo, cara, lang)
  C-->>UI: huella
  UI->>P: img src = /d/huella/ancho
  P->>V: get(huella)
  P->>R: render Salida::Pantalla
  R-->>P: PNG (en caché bajo renders/d)
  P-->>UI: bytes
```

### Mover la ilustración sin esperar a Rust: `design_overlay` + `render_capa`

Arrastrar la ilustración costaría, si no, un renderizado completo por cada movimiento del ratón. En su lugar:

1. `vista::capa(state, design, cara, lang, ancho)` restablece el `ArtFraming` de **la cara que se mueve** (`cara`) a su valor por defecto en el diseño efectivo antes de calcular el hash, así que la capa sigue valiendo mientras solo cambia ese encuadre. Las demás caras conservan el suyo: en una compuesta, la capa de una parte lleva pintada la ilustración de la otra, y restablecerlo hacía que la parte 1 volviera a su encuadre inicial mientras estaba elegida la parte 2.
2. Registra ese diseño en `Vistas` (para que `/c/<hash>/<w>` pueda pintarlo) y, si existen `renders/c/<hash>-<w>.png` y `renders/c/<hash>.json`, devuelve el `CapaInfo` en caché.
3. Si no, `pintar_capa` llama al `render_capa` del motor («la carta pintada una vez sin la ilustración de esa parte, más el sitio donde va la ilustración»; `render_capa` en `src-tauri/crates/proxy-core/src/diseno/componer.rs`). Las compuestas y las grandes también tienen capa (la carta entera con la ventana de arte de esa parte transparente, véase [Composición del diseñador](Composición-del-diseñador)); devuelve `None` solo si la parte no tiene ilustración propia (la parte 2 de una flip o una aventura), en el dorso de un meld o cuando la cara no tiene ilustración. En los demás casos la app escribe el PNG y el JSON. La huella lleva la parte pedida, así que las dos partes de una partida nunca comparten capa en la caché.
4. `CapaInfo { huella, arte: [x, y, w, h], extension, fondo, radio: [rx, ry], cara, giro }` va en fracciones de la carta: el hueco de la ilustración tal como se ve en la carta, los radios de las esquinas y `giro`, el giro de la ilustración dentro del hueco en grados (`90` en la mitad de abajo de una Secuela, `-90` en las mitades de una partida; `#[serde(default)]`, así que las capas guardadas antes se leen como `0`).

La composición en el frontend (véase [Interfaz del diseñador](Interfaz-del-diseñador)): una caja negra de esquinas redondeadas, la ilustración `<img src=/b/<blob>/<1000|2000>>` colocada en el hueco con CSS usando las mismas cuentas que el `pintar_arte` del motor (`geometriaArte` en `src/features/disenar/encuadre.ts`), y encima el `<img src=/c/<hash>/<w>>` de la capa. Cuando se deja de arrastrar, el renderizado exacto de Rust lo sustituye.

## Avisos (`design_fit_report`)

`vista::avisos` pinta cada cara (`0..faces.len()`) con `Salida::Impresion` a 300 de ancho y fusiona los `avisos` de cada renderizado sin duplicados, añadiendo `Aviso::ColeccionPerdida` si la colección se borró. Renderiza sin caché, y por eso la pantalla lo retrasa 400 ms.

## Guardar, rehacer miniaturas y renumerar (`vista.rs`)

`aplicar(state, card, design, lang)`:

1. Resuelve el diseño efectivo; `clave = huella_de(.., cara 0, ..)`.
2. Pinta la cara 0 a `ANCHO_MINIATURA = 1000` px con `Salida::Impresion`, la codifica en JPEG con calidad 92 y la guarda con `ImageOrigin::Designed`.
3. Si la maquetación imprime dos caras (`d.faces.len() >= 2 && maquetacion(&d.card).0.caras_impresas() == 2`), pinta también la cara 1 y pone `back = BackSpec::Dfc { image }`. Si no, conserva `d.before.back`, salvo que un antiguo reverso DFC de Scryfall pasa a `BackSpec::DeckDefault`.
4. Devuelve un clon de la carta con `source = CardSource::Custom { scryfall_id: Some(..), externa: None }` (en el diseño de una carta de otra fuente, `CardData.externa` con `scryfall_id` vacío, `Custom { scryfall_id: None, externa }`, para que siga vinculada a su ficha), `front = miniatura`, `edits = default`, `meta.is_dfc` actualizado y `design = Some(design con thumb_key = clave)`.

El mazo en sí no se escribe: la pantalla cambia la carta con un único `setCartas` para que el deshacer funcione.

- Consecuencia: una carta diseñada se comporta en el mazo como una carta propia cuya imagen es la miniatura de 1000 px. La maquetación, las estadísticas y la vista previa no necesitan ningún caso especial; solo el PDF vuelve a pintar desde el diseño.
- `thumb_key` guarda el hash que produjo la miniatura. `rehacer` lo compara con el hash actual (así, un cambio de colección, letra, pack, conjunto de símbolos o versión del motor provoca rehacer la miniatura) y solo vuelve a aplicar las que no coinciden. La pantalla llama a `rehacerMiniaturas()` al abrir un mazo y al cerrar los diálogos de colecciones y recursos.
- `renumerar` recorre el mazo en orden, se salta los diseños con `footer.number_manual`, asigna `0001…` a las cartas y `T001…` a las fichas (`CardData::es_ficha`), y da el mismo número a las copias (misma `CardData::clave()`: el id de Scryfall o `cockatrice:<id>`). Solo vuelve a aplicar las cartas cuyo número cambia.
- `quitar(card)` restaura `source/front/back/edits` desde `design.before`. `con_estado` (pone `Ready`/`Draft`) existe pero no tiene llamadas.

## Borradores en bloque: «Diseñar el deck»

`design_drafts_for_deck(cards, usados, collection, lang)` reserva un trabajo (`state.jobs.alta()` → `(job_id, cancelado)`), lanza una tarea asíncrona que mantiene el guard `state.trabajo()` (marca que hay un trabajo largo en marcha, lo que bloquea p. ej. `blob_gc` con `Busy`) y devuelve el `job_id`. Después `lote::borradores`, en el orden del mazo:

- Se detiene con `Cancelled` si la bandera está activa (`job_cancel`).
- Para cada carta sin diseño y con id de Scryfall: construye el borrador con `borrador_de` (la misma tubería que `design_draft` más la ilustración `art_crop` de Scryfall pedida para cada índice de cara: las mitades de partidas, Fusionar, Habitaciones y Secuelas se quedan cada una con su trozo, y las caras de flip y aventura reciben la misma imagen porque Scryfall solo tiene una; en los meld, la segunda cara no tiene ilustración propia), lo aplica con `vista::aplicar` en `spawn_blocking` y emite `design://progress` (`DesignProgressEvent { jobId, done, total, card?, failed }`).
- Las copias de la misma carta de Scryfall reutilizan el primer borrador (mapa `hechos`) para compartir diseño y número; `usados` crece con cada número nuevo.
- Los errores `Network` y `RateLimited` abortan todo el trabajo; los demás errores por carta se registran, se notifican como `failed: true` y el trabajo continúa.
- Al final se emite `design://done` (`DesignDoneEvent { jobId, error? }`).

El diálogo `src/features/disenar/lote-dialog.tsx` recoge todas las `card` y las aplica en un único `setCartas` (incluso si se cancela), de modo que un solo deshacer las quita todas. `src/lib/trabajos.ts` → `lanzarTrabajo` escucha antes de lanzar para que los trabajos cortos no pierdan su evento final.

## Completar un idioma de diseño (`idioma.rs`)

Un diseño guarda siempre el español y el inglés, y además solo los idiomas en los que se ha enseñado (`ByLang.otros`, véase [Motor del diseñador](Motor-del-diseñador)). Cuando el idioma de diseño del deck pasa a un tercer idioma, las cartas ya diseñadas no tienen ni los datos oficiales de ese idioma ni sus textos, así que `design_complete_lang(cards, lang)` los rellena como trabajo (el mismo patrón `jobs.alta()` + `state.trabajo()` que los borradores en bloque):

1. Si el idioma necesita una letra que se baja aparte (`letras_cjk::necesita`: `ja`, `ko`, `zhs`, `zht`), `letras_cjk::descargar` va **primero**, para que las miniaturas que se pintan después no salgan con cuadrados. En español e inglés no se hace nada más.
2. Solo se tratan los diseños para los que `idioma::le_falta(design, lang)` es cierto: `!card.tiene_idioma(lang)` (sin datos de impresión y sin saber que no la hay) o alguna cara sin `texts` en ese idioma.
3. `completar`: si faltan los datos, `borrador::carta_completa` + `borrador::impresion(lang)` + `borrador::anadir_idioma`; luego `borrador::poner_textos`. El resultado se aplica con `vista::aplicar` (miniatura nueva en ese idioma) en `spawn_blocking`.
4. Las copias que comparten diseño (el mismo JSON) se completan una vez (`hechos`).
5. Cada carta se emite por `designlang://progress` (`DesignProgressEvent`, la misma forma que en los borradores en bloque); el final, por `designlang://done` (`DesignDoneEvent`). Los errores `Network` y `RateLimited` paran el trabajo (se puede volver a lanzar más tarde; mientras, las cartas se quedan con el inglés de respaldo y el aviso); los demás errores de una carta se registran y se informan como `failed: true`. `job_cancel` lo para con `Cancelled`.

En pantalla es `completarIdioma` en `src/features/disenar/renumerar.ts` (tipo de trabajo `"idioma"` en `trabajo-store`), que aplica las cartas devueltas sin historial, aunque se cancele. Lo llaman `ponerIdiomaDiseno` (los selectores de idioma de diseño) y el diálogo de PNG. Test: `falta_mientras_no_tenga_datos_ni_textos_del_idioma`.

## Letras de japonés, coreano y chino (`letras_cjk.rs`)

Las letras de la casa cubren el latín y el cirílico, pero no el CJK. Noto Sans JP, KR, SC y TC (OFL) pesan entre unos 9,6 y 17,8 MB cada una, así que no van en el instalador: se bajan la primera vez que un deck elige uno de esos idiomas de diseño (o desde el aviso de que faltan letras, que vuelve a elegir el idioma).

- Catálogo `src-tauri/assets/letras-cjk.json`: un commit fijo del repositorio `google/fonts`, la base `ofl/` y, por idioma, su familia, su ruta (`notosansjp/NotoSansJP[wght].ttf`…), su SHA-256 y su tamaño, más el fichero de licencia y su SHA-256. Solo la Sans: la Serif doblaría el tamaño.
- `descargar(state, lang)` no hace nada en un idioma sin entrada o cuya letra ya está en disco; si no, la baja de `raw.githubusercontent.com` (con los corchetes escapados en la URL), leyendo por partes con un tope de 32 MiB (`TOPE`), y rechaza todo lo que no tenga el SHA-256 del catálogo (`Network { motivo: "huella" }`). La licencia va a `letras-cjk/Noto-CJK-OFL.txt` y la letra a `letras-cjk/<código>.ttf` mediante `Recursos::guardar_cjk` (dentro de `app_data_dir`, véase [Almacenamiento y blobs](Almacenamiento-y-blobs)).
- El motor registra cada letra como respaldo de su escritura y su locale, así que el mismo ideograma sale con la forma japonesa o la china según el idioma de la carta (véase [Motor del diseñador](Motor-del-diseñador)). Sin la letra, el renderizado lleva `Aviso::FaltanLetras { lang }`.
- Tests: `el_catalogo_trae_los_cuatro_idiomas_de_asia`; test en vivo ignorado `baja_la_japonesa`.

## Exportación a PNG (`png.rs`)

`design_export_png(cards, folder, card_size, dpi, langs)` solo acepta 300, 600 o 900 ppp y un `langs` no vacío (`InvalidInput { motivo: "png" }`); luego se ejecuta en `spawn_blocking` como un trabajo que emite `designpng://progress` y `designpng://done` (`files`, `error?`).

- `tareas` construye la lista de trabajo. Dos copias con el mismo diseño cuentan una vez: la clave es el JSON del diseño con `thumb_key`, `status` y `before` neutralizados. Hay una tarea por cada idioma y cada cara impresa (`caras_impresas`).
- Tamaño: `componer::medida(&effective, card_size)` da milímetros; ancho en px = `mm / 25.4 * dpi`. Se pinta con `Salida::Impresion` exactamente a la medida de corte y luego `sello::pintar(&mut imagen, t.lang)` añade el sello de Tapete en el idioma de esa tarea antes de codificar ([El sello de las cartas](El-sello-de-las-cartas)). El sello se pinta sobre la imagen terminada, fuera del motor, así que no cambia la huella del diseño.
- Disposición en disco: una carpeta por idioma, con su código (`<folder>/es/`, `<folder>/en/`, `<folder>/fr/`…, `carpeta`); nombre de fichero `"<number> - <name>.png"` (`nombre_de_fichero` sustituye `" // "` por `" - "` y los caracteres no válidos del sistema operativo por `-`); las cartas de varias caras añaden ` (1)`, ` (2)`; las colisiones reciben ` ~2`, ` ~3`.
- El test `png_a_su_medida_y_siempre_iguales` fija 744×1039 px a 300 ppp para 63×88 mm, reexportaciones idénticas byte a byte y un tercer idioma en su carpeta.
- Rust pinta los datos que tenga el diseño: un idioma que nunca se completó cae al inglés. Por eso el diálogo de PNG (`src/features/disenar/png-dialog.tsx`) lanza antes `completarIdioma` para cada idioma elegido que no sea el español ni el inglés, y solo después la exportación.

## Cómo pinta el PDF las cartas diseñadas

```mermaid
flowchart TD
  X["commands/export.rs exportar"] --> D["DisenosDelDeck::de(state, deck)"]
  D --> E["encargo(): RenderSpec por casilla"]
  E -->|"referencia() devuelve DisenoRef"| S["spec.diseno = Some; edits por defecto; edge None"]
  S --> R["render_diseno_para_pdf"]
  R --> P["pintar(Salida::Impresion, width = px de corte)"]
  P --> B["render_desde_imagen: sangrado + codificación"]
```

- `DisenosDelDeck::de` calcula el diseño efectivo de cada carta diseñada (cargando las colecciones solo si alguna carta tiene diseño) y registra `deck.settings.design_lang`.
- `cara_de_casilla(card, slot)` dice qué cara va en una casilla: `Front` -> cara 0; `DfcFace`/`Back` -> cara 1 solo si la carta tiene `BackSpec::Dfc` y el diseño tiene dos caras; si no, `None` (el reverso por defecto del mazo no forma parte del diseño, y el reverso de un DFC con un diseño de una sola cara no se vuelve a pintar).
- `referencia` produce un `DisenoRef { huella, cara, lang }` para el `RenderSpec.diseno` de la casilla, de modo que los diseños/caras idénticos se deduplican mediante `RenderSpec::key()` y se renderizan una sola vez.
- `render_diseno_para_pdf` pinta al ancho de **corte** en píxeles para los ppp de exportación (`trim_px(spec.card, spec.target)`), y después `render_desde_imagen` añade el sangrado y codifica. La miniatura del mazo no se usa para imprimir; el JPEG de 1000 px solo sirve para pantallas.
- Las cartas diseñadas se saltan los retoques del usuario y el oscurecimiento de bordes (`spec.edits = default`, `spec.edge = None`). Sin embargo, la vista previa del mazo pide la miniatura por `/r/…` con `card.edits` (`src/features/preview/slot-view.tsx`, `spec_de_miniatura`), así que un retoque hecho con «Editar carta» ([Diálogo Editar carta](Diálogo-Editar-carta)) sobre una carta diseñada se ve en pantalla pero nunca llega al PDF.
- El idioma que se usa es el `settings.design_lang` del mazo (inglés en los decks nuevos, español en los guardados sin él; viaja en el `.pbdeck`). Lo escriben el selector «Idioma de las cartas diseñadas» del panel de exportación y el selector de idioma de la vista previa de Diseñar, los dos con `ponerIdiomaDiseno` (`src/features/disenar/renumerar.ts`), que completa el idioma y rehace las miniaturas del deck.

Más sobre la tubería del PDF en [Imagen y PDF](Imagen-y-PDF) y [Exportación](Exportación).

## Traducción sugerida (`traduccion.rs`)

Experimental, nunca se aplica automáticamente. Para una cara sin impresión en el idioma pedido (cualquiera con cartas impresas; el código llega como `codigo`):

1. `frases(texto)` divide el texto Oracle por líneas en frases, cortando en un punto seguido de un espacio, fuera de paréntesis y comillas; un texto recordatorio entero entre paréntesis es una sola frase. El japonés y el chino acaban las frases en 「。」 (y usan paréntesis de ancho completo), así que ese carácter también cierra frase, y al volver a juntarlas en `ja`, `zhs` y `zht` se unen sin espacio.
2. El nombre de la carta (y su nombre corto de legendaria, de `proxy_core::diseno::borrador::nombre_corto`) se sustituye por `~` para que las búsquedas coincidan con otras cartas.
3. Para cada frase, `traducir_frase` busca en Scryfall `o:"<sentence without final period>" lang:<código> order:released` (30 resultados), se queda con las impresiones en ese idioma con texto impreso, de la más nueva a la más antigua, y `alinear` toma la frase del mismo índice en el texto impreso de esa carta. La alineación solo vale cuando los textos Oracle e impreso se dividen en el mismo número de frases.
4. Una lista simple de palabras clave («Vigilance, reach») que no encuentra nada se traduce palabra por palabra.
5. La línea de tipo se busca como `t:"<type>" lang:<código>`; el resultado debe tener una línea de tipo en inglés idéntica.
6. Salida `Sugerencia { tipo?, reglas, frases: [{ en, traducida? }], traducidas, total }` (`FraseSugerida.traducida` es la frase en el idioma pedido); las frases sin traducir se quedan en inglés y la interfaz las marca. Las respuestas 4xx del analizador de consultas de Scryfall se tratan como «no encontrado» para esa frase.

Coste: una búsqueda por cada frase distinta (memoizada con `hechas`), así que es lento. Tests: `frases_fuera_de_parentesis_y_comillas`, `listas_de_palabras_clave`, `el_nombre_va_como_tilde`, `alinear_por_posicion`, `en_frances_se_busca_en_frances`, `el_japones_acaba_las_frases_en_su_punto` y un `veinte_cartas_sin_espanol` en vivo.

## Proteger las imágenes de la recolección de basura (`blob_refs`)

El almacén de blobs borra las imágenes huérfanas en `BlobStore::gc` (comando `blob_gc`, rechazado con `Busy` mientras corre un trabajo largo). Un blob es huérfano si tiene más de 24 h (`GRACIA_MS`) y no lo referencia ningún `deck_cards.front_blob/back_blob`, ni `decks.default_back_blob`, ni el ajuste de reverso genérico, **ni ninguna fila de `blob_refs`**. Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

Los diseños referencian imágenes que no son ni el frente ni el reverso de una carta, así que la tabla `blob_refs (owner_kind, owner_id, blob)` (migración `src-tauri/src/store/migrations/0002_blob_refs.sql`) las registra:

| `owner_kind` | `owner_id` | Lo escribe | Blobs |
|---|---|---|---|
| `deck` | id del mazo | `store/decks.rs` en cada guardado del mazo (`refs_del_deck` -> `escribir_refs`) | `CardDesign::blobs()` de cada carta diseñada: la imagen de ilustración de cada cara, el blob de origen de una ilustración `CardCrop`, un emblema propio y las imágenes `before.front` / `before.back` |
| `preset` | id de la colección | `store/colecciones.rs` `save` | el emblema de la colección |

Detalles e invariantes:

- El guardado del mazo rechaza el guardado entero con `InvalidInput { motivo: "blob_missing", blob }` si algún blob referenciado no existe; el guardado de una colección hace lo mismo con su emblema.
- Las referencias se reescriben desde cero dentro de la transacción de guardado (`DELETE` y luego `INSERT OR IGNORE`), y se eliminan al borrar el mazo o la colección.
- `rellenar_refs` rellena la tabla una sola vez a partir de los mazos ya guardados, controlado por la clave `blob_refs_v1` de `app_settings` (comprobar «¿está vacía la tabla?» sería incorrecto, porque un mazo sin diseños la deja vacía).
- El paquete `.pbdeck` incluye el mismo conjunto de blobs (`src-tauri/src/package.rs` usa `d.blobs()`); véase [Formato del paquete de mazo](Formato-del-paquete-de-mazo).
- La ilustración nueva tiene 24 h de gracia (se importa antes de guardar la carta), así que los borradores sobreviven un tiempo mientras se editan sin que un mazo los referencie.
- Las miniaturas del diseñador se guardan como blobs `front` normales de la carta, así que las referencias normales del mazo las protegen.

## Modos de fallo

| Situación | Resultado |
|---|---|
| Carta no vinculada (ni a Scryfall ni a otra fuente) | `InvalidInput { motivo: "sin_vincular" }` desde `design_draft` |
| Sin red al construir un borrador | `Network`; el trabajo en bloque aborta, una carta suelta muestra un aviso de error |
| Hash de renderizado desconocido en `/d/` o `/c/` | `NotFound` -> HTTP 404 (el diseño fue expulsado del registro de 64 entradas o nunca se registró) |
| Ancho/lado fuera de las listas permitidas | `InvalidInput` (comando) o HTTP 400 (protocolo) |
| Error de renderizado del motor | `Image { detalle }` |
| Pack no válido | `InvalidInput { motivo: "pack_invalido" }` + parámetros con el detalle |
| Letra que no es `.ttf`/`.otf` o que no se puede leer | `Unsupported` |
| Faltan símbolos y no hay red | Sin error; el renderizado muestra `Aviso::FaltanSimbolos` |
| Idioma de diseño CJK sin su letra | El renderizado muestra `Aviso::FaltanLetras { lang }` (cuadrados en vez de texto); volver a elegir el idioma la baja |
| Descarga de una letra CJK corrupta o demasiado grande | `Network { motivo: "huella" }` / `Network { motivo: "tamano" }`; no se escribe nada |
| Sin red al completar un idioma de diseño | `Network`; el trabajo se para y las cartas se quedan con el inglés de respaldo y `Aviso::SinTextoOficial` |
| Traducción sugerida al inglés o a un idioma sin cartas impresas | `InvalidInput { motivo: "idioma" }` |
| El portapapeles no tiene imagen | `art_from_clipboard` devuelve `null` (la pantalla muestra un aviso informativo) |

## Tests que protegen esta capa

- `src-tauri/src/diseno/borrador.rs`: `dusk_dawn_en_espanol_da_dos_caras_con_secuela`, `sin_impresion_espanola_avisa`, `una_basica_va_en_paisaje`, `una_impresion_sin_linea_de_tipo_la_toma_de_otra_carta_con_el_mismo_tipo`, `en_frances_se_busca_la_impresion_francesa_y_en_rumano_nada`.
- `src-tauri/src/diseno/idioma.rs`: `falta_mientras_no_tenga_datos_ni_textos_del_idioma`; `src-tauri/src/diseno/letras_cjk.rs`: `el_catalogo_trae_los_cuatro_idiomas_de_asia`.
- `src-tauri/src/diseno/vista.rs`: `vista_previa_guardar_y_quitar`, `capa_para_mover_la_ilustracion`, `numeros_de_un_deck_y_renumerar`.
- `src-tauri/src/diseno/pintar.rs`: correspondencia casilla-cara, búsqueda del diseño efectivo, sensibilidad del hash (`la_huella_cambia_con_la_cara_y_el_idioma`), `DisenosDelDeck`, `pintar_una_cara_da_una_imagen_del_ancho_pedido`.
- `src-tauri/src/diseno/png.rs`, `arte.rs` (`pegar_y_recortar`; ignorado `mitades_en_vivo`), `recursos.rs` (`letras_y_packs_importados`), `traduccion.rs`.
- `src-tauri/src/protocol.rs`: `la_ruta_buena_se_entiende`, `las_rutas_raras_se_rechazan` y otros.
- Los tests de `src-tauri/src/commands/export.rs` comprueban que las cartas diseñadas reciben un `DisenoRef` por cara en el plan de exportación.
- `src-tauri/src/store/colecciones.rs`: renombrar conserva el id, y se rechazan el nombre vacío o el emblema inexistente.

Se ejecutan con `pnpm test:rust` (véase [Tests y CI](Tests-y-CI)).

## Por dónde empezar para ampliarlo

- Nueva fuente de ilustración: añade una función en `diseno/arte.rs` que devuelva `ArtRef` con una variante nueva de `ArtSource` (en `proxy-core`), un comando en `commands/diseno.rs`, regístralo en `src-tauri/src/lib.rs`, añádelo a `src/lib/ipc.ts` y después un botón en `PestanaArte` (`src/features/disenar/formulario.tsx`). Recuerda que `CardDesign::blobs()` debe listar cualquier blob nuevo para que quede protegido.
- Cualquier cosa que cambie el aspecto de una carta: tiene que formar parte del diseño efectivo o de `Instantanea.huella`; si no, las cachés y `thumb_key` no se invalidarán.
- Nueva ruta de vista previa: añádela a `protocol::Ruta`, `leer_ruta` (valida hashes y tamaños) y `atender`.

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador), [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos)
- [Interfaz del diseñador](Interfaz-del-diseñador), [Diálogo Editar carta](Diálogo-Editar-carta)
- [Almacenamiento y blobs](Almacenamiento-y-blobs), [Capa de aplicación Rust](Capa-de-aplicación-Rust), [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Integración con Scryfall](Integración-con-Scryfall), [Imagen y PDF](Imagen-y-PDF), [Exportación](Exportación), [Vista previa en vivo](Vista-previa-en-vivo), [El sello de las cartas](El-sello-de-las-cartas)
