# Sketch2Spec

**Sketch2Spec** turns a quick sketch of windows and doors into a structured **technical specification / RFQ brief**: drawings, a segment table and a black-and-white PDF. Systems, glass, hardware and finishes are editable lists (aluminium, PVC and timber), so it is not tied to one manufacturer. The starter lists use terminology and example systems from aluminium window and door practice; check and edit them for your market.

**No prices.** Pricing is deliberately out of scope at this stage.

- Everything is in one file: `index.html` (HTML + CSS + JavaScript, no build step). jsPDF is bundled in `vendor/`, so it also works offline.
- All UI text and PDF output are in English.
- Runs in any modern browser, desktop or phone.
- The only external dependency is [jsPDF 2.5.1](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js) (loaded from cdnjs) for the PDF export.

---

## Concepts

| Term | Meaning |
|---|---|
| **Project** | Client, site, date, requirements, plus defaults: system, interior/exterior finish, glass, drainage, gasket. |
| **Position** | One item in the quote (`POS-01`, `POS-02`, …): an outer frame `W × H`, a quantity, and the structure inside it. |
| **Segment** | A rectangular cell inside a position (`S1`, `S2`, …). Each segment has a type (window, door, sliding, …). |
| **Bar** | A mullion or transom between two segments. |
| **Infill** | What fills a segment's glass area: glass or a solid panel, optionally divided by muntin bars. A glass cell can have its own glass type from the library (for example a cathedral / ornamental unit); otherwise it uses the segment's or the project's glass. |
| **Add-on profile** | A profile attached to an outer edge: extension, corner profile, ventilation (INV), roller shutter box with guides, sill. |

A position starts as a **blank slate**. You draw (or type) the frame, then divide it into segments and set each one.

---

## Using the app

### 1. Set up the project
Open the **Project** tab: reference, client, site, date, default system, finishes, default glass, drainage, gasket and additional requirements. Segments inherit these; a position can override the system, and a segment can override the glass.

### 2. Create a position
Tap **+ Add**. The canvas shows a grid (3000 × 2400 mm, 500 mm squares). Either:

- **Sketch the frame** with the ✏️ Sketch tool: a closed rectangle, triangle, arch or circle/ellipse. Size is read from your drawing and rounded to 50 mm.
- **Type it:** enter W and H in the **Position** tab (shape, arch rise and slope drop are also there).

Exact dimensions are always typed; sketching gives a starting size.

### 3. Divide and set up segments
A new frame is a single standard tilt-and-turn window. Then:

- **Select mode (✋):** tap a segment or a bar.
  - Segment: pick the type, hinge side, leaves, direction, opening, lock, handle, threshold, glass override, other hardware. Split it equally or at a size.
  - Bar: type the size of the first part, or remove the bar (merges the neighbours).
- **Quick split:** the **┃ Split** and **━ Split** buttons halve the selected segment.
- **Infill (tap inside a selected segment again):** tap a glass cell to switch it between glass and solid panel, pick a glass type for that cell, or divide it with a muntin bar or a plain divider. Glass types whose name contains "cathedral", "ornament", "satin" or "frost" are drawn with a textured pattern.

The last part of a split takes the remainder when `W` or `H` changes. The chains along the drawing show bar-axis spacing; the segment table shows clear sizes.

### 3a. Moving around and the menu
- **Zoom and pan:** pinch (or mouse wheel) to zoom, drag to pan, **⤢** to fit; **＋ －** buttons are on the canvas. In Sketch mode one finger draws and two fingers pan/zoom. Overlays and sketch recognition work at any zoom level.
- **Undo / Redo** are floating buttons on the canvas (Ctrl+Z / Ctrl+Y; *Esc* closes dialogs or deselects).
- **☰ Menu** (top right) holds the rarely used screens: *Project settings*, *Library & templates*, *Save project to file*, *Open project from file* and *Help*. The bottom sheet now has only Selection, Position, Add-ons and Summary.
- **One select mode:** there are no separate Structure / Infill modes any more. Tap a segment to select it; tap inside the selected segment again to select its glass (infill cell).

