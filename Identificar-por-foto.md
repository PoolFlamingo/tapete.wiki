# Identificar por foto

[English](Identify-From-a-Photo) · **Español**

«Identificar por foto» reconoce cartas de Magic **reales** a partir de una imagen: qué carta es y qué impresión. Se llega desde la pantalla [Buscar](Búsqueda-de-cartas) (la carta reconocida abre su ficha) y desde el diálogo [Añadir carta](Añadir-carta-y-variantes) (las cartas reconocidas entran en el deck abierto con sus copias). En el escritorio se sueltan o se eligen fotos; en Android un **escáner en vivo** reconoce cartas sin pulsar nada y las encadena, una tras otra, como las apps de colección.

Es un trabajo distinto de [vincular una imagen propia](Identificación-de-cartas-y-OCR): allí la imagen es una proxy cuyo título puede ser inventado; aquí es la foto de una carta impresa, con fondo, perspectiva y luz, y la impresión importa. Las dos comparten el OCR y la propuesta del nombre.

## Ficheros

| Fichero | Qué hace |
|---|---|
| `src-tauri/crates/tapete-core/src/photo/` | El trabajo de imagen, puro: `detect.rs` (las cuatro esquinas de la carta en la foto), `rectify.rs` (homografía y remuestreo a una carta plana de 630 × 880), `signature.rs` (huella de la ilustración para comparar impresiones), `mod.rs` (`Point`, `Corners`, `sharpness`, utilidades comunes). |
| `src-tauri/src/recognize/mod.rs` | De una foto a un `RecognizedCard`: `recognize` (detectar + enderezar) y `recognize_rectified` (OCR, nombre, impresión). |
| `src-tauri/src/recognize/printing.rs` | Qué impresión: el pie, o la ilustración más parecida entre las impresiones del nombre (`sort_by_image`). |
| `src-tauri/src/recognize/live.rs` | El escáner en vivo: hueco de un fotograma, hilo de trabajo, `Tracking` (cuándo leer, cuándo una carta es nueva), entradas JNI. |
| `src-tauri/src/commands/recognize.rs` | Comandos `recognize_photo`, `recognize_live_open`, `recognize_live_close`, `recognize_live_torch`. |
| `src-tauri/src/commands/identify.rs` | `read_image` (OCR de una carta) y `propose` (la propuesta del nombre), compartidos con la vinculación. |
| `src-tauri/plugins/android-extra/android/…/CardScanner.kt` | La cámara de Android: vista previa de CameraX detrás de la vista web transparente y fotogramas para Rust. |
| `src-tauri/plugins/android-extra/android/…/NativeBridge.kt` | El objeto del puente JNI (`checkNotifications`, `wantsFrame`, `deliverFrame`). |
| `src/stores/recognize-store.ts` | `useRecognize`: diálogo o escáner abierto, modo (`search` o `deck`), la bandeja, la cola de fotos. |
| `src/features/recognize/logic.ts` | La lógica pura de la bandeja: empezar, llegar (la misma carta suma una copia), elegir, cantidad, qué añadir. Con tests. |
| `src/features/recognize/recognize-dialog.tsx` | El diálogo (escritorio y galería), la zona para soltar, `choosePhotos`. |
| `src/features/recognize/live-scanner.tsx` | La pantalla del escáner en vivo (Android). |
| `src/features/recognize/viewfinder.ts` | La geometría pura de lo que se pinta sobre la cámara (`guideFrame`, `fitCorners`). Con tests. |
| `src/features/recognize/tray.tsx` | Una fila por foto: la foto enderezada junto a la impresión propuesta, cómo se supo, un selector para corregirla, las copias o «Ver la ficha». |
| `src/features/recognize/add-recognized.ts` | `addToDeck`: mete las cartas elegidas como lo hace «Añadir carta». |
| `src/features/recognize/recognize-button.tsx` | El botón «Identificar por foto» (escáner en el móvil, diálogo en el escritorio). |

## El recorrido

```mermaid
flowchart TD
    F["foto (fichero, content:// o fotograma de la cámara)"] --> D["photo::detect<br/>cuatro esquinas o ninguna"]
    D -- esquinas --> E["photo::rectify → 630 × 880"]
    D -- ninguna --> W["la foto entera estirada a 630 × 880"]
    E --> O["read_image: OCR (título, pie, resto)"]
    W --> O
    O --> P["propose: índice de nombres, pie, Scryfall"]
    P --> Q{"¿algo?"}
    Q -- no --> R["girar 180° y leer otra vez"]
    R --> P
    Q -- sí --> I["printing::choose"]
    I --> A{"¿colección y número del pie<br/>de la misma carta?"}
    A -- sí --> X["impresión exacta (matchedBy = footer)"]
    A -- no --> B["impresiones del nombre<br/>comparar ilustraciones (matchedBy = artwork)"]
    B -- sin imágenes / sin red --> N["solo el nombre (matchedBy = name)"]
```

