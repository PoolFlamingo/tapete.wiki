# Índice de ficheros

[English](File-Index) · **Español**

Dónde vive cada área del repositorio y qué página de la wiki la documenta. Las listas de ficheros salen del árbol de código fuente; para el comportamiento de cada fichero sigue el enlace de la página.

## Raíz del repositorio

| Ruta | Responsabilidad | Página |
|---|---|---|
| `package.json`, `pnpm-workspace.yaml` | Scripts, dependencias, política de pnpm | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |
| `biome.json`, `knip.json`, `lint-staged.config.mjs`, `.husky/` | Lint, código muerto y hooks de commit | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo), [Tests y CI](Tests-y-CI) |
| `vite.config.ts`, `vitest.config.ts`, `tsconfig*.json` | Configuración de build y de tests | [Arquitectura del frontend](Arquitectura-del-frontend) |
| `.github/workflows/ci.yml`, `release.yml`, `auditoria.yml` | Puertas del CI, canalización de releases y auditoría semanal de dependencias | [Tests y CI](Tests-y-CI), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `scripts/` | `idiomas.mjs`, `sin-title-nativo.mjs`, `release.mjs`, `release-notas.mjs`, `emoji-noto.mjs`, `iconos.mjs` (escribe `src/lib/iconos/incluidos.ts`, `pnpm iconos`), `icono.py` (termina el icono de la app después de `pnpm tauri icon`: primer plano y fondo del icono adaptable de Android, quita `icons/ios/`), `reverso.py` (reverso genérico de carta), `android-env.sh` (el entorno de Android, para cargar con `source`), `i18n-anadir.py` (añade cadenas a los 15 diccionarios sin pisarse), `sello-letras.py` (saca con fontTools los recortes CJK de las letras del sello; se vuelve a pasar si cambia un texto del sello en `ja`/`ko`/`zhs`/`zht`), `sin-hover-solo.mjs` (`pnpm check:tactil`), `__tests__/` (`idiomas.test.mjs`, `release-notas.test.mjs`) | [Tests y CI](Tests-y-CI), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `README.md`, `README.es.md`, `docs/presentacion/` | Presentación para el usuario y capturas | [Guía de usuario](Guía-de-usuario) |
| `docs/packs-de-marcos.md` | Documento original del formato de packs | [Packs de marcos](Packs-de-marcos) |
| `LICENSE` | Texto completo de la GPL v3 (el proyecto es `GPL-3.0-or-later`) | [Licencia](Licencia) |
| `CLAUDE.md` | Instrucciones del proyecto para el asistente de IA | [Convenciones](Convenciones) |

