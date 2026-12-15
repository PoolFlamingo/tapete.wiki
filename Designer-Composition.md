# Designer Composition

**English** · [Español](Composición-del-diseñador)

Composition is the layer of `tapete-core::design` that decides *what kind of card* a design is and how to build it from the single-face painter: `layout_engine` classifies the card, `compose` assembles multi-piece cards (split, aftermath, flip, battle, meld, big cards), `structure` parses rules text into abilities/chapters/levels, and `bodies` lays out and paints the resulting sections with badges.

It sits on top of the face painter described in [Designer-Engine](Designer-Engine) and relies on pack layouts described in [Frame-Packs](Frame-Packs). Concepts are in [Designer-Overview](Designer-Overview).

## Two decisions per card

For every design the engine makes two independent decisions, both in `src-tauri/crates/tapete-core/src/design/layout_engine.rs`:

1. `card_layout(&CardData) -> (CardLayout, bool)`: how the **whole card** is composed. The bool says "layout unknown" (falls back to `Normal` and the painter adds `DesignWarning::UnknownLayout`).
2. `body_of(&CardData, face) -> Body`: what goes **inside the rules box of one face**. It comes from that face's type line (a transforming card can be a saga in front and a planeswalker behind), and otherwise from the card.

Why two: Scryfall's `layout` is not enough. Aftermath, Fuse and Room cards all arrive as `split`; battles arrive as `transform`; planeswalkers, dungeons and Station cards arrive as `normal`. So the code looks at keywords, the English type line and the rules text.

```mermaid
flowchart TD
  CD["CardData (Scryfall snapshot)"] --> M["card_layout(): CardLayout"]
  CD --> C["body_of(face): Body"]
  M --> R["compose::render"]
  R -->|simple face| CS["simple_face"]
  R -->|split / fuse / room| P["split_design"]
  R -->|aftermath| S["aftermath"]
  R -->|flip| F["flip"]
  R -->|battle front / plane| A["landscape_piece"]
  R -->|meld back| MD["meld_back"]
  R -->|scheme / vanguard| G["direct, big canvas"]
  CS --> PC["render::paint_face"]
  P --> PC
  S --> PC
  F --> PC
  A --> PC
  MD --> PC
  G --> PC
  C --> PC
  PC --> CU["bodies: content, fit, paint_content"]
  CU --> ES["structure: parse rules text"]
```

## `CardLayout` and `card_layout()`

`CardLayout` has 27 variants. The mapping (from `card_layout()`):

| Scryfall `layout` (plus rule) | `CardLayout` | Printed faces |
|---|---|---|
| `split` + keyword `Fuse` | `Fuse` | 1 |
| `split` + keyword `Aftermath` | `Aftermath` | 1 |
| `split` + a face type contains word `Room` | `Room` | 1 |
| `split` (otherwise) | `Split` | 1 |
| `flip` | `Flip` | 1 |
| `adventure` | `Adventure` (omens use this too) | 1 |
| `transform` or `battle`, first face type has word `Battle` | `Battle` | 2 |
| `transform` | `Transform` | 2 |
| `modal_dfc` | `Mdfc` | 2 |
| `meld` | `Meld` | 2 |
| `reversible_card` | `Reversible` | 2 |
| `double_faced_token` with `Dungeon` | `Dungeon` | 1 |
| `double_faced_token` | `DoubleFacedToken` | 2 |
| `leveler`, `class`, `case`, `saga`, `prototype`, `mutate`, `emblem` | `Leveler`, `Class`, `Case`, `Saga`, `Prototype`, `Mutate`, `Emblem` | 1 |
| `planar` / `scheme` / `vanguard` | `Plane` / `Scheme` / `Vanguard` | 1 |
| `token` | `Token` | 1 |
| `normal` + type `Dungeon` | `Dungeon` | 1 |
| `normal` + type `Planeswalker` | `Planeswalker` | 1 |
| `normal` + `Station` keyword, or a line starting `Station (` / `Station.` | `Station` | 1 |
| `normal` + `CardData::is_token()` | `Token` | 1 |
| `normal` (otherwise) | `Normal` | 1 |
| anything else | `Normal` + "unknown layout" flag | 1 |

