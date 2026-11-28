# Interfaz del diseñador

[English](Designer-UI) · **Español**

El lado de React del diseñador de cartas: la vista «Diseñar» (tercera pestaña de la app, junto a «Deck» y «Biblioteca») más sus diálogos (colecciones, letras/marcos/símbolos, «Diseñar el deck», «Exportar imágenes», recortar una ilustración). Solo pinta y guarda el estado de pantalla; cada renderizado, hash y operación con ficheros los hace Rust ([Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)) y el motor puro ([Motor del diseñador](Motor-del-diseñador)).

![La vista del diseñador](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/card-editor.jpg)

## Disposición y puntos de entrada

`src/features/design/design-screen.tsx` → `DesignScreen` se pasa al shell como el slot `design` (`src/App.tsx` → `src/features/shell/app-shell.tsx`, un `ToggleGroup` sobre `useUi.view = "deck" | "library" | "design"`). Los diálogos se montan una sola vez en `src/App.tsx` (`CollectionsDialog`, `ResourcesDialog`, `BatchDialog`, `PngDialog`, `CardEditorDialog`) y se abren con `useUi.getState().open({ kind })` con los tipos de `DialogName` `collections`, `designResources`, `designDeck`, `exportPng` (`src/stores/ui-store.ts`).

Formas de entrar: la pestaña «Diseñar», o la opción «Diseñar proxy» / «Editar diseño» del menú contextual de la carta (`src/features/preview/slot-menu.tsx`, activa cuando la carta tiene id de Scryfall: `scryfallIdOf(card) !== null`), que llama a `useUi.design(id)` (fija `designing` y cambia `view`).

```
┌ bar superior: ‹ › Alt+←/→ │ Renumerar │ Diseñar el deck │ Export imágenes │ Colecciones │ Fonts, marcos y símbolos
├────────────┬─────────────────────────────┬────────────────────────┐
│CardList │ DesignPreview (language, face,  │ Form (6 pestañas)│
│(groups)    │ margin de security, layer de│ + footer: remove,         │
│            │ ilustración, warnings)        │ descartar, CardStore,    │
│            │                             │ CardStore y next    │
└────────────┴─────────────────────────────┴────────────────────────┘
```

Los tres paneles son un `ResizablePanelGroup` (ids `list`, `view`, `form`); los tamaños persisten en `localStorage` bajo `proxybuilder.paneles.disenar` (`useDefaultLayout`). El desplazamiento usa el `ScrollArea` compartido (regla del proyecto: nunca `overflow-auto`) y las listas con elementos con anillo llevan relleno `p-1`.

## Mapa de ficheros

| Fichero | Función |
|---|---|
| `design-screen.tsx` | Esqueleto de la pantalla: selección, idioma de diseño, cara, recursos, atajo de teclado, botones de guardar |
| `use-draft.ts` | El hook de edición: carga/crea el diseño, registra las vistas previas, avisos, guardar/quitar |
| `use-summary.ts` | `design_structure` con retardo (tipo de maquetación y cómo se reparte el texto) |
| `per-face.ts` | Estilo y ajustes por cara: `project`, `updateOnFace`, `withOwnSettings`, `hasSettings` |
| `groups.ts` | Agrupa las cartas del mazo por carta de Scryfall; `applyToDeck`, `removeDesign`, `beforeDesignOf`, `usedNumbers` |
| `card-list.tsx` | Lista de la izquierda con insignias de estado y búsqueda |
| `design-preview.tsx` | Centro: la imagen de la carta, selector de idioma y de cara, arrastre en vivo de la ilustración |
| `issues.tsx` | La franja de errores, avisos e información bajo la carta, con su globo al pasar el ratón |
| `live-art.tsx` | El compositor de la capa superpuesta que se usa al arrastrar la ilustración |
| `gestures.ts` | Gestos de los dedos sobre la carta, puros (`createGestures`, `gestureChange`): un puntero arrastra, dos arrastran y pellizcan |
| `rectangle.ts` | La cuenta pura del rectángulo de recorte para el dedo (`gripAt`, `dragRect`) |
| `use-visible-height.ts`, `height.ts` | El alto visible con el teclado de la pantalla abierto (`useVisibleHeight`, y las puras `visibleHeight`, `cardHeight`, `isTextField`) |
| `framing.ts` | Matemáticas del encuadre compartidas con Rust (`moveFraming`, `artGeometry`, `layerKey`) |
| `form.tsx` | Panel derecho, 6 pestañas; exporta también `FrameEditor` (reutilizado por las colecciones) |
| `fine-tuning.tsx` | Controles de ajustes finos (`FineTuningFields`, `NO_FINE_TUNING`, `hasFineTuning`) que usan el formulario y las colecciones |
| `styles.ts` | Estilos integrados y estilos propios de los packs en un solo selector; `nameInLanguage` elige el nombre de un pack en el idioma de la interfaz |
| `renumber.ts` | `renumber`, `rebuildThumbnails`, `setDesignLanguage` (cambiar el idioma de diseño del deck) y `completeLanguage` (el trabajo `design_complete_lang`) |
| `texts.ts` | Tablas de etiquetas (estilos, paletas, rarezas, maquetaciones) y `warningText`/`isSevere` |
| `translation.tsx` | Panel de «Traducción sugerida» |
| `collections-dialog.tsx` | Gestor de colecciones |
| `resources-dialog.tsx` | Letras, packs de marcos (incluidos los descargables), símbolos |
| `batch-dialog.tsx` | «Diseñar el deck» |
| `png-dialog.tsx` | «Exportar imágenes» |
| `crop-dialog.tsx` | Dibujar un rectángulo sobre una carta terminada para usarlo como ilustración |
| `renumber.ts` | `renumber`, `rebuildThumbnails`, `applyChanged` |
| `original-frames.ts`, `downloadable-packs.ts` | Pequeños stores de zustand con el estado de descarga de los marcos «Original» y de los packs descargables |
| `src/lib/live-image.ts` | Utilidades de carga de imágenes en tiempo real (las usa también el [Diálogo Editar carta](Diálogo-Editar-carta)) |

## Modelo de estado

No hay un store dedicado al diseñador. El estado se reparte según su duración:

