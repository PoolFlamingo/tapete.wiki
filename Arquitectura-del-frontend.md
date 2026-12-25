# Arquitectura del frontend

[English](Frontend-Architecture) · **Español**

El frontend es una interfaz de una sola página en React 19 + TypeScript servida dentro del WebView de Tauri 2 (WebKitGTK en Linux). Solo pinta y guarda el estado de pantalla: el parseo, Scryfall, la geometría de página, el procesado de imagen, el PDF y las estadísticas viven todos en Rust (véase [Arquitectura](Arquitectura)). Esta página describe cómo se monta la interfaz, los componentes compartidos, los helpers de `src/lib`, la configuración de las herramientas y las políticas de la UI (selección de texto, scroll, tooltips nativos, soluciones para WebKitGTK).

## Límites y reglas innegociables

| Regla | Dónde se impone / implementa |
|---|---|
| La UI habla con Rust solo mediante `call()` / `on()`, nunca con un `invoke` suelto. | `src/lib/ipc.ts` (`Commands`, `Events`, `call`, `on`). |
| Una sola geometría para pantalla y papel: las posiciones salen del `PagePlan` de Rust y la UI nunca las recalcula. | `src/stores/plan-store.ts` (`usePlan`), véase [Motor de maquetación](Motor-de-maquetación). |
| La vista web no sale a internet; toda la red la hace Rust. La única excepción es la galería de la comunidad de tweakcn, que se ve en un iframe del diálogo de temas (`frame-src https://tweakcn.com` en la CSP); el tema se sigue bajando por Rust. | CSP de `src-tauri/tauri.conf.json` (`connect-src: ipc: http://ipc.localhost`); véase [Fuentes externas](Fuentes-externas). |
| Todo el texto visible para el usuario pasa por `t("<cadena fuente en inglés>")`. | `src/components/language-provider.tsx`, `scripts/check-translations.mjs`; véase [Internacionalización](Internacionalización). |
| El scroll usa el `ScrollArea` compartido, nunca `overflow-auto`. | `src/components/ui/scroll-area.tsx`. |
| Nada de tooltips nativos con `title=`; se usa `<Tooltip>` / `<WithTooltip>`. | `scripts/no-native-title.mjs` (`pnpm check:title`) y la red de seguridad en ejecución `src/components/native-tooltips.tsx`. |
| El texto no se puede seleccionar salvo dentro de los campos y los «cuadros de copiar» (`select-text`). | `src/index.css` (`@layer base`). |
| Los tipos compartidos vienen de Rust (`#[derive(TS)]`), se generan en `src/bindings/` y no se editan a mano. | `pnpm bindings`; véase [IPC y manejo de errores](IPC-y-manejo-de-errores). |

## Mapa del código

| Ruta | Responsabilidad |
|---|---|
| `src/main.tsx` | Arranque: árbol de proveedores, tema previo al montaje, mostrar la ventana. |
| `src/App.tsx` | Monta `AppShell` (sus vistas) y todos los diálogos globales; arranca los hooks de inicio. |
| `src/components/` | Componentes compartidos que no son de una feature (proveedores, `ConfirmDialog`, `LoadState`, `fields.tsx`, `ErrorBoundary`, `NativeTooltips`, `LanguagePicker`, `Emoji`/`Flag`). |
| `src/components/ui/` | Primitivas al estilo shadcn sobre `radix-ui` (véase la tabla de abajo). |
| `src/lib/` | Helpers puros y la capa de IPC (`ipc.ts`, `image-url.ts`, `deck-ops.ts`, `cards.ts`, `jobs.ts`, `dialogs.ts`, `live-image.ts`, `errors.ts`, `languages.ts`, `by-language.ts`, `themes.ts`, `initial-theme.ts`, `installed-themes.ts`, `use-busy.ts`, `SmoothScroll.ts`, `stored-prefs.ts`, `utils.ts`). |
| `src/stores/` | Stores de Zustand, véase [Stores de estado](Stores-de-estado). |
| `src/features/<área>/` | Pantallas por área: `decklist`, `preview`, `export`, `variants`, `card-editor`, `library`, `stats`, `set-browser`, `shell`, `settings`, `design`, `search`, `recognize`, `tutorial` (los recorridos guiados, véase [Tutoriales](Tutoriales)), `table` (la mesa de juego, véase [Mesa de juego](Mesa-de-juego)), `friends` (amigos, mensajes e invitaciones, véase [Amigos y mensajes](Amigos-y-mensajes)), `transfer` (enviar y recibir decks, véase [Pasar decks](Pasar-decks)). |
| `src/i18n/` | Diccionarios de la interfaz, una carpeta por idioma (`<código>/`, un JSON por área, que funde el cargador), el traductor puro `translate.ts`, el cargador perezoso `load.ts`, los tipos `types.ts` y el glosario de los traductores `GLOSSARY.md`. Véase [Internacionalización](Internacionalización). |
| `src/assets/emoji/` | Las imágenes de Noto Color Emoji que usa la interfaz (las banderas del selector de idioma), con `sources.json` y `LICENSE.md`. Véase «Emoji y banderas» más abajo. |
| `src/bindings/` | Tipos TS generados desde Rust (no se editan). |
| `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles/` | Entrada de Tailwind 4, paletas de temas, letras locales, skins y materiales, véase [Temas y skins](Temas-y-skins). |
| `src/hooks/use-frame-focus.ts` | Devuelve el foco desde un visor `<iframe>`/`<embed>` al diálogo para que `Esc` siga funcionando. |

## Secuencia de arranque

`src/main.tsx` hace, en orden:

1. Solo en producción (`!import.meta.env.DEV`), un listener de `contextmenu` en fase de burbujeo llama a `preventDefault()` salvo que el evento ya esté `defaultPrevented` (así los menús contextuales de Radix sobre las cartas siguen funcionando, pero nunca aparece el menú «Recargar / Inspeccionar» del WebView).
2. `prepareInstalledThemes()` (`src/lib/installed-themes.ts`): inyecta el CSS de los temas de tweakcn instalados y los añade a `THEMES` **antes** de que React monte, porque `ThemeProvider` solo acepta un tema guardado que esté en `THEMES`.
3. `applyThemeBeforeMount()` (`src/lib/initial-theme.ts`): escribe `data-theme`, la clase `dark` y los atributos de skin/fondo/material en `<html>` para que ya el primer pintado tenga los colores correctos (sin destello blanco).
4. `loadDictionary(readLanguage())` (`src/i18n/load.ts`) y, cuando termina (`finally`), `mount()` renderiza el árbol de proveedores (abajo). Solo el inglés va en el paquete principal; esperar al trozo del idioma elegido antes del primer render evita que la app salga un instante en inglés. Si no carga, se monta igual y los textos caen al inglés.
5. Mientras tanto (sin esperar al diccionario ni a un pintado) `showWindow()` llama a `getCurrentWindow().show()`. La ventana se crea oculta y con fondo oscuro en `tauri.conf.json` (`visible: false`, `backgroundColor`), porque WebKitGTK no da fotogramas de animación (`requestAnimationFrame`) a una ventana oculta y esperar a un pintado hacía que la ventana apareciera unos 3 s tarde. Rust también la muestra en `PageLoadEvent::Finished` y con un hilo de respaldo de 3 segundos en `src-tauri/src/lib.rs`; el plugin window-state está configurado para **no** guardar la visibilidad.

