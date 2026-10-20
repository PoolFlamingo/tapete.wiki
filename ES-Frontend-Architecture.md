# Arquitectura del frontend

[English](Frontend-Architecture) · **Español**

El frontend es una interfaz de una sola página en React 19 + TypeScript servida dentro del WebView de Tauri 2 (WebKitGTK en Linux). Solo pinta y guarda el estado de pantalla: el parseo, Scryfall, la geometría de página, el procesado de imagen, el PDF y las estadísticas viven todos en Rust (véase [Arquitectura](ES-Architecture)). Esta página describe cómo se monta la interfaz, los componentes compartidos, los helpers de `src/lib`, la configuración de las herramientas y las políticas de la UI (selección de texto, scroll, tooltips nativos, soluciones para WebKitGTK).

## Límites y reglas innegociables

| Regla | Dónde se impone / implementa |
|---|---|
| La UI habla con Rust solo mediante `call()` / `on()`, nunca con un `invoke` suelto. | `src/lib/ipc.ts` (`Commands`, `Events`, `call`, `on`). |
| Una sola geometría para pantalla y papel: las posiciones salen del `PagePlan` de Rust y la UI nunca las recalcula. | `src/stores/plan-store.ts` (`usePlan`), véase [Motor de maquetación](ES-Layout-Engine). |
| La vista web no sale a internet; toda la red la hace Rust. | CSP de `src-tauri/tauri.conf.json` (`connect-src: ipc: http://ipc.localhost`); véase [Fuentes externas](ES-External-Sources). |
| Todo el texto visible para el usuario pasa por `t("<cadena fuente en español>")`. | `src/components/language-provider.tsx`, `scripts/idiomas.mjs`; véase [Internacionalización](ES-Internationalization). |
| El scroll usa el `ScrollArea` compartido, nunca `overflow-auto`. | `src/components/ui/scroll-area.tsx`. |
| Nada de tooltips nativos con `title=`; se usa `<Tooltip>` / `<WithTooltip>`. | `scripts/sin-title-nativo.mjs` (`pnpm check:title`) y la red de seguridad en ejecución `src/components/tooltips-nativos.tsx`. |
| El texto no se puede seleccionar salvo dentro de los campos y los «cuadros de copiar» (`select-text`). | `src/index.css` (`@layer base`). |
| Los tipos compartidos vienen de Rust (`#[derive(TS)]`), se generan en `src/bindings/` y no se editan a mano. | `pnpm bindings`; véase [IPC y manejo de errores](ES-IPC-and-Error-Handling). |

## Mapa del código

| Ruta | Responsabilidad |
|---|---|
| `src/main.tsx` | Arranque: árbol de proveedores, tema previo al montaje, mostrar la ventana. |
| `src/App.tsx` | Monta `AppShell` (tres vistas) y todos los diálogos globales; arranca los hooks de inicio. |
| `src/components/` | Componentes compartidos que no son de una feature (proveedores, `Confirmar`, `campos.tsx`, `LimiteError`, `TooltipsNativos`). |
| `src/components/ui/` | Primitivas al estilo shadcn sobre `radix-ui` (véase la tabla de abajo). |
| `src/lib/` | Helpers puros y la capa de IPC (`ipc.ts`, `image-url.ts`, `deck-ops.ts`, `cartas.ts`, `trabajos.ts`, `dialogos.ts`, `imagen-viva.ts`, `errores.ts`, `themes.ts`, `tema-inicial.ts`, `temas-instalados.ts`, `SmoothScroll.ts`, `utils.ts`). |
| `src/stores/` | Stores de Zustand, véase [Stores de estado](ES-State-Stores). |
| `src/features/<área>/` | Pantallas por área: `decklist`, `preview`, `export`, `variants`, `card-editor`, `library`, `stats`, `set-browser`, `shell`, `settings`, `disenar`. |
| `src/i18n/en/` | Diccionarios en inglés, un fichero por área. |
| `src/bindings/` | Tipos TS generados desde Rust (no se editan). |
| `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles/` | Entrada de Tailwind 4, paletas de temas, letras locales, skins y materiales, véase [Temas y skins](ES-Themes-and-Skins). |
| `src/hooks/use-foco-en-marcos.ts` | Devuelve el foco desde un visor `<iframe>`/`<embed>` al diálogo para que `Esc` siga funcionando. |