Helpers on `CardLayout`: `printed_faces()` (2 for transform-likes, 1 otherwise), `is_large()` (plane, scheme, vanguard), `is_split()` (split, fuse, room). The free function `printed_faces(&CardData)` caps the number at the faces actually present (the fused card of a meld designed alone is one face).

## `Body` and `body_of()`

| `Body` | Chosen when | Content |
|---|---|---|
| `Loyalty` | face type has word `Planeswalker` | loyalty abilities with a shield badge |
| `Chapters` | `Saga` | chapters with numerals |
| `Levels` | `Class` | class levels |
| `Case` | `Case` | "To solve / Solved" |
| `Dungeon` | `Dungeon` | a floor plan of the rooms, like the printed dungeons (see [Dungeon floor plan](#dungeon-floor-plan)) |
| `Leveler` | layout `leveler` | level ranges with P/T |
| `Prototype` | layout `prototype` | prototype box |
| `Station` | face 0 of a Station card | thresholds `8+ | ...` |
| `Text` | default | rules and flavour |

The type-line match is by whole word (`has_word`), case-sensitive, on the English type line.

`layout_engine::layout_summary(design, face, lang)` produces a `LayoutSummary { card_layout, printed_faces, parts: Vec<LayoutPart>, own_art }` that the editor shows ("how this face will be laid out"); each `LayoutPart` has `mark`, `header`, `text`, `pt`. It re-runs the same `structure` parsers, so the UI never duplicates parsing. It returns an empty `parts` when the text follows no pattern (or has fewer than two sections).

## `compose.rs`: assembling cards

Entry points: `render(engine, e, face, lang, assets, card, width_px, output)`, `render_overlay(...)` and `size_mm(e, card)`. Everything is built with `render::paint_face` on canvases of the right shape and pasted rotated (`paste` with `PieceTurn::{Unchanged, Left, Right, Half}`; rotation by 90 degrees to the left, 90 degrees to the right or 180 degrees; a 1:1 pixel paste of a rotated piece uses nearest-neighbour so text is not blurred). "One engine for everything" is the stated design.

`render` computes `size_mm` first: `large_size_mm()` = 88.9 x 127 mm only when the card is a big layout **and** `CardData.oversized` is true, otherwise the deck's card size. Then it dispatches:

| Case | Function | How it is built |
|---|---|---|
| Normal, tokens, transform/MDFC/battle back, reversible, saga, class, planeswalker, adventure… | `simple_face` | One `paint_face` call. Chooses the pack layout with `face_layout` (below). Adds a face indicator for `Transform`/`Battle`/`Meld` (sun = face 0, moon = face 1) and `Mdfc` (front/back triangles plus the other-face strip with its type line and cost, left out when it would say nothing new: both faces have the same type line and the other costs nothing, as in the two-land Pathways; `redundant_tab`, which also adds `|mdfc-sin-pestana` to the render fingerprint so only those cards are repainted). For `Adventure` passes `adventure = Some(1)` so face 1 (the adventure) is drawn as a book column inside face 0's rules box. |
| Split, Fuse, Room | `split_design` | Two mini cards rendered with the normal style and rotated 90 degrees left into the two halves of the card (first half at the bottom, second at the top, so turning the card right reads left to right). Fuse reserves a 6 mm strip (`fuse_strip`, pack layout `fuse`, 88 x 6) on the right and removes the Fuse line from the halves by writing a temporary `rules_override` that is not reported as "hand-edited". The Fuse line is recognised in any design language (`engine_texts::is_fuse_line`); the strip shows the first half's Fuse line, or `engine_texts::fuse_reminder(lang)` if it has none. |
| Aftermath | `aftermath` | Top half normal with pack layout `aftermathTop` (63 x 51 mm, no footer); bottom half with `aftermathBottom` (33 x 63 mm) rotated **right** (`PieceTurn::Right`), as on the printed Amonkhet cards: its title runs down the card's right edge, then its artwork, type line and rules towards the left (split halves turn the other way, as Fire // Ice shows). It has **its own artwork**: design face 1's `art` ("Part 2" in the Art tab); the footer comes from `loose_footer`. A pack whose `aftermathBottom` still has a 0 x 0 `art` simply paints no artwork there (the painter skips an empty art window), so older packs keep working. |
| Flip | `flip` | Face 0 on the whole card with layout `flip`; face 1 on a transparent canvas without artwork, rotated 180 degrees; footer from `loose_footer`. The pack's `flip` layout only draws the *top half*. |
| Battle front, Plane | `landscape_piece` | Painted landscape (canvas swapped: width = card height) with layout `battle` (88 x 63) or `plane` (127 x 88.9), then rotated left onto the portrait card. |
| Scheme, Vanguard | direct | `paint_face` with layouts `scheme` / `vanguard` (88.9 x 127), no rotation. |
| Meld back | `meld_back` | Paints the melded card (design face 1) on a vertical canvas twice as tall as wide (`fw = card height`, `fh = 2 x card width`), keeps the top or bottom half according to `CardData.meld_top`, rotates it left. |

Artwork per piece follows the printed cards: the two halves of split, Fuse and Room cards and of aftermath cards each show their own design face's artwork (from Scryfall, each half is cut out of the card's single double `art_crop`, see [Designer-App-Layer](Designer-App-Layer) and [Imaging-and-PDF](Imaging-and-PDF)); flip, adventure and Prepare cards share one artwork (face 0's); transform, MDFC, battle and meld faces each have theirs. Only the Fuse strip and the loose footer are painted without artwork.

`loose_footer` paints only the footer by cloning the design with empty rules and flavour and the pack's `footer` layout (63 x 88). If the pack has no `footer` (or `fuse`) layout the piece is simply skipped. (Both exist in the builtin pack.)

### Choosing the pack layout (`face_layout`)

For `simple_face` the layout name is, in order:

1. `saga` if the body is `Chapters`,
2. `dungeon` if `Dungeon`,
3. `token` if the card is a token or the composition is `Emblem` / `DoubleFacedToken`,
4. `tall` ("taller rules box") for bodies with sections: `Loyalty`, `Levels`, `Case`, `Leveler`, `Station`,
5. none (plain style) otherwise (prototype, mutate, normal…).

`render::style_for` then resolves the name: a layout of the *style* (`StyleDef.layouts`) modifies the style; a complete layout of the *pack* (`PackDef.layouts`) replaces it; a missing one falls back to the builtin pack's complete layout; if none exists anywhere, `DesignWarning::PackWithoutLayout` (except for `tall`, which is optional and silently falls back to the normal box). A pack without a `token` layout for a style uses the builtin pack's token style with no warning. Details in [Frame-Packs](Frame-Packs).

### `render_overlay` and live artwork

`render_overlay(engine, e, face, …)` gives the live-drag layer of a face **or part** (`face` is the design face whose artwork moves, e.g. part 2 of an aftermath card). For a simple face it paints the face with `no_art` + `transparent`. For composed and big cards it runs the same piece assembly as `render` (`compose_piece`, shared by both) with `layer = Some(part)`: the composite canvas starts transparent instead of black (the screen draws the black), that part's piece is painted with `no_art` + `transparent`, every other piece normally, and the piece reports where its art window lands on the card. That position comes from the same transform `paste` used to paste the piece (`paste` returns it; `pasted_slot` maps the window's corners), and `Piece.art_rotation` says how the artwork is seen in it: `0`, `90` (aftermath bottom half, turned right) or `-90` (split, Fuse and Room halves, battle front, planes). The fade extension is only kept for unrotated pieces. It returns `OverlayLayer { image, art, extension, background, radius, face, rotation }` after the corner mask, or `None` when the part has no artwork of its own (`layout_engine::has_own_art`: part 2 of a flip, adventure or Prepare card shows part 1's) or for the meld back (still painted whole). Why: without it every drag step on a composed card asked Rust for the whole card and lagged. The test `composites_have_an_overlay_per_part_with_rotation` mounts each layer the way the screen does (black, a flat red artwork in the hole, the layer on top) and compares it with the full render, for both parts of split and aftermath cards and for flip.

## `structure.rs`: parsing the rules text

All patterns accept the English Oracle text and the Spanish printing; class levels, case headers and leveler ranges also accept every other printed language (see the table). Text that does not follow its pattern stays normal text (callers check "fewer than two sections" and fall back). `clean()` first removes lines that are only a marker like `//Level_2//` that Scryfall leaves in some printings.

| Function | Pattern | Output |
|---|---|---|
| `planeswalker` | line starts with `+1:`, `-2:`, `0:`, `+X:` (sign may be `+ - - – −`; minus is normalised to the typographic minus) | `Vec<Ability { cost: Option, text }>`; lines without a cost are static abilities |
| `saga` | line starts with Roman numerals joined by commas, then a dash (`I, II — text`); lines before the first chapter are the intro; lines after a chapter without numeral continue it | `Saga { intro, chapters: Vec<Chapter { numbers, text }> }` (also `to_roman`) |
| `class_tiers` | a line `{cost}: Level N` starts a level, with the level word of any printed language (`Level`, `Niveau`, `Stufe`, `Livello`, `Nível`, `Уровень`, `Рівень`, `Poziom`, `レベル`, `等级`, `等級`; Korean puts the number first, `2레벨`; full-width digits and `：` accepted), from *Wizard Class* in each language (`CLASS_LEVEL`); the first level has no header | `Vec<Tier>` |
| `case_tiers` | lines beginning with a case header plus a dash (`To solve` / `Solved`, `Resolver` / `Para resolver` / `Para resolverlo` / `Resuelto`, `À résoudre` / `Résolue`, `Lösen` / `Gelöst`, `Risolvere` / `Risolto`, `解明条件` / `解明完了`, `侦办` / `侦结`…, from *Case of the Shattered Pact*; Chinese uses `～` as the dash) | `Vec<Tier>` |
| `leveler` | the level word of any language (`engine_texts::level_words`: `LEVEL`, `NIVEL`, `STUFE`, `等级`…) plus `2-6`, or `8+`; a following `a/b` line is that range's P/T | `Vec<Tier { header, pt, text }>` |
| `station_tiers` | `8+ | text`; text that looks like `P/T` becomes the threshold's `pt` | `Vec<Tier>` |
| `prototype` | `Prototype {1}{B}{B} — 3/3 (...)` or the Spanish layout (cost line, `Prototype. (...)`, loose P/T) | `Prototype { cost, pt, reminder, rest }` |
| `dungeon` | `Room name — text (Leads to: A, B)` / `(Lleva a: ...)` | `Vec<Room { name, text, leads_to }>` |
| `dungeon_note` | every non-empty line that is not a room (Undercity's "You can't enter this dungeon unless…") | `Vec<String>`, drawn above the map |
| `dungeon_floor_plan` | the floor plan of the rooms (below) | `FloorPlan { rows, spots: Vec<RoomSpot { first_row, last_row, x0, x1 }>, doors: Vec<Door { row, x }> }`; `x0`, `x1`, `x` are fractions of the width (0 to 1), `first_row..=last_row` the rows a room spans, a door sits in the wall under row `row` |
| `free_spans` | the spans of `[0, 1]` not covered by the given ones | `Vec<(f32, f32)>`; shared by the plan and the painter (rock, walls) |

### Dungeon floor plan

Printed dungeons are not flowcharts: the rooms are blocks that touch, separated by walls, and you go from one to the next through a door. `dungeon_floor_plan(&[Room]) -> FloorPlan` rebuilds that layout from nothing but the room list and each room's "Leads to":

1. Destinations are matched by room name (a room leading to itself is ignored). If **no** room leads anywhere (Baldur's Gate Wilderness, whose rooms are all entered from outside), `grid` returns a grid without doors: three rooms per row (two with 3–4 rooms, one with 1–2), the last row sharing the full width.
2. **Row** of a room = its longest path from the first room (repeated relaxation, at most `n` passes: official dungeons are acyclic, the cap only guards against a hand-written cycle).
3. **Rows spanned**: a room extends down to the row above its nearest destination; a room with no destination (the final room) extends to the bottom. Why: on the printed Tomb of Annihilation, Oubliette leads straight to the final room and spans the height of Veils of Fear plus Sandfall Cell beside it; without this the plan would have a hole.
4. **Horizontal placement**, row by row: the rooms that start in a row share equally the free spans left by the rooms coming down from above (`free_spans`). Each new room goes into the free span nearest to the mean centre of the rooms that lead to it, and inside a span the rooms are ordered by that centre, so a room sits under the room it comes from. If the rooms from above leave no free span at all, they are cut to end in the previous row and the new row gets the full width.
5. **Doors**: one per step from a room to a room that starts right below its last row, in the middle of the span they share or, if they do not overlap, at the edge of the upper room nearest to the destination (kept slightly inside it). Two doors at the same spot are merged.

Tomb of Annihilation comes out as on the card (`▼` = door; the gaps in the top and bottom walls are the entrance and the exit):

```
┌──────────────   ──────────────┐
│         Trapped Entry         │
├──────▼────────┬────────▼──────┤
│ Veils of Fear │               │
├──────▼────────┤   Oubliette   │
│ Sandfall Cell │               │
├──────▼────────┴────────▼──────┤
│    Cradle of the Death God    │
└──────────────   ──────────────┘
```

Tests in `structure.rs`: `mad_mage_dungeon_by_rows` (Dungeon of the Mad Mage: 7 rows, the two middle rooms in halves, door positions), `oubliette_spans_two_rows_like_the_card`, `phandelver_rooms_open_where_they_touch` (doors in the middle of shared spans), `undercity_has_its_note_outside_the_rooms` (the note is not a room) and `rooms_without_links_go_in_a_grid`.

## `bodies.rs`: sections with badges

### Model

- `Content` (what to show): `Text { rules, flavor }`, `Sections { sections, flavor, distribute, dividers }`, `Adventure { header, card_type, left, right, flavor }`.
- `BoxSection { left: Option<Badge>, header, paragraphs, pt, band }`.
- `Badge`: `Loyalty(String)`, `Chapters(Vec<u32>)`, `Level { label, value }`, `Prototype { cost, pt }`. Each has a column width (6.4 / 4.8 / 6.4 / 9.6 mm) and a minimum section height.
- `LaidContent` is the same content laid out at a font size (`Text(TextBox)`, `Sections { items: Vec<LaidSection>, flavor, height, size }`, `Adventure { ... }`). `LaidContent::last_line_end()` reports how far right the last line reaches so the painter can keep clear of the power/toughness box (a section with its own P/T box counts as reaching the right edge).

### `content(body, rules, flavor, lang)`

Builds the `Content`; anything not matching returns plain `Text`.

| Body | Result |
|---|---|
| `Loyalty` | one section per ability, badge = loyalty cost, alternating `band`, `distribute: true`, no dividers |
| `Chapters` | optional intro section, then one section per chapter with a numerals badge; `distribute`, `dividers` |
| `Levels` / `Case` | sections headed by the level / "Solved" header (bold, can contain symbols); needs at least two sections |
| `Leveler` | sections with a `Level` badge (the design language's word, `engine_texts::level_word(lang)`) and the range's P/T; no `distribute` |
| `Station` | like leveler without the label word |
| `Prototype` | a banded section with the prototype box and reminder, plus a section for the rest |
| `adventure(...)` | `Content::Adventure`: left column = adventure (name and cost, italic type, rules), right = creature rules and flavour |

### `fit` and `typeset`

`typeset` lays a `Content` out at one size; `fit` is the shared "shrink until it fits" loop: for `Text` it delegates to `text::fit_rules`; for sections and adventure it binary-searches the size in 0.1 pt steps to the minimum, then tightens spacing, and finally reports overflow (`excess`). `render.rs` calls it with the box height from the pack's dynamic box or fixed slot. Section geometry: per-section padding `0.24 x size`, left column from the badge width plus 0.8 mm gap, a 7 mm column on the right when the section has P/T, minimum height from the badge. The adventure book takes 48 % of the width.

### Painting (`DrawnCard::paint_content`)

- Banded sections get a 22/255 alpha wash of the ink colour; dividers are 110/255 ink lines. Sections with `distribute` share the leftover height equally; the flavour text is pinned to the bottom with a divider above it.
- Badges (`DrawnCard::badge`): loyalty is a pentagon-ish shield (arrow up for `+`, down for the minus sign, flat for 0); chapters are small hexagons stacked per numeral; levels are a pointed tag with the label above the value; prototype is a rounded rectangle with the cost symbols and a small P/T box. Colours come from the pack's `badges` (`background`, `border`, `text`), defaulting to near-black with the frame colour border and white text; `loyaltyPng` replaces the loyalty shape with an image. `badges.level` overrides those colours for `Level` badges only (the Original pack uses it for light, parchment-coloured level arrows like the printed cards, keeping its loyalty and chapter badges dark).
- Section P/T boxes (`tier_pt_box`) sit at the right edge, in a 7 mm column. When the style draws its own P/T box as a PNG layer (a layer with `when: {"pt": true}` and a fixed `area`, as in Original and Balatro), `pack_pt_box` paints that same layer scaled so its `pt` slot fits 7 × 3.6 mm, centred on the section, with that slot's text colour and font (cap height scaled, at least 1.4 mm so very wide pixel-art boxes stay legible). Only styles without an image P/T box (the house SVG frames, or pack styles with no P/T box at all) get the house box (`#panelPt` gradient). This keeps level, station and prototype P/T boxes matching the card's own P/T box instead of the house look.
- Leveler: the base P/T (the face's `power`/`toughness`) goes into the first section, next to «Level up», as on printed cards; `paint_face` then has no card-level P/T, so neither the pack's P/T box layer nor the reserved space under the rules text appear. Station cards keep the card-level P/T box. Cards with a leveler, station or prototype body add `|tramos-del-pack` to the render fingerprint so only they are repainted.
- The adventure book is a translucent page with a border, with the adventure's name/cost/type above its rules.
- `paint_dungeon`: the dungeon map, below.

### Painting a dungeon (`paint_dungeon`)

`render::paint_face` calls `DrawnCard::paint_dungeon(note, rooms, text_box, st, ink)` when the body is `Dungeon` and the rules text yields rooms, with the `rules` slot in mm (the `dungeon` pack layouts make it the whole area from under the title to above the footer: no artwork and no type line, like the printed dungeons), the slot's text style and the box ink (`boxInk`). The normal rules content is then empty, so nothing else is drawn in the box.

- **Note**: the `dungeon_note` lines go in italics at 90 % of the size, centred, across the top; the map takes the remaining height.
- **One font size for every room**, the largest at which everything fits. A row is as tall as its single-row rooms need (bold name at 1.12x the size, then the rules, plus wall and `ROOM_MARGIN` on each side, a shared wall counting half), at least one line tall; a room spanning several rows that still lacks height spreads the shortfall over them. Attempts, in order: the style's size with the name above the text; the same size with **inline rooms** (a room whose text is one paragraph that fits beside its name is drawn as "Name  text" on one line with aligned baselines, as the printed Dungeon of the Mad Mage shows "Dungeon Level  Scry 1."), because shrinking every room is worse than joining a few short ones; then a binary search of the size in 0.1 pt steps down to 55 %; if it still does not fit, the minimum size and `DesignWarning::TextDoesNotFit { slot: "rules" }` with the overflow in mm.
- **Spare height** is shared out in proportion to each row's need, so one-line rows stay corridors and big rooms stay big.
- **Drawing** (one SVG through `draw_shape`): a tiled floor (`TILE`, 2.2 mm squares in ink at 10 % opacity) over the layout's own box background; **rock** in the wall colour wherever no room is in a row; walls (`WALL_THICKNESS`, 1.05 mm) between rows (open where a room continues down and at doors), between rooms of one row, and around the map. The outer wall is open at the entrance (top of the first room) and at the exits (bottom of the rooms without "Leads to"), only when the dungeon has doors; a grid dungeon is closed. Doors are `DOOR_WIDTH` (3 mm) gaps holding a small white triangle pointing down, towards the next room.
- **Wall colour**: the palette variable `dark` on a light floor, `mid` on a dark one (fallback `#2c2c2c`). Light or dark is read from the ink (`render::luminance(ink) < 0.5` means dark text, so a light floor), which keeps the walls contrasting with whatever box colour the user picked.
- Texts are centred in each room's inner box.

## Card layout coverage

Every layout is covered by a golden image and by real card data in `src-tauri/crates/tapete-core/tests/goldens/layouts/` (images) and `tests/goldens/layouts/data/*.json` (card snapshots in the app's `CardData` JSON format, fetched from Scryfall by the ignored test `draft::live_tests::data_for_layouts` in `src-tauri/src/design/draft.rs`). `tests/layouts.rs` → `CASES` renders each in the given style and asserts that no `PackWithoutLayout` / `UnknownLayout` warning appears; multi-face cards produce `-a`/`-b` images.

| Data file | Card used | Scryfall layout | Style rendered |
|---|---|---|---|
| `pw-3` / `pw-4` | Liliana of the Veil / Jace, the Mind Sculptor | normal (planeswalker) | Borderless / Extended |
| `saga-urza` / `saga` | Urza's Saga / The Eldest Reborn | saga | Borderless |
| `class` | Artificer Class | class | Borderless |
| `case` | Case of the Locked Hothouse | case | Classic |
| `split` | Fire // Ice | split | Borderless |
| `fuse` | Turn // Burn | split + Fuse | Borderless |
| `aftermath` | Dusk // Dawn | split + Aftermath | Borderless |
| `room` | Bottomless Pool // Locker Room | split (Room) | Borderless |
| `adventure` / `omen` | Bonecrusher Giant / Bloomvine Regent | adventure | Borderless / Extended |
| `flip` | Akki Lavarunner | flip | Borderless |
| `transform` | Delver of Secrets | transform | Borderless |
| `mdfc` | Valakut Awakening | modal_dfc | Borderless |
| `battle` | Invasion of Zendikar | transform (battle) | Borderless |
| `meld` | Bruna, the Fading Light | meld | Borderless |
| `reversible` | Ajani Goldmane | reversible_card | Borderless |
| `token2` | Angel // Demon token | double_faced_token | Borderless |
| `leveler` | Student of Warfare | leveler | Borderless |
| `prototype` | Phyrexian Fleshgorger | prototype | Borderless |
| `mutate` | Gemrazer | mutate | Borderless |
| `station` | Atmospheric Greenhouse | normal + Station | Borderless |
| `emblem` | Ajani, Adversary of Tyrants Emblem | emblem | Borderless |
| `dungeon` | Dungeon of the Mad Mage | normal (dungeon) | Borderless |
| `plane` | Akoum | planar (oversized) | Borderless |
| `scheme` | All in Good Time | scheme | Borderless |
| `vanguard` | Ashnod | vanguard | Borderless |

Also tested: `large_cards_come_out_at_their_size` renders plane, scheme and Vanguard at 889 px wide and asserts 889 x 1270 (88.9 x 127 mm), and checks that Fire // Ice classifies as `Split`. The base (non-layout) cases are in `tests/goldens.rs`, see [Designer-Engine](Designer-Engine#golden-tests). Unit tests in `layout_engine.rs` (`the_layout_table` walks the classification table row by row), `compose.rs` (including the rotations, e.g. `turning_right_puts_the_top_on_the_right`), `bodies.rs` and `structure.rs` cover the rest.

An ignored matrix test, `balatro_matrix` in `tests/layouts.rs`, renders every layout above with every own style and variant of the downloadable Balatro pack, in Spanish and English, and fails on any `PackWithoutLayout`, `UnknownLayout` or `StyleNotInPack` (text that does not fit is only counted). It needs `TAPETE_BALATRO=<pack folder>`.

## Big cards and the page plan

Planes, schemes and Vanguard have a physical size of 88.9 x 127 mm (3.5 x 5 in). The designer renders them at that size only if Scryfall marks them oversized; the app then places them on dedicated sheets (`big_grid`, `big_cells`, `Page.big` in the `PagePlan`). See [Layout-Engine](Layout-Engine).

## Gotchas

- A new composition needs three coordinated changes: the classification in `card_layout()`, a branch in `compose::render` (and `is_simple` if it is not a simple face), and a layout in the builtin pack **and** in any pack that should support it (otherwise `PackWithoutLayout`).
- Because composed cards call `paint_face` several times with a cloned design, warnings are de-duplicated in `render` and temporary `rules_override` edits must not leak a `RulesEdited` warning (see the Fuse handling in `split_design`).
- `body_of()` is per face but `card_layout()` is per card; a transform card can have two different bodies.
- Structure parsing depends on printed keywords. Class levels, case headers and leveler ranges know every printed language; prototype (`Prototype`) and dungeon rooms (`Lleva a`) only know English and Spanish. Printings with other wording fall back to plain text.
- Scryfall has no printing of any dungeon in a language other than English, so a dungeon's rooms are always read from the English text unless the user writes the rules by hand (in English or with the Spanish `(Lleva a: …)`).

## See also

- [Designer-Overview](Designer-Overview)
- [Designer-Engine](Designer-Engine)
- [Frame-Packs](Frame-Packs)
- [Designer-UI](Designer-UI)
- [Layout-Engine](Layout-Engine)
- [Designer-App-Layer](Designer-App-Layer)