```mermaid
flowchart TD
    A["React.StrictMode"] --> B["ErrorBoundary (límite de errors)"]
    B --> C["LanguageProvider"]
    C --> D["ThemeProvider"]
    D --> E["SmoothScrollClient"]
    D --> F["TooltipProvider"]
    F --> G["App"]
    F --> H["Toaster (sonner)"]
    F --> I["NativeTooltips"]
    G --> J["AppShell: cabecera + vista"]
    G --> K["Diálogos globales: AddCard, Variant, Link, CardEditor, Stats, SetBrowser, ..."]
```

Por qué este orden:

- `ErrorBoundary` lo envuelve todo para que un error de render muestre una pantalla de recuperación en vez de una ventana en blanco. Como está **fuera** de `LanguageProvider`, no puede usar `useLang()`; usa `standaloneTranslation` (el mismo diccionario, lee `tapete.lang` directamente).
- `LanguageProvider` está fuera de `ThemeProvider` porque el código de `initial-theme`/temas no necesita el idioma, pero cualquier diálogo necesita ambos.
- `TooltipProvider` engloba a `App` para que todo `Tooltip` comparta un único retardo (`TOOLTIP_DELAY`, 700 ms, definido solo en `src/components/ui/tooltip.tsx`; `skipDelayDuration` se fuerza a 0 para que Radix nunca abra un segundo tooltip al instante).

## `App.tsx`: vistas y diálogos globales

`App()` llama a tres hooks y renderiza `AppShell` más los diálogos siempre montados:

- `useInitialDeck()` (`src/features/shell/use-initial-deck.ts`): arranca `startAutosave()` e `startPlan()`, abre el último mazo (o crea uno), vuelve a renderizar las miniaturas de diseño obsoletas al abrir un mazo (`rebuildThumbnails`) e instala el deshacer/rehacer global `Ctrl/Cmd+Z` / `Ctrl/Cmd+Shift+Z` (se ignora dentro de inputs, textareas y `contenteditable`).
- `useAutoUpdate()` y `useUpdateNotices()`: el bucle de actualización automática y sus avisos (véase [Ajustes y shell](Ajustes-y-shell)).

**No hay router.** `AppShell` (`src/features/shell/app-shell.tsx`) conmuta según `useUi().view` (`"deck" | "library" | "search" | "design" | "table"`, tipo `View` en `src/stores/ui-store.ts`):

| `view` | Contenido |
|---|---|
| `deck` | Tres paneles redimensionables: `DecklistPanel` (izquierda, [Panel de la lista del mazo](Panel-de-la-lista-del-mazo)), `PreviewPane` (centro, [Vista previa en vivo](Vista-previa-en-vivo)), `ExportPanel` (derecha, [Exportación](Exportación)). |
| `design` | `DesignScreen` ([Interfaz del diseñador](Interfaz-del-diseñador)). |
| `library` | `LibraryScreen` ([Biblioteca de mazos](Biblioteca-de-mazos)). |
| `search` | La búsqueda de cartas ([Búsqueda de cartas](Búsqueda-de-cartas)). |
| `table` | `TableScreen` ([Mesa de juego](Mesa-de-juego)): la entrada o la mesa. En esta vista la cabecera no enseña el nombre del deck, como en la Biblioteca. Salir de ella deja la partida abierta en Rust y la guarda. |

Los diálogos (`AddCardDialog`, `VariantDialog`, `LinkDialog`, `BatchLinkDialog`, `CardEditorDialog`, `MoveToDialog`, `TokensDialog`, `StatsDialog`, `SetBrowserDialog`, `CollectionsDialog`, `ResourcesDialog`, `BatchDialog`, `PngDialog`) se montan una sola vez en `App` y los gobierna `useUi().dialog` (una unión discriminada `DialogName` con `kind`), que se abre con `useUi.getState().open({ kind: ... })`. `SyncThemes` también se monta aquí (carga los temas instalados desde Rust). El diálogo de Ajustes es estado local de `AppShell`.

Como los stores y los hooks de inicio viven en módulos independientes de `App`/`AppShell`, cambiar de vista no reinicia el mazo, el plan ni el autoguardado. La única excepción a «cambiar sale gratis» es la vista Diseñar: salir de ella con la carta sin guardar pregunta antes, porque `DesignScreen` se desmonta y perdería su borrador (`changeView` en `AppShell`, [Ajustes y shell](Ajustes-y-shell)). `AppShell` monta además `ConfirmClose`, la guarda que pregunta antes de cerrar la ventana.

## Disposición de los paneles

`react-resizable-panels` v4 está envuelto por `src/components/ui/resizable.tsx` (`ResizablePanelGroup`, `ResizablePanel`, `ResizableHandle`). Las disposiciones se persisten con `useDefaultLayout({ id, storage: localStorage })`:

| Id de la disposición (localStorage) | Propietario |
|---|---|
| `tapete.paneles` | Vista de mazo de `AppShell`: paneles `left` (por defecto 22, mín. 260 px), `center` (mín. 360 px), `right` (por defecto 22, mín. 260 px). |
| `tapete.panel-lista` | Dentro de `DecklistPanel`. |
| `tapete.paneles.disenar` | `DesignScreen`. |

Los identificadores de panel dentro de esas disposiciones guardadas estaban en español en la 4.1; `upgradePanelLayouts` (`src/lib/stored-prefs.ts`, que `main.tsx` llama antes del primer render) los reescribe, así que los tamaños guardados sobreviven a la actualización. Las claves no cambian.

`src/index.css` ensancha a 12 px la zona invisible de agarre de cada `[data-slot="resizable-handle"]` (la línea visible sigue siendo de 1 px) y mantiene siempre visibles los puntos del asa, para que los usuarios descubran que las columnas se pueden redimensionar.

## Componentes compartidos (`src/components/ui`)

Son componentes shadcn «new-york» (configuración en `components.json`, iconos de lucide, alias `@/`) adaptados al proyecto. Esta carpeta es de solo lectura y es el único sitio que aún importa `lucide-react`; todo lo demás pinta los iconos con `<Icon>` (véase [Iconos](Iconos)). Todos usan atributos `data-slot`; los skins y materiales de `src/styles/` apuntan a esos slots.