| Estado | Dónde | Duración |
|---|---|---|
| El mazo (cartas, cada una con un `design` opcional) | `useDeck` (`src/stores/deck-store.ts`) | La fuente de verdad; se puede deshacer con `setCards` |
| Qué carta se está diseñando (`designing`), pestaña actual (`view`), diálogo abierto | `useUi` | Sesión de la app |
| `face` (índice de cara), `onlyThis`, `collections`, `packs`, `symbols`, `fontsVersion` | `useState` en `DesignScreen` | Mientras la vista está montada |
| `design`, `original`, `fingerprint`, `warnings`, `loading`, `saving` | `useDraft` | Por cada carta seleccionada |
| Colección recordada para los borradores nuevos | clave de `localStorage` `proxybuilder.disenar.coleccion` (`rememberedCollection`/`rememberCollection`) | Por equipo, envuelto en try/catch |
| Progreso de descarga de los marcos Original / packs descargables | `useOriginalFrames`, `useDownloadablePacks` | Sesión de la app |

`DesignScreen` lee `lang` directamente de `deck.settings.designLang` (no es estado de la pantalla), así que lo que enseña el diseñador es lo que imprime el PDF (véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)). El selector de idioma de la vista previa llama a `setDesignLanguage(lang)` (`renumber.ts`), la misma función que el selector del panel de exportación: escribe `designLang` con `setSettings` y, en cualquier idioma que no sea el español ni el inglés, lanza `completeLanguage` (el trabajo `design_complete_lang`, tipo de trabajo `"language"`: baja la letra de japonés, coreano o chino si hace falta y la impresión de cada carta diseñada a la que le falte ese idioma; véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)) y luego `rebuildThumbnails()`. Al acabar sube `fontsVersion`, que forma parte de la clave de recursos, así que la vista previa se vuelve a pedir (una letra CJK recién bajada cambia la imagen sin cambiar nada más que la pantalla conozca).

### Grupos

`groupCards(cards)` (`groups.ts`) agrupa las cartas del mazo por id de Scryfall (`s:<id>`), incluidas las fichas y las cartas propias vinculadas a Scryfall (`scryfallIdOf`); las propias vinculadas a una ficha que Scryfall no tiene (Cockatrice, `externalRefOf`) se agrupan por esa ficha (`e:cockatrice:<id>`) y también se pueden diseñar (`CardGroup.linked`, `designable`, que usa además el menú contextual de la hoja); las casillas en blanco se saltan; las cartas propias sin vínculo van solas (`c:<cardId>`) y no se pueden diseñar (fila desactivada con un tooltip que apunta a «Vincular con una carta…»). Un diseño se aplica a todas las copias de un grupo salvo que se marque «Solo esta copia (hay N)». La copia que se edita es la carta que dice `ui-store.designing` (su posición en el grupo es `copy`, que `useDraft` toma como `group.cards[copy]`), así que un grupo con varias copias enseña en el pie una fila «Copia:» con botones numerados para elegir una; elegirla marca «Solo esta copia» y pregunta antes de descartar cambios sin guardar. «Quitar diseño» sigue la misma casilla (solo esta copia o todo el grupo). El estado de un grupo es el de su primera copia (`stateOf`): `unlinked`, `undesigned`, `draft`, `ready` (`design.status`).

## `useDraft`: el bucle de edición

```mermaid
flowchart TD
  Sel["cambia el grupo seleccionado"] --> Has{"main.design?"}
  Has -->|sí| Load["design = original = main.design"]
  Has -->|no| Draft["llama a design_draft(card, used, collection)"]
  Draft --> Set["design = original = draft.design; warnings = draft.warnings"]
  Load --> Edit
  Set --> Edit["change(f): setDesign(f(d))"]
  Edit --> Reg["efecto: llama a design_register (una en vuelo, gana la última)"]
  Edit --> Warn["efecto: retardo de 400 ms, design_fit_report"]
  Edit --> Struct["use-summary: retardo de 200 ms, design_structure"]
  Reg --> Hash["fingerprint -> pbimg d/fingerprint/width"]
  Edit --> Save["save: design_save -> applyToDeck -> setCards"]
```

Comportamientos clave (todos en `use-draft.ts`):

