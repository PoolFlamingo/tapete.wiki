# Guía de usuario

[English](User-Guide) · **Español**

Tapete (se llamó Proxy Builder hasta la 4.0.0) convierte una lista de mazo de Magic: The Gathering pegada en un deck que puedes estudiar, jugar y, si quieres, imprimir como PDF de cartas proxy. Esta página recorre de principio a fin todas las funciones de cara al usuario, cómo instalar la app en cada sistema operativo y qué controla el diálogo de Ajustes. Las capturas están tomadas de la interfaz en español.

Todo lo pesado (consultas a Scryfall, descargas, procesado de imagen, PDF, estadísticas) se ejecuta en Rust en tu máquina; la interfaz solo pinta el estado (véase [Arquitectura](Arquitectura)). El único tráfico de red va a Scryfall y a una lista cerrada de otras fuentes (véanse [Integración con Scryfall](Integración-con-Scryfall) y [Fuentes externas](Fuentes-externas)).

![Tapete con un mazo cargado](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/main-view.jpg)

## Contenido

- [Instalación](#instalación)
- [La ventana principal](#la-ventana-principal)
- [Tutoriales](#tutoriales)
- [De la lista al papel](#de-la-lista-al-papel)
- [Buscar y cambiar cartas](#buscar-y-cambiar-cartas)
- [Tus propias imágenes y vincular proxies](#tus-propias-imágenes-y-vincular-proxies)
- [Trabajar con las hojas](#trabajar-con-las-hojas)
- [Retocar una carta](#retocar-una-carta)
- [Exportar un PDF](#exportar-un-pdf)
- [Estadísticas](#estadísticas)
- [La biblioteca de mazos](#la-biblioteca-de-mazos)
- [Buscar cartas (pestaña Buscar)](#buscar-cartas-pestaña-buscar)
- [El editor de cartas (pestaña Diseñar)](#el-editor-de-cartas-pestaña-diseñar)
- [Jugar con un deck (pestaña Jugar)](#jugar-con-un-deck-pestaña-jugar)
- [Ajustes](#ajustes)
- [En el móvil o la tableta](#en-el-móvil-o-la-tableta)
- [Dónde viven tus datos](#dónde-viven-tus-datos)
- [Atajos de teclado y ratón](#atajos-de-teclado-y-ratón)
- [Solución de problemas](#solución-de-problemas)

## Instalación

Los instaladores de cada versión están adjuntos en la página *Releases* del repositorio. Los produce el workflow `release` (`.github/workflows/release.yml`) en un runner de GitHub por plataforma; `src-tauri/tauri.conf.json` tiene `bundle.targets: "all"`, así que Tauri construye todos los formatos nativos de la plataforma en la que se ejecuta. Véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

| SO | Instaladores (los que reconoce el actualizador) | Notas |
|---|---|---|
| Linux (x86_64) | `.deb`, `.rpm`, AppImage | Compilado en Ubuntu 22.04 con WebKitGTK 4.1. Instalar una actualización desde un `.deb`/`.rpm` pide tu contraseña (mediante `pkexec`). |
| Windows (x86_64) | Instalador NSIS (`.exe`), MSI | El actualizador ejecuta el instalador en modo `passive` (`plugins.updater.windows.installMode`). |
| macOS | Paquete `.app` (y el DMG que genera Tauri), para Apple Silicon (`aarch64-apple-darwin`) e Intel (`x86_64-apple-darwin`) | Dos compilaciones separadas, una por arquitectura. |
| Android (8.0 o más nuevo, ARM de 64 bits) | `.apk` | No está en ninguna tienda: se descarga de la misma página de *Releases*. Véase [En el móvil o la tableta](#en-el-móvil-o-la-tableta). |

Trampas conocidas que importan a un usuario:

- **Los instaladores no están firmados** para el sistema operativo. Windows SmartScreen muestra «editor desconocido» (Más información, luego Ejecutar de todas formas); en macOS, Gatekeeper te pide abrir la app la primera vez con clic derecho y luego Abrir. (Sí están firmados para el actualizador de la app; es otra firma distinta.) La web ofrece siempre el mismo instalador de Windows, para que Windows lo vaya conociendo; la primera vez que abres Tapete se actualiza sola a la última versión (sin conexión, se abre como está).
- **La autoactualización** existe desde la versión 2.4.0. Las versiones anteriores hay que sustituirlas a mano una vez. Después, la app comprueba al arrancar y cada 6 horas, descarga en silencio y ofrece reiniciar.
- La ventana arranca oculta y aparece cuando la página ha cargado, así que no ves un destello blanco.
- El idioma por defecto de la interfaz es el **inglés**. Ajustes ofrece 15: español, inglés, francés, alemán, italiano, portugués (Brasil), rumano, polaco, neerlandés, ruso, ucraniano, japonés, coreano, chino simplificado y chino tradicional (la elección se recuerda). Una cadena que aún no esté traducida a tu idioma sale en inglés.

Compilar desde el código fuente se explica en [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo).

## La ventana principal

La barra superior tiene cinco pestañas y unos cuantos botones:

| Parte | Qué es |
|---|---|
| Pestaña **Deck** | La vista de trabajo: tres paneles redimensionables (los anchos se recuerdan). Izquierda: la lista de cartas (`features/decklist`). Centro: la vista previa de las hojas (`features/preview`). Derecha: los ajustes de exportación (`features/export`). Los dos botones junto al indicador de guardado ocultan o muestran el panel izquierdo y el derecho, cada uno por su lado (arrastrar un separador hasta el borde también lo oculta); la app recuerda cómo los dejaste. |
| Pestaña **Diseñar** | La vista «Diseñar» del editor de cartas, para crear tu propia versión de una carta (`features/design`). |
| Pestaña **Biblioteca** | Todos tus mazos guardados (`features/library`). |
| Pestaña **Buscar** | Consultar cualquier carta sin tocar el mazo (`features/search`). Véase [Buscar cartas](#buscar-cartas-pestaña-buscar). |
| Pestaña **Jugar** | La mesa de juego: jugar en solitario un deck de la biblioteca (`features/table`). Véase [Jugar con un deck](#jugar-con-un-deck-pestaña-jugar). |
| Nombre del mazo | Editable en el sitio (Intro confirma, Escape cancela). |
| Indicador de guardado | Los mazos **se guardan solos** mientras trabajas (`features/shell/save-indicator.tsx`). |
| Botón de actualización | Aparece solo cuando se ha descargado una versión nueva y espera a que reinicies. |
| Ayuda (signo de interrogación) | Abre el [tutorial](#tutoriales) de la pantalla en la que estás. |
| Ajustes (engranaje) | Abre el diálogo de [Ajustes](#ajustes). Un puntito en él indica una actualización descargándose (ámbar) o lista (color de acento). |

**Cerrar la app.** Tu mazo se guarda en el momento de cerrar, así que un cambio hecho una fracción de segundo antes no se pierde. Si no hay nada en riesgo, la ventana simplemente se cierra. Si se perdería o se interrumpiría algo, sale un diálogo «¿Cerrar Tapete?» que lo lista: un trabajo largo en marcha (con su fase), una actualización bajando o instalando, una ventana con un proceso en marcha o con cambios sin guardar (diseñar todo el deck, exportar imágenes, vincular en bloque, editar colecciones), cambios sin guardar en la carta que estás diseñando, un mazo que no se pudo guardar o una partida abierta en la mesa (se guarda igualmente y puedes seguirla luego). **Cancelar** se queda en la app; **Cerrar igualmente** cancela el trabajo en marcha y cierra; cuando la carta que diseñas está sin guardar hay además **Guardar y cerrar**, que la guarda primero (si guardar falla, la ventana se queda abierta). Lo mismo pasa si sales de la pestaña Diseñar a otra con la carta sin guardar: puedes descartar o «Guardar y continuar».

La estructura está definida en `src/features/shell/app-shell.tsx` (`AppShell`). Véanse [Ajustes y shell](Ajustes-y-shell) y [Arquitectura del frontend](Arquitectura-del-frontend).

## Tutoriales

Cada pantalla (Jugar, Biblioteca, Deck, Diseñar, Buscar) tiene un recorrido guiado corto. Se abre solo la primera vez que entras en esa pantalla (salvo que haya un diálogo abierto) y el **botón de ayuda** (signo de interrogación, «Tutorial de esta pantalla») al lado de Ajustes lo repite cuando quieras. Cada paso oscurece todo menos una zona, la rodea y la explica en una tarjeta a su lado: el recorrido del deck cuenta las pestañas, el nombre del deck, el cuadro de la lista y sus opciones, la barra y las hojas de la vista previa, exportar y sus ajustes, Ajustes y el botón de ayuda; el de Diseñar, la lista de cartas, la barra de herramientas, la vista previa, los avisos, las pestañas para editar y el pie para guardar; el de la Biblioteca, buscar y ordenar, las acciones de nuevo/importar/espacio, las etiquetas y favoritos, y los decks; el de Buscar, el campo de búsqueda, identificar una carta por foto, los filtros y los resultados; el de Jugar, elegir deck y formato, el botón Solitario, jugar en red, la barra de la mesa, el campo, la mano, la biblioteca, tu vida y los atajos.

Se avanza con **Siguiente** / **Anterior** o con las flechas izquierda/derecha (Intro también pulsa Siguiente); **Terminar**, la X o Escape lo cierran. Se recuerda qué pantallas ya has visto. Véase [Tutoriales](Tutoriales).

## De la lista al papel

1. **Pega la lista** en el panel izquierdo, en la forma que la tengas: `4 Lightning Bolt`, `1 Sol Ring (CMM) 410`. Los formatos de Moxfield, Arena y MTGO funcionan, y también una lista copiada como texto desde Archidekt (con su cabecera `SIDEBOARD` o `#SIDEBOARD`). También puedes **importar un mazo de Archidekt por URL**, con o sin su banquillo. El análisis lo hace Rust (`tapete-core::decklist`); véase [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo).
2. **Pulsa «Cargar lista».** La app resuelve cada carta en Scryfall, elige una impresión, descarga las imágenes y, si la opción está activada, añade automáticamente las **fichas** que crea el mazo. Se muestra el progreso y el trabajo se puede cancelar. Véase [Panel de la lista del mazo](Panel-de-la-lista-del-mazo).
3. **Revisa las hojas.** La vista previa y el PDF salen del mismo cálculo de página (`PagePlan`, en milímetros), así que lo que ves es lo que se imprime. Véanse [Motor de maquetación](Motor-de-maquetación) y [Vista previa en vivo](Vista-previa-en-vivo).
4. **Exporta el PDF**, imprime al 100 %, recorta y juega. Véase [Exportar un PDF](#exportar-un-pdf).

![Las hojas del mazo, exactamente como saldrán en papel](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/sheets.jpg)

Los avisos son honestos y van por casilla: carta no encontrada, imagen de baja resolución, carta aún no escaneada por Scryfall. Las secciones de la lista pegada (por ejemplo Sideboard) se conservan: las cartas de la sección Sideboard llegan ya marcadas como *banquillo*, y las de Maybeboard (si la incluyes) como *opcionales* (véase [Marcas de carta](#marcas-de-carta)).

### Idioma de las cartas

Elige el idioma en el que quieres las impresiones. Si una carta no existe en ese idioma, se queda en inglés y la casilla lo indica. **«Reaplicar idioma»** vuelve a elegir el idioma de todas las cartas que no estén fijadas.

### Fichas automáticas

Las fichas, emblemas y copias que crean tus cartas se añaden al final. **«Detectar fichas»** en el panel de la lista busca las que le faltan a un mazo ya existente, también para las cartas propias vinculadas (`features/decklist/tokens-dialog.tsx`). Las fichas que Scryfall no tiene (por ejemplo Kelp o algunos Oozes) vienen del catálogo de fichas de Cockatrice: aparecen al vincular, en «Añadir carta» y al resolver la lista. Véase [Fuentes externas](Fuentes-externas).

## Buscar y cambiar cartas

**Cambiar la impresión.** Cada carta tiene todas sus ediciones a un clic, en cualquier idioma, opcionalmente solo las de alta resolución. Puedes cambiar una copia o todas las copias a la vez (`features/variants`, véase [Añadir carta y variantes](Añadir-carta-y-variantes)).

![Elegir la impresión de una carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/variants.jpg)

**Buscar y añadir cartas** por nombre (con autocompletado) o con la sintaxis de Scryfall: `t:dragon c:r r:m` encuentra dragones míticos rojos. Haz doble clic en un resultado para añadirlo. Con las cartas en la mano, el botón de escanear («Identificar por foto») las añade por fotos, o con la cámara en el móvil, con su impresión y sus copias.

![Buscar con la sintaxis de Scryfall](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/add-card.jpg)

**Explorar sets completos** y cargar las cartas que elijas (o el set entero), sustituyendo la lista o añadiéndolas a ella (`features/set-browser`, véase [Explorador de sets](Explorador-de-sets)).

![El explorador de sets](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/browse-sets.jpg)

Nombres en otros idiomas: también se encuentran las cartas escritas con un nombre en español (u otro idioma) que Scryfall no tiene impreso así. Sin el índice opcional de nombres (Ajustes) la app pregunta a un servicio en línea, más despacio; con él, la búsqueda es local.

## Tus propias imágenes y vincular proxies

- **Sube cartas propias** (alters, escaneos, cartas que hayas hecho) con el selector de ficheros, o **arrástralas sobre la vista previa**: si las sueltas sobre una carta la sustituyen, y si las sueltas fuera se añaden al final.
- **Reverso**: elige uno para todo el mazo o uno distinto por carta. La app incluye un reverso genérico propio.

### Vincular una imagen propia con su carta real

Una imagen propia es solo una imagen: la app no sabe qué carta es. **Vincularla** con su carta de Scryfall deja la imagen intacta pero hace que la carta cuente en las estadísticas, los precios y la legalidad, y que la información de la carta muestre su nombre y edición reales. El vínculo se guarda como `CardSource::Custom { scryfallId?, external? }` (véase [Modelo del mazo](Modelo-del-mazo)).

![Proxies propios sin vincular](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-before.jpg)

Para reconocerlas, la app puede ejecutar **OCR** en local sobre la carta entera: el título, la línea de tipo y el texto del pie (donde muchos proxies llevan el nombre original). Compara lo que lee con el catálogo de Scryfall en cualquier idioma y propone una carta con un nivel de confianza: exacta, probable o sin propuesta. También lee el set, el número y el idioma impresos al pie, de modo que queda registrado el idioma de la imagen. Los modelos de OCR se descargan la primera vez que hacen falta y se guardan en la carpeta de datos de la app. Véase [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR).

Tres formas de vincular:

- **Una carta**: clic derecho, «Vincular con una carta…». La búsqueda parte del nombre del fichero; «Detectar con OCR» lee la carta. Las cartas se vinculan siempre con su impresión jugable más barata (lo que cuesta jugarlas); si el OCR lee el set y el número del pie, esa impresión se guarda aparte y su precio se enseña como el de tu imagen.

  ![Vincular una carta con OCR](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-one.jpg)

- **Cartas seleccionadas**: selecciona varias con Ctrl o Mayús, clic derecho, «Vincular las seleccionadas…». El diálogo permite elegir entre la selección y todo el mazo, y entre leer solo las que faltan o volver a leerlas todas.

  ![Vincular las cartas seleccionadas desde el menú](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-selection-menu.jpg)

- **Todo el mazo**: el botón «Vincular con una carta» del panel izquierdo lee todas las imágenes propias de una vez, con barra de progreso y tiempo restante. Puedes parar a medias y revisar. Cada propuesta se puede cambiar en su desplegable o desmarcar antes de pulsar «Vincular».

  ![Vincular todo el mazo de una vez](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-whole-deck.jpg)

El resultado son las mismas imágenes con su carta real detrás:

![Proxies vinculados](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/link-after.jpg)

## Trabajar con las hojas

![El menú de cada carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/card-menu.jpg)

- **Reordenar**: arrastra las cartas, o usa «Mover antes», «Mover después» o «Mover a posición…». Selecciona varias con Ctrl o Mayús y actúa sobre todas.
- **Fijar** una carta a su casilla para que nada la mueva.
- **«Auto ordenar»** agrupa las copias, elimina los huecos y respeta las cartas fijadas.
- **La información de la carta** muestra el nombre y la edición de cada casilla; **«Ver reversos»** muestra el otro lado de la hoja.
- **Deshacer / rehacer**: Ctrl+Z y Ctrl+Mayús+Z (los últimos cien cambios), o los dos botones de flecha al principio de la barra de las hojas. Quitar cartas y «Auto ordenar» enseñan además un aviso con «Deshacer».
- **Zoom**: Ctrl + rueda. Las hojas que quedan fuera de la vista desmontan sus imágenes, así que los mazos de cientos de cartas siguen yendo fluidos.

![Nombre y edición de cada carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/card-info.jpg)

### Marcas de carta

El submenú **«Marca»** del menú de la carta etiqueta una carta como **variante de diseño** (otra versión de una carta que ya está en el mazo, para elegir luego), **opcional** o **banquillo** (insignia violeta). Las cartas marcadas *se imprimen*, pero no cuentan para el tamaño del mazo, el límite de copias, las estadísticas ni la lista exportada (las cartas del banquillo van a la sección de banquillo). De las variantes de una misma carta, una sigue contando si no está marcada. Así es como un mazo de Commander con variantes sigue sumando 100. Código: `DeckCard.mark` y `tapete_core::model::counted` (véase [Modelo del mazo](Modelo-del-mazo)).

## Retocar una carta

«Editar carta» ofrece rotación, zoom, encuadre y **once ajustes**: brillo, exposición, contraste, saturación, calidez, intensidad, nitidez, claridad, reducción de ruido, viñeta y desvanecido. La vista se actualiza al instante, y la vista previa es el mismo renderizado que va al PDF.

![Editar una carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/edit-card.jpg)

Después decides adónde va el cambio:

- **Aplicar**: solo esta carta.
- **Aplicar también a sus copias**: todas las cartas que usan la misma imagen, con rotación, encuadre y ajustes (útil para cuatro copias, o para todas las tierras básicas con el mismo arte).
- **Aplicar a todas las cartas**: solo los ajustes de color, a todo el mazo (la rotación y el encuadre se quedan en la carta).

![Las cuatro Islas retocadas a la vez](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/retouched-copies.jpg)

Véanse [Diálogo Editar carta](Diálogo-Editar-carta) e [Imagen y PDF](Imagen-y-PDF).

## Exportar un PDF

El panel derecho reúne todos los ajustes de impresión. El botón «Exportar PDF» está partido (desactivado, con un tooltip que dice por qué, mientras el deck no tiene cartas): la parte principal exporta; el **menú de los tres puntos** que tiene al lado copia la lista del mazo para Moxfield, Arena, MTGO o texto plano, la guarda como `.txt` de MTGO, o guarda el mazo con sus imágenes como `.tapdeck`.

![Una hoja del PDF exportado, con guías de corte](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/pdf-result.jpg)

| Ajuste | Opciones |
|---|---|
| Calidad | 300, 600 o 900 PPP; JPEG (calidad ajustable) o PNG |
| Papel | A3, A4, A5, Letter, Legal, Tabloid, papel fotográfico (4x6, 5x7, 8x10, 8x12 in); vertical u horizontal |
| Tamaño de carta | Magic estándar (63 x 88 mm), póker (63,5 x 88,9 mm) o 65 x 90 mm, que llena justa una funda (como 1 mm de sangrado, pero con la imagen entera a ese tamaño en vez del borde repetido; en US Letter deja dos filas salvo que bajes el margen a 2,7 mm); margen y separación |
| Sangrado | Repite el borde o lo refleja; también en los reversos |
| Guías de corte | Color, grosor y longitud |
| Oscurecer bordes | Corrige los bordes claros de escaneos antiguos (contraste, negro sólido o umbral); deja en paz las cartas de borde blanco y de arte completo |
| Doble cara | Una cara o dúplex (los reversos salen siempre derechos, reflejados de izquierda a derecha) |
| Dividir el PDF | Cada N hojas; la app avisa antes si el fichero va a ser enorme y sugiere bajar la calidad |
| Presets | Guarda todos los ajustes de impresión con un nombre (por ejemplo, un modelo de impresora) y reutilízalos en cualquier mazo |
| Sello de Tapete | Toda carta impresa o exportada lleva «Tapete · No a la venta» y no se puede quitar; tú eliges cómo se ve: la posición (automática, o fija en un borde: arriba, abajo o en vertical en un lateral), el tamaño (80-150 %), normal o fino, y siempre sobre una banda oscura. Véase [El sello de las cartas](El-sello-de-las-cartas) |

Valores de fábrica: 2 mm de separación, sangrado 0, guías de corte apagadas y «Rellenar las esquinas» apagado, de modo que las esquinas transparentes salen del color del papel.

Otros comportamientos:

- Exportar muestra una barra de progreso y se puede **cancelar** en cualquier momento.
- **Alineación dúplex**: la **hoja de calibración** y **«Alinear filas»** corrigen el desfase de tu impresora fila a fila, medido con una regla (`features/export/align-rows.tsx`).
- Las **cartas de doble cara** se imprimen con su reverso real (dúplex) o, para impresoras de una sola cara, como **pares intercalados** (ambas caras en casillas consecutivas, para meterlas en la misma funda). Las **cartas grandes** (planos, planes, Vanguard) van en hojas propias al final, a su tamaño real.
- El encuadre de la imagen **estira** el dibujo al hueco exacto de la carta (se admite una ligera deformación) y solo recorta cuando las proporciones difieren en más de un 15 %.

![Exportando](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/exporting.jpg)

![Pares intercalados de doble cara y guías de corte](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/dfc-pairs-and-guides.jpg)

Véanse [Exportación](Exportación), [Imagen y PDF](Imagen-y-PDF) y [Motor de maquetación](Motor-de-maquetación).

## Estadísticas

Un diálogo con pestañas, calculado por completo en Rust (`tapete-core::stats`) a partir de datos y precios de Scryfall:

- **Resumen**: número de cartas, tierras recomendadas, coste medio, precio estimado, probabilidad de una buena mano inicial.
- **Curva y colores**: curva de maná por tipo, colores, identidad de color, fichas usadas.
- **Funciones**: rampa, robo, eliminación, barridos, contrahechizos, buscadores, fichas, deducidas del texto de reglas de cada carta, con un botón para seleccionarlas en el mazo.
- **Probabilidades**: calculadora de robo hipergeométrica, tierras en la mano inicial, probabilidad de llegar a cada tierra jugando primero o segundo.
- **Precios**: euros (Cardmarket) o dólares (TCGplayer), por tipo, de más a menos caro. Por defecto cada carta se valora con su **impresión jugable más barata**, porque la impresión que tiene un mazo suele ser una promo o una que solo existe en foil: lo que cuenta es lo que cuesta jugar la carta. El selector de encima de las cifras cambia a la impresión elegida o a la más cara; con la impresión elegida, una carta cuya impresión no tiene precio cuenta con la más barata (marcada) en vez de como 0. Cada precio enseña el código del set de su impresión y marcas como «Solo foil», «Impresión de coleccionista» (sin borde, showcase, promo… con precio por su estética) o «Tu imagen» (lo que cuesta la impresión que muestra tu imagen propia, fuera del total). Los precios se piden en segundo plano, poco a poco para que Scryfall no bloquee la app; las cifras se actualizan según llegan, aunque cierres la ventana y la vuelvas a abrir. Una vez obtenidos, los precios se guardan: solo se piden solas las cartas nuevas (o las que cambian de impresión). Junto al selector se ve la fecha de los precios, y **Actualizar precios** los vuelve a pedir todos. La elección vale también para los precios de las listas para jugar y para la biblioteca.
- **Bracket y formatos de cada carta**, en la misma tabla: en Commander, la columna «Bracket» dice el bracket más bajo en el que cada carta deja estar al mazo (`3+` = bracket 3 o superior); pulsa la cabecera para ver primero las cartas que lo suben. Pulsa la etiqueta para ver el porqué y en qué formatos la carta es legal, está prohibida o restringida. Sigue los límites oficiales de diciembre de 2026, y las listas (Game Changers, negación de tierras, turnos extra, prohibidas) se renuevan solas una vez por semana; los combos no se detectan. En los demás mazos la columna solo tiene los formatos.
- **Bracket** de un mazo de Commander: cuál es, qué lo decide (también sus combos de dos cartas), qué cartas quitar para jugar en uno más bajo, su potencia sobre 10, en qué turno ganaría sin nadie que lo impida, y un texto para avisar a la mesa. Un combo que no busques se puede marcar como no intencionado y deja de contar. Los combos se buscan en internet solo con los identificadores de las cartas, y eso se apaga en la misma pestaña. Ver [Bracket y combos de Commander](Bracket-y-combos-de-Commander).
- **Legalidad** por formato; el formato se detecta o se elige a mano.

Si el deck tiene listas para jugar, un selector arriba elige de qué son las estadísticas: «Ver completo» (lo que viene) o una de las listas, para ver cómo rinde esa versión y cuánto cuesta. Una lista cuenta exactamente las cartas que tiene, marcadas o no.

Con el deck completo solo se incluyen las cartas que cuentan (véase [Marcas de carta](#marcas-de-carta)). Las cartas propias vinculadas participan a través de su vínculo. Véase [Estadísticas](Estadísticas).

![Resumen de estadísticas](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/stats-summary.jpg)

![Calculadora de probabilidades](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/stats-odds.jpg)

![Las funciones de cada carta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/stats-roles.jpg)

![Precios del mazo](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/stats-prices.jpg)

## La biblioteca de mazos

Todos los mazos guardados con su portada. Puedes duplicar, renombrar y **exportar como `.tapdeck`** (un zip con todas las imágenes, véase [Formato del paquete de mazo](Formato-del-paquete-de-mazo)) para llevar un mazo a otro ordenador. **«Liberar espacio»** borra las imágenes que ya no usa ningún mazo (`BlobStore::gc` en `src-tauri/src/store/blobs.rs`: solo imágenes de más de 24 h, y se niega con un error «ocupado» mientras haya un trabajo largo activo). Sin ningún deck todavía, «Empezar un deck» te lleva a la pestaña Deck; tras importar un `.tapdeck`, «Abrir» en el aviso lo abre. El mismo diálogo también puede **optimizar las imágenes de los decks que elijas**: los PNG sin transparencia pasan a JPEG con las mismas medidas y los originales se borran de este equipo. Suele reducir mucho la biblioteca, al imprimir no se nota y pregunta antes porque no se puede deshacer. Al enviar un deck o guardarlo para compartirlo, «Optimizado» hace lo mismo solo con la copia y no toca tus imágenes. «Recibir» tiene un campo con el nombre de este equipo, que es como los demás lo reconocen en su lista.

- **Etiquetas** con nombre, color y, si quieres, un icono (de cualquiera de las más de 200 colecciones de Iconify, se elige en el diálogo de la etiqueta; una vez elegido se ve sin internet); se aplican a uno o a muchos mazos; se filtra por cualquiera o por todas.
- **Favoritos** fijados arriba, **notas** por mazo y una **portada** elegida entre sus cartas.
- **Búsqueda** por nombre del mazo, cartas contenidas, notas o etiquetas. **Filtros**: identidad de color (incluye, exactamente, como máximo), clase (Commander, construido, limitado), formatos en los que es legal, idioma de las cartas, cartas diseñadas o imágenes propias presentes. Si un mazo está realmente en otro idioma pero sus cartas están vinculadas a impresiones inglesas, fija su **idioma a mano** desde su menú.
- **Orden** por fecha de modificación, de apertura o de creación, nombre, cartas, precio, coste medio o colores; **agrupar** por etiqueta, colores, clase o idioma (agrupado por etiqueta, un mazo con varias etiquetas aparece bajo cada una).
- Dos vistas: **cuadrícula** (tres tamaños) y **lista** (colores, clase y bracket, cartas y fichas, coste medio, precio, idioma, imágenes propias, fechas).
- Selección múltiple (Ctrl+clic, Mayús+clic, Ctrl+A) para etiquetar, marcar como favorito o borrar a la vez.

![La biblioteca](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/library.jpg)

![La biblioteca como lista, agrupada por etiqueta](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/library-list.jpg)

Véase [Biblioteca de mazos](Biblioteca-de-mazos).

## Buscar cartas (pestaña Buscar)

La pestaña **Buscar** consulta cualquier carta de Magic, sin deck de por medio. Véase [Búsqueda de cartas](Búsqueda-de-cartas).

- **Qué escribir.** Un nombre en cualquier idioma (con sugerencias mientras escribes) o la sintaxis de Scryfall, como `t:dragon c:r`. Pulsa Enter o **Buscar**.
- **Filtros.** Colores (que los incluya, exactamente esos o una identidad de color dentro de ellos), tipo, rareza, el formato en el que es legal, coste de maná, código del set, idioma y si quieres un resultado por carta, por ilustración o todas las impresiones. Al cambiar un filtro los resultados se actualizan solos. En el ordenador están en un panel lateral; en el móvil o la tableta, tras el botón **Filtros**.
- **Resultados.** Se ordenan por nombre, fecha de salida, coste de maná, rareza, fuerza o precio, hacia arriba o hacia abajo. Al bajar se cargan más.
- **Identificar por foto.** El botón de escanear junto a **Buscar** reconoce una carta real que tengas delante, y su impresión. En el ordenador, suelta fotos en la ventana que se abre o elígelas (una carta por foto). En el móvil abre la cámara: apunta a una carta, de frente y con luz, quédate quieto un momento y se reconoce sola; puedes escanear varias seguidas, cada una va a la lista de abajo y la misma carta dos veces cuenta como dos copias. Cada fila enseña tu foto junto a la impresión encontrada y cómo se encontró (exacta por la colección y el número del pie, por la ilustración, o solo por el nombre, cuando eliges tú la impresión); el selector la corrige. El botón de detalles de una fila abre su ficha. Véase [Identificar por foto](Identificar-por-foto).
- **La carta.** Al abrir un resultado se ve su imagen (con un botón para la otra cara en una de doble cara), su texto, su impresión, su precio en euros y dólares (también foil), su legalidad en los formatos principales, sus aclaraciones de reglas (Scryfall solo las tiene en inglés) y sus otras impresiones en el mismo idioma. **Añadir al deck** pone las copias que elijas al final del deck abierto.

## El editor de cartas (pestaña Diseñar)

La pestaña **Diseñar** (y «Diseñar proxy» en el menú de cada carta) crea tu propia versión de una carta con un marco nuevo y el texto traducido. El resultado se imprime desde su diseño a la resolución de exportación.

- **Texto** de la carta real en el **idioma de diseño** del deck: cualquiera de los mismos 15 idiomas, elegido en el panel de exportar («Idioma de las cartas diseñadas») o encima de la vista previa de la carta. El nombre, la línea de tipo y las reglas salen de la impresión oficial en ese idioma; el rumano, el polaco, el neerlandés y el ucraniano no tienen cartas impresas, así que sus reglas se quedan en el Oracle inglés (con un aviso) mientras las palabras fijas del marco sí se traducen. Al pasar a un idioma nuevo, se baja para las cartas ya diseñadas (un nombre temático que hayas escrito se conserva). Para las cartas sin impresión en ese idioma hay una traducción sugerida construida con frases oficiales.
- **Varias copias de una carta** pueden llevar cada una su diseño. Los botones **«Copia:»** del pie eligen la copia; con **«Solo esta copia (hay N)»** marcado, el diseño se guarda solo para esa copia, y si no, se aplica a todas. «Recorrer también las copias con las flechas» hace que las flechas pasen copia a copia. **«Crear variante»** (junto a los botones de copia, siempre visible) añade otra copia de la carta con una copia del diseño actual, marcada como *variante de diseño* (se imprime pero no cuenta para el mazo), y salta a ella para que le cambies el arte, el marco o los textos; antes se guarda lo que llevabas hecho.
- **Los cambios sin guardar** nunca se pierden en silencio: pasar a otra carta (lista, flechas o `Alt+←/→`) o salir de la pestaña pregunta «¿Descartar los cambios?» con un tercer botón, **Guardar y continuar**, que guarda la carta y luego hace el movimiento.
- **Los avisos bajo la carta** se ordenan en tres niveles, cada uno con su contador: errores (algo no cabe o falta una letra o un símbolo), avisos (el marco o el texto se degradan) e información (sin texto oficial en ese idioma, o reglas editadas a mano). Abre un nivel para ver su lista.
- **La línea de tipo** se puede editar en cada idioma. Si el campo queda vacío, vuelve a la línea en inglés.
- **El japonés, el coreano y el chino** necesitan letras aparte (Noto Sans, unos 10–18 MB cada una). Se bajan la primera vez que eliges uno de esos idiomas de diseño; hasta entonces la carta enseña el aviso «Faltan las letras de {language}» con un botón «Bajar las letras».
- **Ilustración** de Scryfall, subida, pegada o recortada de otra carta, con zoom, encuadre y rotación (arrastrar es instantáneo: la ilustración se mueve en pantalla mientras Rust renderiza después la carta exacta).
- **Marcos y estilos** de un pack de marcos, con color, corona de legendaria y caja de reglas automáticos o manuales. La caja de reglas puede adaptar su altura al texto (útil en fichas con poco texto o ninguno) o quedarse fija; es un ajuste fino, «Altura según el texto», para cualquier marco y para toda la colección o una sola carta. El color de tinte propio de la caja de reglas tiene su deslizador de opacidad. Los ajustes finos incluyen también el **tamaño de los símbolos de maná**: si son más pequeños, dejan más sitio al título. Además del pack de la casa están los **marcos de imagen «Original»** (Card Conjurer M15 para los estilos despejado, extendido y clásico, todos con las mismas barras de mármol y la caja de reglas de pergamino), que se descargan al usarlos por primera vez en lugar de incluirse. Si una actualización necesita imágenes de marco nuevas, la app las baja sola al arrancar.
- **Letras libres** descargables desde dentro de la app (clásicas/medievales/de fantasía para títulos, muy legibles para reglas, y una letra pixelada), y control por colección de cuánto se condensan el título y la línea de tipo.
- **Packs de marcos descargables**; el primero es **Balatro** (pixel art, siete estilos: Joker, Planeswalker, Spectral, Tarot, Planet, Voucher, Land) con reversos, fichas y tierras ya hechos para añadir al mazo. Véase [Packs de marcos](Packs-de-marcos).
- Las **colecciones** llevan un símbolo de set y una numeración para que todo el mazo parezca de una misma edición.
- Casi todas las maquetaciones de Magic: planeswalkers, sagas, clases, cases, niveles, aventuras, partidas, Secuelas, flip, doble cara, batallas, meld, mazmorras, cartas grandes. Las **mazmorras** se pintan como un plano, igual que las impresas (sin ilustración ni línea de tipo; salas pegadas con paredes y puertas). Su texto va en inglés, porque Scryfall no tiene mazmorras en otros idiomas, salvo que escribas tú las reglas. La mitad de abajo de una **Secuela** va girada como en las impresas (su título a lo largo del borde derecho de la carta) y lleva su propia ilustración: en la pestaña Arte, elige «Parte 2» arriba (el mismo selector que el de encima de la vista previa) y súbela, pégala o recórtala ahí; el arrastre y la rueda sobre la vista previa la mueven en directo como cualquier otra. En las partidas, Fusionar, Habitaciones y Secuelas, el arte de Scryfall («Arte de Scryfall», y «Diseñar el deck») da a cada mitad solo su ilustración, recortada de la única imagen de Scryfall que trae las dos.
- **Diseñar todo el mazo** de una vez (un borrador por carta, para revisar) y **exportar PNG** a 300/600/900 PPP en los idiomas que marques (de fábrica, el idioma de diseño del deck), cada uno en su carpeta con su código (`es/`, `en/`, `fr/`…). Los idiomas que las cartas aún no tienen se bajan antes.

![El editor de cartas](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/card-editor.jpg)

![La misma carta en inglés](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/editor-in-english.jpg)

Véanse [Visión general del diseñador](Visión-general-del-diseñador), [Interfaz del diseñador](Interfaz-del-diseñador) y [Motor del diseñador](Motor-del-diseñador).

## Jugar con un deck (pestaña Jugar)

La pestaña **Jugar** es una mesa de cocina para probar un deck en solitario. No hay reglas programadas: tú mueves las cartas, las giras, cuentas las vidas y los contadores, tiras dados, y la mesa lleva un registro que puedes deshacer sin límite.

1. **Elige un deck** de la biblioteca (viene elegido el último que abriste). El selector funciona como la pestaña Biblioteca: búsqueda, filtros, orden, agrupación, etiquetas a la izquierda y vista de cuadrícula o lista, cada cosa recordada aparte de la de la Biblioteca; con doble clic en un deck empieza una partida en solitario. Después elige el formato (Commander, 60 cartas, Limitado, Libre; se deduce del deck), las vidas, la regla del mulligan (Londres, Londres con el primero gratis, Amistoso, Libre) y las ayudas (robar y enderezar al empezar tu turno, el primero no roba, impuesto del comandante, contadores al entrar). «Tapete de este deck…» elige un fondo: una imagen tuya o la ilustración de una carta de Scryfall, por deck o uno general. Una línea bajo la muestra confirma durante unos segundos que la imagen nueva se guardó. El velo y el desenfoque tienen cada uno intensidad y radio: al 100 % el efecto cubre todo el tapete; por debajo, el centro queda limpio y el efecto solo llega a los bordes, como una viñeta.
   **Listas para jugar.** Si el deck tiene más cartas de las que juegas (variantes de diseño de una misma carta, alternativas para probar otras sinergias), haz una **lista para jugar** con «Nueva lista…»: en Commander eliges el comandante (la copia exacta, así la variante de diseño que quieras) y 99 más; el deck no cambia. Las cartas salen agrupadas por nombre; en Commander, elegir una variante quita las otras de la misma carta, y las tierras básicas se eligen por número. La app comprueba la lista según la haces: un tamaño que no es, la falta de comandante o cartas repetidas no dejan empezar; la identidad de color solo avisa. Puedes guardar una lista a medias y editarla después («Editar…»), pero necesita un nombre: hasta que lo tenga, un aviso junto al campo del nombre lo dice. Las listas también se pueden hacer mientras montas el deck: la sección **Listas para jugar** del panel izquierdo de la pestaña Deck y «Listas para jugar…» en el menú de un deck de la Biblioteca abren el mismo editor. Un deck de Commander con más de 100 cartas necesita una lista antes de que se active «Solitario». Las listas viajan dentro del `.tapdeck`. Cada lista enseña su precio total, y el editor también mientras eliges cartas; al pulsar el precio se ve el desglose carta a carta (en euros o en dólares).
2. **Solitario** prepara las imágenes (la primera vez tarda un poco con las cartas diseñadas; las siguientes es al momento) y reparte la mano inicial. Quédatela o haz mulligan; con Londres eliges después las que van al fondo.
3. **Juega.** Arrastra las cartas a cualquier sitio del campo o a otra zona; doble clic gira una carta del campo o juega una de la mano. Con clic derecho en una carta, todo lo que se le puede hacer (contadores, fuerza y resistencia, etiquetas, adjuntar, flechas, transformar, boca abajo, montones…); en el campo vacío, enderezar (todo o solo criaturas, artefactos, un tipo de criatura…), organizar, crear fichas o una bolita. Arrastra en el campo vacío para elegir varias; al arrastrarlas se mueven juntas, y un solo deshacer las devuelve todas. Pasa el ratón por cualquier carta para verla en grande con su estado. Un clic en la biblioteca roba; su menú del clic derecho muele, escruta, vigila, busca, revela y lanza (descubrir, cascada…), baraja y juega la carta de arriba, para cuando una carta tuya te deja («Jugar la de arriba»: si no está a la vista, primero la ves y decides). Junto a tu vida (− y +, o la rueda; manteniendo pulsado − o + va de diez en diez, y también en la tabla de daño de comandante) están el botón de pasar el turno y los contadores que elijas; encima, lo que llevas: veneno, el daño de cada comandante, monarca, iniciativa y la bendición de la ciudad (en rojo cuando llega al límite). En red, cuando miras el tablero de otro jugador, la vida que sale en él es la suya (con su nombre): lo que sumes o restes ahí es para él. El menú de tu vida también pone o quita varios contadores de veneno a la vez («Veneno…», en negativo para quitar). Con clic derecho en la miniatura de un jugador también le haces daño, le das vida o le pones veneno, y los punteros de los demás se ven con su nombre en cualquier tablero, grande o miniatura. La barra enseña un sol o una luna cuando la partida tiene día y noche. El fantasma de arriba a la derecha es la vida del rival imaginado y funciona como un jugador: su menú del clic derecho hace daño, gana vidas, pone veneno y daño de comandante, una flecha puede apuntarle y se pone en rojo cuando estaría fuera. Las cartas llevan unas marcas pequeñas de lo que dura sobre ellas (no se endereza, fuera de fase, notas).
4. La barra de arriba tiene el turno y su reloj, pausa, deshacer/rehacer, dados y monedas, fichas, el registro de la partida, el tapete, «Ajustes de la mesa» (los ajustes de la mesa sin salir de la partida; cambiar ahí tu tapete lo cambia para todos los jugadores, no solo en tu pantalla), la lista de atajos, pantalla completa (F11), reiniciar (misma lista, nueva partida), terminar la partida, editar este deck y salir.
5. **Sparring.** El botón «Sparring» de la barra enciende un rival fantasma que responde a algunas de tus jugadas como lo haría una mesa de Commander: contrarresta lo que lanzas, elimina las amenazas que llegan al campo y barre la mesa cuando pasas con muchas criaturas. Eliges cuánto (Desactivado, Ligero, Realista, Despiadado; también al empezar y en Ajustes). Cuando reacciona ves su carta, por qué ahora y el porqué, y eliges: «Resolverla» (Intro) la aplica, «Tengo respuesta» (A) la deja sin efecto y «No aplica» (Esc) la quita. Nunca mira tu mano, de tus tierras solo toca las muy fuertes (como Gaea's Cradle) y no lanza lo que no podría pagar en esa ronda. Su panel enseña las reacciones de la partida.

   **Más fantasmas.** Para simular una mesa de varios, elige cuántos en la entrada («Rivales fantasma», hasta 9) o usa «Añadir otro fantasma» en el menú de un fantasma con clic derecho (mantenlo pulsado en el móvil). Cada uno tiene su propia vida, veneno y daño de comandante y se le puede atacar con una flecha. No traen más reacciones: el Sparring responde igual.

**Jugar con varias personas.** «Partida local…» sienta de 2 a 10 jugadores en el mismo equipo, cada uno con un deck de la biblioteca: eliges el formato, si se juega por equipos (con o sin fuego amigo y vida compartida, Two-Headed Giant, o un archienemigo contra todos), al mejor de 1, 3 o 5 (no hay banquillo: se juega la lista; si lo permites, entre partida y partida cada jugador puede cambiar de mazo o de lista y a los demás se les avisa), quién empieza y el orden de los asientos (arrastra a los jugadores o barájalos), y si cada uno roba solo al empezar su turno («Robar al empezar el turno»: desactivado, aparece en su lugar un botón «Robar»; la elección se recuerda para la siguiente partida, también en la pestaña Jugar y en línea). Los jugadores de la esquina pasan la pantalla de uno a otro, con su mano incluida; en Ajustes se puede hacer solo al cambiar el turno. Con varios tableros, un selector los reparte: un tablero, dividido en dos, uno grande con los demás en miniatura o una rejilla (con los compañeros juntos cuando hay equipos); la elección se recuerda para ese número de jugadores. En una partida con equipos, los compañeros se ven la mano sin pedirla (la opción «Los compañeros ven su mano» lo apaga); la mano de los demás se ve siempre como reversos, en el tablero grande y en las miniaturas, con el reverso del deck de ese jugador incluso en las cartas de doble cara. Las partidas de Commander añaden una tabla de daño de comandante y su impuesto; Planechase enseña el plano activo y el dado planar; Archenemy da al archienemigo sus planes. En red, la misma mesa se juega con «En red…» y un código: el anfitrión crea la partida y pasa el código o su enlace («Copiar enlace», o «Compartir» en Android); los demás lo pegan tal como se lo pasaron (también vale un enlace) y pulsan Enter. Si el anfitrión se va o se cae, otro jugador sigue de anfitrión.

**Amigos y mensajes.** «Con amigos…» (y el botón de personas de la barra de arriba) abre «Amigos». La primera vez explica qué se manda al servidor de Tapete y pide que lo aceptes; antes no se manda nada, y todo lo demás de la app funciona sin ello. Después tienes tu código de amigo (`TAP-XXXX-XXXX`), su enlace y un QR que abre cualquier cámara de móvil; añade a alguien con su código o su enlace (en el móvil puedes leer su QR). Los mensajes van cifrados de extremo a extremo: el servidor solo guarda bytes que no puede leer y los borra al entregarlos. Mientras eres anfitrión de una partida en red que no ha empezado, «Invitar a tu partida» le manda el código a tu amigo; él pulsa «Unirse». «Tu estado» es lo que ven de ti: «Conectado» (ausente por sí solo tras 10 minutos sin usar la app), «Ausente», «No molestar» (sin avisos) o «Invisible» (te ven desconectado desde ese momento). También puedes escribir un mensaje de estado, y mientras juegas ven en su lugar el tipo de partida («Multijugador en línea · 2v2»), salvo que lo apagues. Cada amigo tiene un número de seguridad: comparadlo en persona y márcalo como verificado; si su clave cambia, la app te avisa. Puedes quitar o bloquear a alguien, denunciarlo, pedir un código nuevo y dejar el servicio (y, si quieres, borrar tus datos del servidor y de este equipo). Ver [Amigos y mensajes](Amigos-y-mensajes).

![Cuatro jugadores en una mesa: cada tablero con el color de su jugador](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/table-grid.jpg)

**Quién empieza.** Si no lo eliges tú, mientras se prepara la mesa gira una ruleta con los nombres de todos y se para en el jugador que empieza. Si alguien perdió la partida anterior de un encuentro, empieza esa persona y no hay ruleta. Durante la partida, la barra dice de quién es el turno («Tu turno» en red), el tablero de ese jugador lleva un aro del color de la app, sale un aviso al cambiar de turno y una bandera marca toda la partida a quien empezó. La ruleta se apaga en Ajustes › «Mesa de juego».

**Varios comandantes.** Un mazo puede llevar los que quieras (compañero, un trasfondo, las cuatro Tortugas Ninja…): todos empiezan en el mando y cada uno tiene su impuesto. En una lista para jugar, elígelos todos en «Comandante»; con más de dos solo avisa de que las reglas oficiales no lo permiten. Con «Compartir impuesto de comandante» (al crear una partida de Commander, apagado por defecto; la app recuerda tu última elección) lo comparten: cada vez que uno de ellos vuelve al mando, lanzar cualquiera de ellos cuesta 2 más. Si la cuenta no es correcta, corrígela en el menú del comandante («Una vez más», «Una vez menos»): cambia para todos.

**Mazos experimentales: cartas que aún no han salido.** En las propiedades del mazo (o en su menú de la biblioteca), márcalo como «Deck experimental». Desde ese momento:

- Haz clic derecho en una imagen sin vincular › «Datos de la carta…» y di qué carta es: nombre, coste, tipo, texto, fuerza y resistencia. Puedes escribirlo, pegar el texto de un spoiler o leerlo de la imagen (el coste de maná siempre hay que escribirlo).
- «Nueva carta», en la sección «Cartas experimentales» del panel de la lista, crea una desde cero y pinta su proxy.
- Al cargar una lista, las cartas que no se encuentran entran como proxies con su nombre, listas para rellenar.
- Las estadísticas las cuentan (sin precio) y puedes diseñarlas como cualquier otra. En una partida solo se juegan si activas «Permitir cartas experimentales» al crearla.
- «¿Ya han salido?» las busca en Scryfall y las vincula sin perder tu imagen o tu diseño, o las cambia por la carta oficial.

**Jugar sin rellenar nada.** Si la app no encuentra algunas cartas de tu lista, puedes probar el mazo igual: activa «Permitir cartas experimentales» al crear la partida (apagado por defecto; en línea decide el anfitrión). Las que no se encontraron se juegan solo con su nombre. Si prefieres verlas, sube tu propia imagen o un proxy con el texto escrito, con el archivo llamado como la carta: ocupa el sitio del nombre. Cualquiera de ellas puede ser el comandante (elígelo en una lista para jugar o pon su nombre bajo «Commander» en la lista escrita) y, al resolverse, va al campo; la fuerza y la resistencia se ponen a mano. Cuando la carta salga, vincula la imagen con ella y tendrá todos sus datos. En un mazo cargado con una versión anterior, vuelve a cargar la lista para que la app apunte cuáles faltan.

**Lo que da una carta mientras está.** Cuando entra una carta como Elvish Archdruid, un aviso ofrece lo que dice su texto («+1/+1 a tus otros Elfos») y con un toque se aplica; nada se aplica sin ti. Los Elfos que entran después también lo reciben, y cuando el Archdruid se va, se va solo. También se puede a mano: «Efectos» en el menú de la carta que lo da, o «Añadir contador…» → «Viene de una carta» en la que lo recibe. Sirve para los Equipos (el bono sigue a quien lo lleva), para lo exiliado hasta que algo se vaya y para lo robado. «Efectos en la mesa», en el «⋯» de la barra, pausa o termina cualquiera con la carta aún en mesa, y recuerda las reglas que solo aplicáis vosotros, como costes o prohibiciones. Los contadores de verdad van aparte: se quedan. «Dar un efecto…» hace a mano todo lo que saben hacer los textos, y puede partir de lo que dice la carta para que solo cambies lo que sea distinto.

**Sumergirse.** Una criatura sumergida no puede ser bloqueada hasta que haga daño de combate mientras ataca, tarde los turnos que tarde. Elige «Sumergir» en su menú (o acepta lo que ofrece la carta) y ataca con una flecha como siempre: al confirmar el combate, salir de la fase de combate o pasar el turno, las que hicieron daño salen solas a la superficie y un aviso lo dice, con «Sigue sumergida» por si se previno. Las que no atacaron, o no hicieron daño, siguen sumergidas.

**Ayuda de combate.** Se elige al crear la partida («Ayuda de combate», apagada por defecto; la app recuerda tu última elección) y se queda toda la partida. Apagada, el combate son solo flechas y cada uno lleva su vida a mano. Encendida, atacar (soltando tus criaturas sobre un jugador o con una flecha «Atacar / objetivo») gira a tus atacantes (salvo que tengan vigilancia), y el defensor bloquea con una flecha desde su criatura a la atacante («Atacar / objetivo» o «Bloquear…» en su menú), con «Bloquear con…» en el panel de combate o soltando la criatura sobre la fila de la atacante. El panel muestra lo que pasaría: el daño que recibe cada jugador (arrollar, toque mortal, dañar primero y dos veces, vínculo vital, infectar, tóxico, daño de comandante…) y las criaturas que morirían. El defensor puede corregir los totales y confirma con un toque; un solo deshacer lo devuelve todo. Lee las palabras clave de cada carta, las que pones a mano (también hasta el final del turno, incluidas marcas como «Daña según su resistencia» o «No puede bloquear»), lo que dan Auras y Equipos, y cartas conocidas como Arcades o Furnace of Rath. Una Niebla o «ninguna criatura puede bloquear» se ponen en el jugador, con «Efectos de combate…» en el menú de su vida. Nunca prohíbe nada: un bloqueo que cree ilegal solo se avisa, y las criaturas que morirían esperan a que su controlador las mande al cementerio con un toque.

**Muertes y ausentes.** La mesa nunca decide que alguien está fuera: cuando un jugador llega a 0 vidas, a diez contadores de veneno o a 21 de daño de un comandante, le pregunta «¿Confirmas que estás fuera?» (se puede elegir quién lo causó) y avisa a los demás, que pasados 15 segundos pueden apuntarlo ellos. Cuando alguien pierde 5 o más vidas en el turno de otro jugador, al jugador activo se le pregunta con un clic de quién fue el daño. Si se corta la conexión de un jugador, todos lo ven; a los 30 segundos el siguiente jugador puede **saltar su turno** y, en el mulligan, al minuto el ausente se queda con su mano. El anfitrión puede **expulsar** a un jugador (desde el menú del jugador en la mesa o desde la sala de espera): queda eliminado y no puede volver a entrar en esa partida.

**Montones, mano y tableros.** Selecciona varias cartas y usa «Montón» › «Amontonar las elegidas», o haz clic derecho en el campo vacío y elige «Amontonar las tierras por color» para juntar tus tierras según el maná que producen (las giradas aparte). Cualquier montón, de fichas o de cartas distintas, muestra «×N» y se puede volver a separar desde su menú («Sacar una», «Sacar varias…», «Separar»). El botón pequeño sobre tu mano la ordena por valor de maná, tipo, color o nombre, o déjala «Como las arrastre» y arrastra una carta dentro de la mano para colocarla. Con varios jugadores, «Disposición de los tableros» en la barra también fija el orden de los tableros. En «Dados y monedas» puedes lanzar varias monedas a la vez (Yusri, Fortune's Flame) y ver cuántos lanzamientos ganaste y perdiste; el diálogo de fichas tiene botones para agrandar las fichas y, en el ordenador, para ampliarlo.

**Controlar el turno de otro jugador.** Para Mindslaver o Emrakul, the Promised End, haz clic derecho en la vida de ese jugador y elige «Controlar su turno» › «Su próximo turno (Mindslaver, Emrakul)». Cuando llegue su turno, ves su mano y lo juegas en su tablero (en línea, la pastilla de la barra te lleva allí), incluido pasar su turno; en línea, él solo puede escribir en el chat o terminar el control. La pastilla violeta de la barra muestra quién controla el turno de quién y lo termina.

Casi todo tiene su tecla: T gira, G al cementerio, H a la mano, E al exilio, C contador; sobre la biblioteca D roba y del 1 al 9 roba esas cartas; Ctrl+Z deshace, Ctrl+Enter pasa el turno. Pulsa **?** para ver la lista entera.

**El registro y el chat.** El panel lateral (botón de la barra) tiene tres pestañas: Registro, Notas y Chat. **Notas**: tus recordatorios (el maná de un tesoro sacrificado, un efecto hasta el final del turno), públicos o privados, fijos o que se borran al pasar el turno. Una nota también puede colgar de una carta del campo: clic derecho en la carta («Añadir nota…»; «Soltar mis notas» suelta las tuyas), o clic derecho en el campo vacío («Añadir nota…») para una nota suelta, que sale como un pósit arriba a la izquierda; púlsala y luego una carta para atarla a ella. Una nota atada se suelta sola si la carta sale del campo. **Registro**: una línea por cada cosa que pasó, con un icono según el tipo y la hora; las líneas de pasar turno dicen cuánto duró el turno; pasa el ratón por el nombre de una carta para verla en grande; en las últimas jugadas, «A la pila» manda por la pila una carta que fue directa al campo; y en solitario cada línea tiene «Deshacer hasta aquí». **Chat**: mensajes de hasta 500 caracteres y avisos rápidos de un clic (Espera, Respondo, OK, Paso, Tu turno, Pienso: Alt+1…6); Enter abre el chat. Ctrl+Mayús+1…4 ponen una señal de prioridad junto a tu nombre (sin respuesta, espera, pensando, ausente); elegir la misma otra vez la quita. Los mensajes de los demás salen también como un bocadillo unos segundos. Puedes silenciar a un jugador **solo para ti**. Los espectadores pueden leer, no escribir.

**El final de una partida, tu historial y las repeticiones.** Al acabar la partida, un resumen enseña quién ganó y cómo, el puesto de cada jugador (la ronda en que cayó y quién lo eliminó), las rondas y la duración; desde ahí puedes mirar la mesa (también con Escape; «Ver el resultado» vuelve a abrir el resumen), **ver la repetición**, jugar otra partida o salir. La repetición va a cualquier momento de la partida: deslizador, turno anterior y siguiente, reproducir con velocidad de 0,5× a 8× y «Ver como» para verla como cualquier jugador o con todo a la vista; en ella no se puede jugar. Cada partida que terminas se guarda en la pestaña **Partidas** de las propiedades del deck (biblioteca): victorias, porcentaje, rivales, rondas, duración y fecha, con «Ver repetición» y un botón para borrarla. El botón **Historial** de la pantalla Jugar enseña todas tus partidas terminadas, de todos los decks, con el deck y la lista para jugar (las cartas que elegiste cuando el deck tiene más de las que caben) que llevó cada asiento; puedes buscar por deck, lista, jugador o nota y filtrar por resultado y formato. En una partida en red, el anfitrión y cada jugador que la siguió desde el mulligan guardan la partida entera con su repetición, bajo el deck con el que jugaron; un invitado que volvió a mitad de partida guarda solo el resumen (sin repetición); los espectadores no guardan nada. La app guarda su propia copia de las imágenes que necesita una repetición, así se siguen viendo las cartas de todos aunque se borre la caché.

**Tu partida se guarda.** Cambiar a otra pestaña deja la partida abierta; salir de la mesa pregunta si terminarla o dejarla para luego; cerrar la app la guarda. La próxima vez, la pestaña Jugar ofrece «Seguir la partida». Con una partida abierta la app no instala actualizaciones (se reiniciaría a media partida).

Ajustes › «Mesa de juego» ajusta el tamaño de las cartas, la vista grande, la calidad de las imágenes, cómo se pintan los dados y las monedas (3D con física, 3D ligero, 2D o automático; el resultado siempre es el que decidió la app y la animación solo lo enseña), el aspecto de tus dados y tu moneda (color, color de los números, acabado, una imagen propia, el metal de la moneda, con una muestra para probar) y su sonido, los sonidos de las cartas, del turno y del chat (cada uno con su interruptor), las animaciones, las sombras, un efecto 3D que se puede apagar (la carta arrastrada se levanta del tapete con su sombra y se inclina solo un poco al moverla, y tu mano se echa algo hacia atrás, con profundidad), un contador de fotogramas y un modo rendimiento (si la mesa va lenta durante dos minutos, la app lo ofrece). Véase [Mesa de juego](Mesa-de-juego).

## Ajustes

El engranaje abre un diálogo (`src/features/settings/settings-dialog.tsx`, `SettingsDialog`) con nueve tarjetas, de arriba abajo:

| Sección | Componente | Qué hace |
|---|---|---|
| Idioma | `SettingsDialog` | Un desplegable con los 15 idiomas de la interfaz, cada uno con su bandera y su nombre propio (`LanguagePicker`). Se recuerda en la clave de almacenamiento del navegador `tapete.lang` (`language-provider.tsx`). Por defecto, inglés. Solo cambia la interfaz, no el idioma de las impresiones ni el de las cartas diseñadas. |
| Actualizaciones | `settings/updates.tsx` (`Updates`) | «Buscar ahora»; un interruptor para buscar y descargar versiones nuevas automáticamente (activado de fábrica; preferencia `autoUpdate` de `ui-store`); muestra notas, progreso y «Reiniciar y actualizar». En una copia que no viene de un instalador (por ejemplo `pnpm tauri dev`) dice que las actualizaciones solo están disponibles en la app instalada. Véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas). |
| Bandeja del sistema (escritorio) | `settings/tray.tsx` (`TraySettings`) | Si al cerrar la ventana Tapete sigue abierto en la bandeja del sistema (activado de fábrica). El menú del icono lo abre donde estaba o en una de sus pestañas, y «Salir de Tapete» lo cierra del todo. Véase [Ajustes y shell](Ajustes-y-shell). |
| Nombres en otros idiomas | `settings/language-names.tsx` (`LanguageNames`) | Descarga (el tamaño se muestra en el botón) un índice de nombres de cartas en todos los idiomas, derivado de MTGJSON, a una base de datos SQLite local, para que los nombres en otros idiomas se resuelvan sin conexión. Se puede actualizar o quitar. |
| Apariencia | `settings/appearance.tsx` (`Appearance`) | Claro/oscuro/sistema; tamaño de la interfaz; scroll suave; estilo de superficie (Plano, Zeus relieve 3D, Hera cristal flotante) con filigrana opcional; fondo (liso o degradado) para el estilo Plano; material de las tarjetas (sólido, cristal, mate con grano); efectos (desenfoque, grano, intensidad de la sombra, si se incluyen los paneles laterales); tema de color (más de cuarenta incluidos). |
| Mesa de juego | `settings/table.tsx` (`TableSettings`) | Jugar: ofrecer lo que da una carta al entrar, ver la vida del fantasma, mantener pulsado para abrir el menú de la carta. Tablero: tamaño de las cartas del campo, tamaño de la vista grande, panel de estado, efecto 3D y cuánto se nota (cuatro niveles). Rendimiento: calidad de las imágenes, dados y monedas, reducir animaciones, sombras, contador de fotogramas, «Modo rendimiento». Véase [Mesa de juego](Mesa-de-juego). |
| Packs de marcos | `settings/frame-packs.tsx` (`FramePackSettings`) | Los packs de marcos descargables (los «Original» y los del repositorio de packs, como Balatro), cada uno con su botón de descarga, y el contenido extra de los ya bajados. Es su sitio fijo en cualquier formato. Véase [Packs de marcos](Packs-de-marcos). |
| Almacenamiento | `settings/storage.tsx` (`StorageSettings`) | Lo que ocupa la caché de miniaturas, con «Limpiar caché de miniaturas» (se vuelven a generar al verlas; las imágenes de los mazos no se tocan), y «Liberar espacio» (imágenes que ya no usa ningún mazo). |
| Acerca de | `settings/about.tsx` (`AboutSettings`) | «Apoyar Tapete» abre en el navegador una página de la web de Tapete con las formas de ayudar. Tapete es gratis y va a seguir así: ayudar no desbloquea nada. |

**«Más temas…»** en Apariencia abre `settings/tweakcn-themes.tsx`, con la galería de la comunidad de tweakcn dentro: abre ahí un tema, pulsa su botón de compartir y pega en cualquier parte del diálogo (Ctrl+V), o pega en el campo cualquier enlace o id de un tema de tweakcn, y Rust (`src-tauri/src/themes.rs`) lo descarga, lo convierte a CSS y descarga sus Google Fonts a la carpeta de datos de la app. Los temas instalados se añaden a la lista de temas al arrancar. Véase [Temas y skins](Temas-y-skins).

![Ajustes](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/settings.jpg)

Las mismas dos acciones están también en el panel de la lista (limpiar la caché) y en la biblioteca (liberar espacio): vaciar la caché nunca hace perder las imágenes de los mazos (véase [Almacenamiento y blobs](Almacenamiento-y-blobs)).

## En el móvil o la tableta

Tapete también funciona en móviles y tabletas Android. Es la misma app con los mismos mazos, reorganizada para una pantalla táctil; todo lo de esta guía vale, con los gestos de abajo en lugar del ratón. La referencia con los porqués es [Móvil](Móvil).

![Hojas en un móvil](https://raw.githubusercontent.com/PoolFlamingo/tapete/main/docs/screenshots/mobile/sheets.jpg)

### Instalar

1. En el teléfono, abre la página de *Releases* del repositorio en el navegador y descarga el `.apk` de la última versión.
2. Abre el fichero descargado. Android te pedirá permitir la instalación de apps desde esa fuente (tu navegador o el gestor de ficheros): permítela una vez. Si pregunta también por un análisis de seguridad, puedes continuar.
3. Abre Tapete. Las actualizaciones llegan después dentro de la app: **Ajustes > Actualizaciones** (o el botón de actualizar) baja la versión nueva e **Instalar** se la entrega a Android, que te pide confirmar y vuelve a abrir la app.

La app no está en Google Play. Solo el `.apk` oficial se instala encima de una copia existente, y desinstalar la app borra su biblioteca, así que exporta antes tus mazos como ficheros `.tapdeck` si quieres una copia.

### Cómo cambian las pantallas

- **Móvil.** Las cinco pantallas son pestañas abajo (Jugar, Biblioteca, Deck, Diseñar, Buscar) con **Más** para Ajustes, el tutorial y las actualizaciones. En Deck, tres pestañas: **Lista**, **Hojas** y **Exportar**. Los diálogos ocupan toda la pantalla. En Android la app va siempre a pantalla completa (las barras del sistema están escondidas; desliza desde el borde para verlas un momento), todas las pantallas tienen la misma barra de arriba con su acción principal y un botón **...** para lo demás, y los menús suben desde abajo como hojas con un botón de cerrar arriba a la derecha.
- **Tableta.** Deck enseña la lista y las hojas una al lado de la otra, y **Exportar** se abre con un botón de la barra de arriba. La lista de cartas de Diseñar se abre con un botón.
- **Diseñar en el móvil** tiene las mismas seis pestañas y opciones que en el ordenador. De pie, la carta va arriba y el formulario debajo; de lado, la carta ocupa todo el alto y el formulario queda a su derecha. Renumerar, diseñar todo el deck, exportar imágenes, las colecciones y las letras y packs están en el menú «⋯» de la carta.
- **Jugar en el móvil** enseña un tablero a la vez, con una barra para cambiar de jugador, una **Mano** a pantalla completa y una pantalla de vida. Gira el teléfono para jugar; la partida sigue abierta si te vas a otra app. En **Jugar**, los decks ocupan la pantalla y un panel con el nombre, el formato y la lista para jugar queda abajo (a la derecha si el teléfono está de lado); la vida, el mulligan y las demás opciones están en el botón **Opciones**. Tocar una carta de la mesa la enseña entera y en grande, con el botón de cerrar a su lado.

### Gestos

| En lugar de... | En la pantalla táctil |
|---|---|
| Clic derecho | **Mantener pulsado** (medio segundo, más o menos) |
| Pasar el ratón para ver una pista | Una **i** pequeña junto a la explicación; mantén pulsado un botón de icono para ver su nombre |
| Pasar el ratón por una carta para leerla en la mesa | **Tocarla** |
| Ctrl+clic para elegir varios | Mantén pulsado un mazo en la Biblioteca para empezar a elegir y **toca** más |
| Arrastrar una carta en las hojas | Arrástrala por su **asa** (sale en la carta seleccionada); un **toque** en la carta seleccionada abre su menú |
| Ctrl+rueda para hacer zoom en las hojas | **Pellizcar** con dos dedos |
| Arrastrar la ilustración en Diseñar | Arrástrala con un dedo; **pellizca** para agrandarla o encogerla |
| Zoom en la mesa | **Dos dedos** sobre el campo de batalla |
| Atajos de teclado | Los botones y los menús; los atajos que salen en los menús se ocultan |

La primera vez que salen hojas, el zoom ajusta una hoja al ancho de la pantalla. El botón o gesto **atrás** cierra lo que esté abierto (diálogo, menú, hoja), luego vuelve una pantalla y, al final, pide pulsarlo otra vez para salir. La app guarda tu deck y la carta que diseñas cuando te vas de ella, así que no se pierde nada si Android la cierra en segundo plano.

### Ficheros y compartir

- Importar y exportar usan el selector de ficheros de Android. Un PDF partido en varios ficheros, o las imágenes PNG, salen en un solo **ZIP**.
- Tras exportar, **Compartir** manda el fichero a otra app (un visor de PDF, mensajes, un servicio de impresión). **Abrir con** un `.tapdeck` desde tu app de ficheros lo importa, preguntando antes cómo.
- Para pasar un deck a otro aparato, usa **Enviar / Recibir** en la Biblioteca o **Compartir…** en el menú de un deck: véase [Pasar decks](Pasar-decks).
- No se puede pegar una imagen del portapapeles ni soltar ficheros sobre la app; usa «Subir cartas».
- Los PDF grandes necesitan memoria: la app avisa antes de un PDF que quizá no quepa. Bajar la calidad a JPEG 90 ayuda.

## Dónde viven tus datos

La app usa las carpetas por aplicación estándar del sistema operativo para el identificador `com.estigio.proxybuilder` (`identifier` de `tauri.conf.json`):

| Carpeta | Contenido | ¿Se puede borrar? |
|---|---|---|
| Carpeta de datos de la app | `library.db` (SQLite: mazos, etiquetas, presets, ajustes), `blobs/` (imágenes de los mazos por SHA-256), letras (también las de japonés, coreano y chino que se bajan), packs, temas instalados, modelos de OCR, `games/current.json.gz` (la partida en curso), `games/images/` (las imágenes que necesitan las repeticiones de tus partidas terminadas) | No: los mazos dependen de `blobs/` |
| Carpeta de caché de la app | `renders/` (miniaturas y derivados), `mesa/` (las imágenes de las cartas de la mesa de juego), catálogo de nombres de Scryfall | Sí: se reconstruye |
| Carpeta de registros de la app | `tapete.log` (se registra cada petición de red, lo que permite comprobar que un mazo guardado no descarga nada) | Sí |

Al actualizar desde la 4.1 se renombran las carpetas y los ficheros de datos de la app que tenían nombres en español (como la partida en curso y las imágenes de las repeticiones) y se guarda una copia de la base de datos de antes, `library.db.before-v13`; las carpetas de caché conservan su nombre. Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

Los mazos son locales y privados. Para llevar un mazo de un ordenador a otro: exporta el `.tapdeck` desde la biblioteca o desde el menú de exportación e impórtalo en la otra máquina, o pásalo directamente con **Enviar / Recibir** ([Pasar decks](Pasar-decks)). Véase [Almacenamiento y blobs](Almacenamiento-y-blobs).

## Atajos de teclado y ratón

Sacados del código (`features/preview/preview-pane.tsx`, `features/shell/use-initial-deck.ts`, `features/library/library-screen.tsx`, `features/design/design-screen.tsx`, `features/tutorial/tutorial.tsx`, `features/table/shortcuts.ts`):

| Dónde | Teclas |
|---|---|
| Hojas del mazo | Ctrl+Z deshacer, Ctrl+Mayús+Z rehacer, Ctrl+A seleccionar todo, Ctrl+D duplicar la selección, Supr eliminar la selección, Escape limpiar la selección, Ctrl+rueda zoom |
| Biblioteca | Ctrl+F enfocar la búsqueda, Ctrl+A seleccionar todo, Supr borrar la selección, Escape limpiar la búsqueda o la selección |
| Pestaña Diseñar | Alt+flecha izquierda/derecha para moverse entre cartas |
| Pestaña Jugar | Con una carta bajo el ratón (o la selección): T girar, R transformar, F boca abajo, C contador, +/− +1/+1, X fuerza y resistencia, G cementerio, H mano, E exilio (Mayús+E boca abajo), S barajar en la biblioteca, B abajo de la biblioteca, I inspeccionar, P resaltar, A adjuntar, D atacar/objetivo. Sobre la biblioteca: D robar, 1–9 robar esas cartas, S escrutar, U vigilar, M moler, V ver, T buscar, L buscar una tierra, H barajar. En toda la mesa: U enderezar todo, Ctrl+Z / Ctrl+Y deshacer/rehacer, Ctrl+Enter pasar el turno, Ctrl+A elegir todo el campo, Escape soltar la selección, ? la lista |
| Tutorial abierto | Flechas izquierda/derecha (e Intro) para pasar de paso, Escape lo cierra; esas teclas no llegan a la pantalla de debajo |
| Cualquier pantalla (escritorio) | F11 entra o sale de pantalla completa. A pantalla completa, la barra de arriba enseña minimizar, salir de pantalla completa y cerrar (cerrar deja la app en la bandeja del sistema o, con ese ajuste apagado, pregunta antes si se perdería algo) |
| Nombre del mazo | Intro confirma, Escape revierte |

En macOS la tecla Comando hace de Ctrl (el código comprueba `metaKey`). El texto de la interfaz no se puede seleccionar, salvo en los campos de entrada y en los cuadros de copiar.

## Solución de problemas

- **Windows 11 bloquea Tapete y no da ningún botón para abrirla**: es el Control inteligente de aplicaciones, no la pantalla azul de SmartScreen. Bloquea los programas sin firma que Microsoft todavía no conoce, también si ya están instalados; no quiere decir que haya encontrado un virus. Windows no permite una excepción para un solo programa. La única forma de abrir Tapete ahí es desactivarlo en Seguridad de Windows › Control de aplicaciones y navegador › Control inteligente de aplicaciones, y eso quita esa protección a todos los programas. Con Windows al día se puede volver a activar, pero entonces vuelve a bloquear Tapete.
- **Una carta dice «no encontrada»**: comprueba el nombre; prueba la búsqueda de cartas («Añadir carta») o un ajuste de idioma distinto. La casilla conserva un aviso hasta que se arregla.
- **Scryfall va en el navegador pero no en la app**: el error dice ahora el porqué. «No se ha podido conectar con el servidor…» es que la app no llegó (cortafuegos, antivirus o un proxy; se usa el proxy del sistema de Windows y macOS). «El servidor ha rechazado la petición (error 403)…» es que el Cloudflare de Scryfall rechazó esa red: suele ser una VPN, un proxy o una conexión bloqueada o marcada; prueba con otra red. Las líneas `network:` de `tapete.log` (en Windows, `%LOCALAPPDATA%\com.estigio.proxybuilder\logs\`) llevan el detalle entero.
- **En Android, «Instalar» abre una pantalla de ajustes**: Android necesita que permitas a Tapete instalar apps; permítelo, vuelve y toca **Instalar** otra vez.
- **La actualización dice que no es compatible**: estás ejecutando una compilación que no viene de un instalador (compilación de desarrollo) o un binario suelto.
- **La actualización pide contraseña en Linux**: es lo esperado con `.deb`/`.rpm` (se instalan con `pkexec`).
- **He cerrado la ventana y Tapete sigue abierto**: está en la bandeja del sistema. «Salir de Tapete» en el menú del icono lo cierra del todo; para que lo haga la ventana, apaga Ajustes > «Bandeja del sistema».
- **Al salir aparece «¿Cerrar Tapete?»**: se perdería o interrumpiría algo (un trabajo en marcha, una actualización bajando, cambios sin guardar en la carta o en una ventana). Lee la lista: cancela para volver y terminar o guardar, o «Cerrar igualmente».
- **«Hay un trabajo en marcha»**: instalar una actualización o liberar espacio se rechaza mientras corre un trabajo largo (exportar, resolver, OCR) o, en el caso de liberar espacio, mientras hay una partida abierta; espera o cancélalo. Con una partida abierta en la mesa la actualización dice «Hay una partida abierta: termínala o sal de la mesa para actualizar.»: termina la partida o sal de la mesa (dejándola para luego) e instala.
- **Animaciones de los diálogos invisibles en una VM o en una pantalla sin GPU**: ejecuta con `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1` (véase [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)).
- **Fichero de registro**: `tapete.log` en la carpeta de registros de la app lista lo que hizo la app y cada petición que realizó.

## Véase también

- [Documentación](Documentación), [Glosario](Glosario), [Tutoriales](Tutoriales)
- [Arquitectura](Arquitectura), [Arquitectura del frontend](Arquitectura-del-frontend)
- [Panel de la lista del mazo](Panel-de-la-lista-del-mazo), [Exportación](Exportación), [Estadísticas](Estadísticas), [Biblioteca de mazos](Biblioteca-de-mazos)
- [Visión general del diseñador](Visión-general-del-diseñador), [Packs de marcos](Packs-de-marcos)
- [Mesa de juego](Mesa-de-juego), [Motor de la mesa](Motor-de-la-mesa), [Móvil](Móvil), [Pasar decks](Pasar-decks)
- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas), [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)