| Componente | Notas |
|---|---|
| `button.tsx` | Variantes/tamaños con `cva` (`xs`, `icon-xs`, `icon-sm`...). Por defecto `type="button"`, así que un botón dentro de un `<form>` nunca envía el formulario salvo que sea el botón de envío explícito. |
| `dialog.tsx` | Familia `Dialog*`. `DialogContent` implementa el **protocolo de salida** (véase abajo). `DialogBody` es el cuerpo con scroll (usa `ScrollArea`). `DialogForm`, `DialogCancel`, `DialogClose`. |
| `dialog-exit.ts` | Contexto `DialogExitContext` y `useDialogJob(active, interrupt)`: declara un trabajo en marcha dentro de un diálogo. |
| `form.tsx` | `Form`: el único `<form action>` permitido; cancela el `form.reset()` automático de React 19 tras una acción (haría que el Checkbox/Switch de Radix volvieran a su valor de montaje). Registra la acción en marcha en el diálogo y pasa un `AbortSignal` como 2.º argumento de la acción. |
| `scroll-area.tsx` | `ScrollArea` de Radix con arreglos para WebKitGTK (abajo). Props `viewportClassName`, `viewportStyle`, `onViewportChange(el)`. |
| `tooltip.tsx`, `with-tooltip.tsx` | Primitivas de tooltip y el helper `WithTooltip`. |
| `resizable.tsx` | Envoltorio del grupo de paneles. |
| `sonner.tsx` | `Toaster`; el tema sale de `useTheme().resolvedMode` (sin `next-themes`); cada toast tiene un botón de cierre interior. |
| `select.tsx`, `dropdown-menu.tsx`, `context-menu.tsx`, `popover.tsx`, `tabs.tsx`, `toggle.tsx`, `toggle-group.tsx`, `switch.tsx`, `slider.tsx`, `checkbox.tsx`, `input.tsx`, `progress.tsx`, `card.tsx`, `empty.tsx` | Primitivas estándar. `input.tsx` activa el corrector ortográfico en los inputs de texto normales salvo que la clase contenga `font-mono`. |
| `bar-chart.tsx`, `stacked-chart.tsx` | Gráficos SVG hechos a mano que usan las [Estadísticas](Estadísticas) (sin librería de gráficos). |

Componentes compartidos que no son de `ui`:

| Componente | Propósito |
|---|---|
| `src/components/fields.tsx` | Controles compactos de panel con la densidad de la casa: `FieldSection` (plegable, recuerda si está abierta en `tapete.seccion.<id>`), `Row` (una etiqueta con su control; `help` va por `WithHelp`, y `stackOnMobile` pone la etiqueta encima del control en el móvil y deja que una etiqueta larga baje de línea con el dedo, sin cambiar nada en escritorio), `NumberField` (escritura libre, confirma al perder el foco/Enter, limita y redondea al paso, flechas del teclado, Shift = x10), `SwitchRow`, `SelectField`, `SliderRow` (`onDrop` se dispara al confirmar, para repintados costosos). |
| `src/components/contextual-content.tsx` | `ContextualContent`: `ContextMenuContent` que ignora `pointerup`/`click` durante 250 ms tras abrirse, para que soltar el botón derecho que abrió el menú no active la opción que queda bajo el cursor. La hora de apertura la marca una referencia estable de callback cuando Radix monta el nodo del contenido, no al pintarse el envoltorio (que se pinta con el menú cerrado). Lo usan el menú de casilla, el de deck y los menús de la mesa de juego. Al cerrarse no le quita el foco a quien ya lo tenga: Radix lo devuelve al desmontar el menú, tras su animación de salida, y para entonces el diálogo que abrió una opción ya lo tiene en su campo. `AdaptiveDialog` cubre la otra mitad: mientras el menú se cierra, su cepo de foco se lo niega a un campo con `autoFocus` en el `focusout`, así que el diálogo recuerda quién lo pidió y se lo da al abrirse. Un campo de número usa `lib/select-on-focus.ts`, porque en Linux el método de entrada deshace la selección justo después del foco. |
| `src/components/confirm.tsx` | `ConfirmDialog`: diálogo corto de confirmación (variante `destructive`, se cierra solo antes de llamar a `onConfirm`). El opcional `alternativeAction: { text, onClick }` añade un tercer botón seguro a la derecha («Guardar y continuar»): es el que tiene el foco, variante por defecto, y la acción principal se queda en medio (contorno salvo que sea `destructive`). `onClick` devuelve `Promise<boolean> | boolean`, «si salió bien»: con `true` el diálogo se cierra, con `false` sigue abierto (quien falló ya avisó). Mientras corre, todos los botones están desactivados (con un spinner en la alternativa) y el diálogo no se puede cerrar, así que un segundo clic o Esc no pueden interrumpir un guardado. Lo usan la vista Diseñar y el shell ([Interfaz del diseñador](Interfaz-del-diseñador), [Ajustes y shell](Ajustes-y-shell)). |
| `src/components/load-state.tsx` | `LoadState`: lo que enseña una lista mientras carga (un giro y «Cargando…») o si falló (`message(error)` y «Reintentar»); recibe el alto por `className` para que lo que viene después no haga saltar el diálogo. Lo usan las listas del historial de partidas. |
| `src/lib/use-busy.ts` | `useBusy()` → `[busy, wrap]`: para los botones que lanzan algo lento (crear una sala o entrar, invitar, empezar). `wrap(f)` pone `busy` mientras `f` corre y no hace caso de otra llamada hasta que acaba, así un doble clic no lo hace dos veces. |
| `src/components/error-boundary.tsx` | Límite de errores como clase, con «Volver» / «Recargar la ventana». Avisa al usuario de que los mazos están a salvo en la biblioteca local. |
| `src/components/stacking-toggle-group.tsx` | `StackingToggleGroup`: un `ToggleGroup` para opciones con textos largos, en una fila si caben y si no en columna (abajo). |
| `src/components/sliding-tabs.tsx` | `SlidingTabs`: el resaltado de la pestaña elegida se desliza desde la anterior, en todos los controles segmentados y barras de pestañas (abajo). |
| `src/components/native-tooltips.tsx` | Red de seguridad en ejecución para el `title` nativo (abajo). |
| `src/components/smooth-scroll-client.tsx` | Monta `SmoothScroll` según el ajuste «Scroll suave». |
| `src/components/theme-provider.tsx`, `language-provider.tsx` | Proveedores heredados; véanse [Temas y skins](Temas-y-skins) e [Internacionalización](Internacionalización). |
| `src/components/language-picker.tsx` | `LanguagePicker`: un `Select` de idiomas (bandera + nombre propio, cada elemento con su atributo `lang`), por defecto con todo `LANGUAGES`. Lo usan el idioma de la interfaz (Ajustes) y el de diseño (panel de exportar, vista previa de Diseñar). |
| `src/components/emoji.tsx` | `Emoji`, `Flag`, `emojiUrl`, `notoName`, `flagOf`: emoji y banderas como imágenes de Noto (abajo). |
| `src/components/icon.tsx` | `Icon`: cualquier icono de Iconify por su id (`lucide:crown`, `game-icons:crossed-swords`), incluido o traído por Rust; véase [Iconos](Iconos). |
| `src/components/icon-picker.tsx` | `IconPicker`: el selector de iconos de Iconify (colección, búsqueda en «Todas las colecciones», filtro, páginas); véase [Iconos](Iconos). |

