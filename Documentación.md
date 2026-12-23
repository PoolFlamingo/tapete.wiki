# Wiki de Tapete

[English](Documentation) · **Español**

Tapete (se llamó Proxy Builder hasta la 4.0.0; véase [Cambio de nombre a Tapete](Cambio-de-nombre-a-Tapete)) es una aplicación de escritorio y Android (Tauri 2 + Rust + React/TypeScript) para preparar, probar y jugar decks de *Magic: The Gathering*: biblioteca, estadísticas, mesa de juego, amigos, editor de cartas y PDF listo para imprimir. Este wiki es la referencia para entender, ampliar, depurar y rehacer la app. La presentación para usuarios es el `README.md` del repositorio.

Cada página describe el código tal como está ahora, con rutas y símbolos reales, e intenta explicar **por qué** las cosas están hechas así. Lo que no se ha comprobado en el código va marcado como **Deducido:**.

## Por dónde empezar

| Si quieres… | Lee |
|---|---|
| Usar la app | [Guía de usuario](Guía-de-usuario) |
| Usarla en un móvil o una tableta | [Móvil](Móvil) |
| Pasar decks a otro equipo | [Pasar decks](Pasar-decks) |
| Compilarla y ejecutarla | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |
| Entender todo el sistema en diez minutos | [Arquitectura](Arquitectura) |
| Conocer las reglas que debe cumplir todo cambio | [Convenciones](Convenciones) |
| Buscar un término | [Glosario](Glosario) |
| Saber qué hace cada fichero | [Índice de ficheros](Índice-de-ficheros) |

## Páginas por área

### Proyecto y proceso
- [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo): requisitos, política de pnpm, comandos, bindings, hooks.
- [Tests y CI](Tests-y-CI): vitest, tests de cargo, tests dorados, cada puerta `pnpm check*`, los workflows del CI.
- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas): el script de release, el modelo de firma (con la clave de Android), el APK de Android, el actualizador de la app.
- [Cambio de nombre a Tapete](Cambio-de-nombre-a-Tapete): qué tocó el paso de Proxy Builder a Tapete, qué se queda como estaba y por qué.
- [Licencia](Licencia): GPL-3.0-or-later, dónde se declara, qué no cubre y qué licencias de dependencias son compatibles.
- [Convenciones](Convenciones): reglas de arquitectura, diseño, i18n y código, con su razón.

### Arquitectura y aplicación Rust
- [Arquitectura](Arquitectura): capas, límites de proceso, ubicación de los datos, diagramas.
- [IPC y manejo de errores](IPC-y-manejo-de-errores): todos los comandos, `AppError`, bindings, trabajos largos y eventos.
- [Capa de aplicación Rust](Capa-de-aplicación-Rust): arranque, `AppState`, el protocolo `tapimg://`, miniaturas, configuración de Tauri y la capa de Android (`tls.rs`, `lifecycle.rs`, el plugin de Kotlin).

### Datos
- [Modelo del mazo](Modelo-del-mazo): `Deck`, `DeckCard`, orígenes, marcas, ajustes de impresión.
- [Almacenamiento y blobs](Almacenamiento-y-blobs): esquema SQLite y migraciones, almacén de blobs, caché, carpetas de datos.
- [Formato del paquete de mazo](Formato-del-paquete-de-mazo): el fichero `.tapdeck`.
- [Biblioteca de mazos](Biblioteca-de-mazos): etiquetas, favoritos, notas, portadas y detalles sin conexión.
- [Cartas experimentales](Cartas-experimentales): cartas que aún no han salido, escritas a mano, pegadas o leídas de una foto.

### Conseguir cartas
- [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo): formatos aceptados, el parser, el exportador de listas, importación de Archidekt.
- [Integración con Scryfall](Integración-con-Scryfall): cliente, resolución, idiomas, búsqueda, detección de fichas.
- [Fuentes externas](Fuentes-externas): las fuentes permitidas que no son Scryfall (Cockatrice, magicthegathering.io, MTGJSON).
- [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR): vincular imágenes propias con la carta real, OCR, vinculación en bloque.
- [Identificar por foto](Identificar-por-foto): reconocer cartas reales y su impresión por una foto o, en Android, con el escáner en vivo de la cámara.

### Maquetación, imagen y PDF
- [Motor de maquetación](Motor-de-maquetación): `PagePlan`, la geometría única de pantalla y papel.
- [Imagen y PDF](Imagen-y-PDF): encuadre, sangrado, esquinas, el escritor de PDF.
- [Exportación](Exportación): el trabajo de exportación, presets, exportación de la lista.
- [El sello de las cartas](El-sello-de-las-cartas): el sello «Tapete · No a la venta» en toda carta impresa o exportada, por qué no se puede apagar, dónde va, idiomas y letras.
- [Vista previa en vivo](Vista-previa-en-vivo): las hojas, las casillas, arrastrar y soltar, desmontaje de imágenes.
- [Estadísticas](Estadísticas): estadísticas del deck, precios, probabilidades.
- [Bracket y combos de Commander](Bracket-y-combos-de-Commander): el bracket de un mazo, sus combos, qué quitar, la nota de potencia y en qué turno gana.

