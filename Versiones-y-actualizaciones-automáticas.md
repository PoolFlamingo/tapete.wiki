# Versiones y actualizaciones automáticas

[English](Releases-and-Auto-Updates) · **Español**

Cómo se saca una versión (`pnpm release`), qué construye el workflow `release`, cómo se firman los instaladores para el actualizador de la app y cómo la app instalada encuentra, descarga e instala una versión más nueva. El actualizador vive en Rust (`src-tauri/src/actualizar.rs`, `commands/actualizar.rs`); el frontend solo lo maneja y muestra el progreso.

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
    S->>GH: pone las notas en el borrador y en latest.json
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

## El script de versiones

`scripts/release.mjs` (se ejecuta como `pnpm release <patch|minor|major|X.Y.Z> [opciones]`, necesita `git` y un `gh` autenticado). Opciones (las analiza `leerArgs` en `scripts/release-notas.mjs`):

| Opción | Efecto |
|---|---|
| `--dry` | Ejecuta las comprobaciones e imprime lo que pasaría; los problemas se convierten en avisos en vez de abortar |
| `--publicar` | Publica el borrador sin preguntar |
| `--notas "texto"` | Notas de la versión en línea |
| `--notas-fichero RUTA` | Notas de la versión desde un fichero Markdown |
| `--sin-notas` | Solo el texto fijo |

Solo se puede dar una de las tres opciones de notas. Sin ninguna, el script escribe una plantilla en `tmp/release-notas-v<versión>.md` (la plantilla es un comentario con la lista de commits desde la última etiqueta) y abre `$VISUAL`, `$EDITOR`, `nano`/`vi`, o `notepad` en Windows; unas notas vacías abortan antes de tocar nada.

Pasos, en orden:

1. **Comprobaciones**: `gh auth status`; las cuatro ubicaciones de la versión coinciden; la versión nueva es distinta y tiene la forma `X.Y.Z`; la rama es `main`; el árbol de trabajo está limpio; ningún commit por detrás ni por delante de `origin/main`; no existen la etiqueta `vX.Y.Z` ni una release de GitHub con esa etiqueta.
2. **Notas** (como arriba).
3. **Subir la versión** en cuatro sitios: `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` (la entrada del paquete `proxy-builder`). `versionActual()` se niega a empezar si no coinciden.
4. **Commit `Version X.Y.Z` y push de `main`.**
5. **Esperar a la ejecución de CI** de ese commit (`ci.yml`) y fallar si falla (`gh run watch --exit-status`, con la salida en directo para que la terminal no parezca colgada).
6. **Lanzar `release.yml`** sobre `main` y esperar (unos diez minutos).
7. **Validar el borrador**: debe ser un borrador, su `targetCommitish` debe ser igual al commit enviado y debe contener un recurso `latest.json` (si no, probablemente falta el secreto de firma).
8. **Poner las notas** en el borrador (`componer(notas)` añade el texto fijo) y **reescribir las `notes` de `latest.json`** con las notas reales (`notasDelActualizador`), y volver a subirlo con `--clobber`. El `latest.json` del propio workflow lleva el texto fijo, que no significa nada dentro de la app.
9. **Preguntar si publicar** (`s`/`si`/`y`/`yes`), o publicar directamente con `--publicar`. Publicar: `gh release edit vX --draft=false --latest`, lo que crea la etiqueta. Si lo rechazas, el script imprime el comando para publicar más tarde.

Ayudantes en `scripts/release-notas.mjs` (con tests unitarios en `scripts/__tests__/release-notas.test.mjs`, que no necesitan ni git ni gh): `leerArgs`, `limpiarNotas` (quita los comentarios `<!-- -->` y colapsa las líneas en blanco), `plantilla`, `componer` (las notas más `TEXTO_FIJO`, el texto que también pone `release.yml`), `notasDelActualizador` (lanza una excepción si el JSON no es de la versión esperada o no tiene `platforms`).

Retomar una versión a medias: **Deducido:** como cada paso posterior al push es una operación `gh` separada, una versión interrumpida se puede terminar a mano desde el borrador (`gh release edit`, subiendo un `latest.json` corregido); el script no tiene una opción para retomar. El lockfile debe ir en el mismo commit que el cambio de `packageManager`, según la práctica de releases del repositorio.

