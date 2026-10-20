# Wiki de Proxy Builder

[English](Home) · **Español**

Proxy Builder es una aplicación de escritorio (Tauri 2 + Rust + React/TypeScript) para montar decks proxy de *Magic: The Gathering* y exportarlos a un PDF listo para imprimir. Este wiki es la referencia para entender, ampliar, depurar y rehacer la app. La presentación para usuarios es el `README.md` del repositorio.

Cada página describe el código tal como está ahora, con rutas y símbolos reales, e intenta explicar **por qué** las cosas están hechas así. Lo que no se ha comprobado en el código va marcado como **Deducido:**.

## Por dónde empezar

| Si quieres… | Lee |
|---|---|
| Usar la app | [Guía de usuario](ES-User-Guide) |
| Compilarla y ejecutarla | [Preparación del entorno de desarrollo](ES-Development-Setup) |
| Entender todo el sistema en diez minutos | [Arquitectura](ES-Architecture) |
| Conocer las reglas que debe cumplir todo cambio | [Convenciones](ES-Conventions) |
| Buscar un término | [Glosario](ES-Glossary) |
| Saber qué hace cada fichero | [Índice de ficheros](ES-File-Index) |

## Páginas por área

### Proyecto y proceso
- [Preparación del entorno de desarrollo](ES-Development-Setup): requisitos, política de pnpm, comandos, bindings, hooks.
- [Tests y CI](ES-Testing-and-CI): vitest, tests de cargo, tests dorados, cada puerta `pnpm check*`, los workflows del CI.
- [Versiones y actualizaciones automáticas](ES-Releases-and-Auto-Updates): el script de release, el modelo de firma, el actualizador de la app.
- [Convenciones](ES-Conventions): reglas de arquitectura, diseño, i18n y código, con su razón.

### Arquitectura y aplicación Rust
- [Arquitectura](ES-Architecture): capas, límites de proceso, ubicación de los datos, diagramas.
- [IPC y manejo de errores](ES-IPC-and-Error-Handling): todos los comandos, `AppError`, bindings, trabajos largos y eventos.
- [Capa de aplicación Rust](ES-Rust-App-Layer): arranque, `AppState`, el protocolo `pbimg://`, miniaturas, configuración de Tauri.

### Datos
- [Modelo del mazo](ES-Deck-Model): `Deck`, `DeckCard`, orígenes, marcas, ajustes de impresión.
- [Almacenamiento y blobs](ES-Storage-and-Blobs): esquema SQLite y migraciones, almacén de blobs, caché, carpetas de datos.
- [Formato del paquete de mazo](ES-Deck-Package-Format): el fichero `.pbdeck`.
- [Biblioteca de mazos](ES-Deck-Library): etiquetas, favoritos, notas, portadas y detalles sin conexión.

### Conseguir cartas
- [Parseo de la lista del mazo](ES-Decklist-Parsing): formatos aceptados, el parser, el exportador de listas, importación de Archidekt.
- [Integración con Scryfall](ES-Scryfall-Integration): cliente, resolución, idiomas, búsqueda, detección de fichas.
- [Fuentes externas](ES-External-Sources): las fuentes permitidas que no son Scryfall (Cockatrice, magicthegathering.io, MTGJSON).
- [Identificación de cartas y OCR](ES-Card-Identification-and-OCR): vincular imágenes propias con la carta real, OCR, vinculación en bloque.

### Maquetación, imagen y PDF
- [Motor de maquetación](ES-Layout-Engine): `PagePlan`, la geometría única de pantalla y papel.
- [Imagen y PDF](ES-Imaging-and-PDF): encuadre, sangrado, esquinas, el escritor de PDF.
- [Exportación](ES-Export): el trabajo de exportación, presets, exportación de la lista.
- [Vista previa en vivo](ES-Live-Preview): las hojas, las casillas, arrastrar y soltar, desmontaje de imágenes.
- [Estadísticas](ES-Statistics): estadísticas del deck, precios, probabilidades.

### Diseñador de cartas
- [Visión general del diseñador](ES-Designer-Overview): conceptos y encaje en la app.
- [Motor del diseñador](ES-Designer-Engine): el motor de pintado (`proxy-core::diseno`).
- [Composición del diseñador](ES-Designer-Composition): cartas de varias caras, layouts, habilidades, cuerpos.
- [Packs de marcos](ES-Frame-Packs): el formato de pack, packs integrado, Original y descargables, letras libres.
- [Capa de aplicación del diseñador](ES-Designer-App-Layer): la parte de Tauri.
- [Interfaz del diseñador](ES-Designer-UI): la vista «Diseñar».
- [Diálogo Editar carta](ES-Card-Editor-Dialog): «Editar carta».

### Frontend
- [Arquitectura del frontend](ES-Frontend-Architecture): estructura, componentes compartidos, configuración de compilación.
- [Stores de estado](ES-State-Stores): los stores de zustand y su flujo de datos.
- [Internacionalización](ES-Internationalization): `t()`, diccionarios, los tres tipos de idioma.
- [Temas y skins](ES-Themes-and-Skins): temas, skins, materiales, temas de tweakcn.
- [Ajustes y shell](ES-Settings-and-Shell): el shell de la app y el diálogo de ajustes.
- [Panel de la lista del mazo](ES-Decklist-Panel), [Añadir carta y variantes](ES-Add-Card-and-Variants), [Explorador de sets](ES-Set-Browser): los paneles y diálogos para conseguir cartas.

## Idiomas del wiki

El inglés es el idioma de referencia. Cada página tiene su versión en español, con el mismo nombre precedido de `ES-`, y una barra con el enlace al otro idioma justo bajo el título. GitHub no tiene selector de idioma para los wikis, así que el cambio se hace con esa barra y con el enlace de la barra lateral.

## Mantener el wiki al día

El wiki forma parte de lo que significa «terminado»: cualquier cambio que añada, modifique o quite una función, comando, ajuste, formato, migración, regla de arquitectura o paso de la release actualiza las páginas afectadas **en todos los idiomas** en el mismo trabajo. Convenciones:

- Ficheros planos `Nombre-Pagina.md`; enlaces `[Texto](Nombre-Pagina)` sin `.md`; la versión en español lleva el prefijo `ES-`.
- Cada página empieza con un resumen de una a tres frases y acaba con una lista «Véase también».
- Rutas y símbolos entre comillas invertidas, comprobados contra el código; lo dudoso va marcado como **Deducido:** (en inglés, **Inferred:**).
- Mermaid para los diagramas. Sin secretos, sin rutas absolutas locales, sin fechas ni nombres de persona.
- Las páginas nuevas se enlazan desde Home, desde `ES-Home` y desde la barra lateral.