### Diseñador de cartas
- [Visión general del diseñador](Visión-general-del-diseñador): conceptos y encaje en la app.
- [Motor del diseñador](Motor-del-diseñador): el motor de pintado (`tapete-core::design`).
- [Composición del diseñador](Composición-del-diseñador): cartas de varias caras, layouts, habilidades, cuerpos.
- [Packs de marcos](Packs-de-marcos): el formato de pack, packs integrado, Original y descargables, letras libres.
- [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador): la parte de Tauri.
- [Interfaz del diseñador](Interfaz-del-diseñador): la vista «Diseñar».
- [Diálogo Editar carta](Diálogo-Editar-carta): «Editar carta».

### Mesa de juego
- [Motor de la mesa](Motor-de-la-mesa): el motor puro de la mesa de juego (`crates/table_engine`): modelo, acciones, azar, visibilidad, deshacer y repetición, equipos, orden de turnos, muertes, encuentros al mejor de y el resumen de una partida.
- [Mesa de juego](Mesa-de-juego): la pestaña «Jugar»: la sesión alrededor del motor, la preparación de imágenes, guardar y seguir, el tapete, el tablero, varios jugadores (partida local, disposiciones, equipos, formatos, muertes), el arrastre, los menús, los atajos, el registro y el chat, el resumen del final, el historial y la repetición, los sonidos y los ajustes.
- [Juego en línea](Juego-en-línea): las partidas en red: P2P con iroh con un host e invitados, el código directo y sus enlaces, el traspaso del anfitrión sin servidor, las imágenes por la red, ausentes y expulsiones, los relés.
- [Amigos y mensajes](Amigos-y-mensajes): amigos, mensajes cifrados de extremo a extremo e invitaciones a partidas por el servidor de Tapete: consentimiento, peticiones firmadas, la clave de cifrado, el número de seguridad, el bucle de sincronización, los enlaces y el QR.

### Móvil y pasar decks
- [Móvil](Móvil): los diseños de móvil y tableta, las reglas táctiles, el botón «atrás», el ciclo de vida, ficheros y compartir en Android, el TLS, los límites y lo que no se ha probado.
- [Pasar decks](Pasar-decks): enviar y recibir decks entre equipos: equipos cerca, el código y el QR, la oferta, con o sin proxies, reemplazar un deck que ya existe.

### Frontend
- [Arquitectura del frontend](Arquitectura-del-frontend): estructura, componentes compartidos, configuración de compilación.
- [Stores de estado](Stores-de-estado): los stores de zustand y su flujo de datos.
- [Internacionalización](Internacionalización): `t()`, diccionarios, los tres tipos de idioma.
- [Temas y skins](Temas-y-skins): temas, skins, materiales, temas de tweakcn.
- [Iconos](Iconos): los iconos de Iconify, el paquete generado (`pnpm icons`), el selector de iconos y su cliente en Rust.
- [Ajustes y shell](Ajustes-y-shell): el shell de la app y el diálogo de ajustes.
- [Tutoriales](Tutoriales): el recorrido guiado de cada pantalla y el botón de ayuda.
- [Panel de la lista del mazo](Panel-de-la-lista-del-mazo), [Añadir carta y variantes](Añadir-carta-y-variantes), [Explorador de sets](Explorador-de-sets): los paneles y diálogos para conseguir cartas.
- [Búsqueda de cartas](Búsqueda-de-cartas): la pantalla Buscar, para consultar cualquier carta sin deck.

## Idiomas del wiki

El inglés es el idioma de referencia. Cada página tiene su versión en español, con su título en español como nombre de página (sin prefijos), y una barra con el enlace al otro idioma justo bajo el título. GitHub no tiene selector de idioma para los wikis, así que el cambio se hace con esa barra y con el enlace de la barra lateral.

## Mantener el wiki al día

El wiki forma parte de lo que significa «terminado»: cualquier cambio que añada, modifique o quite una función, comando, ajuste, formato, migración, regla de arquitectura o paso de la release actualiza las páginas afectadas **en todos los idiomas** en el mismo trabajo. Convenciones:

- Ficheros planos `Nombre-Pagina.md`; enlaces `[Texto](Nombre-Pagina)` sin `.md`; el nombre de la versión en español es su título traducido, con guiones (`Guía-de-usuario`).
- Cada página empieza con un resumen de una a tres frases y acaba con una lista «Véase también».
- Rutas y símbolos entre comillas invertidas, comprobados contra el código; lo dudoso va marcado como **Deducido:** (en inglés, **Inferred:**).
- Mermaid para los diagramas. Sin secretos, sin rutas absolutas locales, sin fechas ni nombres de persona.
- Las páginas nuevas se enlazan desde Documentation, desde Documentación y desde la barra lateral (con el enlace de cada idioma en la misma línea).
