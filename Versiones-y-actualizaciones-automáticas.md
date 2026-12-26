# Versiones y actualizaciones automáticas

[English](Releases-and-Auto-Updates) · **Español**

Cómo se saca una versión (`pnpm release`), qué construye el workflow `release` (los instaladores de escritorio y el APK de Android), cómo se firman y cómo la app instalada encuentra, descarga e instala una versión más nueva. El actualizador vive en Rust (`src-tauri/src/updater.rs`, `commands/updater.rs`); el frontend solo lo maneja y muestra el progreso.

## Visión general

```mermaid
sequenceDiagram
    participant M as Mantenedor
    participant S as scripts/release.mjs
    participant GH as GitHub (git, Actions, Releases)
    participant A as App instalada

    M->>S: pnpm release patch
    S->>GH: sube la versión en 4 ficheros, commit "Version X", push a main
    GH-->>S: ci.yml en verde para ese commit
    S->>GH: lanza release.yml
    GH-->>GH: construye y firma los instaladores, los sube al borrador vX con latest.json
    GH-->>GH: start_job android (tras los de desktop): APK firmado y su .sig al mismo borrador
    S->>GH: pone las notas en el borrador y en latest.json, y añade la entry android-aarch64
    M->>S: confirma la publicación
    S->>GH: gh release edit --draft=false --latest (crea la etiqueta vX)
    A->>GH: GET releases/latest/download/latest.json
    A->>A: compara versiones, descarga el paquete, verifica la firma minisign
    A->>A: instala y reinicia
```

Decisiones clave y su motivo:

- **Las versiones las saca `scripts/release.mjs` y el workflow `release` es solo manual.** Un disparador por etiqueta lo reconstruía todo al publicar el borrador (publicar crea la etiqueta), así que el workflow se ejecuta únicamente por `workflow_dispatch`.
- **Los borradores no cuentan para el actualizador.** La app lee `releases/latest/download/latest.json`; el «latest» de GitHub ignora los borradores, así que las apps instaladas solo ven una versión cuando el borrador se publica.
- **Sin firma de código del SO** (SmartScreen y Gatekeeper avisarán; véase [Guía de usuario](Guía-de-usuario)). La firma que importa aquí es la firma minisign del actualizador.
- **El APK de Android forma parte de la misma versión.** Lo construye el trabajo `android` del mismo workflow en el mismo borrador, y figura en el mismo `latest.json` como `android-aarch64`. Quién escribe qué en `latest.json` es deliberado; véase «El APK de Android» más abajo.

## El script de versiones

`scripts/release.mjs` (se ejecuta como `pnpm release <patch|minor|major|X.Y.Z> [opciones]`, necesita `git` y un `gh` autenticado). Opciones (las analiza `readArgs` en `scripts/release-notes.mjs`):

| Opción | Efecto |
|---|---|
| `--dry` | Ejecuta las comprobaciones e imprime lo que pasaría; los problemas se convierten en avisos en vez de abortar |
| `--publish` | Publica el borrador sin preguntar |
| `--notes "texto"` | Notas de la versión en línea |
| `--notes-file RUTA` | Notas de la versión desde un fichero Markdown |
| `--no-notes` | Solo el texto fijo |

Solo se puede dar una de las tres opciones de notas. Sin ninguna, el script escribe una plantilla en `tmp/release-notes-v<versión>.md` (la plantilla es un comentario con la lista de commits desde la última etiqueta) y abre `$VISUAL`, `$EDITOR`, `nano`/`vi`, o `notepad` en Windows; unas notas vacías abortan antes de tocar nada.

Pasos, en orden:

1. **Comprobaciones**: `gh auth status`; las cuatro ubicaciones de la versión coinciden; la versión nueva es distinta y tiene la forma `X.Y.Z`; la rama es `main`; el árbol de trabajo está limpio; ningún commit por detrás ni por delante de `origin/main`; no existen la etiqueta `vX.Y.Z` ni una release de GitHub con esa etiqueta.
2. **Notas** (como arriba).
3. **Subir la versión** en cuatro sitios: `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` (la entrada del paquete `tapete`). `currentVersion()` se niega a empezar si no coinciden.
4. **Commit `Version X.Y.Z` y push de `main`.**
5. **Esperar a la ejecución de CI** de ese commit (`ci.yml`) y fallar si falla (`gh run watch --exit-status`, con la salida en directo para que la terminal no parezca colgada).
6. **Lanzar `release.yml` y `release-macos.yml`** sobre `main` y esperar solo al primero (unos doce minutos): macOS nunca retrasa una versión (véase «macOS va aparte» más abajo). Un trabajo de `release.yml` que no llegó a tener máquina lo relanza el propio script (`rerunWithoutRunner`, hasta `MAX_RERUNS` = 12 veces). Si la ejecución falla por cualquier otro motivo, `waitForRun` (con `tolerateAndroid`) lee sus trabajos (`gh run view --json jobs`) y los clasifica con `releaseFailures` (`scripts/release-notes.mjs`, pura y con tests: los trabajos fallidos, cancelados o que agotaron el tiempo, separados en el que se llama `android` y los de escritorio). **Si solo falló `android`** (lo típico: faltan los secretos `ANDROID_KEY_*`) avisa y sigue **sin el APK**: `latest.json` no lleva la entrada `android-aarch64`, así que los móviles no ven esta versión, y un `.apk` suelto que quede en el borrador hay que borrarlo antes de publicar. **Si falló alguno de escritorio**, corta como antes y dice cuáles. Por qué: los instaladores de escritorio son la versión principal y no tienen que esperar al móvil; una versión con el escritorio roto nunca debe salir.
7. **Validar el borrador**: debe ser un borrador, su `targetCommitish` debe ser igual al commit enviado si el trabajo `android` salió bien, debe contener el APK (`Tapete_<versión>_android-arm64.apk`) y su `.sig` (si no, probablemente faltan los secretos `ANDROID_KEY_*`) y un recurso `latest.json` (si no, probablemente falta el secreto de firma).
8. **Poner las notas** en el borrador (`compose(notes)` añade el texto fijo) y **reescribir `latest.json`**: sus `notes` con las notas reales (`updaterNotes`) y, si el trabajo `android` salió bien, la entrada de Android (`withAndroid`: clave `android-aarch64`, la URL de descarga del APK de esta versión y el contenido de su `.sig`), y volver a subirlo con `--clobber`. Si macOS ya está compilado, `addMacBuilds` lo añade también. El `latest.json` del propio workflow lleva el texto fijo, que no significa nada dentro de la app.
9. **Preguntar si publicar** (`s`/`si`/`y`/`yes`), o publicar directamente con `--publish`. Publicar: `gh release edit vX --draft=false --latest`, lo que crea la etiqueta. Después, `addMacBuilds` otra vez, y el script dice si macOS ha salido con el resto o sigue compilando. Si lo rechazas, el script imprime el comando para publicar más tarde.