### Encontrar la carta (`tapete_core::photo::detect`)

Como un escáner de documentos, sobre una copia en grises de 480 px (media por bloques, así una foto de 12 MP cuesta unos milisegundos):

1. Desenfoque gaussiano (`imaging::blur::gauss`, σ 1,2) y magnitud del gradiente de Sobel.
2. El 14 % de bordes más marcados (pero nunca por debajo de 24, para que una foto lisa no se invente bordes), engordados un píxel para cerrar huecos.
3. `rten_imageproc::find_contours` (el mismo crate que ya trae el OCR).
4. Cada contorno que ocupa del 8 al 99,5 % de la foto: casco convexo y Douglas-Peucker con tolerancia creciente hasta que quedan cuatro vértices. **Douglas-Peucker conserva siempre su primer punto**, así que el casco se gira para empezar por el punto más alejado del centro (una esquina); si no, sobrevive un punto a mitad de un lado y se recorta una esquina. Si no sale un polígono de cuatro (un dedo tapando una esquina, fundas muy redondas), se usa el rectángulo de área mínima cuando el casco lo llena al menos un 85 %.
5. El cuadrilátero debe tener la proporción de una carta (63 / 88 = 0,716) con un margen del **20 %**, medida sin la banda que el desenfoque y el engordado añaden alrededor del contorno (`BAND`, 2 px de la imagen reducida por lado: con ella todo rectángulo parece más cuadrado). Es amplio a propósito: una carta vista desde abajo en perspectiva llega a 0,84 (un 18 %); con un 12 % se descartaba el borde exterior y ganaba la caja de texto de dentro. Una pantalla de 16:9 (una tele, un móvil: un 21 %) y una caja de 2:1 no pasan; en la cámara virtual del emulador la tele pasaba por carta.
6. Gana el mayor que pasa.

Las esquinas van en el sentido del reloj empezando por la de arriba a la izquierda de la carta: el primer lado es uno de los cortos, el que queda más arriba en la foto (o el de la izquierda si la carta está tumbada). Una carta boca abajo sale girada 180°; lo arregla quien lee, leyendo otra vez girada (`rotate180`).

### Enderezar (`rectify`)

Una homografía de cuatro puntos (sistema de 8 × 8, eliminación gaussiana con pivote parcial) lleva la carta plana a la foto; cada píxel de salida se toma con interpolación bilineal, con 2 × 2 o 3 × 3 muestras por píxel cuando la carta de la foto es mucho mayor de 880 px de alto (así sobrevive la letra pequeña del pie). Salida: `WIDTH × HEIGHT` = 630 × 880. Sin esquinas, la foto entera se estira a esa medida (puede ser ya un escaneo).

### La lectura y el nombre

`read_image` y `propose` son las dos mitades del antiguo `identify` de `commands/identify.rs`, partido para que la vinculación y las fotos lo compartan (la vinculación hace exactamente lo mismo que antes). `propose` va sin pista y con `typed = false`. El nombre inglés de una carta real se encuentra con el índice local de nombres (`originals::search`), un nombre impreso en otro idioma con la búsqueda multilingüe de Scryfall, y el pie (`read_footer`) da colección, número y, en las cartas recientes, idioma.

Si la primera lectura no da nada (ni nombre seguro ni pie), la carta estaba seguramente boca abajo: se gira 180° y se lee otra vez, y se queda la lectura que dio más.

### La impresión (`recognize/printing.rs`)

