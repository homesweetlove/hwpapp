<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — Offline Android HWP/HWPX Viewer & Editor (한글·PDF·엑셀 뷰어)

**HWP Desk** is an offline Android app (Android 8.0+) that opens, views, and edits **HWP, HWPX, PDF, XLSX, and XLS** files on the device. 안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. No server, account, API key, or network permission.

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **Test build (v0.3.0):** Open the linked successful workflow run, download **HWP-Desk-debug-apk** under Artifacts, unzip it, and install `app-debug.apk`. GitHub sign-in may be required. Artifacts expire; for newer builds use the [Android APK workflow](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml). This is not a production-signed release.

## Features

| Format | View and edit | Export |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | Text, find/replace, font, size, bold, alignment, insert/delete paragraphs; page layout preview with tables and embedded images | Original format or PDF |
| **PDF** | Rendered pages, Korean text and ink annotations, transparent signature images with size and placement; rotate, delete, reorder, merge, and extract pages; text search and current-page text copy | PDF |
| **XLSX / XLS** (엑셀) | Sheet and cell navigation, font/size/bold/alignment, general/number/currency/date/percentage formatting; formulas and calculated results from 116 spreadsheet functions; find/replace | Original format, CSV, or table PDF |

- **Offline by design.** The manifest declares no `INTERNET` permission. Files open from the app or from another app through Android's `VIEW` intent (PDF, HWP, HWPX, XLSX, XLS).
- **HWP/HWPX to PDF.** A local Hangul renderer lays out paper size, margins, styled paragraphs, table column widths, and embedded raster images, then writes a paginated PDF with Android's PDF canvas.
- **Autosave and undo.** Every completed edit creates a durable private-device checkpoint. Recover the latest document after restarting, undo/redo up to 20 checkpoints, or delete recovery data from Tools. The originally opened file is kept separately, with original export/restore. Opening a new document replaces the previous document's recovery history. Files are exported through Android's document picker.
- **New documents.** Create a blank HWP, XLSX, or PDF, or an XLSX budget template.
- **Spreadsheets.** Function dictionary and search, same-sheet and cross-sheet references, new sheets, tab-separated range copy/paste (formula references stay literal), bulk formatting and clear, UTF-8 BOM CSV export of calculated values, and a paginated table PDF of the active sheet.
- **PDF tools.** Pinch and button zoom (100–300%), configurable ink color and thickness, signature placement from a transparent PNG (width as a percentage of the page, then tap the location), page extraction by range (repeat to split a document).
- **Share and print.** Share an edited copy, or use system printing with page selection. Sharing grants temporary read access only to the chosen app.
- **Appearance.** Light, dark, or system theme, rounded cards, 48dp controls, wrapping tool groups, tablet sidebar, and system/cutout/keyboard insets. Position is restored after rotation and window changes.
- **Save checks.** Before autosave, saved HWP text, sheet names and sampled cells, and PDF page counts are reparsed. Exported provider bytes are SHA-256 checked. This verifies structure and content transfer, not complete rendering fidelity.

Tap a paragraph or cell for its edit menu. Use **Tools** for find/replace, Hangul layout/PDF export, or PDF page and signature operations. To change a signature already placed, undo and insert it again.

## How it works

```mermaid
flowchart LR
    A[Open file or VIEW intent] --> B{Format}
    B -->|HWP / HWPX| C[HWPLib + Hangul renderer]
    B -->|PDF| D[PDFBox Android]
    B -->|XLS / XLSX| E[Spreadsheet + formula engine]
    C --> F[Page preview]
    D --> F
    E --> F
    F --> G[Edit]
    G --> H[Private checkpoint<br/>undo / redo up to 20]
    H --> I[Export via document picker]
    C --> J[HWP / HWPX or PDF]
    D --> K[PDF]
    E --> L[XLS / XLSX, CSV, or table PDF]
    I --> J
    I --> K
    I --> L
```

## Quickstart

Use Android Studio with JDK 17, Android SDK 35, and Gradle 8.9 (the wrapper pins 8.9):

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

The APK is `app/build/outputs/apk/debug/app-debug.apk`.

Pushes to `main`, pull requests, and manual runs build the APK in [GitHub Actions](../../actions). Open a successful **Android APK** run and download **HWP-Desk-debug-apk**. This is a debug-signed APK for personal testing; enable installation from that download source. A production release needs your own stable signing key, which is never committed. There is currently no signed production APK in GitHub Releases. Before a production release, confirm the API 26/30/35 device tests and physical-device open/edit/save/reopen checks, and review [third-party redistribution obligations](THIRD_PARTY.md). Never commit signing keys or passwords.

## Tech Stack

| Area | Choice |
| --- | --- |
| Language | Java 17 |
| Platform | Android, minSdk 26, targetSdk / compileSdk 35 |
| Build | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: unit tests, lint, debug APK, emulator tests on API 26, 30, and 35 |

See [THIRD_PARTY.md](THIRD_PARTY.md). App code is MIT licensed.

## Repository Structure

```text
hwpapp/
├── .github/workflows/android.yml   # Android APK build, lint, unit and emulator tests
├── app/
│   ├── build.gradle
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/homesweetlove/hwpapp/
│       │   │   ├── MainActivity.java
│       │   │   ├── HangulRenderer.java      # HWP/HWPX page layout and PDF
│       │   │   ├── PdfDocument.java
│       │   │   ├── PdfPrintAdapter.java
│       │   │   ├── SpreadsheetPdf.java
│       │   │   └── core/                   # HangulDocument, Spreadsheet, FormulaEngine, ...
│       │   └── res/
│       ├── test/                           # JVM unit tests
│       └── androidTest/                    # instrumented PDF and UI tests
├── FUNCTIONS.md                            # 116 supported spreadsheet functions
├── README.ko.md
├── THIRD_PARTY.md
└── LICENSE
```