### 3c. Precision tools
- **Drawing area** with a dark background, thin light lines, a **crosshair** that follows the mouse, and a **status bar** under the drawing with live `X / Y` coordinates (mm from the frame's top-left corner), the zoom level and three toggles:
  - **GRID** - a grid in the drawing (spacing adapts to the zoom).
  - **SNAP** - bars you drag snap to 10 mm steps and to the axes of other bars or the middle of their cell (snap off = 1 mm).
  - **ORTHO** - the *Cut* tool's line is locked to 0° / 45° / 90°.
- **Grips:** select a bar and drag the blue square on it. The dimension chains update live; every other bar keeps its position. One drag is one undo step.
- **Arrow keys** nudge the selected bar by 10 mm (Shift = 1 mm).
- The PDF is unchanged (black and white, no grid, no grips).

### 3d. Markup: labels and custom elements
Switch to **🖍 Markup** to annotate the drawing. Everything stays on the position (saved, undoable, included in templates and the PDF).

| Tool | How |
|---|---|
| **T Text** | tap where the label goes, type, press Enter |
| **↗ Note** | drag from the thing you point at to where the text should go, then type (arrow + label) |
| **╱ Line**, **➜ Arrow** | drag (ORTHO locks the angle to 0° / 45° / 90°) |
| **▭ Box**, **◯ Circle** | drag diagonally |
| **✎ Pen** | draw freely |

A second row sets the colour (five presets), dashed lines and the text size for new items. Positions are snapped to 10 mm when SNAP is on.

To change something, go back to **✋ Select** and tap it (tap the outline of a box or circle). Then:
- drag it to move; drag the blue squares to resize (lines, arrows, notes, boxes, circles);
- use the small toolbar or the Selection tab: edit the text, change colour, dashed, text size, or delete (Delete key on a keyboard).

Markup is anchored in millimetres on the drawing, so it zooms with it, but it does not follow the structure if you resize a position. In the black-and-white PDF it prints in black.

### 3b. Fast editing on the drawing
- **Type sizes directly:** in Select mode, tap any number on the dimension lines (a segment size on the chain, or the overall `W` / `H`), type the new value and press Enter. Only that boundary moves: editing a part moves the bar on its right (the last part moves the bar on its left), every other bar keeps its position, and bars that line up on the same axis move together. Each part needs at least 100 mm; otherwise a message explains why nothing changed.
- **Quick toolbar:** selecting a segment shows a small toolbar next to it with the type (T&T, Turn, Fixed, Door, Slide, L&S, Fold), a hinge-side flip, Copy / Paste and the two split buttons. Selecting a bar offers *Remove bar*; a selected glass cell offers Glass / Panel. Most changes no longer need the bottom sheet, and selecting no longer forces it open.

### 4. Two drawing modes
Switch to **✏️ Sketch**. A second row chooses the mode:

- **Freehand** - draw naturally and let the program recognise it (table below).
- **Shapes** - precise geometric tools:
  - **▭ Rectangle** / **◯ Circle**: press and drag diagonally (a dashed preview follows your finger). On a blank position this creates the frame; a near-square circle drag gives a circle, otherwise an ellipse.
  - **⌒ Arc**: draw an arc across the top of a rectangular structure. You then choose **True arch** (the profile itself is curved; if the arc rises above the structure, the height grows by that amount) or **Imitation arch** (the frame stays rectangular and a hatched overlay panel fills the top corners).
  - **✂ Cut**: drag a line across a rectangular structure (shown as a dashed red line). The smaller part is trimmed away and the profiles meet at the cut angle. Lines within 2° of a multiple of 5° snap to it, and the resulting corner angles are shown. Cut positions are rounded to 5 mm.

Notes on cuts and arches: a single segment inside a cut or arched outline becomes *Fixed* automatically; sashes in cut corners are flagged in the warnings. If a cut removes the left or top side, the segment structure is reset (the origin moves), and you split again. A cut polygon scales proportionally when you change W or H, and *Back to rectangle* (Position tab) undoes it. Imitation arches can be removed in the Position tab and appear in the add-ons list and PDF.

#### Freehand recognition
Switch to **✏️ Sketch** and draw inside the frame. The program recognises:

| You draw | Result |
|---|---|
| Line across the whole segment (vertical / horizontal) | Split at that position (snapped to 10 mm) |
| Diagonal corner to corner | Fixed |
| Shorter horizontal line | Sliding door (direction from your stroke) |
| Zigzag | Folding door (leaves from the zigzag count) |
| Closed rectangle filling the segment | Door |
| Triangle / V pointing left or right | Turn only, hinged on the side it points to |
| Triangle pointing up | Tilt & turn |
| Tap | Select segment or bar |

The result is applied straight away and a message says what was recognised, with **Undo** and **Not this?**. *Not this?* undoes the change and offers a short list of what you may have meant (split, fixed, sliding, folding, door, turn left/right, tilt & turn). If a stroke is not recognised at all, the same list is offered instead of doing nothing. Recognition is heuristic; always check the message. Infill divisions are not sketched (use Infill mode).

Symbols on the drawing follow the usual conventions: turn lines meet at the hinge side, tilt lines meet at the top, arrows for sliding and folding, a zigzag plan for folding doors.

### 4b. Copy settings between segments
Select a segment and use **Copy settings** (type, hinges, hinge type, leaves, direction, opening, lock, handle, threshold, glass, other hardware). Then **Paste** onto another segment, or **Paste to all** to apply them to every segment of the same type in the current position. The clipboard also works across positions. Infill and sizes are not copied.

### 5. Add-ons
In the **Add-ons** tab: extension profile, corner profile 90° / 135°, ventilation (INV), roller shutter box + guides, sill. Each has a size in mm; extension and corner profiles take an edge. INV and roller shutter sit on top, sills at the bottom.

### 6. Library
The **Library** tab holds editable lists, saved in your browser:

- glass, locks, handles, hinges, thresholds, other hardware
- finishes (name + colour)
- systems (name, short label, material: Aluminium / PVC / Timber / Timber-aluminium)

Tap an item to delete it, or type a new one and press **Add**. **Position templates** live here too: in the Position tab, *Save as template* stores the current position (structure, size, shape, add-ons); *Use* in the Library tab (or the **☰ Templates** button next to the position strip) creates a new position from it. Templates travel with the JSON export. Deleting an item does not break positions that already use it. The preset systems are starting points; check and edit them for your market.

### 7. Export
- **PDF (black and white, economical):** no colour or filled areas, drawings as line art with light grey only to tell parts apart, and positions flow one after another instead of one per page. Content: project, systems, finishes, glass, counts, total surface and perimeter, requirements, a position summary, then per position the drawing, a segment table (clear sizes, glass/infill, hardware), add-ons and warnings. Blank positions are skipped.
- **Project file (JSON):** on the **Project** tab, *Save project to file* and *Open project from file*. The file holds all positions, project settings, templates and your custom library items (library items are merged on import, never overwriting your own). Opening a file replaces the current project; Undo brings it back. The current project is also autosaved in the browser.

### Warnings
The summary flags a door that does not reach the bottom edge, segments too narrow for their type, and very low segments.

---

## Labelling

Positions are labelled like the reference offers:

`Pos. R01 SL38 HI - Windows and shopfronts (B=1 350, H=2 650)`

The category follows the segments: *Inward/Outward opening doors*, *Folding doors inward opening*, *Lift and slide doors, 1-rail*, *Sliding doors*, otherwise *Windows and shopfronts*. Glass strings use the offer notation, e.g. `4/16ArWE/4/16ArWE/33.2;U=0,6`.

---

## Mobile layout

The page itself does not scroll. Positions sit in a strip on top, the drawing fills the screen, a status line shows what is selected, and a tab sheet (Selection, Position, Add-ons, Project, Summary, Library) sits below. Sketch mode collapses the sheet to give the canvas more room; tapping the active tab collapses or expands it. Inputs and buttons are enlarged on touch screens.

---

## Data and persistence

| What | Where |
|---|---|
| Current quote | `localStorage` key `rey_spec_v2` (autosave) |
| Library (lists, finishes, systems) | `localStorage` key `rey_cat_v1` |
| Position templates | inside the library key above |
| Backup / sharing | JSON export and import (includes library and templates) |

A position is `{ name, qty, W, H, shape, sys, notes, add[], root }`, where `root` is a tree: a **segment** is a leaf (`type`, hinge, leaves, hardware, glass override, infill tree); a **split** is `{ dir: 'v' | 'h', pos, a, b }`, where `pos` is the size of the first part in mm. Infill uses the same structure with leaf kinds `glass | panel | cath`. Quotes saved by the very first version (`rey_spec_v1`) are not compatible and are not loaded.

---

## Hosting on GitHub Pages

The app is static, so any static host works.

1. Create a repository and upload the contents of this folder (`index.html`, `vendor/`, `.nojekyll`, `README.md`).
2. In the repository open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, and save.
3. After a minute the app is live at `https://<user>.github.io/<repository>/`.

Notes:

- Data is stored in each visitor's browser (`localStorage`), per address. A new address (for example a custom domain) starts empty; use JSON export/import to move quotes.
- PDF and JSON files are saved with a normal browser download. (When the same file runs inside a sandboxed viewer that offers a save prompt, it uses that instead.)
- `vendor/jspdf.umd.min.js` is jsPDF 2.5.1 (MIT licence, see `vendor/jspdf-LICENSE.txt`). To use a CDN instead, replace the script tag in `index.html` with `https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js`.
- Storage keys keep their historical names (`rey_spec_v2`, `rey_cat_v1`) so quotes saved by earlier versions remain available.

---

## Known limitations

- Sketch recognition is heuristic; very small or shaky strokes can be misread.
- Bars are straight and axis-aligned; no curved or diagonal mullions, no pinwheel layouts.
- Clear sizes are rectangle sizes between bars; they are not glass sizes.
- System material is a label only: it does not change frame widths or the drawing style yet.
- The preset systems and the default hardware/finish lists are examples, not verified catalogue data.
- Fire rating, security class and acoustic values are not modelled as separate fields; use the library's "other hardware" or position notes.

---

## Ideas for later

- Per-system frame widths and bar widths.
- Drag-to-resize bars.
- Radial / curved bars for arches and circles.
- Glass sizes per segment in the table.
- Pricing, once the specification side is stable.
