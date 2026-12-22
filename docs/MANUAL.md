# SINDEN Nesting Optimizer — User Manual

> Complete guide for free-shape DXF nesting on laser and plasma cutting sheets

SINDEN Nesting Optimizer is a desktop application for nesting free-shape DXF parts onto metal sheets for CNC laser or plasma cutting. It runs 100% offline, with no login or telemetry, and produces ready-to-cut DXF files, PDF shop reports, part lists with thumbnails, PNG/SVG images, and QR labels.

## Table of contents

1. [Getting started and workspace layout](#getting-started)
2. [Importing and managing DXF parts](#dxf-parts)
3. [Sheets, units, and fractional inches](#sheets-units)
4. [Nesting options panel (left column)](#nesting-options)
5. [Settings window — General and Performance tabs](#settings-general)
6. [Settings window — Optimization tab (rules & stock)](#settings-optimization)
7. [Micro-joints and automatic common-line cutting](#microjoints-common-line)
8. [Interactive diagram, sheet locks, and results summary](#diagram-summary)
9. [Exporting DXF, PDF reports, images, and QR labels](#export-labels)
10. [Projects, top bar, diagnostics, About, updates, and support](#projects-settings)
11. [Keyboard shortcuts and troubleshooting](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Getting started and workspace layout

Understand the three-column workspace, top bar controls, and the end-to-end nesting workflow.

### Three-column workspace

The main window is organized into three resizable columns. You can collapse either side panel at any time to give maximum space to the sheet diagram.

Drag the vertical dividers to adjust column widths, or double-click any divider to restore its default width.

- Left column (Inputs): collapsible panels for DXF parts, available sheets, and nesting options.
- Center column (Diagram): true-shape sheet preview showing outer contours, holes, parts nested inside holes, usable offcuts, margins, dimensions, status banners, live inspector, color legend, and toolbar.
- Right column (Summary): visual utilization bar, Total and Settings summary tabs, plus the Unplaced parts list with clickable links back to the parts table.

### Unsaved-changes indicator and quick workflow

Next to the project name in the top-left corner, a small dot indicator appears whenever you have unsaved changes, and disappears as soon as you save. A typical shop job takes four steps:

- Load DXF files or a folder of DXF files (or click Load example case to explore the program with sample parts).
- Verify quantities, sheet sizes, spacing, edge margin, and rotation rules.
- Click Calculate. As the engine searches, intermediate layouts appear live on screen; if a layout already meets your goal, click Use this to stop early and keep it.
- Export machine-ready DXF files along with PDF shop reports, thumbnail part lists, PNG/SVG images, or QR labels.

> **Tip:** Each project represents a single material thickness. Use the optional sheet label (e.g. HR 3.0 mm) to identify the material and thickness on screen and in PDF reports.

---

<a id="dxf-parts"></a>
## 2. Importing and managing DXF parts

Load DXF files, folders, or spreadsheet quantities, understand reader warnings, and use table and row menus.

### Adding DXF files, folders, and piezas.json

Click Add DXF to pick one or several DXF files, or click the folder icon next to it to import an entire folder at once. While reading many files, the buttons show a busy indicator and a cancel bar so you can abort cleanly. The reader supports LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (blocks), and HATCH.

If your table already contains parts, the Merge or Replace dialog asks whether to append the new parts (automatically renumbering IDs so nothing collides) or replace the current list. Replacing can always be undone with Ctrl+Z.

- Thumbnails checkbox: renders a miniature true-shape silhouette beside each part name so you can recognize parts visually.
- Search filter: filters rows by name as you type, showing how many parts match and offering a quick clear button.
- Reader warnings (amber icon): valid parts where the DXF contained loose marks, open internal lines, or multiple loose shapes treated as a single rigid part. Hover the icon to read the exact message.
- Special geometry badges: DXF files with multiple separate shapes moving together display a "Loose shapes" badge; DXF files that already arrive with internal shared cut lines display a "Common-line cut" badge.
- Invalid parts (red icon): drawings whose outer contour cannot be closed or self-intersects; they stay visible with the exact reason and are excluded from calculation.
- Placement status colors (green / amber / red) and n/total: after calculating, each active row shows a status badge—green when all requested copies were placed, amber when only some fit (n/total), and red when none fit. These colors automatically clear as soon as you edit any input so old results are never confused with new data. Disabled parts appear dimmed and are skipped during calculation.

### Table menu (⋮) and per-row controls

Every part stays on a single compact row with direct controls and a row menu:

- Table menu (⋮): Import from Excel / CSV / paste, Enable all, Disable all, Remove inactive, and Clear list (asks for confirmation).
- Per-row controls: active checkbox, editable quantity, optional label (visible when Use labels is enabled), priority 1–99 (visible when Use priority is enabled), rotation override, mirror toggle, micro-joint override, and common-line cut override.
- Row menu (⋮): Duplicate part (creates a clean copy underneath), Move up / Move down, and Remove part.

### Automatic quantity from file name

When adding DXF files, if a file name ends with your quantity code followed by a number (for example Flange_C4.dxf, Part_C.20.dxf, or Bracket C 2.dxf), the app loads that exact quantity instead of 1.

Numbers in the middle of the name—such as dates, dimensions (32x120), or thicknesses—are ignored. You can customize the code (1 to 3 letters, default C) in Settings → General → Quantity in file name.

### Import data window (Excel, CSV, or pasted rows)

Use the Import dialog to update already loaded DXF parts or create sheet rows from tabular data:

- Destination: Parts (matches already loaded DXF parts by file name, ignoring capitalization, folder paths, and .dxf extension) or Sheets (creates new sheet rows).
- Data unit (Sheets): Millimeters (mm), Centimeters (cm), or Inches (in, supporting fractions).
- Source: Upload an Excel (.xlsx) or CSV file—with a worksheet selector if the Excel file has multiple tabs—or Paste rows directly from a spreadsheet.
- Headers and column mapping: headers are recognized automatically in all 6 languages (EN, ES, PT, FR, DE, IT); you can manually reassign or ignore any column.
- Preview and validation: displays row-by-row errors, unmatched rows, and parts without a row before applying. Empty cells in Parts mode leave existing values unchanged.

---

<a id="sheets-units"></a>
## 3. Sheets, units, and fractional inches

Configure sheet stock, switch between mm, cm, and inches, and type or import fractional inch measurements.

### Sheets table controls and menus

Each row in the Sheets table represents a stock size (length × width), how many sheets are available, and an optional free label (e.g. HR 3.0 mm) displayed in the viewer and PDF reports.

- Add sheet: adds a row with the default sheet dimensions set in Settings → Optimization → Initial sheet.
- Row controls: active checkbox, editable length and width, quantity, and optional label.
- Row menu (⋮): Duplicate, Swap length & width, Insert below, Move up / Move down, and Delete.
- Table menu (⋮): Import from Excel / CSV / paste, Enable all, Disable all, Remove inactive, and Clear.

### Units, dimension order, decimals, and persistence

In Settings → General → Units and format, choose between Millimeters (mm), Centimeters (cm), and Inches (in). Internally, every coordinate and engine calculation stays in exact millimeters so switching units never introduces rounding drift.

Your last chosen unit is remembered the next time you open the application (first-time installations start in mm). You can also choose Dimension order (Length × Width or Width × Length) and Visible decimals (0, 1, 2, or 3). Editable input fields always preserve the full precision you type.

### Typing and importing fractions in inches

When Inches (in) is selected, length inputs (sheets, margins, spacing, trim, offcuts) and sheet imports accept both decimal values and standard fractional inches:

- Mixed fractions with space or hyphen: 24 1/2, 24-1/2, 96 3/16.
- Simple fractions: 3/8, 5/16, 1/4.
- Optional inch symbol or suffix: 5/16" or 24 1/2 in.
- Area totals in the Summary panel, PDF sheet report, and Parts list PDF are displayed in in² together with their equivalent in ft² (square feet).

---

<a id="nesting-options"></a>
## 4. Nesting options panel (left column)

Detailed guide to every clearance, checkbox, rotation mode, and time control in the Nesting options panel.

### Clearances and hole filling

These controls define how close parts can get to each other and to sheet edges. The last values you enter are automatically remembered for new projects:

- Part spacing: minimum gap between any two neighboring parts (default 3 mm).
- Edge margin: safety border kept around the outside of every sheet (default 5 mm). If edge trim is also set in Settings → Optimization, the edge margin is added on top of the trim.
- Fill holes: when checked, the engine nests smaller parts inside large internal cutouts of bigger parts. Two sub-fields appear: Hole margin (clearance to the hole wall) and Minimum hole area (holes smaller than this are ignored).

### Project-wide checkboxes

Toggle these checkboxes to activate features across the whole project:

- Mirror all parts: allows parts to be flipped horizontally when geometry and surface finish allow it. Individual parts can still be excluded in the parts table.
- Use labels: shows or hides the editable Label column in the parts and sheets tables.
- Use priority: shows the Priority column (1 = highest, up to 99) so the engine places urgent parts first when stock is limited.
- Micro-joints: turns micro-joints on or off for all eligible parts. If you override individual parts in the table, the checkbox displays a partial (dashed) state.
- Common-line cut: turns automatic rectangular shared-cut blocks on or off globally (with per-part exceptions).
- Fit in one sheet: restricts the run to a single sheet, packing the maximum number of parts possible according to priority. Any leftover parts appear under Unplaced parts with the reason "Does not fit in one sheet".

### Four rotation modes, Remove individual rotations, and time limit

Choose how parts may rotate during nesting and how long the engine should search:

- No rotation (0°): keeps parts strictly in their DXF orientation.
- 0° / 180° (grain): ideal for brushed stainless steel, wood grain, or directional textures.
- Every 90° (recommended): best balance of speed and sheet utilization for most jobs.
- Free rotation: lets the engine try arbitrary angles—useful for slanted, triangular, or curved parts. The engine also runs a 90° search and automatically keeps whichever result is better.
- Remove individual rotations button: clears individual rotation overrides so every part follows the project default.
- Calculation time (s): maximum search duration (60 s is recommended for medium and large jobs). You do not have to wait until the end: click Use best (or Use this one if layouts are hidden) whenever a layout looks good enough.

---

<a id="settings-general"></a>
## 5. Settings window — General and Performance tabs

Every option in Settings → General (units, language, theme, filename quantity, micro-joints, kerf) and Settings → Performance (CPU cores).

### General tab: workstation preferences

Preferences in the General tab are stored on this computer and do not alter already open projects unless they affect live display:

- Units and format: select Millimeters (mm), Centimeters (cm), or Inches (in); Dimension order (Length × Width vs. Width × Length); and Visible decimals (0 to 3).
- Language: compact dropdown selector with all 6 languages (EN, ES, PT, FR, DE, IT). Changes take effect immediately.
- Appearance: Light, Dark, or Follow Windows (displays which theme is currently active when following Windows).
- Quantity in file name: enter a 1 to 3 letter code (default C). Separators before the code can be underscore (_), space, hyphen, or dot, case-insensitive. Live examples below the field confirm how file names will be read.
- Micro-joints: set the uncut tab length from 0.05 to 10 mm (default 0.5 mm) and count per part: 2 (at the ends) or 4 (one per side). Changing these updates marks immediately without recalculating.
- Common-line cut: set the laser kerf width from 0.01 to 5 mm (default 0.2 mm). This is the exact distance kept between neighboring rectangles in a shared-cut block.

### Performance tab and Reset / Close buttons

Open the Performance tab to control how aggressively the engine uses your processor:

- Processor and cores: shows total logical cores available on your PC and the recommended count, with a slider to choose how many cores the engine may use. If you select all physical cores, a warning suggests lowering by one so Windows stays responsive while calculating. For small jobs, 1 or 2 cores are usually enough.
- Show layouts while calculating (on by default): instead of the diagram you see each layout the engine finishes, labelled Engine attempt or New best layout, together with the best result so far. It does not change the calculation. The engine may take several seconds between attempts, and with a single core you only see improvements. Use Per row, at the top of that view, to choose how many sheets are shown across (1 to 10); the rest go below, with a scrollbar. The choice is remembered separately for horizontal and vertical sheets.
- Show Octavio, the mascot, while calculating (on by default): an animated octopus appears at the bottom right and reacts to what the engine reports: a better layout, all parts placed, or some left out. It is just for fun and does not change the calculation. You can also hide it with the × shown when you point at it.
- Reset button (bottom left): restores all Settings preferences back to factory defaults (mm, Length × Width, 2 decimals, 60 s, 2400 × 1200 mm initial sheet, etc.).
- Close button (or Esc): closes the window; all changes are saved automatically as you make them.

---

<a id="settings-optimization"></a>
## 6. Settings window — Optimization tab (rules & stock)

Detailed explanation of Stack identical sheets (Auto / Yes / No), Part packing direction, Minimum offcut, Edge trim per side, and Initial sheet.

### Stack sheets with the same layout (Auto / Yes / No)

When a large order produces multiple sheets with the exact same part positions, rotations, and mirror state (within 0.01 mm), this setting controls how those repeated sheets are shown:

- Auto (default) and Yes: collapse identical sheets into a single layout marked with a multiplier such as ×3 in the diagram selector and in the PDF report, avoiding repetitive pages.
- No: displays every physical sheet separately (Sheet 1, Sheet 2, Sheet 3…) even when their layouts are identical—useful when you want to inspect or annotate each physical sheet individually.
- What never changes: the Summary totals, total sheet count, QR labels, and exported physical DXF sheets always count all real sheets. Locking a stacked layout (×3) locks all 3 copies of that group.

### Part packing direction (Short side / Long side)

Controls how parts are pushed together on the sheet with the most leftover material, without increasing the total number of sheets used. Hovering each button shows an interactive diagram preview:

- Pack against short side (default): pushes parts against one short edge so the remaining material stays as one large rectangular block at the opposite end.
- Pack against long side: pushes parts against one long edge of the sheet so the remaining material stays as one continuous strip along the opposite long edge.

### Minimum offcut dimension, Edge trim, and Initial sheet

These settings are saved inside each project file so reopening a project on another PC produces the exact same result:

- Minimum offcut dimension: any leftover strip or block smaller than this measurement is counted as Waste rather than Usable offcut (0 = no minimum, max 5000 mm).
- Edge trim per side (Top, Bottom, Left, Right): strips trimmed and discarded along each edge of the sheet (up to 500 mm per side) for damaged or uneven sheet borders. Edge margin is added on top of this trim.
- Initial sheet (for new projects): default Length and Width used whenever you start a new project or click Add sheet (stored on this computer; does not modify the open project).

---

<a id="microjoints-common-line"></a>
## 7. Micro-joints and automatic common-line cutting

How micro-joints and common-line cutting work, which parts qualify, and what to check before cutting on your machine.

### Micro-joints (tabs)

Micro-joints leave tiny uncut bridges in the cut contour so small or narrow parts stay attached to the skeleton instead of tipping up or falling between the laser slats.

Turn Micro-joints on in Nesting options and override individual parts in the parts table. Because micro-joints are a post-process on the contours, turning them on/off or changing their length (0.05–10 mm) or count (2 or 4) updates the preview and DXF immediately without recalculating the nest.

Placement rules: tabs are balanced around the part's center on straight segments, avoiding corners and thin ears. When a small part is nested inside a hole, the hole perimeter also receives tabs. Micro-joints do not apply to invalid parts, loose-shape drawings, parts with internal lines, or parts grouped in a common-line block.

### Automatic common-line cutting

When Common-line cut is enabled in Nesting options, identical rectangular parts are grouped into compact rows or grids before nesting (up to 25% of sheet area per block), reducing pierce count and cutting length.

Eligibility: valid rectangular parts with horizontal and vertical sides, including small corner fillets or chamfers up to 5 mm (or 20% of the shorter side). Parts with long curves, loose shapes, or internal lines stay as normal separate parts.

Other shapes: parts whose facing side is at least 70 % straight are also joined side by side (where they do not touch, a small gap is cut separately), and parts with a straight side on their outer edge form pairs with their copy rotated 180° (the 180° rotation must be allowed). With micro-joints, each block is a single row and each part gets its joints on its own free edge; sizes never change. In Settings you can limit how many parts a block holds.

Geometry: neighboring parts in a block are spaced by exactly the laser kerf width configured in Settings → General (0.01–5 mm, default 0.2 mm), with a single shared cut line down the middle so every piece keeps its exact final dimensions.

> **Tip:** Before running a full production batch with common-line cutting, cut one test sheet and verify with calipers that your machine's real kerf matches the value in Settings.

---

<a id="diagram-summary"></a>
## 8. Interactive diagram, sheet locks, and results summary

Use every tool in the diagram bar, freeze approved sheets with locks, and interpret every metric in the Summary panel.

### Live inspector, cross-highlighting, and color legend

Pointing at or clicking elements on the nested sheet gives instant feedback linked directly to the left table:

- Inspecting a nested part: the inspector bar displays the part label/file name, ID and copy number (e.g. [P1 #2]), bounding box dimensions in the active unit, net area, rotation angle (and mirror status), and—if nested inside a hole—which host part, copy, and hole number it sits in.
- Automatic sync with the parts list: while you point at a part in the diagram, its matching row in the left parts table automatically highlights and scrolls into view so you can locate or edit it immediately.
- Inspecting a usable offcut (remnant): pointing at any green dashed remnant zone displays "Offcut" together with its exact length × width in the active unit.
- Color legend below the diagram: identifies normal parts, parts nested inside holes, common-line cut lines, usable offcuts, and the sheet edge margin.
- Previous / Next buttons: located below the diagram to step quickly between sheets or stacked layouts (×N). When the diagram is empty, a "Load example case" button lets you test the app immediately.

### Diagram toolbar, live progress, and status banners

Above the sheet drawing, the toolbar and status banners keep key controls and warnings visible at all times:

- Sheet selector, Zoom (%) indicator, and Active unit badge (mm / cm / in): show your current view state at a glance.
- Lock sheet (padlock): freezes the active sheet (or stacked group). When you change remaining parts or options and click Recalculate, locked sheets remain untouched and only free sheets are recalculated.
- Lock view, View all, Fit width (Justify), and Rotate view (90° steps): control zooming, scrolling, and preview orientation without changing the real cut angle.
- Text size, Color palette, Dimensions, and Labels: adjust readability and toggle outer measurements—including the third dimension showing the used length or height of the last sheet.
- Export… and QR labels…: open the export windows directly (on narrower screens, extra buttons automatically group into a visible More menu). Hold Ctrl + mouse wheel to zoom, scroll or drag to pan.
- Micro-joints banner: an informational strip above the drawing showing whether micro-joints are active on all parts or only some parts, along with the current tab length (mm) and count per part.
- Live calculation bar: while calculating, shows progress and active CPU cores. With Show layouts while calculating on, click "Use best" to stop early and keep the best layout, even if another attempt is on screen; with it off, the button reads "Use this one". "Cancel" aborts and discards the run.
- Outdated calculation and unplaced banners: if you edit any input after calculating, an outdated banner warns you and disables sheet locks until you recalculate; if parts did not fit, a banner reports the exact count.

### Reading the Summary panel (Visual bar, Total, Settings, Unplaced parts)

The right column summarizes both the numeric efficiency of the nest and the exact settings that produced it:

- Visual utilization bar: at the top of the Total tab, a color-coded horizontal bar shows at a glance the proportion of placed parts, usable offcuts, and waste.
- Total tab: Sheets used, Overall utilization (net part area ÷ full area of used sheets), Effective utilization (calculated over the actually used portion of the last sheet), Used length or height of the last sheet, Usable offcuts, Waste, Equivalent area (m² in metric or ft² in inches), Placed parts (placed / requested), Parts in holes, Calculation time, Attempts (and processor count), and Layout rotations (whether 90° or Free rotation won).
- Settings tab: read-only recap of the active options used to compute the current result.
- Unplaced parts: lists every part that did not fit with its exact reason (Larger than sheet, No sheets left, or Does not fit in one sheet). Clicking any item scrolls the left parts table directly to that row and flashes a visual focus highlight.

---

<a id="export-labels"></a>
## 9. Exporting DXF, PDF reports, images, and QR labels

Every tab, option, and printer calibration control inside the Export and QR labels windows.

### Export window: DXF, PDF report, Parts list, PNG, and SVG

Open Export from the diagram toolbar or main menu (⋮). Your export choices are automatically remembered between sessions:

- Export DXF (desktop app): writes cut contours on layer 0 and the sheet outline on a non-cutting reference layer. Checkboxes: Single DXF file (places all sheets side by side in one file instead of one DXF per sheet) and Include part labels (adds the non-cutting ETIQUETAS layer). Existing files in the folder are never overwritten—new exports are numbered automatically (_2, _3…).
- PDF sheet report: summary cover page plus one page per sheet (or grouped layout ×N). Options: file name with date, font size (small/normal/large), editable header text and extra note, show summary, per-sheet tables, sheets per page, orientation (auto/landscape/portrait), drawing alignment, date, dimensions, labels, palette, and optional company logo (PNG/JPG, with Remove logo).
- Parts list PDF: tabular catalog with real vector thumbnails of every part (works even before running a calculation). Options: thumbnail size (small/medium/large), row order (table/name/quantity/area), active parts only, and column checkboxes.
- PNG image: active sheet or all sheets, Normal (1600 px) or High (2400 px) resolution, palette, dimensions, and labels.
- SVG vector: editable proportional vector graphic for the active sheet or all sheets, with palette, dimensions, and labels.

### QR labels window and printer calibration

Open QR labels to print adhesive identification stickers with QR codes, part names, dimensions, and sheet numbers:

- Sheet preset or Custom geometry: pick a standard Avery/commercial label sheet or define custom paper size, columns, rows, margins, and gaps.
- Order and Start at label #: sort labels by sheet or by part, and skip already-used sticker slots on a partially printed sheet.
- Label content: optional header line text, work order number, Include QR code checkbox, and Show guide border checkbox.
- Printer alignment: fine Horizontal and Vertical offset controls in millimeters (from −30 mm to +30 mm), plus the 100% Test page button to verify exact alignment on plain paper before printing on adhesive sheets.

---

<a id="projects-settings"></a>
## 10. Projects, top bar, diagnostics, About, updates, and support

Save and reopen projects safely, check for updates, export anonymous diagnostic logs, and support development.

### Saving projects and unsaved-changes protection

Click Save (or open its dropdown for Save as…) to store your project as a compact .json file containing all parts, sheets, and project options (including edge trim, packing direction, and minimum offcut). Check Include result when saving if you also want to save the last calculated layout inside the file.

Every change to parts, sheets, or options can be undone (Ctrl+Z) or redone (Ctrl+Y). Whenever you start a new project, open another file, or close the window with unsaved changes, a confirmation dialog protects your work.

### Diagnostic log, About, updates, and voluntary support

Accessible from the main menu (⋮) in the top right:

- Diagnostic log: records anonymous technical events to help diagnose bugs, with Copy and Export buttons. File paths and file names are never included.
- About window: shows the application version, third-party open-source licenses, a link to support the project, and Check for updates (connects to the internet only when you click the button, shows download progress, and reminds you to save before installing).
- Support the project (PayPal): voluntary donation window accessible from the menu and About, plus a friendly reminder every 100 launches. It never opens the browser automatically and never blocks your work.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Keyboard shortcuts and troubleshooting

Work faster with keyboard shortcuts and solve the most common DXF, nesting, unit, or printing issues.

### Keyboard shortcuts

Available throughout the application:

- F1: open this User Manual.
- Ctrl + S / Ctrl + Shift + S: save project / save project as…
- Ctrl + O: open an existing project.
- Ctrl + Z / Ctrl + Y: undo or redo changes to parts, sheets, and options.
- Esc: close the active dialog, menu, or manual window.
- Ctrl + mouse wheel: zoom in or out on the sheet diagram.
- Double-click on the manual header: maximize or restore the manual window.

### Common issues and solutions

Check these quick fixes if something behaves unexpectedly:

- Part marked invalid: open the DXF in your CAD program and verify that the outer contour is closed without self-intersections or tiny gaps.
- Part does not fit warning: check that the part fits inside the sheet after subtracting edge trim (Settings → Optimization) and edge margin (Nesting options), or enable Every 90° / Free rotation.
- Slow calculation with Free rotation: test with Every 90° first, or assign Free rotation only to slanted or curved parts instead of all parts.
- Fractions not accepted: confirm that Inches (in) is active in Settings → General (or in the Import dialog when importing sheets).
- Misaligned QR labels: print the 100% Test page from QR labels and adjust the horizontal/vertical millimeter offsets until the guide borders match your sticker sheet.