### El protocolo de salida de los diálogos

`DialogContent` (`src/components/ui/dialog.tsx`) decide si salir de un diálogo necesita confirmación. Las cuatro salidas (Esc, clic en el fondo, la X y los botones de salida `DialogCancel`/`DialogClose`) pasan por una sola función, `requestExit`. Pregunta «¿Interrumpir lo que está en marcha?» si:

- hay dentro una acción de `Form` en marcha, o un trabajo declarado mediante la prop `busy` / `useDialogJob`; si se responde que sí, se dispara el `AbortSignal` de la acción; o
- el usuario ha escrito algo: cuentan los eventos `input` de confianza y los clics de confianza en checkbox/switch/radio dentro de **este** diálogo, salvo dentro de `[data-filter]`, deslizadores, rangos e `input[type=search]` (buscar o mover no es «datos sin guardar»). Pasa `unsavedChanges={false}` en los diálogos que siguen abiertos tras guardar o que no tienen nada que perder (p. ej. `ConfirmDialog`, el diálogo de Ajustes).

Cerrar porque un trabajo *ha terminado* (la acción llama a `onClose`) es estado del padre, no una salida del usuario, así que nunca pregunta.

El protocolo de salida solo cubre cerrar **un diálogo**. Cerrar **toda la app** es otra guarda (`ConfirmClose`, [Ajustes y shell](Ajustes-y-shell)) que necesita saber qué diálogos abiertos tienen un proceso en marcha o texto sin guardar. `DialogContent` no puede informarlo él mismo: los ficheros de `src/components/ui/` son de solo lectura (heredados, no se editan), así que cada diálogo que lo necesita lo declara con `useCloseGuardState({ inProgress, unsaved })` de `src/lib/open-dialogs.ts`, pasando los mismos valores que da a `DialogContent` como `busy` / `unsavedChanges`. Convención para un diálogo nuevo con un proceso largo o estado propio sin guardar: pasar ambos a `DialogContent` y llamar al hook en el componente que lo pinta.

### El resaltado que se desliza entre pestañas

`SlidingTabs` se monta una sola vez en `main.tsx` y no pinta nada por sí mismo. Un `MutationObserver` sobre `aria-checked` y `aria-selected` ve apagarse una pestaña y encenderse otra en el mismo cambio, antes de que se pinte. Así todos los `ToggleGroup` y `TabsList` tienen el efecto sin código propio y `components/ui/` no se toca. Una barra de pestañas hecha a mano lo pide con `data-sliding-tabs` en su grupo (las pestañas del mazo en el móvil).

- **Una copia encendida y recortada.** Mientras se desliza (220 ms), encima del grupo hay una copia con todas las pestañas encendidas, y lo que se anima es su `clip-path`. Antes se probó a mover un fondo por detrás de los textos: durante un momento el texto queda con el color del fondo equivocado y no se lee. Con el recorte, cada letra cambia de color justo donde pasa el borde.
- **La forma.** En un grupo unido solo están redondeados los extremos, así que por el camino el resaltado va redondeado por las cuatro esquinas (`cornersOnTheWay`) y al llegar toma la forma de la pestaña nueva. Solo rellena el interior del marco de la pestaña (`filledBox`), y por eso el último fotograma coincide con el estado en reposo.
- **En reposo no queda nada.** La copia se quita y cada pestaña se pinta sola con su tema y su skin. Si entretanto el grupo se mueve, cambia de ancho o desaparece, el deslizamiento termina en el acto. Si se elige otra pestaña a medio camino, sale desde donde está el resaltado.
- **Dónde no se desliza.** Si las dos pestañas no están en la misma fila o columna (`inLine`), el resaltado cruzaría por encima de otras, así que el texto y el fondo se funden a la vez. Tampoco en las pestañas que son botones sueltos, cada uno con su marco (la pantalla de vida y la mano completa del móvil). La barra de abajo del móvil no tiene fondo que mover: se funde su color.
- **Menos movimiento.** No se mueve nada si el sistema pide reducir el movimiento o, en la mesa, con «Reducir animaciones».

La geometría (`src/lib/tab-slide.ts`) es pura y tiene sus propias pruebas.

### Una fila o una columna, nunca dos filas

Un grupo de pestañas no se parte nunca en dos filas: un control unido que se rompe por la mitad deja esquinas y marcos sueltos y ya no se lee como una sola elección. Ni un `ToggleGroup` ni un `TabsList` llevan `flex-wrap`. Las opciones con textos largos usan `StackingToggleGroup`: cómo enviar un mazo, si se recibe y qué hacer con el que ya está aquí ([Pasar decks](Pasar-decks)).

- **Se mide solo.** Que las opciones quepan depende del idioma, del tamaño que enseña cada una y del ancho del diálogo. Por eso, en cada pintado, cuando cambia su ancho y cuando llega una fuente, se coloca como fila y se mide antes de que se vea; si algo se queda fuera, recibe `data-stacked`. Mide siempre la fila, nunca lo que está enseñando, y así vuelve a ser una fila cuando hay sitio.
- **Una columna y no un scroll horizontal.** Son decisiones: con un scroll, alguna de las opciones quedaría fuera de la vista.
- **Su ancho no depende de su contenido** (`w-0 min-w-full`). Dentro de un `ScrollArea`, cuyo `div` interior es una tabla, la fila ensancharía a su contenedor y siempre parecería que cabe.
- **El aspecto** está en `index.css`, con `:where` para que una skin siga mandando sobre sus esquinas y su marco. Hera, además, baja el radio del grupo cuando va en columna.

## Referencia de `src/lib`

