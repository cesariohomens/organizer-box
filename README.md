# Organizer Box

A single-page browser app that generates made-to-measure **organizer boxes** for FDM 3D printing, with patterned walls, compartments, labels and a loose or hinged lid. Open `index.html`, set the dimensions, toggle the features you want, and download watertight binary STLs — no build step, no server, no OpenSCAD.

![Organizer Box: a project named “Falcon Amber” with a diamond pattern, fixed compartments, a label fitted to its text, and a hinged lid with a padlock hole](docs/screenshots/01-app.jpg)

## What you get

| Piece | File | Notes |
|---|---|---|
| Box | `box-{X}x{Y}x{Z}-{pattern}-c{cell}-n{rib}[-d{count}[r]].stl` | Squircle corners, solid rims, patterned walls, fixed dividers |
| Lid | `…-lid.stl` | Same stacking interlock as the boxes (a hinged lid is saved upside down for printing) |
| Label | `…-label-y+.stl` (etc.) | One file per wall, flat, text up |
| Dividers | `…-dividers.stl` | Removable dividers only, laid flat |
| Parts | `…-partNN.stl`, `…-lid-partNN.stl`, `…-keys.stl` | Only when the box is bigger than the printer bed |

One piece downloads as a plain STL. Two or more travel together in a ZIP (browsers block a page that tries to fire several downloads in a row). Every mesh is closed, millimetre-scaled, and ready for the slicer.

Languages: English, Portuguese, Spanish, French, German, Italian, Simplified Chinese, Japanese — picked from the browser language on first visit.

## Quick start

1. Open the app at **https://cesariohomens.github.io/organizer-box/**, or open [`index.html`](index.html) in a modern browser (Chrome, Firefox, Safari, Edge). A double-click is enough — no local server required. Your settings and language are remembered in the browser.
2. Give the project a name (a new one gets two random words, such as *Falcon Amber*), pick a preset or type the outer size, and set your printer bed.
3. Choose a wall pattern, then add what you need: a perforated floor, handles, compartments, label holders (with text, a width of your own or fitted to the text, and colours) and a loose or hinged lid.
4. Orbit the 3D preview (drag to orbit, wheel to zoom, Shift+drag to pan).
5. Hit **Download STL** or **Download ZIP**.

CDN dependencies (loaded when the page opens): React 18, three.js 0.147, earcut, opentype.js, and the Exo SemiBold font for embossed label text.

## Defaults

| Parameter | Default | Range (clamped) |
|---|---|---|
| Outer size (X × Y × Z) | 100 × 200 × 64 mm | 24–1000 × 24–1000 × 10–1000 |
| Printer bed (X × Y × Z) | 256 × 256 × 256 mm | 100–1000 × 100–1000 × 60–1000 |
| Wall | 3 mm | 1 … short-side / 5 |
| Floor | 3 mm | 0.8 … Z / 3 |
| Bottom rim | 7 mm | 0 … remaining band |
| Top rim | 7 mm | 1.5 … Z / 2 |
| Corner radius | 10 mm | ≥ wall … short/2 − wall − 0.5 |
| Cell (across flats) | 10 mm | **fixed** — does not scale with the box |
| Rib | 1.333 mm | **fixed** |
| Lid plate | 4 mm | ≥ rim chamfer + 1 mm |
| Lid clearance | 0.3 mm per side | 0 … ~1.5 mm |

Presets: `100×200×64`, `100×100×64`, `200×200×64`, `150×150×40`, `80×160×100`.

A larger box gets **more** honeycomb cells of the same size, not bigger cells. That is intentional: ribs stay printable on a 0.4 mm nozzle and openings stay finger-friendly.

## Features

### Wall pattern

Under *Walls*, pick one of seven patterns from the swatches (each swatch is drawn from the same lattice as the part):

| Pattern | Lattice |
|---|---|
| **Honeycomb** | Hexagons, staggered — the original |
| **Diamond** | 60° rhombi; ribs run in straight diagonals |
| **Circles** | Round openings on the honeycomb lattice |
| **Triangles** | Isogrid: alternating up/down triangles, ribs in three straight directions |
| **Fluted** | One tall vertical slot per column, filling the band |
| **Brick** | Horizontal stadium slots laid like brickwork |
| **Solid** | No openings: rims, chamfers, handles and label holders stay |

