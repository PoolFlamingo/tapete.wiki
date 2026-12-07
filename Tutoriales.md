# Tutoriales

[English](Tutorials) · **Español**

Cada una de las cinco pantallas (Jugar, Biblioteca, Deck, Diseñar, Buscar) tiene un recorrido guiado corto: oscurece la ventana menos una zona, la rodea y la explica en una tarjeta a su lado, paso a paso. Se abre solo la primera vez que el usuario entra en una pantalla y el botón de ayuda de la barra superior lo repite. Es solo de la pantalla (`src/features/tutorial/`): ni comandos de Rust, ni red, ni nada guardado en el deck.

## Ficheros

| Fichero | Qué hace |
|---|---|
| `src/features/tutorial/logic.ts` | La parte pura: `cardPlacement` (dónde va la tarjeta en escritorio y tableta), `mobileSide` (arriba o abajo en el móvil), `BaseStep` (el tipo de paso, con el `touch` opcional) y `applyFormFactor` (elige la versión táctil de cada paso). Con test en `__tests__/logic.test.ts`. |
| `src/features/tutorial/steps.ts` | `type Step = BaseStep` (`{ anchor?, title, text, touch? }` y `STEPS: Record<View, Step[]>`, los pasos de cada pantalla. |
| `src/features/tutorial/tutorial.tsx` | `Tutorial` (montado una vez), su `Tour` interno (la capa y la tarjeta), `useInitialTutorial()` (la apertura de la primera visita) y la ayuda `anchorRect` (medir un ancla); la colocación sale de `logic.ts`. |
| `src/stores/ui-store.ts` | `tutorial: View \| null` (el recorrido abierto), `openTutorial(v)` y la preferencia guardada `seenTutorials: View[]`. Véase [Stores de estado](Stores-de-estado). |
| `src/features/shell/app-shell.tsx` | El botón de ayuda (icono `lucide:circle-help`, tooltip «Tutorial de esta pantalla»), `<Tutorial />` y la llamada a `useInitialTutorial()`. Véase [Ajustes y shell](Ajustes-y-shell). |
| `src/i18n/<código>/tutorial.json` | Las cadenas del recorrido, un área de i18n propia en los 15 idiomas. Véase [Internacionalización](Internacionalización). |
| `src/index.css` | `[data-slot="tutorial-card"]` comparte la regla de los modales opacos. Véase [Temas y skins](Temas-y-skins). |

## Pasos y anclas

Un paso señala una zona con un **ancla**: el valor de un atributo `data-tutorial` en el elemento que se rodea. El recorrido lo busca con `document.querySelector('[data-tutorial="…"]')`, así que las pantallas no importan nada del tutorial ni el tutorial importa ningún componente de pantalla; mover un panel solo exige que el atributo se mueva con él. Un paso sin `anchor` (la presentación de cada recorrido) enseña su tarjeta centrada sobre la ventana oscurecida entera. `title` y `text` son cadenas fuente en inglés envueltas en `markForTranslation` (la tabla vive fuera de React) y traducidas con `t()` al pintarse.

| Pantalla (`View`) | Ancla | Título | Elemento (fichero) |
|---|---|---|---|
| `deck` | ninguna | La pantalla del deck | |
| | `deck-name` | El nombre del deck | el campo `DeckName` (`shell/app-shell.tsx`) |
| | `list-box` | La lista de cartas | el panel del editor de la lista (`decklist/decklist-panel.tsx`) |
| | `list-options` | Importar y opciones | el panel de opciones (`decklist/decklist-panel.tsx`) |
| | `preview-bar` | La barra de la vista previa | la barra (`preview/preview-pane.tsx`) |
| | `preview-sheets` | Las hojas | la zona de las hojas (`preview/preview-pane.tsx`) |
| | `export-button` | Exportar | la cabecera y el botón de exportar (`export/export-panel.tsx`) |
| | `export-settings` | Cómo sale el papel | las secciones de ajustes (`export/export-panel.tsx`) |
| | `settings` | Ajustes | el botón de Ajustes (`shell/app-shell.tsx`) |
| | `help` | Para repasar | el botón de ayuda (`shell/app-shell.tsx`) |
| `design` | ninguna | Diseñar: el editor de cartas | |
| | `design-list` | Las cartas del deck | `CardList` (`design/card-list.tsx`) |
| | `design-bar` | Herramientas del deck | la barra de arriba (`design/design-screen.tsx`) |
| | `design-view` | La vista previa | `DesignPreview` (`design/design-preview.tsx`) |
| | `design-issues` | Avisos | `Issues` (`design/issues.tsx`) |
| | `design-form` | Lo que se puede cambiar | las `Tabs` del formulario (`design/form.tsx`) |
| | `design-footer` | Guardar | el pie para guardar (`design/design-screen.tsx`) |
| `library` | ninguna | Te damos la bienvenida a Tapete | |
| | `tabs` | Cinco pantallas | el `ToggleGroup` de vistas (`shell/app-shell.tsx`) |
| | ninguna | La biblioteca | |
| | `library-bar` | Buscar y ordenar | `Toolbar` (`library/toolbar.tsx`) |
| | `library-actions` | Nuevo, importar y espacio | su hueco de acciones (`library/toolbar.tsx`) |
| | `library-sidebar` | Etiquetas y favoritos | `Sidebar` (`library/sidebar.tsx`) |
| | `library-decks` | Tus decks | la zona de los decks (`library/library-screen.tsx`) |
| `search` | ninguna | Buscar cartas | |
| | `search-field` | Qué buscar | el campo de búsqueda (`search/search-screen.tsx`) |
| | `identify-photo` | Identificar por foto | el botón de escanear junto a Buscar (`recognize/recognize-button.tsx`); en táctil su texto habla de la cámara |
| | `search-filters` | Filtros | el panel lateral, o el botón Filtros si no hay sitio (`search/search-screen.tsx`) |
| | `search-results` | Los resultados | la zona de resultados (`search/search-screen.tsx`) |
| `table` | ninguna | La mesa de juego | |
| | `table-entry` | Elige deck y formato | la entrada (`table/entry.tsx`) |
| | `table-solo` | Solitario | el botón «Solitario» (`table/entry.tsx`) |
| | `table-net` | Jugar en red | el botón «En red…» (`table/entry.tsx`) |
| | `table-bar` | La barra de la mesa | `TableBar` (`table/table-bar.tsx`) |
| | `table-battlefield` | El campo | la capa del campo (`table/board.tsx`) |
| | `table-hand` | La mano | el rótulo de la mano (`table/board.tsx`) |
| | `table-library` | La biblioteca | la zona de la biblioteca (`table/board.tsx`) |
| | `table-life` | Tu vida | `PlayerLife` (`table/player-life.tsx`) |
| | `table-board` | Atajos | el tablero entero (`table/board.tsx`) |

Los textos cuentan lo que hace cada zona en la versión actual (por ejemplo los tamaños de carta en «Cómo sale el papel», o que las partidas, las Secuelas y las de doble cara tienen una ilustración por parte en el paso de la vista previa de Diseñar), así que un cambio que altere una zona también debe poner al día su paso.

El recorrido de Jugar mezcla dos pantallas: la entrada (sin partida abierta) y la mesa (con una partida abierta). Solo existen las anclas de la que se ve, así que las demás salen centradas; el recorrido se abre solo la primera vez que se entra en «Jugar», que normalmente es la entrada. Hay más anclas en la mesa para pasos futuros o para reutilizarlas (`table-list`, el selector de lista para jugar de la entrada, `table-friends`, `table-stack`, `table-ghost`, `table-pass`, `table-graveyard`, `table-exile`, `table-command`, `table-sideboard`). Las piezas de la mesa se describen en [Mesa de juego](Mesa-de-juego).

## La capa (`Tour`)

```mermaid
flowchart LR
  A["useUi().tutorial = view"] --> B["Tutorial: Tour key=view"]
  B --> C["anchorRect(anchor): getBoundingClientRect"]
  C -->|está, al menos 4 x 4 px| D["anillo + box-shadow oscurece el resto"]
  C -->|no está o no se ve| E["todo oscuro, tarjeta centrada"]
  D --> F["cardPlacement: derecha, izquierda, debajo, encima, si no centro"]
  E --> F
```

- **Portal** en `document.body`: una capa `fixed inset-0 z-[100]` (`data-tutorial-layer`) que tapa la ventana, así que los clics fuera de la tarjeta no hacen nada.
- **Resalte**: una caja sin interacción 6 px (`PADDING`) más grande que la zona, con un anillo del color primario y una sombra negra de `0 0 0 9999px` al 60 % que oscurece todo lo demás. Sin zona, una capa negra lisa al 60 %.
- **Tarjeta** (`data-slot="tutorial-card"`, `role="dialog"`, `aria-modal`, rotulada por su título): 320 px de ancho (`WIDTH`). `cardPlacement` prueba, por orden, a la derecha de la zona, a la izquierda, debajo y encima, a 14 px (`GAP`) y al menos a 16 px de los bordes de la ventana (`MARGIN`), ajustada en el otro eje; si no cabe en ningún lado, centrada. Su alto se mide tras cada pintado para colocarla con su tamaño real.
- **Volver a medir**: en cada cambio de paso, con un `ResizeObserver` sobre el elemento del ancla y con el evento `resize` de la ventana, así que al arrastrar los paneles redimensionables o cambiar el tamaño de la ventana el resalte y la tarjeta se mueven con ellos.
- **Ancla que falta**: si el elemento no está en el DOM o mide menos de 4 x 4 px (por ejemplo un panel de Diseñar que no se pinta mientras no hay carta elegida), el paso sale igual, centrado.
- **Controles**: un contador «Paso {a} de {b}», **Anterior** (desde el paso 2), **Siguiente** (**Terminar** en el último) y una X («Cerrar el tutorial»). El botón principal toma el foco en cada paso, así que Intro avanza.
- **Teclado**: un `keydown` en `window` en fase de **captura** atiende Escape (cerrar), flecha derecha (siguiente, o cerrar en el último paso) y flecha izquierda (anterior), y llama a `preventDefault` + `stopPropagation` con ellas. Por qué en captura: las pantallas tienen sus propias flechas (Alt+flechas en Diseñar, la selección en las hojas) y no deben reaccionar con el recorrido abierto. Las demás teclas pasan sin tocarse.
- `Tutorial` pinta `Tour` con `key={view}`, así que abrir el recorrido de otra pantalla empieza en el paso 1.

## Táctil y móvil (`Step.touch`)

Algunos pasos describen el ratón o el teclado («clic derecho en una carta», «Ctrl + rueda»). Con el dedo ese texto sería falso, así que un paso puede llevar un `touch: { anchor?, title?, text? }` opcional, que sustituye exactamente los campos que cambian. `applyFormFactor(steps, touch)` (`logic.ts`) devuelve la lista del aparato actual: con ratón los pasos quedan intactos (y se quita la clave `touch`); con dedo cada paso toma el título y el texto de su alternativa, y también el ancla si la da (`anchor: ""` significa «sin zona», así que la tarjeta sale en el centro). Hoy 16 pasos tienen versión táctil (por ejemplo el de las hojas dice «mantén pulsada una carta» en vez de «clic derecho», y los de la biblioteca pierden el «Ctrl + clic»). Regla: **un paso nuevo que nombre el ratón o el teclado lleva `touch: { text }`** (los textos táctiles también se traducen, en `tutorial.json`).

En el móvil (`size === "phone"`) la tarjeta es distinta, porque no hay sitio al lado de una zona: ocupa todo el ancho (márgenes de 16 px), va arriba o abajo, en el lado contrario a la zona resaltada (`mobileSide`: si el centro de la zona está en la mitad de abajo, la tarjeta va arriba), por encima de las zonas seguras, y su texto se desplaza en un `ScrollArea` limitado al 36 % del alto. En tableta y móvil el elemento resaltado se trae a la vista antes de medirlo (puede estar dentro de un panel que se desplaza). En escritorio no cambia nada.

Un ancla que no está montada da una tarjeta centrada, como antes. En el móvil pasa más a menudo porque la disposición enseña una cosa a la vez: por ejemplo `export-button` y las anclas `list-*` solo existen cuando su pestaña (Lista, Hojas, Exportar) o su hoja está en pantalla (`touch.anchor` existe para apuntar un paso así a otra ancla, pero ningún paso lo usa todavía). La mesa del móvil añade las anclas `table-seats` (la barra de asientos), `table-life-screen`, `table-full-hand` y `table-pass` (ahora un botón redondo); existen solo con una partida abierta en un móvil. En el móvil la pestaña «Más» lleva el ancla `settings`, y el paso `help` (el botón de ayuda de la barra de arriba) no tiene elemento que rodear allí, así que sale centrado.

## Cuándo se abre y qué se recuerda

- `openTutorial(v)` pone `tutorial` y, si `v` no es nulo y aún no está en `seenTutorials`, lo añade; luego guarda las preferencias. Por eso un recorrido cuenta como visto en cuanto se abre, aunque el usuario lo cierre en el primer paso: se ofrece una vez, sin insistir. `openTutorial(null)` lo cierra.
- `seenTutorials` se guarda con las demás preferencias en `localStorage["proxybuilder.preferencias"]`; el recorrido abierto (`tutorial`) es solo de la sesión.
- `useInitialTutorial()` (lo llama `AppShell`) vigila `useUi().view`. Si esa pantalla no está en `seenTutorials` y no hay un recorrido abierto, espera 700 ms (para que la pantalla esté pintada y sus anclas se puedan medir) y lo abre, pero solo si el usuario sigue en esa pantalla, no se ha abierto otro recorrido entretanto, `useUi().dialog` está vacío y no hay ningún `[role="dialog"]` / `[role="alertdialog"]` en el DOM. Un recorrido nunca se abre encima de un diálogo; si había uno, se vuelve a ofrecer la próxima vez que el usuario entre en esa pantalla.
- El botón de ayuda llama a `openTutorial(view)` con la pantalla actual en cualquier momento.

## Ampliarlo

- **Paso nuevo**: añadir `data-tutorial="<id>"` al elemento, añadir un `Step` a `STEPS[view]` en su sitio y las dos cadenas a `tutorial.json` en los 15 idiomas (si no, `pnpm i18n` falla). Conviene que el ancla esté en un elemento que siempre se pinte en esa pantalla, o aceptar que el paso salga centrado.
- **Pantalla nueva** (`View`): `STEPS` es un `Record<View, Step[]>`, así que TypeScript exige sus pasos; `useInitialTutorial` y el botón de ayuda funcionan sin cambios.
- La tarjeta debe seguir opaca: depende de la regla de modales opacos de `src/index.css`, que también cubre los diálogos.

## Tests

`src/features/tutorial/__tests__/logic.test.ts`: la colocación de la tarjeta (centrada sin zona, a la derecha de la zona, debajo, nunca fuera por abajo), el lado en el móvil (contrario a la zona, abajo sin ella) y `applyFormFactor` (con ratón deja los pasos como están, con dedo cambia texto, título y ancla, un ancla vacía significa sin zona).

`src/stores/__tests__/ui-store.test.ts`: abrir un recorrido lo apunta como visto una sola vez y la lista se guarda, mientras que el recorrido abierto no (`opening a tutorial records it as seen (once) and is remembered; the open one is not`), y las claves de preferencias guardadas incluyen `seenTutorials`. La capa no tiene test automático (depende de medidas de maquetación que el entorno `node` de Vitest no tiene).

## Véase también

- [Ajustes y shell](Ajustes-y-shell)
- [Stores de estado](Stores-de-estado)
- [Guía de usuario](Guía-de-usuario)
- [Internacionalización](Internacionalización)
- [Temas y skins](Temas-y-skins)
- [Arquitectura del frontend](Arquitectura-del-frontend)
- [Mesa de juego](Mesa-de-juego)
- [Móvil](Móvil)