Ayudantes en `scripts/release-notes.mjs` (con tests unitarios en `scripts/__tests__/release-notes.test.mjs`, que no necesitan ni git ni gh): `readArgs`, `cleanNotes` (quita los comentarios `<!-- -->` y colapsa las líneas en blanco), `template`, `compose` (las notas más `FIXED_TEXT`, el texto que también pone `release.yml`), `updaterNotes` (lanza una excepción si el JSON no es de la versión esperada o no tiene `platforms`), `failedJobs` y `hadNoRunner` (qué trabajos han fallado y si fue por falta de máquina), `apkName(version)` (el nombre del APK; tiene que coincidir con el que le pone `release.yml`, porque la URL de `android-aarch64` en `latest.json` sale de él) y `withAndroid(json, version, repo, signature)` (lanza una excepción si el JSON no es el de esa versión o la firma está vacía o no es base64; no toca nada de lo que ya hay).

Retomar una versión a medias: como cada paso posterior al push es una operación `gh` separada, una versión interrumpida se puede terminar a mano desde el borrador; el script no tiene una opción para retomar. Hace falta si se interrumpe el propio script o si un trabajo de escritorio falla por algo pasajero (la red) que no sea la falta de máquina. Entonces: (1) esperar a que termine el run (un job no se puede relanzar mientras su run sigue en marcha); (2) `gh run rerun <id-del-run> --failed`, que relanza solo los trabajos fallidos y añade sus archivos al mismo borrador; (3) con todos los trabajos de `release.yml` en verde, hacer a mano los pasos «Draft ready» del script con sus propias funciones de `scripts/release-notes.mjs`: comprobar que el borrador sigue siéndolo y que su `targetCommitish` es el commit `Version X`, que están el APK, su `.sig` y `latest.json`, poner `compose(notes)` en el borrador (`gh release edit --notes-file`) y subir el `latest.json` reescrito con `updaterNotes` y `withAndroid` (`--clobber`); (4) comprobar que cada entrada de plataforma de `latest.json` nombra un archivo que existe en el borrador y lleva firma; (5) publicar con `gh release edit vX --draft=false --latest` y ejecutar `node scripts/release-macos.mjs`, que añade macOS si ya estaba compilado. No hay que volver a ejecutar `pnpm release`: el commit de la versión ya está subido y el borrador ya existe, así que sus comprobaciones lo rechazan. El lockfile debe ir en el mismo commit que el cambio de `packageManager`, según la práctica de releases del repositorio.