- **Contador de turno** (ref `turn`): las respuestas de una carta anterior nunca sobrescriben la actual.
- **Borrador sin guardar frente al original**: `changed = JSON.stringify(design) !== JSON.stringify(original)`. Un borrador recién creado cuenta como sin cambios («Descartar» vuelve a él). Elegir otra carta (lista, flechas, `Alt+←/→`) mientras `changed` es verdadero abre un diálogo `ConfirmDialog` («¿Descartar los cambios?») con un tercer botón con el foco, **«Guardar y continuar»** (`alternativeAction` de `ConfirmDialog`): guarda con `saveCard()` y luego ejecuta el movimiento pendiente, así que ya no hay que cancelar, guardar y repetir. Si guardar falla, el diálogo sigue abierto (el error ya salió). «Descartar» queda en medio y Cancelar a la izquierda; mientras guarda, los tres botones están desactivados y el diálogo no se puede cerrar.
- **Registro para otras pantallas** (`stores/editing-store.ts`, `useEditing`): mientras `changed` es verdadero, `DesignScreen` llama a `useEditing.put({ save })` (un efecto que lo quita con `put(null)` al limpiarse, así que desaparece al guardar o descartar los cambios o al desmontarse la pantalla). `save` pasa por un ref a la última `saveCard`, de modo que el callback registrado nunca queda obsoleto. El shell lo usa para ofrecer el mismo «Guardar y continuar» al salir de la pestaña Diseñar y al cerrar la app, sin saber cómo se guarda una carta ([Ajustes y shell](Ajustes-y-shell)).
- **Cambios externos**: si el diseño del mazo para esta carta cambia desde fuera (borradores en bloque, deshacer, renumerar, rehacer miniaturas) y aquí no hay nada sin guardar, se adopta el diseño nuevo.
- **Registro en tiempo real**: cada cambio llama a `design_register` en cuanto termina la llamada anterior; si llegan varios mientras tanto, solo se ejecuta el último (`queue.isInFlight/pending`). Sin temporizador: la vista previa sigue al teclado y a los deslizadores. La respuesta se guarda como `{ h, de: design }`; `upToDate = fingerprint.de === design` le dice a la vista previa si el hash pertenece al diseño tal como está ahora.
- **Señal de recursos**: `useDraft(..., resources)` recibe un valor opaco `resources` (`{ collections, packs, symbols }`); cuando cambia (colecciones editadas, packs descargados, símbolos obtenidos) el diseño se vuelve a registrar y los avisos se recalculan aunque el diseño sea idéntico.
- **Avisos** (`design_fit_report`) esperan 400 ms porque Rust renderiza cada cara para calcularlos.
- **Guardar** (`save(all, ready?)`): llama a `design_save` con el `designLang` del mazo, aplica el resultado con un único `setCards(applyToDeck(...))` para que el deshacer funcione, recuerda la colección del diseño para los próximos borradores y restablece `design`/`original` al diseño guardado. Con `all = true`, las demás copias reciben el mismo diseño conservando su propio `before` (`beforeDesignOf`).
- **Crear variante**: el botón «Crear variante» (icono `lucide:copy-plus`, en el pie, en la misma fila que los botones «Copia:», visible siempre que haya una carta elegida) ejecuta `createVariant` en `design-screen.tsx`. Si el borrador tiene cambios sin guardar, primero llama a `save(false)` (solo esta copia) para que la variante parta de ellos; después `duplicate` (`lib/deck-ops.ts`) inserta justo detrás de la actual una copia con id nuevo y el mismo diseño, esa copia lleva `mark: "variant"` (se imprime, pero `proxy_core::model::counted` la deja fuera del tamaño, las copias y las estadísticas), se activa «solo esta copia» y `ui-store.design(id)` la selecciona. El grupo sigue teniendo el mismo id de Scryfall, así que la lista no gana una fila; los botones «Copia: 1 2…» aparecen porque el grupo ya tiene varias copias. La línea con los botones de copia solo sale con más de una copia; la fila del botón está siempre.
- **Quitar**: el botón «Quitar diseño» (icono de papelera con texto, en el pie, solo si la carta tiene diseño) llama a `remove`, que usa el `removeDesign(cards, ids)` local (restaura `design.before`) y sube un contador `reloadCount` (dependencia del efecto de cambio de carta) para que el editor pida un borrador nuevo en vez de seguir enseñando el diseño quitado; el comando de Rust `design_remove` está registrado pero la interfaz no lo usa.

Extras de `DesignScreen`:

- Selecciona automáticamente la primera carta diseñable al entrar sin ninguna seleccionada.
- `Alt+←` / `Alt+→` (`keydown` en la ventana) van al grupo diseñable anterior/siguiente (dando la vuelta); también los botones con flecha. Ambos pasan por `advanceWithWarning`, que abre el diálogo de descartar de arriba cuando el borrador tiene cambios sin guardar (antes llamaban a `advance` directamente y perdían los cambios en silencio). Con la preferencia `ui-store.designCopies` (casilla «Recorrer también las copias con las flechas», apagada de fábrica y recordada), las flechas y «Guardar y siguiente» van copia a copia (`neighbor` en `groups.ts` calcula el destino) y al guardar solo se aplica a la copia de ahora («Solo esta copia» se marca al entrar en cada copia), de modo que cada copia de una carta puede llevar su propio diseño.
- «Guardar y siguiente» guarda y luego hace `advance(1)`. `advance` es el movimiento sin aviso a propósito: solo corre tras guardar con éxito, así que no queda nada por preguntar.
- Al entrar se llama una vez a `symbols_status({ refresh: false })`: la primera vez descarga los símbolos de maná de Scryfall (necesita conexión) y luego incrementa `symbols` para que la vista previa se repinte; si hay 0 cargados muestra un aviso de advertencia.
- Las listas de colecciones y packs se vuelven a leer cuando se abre/cierra un diálogo o cuando termina una descarga (`originalsVersion`, `downloadablesVersion`).

## Vista previa (`design-preview.tsx`)

La carta mostrada es lo que Rust pinta para el hash registrado: `<img src={designUrl(fingerprint, width)}>`.

- **Resolución**: un `ResizeObserver` sobre el marco elige 1000 / 745 / 488 px a partir de `clientWidth × devicePixelRatio` (>760, >500, si no).
- **Modo ráfaga**: `useBurst(fingerprint)` es verdadero mientras el hash cambia más a menudo que cada 250 ms; entonces la URL pide como máximo 488 px para seguir al cursor, y la resolución completa llega cuando acaba la ráfaga.
- **Nunca en blanco**: `useLiveImage` sigue mostrando la última imagen cargada hasta que la siguiente ha terminado de cargar.
- **Controles**: el selector de idioma (`LanguagePicker` de `src/components/language-picker.tsx`: los 15 idiomas con su bandera y su nombre propio), selector de cara cuando el diseño tiene más de una («Cara n» para las caras impresas, «Parte n» para las partes de las maquetaciones split/adventure, usando `summary.printedFaces`) y un interruptor «Margen de seguridad» que dibuja un rectángulo discontinuo a 3 mm de cada borde (porcentajes `3/63`, `3/88`).
- **Franja de incidencias** bajo la carta (`issues.tsx` → `Issues`, siempre pintada con alto fijo para que la vista previa no salte cuando aparece o desaparece un aviso): un contador por nivel, incluso a 0 — errores, avisos e información — según `warningLevel(a)` de `texts.ts` (`isSevere` = error: el texto no cabe, faltan símbolos o letras; `noOfficialText` y `rulesEdited` = información; el resto, donde el marco o el texto se degradan, = aviso). Al pasar el ratón (o el foco) por un contador se abre un globo (`Popover` con `PopoverAnchor`, controlado, que se cierra 150 ms después de salir el puntero para poder entrar en él) con sus mensajes, o «no hay ningún error/aviso/información que mostrar» si está vacío. `warningText(a, t)` convierte cada variante de `DesignWarning` en texto traducido (los idiomas, por su nombre propio). El error `missingFonts` lleva un botón «Bajar las letras», que simplemente vuelve a elegir ese idioma, así que `completeLanguage` baja la letra.

### Arrastre en vivo de la ilustración

