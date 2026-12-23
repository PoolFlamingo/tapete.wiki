# Panel de la lista del mazo

[English](Decklist-Panel) · **Español**

El panel izquierdo de la pantalla del mazo (`src/features/decklist/`). Contiene el cuadro de texto donde el usuario pega una lista de cartas, los botones que convierten esa lista en cartas (reemplazando o añadiendo), el diálogo «Detectar fichas», la importación por URL de Archidekt, la subida de imágenes propias y las opciones de resolución (idioma, política de imágenes, calidad de la vista previa). Todo lo pesado (parseo, Scryfall, descargas) se ejecuta en Rust; el panel solo lo dirige y pinta el estado.

Para el parser en sí véase [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo); para la parte de Scryfall al resolver, véase [Integración con Scryfall](Integración-con-Scryfall).

![Vista principal](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/main-view.jpg)

## Ficheros

| Fichero | Responsabilidad |
|---|---|
| `src/features/decklist/decklist-panel.tsx` | `DecklistPanel` (maquetación, botones, opciones, confirmaciones) y `PanelFooter` (pie: trabajo en curso o resumen) |
| `src/features/decklist/list-editor.tsx` | `ListEditor`: el cuadro de texto con números de línea y marcas rojas en las líneas que Rust no pudo leer |
| `src/features/decklist/actions.ts` | Funciones simples detrás de los botones: `resolveDecklist`, `loadList`, `reapplyLanguage`, `addCustomImages`, `uploadCustomCards`, `uploadCardBack`, `genericCardBack`, `chooseImages`, `cancelJob` |
| `src/features/decklist/tokens-dialog.tsx` | `TokensDialog`: diálogo de revisión de «Detectar fichas» |
| `src/features/decklist/example.ts` | `EXAMPLE`: la lista de muestra detrás del botón «Ejemplo» |
| `src/features/decklist/__tests__/actions.test.ts` | Cobertura de Vitest de `actions.ts` |
| `src-tauri/src/commands/decklist.rs` | `parse_decklist`, `deck_list_text`, `deck_list_save` |
| `src-tauri/src/commands/cards.rs` | `resolve_decklist`, `job_cancel`, `deck_tokens_detect`, `import_archidekt` |

Decisión: la lógica de los botones vive en `actions.ts`, fuera de los componentes. Motivo: el menú contextual de una carta y el arrastre de ficheros sobre la vista previa reutilizan las mismas funciones (`src/features/preview/file-drop.ts` importa de ahí `addCustomImages` y `IMAGE_EXTENSIONS`).

## Maquetación

`DecklistPanel` es un `ResizablePanelGroup` vertical (`react-resizable-panels`, con la disposición guardada en `localStorage` bajo `tapete.panel-lista`) con dos paneles:

1. `list`: el cuadro de texto `ListEditor`. El usuario puede ajustar su altura con el tirador.
2. `options`: una franja fija (contador de líneas, «Cargar lista», «Añadir», casilla «Añadir tokens automáticamente», «Detectar fichas») y, debajo, un `ScrollArea` compartido con las `FieldSection` plegables: «Importar desde URL», «Imágenes propias», «Cartas experimentales» (solo donde las hay, véase abajo), «Listas para jugar» (solo con un deck abierto) y «Opciones». «Listas para jugar» enseña las listas del deck con `GameListRows` (`features/table/lists/game-lists.tsx`): cada una abre el editor de la mesa (el precio total de al lado, el desglose de precios), «Nueva lista para jugar…» crea una, y se relee cada vez que se ha guardado el deck; véase [Mesa de juego](Mesa-de-juego).

Botones de la cabecera: «Sets» (abre el [Explorador de sets](Explorador-de-sets) con `useUi.getState().open({ kind: "sets" })`), «Ejemplo» (`setWithoutHistory({ decklistText: EXAMPLE })`), «Limpiar» (vacía solo el cuadro de texto; las cartas del mazo no se tocan).

**En el móvil** (Deck → Lista) el panel es otra disposición de las mismas piezas (`editor`, `loadBlock`, `sections` y `dialogs` se montan una vez y cada disposición las coloca). Arriba, la `TopBar` de siempre del móvil, «Lista de cartas», con el explorador de sets como botón de icono y un «⋯» (`MenuButton`) cuyas filas son «Poner una lista de ejemplo» y «Vaciar el cuadro (las cartas del deck no se tocan)». Debajo, **una sola columna que se desplaza** dentro de un `ScrollArea`: el cuadro de texto a `38dvh` fijos (10 rem como mínimo), la franja de cargar y las tres secciones, y el `PanelFooter` abajo. No hay asa para redimensionar: con el dedo no se reparte el alto, y dos zonas de scroll una dentro de otra se pelearían por el mismo gesto. Véase [Móvil](Móvil).

