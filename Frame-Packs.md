# Frame Packs

**English** · [Español](Packs-de-marcos)

A frame pack tells the designer how a card looks: where each piece goes, which colours it uses and which layers are drawn over the artwork. The builtin pack ships inside the app; "Original" (image frames) and "Balatro" (pixel art) are downloaded on demand from pinned, hash-checked sources; users can import their own as a folder or `.zip`. This page documents the pack format (version 4, with English names; versions 1 to 3 are still read) as implemented in `pack.rs`, the shipped packs, the download machinery, the free-font catalogue and the security model.

The user-facing description of the format is `docs/frame-packs.md`; this page re-states it against the code. See [Designer-Engine](Designer-Engine) for how packs are consumed by the painter and [Designer-Composition](Designer-Composition) for the pack layouts used by multi-piece cards.

## Overview

```mermaid
flowchart LR
  subgraph Sources
    B["builtin: embedded in tapete-core (include_str!)"]
    O["Original: Card Conjurer PNGs, pinned commit"]
    D["Downloadable: tapete-packs repo, pinned commit"]
    U["User import: folder or .zip"]
  end
  B --> P["Pack::factory_default"]
  O --> L["app_data_dir/frames/original/"]
  D --> L2["app_data_dir/frames/id/"]
  U --> L3["app_data_dir/frames/id/"]
  L --> R["resources.rs: read_packs / reload_pack"]
  L2 --> R
  L3 --> R
  P --> R
  R --> V["Pack::load_with_images: validate + fingerprint"]
  V --> E["render::paint_face"]
```

Code map:

| What | Where |
|---|---|
| Format, validation, builtin and Original definitions | `src-tauri/crates/tapete-core/src/design/pack.rs` (`Pack`, `PackDef`, `StyleDef`, `Layer`, `Condition`, `FrameSlot`, `PackError`, `PACK_VERSION`, `BUILTIN`, `ORIGINAL`, `ORIGINAL_IMAGES`) |
| Builtin pack files | `src-tauri/crates/tapete-core/assets/frames/builtin/` (`pack.json` plus SVGs per style and `layouts/`) |
| Original definition and PNG list | `src-tauri/crates/tapete-core/assets/frames/original/` (`pack.json`, 4 SVGs, `images.json`) |
| Loading/import/removal, `PackInfo` | `src-tauri/src/design/resources.rs` |
| Original downloader | `src-tauri/src/design/original.rs` |
| Downloadable packs | `src-tauri/src/design/downloadable_packs.rs`, manifest `src-tauri/assets/downloadable-packs.json` |
| Free fonts | `src-tauri/src/design/free_fonts.rs`, catalogue `src-tauri/assets/free-fonts.json` |
| Commands | `src-tauri/src/commands/design.rs`: `packs_list`, `pack_import`, `pack_remove`, `fonts_list`, `font_import`, `fonts_free_list`, `font_free_download`, `original_info`, `original_download`, `packs_downloadable_list`, `pack_downloadable_download`, `pack_extra_use` |
| UI stores | `src/features/design/original-frames.ts`, `src/features/design/downloadable-packs.ts`, `resources-dialog.tsx` |
| Pack authoring repo | `tapete-packs`, a separate repository (see [below](#the-pack-authoring-repository)) |

## Pack on disk

```
my-pack/
  pack.json            required
  <style>/frame.svg    SVG layers (use {{variables}})
  m15/frame{color}.png PNG layers (one per palette)
  symbols/*.png        own mana symbols (optional)
  labels/*.png         label pill backgrounds (optional)
```

Only `.json`, `.svg` and `.png` files are read (`resources.rs` → `content_kind`); other files are ignored. Fonts are **not** part of a pack: the pack names font families and they must be loaded separately (the Balatro download imports its font as part of the pack download).

## Versions 1 to 3

Version 4 is the first with English identifiers. Version 1 was the first format, 2 added own styles, variants, symbols, labels, text colours, background layers, `pixel` scaling and blends, and 3 added `from`, `mask` and the condition on the rules box. Their names were Spanish. They are still read and paint exactly as before; nothing has to be converted, and `version` says which names a pack uses. The reading lives in `tapete-core/src/design/pack_legacy.rs` (`ENGLISH_VERSION`):

- Field names and values are accepted under both names (serde aliases in `pack.rs`).
- The identifiers of a pack of version 1 to 3 (slots and font roles, layout names, label contents) are renamed as it is loaded (`upgrade`), so the engine only knows the version 4 names. A version 4 name used in such a pack meant nothing there, and still does not.
- Its files are not touched. Templates are filled under both variable names (`VARIABLES`), and the SVGs of an older pack get the gradients with their old ids (`GRADIENTS`).
- A house file the version 4 layouts renamed (`HOUSE_FILES`): an older pack with its own file at the old path keeps winning over the house one.
- Style and variant ids belong to the pack and are not renamed, except the ones Tapete's own packs changed (`STYLES`): in `balatro`, `tierra`, `planeta`, `espectral` and `vale` are now `land`, `planet`, `spectral` and `voucher`; in `original`, `ficha` is now `token`. Decks and collections keep whichever id they stored, and both ids work with both the old and the new pack, in those two packs only.

The full table of old and new names is in `docs/frame-packs.md`. The compatibility is checked by `tapete-core/tests/frame_packs.rs`.

## Loading and validation

`Pack::load_with_images(files, images)` returns a `Pack { def, files, images, fingerprint, symbols }` or a `PackError`:

| `PackError` | Cause |
|---|---|
| `Json` | `pack.json` not parseable; or a style `base` that is not one of the four built-in styles; or a layer with both/neither of `svg` and `png`; or a `rulesBoxTint` layer that is not alone with a zone; or `from`/`mask` on a layer that is not PNG or that has `slices`; or an own symbol that fails to parse |
| `Version` | `version` is 0 or greater than `PACK_VERSION` (4). An older app therefore rejects a newer pack instead of painting it wrongly. The builtin pack, Original and the current Balatro declare version 4 |
| `MissingFile` | a layer's SVG, a layer's `mask` PNG, a PNG for any palette (checked for every palette and, for `{color1}`/`{color2}`, for every single-colour combination), a label background PNG, the loyalty PNG, an own symbol file, or `pack.json` itself is missing |
| `MissingSlot` | a style lacks one of `title`, `type`, `rules`, `footer` (`REQUIRED_SLOTS`) |
| `MissingStyle` | requested style absent (`Pack::style`) |
| `Color` | a malformed colour (`#rgb`, `#rrggbb`, `#rrggbbaa` accepted), or a missing palette |
| `Expression` | an invalid slot expression |

All nine palettes (`W U B R G gold artifact land colorless`) are mandatory. Slot colours may be a `{{variable}}`. Root-level `layouts` get their layers and colours checked but not their required slots. App-side, `resources.rs::pack_error` maps each error to `AppError` `InvalidInput` with `reason: "invalid_pack"` and params (`missing`, `style`, `slot`, `color`, `version`, `detail`, `expression`), which the UI translates (see [IPC-and-Error-Handling](IPC-and-Error-Handling)).

`Pack.fingerprint` is a SHA-256 over every text file then every PNG (sorted by path, each followed by NUL separators). It feeds the render hash, so changing any pack file invalidates cached renders, and keys the PNG caches in `render::png_images`.

### Where packs live and how they are imported

- Directory: `app_data_dir/frames/<id>/`. `read_packs` loads `builtin` (embedded) plus every directory there at startup; a directory that fails validation is silently skipped.
- `DesignResources::import_pack(path)`: reads a folder or `.zip` (`read_zip`: per-file caps of 8 MiB for json/svg and 32 MiB for png, exceeding one fails with `InvalidInput` / `reason: "pack_too_big"`; entries with `..` are skipped; if everything sits in one top-level folder, that prefix is stripped; the caps are not applied to folder imports), validates, **sanitises the id** to `[A-Za-z0-9_-]`, rejects an empty id or `builtin` (`reason: "pack_id"`), replaces any existing directory of that id, writes files atomically (`write_atomic`) and registers the pack. Importing the same id again replaces it.
- `remove_pack(id)`: refuses `builtin` and ids containing `/`, `\` or `.`.
- `PackInfo { id, name, imported, styles, pack_styles, substitutes, origin }` goes to the UI; `imported` is false only for builtin. `pack_styles` lists own styles with their names per language code (`PackStyle.names`), `base` and variants (`PackVariant.names`), passed as the pack wrote them; the UI picks the interface language, else English, else the id (`nameInLanguage` in `src/features/design/styles.ts`). `substitutes` maps each built-in style the pack lacks to the own style it is painted with (`Pack::substitute_for`), so the style selector shows the frame actually drawn.

## Units, expressions and variables

All geometry is in **millimetres on a 63 x 88 card**; a style or layout may declare another size with `size: [w, h]`. The engine scales to the output pixels, so the preview, 300/600/900 DPI PDFs and PNG export come from the same render.

**Expressions** (`pack::evaluate`, `NumExpr`): any slot or layer-zone coordinate is a number or a string that is a sum/subtraction of numbers and variable names (`"yType+1.6"`, `"80-yType"`). No parentheses, no multiplication. Available variables, only when the style has a dynamic rules box (`text_box`): `yRules` (top of the rules **text**), `rulesHeight` (height of the rules text), `yType` (top of the type bar). If a variable is missing (fixed box) the coordinate evaluates to 0: a slot with zero width/height is not drawn, and a PNG layer whose zone cannot be evaluated is skipped.

**SVG variables** (`fill_template`, unknown names become empty): replaced in layer SVGs before rendering.

| Variable | Meaning |
|---|---|
| `{{defs}}` | gradient definitions: `url(#frame)`, `#shine`, `#panel`, `#panelPt`, `#cream`, `#side`, `#veins`, `#bevel`, `#bar` (put inside `<defs>`; see `render::defs`) |
| `{{light}} {{mid}} {{dark}} {{tint}} {{textBox}}` | palette colours (or the mix of two palettes) |
| `{{boxFill}} {{boxOpacity}} {{boxInk}}` | rules-box fill, opacity and the text ink that reads on it |
| `{{boxBoost}}` | 0..1, how much more opaque the box was asked to be (for image frames with the box baked in: draw a black rect under it with that opacity) |
| `{{creamInk}} {{ptInk}}` | ink on cream and on the P/T box |
| `{{yRules}} {{rulesHeight}} {{yType}} {{yType04}}` | dynamic-box geometry. In SVGs `yRules`/`rulesHeight` are the whole box (top and full height); in slot expressions they are the text area. `yType04` is `yType + 0.4` |
| `{{artExtension}}` | mm the artwork continues below its window (the fine-tuning fade extension, or the style's `artFadeExtension`; 0 by default). The black below the art has to start that much lower. |
| `{{boxRaise}}` | mm the rules box was asked to be taller in the fine tuning (negative = shorter; 0 by default). |
| `{{= 56.25 - boxRaise}}` | An arithmetic expression (sums and subtractions) over the numeric variables, so a fixed frame can move its type bar and the top edge of its box. |

Slot expressions can use `yRules`, `rulesHeight`, `yType` and `boxRaise` in sums and subtractions: `"y": "yType+0.4"`, `"h": "52.5 - boxRaise"`. A pack that does not use `boxRaise` does not change with that setting; in the dynamic box the requested height is simply added to it. The fine-tuning `rulesBoxDynamic` (dynamic / fixed / as the frame) applies to every frame: see `rules_box_dynamic` in Designer-Engine.

## `pack.json` reference (version 4)

### Root (`PackDef`)

| Field | Type | Meaning |
|---|---|---|
| `id`, `name`, `version` | string, string, int | identity; `version` 4 for new packs (1 to 3 are the old Spanish format, still read) |
| `palettes` | map | the nine mandatory palettes (below) |
| `fonts` | map role to font | roles `title type rules pt footer ribbon` (below) |
| `styles` | map id to style | built-in ids `borderless extended classic fullArt` plus own ids |
| `layouts` | map name to full style | complete layouts valid for any style (below) |
| `colors` | map palette to letter | what replaces `{color}` in PNG paths; defaults `W U B R G`, `gold` to `M`, `artifact` to `A`, `land` to `L`, `colorless` to `C` (Card Conjurer letters). Balatro maps them to words (`white`, `blue`, …) |
| `origin` | string | where the images come from, shown in the UI |
| `scaling` | `smooth` / `pixel` | default PNG scaling (below) |
| `symbols` | map code to file | own mana symbols (SVG or PNG), shadowing Scryfall's; absent codes fall through |
| `labels` | map value to label | label pill per value (`common uncommon rare mythic special bonus legendary plains island swamp mountain forest wastes`) |
| `badges` | `{background, border, text, loyaltyPng, level}` | colours of section badges, an optional loyalty-badge PNG and `level` (`{background, border, text}`): own colours for leveler level arrows and station thresholds only, which are light on printed cards while loyalty and chapter badges are dark; anything it omits falls back to the shared colours |
| `textColors` | `{highlight, ability}` | colour of `[[highlight]]` spans and of ability words in rules. Without it the markers are stripped and everything is normal colour |
| `substitutions` | map char to char | characters the pack font lacks and their replacements, applied only with this pack (set into `Typesetter.substitutions`) |
| `footerTemplate` | map language code to template | the pack's default footer per design language (falls back to `en`). Used only when the collection's template is the factory default (`pack_footer`). See [Texts per language](#texts-per-language) |
| `costSpacing` | float | gap between cost symbols as a fraction of symbol side (default 0.05) |
| `defaultStyle` | string | an own style (must exist and not be one of the four built-in ids) that stands in for a built-in style the pack does not define; see the resolution order below |

### Palettes (`PaletteDef`)

Each of `W U B R G gold artifact land colorless`: `light`, `mid`, `dark` (frame highlight, body, shadow; the vertical gradient), `tint` (translucent rules box), `textBox`, `ink` (light rules box and its ink). Colour choice: one colour gives its palette; two give a gradient of the two palettes; three or more give `gold`; none give `artifact`, `land` or `colorless`. On image frames (`{color}` PNGs, like Original and Balatro) an automatic two-colour card goes `gold` too, and the frame's drawn pieces (the original-name ribbon, the crown…) follow it instead of the automatic gradient (`frame_colors_for`); a gradient picked by hand is kept. The user can force another (`FrameColor`).

### Fonts (`FontDef`)

`family`, `weight` (default 400), `capHeight`: cap height divided by the em body. Text is sized by cap height, which is what the eye sees: `font size = slot.capHeight(mm) / font.capHeight`. The family must be loaded in the engine.

A pack font does not need to cover every language. Characters it lacks from Latin («ș», «ł»…) or Cyrillic are taken from Spectral or Montserrat, registered as script fallbacks (`Fonts::set_fallbacks`), instead of painting boxes. Japanese, Korean and Chinese come from Noto Sans JP, KR, SC or TC, which the app downloads the first time one of those design languages is chosen (`Fonts::load_cjk`). See [Designer-Engine](Designer-Engine).

### Texts per language

`name` and `variants` of the styles, the `text` of the `labels` and the `footerTemplate` are maps **language code → text** (`BTreeMap<String, String>` in `pack.rs`). The codes are the app's (Scryfall's): `es`, `en`, `fr`, `de`, `it`, `pt` (Brazilian Portuguese), `ro`, `pl`, `nl`, `ru`, `uk`, `ja`, `ko`, `zhs` (Simplified Chinese), `zht` (Traditional Chinese). A pack can bring any subset:

- `name` and `variants` are shown in the **interface** language; without it, English; without English, the id.
- `labels` and `footerTemplate` are painted in the card's **design** language; without it, English.
- A key that is not an app language is never looked up, so it is effectively ignored.
- `{lang}` in the footer template is the code printed on real cards in that language (`engine_texts::footer_code`: `FR`, `DE`, `JP`, `KR`, `CS`, `CT`…; Spanish stays `ES`).

The authoring guide `docs/frame-packs.md` (section «Textos por idioma») documents the same rules for pack authors.

### Styles (`StyleDef`)

| Field | Meaning |
|---|---|
| `size` | `[w, h]` mm canvas, default 63 x 88 |
| `art` | artwork window (a slot; accepts box variables) |
| `textBox` | dynamic rules box (`GrowingBox`, below) |
| `defaultBox` | `tint` (translucent, card-coloured, 0.80 opacity) or `light` (light, opaque) |
| `layers` | layers painted over the artwork, in order |
| `background` | layers painted **under** the artwork (paper of a card whose art does not fill the window) |
| `slots` | text slots (below) |
| `layouts` | style-level layout overrides (`token`, `tall`, or the ids of variants) |
| `radius` | screen corner radius in mm (default 3); print is square unless the fine-tuning radius is set |
| `legendaryCrown` | legendary cards get the crown automatically; default only for `borderless` |
| `artWindow` | art window mask: `{x, y, w, h, radius, bottomOnly, repaint, repaintAfter}` |
| `artFade` | mm of the bottom edge of the artwork faded into black so it does not end abruptly (the built-in extended frame: 12). Fine tuning can override it |
| `artFadeExtension` | mm the artwork continues below its window, fading out; goes with `artFade` |
| `name` | display name per language (own styles) |
| `base` | the built-in style this own style inherits behaviour from (and falls back to if the pack is missing); default `classic`; must be one of the four |
| `variants` | user-selectable variants: id to names per language |
| `layoutRules` | `[{ "when": {...}, "layout": "id" }]`: layouts chosen by card properties; first match wins |

`GrowingBox` (`textBox`): `bottom` (fixed bottom edge, mm), `minHeight`, `maxHeight`, `typeBar` (type bar height above the box), `padTop`, `padBottom`, `comfortHeight` (height up to which the box grows before the font starts shrinking, down to 75 %), `fixedByDefault` (boolean, default false: the box is always `maxHeight` unless the user turns on "Height follows the text"; the three Original styles set it). When the text does not fit even at `maxHeight` the font goes down in 0.1 pt steps to 6 pt, then a `TextDoesNotFit` warning is raised.

`artWindow`: black outside the window with corners rounded to `radius` (or `FineTuning.art_radius`); `bottomOnly` rounds only the bottom corners; `repaint` is a list of `[x, y, w, h]` zones where an image layer has the curve baked in, and `repaintAfter` the number of layers after which those zones are repainted with artwork or black when the user sets a radius. Zones are repainted whole: when a short dynamic box pushes the type bar down into them, the sides beside the bar are repainted too (otherwise the image's baked-in curve stays there as a black wedge). Layers that move with `yType` (type bar, box) must therefore come after `repaintAfter`, so the bar's ends are drawn on top. The window is painted above the artwork and below the layers.

### Layers (`Layer`)

| Field | Meaning |
|---|---|
| `svg` | path of an SVG with `{{variables}}`, drawn over the whole canvas |
| `png` | path of a PNG; `{color}` becomes the palette letter, `{color1}` / `{color2}` the first and second card colour in WUBRG order (colourless letter if none; both equal with one colour), used for the colour squares near the title |
| `area` | zone `{x, y, w, h}` (each may be an expression) the PNG is stretched to; absent means the whole canvas |
| `slices` | `[top, bottom]` mm: those slices (at the scale of the zone width) are drawn without distortion and only the middle stretches (growing boxes with corners) |
| `from` | (v3) zone `{x, y, w, h}` in mm (expressions allowed) measured as if the PNG covered the whole card: only that piece is drawn. Without `area` it lands on the same spot of the card; with `area`, stretched to that zone. Used to borrow a piece of another frame (the Original borderless takes the classic's parchment rules box) |
| `mask` | (v3) path of a card-sized PNG whose alpha multiplies the layer's alpha (Card Conjurer masks such as `m15MaskType.png`: only the type bar). With `from`, the same piece of the mask is used. No `{color}`: one mask for every colour. Neither field combines with `slices` or SVG layers |
| `rulesBoxTint` | `true` with `area` and no `png`/`svg`: paints the requested rules-box tint there when the design asks for a dark, light or custom box (image frames have the box baked in). The rules text then takes the ink that reads on that tint |
| `colors` | per-layer palette-to-letter overrides |
| `when` | condition (below) |
| `scaling` | `smooth` or `pixel` for this layer |
| `blend` | `normal`, `darken` (e.g. scanlines) or `multiply` |
| `opacity` | 0..1 |

A layer is either SVG or PNG (exactly one) or a `rulesBoxTint` marker. A layer file missing in a pack falls back to the builtin pack's file of the same path at paint time.

### Conditions (`Condition`, the `when` field)

All present keys must hold (absent keys are ignored). Facts are computed by `render::facts_of` and `paint_face`.

| Key | True when |
|---|---|
| `crown` | the crown is on (legendary rule or forced) |
| `pt` | the face has power and toughness |
| `ribbon` | the original name goes in the ribbon |
| `emblem` | an emblem is set |
| `cardType` | any of these (English, lower case) appears among the words of the English type line: `land`, `creature`, `planeswalker`, `artifact`, `enchantment`, `instant`, `sorcery`, `battle`, `token`… |
| `basic` | basic land (type line contains `basic`) or not |
| `legendary` | legendary (type line or `legendary` frame effect) |
| `colors` | `[min, max]` number of colours of the face (a colourless land uses its identity) |
| `symbols` | `[min, max]` number of symbols in the mana cost (`[3, 3]` means exactly three) |
| `variant` | the user picked that variant |
| `textBox` | (v3) the rules box chosen in the design is one of these: `auto`, `dark`, `light`, `tint` (`Facts.text_box`, from `FrameOptions.rules_box`) |
| `rules` | the face has (or not) text for the box: rules (`draft::effective_rules`) or, when shown, flavour, in the language being painted (`Facts.rules`, set by `render::facts_of`). With `layoutRules` a card without text drops its box (the Original `token` style) |

### Text slots (`FrameSlot`)

Required in every style: `title`, `type`, `rules`, `footer`. Used when present: `cost`, `pt`, `ribbon`, `emblem`, `label` (label pill), `symbol` (full-art colour symbol), `hand` and `life` (Vanguard).

| Field | Meaning |
|---|---|
| `x y w h` | rectangle in mm (expressions allowed) |
| `role` | font role |
| `capHeight` | capital height in mm (default 1.78) |
| `color` | `#rrggbb[aa]` or a variable such as `{{boxInk}}` |
| `align` | `start`, `center`, `end`; on `cost`, `center` centres the symbols |
| `shadow` | soft shadow behind the text |
| `smallCaps` | small caps (token titles) |
| `uppercase` | upper-case the text (symbols untouched) |
| `verticalAlign` | vertical placement in a fixed box: `start`, `center` (default), `end` |
| `tabs`, `lineSpacing` | footer only: tab stops (mm) and line pitch (default 1.6) |
| `content` | on `label`: `rarity` (default), `supertype` ("Legendary"), `landSubtype` (basic land type) |

The title and type line squeeze horizontally before shrinking; see [Designer-Engine](Designer-Engine#title-and-type-line-squeeze). Footers use `\n` for lines, `\t` for columns (with `tabs` each column is squeezed to its tab, otherwise columns follow each other and the whole line is squeezed down to half) and everything after `{>}` is pinned to the right. When the right part and the rest do not fit together they are squeezed with one shared scale (with `tabs`, the right part and the last column), so they never overlap; if not even half the width is enough, the right part is left out. If the template has none of `{credit}`, `{universe}`, `{year}` they are appended after `{>}` on the last line (e.g. "Universe · (c) 2026 Credit").

### Layouts

Two kinds:

- **Style layouts** (`StyleDef.layouts[name]`, a `LayoutDef`): `art`, `textBox`, `layers`, `background`, `slots`. Fields present **replace** the style's wholesale (a `layers` list replaces the whole list; a slot replaces that slot, others stay).
  - `token`: tokens, emblems, double-faced tokens (centred small-caps title…).
  - `tall`: taller rules box for section bodies (planeswalker, class, case, leveler, Station). Optional.
  - the id of a user variant, applied automatically when it is chosen.
- **Pack layouts** (`PackDef.layouts[name]`, complete `StyleDef`s valid for any style): `saga`, `class`, `dungeon`, `aftermathTop` (63 x 51), `aftermathBottom` (33 x 63), `fuse` (88 x 6), `flip`, `battle` (88 x 63), `plane` (127 x 88.9), `scheme` and `vanguard` (88.9 x 127), `footer` (footer only). Split, Fuse and Room halves need no layout of their own. Two of them deserve a note, and the builtin, Original and Balatro packs all define them this way:
  - `dungeon`: like the printed dungeons, only the title (centred) and the map. `art` is 0 x 0, there is no `type` or `emblem` hueco, and the `rules` slot covers the whole area from under the title to above the footer; the engine draws the floor plan (rooms, walls, doors) inside it, on top of whatever the layout's layers paint there (see [Designer-Composition](Designer-Composition#painting-a-dungeon-paint_dungeon)). Leaving out the type line works because a pack layout replaces the style completely: there is no fallback to the style's slots.
  - `aftermathBottom`: title, an art window, type line and rules, top to bottom; the piece is pasted rotated to the right, so its title ends up along the card's right edge, as on the printed cards. The engine paints the second design face's artwork in that window, like the printed aftermath cards. A pack whose `aftermathBottom` keeps a 0 x 0 `art` simply leaves that half without artwork.

Resolution order (`render::style_for`): own style from the pack (else warning `StyleNotInPack` and the built-in style), else the pack's built-in-style entry, else an own style that stands in for it (`Pack::substitute_for`: among own styles whose `base` is that built-in style, `defaultStyle` if it is one of them, else the first by id; if none is based on it, `defaultStyle`), else the builtin pack's, else the pack's `borderless`. The stand-in step exists so a themed pack (Balatro, which defines only own styles) never paints a card with the house frame plus its own fonts and symbols; packs without own styles (builtin, Original) skip it. Layout request priority: the card's own request (`token`, `saga`…), then the chosen variant if the style has a layout with that id, then the first matching `layoutRules`. A token whose style and pack have no `token` layout is painted with the pack's style as it is, silently, so it looks like the rest of the themed cards; that request is dropped before the variant and `layoutRules` are looked at, so they apply to tokens as to any other card; any other missing layout falls back to the builtin pack's complete layout and, if none exists, `PackWithoutLayout` is reported (not for `tall`).

### Scaling (`Scaling`)

`smooth` (default): Lanczos3, for painted or photographed frames. `pixel`: when enlarging, nearest-neighbour so every pixel is repeated; when reducing, box-filter average (`render::rescale_pixel`, via `fast_image_resize`). Set at pack level or per layer; own symbols follow the pack flag. This is what keeps pixel art crisp at 300 to 900 DPI.

## The builtin pack

Location: `src-tauri/crates/tapete-core/assets/frames/builtin/`, embedded with `include_str!` through the `file!` macro (`BUILTIN` list in `pack.rs`), so it is part of the binary. `Pack::factory_default()` builds it; `Pack::shared_factory_default()` caches one copy for fallbacks.

- Id `builtin`, version 4, nine palettes, fonts Spectral (titles, type, rules, P/T, ribbon) and Montserrat (footer).
- Four styles: `borderless` (art 63 x 83 with a growing rules box `bottom 83, minHeight 12, maxHeight 27.4, typeBar 6`, art window with a 6 mm radius rounded at the bottom, crown, ribbon, title bar and P/T SVGs; layouts `token`, `tall`), `extended` and `classic` (frame SVGs `frame.svg` / `frame-tall.svg`; layouts `token`, `tall`), `fullArt` (landscape basics: strip plus colour symbol, no layouts).
- Eleven pack layouts: `saga`, `dungeon`, `aftermathTop`, `aftermathBottom`, `fuse`, `footer`, `flip`, `battle`, `plane`, `scheme`, `vanguard`.
- Because every other pack falls back to it, it must keep working as the reference implementation of the format.
- Tests that guard it: `goldens.rs` (golden images), `layouts.rs`, and the unit tests in `pack.rs` and `render.rs` (`old_pack_without_layout_uses_house_one`, `missing_style_comes_from_house_pack`, etc.).

## "Original" frames (Card Conjurer)

Decision: the M15 image frames from the Card Conjurer project are **not shipped** in the repository or installers. They are downloaded on first use and verified.

- Definition: `tapete-core/assets/frames/original/pack.json` (id `original`, version 4, `origin` = Card Conjurer), four SVGs (`ribbon.svg`, `crown-cover.svg`, `box-boost.svg`, `footer-shadow.svg`; the Spanish files an older definition left on disk are removed when it is rewritten) and `images.json`: `{ commit, base, images: { path: sha256 } }`. Currently 53 PNGs (about 37 MB) under `m15/regular` (8 frames, 8 P/T, masks `m15MaskTitle.png` and `m15MaskType.png`), `m15/new/extended` (8), `m15/borderless` (9), `m15/crowns` (18), pinned to a 40-hex commit of the public repository, base `img/frames/`.
- Three styles that share the classic's marble bars and parchment, so a deck looks consistent whichever style each card uses. Decision: Card Conjurer's own extended and borderless frames are smoother (dark translucent type bar, translucent plates with no grain), so the pieces that carry the texture are borrowed from the regular frame with `mask` and `from`:
  - `classic`: regular M15 frame (`m15/regular/m15Frame{color}.png`), `defaultBox: light`.
  - `extended`: `m15/new/extended/{color}.png` (letters `w u b r g m a l`; colourless uses `a` like the classic uses `A`), art from y 7.4 mm to under the type bar, full width; the regular frame masked with `m15MaskType.png` on top for a marble type bar; the **floating** crown (there are no side borders under the title for the regular crown to rest on); the classic's P/T box and text colours. With the legendary crown (`when.crown`) the top piece of that PNG (frame rim) would peek out around the crown, so the top 12 mm are drawn in pieces: the side glows (`x` 0–2.3 and 60.7–63), a one-column stretch of each glow over the gap next to the crown (`from` 0.1 mm wide, `area` 1.1 mm wide, so the glow continues without the rim), and the middle (3.4–59.6); the same layer without corona (`when.crown: false`) is drawn whole. Without this, thin vertical slivers and a faint column showed beside the crown on legendary cards (most visible on planeswalkers).
  - `borderless`: Card Conjurer's generic showcase frame (`artWindow` with `repaint` zones and `repaintAfter: 7`: the title slice, the bottom strip and the corner strips go before the repaint; the type bar and the box slices, which move with `yType`, after it, and the box slice starts at x 4.03 so it does not bring back the corner curve the repaint just covered), with the regular frame masked by `m15MaskTitle.png` and `m15MaskType.png` for the bars, the regular frame's rules-box interior laid on the showcase box with `from` alone (the opening between the box borders is at the same place in both images, x 4.72–58.38 mm and y 55.2–81.4 mm, so the piece goes on its own spot without stretching; an `area` taken from the `rulesBoxTint` zone was 0.2 mm off and left a gap on one side), the classic's P/T box, dark text and `defaultBox: light`. The parchment layer has `"when": {"textBox": ["auto", "light"]}`: with a dark or tinted box it is skipped, so the frame's own translucent box stays and the `rulesBoxTint` tint goes over it, keeping the artwork visible through the box (and the tint opacity meaningful). The box border always comes from the frame.
  - `token` (own style, `base: "borderless"`, named «Token» in English and «Ficha» in Spanish, one name per interface language in `name`): the borderless frame for tokens. The art window's bottom corners are drawn by the engine (`artWindow` with `radius` 3 and no `repaint`) instead of the PNG, so it skips the showcase frame's corner strips and bottom strip and only copies the box's bottom border (`from` x 4.03–58.97, y 80–81.8). Its `layoutRules` `[{"when": {"rules": false}, "layout": "noRules"}]` picks, for a face with neither rules nor shown flavour, a layout with no rules box: the title bar on top as in borderless, the type bar at the bottom (the showcase *title* bar slice `y 3.0–10.3`, closed and rounded at both ends, moved to `y 72.63` so it lines up with the masked regular type bar slice at `y 72.7`; not the type bar's own showcase slice, which is open at the bottom and brings along the top of the rules box: its white edge on the left and a dark strip under the bar; `type` and `emblem` move with it) and the P/T box in its usual place. Decision: a token without text looks like a basic land but keeps the creature title on top; with text it keeps the normal box. Since an Original token has no `token` layout, this relies on `style_for` dropping the `token` request before evaluating `layoutRules`.
  - The classic, extended and borderless styles define a `textBox` with `fixedByDefault`, so the rules box is fixed at `maxHeight` by default and follows the text height like the house borderless only when the user turns on "Height follows the text". The box is baked into the PNG at a fixed height, so the pack rebuilds it in three slices with `from` + `area` and expressions over `yType`: top (with the type bar) and bottom copied as they are, and the middle stretched between them (borderless: bar `48.5–55.4`, middle `55.4–80` placed at `yType+6.9` with height `73.1 - yType`, bottom `80–88`, plus corner strips so the sides are not stretched). `rulesBoxTint` is `area {4.91, "yType+6.55", 53.43, "74.34 - yType"}` and `box-boost.svg` uses `{{yRules}}` / `{{rulesHeight}}`; `artWindow.repaintAfter` is 7 in borderless. Basic lands use the pack's own `fullArt` style: the borderless frame's marble title bar (the showcase title slice `y 3.0–10.3` plus the regular frame through `m15MaskTitle.png`, moved to `y 72.7`) — the title bar and not the type bar, because the type bar's slice is open at the bottom where the rules box joins it — over a full-bleed art window down to 81 mm with 3 mm rounded bottom corners (`artWindow`, no `repaint` and no corner strips, which belong to the rules box), with the name centred in the bar and the mana symbol inside it at the left; without its own `fullArt` a pack falls back to the house one (dark strip). The pack defines all its own pack-level `layouts` (saga, class, dungeon, flip, aftermathTop/aftermathBottom, fuse, footer, battle, plane, scheme, vanguard), built from pieces of its PNGs (three-slice bars from the title bar slice, nine-slice rules boxes from the regular frame, same marble and colour borders), plus a `tall` layout in each style (rules box up to 34.6 mm) so planeswalkers, cases and levelers fit (none of the special layouts falls back to the house look); class cards use a `class` layout (art left, levels right) and fall back to `tall` in packs without one. Balatro does the same from its Joker pieces (`balatro/source/layouts.py`, called by `build.py`). The `prepare` Scryfall layout (a prepared creature with its spell, e.g. Emeritus of Conflict) is `CardLayout::Prepare`: the adventure body with the spell column on the right (`Content::Adventure.book_on_right`). Its root `badges` only sets `level` (parchment `#ece4d0`, border `#4a4032`, text `#1d1a14`): level arrows and station thresholds look like the printed ones, while loyalty and chapter badges keep the dark default.
- Download (`original.rs`): URL = `https://raw.githubusercontent.com/Investigamer/cardconjurer/<commit>/<base><path>`. `download` always rewrites the definition files with the version embedded in the app, lists the images whose on-disk SHA-256 does not match (`pending`/`matches_hash`), fetches those one by one, **rejects any file whose SHA-256 differs** (`ErrorCode::Network` with `file`), writes atomically into `app_data_dir/frames/original/`, reports progress, and calls `reload_pack("original")`. Progress event: `original://progress` with `{ done, total }`. `info()` returns `OriginalInfo { ready, missing, total }`.
- `read_packs` calls `original::refresh_definition` on every start so the pack definition on disk always matches the app version even if the images were downloaded long ago.
- A newer app may ask for images an older one did not download (the extended style's). `read_packs` and `reload_pack` load this pack with `original::load`: if the full pack fails, it keeps only the styles that load on their own, so the missing ones fall back to the builtin pack instead of the whole Original pack disappearing. At startup `lib.rs` spawns `original::complete`, which downloads whatever is pending when the folder already has a `pack.json` (never on a fresh install: that stays opt-in). Without network it only logs a warning and retries on the next start or when the user picks the pack.
- Tests (`original.rs`): the list is well formed (40-char commit, trailing-slash base, more than 40 images, `.png` paths without `..`, 64-char hashes); a file with another hash is rejected; an old definition is rewritten; nothing downloaded means all pending; without the newer images the pack loads without the extended style (`without_new_images_loads_without_that_style`). `live_tests` (ignored) downloads for real. In `tapete-core`, `original_pack_is_valid_with_its_images` checks the image list is exactly what the layers ask for, masks included.

## Downloadable packs

`downloadable_packs.rs` + `src-tauri/assets/downloadable-packs.json` deliver packs hosted in the separate packs repository. Unlike Original, everything (including `pack.json`) comes from that repo.

Manifest shape (`Manifest { repo, packs: Vec<DownloadablePack> }`):

| Field | Meaning |
|---|---|
| `repo` | `https://raw.githubusercontent.com/PoolFlamingo/tapete-packs` |
| `packs[].id`, `name` | pack id (also the install directory) and display name |
| `commit` | 40-hex commit of the packs repo; every URL is `<repo>/<commit>/<folder><path>` |
| `folder` | pack folder inside the repo (`balatro/`) |
| `files` | map relative path to SHA-256: `pack.json`, `layers/`, `symbols/`, `labels/` (128 files for Balatro) |
| `fonts` | fonts: `path`, `sha256`, `license`, `license_sha256` |
| `extras` | extra images: `path` (prefixed `extras/`), `sha256`, `kind` (`back`, `token`, `land`, `card`), `name` (137 for Balatro: 82 ready cards, 50 lands, 3 tokens, 2 backs) |

Behaviour:

- `list(state)` returns `DownloadablePackInfo { id, name, ready, missing, total, bytes, extras }` for each pack that is `is_available`: its commit must be a real 40-hex hash (`is_published`), or, in debug builds only (`cfg!(debug_assertions)`), `TAPETE_PACKS_LOCAL` must be set. `ready` means everything on disk matches its hash and the pack is loaded; `extras` is only listed once ready.
- `download(state, id, progress)`: computes pending tasks (files plus extras whose on-disk hash differs) and missing fonts (font id equals file hash, compared with the imported fonts), downloads each through `state.external.fetch(url, MAX_IMAGE)` (15 MiB cap), verifies the hash (`matches_hash`; a mismatch is `ErrorCode::Network` with `file`), writes atomically, imports fonts with `import_font_data` and stores each licence under `fonts/licenses/<stem>-LICENSE.txt`, then `remove_leftovers` deletes anything in the pack and extras folders that the new manifest no longer lists (old paths, leftover `.part` files), and finally `reload_pack`. A second run with nothing changed downloads nothing (`total == 0`), so upgrading to a new pack version fetches only changed files.
- `complete(state)`: spawned from `setup` after `original::complete`. A pack that is already installed (its `pack.json` is on disk) but whose files differ from this app's manifest (pack files by hash, extras by presence) is brought up to date with `download`; a pack that was never downloaded is left alone. Without it, a pack update shipped with a new app version would stay at the old files until the user pressed «Download» again.
- `missing(state, packs)` and `deck_packs(deck, collections)`: a deck that arrives from another device (or a collection) can ask for packs that were never downloaded here; `snapshot` then silently paints those cards with the builtin pack. `deck_packs` lists the pack of every designed card and of every face with its own frame (after the collection, via `effective_of`); `missing` keeps the ones that are not loaded and can be downloaded: "original" (`original: true`, downloaded with `original_download`) or a pack of the manifest (`pack_downloadable_download`). A pack imported by hand on another device is not listed, since there is nowhere to download it from. The command `packs_missing(deck_id)` returns them as `MissingPack { id, name, original }` and the screen shows `MissingPacksNotice` (`src/features/design/missing-packs-notice.tsx`): a warning with a «Download» button, above the preview in the designer and among the start buttons of the table entry. Nothing is downloaded without that click (mobile data); when the download finishes, the `version` of the Original and downloadable stores goes up, the packs are listed again and the cards repaint with their frame.
- Where they are downloaded by hand: the «Frame packs» tab of «Fonts, frames and symbols» in the designer (tablet and desktop), the «Frame pack» selector of a card or a collection (it lists the missing ones as «… (download)»), and the «Frame packs» section of Settings (`src/features/settings/frame-packs.tsx`, `FramePackSettings`), which reuses `OriginalsRow` and `DownloadableRows` from `resources-dialog.tsx` and is the fixed place on mobile, where the resources and collections dialogs are not shown.
- Locations: pack in `app_data_dir/frames/<id>/`, extras in `app_data_dir/packs-extras/<id>/` (kept apart so they do not load with the pack).
- Extras: `extra_by_index` (bytes to display, hash re-checked), `use_extra` / `extra_path` (to the blob store so the extra can be a card back or a custom card; the `pack_extra_use` command).
- Dev override: with `TAPETE_PACKS_LOCAL=<folder of the packs repo>` (debug builds only), files are read from that folder instead of the network; hashes are still checked.
- Events: `packs://progress` with `{ id, done, total }`. UI: `src/features/design/downloadable-packs.ts` (`useDownloadablePacks`).
- Tests: `manifest_parses` (repo URL shape, `pack.json` present, 64-char hashes, and each file URL passes the allowlist `allowed_url`), `mismatched_hash_is_rejected`, `previous_version_leftovers_are_removed`; ignored `balatro_live` downloads and checks 7 own styles.

### Balatro

The only downloadable pack so far (`id: balatro`, version 4, `scaling: pixel`). Pixel-art frames themed after the game, built from seven PSD templates, each exposed as an own style: `joker`, `planeswalker`, `spectral`, `tarot`, `planet`, `voucher`, `land` (display names come from the pack's per-language `name` maps; versions 1 to 3 called four of them `tierra`, `planeta`, `espectral` and `vale`, and saved decks may use either name). Six inherit from `classic`, `land` from `fullArt`. The repository's `pack.json` declares `estiloPorDefecto: joker`, so a card left on a built-in style draws with `joker` (Full art with `land`); with a pinned commit that predates that field, the first classic-based style by id (`spectral`) is used instead. It uses:

- `layouts`: every style has a `token` layout; `land` also `basic`, selected by `layoutRules` when the card is a basic land.
- 31 own symbols (`W U B R G C T`, `0` to `20`, `X Y Z`) drawn as poker chips, with `costSpacing` 0.122.
- 13 label pills (rarities, `legendary`, basic land types) with the text written by the engine in the design's language. `build.py` (`clean_pill`) removes the template's English text from each pill: a row whose middle is not all fill colour is replaced by the nearest clean row with the same outline (the bottom shade keeps its own colour), so a translated word never prints over the English one.
- Cost boxes: the template's 4, 5 and 6 mana boxes are only the left part that lengthens the 3 box (they end straight under it), so the 3 box is drawn with 3 or more symbols and the longer piece on top of it.
- `joker`: the art window follows the type line (`h` = `yType-15.214`, exactly the template's window with the smallest box). When long rules make the box grow, two slices of `frame__frame.png` follow the type line up: the dark under the shortened art and the bottom edge of the window with its pixel corners. With the box as drawn they coincide with the frame, so short cards render pixel-identical.
- A `ribbon` slot in every style (a small centred line under the title, light grey on the dark frames and grey on the light ones), so a collection that puts the original name on the ribbon does not push it into the single-line footer.
- `textColors` (highlight and ability-word colours), `badges` (including `loyaltyPng`), `substitutions` (8 typographic characters mapped to ASCII for the pixel font), `footerTemplate` (single-line footer) and a dynamic rules box with `comfortHeight` in six of the seven styles (`planeswalker` uses a fixed box).
- The font `m6x11plus.ttf` (free to use with attribution; licence file shipped and stored on the user's machine).
- Variants are supported by the format, but the current `pack.json` declares none.
- Extras: two card backs, tokens, basic lands and ready-made cards of the sample deck.

When the manifest moves to a new commit of the packs repository, an installed pack shows the changed files as pending (`missing`) until the user downloads it again from "Fonts, frames and symbols"; a change that only touches the layouts is a single file, `pack.json`. Inferred: until then the installed copy keeps loading with its previous layouts, because packs are read from disk whatever the manifest says.

Credits are in the pack's `CREDITS.md`. The original templates and sample cards are by **u/Poke_Hybrids** ([original post](https://www.reddit.com/r/mtg/comments/1fglapq/balatrothemed_mtg_proxy_deck/)); PoolFlamingo integrated them into Tapete as this pack but is not their original creator. Express permission to redistribute them within Tapete is **pending confirmation**, and no licence for them is stated. Balatro belongs to its publisher, and the cards are proxies for playing, not selling.

## The pack authoring repository

Pack content is built and versioned in a separate repository, cloned next to this one (`tapete-app-packs`, published as `PoolFlamingo/tapete-packs`; copies up to 4.2 download it by its earlier path, `PoolFlamingo/proxy-builder-packs`, which GitHub still serves). It has its own working sessions and history, and the app only ever sees it through the manifest. Layout of the repo:

```
tapete-app-packs/
  README.md
  balatro/
    pack.json         the pack definition
    layers/<template>/  PNG layers cropped to the card area (common, joker, land, planeswalker, planet, spectral, tarot, voucher)
    symbols/          mana chips
    labels/           rarity, legendary and land-type pills
    fonts/            m6x11plus.ttf and its licence
    extras/{cards,tokens,backs,lands}/   ready-made images
    extras.json       inventory of extras (kind and display name)
    CREDITS.md
    source/           convert.py, build.py, layouts.py, manifest.py, inventory.json/.md, references.json, views/
```

Folders, file names, style ids and JSON keys are in English (version 4 of the format). Releases of Tapete up to 4.1 cannot read it; they keep downloading the earlier version from the commit their manifest pins, which is why this repository's history is never rewritten.

Workflow (from the repo README, run inside `balatro/source/` in a virtualenv with `psd-tools`, `pillow` and `numpy`; always `python -I`):

1. `convert.py <folder with the PSDs> ..`: exports every image layer (except the sample art, text and swatches) cropped to the card area of a 1365 x 1855 canvas, with each layer's zone in mm, and writes `inventory.json`/`inventory.md`. Text layers are recorded with box, size, colour and alignment. The visible layers are recomposed and compared with the PSD's own composite as a check.
2. `build.py .. <folder with the original extras> <m6x11plus.ttf>`: generates symbols, labels, the `layers/common` colour boxes, copies fonts and extras (cropped without the 3 mm bleed) and writes `pack.json`. It **deletes the layers it does not use**, so run `convert.py` again before re-running it.
3. `manifest.py .. <commit>`: prints the app's manifest entry for the pack (every file's SHA-256, the font list with licences, extras with `extras/` prefix and hashes). It skips `source/`, `extras/`, `fonts/`, `golden/`, `extras.json`, `README.md`, `CREDITS.md` from `files`.

Publishing a new pack version:

1. Commit and push the pack changes to the packs repo (the commit must exist on the remote because the app downloads by commit).
2. Run `manifest.py` with that full commit hash and replace the pack's entry in `src-tauri/assets/downloadable-packs.json`.
3. Run the app's tests (`manifest_parses`) and, optionally, the ignored `balatro_live`.
4. Ship an app release; players get the new files the next time they open the pack download (only changed files are fetched).

During development use `TAPETE_PACKS_LOCAL` with a placeholder (non-40-hex) commit in the manifest to test before pushing. The engine-side tests that need the pack contents (`balatro_with_its_images`, `balatro_matrix`, `balatro_against_the_author`) take the pack folder through `TAPETE_BALATRO` (see [Designer-Engine](Designer-Engine#golden-tests)).

## Free fonts catalogue

`src-tauri/assets/free-fonts.json` lists 22 OFL-licensed families from the Google Fonts repository, pinned to a commit, with the SHA-256 and size of each file and of each licence. They are downloaded by a button in the resources dialog, are not in the repo or the installers, and are imported like any user font.

Entry (`FontFamily`): `id`, `family` (the name used in collections and packs), `usage` (`FontUse`: `title`, `rules`, `ambos`), `italic` (has an italic, used for reminder and flavour text), `files: [{ path, sha256, bytes }]`, `license: { path, sha256 }`. Root: `commit` and `base` (`ofl/`).

Selection rule: legible at card sizes, no hairline strokes. Families: Cinzel, Almendra, Uncial Antiqua, Grenze Gotisch, Eczar, Amarante, Metamorphous, Inknut Antiqua, Bitter, Domine (titles); Grenze, Caudex, Cardo, Vollkorn, Libre Baskerville, Literata, Merriweather, Lora, Pixelify Sans (both; Pixelify Sans is the free alternative to the Balatro font); Crimson Pro, Source Serif 4, PT Serif (rules). Preview images are in `src/assets/fonts/<id>.png`.

Flow (`free_fonts.rs`):

- `list(state)`: `FreeFont { id, family, usage, italic, downloaded, bytes }`; `downloaded` when every file's SHA-256 is already among the imported fonts (font id equals file hash).
- `download(state, id)`: for each file not yet present, fetch `https://raw.githubusercontent.com/google/fonts/<commit>/ofl/<path>`, require the pinned SHA-256, import with `import_font_data(data, "ttf")` (stored as `fonts/<sha256>.ttf`), then fetch and verify the licence and write it to `fonts/licenses/<id>-OFL.txt`. Any mismatch aborts with `ErrorCode::Network`.
- Tests: `catalog_is_well_formed` (40-char commit, at least 10 families, unique ids, each path starts with its id and ends `.ttf` with no `..`, 64-char hashes, licence ends `OFL.txt`), `before_download_none_is_present`; ignored `files_match_the_catalog` (needs `TAPETE_GF`, a local copy of the Google Fonts repo; checks hashes and that each file registers the declared family) and `live_tests`.
- Adding a family: copy its files and licence from the Google Fonts repo at the (pinned or a new) commit, compute SHA-256 and size, add an entry, add a preview PNG, run the ignored hash test with `TAPETE_GF`. If the commit changes, **every** entry must still match that commit.

## Security model

- **Pinned content.** All remote pack content is addressed by a full commit hash and verified by a SHA-256 stored in the app binary (`images.json`, `downloadable-packs.json`, `free-fonts.json`). A force-pushed branch, a changed file or a tampered response is rejected (`ErrorCode::Network`), so a compromised host cannot inject images or fonts.
- **Atomic writes.** Files are written through `write_atomic` (temp then rename), so a crash leaves no half file that could pass as complete; the next run re-checks hashes.
- **Allowlist for the packs repo.** `downloadable_packs.rs` goes through `state.external` (`sources::ExternalFetcher`), which only accepts the closed list `ALLOWED` in `src-tauri/src/sources/mod.rs` (the packs repo entry is `raw.githubusercontent.com` with path prefix `/PoolFlamingo/tapete-packs/`), re-checks every redirect and caps each download at `MAX_IMAGE` (15 MiB). A unit test asserts every manifest URL passes the list.
- **Original and fonts.** `original.rs`, `free_fonts.rs` and `cjk_fonts.rs` (the CJK fonts, catalogue `src-tauri/assets/cjk-fonts.json`, see [Designer-App-Layer](Designer-App-Layer)) use their own `reqwest` client with compile-time fixed repository URLs (Card Conjurer, Google Fonts) and the pinned hashes, not the `ExternalFetcher` allowlist. Their URL prefixes are not user-controllable.
- **Web view.** Pack content is fetched by Rust; the web view never goes to the network (its CSP in `tauri.conf.json` only allows `connect-src` to the IPC endpoints), it only displays rendered images via `tapimg://`. See [Architecture](Architecture) and [External-Sources](External-Sources).
- **User packs.** Only `.json`, `.svg`, `.png` are read; size caps apply to zips; the id is sanitised and `builtin` is reserved; paths containing `..` are skipped. A user pack is trusted to the extent that its SVGs are rasterised by `resvg`; **Inferred:** a hostile SVG can at worst produce wrong pixels or waste CPU, as no script engine is involved.
- **Licensing.** Downloaded fonts keep their licence text next to them in `fonts/licenses/`.

## Notes on the existing documentation

`docs/frame-packs.md` is the maintained authoring guide, in English: it describes version 4 and has a «Versions 1 to 3» section with every old name. Statements checked against the code on this page: pack version rules, required palettes and slots, `when` keys, layout names and sizes, `TAPETE_PACKS_LOCAL`.

## Where to start when extending

| Goal | Start at |
|---|---|
| A new field in `pack.json` | `pack.rs` (add with `#[serde(default, skip_serializing_if…)]`, bump `PACK_VERSION` only if an old app would paint it wrongly), consume in `render.rs`, document in `docs/frame-packs.md` and here |
| A new `when` condition | `Condition`, `Facts` and `Condition::holds` in `pack.rs`, fill `Facts` in `render::facts_of` |
| A new downloadable pack | build it in the packs repo, add its manifest entry, ensure its URL prefix is allowed in `ALLOWED` |
| A new pack layout | add it to builtin `pack.json` and its SVG, add a case in `tests/layouts.rs` ([Designer-Composition](Designer-Composition)) |

## See also

- [Designer-Overview](Designer-Overview)
- [Designer-Engine](Designer-Engine)
- [Designer-Composition](Designer-Composition)
- [Designer-App-Layer](Designer-App-Layer)
- [Designer-UI](Designer-UI)
- [External-Sources](External-Sources)
- [Storage-and-Blobs](Storage-and-Blobs)