Problema: mover la ilustración con un renderizado completo de Rust por cada movimiento del ratón es demasiado lento. Solución (Decisión: renderizar la carta una vez sin ilustración y mover la ilustración con CSS):

```mermaid
sequenceDiagram
  participant U as Puntero / rueda
  participant VP as DesignPreview
  participant R as Rust
  U->>VP: pointerenter / down / wheel
  VP->>R: design_overlay(design, face, lang, width)
  R-->>VP: LayerInfo { fingerprint, art[x,y,w,h], radius, face, rotation }
  VP->>VP: se monta LiveArt: img de ilustración (/b/blob/1000|2000) + img de capa (/c/fingerprint/width)
  U->>VP: mover (dx, dy) / rueda (zoom)
  VP->>VP: moveFraming -> live (CSS, instantáneo)
  VP-->>VP: onFraming se pasa al diseño cada 100 ms
  U->>VP: soltar / 200 ms tras el último paso de la rueda
  VP->>R: el camino normal de design_register renderiza la carta exacta
```

Cómo encaja todo:

- `layerKey(design, face, lang)` (`framing.ts`) es el JSON del diseño con el `framing` de la ilustración que se mueve (`face`) anulado; el de las otras partes cuenta, porque la capa de una compuesta las pinta. Mientras la clave no cambia, la capa superpuesta sigue siendo válida; si cambia cualquier otra cosa (texto, marco, idioma, el encuadre de la otra parte) se pide una capa nueva de forma perezosa. La ref `requested` (`"<key>|<width>"`) evita peticiones duplicadas y descarta las respuestas obsoletas. Un cambio de `resources` borra la capa.
- La capa se pide por adelantado, 500 ms después de que la carta deje de cambiar (`LAYER_LEAD_MS`), y además en `pointerenter`, `pointerdown`, `wheel` y cuando el encuadre cambia mediante los deslizadores del formulario (efecto `framingKey`). Por qué por adelantado: antes, el primer arrastre esperaba a la capa y sus primeros pasos iban por renders de la carta entera (se notaba en las sagas, cuyo render pesa más).
- `LiveArt` (`live-art.tsx`) está siempre montado mientras exista una capa válida, de modo que ambas imágenes ya están cargadas cuando hacen falta; `visible` lo activa y desactiva. Estructura: contenedor negro redondeado (`borderRadius` a partir de `layer.radius` en porcentajes) → la `<img>` de la ilustración dentro de una caja colocada en `layer.art` (porcentajes de la carta) con `width/height/transform: translate(...) rotate(...)` calculados por `artGeometry` → la `<img>` de la capa encima. Informa `onList(true)` cuando ambas imágenes han cargado.
- En una pieza girada (`layer.rotation` = ±90: la mitad de abajo de una Secuela, las mitades de una partida) la ilustración va en una caja sin girar del tamaño del hueco tal como lo ve la ilustración (`unrotatedHole`: los lados del hueco cambiados), centrada en el hueco y girada con `rotate(rotation)` de CSS; ahí no se usa la extensión del difuminado. El arrastre se pasa al sentido de la pieza (`dragOnPiece`) antes de `moveFraming`, así que la ilustración sigue al puntero. Comparado con el render de Rust de la mitad de abajo de una Secuela con zoom, desplazamiento y giro, coincide píxel a píxel salvo el remuestreo.
- `moveFraming(framing, change, hole)` (en mm: hueco = `layer.art` × 63×88 mm, o `TYPICAL_HOLE` = `[0.08, 0.12, 0.84, 0.45]` si todavía no hay capa) devuelve el nuevo encuadre: zoom limitado a 1–3, desplazamientos en [-1, 1] escalados por la holgura de cada eje, de modo que la ilustración sigue al puntero 1:1 hasta llegar a un borde, sea cual sea el zoom o la rotación. `artGeometry` reimplementa la colocación de la ilustración que usa el `paint_art` del motor (la misma cuenta de cubrir el hueco con la caja envolvente rotada); los tests unitarios de `__tests__/framing.test.ts` fijan la geometría solo en TypeScript (no hay test de paridad entre lenguajes).
- Mientras se arrastra: `live` (encuadre local) se aplica al instante; `onFraming` lo pasa al diseño como máximo cada `PUSH_MS = 100`; al soltar (o `WHEEL_END_MS = 200` ms después del último paso de la rueda) `finish()` vuelca el valor final. Durante el arrastre la URL mostrada se congela (ref `frozen`) para no mostrar los renderizados intermedios de Rust; `compose = isLive && (live !== null || shown !== exact)` mantiene visible la capa superpuesta hasta que el renderizado exacto (`designUrl(fingerprint, width)` del hash actualizado) está en pantalla.
- La rueda sola hace zoom de ±0.04 por paso (Ctrl+rueda se ignora). El arrastre se desactiva cuando la cara no tiene ilustración.
- **Con los dedos** (`gestures.ts`, `design-preview.tsx`): el marco de la carta es `touch-none`, para que el navegador no desplace ni haga zoom de la página. Un dedo arrastra la ilustración y dos dedos la arrastran y la pellizcan (zoom). Como un movimiento con dos dedos entrega un `pointermove` por dedo, el gesto no se aplica por evento: `gestures.move` solo apunta dónde está cada dedo y el cambio se toma **una vez por fotograma** (`gestures.tomar`, programado con `requestAnimationFrame`); contar cada evento por separado hacía que el centro «bailase» y corría la ilustración en un pellizco recto. Cuando entra o sale un dedo, la medida vuelve a empezar de cero para que la ilustración no pegue un salto. Un tercer dedo no cambia nada. `gestureChange` convierte los píxeles en las fracciones que espera `moveFraming` (el movimiento entre el tamaño del marco; el zoom como `currentZoom * (scale - 1)`). Sin «encima» en táctil, la capa superpuesta se pide en `pointerdown`, antes de que empiece el arrastre. El resultado sigue el mismo camino `live` / `onFraming` / `finish` que el ratón, así que la carta tiene la misma huella.
- La ilustración que se mueve es la de `artFace`: la parte elegida, o la parte 1 si la elegida no tiene ilustración propia (`summary.ownArt === false`: la parte 2 de una flip o una aventura enseña la de la parte 1). Las caras sin ilustración y el dorso de un meld reciben `null` y van por el camino antiguo (cada cambio se repinta por `/d/`).

