# IYS PDF

A native macOS PDF editor written in SwiftUI and PDFKit. Open a PDF, write on it, type on it, draw shapes, and save it — added marks are flattened into the page, so the file looks the same in Preview, on iPhone, or on Windows. The T (Edit Text) tool can also edit an existing PDF text layer in place.

![macOS 26+](https://img.shields.io/badge/macOS-26%2B-blue) ![Swift 6](https://img.shields.io/badge/Swift-6-orange) ![Apple Silicon](https://img.shields.io/badge/arch-arm64-lightgrey) ![Version 3.0](https://img.shields.io/badge/version-3.0-green) ![Bundle ~100 MB](https://img.shields.io/badge/bundle-~100%20MB-lightgrey)

## Size

The 3.0 app bundle is about 100 MB, compared with about 9 MB for 2.2.8. Most of the increase is the original-text helper and the Python runtime it carries. Users do not need to install Python. The annotation and text-box tools do not depend on the helper; it is the part used by the T (Edit Text) tool.

## Features

| Feature | Description |
|---|---|
| Open | `⌘O`, or drop a PDF anywhere on the window. Several PDFs can stay open in tabs |
| Pen | Freehand drawing, colour from the macOS colour panel, adjustable width |
| Highlighter | Semi-transparent stroke at any width |
| Eraser | Two modes. **Erase part** cuts through a stroke or shape and leaves the rest; **erase whole** removes the whole mark. The eraser circle shows on the page and its size is adjustable |
| Shapes | Line, arrow, rectangle, ellipse, and a true circle (drag any direction; the side follows the longer axis) |
| Text Box | Click anywhere and type directly on the page. Each box keeps its own font family, size and colour; press Esc to finish |
| Edit Text | The T tool edits an existing PDF text layer in place. It keeps the original font when possible; missing glyphs may use a reported Arial or Times New Roman fallback. Pure scans without a text layer are refused |
| Selection | Click a mark to select it — a frame with corner handles and a rotation knob appears |
| Move and resize | Drag the mark to move, drag a corner to resize, drag the knob to rotate. Rotation and resizing work together |
| Lock aspect ratio | The chain button keeps the proportions while resizing |
| Colour eyedropper | Sample any colour on screen, including the PDF itself, and it becomes the current colour |
| Undo / redo | `⌘Z` / `⇧⌘Z`, 60 steps |
| Save | `⌘S`, or `⇧⌘S` for Save As. Added marks are merged into the page; original-text edits are written into the text layer |
| Print | `⌘P` |
| Pages | Page thumbnails; insert blank pages, delete pages and reorder pages. Backspace deletes the selected mark, or the current page when no mark is selected; the last page is protected |
| Zoom and pages | `⌘+` `⌘-`, `⌘0` to fit the page, `⌘↑` `⌘↓` for previous and next page |
| Settings | Language, appearance, account sign-in and IYS Key in the Settings window |
| Unsaved changes | Closing the window or quitting with `⌘Q` asks before discarding work |

## Requirements

- macOS 26 or later — the interface uses the Liquid Glass APIs
- An Apple Silicon Mac (the bundle is built for `arm64`)
- Xcode Command Line Tools (`xcode-select --install`)

## Pro

IYS PDF Pro is managed in **Settings → IYS Key**. An `IYS-` key is tied to the signed-in account and checked against the server; the app shows how much time is left, or `∞` for a lifetime key. A key for another app is rejected with *"This key is for a different app."*

Nothing is gated behind Pro yet.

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
2. Pick a tool from the floating toolbar: select, pen, highlighter, eraser, Edit Text (`T`), Text Box (`X`), or a shape.
3. Draw, type, or adjust whatever is already on the page.
4. Press `⌘S` to write the result back into the PDF.

### Keyboard shortcuts

Also available any time from **IYS PDF → Shortcuts…** (`⌘/`).

| Shortcut | Action |
|---|---|
| `V` | Select |
| `P` / `H` / `E` | Pen / highlighter / eraser |
| `T` / `X` | Edit Text / Text Box |
| `L` / `A` | Line / arrow |
| `R` / `O` / `C` | Rectangle / ellipse / circle |
| `⌘Z` / `⇧⌘Z` | Undo / redo |
| `⌘O` / `⌘N` | Open / new blank page |
| `⌘S` / `⇧⌘S` | Save / Save As |
| `⌘P` | Print |
| `⌘+` `⌘-` | Zoom in, out |
| `⌘0` | Fit the page to the window |
| `⌘↑` `⌘↓` | Previous page, next page |
| `⌫` | Delete the selected mark |
| `Esc` | Finish typing |
| `⌘,` | Settings |
| `⌘/` | Shortcuts window |

### Colour

The colour well opens the system colour panel. Next to it, the **eyedropper** samples a single pixel from anywhere on screen — a colour in the PDF, a photo, another app — and sets it as the current colour. If a mark is selected, its colour changes too.

### Eraser

Two modes are offered in the eraser menu:

- **Erase part** — removes only the part of the mark under the cursor, splitting a stroke or an outlined shape into pieces.
- **Erase whole** — removes the entire mark with one click.

Dragging while erasing erases continuously and is recorded as a single undo step.

### Original text

The T (Edit Text) tool edits text that already exists in the PDF's text layer, including an OCR text layer. The Text Box tool (the A icon; shortcut `X`) adds new text.

Click the part you want to change — a line number, a sentence, or a column — edit it, then press Return or Esc to write it back. The change is made to the PDF text layer, not as an overlay, so it remains selectable. Pure image scans with no text layer are refused with a message.

Font and style controls are disabled for original text because they come from the PDF. If the PDF's font cannot supply a new character, IYS PDF may use a system fallback such as Arial or Times New Roman for that glyph and reports it in the status. If no fallback can supply it, the PDF is not changed.

## Saving

Saving flattens the annotations into the page content. That is what makes the result look identical outside this app. Original-text edits are already in the PDF text layer and are saved with the document.

The trade-off: once saved and reopened, the marks are page content rather than separate annotations, so they can no longer be dragged around. Original-text edits modify the PDF text layer directly. Use Save As (`⇧⌘S`) if you want to keep the file you started from untouched.

## Interface

The window is a single Liquid Glass surface: document tabs, a page-thumbnail sidebar, a floating toolbar, the page on a rounded card, and a status capsule at the bottom that shows the file name, the current tool hint, and the page number. The app can follow the system language or use English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, Spanish, French, Italian or Portuguese. Appearance can follow the system or be set to Light or Dark.

The Settings window has General, Account and IYS Key tabs. About is a custom window.

## Project structure

```
Sources/
  IYSPDFApp.swift        App entry point, menu commands, CLI flags
  ContentView.swift      Toolbar, inspector, status bar, Liquid Glass layout
  Canvas.swift           PDF canvas, page overlay, drawing, selection, cursors
  Model.swift            Tools, annotations, undo, pages, save
  OCR.swift              Vision OCR for recognized text and search
  OriginalTextEngine.swift   Bridge to the bundled original-text helper
  TextLayout.swift       Continuous underline text layout
  TabStore.swift         Document tabs
  ThumbnailSidebar.swift Page thumbnails
  SettingsView.swift / SettingsPages.swift
  Account.swift / Pro.swift / ProSheet.swift / License.swift
  Localization.swift / Appearance.swift
  AboutWindow.swift / ShortcutsWindow.swift / Tooltip.swift
  UnsavedChanges.swift / DropHost.swift / Updater.swift
  SelfTest.swift         Headless checks used by --selftest and --uitest
Resources/
  Info.plist             Bundle metadata, minimum system version
  AppIcon.icns           App icon
  Engine/                Bundled original-text helper and its Python runtime
  *.lproj/               Localizations
  pdf_engine_helper.py   Helper entry source
Vendor/Sparkle.framework  Sparkle updater framework
vendor/pdf_edit_engine/  Original-text engine source
SparkleKeys/              Sparkle EdDSA keys
build.sh                  Builds and packages IYS PDF.app
```

## Tests

The binary has a few headless entry points:

```bash
"IYS PDF.app/Contents/MacOS/IYSPDF" --selftest               # model, drawing, pages, undo, eraser
"IYS PDF.app/Contents/MacOS/IYSPDF" --uitest                 # synthetic mouse/keyboard events
"IYS PDF.app/Contents/MacOS/IYSPDF" --enginetest             # original-text helper
"IYS PDF.app/Contents/MacOS/IYSPDF" --uishot shot.png        # snapshots the window
"IYS PDF.app/Contents/MacOS/IYSPDF" --render in.pdf out.png  # renders a PDF page
```

`--selftest`, `--uitest` and `--enginetest` print `SELFTEST PASS`, `UITEST PASS` and `ENGINE TEST PASS` on success and exit non-zero on failure.

## Known limitations

- macOS 26 only, and the bundle is arm64 only; there is no Intel or older-system build.
- Original-text editing needs a PDF that already has a text layer, including an OCR text layer. A pure image scan cannot be edited with T.
- Original-text editing is line-based; a wrapped sentence may need more than one edit.
- Font and style controls are disabled for original text because the PDF defines them. The Text Box tool can add new styled text.
- If the PDF font cannot supply a new glyph, a reported Arial or Times New Roman fallback may be used.
- Page extraction is not supported.
- Saving flattens marks, so they cannot be edited after the file is reopened (the original content is unaffected).
- The PDF is edited in place with no automatic backup; use Save As when in doubt.

## License

© IYS. All rights reserved. Not licensed for redistribution.

The app includes the MIT-licensed pdf-edit-engine (see `Resources/Engine/pdf_edit_engine_LICENSE.txt`), its bundled dependencies, and the Sparkle updater framework.