## Supported scope

- The local Hangul renderer reads physical paper size/margins, styled paragraphs, column widths, table cells and embedded raster images. It produces a paginated PDF using Android's native PDF canvas. This is a compatibility renderer, not the Hancom layout engine: floating/wrapped object positions, row-spanning cells, advanced borders, equations, vector drawings and multi-column layouts can differ or be unsupported. Row-spanning cells are expanded into rows; headers/footers/notes are placed in the content flow. The preview displays notices about detected limitations. Verify complex documents before sharing their PDF.
- Font names are stored in the source document. The device substitutes missing fonts in preview/PDF. The renderer recalculates pagination rather than reproducing existing Hangul line segmentation. Existing HWP controls and embedded assets are retained on source-format export. Formatting a HWP text block applies to its paragraph, including its other runs. HWPX formatting applies to its run and the paragraph alignment.
- HWP before version 5, encrypted/distribution documents and range-tagged text editing are unsupported. Paragraphs containing structural controls cannot be deleted. The last paragraph of a container cannot be deleted. HWPX text nodes containing child controls are read-only. Find/replace operates on editable text runs; matches spanning separate runs are not joined.
- PDF text/ink/signatures are flattened overlays. The original PDF text is not rewritten. Every edit is baked into its checkpoint; undo restores the preceding checkpoint. Page extraction saves a chosen subset (repeat with other ranges to split a document). Rotation and image placement respect rotated crop boxes. Encrypted/restricted PDFs, some JPX images and preservation of signature validity are unsupported. Outline/page-label updates are not implemented for reordered/merged documents.
- The formula interpreter supports arithmetic, powers, percentages, comparisons, concatenation, same/cross-sheet references and bounded ranges. Functions: 116 documented functions ([support matrix](FUNCTIONS.md)). Unsupported functions show `#UNSUPPORTED(name)` rather than an invented result. Cycles, invalid references and division by zero produce explicit errors. It is a subset of Excel, not a full Excel calculation engine. Excel recalculates on reopening exports; the app does not write calculated caches.
- Excel date/number/currency/percentage display and basic style editing are supported. Custom complex formats are approximated. XLSX drawings/charts are retained but not displayed; merged cells are shown as underlying cells. Shared/array formula editing, protected sheets and Strict OOXML are unsupported. Find/replace changes values, not formula expressions. Leading-zero identifiers and numbers beyond 15 significant digits remain text.
- XLS uses JExcelAPI's BIFF8 copy writer. Unsupported legacy drawings/macros may not survive export. Verify those documents in Excel.
- Input limit: 64 MB; expanded XML packages: 128 MB / 10,000 entries; PDF layout/merge: 300 pages. A recovery snapshot is limited to 96 MB. History retains at most 20 checkpoints and trims oldest records above 192 MB; a single current checkpoint is retained. Export errors roll edits back to the preceding checkpoint. The last in-progress stroke/dialog is not committed until applied. Recovery files are stored in Android's private application files and disappear on app-data deletion/uninstall.

## Verification

Unit tests cover source-format round trips, Unicode and control preservation, HWP/HWPX styles and paragraph insertion/deletion, XLSX formatting and Excel date rules, calculated formulas/cycles/errors, durable undo/redo and failed checkpoints, XML bounds and page range validation. Android tests exercise PDF crop/rotation alignment, signatures and page management, and actual Hangul-to-PDF rendering. CI runs tests, lint, APK compilation and emulator tests. Physical-device testing remains advisable before production release.

## Version 0.3.0

- New light/dark/system appearance, rounded cards and blue accents, 48dp controls, wrapping tool groups, tablet sidebar, system/cutout/keyboard insets and restoration after window changes.
- Create blank HWP/XLSX/PDF or an XLSX budget template. Separate original snapshot, original export/restore, undo/redo and verified checkpoint saves.
- 116 spreadsheet functions: lookups, conditional aggregation, text, dates, statistics, logic, math and basic financial functions. See [FUNCTIONS.md](FUNCTIONS.md) for the exact supported subset.
- Tab-separated range copy/paste (formula references remain literal), bulk formatting/clear, new sheets, CSV values export and paginated table PDF export of the active sheet.
- Pinch/button page zoom, PDF text search/copy, configurable ink, scoped sharing and system printing with page selection.
- Saved HWP text, sheet names/sampled cells and PDF page counts are reparsed; exported provider bytes are SHA-256 checked. This verifies structure/content transfer, not complete rendering fidelity.
- API 26/30/35 CI checks narrow windows/enlarged text, tablets/dark appearance, landscape, document creation, editing, undo/redo, recreation and zoom. Screenshots accompany device reports.

This remains a compatibility editor, not a replacement for every Hancom/Excel feature. Complex HWP layout, Excel macros/charts/dynamic arrays/full-column ranges, OCR and rewriting existing PDF text are not implemented. Use exported copies and confirm important documents in their original application. The separate original can use up to 96MB in addition to the 192MB history budget.

## License

[MIT](LICENSE). Third-party libraries are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