## Secuencia de arranque

`src/main.tsx` hace, en orden:

1. Solo en producción (`!import.meta.env.DEV`), un listener de `contextmenu` en fase de burbujeo llama a `preventDefault()` salvo que el evento ya esté `defaultPrevented` (así los menús contextuales de Radix sobre las cartas siguen funcionando, pero nunca aparece el menú «Recargar / Inspeccionar» del WebView).
2. `prepararTemasInstalados()` (`src/lib/temas-instalados.ts`): inyecta el CSS de los temas de tweakcn instalados y los añade a `THEMES` **antes** de que React monte, porque `ThemeProvider` solo acepta un tema guardado que esté en `THEMES`.
3. `ponerTemaAntesDeMontar()` (`src/lib/tema-inicial.ts`): escribe `data-theme`, la clase `dark` y los atributos de skin/fondo/material en `<html>` para que ya el primer pintado tenga los colores correctos (sin destello blanco).
4. Renderiza el árbol de proveedores (abajo).
5. `ensenarVentana()` llama a `getCurrentWindow().show()`. La ventana se crea oculta y con fondo oscuro en `tauri.conf.json` (`visible: false`, `backgroundColor`), porque WebKitGTK no da fotogramas de animación (`requestAnimationFrame`) a una ventana oculta y esperar a un pintado hacía que la ventana apareciera unos 3 s tarde. Rust también la muestra en `PageLoadEvent::Finished` y con un hilo de respaldo de 3 segundos en `src-tauri/src/lib.rs`; el plugin window-state está configurado para **no** guardar la visibilidad.

```mermaid
flowchart TD
    A["React.StrictMode"] --> B["LimiteError (límite de errores)"]
    B --> C["LanguageProvider"]
    C --> D["ThemeProvider"]
    D --> E["SmoothScrollClient"]
    D --> F["TooltipProvider"]
    F --> G["App"]
    F --> H["Toaster (sonner)"]
    F --> I["TooltipsNativos"]
    G --> J["AppShell: cabecera + vista"]
    G --> K["Diálogos globales: AddCard, Variant, Vincular, CardEditor, Stats, SetBrowser, ..."]
```

Por qué este orden:

- `LimiteError` lo envuelve todo para que un error de render muestre una pantalla de recuperación en vez de una ventana en blanco. Como está **fuera** de `LanguageProvider`, no puede usar `useLang()`; usa `traduccionSuelta` (el mismo diccionario, lee `proxybuilder.lang` directamente).
- `LanguageProvider` está fuera de `ThemeProvider` porque el código de `tema-inicial`/temas no necesita el idioma, pero cualquier diálogo necesita ambos.
- `TooltipProvider` engloba a `App` para que todo `Tooltip` comparta un único retardo (`RETARDO_TOOLTIPS`, 700 ms, definido solo en `src/components/ui/tooltip.tsx`; `skipDelayDuration` se fuerza a 0 para que Radix nunca abra un segundo tooltip al instante).

## `App.tsx`: vistas y diálogos globales

`App()` llama a tres hooks y renderiza `AppShell` más los diálogos siempre montados:

- `useDeckInicial()` (`src/features/shell/use-deck-inicial.ts`): arranca `iniciarAutoguardado()` e `iniciarPlan()`, abre el último mazo (o crea uno), vuelve a renderizar las miniaturas de diseño obsoletas al abrir un mazo (`rehacerMiniaturas`) e instala el deshacer/rehacer global `Ctrl/Cmd+Z` / `Ctrl/Cmd+Shift+Z` (se ignora dentro de inputs, textareas y `contenteditable`).
- `useActualizacionAutomatica()` y `useAvisosActualizacion()`: el bucle de actualización automática y sus avisos (véase [Ajustes y shell](ES-Settings-and-Shell)).

