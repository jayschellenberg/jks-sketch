# JKS Sketch

Status: Active | Next: draw a real multi-tenant commercial job in 1.9 (units, overlap checks, levels); connect a real DISTO and measure a known length | Blocked: none | Updated: 2026-12-09

Re-enters a hand-drawn field sketch as a clean, dimensioned plan with computed
areas. One self-contained file, `sketch.html`: open it in Edge or Chrome
(double-click). No install, no server, no network. Nothing leaves the machine.

**Stand-alone.** It doesn't connect to any other software. Save or export the
sketch and file it with the job by hand, like a photo. `areas.json` is there
for anyone who wants to read the computed areas into their own spreadsheet or
report.

Licence: MIT (see `LICENSE`).

## Toolbar

One row on a laptop screen. Always visible: *File* menu (New, Open, Recover, Versions),
*Save* and the Saved / Unsaved pill beside it; the tools (Draw, Select, Label and its *Size* box, Door/Window,
Symbol, Measure, Tape); Undo, Redo, the *Edit* menu (select all, copy, paste, delete, rotate),
*Fit* and *auto*; the page and level being shown; *View* (units, dimension
format and decimals, what area labels show, the area library, levels); *Tools*
(the less used ones: the Photo tool, the DISTO laser, and the underlay image:
load, calibrate, move, opacity, rotation, remove); *Export* (SVG, PNG, JPG,
areas.json, and page setup: paper, orientation, scale, smallest text, image
dpi, area table); *Print*; Help. Right-click on the plan for a menu of what
applies to the thing under the pointer; right-drag pans.