| Fichero | Exports y papel |
|---|---|
| `ipc.ts` | Interfaz `Commands` (nombre del comando a `{ args, result }`, una entrada por cada `#[tauri::command]`), `call<C>()`, interfaz `Events` (nombre del evento a payload, p. ej. `"resolve://progress"`, `"export://done"`, `"update://progress"`) y `on(event, handler)`, que importa `@tauri-apps/api/event` de forma diferida y devuelve la función para dejar de escuchar. Añadir un comando de Rust significa añadir aquí su fila; entonces el compilador comprueba nombre y tipos en cada punto de llamada. |
| `errors.ts` | `isAppError`, `errorMessage(e, t)`: texto fuente en inglés por cada `ErrorCode`, traducido con `t()` e interpolado con `AppError.params`; `REASONS` da un texto propio a cada `params.reason` conocido de `Rejected` (mesa de juego) y `params.code` de `Server`. Véase [IPC y manejo de errores](IPC-y-manejo-de-errores). |
| `image-url.ts` | Constructores de URL para el protocolo `tapimg://` que sirve `src-tauri/src/protocol.rs`: `thumbnailUrl` (`r/<blob>/<b64url(PreviewParams)>/<ancho>`), `searchUrl` (`t/`), `designUrl` (`d/`), `layerUrl` (`c/`), `artUrl` (`b/`), `extraUrl` (`x/`), `tableUrl` (`m/`, imágenes de la mesa de juego; `null` para el reverso genérico, que pinta la pantalla), `protocolRootUrl()` (base que usan las letras de los temas, `f/`). `WIDTHS = [146, 244, 488, 672, 745, 1000]`. La base sale de `convertFileSrc("", "tapimg")`, así que es correcta en cada plataforma (`tapimg://localhost/` en Linux/macOS, `http://tapimg.localhost/` en Windows). `encodeParams()` convierte `PrintSettings` + `CardEdits` en `PreviewParams`. |
| `stored-prefs.ts` | Las preferencias que la 4.1 guardaba en `localStorage` tenían nombres y valores en español; cada lector pasa por aquí lo que ha leído, que entiende los antiguos y los reescribe en inglés (`upgradeScreenPrefs`, `upgradeLibraryPrefs`, `upgradeThemes`, `upgradePanelLayouts`...). Solo se renombran nombres y valores conocidos, nunca lo que escribió una persona. |
| `deck-ops.ts` | Operaciones puras de lista sobre `DeckCard[]`: `newId`, `moveCard`, `moveGroup`, `duplicateCards`, `removeEntries`, `insertCards`, `updateCards`, `emptySlots` (cartas en blanco para «Añadir página»). Sin React/Tauri, así que se prueban directamente con tests unitarios. |
| `cards.ts` | Helpers de carta: `backImage`, `customCard`, `nameFromFile` (quita carpeta, extensión, numeración como `0001 - `, marcas de copia como `(1)`/`~2`), `MARKS` (etiquetas de `DeckCard.mark`), `cardBadges(card)` (insignias CUSTOM, `↩ EN`, LOWRES, PLACEHOLDER, MISSING, PROXY/DRAFT del diseño), `listToReapply` / `applyReapplied` («Reaplicar idioma»). |
| `jobs.ts` | `runJob(progressEvent, doneEvent, launch, onProgress)`: lanza un trabajo largo de Rust y conecta sus eventos (véase abajo). |
| `close-guard.ts` | `pendingItems(unsavedDeck)` / `hasPendingWork(p)`: qué se perdería o interrumpiría al cerrar la ventana (trabajo en marcha, actualización en curso, diálogo ocupado o sin guardar, carta sin guardar, mazo que no se pudo guardar, una partida abierta en la mesa). Lee los stores; lo usa `ConfirmClose`. Véase [Ajustes y shell](Ajustes-y-shell). |
| `open-dialogs.ts` | Registro del estado propio de los diálogos abiertos para la guarda de cierre: `registerDialog`, `dialogsState`, hook `useCloseGuardState({ inProgress, unsaved })`. |
| `dialogs.ts` | Diálogos de ficheros que recuerdan carpetas: `openForImport`, `saveForExport`, `chooseExportFolder`. Único punto de entrada para los diálogos de ficheros. Véase [Ajustes y shell](Ajustes-y-shell). |
| `live-image.ts` | Helpers de vista previa en tiempo real: `LatestLoad` (carga una imagen cada vez, solo sobrevive la última pedida), `useLiveImage`, `useBurst` (¿un valor cambia más rápido que cada 250 ms?), `useThrottled` (throttle con valor final). Véase [Vista previa en vivo](Vista-previa-en-vivo). |
| `form-factor.ts` | `useFormFactor()` / `currentFormFactor()` → `{ size: "desktop" \| "tablet" \| "phone", touch, horizontal }` y los atributos `data-form-factor` / `data-touch` de `<html>`. Véase «Formato, táctil y móvil» más abajo y [Móvil](Móvil). |
| `platform.ts` | `getPlatform()`, `isMobilePlatform()`, `useIsMobile()`: si de verdad es Android o iOS (con el comando `app_platform`), a diferencia de una ventana estrecha. |
| `app-window.ts` | `useAppWindow()` (`complete`), `toggleFullscreen()` (en cola), `minimizeWindow()`, `closeWindow()` e `initWindow()` (lee la ventana, sigue sus cambios de tamaño y engancha F11; solo escritorio): véase [Ajustes y shell](Ajustes-y-shell). |
| `long-press.ts` | El equivalente táctil del clic derecho: `createDetector` (puro) y `useLongPress` (500 ms, 8 px). |
| `back.ts` | El botón «atrás» de Android: `registerBack`, `setDefaultBack`, `goBack()`, `bindBack()`. |
| `mobile-section.ts` | `backOnEscape`: «atrás» dentro de una sección de un diálogo del móvil vuelve a su lista. |
| `lifecycle.ts` | `saveAll()` y `hookLifecycle()`: guardan el deck y la carta abierta al irse la app a segundo plano. |
| `keyboard.ts` | `hookKeyboard()` / `createKeyboardWatcher`: el teclado de la pantalla como `--visible-height` y `data-keyboard` en `<html>`. |
| `scanner.ts` | La única entrada al plugin de escanear códigos (leer el QR de [Pasar decks](Pasar-decks)). |
| `themes.ts`, `initial-theme.ts`, `installed-themes.ts` | Catálogo de temas y helpers de tema para el arranque; véase [Temas y skins](Temas-y-skins). |
| `SmoothScroll.ts` | Port a TypeScript de «SmoothScroll for websites» (anima el `scrollTop` nativo; no es Lenis). Puerta solo para escritorio: activo con cualquier user agent no móvil, porque la comprobación de Chrome/Safari original dejaba fuera algunos user agents de WebKitGTK. `canScrollY` se exporta como función pura. |
| `languages.ts` | La tabla única de los 15 idiomas: `LANGS`, el tipo `Lang`, `LANGUAGES` (`code`, `native`, `country`, `locale`, `printed`), `isLang`, `languageInfo(code)` (con un código desconocido, el inglés), `localeOf(lang)` y `SCRYFALL_LANGUAGES` (los 11 con cartas impresas, el inglés primero y el portugués con su nombre corto). Los códigos son los de Scryfall (`pt`, `zhs`, `zht`) para que los idiomas de la interfaz, del diseño y del deck compartan claves; la etiqueta BCP-47 va en `locale` y es la que usan todas las llamadas a `Intl` y `<html lang>`. Véase [Internacionalización](Internacionalización). |
| `by-language.ts` | Leer y escribir el `ByLang<T>` de Rust más allá de `es`/`en`: `byLanguage` (cae a `en`, como `ByLang::get`), `hasLanguage`, `withLanguage`, `textsFor` (sin respaldo inglés para los demás idiomas, como `FaceDesign::texts`) y `lacksTextIn`. Hace falta porque `ts-rs` no sabe aplanar el mapa genérico y el binding solo enseña `es` y `en`. Véase [Motor del diseñador](Motor-del-diseñador). |
| `utils.ts` | `cn()` (`clsx` + `tailwind-merge`). |