**No hay router.** `AppShell` (`src/features/shell/app-shell.tsx`) conmuta según `useUi().vista` (`"deck" | "biblioteca" | "disenar"`, tipo `Vista` en `src/stores/ui-store.ts`):

| `vista` | Contenido |
|---|---|
| `deck` | Tres paneles redimensionables: `DecklistPanel` (izquierda, [Panel de la lista del mazo](ES-Decklist-Panel)), `PreviewPane` (centro, [Vista previa en vivo](ES-Live-Preview)), `ExportPanel` (derecha, [Exportación](ES-Export)). |
| `disenar` | `DisenarScreen` ([Interfaz del diseñador](ES-Designer-UI)). |
| `biblioteca` | `LibraryScreen` ([Biblioteca de mazos](ES-Deck-Library)). |

Los diálogos (`AddCardDialog`, `VariantDialog`, `VincularDialog`, `VincularLoteDialog`, `CardEditorDialog`, `MoverADialog`, `FichasDialog`, `StatsDialog`, `SetBrowserDialog`, `ColeccionesDialog`, `RecursosDialog`, `LoteDialog`, `PngDialog`) se montan una sola vez en `App` y los gobierna `useUi().dialogo` (una unión discriminada `Dialogo` con `tipo`), que se abre con `useUi.getState().abrir({ tipo: ... })`. `SincronizarTemas` también se monta aquí (carga los temas instalados desde Rust). El diálogo de Ajustes es estado local de `AppShell`.

Como los stores y los hooks de inicio viven en módulos independientes de `App`/`AppShell`, cambiar de vista no reinicia el mazo, el plan ni el autoguardado.

## Disposición de los paneles

`react-resizable-panels` v4 está envuelto por `src/components/ui/resizable.tsx` (`ResizablePanelGroup`, `ResizablePanel`, `ResizableHandle`). Las disposiciones se persisten con `useDefaultLayout({ id, storage: localStorage })`:

| Id de la disposición (localStorage) | Propietario |
|---|---|
| `proxybuilder.paneles` | Vista de mazo de `AppShell`: paneles `izquierda` (por defecto 22, mín. 260 px), `centro` (mín. 360 px), `derecha` (por defecto 22, mín. 260 px). |
| `proxybuilder.panel-lista` | Dentro de `DecklistPanel`. |
| `proxybuilder.paneles.disenar` | `DisenarScreen`. |

`src/index.css` ensancha a 12 px la zona invisible de agarre de cada `[data-slot="resizable-handle"]` (la línea visible sigue siendo de 1 px) y mantiene siempre visibles los puntos del asa, para que los usuarios descubran que las columnas se pueden redimensionar.

## Componentes compartidos (`src/components/ui`)

Son componentes shadcn «new-york» (configuración en `components.json`, iconos de lucide, alias `@/`) adaptados al proyecto. Todos usan atributos `data-slot`; los skins y materiales de `src/styles/` apuntan a esos slots.

| Componente | Notas |
|---|---|
| `button.tsx` | Variantes/tamaños con `cva` (`xs`, `icon-xs`, `icon-sm`...). Por defecto `type="button"`, así que un botón dentro de un `<form>` nunca envía el formulario salvo que sea el botón de envío explícito. |
| `dialog.tsx` | Familia `Dialog*`. `DialogContent` implementa el **protocolo de salida** (véase abajo). `DialogCuerpo` es el cuerpo con scroll (usa `ScrollArea`). `DialogFormulario`, `DialogCancelar`, `DialogClose`. |
| `salida-dialogo.ts` | Contexto `SalidaDelDialogo` y `useTrabajoEnElDialogo(activo, interrumpir)`: declara un trabajo en marcha dentro de un diálogo. |
| `formulario.tsx` | `Formulario`: el único `<form action>` permitido; cancela el `form.reset()` automático de React 19 tras una acción (haría que el Checkbox/Switch de Radix volvieran a su valor de montaje). Registra la acción en marcha en el diálogo y pasa un `AbortSignal` como 2.º argumento de la acción. |
| `scroll-area.tsx` | `ScrollArea` de Radix con arreglos para WebKitGTK (abajo). Props `viewportClassName`, `viewportStyle`, `onViewportChange(el)`. |
| `tooltip.tsx`, `with-tooltip.tsx` | Primitivas de tooltip y el helper `WithTooltip`. |
| `resizable.tsx` | Envoltorio del grupo de paneles. |
| `sonner.tsx` | `Toaster`; el tema sale de `useTheme().resolvedMode` (sin `next-themes`); cada toast tiene un botón de cierre interior. |
| `select.tsx`, `dropdown-menu.tsx`, `context-menu.tsx`, `popover.tsx`, `tabs.tsx`, `toggle.tsx`, `toggle-group.tsx`, `switch.tsx`, `slider.tsx`, `checkbox.tsx`, `input.tsx`, `progress.tsx`, `card.tsx`, `empty.tsx` | Primitivas estándar. `input.tsx` activa el corrector ortográfico en los inputs de texto normales salvo que la clase contenga `font-mono`. |
| `grafico-barras.tsx`, `grafico-apilado.tsx` | Gráficos SVG hechos a mano que usan las [Estadísticas](ES-Statistics) (sin librería de gráficos). |