### `src/lib/live-image.ts`

| Export | Comportamiento |
|---|---|
| `LatestLoad` | Carga una imagen cada vez; si llegan más mientras tanto, solo se conserva la última; informa de ocupado/libre |
| `useLiveImage(url)` | Conserva la última URL cargada con éxito (`shown`) hasta que carga la nueva; indicador `loading` |
| `useBurst(value, ms=250)` | `true` mientras el valor cambia más rápido que cada `ms` |
| `useThrottled(value, ms=60)` | Deja pasar un valor como máximo cada `ms`, entregando siempre el último |
| `loadInBrowser` | Cargador por defecto (un objeto `Image` calienta la caché del navegador) |

Tests: `src/lib/__tests__/live-image.test.ts` (`LatestLoad`).

## El formulario (`form.tsx`)

Seis pestañas en un componente `Tabs`; `change(d => d')` es la única manera de editar el diseño. Todas las etiquetas pasan por `t()` con cadenas fuente en inglés.

| Pestaña | Contenido |
|---|---|
| Carta | Datos originales de solo lectura (nombre, coste, tipo, F/R, rareza, set/número, maquetación detectada mediante `CARD_LAYOUTS`), `PartList` (cómo se reparte el texto), selector de estilo, selector de variante (estilos de pack con `variants`), selector de colección + «Gestionar colecciones…», interruptor «Lista para imprimir» (`status`) |
| Textos | Dos bloques: el idioma de diseño del deck y, debajo, el inglés (el original); con el inglés como idioma de diseño, inglés y español. Cada uno con nombre temático, la línea de tipo (todos los idiomas menos el inglés; cambia el `typeLine` de los datos de la carta en ese idioma, y un campo vacío vuelve a la línea inglesa al salir de él; el texto de ejemplo es la línea inglesa), texto de ambientación, reglas (el texto oficial se muestra de solo lectura; «Escribir a mano» fija `rulesOverride`; «Restaurar el oficial» lo borra); `SuggestedTranslation`. Los textos se leen y escriben con `textsFor`/`withLanguage` de `src/lib/by-language.ts`, porque el tipo generado `ByLang` solo declara `es` y `en` (véase [Arquitectura del frontend](Arquitectura-del-frontend)); un idioma que no es el español ni el inglés enseña los campos vacíos en vez de los textos ingleses, igual que `FaceDesign::texts` en Rust. Interruptor «Poner el texto de ambientación» (`options.showFlavor`); cualquier texto puede llevar emoji, que el motor pinta en color (véase [Motor del diseñador](Motor-del-diseñador)) |
| Arte | Subir imagen / Pegar / Arte de Scryfall / Recortar de una carta; origen y tamaño; aviso bajo 900 px de ancho; deslizadores de zoom (1–3), desplazamiento horizontal/vertical (-1..1), rotación (-180..180); «Encuadre inicial» |
| (Textos y Arte) | Las dos pestañas empiezan con el selector de parte (`PartSelector`) cuando el diseño tiene más de una cara: «Cara n» / «Parte n» y el nombre de la cara, el mismo estado que el selector de la vista previa, para que la segunda ilustración de una Secuela o una partida se ponga justo donde se edita la ilustración. En Arte, una parte sin ilustración propia (`summary.ownArt === false`) enseña «Esta parte no lleva ilustración propia…» y un botón «Ir a la parte 1» en vez de los controles. |
| Marco | Interruptor «Marco propio para esta carta» (`design.frame`), `FrameEditor`, emblema (el de la colección / ninguno / propio), estrechado de título propio |
| Pie | Número de colección (al escribirlo se fija `numberManual`), letra de rareza, código de set, artista, crédito, universo, año, colocación del «Nombre original»; vacío significa «el de la colección» (el placeholder muestra el valor heredado) |
| Ajustes finos | Ajustes finos propios de esta carta, o los de la colección; «Usar estos ajustes en toda la colección» |

Detalles que conviene saber:

