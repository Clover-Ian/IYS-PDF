# IYS PDF

A small native macOS PDF editor written in SwiftUI and PDFKit. No third-party dependencies.

Open a PDF, write on it, type on it, draw shapes, and save it — everything you add is flattened into the page, so the file looks the same in Preview, on iPhone, or on Windows.

![macOS 26+](https://img.shields.io/badge/macOS-26%2B-blue) ![Swift 6](https://img.shields.io/badge/Swift-6-orange) ![Apple Silicon](https://img.shields.io/badge/arch-arm64-lightgrey) ![Version 0.1](https://img.shields.io/badge/version-0.1-green)

## Features

| Feature | Description |
|---|---|
| Open | `⌘O`, or drop a PDF anywhere on the window |
| Pen | Freehand drawing, colour from the macOS colour panel, adjustable width |
| Highlighter | Semi-transparent stroke at any width |
| Eraser | Two modes. **Erase part** cuts through a stroke or shape and leaves the rest; **erase whole** removes the whole mark. The eraser circle shows on the page and its size is adjustable |
| Shapes | Line, arrow, rectangle, ellipse, and a true circle (drag any direction; the side follows the longer axis) |
| Text | Click anywhere and type directly on the page. Each box keeps its own size and colour; press Esc to finish |
| Selection | Click a mark to select it — a frame with corner handles and a rotation knob appears |
| Move and resize | Drag the mark to move, drag a corner to resize, drag the knob to rotate. Rotation and resizing work together |
| Lock aspect ratio | The chain button keeps the proportions while resizing |
| Colour eyedropper | Sample any colour on screen, including the PDF itself, and it becomes the current colour |
| Undo / redo | `⌘Z` / `⇧⌘Z`, 40 steps |
| Save | `⌘S`, or `⇧⌘S` for Save As. Marks are merged into the page |
| Print | `⌘P` |
| Zoom and pages | `⌘+` `⌘-`, `⌘0` to fit the page, `⌘↑` `⌘↓` for previous and next page |
| Unsaved changes | Closing the window or quitting with `⌘Q` asks before discarding work |

## Requirements

- macOS 26 or later — the interface uses the Liquid Glass APIs
- An Apple Silicon Mac (the bundle is built for `arm64`)
- Xcode Command Line Tools (`xcode-select --install`)

## Build

```bash
./build.sh
```

This produces `IYS PDF.app` in the same folder, ad-hoc signed and ready to run:

```bash
open "IYS PDF.app"
```

## Usage

1. Open a PDF.
2. Pick a tool from the floating toolbar: select, pen, highlighter, eraser, text, or a shape.
3. Draw, type, or adjust whatever is already on the page.
4. Press `⌘S` to write the result back into the PDF.

### Keyboard shortcuts

Also available any time from **IYS PDF → Shortcuts…** (`⌘/`).

| Shortcut | Action |
|---|---|
| `V` `P` `H` `E` `T` | Select, pen, highlighter, eraser, text |
| `L` `A` `R` `O` `C` | Line, arrow, rectangle, ellipse, circle |
| `⌘Z` / `⇧⌘Z` | Undo / redo |
| `⌘O` / `⌘N` | Open / new blank page |
| `⌘S` / `⇧⌘S` | Save / Save As |
| `⌘P` | Print |
| `⌘+` `⌘-` | Zoom in, out |
| `⌘0` | Fit the page to the window |
| `⌘↑` `⌘↓` | Previous page, next page |
| `⌫` | Delete the selected mark |
| `⌘/` | Shortcuts window |

### Colour

The colour well opens the system colour panel. Next to it, the **eyedropper** samples a single pixel from anywhere on screen — a colour in the PDF, a photo, another app — and sets it as the current colour. If a mark is selected, its colour changes too.

### Eraser

Two modes are offered in the eraser menu:

- **Erase part** — removes only the part of the mark under the cursor, splitting a stroke or an outlined shape into pieces.
- **Erase whole** — removes the entire mark with one click.

Dragging while erasing erases continuously and is recorded as a single undo step.

## Saving

Saving flattens the annotations into the page content. That is what makes the result look identical outside this app.

The trade-off: once saved and reopened, the marks are page content rather than separate annotations, so they can no longer be dragged around. The original PDF content is never destroyed — save to a new file with `⇧⌘S` if you want to keep the untouched original.

## Interface

The window is a single Liquid Glass surface: a floating toolbar, the page on a rounded card, and a status capsule at the bottom that shows the file name, the current tool hint, and the page number. The app is in English, uses the system appearance, and has a custom About window.

## Project structure

```
Sources/
  IYSPDFApp.swift        App entry point, menu commands, CLI flags
  ContentView.swift      Toolbar, popovers, status bar, Liquid Glass layout
  Canvas.swift           PDF canvas, page overlay, drawing, selection, cursors
  Model.swift            Tools, annotation model, undo, flatten-on-save
  UnsavedChanges.swift   Save prompt on window close and ⌘Q
  AboutWindow.swift      Custom About window
  ShortcutsWindow.swift  Shortcuts sheet
  Tooltip.swift          Hover tooltips
  SelfTest.swift         Headless checks used by --selftest and --uitest
Resources/
  Info.plist             Bundle metadata, minimum system version
  AppIcon.icns           App icon
build.sh                 Builds and packages IYS PDF.app
```

## Tests

The binary has a few headless entry points:

```bash
"IYS PDF.app/Contents/MacOS/IYSPDF" --selftest               # model, drawing, undo, eraser
"IYS PDF.app/Contents/MacOS/IYSPDF" --uitest                 # synthetic mouse/keyboard events
"IYS PDF.app/Contents/MacOS/IYSPDF" --uishot shot.png        # snapshots the window
"IYS PDF.app/Contents/MacOS/IYSPDF" --render in.pdf out.png  # renders a PDF page
```

`--selftest` and `--uitest` print `SELFTEST PASS` / `UITEST PASS` on success and exit non-zero on failure.

## Known limitations

- macOS 26 only, and the bundle is arm64 only; there is no Intel or older-system build.
- Text boxes support size and colour, but not font family.
- Saving flattens marks, so they cannot be edited after the file is reopened (the original content is unaffected).
- Pages cannot be inserted, deleted, reordered or extracted.
- The PDF is edited in place with no automatic backup; use Save As when in doubt.

## License

© IYS. All rights reserved. Not licensed for redistribution.