Componentes compartidos que no son de `ui`:

| Componente | Propósito |
|---|---|
| `src/components/campos.tsx` | Controles compactos de panel con la densidad de la casa: `Seccion` (plegable, recuerda si está abierta en `proxybuilder.seccion.<id>`), `Fila`, `CampoNumero` (escritura libre, confirma al perder el foco/Enter, limita y redondea al paso, flechas del teclado, Shift = x10), `FilaInterruptor`, `Selector`, `FilaDeslizador` (`onSoltar` se dispara al confirmar, para repintados costosos). |
| `src/components/confirmar.tsx` | `Confirmar`: diálogo corto de confirmación (variante `destructiva`, se cierra solo antes de llamar a `onConfirmar`). |
| `src/components/limite-error.tsx` | Límite de errores como clase, con «Volver» / «Recargar la ventana». Avisa al usuario de que los mazos están a salvo en la biblioteca local. |
| `src/components/tooltips-nativos.tsx` | Red de seguridad en ejecución para el `title` nativo (abajo). |
| `src/components/smooth-scroll-client.tsx` | Monta `SmoothScroll` según el ajuste «Scroll suave». |
| `src/components/theme-provider.tsx`, `language-provider.tsx` | Proveedores heredados; véanse [Temas y skins](ES-Themes-and-Skins) e [Internacionalización](ES-Internationalization). |

### El protocolo de salida de los diálogos

`DialogContent` (`src/components/ui/dialog.tsx`) decide si salir de un diálogo necesita confirmación. Las cuatro salidas (Esc, clic en el fondo, la X y los botones de salida `DialogCancelar`/`DialogClose`) pasan por una sola función, `salida.pedirSalida`. Pregunta «¿Interrumpir lo que está en marcha?» si:

- hay dentro una acción de `Formulario` en marcha, o un trabajo declarado mediante la prop `ocupado` / `useTrabajoEnElDialogo`; si se responde que sí, se dispara el `AbortSignal` de la acción; o
- el usuario ha escrito algo: cuentan los eventos `input` de confianza y los clics de confianza en checkbox/switch/radio dentro de **este** diálogo, salvo dentro de `[data-filtro]`, deslizadores, rangos e `input[type=search]` (buscar o mover no es «datos sin guardar»). Pasa `cambiosSinGuardar={false}` en los diálogos que siguen abiertos tras guardar o que no tienen nada que perder (p. ej. `Confirmar`, el diálogo de Ajustes).

Cerrar porque un trabajo *ha terminado* (la acción llama a `onCerrar`) es estado del padre, no una salida del usuario, así que nunca pregunta.

## Referencia de `src/lib`