*Cell* sets the pattern's scale and *Rib* the material left between openings; both stay fixed as the box grows. The perforated floor and lid use the walls' pattern (honeycomb when the walls are solid). **Turn pattern on floor and lid** rotates it 90° on those plates (handy for flutes and bricks). Pointed ends (diamond and triangle tips) are cut back to a 0.24 mm flat so the mesh never folds through a zero-width edge.

The perforated band sits between the solid bottom and top rims. Openings are regular hexagons on a triangular lattice; clipped cells are kept only when at least 30 % of the opening survives. Walls are built by sweeping a cross-section along a superellipse outline (exponent 2.4), so corners stay smooth and the openings keep a constant size in the unrolled wall plane.

### Perforated floor

Toggle **Perforated floor** to punch the walls' pattern through the base. The floor stays a single closed shell (caps + walls around every opening).

### Wall handles

Per-wall checkboxes (`+Y` front, `−Y` back, `−X` left, `+X` right) cut a **stadium** (capsule) slot near the top of the patterned band — the same shape and width as the lid finger slot. Width is shared: `clamp(min(X, Y) × 0.13, 11, 26)` mm, then capped by the perforated band so at least 2 mm of material remains above and below.

### Label holders

A raised frame on the outer skin of each wall you pick. By default it has three sides (a bottom sill and left and right rails) and is open at the top, so a card drops in from above. It can also be open at both ends instead (see *Card goes in* below).

| Detail | Value |
|---|---|
| Pocket depth | 2.4 mm (for a 2 mm printed card) |
| Grip on sill and both rails | 2.5 mm each |
| Print support | Sill underside is a 45° chamfer — no supports |
| Bottom corners | Same radius on the opening, the outer outline, and the card (capped by the 2 mm post) |
| Top edge | Square — that is how you insert and pull the card (from the top) |

Each holder has two more settings:

- **Card goes in** — *From the top* (the frame above) or *From the sides*: the frame gets a border along the top as well, under a 1.2 mm roof, and both ends stay open, so the card slides in from either end. The top border prints as a bridge between the two returns. Handy on the front wall under a hinged lid's latch, where nothing can drop in from above.
- **Lower by** — moves the holder down the wall by that many millimetres (as far as the wall has room), to leave space above it.

![A front label fitted to its text and set to slide in from the sides, beside a full-width label on the right wall](docs/screenshots/05-label-sides.jpg)

A wall may carry **both** a handle and a label holder. When it does, the frame sits 2 mm below the deepest point of the handle opening. If there is not room for a holder, it is left out and a warning says why (see *What does not fit* below).

### Printed labels

Each enabled holder opens a text field. What you type becomes a separate plate:

- **2 mm** base + **1 mm** raised lettering in **Exo SemiBold**
- Text scales to fill the visible window of the frame
- Per-wall **width** under the text field (empty = fit the wall; out-of-range values clamp)
- **Fit to text**: the card takes the width its text needs at full height, plus a millimetre each side, so a short word gets a short card (still within the wall's minimum and maximum)
- **Base colour** defaults to 20 % darker than the box colour
- **Text colour** defaults to black or white by Rec. 709 contrast against the base
- Colours are preview-only — STL has no colour channels
- Below ~4 mm body height the app warns that strokes will print thinner than one bead

The plate is exported lying flat with the text facing up, which is how it must be printed. Filament swap at the 2 mm layer if you want two-colour lettering.

### Compartments

![Fixed compartments with a honeycomb pattern, and the plan view in the panel](docs/screenshots/02-compartments-plan.jpg)

- **Free layout, no mirroring required:** the inside is split into columns across X or Y, and each column is split on its own, so compartments can differ in size and number from one column to the next.
- **Edit on the plan:** drag any divider on the plan view to move it, or tap a compartment and type its exact width and length; the neighbour gives or takes the difference. *Same in every column* copies the picked column's splits to the rest, and *Even sizes* evens everything out.
- **Fixed or removable:**
  - *Fixed* dividers stand on the floor and sink into the walls and into each other, so the slicer fuses them with the box.
  - *Removable* dividers come as a separate `-dividers.stl`, laid flat for printing. The long ones slide between pairs of guide ribs on the walls. The short ones drop into slots cut down from the top of the long ones by a tongue, or slide between ribs where they meet a wall. **Fit clearance** (default 0.25 mm per side) sets how snug they are.
- **Divider pattern:** any of the wall patterns can be cut through the dividers, kept clear of their ends, slots and joints. *Solid* leaves them plain.
- **Thickness** 0.8–5 mm (default 1.6) and **height** 20–100 % of what the mouth allows. At 100 % they stop just under the rim's funnel, so a lid or a stacked box still seats.
- The wall pattern skips the openings behind each divider's end and its guide ribs, and a perforated floor keeps its holes clear of them. Where a divider meets a handle it steps down below the slot, so fingers still reach in.
- Removable dividers can take a colour of their own in the preview.

### Lid

The lid is a solid part that reuses the box stacking geometry:

- **Underside** — the same chamfered foot a stacked box would carry
- **Top** — the same mouth recess, so another box can stack on a closed lid
- **Clearance** — how far the foot is taken in, per side (default 0.3 mm)
- Optional **finger slot** and/or the walls' **pattern** through the plate, in any combination

Under *Lid* choose **None**, **Loose** or **Hinged**:

- **Loose** is the stacking lid described above.
- **Hinged** adds a barrel hinge along the back (−Y) wall and a snap latch on the front (+Y):
  - Knuckles alternate box / lid / box… (3 or 5, depending on the width), with 0.4 mm axial and radial clearance.
  - The pin is a length of **1.75 mm filament** through a 1.95 mm hole (the panel quotes the length).
  - Box knuckles hang off the rim on a 45° web; lid knuckles reach up to the lid's top as teardrops, so the box prints upright without supports and the lid upside down on its top, with supports inside the recess.
  - The latch is a 1.6 mm springy tab on the lid's front edge that hangs down the outside of the wall; its hook (45° lead-in) clicks 0.8 mm under a ridge on the box wall. Nothing sits on the lid.
  - With a hinge, the back wall cannot take a handle, and label holders on the back and front drop below the hinge web and the latch root.
  - In **Both** view, a slider swings the lid from 0° to 110°.
  - **Padlock hole** (optional): three 3 mm ears in the latch's middle, below the tab: one on the lid's tab, sliding down between two on the wall (their feet at 45°), with a through-hole in line for the shackle. The shackle size is adjustable (3–10 mm).

![Hinged lid closed: the latch tab and the three padlock ears](docs/screenshots/03-latch-padlock-closed.jpg)

The preview toggle switches between **Box**, **Lid** and **Both**. The download button follows that selection.

### Large boxes, cut into parts

Boxes run up to 1000 × 1000 × 1000 mm. Under *Size*, set your **printer bed** (presets 180³, 220 × 220 × 250, 256³, 350³, or any size). When the box (with its hinge, latch and padlock tabs) does not fit, the app cuts it into the fewest parts that do, with every joint sliding together vertically:

- **Walls** lock with a dovetail pilaster on the inside face: a tongue on one part drops into a socket on the next, with a 0.2 mm clearance and a 3 mm floor under the socket that the tongue rests on.
- **Floor** is held across each cut by **bowtie keys**, printed separately (`-keys.stl`), that drop into bowtie slots; a 1.2 mm flange stops them falling through.
- **Lid** parts lock with dovetails through their full thickness: a tongue on one part drops into a pocket in the next, with no loose keys.
- **Storeys** (boxes taller than the bed) stand on a ring rising from the storey below.
- **Fixed dividers** run the full height and are cut with the storeys. Where they meet a wall, the upper piece steps back over the ring so the storeys still stack. Removable dividers print flat, so in a box cut into storeys they stop just below the first cut.
- Cuts keep clear of corners, grips, label holders, the latch, padlock tabs and dividers, and pattern cells are left solid along each joint.

![A 400 × 300 × 300 mm box with compartments and a lid in 12 parts, exploded view](docs/screenshots/04-large-exploded-parts.jpg)

Parts are numbered in assembly order (`-part01.stl`, …): storey by storey, from the back right corner (+X, +Y). Each part is saved standing on the bed, centred. The **Normal / Exploded** switch (top right) appears whenever the box is cut, to show how the parts go together.

Limits: the joints resist pulling apart sideways, but nothing holds a part up against lifting straight out, other than friction (a drop of glue in the sockets makes it permanent). Very large boxes with a fine pattern take seconds to build. Loose divider plates longer than the bed get a warning.

## What does not fit

When something you turned on cannot be made, the app leaves it out instead of building a part that would collide or fail to print, and a warning over the model says what, where and why, with the measurements:

| Part | Left out or shrunk when |
|---|---|
| Hinge | The box is too narrow for the knuckles, the lid plate is too thin, or the lid's foot sits too deep in the mouth. The lid is then shown loose. |
| Padlock hole | The latch is too narrow for three ears, or there is not enough wall below the latch (it says how many mm are missing). |
| Label holder | The box is too short for any holder, the wall's straight run is too short, or there is not enough wall below the handle, hinge, latch or padlock ears (it gives what there is and what the holder needs). *From the sides* falls back to *from the top* on a card too short for a top border, and *Lower by* stops before the floor. |
| Handle | The wall's straight run is too short, or the patterned band is too low for the slot. |
| Compartments | There is too little height between the floor and the top for the dividers. |

![A warning that a 40 mm box has too little wall under the latch for the padlock ears, and how much more it needs](docs/screenshots/06-fit-warning-padlock.jpg)

## Links and agents

A link can open the app with a finished design. Besides the compact `#p=…` links the Share button makes, the app reads plain `name=value` settings after `?` or `#`, which people and AI agents can write by hand:

```
https://cesariohomens.github.io/organizer-box/?size=160x120x80&lid=hinged&padlock=true&labelYP=true&textYP=TOOLS&fitYP=true
```

- Names are the settings' own names (`boxX`, `pattern`, `labelYP`, `divX`…), plus the shortcuts `size=WxLxH`, `bed=XxYxZ` and `lid=none|loose|hinged`. Walls are `YP` front, `YN` back, `XN` left, `XP` right.
- Anything left out takes its default, and the link replaces the current design. Booleans take `true`/`false`, `1`/`0`, `yes`/`no` or `on`/`off`; colours are six hex digits (`colour=3a7bd5`); compartment layouts are `divCols=1,2` and `divRows=1,1;2,1,1`.
- Out-of-range numbers are clamped. Unknown names and unreadable values are skipped and listed in the browser console.
- Once open, the address bar always holds the current project as a `#p=…` link, so copying the address or sharing from the browser's own menu sends the same box as the Share button.

The full list of settings, with types, defaults and ranges, a few examples, the compact-link format and the engine's functions are in [`llms.txt`](llms.txt), also served at https://cesariohomens.github.io/organizer-box/llms.txt for agents to read. The page builds everything in the browser, so a plain HTTP fetch returns no STL: an agent either hands the link to a person, or drives a browser and presses Download.

## Download behaviour

| Preview shows | Button | Result |
|---|---|---|
| Box only | Download STL | `box-….stl` |
| Lid only | Download lid STL | `box-…-lid.stl` |
| Several pieces | Download ZIP (N STLs) | `box-….zip` containing each STL |
| Box cut into parts | Download ZIP (N STLs) | `box-…-partNN.stl`, `box-…-lid-partNN.stl`, `box-…-keys.stl` |

File names are always English (`box`, `lid`, `label-y+`, `label-x-`, …).

## Printing

- Print the **box** upright and a **loose lid** flat on its foot, no supports. A **hinged lid** prints upside down on its top (the STL is saved that way), with supports inside the recess, because its latch tab hangs below it. The base and rim chamfers are 45°.
- Default **1.333 mm ribs** come out as 3–4 perimeters on a 0.4 mm nozzle. If your slicer leaves them hollow, lower extrusion width or raise the rib in the app.
- Print **labels** flat, text up, no supports. Swap filament at 2 mm for contrasting lettering.
- Estimated weight in the summary assumes ~1.24 g/cm³ (typical PETG/PLA density). Treat it as a guide.

## How the geometry is built

Everything lives in `index.html` as a self-contained **BoxEngine**:

1. **Outline** — superellipse (squircle) corners sampled by arc length, then paired with an inward offset for the cavity.
2. **Wall sweep** — a solid cross-section walked along the outline; honeycomb openings are subtracted in the unrolled *(arc length, height)* plane so cell size stays constant as the box grows.
3. **Floor / lid faces** — triangulated with earcut, including holes for honeycomb and the lid grip.
4. **Label holders** — one continuous watertight shell swept with a varying profile (sill → return → post), so corners never Z-fight.
5. **Label text** — opentype.js glyph outlines → winding-based hole classification → earcut → extrude; walls are derived from triangulation edges so caps and sides stay manifold even when earcut bridges counters.
6. **Export** — binary STL (80-byte header + facet count + 50 bytes/triangle). Multi-file downloads wrap entries in a stored (uncompressed) ZIP.

The 3D preview and the downloaded files share the same triangle soup, so what you see is what you slice.

## Repository layout

```
organizer-box/
├── index.html              # UI, i18n, geometry engine, STL/ZIP export
├── README.md
├── llms.txt                # Settings and link format, for AI agents
├── favicon.svg, favicon.ico, apple-touch-icon.png   # The app icon for tabs and home screens
├── LICENSE
├── .gitignore
└── docs/
    ├── og-boxes.jpg        # Picture shown when a link to the app is shared (four boxes made with it)
    └── screenshots/        # Captures used above
```

## Interface

- **Liquid-glass layout:** the model fills the window, and the settings, the tools and the read-outs float above it on translucent glass. **Light** and **dark** follow the system, or the sun/moon button holds either one.
- **Sections:** Size, Walls, Handles, Compartments, Labels, Lid and Colours fold open and closed, each echoing its current value. Handles, compartments and labels are picked on a plan view of the box.
- **Colours:** the Colours section in the sidebar sets the box colour from a row of common filament colours (or any other), and can give the lid a colour of its own. Like the label colours, they only tint the preview: STL files carry no colour.
- **Project name:** the field at the top of the panel names the project. A new project (and *New box*) gets two random words in the page's language, such as *Falcon Amber* or *Raposa Âmbar*; the dice button picks another pair. The browser tab reads *Organizer Box - <project name>*, and the name travels in shared links.
- **Share:** the share button copies a link that carries every setting of the project, its name included, in its `#p=…` suffix (or opens the share sheet on phones). Whoever opens it sees the same box, lid, labels and colours and it becomes their current project. The address bar holds the same link at all times, so copying it or sharing from the browser's menu works too.
  - **Link previews:** chat apps and social networks show the app's title, a short description and a picture of four boxes made with it. They read the page without running it, so that card is the same for every link; the project itself, with its name, opens when the link is followed. On phones the share sheet also sends *Organizer Box - <project name>* as the message's title and text. The suffix never reaches a server. Links can also be written by hand (see [Links and agents](#links-and-agents)).
- **New box:** the page button next to *Reset view* sets every setting back to the default box, under a new random name. The message that follows has an *Undo* button for five seconds, in case it was pressed by mistake.
- **Focus mode:** the expand button (or Esc to leave) slides the panel away and recentres the model.
- **Phones:** the panel becomes a bottom sheet. Drag its grabber between three heights (just the download button, half, nearly full screen), or tap it to fold and unfold. Turned on its side, a phone gets the desktop layout with a narrower side panel.
- **Narrow windows:** between 821 and 1279 px the toolbar and read-outs rearrange so nothing overlaps, and the 3D view re-frames whenever the window changes shape.
- **What does not fit:** whenever something you turned on cannot be made (a hinge, the padlock hole, a label holder, a handle, compartments) or is made smaller than asked (a holder lowered less than you typed), a warning over the model says which part, on which wall, and why, with the measurements: for example how much wall a holder has below the latch and how much it needs.
- **Messages:** confirmations such as *Link copied* fade after a few seconds, and each has a × button to close it at once.
- **Responsiveness:** big boxes with fine patterns rebuild once a slider settles, rather than on every step. Renaming the project, picking a colour or switching the view never rebuilds the model.

## License

[MIT](LICENSE) © 2026 Cesário Garcia Mil-Homens
