# Imaging and PDF

**English** · [Español](Imagen-y-PDF)

All image processing and all PDF writing happens in Rust, in `tapete-core`. One pipeline, in a fixed order, serves both the on-screen thumbnails and the printed images, so what you see is what prints. The PDF module draws a `PagePlan` (see [Layout Engine](Layout-Engine)) and never computes positions.

Source: `src-tauri/crates/tapete-core/src/imaging/` and `src-tauri/crates/tapete-core/src/pdf/`; the app-side glue is `src-tauri/src/render.rs` and `src-tauri/src/commands/export.rs` (see [Export](Export)).

## The pipeline

`imaging::pipeline::render(bytes, &RenderSpec) -> Result<Rendered, ImagingError>`:

```mermaid
flowchart TD
    A["bytes (blob)"] --> PT{"passthrough?"}
    PT -->|"yes: JPEG, right aspect, no edits, no bleed, no edge, no stamp"| OUT0["Rendered::Passthrough (original bytes)"]
    PT -->|no| B["decode.rs: decode to RGBA8 + EXIF orientation"]
    B --> C{"fillCorners?"}
    C -->|on| C1["corners::fill"]
    C -->|off| C2["corners::on_white"]
    C1 --> D["frame::fit: rotate, crop box, Lanczos3 stretch to exact trim px"]
    C2 --> D
    D --> E["adjust::apply (11 retouches)"]
    E --> F["edges::apply (optional edge darkening)"]
    F --> ST["seal::paint (only if RenderSpec.seal)"]
    ST --> G["bleed::extend (b px on all 4 sides)"]
    G --> H["encode::jpeg / encode::png"]
    H --> OUT1["Rendered::Encoded {bytes, format, width, height}"]
```

The module header (`imaging/mod.rs`) states the order: decode, corners, framing (rotation, zoom, offset, resampling), retouches, edge darkening, bleed, encode. The Tapete stamp, when asked for, is painted on the card at its trim size after edge darkening and before the bleed, so it never lands in what is cut off ([The Card Stamp](The-Card-Stamp)).

### `RenderSpec` (`pipeline.rs`)

Everything that changes the result of a render. Its `key()` is the SHA-256 (hex, 64 chars) of `(PIPELINE_VERSION, spec)` as JSON, so identical specs share one render and any change gives a different key.

| Field | Meaning |
|---|---|
| `blob`, `origin` | Source image in the blob store ([Storage and Blobs](Storage-and-Blobs)) and its `ImageOrigin`. |
| `edits` | `CardEdits { rotation, crop, adjust }`. |
| `edge` | `Option<EdgeDarkening>`: already resolved to `None` if it does not apply to this image (see `edge_for`). |
| `card` | `CardSize` in mm: the cell's trim size (large cards use their own). |
| `bleedMm`, `bleedMode` | Bleed to add and how to fill it (`clamp` = repeat the edge pixel, `mirror`). |
| `fillCorners` | Paint rounded corners with the border colour. |
| `target` | `SpecTarget::Dpi(f64)` for the PDF or `SpecTarget::Width(u32)` (trim width in px) for thumbnails. |
| `format`, `jpegQuality` | Output encoding. |
| `design` | `Option<DesignRef { fingerprint, face, lang }>`: the cell is a designed card, painted by the designer engine instead of read from the blob. |
| `seal` | `Option<DesignLang>`: paint the Tapete stamp in this language (sheet thumbnails). `None` for the PDF, where the stamp is vector text on top, and for every other image. Skipped when `None` (`skip_serializing_if`), so specs without a stamp keep the key they had before the field existed. |

`PIPELINE_VERSION` (currently 5) is part of the key: bumping it invalidates every cached render (`renders/` cache) when any output changes. Tests: `same_spec_same_key_and_any_change_another`.

### Why one pipeline

Decision: thumbnails and PDF images go through the same `render`; only `target` differs (`Width` vs `Dpi`). Retouch radii are in millimetres (`px_per_mm`), so a 488 px thumbnail and a 600 dpi print look the same (`adjust.rs` header).

### Passthrough

A JPEG is embedded untouched when all hold (`passthrough()`): no bleed, identity edits, no edge darkening, no stamp, target is `Dpi`, the file is a JPEG (`probe`), and its aspect ratio is within 0.5 % of the card's. Why: no re-compression, smaller and faster PDFs. Test: `untouched_63_88_jpeg_passes_through`.