| Fichero | Exports y papel |
|---|---|
| `ipc.ts` | Interfaz `Commands` (nombre del comando a `{ args, result }`, una entrada por cada `#[tauri::command]`), `call<C>()`, interfaz `Events` (nombre del evento a payload, p. ej. `"resolve://progress"`, `"export://done"`, `"update://progress"`) y `on(event, handler)`, que importa `@tauri-apps/api/event` de forma diferida y devuelve la función para dejar de escuchar. Añadir un comando de Rust significa añadir aquí su fila; entonces el compilador comprueba nombre y tipos en cada punto de llamada. |
| `errores.ts` | `esAppError`, `mensajeDeError(e, t)`: texto en español por cada `ErrorCode`, traducido con `t()` e interpolado con `AppError.params`. Véase [IPC y manejo de errores](ES-IPC-and-Error-Handling). |
| `image-url.ts` | Constructores de URL para el protocolo `pbimg://` que sirve `src-tauri/src/protocol.rs`: `urlMiniatura` (`r/<blob>/<b64url(PreviewParams)>/<ancho>`), `urlBusqueda` (`t/`), `urlDiseno` (`d/`), `urlCapa` (`c/`), `urlArte` (`b/`), `urlExtra` (`x/`), `raizProtocolo()` (base que usan las letras de los temas, `f/`). `ANCHOS = [146, 244, 488, 672, 745, 1000]`. La base sale de `convertFileSrc("", "pbimg")`, así que es correcta en cada plataforma (`pbimg://localhost/` en Linux/macOS, `http://pbimg.localhost/` en Windows). `parametros()` convierte `PrintSettings` + `CardEdits` en `PreviewParams`. |
| `deck-ops.ts` | Operaciones puras de lista sobre `DeckCard[]`: `nuevoId`, `mover`, `moverGrupo`, `duplicar`, `quitar`, `insertar`, `actualizar`, `huecos` (cartas en blanco para «Añadir página»). Sin React/Tauri, así que se prueban directamente con tests unitarios. |
| `cartas.ts` | Helpers de carta: `imagenDorso`, `cartaPropia`, `nombreDeFichero` (quita carpeta, extensión, numeración como `0001 - `, marcas de copia como `(1)`/`~2`), `MARCAS` (etiquetas de `DeckCard.marca`), `insignias(card)` (insignias CUSTOM, `↩ EN`, LOWRES, PLACEHOLDER, MISSING, PROXY/BORRADOR del diseño), `listaParaReaplicar` / `aplicarReaplicado` («Reaplicar idioma»). |
| `trabajos.ts` | `lanzarTrabajo(progressEvent, doneEvent, launch, onProgress)`: lanza un trabajo largo de Rust y conecta sus eventos (véase abajo). |
| `dialogos.ts` | Diálogos de ficheros que recuerdan carpetas: `abrirParaImportar`, `guardarParaExportar`, `elegirCarpetaParaExportar`, `recordar`. Único punto de entrada para los diálogos de ficheros. Véase [Ajustes y shell](ES-Settings-and-Shell). |
| `imagen-viva.ts` | Helpers de vista previa en tiempo real: `CargaUltima` (carga una imagen cada vez, solo sobrevive la última pedida), `useImagenViva`, `useRafaga` (¿un valor cambia más rápido que cada 250 ms?), `useAlRitmo` (throttle con valor final). Véase [Vista previa en vivo](ES-Live-Preview). |
| `themes.ts`, `tema-inicial.ts`, `temas-instalados.ts` | Catálogo de temas y helpers de tema para el arranque; véase [Temas y skins](ES-Themes-and-Skins). |
| `SmoothScroll.ts` | Port a TypeScript de «SmoothScroll for websites» (anima el `scrollTop` nativo; no es Lenis). Puerta solo para escritorio: activo con cualquier user agent no móvil, porque la comprobación de Chrome/Safari original dejaba fuera algunos user agents de WebKitGTK. `puedeMoverseY` se exporta como función pura. |
| `utils.ts` | `cn()` (`clsx` + `tailwind-merge`). |

### Trabajos largos: `lanzarTrabajo`

