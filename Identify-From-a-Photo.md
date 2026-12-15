# Identify From a Photo

**English** · [Español](Identificar-por-foto)

«Identify from a photo» recognises **real** Magic cards from a picture: which card it is and which printing. It is reached from the [Card Search](Card-Search) screen (the recognised card opens its details) and from the [Add card](Add-Card-and-Variants) dialog (the recognised cards go into the open deck with their copies). On desktop the person drops or picks photos; on Android a **live scanner** recognises cards without pressing anything and chains them, one after another, the way dedicated collection apps do.

It is a different job from [linking an own image](Card-Identification-and-OCR): there the picture is a proxy whose title may be invented; here it is a photo of a printed card, with a background, perspective and light, and the printing matters. Both share the OCR and the name proposal.

## Files

| File | Responsibility |
|---|---|
| `src-tauri/crates/tapete-core/src/photo/` | Pure image work: `detect.rs` (the card's four corners in a photo), `rectify.rs` (homography and resampling to a flat 630 × 880 card), `signature.rs` (fingerprint of the illustration to compare printings), `mod.rs` (`Point`, `Corners`, `sharpness`, shared helpers). |
| `src-tauri/src/recognize/mod.rs` | From a photo to a `RecognizedCard`: `recognize` (detect + straighten) and `recognize_rectified` (OCR, name, printing). |
| `src-tauri/src/recognize/printing.rs` | Which printing: the footer, or the closest illustration among the printings of the name (`sort_by_image`). |
| `src-tauri/src/recognize/live.rs` | The live scanner: one-frame slot, worker thread, `Tracking` (when to read, when a card is new), JNI entry points. |
| `src-tauri/src/commands/recognize.rs` | Commands `recognize_photo`, `recognize_live_open`, `recognize_live_close`, `recognize_live_torch`. |
| `src-tauri/src/commands/identify.rs` | `read_image` (OCR of a card) and `propose` (the name proposal), shared with linking. |
| `src-tauri/plugins/android-extra/android/…/CardScanner.kt` | The Android camera: CameraX preview behind the transparent WebView and frames for Rust. |
| `src-tauri/plugins/android-extra/android/…/NativeBridge.kt` | The JNI bridge object (`checkNotifications`, `wantsFrame`, `deliverFrame`). |
| `src/stores/recognize-store.ts` | `useRecognize`: open dialog or scanner, mode (`search` or `deck`), the tray, the queue of photos. |
| `src/features/recognize/logic.ts` | Pure tray logic: start, arrive (same card adds a copy), choose, quantity, what to add. With tests. |
| `src/features/recognize/recognize-dialog.tsx` | The dialog (desktop and gallery), drop zone, `choosePhotos`. |
| `src/features/recognize/live-scanner.tsx` | The live scanner screen (Android). |
| `src/features/recognize/viewfinder.ts` | Pure geometry of the scanner overlay (`guideFrame`, `fitCorners`). With tests. |
| `src/features/recognize/tray.tsx` | One row per photo: straightened photo next to the proposed printing, how it was known, a selector to correct it, copies or «View card details». |
| `src/features/recognize/add-recognized.ts` | `addToDeck`: inserts the chosen cards like «Add card» does. |
| `src/features/recognize/recognize-button.tsx` | The «Identify from a photo» button (scanner on a phone, dialog on desktop). |

## The pipeline

```mermaid
flowchart TD
    F["photo (file, content:// or camera frame)"] --> D["photo::detect<br/>four corners or none"]
    D -- corners --> E["photo::rectify → 630 × 880"]
    D -- none --> W["whole photo stretched to 630 × 880"]
    E --> O["read_image: OCR (title, footer, rest)"]
    W --> O
    O --> P["propose: name index, footer, Scryfall"]
    P --> Q{"anything?"}
    Q -- no --> R["rotate 180° and read again"]
    R --> P
    Q -- yes --> I["printing::choose"]
    I --> A{"footer set + number<br/>of the same card?"}
    A -- yes --> X["exact printing (matchedBy = footer)"]
    A -- no --> B["printings of the name<br/>compare illustrations (matchedBy = artwork)"]
    B -- no images / no network --> N["name only (matchedBy = name)"]
```

### Finding the card (`tapete_core::photo::detect`)

Like a document scanner, on a 480 px grey copy of the photo (block average, so a 12 MP photo costs a few milliseconds):

1. Gaussian blur (`imaging::blur::gauss`, σ 1.2) and Sobel gradient magnitude.
2. The strongest 14 % of edges (but never weaker than 24, so a smooth photo does not invent edges), dilated one pixel to close gaps.
3. `rten_imageproc::find_contours` (the same crate the OCR already brings).
4. Each contour covering 8–99.5 % of the photo: convex hull, then Douglas-Peucker with a growing tolerance until four vertices remain. **Douglas-Peucker always keeps its first point**, so the hull is rotated to start at the point farthest from the centre (a corner); otherwise a point mid-side survives and a corner is cut. If no four-vertex polygon appears (a finger over a corner, very round sleeves), the minimum-area rectangle is used when the hull fills at least 85 % of it.
5. The quadrilateral must have the proportion of a card (63 / 88 = 0.716) within **20 %**, measured without the band the blur and dilation add around the contour (`BAND`, 2 px of the reduced image per side: with it every rectangle looks squarer). The tolerance is wide on purpose: a card seen from below in perspective reaches 0.84 (18 %); with a tighter 12 % the outer edge was rejected and the inner text box won. A 16:9 screen (a TV, a phone: 21 %) and a 2:1 box are rejected; on the emulator's virtual camera the TV used to pass as a card.
6. The largest that passes wins.

Corners are ordered clockwise starting at the card's top-left: the first side is one of the short ones, the one higher in the photo (or the left one when the card lies sideways). An upside-down card comes out rotated 180°; the reader fixes that by reading again rotated (`rotate180`).

### Straightening (`rectify`)

A four-point homography (8 × 8 system, Gaussian elimination with partial pivoting) maps the flat card to the photo; every output pixel is sampled bilinearly, with 2 × 2 or 3 × 3 samples per pixel when the card in the photo is much larger than 880 px tall (small footer text survives). Output: `WIDTH × HEIGHT` = 630 × 880. With no corners, the whole photo is stretched to that size (it may already be a scan).

### Reading and the name

`read_image` and `propose` are the two halves of the old `identify` in `commands/identify.rs`, split so that linking and photos share them (linking behaves exactly as before). `propose` runs with no hint and `typed = false`. A real card's English name is found through the local name index (`originals::search`), a printed name in another language through Scryfall's multilingual search, and the footer (`read_footer`) gives set, number and, on recent cards, the language.

If the first reading gives nothing (no confident name, no footer) the card was probably upside down: it is rotated 180° and read again, keeping whichever reading gave more.

### The printing (`recognize/printing.rs`)

1. **Footer.** If the footer gives set and number, `card_lang(set, number, language or en)` fetches that exact printing; it is used **only if it is the same card** as the proposed name (a misread footer can point elsewhere). `matchedBy = footer`, confidence `Exact`.
2. **Illustration.** Otherwise the printings of the name are fetched (`printings_query`, the query of `card_prints`, in the language of the proposal, or English if that language has none). They are grouped by `illustration_id` (a new optional field of `ScryCard`; old cached cards without it simply count each printing as its own group) and the first `MAX_ARTWORKS = 40` groups are compared: the `small` image of one printing per group is downloaded (four at a time) into `app_cache_dir/reconocer/<id>.jpg`, its `Signature` is computed and compared with the photo's. Printings are sorted by distance; those not compared go last, in Scryfall's order.
   - **Threshold.** The best illustration only counts if its distance is at most `IMAGE_THRESHOLD = 0.30`. With real cards the right art lands around 0.11 and the others around 0.5; a proxy, or an art Scryfall does not have, gives about 0.5 for everything. Above the threshold the result is `matchedBy = name` (the list stays sorted, but the person chooses).
   - **The frame, within the winning art.** Many printings share one illustration (Lightning Bolt by Christopher Moeller is in M10, M11, A25, 2X2, Jumpstart…) and their art fingerprints are identical. `refine_frame` reorders that block: printings in the card's language first (the language of the proposal or of the footer: the frames of one printing are the same in every language), and among them the one whose **whole card** (`Signature::of_zone(card, FULL)`) is closest to the photo, comparing one printing per set and number, at most `MAX_FRAMES = 12`. `matchedBy = artwork`.
3. **Name only.** Without network or images, or when no illustration passes the threshold, the proposal is the proposed card itself. `matchedBy = name`.

A card from another source (a Cockatrice token) has no printings: it is returned as is.

### The illustration fingerprint (`photo::Signature`)

The illustration window, in fractions of the card (`ART`: x 0.08–0.92, y 0.11–0.55, valid for modern and old frames and also for borderless art), gives two things:

- a **dHash** of 16 × 16 (each zone brighter than its right neighbour), robust to brightness, contrast, JPEG and slight blur;
- the mean colour of a 6 × 4 grid in **CIE Lab**, with the mean lightness subtracted (room light changes brightness more than hue).

`distance = 0.5 · Hamming/256 + 0.5 · min(mean ΔE / 40, 1)`. The size does not matter: Scryfall's 146 × 204 `small` and the 630 × 880 photo give the same fingerprint within 0.12.

## Commands

| Command | Signature | Notes |
|---|---|---|
| `recognize_photo` | `(path) -> RecognizedCard` | Reads the file through `file_access.rs` (an Android `content://` too, up to 80 MB), decodes it (EXIF orientation applied) and runs the pipeline. |
| `recognize_live_open` | `(channel: Channel<ScannerState>) -> ()` | Android only (`Unsupported`, `reason: camera` elsewhere). Downloads the OCR models if missing, starts the worker, opens the camera (asking for permission) and keeps the screen on (`ScreenUse::Scanner`). |
| `recognize_live_close` | `() -> ()` | Stops the worker, closes the camera, lets the screen sleep. Safe when nothing is open. |
| `recognize_live_torch` | `(enabled) -> bool` | Torch on or off; `false` if there is no flash. |

`RecognizedCard { corners?, thumbnail, readLines, candidates, best?, confidence, printings, matchedBy }`: `corners` in fractions of the photo (`null` = whole photo used), `thumbnail` a ~300 px JPEG `data:` URL of the straightened card, `printings` a list of `{ card, distance? }` best first, `matchedBy` one of `footer`, `artwork`, `name`, `nothing`.

Errors: camera without permission is `Unsupported` with `reason: camera_permission`, no usable camera is `Unsupported` with `reason: camera` (both translated in `lib/errors.ts`); image problems come through the usual `ImagingError` conversion (`ErrorCode::Image`).

## The live scanner (Android)

```mermaid
sequenceDiagram
    participant K as CardScanner.kt
    participant R as recognize::live (Rust)
    participant P as live-scanner.tsx
    P->>R: recognize_live_open(channel)
    R->>K: scannerOpen (permission, CameraX)
    loop every frame (≥ 120 ms apart)
        K->>R: NativeBridge.wantsFrame()?
        K->>R: NativeBridge.deliverFrame(rgba, w, h, rotation)
        R->>R: rotate, detect
        R-->>P: watching { corners, width, height, isReading }
        alt card still for 2 frames, sharp, not read yet
            R->>R: rectify, OCR, propose, printing
            R-->>P: recognized { recognized } (only if new)
        end
    end
    P->>R: recognize_live_close
    R->>K: scannerClose
```

- **The camera behind the page.** `CardScanner` adds a CameraX `PreviewView` (`FILL_CENTER`) to the WebView's parent, brings the WebView to the front and makes it transparent, like the `windowed` mode of the QR scanner, with the same CameraX version (1.5.1) so Gradle does not mix two. The scanner UI is React: while it is open `html[data-scanner]` makes `html` and `body` transparent and hides `#root` (without unmounting it, `index.css`); the scanner lives in a portal outside `#root`, so dialogs (a card's details) still appear above it. CameraX is bound to the activity's lifecycle and stops by itself in the background.
- **Frames without waste.** `ImageAnalysis` in `RGBA_8888`, keep-only-latest, about 1280 × 720. Before copying a frame Kotlin asks `NativeBridge.wantsFrame()`; Rust says yes only when its single slot is empty and the worker is idle. Rows are copied without their stride padding and handed over with `NativeBridge.deliverFrame(rgba, width, height, rotation)`, at most one every 120 ms. A newer frame overwrites an untaken one: there is never a queue.
- **Why JNI and not IPC.** A frame is about 3.7 MB; through the WebView IPC (JSON or base64) that would be unworkable, and `getUserMedia` is not wired in Tauri's Android WebView (`RustWebChromeClient` does not answer `onPermissionRequest`). JNI hands the bytes straight to the worker; the screen only gets small messages through a `Channel`.
- **When to read (`Tracking`).** Pure and tested with corner sequences:
  - a card counts as still when its corners move less than 2 % of the frame diagonal (`STILL_TOLERANCE`) for 2 frames (`STABLE_FRAMES`);
  - a jump above 15 % (`JUMP_THRESHOLD`) is another card (or a big move): it may be read again;
  - 6 frames with no card (`EXIT_FRAMES`) means it left: the same card counts again if it comes back;
  - a read that gives nothing waits 3 frames (`RETRY_FRAMES`); a blurry straightened card (`photo::sharpness` under 20) waits 1;
  - a card already read is not read again while it stays in view, and a reading that gives the card already in view is not sent.