### Decode (`decode.rs`)

`image::ImageReader` with guessed format and limits of `MAX_SIDE` (12 000 px per side, `imaging/mod.rs`); applies EXIF orientation; returns RGBA8. Errors: `Unsupported`, `TooLarge`, `Corrupt(msg)`. `probe.rs` identifies JPEG/PNG/WebP and measures without decoding (`imagesize`); this is what the blob store accepts.

### Corners (`corners.rs`)

Scryfall PNGs have transparent rounded corners and many scans have white ones; bleeding or cropping them would leave light triangles. Two behaviours, selected by `PrintSettings.fillCorners`:

- **Off (factory default).** `on_white`: transparent pixels are composited over white, the colour of the paper.
- **On.** `fill` paints with the border colour (median per channel of opaque pixels in a ring between 1 % and 2.5 % of the width from the edge, `edge_color`). Steps: (0) rounded corners with alpha: radius estimated from the first opaque pixel on the diagonal, everything outside the arc (plus 1.5 px of the anti-aliased rim) gets the border colour; (1) any remaining partial alpha is composited over the border colour; (2) for opaque images, flood-fill from each corner inside a box of 4 % of the width, only if the flooded region looks like a rounded corner.

Gotcha (guard in step 2): the flood is rejected unless it is roughly symmetric along the two edges and covers at most `MAX_CORNER` (30 %) of the box. Without the guard, a full-art card with a dark strip at the bottom flooded the whole strip and printed a border-coloured square in each bottom corner.

Decision: factory default is "off" because transparent corners coming out as paper-coloured is what most people expect when cutting, and `fill` is only worth it with bleed.

### Framing (`frame.rs`)

`fit(img, rotation, crop, dst_w, dst_h)`: rotate losslessly (`rotate_by`), compute a crop box (`rect`), resample with Lanczos3 (`fast_image_resize`, `use_alpha(false)`) straight to the exact trim size.