`src/lib/trabajos.ts` resuelve una condición de carrera: un trabajo corto de Rust puede emitir su evento final **antes** de que el `invoke` que lo lanza devuelva su `jobId`. Por eso el helper (1) se suscribe primero a los eventos de progreso y de fin, (2) lanza, (3) guarda en un búfer los eventos que llegan mientras `jobId` aún es desconocido, y luego los reproduce/filtra por `jobId`, y (4) devuelve `{ jobId, fin }`, donde `fin` se resuelve con el payload de fin (también cuando lleva un error). Quienes lo llaman (`resolver` en `src/features/decklist/acciones.ts`, `src/features/export/acciones.ts`, `png-dialog.tsx`, `lote-dialog.tsx`, `vincular-lote.tsx`) reflejan el progreso en `useTrabajo` (véase [Stores de estado](ES-State-Stores)) y cancelan con `job_cancel` o `export_cancel`.

## WebKitGTK y consideraciones de plataforma

La versión de Linux corre sobre WebKitGTK, que se comporta distinto de Chrome; el scroll hay que probarlo ahí. Soluciones concretas en el código:

- **`ScrollArea` nunca vuelve a renderizar su viewport cuando cambian los hijos.** El `Viewport` de Radix renderiza un `<style>` hermano con `dangerouslySetInnerHTML={{ __html }}`; React 19 compara la identidad del objeto, así que cada render reescribía la hoja de estilos, y en WebKitGTK eso fuerza un recálculo de estilos de todo el documento (~50 ms), lo que provocaba tirones al hacer scroll de contenido virtualizado. `ScrollArea` construye el viewport una sola vez con `useMemo` y pasa los hijos reales a través de un contexto (`HijosDelViewport` / `ContenidoDelViewport`); `style` se compara por valor para mantener estable el memo.
- **`ScrollBar` usa `forceMount`**: Radix desmontaba la barra 600 ms después de dejar de hacer scroll y la volvía a montar con el siguiente movimiento; ese cambio de estado volvía a renderizar el viewport y reescribía otra vez el `<style>` (un fotograma de ~120 ms en el primer tick de la rueda tras una pausa). Las barras ocultas usan `data-[state=hidden]:pointer-events-none opacity-0`.
- El viewport tiene `relative` para que los inputs ocultos con posición absoluta (los inputs de formulario del `Checkbox` de Radix) se midan contra el elemento que hace scroll y no contra la raíz, que no recorta (si no, los cuerpos de los diálogos ganaban una enorme zona de scroll vacía).
- **Las alturas máximas van en el viewport** (`viewportClassName`/`viewportStyle`); un `max-height` en la raíz no hace nada porque la raíz no recorta.
- Los tooltips nativos los dibuja GTK con el tema del sistema y se ven ajenos; de ahí la prohibición de `title`.
- A diferencia de Chrome, WebKit no deja seleccionar texto dentro de un input cuando un ancestro tiene `user-select: none`; `src/index.css` vuelve a activar la selección en `input`, `textarea` y `[contenteditable]`.
- La escala de la UI usa el `font-size` de la raíz (rem), nunca el `zoom` de CSS: `zoom` rompe `position: fixed` y el posicionamiento por `getBoundingClientRect` de Radix en WKWebView (véase [Temas y skins](ES-Themes-and-Skins)).
- En una pantalla sin GPU (CI/nube), las animaciones de entrada de los diálogos no avanzan y los dejan invisibles pero bloqueando los clics; ejecuta la app bajo Xvfb con `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1` (no hace falta en un escritorio real).

### Política de scroll

Usa siempre el `ScrollArea` compartido (`DialogCuerpo` para los cuerpos de diálogo). Los únicos `overflow-auto` que quedan en `src/` son el `<pre>` del límite de errores y el contenido de los menús/select de Radix (que tienen sus propias reglas de `max-h`). Las listas cuyos items tienen borde o anillo de foco llevan padding `p-1` para que los anillos no se corten en el borde del scroll. `ScrollArea.onViewportChange(el)` entrega el elemento que realmente hace scroll; el panel de vista previa, el diálogo de añadir carta, el explorador de sets, la biblioteca y otros lo ponen en el contexto `RaizScroll`, y `useVisible(el)` (`src/features/preview/visibilidad.tsx`) lo usa como `root` de un `IntersectionObserver` con `rootMargin: "100% 0px"` (una pantalla por encima y otra por debajo). Las páginas fuera de pantalla conservan sus cajas pero desmontan su `<img>`, de modo que WebKit libera los bitmaps y Rust solo procesa lo que se ve. La raíz debe ser el viewport, no el documento, porque el propio documento nunca hace scroll (véase [Vista previa en vivo](ES-Live-Preview)).

