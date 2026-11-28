# Cambio de nombre a Tapete

[English](Rename-to-Tapete) · **Español**

Desde la versión 4.0.0 la app se llama **Tapete** (antes, *Proxy Builder*). Esta página dice qué cambió, qué no y por qué, para quien ya usaba la app o lee código que aún dice `proxy-builder`.

## Qué cambia

- El nombre que se ve: títulos de ventana, el logo (la carta sobre el paño verde, el de la web), Ajustes, diálogos, instaladores y ficheros de las releases (`Tapete_<versión>_android-arm64.apk`).
- Los textos de la interfaz, en los 15 idiomas, y el `User-Agent` de cada petición (`Tapete/<versión>`).
- Los enlaces que se comparten: `https://tapete.zodhub.app/join/<código>` y `https://tapete.zodhub.app/friend/<código>`, que abren la app o llevan a descargarla. La app también abre enlaces `tapete://`.
- El tema de color de fábrica es un verde («Nature»), como el logo. Quien había elegido un tema lo conserva.
- Todo lo que Tapete imprime o exporta lleva el sello «Tapete · No a la venta» ([El sello de las cartas](El-sello-de-las-cartas)).
- Los repositorios, ahora `PoolFlamingo/tapete` y su wiki. GitHub redirige los nombres viejos, y eso es lo que deja a las copias ya instaladas seguir actualizando y bajando packs.

## Qué no cambia

Tus decks, partidas, identidad y ajustes siguen igual: una actualización desde la 3.x encuentra todo donde estaba. A propósito, la identidad técnica se queda como estaba, porque cambiar cualquier parte rompería algo a quien ya tiene la app:

| Se queda | Qué se rompería |
|---|---|
| El identificador `com.estigio.proxybuilder` y las carpetas de datos que salen de él | Android trataría la app nueva como otra distinta (no se instala encima y desinstalar borra la biblioteca); en escritorio cambiaría la carpeta de datos y los decks y la identidad parecerían perdidos |
| Las claves de firma del actualizador y del APK | Nadie recibiría más actualizaciones |
| Los protocolos de red (`proxy-builder/mesa/1`, `proxy-builder/img/1`, `proxy-builder/deck/1`) y los códigos `PB1-` / `PBD1-` | Una 3.x y una 4.x no podrían jugar juntas ni pasarse decks |
| La extensión `.pbdeck` y el nombre del formato de su manifiesto; el tipo del fichero de identidad | Los decks e identidades ya compartidos o exportados no se abrirían |
| Los enlaces `proxybuilder://` (`tapete://` se añadió al lado) | Los enlaces ya enviados dejarían de abrir la app |
| Las claves `proxybuilder.*` de `localStorage` | Cada persona perdería tema, idioma y preferencias |
| Nombres de crates y paquete, las variables `PB_*` de depuración, el alias del Android Keystore que sella la identidad y la ruta del repositorio de packs de marcos | Nada visible, solo ruido, o (el alias del Keystore) una identidad que no se podría abrir nunca más |

Los instaladores se ocupan de la copia vieja: el `.deb` y el `.rpm` declaran que sustituyen a `proxy-builder`, y el instalador de Windows desinstala en silencio el «Proxy Builder» viejo (conservando los datos). Los detalles y las salvedades, en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

La 4.1.2 pasó del español al inglés los nombres de dentro de los datos, los ficheros y los mensajes, y sigue leyendo todo lo que escribió la 4.1; lo que la 4.1.2 escribe o envía, la 4.1 no puede leerlo (véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)). Los nombres de la tabla de arriba no cambiaron.

## Por qué

El nombre viejo describía una sola función (las proxies) y hacía parecer la app «una web de proxies» en los sitios donde se reúnen los jugadores de Magic, cuando se ha vuelto un lugar para preparar, probar y jugar decks. Imprimir sigue siendo una función, con el sello que dice qué son esas cartas.

## Véase también

- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)
- [El sello de las cartas](El-sello-de-las-cartas)
- [Amigos y mensajes](Amigos-y-mensajes)
- [Convenciones](Convenciones)
- [Licencia](Licencia)