Las notas de la versión se escriben en inglés («What's changed since X»).

## El workflow `release`

`.github/workflows/release.yml`; el trabajo `build` es una matriz de dos entradas (`fail-fast: false`), y el trabajo `android` corre a la vez. macOS tiene su propio workflow:

| Entrada | Produce |
|---|---|
| `ubuntu-22.04` | `.deb`, `.rpm`, AppImage (targets de paquete de Tauri `all`) |
| `windows-latest` | Instaladores NSIS y MSI |
| `release-macos.yml`: `macos-26-intel` con `--target aarch64-apple-darwin` | Paquete `.app` para Apple Silicon (y DMG) |
| `release-macos.yml`: `macos-26-intel` con `--target x86_64-apple-darwin` | Paquete `.app` para Intel (y DMG) |

### macOS va aparte

A GitHub le faltan Macs arm64 (`macos-latest`), sobre todo las tardes de entre semana en Europa, cuando empieza la jornada en América. Un trabajo que no consigue máquina en 15 minutos se **cancela sin ejecutar ningún paso**, con la anotación `The job was not acquired by Runner of type hosted even after multiple attempts`. No es un problema del código, y tenía versiones enteras esperando durante horas. Por eso:

- **Las dos compilaciones de macOS corren en Macs Intel** (`macos-26-intel`), que son otras máquinas y no las que escasean; el paquete de Apple Silicon se compila ahí de forma cruzada. No hay que volver a `macos-latest`: es arm64. GitHub retira una versión de macOS al año (la 15, en noviembre de 2027); la 26 aún no tiene fecha y es el último macOS que funciona en Intel, así que cuando la retiren las dos compilaciones tendrán que volver a una imagen arm64. La caché de Rust lleva una clave por arquitectura: con una compartida, solo la primera en terminar guardaría la suya.
- **Tienen su propio workflow**, `release-macos.yml`, que se lanza a la vez que `release.yml`. `pnpm release` no lo espera: con Linux, Windows y Android listos, la versión se publica. Cuando macOS termina después, `tauri-action` añade sus ficheros a la versión publicada (la encuentra por su etiqueta) y el trabajo `updater` añade sus entradas a `latest.json`. Todo eso ocurre en GitHub: el equipo del mantenedor puede estar apagado.
- **Quién escribe `latest.json`.** `tauri-action` no (`includeUpdaterJson: false`): cambiaría las notas por el texto fijo. `scripts/release-macos.mjs` (`addMacBuilds`, con la función pura `withMac`) añade las cuatro entradas `darwin-*` y no toca nada más. Dos se reparten el trabajo: `release.mjs`, justo antes y justo después de publicar, y el trabajo `updater`, solo si la versión ya no es un borrador. Si el trabajo ve un borrador, la publicación viene después y encuentra los ficheros; si la ve publicada, los añade él: macOS nunca se queda fuera. Los dos pueden escribir a la vez, así que vuelve a leer el fichero tras escribirlo y repite si falta algo.
- **`release-macos-retry.yml`** corre cuando `release-macos` acaba mal y relanza los trabajos que no tuvieron máquina (`scripts/retry-macos.mjs`, 20 intentos como mucho). Es otro workflow porque una ejecución solo se puede relanzar cuando ha terminado. Mira la anotación (`hadNoRunner`): un trabajo cancelado a mano mientras estaba en cola se ve igual en la ejecución (`cancelled`, sin pasos), pero su anotación dice quién lo canceló, y se queda cancelado. Un fallo real tampoco se repite.

Mientras falta macOS, una app instalada en un Mac encuentra una versión más nueva sin paquete para ella. `updater.rs::not_for_this_system` lo trata como «nada nuevo» en vez de como un error; las versiones hasta la 4.3.2 enseñan el error si se busca a mano. La web solo oculta el botón de macOS hasta que están los ficheros.

`tauri-apps/tauri-action@v0` construye cada entrada y la sube a una release **borrador** llamada `Tapete v__VERSION__` (texto: el fijo «Tapete installers (https://tapete.zodhub.app). No code signing: see the README.», la misma cadena que `FIXED_TEXT`) con la etiqueta `v__VERSION__`. Entorno: `GITHUB_TOKEN`, `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (la clave no tiene contraseña; el secreto puede estar vacío). Sin el secreto de la clave privada `tauri build` falla, porque `bundle.createUpdaterArtifacts` es `true`.

### El APK de Android

El trabajo `android` corre en `ubuntu-24.04`, en paralelo con `build` y a propósito sin `needs: build`, para no empezar cuando acaban los demás. El APK se sube al borrador de la release que crea `tauri-action` en `build`, así que antes de subirlo el paso «Wait for the draft» espera a que exista (20 minutos como mucho; nunca lo crea, porque habría dos). Pasos: Java 21 (Temurin), el SDK de Android (`android-actions/setup-android`) con la plataforma 37, las build-tools 36.0.0 y el NDK estable 28.2 instalados con `sdkmanager` (`NDK_HOME` sale de ahí), Node, Rust con el target `aarch64-linux-android`, `pnpm install --frozen-lockfile` y luego:

1. **La clave de firma.** Los secretos `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` y `ANDROID_KEY_BASE64` (el `.jks` en base64) se escriben como `keystore.properties` en `src-tauri/gen/android/`, que lee `app/build.gradle.kts` (una sola `password` para el almacén y la clave). Si falta alguno el trabajo falla a propósito antes de compilar (un APK sin firmar no se puede instalar). Sin el fichero, una compilación local funciona pero saca `app-universal-release-unsigned.apk`. Un último paso (`if: always()`) borra la clave y el fichero de propiedades.
2. **Compilar:** `pnpm tauri android build --apk --target aarch64 --ci` con `CARGO_PROFILE_RELEASE_STRIP=symbols` puesto solo en este paso. Por qué: sin ella la librería de Rust pesa unos 100 MB y el APK de release arm64 unos 102 MB; al quitar los símbolos la librería baja a unos 72 MB, y el APK la guarda sin comprimir, así que el APK baja esos mismos 28 MB. Los binarios de escritorio no cambian (la variable está solo en este paso). En las releases solo se compila `aarch64` (x86_64 es para el emulador).
3. **Nombre, firma y comprobaciones.** Tiene que haber exactamente un APK de release, que no sea `*unsigned*`; se copia a `Tapete_<versión>_android-arm64.apk`; `apksigner verify` tiene que pasar; `aapt dump badging` tiene que enseñar un `versionCode` de `mayor*1000000 + menor*1000 + parche` (lo que Tauri saca de la versión; tiene que crecer en cada release o Android se niega a actualizar); y la firma del actualizador se hace con `pnpm tauri signer sign --app-version <versión>` con la misma clave del actualizador que los instaladores de escritorio, y da el `.sig`. `--app-version` hace falta porque `requireSignedVersion` espera la versión dentro de la firma.
4. **Subir** el APK y el `.sig` al borrador con `gh release upload --clobber`. **No** toca `latest.json`.

Por qué el trabajo no edita `latest.json`: las entradas de escritorio de `build` reescriben ese fichero en paralelo (cada una fusiona las suyas) y un cuarto escritor pisaría o sería pisado. En su lugar, `scripts/release.mjs` añade `android-aarch64` al final, cuando todos los trabajos han terminado, a partir del `.sig` que descarga.

Los ficheros esperados en la versión completa son **19** (13 mientras falta macOS): nueve instaladores y paquetes, siete `.sig`, `latest.json`, más el APK y su `.sig` (antes de Android eran 17). Si un trabajo falla por la red, se relanzan solo los trabajos fallidos de esa ejecución y se publica con esos trabajos en verde.

### Instaladores de escritorio y `latest.json`

Con `createUpdaterArtifacts`, cada instalador recibe un fichero `.sig` de minisign, y tauri-action fusiona una entrada por instalador en `latest.json`, con claves como `linux-x86_64-deb`, `windows-x86_64-nsis`, `darwin-aarch64-app` (nombradas en el comentario del workflow). El actualizador elige la entrada que corresponde al tipo de instalador del que salió el binario en ejecución.

### De Proxy Builder a Tapete (4.0.0)

Desde la 4.0.0 el nombre visible de la app es **Tapete**: `productName` y los títulos de ventana (`tauri.conf.json`, `tauri.android.conf.json`), el `app_name` de Android (`res/values/strings.xml`), `index.html`, las cadenas de la interfaz que nombran la app, el título y el texto de la release, el nombre del APK, los metadatos del PDF, el nombre del filtro `.tapdeck` en los diálogos de ficheros, el nombre del fichero de identidad exportado (`tapete-identity.json`) y el User-Agent de HTTP (`tls::USER_AGENT`, véase [Capa de aplicación Rust](Capa-de-aplicación-Rust)).

La **identidad técnica no cambió entonces**, a propósito (la 4.3 renombró casi toda, véase abajo): es lo que hace que una copia instalada se siga actualizando encima de sí misma y encuentre sus datos.

| Se queda como estaba | Por qué |
|---|---|
| `identifier` `com.estigio.proxybuilder` | De él salen las carpetas de datos, el id de aplicación de Android y las claves del registro de Windows; cambiarlo dejaría a todos con la biblioteca vacía, y Android no instalaría el APK encima del viejo |
| Carpetas de datos | Los mismos datos con el nombre viejo y con el nuevo |
| Enlaces `proxybuilder://` (se siguen aceptando; la app ahora comparte los de la web, `https://tapete.zodhub.app/join/…`, y `tapete://` se acepta desde la 3.6.0) | Los enlaces ya enviados siguen abriendo la app, y una copia 3.5 o anterior solo entiende `proxybuilder://` |
| Alias del Android Keystore | Sella la clave de la identidad, y con otro no se podría abrir |

### Los nombres técnicos (4.3)

La 4.3 renombró lo que aún decía `proxy-builder`; la tabla completa está en [Cambio de nombre a Tapete](Cambio-de-nombre-a-Tapete). Lo que importa al actualizar es que **el programa ahora es `tapete`** (sale del nombre del paquete en `Cargo.toml`):

- **Linux**: una app hasta la 4.2 se reabre tras actualizar por la ruta con la que arrancó, `/usr/bin/proxy-builder`. Por eso el `.deb` y el `.rpm` instalan ahí un script que ejecuta `/usr/bin/tapete` (`src-tauri/linux/proxy-builder`, `bundle.linux.*.files`); sin él la app se cerraría y no volvería. El mismo script mantiene los lanzadores viejos, y `app_icon` corrige los accesos directos del escritorio. Una AppImage se reemplaza en su sitio y no le afecta.
- **Windows**: la plantilla de Tauri borra el `.exe` viejo y corrige los accesos del menú Inicio y del escritorio, pero no el botón anclado a la barra de tareas: de ese se ocupa `NSIS_HOOK_POSTINSTALL` (`hooks.nsh`). **Deducido** de la plantilla: aún no se ha ejecutado en Windows.
- **macOS**: al reiniciar, Tauri lee el nombre del programa en el `Info.plist` nuevo.
- **Android**: el id de aplicación no cambia. WorkManager guarda el nombre de la clase del trabajo, así que las viejas se quedan como subclases vacías (`LegacyWorkers.kt`).

### Sustituir una copia con el nombre visible viejo

Como cambia `productName`, los instaladores dejarían si no **dos apps** instaladas una al lado de otra (la carpeta de instalación, la entrada de «Desinstalar» de Windows y el nombre del paquete de Linux salen de él). Por eso cada instalador reemplaza al viejo:

- **`.deb`**: `bundle.linux.deb` declara `conflicts`, `replaces` y `provides: proxy-builder`, así que `dpkg`/`apt` quita el paquete viejo al poner el nuevo.
- **`.rpm`**: `bundle.linux.rpm` declara `conflicts` y `obsoletes: proxy-builder`.
- **Windows (NSIS)**: `bundle.windows.nsis.installerHooks` apunta a `src-tauri/windows/hooks.nsh`. Su `NSIS_HOOK_PREINSTALL` busca la entrada vieja «Proxy Builder» en `HKCU` (el modo `currentUser` de fábrica de Tauri; la carpeta de instalación se lee de `Software\<fabricante>\Proxy Builder`, y el fabricante sale del `identifier`) y, si existe en una carpeta distinta de la nueva, ejecuta su `uninstall.exe` con `/S _?=<carpeta>` y después borra `uninstall.exe` y la carpeta.
  - **En PREINSTALL, no después:** el desinstalador viejo borra las entradas de registro de los enlaces (`proxybuilder://`, `tapete://`); el instalador nuevo las escribe después, así que se quedan.
  - **`/S`**: en silencio, así que la casilla de «borrar los datos de la app» se queda sin marcar. Los datos son de los dos nombres porque salen del `identifier`, que no cambia. Sin `/UPDATE`, para que se vayan también los accesos directos con el nombre viejo.
  - **`_?=`**: ejecuta el desinstalador en su sitio para que el instalador pueda esperarlo; por eso `uninstall.exe` y la carpeta se borran a mano después.
- **AppImage y macOS**: no hay nada que declarar. Deducido: el actualizador escribe el paquete nuevo donde estaba el viejo, así que no queda una segunda copia.

Estas reglas de los instaladores aún no se han probado en sistemas reales; la primera instalación de la 4.0.0 en cada uno es la prueba.

## Los nombres en inglés de la 4.1.2

La 4.1.2 pasó del español al inglés los nombres que la app guarda y envía. Actualizar sobre la 4.1.1 lo conserva todo:

- Las migraciones 0013 y 0014 renombran la base de datos, tras copiarla como `library.db.before-v13` ([Almacenamiento y blobs](Almacenamiento-y-blobs)). La 4.1 no puede abrir la base de datos renombrada; volver atrás es restaurar esa copia.
- Las carpetas de datos se mueven a nombres en inglés, y la carpeta de identidad `identidad/` a `identity/` solo cuando se ha demostrado que la copia da la misma clave ([Almacenamiento y blobs](Almacenamiento-y-blobs)).
- Las preferencias de `localStorage` se reescriben a medida que cada pantalla las lee ([Stores de estado](Stores-de-estado)).

Lo que viaja entre equipos se escribe en inglés desde la 4.1.2 y se lee en las dos grafías, así que lo que envía la 4.1 se sigue leyendo, pero **la 4.1 no puede leer lo que envía la 4.1.2**:

| Formato | 4.1 | 4.1.2 |
|---|---|---|
| Manifiesto del `.tapdeck` (`VERSION` de `package.rs`) | 2 | 3 ([Formato del paquete de mazo](Formato-del-paquete-de-mazo)) |
| Fichero de identidad exportada (`net/identity.rs`) | 1 | 2 |
| Pasar decks (`VERSION` de `transfer/protocol.rs`) | 1 | 2; a un emisor de la versión 1 se le dice que las versiones no coinciden ([Pasar decks](Pasar-decks)) |
| Partida en red (`PROTOCOL` de `net/protocol.rs`) | 9 | 10; a un invitado anterior se le rechaza con un mensaje escrito como él puede leerlo ([Juego en línea](Juego-en-línea)) |
| Catálogo de acciones (`CATALOG_VERSION`) | 8 | 9 ([Motor de la mesa](Motor-de-la-mesa)) |
| Mensajes entre amigos | Nombres en español | Nombres en inglés; los de la 4.1 se siguen leyendo ([Amigos y mensajes](Amigos-y-mensajes)) |
| Formato de los packs de marcos (`PACK_VERSION`) | 3 | 4; los de las versiones 1 a 3 se siguen leyendo ([Packs de marcos](Packs-de-marcos)) |

Así que cada equipo con el que se juega o se comparte debe actualizar, y los tests de compatibilidad impiden que se rompa el lado que lee ([Tests y CI](Tests-y-CI)).

## Modelo de firma

- Una **clave privada minisign** firma cada paquete en el momento de construirlo. Vive solo en la máquina del mantenedor y en el secreto del repositorio `TAURI_SIGNING_PRIVATE_KEY`.
- La **clave pública** correspondiente está incrustada en `src-tauri/tauri.conf.json`, en `plugins.updater.pubkey` (base64 del fichero de clave pública de minisign).
- **Consecuencia:** si se pierde la clave privada, las versiones instaladas rechazarán todas las actualizaciones futuras, porque solo confían en esa clave pública. Trátala como irremplazable y haz una copia de seguridad.
- **La clave de firma de Android es un segundo secreto, aparte, y igual de insustituible.** Android solo instala una actualización si va firmada con la misma clave que la app instalada; con otra clave la instalación falla (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`) y la única salida es desinstalar, lo que borra los datos de la app (la biblioteca). Vive en un almacén de claves que guarda el mantenedor fuera del repositorio y en los secretos del repositorio `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` y `ANDROID_KEY_BASE64`. No se sustituye nunca; hay que guardar copias en dos sitios. El APK lleva así dos firmas con trabajos distintos: la de Android (quién puede actualizarlo) y el `.sig` de minisign del actualizador (una segunda barrera que comprueba la app antes de dar el fichero al sistema).
- `requireSignedVersion: true` hace que la firma incluya la versión (lo escribe `tauri build`). Así, un atacante no puede anunciar una versión más nueva sirviendo un paquete firmado más antiguo.
- El test de Rust `updater_configuration_is_valid` (`src-tauri/src/updater.rs`) fija estos ajustes, véase [Tests y CI](Tests-y-CI).

## Configuración del actualizador

De `src-tauri/tauri.conf.json`:

| Clave | Valor |
|---|---|
| `bundle.createUpdaterArtifacts` | `true` |
| `plugins.updater.endpoints` | `https://github.com/PoolFlamingo/tapete/releases/latest/download/latest.json` |
| `plugins.updater.pubkey` | clave pública minisign (base64) |
| `plugins.updater.requireSignedVersion` | `true` |
| `plugins.updater.windows.installMode` | `passive` |
| `bundle.android.minSdkVersion` (`tauri.android.conf.json`) | `26` |

**Un endpoint.** Hasta la 4.2 había un segundo, con el nombre anterior del repositorio (`PoolFlamingo/proxy-builder`), para cubrir el momento del cambio. El repositorio ya es `PoolFlamingo/tapete`; GitHub redirige la URL anterior, y de eso dependen las copias instaladas que solo conocen esa. El test `updater_configuration_is_valid` fija la URL. 🛑 Nunca crees un repositorio con el nombre anterior: GitHub quitaría la redirección.

El plugin se registra en `src-tauri/src/lib.rs` (`tauri_plugin_updater::Builder::new().build()`) y el estado `AppUpdater` se gestiona (`.manage`) ahí. **No** se expone al webview: `src-tauri/capabilities/default.json` no tiene permiso del actualizador, así que la página no puede llamar al plugin, solo a los cuatro comandos de la app. Esto sigue la regla de que todo el trabajo de red lo hace Rust ([Arquitectura](Arquitectura)).

## Lado de Rust

### Módulo `src-tauri/src/updater.rs`

| Elemento | Papel |
|---|---|
| `AppUpdater` | Estado gestionado: `Mutex<Option<PendingUpdate>>`, donde `PendingUpdate { update: Update, downloaded: Option<DownloadedPackage> }` guarda la actualización encontrada y, una vez descargado, el paquete: `DownloadedPackage::Memory(Vec<u8>)` en escritorio (en memoria hasta instalarlo) o `DownloadedPackage::Apk(PathBuf)` en Android (el APK escrito en `app_cache_dir/actualizacion/`: pesa decenas de MB y el instalador del sistema lo lee de un fichero) |
| `current_state(app)` → `UpdateStatus { supported, current, systemInstalls }` | `supported()` es `!cfg!(debug_assertions) && (bundle_type().is_some() || is_android())`: false en compilaciones de desarrollo y en binarios que no vienen de un instalador (Android no tiene tipo de paquete: el APK es su único paquete). `systemInstalls` es true en Android: el instalador del sistema pide confirmar y relanza la app, no hay «reiniciar» |
| `search(app, state)` → `Option<UpdateInfo>` | Construye el actualizador (con un hook `on_before_exit` que guarda el estado de la ventana), en Android pone el objetivo `android-<arq>` (`std::env::consts::ARCH`, es decir `android-aarch64`), llama a `check()`, guarda la actualización pendiente; si en Android ya está al día, borra un APK bajado antes. Devuelve `ErrorCode::Unsupported` si no es compatible. `UpdateInfo { version, current, notes, date, needs_permission }`; `needs_permission` es true cuando el tipo de paquete es `Deb` o `Rpm` |
| `download(state, cache, version, on_progress)` | Descarga el paquete de esa versión exacta (`AppUpdater::update(version)` devuelve `NotFound` si una comprobación posterior la sustituyó) informando de `(done, total)`; el plugin verifica la firma durante la descarga. En Android los bytes se escriben luego en `app_cache_dir/actualizacion/Tapete_<versión>.apk` (`apk_path`), tras vaciar esa carpeta (solo cabe un APK) |
| `install(app, state, version)` | Toma el paquete, ejecuta `update.install` dentro de `spawn_blocking` (la instalación de un `.deb`/`.rpm` espera la contraseña de `pkexec`), restaura la actualización pendiente si falla para que el usuario pueda reintentar (p. ej. contraseña cancelada) y, si tiene éxito, llama a `app.request_restart()` para que se ejecuten los eventos de salida y el plugin window-state guarde la ventana |
| `install_android` (privada) | El `install` de Android: busca el APK bajado de esa versión, **vuelve a comprobar la firma minisign** (`update.verify`) y se lo da a `android::install_apk`. Sin reinicio. El paquete se queda si la persona cancela el instalador del sistema, para poder pulsar Instalar otra vez. Si el sistema aún no deja a la app instalar paquetes, el plugin abre el ajuste de «instalar apps desconocidas» de la app y Rust contesta `Unsupported` con `reason: install_permission`: la persona lo permite, vuelve y pulsa Instalar otra vez |
| `error(e)` | Traduce los errores del plugin: los de red a `Network`; `ReleaseNotFound`/`TargetNotFound`/`TargetsNotFound` a `NotFound` (no hay `latest.json` en la última release, o no hay paquete para este tipo de instalador); `AuthenticationFailed` a `Cancelled`; `Io` a `Io`; el resto a `Internal` |

Método de instalación por tipo de instalador: el módulo documenta que descarga el paquete del instalador con el que se instaló la app (`.deb`, `.rpm`, AppImage, NSIS, MSI o `.app`) y verifica su firma. Los `.deb`/`.rpm` se instalan mediante `pkexec` (aviso de contraseña del sistema; `needs_permission`), y en Windows el instalador cierra la app por sí mismo y la relanza (de ahí el guardado del estado de la ventana en `on_before_exit`). **Deducido:** AppImage y el `.app` de macOS los sustituye `tauri-plugin-updater` en el sitio; la mecánica exacta vive dentro de ese plugin, no en este repositorio. En Android el plugin busca y descarga (con la firma comprobada) pero no instala: eso es cosa del instalador del sistema, como se ha dicho.

### Probar el actualizador en un emulador: `local-update`

La única feature de Cargo del crate de la app. Con ella, el actualizador lee el `latest.json` de la URL de `TAPETE_ACTUALIZAR_URL` (en ejecución o, si falta, el valor que había al compilar) en vez del de GitHub, de modo que un emulador (x86_64, de ahí el objetivo `android-x86_64`) puede actualizarse desde un fichero servido en la máquina de desarrollo. 🛑 Nunca se activa por defecto, ni en el CI, ni en el workflow, ni en `package.json`: un test (`test_feature_is_never_on_by_default`) lee `Cargo.toml`, `ci.yml`, `release.yml`, `package.json` y `tauri.conf.json` y falla si aparece la feature o un `default = [`. Sin ella no se puede cambiar la URL de actualizaciones en una compilación de release.

### Comandos `src-tauri/src/commands/updater.rs`

| Comando | Comportamiento |
|---|---|
| `update_status` | Devuelve `UpdateStatus` |
| `update_check` | Devuelve `Option<UpdateInfo>` |
| `update_download(version)` | Emite `update://progress` con `UpdateProgressEvent { done, total }` (`total` es 0 cuando el servidor no lo dice) |
| `update_install(version)` | **Guardas de ocupado**, las dos antes de hacer nada. Primero la partida: si `AppState::has_game()` (hay una sesión en `AppState.table`, aunque se esté en otra pestaña) devuelve `Busy` con `params.reason = "game_open"`, que `src/lib/errors.ts` (`REASONS.Busy.game_open`) enseña como «Hay una partida abierta: termínala o sal de la mesa para actualizar.». Después `AppState::is_busy()`: true mientras esté vivo cualquier guarda `RunningJob` de `AppState::start_job()` (exportar, resolver una lista, lote de OCR, lote de diseño, descargas, preparar una partida; véanse `commands/export.rs`, `cards.rs`, `identify.rs`, `design.rs`, `sources.rs`, `table.rs`, `net.rs`) o hay una partida abierta; ese `Busy` no lleva `reason` y sale con el general «Hay un trabajo en marcha; espera a que termine.». Test `app_is_busy_with_a_game`. Motivo: reiniciar en mitad de una exportación de PDF la perdería, y en mitad de una partida la cerraría bajo quien juega (queda guardada, pero la sesión se acaba) |

Los cuatro comandos están registrados en `src-tauri/src/lib.rs` y tipados en `src/lib/ipc.ts` (`update_status`, `update_check`, `update_download`, `update_install`; evento `update://progress`). `UpdateInfo`, `UpdateStatus` y `UpdateProgressEvent` los exporta ts-rs a `src/bindings/`.

## Lado del frontend

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> checking: search()
    checking --> upToDate: sin actualización
    checking --> available: encontrada
    checking --> idle: error (sin información)
    available --> downloading: download()
    downloading --> ready: paquete descargado
    downloading --> available: error
    ready --> installing: install()
    installing --> ready: error (reintentar)
    installing --> [*]: la app se reinicia
```

(`upToDate` es el paso `"up-to-date"`.)

### `src/stores/update-store.ts` (`useUpdate`)

Estado: `supported: boolean | null`, `current`, `step` (`"idle" | "checking" | "up-to-date" | "available" | "downloading" | "ready" | "installing"`), `info`, `progress` (0-100 o `null`), `error` (un `AppError` en bruto, traducido por `message`).

| Acción | Detalles |
|---|---|
| `start()` | Pregunta una vez a `update_status` y lo guarda; cualquier fallo significa no compatible |
| `search()` | No hace nada mientras está ocupado (`checking`, `downloading`, `installing`); si ya está `ready`, devuelve la información sin volver a buscar (un paquete descargado se conserva hasta el reinicio); si no, llama a `update_check` |
| `download()` | Solo desde `available`. Se suscribe a `update://progress` **antes** de llamar a `update_download`, lo convierte en porcentaje y se desuscribe en `finally` |
| `install()` | Solo desde `ready`. Llama a `saveNow()` (vuelca el autoguardado del mazo) **y luego** a `update_install`. Con la mesa abierta solo pone `onLeaveTable` y vuelve (véase «Actualizar con una partida abierta» más abajo). Si vuelve después de `update_install`, falló: el paso regresa a `ready` y se lanza el error. Si tiene éxito la app se reinicia y esto nunca vuelve |

### `src/features/shell/auto-update.tsx`

| Export | Comportamiento |
|---|---|
| `useAutoUpdate()` | Se monta una vez en `src/App.tsx`. Si la preferencia `autoUpdate` está activada (por defecto `true`, en `ui-store`), espera 8 s tras el arranque (`FIRST_CHECK_MS`, para que la app esté del todo levantada), luego ejecuta una ronda (`start`, `search`, `download`) y se repite cada 6 h (`CHECK_EVERY_MS`). Sin red o sin release, silencio |
| `useUpdateNotices()` | Se monta una vez en `App`. Se suscribe al store y muestra un toast con id `update`: un toast de carga con el porcentaje mientras descarga, un toast de éxito persistente con una acción «Reiniciar» cuando está lista (el texto cambia cuando se va a pedir contraseña) y un toast de error si falla la descarga. Funciona tanto con descargas automáticas como manuales |
| `UpdateButton()` | Botón de la barra superior visible solo cuando una versión está `ready` o `installing` |
| `UpdateDot()` | Puntito en el botón de Ajustes: ámbar y pulsante mientras descarga, color de acento cuando está lista |
| `useSettingsNotice()` | Texto del tooltip del botón de Ajustes |

### Android

El mismo store y las mismas pantallas sirven para Android, con `systemInstalls` cambiando las palabras y un paso: «Instalar» en vez de «Reiniciar» (acción del aviso, botón de Ajustes) y sin reinicio, así que cuando `update_install` vuelve el paso regresa a `ready` (el instalador del sistema está en pantalla; si la persona lo cancela puede pulsar Instalar otra vez). La primera vez, `Unsupported` con `install_permission` enseña su frase propia («Android necesita tu permiso para instalar la actualización: se ha abierto su ajuste. Permite instalar apps desde Tapete, vuelve y pulsa «Instalar» otra vez.»). Instalar con la mesa abierta sigue esperando a que se salga de la mesa (véase abajo); Rust también contesta `Busy` allí.

El flujo, de punta a punta: comprobar (el objetivo `android-aarch64` de `latest.json`) → bajar a `app_cache_dir/actualizacion/` con la firma minisign comprobada → Instalar → firma comprobada otra vez → instalador del sistema (tras el ajuste de «instalar apps desconocidas» la primera vez) → Android verifica que la clave de firma coincide y que el `versionCode` es mayor → la app se sustituye y se relanza. Android exige la misma clave de firma y un `versionCode` mayor; la firma de minisign es una segunda barrera. La biblioteca, las listas, el historial y la identidad de red sobreviven a una actualización (viven en la carpeta de datos de la app).

### El instalador fijo de Windows (`src/lib/first-update.ts`, `src/features/shell/first-update.tsx`)

La web ofrece siempre el `.exe` de **una** versión, no el de la última. Los instaladores no van firmados para Windows, y SmartScreen («Windows protegió su PC») solo se fía de un archivo sin firmar por cuánta gente ha ejecutado ese archivo exacto, así que cada versión empezaba de cero. La app compensa que sea antigua: `FirstUpdateGate` envuelve `<App />` en `main.tsx` y, en Windows, la actualiza **antes** de montarla.

| Caso (`decideFirstUpdate`) | Cuándo | Qué pasa |
|---|---|---|
| `fresh` | No hay nada nuestro en `localStorage` (`FRESH_INSTALL`, que se mira en `storage-keys.ts` porque es el primer módulo que se ejecuta) | Busca, descarga e instala sin preguntar. «Abrir sin actualizar», no tener conexión o cualquier fallo abren la app como está, y el bucle de siempre sigue |
| `older` | `tapete.lastVersion` es más nueva que esta versión: alguien desinstaló, conservó los datos y volvió a instalar el `.exe` fijo | Lo mismo, pero si no puede actualizarse **no** se abre sola: esta versión no conoce lo que escribió una más nueva y guardaría los decks sin ello. «Volver a intentarlo» o «Abrir igualmente» |
| `none` | Todo lo demás, y los otros sistemas | La app se abre al momento |

- Mientras dura, `App` no está montada: no se abre ningún deck ni corre el autoguardado.
- `runFirstUpdate` (`first-update-run.ts`) nunca espera para siempre: 10 s para la búsqueda, 30 s sin que se mueva el porcentaje y 60 s para que el instalador cierre la app (`LIMITS`). Si mientras tanto se abre la app, la descarga sigue y acaba en el aviso «Reiniciar» de siempre.
- `tapete.firstUpdateAttempt` apunta la versión que se va a instalar: si la app arranca otra vez sin tenerla, no lo intenta sola una segunda vez (se reiniciaría sin fin).
- Una versión más antigua nunca baja `tapete.lastVersion`.

### Control inteligente de aplicaciones: lo que el instalador fijo no arregla

El Control inteligente de aplicaciones (algunos equipos con Windows 11) es otro bloqueo. Pregunta a la nube de Microsoft por cada programa y, si no lo conoce, solo lo deja abrir con una firma válida de una autoridad de confianza. No hay botón para seguir ni excepción para un solo programa.

- El instalador fijo solo gana reputación para ese archivo. En cuanto Tapete se actualiza, su ejecutable es un archivo nuevo que nadie conoce, así que también se puede bloquear una copia ya instalada.
- Solo lo acaba un certificado de firma de código. Tiene que firmar el ejecutable y el desinstalador que van dentro del instalador, no solo el instalador.
- 🛑 Quien añada la firma: Tauri escribe el tipo de instalador en el ejecutable justo antes de empaquetarlo, y eso rompe una firma hecha antes; y `updater::supported()` depende de esa marca (`bundle_type()`). Se firma después de la marca, o la app deja de actualizarse sola. El `.sig` del actualizador se hace al final, sobre el instalador ya firmado.

🛑 Lo que esto pide a cada versión: la fija tiene que poder saltar directamente a la última. Por eso no pueden cambiar la clave de firma ni la dirección de `latest.json`, y **una migración no puede impedir que una versión anterior abra la base de datos** (`AppState::open` corre antes que la pantalla: si falla, la app no llega a actualizarse). Antes de una versión grande, prueba el salto desde el instalador fijo.

Qué versión es la fija lo dice `WINDOWS_INSTALLER_VERSION` en el servidor; tiene que ser una que lleve este código.

### Interacción con el cierre de la ventana

Cerrar la ventana mientras una actualización está `downloading` o `installing` pide confirmación (`ConfirmClose`, razón «Se está descargando o instalando una actualización.»; una actualización solo disponible o ya `ready` no cuenta). En sentido contrario, la guarda de cierre no bloquea actualizar: «Reiniciar y actualizar» guarda el mazo por su cuenta y reinicia desde Rust con `request_restart`, que no pasa por la petición de cierre de la ventana. Deducido: del comportamiento de Tauri; no se ha probado de extremo a extremo. Véase [Ajustes y shell](Ajustes-y-shell).

### Actualizar con una partida abierta

La instalación no se rechaza sin más: espera a que quien juega salga de la mesa y entonces se hace sola.

- `install()` no llama a `update_install` mientras la mesa está abierta (`useTable.isActive`): pone `onLeaveTable` y vuelve, sin error y sin reiniciar. `useUpdateNotices` enseña el toast «Se instalará al salir de la mesa.» y `UpdateButton` queda desactivado, con ese mismo texto de ayuda. Lo mismo pasa si la pantalla no sabía de la partida y Rust rechaza con `Busy` `reason: game_open`: el store toma ese rechazo como «espera» (`waitsForGame`), no como un fallo.
- Cuando se cierra la mesa (`useTable.isActive` pasa de verdadero a falso: `leave()` en `features/table/connection.ts` tras `table_leave`, tanto «Dejarla para luego» como «Terminarla», o que el anfitrión cierre la partida para un invitado), el mismo gancho vuelve a llamar a `install()`: guarda el mazo, instala y reinicia. Si eso falla, se enseña en un toast como cualquier error de instalación.
- Buscar y bajar no se bloquean: con la actualización automática encendida, la versión nueva se baja durante la partida y solo la instalación espera.
- La guarda de Rust se queda como red de seguridad (`update_install` sigue devolviendo `Busy` con `reason: game_open`, test `app_is_busy_with_a_game`): la app nunca se reinicia bajo una partida, aunque la pantalla lo pida a destiempo.
- Una repetición abierta desde el historial también vive en `AppState.table`, así que también retiene la instalación. Mirar una partida en red como espectador vive en `AppState.spectator`, que `has_game()` no mira, así que no la retiene.
- Deducido: una partida que acaba de terminar pero sigue en la mesa mantiene la instalación en espera, porque la mesa solo se cierra cuando quien juega sale de ella.

### `src/features/settings/updates.tsx`

`Updates` (tarjeta del diálogo de Ajustes): «Buscar ahora» (comprobación manual; si `autoUpdate` está activada también descarga), el interruptor de actualización automática, una línea de estado, «Descargar la X» cuando está `available`, «Reiniciar y actualizar» cuando está `ready`, una barra de progreso, el error traducido y las notas de la versión en un `ScrollArea`. Si `supported === false` explica que las actualizaciones solo existen en la app instalada. `RestartToUpdate` repite el botón de reinicio en la cabecera del diálogo. Probado por `src/stores/__tests__/update-store.test.ts`.

## Lista de comprobación operativa y trampas conocidas

| Situación | Qué hay que saber |
|---|---|
| Primera versión con actualizador | Las versiones anteriores a la 2.4.0 no tienen actualizador; los usuarios instalan la 2.4.0 a mano una vez |
| Falta `latest.json` en el borrador | Falta el secreto `TAURI_SIGNING_PRIVATE_KEY` o falló la compilación; `release.mjs` aborta en el paso 7 |
| Borrador sin publicar | Las apps instaladas no ven nada (el «latest» de GitHub ignora los borradores) |
| Actualizar con paquetes de Linux | `.deb`/`.rpm` necesitan `pkexec` y muestran el aviso de contraseña al reiniciar |
| Actualizar durante una exportación o con una partida abierta | `update_install` devuelve `Busy` (con partida, `reason: game_open` y su mensaje propio); con la mesa abierta la pantalla ni lo pide: la instalación espera y se hace al salir de la mesa (véase «Actualizar con una partida abierta» más arriba, [Mesa de juego](Mesa-de-juego)) |
| Compilaciones de desarrollo | `supported` es false; Ajustes dice que las actualizaciones solo están disponibles en la app instalada |
| Cambiar la clave o el endpoint | Rompe todas las copias instaladas; el test de guarda falla primero |
| Cuatro ficheros de versión | Mantenlos sincronizados; solo `release.mjs` debería cambiarlos |
| Ficheros en la versión | 19 con macOS, 13 sin él; `release.mjs` aborta si falta el APK o su `.sig` |
| Clave de Android perdida o cambiada | Nadie puede actualizar sobre una app instalada; reinstalar borra la biblioteca. Guarda el almacén de claves y su contraseña en dos sitios |
| El trabajo `android` falla la primera vez | Hasta entonces solo se había ejecutado en local: nombres de paquetes del SDK, caché de Gradle o los secretos son las causas habituales. Relanza solo el trabajo fallido y lee antes su registro. `pnpm release` sigue sin el APK cuando solo falla ese trabajo (paso 6) |
| Android y orígenes desconocidos | La primera actualización pide «instalar apps desconocidas» para la app (Tapete desde la 4.0.0, Proxy Builder antes); algunos fabricantes ponen el ajuste en otro sitio, y Play Protect puede decir «app no reconocida»: Instalar de todas formas |
| Instalar la 4.0.0 encima de Proxy Builder | Los instaladores quitan el paquete o la instalación vieja (véase «De Proxy Builder a Tapete»); los datos, la identidad y los enlaces se quedan. Compruébalo en cada sistema la primera vez |
| Lockfile y `packageManager` | Haz commit del lockfile con el `packageManager` con el que se generó, o la instalación (`--frozen-lockfile`) del CI de la versión falla |
| Trabajos de macOS cancelados sin pasos | GitHub no tenía ningún Mac libre; `release-macos-retry.yml` los relanza por su cuenta (véase «macOS va aparte») |
| Una versión publicada sin macOS | Normal durante un rato: se añade cuando termina. Si `release-macos` ha fallado de verdad, se arregla para la versión siguiente; los Mac se quedan en la que tienen |
| Relanzar trabajos fallidos | Los fallos transitorios de red en las entradas de la matriz se pueden relanzar en GitHub Actions; el borrador acumula lo que hayan subido las entradas |

## Véase también
- [Cambio de nombre a Tapete](Cambio-de-nombre-a-Tapete)

- [Tests y CI](Tests-y-CI), [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)
- [Ajustes y shell](Ajustes-y-shell), [Stores de estado](Stores-de-estado)
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Guía de usuario](Guía-de-usuario), [Mesa de juego](Mesa-de-juego), [Juego en línea](Juego-en-línea)
- [Móvil](Móvil)
