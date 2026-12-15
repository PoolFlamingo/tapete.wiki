# Preparación del entorno de desarrollo

[English](Development-Setup) · **Español**

Cómo compilar, ejecutar y comprobar Tapete desde el código fuente: requisitos previos, la política de pnpm, todos los scripts de `package.json`, la estructura del repositorio, el flujo de bindings de ts-rs, notas sobre WebKitGTK, los git hooks y las reglas de formato y lint.

Para saber qué hacen las comprobaciones en CI véase [Tests y CI](Tests-y-CI); para las reglas de código, [Convenciones](Convenciones).

## Requisitos previos

| Herramienta | Versión | Fuente de verdad |
|---|---|---|
| Node.js | 22 o posterior | `engines.node` de `package.json`; CI usa Node 22 |
| pnpm | 12 o posterior; la versión exacta está fijada en `packageManager` (`pnpm@12.14.0`) | `package.json`; npm **no** está soportado |
| Rust (stable) | 1.92 o posterior (`rust-version` en `src-tauri/Cargo.toml`, `crates/tapete-core/Cargo.toml` y `crates/table_engine/Cargo.toml`) | CI usa la última stable con `clippy` y `rustfmt` |
| Bibliotecas del sistema de Tauri (Linux) | WebKitGTK 4.1 y compañía | véase abajo |
| JDK 21, SDK de Android (plataforma 37, build-tools 36), NDK 28.2 (opcional) | Solo para compilar para Android; véase [Android](#android) | `scripts/android-env.sh`, `.github/workflows/release.yml` |
| Requisitos de Tauri (Windows, macOS) | los estándar de Tauri 2 (WebView2, herramientas de compilación MSVC / herramientas de línea de comandos de Xcode) | Deducido de los valores por defecto de Tauri 2; el repositorio no los fija |

Paquetes de Linux (Debian/Ubuntu), de `README.md`:

```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev \
  libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

CI (`.github/workflows/ci.yml`) instala `libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf` en `ubuntu-22.04` (con caché, véase [Tests y CI](Tests-y-CI)). El crate de la app enlaza GTK/WebKit, así que `cargo test`/`clippy` de todo el workspace necesitan esas bibliotecas aunque nunca abras una ventana; los crates puros por sí solos (`cargo test -p tapete-core`, `cargo test -p table_engine`) no.

Nota: aunque `libssl-dev` está en la lista del README (el conjunto habitual de Tauri), el árbol de dependencias no debe contener **nada de OpenSSL**: `reqwest` se compila con `default-features = false` y `rustls`, y CI falla si `cargo tree -i openssl` encuentra algo (véase [Tests y CI](Tests-y-CI)).

## Inicio rápido

```bash
pnpm install
pnpm tauri dev
```

`pnpm tauri dev` ejecuta `beforeDevCommand` (`pnpm dev`, es decir, Vite en el **puerto 1520**, `strictPort: true`: falla en vez de elegir otro puerto; `build.devUrl` de `tauri.conf.json` apunta al mismo puerto) y compila la app de Rust. La primera compilación de Rust tarda varios minutos. A Vite se le dice que no vigile `src-tauri/` (de eso se encarga Cargo); con `TAURI_DEV_HOST` definido escucha en ese host con HMR en el puerto siguiente, 1521 (para desarrollo móvil/remoto; véase `vite.config.ts`). El puerto es el 1520 y no el 1420 de fábrica de Tauri porque el 1420 choca con otro proyecto en el mismo equipo. `TAPETE_PUERTO=<puerto>` lo cambia (HMR va a `<puerto>+1`); Tauri sigue cargando el `devUrl` de `tauri.conf.json`, así que hay que pasárselo también: `TAPETE_PUERTO=1530 pnpm tauri dev --config '{"build":{"devUrl":"http://localhost:1530"}}'`. Para ver el diseño de móvil o de tableta en escritorio sin emulador, arranca el servidor de desarrollo con `VITE_TAPETE_FORMATO=phone` o `VITE_TAPETE_FORMATO=tablet` (solo se respeta en desarrollo, `import.meta.env.DEV`; `src/lib/form-factor.ts`): el diseño se elige por el ancho de la ventana y por el tacto, y la ventana de escritorio tiene un ancho mínimo de 960 px, así que sin la variable el diseño de móvil nunca se vería ahí.

`pnpm tauri build` produce instaladores para la plataforma actual (`bundle.targets: "all"` en `src-tauri/tauri.conf.json`); firmar para el actualizador necesita la clave privada en el entorno, véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

## La política de pnpm

La configuración de pnpm 11+ vive en `pnpm-workspace.yaml`, no en `package.json`:

| Clave | Valor | Motivo |
|---|---|---|
| `minimumReleaseAge` | `1440` (minutos) | Solo instala versiones de paquetes publicadas hace al menos un día. Es el valor por defecto de pnpm 11; está escrito para que todas las máquinas (sandbox en la nube, portátil del mantenedor) resuelvan igual. Un lockfile generado sin la espera llegó a contener versiones publicadas horas antes y el propio `pnpm install` del mantenedor lo rechazó. |
| `allowBuilds` | `esbuild: true` | La única dependencia a la que se permite ejecutar un script de instalación. |

Reglas que se derivan de esto:

- Regenera `pnpm-lock.yaml` **con la versión de pnpm de `packageManager`**. Un lockfile hecho con pnpm 10 se salta la regla de antigüedad y puede traer versiones recién publicadas.
- CI instala con `pnpm install --frozen-lockfile` (tanto `ci.yml` como `release.yml`).
- Biome ignora `pnpm-lock.yaml` y lint-staged lo excluye del formateo de JSON.

## Scripts

Todos de `package.json`:

| Script | Ejecuta | Uso |
|---|---|---|
| `pnpm dev` | `vite` | Solo el servidor de desarrollo del frontend (Tauri lo llama por ti) |
| `pnpm build` | `tsc && vite build` | Comprueba tipos y empaqueta en `dist/` (`frontendDist`) |
| `pnpm preview` | `vite preview` | Sirve el paquete construido |
| `pnpm tauri` | `tauri` | CLI de Tauri (`pnpm tauri dev`, `pnpm tauri build`, `pnpm tauri icon`) |
| `pnpm bindings` | `cargo test --manifest-path src-tauri/Cargo.toml --workspace export_bindings` | Regenera `src/bindings/*.ts` a partir de los tipos de Rust (véase abajo) |
| `pnpm check` | `check:types`, `test`, `check:biome`, `check:title`, `check:touch`, `i18n`, `check:icons`, `check:knip` en ese orden | Todo lo barato del frontend |
| `pnpm check:types` | `tsc --noEmit` | Comprobación de tipos |
| `pnpm test` | `vitest run` | Tests unitarios del frontend y de los scripts |
| `pnpm check:biome` | `biome check .` | Lint + comprobación de formato |
| `pnpm check:title` | `node scripts/no-native-title.mjs` | Falla ante atributos `title=` nativos |
| `pnpm check:touch` | `node scripts/no-hover-only.mjs` | Falla ante manejadores solo de ratón sin un comentario `// touch:` (véase [Tests y CI](Tests-y-CI)) |
| `pnpm i18n` | `node scripts/check-translations.mjs` | Falla si a algún idioma de la interfaz le falta una traducción o no le cuadran los marcadores o los plurales; `node scripts/check-translations.mjs --detail` lista además los avisos (véase [Tests y CI](Tests-y-CI)) |
| `pnpm icons` / `pnpm check:icons` | `node scripts/bundle-icons.mjs` (`--check`) | Regenera `src/lib/icons/bundled.ts` a partir de los ids de Iconify escritos en `src/` / falla si no está al día (véase [Iconos](Iconos)) |
| `pnpm check:knip` | `knip` | Ficheros y dependencias sin usar |
| `pnpm check:clippy` | `cargo clippy --manifest-path src-tauri/Cargo.toml --workspace --all-targets -- -D warnings` | Lints de Rust; los avisos son errores |
| `pnpm check:clippy-android` | `bash -c '. scripts/android-env.sh && cargo clippy --manifest-path src-tauri/Cargo.toml --lib --target aarch64-linux-android -- -D warnings'` | Los mismos lints en las ramas solo de Android (necesita el entorno de Android de abajo) |
| `pnpm check:rust-fmt` | `cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check` | Comprobación del formato de Rust |
| `pnpm test:rust` | `cargo test --manifest-path src-tauri/Cargo.toml --workspace` | Todos los tests de Rust (app, `tapete-core`, `table_engine`) |
| `pnpm format` | `biome format --write .` | Reformatea los ficheros del frontend |
| `pnpm release` | `node scripts/release.mjs` | Saca una versión (véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)) |
| `pnpm prepare` | `husky` | Instala los git hooks con `pnpm install` |

## Estructura del repositorio

```mermaid
flowchart LR
    root["raíz del repo"] --> src["src/ (React + TypeScript)"]
    root --> st["src-tauri/ (workspace de Rust)"]
    root --> sc["scripts/ (herramientas de Node)"]
    root --> gh[".github/workflows"]
    root --> dc["docs/"]
    st --> app["src/ (crate de la app: tapete_lib)"]
    st --> core["crates/tapete-core (crate puro)"]
    st --> table["crates/table_engine (motor puro de la mesa)"]
    st --> as["assets/ (pack de marcos de la casa, letras, manifiestos JSON)"]
```

| Ruta | Responsabilidad |
|---|---|
| `src/features/<área>/` | Una carpeta por área de la interfaz: `decklist`, `preview`, `export`, `variants`, `card-editor`, `library`, `stats`, `set-browser`, `settings`, `shell`, `design`, `search`, `recognize`, `tutorial`, `table` (mesa de juego), `friends` (amigos y mensajes), `transfer` (enviar y recibir decks entre equipos) (véase [Arquitectura del frontend](Arquitectura-del-frontend)) |
| `src/stores/` | Stores de Zustand: `deck-store`, `plan-store`, `ui-store`, `job-store`, `update-store`, `editing-store`, `originals-store`, y para la mesa de juego y el juego en línea `table-store`, `live-store`, `chat-store`, `replay-store`, `net-store`, `friends-store`, además de `search-store`, `recognize-store`, `icons-store` (véase [Stores de estado](Stores-de-estado)) |
| `src/lib/` | `ipc.ts` (la única puerta hacia Rust), `jobs.ts`, `image-url.ts`, `dialogs.ts`, `errors.ts`, `stored-prefs.ts` (las preferencias que guardó la 4.1), utilidades de temas y las del móvil: `form-factor.ts`, `platform.ts`, `back.ts`, `lifecycle.ts`, `keyboard.ts`, `scanner.ts`, `long-press.ts` ([Móvil](Móvil)) |
| `src/components/` | Componentes compartidos y las primitivas de `ui/` (estilo shadcn, Radix) |
| `src/i18n/` | Diccionarios de la interfaz, una carpeta por código de idioma con un fichero por área, más el traductor y el cargador perezoso (véase [Internacionalización](Internacionalización)) |
| `src/bindings/` | Tipos de TypeScript **generados** desde Rust (no se editan; excluidos de Biome y de Knip) |
| `src/lib/icons/bundled.ts` | **Generado** por `pnpm icons`: los iconos de Iconify que el código escribe tal cual (no se edita; excluido de Biome) |
| `src/themes.css`, `src/index.css`, `src/styles/`, `src/fonts.css` | Tokens de temas y CSS global (excluidos de Biome) |
| `src-tauri/src/` | Crate de la app: `lib.rs` (solo arranque y registro de comandos), `commands/<área>.rs`, `store/`, `scryfall/`, `sources/`, `design/`, `recognize/`, `table/` (la capa de la app de la mesa de juego), `net/` (juego en línea: nodo de iroh, protocolo, identidad, perfiles, traspaso del anfitrión), `friends/` (amigos y mensajes con el servidor de Tapete), `deep_link.rs` (enlaces `tapete://` y `proxybuilder://`, y los enlaces de la web que se comparten), `transfer/` (pasar decks entre equipos), `tls.rs`, `lifecycle.rs`, `android.rs`, `file_access.rs`, `open_file.rs` (la capa móvil), `ocr.rs`, `updater.rs`, `themes.rs`, `error.rs`, `state.rs`, `jobs.rs`, `protocol.rs`, `logging.rs`, `data_folders.rs` (las carpetas de datos que la 4.1 nombraba en español), `compat_4_1.rs` (tests de que los datos escritos por la 4.1.1 se siguen leyendo) (véase [Capa de aplicación Rust](Capa-de-aplicación-Rust)) |
| `src-tauri/crates/tapete-core/` | Núcleo puro: `decklist`, `layout`, `imaging`, `pdf`, `stats`, `design`, `photo`, `seal.rs`, `share.rs`, `icon.rs`, `model.rs`, `paper.rs`, `units.rs`. Sin Tauri, sin red, sin base de datos. Tiene los tests dorados en `tests/` |
| `src-tauri/crates/table_engine/` | Motor puro de la mesa de juego: la partida, sus acciones, el azar y lo que ve cada jugador. Sin Tauri, sin red. Tests en `tests/` (véase [Tests y CI](Tests-y-CI)) |
| `src-tauri/assets/` | Recursos incluidos y manifiestos, p. ej. `free-fonts.json`, `downloadable-packs.json`, `cjk-fonts.json` |
| `src-tauri/capabilities/` | Permisos de Tauri de la ventana principal: `default.json` (incluido `core:window:allow-destroy`, que necesita la guarda de cierre; sin permiso `fs`, todo el acceso a disco pasa por comandos de Rust), `desktop.json` (solo escritorio: estado de la ventana) y `mobile.json` (móviles: la cámara del QR) |
| `src-tauri/plugins/android-extra/` | El plugin de Tauri propio del proyecto para lo que solo hace Android, con su Kotlin; miembro del workspace |
| `src-tauri/gen/android/` | El proyecto de Android (Gradle), versionado; el `keystore.properties` de dentro lo ignora git |
| `scripts/` | `check-translations.mjs`, `no-native-title.mjs`, `release.mjs`, `release-notes.mjs`, `printed-types.mjs` (regenera `crates/tapete-core/assets/printed-types.json` desde Scryfall, las líneas de tipo impresas por idioma; se ejecuta a mano cuando un set añade tipos, necesita red y tarda unos diez minutos por idioma por el límite de ritmo de Scryfall), `bundle-icons.mjs` (`pnpm icons`: los iconos de Iconify incluidos, véase [Iconos](Iconos)), `emoji-noto.mjs` (copia a `src/assets/emoji/` las imágenes de Noto Color Emoji que usa la interfaz; se ejecuta a mano, con red o con `--from <clon>`, y pide `inkscape` en el `PATH` solo cuando un SVG pasa de 64 KB y hay que pasarlo a PNG), `android-env.sh` (el entorno de Android), `i18n-add.py` (añade cadenas a los 15 diccionarios sin pisarse), `no-hover-only.mjs` (`pnpm check:touch`), `__tests__/`, `app-icon.py` (termina el icono de la app después de `pnpm tauri icon`, véase «El icono de la app») y `generic-back.py` (genera el reverso genérico de carta con Pillow; se ejecuta a mano) |
| `docs/` | `frame-packs.md` (formato de los packs de marcos) y `screenshots/` (capturas del README; `en/` para las inglesas) |
| `.github/workflows/` | `ci.yml`, `release.yml`, `audit.yml` |

`src-tauri/Cargo.toml` define el workspace (`members = [".", "crates/tapete-core", "crates/table_engine", "plugins/android-extra"]`) y los perfiles. La biblioteca de la app se llama `tapete_lib` (el sufijo `_lib` evita un choque de nombres con el binario en Windows).

## El icono de la app

El icono es el logo de la app, el mismo que el de la web: una mano que juega una carta (`game-icons:card-play` de Iconify, de game-icons.net con licencia CC BY 3.0, que pide atribución) sobre un cuadrado redondeado verde paño. Las fuentes son dos SVG en `src-tauri/icons/`: `logo.svg` (el icono entero) y `logo-foreground.svg` (solo el dibujo, dentro de la zona segura de 66 dp, para el primer plano del icono adaptable de Android). Dentro de la app el mismo logo es `<Logo>` (`src/components/logo.tsx`), pintado con los colores de la marca, que no siguen el tema.

Cuando cambie el diseño, se rehace a mano en tres pasos:

```bash
(cd src-tauri && cargo run -p tapete-core --example icon)   # logo-1024.png e logo-foreground-1024.png
pnpm tauri icon src-tauri/icons/logo-1024.png               # todos los tamaños de desktop y Android
python3 scripts/app-icon.py                                     # icono adaptable de Android, quita icons/ios/
```

- El ejemplo `icon` (`src-tauri/crates/tapete-core/examples/icon.rs`) pinta los SVG con `resvg`, que ya es dependencia de `tapete-core`, así que el icono no depende de un programa del sistema que pinte SVG y quizá trate los degradados de otra forma. Quita el premultiplicado del alfa antes de guardar el PNG.
- `tauri icon` pone como primer plano adaptable de Android el icono entero (con su cuadrado redondeado) sobre fondo blanco; la máscara del lanzador recortaría entonces un cuadrado dentro de una forma blanca. `scripts/app-icon.py` cambia el PNG de primer plano de cada densidad por solo el dibujo y pone `ic_launcher_background` al verde del paño `#14532D`, así que la máscara recorta el verde. También borra `src-tauri/icons/ios/`, que la app no usa.

## El flujo de bindings (ts-rs)

Los tipos que cruzan la frontera de IPC son structs/enums de Rust anotados con `#[derive(TS)] #[ts(export)]`. ts-rs genera un test por tipo exportado (llamado `export_bindings_<Type>`); al ejecutar esos tests se escriben los ficheros `.ts`.

```mermaid
flowchart LR
    R["Tipo de Rust con derive TS y ts(export)"] -->|"pnpm bindings (cargo test ... export_bindings)"| B["src/bindings/Type.ts"]
    B --> I["src/lib/ipc.ts (interfaz Commands)"]
    I --> S["stores / componentes vía call()"]
```

- El destino sale de `.cargo/config.toml` en la **raíz del repo**: `TS_RS_EXPORT_DIR = { value = "src/bindings", relative = true }`. Está en la raíz y no en `src-tauri/.cargo/` porque Cargo lee la configuración relativa al directorio desde el que se lanza y los scripts de pnpm lo lanzan desde la raíz; en `src-tauri/.cargo/` los tipos acababan en `src-tauri/bindings/`.
- Hay que volver a ejecutar `pnpm bindings` tras cambiar cualquier tipo de Rust exportado; haz commit del resultado. `pnpm test:rust` también ejecuta esos tests de exportación (así que reescriben los ficheros como efecto secundario), pero nada en CI compara el resultado con lo que está commiteado. **Deducido:** un binding commiteado desactualizado solo se detecta de forma indirecta, cuando `tsc` falla en `pnpm check` contra él.
- `src/bindings/` nunca se edita a mano y lo ignoran Biome y Knip.
- Después, `src/lib/ipc.ts` declara cada comando en la interfaz `Commands` (tipos `args` y `result`) y cada evento en `Events`. Véase [IPC y manejo de errores](IPC-y-manejo-de-errores).

## Ejecutar y probar la ventana en la nube o sin pantalla

- WebKitGTK es el webview en Linux; el comportamiento del scroll y de las animaciones hay que verificarlo ahí, no solo en Chrome.
- Con el driver propietario de NVIDIA, la propia app pone `WEBKIT_SKIA_ENABLE_CPU_RENDERING=1` al arrancar (`webkit_env.rs`, véase [Capa de aplicación Rust](Capa-de-aplicación-Rust)); ponle antes cualquier otro valor para anularlo. Si la ventana se congela, `coredumpctl list WebKitWebProces` y `coredumpctl info <pid>` muestran dónde estaba atascado el proceso web (WebKit lo aborta unos minutos después de que desaparezca el proceso de la app).
- En una máquina sin GPU, arranca la app bajo una pantalla virtual: `Xvfb :99` y ejecútala con `WEBKIT_DISABLE_COMPOSITING_MODE=1 WEBKIT_DISABLE_DMABUF_RENDERER=1`. Sin estas variables, las animaciones de entrada de los diálogos no avanzan en una pantalla sin GPU, así que los diálogos quedan invisibles pero abiertos y se tragan los clics. Los escritorios reales no las necesitan.
- La ventana arranca oculta con fondo oscuro (`tauri.conf.json`: `visible: false`, `backgroundColor`); la app la muestra cuando la página ha cargado (`on_page_load` en `src-tauri/src/lib.rs`). El plugin window-state no persiste la visibilidad (`StateFlags::all() & !StateFlags::VISIBLE`).
- Las actualizaciones solo funcionan en una compilación instalada: `supported()` en `src-tauri/src/updater.rs` es false bajo `debug_assertions` (así que nunca en `pnpm tauri dev`).

## Android

Compilar para Android es opcional y solo hace falta para trabajar en el lado del móvil. Todo lo demás de esta página funciona sin ello. La capa móvil se describe en [Móvil](Móvil) y [Capa de aplicación Rust](Capa-de-aplicación-Rust).

| Pieza | Versión | Por qué esa |
|---|---|---|
| JDK | 21 (Temurin) | Se sabe que el lint del plugin de Gradle de Android se cae con la 17 (algunos sistemas ponen `JAVA_HOME` en la 17, así que compruébalo) |
| SDK de Android | plataforma 37, build-tools 36.0.0, platform-tools, herramientas de línea de comandos | La plantilla del proyecto Android de Tauri compila contra la 37 |
| NDK | 28.2.13676358 (estable) | No una beta; la r28 alinea las librerías nativas a páginas de 16 KB de fábrica, que exigen los dispositivos con Android 15 y páginas de 16 KB |
| Targets de Rust | `aarch64-linux-android` (releases, móviles reales) y `x86_64-linux-android` (el emulador) | `rustup target add ...` |
| Imagen de sistema del emulador | Una imagen `x86_64` con Google APIs | Funciona con KVM en Linux |

Instalar los paquetes es `sdkmanager --install "platforms;android-37.0" "build-tools;36.0.0" "ndk;28.2.13676358"`, y `.github/workflows/release.yml` hace lo mismo, así que los dos no pueden separarse en silencio.

`. scripts/android-env.sh` (hay que cargarlo con `source`, no ejecutarlo) fija `ANDROID_HOME` (edítalo si tu SDK está en otro sitio), `JAVA_HOME` a partir del `java` del `PATH`, `NDK_HOME`/`ANDROID_NDK_HOME`, el clang del NDK como compilador, archivador y enlazador de los dos targets de Android (`CC_*`, `CXX_*`, `AR_*`, `CARGO_TARGET_*_LINKER`, nivel de API 26 como el `minSdk` de la app) y añade `platform-tools` y `emulator` al `PATH`. `pnpm check:clippy-android` lo carga él mismo.

Órdenes una vez fijado el entorno:

| Objetivo | Orden |
|---|---|
| Lints de las ramas de Android | `pnpm check:clippy-android` |
| APK para el emulador | `pnpm tauri android build --apk --target x86_64 --debug` (añade `--ci` fuera de un terminal) |
| APK para un móvil | `pnpm tauri android build --apk --target aarch64` |
| Ejecutar en el emulador con recarga en vivo | `pnpm tauri android dev` |

Un APK de release no se puede instalar si no está firmado. Para una compilación local firmada crea `src-tauri/gen/android/keystore.properties` con `keyAlias`, `password` (una para el almacén y la clave) y `storeFile` (git ignora ese fichero); sin él, Gradle avisa y saca un APK sin firmar. Nunca se sube una clave al repositorio; la clave real de las releases y cómo la usa el CI están en [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas).

### Emuladores en dp

El diseño depende del tamaño de la ventana en píxeles CSS, que en Android son dp, así que los dispositivos virtuales se definen por su tamaño en dp y no en píxeles: un móvil de unos 411 x 914 dp (1080 x 2400 px a 420 dpi) y una tableta de 1280 x 800 dp. Ojo: la tableta en horizontal mide 1280 dp de ancho, que los cortes del diseño cuentan como escritorio (a propósito); el diseño de tableta se prueba en vertical, donde el lado corto es de 800 dp (un dispositivo táctil con el lado corto por debajo de 600 dp cuenta como móvil, como el `sw600dp` de Android).

### Ejecutar el emulador sin ventana y sacar capturas

En una máquina sin pantalla (una estación en la nube, un entorno tipo CI):

```bash
. scripts/android-env.sh
emulator -avd <nombre> -no-window -no-audio -no-snapshot -gpu swiftshader_indirect -no-boot-anim &
adb wait-for-device
adb shell getprop sys.boot_completed      # repítelo hasta que escriba 1
adb install -r ruta/a/la-app.apk
adb exec-out screencap -p > pantalla.png  # una captura, para mirarla con un visor de imágenes
adb shell input tap X Y                   # toques y deslizamientos, para extra_tests con guion
adb emu kill                              # apagar el emulador
```

`-gpu swiftshader_indirect` pinta por software (lento, pero no necesita GPU). Varias personas o sesiones que comparten una máquina no deben ejecutar a la vez el emulador y Gradle: la compilación y el emulador son un recurso compartido. Para probar un enlace, `adb shell am start -a android.intent.action.VIEW -d "proxybuilder://unirse/<código>"`. La red del emulador no deja pasar multicast y un escritorio no puede llamar a su interior, así que entre un emulador y un escritorio siempre es el emulador quien conecta (o se reenvía un puerto fijo con `adb emu redir add udp:...`, o se usa el relé); «equipos cerca» necesita dos aparatos reales en la misma Wi-Fi.

### Actualizar en el emulador

Para probar el flujo de actualización de la app sin una release, compila el APK del emulador con la feature de Cargo `local-update` y apunta `TAPETE_ACTUALIZAR_URL` a un `latest.json` servido en la máquina; nunca actives esa feature en otro sitio (véase [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)).

## Varias instancias y juego en línea

Las compilaciones de debug leen tres variables; una compilación release no las mira (cada comprobación va tras `cfg!(debug_assertions)`):

| Variable | Dónde se lee | Qué hace |
|---|---|---|
| `TAPETE_PERFIL=<nombre>` | `src-tauri/src/net/profile.rs`, `lib.rs` | Otra instancia en el mismo equipo. El nombre tiene que ser letras, números, `-` o `_`, hasta 32 caracteres, y se pasa a minúsculas; cualquier otra cosa se ignora. El perfil tiene sus propias carpetas de datos, caché y registro (`perfiles/<nombre>` dentro de cada carpeta de la app), así que su propia biblioteca e identidad de iroh (`identity/key` vive en la carpeta de datos); su propia carpeta de datos de la vista web (`webview` en su caché, así que su propio `localStorage`: idioma, preferencias, tutoriales vistos); el perfil en el título de la ventana; y sin el plugin de window-state (las instancias se pisarían la posición). Con perfil también se quita el plugin de instancia única, para poder tener varias ventanas abiertas a la vez; entonces un enlace `proxybuilder://` no se pasa a una copia ya abierta. Copia `library.db*` y `blobs/` a la carpeta de datos del perfil para tener decks ahí. |
| `TAPETE_RELAY` | `src-tauri/src/net/node.rs` (`relay_from_env`) | `none` (sin distinguir mayúsculas): sin relés, solo direcciones directas (red local y pruebas). La URL de un relé: solo ese relé (para probar uno propio). Cualquier otro valor deja un aviso en el registro y se usa lo de siempre. Sin ella: lo de producción, que por ahora son los relés públicos de n0 (`OWN_RELAY` es `None` mientras no haya dominio; cuando se ponga, el propio y detrás los de n0). |
| `TAPETE_SERVER` | `src-tauri/src/friends/client.rs` (`base`) | La URL base del servidor de amigos de Tapete, p. ej. `http://127.0.0.1:1530` para uno en local (se quita la `/` final). Sin ella: `https://tapete.zodhub.app` ([Amigos y mensajes](Amigos-y-mensajes)). |

Las demás variables `TAPETE_*` son solo de tests y están en [Tests y CI](Tests-y-CI), salvo `TAPETE_PACKS_LOCAL` (en debug carga los packs de marcos descargables desde una carpeta local, véase [Packs de marcos](Packs-de-marcos)).

### Amigos contra un servidor en local

Jugar en red no necesita ningún servidor. Solo «Amigos» habla con uno: el servidor de amigos de Tapete, un proyecto aparte de Next.js con sus propias instrucciones. Para probar amigos entre dos instancias en local, se arranca ese servidor en local (en desarrollo escucha en el puerto 1530) y las dos instancias con `TAPETE_SERVER=http://127.0.0.1:1530`. El test ignorado `friends::server_tests` usa la misma variable (véase [Tests y CI](Tests-y-CI)).

### Varias instancias

Dos perfiles son también la forma de probar el paso de decks entre dos instalaciones de escritorio en una sola máquina («Recibir» en una, «Enviar» al equipo cercano o con el código en la otra; [Pasar decks](Pasar-decks)).

Una prueba en línea típica en un solo equipo: la instancia principal con `pnpm tauri dev` (añade `TAPETE_RELAY=none` para quedarte en direcciones locales, y `TAPETE_SERVER=…` para probar amigos con un servidor en local), una crea una partida con «En red…» y las demás se unen con su código; más instancias se lanzan desde el binario de debug con las mismas variables más un perfil, p. ej. `TAPETE_PERFIL=b src-tauri/target/debug/proxy-builder` y `TAPETE_PERFIL=c …`. En una máquina sin pantalla, todas en la misma pantalla de `Xvfb` con las variables de WebKit de arriba. **Deducido:** las instancias de más cargan el frontend del servidor de desarrollo de Vite (`devUrl`, puerto 1520), así que `pnpm tauri dev` (o `pnpm dev`) tiene que estar en marcha para que enseñen algo. Ver [Juego en línea](Juego-en-línea).

## Git hooks y arreglos automáticos

`pnpm install` ejecuta `husky` (script `prepare`), que engancha `.husky/pre-commit`:

1. `pnpm exec lint-staged` con `lint-staged.config.mjs`. **Arregla** solo los ficheros en el área de preparación (staged):
   - `*.{ts,tsx,js,jsx,mjs,cjs}` ejecutan `biome check --write --no-errors-on-unmatched`;
   - `.json`/`.html` (salvo el lockfile de pnpm) ejecutan `biome format --write`;
   - `src-tauri/**/*.rs` ejecutan `rustfmt --edition 2021`.
2. Si hay algún fichero `.ts`/`.tsx` en staged: `tsc --noEmit`, `pnpm i18n`, `pnpm check:title`.
3. Si hay algún fichero `.rs` en staged y `cargo` está en el `PATH`: `pnpm check:clippy` (con `-D warnings`). El hook antepone `~/.cargo/bin` al `PATH` porque los clientes gráficos de git no heredan el `PATH` de la shell interactiva.

Trampas conocidas:

- Usa `rustfmt --edition 2021` a pelo sobre los ficheros en staged, **nunca** `cargo fmt` en lint-staged: `cargo fmt` reformatea todo el crate y arrastraría al commit ficheros que no has tocado. La opción `--edition 2021` es obligatoria: sin ella rustfmt asume la edición 2015 y deja el fichero sin cambios en silencio.
- Un aviso nuevo de clippy se arregla, o se permite localmente con `#[allow(clippy::...)]` más un comentario que explique por qué; `--no-verify` no es la respuesta.
- El hook es barato a propósito (el trabajo lento, `vitest`, `knip`, `cargo test`, se deja para `pnpm check` y CI).

## Reglas de formato y lint

| Ámbito | Regla | Dónde |
|---|---|---|
| TS/TSX/JS/JSON/CSS/HTML | **Tabuladores** (ancho de sangría 2, ancho de línea 100), comillas dobles, punto y coma, comas finales `all` (JSON: ninguna), paréntesis en flechas siempre | `biome.json`, `.editorconfig` |
| Rust | **Cuatro espacios** (por defecto de rustfmt) | `.editorconfig` `[*.rs]` |
| Markdown/YAML | Dos espacios | `.editorconfig` |
| Reglas de Biome | `recommended` más una lista de relajaciones explícitas (p. ej. `noNonNullAssertion`, `useExhaustiveDependencies`, muchas reglas de `a11y` desactivadas) | `biome.json` |
| Ignorados por Biome | `node_modules`, `dist`, `dist-ssr`, `tmp`, `src-tauri/target`, `src-tauri/gen`, `pnpm-lock.yaml`, `public`, `src/bindings`, `src/lib/icons/bundled.ts` (generado), datos guardados de tests (`src-tauri/crates/tapete-core/tests/compatibility`, `src-tauri/crates/table_engine/tests/catalogo`, las carpetas `compat-4.1/` de la app, `tapete-core` y `table_engine`, `src/stores/__tests__/fixtures`), `src/index.css`, `src/themes.css`, `src/fonts.css`, `src/styles` y un par de carpetas de herramientas locales; además, todo lo de `.gitignore` (`vcs.useIgnoreFile`) | `files.includes` y `vcs` de `biome.json` |
| Lints de Rust | Clippy con `-D warnings`; `#![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used))]` en `src-tauri/src/lib.rs`, `crates/tapete-core/src/lib.rs` y `crates/table_engine/src/lib.rs` | Los tests pueden usar `unwrap`; los ficheros de test añaden `#![allow(clippy::unwrap_used, clippy::expect_used)]` |
| TypeScript | `strict`, `noUnusedLocals`, `noUnusedParameters`, alias `@/*` a `src/*` | `tsconfig.json` |

Particularidades del perfil de desarrollo de Rust (`src-tauri/Cargo.toml`): `debug = "line-tables-only"` con `split-debuginfo = "packed"` para mantener pequeño `target/` (la información de depuración sin empaquetar llegó a hacer crecer el `target` de un proyecto hermano por encima de 100 GB; ejecuta `cargo clean` tras tocarlo), y las dependencias se compilan con `opt-level = 2` incluso en desarrollo porque procesar imágenes a 600 PPP sin optimizar tarda segundos y haría inservible la vista previa en vivo bajo `tauri dev`. El crate `table_engine` también va con `opt-level = 2` en desarrollo: cada acción copia y compara la partida entera, y sus tests de propiedad juegan miles.

## Dónde mirar cuando algo no arranca

| Síntoma | Qué comprobar |
|---|---|
| `pnpm install` rechaza el lockfile | Regenéralo con la versión de pnpm de `packageManager`; véase la política arriba |
| Puerto 1520 ocupado | `strictPort` hace que Vite falle; libera el puerto, o usa otro con `TAPETE_PUERTO` y el `devUrl` correspondiente en `--config` (véase «Inicio rápido») |
| Tipos de `src/bindings` desactualizados o ausentes | `pnpm bindings`; confirma que `.cargo/config.toml` está en la raíz del repo |
| `cargo` no encuentra GTK/WebKit | Instala los paquetes de Linux de arriba |
| Diálogos invisibles en una pantalla sin GPU | Las variables de entorno de WebKit de arriba |
| Registro de lo que hizo la app | `tapete.log` en la carpeta de registros de la app (`src-tauri/src/logging.rs`) |

## Colaboradores automáticos

El mantenedor revisa los cambios en su propio árbol de trabajo: las sesiones automáticas dejan las ediciones **sin commit** y no hacen push (un push dispara CI y correos de fallo). Antes de entregar un parche, ejecuta las mismas puertas que CI: `pnpm bindings`, `pnpm check`, `pnpm check:rust-fmt`, `pnpm check:clippy` (toolchain de la última stable), `pnpm test:rust`, habiendo pasado antes `biome check --write` y `cargo fmt` (lint-staged lo haría en el commit). El proyecto también espera que el índice del grafo de código se actualice al final de cada fase de trabajo.

## Véase también

- [Tests y CI](Tests-y-CI), [Convenciones](Convenciones)
- [Versiones y actualizaciones automáticas](Versiones-y-actualizaciones-automáticas)
- [Arquitectura](Arquitectura), [Capa de aplicación Rust](Capa-de-aplicación-Rust), [Arquitectura del frontend](Arquitectura-del-frontend)
- [IPC y manejo de errores](IPC-y-manejo-de-errores), [Índice de ficheros](Índice-de-ficheros)
- [Juego en línea](Juego-en-línea)
- [Móvil](Móvil)