El pie `PanelFooter` muestra o bien el trabajo en curso (`useJob` -> `job.phase`, `doneCount/total`, una barra `Progress` y un botón Cancelar, deshabilitado hasta que se conoce `job.jobId`) o bien «N cartas · P hojas» (recuento de cartas de `useDeck` y `plan.sheets` de `usePlan`), además de un recuento «N marcadas» de las cartas con `DeckCard.mark` y el último mensaje de acción (`useUi.lastAction`, que se borra solo a los 8 s).

## El cuadro de texto y el parseo en vivo

`ListEditor` es un `<textarea>` simple que crece con su contenido dentro del `ScrollArea` compartido (así los números y el texto se desplazan juntos y se cumplen las reglas de scroll del proyecto). La altura de línea es una constante `LINE_HEIGHT = 20` px compartida por el margen de números y el textarea.

- 250 ms después de la última pulsación llama a `call("parse_decklist", { text })`. Una bandera `isCurrent` descarta las respuestas obsoletas; un fallo se ignora porque la siguiente pulsación vuelve a parsear.
- El resultado (`ParsedDecklist`: `lines`, `cardCount`, `invalidCount`) sube por `onParsed` hasta el panel, que usa `parsed.cardCount` para habilitar los botones de carga y muestra «N cartas en la lista» / «N líneas sin entender» en rojo.
- Las líneas con `kind === "invalid"` tienen el número del margen en rojo con un tooltip (`REASONS`: un mensaje por cada `LineError`: `zeroQuantity`, `badQuantity`, `tooMany`, `emptyName`) y una banda roja detrás del texto.

`parse_decklist` (`commands/decklist.rs`) es un `#[tauri::command]` síncrono y barato que se limita a llamar a `tapete_core::decklist::parse`. El texto en sí es estado del mazo: `useDeck` -> `deck.decklistText`, que se escribe con `setWithoutHistory` (un cambio que no entra en el historial de deshacer pero sí se autoguarda; véase [Stores de estado](Stores-de-estado)).

## Flujo: «Cargar lista» y «Añadir»

```mermaid
sequenceDiagram
    participant UI as DecklistPanel
    participant A as actions.ts
    participant R as Rust commands/cards.rs
    participant S as resolve::resolve
    UI->>A: loadList(text, "replace" | "add", t)
    A->>R: parse_decklist(text)
    A->>A: resolveDecklist(list, t)
    A->>R: runJob: resolve_decklist(list, options)
    R-->>A: jobId (spawned task)
    R->>S: resolve(api, InApp, list, options, cancelled, progress)
    S-->>A: event resolve://progress {jobId, progress}
    S-->>A: event resolve://done {jobId, result | error}
    A->>A: deck.apply / setCards(insertCards)
```

Paso a paso:

1. `pressLoad` comprueba `hasCards && ui.confirmOnLoad`; si ambas son verdaderas abre el diálogo `ConfirmDialog` («¿Reemplazar las cartas del deck?» con una casilla «No volver a preguntar» que cambia la preferencia `confirmOnLoad`). «Añadir» nunca pregunta.
2. `loadList` vuelve a parsear (`parse_decklist`) para no depender nunca de un `parsed` obsoleto. Una lista con `cardCount === 0` anuncia «La lista no tiene cartas» y se detiene.
3. `resolveDecklist` se niega a empezar si `useJob.getState().current` está definido (lanza `{ code: "Busy", params: {} }`), llama a `useJob.start("resolve", ...)` y lanza el trabajo con `runJob("resolve://progress", "resolve://done", ...)` de `src/lib/jobs.ts`. Las opciones enviadas son `{ lang: ui.lang, imagePolicy: ui.imagePolicy, addTokens: ui.addTokens }` (`ResolveOptions` en `src-tauri/src/scryfall/resolve.rs`).
4. `runJob` se suscribe a ambos eventos **antes** de invocar el comando y guarda en un búfer los eventos que llegan antes de conocerse el id del trabajo. Motivo: un trabajo corto puede terminar antes de que `invoke` devuelva su id.
5. Los eventos de progreso llevan una `ResolvePhase` (`lookup`, `language`, `tokens`, `images`); `PHASES` asigna a cada una una etiqueta traducida («Buscando cartas…», «Buscando el idioma…», «Buscando tokens…», «Descargando imágenes…»).
6. En `resolve://done`: con `error.code === "Cancelled"`, `resolveDecklist` devuelve `null` y `loadList` anuncia «Cancelado: no se ha cambiado nada»; cualquier otro error se lanza (toast mediante `message(e)`); en caso contrario se aplica el `ResolveResult` (`cards: DeckCard[]`, `unresolved: Unresolved[]`).
7. Aplicar: **reemplazar** -> `deck.apply(() => ({ cards: r.cards }))` y se limpia la selección (se puede deshacer con Ctrl+Z); **añadir** -> `deck.setCards((c) => insertCards(c, r.cards))` (`src/lib/deck-ops.ts`, inserta al final).
8. `warnUnresolved` construye el aviso «Sin encontrar: A, B, C, D, E (+N)» (los cinco primeros nombres y luego un recuento) a partir de `r.unresolved`; el envoltorio `guarded` del panel muestra como `toast.warning` cualquier cadena devuelta.
   Antes, `loadList` apunta esas líneas aparte del mazo (`deck_missing_note`: nombre, copias y sección; «reemplazar» olvida además las de antes), para que una partida creada con «Permitir cartas experimentales» pueda jugarlas solo con su nombre (véase [Mesa de juego](Mesa-de-juego)). En un mazo **experimental**, las del mazo principal, el comandante y el compañero no se apuntan: entran como proxies con su nombre, por rellenar (`own_cards_from_list`), y el aviso lo dice (véase [Cartas experimentales](Cartas-experimentales)).
9. El `finally` de `resolveDecklist` siempre llama a `useJob.finish()`.

Lado de Rust (`resolve_decklist` en `src-tauri/src/commands/cards.rs`): reserva un trabajo (`state.jobs.register()` -> `(job_id, cancelled)`), lanza una tarea asíncrona que mantiene la marca de ocupado (`state.start_job()`), ejecuta `resolve::resolve` con `InApp` (una implementación del trait `ResolveStore` que escribe las imágenes en el almacén de blobs y registra los datos de las cartas en la caché de Scryfall), emite los dos eventos y da de baja el trabajo (`jobs.unregister`). `InApp` también ofrece la búsqueda de nombres en inglés para las líneas que no están en inglés (`sources::english_names`) y los respaldos del catálogo de fichas de Cockatrice (`external_by_name`, `externals_created_by`; véase [Fuentes externas](Fuentes-externas)).

Correspondencia de secciones dentro del resolutor: una sección `Sideboard` llega como `CardMarker::Sideboard` y una sección `Maybeboard` como `CardMarker::Optional` (`src-tauri/src/scryfall/resolve.rs`, `Section::Sideboard => Some(CardMarker::Sideboard)`). Las cartas marcadas se imprimen pero no cuentan para el tamaño del mazo, las copias ni las estadísticas (véanse [Modelo del mazo](Modelo-del-mazo) y [Estadísticas](Estadísticas)).

Cancelar: `cancelJob` llama a `job_cancel { jobId }` (`commands/cards.rs`, devuelve `bool`), o a `export_cancel` cuando el trabajo en curso es una exportación. Cancelar deja el mazo intacto.

## Sección de opciones

| Control | Campo del store (`useUi`) | Notas |
|---|---|---|
| Idioma de las cartas (`LANGUAGES`, hecho con `SCRYFALL_LANGUAGES` de `src/lib/languages.ts`: en, es, fr, de, it, pt, ja, ko, ru, zhs, zht, cada uno con su nombre propio, sin traducir) | `lang` | Se envía como `ResolveOptions.lang`. Si el idioma no existe para una carta, el resolutor recurre al inglés y marca `meta.langFallback` (insignia «↩ EN»). |
| Imágenes | `imagePolicy` (`ImagePolicy`: `withImage`, `bestAvailable`, `highresOnly`) | Qué impresión se elige cuando la lista no indica el set. |
| Calidad de la vista previa | `previewQuality` (244, 488, 672, 745 px) | Solo en pantalla; el PDF siempre usa la resolución de exportación. |
| Preguntar antes de reemplazar las cartas | `confirmOnLoad` | Activado por defecto. |
| Añadir tokens automáticamente | `addTokens` | Desactivado por defecto. Las fichas salen del `all_parts` de la impresión en inglés. |

### Reaplicar idioma