- **The screen.** Top bar with close, torch and gallery; the guide frame (a card shape, 75 % of the space) and the detected outline (amber while reading); a status pill («Point at a card, straight on and in good light.», «Hold still a moment…», «Reading…», «Recognised: {card}»); the tray at the bottom (on the side in landscape) with the newest first and «Add to the deck» in deck mode. A recognised card vibrates briefly. Android's back button leaves the scanner: with something in the tray it goes to the dialog (nothing is lost), otherwise it closes. Without permission it explains and offers Android settings (`openCameraSettings`) or the gallery.
- **Overlay geometry** (`viewfinder.ts`): the preview fills the screen cropping what does not fit, so `fitCorners` scales the frame by `max(W / width, H / height)`, centres it and subtracts where the overlay box starts.

## The tray and the two modes

The dialog and the scanner share `useRecognize` and the same tray, so switching between them keeps it.

- A photo enters as «reading» (`startItem`), then arrives (`resolveItem`). **If another row already has the same chosen card it adds a copy there** and the new row disappears (scanning the same card twice means two copies). A row with no proposal does not count until a card is chosen.
- Each row shows the straightened photo beside the proposed printing's thumbnail (to compare), how it was known (exact by footer, by illustration, name only, «Check it: the name wasn't read completely.» for `Probable`, «Not recognised: choose the card.» for `None`) and a selector with the printings first (up to 40) and then the other proposed cards.
- **Search mode**: «View card details» opens the [card details](Card-Search) above (the scanner stays open).
- **Deck mode** (from «Add card», which closes first): copies per row and «Add to the deck». `addToDeck` fetches each card with `fetchCard` once, clones the extra copies with a fresh id, inserts them at the position the dialog was opened from (and in place of the blank slot, if any) in one undo step and announces «{n} cards added to the deck».
- Photos are read one at a time (a promise queue in the store); closing empties the tray and stops reading the rest. The dialog asks before closing while reading, and in deck mode with cards not yet added.
- **Dropping files**: the dialog listens to `onDragDropEvent` while open; the global drop handler of the preview (`useFileDrop`) does nothing while it is open, so dropped photos are not also added as own cards.