1. **El pie.** Si el pie da colección y número, `card_lang(colección, número, idioma o en)` trae esa impresión exacta; solo se usa **si es la misma carta** que el nombre propuesto (un pie mal leído puede apuntar a otra). `matchedBy = footer`, confianza `Exact`.
2. **La ilustración.** Si no, se traen las impresiones del nombre (`printings_query`, la consulta de `card_prints`, en el idioma de la propuesta, o en inglés si en ese no hay). Se agrupan por `illustration_id` (un campo opcional nuevo de `ScryCard`; las cartas guardadas en la caché sin él cuentan cada impresión como un grupo) y se comparan los primeros `MAX_ARTWORKS = 40` grupos: se baja la imagen `small` de una impresión por grupo (cuatro a la vez) a `app_cache_dir/reconocer/<id>.jpg`, se calcula su `Signature` y se compara con la de la foto. Las impresiones se ordenan por distancia; las no comparadas van al final, en el orden de Scryfall.
   - **Umbral.** La mejor ilustración solo cuenta si su distancia es como mucho `IMAGE_THRESHOLD = 0,30`. Con cartas reales el arte bueno queda hacia 0,11 y los demás hacia 0,5; una proxy, o un arte que Scryfall no tiene, da 0,5 con todos. Por encima del umbral el resultado es `matchedBy = name` (la lista sigue ordenada, pero elige la persona).
   - **El marco, dentro del arte ganador.** Muchas impresiones comparten ilustración (el Lightning Bolt de Christopher Moeller está en M10, M11, A25, 2X2, Jumpstart…) y su huella del arte es idéntica. `refine_frame` reordena ese bloque: primero las del idioma de la carta (el de la propuesta o el del pie: los marcos de una impresión son iguales en todos los idiomas) y, entre ellas, la de **carta entera** (`Signature::of_zone(card, FULL)`) más parecida a la foto, comparando una impresión por colección y número, como mucho `MAX_FRAMES = 12`. `matchedBy = artwork`.
3. **Solo el nombre.** Sin red o sin imágenes, o si ninguna ilustración pasa el umbral, la propuesta es la propia carta propuesta. `matchedBy = name`.

Una carta de otra fuente (una ficha de Cockatrice) no tiene impresiones: se devuelve tal cual.

### La huella de la ilustración (`photo::Signature`)

La ventana de la ilustración, en fracciones de la carta (`ART`: x de 0,08 a 0,92, y de 0,11 a 0,55, válida para el marco moderno, el antiguo y el arte a sangre), da dos cosas:

- un **dHash** de 16 × 16 (si cada zona es más clara que la de su derecha), que aguanta brillo, contraste, JPEG y un poco de desenfoque;
- el color medio de una rejilla de 6 × 4 en **CIE Lab**, con la luminosidad media restada (la luz de la habitación cambia más el brillo que el tono).

`distance = 0,5 · Hamming/256 + 0,5 · min(ΔE medio / 40, 1)`. La medida no importa: la `small` de Scryfall (146 × 204) y la foto de 630 × 880 dan la misma huella con menos de 0,12 de diferencia.

## Comandos

| Comando | Firma | Notas |
|---|---|---|
| `recognize_photo` | `(path) -> RecognizedCard` | Lee el fichero por `file_access.rs` (también un `content://` de Android, hasta 80 MB), lo decodifica (con la orientación EXIF) y pasa la cadena entera. |
| `recognize_live_open` | `(channel: Channel<ScannerState>) -> ()` | Solo Android (`Unsupported`, `reason: camera` fuera). Baja los modelos del OCR si faltan, pone a trabajar el hilo, abre la cámara (pidiendo el permiso) y deja la pantalla encendida (`ScreenUse::Scanner`). |
| `recognize_live_close` | `() -> ()` | Para el hilo, cierra la cámara y deja que la pantalla se apague. Se puede llamar aunque no haya nada abierto. |
| `recognize_live_torch` | `(enabled) -> bool` | Linterna sí o no; `false` si no hay flash. |

`RecognizedCard { corners?, thumbnail, readLines, candidates, best?, confidence, printings, matchedBy }`: `corners` en fracciones de la foto (`null` = se usó la foto entera), `thumbnail` un JPEG de unos 300 px en `data:` URL de la carta enderezada, `printings` una lista de `{ card, distance? }`, la mejor primero, y `matchedBy` uno de `footer`, `artwork`, `name`, `nothing`.

Errores: la cámara sin permiso es `Unsupported` con `reason: camera_permission`, sin una cámara que valga es `Unsupported` con `reason: camera` (los dos traducidos en `lib/errors.ts`); los problemas de la imagen llegan por la conversión de siempre de `ImagingError` (`ErrorCode::Image`).

## El escáner en vivo (Android)

```mermaid
sequenceDiagram
    participant K as CardScanner.kt
    participant R as recognize::live (Rust)
    participant P as live-scanner.tsx
    P->>R: recognize_live_open(channel)
    R->>K: scannerOpen (permiso, CameraX)
    loop cada fotograma (≥ 120 ms entre uno y otro)
        K->>R: ¿NativeBridge.wantsFrame()?
        K->>R: NativeBridge.deliverFrame(rgba, w, h, rotation)
        R->>R: girar, detect
        R-->>P: watching { corners, width, height, isReading }
        alt carta quieta 2 fotogramas, nítida, sin leer
            R->>R: rectify, OCR, propose, impresión
            R-->>P: recognized { recognized } (solo si es nueva)
        end
    end
    P->>R: recognize_live_close
    R->>K: scannerClose
```