## Rust: `src-tauri/` (crate de la aplicación)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/state.rs` | Arranque, registro de comandos, `AppState` | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/error.rs`, `src-tauri/src/jobs.rs`, `src-tauri/src/registro.rs` | `AppError`, trabajos largos, registro | [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/protocol.rs`, `src-tauri/src/render.rs` | Protocolo `pbimg://`, miniaturas y caché de renderizado | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Vista previa en vivo](Vista-previa-en-vivo) |
| `src-tauri/src/commands/` (`buscar`, `cards`, `carpetas`, `decklist`, `diseno`, `export`, `fichero`, `fuentes`, `iconos`, `identify`, `layout`, `library`, `mesa`, `pasar`, `sistema`, `stats`, `temas`, `actualizar`) | Comandos de Tauri por área | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `src-tauri/src/store/` (`db`, `decks`, `blobs`, `colecciones`, `etiquetas`, `listas`, `partidas`, `linaje`, `amigos`, `presets`, `settings`, `migrations/0001…0010`) | Persistencia SQLite y almacén de blobs | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| `src-tauri/src/package.rs` | Importación/exportación de `.pbdeck` (con las listas para jugar) | [Formato del paquete de mazo](Formato-del-paquete-de-mazo) |
| `src-tauri/src/optimizar.rs` | Optimizar las imágenes de los decks en el propio equipo (y el diálogo `src/features/library/liberar-dialog.tsx`) | [Almacenamiento y blobs](Almacenamiento-y-blobs) |
| `src-tauri/src/biblioteca.rs` | Detalles de los mazos sin conexión para la biblioteca | [Biblioteca de mazos](Biblioteca-de-mazos) |
| `src-tauri/src/scryfall/` (`client`, `rate`, `cache`, `models`, `resolve`, `busquedas`, `fichas`, `fichas_auto`, `nombres`) | Cliente de Scryfall y resolución | [Integración con Scryfall](Integración-con-Scryfall) |
| `src-tauri/src/archidekt.rs` | Importación de mazos de Archidekt | [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo) |
| `src-tauri/src/fuentes/` (`mod`, `cockatrice`, `mtgio`, `mtgjson`) | Fuentes externas con lista de permitidos | [Fuentes externas](Fuentes-externas) |
| `src-tauri/src/ocr.rs`, `src-tauri/src/originales.rs`, `src-tauri/src/commands/identify.rs` | OCR e identificación del nombre original | [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR) |
| `src-tauri/src/reconocer/` (`mod`, `impresion`, `vivo`), `src-tauri/src/commands/reconocer.rs` | Identificar una carta real por una foto: el recorrido, la impresión por el pie o por la ilustración, el escáner en vivo y sus entradas JNI | [Identificar por foto](Identificar-por-foto) |
| `src-tauri/src/diseno/` (`borrador`, `recursos`, `pintar`, `vista`, `arte`, `lote`, `png`, `traduccion`, `portapapeles`, `original`, `descargables`, `letras_libres`, `idioma`, `letras_cjk`) | Lado de aplicación del diseñador (`idioma`: completar un idioma de diseño en un deck; `letras_cjk`: bajar las letras de japonés, coreano y chino) | [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador), [Packs de marcos](Packs-de-marcos) |
| `src-tauri/src/temas.rs` | Instalación de temas de tweakcn | [Temas y skins](Temas-y-skins) |
| `src-tauri/src/iconos.rs`, `src-tauri/src/commands/iconos.rs` | Cliente de Iconify del selector de iconos: catálogo, búsqueda, datos de los iconos, elegidos guardados para verlos sin red, limpieza del SVG | [Iconos](Iconos) |
| `src-tauri/src/actualizar.rs` | Actualizador dentro de la app (instaladores de escritorio y el APK de Android, feature `actualizar-local` para pruebas) | [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/src/tls.rs` | El TLS de cada plataforma; el único sitio que construye un cliente HTTP o un verificador | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/src/ciclo.rs` | Ciclo de vida de Android: guardar al pasar a segundo plano, reconectar al volver | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Móvil](Móvil) |
| `src-tauri/src/android.rs` y `src-tauri/plugins/android-extra/` (`src/lib.rs`, `src/movil.rs`, `android/` con el `AndroidExtraPlugin` de Kotlin, `permissions/`) | El contrato con el plugin propio de Android: compartir, instalar un APK, pantalla encendida y completa, bloqueo de multicast, nombre de un `content://`, ficheros abiertos desde fuera, la cámara de «Identificar por foto» (`EscanerCartas`, `Nativo`). Solo lo llama Rust | [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Móvil](Móvil) |
| `src-tauri/src/fichero.rs`, `src-tauri/src/abrir.rs`, `src-tauri/src/commands/fichero.rs` | Ficheros elegidos como ruta o `content://`, ZIP, compartir; un `.pbdeck` abierto desde otra app | [IPC y manejo de errores](IPC-y-manejo-de-errores), [Exportación](Exportación), [Móvil](Móvil) |
| `src-tauri/src/pasar/` (`mod`, `encontrar`, `recibir`, `enviar`, `imagenes`, `protocolo`, `tipos`, `pruebas`), `src-tauri/src/commands/pasar.rs`, `src-tauri/src/store/linaje.rs` y `src-tauri/crates/proxy-core/src/compartir.rs` | Pasar decks entre equipos por el nodo de iroh compartido: equipos cerca, códigos y QR, la oferta, la transferencia, el linaje de los decks y los decks «sin proxies» | [Pasar decks](Pasar-decks) |
| `src-tauri/src/enlace.rs` | Enlaces `tapete://` y `proxybuilder://` que llegan (`unirse/<código>`, `amigo/<código>`; `ESQUEMAS` los que se aceptan; deep link, instancia única) y los enlaces de la web que se comparten (`enlace_invitacion`, `enlace_amigo`) | [Juego en línea](Juego-en-línea) |
| `src-tauri/src/mesa/` (`sesion`, `preparar`, `imagenes`, `guardada`, `historial`, `repeticion`, `tapete`, `dados`, `encuentro`, `originales`, `ejemplo`) y `src-tauri/src/commands/mesa.rs` | La sesión de la mesa de juego alrededor del crate `mesa`, la preparación de decks e imágenes, la partida guardada, el historial de partidas terminadas, la repetición, el tapete, el aspecto de los dados y los comandos `mesa_*`, `partida*` y `repeticion_*` | [Mesa de juego](Mesa-de-juego) |
| `src-tauri/src/red/` (`perfil`, `identidad`, `nodo`, `protocolo`, `codigo`, `colores`, `anfitrion`, `invitado`, `mirada`, `imagenes`, `latencia`, `sucesion`, `vuelta`, `mesa`, `pruebas`, `pruebas_procesos`, `fixtures/`) y `src-tauri/src/commands/red.rs` | Juego en red: perfiles de debug, identidad, nodo de iroh, protocolo de la partida, código directo, host, invitado, espectador, imágenes por la red, comandos `red_*` | [Juego en línea](Juego-en-línea) |
| `src-tauri/src/amigos/` (`firma`, `cifrado`, `cliente`, `sincronizar`, `directo`, `avisar`, `fondo`, `pruebas_servidor`, `vectores/`), `src-tauri/src/store/amigos.rs` y `src-tauri/src/commands/amigos.rs` | Amigos y mensajes con el servidor de Tapete: peticiones firmadas, la clave de cifrado derivada, mensajes cifrados, el bucle de sincronización, avisos, comandos `amigos_*`; `vectores/` debe ser igual que la copia del servidor | [Amigos y mensajes](Amigos-y-mensajes) |
| `src-tauri/tauri.conf.json`, `src-tauri/tauri.android.conf.json`, `src-tauri/capabilities/` (`default`, `escritorio`, `movil`), `src-tauri/build.rs` | Configuración de Tauri (el fichero de Android es un parche de fusión) | [Capa de aplicación Rust](Capa-de-aplicación-Rust) |
| `src-tauri/windows/hooks.nsh` | Hooks del instalador NSIS: `NSIS_HOOK_PREINSTALL` desinstala en silencio una instalación vieja de «Proxy Builder» antes de poner Tapete | [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/icons/` (`icono.svg`, `icono-frente.svg`, los PNG/ICO/ICNS que hace `tauri icon`) | El icono de la app: fuentes SVG (icono entero y primer plano adaptable de Android) y los tamaños generados | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |
| `src-tauri/gen/android/` | El proyecto de Android (Gradle), versionado: manifiesto con los `intent-filter` de `proxybuilder://`, `tapete://` y `.pbdeck`, rutas del `FileProvider`, `app/build.gradle.kts` con la firma de release; la clave de firma y el `keystore.properties` nunca están en el repositorio | [Móvil](Móvil), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `src-tauri/assets/` (`letras-libres.json`, `packs-descargables.json`, `letras-cjk.json`, `reverso-generico.png`) | Catálogos fijados (letras libres, packs descargables, Noto Sans JP/KR/SC/TC) y el reverso genérico de carta | [Packs de marcos](Packs-de-marcos), [Capa de aplicación del diseñador](Capa-de-aplicación-del-diseñador) |

## Rust: `src-tauri/crates/proxy-core/` (motor puro)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/crates/proxy-core/src/model.rs` | Modelo del mazo y regla `cuentan` | [Modelo del mazo](Modelo-del-mazo) |
| `src-tauri/crates/proxy-core/src/paper.rs`, `src-tauri/crates/proxy-core/src/units.rs` | Tamaños de papel y conversiones de unidades | [Motor de maquetación](Motor-de-maquetación) |
| `src-tauri/crates/proxy-core/src/layout/` (`plan`, `grid`, `arrange`) | `PagePlan` | [Motor de maquetación](Motor-de-maquetación) |
| `src-tauri/crates/proxy-core/src/imaging/` (`frame`, `bleed`, `corners`, `edges`, `adjust`, `blur`, `compactar`, `decode`, `encode`, `probe`, `pipeline`, `mitades`) | Procesado de imagen | [Imagen y PDF](Imagen-y-PDF) |
| `src-tauri/crates/proxy-core/src/pdf/` (`compose`, `estimate`, `calibration`, `sello`) | Generación del PDF (`sello`: el sello de las cartas como texto vectorial y la línea del margen de la hoja) | [Imagen y PDF](Imagen-y-PDF), [Exportación](Exportación), [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/src/foto/` (`detectar`, `enderezar`, `firma`) | Una carta real en una foto: sus esquinas, enderezarla, la huella de la ilustración | [Identificar por foto](Identificar-por-foto) |
| `src-tauri/crates/proxy-core/src/sello.rs` | El sello de Tapete en las cartas: textos, letras, glifos colocados (`linea`), caja (`caja`), colocación (`SITIOS`, `colocar`, `colocaciones`), pintado (`pintar`), idioma (`idioma_de_carta`) | [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/assets/sello/` (`textos.json`, `sello-ja.ttf`, `sello-ko.ttf`, `sello-zhs.ttf`, `sello-zht.ttf`, `Noto-CJK-LICENSE.txt`) | Textos del sello en los 15 idiomas (carta y línea de la hoja) y los recortes de Noto CJK a peso 600 | [El sello de las cartas](El-sello-de-las-cartas) |
| `src-tauri/crates/proxy-core/src/decklist/` (`mod`, `exportar`) | Parser y exportador de listas | [Parseo de la lista del mazo](Parseo-de-la-lista-del-mazo) |
| `src-tauri/crates/proxy-core/src/stats/` (`mod`, `funciones`, `mana`, `prob`) | Estadísticas | [Estadísticas](Estadísticas) |
| `src-tauri/crates/proxy-core/src/diseno/` (`modelo`, `efectivo`, `pack`, `texto`, `pintar`, `render`, `componer`, `maquetacion`, `estructura`, `cuerpos`, `simbolos`, `letras`, `emoji`, `borrador`, `textos_motor`, `tipos_idiomas`) | Motor del diseñador (`textos_motor`: las palabras fijas que pinta el motor en cada idioma de diseño; `tipos_idiomas`: líneas de tipo sin red en otros idiomas) | [Motor del diseñador](Motor-del-diseñador), [Composición del diseñador](Composición-del-diseñador), [Packs de marcos](Packs-de-marcos) |
| `src-tauri/crates/proxy-core/assets/marcos/builtin/`, `src-tauri/crates/proxy-core/assets/marcos/original/imagenes.json`, `src-tauri/crates/proxy-core/assets/fuentes/` | Pack incluido, manifiesto de hashes de Original, letras incluidas (Spectral, Montserrat, Caladea y `Noto-COLRv1.ttf` con `Noto-COLRv1-LICENSE.txt` para los emoji en color) | [Packs de marcos](Packs-de-marcos), [Motor del diseñador](Motor-del-diseñador) |
| `src-tauri/crates/proxy-core/tests/` (`dorados.rs`, `layouts.rs`, `dorados/`, `comun/`, `compatibilidad/diseno-2.5.9.json`) | Tests dorados y de layouts, y el diseño guardado por la 2.5.9 para los tests de compatibilidad | [Tests y CI](Tests-y-CI), [Motor del diseñador](Motor-del-diseñador) |
| `src-tauri/crates/proxy-core/examples/icono.rs` | Pinta `icono.svg` e `icono-frente.svg` a PNG de 1024 px con `resvg` para `pnpm tauri icon` | [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo) |

## Rust: `src-tauri/crates/mesa/` (motor de la mesa de juego)

| Ruta | Responsabilidad | Página |
|---|---|---|
| `src-tauri/crates/mesa/src/modelo.rs`, `formato.rs`, `ids.rs`, `error.rs` | El modelo de la partida (`Partida`, `Carta`, zonas, jugadores), formatos y opciones, ids, `Rechazo` | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/preparar.rs` | Secciones del deck para la mesa y el reparto (`secciones_de_mesa`, `candidatas_de_lista`, `iniciar`) | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/lista.rs` | Listas para jugar: `ListaDeJuego`, `CartaDeLista`, `AvisoLista`, `Construccion`, `comprobar` | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego) |
| `src-tauri/crates/mesa/src/accion.rs` | El catálogo de acciones (`Accion`, `Cambio`, `Evento`, `VERSION_CATALOGO`) | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/azar.rs` | Azar xoshiro256** | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/resolver.rs`, `aplicar.rs` | Permisos y azar; aplicar eventos | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/visibilidad.rs`, `vista.rs` | Quién ve qué; vistas y parches para la pantalla | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/registro.rs`, `huella.rs` | Registro de eventos, deshacer, rehacer, repetición; huella de la partida | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/resumen.rs` | El resumen de una partida (`resumir`, `ResumenPartida`, `Puesto`): puestos, rondas y duración contados del registro | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego) |
| `src-tauri/crates/mesa/src/muerte.rs`, `ausencia.rs`, `encuentro.rs` | Quién está fuera y por qué, quedarse con la mano de un ausente, el marcador del «al mejor de» y el cambio con el banquillo | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/src/sparring/` (`mod`, `reacciones`, `amenaza`, `cartas`) y `src-tauri/crates/mesa/assets/sparring/cartas.json` | El rival fantasma del sparring: sus datos, cuándo y cómo reacciona, el peso de las amenazas y sus 128 cartas | [Motor de la mesa](Motor-de-la-mesa) |
| `src-tauri/crates/mesa/tests/` (`acciones.rs`, `propiedad.rs`, `registro.rs`, `preparar.rs`, `catalogo.rs`, `fixtures.rs`, `equipos.rs`, `formatos.rs`, `turnos.rs`, `encuentro.rs`, `muerte.rs`, `resumen.rs`, `comun/`, `catalogo/v1.json` … `catalogo/v8.json`) | Tests por acción, de propiedad, de visibilidad, de deshacer y de compatibilidad; `fixtures.rs` escribe los datos de vista y parches del test del store de la pantalla | [Motor de la mesa](Motor-de-la-mesa), [Mesa de juego](Mesa-de-juego), [Tests y CI](Tests-y-CI) |

## Frontend: `src/`

| Ruta | Responsabilidad | Página |
|---|---|---|
| `main.tsx`, `App.tsx` | Entrada, proveedores, mostrar la ventana | [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell) |
| `bindings/` | Tipos de TypeScript generados (no editar) | [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `lib/` (`ipc`, `errores`, `trabajos`, `dialogos`, `dialogos-abiertos`, `cierre`, `image-url`, `imagen-viva`, `deck-ops`, `cartas`, `idiomas`, `por-idioma`, `themes`, `tema-inicial`, `temas-instalados`, `use-ocupado`, `iconos/incluidos` (generado), `SmoothScroll`, `utils`) | Ayudantes compartidos (`use-ocupado`: el estado ocupado de los botones lentos; `idiomas`: la tabla de los 15 idiomas; `por-idioma`: `ByLang` más allá de `es`/`en`; `cierre` y `dialogos-abiertos`: lo que impide cerrar la app) | [Arquitectura del frontend](Arquitectura-del-frontend), [IPC y manejo de errores](IPC-y-manejo-de-errores) |
| `stores/` (`deck-store`, `plan-store`, `ui-store`, `trabajo-store`, `actualizacion-store`, `edicion-store`, `mesa-store`, `chat-store`, `repeticion-store`, `red-store`, `amigos-store`, `iconos-store`, `busqueda-store`, `originales-store`, `vivo-store`; `__tests__/fixtures/mesa-parches.json`) | Estado de la pantalla | [Stores de estado](Stores-de-estado) |
| `lib/` del móvil: `formato`, `plataforma`, `atras`, `ciclo-de-vida`, `teclado`, `escaner`, `pulsacion-larga`, `nombre-deck` y `use-nombre-deck` (el nombre de fábrica del deck, en el idioma de ahora) | Formato (escritorio, tableta, móvil) y tacto, «¿es un móvil?», el botón «atrás» de Android, guardar al pasar a segundo plano, el teclado en pantalla, la única entrada al plugin del escáner de QR, la pulsación larga | [Móvil](Móvil), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `components/` táctiles: `barra-superior`, `hoja-menu`, `hoja`, `dialogo-adaptable`, `ayuda-tactil`, `ayuda-al-tocar`, `con-ayuda`, `lista-secciones`, `etiquetas-tactiles`, `pulsacion-larga`, `manija-redimensionar` | La barra de arriba y la hoja de menú del móvil (`BarraSuperior`, `HojaMenu` y sus filas), hojas, diálogos que pasan a pantalla completa en el móvil, tooltips que se abren al tocar, listas con secciones, nombres de botones de icono con pulsación larga, asas para redimensionar | [Móvil](Móvil), [Arquitectura del frontend](Arquitectura-del-frontend) |
| `features/pasar/` | Enviar y recibir decks: el diálogo, equipos cerca, código y QR, la oferta, las imágenes que faltan | [Pasar decks](Pasar-decks) |
| `components/`, `components/ui/` | Componentes compartidos y base (entre ellos `selector-idioma.tsx`, `emoji.tsx`, `icono.tsx`, `logo.tsx` (el logo de la app en la cabecera, con los colores de la marca, independientes del tema), `selector-icono.tsx`, `contenido-contextual.tsx` y `estado-carga.tsx`) | [Arquitectura del frontend](Arquitectura-del-frontend), [Ajustes y shell](Ajustes-y-shell) |
| `components/emoji/` (`boton-emoji`, `selector-emoji`, `idioma`, `insertar`) | El botón de emojis de los chats: popover u hoja del móvil, el selector de EmojiMart cargado aparte con los colores de la app, su idioma, meter el emoji en el cursor | [Mesa de juego](Mesa-de-juego) |
| `assets/emoji/` | Imágenes de Noto Color Emoji para la interfaz, `fuentes.json`, `LICENSE.md` | [Arquitectura del frontend](Arquitectura-del-frontend) |
| `i18n/` (`<código>/` por idioma, `plurales-es.json`, `cargar.ts`, `traducir.ts`, `tipos.ts`, `GLOSARIO.md`) | Diccionarios de la interfaz por idioma y área, las formas de plural del español, carga perezosa, traducción con plurales, glosario de los traductores | [Internacionalización](Internacionalización) |
| `themes.css`, `index.css`, `fonts.css` | Tokens de tema, reglas globales, letras | [Temas y skins](Temas-y-skins) |
| `features/decklist/` | Panel izquierdo | [Panel de la lista del mazo](Panel-de-la-lista-del-mazo) |
| `features/buscar/`, `stores/busqueda-store.ts` | La pantalla Buscar y la ficha de una carta | [Búsqueda de cartas](Búsqueda-de-cartas) |
| `features/reconocer/`, `stores/reconocer-store.ts` | «Identificar por foto»: el diálogo, el escáner en vivo, la bandeja | [Identificar por foto](Identificar-por-foto) |
| `features/variants/` | Añadir carta, impresiones, vinculación | [Añadir carta y variantes](Añadir-carta-y-variantes), [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR) |
| `features/set-browser/` | Explorador de sets | [Explorador de sets](Explorador-de-sets) |
| `features/preview/` | Hojas, casillas, menú, arrastre | [Vista previa en vivo](Vista-previa-en-vivo) |
| `features/export/` | Panel derecho, presets, exportación de la lista | [Exportación](Exportación) |
| `features/stats/` | Diálogo de estadísticas | [Estadísticas](Estadísticas) |
| `features/library/` (con `partidas-deck`, la pestaña «Partidas» de las propiedades) | Pantalla de la biblioteca de mazos | [Biblioteca de mazos](Biblioteca-de-mazos) |
| `features/card-editor/` | «Editar carta» | [Diálogo Editar carta](Diálogo-Editar-carta) |
| `features/disenar/` | Vista «Diseñar» | [Interfaz del diseñador](Interfaz-del-diseñador) |
| `features/mesa/` (`listas/` con `eleccion` y `lista-dialog`, `mesa-screen`, `entrada`, `tablero`, `disposicion`, `arrastre`, `carta-mesa`, `insignias`, `pt`, `imagen-carta`, `precarga`, `vista-grande`, `vida-fantasma`, `marcas-jugador`, `notas`, `notas-mesa`, `objetivo`, `mulligan`, `vida-jugador`, `ayudas-turno`, `barra-mesa`, `con-salida`, `partida-local`, `config-local`, `ajustes-partida`, `config-sala`, `mirar`, `mesas`, `selector-disposicion`, `tablero-mini`, `lento`, `equipos`, `dano-comandante`, `plano-activo`, `planes`, `planar`, `encuentro`, `banquillo-dialog`, `muerte`, `dano-de-quien`, `cuentas-muerte`, `originales`, `en-vivo/`, `menus/`, `dialogos/`, `acciones`, `operaciones`, `atajos`, `textos-eventos`, `categorias-eventos`, `cuentas-registro`, `registro-panel`, `chat`, `cuentas-chat`, `reaccion-eventos`, `fin-partida`, `cuentas-fin`, `historial-general`, `cuentas-historial`, `repeticion`, `cuentas-repeticion`, `sonidos`, `audio`, `conexion`, `pantalla`, `fps`, `profundidad`, `tapete-dialog`, `colores`, `flip`, `entrada-movil`, `lectura-movil`, `movil/` con la barra de asientos, los controles, la mano a pantalla completa y la pantalla de vida) | La pestaña «Jugar»: entrada, tablero, menús, diálogos, atajos, panel lateral con el registro y el chat, resumen del final, repetición y sonidos | [Mesa de juego](Mesa-de-juego) |
| `features/mesa/ruleta/` (`cuentas`, `estado`, `ruleta`) y `features/mesa/turno` | La ruleta que enseña quién empieza y las señales de turno en la mesa: distintivo de la barra, aviso y aro del tablero | [Mesa de juego](Mesa-de-juego) |
| `features/mesa/dados/` (`geometria`, `azar`, `fisica`, `escena3d`, `css3d`, `plano`, `piezas`, `simbolos`, `cola`, `capa`, `aspecto`, `texturas`, `sonidos`) | Dados y monedas en la mesa: los sólidos, la física de Rapier, la escena de three.js, los niveles CSS 3D y 2D, la cola de tiradas y su capa, el aspecto de los dados (estilos y fondos de las caras) y su sonido sintetizado | [Mesa de juego](Mesa-de-juego) |
| `features/mesa/sparring/` (`boton`, `reaccion`, `como-funciona`, `carta-fantasma`, `textos`) | El sparring en pantalla: el botón y el panel de la barra, la reacción, la explicación y los textos | [Mesa de juego](Mesa-de-juego) |
| `features/mesa/red/` (`red-dialog`, `conexion-red`, `estado-red`, `ausentes`, `volver-red`, `eleccion-en-sala`, `codigo`, `cuentas-conexion`) | Red por código directo: el diálogo «Jugar en red» y su sala, los avisos de la red, los jugadores y el aviso de reconexión en la mesa | [Juego en línea](Juego-en-línea) |
| `features/amigos/` (`amigos-dialog`, `consentimiento`, `lista`, `conversacion`, `seguridad`, `nombres`, `boton-amigos`, `enlaces`, `visto`) | «Amigos»: consentimiento, mi código y su QR, añadir (con la cámara en el móvil), solicitudes, conversaciones con invitaciones, número de seguridad y denuncias, salir; `enlaces` atiende los enlaces `tapete://` que llegan | [Amigos y mensajes](Amigos-y-mensajes) |
| `features/settings/` (con `mesa.tsx`, Ajustes > «Mesa de juego», y `almacenamiento.tsx`, Ajustes > «Almacenamiento»), `features/shell/` (`app-shell`, `confirmar-cierre`, `controles-ventana`, `save-indicator`, `scroll-por-vista`, `use-deck-inicial`, `actualizacion-automatica`, y para móviles `barra-movil`, `atras-shell`, `mesa-completa`) | Diálogo de Ajustes, shell, guarda de cierre, interfaz de actualizaciones | [Ajustes y shell](Ajustes-y-shell), [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| `features/tutorial/` (`pasos.ts`, `tutorial.tsx`) | Recorrido guiado de cada pantalla, lo que abre el botón de ayuda | [Tutoriales](Tutoriales) |

## Véase también

- [Arquitectura](Arquitectura)
- [Glosario](Glosario)
- [Documentation](Documentación)
- [Juego en línea](Juego-en-línea)
- [Móvil](Móvil)
- [Pasar decks](Pasar-decks)
- [El sello de las cartas](El-sello-de-las-cartas)