### Trabajos largos: `runJob`

`src/lib/jobs.ts` resuelve una condición de carrera: un trabajo corto de Rust puede emitir su evento final **antes** de que el `invoke` que lo lanza devuelva su `jobId`. Por eso el helper (1) se suscribe primero a los eventos de progreso y de fin, (2) lanza, (3) guarda en un búfer los eventos que llegan mientras `jobId` aún es desconocido, y luego los reproduce/filtra por `jobId`, y (4) devuelve `{ jobId, fin }`, donde `fin` se resuelve con el payload de fin (también cuando lleva un error). Quienes lo llaman (`resolveDecklist` en `src/features/decklist/actions.ts`, `src/features/export/actions.ts`, `png-dialog.tsx`, `batch-dialog.tsx`, `batch-link.tsx`, `completeLanguage` en `src/features/design/renumber.ts`, `withProgress` en `src/features/table/connection.ts`) reflejan el progreso en `useJob` (véase [Stores de estado](Stores-de-estado)) y cancelan con `job_cancel` o `export_cancel`.

## Emoji y banderas

La interfaz nunca depende de la letra de emoji del sistema para lo que pinta ella. `src/components/emoji.tsx` lleva cada emoji a una imagen de Noto Color Emoji de `src/assets/emoji/` (`import.meta.glob`, fichero `emoji_u<puntos de código>` sin el selector de variante `U+FE0F`); `<Emoji>` la pinta a 1em, o el carácter tal cual si la app no trae esa imagen; `<Flag country="ES">` compone la bandera con dos indicadores regionales. Por qué imágenes y no una letra: WebKit en macOS no pinta letras COLRv1, y la Segoe UI Emoji de Windows no tiene banderas, así que allí el selector de idioma enseñaría letras en vez de banderas.

Las imágenes las copia `scripts/emoji-noto.mjs` (las banderas de `src/lib/languages.ts` y los emoji que se le pasen; con `--from <clon>`, sin red) de un commit fijo de `googlefonts/noto-emoji`: las banderas de `third_party/region-flags/waved-svg/` (dominio público) y el resto de `2D/svg/` (Apache 2.0, `LICENSE.md`). `sources.json` guarda el commit y la ruta de origen y el SHA-256 de cada fichero. Un SVG de más de 64 KB (la bandera de España, por su escudo) se guarda como PNG de 128 px de ancho pasado por Inkscape: a 1em el detalle no se ve. Donde un símbolo es solo un icono, se usa un `<Icon>` (la cuenta de cartas diseñadas de la lista de la biblioteca lleva un `lucide:pencil`, no el carácter `✎`).

## Formato, táctil y móvil

Una sola interfaz que se reorganiza según el formato de la pantalla; el detalle, con sus porqués, está en [Móvil](Móvil). Lo que añade a los cimientos del frontend:

- **Formato.** `useFormFactor()` (`src/lib/form-factor.ts`) decide `size` (`phone` por debajo de 640 px o con dedo y lado corto de menos de 600 dp, `tablet` por debajo de 1024, si no `desktop`), `touch` (puntero grueso, Android/iOS o formato forzado) y `horizontal`, y escribe `data-form-factor` / `data-touch` en `<html>`. `main.tsx` llama a `currentFormFactor()` antes del primer pintado para que los atributos estén desde el principio. `VITE_TAPETE_FORMATO=phone|tablet` lo fuerza en desarrollo. Los componentes que solo dependen del sitio usan `size`; los que dependen del dedo, `touch`; lo propio de la plataforma, `isMobile()`. En cada evento, «dedo» es solo `pointerType === "touch"`: el lápiz va como el ratón (`hasHover`, `thresholdFor`). Todo lo añadido para lo táctil depende de eso, así que el escritorio con ratón se comporta como antes, también en una ventana de 960–1023 px que por ancho es `tablet`.
- **Componentes táctiles** (`src/components/`): `AdaptiveDialog` (a pantalla completa en el móvil, anulando cualquier `sm:max-w-*`…`2xl:max-w-*` del diálogo), `Sheet` (una hoja de abajo o de un lado), `SectionList` + `SectionBar` (una lista que entra en secciones), `TopBar` (la barra de arriba de 3 rem de cada pantalla del móvil) y `MenuSheet` con sus filas (`MenuRow`, `MenuButton` «⋯» e `SheetItem`/`SubSheet`/`SheetCheckbox` para pintar un menú de Radix como hoja; el único patrón de toda hoja del móvil), `LongPress`, `WithHelp` / `TouchHelp` / `TapHelp` (tooltips con información que funcionan con un toque; `WithHelp` acepta `helpClassName` para las clases de su «i»), `TouchLabels` (un botón de icono mantenido pulsado enseña su nombre; montada en `main.tsx`) y `ResizeHandle` (una zona de agarre más gruesa en los separadores de paneles). `components/ui/` sigue de solo lectura, así que cada uno es una envoltura.
- **Gestos** contados en módulos puros, con los hooks finos: `preview/zoom-gestures.ts` (zoom con pellizco de las hojas), `design/gestures.ts` (arrastre y pellizco de la ilustración, contados una vez por fotograma) y `design/rectangle.ts` (recorte con el pulgar), `table/gestures.ts` (umbral de arrastre, doble toque, zoom y desplazamiento del tablero), `table/enlarge.ts` (leer una carta en grande con un toque en vez de pasar el ratón) y `table/table-format.ts` (`useMobileTable`).
- **Bordes del sistema.** `main.tsx` arranca además `hookLifecycle()` (en Android e iOS) y `bindBack()` (solo Android); `AppShell` arranca `hookKeyboard()` (el teclado solo se da por abierto con un campo de texto con el foco) y registra la acción de «atrás» por defecto cuando el formato es táctil (no sale de la app con un trabajo largo en marcha o una actualización bajando). El botón «atrás» solo cierra capas de Radix (`data-state="open"`) y manda su `Escape` al elemento con el foco.
- **Salvaguardas.** `pnpm check:touch` (`scripts/no-hover-only.mjs`) falla ante un manejador de pasar el ratón o de clic derecho sin un comentario `// touch:` que diga cómo se hace con el dedo. En `index.css`, `html[data-touch]` sube el texto al 108 %, deja los botones, campos, listas desplegables y filas de menú en 2,5 rem como mínimo, rellena `#root` con las zonas seguras tal cual (0 en Android, donde la actividad deja fuera la muesca y las barras), hace rejilla todo `ScrollArea` de un diálogo y da al propio diálogo `overflow-y: auto`, y oculta las pistas de atajos de los menús. Un manejador `keydown` global debe tratar `e.target` como posible `document` (`instanceof Element`), porque el `Escape` sintético del botón «atrás» se lanza sobre el elemento con el foco, o sobre `document` si nada lo tiene.
- **Tests.** `src/lib/__tests__/form-factor.test.ts`, `back.test.ts`, `long-press.test.ts`, `keyboard.test.ts`, `mobile-section.test.ts` y los tests de gestos junto a cada área (solo lógica pura, porque el entorno es `node`).