Las notas de la versión se escriben en inglés («What's changed since X»).

## El workflow `release`

`.github/workflows/release.yml`; matriz de cuatro entradas (`fail-fast: false`):

| Entrada | Produce |
|---|---|
| `ubuntu-22.04` | `.deb`, `.rpm`, AppImage (targets de paquete de Tauri `all`) |
| `windows-latest` | Instaladores NSIS y MSI |
| `macos-latest` con `--target aarch64-apple-darwin` | Paquete `.app` para Apple Silicon (y DMG) |
| `macos-latest` con `--target x86_64-apple-darwin` | Paquete `.app` para Intel (y DMG) |

`tauri-apps/tauri-action@v0` construye cada entrada y la sube a una release **borrador** llamada `Proxy Builder v__VERSION__` con la etiqueta `v__VERSION__`. Entorno: `GITHUB_TOKEN`, `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (la clave no tiene contraseña; el secreto puede estar vacío). Sin el secreto de la clave privada `tauri build` falla, porque `bundle.createUpdaterArtifacts` es `true`.

Con `createUpdaterArtifacts`, cada instalador recibe un fichero `.sig` de minisign, y tauri-action fusiona una entrada por instalador en `latest.json`, con claves como `linux-x86_64-deb`, `windows-x86_64-nsis`, `darwin-aarch64-app` (nombradas en el comentario del workflow). El actualizador elige la entrada que corresponde al tipo de instalador del que salió el binario en ejecución.

## Modelo de firma

- Una **clave privada minisign** firma cada paquete en el momento de construirlo. Vive solo en la máquina del mantenedor y en el secreto del repositorio `TAURI_SIGNING_PRIVATE_KEY`.
- La **clave pública** correspondiente está incrustada en `src-tauri/tauri.conf.json`, en `plugins.updater.pubkey` (base64 del fichero de clave pública de minisign).
- **Consecuencia:** si se pierde la clave privada, las versiones instaladas rechazarán todas las actualizaciones futuras, porque solo confían en esa clave pública. Trátala como irremplazable y haz una copia de seguridad.
- `requireSignedVersion: true` hace que la firma incluya la versión (lo escribe `tauri build`). Así, un atacante no puede anunciar una versión más nueva sirviendo un paquete firmado más antiguo.
- El test de Rust `la_configuracion_del_actualizador_es_valida` (`src-tauri/src/actualizar.rs`) fija estos ajustes, véase [Tests y CI](Tests-y-CI).

## Configuración del actualizador

De `src-tauri/tauri.conf.json`:

| Clave | Valor |
|---|---|
| `bundle.createUpdaterArtifacts` | `true` |
| `plugins.updater.endpoints` | `https://github.com/PoolFlamingo/proxy-builder/releases/latest/download/latest.json` |
| `plugins.updater.pubkey` | clave pública minisign (base64) |
| `plugins.updater.requireSignedVersion` | `true` |
| `plugins.updater.windows.installMode` | `passive` |

El plugin se registra en `src-tauri/src/lib.rs` (`tauri_plugin_updater::Builder::new().build()`) y el estado `Actualizador` se gestiona (`.manage`) ahí. **No** se expone al webview: `src-tauri/capabilities/default.json` no tiene permiso del actualizador, así que la página no puede llamar al plugin, solo a los cuatro comandos de la app. Esto sigue la regla de que todo el trabajo de red lo hace Rust ([Arquitectura](Arquitectura)).

## Lado de Rust

### Módulo `src-tauri/src/actualizar.rs`

| Elemento | Papel |
|---|---|
| `Actualizador` | Estado gestionado: `Mutex<Option<Pendiente>>`, donde `Pendiente { update: Update, paquete: Option<Vec<u8>> }` guarda la actualización encontrada y, una vez descargado, los bytes del paquete |
| `estado(app)` → `ActualizacionEstado { soportada, actual }` | `soportada()` es `!cfg!(debug_assertions) && tauri::utils::platform::bundle_type().is_some()`: false en compilaciones de desarrollo y en binarios que no vienen de un instalador |
| `buscar(app, estado)` → `Option<ActualizacionInfo>` | Construye el actualizador (con un hook `on_before_exit` que guarda el estado de la ventana), llama a `check()`, guarda la actualización pendiente. Devuelve `ErrorCode::Unsupported` si no es compatible. `ActualizacionInfo { version, actual, notas, fecha, pide_permiso }`; `pide_permiso` es true cuando el tipo de paquete es `Deb` o `Rpm` |
| `bajar(estado, version, al_avanzar)` | Descarga el paquete de esa versión exacta (`Actualizador::update(version)` devuelve `NotFound` si una comprobación posterior la sustituyó) informando de `(hecho, total)`; el plugin verifica la firma durante la descarga |
| `instalar(app, estado, version)` | Toma el paquete, ejecuta `update.install` dentro de `spawn_blocking` (la instalación de un `.deb`/`.rpm` espera la contraseña de `pkexec`), restaura la actualización pendiente si falla para que el usuario pueda reintentar (p. ej. contraseña cancelada) y, si tiene éxito, llama a `app.request_restart()` para que se ejecuten los eventos de salida y el plugin window-state guarde la ventana |
| `error(e)` | Traduce los errores del plugin: los de red a `Network`; `ReleaseNotFound`/`TargetNotFound`/`TargetsNotFound` a `NotFound` (no hay `latest.json` en la última release, o no hay paquete para este tipo de instalador); `AuthenticationFailed` a `Cancelled`; `Io` a `Io`; el resto a `Internal` |

Método de instalación por tipo de instalador: el módulo documenta que descarga el paquete del instalador con el que se instaló la app (`.deb`, `.rpm`, AppImage, NSIS, MSI o `.app`) y verifica su firma. Los `.deb`/`.rpm` se instalan mediante `pkexec` (aviso de contraseña del sistema; `pide_permiso`), y en Windows el instalador cierra la app por sí mismo y la relanza (de ahí el guardado del estado de la ventana en `on_before_exit`). **Deducido:** AppImage y el `.app` de macOS los sustituye `tauri-plugin-updater` en el sitio; la mecánica exacta vive dentro de ese plugin, no en este repositorio.

### Comandos `src-tauri/src/commands/actualizar.rs`

| Comando | Comportamiento |
|---|---|
| `update_status` | Devuelve `ActualizacionEstado` |
| `update_check` | Devuelve `Option<ActualizacionInfo>` |
| `update_download(version)` | Emite `update://progress` con `ActualizacionProgressEvent { hecho, total }` (`total` es 0 cuando el servidor no lo dice) |
| `update_install(version)` | **Guardas de ocupado**, las dos antes de hacer nada. Primero la partida: si `AppState::hay_partida()` (hay una sesión en `AppState.mesa`, aunque se esté en otra pestaña) devuelve `Busy` con `params.motivo = "partida"`, que `src/lib/errores.ts` (`MOTIVOS.Busy.partida`) enseña como «Hay una partida abierta: termínala o sal de la mesa para actualizar.». Después `AppState::ocupado()`: true mientras esté vivo cualquier guarda `TrabajoEnMarcha` de `AppState::trabajo()` (exportar, resolver una lista, lote de OCR, lote de diseño, descargas, preparar una partida o una sala; véanse `commands/export.rs`, `cards.rs`, `identify.rs`, `diseno.rs`, `fuentes.rs`, `mesa.rs`, `red.rs`, `salas.rs`) o hay una partida abierta; ese `Busy` no lleva `motivo` y sale con el general «Hay un trabajo en marcha; espera a que termine.». Test `con_partida_la_app_esta_ocupada`. Motivo: reiniciar en mitad de una exportación de PDF la perdería, y en mitad de una partida la cerraría bajo quien juega (queda guardada, pero la sesión se acaba) |

Los cuatro comandos están registrados en `src-tauri/src/lib.rs` y tipados en `src/lib/ipc.ts` (`update_status`, `update_check`, `update_download`, `update_install`; evento `update://progress`). `ActualizacionInfo`, `ActualizacionEstado` y `ActualizacionProgressEvent` los exporta ts-rs a `src/bindings/`.

## Lado del frontend

```mermaid
stateDiagram-v2
    [*] --> inactiva
    inactiva --> buscando: buscar()
    buscando --> alDia: sin actualización
    buscando --> disponible: encontrada
    buscando --> inactiva: error (sin información)
    disponible --> bajando: bajar()
    bajando --> lista: paquete descargado
    bajando --> disponible: error
    lista --> instalando: instalar()
    instalando --> lista: error (reintentar)
    instalando --> [*]: la app se reinicia
```

(`alDia` es el paso `"al-dia"`.)

### `src/stores/actualizacion-store.ts` (`useActualizacion`)

Estado: `soportada: boolean | null`, `actual`, `paso` (`"inactiva" | "buscando" | "al-dia" | "disponible" | "bajando" | "lista" | "instalando"`), `info`, `progreso` (0-100 o `null`), `error` (un `AppError` en bruto, traducido por `mensaje`).

| Acción | Detalles |
|---|---|
| `iniciar()` | Pregunta una vez a `update_status` y lo guarda; cualquier fallo significa no compatible |
| `buscar()` | No hace nada mientras está ocupado (`buscando`, `bajando`, `instalando`); si ya está `lista`, devuelve la información sin volver a buscar (un paquete descargado se conserva hasta el reinicio); si no, llama a `update_check` |
| `bajar()` | Solo desde `disponible`. Se suscribe a `update://progress` **antes** de llamar a `update_download`, lo convierte en porcentaje y se desuscribe en `finally` |
| `instalar()` | Solo desde `lista`. Llama a `guardarAhora()` (vuelca el autoguardado del mazo) **y luego** a `update_install`. Con la mesa abierta solo pone `alSalirDeLaMesa` y vuelve (véase «Actualizar con una partida abierta» más abajo). Si vuelve después de `update_install`, falló: el paso regresa a `lista` y se lanza el error. Si tiene éxito la app se reinicia y esto nunca vuelve |

### `src/features/shell/actualizacion-automatica.tsx`

| Export | Comportamiento |
|---|---|
| `useActualizacionAutomatica()` | Se monta una vez en `src/App.tsx`. Si la preferencia `actualizarSola` está activada (por defecto `true`, en `ui-store`), espera 8 s tras el arranque (`PRIMERA_MS`, para que la app esté del todo levantada), luego ejecuta una ronda (`iniciar`, `buscar`, `bajar`) y se repite cada 6 h (`CADA_MS`). Sin red o sin release, silencio |
| `useAvisosActualizacion()` | Se monta una vez en `App`. Se suscribe al store y muestra un toast con id `actualizacion`: un toast de carga con el porcentaje mientras descarga, un toast de éxito persistente con una acción «Reiniciar» cuando está lista (el texto cambia cuando se va a pedir contraseña) y un toast de error si falla la descarga. Funciona tanto con descargas automáticas como manuales |
| `BotonActualizar()` | Botón de la barra superior visible solo cuando una versión está `lista` o `instalando` |
| `PuntoActualizacion()` | Puntito en el botón de Ajustes: ámbar y pulsante mientras descarga, color de acento cuando está lista |
| `useAvisoAjustes()` | Texto del tooltip del botón de Ajustes |

### Interacción con el cierre de la ventana

Cerrar la ventana mientras una actualización está `bajando` o `instalando` pide confirmación (`ConfirmarCierre`, razón «Se está descargando o instalando una actualización.»; una actualización solo disponible o ya `lista` no cuenta). En sentido contrario, la guarda de cierre no bloquea actualizar: «Reiniciar y actualizar» guarda el mazo por su cuenta y reinicia desde Rust con `request_restart`, que no pasa por la petición de cierre de la ventana. Deducido: del comportamiento de Tauri; no se ha probado de extremo a extremo. Véase [Ajustes y shell](Ajustes-y-shell).

### Actualizar con una partida abierta

La instalación no se rechaza sin más: espera a que quien juega salga de la mesa y entonces se hace sola.

- `instalar()` no llama a `update_install` mientras la mesa está abierta (`useMesa.activa`): pone `alSalirDeLaMesa` y vuelve, sin error y sin reiniciar. `useAvisosActualizacion` enseña el toast «Se instalará al salir de la mesa.» y `BotonActualizar` queda desactivado, con ese mismo texto de ayuda. Lo mismo pasa si la pantalla no sabía de la partida y Rust rechaza con `Busy` `motivo: partida`: el store toma ese rechazo como «espera» (`esperaALaPartida`), no como un fallo.
- Cuando se cierra la mesa (`useMesa.activa` pasa de verdadero a falso: `salir()` en `features/mesa/conexion.ts` tras `mesa_salir`, tanto «Dejarla para luego» como «Terminarla», o que el anfitrión cierre la partida para un invitado), el mismo gancho vuelve a llamar a `instalar()`: guarda el mazo, instala y reinicia. Si eso falla, se enseña en un toast como cualquier error de instalación.
- Buscar y bajar no se bloquean: con la actualización automática encendida, la versión nueva se baja durante la partida y solo la instalación espera.
- La guarda de Rust se queda como red de seguridad (`update_install` sigue devolviendo `Busy` con `motivo: partida`, test `con_partida_la_app_esta_ocupada`): la app nunca se reinicia bajo una partida, aunque la pantalla lo pida a destiempo.
- Una repetición abierta desde el historial también vive en `AppState.mesa`, así que también retiene la instalación. Mirar una partida en red como espectador vive en `AppState.mirada`, que `hay_partida()` no mira, así que no la retiene.
- Deducido: una partida que acaba de terminar pero sigue en la mesa mantiene la instalación en espera, porque la mesa solo se cierra cuando quien juega sale de ella.

### `src/features/settings/actualizaciones.tsx`

`Actualizaciones` (tarjeta del diálogo de Ajustes): «Buscar ahora» (comprobación manual; si `actualizarSola` está activada también descarga), el interruptor de actualización automática, una línea de estado, «Descargar la X» cuando está `disponible`, «Reiniciar y actualizar» cuando está `lista`, una barra de progreso, el error traducido y las notas de la versión en un `ScrollArea`. Si `soportada === false` explica que las actualizaciones solo existen en la app instalada. `ReiniciarParaActualizar` repite el botón de reinicio en la cabecera del diálogo. Probado por `src/stores/__tests__/actualizacion-store.test.ts`.

## Lista de comprobación operativa y trampas conocidas

| Situación | Qué hay que saber |
|---|---|
| Primera versión con actualizador | Las versiones anteriores a la 2.4.0 no tienen actualizador; los usuarios instalan la 2.4.0 a mano una vez |
| Falta `latest.json` en el borrador | Falta el secreto `TAURI_SIGNING_PRIVATE_KEY` o falló la compilación; `release.mjs` aborta en el paso 7 |
| Borrador sin publicar | Las apps instaladas no ven nada (el «latest» de GitHub ignora los borradores) |
| Actualizar con paquetes de Linux | `.deb`/`.rpm` necesitan `pkexec` y muestran el aviso de contraseña al reiniciar |
| Actualizar durante una exportación o con una partida abierta | `update_install` devuelve `Busy` (con partida, `motivo: partida` y su mensaje propio); con la mesa abierta la pantalla ni lo pide: la instalación espera y se hace al salir de la mesa (véase «Actualizar con una partida abierta» más arriba, [Mesa de juego](Mesa-de-juego)) |
| Compilaciones de desarrollo | `soportada` es false; Ajustes dice que las actualizaciones solo están disponibles en la app instalada |
| Cambiar la clave o el endpoint | Rompe todas las copias instaladas; el test de guarda falla primero |
| Cuatro ficheros de versión | Mantenlos sincronizados; solo `release.mjs` debería cambiarlos |
| Lockfile y `packageManager` | Haz commit del lockfile con el `packageManager` con el que se generó, o la instalación (`--frozen-lockfile`) del CI de la versión falla |
| Relanzar trabajos fallidos | Los fallos transitorios de red en las entradas de la matriz se pueden relanzar en GitHub Actions; el borrador acumula lo que hayan subido las entradas |

## Véase también

- [Tests y CI](Tests-y-CI), [Preparación del entorno de desarrollo](Preparación-del-entorno-de-desarrollo)
- [Ajustes y shell](Ajustes-y-shell), [Stores de estado](Stores-de-estado)
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Capa de aplicación Rust](Capa-de-aplicación-Rust)
- [Guía de usuario](Guía-de-usuario), [Mesa de juego](Mesa-de-juego), [Juego en línea](Juego-en-línea)