«Reaplicar idioma» -> `reapplyLanguage(t)`:

1. `listToReapply(deck.cards)` (`src/lib/cards.ts`) construye una `ParsedDecklist` sintética con una línea por cada copia de cada carta que **no esté fijada** (`c.locked`), tenga `source.kind === "scryfall"` y tenga nombre, usando su set y su número de coleccionista, y devuelve la lista paralela de ids de carta.
2. `resolveDecklist(list, t, { addTokens: false })` ejecuta el trabajo normal (con las fichas desactivadas para que el mazo no crezca).
3. `applyReapplied(cards, ids, r.cards, unresolved)` empareja por orden las cartas nuevas con las antiguas, saltándose las líneas cuyo `lineNo` está en `unresolved`; la carta nueva toma el `id`, los `edits` y el `locked` de la antigua, y conserva un reverso propio si la antigua lo tenía.
4. Resultado: «Idioma reaplicado a N cartas».

Si no hay ninguna que cumpla: «No hay cartas de Scryfall sin fijar» y no se llama a Rust.

## Detectar fichas (`TokensDialog`)

Se abre con `useUi.open({ kind: "tokens" })` (botón «Detectar fichas», deshabilitado si hay un trabajo en curso o el mazo está vacío). Encuentra las fichas que crean las cartas que **ya están en el mazo** y que el mazo aún no tiene, incluidas las cartas propias vinculadas a Scryfall (véase [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR)).

1. Al abrirse llama a `deck_tokens_detect { cards }` con las cartas actuales del mazo. Devuelve `SuggestedToken[]` (`{ card: CardSummary, createdBy: string }`).
2. Rust (`deck_tokens_detect` en `commands/cards.rs`): `scryfall::auto_tokens::missing_from_deck` recoge los ids de Scryfall del mazo, lee cada carta de la caché local (`cache::read`) y sigue el `all_parts` de las impresiones en inglés para encontrar fichas; excluye las fichas ya presentes por id, por la misma ficha de otra colección o por nombre (también las cartas propias hechas a mano). Las fichas encontradas se escriben en la caché de Scryfall. Después añade las fichas que Scryfall no tiene a partir del catálogo de Cockatrice (`sources::cockatrice::catalog`, `created_by(name)`), salvo que ya haya una carta con ese nombre en el mazo o en las propuestas. Los errores de red del catálogo de Cockatrice se tragan (`if let Ok(cat)`), de modo que los resultados de Scryfall llegan igualmente.
3. El diálogo muestra las propuestas en una `CardGrid` con todas preseleccionadas, más una lista «{ficha}: creada por {carta}».
4. «Añadir N fichas» llama a `fetchCard(p.card)` por cada propuesta seleccionada (véase [Añadir carta y variantes](Añadir-carta-y-variantes)) y las añade con `insertCards(cs, new)`. Anuncia «N fichas añadidas».

`TokensDialog` pasa `unsavedChanges={false}` y se niega a cerrarse mientras añade (`adding`).

## Importar desde Archidekt

La sección «Importar desde URL» llama a `import_archidekt { url, includeSideboard }` (`commands/cards.rs`). Extrae el id del mazo con `archidekt::id_from_url`, hace un GET a `https://archidekt.com/api/decks/{id}/` con el user agent común `tls::USER_AGENT` (`Tapete/<version> (+https://tapete.zodhub.app)`), asigna 404/403 a `NotFound` y los demás estados no exitosos a `Network`, y luego `archidekt::from_json(text, include_sideboard)` devuelve `ArchidektImport { text, list }`. El panel pone `r.text` en el cuadro de texto (`setWithoutHistory`) y anuncia «Lista importada de Archidekt (N cartas)»; **no** carga las cartas: el usuario aún tiene que pulsar «Cargar lista». Una URL incorrecta es `InvalidInput` con `reason = "bad_url"`.

Trampa conocida: este es el único sitio donde Rust habla con un host directamente con `reqwest::Client` en lugar de pasar por `sources::ExternalFetcher` (véase [Fuentes externas](Fuentes-externas)). El texto del panel indica que Moxfield no se puede importar (hay que copiar y pegar su lista).

## Cartas experimentales

La sección `ExperimentalRows` (`features/own-card/experimental-rows.tsx`), solo en un mazo experimental o que tenga cartas así: «Nueva carta» (de cero), «¿Ya han salido?» y, si una carga anterior apuntó nombres que no se encontraron, «Crear N proxies». Véase [Cartas experimentales](Cartas-experimentales).

