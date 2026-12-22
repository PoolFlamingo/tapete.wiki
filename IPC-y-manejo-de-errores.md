# IPC y manejo de errores

[English](IPC-and-Error-Handling) · **Español**

Todo lo que la pantalla le pide a Rust pasa por una sola función tipada, `call()` en `src/lib/ipc.ts`; todo lo que Rust le devuelve pasa por eventos tipados que se escuchan con `on()`. Los fallos llegan siempre como un `AppError { code, params }` que la pantalla convierte en una frase en el idioma actual. Esta página lista los 241 comandos, el modelo de errores, los bindings de TypeScript generados, el protocolo de trabajos largos y los diálogos de ficheros.

## El puente: `call()` y `on()`

`src/lib/ipc.ts` exporta:

| Export | Función |
|---|---|
| `interface Commands` | Una entrada por cada comando de Rust: `name: { args: {...}; result: T }`. El compilador comprueba cada `call()` contra ella. |
| `call<C extends keyof Commands>(cmd, args?)` | Envoltorio fino sobre `invoke` de `@tauri-apps/api/core`. Es el único sitio donde se importa `invoke` (comprobado con grep: ningún otro fichero de `src/` llama a `invoke`). |
| `interface Events` | Nombre de evento a tipo de payload para los eventos que la pantalla escucha con `on()` (32 entradas). No están los avisos del juego en red (`net://notice`) ni `table://originals`: se escuchan con `listen` directamente (véase [Eventos](#eventos)). |
| `on(event, f)` | Importa `listen` de `@tauri-apps/api/event` de forma dinámica; devuelve la función para dejar de escuchar (como promesa). |

Convenciones que dan problemas:

- **Los nombres de los argumentos van en camelCase en el lado de JS.** Los parámetros de Rust van en snake_case; Tauri los traduce: `job_id` es `jobId`, `scryfall_id` es `scryfallId`, `type_filter` es `typeFilter`, `highres_only` es `highresOnly`. Los campos de struct dentro de los payloads siguen el `#[serde(rename_all = "camelCase")]` de cada struct.
- **Los resultados unitarios pasan a ser `null`** (`result: null` en `Commands`), y `Option<T>` pasa a ser `T | null`.
- **`Commands` se mantiene a mano.** Los tipos de argumentos y resultado a los que hace referencia están generados (véase [Bindings de ts-rs](#bindings-de-ts-rs)), pero la lista en sí no. Añadir un comando de Rust sin entrada en `Commands` compila sin problema y simplemente no se puede llamar desde código tipado. Hoy los 241 nombres de `generate_handler!` y las 241 claves de `Commands` coinciden exactamente (comprobado comparando ambas listas).
- **Las importaciones directas de Tauri fuera de `ipc.ts`** existen solo para APIs que no son comandos: `@tauri-apps/plugin-dialog` (`src/lib/dialogs.ts`), `getCurrentWindow().show()` (`src/main.tsx`), `getCurrentWebview()` para soltar ficheros (`src/features/preview/file-drop.ts`), `getVersion()` (`src/features/settings/settings-dialog.tsx`), `convertFileSrc` (`src/lib/image-url.ts`), `getCurrentWindow()` para la guarda de cierre (`src/features/shell/confirm-close.tsx`) y la pantalla completa (`src/features/table/table-bar.tsx`), la clase `Channel` de `@tauri-apps/api/core` (`src/features/table/connection.ts`, véase [Canales](#canales-la-mesa-de-juego)) y `listen` de `@tauri-apps/api/event` para los eventos que no están en `Events` (`src/features/table/net/net-connection.ts`, `src/features/table/originals.ts`).

## Registro en el lado de Rust

```rust
// src-tauri/src/lib.rs
.invoke_handler(tauri::generate_handler![
    commands::system::ping,
    commands::folders::folder_remember,
    // ... 241 entries
])
```

Cada área es un módulo en `src-tauri/src/commands/` (`mod.rs` los lista): `card_image`, `cards`, `decklist`, `design`, `export`, `file_access`, `folders`, `friends`, `icons`, `identify`, `layout`, `library`, `net`, `recognize`, `search`, `sources`, `stats`, `system`, `table`, `themes`, `transfer`, `updater`. Los tres comandos de enlaces (`deep_link_pending`, `deep_link_invitation`, `deep_link_friend`) viven fuera de esa carpeta, en `src-tauri/src/deep_link.rs`, igual que `deck_file_pending` (`src-tauri/src/open_file.rs`). Los comandos reciben `State<'_, AppState>` (véase [Capa de aplicación Rust](Capa-de-aplicación-Rust)), a veces un `AppHandle` (para emitir eventos o usar plugins), y devuelven `AppResult<T>` (`Result<T, AppError>`). Algunos devuelven `T` directamente porque no pueden fallar: consultas baratas (`ping`, `parse_decklist`, `deck_list_text`, `arrange_cards`, `cache_stats`, `themes_installed`, `ocr_ready`, `names_index_info`, `design_structure`, `design_remove`, `update_status`, `net_state`, `friends_state`, `deep_link_pending`, `deep_link_friend`), los de cancelar (`job_cancel`, `export_cancel`), los datagramas del movimiento en vivo (`table_ghost`, `table_signal`, resultado unitario) y los trabajos que solo devuelven un id y cuentan los fallos en su evento `done` (`resolve_decklist`, `export_pdf`, `identify_batch`, `table_start`, `table_resume`). Los trabajos `net_join`, `net_start` y `net_deck` devuelven `AppResult<u32>` porque pueden negarse antes de empezar (`Busy`, un código que no se entiende, sin sala); `design_complete_lang` también devuelve `AppResult<u32>`, pero nunca falla antes del id.

### Referencia de comandos

Los ficheros están bajo `src-tauri/src/commands/`. «Trabajo» significa que el comando devuelve al instante un id de trabajo y comunica el progreso y la finalización mediante eventos (véase [Trabajos largos](#trabajos-largos-y-eventos-de-progreso)).

**Sistema** (`system.rs`)

| Comando | Función |
|---|---|
| `ping` | Devuelve `"pong"`; demuestra que el puente funciona. |
| `ping_error` | Falla siempre con `InvalidInput`; demuestra que los errores cruzan el puente y se traducen. |
| `app_platform` | `Platform` (`desktop`, `android` o `ios`, de `cfg!(target_os)`): la pantalla lo pregunta una vez (`src/lib/platform.ts`) para decidir el comportamiento táctil y qué esconder en un móvil («Mostrar en carpeta», por ejemplo). |
| `app_exit` | `app.exit(0)`: el botón «atrás» de Android en la biblioteca no tiene «cerrar», así que la pantalla pregunta dos veces («Pulsa otra vez para salir») y luego llama a esto, tras guardar lo suyo. |
| `app_close_seen` | La pantalla recibió la petición de cierre de la ventana y está viva (`confirm-close.tsx` lo llama lo primero). Sin él, `lifecycle.rs` cierra la app por su cuenta a los 4 s ([Ajustes y shell](Ajustes-y-shell)). |
| `support_open` | «Apoyar Tapete» (Ajustes > «Acerca de»): abre en el navegador la página `/support` del servidor (`friends::client::base()`), nunca la dirección de una plataforma de donaciones ([Ajustes y shell](Ajustes-y-shell)). |
| `app_fullscreen(enabled)` | Esconde o enseña las barras del sistema de Android. La pantalla ya no la llama: la actividad tiene la app a pantalla completa todo el rato ([Móvil](Móvil)). En escritorio no hace nada (`without_bars_is_ok` toma el `Unsupported` de `android.rs` como «nada que hacer»; cualquier otro error se devuelve). |
| `app_icon(colors)` | El icono de la app con los colores del tema (`app_icon.rs`): la pantalla los manda cada vez que cambia el tema (`src/lib/live-icon.ts`). |
| `tray_set(texts)` | El icono de la bandeja del sistema con estos textos del menú, ya traducidos (`TrayTexts`), o sin icono con `null` (`tray.rs`; `features/shell/tray-menu.tsx`). En móvil no hace nada. |
| `tray_hide` | Esconde la ventana en la bandeja; `false` si no puede (sin icono, o un escritorio que no los muestra) y entonces la pantalla sigue cerrando. |
| `tray_show` | Trae de vuelta la ventana al frente (para preguntar antes de salir). |
| `tray_available` | Si este sistema muestra iconos de bandeja; en móvil, nunca. |
| `app_share_text(text)` | Comparte un texto (un código de partida o un enlace de invitación) con otra app del móvil. El plugin solo comparte ficheros, así que el texto va en `invitation.txt` de la caché y se comparte como `text/plain`. `Unsupported` fuera de Android: la pantalla solo lo ofrece allí. |

**Carpetas para los diálogos** (`folders.rs`)

| Comando | Función |
|---|---|
| `folder_remember` | Recuerda la carpeta de una ruta elegida bajo la clave de `app_settings` `import_folder` o `export_folder` (`FolderKind`). |
| `folder_initial` | Devuelve la ruta en la que abrir un diálogo: la última carpeta de ese tipo (si todavía existe), unida a un nombre de fichero sugerido. |

**Ficheros en el móvil** (`file_access.rs`, y `deck_file_pending` en `src-tauri/src/open_file.rs`; véase [Rutas y URI `content://`](#rutas-y-uri-content))

| Comando | Función |
|---|---|
| `file_temp(name)` | Una ruta nueva dentro de la caché (`app_cache_dir/fichero/<uuid>/<nombre>`, nombre saneado) donde se escribe una exportación antes de compartirla. La copia se conserva: `LocalCopy::keep`. |
| `file_share(path)` | Comparte un fichero con otra app (`ACTION_SEND`). Solo un `content://` o un fichero **dentro de `app_cache_dir`** (canonicalizado, así que ni `..` ni un enlace sacan de ella); cualquier otra ruta es `InvalidInput`, `reason: share_outside`, para que la vista web no pueda dar a otra app la base de datos ni la clave del nodo (`file_access::for_sharing`). Corre en `spawn_blocking`. `Unsupported` fuera de Android. |
| `deck_file_pending` | El `content://` de un `.tapdeck` que otra app abrió con esta (o con el que arrancó la app), **una sola vez** (luego `null`). Los siguientes llegan como el evento `deck-file://opened`. Rust no importa nada en ese momento: la pantalla lo ofrece, con las opciones del importador, y la persona confirma. |

**Actualizador** (`updater.rs`; la lógica está en `src-tauri/src/updater.rs`, véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas))

| Comando | Función |
|---|---|
| `update_status` | Versión actual, si esta instalación puede actualizarse (`supported`) e `systemInstalls` (Android: el instalador del sistema pide confirmar y relanza la app; no hay «reiniciar»). |
| `update_check` | Consulta `latest.json`; devuelve `UpdateInfo` o `null`. |
| `update_download` | Descarga la versión encontrada; emite `update://progress`. |
| `update_install` | Instala la versión descargada y reinicia. Se niega con `Busy` mientras `AppState::is_busy()`. |
| `update_open_release` | Abre en el navegador la página del último release («Descargar de GitHub»), por si la actualización dentro de la app no va (sobre todo en Android). |

**Texto de la lista** (`decklist.rs`; véanse [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo), [Exportación](Exportación))

| Comando | Función |
|---|---|
| `parse_decklist` | Parsea una lista pegada a `ParsedDecklist` (`tapete_core::decklist::parse`). Síncrono y barato; se llama mientras se escribe. |
| `deck_list_text` | Escribe el mazo como lista en un `ListFormat` (Moxfield, Arena, MTGO, texto plano) para copiarla. |
| `deck_list_save` | Guarda esa lista en una ruta `.txt` absoluta (rechaza cualquier otra con `InvalidInput`). |

**Layout** (`layout.rs`; véase [Motor de maquetación](Motor-de-maquetación))

| Comando | Función |
|---|---|
| `compute_page_plan` | `layout::plan(&deck)` a `PagePlan`. Errores: `InvalidInput` con `reason` `card_does_not_fit` o `invalid_settings`. |
| `arrange_cards` | «Auto ordenar»: devuelve el nuevo orden de los ids de las cartas. |

**Biblioteca: mazos, etiquetas, blobs, ajustes, presets, paquetes** (`library.rs`; véanse [Biblioteca de mazos](Biblioteca-de-mazos), [Almacenamiento y blobs](Almacenamiento-y-blobs), [Formato del paquete de mazo](Formato-del-paquete-de-mazo))

| Comando | Función |
|---|---|
| `deck_list` | Resúmenes de todos los mazos. |
| `deck_create` | Mazo nuevo vacío con el reverso genérico de la app. |
| `deck_open` | Carga un mazo (y lo registra como abierto). |
| `deck_peek` | Carga un mazo sin registrarlo como abierto (selector de portada). |
| `deck_details` | Colores, clase, precio, idiomas y formatos de los mazos (todos si `ids` está vacío), a partir de la caché de Scryfall, sin red; el precio en la impresión de `basis` (`PriceBasis`, la más barata por defecto). |
| `deck_prices_warm` | Encola en segundo plano, para la biblioteca, los precios en la impresión de `basis` de las cartas que no tienen ninguno guardado (primero los de `currency`); cuántas. Llegan con el evento `prices://updated`. |
| `deck_save` | Persiste el mazo; devuelve `SaveResult { updatedAt }`. Lo llama el autoguardado. |
| `deck_rename` / `deck_duplicate` / `deck_delete` | Renombrar un mazo, copiarlo con un nombre nuevo, borrarlo. |
| `tag_list` / `tag_create` / `tag_update` / `tag_delete` | Etiquetas del usuario (`create` devuelve la etiqueta existente si el nombre ya existe). |
| `tag_icon_set` | Pone o quita (`null`) el icono de una etiqueta, un id de Iconify (`InvalidInput`, `reason: icon`, si no lo es). |
| `deck_tags_set` | Añade y quita etiquetas en varios mazos a la vez. |
| `deck_pin` | Marca de favorito para varios mazos. |
| `deck_notes_set` | Texto de las notas de un mazo. |
| `deck_cover_set` | Carta de portada elegida (o `null`). |
| `deck_lang_set` | Idioma del mazo fijado a mano (o `null` para calcularlo). |
| `deck_kind_set` / `deck_kind_get` | Formato del mazo fijado a mano (o `null` para deducirlo), y leerlo. |
| `blob_import_files` | Copia al almacén de blobs los ficheros de imagen que elige el usuario; devuelve `FaceImage[]`. Los nombres pueden ser URI `content://`. |
| `blob_generic_back` | El reverso genérico de carta de la app como `FaceImage`. |
| `blob_gc` | Borra los blobs sin referencias con más de 24 h; `Busy` mientras corre un trabajo. |
| `optimize_decks`, `optimize_estimate(ids)`, `optimize_start(ids)` | Los decks con imágenes que optimizar, lo que se liberaría y el trabajo (`optimize://progress`, `optimize://done`; se cancela con `job_cancel`); `Busy` con un trabajo o una partida en marcha. |
| `app_setting_get` / `app_setting_set` | Ajustes clave/valor en SQLite (`app_settings`). |
| `cache_stats` / `cache_clear` | Tamaño de `app_cache_dir/renders` / lo borra. Nunca toca los blobs. |
| `deck_export_package` | Escribe un mazo con todas sus imágenes en un `.tapdeck`; devuelve bytes. |
| `deck_import_package` | Importa un `.tapdeck` (ids nuevos, imágenes verificadas); devuelve el `Deck`. |
| `preset_list` / `preset_save` / `preset_delete` | Presets con nombre por `PresetKind` (ajustes de impresión, etc.). |

**Cartas: Scryfall y listas** (`cards.rs`; véanse [Integración con Scryfall](Integración-con-Scryfall), [Añadir carta y variantes](Añadir-carta-y-variantes), [Explorador de sets](Explorador-de-sets))

| Comando | Función |
|---|---|
| `resolve_decklist` | Trabajo. Resuelve un `ParsedDecklist` a cartas con sus imágenes guardadas. Eventos `resolve://progress`, `resolve://done`. |
| `job_cancel` | Cancela cualquier trabajo iniciado desde `AppState::jobs` (misma implementación que `export_cancel`). Devuelve si el trabajo todavía existía. |
| `card_autocomplete` | Nombres del autocompletado de Scryfall. |
| `card_search` | Búsqueda con la sintaxis de Scryfall, como máximo 50 resultados (`CardSummary[]`); idioma y solo alta resolución opcionales. |
| `card_prints` | Todas las impresiones del nombre de una carta (selector de variantes). |
| `search_cards_page` | Una página de la pantalla Buscar (`CardFilters`, página desde 1) → `CardPage` (`cards`, `total`, `hasMore`). Sin consulta o sin resultados es una página vacía, no un error. Véase [Búsqueda de cartas](Búsqueda-de-cartas). |
| `search_card_details` / `search_card_rulings` | Los detalles de una impresión (`CardDetails`); sus aclaraciones (`CardRuling[]`). |
| `card_fetch` | Descarga una impresión y la devuelve como `DeckCard`. |
| `card_fetch_external` | Lo mismo para una carta de una fuente que no es Scryfall (`CardSourceKind`, hoy las fichas de Cockatrice). |
| `deck_tokens_detect` | Propone las fichas que faltan en un mazo (`SuggestedToken[]`); no añade nada. |
| `sets_list` / `set_cards` | Catálogo de sets; cartas de un set, opcionalmente por tipo. |
| `import_archidekt` | Importa un mazo público de Archidekt por URL. |

**Exportar** (`export.rs`; véanse [Exportación](Exportación), [Imagen y PDF](Imagen-y-PDF))

| Comando | Función |
|---|---|
| `export_pdf` | Trabajo. Exporta la instantánea de mazo dada a una ruta de PDF o a un `content://` (varios ficheros si el mazo se divide; en Android, un solo ZIP). Argumentos `deck`, `path`, `zip?` y `lang?` (el idioma de la interfaz, para la línea «Hecho con Tapete · No a la venta» del margen de cada hoja; inglés si falta o no se conoce; véase [El sello de las cartas](El-sello-de-las-cartas)). Eventos `export://progress`, `export://done`. |
| `export_estimate` | Tamaño aproximado del PDF (`bytes`, `images`, `pages`), cuántos PDF saldrán (`files`) y el aviso de memoria (`memory`, `lowMemory`); véase [Exportación](Exportación). |
| `export_calibration` | Escribe la hoja de calibración a doble cara; los textos vienen de la pantalla. |
| `export_cancel` | Cancela el trabajo de exportación. |
| `export_open` / `export_reveal` | Abren el fichero con el visor del sistema / lo muestran en su carpeta. Solo se aceptan ficheros `.pdf` o `.tapdeck` que existan (`exported_file()`); si no, `InvalidInput`. En Android `export_open` comparte el fichero en su lugar y `export_reveal` es `Unsupported`. |

**Imagen de una carta suelta** (`card_image.rs`)

| Comando | Función |
|---|---|
| `card_export_image` | Guarda una cara de una carta (frente o dorso; `deckBack` es el dorso del mazo) como imagen, la misma que imprimiría el PDF (retoques, oscurecido, carta diseñada), a los PPP de la calidad del PDF y sin sangrado, siempre con el sello de Tapete pintado. El formato sale de la extensión del fichero (PNG si no tiene; una desconocida es `InvalidInput` con `reason: format`). Devuelve la ruta escrita. Corre en `spawn_blocking`. |

**Estadísticas** (`stats.rs`; véase [Estadísticas](Estadísticas))

| Comando | Función |
|---|---|
| `deck_stats` | `DeckStats` para unas cartas y un `DeckKind` opcional, del deck entero o de una `GameList`; pide a `/cards/collection` de Scryfall solo los datos que faltan, y encola para el trabajador en segundo plano los precios que faltan en la impresión de `prices.basis`, primero la `prices.currency` en pantalla; con `prices.refresh` («Actualizar precios») todo otra vez (véase [Estadísticas](Estadísticas)). |
| `deck_list_prices` | `Vec<ListPrices>`: el precio de cada `GameList` que se le pasa sobre un deck guardado, en el mismo orden; pregunta a Scryfall una sola vez para todas. |

**Identificar y vincular cartas propias** (`identify.rs`; véase [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR))

| Comando | Función |
|---|---|
| `ocr_ready` | ¿Están descargados los modelos de OCR? |
| `card_identify` | Propone cartas de Scryfall para una imagen guardada (texto de pista y OCR opcional). |
| `identify_batch` | Trabajo. Identifica muchas imágenes; el resultado de cada una va en `identify://progress` y el final en `identify://done`. Se cancela con `job_cancel`. |
| `card_link` | Información de carta para un id de Scryfall elegido (primero la caché, luego la red, luego lo guardado para las estadísticas sin conexión). |
| `card_link_external` | Lo mismo para una carta de una fuente externa. |

**Identificar por foto** (`recognize.rs`; la lógica en `src-tauri/src/recognize/`, véase [Identificar por foto](Identificar-por-foto))

| Comando | Función |
|---|---|
| `recognize_photo` | Identifica la carta de una foto elegida o soltada (un fichero o, en Android, un `content://`). |
| `recognize_live_open` / `recognize_live_close` / `recognize_live_torch` | El escáner en vivo (solo Android): abrirlo baja los modelos de OCR si faltan y enciende la cámara, y lo que se ve y se reconoce llega por un `Channel`; cerrarlo (aunque no estuviera abierto); encender o apagar la linterna (`false` si no hay). |

**Índice de nombres y temas** (`sources.rs`, `themes.rs`; véanse [Fuentes externas](Fuentes-externas), [Temas y skins](Temas-y-skins))

| Comando | Función |
|---|---|
| `names_index_info` / `names_index_download` / `names_index_remove` | Estado, descarga (emite `names://progress`) y eliminación del índice de nombres en varios idiomas de MTGJSON. |
| `themes_catalog` | El registro de tweakcn. |
| `theme_fetch` | Un tema por id o enlace, para previsualizarlo. |
| `theme_install` / `themes_installed` / `theme_remove` | Instalar (CSS + letras), listar y quitar temas de tweakcn. |
| `themes_open_community` | Abre la galería de la comunidad de tweakcn en el navegador. |

**Iconos** (`icons.rs`; véase [Iconos](Iconos))

| Comando | Función |
|---|---|
| `icons_collections` | Todas las colecciones visibles de Iconify (`IconCollection { prefix, name, total, category }`), en caché una semana. |
| `icons_names(prefix)` | Los nombres de una colección, en caché una semana. |
| `icons_search(text)` | Busca por nombre en todas las colecciones (hasta 999 ids). |
| `icons_data(ids)` | `{ id: IconData { body, vb } }` de los iconos pedidos (memoria, elegidos en disco o la API); los cuerpos SVG peligrosos se descartan. |
| `icons_choose(id)` | Guarda un icono elegido en `app_data_dir/icons/chosen.json` para verlo sin red; `NotFound` si no existe. |

**Diseñador de cartas** (`design.rs`; véanse [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador), [Motor del diseñador](Motor-del-diseñador), [Packs de marcos](Packs-de-marcos))

| Comando | Función |
|---|---|
| `design_draft` | Borrador de diseño para una carta del mazo (instantánea mecánica EN/ES, nombres originales, siguiente número libre del pie). |
| `packs_missing(deckId)` | Los marcos descargables que pide el deck guardado (con las colecciones de ahora) y no están en este equipo: la pantalla ofrece un botón para bajarlos. |
| `collection_list` / `collection_save` / `collection_delete` | Colecciones de diseño. |
| `fonts_list` / `font_import` / `font_remove` | Letras propias. |
| `packs_list` / `pack_import` / `pack_remove` | Packs de marcos. |
| `fonts_free_list` / `font_free_download` | Catálogo de letras libres (OFL) y su descarga. |
| `original_info` / `original_download` | Estado y descarga de los marcos «Original» (emite `original://progress`). |
| `packs_downloadable_list` / `pack_downloadable_download` | Packs descargables y su descarga (emite `packs://progress`). |
| `pack_extra_use` | Copia un extra de un pack (reverso, ficha, carta terminada) al almacén de blobs. |
| `symbols_status` | Estado de los símbolos de maná; los descarga si faltan o están caducados (`refresh`). |
| `design_register` | Registra el diseño que se está editando para `tapimg://…/d/<hash>/<width>`; devuelve el hash. |
| `design_overlay` | La carta sin ilustración más la ventana de la ilustración (`tapimg://…/c/…`), para mover la ilustración en vivo; `null` para cartas compuestas o grandes. |
| `design_fit_report` | Avisos: texto que no cabe, símbolos o letras que faltan. |
| `design_structure` | Cómo está maquetada una cara (layout y texto dividido) para el editor. |
| `design_suggest_translation` | Sugerencia experimental de traducción para una cara. |
| `design_drafts_for_deck` | Trabajo. Borradores para todas las cartas sin diseñar. Eventos `design://progress`, `design://done`. |
| `design_complete_lang` | Trabajo. Completa un idioma de diseño en las cartas diseñadas del mazo: baja las letras CJK si es japonés, coreano o chino y la impresión que le falte a cada carta. Cada carta hecha llega por `designlang://progress` y el final por `designlang://done`; se cancela con `job_cancel`. |
| `design_export_png` | Trabajo. Exporta las cartas diseñadas como PNG a una carpeta, cada una con el sello de Tapete en su idioma. Eventos `designpng://progress`, `designpng://done`. |
| `design_save` / `design_remove` | Aplicar un diseño a una carta (miniatura al almacén de blobs) / revertir la carta. |
| `design_rerender` / `design_renumber` | Refrescar miniaturas caducadas / renumerar los diseños según el orden del mazo; devuelven las cartas que han cambiado. |
| `art_from_clipboard` / `art_from_blob` / `art_from_scryfall` / `art_from_card` | Obtener la ilustración: portapapeles del sistema, fichero guardado, `art_crop` de Scryfall, recorte de una carta existente (fracciones 0–1). |

**Mesa de juego** (`table.rs`; la lógica en `src-tauri/src/table/`, véase [Mesa de juego](Mesa-de-juego))

| Comando | Para qué |
|---|---|
| `table_start` | Trabajo. Prepara los decks de una `TableConfig` y abre la partida. Eventos `table://progress`, `table://done`. |
| `table_resume` | Trabajo. Sigue la partida guardada y vuelve a preparar las imágenes que falten en la caché. Mismos eventos. |
| `table_state` | `TableState { open, deckIds, savedGame }`: si hay una partida abierta y, si no, el resumen de la guardada. |
| `table_subscribe` | Recibe un `Channel<TableMessage>`; manda la vista entera y, desde ahí, un parche por evento. |
| `table_view` | La `TableView` entera (cuando un parche llega fuera de orden), sin el registro. |
| `table_action` | Manda una `Action` (opcionalmente `asPlayer`, otro jugador local); el cambio llega por el canal y un rechazo es `Rejected` (`spectator` para un espectador). |
| `table_view_as` | En una partida local de varios, pasa a mirar (y a jugar como) otro jugador; `Rejected` `online` en red. |
| `table_match`, `table_change_deck`, `table_next_game` | El marcador del «al mejor de» (y si se puede cambiar de mazo), cambiar el mazo o la lista de un jugador entre partidas y abrir la siguiente. `table_change_deck(player, deckId, list)` es un trabajo (`table://progress`, `table://done`) que se comprueba antes de preparar el mazo; en una partida en red cada jugador cambia solo su mazo, y un invitado se lo manda al anfitrión y espera hasta 10 s (si no, `Network` `no_reply`). Rechazos: `not_yours`, `guest`, `unfinished`, `no_decks`, `deck_change_off`, `match_over`. No hay banquillo. |
| `table_summary` | El `GameSummary` de la partida abierta (puestos, rondas, duración), contado por `table_engine::summarize` a partir del registro. |
| `deck_games` | `DeckHistory` de un deck: sus partidas terminadas (`GameRow`), las victorias y los ids de las partidas. |
| `all_games` | `GeneralHistory`: una página de todas las partidas terminadas de todos los decks (`limit`, `from`), con el total y las victorias. |
| `game_delete` | Borra una partida del historial junto con su repetición. |
| `replay_open` | Abre una partida del historial como repetición en su propia sesión (`ReplayView`); `Rejected` `game_is_open` con una partida abierta, `no_log` sin registro, `Unsupported` con `version` si viene de un catálogo más nuevo. |
| `replay_current`, `replay_seek`, `replay_leave` | Repetir la partida que acaba de terminar, en su sitio (`Rejected` `unfinished` si no ha terminado); ir a un punto (`pos`, `asPlayer`); salir de la repetición (vuelve a la partida terminada o, si se abrió desde el historial, cierra la mesa). Mientras se repite, `table_action` es `Rejected` `replay` salvo el chat y los avisos rápidos; en red, lo que hacen los demás jugadores se sigue aplicando a la partida de verdad. |
| `replay_missing_images` | Las impresiones de Scryfall de las cartas de la repetición cuya imagen propia no está en este equipo, para enseñarlas con su original (vacío con una sala abierta) |
| `table_save` | Guarda la partida ya (al salir de la pestaña, al cerrar la ventana). |
| `table_leave` | Sale de la mesa: con `save` la partida queda guardada; sin él, se borra el fichero. |
| `table_card_info` | El texto de reglas de una carta que quien mira puede ver («Inspeccionar»). |
| `table_scryfall_origin` | Un `CardOrigin` para una carta o ficha de Scryfall que no está en el deck (baja sus imágenes). |
| `table_sparring_card` | El `CardOrigin` de una de las cartas del rival fantasma del sparring, por su nombre (solo nombres de su lista; si no, `InvalidInput`). |
| `table_originals` | Pone en marcha «Originales en mi idioma»: para las cartas con vínculo a Scryfall que se le dan (≤ 1.000) busca la impresión en el idioma de la interfaz y contesta cada una por `table://originals`. Solo pantalla. |
| `table_lists` | `DeckGameLists { lists, counted, missing }` de un deck: sus listas para jugar, cuántas cartas cuentan sin lista y los nombres de la lista que no se encontraron. |
| `table_list_cards` | Las copias elegibles del deck con sus datos (`ListCard`, de Scryfall o del diseño) para el editor. |
| `deck_missing_note` | Apunta las líneas que una carga no encontró, en vez de las de antes (`replace`) o detrás de ellas; sin líneas y con `replace`, las olvida. |
| `table_list_check` | Los `ListWarning[]` de una lista para un formato (avisos o que impiden, véase [Mesa de juego](Mesa-de-juego)). |
| `table_list_save` / `table_list_delete` | Guarda (crea o sustituye; la devuelve con su id) o borra una lista para jugar. `table_start` rechaza un deck que necesita lista y no la tiene (`InvalidInput`, `reason: missing_list`) o una lista que no vale (`reason: list`). |
| `table_playmat_get` / `table_playmat_set` / `table_playmat_settings` | El tapete de un deck (`deck: null` = el general): leerlo, ponerlo o quitarlo, cambiar solo el velo y el desenfoque. Los dos comandos que lo cambian reciben `look: PlaymatLook` (`veil`, `blur`, `veilRadius`, `blurRadius`), que Rust mete en su rango. |
| `table_playmat_in_game` | Con una partida abierta, lleva a ella el tapete que tiene ahora el deck (el suyo o el general) con `Action::ChangePlaymat`, para que lo vean los demás jugadores; nada si no hay partida o no cambió. El velo y el desenfoque no viajan. |
| `table_dice_get` / `table_dice_set` / `table_dice_image` | El aspecto de los dados y la moneda del jugador (`DiceLookView`): leerlo, guardarlo (con los colores comprobados), poner o quitar la imagen propia. |

**Juego en red con un código directo** (`net.rs`; la lógica en `src-tauri/src/net/`, véase [Juego en línea](Juego-en-línea))

| Comando | Para qué |
|---|---|
| `net_identity` / `net_identity_set` | La `Identity` con la que se juega en red (clave pública, apodo, avatar); cambiar el apodo y el avatar (una huella de blob o ninguno). |
| `net_identity_export` / `net_identity_import` | Guardar la identidad de la instalación en un fichero / sustituirla por una exportada antes. Importar es `Busy` (`reason: game_open`) con una partida, una partida mirada o una sala por código abiertas; además pone a cero lo del servidor de amigos de la clave anterior (`friends::sync_now::key_replaced`); un fichero que no es una identidad es `InvalidInput` `identity`. |
| `net_state` | `NetState { role, code, room, started, canHandOver }`: si esta app es anfitrión, jugador o espectador, el código para invitar (solo el anfitrión), quién hay en la sala (solo el anfitrión; el invitado lo recibe por `net://notice`; cada fila lleva un `id` para elegir asientos y equipos) y, para el anfitrión, si al salir ahora la partida pasa a otro jugador (`canHandOver`) en vez de cerrarse. |
| `net_create` | Abre una partida en red como anfitrión: levanta el nodo, atiende a quien llegue con el código y lo devuelve (`TP1-…`). `Busy` `game_open` si ya hay una partida abierta. |
| `net_join` | Trabajo. Se une con una `JoinRequest` (código, apodo, rol, deck, lista, formato): prepara el deck (si juega) y conecta. Eventos `table://progress`, `table://done`; un rechazo del anfitrión es `Rejected` con su `reason`. |
| `net_nickname` | Cambia el nombre de esta app en la sala de espera: el anfitrión se lo dice a todos al momento, un invitado se lo pide al anfitrión (`ToHost::Nickname`). `NotFound` `no_room` sin sala. |
| `net_host_deck` | El anfitrión cambia el nombre del deck con el que se le ve en la sala de espera (`None`: ninguno). `NotFound` `no_room` si no hay sala o ya empezó. |
| `net_deck` | Trabajo. Un invitado cambia el deck (y la lista) con el que juega en la sala de espera: lo prepara y se lo manda al anfitrión. Eventos `table://progress`, `table://done`. |
| `net_rejoin_info` | La partida en red de la que este invitado se cayó y a la que puede volver (`Option<RejoinInfo>`: apodo y hora), de `net/rejoin.rs`. |
| `net_rejoin_forget` | Olvida esa partida. |
| `net_rejoin` | Trabajo. Se vuelve a unir a esa partida con su código, como jugador sin deck (el anfitrión reconoce el nodo y le devuelve el asiento); también con la mesa abierta tras perder la conexión. `NotFound` `no_rejoin` si no la hay; un `Rejected` del anfitrión la olvida. |
| `net_start` | Trabajo. El anfitrión empieza la partida con los de la sala que trajeron deck; `config` lleva primero al anfitrión (y su deck) y, tras él, lo que el anfitrión eligió de cada invitado (color y equipo) en el orden de `guests`, los ids de la sala (`RoomMember.id`) por asiento; si no son exactamente los jugadores con deck de la sala, `Rejected` `room_changed`. En red no hay sparring. Mismos eventos. `NotFound` `no_room` si no hay una sala sin empezar. |
| `net_leave` | Sale de la partida en red (en la sala o empezada): el anfitrión la cede a otro jugador si puede (`Host::leave`) y, si no, la cierra para todos; el invitado se despide. La mesa la cierra `table_leave`. |
| `net_kick(player)` | El anfitrión expulsa al jugador de ese asiento: cierra su conexión, lo rechaza desde entonces y, en una partida empezada, elimina el asiento. `Rejected` `not_host` si esta app no es la anfitriona, `NotFound` si el asiento no tiene nodo. |
| `table_ghost`, `table_signal` | Movimiento en vivo: mandan un fantasma (carta o cursor, coordenadas 0–10.000) o un aro de 2 s como datagramas; el anfitrión pone el remitente y limita el ritmo. Sin partida en red, o como espectador, no hacen nada. |

**Amigos y mensajes** (`friends.rs`; la lógica en `src-tauri/src/friends/`, véase [Amigos y mensajes](Amigos-y-mensajes))

Todo comando que habla con el servidor falla con `InvalidInput` `friends_off` hasta que la persona acepta (`friends_enable`); las negativas del propio servidor llegan como `Server` con `params.code` (véase [Modelo de errores](#modelo-de-errores)).

| Comando | Para qué |
|---|---|
| `friends_state` | El último `FriendsState` conocido (sin llamar al servidor). |
| `friends_enable` / `friends_disable(deleteOnServer, deleteLocal)` | Aceptar usar el servidor (arranca el bucle de sincronización y sincroniza una vez) / dejar de usarlo, y si se quiere borrar la clave en el servidor (`DELETE /me`) y las conversaciones de aquí. |
| `friends_sync` | Sincroniza ya; devuelve el estado nuevo. |
| `friends_request(code)` | Pide amistad con un código (`TAP-…` suelto, un enlace `/friend/` de la web o `tapete://amigo/`); `pending` o `accepted`. `InvalidInput` `code` si no lo es. |
| `friends_qr` | QR en SVG de mi enlace de amigo (`https://…/friend/<código>`), o `null` antes de darse de alta. |
| `friends_respond`, `friends_remove`, `friends_block`, `friends_report`, `friends_new_code` | Aceptar o rechazar una solicitud, quitar un amigo, bloquear o desbloquear, denunciar, pedir un código de amigo nuevo. Quitar o bloquear olvida también la conversación de aquí. |
| `friends_send(key, text)` / `friends_invite(key, code)` / `friends_retry(id)` | Mandar un texto (≤ 2000 caracteres; `empty`, `message_too_long`), una invitación (el código directo por `relay_only`; `no_relay`) o volver a mandar uno fallido. Devuelven `SendResult { message, error }`: el mensaje tal como quedó guardado y, si lo hubo, el rechazo del servidor. |
| `friends_conversation`, `friends_mark_read`, `friends_verify` | Pasar páginas de una conversación, marcarla leída, marcar el número de seguridad como comprobado (también quita el aviso de clave cambiada). |
| `friends_personal(key, alias, note)` | Pone (vacío quita) el nombre con el que veo a un amigo y mi nota sobre él, solo en este equipo; devuelve el estado nuevo. |
| `friends_typing(key)` | «Estoy escribiendo» a un amigo: el servidor lo pasa al momento si está conectado. La pantalla lo manda como mucho cada 3 s mientras se escribe; un fallo no importa. |
| `friends_status_set(status)` | Lo que mis amigos ven de mí (`MyStatus`: estado, mensaje, si se enseña la partida); devuelve el estado nuevo. Si el servidor lo rechaza, se queda como estaba; sin red se guarda y se dice después. |
| `friends_activity` | Se está usando la app (como mucho cada 30 s); tras 10 minutos sin ello, «Ausente». Por sí solo no llama al servidor. |
| `friends_pace(chatOpen)` | Sincronizar cada 10 s con una conversación abierta, cada 60 s si no. |
| `friends_texts(texts)` | Las plantillas traducidas de los avisos (Rust no escribe prosa). |
| `friends_privacy` | Abre la política de privacidad del servidor en el navegador del sistema. |

**Pasar decks entre equipos** (`transfer.rs`; la lógica en `src-tauri/src/transfer/`, véase [Pasar decks](Pasar-decks))

| Comando | Función |
|---|---|
| `transfer_receive_open` / `transfer_receive_state` / `transfer_receive_close` / `transfer_receive_cancel` | «Recibir»: abrirlo (levanta el nodo de iroh compartido si hace falta; devuelve el `ReceiverState` con el código `TPD1-`, su QR y el código de seis cifras), leer su estado, cerrarlo o cancelar lo que se esté recibiendo. Los cambios llegan como el evento `transfer://receiver`. |
| `transfer_answer_request(accept)` / `transfer_respond(decisions)` | Aceptar o rechazar a un equipo de la red local que quiere enviar; contestar, deck por deck, qué hacer con la oferta (`Decision`: cuánto coger y, si el mismo deck ya existe, `Resolution`). |
| `transfer_nearby_search` / `transfer_nearby_stop` | Buscar equipos cerca con «Recibir» abierto (mDNS; en Android toma el bloqueo de multicast de la Wi-Fi); la lista llega como `transfer://nearby`. |
| `transfer_share_code(text)` | Ofrece el código de «Recibir» a otra app con el selector del sistema. El texto tiene que ser un código `TPD1-` válido. Solo en Android; fuera, `Unsupported`. |
| `transfer_code_check(text)` | Comprueba un código `TPD1-` pegado o leído antes de enviar. Uno de partida (`TP1-`) pegado aquí da `InvalidInput` con `reason: game_code`; y uno de deck pegado donde va el de partida (`net_join`) da `deck_code`, que tiene frase propia. Véase [Modelo de errores](#modelo-de-errores). |
| `transfer_name` / `transfer_name_set(name)` | El nombre de este equipo al pasar decks; vacío vuelve al del sistema. Asíncronos: en Android preguntan al plugin de Kotlin. |
| `transfer_send(destination, decks, mode)` / `transfer_send_cancel` / `transfer_sender_state` / `transfer_sender_forget` | Enviar decks a un `TransferTarget` (equipo cercano o código); vuelve al momento y el avance llega como `transfer://sender`. |
| `transfer_complete(deckId)` | Trabajo (un id, con `transfer://images-progress` y `transfer://images-done`): baja las imágenes que le faltan a un deck recibido como «solo originales». |
| `deck_package_info`, `deck_package_save`, `deck_package_share` | Tamaño del `.tapdeck` de un deck en cada `PackageMode` (`original`, `optimized`, `withoutProxies`); guardarlo (una ruta o un `content://`) o compartirlo con otra app en uno de ellos. |
| `package_read`, `package_import` | Leer un `.tapdeck` sin importarlo (qué trae y si ya hay el mismo deck aquí) / importarlo con lo que eligió la persona; `InvalidInput` `choice` si no eligió nada y `missing_resolution` si el deck ya existe y no se dio resolución. |

**Enlaces de invitación** (`src-tauri/src/deep_link.rs`)

| Comando | Para qué |
|---|---|
| `deep_link_pending` | El `IncomingLink` (`join` con un código `TP1-`, o `friend` con un código `TAP-`) del enlace `tapete://` o `proxybuilder://` con el que arrancó la app, una vez (después, `null`). Los enlaces que llegan más tarde vienen como el evento `link://incoming`. |
| `deep_link_invitation` | El enlace de invitación de la web de un código directo (`https://tapete.zodhub.app/join/<código>`, solo el relé, sin IP: `relay_only`); el que dan «Copiar enlace» y «Compartir». `InvalidInput` si el código no se entiende o no lleva relé. |
| `deep_link_friend` | El enlace de amigo de la web de un código de amigo (`…/friend/<código>`), o `null`. |

### Síncrono frente a asíncrono

Los comandos `fn` normales son síncronos y deben ser baratos (consultas a SQLite, `layout::plan`). Los comandos `async fn` esperan la red o delegan el trabajo. El trabajo pesado de CPU se delega de forma explícita: `export_pdf` usa `tauri::async_runtime::spawn_blocking`; el diseñador envuelve los renders en un ayudante que se ejecuta en un hilo aparte (`commands/design.rs`, `on_thread`). **Deducido:** como Tauri ejecuta los comandos síncronos normales en el hilo principal, mantenerlos baratos importa para la capacidad de respuesta de la interfaz; consulta la documentación de Tauri al añadir un comando síncrono pesado.

## Modelo de errores

### `AppError`

Definido en `src-tauri/src/error.rs`:

```rust
pub struct AppError { pub code: ErrorCode, pub params: BTreeMap<String, String> }
impl AppError { pub fn new(code) -> Self; pub fn with(self, clave, valor: impl ToString) -> Self }
pub type AppResult<T> = Result<T, AppError>;
```

Deriva `Serialize` y `TS`, así que un `invoke` fallido se rechaza con el objeto JSON `{ code: "InvalidInput", params: { reason: "…" } }`. Rust nunca escribe prosa para el usuario: `params` lleva datos para la frase, no un mensaje.

`ErrorCode` tiene 14 variantes:

| Código | Significado | Orígenes típicos |
|---|---|---|
| `Network` | Sin conexión o el servidor no responde; con el `reason` de `error::network_error` / `error::http_status_error` (HTTP) o `error::non_http_network_error` (iroh, mDNS), una frase por causa | `error.rs` (`network_error`, `http_status_error`, `non_http_network_error`; esta última la usa `transfer/`), que usan `scryfall/client.rs`, `sources/mod.rs`, `commands/cards.rs` (Archidekt), `ocr.rs`, `design/{free_fonts,cjk_fonts,original}.rs`; actualizador (`Reqwest`, `Network`) |
| `RateLimited` | HTTP 429 tras los reintentos | `scryfall/client.rs` |
| `NotFound` | Falta una carta, mazo, blob, tema o versión de actualización | `render.rs` `read_blob` (parámetro `blob`), `card_link`, `updater.rs` |
| `Io` | Lectura o escritura de disco | `From<std::io::Error>`, fallos de `export_open`, un `content://` que no se puede abrir (`uri_io_error` de `file_access.rs`) |
| `Db` | Error de SQLite | `From<rusqlite::Error>`, un lock envenenado es `Internal` |
| `InvalidInput` | Disparates enviados desde la pantalla | `From<LayoutError>`, `deck_list_save`, `exported_file()`, `card_export_image` (`reason: format`), listas para jugar (`missing_list`, `list`, `unnamed_list`), en red (`code`, `deck`, `identity`), un código de la clase equivocada (`deck_code`, `game_code`, `net/code.rs`), pasar decks (`choice`, `missing_resolution`, `offer_too_big`, `no_space`, `no_offer`, `fingerprint`, `import`), `read_bytes` de `file_access.rs` por encima de su tope (`file_too_big`) y `file_share` con una ruta fuera de la caché (`share_outside`) |
| `Cancelled` | El usuario canceló | comprobaciones del flag de `jobs` en resolver, exportar, identificar, PNG, lote de diseño; `PdfError::Cancelled`; `AuthenticationFailed` del actualizador |
| `Pdf` | No se pudo construir el PDF | `From<PdfError>`, errores de imagen de krilla en `export_pdf` |
| `Image` | Imagen ilegible o demasiado grande | `From<ImagingError>`, `From<ProbeError>` |
| `Unsupported` | Formato de fichero no aceptado, o algo que solo existe en otra plataforma | `ImagingError::Unsupported`, `ProbeError::Unsupported`; `table/saved_game.rs` con `reason: version` para una partida guardada o una repetición de un catálogo más nuevo; `android.rs` fuera de Android (`detail: android`), `export_reveal` sobre un `content://` (`detail: content`), `chooseExportFolder` en un móvil (`detail: folder`, lanzado en la pantalla) y, en Android, `reason: install_permission` cuando el sistema aún no deja a esta app instalar paquetes (véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)) |
| `Busy` | Un trabajo, o una partida abierta en la mesa, impide esto ahora (`reason: game_open` cuando es la partida o una sala en red) | `blob_gc`, `optimize_start`, `update_install`, `net_create`, `net_join`, `net_rejoin`, `net_identity_import` y las guardas del lado de JS |
| `Internal` | Inesperado (error de programación, pool de hilos fallido, lock envenenado) | varios `map_err` |
| `Rejected` | La mesa de juego no acepta esa acción. `params.reason` es el `Rejection` del motor (`NotFound`, `NotPermitted`, `EmptyZone`, `OutOfTurn`, `Limit`, `NotAllowed`, escrito con `{:?}`; las grafías de la 4.1 se siguen leyendo por alias) o un motivo de la capa de la app en snake_case: la sesión (`replay`, `as_other`, `online`, `missing`, `not_host`), el encuentro al mejor de (`guest`, `no_match`, `unfinished`, `match_over`, `swap`, `not_yours`, `no_decks`), la repetición (`game_is_open`, `no_log`, `unfinished`, `not_a_replay`), un espectador que actúa (`spectator`), un anfitrión de código directo sin la mayoría (`no_majority`) y el rechazo del anfitrión a un invitado (`code`, `version`, `full`, `started`, `no_deck`, `too_fast`, `no_game`, `kicked`, `not_active`…) | `table/session.rs` (`impl From<Rejection> for AppError`), `table/matches.rs`, `table/replay.rs`, `commands/table.rs` (`table_action`, `replay_open`, `replay_current`, `table_card_info`), `net/guest.rs`, `net_kick` |
| `Server` | El servidor de amigos de Tapete ha dicho que no; `params.code` es el código del servidor (`clock_skew`, `friend_code_not_found`, `not_friends`, `recipient_inbox_full`, `rate_limited`, `app_outdated`, `maintenance`…), con los `params` del servidor; la app también lo usa para `not_friends` y `bad_encryption_key` vistos en local | `friends/client.rs`, `friends/sync_now.rs`, `commands/friends.rs` |

Claves de parámetros usadas en toda la app (contadas con grep): `detail` (detalle técnico libre, la más común), `reason` (motivo para máquinas como `card_does_not_fit`, `invalid_settings`, `too_large`, `corrupt`), `status` (estado HTTP), `blob`, `url`, `file`, `deck`, `card`, `token`, además de las claves de la carga de packs (`style`, `slot`, `missing`, `color`, `version`). **Trampa conocida:** casi ninguna frase de `src/lib/errors.ts` contiene `{placeholders}`, así que estos parámetros no suelen mostrarse al usuario; son para registros, tests y textos futuros. La excepción es `status` en las frases de `Network` `refused` y `status`.

### Errores de `tapete-core` y su conversión

`tapete-core` no conoce `AppError`. Cada módulo tiene un enum de `thiserror` y la app convierte con `From`:

| Error del core | Definido en | Convertido en | Se convierte en |
|---|---|---|---|
| `LayoutError` (`CardDoesNotFit`, `InvalidSettings`) | `tapete-core/src/layout/mod.rs` | `src-tauri/src/error.rs` | `InvalidInput` + `reason` |
| `ImagingError` (`Unsupported`, `Corrupt`, `TooLarge`, `Encode`) | `tapete-core/src/imaging/mod.rs` | `src-tauri/src/render.rs` | `Unsupported`; `Image` + `reason=too_large`; `Image` + `detail` |
| `ProbeError` (`Unsupported`, `Corrupt`) | `tapete-core/src/imaging/probe.rs` | `src-tauri/src/store/blobs.rs` | `Unsupported`; `Image` + `reason=corrupt` |
| `PdfError` (`Geometry`, `Image`, `Write`, `Cancelled`) | `tapete-core/src/pdf/mod.rs` | `src-tauri/src/commands/export.rs` | `Cancelled`; en otro caso `Pdf` + `detail` |
| `PackError` | `tapete-core/src/design/pack.rs` | `src-tauri/src/design/resources.rs` → `pack_error` | claves del pack (`missing`, `style`, `slot`, `color`, `version`) |
| `DesignError` | `tapete-core/src/design/mod.rs` | capa de aplicación del diseñador | **Deducido:** se convierte en los puntos de llamada con `map_err` (no leído entero) |
| `LineError` | `tapete-core/src/decklist/mod.rs` | no es un tipo de error en el puente | Se serializa dentro de `ParsedLine`; la pantalla muestra un texto por variante |

También en el crate de la app: `From<std::io::Error>` (`Io`) y `From<rusqlite::Error>` (`Db`) en `error.rs`; el actualizador convierte `tauri_plugin_updater::Error` en `updater.rs` → `error()`.

Ambos crates prohíben `unwrap()`/`expect()` fuera de los tests (`#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]`), así que los fallos deben fluir hacia estos tipos.

### Traducción en la interfaz

`src/lib/errors.ts`:

- `TEXTS: Record<ErrorCode, string>` tiene una frase fuente en inglés por código, envuelta en `markForTranslation(...)` para que las herramientas de i18n (`pnpm i18n`) la vean; los demás idiomas salen de `src/i18n/<código>/`. El tipo `Record<ErrorCode, …>` hace que el compilador falle si Rust añade un código que la pantalla no cubre (tras `pnpm bindings`).
- `isAppError(e)`: objeto cuyo `code` es una clave de `TEXTS`. Los rechazos de `invoke` son `unknown`, y un objeto JS plano como `{ code: "Busy", params: {} }` cumple, que es como el frontend lanza `Busy` por su cuenta.
- `REASONS: Partial<Record<ErrorCode, Record<string, string>>>`: una frase propia para los motivos conocidos de un código, buscada por `params.reason` o, si no hay, por `params.code`. Hoy `Rejected` tiene una por variante de `Rejection`, además de los rechazos del anfitrión (véase más abajo) y de `game_is_open`, `no_log`, `unfinished`, `room_changed`, `not_yours`, `no_decks`, `swap` y `replay` (encuentro, historial y repetición de partidas); `InvalidInput` tiene los motivos de las listas para jugar (`missing_list`, `list`, `unnamed_list`) y `code`, `deck`, `identity`, además de los de amigos (`friends_off`, `message_too_long`, `empty`, `no_relay`); `Unsupported` tiene `version`, `camera`, `camera_permission` e `install_permission` (Android: «Android necesita tu permiso para instalar la actualización: se ha abierto su ajuste…»); `InvalidInput` tiene además `deck_code` (el código de «Recibir un deck», `TPD1-`, pegado donde va el de una partida); `Busy` tiene `game_open` («Hay una partida abierta: termínala o sal de la mesa para actualizar.», escrita para la actualización pero que sale también cuando se rechaza un comando de red por lo mismo); y `Server` tiene una por código del protocolo. Los motivos sin entrada (`as_other`, `online`, `missing`, `not_a_replay`, `guest`, `no_match`, `match_over`) enseñan la frase general del código. Un motivo desconocido cae en la frase general del código, así un motor más nuevo nunca enseña un motivo en crudo.
- `errorMessage(e, t)`: `AppError` → `t(REASONS[code][reason] ?? TEXTS[code], params)`; `Error` → su mensaje; cualquier otra cosa → `String(e)`.
- `useLang().message(e)` (`src/components/language-provider.tsx`) es `errorMessage` ligada al `t` activo. Las pantallas llaman a `message(e)` en los bloques `catch` y lo muestran en un toast o en línea.

Lo vigilan `src/lib/__tests__/errors.test.ts` y el test de Rust `error_travels_as_code_and_data` en `error.rs`.

### Errores dentro de los trabajos

Un comando de trabajo nunca se rechaza por fallos del trabajo; su evento `done` lleva `error: AppError | null` junto a `result`. El frontend comprueba `d.error` y trata `Cancelled` como un resultado silencioso (`src/features/decklist/actions.ts` → `resolveDecklist` devuelve `null`; `src/features/export/actions.ts` → `exportTo` anuncia «Exportación cancelada»).

### Motivos del juego en línea

Los textos de `src/lib/errors.ts::REASONS` cubren también el juego en red: `Network` con `reason` `no_reply` o `disconnected`; `NotFound` `no_room`; `InvalidInput` `code` (un código directo que no se entiende), `deck` e `identity` (un fichero importado que no es una identidad); `Rejected` del host (`code`, `version`, `full`, `started`, `no_deck`, `too_fast`, `spectator`, `no_game`, `kicked`, `not_host`, además de los motivos del motor; el rechazo de una acción mandada después le llega a un invitado como `TableMessage::Rejection`, no como el error de `table_action`); y todos los códigos del servidor de amigos en `Server`. `online` y `as_other` (mirar o actuar como otro jugador en red) no tienen frase propia. Los avisos de la red van como eventos (`net://notice`), no como errores. Ver [Juego en línea](Juego-en-línea).

Los fallos de HTTP corriente (Scryfall, Archidekt, fuentes externas, descargas) montan su error `Network` con `crate::error::network_error(reqwest::Error)` o `crate::error::http_status_error(StatusCode)`, nunca a mano, para que la pantalla los distinga: `connection` (no se pudo conectar: revisar la conexión, el cortafuegos o el antivirus), `timeout` (se pasó el plazo), `response` (una respuesta que la app no entiende), `refused` (401/403, con `{status}`: suele ser una VPN, un proxy o la red bloqueada) y `status` (cualquier otro estado de error, con `{status}`). Las dos funciones escriben además una línea `warn` en `tapete.log` con el host y la cadena entera de causas, que es lo que hay que pedir cuando alguien cuenta un problema de red. Los fallos de red que no son de HTTP (las conexiones de iroh y el mDNS de [Pasar decks](Pasar-decks)) usan en cambio `crate::error::non_http_network_error(reason, Option<&dyn Error>)`: el mismo `Network` con `reason` y, con un error de fondo, la misma cadena de causas en el registro y en `detail`; sin él (un plazo, un rechazo del otro lado) solo se apunta el motivo. El código sigue siendo `Network`, así que los reintentos y los `matches!(e.code, ErrorCode::Network | …)` siguen funcionando. Ver [Integración con Scryfall](Integración-con-Scryfall).

## Bindings de ts-rs

Los tipos compartidos derivan `TS` y llevan `#[ts(export)]`; algunos también `#[serde(rename_all = "camelCase")]`. Hay 337 ficheros generados en `src/bindings/` (no se editan; la cabecera lo dice).

- `pnpm bindings` ejecuta `cargo test --manifest-path src-tauri/Cargo.toml --workspace export_bindings`. ts-rs genera un test `export_bindings_<Type>` por cada tipo exportado, y al ejecutar los tests se escriben los ficheros.
- El directorio de salida lo fija `.cargo/config.toml` en la **raíz del repo**: `TS_RS_EXPORT_DIR = { value = "src/bindings", relative = true }`. Tiene que estar en la raíz, no en `src-tauri/.cargo/`, porque Cargo lee la configuración del directorio desde el que se lanza, y los scripts de pnpm se lanzan desde la raíz.
- Los campos `u64`/`i64` usan `#[ts(type = "number")]` (p. ej. `ExportResult.bytes`, `SaveResult.updatedAt`) para evitar `bigint`.
- Los comentarios de doc de los tipos de Rust se copian a los ficheros `.ts` (véase `AppError.ts`).
- `ErrorCode` es una unión de cadenas; `AppError.params` es `{ [key in string]: string }`.
- El CI ejecuta `pnpm check` (que incluye `tsc --noEmit`), así que un binding desactualizado que ya no coincide con `Commands` rompe la compilación. Véase [Tests y CI](Tests-y-CI).

## Trabajos largos y eventos de progreso

### Lado de Rust

`src-tauri/src/jobs.rs` → `Jobs` (campo `AppState.jobs`):

| Método | Comportamiento |
|---|---|
| `register()` | Reserva el siguiente id `u32` (contador atómico) y un flag de cancelación `Arc<AtomicBool>`; devuelve ambos. |
| `cancel(id)` | Activa el flag; `false` si el trabajo ya no existe. |
| `unregister(id)` | Quita el trabajo; el trabajo la llama al terminar. |

Por separado, `AppState::start_job()` devuelve una guarda `RunningJob` (RAII, contador `running_jobs`); `AppState::is_busy()` es verdadero mientras viva alguna guarda. Sirve para que la GC de blobs y las instalaciones del actualizador nunca se ejecuten bajo un trabajo largo. Las guardas las mantienen `resolve_decklist`, `export_pdf`, `identify_batch`, `design_drafts_for_deck`, `design_complete_lang`, `design_export_png`, `names_index_download`, `card_fetch`, `card_fetch_external`, `deck_tokens_detect`, `table_start`, `table_resume`, `net_join`, `net_rejoin`, `net_start`, `net_deck` (busca `.start_job()` con grep). `is_busy()` también es verdadero mientras hay una partida abierta en la mesa (`AppState::has_game()`), porque una actualización reiniciaría la app en mitad de ella.

Forma canónica de un comando de trabajo (de `resolve_decklist` y `export_pdf`):

1. `let (job_id, cancelled) = state.jobs.register();`
2. Lanzar (`tauri::async_runtime::spawn` o `spawn_blocking`) y mantener `let _job_guard = state.start_job();`
3. Ejecutar, llamando a `app.emit("<name>://progress", XProgressEvent { job_id, … })`, comprobando `cancelled.load(...)` entre pasos y devolviendo `Cancelled`.
4. `state.jobs.unregister(job_id)` y después `app.emit("<name>://done", XDoneEvent { job_id, result, error })`.
5. Devolver `job_id` al instante.

La cancelación es cooperativa: no se mata nada; el trabajador comprueba el flag. Tanto `job_cancel` como `export_cancel` llaman a `jobs.cancel`.

### Eventos

| Evento | Payload (`src/bindings/`) | Emitido por | Escuchado por |
|---|---|---|---|
| `resolve://progress` / `resolve://done` | `ResolveProgressEvent { jobId, progress }` / `ResolveDoneEvent { jobId, result, error }` | `resolve_decklist` | `features/decklist/actions.ts` mediante `runJob` |
| `export://progress` / `export://done` | `ExportProgressEvent { jobId, phase (prepare/compose/write), done, total }` / `ExportDoneEvent` | `export_pdf` | `features/export/actions.ts` |
| `identify://progress` / `identify://done` | `IdentifyProgressEvent { jobId, done, total, blob, … }` / `IdentifyDoneEvent { jobId, error }` | `identify_batch` | `features/variants/batch-link.tsx` |
| `design://progress` / `design://done` | `DesignProgressEvent { jobId, done, total, … }` / `DesignDoneEvent { jobId, error }` | `design_drafts_for_deck` (`design/batch.rs`) | `features/design/batch-dialog.tsx` |
| `designlang://progress` / `designlang://done` | El mismo `DesignProgressEvent` (con la `card` hecha) / `DesignDoneEvent` | `design_complete_lang` (`design/language.rs`) | `features/design/renumber.ts` (`useJob` de tipo `language`) |
| `designpng://progress` / `designpng://done` | `DesignPngProgressEvent`, `DesignPngDoneEvent` | `design_export_png` (`design/png.rs`) | `features/design/png-dialog.tsx` |
| `table://progress` / `table://done` | `TableProgressEvent { jobId, deck, decks, doneCount, total }` / `TableDoneEvent { jobId, error }` | `table_start`, `table_resume`, `net_join`, `net_rejoin`, `net_start`, `net_deck` | `features/table/connection.ts` (`withProgress`, al que llaman también `features/table/net/net-connection.ts`) |
| `original://progress` | `{ done, total }` | `original_download` | `features/design/original-frames.ts` |
| `packs://progress` | `{ id, done, total }` | `pack_downloadable_download` | `features/design/downloadable-packs.ts` |
| `names://progress` | `{ phase, done, total }` | `names_index_download` | `features/settings/language-names.tsx` |
| `update://progress` | `{ done, total }` | `update_download` | `stores/update-store.ts` |
| `lifecycle://pause` / `lifecycle://resume` | ninguno | `lifecycle.rs` (solo Android): la app pasó a segundo plano / volvió | `lib/lifecycle.ts` (guarda el deck y la carta que se diseña) / `features/table/net/net-connection.ts` (la partida en red reconecta) |
| `deck-file://opened` | `string` (un `content://`) | `open_file.rs`, cuando otra app abre un `.tapdeck` con esta | `features/library/open-deck-file.ts` |
| `transfer://receiver`, `transfer://sender`, `transfer://nearby` | `ReceiverState`, `SenderState`, `NearbyDevice[]` | `transfer/` | `features/transfer/state.ts` |
| `transfer://images-progress` / `transfer://images-done` | `ImagesProgress` / `ImagesDone` | `transfer_complete` | `features/transfer/images.ts` |
| `link://incoming` | `IncomingLink` (`join` + código, o `friend` + código) | `deep_link.rs`, cuando un enlace `tapete://` o `proxybuilder://` llega a la app ya abierta | `features/friends/links.ts` (`useIncomingLinks`) |
| `tray://view` | `TrayView` (`table`, `library`, `deck`, `design`, `search`) | `tray.rs`, una pestaña elegida en el menú de la bandeja | `features/shell/tray-menu.tsx` (va a ella) |
| `tray://exit` | ninguno | `tray.rs`, «Salir de Tapete» en el menú de la bandeja | `features/shell/confirm-close.tsx` (guarda, pregunta si hace falta y cierra) |
| `friends://state` | `FriendsState` (todo lo de amigos) | `friends/sync_now.rs::publish` tras cada sincronización, y tras `friends_disable` o importar una identidad | `stores/friends-store.ts` |
| `friends://messages` | `string[]` (las claves de los amigos que escribieron) | `friends/sync_now.rs` cuando una sincronización trae mensajes nuevos | `features/friends/conversation.tsx` (recarga la conversación abierta) |

`original://`, `packs://`, `names://` y `update://progress` no tienen id de trabajo: pertenecen a un único comando que se espera (el propio `invoke` se resuelve cuando termina la descarga), no se pueden cancelar y se escuchan directamente con `on()`.

Algunos eventos no están en `Events` y se escuchan con `listen` de `@tauri-apps/api/event`, con el tipo puesto en la llamada:

| Evento | Payload | Emitido por | Escuchado por |
|---|---|---|---|
| `net://notice` | `NetNotice` | `net/table.rs` (avisos de la partida en red: sala, inicio, conexión, enlaces) | `features/table/net/net-connection.ts` |
| `table://originals` | `TableOriginal` (uno por carta) | `table_originals` (`commands/table.rs`) | `features/table/originals.ts` |

### Canales: la mesa de juego

La mesa de juego no usa eventos para su estado: `table_subscribe` recibe un `tauri::ipc::Channel<TableMessage>` creado en la pantalla (`new Channel()` en `src/features/table/connection.ts`, con el tipo `Channel<TableMessage>` en `Commands`). Un canal es de un solo suscriptor y entrega en orden, que es lo que necesita una ristra de parches (un parche perdido o desordenado desincronizaría la vista). La sesión lo guarda y manda `view { view, log, isNew }` (con los últimos 500 eventos que siguen contando, `Log::in_effect()`, `LOG_IN_VIEW` en `table/session.rs`), `patch { patch, event }`, `closed` o, en red, `rejection { reason }` cuando el anfitrión no aceptó una intención de esta pantalla (llega después, no como respuesta de `table_action`); un parche cuya versión no sigue a la anterior hace que la pantalla pida `table_view`. Volver a suscribirse (tras cambiar de pestaña) sustituye el canal y empieza con la vista entera. Un espectador, que no tiene sesión propia, se suscribe a la vista que mira (`AppState.spectator`, `net/spectator.rs`). Véase [Mesa de juego](Mesa-de-juego).

### Frontend: `runJob`

`src/lib/jobs.ts`:

```ts
runJob(progress, final, lanzar: () => Promise<number>, onProgress)
  : Promise<{ jobId: number; fin: Promise<DoneEvent> }>
```

Invariantes:

1. **Escuchar antes de lanzar.** Un trabajo corto puede terminar antes de que `invoke` devuelva el id; su evento final se perdería. Por eso se registran primero `on(progress)` y `on(final)`.
2. Los eventos que llegan antes de conocer el id se almacenan en un búfer (`pendingProgress`, `pendingDone`) y se reproducen cuando llega el id; los posteriores se filtran por `jobId`.
3. `fin` se resuelve con el payload de `done` (incluso cuando lleva un error); ambos listeners se quitan cuando eso ocurre. Si `launch()` lanza una excepción, se quitan los listeners y se relanza el error.

Probado en `src/lib/__tests__/jobs.test.ts`.

### `job-store` y la regla de uno a la vez

`src/stores/job-store.ts` → `useJob` guarda el resolver, el exportar, el trabajo de idioma de diseño o la preparación de la mesa en marcha (`JobKind = "resolve" | "export" | "language" | "table"`): `{ kind, jobId, phase, doneCount, total }` con `start`, `setId`, `advance`, `finish`. El pie del panel izquierdo y el botón de exportar lo leen. `resolveDecklist()` y `exportTo()` lanzan `{ code: "Busy", params: {} }` si `current` está definido: **la regla de un solo trabajo a la vez se hace cumplir en el frontend** (Rust solo cuenta los trabajos en marcha para `is_busy()`; `resolve_decklist` por sí mismo no rechaza una segunda llamada). `cancelJob()` en `actions.ts` llama a `export_cancel` para las exportaciones y a `job_cancel` en los demás casos. El lote del diseñador, la exportación a PNG y la vinculación en bloque usan `runJob` desde sus propios diálogos sin `useJob`.

## Diálogos de ficheros

Los diálogos vienen de `@tauri-apps/plugin-dialog` (capability `dialog:default`), envueltos solo por `src/lib/dialogs.ts`:

| Función | Comportamiento |
|---|---|
| `openForImport(options)` | `open()` empezando en la última carpeta de importar; recuerda la carpeta de la primera ruta elegida. Devuelve `string[] \| null`. |
| `saveForExport(options, name)` | `save()` empezando en la última carpeta de exportar con el nombre sugerido; recuerda la elección. |
| `chooseExportFolder()` | Selector de carpeta para exportar imágenes sueltas. No en un móvil (`Unsupported`, lanzado en la pantalla): Android no tiene selector de carpetas. |
| `chooseImagesDestination({ title, name })` | Dónde poner imágenes que van en carpetas por idioma: una carpeta en escritorio, un ZIP en un móvil. |
| `remember(kind, path)` | `folder_remember` sin esperar respuesta; también se usa cuando se arrastran ficheros sobre la app. |

En Android los selectores del sistema devuelven una URI `content://` en vez de una ruta, así que nada de esto se aplica allí: no se recuerda nada, `defaultPath` es solo el nombre propuesto, los filtros pasan a tipos MIME (`mobileOpenFilters`, `mobileSaveFilters`: Android no conoce `.tapdeck` ni `.ttf`, así que un filtro de abrir con una extensión desconocida se descarta y se puede elegir cualquier fichero, y un filtro de guardar sin tipo conocido cae en `application/octet-stream`, con el que Android respeta el nombre tal cual) y la pregunta es `isMobile()` de `src/lib/platform.ts`. Los caminos del móvil están en [Rutas y URI `content://`](#rutas-y-uri-content).

Rust recuerda por separado las carpetas de importar y de exportar (`commands/folders.rs`, claves de `app_settings` `import_folder` y `export_folder`, que la migración 0014 renombró desde `carpeta_importar` y `carpeta_exportar`) para que, por ejemplo, exportar un PDF no cambie dónde se abre «importar imágenes». `folder_initial` devuelve solo el nombre sugerido si no hay nada guardado o la carpeta guardada ha desaparecido; si la consulta falla, se recurre al nombre a secas. CLAUDE.md exige que todos los diálogos de ficheros pasen por este módulo; lo cubre `src/lib/__tests__/dialogs.test.ts`.

Las rutas vuelven a la pantalla como cadenas simples (en Android, URI) y van a los comandos de Rust (`export_pdf`, `deck_export_package`, `font_import`…). Rust vuelve a validar lo que abre (`exported_file()` en `export.rs`, comprobación de `.txt` en `deck_list_save`), porque no se confía en que el WebView nombre ficheros arbitrarios. El fichero de capabilities no concede ningún permiso de `fs`.

## Rutas y URI `content://`

En escritorio la pantalla le da a Rust una ruta y Rust la usa. En Android un diálogo devuelve en cambio una URI `content://`: un permiso que el sistema da a ese único fichero, sin carpeta, a menudo sin extensión en la URI y a veces con un proveedor que solo se puede leer como tubería. La regla es que **todo comando que lee o escribe un fichero que elige la persona pasa por `src-tauri/src/file_access.rs`**, nunca `std::fs` sobre una ruta de diálogo, y que en escritorio el resultado es exactamente el de antes (una ruta es una ruta). El formato y el nombre llegan como parámetro o del nombre que da Android (`DISPLAY_NAME`), nunca de la URI.

| Función | Qué hace |
|---|---|
| `is_uri(path)` | `true` para una cadena que empieza por `content://`. |
| `read(app, path, name?)` | Pone el fichero al alcance de `std::fs`: una ruta tal cual; una URI **copiada a la caché** (`app_cache_dir/fichero/<uuid>/`), porque el `.tapdeck` es un ZIP y necesita `Seek`, que la tubería de un proveedor en la nube no da. La `LocalCopy` devuelta borra la carpeta al soltarse. |
| `read_bytes(app, path, cap)` | El contenido entero; una URI por encima de `cap` bytes es `InvalidInput` con `reason: file_too_big`. |
| `write(app, path, name?, f)` | Da a `on_thread` una ruta local donde escribir: la real, o un fichero temporal de la caché que luego se copia a la URI. Una URI no se puede renombrar, así que `write_atomic` (el `.part` y renombrar) no existe allí. |
| `write_bytes`, `copy_to` | Escribir bytes / copiar un fichero local a una ruta (a trozos, a un nombre provisional, y luego renombrado) o a una URI. |
| `temporary(app, name)` | Una ruta vacía nueva en la caché, que se borra al soltarse (`LocalCopy::keep` la mantiene). Sirve para exportar y para compartir. |
| `for_sharing(app, path)` | Deja el fichero donde el `FileProvider` del proyecto de Android lo ve (la caché) y devuelve la ruta y el tipo MIME (`mime_of`); la copia se queda hasta el siguiente barrido. Solo acepta una URI o un fichero que ya esté dentro de la caché (si no, `share_outside`). |
| `zip_folder`, `zip_list` | Empaquetan ficheros en un ZIP (imágenes, PDF y ZIP se guardan tal cual; el resto, con deflate). |
| `safe_name`, `destination_name` | Un nombre que se puede crear en cualquier carpeta (sin separadores ni caracteres de control, no vacío, 120 caracteres) / el nombre que tendrá lo que se escriba, el de Android para una URI. |

Por qué una copia a la caché y no leer en flujo: los importadores (`.tapdeck`, packs ZIP, letras) quieren un fichero con `Seek`, y una copia reduce los tres tipos de origen (ruta, URI local, URI en la nube) a uno. Por qué `FileAccess`: la lógica corre contra el trait `FileAccess { open, name }`, implementado sobre `tauri-plugin-fs` en la app (`AppAccess`, que abre una URI con `app.fs().open(..)` y obtiene un `std::fs::File` de verdad del descriptor que da el sistema) y sobre ficheros locales en los tests. `tauri-plugin-fs` se usa **solo desde Rust**: al WebView no se le concede ningún permiso `fs:`. La carpeta de la caché se barre al usarla (lo que lleve más de 24 horas en `fichero/` se borra).

Abrir un fichero desde fuera (otra app, `ACTION_VIEW`) es `src-tauri/src/open_file.rs`: el plugin de Android entrega una URI, que se guarda (`PENDING`) y se anuncia con `deck-file://opened`; la pantalla pide `deck_file_pending` una vez si aún no escuchaba. Solo valen cadenas `content://` de 2048 caracteres como máximo (`is_valid`). Rust no importa nada en ese momento.

## Añadir un comando

1. Escribe `#[tauri::command] pub fn|async fn name(state: State<'_, AppState>, …) -> AppResult<T>` en `src-tauri/src/commands/<área>.rs`; pon la lógica real en una función que no sea comando para que los tests puedan llamarla con un `AppState` construido sobre directorios de `tempfile`.
2. Regístralo en `generate_handler!` en `src-tauri/src/lib.rs`.
3. Añade su entrada a `Commands` en `src/lib/ipc.ts` (nombres de argumentos en camelCase).
4. Deriva `Serialize, TS` con `#[ts(export)]` en cualquier tipo de payload nuevo; ejecuta `pnpm bindings`.
5. Devuelve los errores como `AppError` con un `ErrorCode` existente; añade un código solo si la pantalla necesita una frase distinta (entonces añade su texto en inglés a `TEXTS` y sus traducciones a todos los diccionarios).
6. Para un trabajo largo: sigue la forma de cinco pasos de arriba, añade ambos eventos a `Events` y llama a `runJob` desde la pantalla.
7. Ejecuta `pnpm check`, `pnpm check:clippy`, `pnpm test:rust`.

## Véase también

- [Arquitectura](Arquitectura)
- [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Arquitectura del frontend](Arquitectura-del-frontend)
- [Stores de estado](Stores-de-estado)
- [Internacionalización](Internacionalización)
- [Exportación](Exportación)
- [Integración con Scryfall](Integración-con-Scryfall)
- [Tests y CI](Tests-y-CI)
- [Mesa de juego](Mesa-de-juego)
- [Juego en línea](Juego-en-línea)
- [Amigos y mensajes](Amigos-y-mensajes)
- [Móvil](Móvil)
- [Pasar decks](Pasar-decks)
- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)
- [El sello de las cartas](El-sello-de-las-cartas)
