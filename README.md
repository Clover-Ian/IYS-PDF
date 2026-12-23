# IYS PDF

A native macOS PDF editor written in SwiftUI and PDFKit. Open a PDF, write on it, type on it, draw shapes, insert images, and save it — added marks are flattened into the page, so the file looks the same in Preview, on iPhone, or on Windows. The T (Edit Text) tool can also edit an existing PDF text layer in place.

![macOS 26+](https://img.shields.io/badge/macOS-26%2B-blue) ![Swift 6](https://img.shields.io/badge/Swift-6-orange) ![Apple Silicon](https://img.shields.io/badge/arch-arm64-lightgrey) ![Version 3.4](https://img.shields.io/badge/version-3.4-green) ![Bundle ~7 MB](https://img.shields.io/badge/bundle-~7%20MB-lightgrey)

## Size

The app bundle is about 7 MB. The T (Edit Text) tool's text-layer editor is native Swift code: there is no Python runtime, no helper executable, and no first-use download.

## Features

| Feature | Description |
|---|---|
| Open | `⌘O`, or drop a PDF anywhere on the window. Several PDFs can stay open in tabs |
| Pen | Freehand drawing, colour from the macOS colour panel, adjustable width |
| Highlighter | Semi-transparent stroke at any width |
| Eraser | Two modes. **Erase part** cuts through a stroke or shape and leaves the rest; **erase whole** removes the whole mark. The eraser circle shows on the page and its size is adjustable |
| Shapes | Line, arrow, rectangle, ellipse, and a true circle (drag any direction; the side follows the longer axis) |
| Text Box | Click anywhere and type directly on the page. Each box keeps its own font family, size and colour; press Esc to finish |
| Image | Insert a JPG, PNG or WebP image from disk, or drag one in from Finder, Photos, Safari, Mail or another app. This also works while a PDF is already open, where the image is added to the active page. It is centered on the current page and can be moved, resized, rotated, erased and undone like any other mark. If no PDF is open, a blank page is created first |
| Edit Text | The T tool rewrites text in an existing PDF text layer with a native Swift PDF editor. It keeps the original font when possible. If the font lacks a replacement glyph, or the line is too complex, the typed text stays as an editable overlay and the app says so. Pure scans without a text layer are refused |
| Selection | Click a mark to select it — a frame with corner handles and a rotation knob appears. Drag across page text to select it; double-click selects a word, triple-click a line, and `⌘C` copies the selection |
| Move and resize | Drag the mark to move, drag a corner to resize, drag the knob to rotate. Rotation and resizing work together |
| Lock aspect ratio | The chain button keeps the proportions while resizing. It starts switched on for a fresh install, and the setting is remembered after that |
| Colour eyedropper | Sample any colour on screen, including the PDF itself, and it becomes the current colour. The drawing/text colour starts black and inherits the last chosen colour across tabs and launches |
| Undo / redo | `⌘Z` / `⇧⌘Z`, 60 steps |
| Save | `⌘S`, or `⇧⌘S` for Save As. Added marks are merged into the page; supported original-text edits are written into the text layer |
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
2. Pick a tool from the floating toolbar: select, pen, highlighter, eraser, Edit Text (`T`), Text Box (`X`), a shape, or the image button to insert a JPG, PNG or WebP. You can also drag an image in from another app.
3. Draw, type, or adjust whatever is already on the page.
4. Press `⌘S` to write the result back into the PDF.

### Keyboard shortcuts

Also available any time from **IYS PDF → Shortcuts…** (`⌘/`).

| Shortcut | Action |
|---|---|
| `V` | Select |
| `P` / `H` / `E` | Pen / highlighter / eraser |
| `T` / `X` | Edit Text / Text Box |
| `⇧⌘I` | Insert an image (JPG, PNG or WebP) at the center of the current page |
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

A text-editing session is one undo step: type, then press Return/Esc or leave the field, and `⌘Z` reverts the whole edit. This also works when the original font lacks a glyph and the typed text had to stay as an editable overlay.

Click the part you want to change — a line number, a sentence, or a column — edit it, then press Return or Esc to write it back. The native editor finds the matching text-show operations in the PDF content stream, writes the new text back into the original text layer, and fits it to the selected width. Pure image scans with no text layer are refused with a message.

Font and style controls are disabled for original text because they come from the PDF. The native editor handles upright pages, uniform font/size text runs, and fonts whose encoding already contains the replacement characters. If a new character is missing from an embedded subset, or the line uses mixed styled runs or another structure the writer cannot safely change, the typed text stays as an editable overlay and the app explains why. In that fallback the old underlying text layer is unchanged, so another PDF viewer may still find the old text. Use the Text Box tool (A, shortcut `X`) to add new styled text.

## Saving

Saving flattens the annotations — including inserted images and shape outlines — into the page content. That is what makes the result look identical outside this app. Original-text edits that the native editor could write are already in the PDF text layer and are saved with the document. If an original-text edit fell back to an overlay, that overlay is flattened like any other mark and the old text layer remains underneath.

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
  OriginalTextEngine.swift   Bridge to the native original-text editor
  PDFNative.swift        Native PDF reader/writer (incremental update)
  PDFNativeFont.swift    Font encodings, ToUnicode CMaps and glyph widths
  PDFNativeTextEngine.swift  Content-stream scanner and text replacement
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
  *.lproj/               Localizations
Vendor/Sparkle.framework  Sparkle updater framework
SparkleKeys/              Sparkle EdDSA keys
build.sh                  Builds and packages IYS PDF.app
```

## Tests

The binary has a few headless entry points:

```bash
"IYS PDF.app/Contents/MacOS/IYSPDF" --selftest               # model, drawing, pages, undo, eraser
"IYS PDF.app/Contents/MacOS/IYSPDF" --uitest                 # synthetic mouse/keyboard events
"IYS PDF.app/Contents/MacOS/IYSPDF" --enginetest             # native original-text editor
"IYS PDF.app/Contents/MacOS/IYSPDF" --uishot shot.png        # snapshots the window
"IYS PDF.app/Contents/MacOS/IYSPDF" --render in.pdf out.png  # renders a PDF page
```

`--selftest`, `--uitest` and `--enginetest` print `SELFTEST PASS`, `UITEST PASS` and `ENGINE TEST PASS` on success and exit non-zero on failure. `--enginetest` also reads `Tests/simple-font-tounicode.pdf`; that fixture reproduces a simple TrueType font whose ToUnicode CMap has a two-byte codespace but one-byte character codes.

## Known limitations

- macOS 26 only, and the bundle is arm64 only; there is no Intel or older-system build.
- Original-text editing needs a PDF that already has a text layer, including an OCR text layer. A pure image scan cannot be edited with T.
- Original-text editing is line-based; a wrapped sentence may need more than one edit.
- Font and style controls are disabled for original text because the PDF defines them. The Text Box tool can add new styled text.
- The native editor rewrites upright, uniform text runs whose font can encode the new characters. Rotated text, mixed-font or mixed-size runs, and embedded subsets that lack a new glyph fall back to an editable overlay.
- Page extraction is not supported.
- Saving flattens marks, so they cannot be edited after the file is reopened (the original content is unaffected).
- The PDF is edited in place with no automatic backup; use Save As when in doubt.

## License

© IYS. All rights reserved. Not licensed for redistribution.

The app includes the Sparkle updater framework. The original-text editor is native Swift code in this project.