- **Fuentes de ilustración** (`ArtTab`): «Subir» abre el diálogo de ficheros nativo mediante `openForImport` (`src/lib/dialogs.ts`), importa el fichero con `blob_import_files` y luego `art_from_blob`. «Pegar» llama a `art_from_clipboard` (Rust lee el portapapeles porque WebKitGTK deniega `navigator.clipboard.read()`). «Arte de Scryfall» llama a `art_from_scryfall` con el `scryfallId` de la carta y la cara actual (desactivado en una carta que Scryfall no tiene, como una ficha de Cockatrice: su `scryfallId` va vacío). «Recortar de una carta…» abre `CropDialog`. Los deslizadores y el arrastre en la vista previa escriben el mismo `framing`.
- **Estilos** (`styles.ts`): el selector fusiona los `STYLES` integrados (Despejado, Enmarcado extendido, Enmarcado clásico, Paisaje) con los estilos propios del pack, con el nombre de `nameInLanguage(names, lang, id)`: el del pack en el idioma de la interfaz; si no, el inglés; si no, el id (igual con las variantes). Un estilo de pack se guarda como `style` (su estilo integrado base, que sirve de alternativa si el pack no lo tiene) + `packStyle` (su id), y se muestra como el valor `pack:<id>`; `chooseStyle` lo convierte de vuelta. `effectivePack(design, collections)` = el pack de marcos de la carta; si no, el de la colección; si no, `"builtin"`. Cambiar el pack de marcos en la pestaña Marco borra `packStyle` si el pack nuevo no lo tiene. Sin `packStyle`, `styleValue(style, packStyle, pack)` enseña el sustituto del pack (`PackInfo.substitutes[style]`) cuando al pack le falta el estilo integrado, así que una carta de Balatro en Enmarcado clásico enseña (y pinta) `joker`; el selector de variante sigue a ese estilo. Al quitar un pack en Letras, marcos y símbolos se vuelve a pedir la lista de descargables, así que un pack descargable quitado (Balatro) se vuelve a ofrecer para descargar.
- **Editor de marco** (`FrameEditor`, exportado y reutilizado por las colecciones): selector de pack, color (automático / un color de la paleta / degradado / hex personalizado), corona de legendaria (auto/sí/no), caja de reglas (auto/oscura/clara/teñida). Los packs aún no instalados aparecen como «Original (descargar)» y «<Pack> (descargar)»; al elegir uno se inicia la descarga en Rust con una barra de progreso y luego se aplica el pack.
- **Ajustes finos** (`fine-tuning.tsx` → `FineTuningFields`): tamaño de título/símbolos de maná/tipo/reglas/F-R/pie (50–160 %), interlineado de reglas y pie (70–160 %), desplazamiento vertical por elemento en mm (-3..3), radio propio para la ventana de la ilustración y para las esquinas de la carta. Un tamaño del 100 % se guarda como `undefined`; en las reglas, `rulesSize === undefined` significa «automático» (el interruptor «Reglas: tamaño automático»). `hasFineTuning` indica si algo difiere de `NO_FINE_TUNING`. «Ajustes propios para esta carta» copia los ajustes finos de la colección como punto de partida. En «Caja de reglas»: «Altura de la caja de reglas» (-10..10 mm de 0,5 en 0,5; 0 = como el marco, se guarda como `undefined`) y «Altura según el texto», un `SelectField` de tres opciones (`heightModeOf`/`BoxHeight`: «Según el marco» = `undefined`, «Dinámica» = `true`, «Fija» = `false`) que escribe `rulesBoxDynamic`. En el editor de marco (`FrameEditor`), el color del tinte propio de la caja trae un deslizador «Opacidad del tinte» (`SliderRow`), el único control de opacidad de la caja (los ajustes finos tenían otro, «Fondo de la caja de reglas más opaco», que se quitó porque hacía lo mismo): el selector de color nativo no tiene alfa, así que la opacidad se guarda como el par alfa de un hex de 8 dígitos (`opacityOf`/`alphaHex`) y se conserva al cambiar el color. Bajo la ilustración: un interruptor «Difuminado de la ilustración a medida» que guarda `artFade: 12, artFadeExtension: 7` (los valores del extendido) y enseña los deslizadores «Difuminado de la ilustración» (0–25 mm) y «Extensión del difuminado» (0–35 mm); apagarlo borra los dos. `hasFineTuning` también cuenta `artFade`, `artFadeExtension`, `rulesBoxHeight` y `rulesBoxDynamic`.
- **Pasar a la colección**: `SettingsTab.moveToCollection` guarda los ajustes finos de la carta en su colección (`collection_save`), borra los propios de la carta y llama a `rebuildThumbnails()` para que se actualicen las miniaturas de las demás cartas.
- **Estilo y ajustes por cara** (`per-face.ts`, `FaceSettings` en `form.tsx`): en las cartas de dos caras impresas (`summary.printedFaces > 1`), las pestañas Carta, Marco y Ajustes finos empiezan con el selector de cara y, de la cara 2 en adelante, un interruptor «Estilo y ajustes propios de esta cara». Apagado, la cara sigue a la carta (la cara 1) y la pestaña se ve atenuada y sin poder editarse; encendido, `withOwnSettings` le da una copia del estilo, la variante, el marco, el emblema y las opciones de la carta (`faces[i].settings`). Las pestañas no saben nada de caras: reciben el diseño proyectado (`project(design, face)`) y un `change` envuelto por `updateOnFace`, que manda lo que cambia de estilo, marco, emblema y opciones a los `settings` de la cara y todo lo demás (colección, estado) a la carta. El pie, los textos y la ilustración siguen con su propia lógica por cara o por carta. Tests en `__tests__/per-face.test.ts`.
- **Traducción sugerida** (`translation.tsx`): trabaja en el idioma de diseño del deck. No sale en inglés ni en los idiomas sin cartas impresas (`language(lang).has_printed_cards` falso); en los demás, solo cuando ese idioma no tiene texto oficial (`lacksTextIn(card, lang)` de `by-language.ts`) o su línea de tipo es igual a la inglesa. «Buscar frases oficiales» llama a `design_suggest_translation(design, face, lang)` (lento: una búsqueda en Scryfall por frase); el resultado muestra las frases encontradas (`translated`, en verde) frente a las que se quedan en inglés (en ámbar), con «Usar» para la línea de tipo y «Usar como reglas en {idioma}» (fija `rulesOverride` en el texto de ese idioma). La respuesta se descarta si la carta o la cara cambiaron entretanto (ref `currentKey`).

## Tableta y móvil

`DesignScreen` es una sola pantalla que cambia con `useFormFactor()` ([Móvil](Móvil)); la disposición de escritorio de arriba no se toca.

