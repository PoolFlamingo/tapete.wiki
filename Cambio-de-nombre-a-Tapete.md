# Cambio de nombre a Tapete

[English](Rename-to-Tapete) · **Español**

Desde la versión 4.0.0 la app se llama **Tapete** (antes, *Proxy Builder*). Esta página dice qué cambió, qué no y por qué, para quien ya usaba la app o encuentra un nombre anterior en un fichero viejo.

## Qué cambia

- El nombre que se ve: títulos de ventana, el logo (la carta sobre el paño verde, el de la web), Ajustes, diálogos, instaladores y ficheros de las releases (`Tapete_<versión>_android-arm64.apk`).
- Los textos de la interfaz, en los 15 idiomas, y el `User-Agent` de cada petición (`Tapete/<versión>`).
- Los enlaces que se comparten: `https://tapete.zodhub.app/join/<código>` y `https://tapete.zodhub.app/friend/<código>`, que abren la app o llevan a descargarla. La app también abre enlaces `tapete://`.
- El tema de color de fábrica es un verde («Nature»), como el logo. Quien había elegido un tema lo conserva.
- Todo lo que Tapete imprime o exporta lleva el sello «Tapete · No a la venta» ([El sello de las cartas](El-sello-de-las-cartas)).
- Los repositorios, ahora `PoolFlamingo/tapete` y su wiki. GitHub redirige los nombres viejos, y eso es lo que deja a las copias ya instaladas seguir actualizando y bajando packs.

## Los nombres técnicos (4.3)

La 4.0.0 dejó como estaban los nombres técnicos, para no romper nada. La 4.3 los cambia también, y sigue **leyendo** los anteriores:

| Qué | Hasta la 4.2 | Ahora | Con una versión anterior |
|---|---|---|---|
| Fichero de mazo | `.pbdeck`, formato `proxy-builder-deck` | `.tapdeck`, formato `tapete-deck` ([Formato del paquete de mazo](Formato-del-paquete-de-mazo)) | Los viejos se siguen abriendo. Una app hasta la 4.2 no abre un `.tapdeck` |
| Códigos de partida y de deck | `PB1-`, `PBD1-` | `TP1-`, `TPD1-` | Los viejos se siguen leyendo. Una app hasta la 4.2 no lee los nuevos |
| Protocolos de red | `proxy-builder/{mesa,img,deck}/1` | `tapete/{table,img,deck}/1` | Se ofrecen y se aceptan los dos ([Juego en línea](Juego-en-línea)) |
| Equipos cerca (mDNS) | `pbdeck` | `tapdeck` | Se anuncian y se buscan los dos |
| Identidad exportada | `kind` `proxy-builder-identidad` | `tapete-identity` | Los ficheros viejos se siguen importando |
| Preferencias (`localStorage`) | `proxybuilder.*` | `tapete.*` | Se mueven una vez al arrancar ([Stores de estado](Stores-de-estado)) |
| Programa, crates y paquete | `proxy-builder`, `proxy_builder_lib`, `proxy-core` | `tapete`, `tapete_lib`, `tapete-core` | [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas) |
| Fichero de registro | `proxy-builder.log` | `tapete.log` | Se renombra al arrancar |
| Variables de depuración | `PB_*` | `TAPETE_*` (`PB_TAPETE` es `TAPETE_SERVER`) | |
| Protocolo de imágenes de la pantalla | `pbimg://` | `tapimg://` | Nada lo guardaba |
| Ruta de los packs de marcos | `PoolFlamingo/proxy-builder-packs` | `PoolFlamingo/tapete-packs` | GitHub sirve las dos |

Lo que no puede hacer una app hasta la 4.2 es abrir un `.tapdeck` ni leer un código `TP1-`/`TPD1-`. Pasar decks a un equipo cercano funciona con cualquiera de las dos versiones: la app ve la del otro y escribe el formato que sabe leer.

## Qué no cambia

Tus decks, partidas, identidad y ajustes siguen igual. Estos nombres se quedan para siempre, porque cambiarlos haría perder algo a quien ya tiene la app:

| Se queda | Qué se rompería |
|---|---|
| El identificador `com.estigio.proxybuilder` y las carpetas de datos que salen de él | Android trataría la app nueva como otra distinta (no se instala encima y desinstalar borra la biblioteca); en escritorio cambiaría la carpeta de datos y los decks y la identidad parecerían perdidos |
| Las claves de firma del actualizador y del APK | Nadie recibiría más actualizaciones |
| El alias del Android Keystore que sella la identidad, `proxy-builder-identidad` | La identidad sellada no se podría abrir nunca más |
| Los enlaces `proxybuilder://`, aceptados junto a `tapete://` | Los enlaces ya enviados dejarían de abrir la app |
| Las preferencias del tema (`proxybuilder.theme` y las demás) | Nada: son de `theme-provider.tsx`, un fichero de solo lectura compartido con otro proyecto |

Los instaladores se ocupan de la copia vieja: el `.deb` y el `.rpm` declaran que sustituyen a `proxy-builder`, y el instalador de Windows desinstala en silencio el «Proxy Builder» viejo (conservando los datos). Los detalles y las salvedades, en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

La 4.1.2 pasó del español al inglés los nombres de dentro de los datos, los ficheros y los mensajes, y sigue leyendo todo lo que escribió la 4.1; lo que la 4.1.2 escribe o envía, la 4.1 no puede leerlo (véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)).

## Por qué

El nombre viejo describía una sola función (las proxies) y hacía parecer la app «una web de proxies» en los sitios donde se reúnen los jugadores de Magic, cuando se ha vuelto un lugar para preparar, probar y jugar decks. Imprimir sigue siendo una función, con el sello que dice qué son esas cartas.

## Véase también

- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)
- [El sello de las cartas](El-sello-de-las-cartas)
- [Amigos y mensajes](Amigos-y-mensajes)
- [Convenciones](Convenciones)
- [Licencia](Licencia)