## WebKitGTK y consideraciones de plataforma

La versión de Linux corre sobre WebKitGTK, que se comporta distinto de Chrome; el scroll hay que probarlo ahí. Soluciones concretas en el código:

- **`ScrollArea` nunca vuelve a renderizar su viewport cuando cambian los hijos.** El `Viewport` de Radix renderiza un `<style>` hermano con `dangerouslySetInnerHTML={{ __html }}`; React 19 compara la identidad del objeto, así que cada render reescribía la hoja de estilos, y en WebKitGTK eso fuerza un recálculo de estilos de todo el documento (~50 ms), lo que provocaba tirones al hacer scroll de contenido virtualizado. `ScrollArea` construye el viewport una sola vez con `useMemo` y pasa los hijos reales a través de un contexto (`ViewportChildrenContext` / `ViewportContent`); `style` se compara por valor para mantener estable el memo.
- **`ScrollBar` usa `forceMount`**: Radix desmontaba la barra 600 ms después de dejar de hacer scroll y la volvía a montar con el siguiente movimiento; ese cambio de estado volvía a renderizar el viewport y reescribía otra vez el `<style>` (un fotograma de ~120 ms en el primer tick de la rueda tras una pausa). Las barras ocultas usan `data-[state=hidden]:pointer-events-none opacity-0`.
- El viewport tiene `relative` para que los inputs ocultos con posición absoluta (los inputs de formulario del `Checkbox` de Radix) se midan contra el elemento que hace scroll y no contra la raíz, que no recorta (si no, los cuerpos de los diálogos ganaban una enorme zona de scroll vacía).
- **Las alturas máximas van en el viewport** (`viewportClassName`/`viewportStyle`); un `max-height` en la raíz no hace nada porque la raíz no recorta.
- Los tooltips nativos los dibuja GTK con el tema del sistema y se ven ajenos; de ahí la prohibición de `title`.
- A diferencia de Chrome, WebKit no deja seleccionar texto dentro de un input cuando un ancestro tiene `user-select: none`; `src/index.css` vuelve a activar la selección en `input`, `textarea` y `[contenteditable]`.
- La escala de la UI usa el `font-size` de la raíz (rem), nunca el `zoom` de CSS: `zoom` rompe `position: fixed` y el posicionamiento por `getBoundingClientRect` de Radix en WKWebView (véase [Temas y skins](Temas-y-skins)).
- En una pantalla sin GPU (CI/nube), las animaciones de entrada de los diálogos no avanzan y los dejan invisibles pero bloqueando los clics; ejecuta la app bajo Xvfb con `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1` (no hace falta en un escritorio real).

### Política de scroll

Usa siempre el `ScrollArea` compartido (`DialogBody` para los cuerpos de diálogo). Los únicos `overflow-auto` que quedan en `src/` son el `<pre>` del límite de errores y el contenido de los menús/select de Radix (que tienen sus propias reglas de `max-h`). Las listas cuyos items tienen borde o anillo de foco llevan padding `p-1` para que los anillos no se corten en el borde del scroll. `ScrollArea.onViewportChange(el)` entrega el elemento que realmente hace scroll; el panel de vista previa, el diálogo de añadir carta, el explorador de sets, la biblioteca y otros lo ponen en el contexto `ScrollRootContext`, y `useVisible(el)` (`src/features/preview/visibility.tsx`) lo usa como `root` de un `IntersectionObserver` con `rootMargin: "100% 0px"` (una pantalla por encima y otra por debajo). Las páginas fuera de pantalla conservan sus cajas pero desmontan su `<img>`, de modo que WebKit libera los bitmaps y Rust solo procesa lo que se ve. La raíz debe ser el viewport, no el documento, porque el propio documento nunca hace scroll (véase [Vista previa en vivo](Vista-previa-en-vivo)).

### Política de selección de texto

`src/index.css`: `body { user-select: none }` (sensación de app de escritorio); `input`, `textarea`, `[contenteditable]` llevan `user-select: text`; los «cuadros de copiar» de solo lectura añaden la clase de Tailwind `select-text` (p. ej. el mensaje del límite de errores). Los elementos interactivos (`button`, `[role=button]`, `a[href]`, `select`, `summary`, `label[for]`) llevan `cursor: pointer` porque el preflight de Tailwind pone `cursor: default` en los botones.

### Prohibición del `title` nativo (dos capas)

1. Estática: `scripts/no-native-title.mjs` escanea todo `.tsx` y falla si una etiqueta HTML en minúscula, o uno de los componentes de paso (`Table*`, `Badge`, `Label`, `Button`), lleva un atributo `title=`. Props como `titulo=` en nuestros propios componentes están bien. Se ejecuta en `pnpm check` y en el hook de pre-commit.
2. En ejecución: `NativeTooltips` (montado en `main.tsx`) usa un `MutationObserver` sobre `document.body` para mover cualquier `title` a `data-native-title` (y a `aria-label` si el elemento no tiene nombre accesible), y luego lo muestra con el `Tooltip` de la casa anclado a un `span` fijo e invisible colocado sobre el elemento señalado, con el mismo retardo. `iframe`/`frame` están exentos (su `title` es el nombre accesible). En desarrollo registra un aviso en la consola por cada conversión.

`Tooltip` también corrige una rareza de Radix: con un tooltip abierto sobre un modal, el primer `Esc` cerraba solo el tooltip. `TooltipContent` reenvía el `Escape` a la capa inferior cuando el tooltip se ha desmontado de verdad (`forwardEscape`, solo si existe un diálogo/menú/listbox).

### Regla de composición de `WithTooltip`