- **Tableta** (`size === "tablet" && isTouch`, o un móvil: `listInSheet`): tres paneles no caben, así que la lista de cartas pasa a una hoja (`Sheet`, que abre un botón «Cartas del deck» de la barra) y los paneles son dos (`proxybuilder.paneles.disenar2`). Con dedo la barra puede partirse en varias filas, y los objetivos táctiles miden 44 px; la «i» de `WithHelp` junto a los botones grandes de la barra también es mayor (`helpClassName={LARGE_HELP}`). Por qué solo con el dedo: una ventana de escritorio de 960–1023 px con ratón es `tablet` por el ancho, y conserva la disposición de tres paneles de siempre.
- **Móvil**: el mismo formulario y las mismas opciones que en el escritorio, repartidos de otra manera. De pie: una barra (carta anterior, el nombre de la carta actual y el del deck, que abren la lista de cartas como hoja de abajo, carta siguiente, el indicador de guardado y un «⋯»), la carta en vivo (`DesignPreview` con `compact`), luego `Form` y un pie con descartar y guardar. La carta ocupa el 44 % del alto visible, el 22 % mientras se escribe en un campo, para que este quepa sobre el teclado. De lado: la carta a toda la altura en su propia columna (`cardColumnWidth`, el ancho de la carta más sitio para sus controles) y la barra, el formulario y el pie a la derecha. Por qué: cada fila apilada cuesta alto, y con unos 360 dp de lado la disposición anterior no dejaba sitio para la carta. Las dos orientaciones son una sola rejilla, no dos árboles: si no, girar el teléfono montaba el formulario de nuevo y volvía a su primera pestaña. El pie se esconde con el teclado abierto (`data-keyboard`), y de lado también la barra y las pestañas, para que se vea lo que se escribe.
- **`DesignPreview` con `compact`**: sin filas encima ni debajo de la carta. Lo que el escritorio tiene ahí flota a su lado, en el hueco que deja la proporción de la carta (`CARD_CONTROLS` a cada lado): el idioma del diseño (`LanguagePicker` con `flagOnly`) y las caras o partes a la izquierda, el margen de seguridad y los avisos a la derecha (`Issues` con `compact`: en columna y solo los niveles con algo). Eso es lo que gana la carta en alto.
- **La hoja del «⋯»** (`MenuSheet`, «Opciones de la carta»): las copias, «Crear variante» y «Quitar diseño», y debajo lo que el escritorio tiene en la barra de herramientas: «Renumerar», «Diseñar el deck», «Exportar imágenes», «Colecciones» y «Letras, marcos y símbolos». Esos cuatro diálogos se abren tal cual en cualquier formato; «Colecciones» en el móvil es lista y luego editor (`SectionBar`, que en el editor sustituye al título, y `backOnEscape` para el «atrás»), porque las dos columnas no caben. Las seis pestañas comparten una fila: cada una mide lo que su texto (`TAB_CLASSES`) y una etiqueta larga pasa a dos líneas.
- **Teclado.** `useVisibleHeight(mobile)` mide el alto visible con `visualViewport` (el WebView no encoge `100%` ni `dvh`; `visibleHeight` es la cuenta pura) y si se está escribiendo en un campo; la caja de la pantalla se recorta a ese alto y el campo enfocado se trae a la vista cuando el teclado ya ha salido. Pasar de un campo a otro no encoge y estira la carta (una pequeña espera absorbe el cambio de foco).
- **Incidencias** (`issues.tsx`): con el dedo o el lápiz los contadores abren su globo con un toque, ya que no hay «encima», y se queda abierto mientras se lee; con el ratón, entrar y salir lo siguen abriendo y cerrando (`withMouse`).
- **Recortar la ilustración** (`crop-dialog.tsx`, `rectangle.ts`): con el dedo o el lápiz, el rectángulo se agarra por la esquina más cercana al dedo (radios en px, porque un dedo cubre más que un ratón), por dentro para moverlo o por fuera para marcar uno nuevo, y un segundo dedo no cambia lo que agarró el primero; los tiradores de las esquinas son mayores con el dedo. **Con el ratón, como siempre**: cada pulsación marca una zona nueva (`mouse` → `grip = "new"`). Todo en fracciones de la carta.
- **Salir con una carta sin guardar**: en el móvil se guarda y luego cambia la pantalla; no hay pregunta de descartar ([Ajustes y shell](Ajustes-y-shell)). El botón «atrás» de Android desde Diseñar vuelve a Deck.

Tests: `__tests__/gestures.test.ts`, `rectangle.test.ts` y `height.test.ts` (solo lógica pura).

## Diálogos

| Diálogo | Fichero | Comandos | Notas |
|---|---|---|---|
| Colecciones | `collections-dialog.tsx` | `collection_list/save/delete`, `fonts_list`, `packs_list`, `blob_import_files` | Lista lateral con menú por fila (duplicar, borrar); secciones del editor General, Marco, Emblema, Letras (familia de título/reglas, grosores 400–900), Pie (código de set, letra de rareza, artista, crédito, universo, año, plantillas de pie en español y en inglés, y una más para el idioma de diseño del deck cuando es otro (`Plantilla del pie ({language})`, escrita con `withLanguage`), con los tokens `{num} {rarity} {original} {set} {lang} {artist} {credit} {universe} {year} {brush} {star}`, tabulador = columna, salto de línea = fila, el texto tras `{>}` se alinea a la derecha), Ajustes finos. Cerrar con cambios sin guardar pide confirmación (`unsavedChanges`). Al cerrar, si se guardó o borró algo, se ejecuta `rebuildThumbnails()`. |
| Letras, marcos y símbolos | `resources-dialog.tsx` | `fonts_list/import/remove`, `fonts_free_list`, `font_free_download`, `packs_list/import/remove`, `original_*`, `packs_downloadable_*`, `pack_extra_use`, `symbols_status` | Pestañas Letras / Packs de marcos / Símbolos. Importa `.ttf/.otf` y packs desde una carpeta o un `.zip`; catálogo de letras OFL libres con muestras PNG de `src/assets/fonts/`; filas de packs descargables con un panel «Contenido» cuyos extras (reversos, fichas, tierras básicas, cartas hechas) se pueden fijar como reverso del mazo (`useDeck.apply({ defaultBack })`) o insertar como carta propia (`customCard` + `insert`). Al cerrar, `rebuildThumbnails()` si algo cambió. |
| Diseñar el deck | `batch-dialog.tsx` | `design_drafts_for_deck`, `job_cancel`, eventos `design://progress/done` | Alcance todo/selección, selector de colección, barra de progreso, cancelar. Los resultados se recogen y se aplican al mazo en un único `setCards` incluso si se cancela. Los errores de red/límite de peticiones abortan; los fallos por carta se cuentan y se notifican. |
| Exportar imágenes | `png-dialog.tsx` | `design_export_png`, `design_complete_lang` (con `completeLanguage`), `job_cancel`, eventos `designpng://progress/done` | 300/600/900 ppp; «Idiomas»: una casilla por cada uno de los 15 idiomas (bandera y nombre propio), con el idioma de diseño del deck marcado de fábrica; carpeta con `chooseExportFolder`. Antes de exportar, cada idioma elegido que no sea el español ni el inglés se completa en las cartas elegidas y se rehacen las miniaturas, porque Rust pinta los datos que tenga el diseño. Los idiomas se mandan en el orden de la tabla; cada uno va a una carpeta con su código. Las copias se exportan una sola vez. |
| Recortar ilustración | `crop-dialog.tsx` | `art_from_card` | Lista las cartas del mazo que tienen imagen y aún no están diseñadas, una por blob; se arrastra un rectángulo (propuesta inicial `x .08, y .11, w .84, h .45`); debe tener al menos un 5 % por lado; el resultado es un blob PNG. |