### Política de selección de texto

`src/index.css`: `body { user-select: none }` (sensación de app de escritorio); `input`, `textarea`, `[contenteditable]` llevan `user-select: text`; los «cuadros de copiar» de solo lectura añaden la clase de Tailwind `select-text` (p. ej. el mensaje del límite de errores). Los elementos interactivos (`button`, `[role=button]`, `a[href]`, `select`, `summary`, `label[for]`) llevan `cursor: pointer` porque el preflight de Tailwind pone `cursor: default` en los botones.

### Prohibición del `title` nativo (dos capas)

1. Estática: `scripts/sin-title-nativo.mjs` escanea todo `.tsx` y falla si una etiqueta HTML en minúscula, o uno de los componentes de paso (`Table*`, `Badge`, `Label`, `Button`), lleva un atributo `title=`. Props como `titulo=` en nuestros propios componentes están bien. Se ejecuta en `pnpm check` y en el hook de pre-commit.
2. En ejecución: `TooltipsNativos` (montado en `main.tsx`) usa un `MutationObserver` sobre `document.body` para mover cualquier `title` a `data-titulo-nativo` (y a `aria-label` si el elemento no tiene nombre accesible), y luego lo muestra con el `Tooltip` de la casa anclado a un `span` fijo e invisible colocado sobre el elemento señalado, con el mismo retardo. `iframe`/`frame` están exentos (su `title` es el nombre accesible). En desarrollo registra un aviso en la consola por cada conversión.

`Tooltip` también corrige una rareza de Radix: con un tooltip abierto sobre un modal, el primer `Esc` cerraba solo el tooltip. `TooltipContent` reenvía el `Escape` a la capa inferior cuando el tooltip se ha desmontado de verdad (`reenviarEscape`, solo si existe un diálogo/menú/listbox).

### Regla de composición de `WithTooltip`

`WithTooltip` renderiza él mismo `<TooltipTrigger asChild>`. Al combinarlo con otro trigger de Radix (`DropdownMenuTrigger`, `PopoverTrigger`, `DialogTrigger`...), el tooltip debe ser el envoltorio **exterior** (`<WithTooltip><DropdownMenuTrigger asChild><Button/></DropdownMenuTrigger></WithTooltip>`); al revés se rompe la fusión de refs/handlers y el menú deja de abrirse. Un `content` vacío o nulo renderiza el hijo sin tocar.

## Convenciones de diseño

Radio de 14 px (`--radius` forzado en `src/index.css`), densidad de 10 px (`p-2.5` / `gap-2.5`), texto base `text-xs`, títulos de sección `text-[11px] uppercase`. Los detalles y el sistema de temas/skins están en [Temas y skins](ES-Themes-and-Skins); la lista completa de convenciones está en [Convenciones](ES-Conventions). El feedback es `toast` de `sonner` (errores: `toast.error(mensaje(e))`).

## Configuración de las herramientas