`WithTooltip` renderiza él mismo `<TooltipTrigger asChild>`. Al combinarlo con otro trigger de Radix (`DropdownMenuTrigger`, `PopoverTrigger`, `DialogTrigger`...), el tooltip debe ser el envoltorio **exterior** (`<WithTooltip><DropdownMenuTrigger asChild><Button/></DropdownMenuTrigger></WithTooltip>`); al revés se rompe la fusión de refs/handlers y el menú deja de abrirse. Un `content` vacío o nulo renderiza el hijo sin tocar.

## Convenciones de diseño

Radio de 14 px (`--radius` forzado en `src/index.css`), densidad de 10 px (`p-2.5` / `gap-2.5`), texto base `text-xs`, títulos de sección `text-[11px] uppercase`. Los detalles y el sistema de temas/skins están en [Temas y skins](Temas-y-skins); la lista completa de convenciones está en [Convenciones](Convenciones). El feedback es `toast` de `sonner` (errores: `toast.error(message(e))`).

## Configuración de las herramientas

| Fichero | Contenido |
|---|---|
| `package.json` | Scripts (`dev`, `build` = `tsc && vite build`, `check`, `check:types`, `check:biome`, `check:title`, `check:touch`, `i18n`, `icons`, `check:icons`, `check:knip`, `test`, `bindings`, `check:clippy`, `check:rust-fmt`, `test:rust`, `release`). `pnpm@12` fijado en `packageManager`, `engines.node >= 22`. React 19, Vite 7, Vitest 5, Tailwind 4 (`@tailwindcss/vite`), `zustand` 5, `react-resizable-panels` 4, `@dnd-kit/core`, `sonner`, `radix-ui`, `lucide-react` (solo en `components/ui/`), `@iconify/utils`; de desarrollo, `@iconify/json` (lo lee `scripts/bundle-icons.mjs`). |
| `vite.config.ts` | Plugins `react()` + `tailwindcss()`; alias `@` a `src`; puerto fijo 1520 (`TAPETE_PUERTO` lo cambia; no el 1420 de Tauri, que usa otro proyecto en el mismo equipo) con `strictPort`; ignora `src-tauri/**` en el watcher (Cargo lo recompila); `clearScreen: false` para que los errores de Rust sigan visibles; `TAURI_DEV_HOST` opcional para HMR a través de un host de la LAN (HMR en el puerto siguiente, 1521). |
| `vitest.config.ts` | `environment: "node"` (sin DOM: los tests simulan `localStorage` ellos mismos), `restoreMocks`, incluye `src/**/*.test.ts(x)` y `scripts/**/*.test.mjs`. |
| `tsconfig.json` | `strict`, `noUnusedLocals/Parameters`, `noFallthroughCasesInSwitch`, `jsx: react-jsx`, alias de rutas `@/*`, `include: ["src"]`. `tsconfig.node.json` cubre `vite.config.ts`. |
| `biome.json` | Formateador: tabuladores, ancho de línea 100, comillas dobles, comas finales. Linter recomendado con muchas reglas de a11y desactivadas (es una app de escritorio con controles propios) y `useExhaustiveDependencies` desactivada. Ignora `src/bindings`, `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles`, `plans`, `tmp`, `dist`. Formateador de CSS desactivado. |
| `knip.json` | Comprobación de código muerto (`pnpm check:knip`): ficheros/dependencias/binarios sin usar; reglas de `exports`/`types` desactivadas; ignora `src/bindings/**`. |
| `components.json` | Ajustes del CLI de shadcn (estilo `new-york`, `cssVariables: true`, alias). |
| `pnpm-workspace.yaml` | `minimumReleaseAge: 1440` (solo versiones de hace más de un día) y `allowBuilds: esbuild`. Regenera el lockfile con la versión de pnpm fijada; de lo contrario, otro pnpm podría resolver versiones recién publicadas que luego la instalación del mantenedor rechaza. |
| `lint-staged.config.mjs` + `.husky/pre-commit` | Al hacer commit: `biome check --write` sobre TS, `biome format --write` sobre JSON/HTML, `rustfmt --edition 2021` a pelo sobre los `.rs` preparados (nunca `cargo fmt`, que reformatearía ficheros que no se han tocado); luego `tsc --noEmit` en todo el proyecto, `pnpm i18n`, `pnpm check:title` y `pnpm check:clippy` si cambió Rust. |

Véase [Tests y CI](Tests-y-CI) para saber cómo se ejecutan en CI, y [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) para la puesta en marcha inicial.

## Tests que protegen los cimientos del frontend

`src/lib/__tests__/`: `cards.test.ts`, `deck-ops.test.ts`, `dialogs.test.ts`, `errors.test.ts`, `languages.test.ts` (los 15 idiomas en el orden de `LANGS`, locales BCP-47 canónicos, los 11 de Scryfall, un código desconocido cae al inglés), `live-image.test.ts`, `image-url.test.ts`, `initial-theme.test.ts`, `installed-themes.test.ts`, `jobs.test.ts`. `src/i18n/__tests__/translate.test.ts` cubre la cadena de respaldo, los plurales y el formato de los números; `src/components/__tests__/emoji.test.tsx` comprueba que la bandera de cada idioma tiene imagen (pintada con `react-dom/server`, sin DOM). Los tests de los stores se listan en [Stores de estado](Stores-de-estado). No hay tests de componentes con DOM: el entorno de Vitest es `node`.

## Por dónde empezar para ampliarlo

- Comando nuevo de Rust: añade la fila a `Commands` en `src/lib/ipc.ts`, exporta los tipos con `#[derive(TS)] #[ts(export)]` y ejecuta `pnpm bindings`.
- Evento nuevo de Rust: añádelo a `Events` en `ipc.ts`; para un trabajo largo usa `runJob`.
- Diálogo nuevo: constrúyelo con `Dialog*` (`DialogBody` para el scroll, `DialogForm` para formularios), añade una variante de `DialogName` en `ui-store.ts` y móntalo en `App.tsx`.
- Texto nuevo: `t("English source")` más una entrada en el diccionario de cada idioma, véase [Internacionalización](Internacionalización).
- Emoji nuevo en la interfaz: `node scripts/emoji-noto.mjs <emoji>` y pintarlo con `<Emoji>`.
- Preferencia persistida nueva: véase [Stores de estado](Stores-de-estado) para las claves que ya se usan.

## Véase también

- [Arquitectura](Arquitectura), [IPC y manejo de errores](IPC-y-manejo-de-errores)
- [Stores de estado](Stores-de-estado), [Internacionalización](Internacionalización), [Temas y skins](Temas-y-skins), [Ajustes y shell](Ajustes-y-shell), [Tutoriales](Tutoriales)
- [Móvil](Móvil), [Vista previa en vivo](Vista-previa-en-vivo), [Mesa de juego](Mesa-de-juego), [Convenciones](Convenciones), [Tests y CI](Tests-y-CI), [Iconos](Iconos)