- **La cámara detrás de la página.** `CardScanner` añade un `PreviewView` de CameraX (`FILL_CENTER`) al padre de la vista web, trae la vista web delante y la vuelve transparente, como el modo `windowed` del lector de QR, con la misma versión de CameraX (1.5.1) para que Gradle no mezcle dos. La interfaz del escáner es de React: mientras está abierto, `html[data-scanner]` deja transparentes `html` y `body` y oculta `#root` (sin desmontarlo, `index.css`); el escáner va en un portal fuera de `#root`, así que los diálogos (la ficha de una carta) siguen saliendo por encima. CameraX va atada al ciclo de vida de la actividad y se para sola en segundo plano.
- **Fotogramas sin desperdicio.** `ImageAnalysis` en `RGBA_8888`, quedándose solo con el último, a unos 1280 × 720. Antes de copiar un fotograma Kotlin pregunta `NativeBridge.wantsFrame()`; Rust dice que sí solo si su único hueco está vacío y el hilo está libre. Las filas se copian sin el relleno de cada una y se entregan con `NativeBridge.deliverFrame(rgba, width, height, rotation)`, como mucho uno cada 120 ms. Uno nuevo pisa al que no se haya cogido: nunca hay cola.
- **Por qué JNI y no IPC.** Un fotograma son unos 3,7 MB; por el IPC de la vista web (JSON o base64) no sería viable, y `getUserMedia` no está conectado en la vista web de Tauri en Android (`RustWebChromeClient` no atiende `onPermissionRequest`). JNI le da los bytes directamente al hilo; la pantalla solo recibe mensajes pequeños por un `Channel`.
- **Cuándo leer (`Tracking`).** Puro y probado con secuencias de esquinas:
  - una carta está quieta cuando sus esquinas se mueven menos del 2 % de la diagonal del fotograma (`STILL_TOLERANCE`) durante 2 fotogramas (`STABLE_FRAMES`);
  - un salto de más del 15 % (`JUMP_THRESHOLD`) es otra carta (o un movimiento grande): se puede leer otra vez;
  - 6 fotogramas sin carta (`EXIT_FRAMES`) es que se fue: la misma carta cuenta otra vez si vuelve;
  - una lectura sin resultado espera 3 fotogramas (`RETRY_FRAMES`); una carta enderezada movida (`photo::sharpness` por debajo de 20) espera 1;
  - una carta ya leída no se relee mientras siga a la vista, y una lectura que da la carta que ya está a la vista no se manda.
- **La pantalla.** Barra superior con cerrar, linterna y galería; el marco guía (una carta, el 75 % del sitio) y el contorno detectado (ámbar mientras lee); un aviso de estado («Apunta a una carta, de frente y con luz.», «Quieto un momento…», «Leyendo…», «Reconocida: {card}»); la bandeja abajo (al lado, de lado) con la más nueva primero y «Añadir al deck» en el modo deck. Cada carta reconocida vibra un instante. El «Atrás» de Android sale del escáner: con algo en la bandeja va al diálogo (no se pierde nada); si no, cierra. Sin permiso lo explica y ofrece los ajustes de Android (`openCameraSettings`) o la galería.
- **La geometría de encima** (`viewfinder.ts`): la vista previa llena la pantalla recortando lo que sobra, así que `fitCorners` escala el fotograma por `max(W / width, H / height)`, lo centra y resta dónde empieza la caja del visor.

## La bandeja y los dos modos

El diálogo y el escáner comparten `useRecognize` y la misma bandeja, así que pasar de uno a otro la conserva.

- Una foto entra «leyendo» (`startItem`) y luego llega (`resolveItem`). **Si otra fila ya tiene la misma carta elegida, suma una copia allí** y la nueva desaparece (escanear dos veces la misma carta son dos copias). Una fila sin propuesta no cuenta hasta que se elige una carta.
- Cada fila enseña la foto enderezada junto a la miniatura de la impresión propuesta (para compararlas), cómo se supo (exacta por el pie, por la ilustración, solo por el nombre, «Revísala: el nombre no se leyó del todo.» para `Probable`, «No se ha reconocido: elige la carta.» para `None`) y un selector con las impresiones primero (hasta 40) y luego las otras cartas propuestas.
- **Modo Buscar**: «Ver la ficha» abre la [ficha de la carta](Búsqueda-de-cartas) encima (el escáner sigue abierto).
- **Modo deck** (desde «Añadir carta», que se cierra antes): copias por fila y «Añadir al deck». `addToDeck` trae cada carta una vez con `fetchCard`, clona las copias de más con un id nuevo, las mete en la posición desde la que se abrió el diálogo (y en lugar de la casilla en blanco, si la había) en un solo paso de deshacer y anuncia «{n} cartas añadidas al deck».
- Las fotos se leen de una en una (una cola de promesas en el store); cerrar vacía la bandeja y deja de leer el resto. El diálogo pregunta antes de cerrar mientras lee, y en el modo deck con cartas sin añadir.
- **Soltar ficheros**: el diálogo escucha `onDragDropEvent` mientras está abierto; el arrastre global de la vista previa (`useFileDrop`) no hace nada mientras tanto, así que las fotos no se añaden además como cartas propias.