## Measurements

On a desktop CPU (release build), for a Spanish card rotated 12° on a noisy background in a 3000 × 2600 photo: detect and straighten 25 ms; OCR of the whole straightened card 185 ms median (title strip alone 82 ms, footer strip 108 ms). The title and the printed English name are read correctly. The whole chain against Scryfall (first run, with the downloads) takes 2–4 s: a Lightning Bolt photographed from M10 gives exactly M10 146 by its illustration and frame; a custom proxy whose art Scryfall does not have stays «name only». A phone is several times slower; `recognize::tests::benchmark_ocr` (`#[ignore]`, `TAPETE_DATOS` and `TAPETE_FOTO`) measures it on a device.

## Tests

- `tapete-core/src/photo/`: detection straight, rotated (±15°, −25°), sideways (90°), upside down (170°), in perspective, in a 3000 px photo, no card, a 2:1 box and a 16:9 screen; homography round trip and degenerate points; straightening a perspective photo back within a mean error of 6/255; fingerprint: the same art as a worse photo is closer than another art, size does not matter, the whole card tells two frames of the same art apart; sharpness. All on synthetic photos built from a fixed generator (`photo::extra_tests`).
- `src-tauri/src/recognize/`: whole photo when no card is found, corners as fractions, thumbnail as JPEG data URL; printing ranking with a fake `CardApi` (the photo's illustration wins, one download per illustration, cache on the second run, cards without image last, only 40 illustrations compared, the frame and the language decide within one art, nothing more is downloaded when no art is close); safe cache file names; `Tracking` sequences (read when still, no re-read nor repeat while in view, counts again after leaving, another card in its place, retry wait); frame rotation; no frames wanted with the scanner closed. Two `#[ignore]` tests: `benchmark_ocr` and `recognizes_a_real_photo` (the whole chain against Scryfall in a temporary folder: `TAPETE_MODELOS`, `TAPETE_FOTO`).
- `src/features/recognize/__tests__/`: the tray (`logic.test.ts`) and the overlay geometry (`viewfinder.test.ts`); `features/preview/__tests__/file-drop.test.ts` checks the global drop does nothing while the dialog is open.

## Where to start when extending

- Better detection on difficult backgrounds: add a synthetic case to `detect.rs` tests, then tune `EDGE_PERCENTILE`, `MIN_AREA` or `ASPECT_TOLERANCE`.
- Better printing choice: `ART` and the weights in `Signature::distance`; `MAX_ARTWORKS` bounds downloads for cards with hundreds of printings (basic lands, Sol Ring).
- Scanner feel: the constants at the top of `recognize/live.rs` and `CardScanner.INTERVAL_MS`.
- Not done yet: moving the corners by hand when detection fails, a webcam on desktop, telling foil apart.

## See also

- [Card Identification and OCR](Card-Identification-and-OCR) - the OCR and the name proposal it shares.
- [Card Search](Card-Search) and [Add Card and Variants](Add-Card-and-Variants) - where the button lives.
- [Mobile](Mobile) - the `android-extra` plugin, JNI and release checks.
- [Scryfall Integration](Scryfall-Integration) - printings and images.
- [Storage and Blobs](Storage-and-Blobs) - `app_cache_dir/reconocer/`.