Todos los trabajos largos usan `runJob` (`src/lib/jobs.ts`): se suscribe a los eventos de progreso y de fin **antes** de lanzar, para que un trabajo rápido no pueda perder su evento final, y almacena los eventos en un búfer hasta que se conoce el `jobId`.

### Renumerar y rehacer miniaturas (`renumber.ts`)

- `renumber(t, message)` → `design_renumber` → `applyChanged` (un paso del historial) y un anuncio («{n} cartas renumeradas» / «La numeración ya estaba al día»).
- `rebuildThumbnails()` → `design_rerender` → `useDeck.refrescarCartas(before, new)`: sustituye solo las cartas que siguen siendo idénticas a lo que se envió y marca el mazo como modificado sin entrada en el historial (no es una edición del usuario; si el usuario cambió la carta entretanto, prevalece su cambio). Se llama al abrir un mazo (`src/features/shell/use-initial-deck.ts`), al cerrar los diálogos de colecciones/recursos y después de «pasar a la colección». Los errores se tragan (volverá a intentarlo la próxima vez).

## Internacionalización

Reglas del proyecto: todo texto pasa por `t("cadena fuente en inglés")` (los textos ingleses iguales que significan cosas distintas se distinguen con un sufijo `##contexto` en la clave, que no se enseña); la traducción de cada idioma va en `src/i18n/<código>/design.json` (un objeto indexado por la cadena en inglés; el español es una traducción más); las tablas de etiquetas que viven fuera de los componentes usan `markForTranslation("…")` (una marca sin efecto para que `pnpm i18n` vea el literal) y se traducen con `t()` donde se pintan (`texts.ts`, `WEIGHTS`, `EXTRA_TYPES`). `pnpm i18n` (`scripts/check-translations.mjs`) falla cuando falta una cadena pedida, y una cadena no debe aparecer en dos ficheros de área. Rust nunca escribe prosa para el usuario: los avisos llegan como variantes de `DesignWarning` y los convierte en texto `warningText`; los errores, `useLang().message(e)`. Véase [Internacionalización](Internacionalización).

## Tests

| Fichero | Qué cubre |
|---|---|
| `src/features/design/__tests__/framing.test.ts` | `moveFraming` (seguimiento 1:1, límites, zoom 1–3), `layerKey` (ignora solo el encuadre), `artGeometry` (centrado, bordes, solo proporción, rotación de 90°), `unrotatedHole` y `dragOnPiece` (piezas giradas) |
| `.../styles.test.ts` | estilos integrados + de pack en un solo selector; `chooseStyle` |
| `.../groups.test.ts` | `scryfallIdOf`, `groupCards` (también fichas de Cockatrice), `stateOf`, `beforeDesignOf`, `usedNumbers`, `applyToDeck`, `removeDesign` |
| `.../renumber.test.ts` | `applyChanged`, `renumber`, `rebuildThumbnails` (errores, ediciones concurrentes) |
| `.../texts.test.ts` | cada variante de `DesignWarning` tiene texto, los idiomas por su nombre propio (`missingFonts`, `rulesEdited`, `missingName`), `isSevere`, nombres de maquetación únicos |
| `src/lib/__tests__/live-image.test.ts` | `LatestLoad` |

No hay tests de componente para el formulario ni para la vista previa; el comportamiento en vivo se comprueba ejecutando la app. Se ejecutan con `pnpm check` ([Tests y CI](Tests-y-CI)).

## Trampas conocidas

- No calcules geometría de cartas en la pantalla. La única geometría aquí es la colocación de la ilustración durante un arrastre, y refleja a propósito el cálculo del propio motor; un renderizado final de Rust siempre la sustituye.
- La comparación `design`/`original` es con `JSON.stringify`, así que el orden de las claves importa: usa siempre spread de los objetos existentes en lugar de reconstruirlos.
- Los efectos de `useDraft` omiten a propósito algunas dependencias (se basan en el id de la carta o la clave del grupo); añadirlas recargaría el borrador en cada cambio del mazo.
- Estado por cara: `face` vuelve a 0 cuando cambia el grupo seleccionado. En las maquetaciones split/aftermath las «caras» son partes de una sola cara impresa (`printedFaces === 1`, el selector dice «Parte N»); cada parte sigue teniendo su ilustración, así que la pestaña Arte con «Parte 2» elegida pone la de la mitad de abajo de una Secuela, y su botón «Arte de Scryfall» trae solo la ilustración de la segunda mitad (`art_from_scryfall` con `face = 1`, véase [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador)).
- Una `fingerprint` anterior a la última edición puede llegar tarde; comprueba siempre `upToDate` antes de tratarla como exacta.
- `WithTooltip` en lugar de `title=` nativo (lo vigila `pnpm check:title`); los modales son totalmente opacos.

## Por dónde empezar para ampliarlo

- Campo nuevo del formulario: añade el campo al modelo de Rust (`CardDesign`/`DesignOptions`/`FooterOptions`, `#[derive(TS)]`), regenera los bindings (`pnpm bindings`), añade un control en la función `Tab…` adecuada usando `change`, asegúrate de que el motor lo lee (si no, el hash no cambiará de forma visible) y escribe las cadenas fuente en inglés y añade su traducción al `design.json` de cada idioma (si no, falla `pnpm i18n`).
- Diálogo nuevo: añade un tipo de `DialogName` en `ui-store.ts`, móntalo en `src/App.tsx` y reutiliza `runJob` para los trabajos.
- Aviso nuevo: añade la variante de `DesignWarning` en Rust, un caso en `warningText` (**Deducido:** el `switch` no tiene `default`, así que el compilador debería señalar el caso que falte) y una línea de test en `texts.test.ts`.

En el móvil las filas del formulario ponen la etiqueta encima del control: `Row` de `src/components/fields.tsx` con `stackOnMobile`.

## Véase también

- [Visión general del diseñador](Visión-general-del-diseñador), [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos)
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador), [Diálogo Editar carta](Diálogo-Editar-carta)
- [Móvil](Móvil), [Ajustes y shell](Ajustes-y-shell), [Arquitectura del frontend](Arquitectura-del-frontend), [Stores de estado](Stores-de-estado), [IPC y manejo de errores](IPC-y-manejo-de-errores), [Internacionalización](Internacionalización), [Vista previa en vivo](Vista-previa-en-vivo)