## Medidas

En la CPU de un ordenador (compilación de release), con una carta en español girada 12° sobre un fondo con ruido en una foto de 3000 × 2600: detectar y enderezar, 25 ms; OCR de la carta enderezada entera, mediana de 185 ms (solo la franja del título, 82 ms; solo la del pie, 108 ms). El título y el nombre inglés impreso se leen bien. La cadena entera contra Scryfall (la primera vez, con las descargas) tarda de 2 a 4 s: un Lightning Bolt fotografiado de M10 da exactamente M10 146 por su ilustración y su marco; una proxy cuyo arte no tiene Scryfall se queda en «solo por el nombre». Un móvil es varias veces más lento; `recognize::tests::benchmark_ocr` (`#[ignore]`, `TAPETE_DATOS` y `TAPETE_FOTO`) lo mide en el dispositivo.

## Tests

- `tapete-core/src/photo/`: detección de frente, girada (±15°, −25°), tumbada (90°), boca abajo (170°), en perspectiva, en una foto de 3000 px, sin carta, con una caja de 2:1 y con una pantalla de 16:9; la homografía de ida y vuelta y con puntos alineados; enderezar una foto en perspectiva con un error medio de 6/255 como mucho; la huella: la misma ilustración como foto peor está más cerca que otra ilustración, la medida no importa y la carta entera distingue dos marcos del mismo arte; la nitidez. Todo con fotos inventadas por un generador fijo (`photo::extra_tests`).
- `src-tauri/src/recognize/`: la foto entera cuando no hay carta, esquinas en fracciones, la miniatura como `data:` URL JPEG; el orden de impresiones con un `CardApi` de mentira (gana la ilustración de la foto, una descarga por ilustración, la caché la segunda vez, las que no tienen imagen al final, solo 40 ilustraciones comparadas, el marco y el idioma deciden dentro de un mismo arte, no se baja nada más si ningún arte se parece); nombres de fichero seguros en la caché; secuencias de `Tracking` (lee al quedarse quieta, no relee ni repite mientras sigue a la vista, cuenta otra vez tras salir, otra carta en su sitio, espera para reintentar); el giro del fotograma; sin escáner abierto no se quieren fotogramas. Dos tests `#[ignore]`: `benchmark_ocr` y `recognizes_a_real_photo` (la cadena entera contra Scryfall en una carpeta temporal: `TAPETE_MODELOS`, `TAPETE_FOTO`).
- `src/features/recognize/__tests__/`: la bandeja (`logic.test.ts`) y la geometría de encima de la cámara (`viewfinder.test.ts`); `features/preview/__tests__/file-drop.test.ts` comprueba que el arrastre global no hace nada con el diálogo abierto.

## Por dónde empezar para ampliarlo

- Detectar mejor en fondos difíciles: añadir un caso inventado a los tests de `detect.rs` y luego ajustar `EDGE_PERCENTILE`, `MIN_AREA` o `ASPECT_TOLERANCE`.
- Elegir mejor la impresión: `ART` y los pesos de `Signature::distance`; `MAX_ARTWORKS` pone tope a las descargas de las cartas con cientos de impresiones (tierras básicas, Sol Ring).
- El tacto del escáner: las constantes de arriba de `recognize/live.rs` y `CardScanner.INTERVAL_MS`.
- Aún no está: mover las esquinas a mano cuando la detección falla, la webcam en el escritorio, distinguir foil.

## Véase también

- [Identificación de cartas y OCR](Identificación-de-cartas-y-OCR): el OCR y la propuesta del nombre que comparte.
- [Búsqueda de cartas](Búsqueda-de-cartas) y [Añadir carta y variantes](Añadir-carta-y-variantes): dónde está el botón.
- [Móvil](Móvil): el plugin `android-extra`, JNI y las comprobaciones de la release.
- [Integración con Scryfall](Integración-con-Scryfall): impresiones e imágenes.
- [Almacenamiento y blobs](Almacenamiento-y-blobs): `app_cache_dir/reconocer/`.