- `trim_px(card, target)` is the only function that computes pixel sizes: `mm_to_px` per axis for `Dpi`, `width x height/width` rounded for `Width`. `px_per_mm(card, trim_w)` gives pixels per mm for retouch radii and bleed.
- Decision: the image is **stretched** to the exact cell size, even if that distorts it slightly, and only cropped if its aspect ratio differs from the cell's by more than `MAX_STRETCH` = 15 % (`stretches`: `|src_aspect/dst_aspect - 1| <= 0.15`). Why: a card scan with a slightly different ratio would otherwise lose the name line or the footer to a crop; a stretch of a few percent is invisible, while a landscape photo stretched into portrait would be destroyed, so beyond 15 % it is cropped to cover (largest box with the cell's aspect ratio). The same stretch is what makes the 65 x 90 mm card size work: a 63 x 88 image fills it with less than 1 % of distortion instead of needing bleed (see [Export](Export#card-sizes)).
- `Crop { zoom >= 1, offsetX, offsetY in [-1, 1] }`: zoom divides the box; the offset moves the box inside the margin the zoom leaves, so it never leaves empty strips (`offset_leaves_no_empty_strips`).
- Tests in `frame.rs`: `a_similar_ratio_is_stretched_whole`, `name_line_is_not_lost`, `a_wide_image_is_cropped_at_sides`, `trim_measures` (63 x 88 mm at 600 dpi = 1488 x 2079 px; at width 488 = 488 x 682).

### The two artworks of a two-half card (`halves.rs`)

Scryfall gives a single `art_crop` for cards with `layout: "split"` (split, Fuse, Room and aftermath cards), with **both** halves' illustrations side by side, always upright (the first half on the left), even though on the card they are rotated. The designer wants one artwork per half, so `imaging::halves` (pure, no network) cuts that image at the seam:

- `seam(img, expected) -> u32`: the column where the second illustration starts, searched within ±3 % of the width (`WINDOW`) around the expected fraction. For each candidate column it takes, row by row, the colour jump against its left neighbour (sum of the RGB differences) and keeps the **median** over the rows; the column with the largest median wins (ties go to the one nearest the expected place). Why the median and not the sum: between two different pictures almost every row jumps, while a strong edge inside one picture only jumps on a few rows; with the sum, Commit // Memory missed the seam by 12 px.
- `half(img, expected, which)`: half 0 (left) or 1 (right), leaving out a few pixels on each side of the seam (`max(w / 200, 2)`), because JPEG blurs it. With no room to cut, the whole image is returned.
- Constants: `SPLIT_SEAM = 0.5` (split, Fuse, Room: two equal halves) and `AFTERMATH_SEAM = 0.612` (aftermath: the top half is wider; measured on Dusk // Dawn, Cut // Ribbons, Never // Return and Commit // Memory).

The caller is the app's `design::art::from_scryfall` (see [Designer-App-Layer](Designer-App-Layer)). Tests: `seam_is_found_even_off_position`, `each_half_carries_only_its_frame`, `a_tiny_image_does_not_break`.

### Retouches (`adjust.rs`, `blur.rs`)

Eleven adjustments in `model::Adjustments` (brightness, exposure, contrast, saturation, warmth, vibrance in -100..100; sharpness, clarity, noiseReduction, vignette, fade in 0..100). Fixed order: noise reduction, exposure, brightness, contrast, warmth, saturation, vibrance, clarity, sharpness, fade, vignette. Identity adjustments return immediately. Blurs are a 3-pass box approximation of a gaussian (`blur.rs`, constant cost per pixel regardless of radius); radii are in mm times `px_mm`.

### Edge darkening (`edges.rs`)

For old scans with greyish black borders. `EdgeDarkening { enabled, mode, amount, widthPct, autoDetect, applyScryfall, applyUploads, applyBacks }`; modes `ContrastEdges` (scale colour by 1 - amount inside the border zone), `SolidBlack`, `Threshold`.

- `autoDetect`: `has_dark_border` samples a 1.5 % outer ring; mean luma > 0.55 (light border) or standard deviation > 0.12 (art to the edge) means "do not touch" (white-border, borderless and full-art cards).
- The zone is found per row/column from each edge inward while pixels are "border-like" (luma < 0.40 and low saturation), within `widthPct` of the width.
- Which images it applies to is decided by `pipeline::edge_for(settings, origin, is_back)`: never for `ImageOrigin::Designed` (those already carry their frame); otherwise per origin (`applyScryfall` for the two Scryfall origins, `applyUploads` for uploads, none for generated), and for backs only `applyBacks`.

### Bleed (`bleed.rs`)

`extend(img, b, mode)` adds `b = round(bleedMm * px_mm)` pixels on all four sides, repeating the edge pixel (`Clamp`) or reflecting (`Mirror`), parallelised with rayon. The render always carries the full bleed on all four sides; the PDF (and the screen) crop it with each slot's `bleed` rectangle, which shrinks the bleed towards neighbouring cards (see [Layout Engine](Layout-Engine)). At 600 dpi, 1 mm is 24 px (`one_mm_at_600_ppi_is_24_px_per_side`).

### Encode (`encode.rs`)

`jpeg(img, quality)`: RGB (alpha dropped, corners are already filled), quality clamped to 1..=100, 4:2:0 subsampling (what `image` gives). `png(img)`: RGBA, `CompressionType::Fast`, adaptive filter. Both are deterministic (same pixels, same bytes), which the render caches and byte-identical PDFs rely on (tests `png_is_deterministic_and_lossless`, `jpeg_is_deterministic_and_drops_alpha`).

`in_format(img, ImageEncoding, quality)` writes the single-card formats (PNG, JPEG, WebP lossless, TIFF, BMP); formats without alpha (JPEG, BMP) get the card composited on white. `render_rgba` is the pipeline up to pixels (what `render` runs before encoding), used to save a card in any of those formats.

### Designed cards: `render_from_image`

For a cell whose card has a design, the designer engine paints the card at the exact trim size and dpi (`RenderTarget::Print`, see [Designer App Layer](Designer-App-Layer)), and then only the tail of the pipeline runs: `render_from_image` does bleed and encoding (and the stamp, if `seal` is set), with no corners, framing, retouches or edge darkening.

## App-side glue (`src-tauri/src/render.rs`)

| Function | Role |
|---|---|
| `slot_spec(slot, img, edits, settings)` | Builds the print `RenderSpec` from a plan `Slot`: edits only if `slot.applyEdits`; `edge` via `edge_for` (a `SlotFace::Back` is a back, a `DfcFace` is not); `card` = the slot's trim size (so large cards use their own size); `bleedMm = slot.bleedFullMm`; `target = Dpi(settings.quality.dpi())`; format and quality from `settings.encoding`; `seal: None` (the PDF stamps on top, so a JPEG can still pass through). |
| `thumbnail_spec(blob, img, params, width)` | Thumbnail spec: `Width(width)`, always JPEG quality 85, edits, bleed and `seal` from `PreviewParams`. |
| `AppState::thumbnail(blob, params, width)` | Renders a thumbnail with a disk cache at `app_cache_dir/renders/<key>.jpg`. Deleting the cache loses nothing (test `thumbnail_is_cached_and_served_from_cache`). |
| `render_for_pdf(state, spec)` | Print render, no disk cache (too large; test `print_render_leaves_nothing_in_cache`). |
| `AppState::read_blob(hash)` | Reads a blob's bytes, probes its size and reads its origin from the `blobs` table. Unknown or malformed hashes give `ErrorCode::NotFound`. |
| `impl From<ImagingError> for AppError` | `Unsupported` -> `ErrorCode::Unsupported`; `TooLarge` -> `ErrorCode::Image` with `reason=too_large`; others -> `ErrorCode::Image` with `detail`. |

Decision: the decks' images live in the blob store (they are data the deck depends on), while `renders/` in the cache directory holds only derived thumbnails and can be deleted at any time ([Storage and Blobs](Storage-and-Blobs)).

## The PDF (`pdf/`)

Written with `krilla` (version in `crates/tapete-core/Cargo.toml`, features `raster-images` and `simple-text`). `pdf/mod.rs` documents how krilla draws, verified against its code: the `Surface` origin is top-left in points; `draw_image(img, size)` puts the image's top-left at the current origin; a 180 degree turn about a point is `Transform::from_rotate_at(180, cx, cy)`; a JPEG is embedded as-is with `DCTDecode`; images with identical content are written once.

### `compose` (`pdf/compose.rs`)

```rust
pub fn compose(
    plan: &PagePlan, guides: &CutGuides, meta: &PdfMeta,
    slot: impl FnMut(&Page, &Slot) -> Result<Option<SheetCell>, PdfError>,
    page_done: impl FnMut(usize) -> bool,
) -> Result<Vec<u8>, PdfError>
```

`SheetCell { image: Image, seal: Option<SlotSeal> }` is what goes in a slot: the prepared image and its stamp (`SlotSeal { lang, placement }`, decided by `seal::place` from the image, see [The Card Stamp](The-Card-Stamp)). `PdfMeta { title, document_id, sheet }`: `sheet` is the language of the line in each sheet's margin (the app's), `None` only for the calibration sheet, which has no cards.

For each `Page` in the plan: start a krilla page of `widthMm x heightMm` (converted with `mm_to_pt`), for each slot ask the callback for its `SheetCell` (`None` = blank), call `draw_slot` and then, if it has one, `draw_seal` (the stamp as vector text over the card's trim, with an optional semi-transparent pill), then `draw_lines` for the page's guides and, if `meta.sheet` is set, `draw_sheet_line` (the sheet line, in the bottom or top margin, `pdf::seal::sheet_baseline`), finish. The stamp's fonts are loaded once per document (`Fonts`) and krilla embeds only the glyphs used. After each page `page_done(i)` is called; returning `false` aborts with `PdfError::Cancelled` (this is how export cancel and progress work).

`draw_slot(surface, slot, image)`:

1. Push a clip path: the slot's `bleed` rectangle (so neighbouring bleeds never overlap).
2. Translate to `(trim.x - bleedFullMm, trim.y - bleedFullMm)` and draw the image at `(trim.w + 2*bleedFullMm) x (trim.h + 2*bleedFullMm)`: the image has the full bleed on all sides; the clip keeps only what the plan allows.
3. Pop the two states.

`draw_lines`: all guide segments of a page as a single path stroked with `LineCap::Butt`; colour from `color_hex` (`#rrggbb`; anything unparsable is black); stroke width `css_px_to_pt(widthPx)` with a floor of 0.05 pt.

`document(meta)`: no XMP metadata; title from the deck; producer and creator "Tapete" (the visible name of the app); `document_id` from `PdfMeta`. There is no date, so the same deck produces the same bytes (test `same_input_gives_same_bytes`); the export layer derives `document_id` from a hash of the plan and the image keys.

Errors (`PdfError`): `Geometry`, `Image(msg)`, `Write(msg)`, `Cancelled`. The app maps them in `commands/export.rs`: `Cancelled` -> `ErrorCode::Cancelled`, others -> `ErrorCode::Pdf` with `detail`.

### DPI and file size

- DPI is a property of the render, not of the PDF: `Quality::{Dpi300, Dpi600 (default), Dpi900}` -> `RenderSpec.target = Dpi(..)`. The PDF page is in points; the image is drawn scaled to the physical size, so effective dpi = pixels / physical inches.
- `pdf/estimate.rs` `bytes_per_image(card, dpi, bleed, format, quality)` estimates bytes per image: pixel count (trim plus bleed) times a per-pixel factor (`0.15 + 0.30 * (quality/100)^3` for JPEG, `2.2` for PNG). `commands/export.rs` multiplies it by the number of distinct images to warn before a huge export (see [Export](Export)). Test: `jpeg_95_at_600_ppi_is_about_a_megabyte`.

### Calibration sheet (`pdf/calibration.rs`)

`calibration(settings, CalibrationTexts) -> Vec<u8>` writes a two-page duplex alignment sheet (forces long-edge duplex if the setting is off, disables DFC interleaving and guides). It builds a deck of empty cards filling one sheet and runs the normal `plan`, so the geometry is exactly the print geometry. Front: each cell outline, its label and two mm rulers (+-5 mm) crossing at the centre. Back: a red cross at the centre of each cell, placed with the same mirror, rotation and row offsets as real backs. Holding the sheet to the light from the front, the cross' offset from the rulers is the printer misalignment per row. The label font is Caladea (`pdf/mod.rs` `FONT`, bundled in `assets/fonts/`). The UI flow (measure, "Correct with the measured values") is in `src/features/export/align-rows.tsx`. Tests: `two_pages_and_back_crosses_follow_plan`, `back_offset_moves_cross_mirrored`.

## Tests that guard this area

| Test file / name | Guards |
|---|---|
| `imaging/pipeline.rs` tests | cache key sensitivity, JPEG passthrough, PNG with bleed at 300 dpi gives 768 x 1063, `edge_for` rules |
| `imaging/frame.rs` tests | stretch vs crop, name line preserved, crop box bounds, trim sizes |
| `imaging/halves.rs` tests | seam found off the expected place, each half keeps only its picture, tiny images do not break |
| `imaging/corners.rs`, `edges.rs`, `bleed.rs`, `encode.rs`, `decode.rs`, `probe.rs` | each stage |
| `pdf/compose.rs` tests | two A4 pages for 10 cards, one embedded image for identical copies (DCT), deterministic bytes, images exactly where the plan says, guides only on fronts, one stamp per card and one line per sheet without touching the image, the sheet line outside cards and guides |
| `seal.rs` tests, `with_seal_only_the_bottom_strip_changes` | the stamp: texts and glyphs, placement, contrast, pill, painting only its strip (see [The Card Stamp](The-Card-Stamp)) |
| `pdf/calibration.rs`, `pdf/estimate.rs` | calibration sheet, estimate |
| `src-tauri/src/render.rs` tests | specs from slots and previews, cache behaviour, error mapping |

## Where to start when extending

- New retouch: add the field to `model::Adjustments` (+ `is_identity`), implement in `adjust.rs` in the fixed order, bump `PIPELINE_VERSION`, run `pnpm bindings`, add the UI in the card editor ([Card Editor Dialog](Card-Editor-Dialog)).
- Anything that changes the pixels of a render must bump `PIPELINE_VERSION`, or stale cached thumbnails will survive.
- Do not compute positions in `pdf/`: add them to `layout::plan`.

## See also

- [Layout Engine](Layout-Engine)
- [Export](Export)
- [Live Preview](Live-Preview)
- [Storage and Blobs](Storage-and-Blobs)
- [Designer Overview](Designer-Overview)
- [Designer App Layer](Designer-App-Layer)
- [Card Editor Dialog](Card-Editor-Dialog)
- [The Card Stamp](The-Card-Stamp)