| Fichero | Contenido |
|---|---|
| `package.json` | Scripts (`dev`, `build` = `tsc && vite build`, `check`, `check:tipos`, `check:biome`, `check:title`, `idiomas`, `check:knip`, `test`, `bindings`, `check:clippy`, `check:rust-fmt`, `test:rust`, `release`). `pnpm@12` fijado en `packageManager`, `engines.node >= 22`. React 19, Vite 7, Vitest 5, Tailwind 4 (`@tailwindcss/vite`), `zustand` 5, `react-resizable-panels` 4, `@dnd-kit/core`, `sonner`, `radix-ui`, `lucide-react`. |
| `vite.config.ts` | Plugins `react()` + `tailwindcss()`; alias `@` a `src`; puerto fijo 1420 con `strictPort`; ignora `src-tauri/**` en el watcher (Cargo lo recompila); `clearScreen: false` para que los errores de Rust sigan visibles; `TAURI_DEV_HOST` opcional para HMR a través de un host de la LAN. |
| `vitest.config.ts` | `environment: "node"` (sin DOM: los tests simulan `localStorage` ellos mismos), `restoreMocks`, incluye `src/**/*.test.ts(x)` y `scripts/**/*.test.mjs`. |
| `tsconfig.json` | `strict`, `noUnusedLocals/Parameters`, `noFallthroughCasesInSwitch`, `jsx: react-jsx`, alias de rutas `@/*`, `include: ["src"]`. `tsconfig.node.json` cubre `vite.config.ts`. |
| `biome.json` | Formateador: tabuladores, ancho de línea 100, comillas dobles, comas finales. Linter recomendado con muchas reglas de a11y desactivadas (es una app de escritorio con controles propios) y `useExhaustiveDependencies` desactivada. Ignora `src/bindings`, `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles`, `plans`, `tmp`, `dist`. Formateador de CSS desactivado. |
| `knip.json` | Comprobación de código muerto (`pnpm check:knip`): ficheros/dependencias/binarios sin usar; reglas de `exports`/`types` desactivadas; ignora `src/bindings/**`. |
| `components.json` | Ajustes del CLI de shadcn (estilo `new-york`, `cssVariables: true`, alias). |
| `pnpm-workspace.yaml` | `minimumReleaseAge: 1440` (solo versiones de hace más de un día) y `allowBuilds: esbuild`. Regenera el lockfile con la versión de pnpm fijada; de lo contrario, otro pnpm podría resolver versiones recién publicadas que luego la instalación del mantenedor rechaza. |
| `lint-staged.config.mjs` + `.husky/pre-commit` | Al hacer commit: `biome check --write` sobre TS, `biome format --write` sobre JSON/HTML, `rustfmt --edition 2021` a pelo sobre los `.rs` preparados (nunca `cargo fmt`, que reformatearía ficheros que no se han tocado); luego `tsc --noEmit` en todo el proyecto, `pnpm idiomas`, `pnpm check:title` y `pnpm check:clippy` si cambió Rust. |

Véase [Tests y CI](ES-Testing-and-CI) para saber cómo se ejecutan en CI, y [Preparación del entorno de desarrollo](ES-Development-Setup) para la puesta en marcha inicial.

## Tests que protegen los cimientos del frontend

`src/lib/__tests__/`: `cartas.test.ts`, `deck-ops.test.ts`, `dialogos.test.ts`, `errores.test.ts`, `imagen-viva.test.ts`, `image-url.test.ts`, `tema-inicial.test.ts`, `temas-instalados.test.ts`, `trabajos.test.ts`. Los tests de los stores se listan en [Stores de estado](ES-State-Stores). No hay tests de componentes (DOM): el entorno de Vitest es `node`.

## Por dónde empezar para ampliarlo

- Comando nuevo de Rust: añade la fila a `Commands` en `src/lib/ipc.ts`, exporta los tipos con `#[derive(TS)] #[ts(export)]` y ejecuta `pnpm bindings`.
- Evento nuevo de Rust: añádelo a `Events` en `ipc.ts`; para un trabajo largo usa `lanzarTrabajo`.
- Diálogo nuevo: constrúyelo con `Dialog*` (`DialogCuerpo` para el scroll, `DialogFormulario` para formularios), añade una variante de `Dialogo` en `ui-store.ts` y móntalo en `App.tsx`.
- Texto nuevo: `t("Cadena fuente en español")` más la entrada en inglés, véase [Internacionalización](ES-Internationalization).
- Preferencia persistida nueva: véase [Stores de estado](ES-State-Stores) para las claves que ya se usan.

## Véase también

- [Arquitectura](ES-Architecture), [IPC y manejo de errores](ES-IPC-and-Error-Handling)
- [Stores de estado](ES-State-Stores), [Internacionalización](ES-Internationalization), [Temas y skins](ES-Themes-and-Skins), [Ajustes y shell](ES-Settings-and-Shell)
- [Vista previa en vivo](ES-Live-Preview), [Convenciones](ES-Conventions), [Tests y CI](ES-Testing-and-CI)
