# The Card Stamp

**English** · [Español](El-sello-de-las-cartas)

Every card that leaves the app on paper or as an image file carries a small line, «Tapete · Not for sale», in the card's own language, and every PDF sheet carries «Made with Tapete · Not for sale» in its margin, in the app's language. The stamp **cannot be turned off**; only **its look** can be chosen (size, weight, position and pill, see [Its look](#its-look-sealstyle)). All of it lives in `tapete-core::seal` (`src-tauri/crates/tapete-core/src/seal.rs`) and `tapete-core::pdf::seal` (`src-tauri/crates/tapete-core/src/pdf/seal.rs`); the app only decides where to ask for it.

## Why it exists

- **No proxy can pass for an official card without anyone noticing.** A proxy printed with the app is meant for casual play and testing; a visible «not for sale» on the face of the card stops it from being sold or traded as a real one by accident or in bad faith further down the line.
- **It is the mark the community recommends for proxies.** Marking proxies as not genuine on the front is the usual community advice; a line under the copyright, where real cards keep small print, does that without hiding any part of the card.
- **It protects the app.** A tool that makes undetectable copies is exposed; one whose every output says where it came from and that it is not for sale is not.

### Why it cannot be turned off

A switch would defeat the point: the cards that most need the mark are exactly the ones whose maker would switch it off. There is no setting, no field in `PrintSettings` and no parameter in `export_pdf` or `card_export_image` that skips it (`PrintSettings.seal` only changes how it looks, and keeps it on the card's border and above a minimum size); in `commands/export.rs` every slot that has an image gets a `SlotSeal` (comment: «The seal cannot be turned off»), and the tests check that each card and each sheet has its text.

### What it does not protect against

Whoever edits the PDF or the image with another program can remove it: in the PDF it is ordinary text over the card, in an image it is a few rows of pixels. The stamp guarantees that a card made with the app cannot lose it **by accident** (forgetting a setting, sharing a file without thinking), not that a determined person cannot strip it.

## What it says

`src-tauri/crates/tapete-core/assets/seal/texts.json` holds two tables, each with the 15 interface languages (`es`, `en`, `fr`, `de`, `it`, `pt`, `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs`, `zht`):

| Table | Where it goes | Language | Example (`en`) |
|---|---|---|---|
| `card` | On every card | The card's (`seal::card_language`) | `Tapete · Not for sale` |
| `sheet` | In the margin of every PDF page | The app's (`export_pdf` receives `lang`) | `Made with Tapete · Not for sale` |

`card_text(lang)` and `sheet_text(lang)` read them; a missing language falls back to English, and if the JSON could not be read at all, to built-in English strings. «Tapete» is never translated. The texts are not in the `src/i18n/` dictionaries because Rust paints them, and the card text follows the card, not the interface.

## Where it goes, and where it does not

| Output | Stamp | How | Code |
|---|---|---|---|
| PDF export | Yes, on every slot with an image (fronts, backs, large cards) plus the sheet line | **Vector text over the card image** | `pdf::seal::draw_seal`, `draw_sheet_line`, called from `pdf::compose` |
| Sheet thumbnails in the preview | Yes | Painted into the thumbnail pixels | `slot-view.tsx` sends `PreviewParams.seal = slot.seal`; `render.rs` `thumbnail_spec` sets `RenderSpec.seal` |
| One card saved as an image (right-click → «Export image») | Yes | Painted | `commands/card_image.rs` `generate` calls `seal::paint_styled` with the deck's look |
| PNG export of designed cards | Yes, in each exported language | Painted | `design/png.rs` `export_png` calls `seal::paint_styled(&mut image, t.lang, Origin::Design, seal)` |
| Calibration sheet | No (it has no cards) | | `PdfMeta.sheet = None` in `pdf/calibration.rs` |
| Game table, card designer, lists, variant grids, other thumbnails | **Never** | | `table/setup.rs` and every other `RenderSpec` set `seal: None`; only `SlotView` puts `seal` in `PreviewParams` |

Why the table and the editor stay clean: they are working views, not something that is printed or shared, and the stamp would cover the bottom of the card where the artist and set lines are being read or edited.

### Why vector text in the PDF

In the PDF the image of each card is not touched: `slot_spec` sets `seal: None`, so a JPEG that already fits keeps going in byte for byte (`passthrough`, see [Imaging and PDF](Imaging-and-PDF)), without re-compression, and identical copies are still embedded once. The stamp is drawn on top with krilla as glyphs of an embedded font subset, so it is sharp at any DPI, adds no image data and is searchable and copyable (the glyphs carry their text ranges, so the PDF has a Unicode mapping). Painting it into the pixels would have forced every card through decode and re-encode.

## Where on the card

```text
 ┌─────────────────────────┐
 │ title               cost│
 │        artwork          │
 │ type line               │
 │ rules text              │
 │ artist · set · copyright│  <- printed line of small print
 │  Tapete · Not for sale  │  <- the stamp, centred, below it
 └─────────────────────────┘
```

Centred in the bottom strip, **below** the artist and copyright line: printed cards leave a free border of about 2.5 mm there. Rejected alternatives:

- **Bottom-left corner:** on borderless and full-art cards that is where the collector number, set code and artist go; the stamp would cover them.
- **Top:** the title bar and the crowns of legendary or special frames reach the top edge.

They are still not where the automatic place looks. Since the look can be chosen, whoever prefers a corner, the top or a side picks it as a fixed place, knowing what it may cover there.

### Size and candidate places (`SPOTS`)

`SIZE = 0.0205` is the em size as a fraction of the card height: 1.80 mm (about 5.1 pt) on an 88 mm card, the size of the copyright text on printed cards. `SPOTS` lists four candidate places, in order of preference, each a `Position { scale, base, align, side }` (scale over `SIZE`; `base`, the baseline as a fraction of the height from the edge; `align`, centred or against one end; `side`, the edge, the bottom for all of these):

| # | `scale` | `base` | Note |
|---|---|---|---|
| 0 | 1.00 | 0.0135 | The usual place |
| 1 | 1.00 | 0.0118 | A bit lower |
| 2 | 0.88 | 0.0108 | Lower and smaller |
| 3 | 0.80 | 0.0100 | About 4.1 pt, descenders about 0.5 mm from the cut |

The lower places exist because the custom frames of the designer and of frame packs often put their footer lower than printed cards do; the stamp moves down rather than up so it never covers the artist line.

### Own images and designed cards (`Origin`)

The places above are for an **own image** (or a Scryfall one), whose footer is unknown: it keeps exactly that behaviour (`Origin::Custom`, what `place` does). A **designed card** (from the editor: its sheet slot, the PDF, the PNG export and «Save as image» of a designed face) is placed with `place_as(img, line, Origin::Design)`, because its footer is known: the first line carries only the number and rarity on the left, the second the artist and the rights. It tries, in order, for each of these places first centred and then pressed to the right margin (`Position.align = Align::End`, `UPPER_FOOTER_RIGHT` for the first line, right edge at 87.5 % of the width):

1. `UPPER_FOOTER` (scale 0.90, baseline 0.0505): on the **first footer line**, level with «0016  R», above the artist and copyright line and below the frame line.
2. The four `SPOTS` at the bottom.

The factory footer puts the artist at the centre-left of both lines and has the power/toughness box reach the first line on the right, so there the stamp ends up at the bottom right, clear of everything. A designed card also has a stricter plainness test: besides the standard deviation, no more than `MAX_STROKES` (0.04 %) of the pixels in the ink box may be far from the mean (`STROKE`, 28 levels), which keeps the stamp away from the thin tails of letters that the deviation alone does not notice. The pill fallback is unchanged and stays at the bottom, centred.

### Choosing a place and a background (`place`)

`place(img, line)` looks at the card already cut to size (no bleed) and, for each `Position` in order, measures the luminance of the rectangle the ink will cover (`Rect.ink`). Transparent pixels (rounded corners) are treated as white paper.

- The **first place whose background is plain** (luminance standard deviation ≤ `FLAT`, 14 on 0–255) wins, and the stamp goes there alone (`Backdrop::Band`), in white or black, whichever has more contrast with that background. Against a plain background the better of the two always gives at least 4.58:1, above the 4.5:1 that WCAG AA asks of small text.
- If **no place is plain** (borderless or full-art cards, where the artwork reaches the edge), the place with the least variation is used with a **semi-transparent dark pill** behind white text (`Backdrop::Pill`, `PILL_OPACITY = 0.62`, chosen so white text keeps at least 4.5:1 over any background).

The result is a `Placement { spot, background, weight }`, and `Placement::color()` gives the text colour. `spot.scale` already carries the chosen size, so whoever draws it needs nothing else.

## Its look (`SealStyle`)

The look is chosen in the export panel («Tapete seal», `export-panel.tsx`) and saved in `PrintSettings.seal` (`seal::SealStyle`), so it goes with the deck, its undo history and its print presets. Decks and presets of earlier versions read the factory look (`#[serde(default)]`).

| Field | Values | Factory | What it does |
|---|---|---|---|
| `size` | percent, `MIN_SIZE`–`MAX_SIZE` (80–150) | 100 | Multiplies every `Position.scale` (`SealStyle::factor`, which also clamps whatever is outside the range). |
| `weight` | `Normal`, `Thin` | `Normal` | Montserrat at `wght` 600 or 400 (`THIN_WEIGHT`). The CJK subsets have a single weight and stay at 600. |
| `position` | `Auto`, `BottomLeft`, `BottomCenter`, `BottomRight`, `TopLeft`, `TopCenter`, `TopRight`, `Left`, `Right` | `Auto` | `Auto` is the search described above. Any other is a fixed place (`SealPosition::spot`): there and nowhere else, with white or black text by contrast, or the pill if the background is not plain. |
| `pill` | bool | false | Always on the dark pill, even over a plain border. |

What the look never does, on purpose: **it never removes or hides the stamp**. The size has a floor (80 %, about 4.1 pt, the smallest of `SPOTS`), the colour is still chosen by contrast (a fixed colour could vanish on a matching border) and every fixed place is on an **edge** of the card, never towards the middle, where it would cover the art or the rules.

### Edges and the seal's own frame

`Position.side` (`Side::Bottom`, `Top`, `Left`, `Right`) is the edge; `Position.align` (`Align::Start`, `Center`, `End`) where along it. At the top the baseline is measured so that the top of the letters sits `TOP_GAP` (0.9 % of the height) from the edge, mirroring the gap below the descenders at the bottom. On the sides the stamp is **vertical**, with the foot of the letters towards the outside: on the left it reads downwards, on the right upwards. The em is always taken from the card's height, so the stamp is the same size on every edge.

`rect` works in the **seal's own frame**: the card turned so that its edge is at the bottom, where the line is always horizontal (at the top and bottom it is the card's own frame). `Rect::to_card(u, v)` takes a point of that frame to the card, `Rect::transform()` gives the same thing as an affine matrix (tiny-skia's `from_row` order), and `ink_on_card` / `box_on_card` give the boxes already turned. So the background test looks at the right pixels on every edge, `seal::draw` paints the line horizontally in a small canvas and blends each pixel into its turned place on the card, and `pdf::seal::draw_seal` pushes that transform before drawing the same glyphs and pill. One calculation, as before, for every edge.

### One calculation for screen and paper

As with `PagePlan` ([Layout Engine](Layout-Engine)), there is a single geometry:

- `text_line(text, lang)` places the glyphs: for each character, its glyph id, its x in ems and its advance, read from the font's character map and metrics at the stamp weight. **No kerning and no shaping**, on purpose: the image painter (tiny-skia) and the PDF writer (krilla) draw from the same `TextLine`, so they cannot disagree because two text layout engines did.
- `rect(line, width, height, spot)` returns, in whatever unit the caller uses (pixels for an image, points for the PDF), the em size, the text origin and baseline, the pill rectangle and the ink rectangle. Everything is a fraction of the card size, so a 244 px thumbnail and a 900 dpi print put the stamp in the same relative place.
- `paint(img, lang)` (images) and `pdf::seal::draw_seal` (PDF) draw the same `TextLine` in the same `Rect`; the pill is the same `pill()` path (`Stroke` list) in both.

For the PDF, the placement is decided while preparing each image: `seal::placements(bytes, width_mm, bleed_mm, langs, origin, style)` decodes the prepared image, crops its bleed and runs `place_styled` once per language with the deck's `PrintSettings.seal`. The same image can appear in slots of different languages, and the text width changes where it fits, so `RenderOrder.languages` in `commands/export.rs` collects the languages per image key. If no placement was computed for a slot, the export falls back to `SPOTS[0]` with a pill, the safe choice on any background.

`place` always looks at the card at the same size: before measuring, it scales the image to `LOOK_WIDTH` (400 px wide, `Triangle` filter), whatever resolution it receives. A thumbnail (146–745 px) and a print image (300–900 dpi) therefore measure the same pixels and choose the same place and background, even when a background is right at the plain threshold. Why: it is the same rule as the one geometry for screen and paper; the preview must show the stamp exactly where it will print, and measuring at each resolution would let small differences in detail push the two to different choices.

### The sheet line

`pdf::seal::sheet_baseline(page)` centres «Made with Tapete · Not for sale» (6 pt, grey 120) in the bottom margin, below every card's bleed and every cut guide, if that margin is at least 3.2 mm; otherwise in the top margin; if neither fits, the page has no line (the cards still carry their own stamp). It is written in the app's language because it speaks to whoever holds the sheet, while the card stamp follows the card.

## Which language a card gets

`seal::card_language(card, lang_deck)`:

1. A designed card (`card.design` is set): the deck's design language (`PrintSettings.designLang`), the language the card is painted in.
2. Otherwise the language of the image: `CardMeta.imageLang` (custom images say it separately), then `CardMeta.lang` (the printing).
3. If neither is known, the deck's design language.

`seal::language(code)` maps a Scryfall or interface code to a `DesignLang`; anything outside the 15 (Latin, Hebrew, Phyrexian…) is English. `layout::plan` stores the result in `Slot.seal` (both faces and the back of a card get the card's language), so neither the screen nor the PDF decides: `SlotView` passes `slot.seal` and the export uses `slot.seal`. The PNG export of designs uses each task's own language (`t.lang`).

The sheet line uses the interface language: `exportTo` (`src/features/export/actions.ts`) sends `lang: readLanguage()`, and `export_pdf` turns it into a `DesignLang` with `seal::language` (English if missing or unknown).

## Fonts

| Languages | Font | Why |
|---|---|---|
| Latin and Cyrillic (11 languages) | Montserrat, the variable font already bundled in `assets/fonts/Montserrat-Variable.ttf`, at weight `WEIGHT = 600` (or `THIN_WEIGHT = 400` with the thin look) | The default instance of the variable font is weight 100, far too thin for 5 pt on paper; 300 is also lost on paper, so the thin look stops at 400. `location` sets `wght` for metrics and outlines (`TextLine.weight` carries it), and the PDF embeds one instance per weight used with `Font::new_variable(.., [("wght", w)])` (`pdf::seal::Fonts` keys them by language and weight). |
| Japanese, Korean, Simplified and Traditional Chinese | `assets/seal/seal-{ja,ko,zhs,zht}.ttf`: subsets of Noto Sans JP/KR/SC/TC, already at weight 600, about 7 KB each | Montserrat has no CJK glyphs, and the full Noto CJK fonts (10–18 MB each) are downloaded separately and only on demand (`cjk_fonts.rs`). The stamp must work always, so tiny subsets with only the characters of the stamp texts are compiled into the app. |

`scripts/seal-fonts.py` makes the subsets with fontTools: it downloads the same pinned Noto files as `src-tauri/assets/cjk-fonts.json` (fixed commit of google/fonts, SHA-256 checked), instances them at weight 600, keeps only the characters of the `card` and `sheet` texts of that language and writes `seal-<lang>.ttf` plus `Noto-CJK-LICENSE.txt` (OFL). The output is reproducible. Usage is in its header:

```sh
python3 -m venv /tmp/ft && /tmp/ft/bin/pip install fonttools==4.55.3
/tmp/ft/bin/python -I scripts/seal-fonts.py <download folder>
```

**Run it again whenever a `ja`, `ko`, `zhs` or `zht` text in `texts.json` changes**: a new character would have no glyph in the subset. The test `all_fifteen_languages_have_text_and_glyphs` fails if that happens.

## Caches and fingerprints

- `RenderSpec.seal` is `Option<DesignLang>` with `skip_serializing_if = "Option::is_none"`. `RenderSpec::key()` hashes the spec as JSON, so a spec without a stamp serialises exactly as before and keeps its key: existing thumbnails and renders stay valid, and `PIPELINE_VERSION` did not change. A stamped sheet thumbnail has a different key from the unstamped thumbnail of the same image used elsewhere (lists, variants), so both live side by side in `app_cache_dir/renders/`.
- With `seal` set, `passthrough()` is false (the pixels change), and `render_rgba` / `render_from_image` paint the stamp on the card at its trim size **before** the bleed is added, so it never falls in what is cut off.
- Designs do not change their fingerprint (`fingerprint`): the stamp is painted after the designer engine, onto the finished image, and is not part of the effective design, so design previews and caches are untouched.
- `PreviewParams.seal` is optional (`#[ts(optional)]`, `serde(default)`), so older `/r/` URLs still parse.
- The look goes in `RenderSpec.seal_style` with `skip_serializing_if = "SealStyle::is_factory"`: the factory look keeps every existing key, and another look gets its own thumbnails. The sheet thumbnail receives it in `PreviewParams.seal_style` (`slot-view.tsx` sends `settings.seal`); `card_image.rs` uses the deck's `PrintSettings.seal`, and the PNG export of designs receives it as a parameter of `design_export_png` (the deck's, from `png-dialog.tsx`).

## Flow

```mermaid
flowchart TD
    D["Deck"] --> P["layout::plan"]
    P -->|"seal::card_language"| S["Slot.seal (DesignLang)"]
    S --> SV["SlotView (slot-view.tsx)"]
    SV -->|"PreviewParams.seal"| R["tapimg:// /r/ → AppState::thumbnail"]
    R -->|"thumbnail_spec: RenderSpec.seal = Some"| RR["render_rgba: frame, retouch, edges, seal::paint, bleed"]
    RR --> TH["sheet thumbnail with the stamp painted in"]
    S --> EX["export_pdf(deck, path, zip?, lang)"]
    EX --> EN["render_order: slot_spec (seal: None) + RenderOrder.languages"]
    EN --> PR["render_for_pdf / render_design_for_pdf (JPEG may pass through)"]
    PR -->|"seal::placements (crop bleed, place per language)"| CO["Placement per (image key, language)"]
    CO --> CP["pdf::compose: SheetCell { image, seal }"]
    CP --> DS["draw_slot, then draw_seal (vector text)"]
    CP -->|"PdfMeta.sheet = app language"| DL["draw_sheet_line"]
    DS --> PDF["PDF"]
    DL --> PDF
```

## Tests

| Test | File | Guards |
|---|---|---|
| `all_fifteen_languages_have_text_and_glyphs` | `tapete-core/src/seal.rs` | Every language has both texts, they contain «Tapete», and every character has a glyph with an advance in its font (catches a stale CJK subset). |
| `fits_a_card_without_squeezing_and_far_from_cut` | `seal.rs` | In every language and every `Position`: inside the card with side margins, descenders at least 0.5 mm from the cut, top of the ink below the artist line, em never under ~4 pt. |
| `language_of_a_card` | `seal.rs` | Codes map to `DesignLang`; unknown or missing codes are English. |
| `on_flat_border_goes_alone_with_contrast` | `seal.rs` | Plain dark border → white text, plain light → black, awkward greys still go without a pill. |
| `over_art_goes_in_a_pill` | `seal.rs` | A busy background gets the pill. |
| `low_footer_finds_a_lower_spot` | `seal.rs` | A line of text where the usual place is pushes the stamp to a lower place that does not touch it. |
| `painting_changes_only_the_seal_strip` | `seal.rs` | Painting changes only pixels inside the stamp box (Spanish, Japanese, Russian). |
| `the_factory_look_is_the_default_and_is_not_written` | `seal.rs` | An empty `SealStyle` reads as the factory one and the size is always clamped to 80–150 %. |
| `every_fixed_spot_stays_on_its_edge_at_every_size` | `seal.rs` | Every fixed place, language, weight and size (80, 100, 150 %): on the card, within the outer 8 % of its edge, vertical on the sides and horizontal at the top and bottom. |
| `size_and_weight_change_the_line` | `seal.rs` | The thin weight narrows the Latin line and leaves the CJK one as it is; the size scales the em. |
| `a_fixed_spot_and_the_pill_are_kept` | `seal.rs` | A fixed place is kept, with contrast on a plain border and the pill over the art; `pill` forces the pill. |
| `on_the_sides_only_that_strip_changes` | `seal.rs` | Painted on a side, only that side's strip changes, centred along the edge. |
| `the_frame_turns_the_same_for_box_and_transform` | `seal.rs` | `Rect::to_card` and `Rect::transform` agree on every edge. |
| `bleed_image_placement_matches_the_card` | `seal.rs` | `placements` crops the bleed before looking. |
| `same_input_gives_same_pixels` | `seal.rs` | Deterministic painting. |
| `thumbnail_and_pdf_choose_the_same` | `seal.rs` | Thumbnails at 146, 244, 488 and 745 px of a 1488 px card choose the same placement as the full card. |
| `with_seal_only_the_bottom_strip_changes` | `tapete-core/src/imaging/pipeline.rs` | A stamped spec has another key, is no longer a passthrough, and only the bottom 4 % changes. |
| `each_card_gets_its_seal_and_each_sheet_its_line` | `tapete-core/src/pdf/compose.rs` | One text object per slot plus one per page, the JPEG embedded unchanged and once, «Tapete» extractable, one extra fill per card with the pill, deterministic bytes. |
| `sheet_line_sits_in_the_margin` | `pdf/compose.rs` | The sheet line sits in the margin below cards and guides. |
| `seal_goes_on_thumbnail_and_never_into_pdf_image` | `src-tauri/src/render.rs` | `thumbnail_spec` carries the stamp only when asked; `slot_spec` never paints it. |
| `export_twenty_cards_in_duplex` | `src-tauri/src/commands/export.rs` | The real export: every page has one text per slot (fronts and backs) plus its sheet line, and «Tapete» is in the text. |
| «sends the store snapshot, not what is saved» | `src/features/export/__tests__/actions.test.ts` | The screen sends `lang` to `export_pdf`. |

## Where to start when extending

- Changing a text: edit `texts.json`; if it is a `ja`, `ko`, `zhs` or `zht` text, re-run `scripts/seal-fonts.py` and commit the new subsets.
- Changing the size or places: `SIZE` and `SPOTS` in `seal.rs`; keep `fits_a_card_without_squeezing_and_far_from_cut` passing. A new fixed place is a `SealPosition` variant and its `spot()`; keep `every_fixed_spot_stays_on_its_edge_at_every_size` passing. Because placement is computed from fractions of the card, screen and PDF follow automatically.
- A new output that writes card images for people to keep or print must stamp them (`seal::paint` on the trimmed card, or `RenderSpec.seal`); a new working view must not.

## See also

- [Imaging and PDF](Imaging-and-PDF)
- [Export](Export)
- [Live Preview](Live-Preview)
- [Layout Engine](Layout-Engine)
- [Rust App Layer](Rust-App-Layer)
- [IPC and Error Handling](IPC-and-Error-Handling)
- [Designer App Layer](Designer-App-Layer)
- [Internationalization](Internationalization)
- [File Index](File-Index)