**Where the ideas came from.** 1.9 borrows from two outside projects, built
into JKS Sketch's own model rather than copied: from the
[sketchie.json](https://github.com/AppraisalCraft/sketchie) draft spec, level
grade and floor number, the no-overlap rule (with parts lying `within` one
area), units of occupancy and area attributes; from
[Sketch Rust](https://github.com/GarmonBz/Sketch-Rust), alignment guides, the
right-click menu, the Saved pill and drop-to-open. There's no sketchie
export yet; `areas.json` already carries the fields one would need.

**Version.** The version (now 1.9, 2026-12-09) shows next to the name, in
Help, at the foot of every exported page, in saved sketches (`saved_with`)
and in `areas.json` (`generator`), so a shared copy can be told apart. It's
`APP_VERSION` near the top of the script; bump it with each release.

## Workflow

1. **Sketch box** (right panel): title (defaults to "Sketch of Subject Improvements (For
   Illustration)"), address, city, file number. There's no date field: printed
   and exported files are named with the day they're made, and `areas.json`
   records when it was generated.
   Each exported page is headed with the address and city.
   *Notes* are printed at the foot of every page, one line each. By default:
   "Note: Placement of improvements on site is not to scale." and "For
   illustration only." Edit them per sketch, or clear the box to leave them off.
2. **Optional underlay.** *Image…* loads a photo or scan of the field sketch.
   *Calibrate*: click both ends of a wall whose length you know, type that length,
   and the image is scaled to match. *Move* drags it into place; the ° box rotates it.
   The underlay is never exported.
3. **Next area**: choose building, level, category and (optionally) unit *before* drawing. The
   category sets the fill colour, the code, whether the area counts toward
   building area and its default factor. You can change all of it afterwards.
   *Sketch* (title, address, file, notes) and *Next area* fold away: click the
   heading. Folded, the heading shows the address or the building and level, and
   the browser remembers which you left folded.
4. **Draw**: click the starting corner. It snaps to an existing corner first, then
   to the grid (*Grid snap* in the View menu, 1 by default). Then type the walls into the command line and press Enter,
   or click the corners: the next wall follows the mouse (dashed, with its length), snapping to existing
   corners, and locks only when you click or press Enter. Clicking the start point closes the area. After an area
   closes, the next click on the plan starts a new one.
   **Alignment guides:** while drawing, measuring or taping, when the pointer
   comes within a few pixels of lining up (across or down) with any corner on
   the page, it takes that corner's line and a dashed cyan guide runs from the
   corner, so a corner can be put square to one on the far side of the plan.
   For an addition, start on the building, type only the new walls and finish
   with `CW` (below).
5. **Fix**: with *Select*, click an area. Its corners show handles: drag one
   to move it (Shift keeps it square), click one and press Delete to remove it,
   double-click a wall to add a corner. Double-click a dimension and type the
   new length: the wall stretches, and every corner beyond its far end moves
   with it, so square buildings stay square. Or edit the **vectors** (the walls
   as text) and press *Apply vectors*. Click a dimension once to hide it
   (shared walls); click it again to bring it back. Name, category, "counts
   toward building area" and the rest are under *Selected*.
6. **Output**: *Save* (editable), *SVG*/*PNG*/*JPG*/*Print* (the plan), *areas.json* (the
   numbers). In Edge/Chrome a save dialog opens, so pick the job's `dropzone/`
   folder directly. Save, the exports, *Open* and *Tools ▸ Load image* all
   start in the folder of the last file saved or opened, even after the
   browser is closed; if that folder is gone, the browser's own last folder.
   The pill next to *Save* reads **Unsaved** when the screen holds changes that
   aren't in the last file saved or opened, **Saved** when it doesn't (undoing
   back to the saved state counts), and **New** for an empty sketch. It's
   remembered per sketch, so a reload keeps it. **Drop** a `.sketch.json`
   anywhere on the window to open it (with unsaved changes, it asks first), or
   drop an image to load it as the underlay.

## Command language

Up is north on the page. Several commands can go on one line: `R40 D28 L40 C`.

| Type | Means |
|---|---|
| `R40` `L12.5` `U28` `D6` | wall right / left / up / down |
| `R40'6` `R40'6"` `R40-6` | 40 ft 6 in (converted when drawing in metres) |
| `R40'6-1/2"` `R40.54` | fractional inches, or decimal feet. Everything is computed in decimal feet; the plan shows `40.5'` or `40'6"` (*View* menu) |
| `R10U5` | one diagonal wall, 10 across and 5 up (bays, clipped corners) |
| `R40~5` `R40~-5` | curved wall: corner to corner 40, middle of the curve 5 out of the room (`~-5` bows in). On an open line + bows left |
| `R40~r25` `C~5` | curve by radius instead of rise; the closing wall can curve too. Half-circle bay: `R12~6` |
| `R20~a31.4` `R20~d90` | curve by arc length (measured along the curve) or arc angle. `R12~d180` is a half circle |
| `17>45` `17<30` `17>` | turn: 17 long, turning right (`>`) or left (`<`) 45° off the line of the previous wall; no angle = 90° |
| `20@135` | length 20 at 135° (0° = right, counter-clockwise) |
| `N45-30E120.5` | survey bearing N 45°30′ E, 120.5 long. Use it for lot lines |
| `40x28` `40x28c10x8` | a whole room at once, from its lower-left corner: a rectangle 40 across and 28 up, closed. `c10x8` cuts a 10 × 8 corner out of it for an L: the top right, or add `ne` `nw` `se` `sw` (`40x28c10x8sw`) |
| `mR10` | move the start point 10 right without drawing (an addition that starts partway along a wall) |
| `U=` `L=` | run up (left…) until level with the start, so the close comes out square (one dimension missing from the field sketch) |
| `U*` `R*` | run up (right…) until meeting an existing wall, or one of this area's own |
| `C`, or **A** on an empty line | close back to the start. **A** (auto-close) closes along the building's walls (`CW`) instead when a straight close would cut a diagonal across a building the shape started and ended on |
| `CW` | close along existing walls: follow the walls already drawn back to the start |
| `E` | end as an open line (fence, lot line) |
| Backspace on empty line | remove the last wall |
| Esc | cancel the area being drawn / clear selection |
| Ctrl+Z / Ctrl+Y | undo / redo |
| `100` → | number-pad drawing: click the start, type `100`, press → for its direction, then Enter: the wall is drawn with its `100'` label, the cursor moves to its end and the command line clears for the next length. Before Enter, another length and an arrow along the same line adds to the wall or takes some back: `140` → `40` ← Enter draws one 100 wall (typed, `R140 L40` does the same). An arrow with no new length turns the waiting wall; a turn onto the other axis waits for Enter (one wall per Enter). Backspace on an empty line undoes the last wall. Enter on an empty line does nothing, so a double Enter can't close the shape |
| Arrows (empty line) | nudge the selection one grid step; Shift ×10 |
| Ctrl+A / Ctrl+C / Ctrl+V | select all shown / copy / paste |
| Shift+click, drag on empty space | add to the selection / fence-select (Select tool) |
| Wheel / right-drag | zoom / pan |
| Right-click (no drag) | menu for what's under the pointer: an area (duplicate, copy, rotate, mirror, front/back, edit vectors, delete), a label, symbol or dimension, several selected items, the area being drawn (corner here, close, close along walls, end as open line, cancel), or the empty plan (start an area here, paste, select all, fit, undo) |
| *auto* next to *Fit* (on by default) | re-fit the view after each wall is drawn, so the whole drawing stays in view; untick to stay zoomed in |

**Closure check.** If every typed wall is square and the closing wall comes out
diagonal, the status bar says so. A dimension was mistyped, or misread on the
field sketch. Typing all four walls of a rectangle closes it exactly.

**Adding onto a building (a covered area, an addition).** Set *Next area*
(e.g. *Canopy / covered*), then with *Draw* click the building's corner where
the new part starts: the click snaps onto the corner and the cursor goes to the
command box. Type its walls (`12` ↓, `40` →, `12` ↑) and
press **A** to close. The wall along the building is closed for you, along the
building's own walls if the shape starts and ends on it.

**Attached areas (`CW`).** Start the addition on the building (click a corner,
or `mR10` along a wall), type its own walls until you are back on the
building, then `CW`. It follows the walls already drawn back to the start, even
round corners, along curved walls and across two buildings that touch. Where
there is a choice, it takes the route that doesn't enclose the building you're
attaching to. The traced walls are copied into the new area, so editing the
building later doesn't move the addition; their dimensions are hidden because
the building already shows them. While you type a plain `C`, the status bar
points out when `CW` would close along existing walls instead of a diagonal.

**Levels.** *Show* picks one level: the others are hidden, new areas go on that
level, and SVG, PNG and Print export just that level (the title and file name
say which, and the table gives that level's area and the building's total). To
start an upper floor from the main floor: select the main floor, Ctrl+C, show
the upper level, Ctrl+V. The copy lands in place on that level.

**Grade and floor number.** Every level is above, below or partly below grade,
with a floor number counted up from 1 above grade and down from 1 below grade
(main floor: above, 1; second floor: above, 2; basement: below, 1). *View ▸
Levels…* sets them, saved with the sketch. Until set they're guessed from the
level's name (Main, Second, Upper, Basement, Lower, Walkout, Level 3, GLA2…),
then from the categories on it; the guess shows under *Level* when an area is
selected (click it to open Levels). Levels are listed bottom to top in that
order, and `areas.json` gives each area `level_grade` and `level_floor`, plus a
`levels` list with `source` (`set` or `guessed`). These follow the
[sketchie.json](https://github.com/AppraisalCraft/sketchie) level model
(`grade`, `sequence`). A mezzanine is its own level, above grade, on the
floor number it stands on.

**Units (suites, dwelling units).** *Unit* (under *Next area* and *Selected*)
puts an area in a unit of occupancy: `Suite 101`, `Unit 2B`, `Main dwelling`.
A unit can take areas on several levels and buildings. Each unit is totalled
from its areas that are in the totals: the summary under the calculations
gives its building-area figure (and, where some of its areas don't count
toward building area, its whole counted area as well). `areas.json` gives each
area its `unit` and adds `units`: area, building area, by level, buildings and
area ids. On printed pages and image exports, the area table gives each area's
unit after its building and level (rows sorted by unit within a level), then
a bold **unit total** for every unit drawn on the page, from all its areas on
every level and page; with one level shown, also that unit's area on the
level. Where some of a unit's areas don't count toward building area, the
total is its building area and an **all counted areas** row follows. The
totals strip (the default under the plan) lists each unit's building area. Leave *Unit* blank for areas that belong to no unit (common areas
can be their own unit, e.g. `Common`). Use it to reconcile the sketch against
a rent roll or unit mix.

**Attributes.** Under *Selected*, *+ Attribute* adds a name and value to an
area (Construction: steel frame; Condition: average; Sprinklered: yes). The
names offer common ones but take anything. They're notes for the workfile:
shown in the area's calculations and carried into `areas.json` as
`attributes`, never drawn on the plan. They copy with the area.

**Checks: no overlaps.** On the same page, building and level, areas that
count must not overlap: a floor's area is the sum of its parts, and an overlap
would be counted twice. A room drawn inside another area is *Display only* (or
*Shown on its own*) and a stairwell or atrium is *Negative*; each must lie
wholly inside one counted area, its parent (`within` in `areas.json`, by `id`).
A mezzanine or a floor above goes on its own level, not on top of the floor
below. Anything that breaks these, and any level whose grade can't be guessed,
is listed under **Checks** below the area calculations (click one to select
the areas), and `areas.json` carries the list as `checks`. Saving areas.json
with checks open says so in the status bar. Overlaps are found by sampling,
so the sizes given are approximate (to about 1%). Site areas and site
improvements (paving, landscaping) aren't checked.

**Area library.** *View ▸ Area library…* edits the categories: code (GLA1, GAR…), label,
counts toward building area, default factor, fill. Changes belong to this
sketch and are saved with it; *Save as my default* makes new sketches start
with the same list. *View ▸ Area labels show* chooses what each area's label
shows: code, name, size. *Interior / fence line* is for lines that are drawn
but never measured; an open line (`E`) becomes one unless it's a lot line.

**Area labels and callouts.** Each area's label is its name (always bold),
its size, its type if unheated or covered, and "Built 1985 | Ceiling 12' / 16'" on
one line. A label keeps clear of the dimensions written inside the area's
walls. When it's too wide, it first tries its long lines broken in two (the
name, as "755 Henry" / "Ave", then the Built | Ceiling line). When it still
doesn't fit inside the area at that text size (a small area, or the plan
scaled down to fit the page), it's drawn as a **callout**: a box outside the area with a leader line to a dot in it.
Each callout takes the first direction (its own, then the other compass
points) that keeps it on the page and clear of the plan and other callouts;
on a page export the plan is made as large as it can be with every callout
still on the page. Drag a callout to move it. On screen a callout never
covers the plan or another callout: one dragged there (to place it on the
printed page) is set clear of the plan while you work, and printed pages
keep the drag. *Fit* leaves room for every callout.

**Dimensions.** Decimal places are set next to the format (0 to 0.000).
*Dims side* under *Selected* puts an area's dimensions inside or outside its
walls (for every selected area). With
*Select*, clicking a dimension hides it from the plan; on screen it stays faint
and struck through so it can be clicked back.

**Chained dimensions.** With *Select*, Shift+click a wall's dimension: that
line of walls gets one dimension line outside it, with a tick at every corner,
each span's length, and the overall length on a second line. The run takes in
the walls of adjoining areas on the same line (same page and level), and is
worked out again whenever a wall changes, so it follows edits. The walls'
own dimensions along the run are left off. Click a chained dimension to remove
it. It prints and exports like any dimension; curved walls can't be chained.

**Rotate and copy.** `[` and `]` turn the selection 15° counter-clockwise /
clockwise; with Shift, 5°. The same steps are buttons at the top of *Selected*,
and *Edit ▸ Rotate…* takes any angle. With nothing selected they turn the whole
page, with its underlay and its north arrow. A selected label turns its text;
a whole-page turn keeps labels level. Shift+click and fence-select
pick several items; drag, arrows, Delete, Ctrl+C and Rotate act on them all.

**Doors and windows.** Choose a kind (door, double door, window, truck dock
door, grade-level overhead door, plain opening), width and optional height
under *Doors, windows, symbols*, then with the *Door/Window* tool click a wall:
the opening is centred where you click, snapped to the grid. Select the area to
edit each opening: kind, wall (numbered as in the vectors), centre distance
from the wall's first corner, width, height, swing *out* instead of into the
room, and ⇄ to hinge at the other jamb. Openings belong to their area: they
move, rotate, mirror and copy with it, and never change an area. Curved walls
take no openings.

**Dock and grade doors.** A truck dock door (default 9'×10') draws with dock
bumpers; a grade-level overhead door defaults to 12'×14'. Both carry a size tag
outside the wall (`DK 9'×10'`, `GR 12'×14'`) and are counted per building in
the calculations footer, the printed table (`2 × 9'×10'`) and `areas.json`
(`dock_doors` and `grade_level_doors`: count and sizes). Overhead doors from
older sketches are grade-level doors.

**Year built and ceiling height.** Select an area (a section) to note its year
built and its ceiling height. The ceiling height is free text, written as typed
(`16' clear`, `14-18'`). They show on the plan on one line under the area's name
and size, set off by a little space ("Built 1985 | Ceiling 16' clear"); untick
*View ▸ details* to hide them. They also show in the area calculations, in a
*Built / ceiling* column of the printed table (only when some section has them),
and in `areas.json` (`year_built`, `ceiling`). Sketches from before 1.6 that hold
numeric heights still show them; editing the box turns them into text.

**Draw order.** Areas drawn later sit on top of earlier ones. To put one over
another, select it and press *Bring to front* under Selected; *Send to back*
puts it underneath. Several selected areas move together. A site is always
drawn under everything. Undo reverses it.

**Perimeters.** The *Areas* summary has a *Perim* column: each area's own
perimeter, and on each "Combine as" total and each building level the
*outside* perimeter, where a wall shared by two of its areas doesn't count.
`areas.json` gives `combined[].outer_perimeter` and per building
`outer_perimeter_by_level`.

**Symbols.** The *Doors, windows, symbols* section of the panel starts folded;
the Door/Window and Symbol tools open it. Click a symbol in the palette (stairs, toilet, sink, tub, shower,
range, refrigerator, washer/dryer, water heater, furnace, electrical panel,
fireplace, column, car, dock leveller, ramp, tree, arrow, north arrow), then click the plan
to place it; keep clicking for more. Symbols are drawn at real size, so they
scale with the plan, except the *North arrow*, which stays a fixed size and,
placed on a page (turned to true north if the plan isn't), replaces that
page's corner north arrow. Select one to rotate it (⟲ ⟳ 90°, or any angle) or resize
it. They copy, rotate with the sketch and sit on the level being shown, like
labels.

**Labels (free text).** The *Label* tool places text anywhere: type it in
the box that appears beside the *Label* button (it offers common room names
and the ones you've used) and each click places it, or leave that empty and type when asked.
Double-click a label to change its text. Its text size: select it and the
*Size* box beside the *Label* button lights up; pick a size there. With several
labels selected it sets them all. With the Label tool on, the box sets the size
of the labels still to place too. Under *Selected* set its size, bold and angle
(or turn it with `[` `]`).

**North.** The page's north arrow (top right, on screen and on every page)
points where *View ▸ North points* says, in degrees counter-clockwise from up,
and turns with the drawing when you rotate the whole page. A *North arrow*
symbol placed on a page replaces it there and turns like any symbol. With
*Select*, click the corner arrow to place it on the plan, then drag it where it
belongs and turn it like any symbol; delete it and the corner arrow returns.

**Moving doors, windows and symbols.** With *Select*, drag a door or window:
it slides along its wall, or onto another wall, centre snapped to the grid.
Drag a symbol anywhere. The *Door/Window* and *Symbol* tools do the same when
you click on one that's already placed (clicking elsewhere places a new one).

## Files it writes

| File | What it is |
|---|---|
| `Sketch.sketch.json` (`Sketch-<file no.>…` with a file number, e.g. `Sketch-26109175-20261027.pdf`) | the editable drawing (with underlay). Reopen with *Open* |
| `Sketch-20261029.svg` / `.png` / `.pdf` (Print → Save as PDF), dated the day it's made | the plan: title block, north arrow, dimensions, labels, optional area table |
| `Sketch areas.json` | every closed area: id, name, building, level (with grade and floor number), unit, category, counts-toward-building-area, area in **both** sq ft and m², perimeter, attributes, and the area it lies `within`; per-building totals by level and category; per-unit totals; the levels; site area; open checks |

**Separate or combined.** Each area reports its own size. Give adjoining areas
the same *Combine as* name (e.g. `GLA`) and the plan adds one combined total,
on the label of its largest part, drawn as one shape: walls between the parts
(same building and level) are light and dashed, with no dimensions. On screen
each part keeps its own size on its label. Printed pages show only the
combined total (the parts are named, with no size, and get no table row of
their own) unless *Area labels show → sizes of combined parts when printing*
is ticked. With *perimeter and shared walls* ticked, the
combined label and its table row also give the combination's outside perimeter;
on screen only (never printed) the label also splits it into *exterior* walls
(the outside of the building) and *interior* walls (along other areas), and
the calculations entry and `areas.json` (`exterior_perimeter`,
`interior_perimeter`) carry the same split.
In the calculations panel each combination has its own entry ("Office :
15,864.76 combined · perim 1,119.00") that expands to each part's size,
perimeter, shared and outside walls. The table and `areas.json` (`combined`)
still carry each part as well. Leave it blank to keep an area separate.

**Area calculations** (right panel). A tree of
building → category → area. Each area opens to base area, factor, net area and
perimeter. *Expand all* opens everything; *Collapse all* keeps each area's net
figure and folds the detail. Underneath: defined areas, building area per
building, combined totals, site area.

**Area breakdown.** Open an area in the calculations and its working is
listed under *Base area*: the shape cut into rectangles (`40.00 × 28.00`),
trapezoids, triangles and parallelograms, plus one circular segment for each
curved wall (`less …` when it bows into the room). The cut that gives the
fewest pieces is used, along the building's own walls even when it's drawn at
an angle, and the pieces add up to the base area. *Export ▸ Copy area
breakdown (text)* copies every area's working, with its factor, to paste into
the workfile. `areas.json` gives each area's `breakdown` (shape, dimensions,
area; a deduction is negative). An area whose walls cross is reported by
coordinates, without pieces.

**Factor and negative.** New areas take their category's default factor from
the library. Select an area to set its own *Factor* (net = base × factor,
e.g. 0.5 for a basement counted at half) or tick *Negative* to deduct it (a
stairwell or atrium drawn inside a floor). Every total, the plan label and the
table use the net. A factored area's table row shows the working, e.g.
`Basement (1,120 sf × 0.5)`. Defaults are 1.00 and positive, so older sketches
come out unchanged.

**Shared walls.** Each area's perimeter is split into *shared* (lying along a
wall of another counted area on the same floor of the same building) and
*outside* (the rest), for costing areas of different finish where they meet.
The selected area shows both under *Size* and in the calculations, and hovering
an area's perimeter in the table shows them. Tick *Area labels show →
perimeter and shared walls* to print "Perim 345' · shared 219'" on each label (on screen it adds "· ext 126'", the outside walls)
and in the exported table. Walls must line up exactly to count as shared, and
display-only areas, site areas and curved walls never share. areas.json carries
`shared_perimeter` and `outside_perimeter` for every area.

**Totals: in, on its own, or display only.** Select an area and set *Totals*.
*In totals* (the default) counts as usual. *Shown on its own* keeps the area's
size on the plan and in the table but leaves it out of every total (building
area, category subtotals, footprint, "Combine as" totals and outside
perimeters); it is listed on its own line under the totals instead. *Display
only* draws and names the area with no size, and counts nowhere: use it for a
room drawn inside another area so it isn't counted twice. The table's ✓ column
shows `own` or `disp` for these; `areas.json` gives each area's `totals`
(`counted`, `shown_on_its_own`, `display_only`) and lists the separate ones
under `shown_on_their_own`. A negative area now also takes its ground back out
of the building footprint.

`areas.json` has `"format": "jks-sketch-areas", "version": 1`. Each area carries
`base_area`, `factor`, `negative` and `area`, which is the net. 1.9 only added
fields, so readers of older files keep working: per area `id`, `level_grade`,
`level_floor`, `unit`, `attributes` and `within` (the `id` of the counted area
a display-only, shown-on-its-own or negative area lies inside); at the top
`levels` (name, grade, floor, `source`: `set` or `guessed`), `units` (area,
building area, by level, buildings, area ids) and `checks` (the open Checks,
as text). Building area is
the sum of the areas ticked "counts toward building area". Defaults: main/upper
floor, office, retail, warehouse, residential unit and common area are ticked.
Basement, garage, deck, mezzanine, canopy and other are not. Site areas never
count. The appraiser decides, per area.

The browser also autosaves the last sketch locally. That is a convenience, not a
record: *Save* is the record.

**Site improvements and coverage.** Paving, gravel and landscaping go in the
*Asphalt paving*, *Concrete paving*, *Gravel* and *Landscaped* categories
(added to older sketches' libraries automatically). They're totalled on their
own and never count as building area. *Site coverage* = building footprint ÷
site area, shown with the totals, in the printed table and in `areas.json`
(`building_footprint`, `site_coverage_pct`, `site_improvements`). Each area's
*Footprint* box says whether the ground it covers counts; it follows the
category (on for main floors, garages, warehouses, offices…; off for upper
floors, basements, mezzanines, decks, canopies) and can be changed per area.

**Measure.** The *Measure* tool draws a free dimension line between two
clicked points (snapping to corners; Shift keeps it square) for setbacks,
spacing between buildings or apron depth. Label it (e.g. *Setback*) under
*Selected*; *Flip text* puts the text on the other side. Listed in
`areas.json` as `measurements`.

**Tape.** The *Tape* tool checks distances without drawing anything: click a
run of points and it shows each leg and the running total (corners snap, Shift
keeps a leg square, Backspace takes a point back). Enter or a double-click
ends the run; clicking the start again closes it and reads the area and the
distance around. Ctrl+C copies the result as text
(`Measured 40' + 28' + 40' + 28' = 136' around, area 1,120 sf`); Esc clears
it. A tape run is never saved, printed or exported.

**Photo markers.** The *Photo* tool (*Tools ▸ Photo*): click where a photo was taken and drag
the way the camera faced. Markers number themselves 1, 2, 3… (change a number
under *Selected*), print at the minimum text size, and are listed with their
compass facing in `areas.json` as `photos`.

**New job.** *File ▸ New* starts clean: an empty sketch and every setting
back to its starting value (Next area: Building 1 / Main / Main floor /
heated; doors and windows; view and units; underlay; export: Letter,
portrait, fit, 10 pt, 300 dpi, Totals). Kept: your saved area-library
default, auto-fit, and anything copied, so it can be pasted into the new job.

**Typing.** After clicking the start corner, just type: the click never takes
the cursor out of the command box, and with Draw on, typing anywhere goes to
it. A length waiting for its arrow shows on the plan beside the corner
(`50  → ← ↑ ↓`).

**Versions.** Every *Save* keeps the sketch as it was at that moment inside the
saved file (`versions` in the `.sketch.json`, oldest first; each holds the
time, the app version, the number of areas, the building area and the whole
drawing). *File ▸ Versions…* lists them newest first; *Open* puts one on
screen, and Undo brings back what was there. Nothing is ever removed: save
again and the reopened version becomes the newest. A Save with no change since
the last one adds nothing, and a cancelled Save isn't kept. The underlay image
isn't versioned (the file holds it once), and the file keeps the last 100
versions. Saving over the same file each time is what builds the history; the
browser also remembers it for the sketches in the Recover list, so a reload
before the next Save doesn't lose it. A sketch saved before 1.4 starts its
history at its next Save.

**Recover.** Besides the current sketch, the browser keeps the last dozen
sketches you worked on. *File ▸ Recover…* lists them (file, site, areas, last change)
and reopens one. It's a safety net for a sketch replaced before it was saved;
*Save* is the record.

**Pages.** *Page* in the toolbar picks the page; its *⋯* menu adds a page (site
plan, each building, each floor), renames one, or deletes one (Undo brings it
back). Each page is its
own drawing; totals, the area calculations and `areas.json` cover every page,
and on a page's table the totals say "(all pages)". Each sheet is headed with
the title and page name, the address and city, and "Page 2 of 3". Copy on
one page and paste on another to start from the same outline, in place.

**Heated, unheated and covered.** Set *Type* (under *Next area* before
drawing, or under *Selected*) to *Heated* (the default), *Unheated* or
*Covered*. Unheated and covered sections are hatched on the plan (single hatch
unheated, cross-hatch covered), always labelled with their type, and totalled
apart from the main building area, which then reads "building area (heated)".
`areas.json` gives each area's `type` (`heated`, `unheated`, `covered`) and per
building `unheated_area`, `covered_area` and
`total_including_unheated_and_covered`; `building_area` is the heated GBA.
Older sketches with semi-cold or cold storage open with those sections as
unheated.

**Pages out: fit, text size, PDF, JPG.** Every export is a real page: the
chosen *paper* and orientation less a 0.4" margin, or *Report figure*
(7.5 × 10", no margin): a letter page with 0.5" margins all round.
*Print* sends Report figure as letter paper with 0.5" margins, so a printer
driver such as CutePDF Writer prints it at full size; Chrome's *Save as PDF*
gives the same page.

- *Scale* blank: the plan, title block and table are fitted to the page in
  both directions, so a sheet is always one page. A scale (`1" = 10'`, or
  `1:100` in metres) draws at that size and warns when it won't fit.
- Nothing on a finished page is smaller than **10 pt**: *Smallest text* starts
  at 10 and can only be raised; dimensions, labels, door tags, the table and
  the title all scale up from it. On screen the sketch text uses the same
  proportions (nothing under 12 px).
- Pages default to **portrait**. On a narrow page the title shrinks to fit
  beside the file / page lines (or those go under it), and the area table
  sizes its columns to the page: if they still don't fit, the Built / ceiling
  / type details go on a line under each area, then a Building / level
  column that's the same on every row moves into the Area heading.
  A dimension too long for its wall at that size is shortened (a curve drops
  its rise) or left off, and the status bar says how many. Letters inside a
  symbol (REF, W, D) that would print smaller are left off.
- *PNG* and *JPG* are the page at the chosen *dpi* (300 by default). Placed at
  their true page size, their text is at least the minimum.
- *Under the plan* (Export menu) chooses what's printed below the drawing.
  **Totals** (the default) is a short strip of the core figures, wrapping only
  when needed: GBA (heated when unheated or covered space is split out), the
  unheated and covered areas, areas left out of building area (a basement or
  mezzanine) with their own sizes, combined totals that differ from GBA, the
  level shown, site area, site improvements, and footprint and site coverage
  when there's a site area, then the dock and grade
  doors by size (e.g. `Doors: 1 DK 9'×10', 1 GR 12'×14'`). With several
  buildings each is named with the area that makes its GBA, then a Total
  GBA: name the buildings *Building 1*, *Building 2* and the areas by address
  to get `Building 1: 755 Henry Ave 5,805 sf | … | Total GBA 17,945 sf`. A
  building with nothing counted in its building area gets no GBA line. The per-area
  details are already on the plan. **Full area table** prints the table
  instead; **Nothing** leaves the space to the plan. The page notes run
  together as one paragraph.
- *Print* (and Save as PDF) makes one sheet per page. SVG, PNG and JPG are of
  the page being shown.
- *Export ▸ Copy page to clipboard* (Ctrl+Shift+C) copies the page as a
  picture to paste into Word, Outlook or an email. Word shrinks a pasted
  picture to fit. *Report figure* is 7.5" wide, so in a report with 1" margins
  Word shrinks it to 6.5" (its text to about 87%).

## Limits, on purpose

- Curves are circular arcs only.
- Areas are independent shapes: `CW` copies the walls it traces, it doesn't
  link them, and stretching or moving one area's corner doesn't move an
  attached area's.
- Site coverage adds footprints; two footprint areas drawn on top of each
  other on the same ground count twice.
- Checks warn; they never stop a save or export. Overlaps are found by
  sampling a grid, so the sizes they give are approximate (about 1%).
- Levels are set by name for the whole sketch: "Main" has the same grade and
  floor number in every building.
- Units and levels are matched by name as typed: `Suite 101` and `Ste 101`
  are two units. The *Unit* box offers the names already used.
- A unit's total counts only its areas that are in the totals; its main
  figure is the part that counts toward building area.

## DISTO laser input

*Tools ▸ Connect DISTO…* links a Leica DISTO over Web Bluetooth (Edge or
Chrome, Bluetooth on, the DISTO awake with its own Bluetooth on). The browser
lists the DISTO; pick it. No Windows pairing is needed, and the choice is asked
again each time the page is opened.

- With *Draw* on and a start corner clicked, each measurement taken with the
  DISTO's own button lands in the command line as the next wall's length. Press
  an arrow for its direction and Enter to draw it, exactly as with a typed length. A new reading
  replaces one still waiting for its arrow; after a direction letter typed
  first (`R`), it completes it (`R12.5`).
- *A reading ▸ draws the wall straight on*: each measurement is drawn at once
  along the line of the wall before. The first wall still needs its arrow.
  Backspace takes a wall back.
- *Round to* rounds each reading (0.01, 0.1, 0.5 or 1) in the drawing's units.
  The DISTO always sends metres, whatever its screen shows; the reading is
  converted to feet when the drawing is in feet.
- A reading is shown in the status bar and not used when Draw isn't on, no
  start corner is set, Help or a dialog is open, or a panel field is being
  edited.
- The *Tools* menu's name turns green while connected. If the DISTO sleeps or
  goes out of range the status bar says so; connect again from the menu.

The app only listens to the DISTO's distance value and never writes to the
instrument. The protocol (Leica service `3ab10100-…`, distance characteristic
`3ab10101-…`, a little-endian 32-bit float in metres) is the one measured on an
E7500i / D510. **Not yet tried on a real DISTO from this app**: the reading
handling is tested with simulated measurements only.