## Imágenes propias

- «Subir cartas»: `chooseImages` abre el diálogo del sistema mediante `openForImport` (`src/lib/dialogs.ts`, que recuerda la última carpeta de importación), filtra por `IMAGE_EXTENSIONS` (`png`, `jpg`, `jpeg`, `webp`), copia los ficheros al almacén de blobs con `blob_import_files { paths }` (devuelve `FaceImage[]`; `commands/library.rs`) y crea una carta propia por imagen con `customCard(img, nameFromFile(path))`. El nombre de la carta se deriva del nombre del fichero con `nameFromFile` (quita la carpeta, la extensión, la numeración inicial como `0001 - `, `T003 - `, `12. `, y los `(1)` / `~2` finales).
- `addCustomImages(paths, t, en?)` hace lo mismo con rutas que no vienen del diálogo (arrastrar y soltar), recordando la carpeta con `remember("import", ...)` e insertando en la posición `en`.
- «Subir reverso»: la primera imagen pasa a ser `deck.defaultBack`; «Volver al reverso genérico» restablece el reverso generado por la app (`blob_generic_back`).
- «Vincular con una carta» abre el diálogo de vinculación en bloque (`kind: "batchLink"`); con más de una carta seleccionada se limita por defecto a la selección (`selectionOnly`). Detalles en [Añadir carta y variantes](Añadir-carta-y-variantes) y [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR).

Las imágenes siempre van al almacén de blobs (`app_data_dir/blobs/`), nunca a la caché; véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

## Limpieza de la caché de miniaturas

«Limpiar caché de miniaturas» llama primero a `cache_stats` y muestra un `ConfirmDialog` con el tamaño y el número de ficheros (`formatMegabytes()` da formato a los bytes); al confirmar, `cache_clear` borra `app_cache_dir/renders/` (`commands/library.rs`, `empty_folder`). Nunca puede tocar el almacén de blobs, así que las imágenes de los mazos sobreviven.

## Exportar la lista

La lista como texto la produce `deck_list_text { deck, format }` y la guarda `deck_list_save { deck, format, path }` (`commands/decklist.rs`; `ListFormat`, `tapete_core::decklist::export_list`). Se manejan desde el menú de tres puntos del botón de exportar, véase [Exportación](Exportación). `deck_list_save` exige una ruta absoluta que acabe en `.txt` (si no, `InvalidInput`) y escribe de forma atómica (`write_atomic`).

## Gestión de errores

Todos los manejadores están envueltos por `guarded`, que muestra `message(e)` en un toast (véase [IPC y manejo de errores](IPC-y-manejo-de-errores)). Códigos que el panel puede mostrar: `Busy` (ya hay un trabajo en curso), `Network` / `RateLimited` (Scryfall, Archidekt), `NotFound` (mazo de Archidekt privado o desconocido), `InvalidInput` (URL incorrecta), `Cancelled` (se trata en silencio como una cancelación).

## Tests

- `src/features/decklist/__tests__/actions.test.ts`: `resolveDecklist` (opciones pasadas, fases, Busy, cancelación, error, fallo de Rust al lanzar), `loadList` (reemplazar, añadir, aviso de no resueltas de hasta cinco nombres, cancelación), `reapplyLanguage`, `cancelJob` (por tipo de trabajo), imágenes propias y reversos.
- Rust: los tests de `src-tauri/src/commands/cards.rs` (consultas, registro de miniaturas, casos de `fetch_card`) y los tests del resolutor en `src-tauri/src/scryfall/resolve.rs`.

## Por dónde empezar para ampliarlo

- Un botón nuevo que añade cartas: escribe la función en `actions.ts` (para que los menús y el arrastre de ficheros puedan reutilizarla) y llama a `useDeck.getState().setCards(...)`.
- Una opción de resolución nueva: añade el campo a `ResolveOptions` en Rust, ejecuta `pnpm bindings`, añade la preferencia a `src/stores/ui-store.ts` y pásala en `resolveDecklist`.
- Otro trabajo largo: reutiliza `runJob` (escuchar antes de lanzar) y `useJob`.

## Véase también

- [Añadir carta y variantes](Añadir-carta-y-variantes)
- [Explorador de sets](Explorador-de-sets)
- [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo)
- [Integración con Scryfall](Integración-con-Scryfall)
- [Fuentes externas](Fuentes-externas)
- [Stores de estado](Stores-de-estado)
- [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Exportación](Exportación)
