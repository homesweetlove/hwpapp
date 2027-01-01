<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — Offline-Android-HWP/HWPX-Viewer und -Editor (한글·PDF·엑셀 뷰어)

**HWP Desk** ist eine Offline-Android-App (Android 8.0+), die **HWP-, HWPX-, PDF-, XLSX- und XLS**-Dateien auf dem Gerät öffnet, anzeigt und bearbeitet. 안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. Kein Server, kein Konto, kein API-Schlüssel und keine Netzwerkberechtigung.

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **Test-Build (v0.3.0):** Öffnen Sie den verlinkten erfolgreichen Workflow-Lauf, laden Sie **HWP-Desk-debug-apk** unter Artifacts herunter, entpacken Sie die Datei und installieren Sie `app-debug.apk`. Eine GitHub-Anmeldung kann erforderlich sein. Artefakte laufen ab; für neuere Builds verwenden Sie den [Android-APK-Workflow](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml). Dies ist keine produktionsseitig signierte Veröffentlichung.

## Funktionen

| Format | Anzeigen und bearbeiten | Export |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | Text, Suchen/Ersetzen, Schriftart, Größe, Fett, Ausrichtung, Absätze einfügen/löschen; Seitenlayout-Vorschau mit Tabellen und eingebetteten Bildern | Originalformat oder PDF |
| **PDF** | Gerenderte Seiten, koreanischer Text und Tintenannotationen, transparente Signaturbilder mit Größe und Platzierung; Seiten drehen, löschen, neu anordnen, zusammenführen und extrahieren; Textsuche und Kopieren des Texts der aktuellen Seite | PDF |
| **XLSX / XLS** (엑셀) | Blatt- und Zellnavigation, Schriftart/Größe/Fett/Ausrichtung, allgemeine/Zahlen-/Währungs-/Datums-/Prozentformatierung; Formeln und berechnete Ergebnisse aus 116 Tabellenfunktionen; Suchen/Ersetzen | Originalformat, CSV oder Tabellen-PDF |

- **Offline by Design.** Das Manifest deklariert keine `INTERNET`-Berechtigung. Dateien werden aus der App oder über den Android-`VIEW`-Intent aus einer anderen App geöffnet (PDF, HWP, HWPX, XLSX, XLS).
- **HWP/HWPX nach PDF.** Ein lokaler Hangul-Renderer legt Papiergröße, Ränder, formatierte Absätze, Tabellenspaltenbreiten und eingebettete Rasterbilder fest und schreibt anschließend mit der PDF-Canvas von Android ein paginiertes PDF.
- **Automatisches Speichern und Rückgängig.** Jede abgeschlossene Bearbeitung erzeugt einen dauerhaften privaten Prüfpunkt auf dem Gerät. Stellen Sie nach einem Neustart das letzte Dokument wieder her, machen Sie bis zu 20 Prüfpunkte rückgängig/wiederholen Sie sie, oder löschen Sie Wiederherstellungsdaten unter Werkzeuge. Die ursprünglich geöffnete Datei wird separat aufbewahrt, mit Originalexport/-wiederherstellung. Das Öffnen eines neuen Dokuments ersetzt den Wiederherstellungsverlauf des vorherigen Dokuments. Dateien werden über die Dokumentauswahl von Android exportiert.
- **Neue Dokumente.** Erstellen Sie ein leeres HWP, XLSX oder PDF oder eine XLSX-Budgetvorlage.
- **Tabellenkalkulation.** Funktionsverzeichnis und Suche, Bezüge auf dasselbe Blatt und auf andere Blätter, neue Blätter, tabulatorgetrenntes Kopieren/Einfügen von Bereichen (Formelbezüge bleiben wörtlich), Massenformatierung und Löschen, UTF-8-BOM-CSV-Export berechneter Werte sowie ein paginiertes Tabellen-PDF des aktiven Blatts.
- **PDF-Werkzeuge.** Zoom per Pinch und Schaltflächen (100–300%), konfigurierbare Tintenfarbe und -stärke, Signaturplatzierung aus einem transparenten PNG (Breite als Prozentsatz der Seite, dann auf die Position tippen), Seitenextraktion nach Bereich (wiederholen, um ein Dokument zu teilen).
- **Teilen und Drucken.** Teilen Sie eine bearbeitete Kopie oder verwenden Sie den Systemdruck mit Seitenauswahl. Beim Teilen wird nur der gewählten App vorübergehender Lesezugriff gewährt.
- **Erscheinungsbild.** Helles, dunkles oder Systemdesign, abgerundete Karten, 48dp-Steuerelemente, umbrechende Werkzeuggruppen, Tablet-Seitenleiste sowie System-/Aussparungs-/Tastatur-Insets. Die Position wird nach Drehung und Fensteränderungen wiederhergestellt.
- **Speicherprüfungen.** Vor dem automatischen Speichern werden gespeicherter HWP-Text, Blattnamen und Stichprobenzellen sowie PDF-Seitenzahlen erneut geparst. Exportierte Provider-Bytes werden per SHA-256 geprüft. Dies prüft Struktur und Inhaltsübertragung, nicht die vollständige Wiedergabetreue.

Tippen Sie auf einen Absatz oder eine Zelle, um das Bearbeitungsmenü zu öffnen. Verwenden Sie **Werkzeuge** für Suchen/Ersetzen, Hangul-Layout/PDF-Export oder PDF-Seiten- und Signaturvorgänge. Um eine bereits platzierte Signatur zu ändern, machen Sie den Schritt rückgängig und fügen Sie sie erneut ein.

## Funktionsweise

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

## Schnellstart

Verwenden Sie Android Studio mit JDK 17, Android SDK 35 und Gradle 8.9 (der Wrapper pinnt 8.9):

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

Das APK liegt unter `app/build/outputs/apk/debug/app-debug.apk`.

Pushes nach `main`, Pull Requests und manuelle Läufe erstellen das APK in [GitHub Actions](../../actions). Öffnen Sie einen erfolgreichen **Android APK**-Lauf und laden Sie **HWP-Desk-debug-apk** herunter. Dies ist ein debug-signiertes APK für persönliche Tests; aktivieren Sie die Installation aus dieser Downloadquelle. Eine Produktionsveröffentlichung benötigt Ihren eigenen stabilen Signaturschlüssel, der niemals committet wird. Derzeit gibt es kein signiertes Produktions-APK in GitHub Releases. Bestätigen Sie vor einer Produktionsveröffentlichung die Gerätetests für API 26/30/35 und die Prüfungen Öffnen/Bearbeiten/Speichern/erneut Öffnen auf einem physischen Gerät, und prüfen Sie die [Weitergabepflichten für Drittanbieter](THIRD_PARTY.md). Committen Sie niemals Signaturschlüssel oder Passwörter.

## Technologie-Stack

| Bereich | Wahl |
| --- | --- |
| Sprache | Java 17 |
| Plattform | Android, minSdk 26, targetSdk / compileSdk 35 |
| Build | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: Unit-Tests, lint, Debug-APK, Emulatortests auf API 26, 30 und 35 |

Siehe [THIRD_PARTY.md](THIRD_PARTY.md). Der App-Code steht unter der MIT-Lizenz.

## Repository-Struktur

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

## Unterstützter Umfang

- Der lokale Hangul-Renderer liest physische Papiergröße/Ränder, formatierte Absätze, Spaltenbreiten, Tabellenzellen und eingebettete Rasterbilder. Er erzeugt mit der nativen PDF-Canvas von Android ein paginiertes PDF. Dies ist ein Kompatibilitätsrenderer, nicht die Hancom-Layout-Engine: Positionen schwebender/umflossener Objekte, zeilenübergreifende Zellen, erweiterte Rahmen, Gleichungen, Vektorzeichnungen und mehrspaltige Layouts können abweichen oder nicht unterstützt sein. Zeilenübergreifende Zellen werden in Zeilen aufgelöst; Kopf-/Fußzeilen/Notizen werden in den Inhaltsfluss gesetzt. Die Vorschau zeigt Hinweise zu erkannten Einschränkungen. Prüfen Sie komplexe Dokumente, bevor Sie deren PDF teilen.
- Schriftnamen werden im Quelldokument gespeichert. Das Gerät ersetzt fehlende Schriften in Vorschau/PDF. Der Renderer berechnet die Paginierung neu, statt die vorhandene Hangul-Zeilentrennung wiederzugeben. Vorhandene HWP-Steuerelemente und eingebettete Assets bleiben beim Export im Quellformat erhalten. Die Formatierung eines HWP-Textblocks gilt für dessen Absatz, einschließlich seiner anderen Runs. Die HWPX-Formatierung gilt für dessen Run und die Absatzausrichtung.
- HWP vor Version 5, verschlüsselte/Verteilungsdokumente und die Bearbeitung von Text mit Bereichsmarkierungen werden nicht unterstützt. Absätze mit strukturellen Steuerelementen können nicht gelöscht werden. Der letzte Absatz eines Containers kann nicht gelöscht werden. HWPX-Textknoten mit untergeordneten Steuerelementen sind schreibgeschützt. Suchen/Ersetzen arbeitet auf bearbeitbaren Text-Runs; Treffer über getrennte Runs hinweg werden nicht zusammengeführt.
- PDF-Text/Tinte/Signaturen sind abgeflachte Überlagerungen. Der ursprüngliche PDF-Text wird nicht neu geschrieben. Jede Bearbeitung wird in ihren Prüfpunkt übernommen; Rückgängig stellt den vorherigen Prüfpunkt wieder her. Die Seitenextraktion speichert eine gewählte Teilmenge (mit anderen Bereichen wiederholen, um ein Dokument zu teilen). Drehung und Bildplatzierung berücksichtigen gedrehte Zuschneiderahmen. Verschlüsselte/eingeschränkte PDFs, einige JPX-Bilder und die Erhaltung der Signaturgültigkeit werden nicht unterstützt. Aktualisierungen von Gliederung/Seitenbeschriftungen für neu angeordnete/zusammengeführte Dokumente sind nicht implementiert.
- Der Formelinterpreter unterstützt Arithmetik, Potenzen, Prozentsätze, Vergleiche, Verkettung, Bezüge auf dasselbe/andere Blätter und begrenzte Bereiche. Funktionen: 116 dokumentierte Funktionen ([Unterstützungsmatrix](FUNCTIONS.md)). Nicht unterstützte Funktionen zeigen `#UNSUPPORTED(name)` statt eines erfundenen Ergebnisses. Zyklen, ungültige Bezüge und Division durch null erzeugen explizite Fehler. Es handelt sich um eine Teilmenge von Excel, nicht um eine vollständige Excel-Berechnungsengine. Excel berechnet Exporte beim erneuten Öffnen neu; die App schreibt keine berechneten Caches.
- Excel-Anzeige von Datum/Zahl/Währung/Prozent und grundlegende Stilbearbeitung werden unterstützt. Komplexe benutzerdefinierte Formate werden angenähert. XLSX-Zeichnungen/Diagramme bleiben erhalten, werden aber nicht angezeigt; verbundene Zellen werden als zugrunde liegende Zellen dargestellt. Bearbeitung gemeinsamer/Array-Formeln, geschützte Blätter und Strict OOXML werden nicht unterstützt. Suchen/Ersetzen ändert Werte, nicht Formelausdrücke. Bezeichner mit führenden Nullen und Zahlen mit mehr als 15 signifikanten Stellen bleiben Text.
- XLS verwendet den BIFF8-Kopierschreiber von JExcelAPI. Nicht unterstützte Legacy-Zeichnungen/Makros überstehen den Export möglicherweise nicht. Prüfen Sie diese Dokumente in Excel.
- Eingabelimit: 64 MB; expandierte XML-Pakete: 128 MB / 10,000 Einträge; PDF-Layout/Zusammenführen: 300 Seiten. Ein Wiederherstellungs-Snapshot ist auf 96 MB begrenzt. Der Verlauf behält höchstens 20 Prüfpunkte und kürzt die ältesten Einträge oberhalb von 192 MB; ein einzelner aktueller Prüfpunkt bleibt erhalten. Exportfehler setzen Bearbeitungen auf den vorherigen Prüfpunkt zurück. Der letzte laufende Strich/Dialog wird erst nach dem Anwenden übernommen. Wiederherstellungsdateien liegen in den privaten Anwendungsdateien von Android und verschwinden beim Löschen der App-Daten/Deinstallieren.

## Verifizierung

Unit-Tests decken Roundtrips im Quellformat, Unicode- und Steuerzeichenerhaltung, HWP/HWPX-Stile und Einfügen/Löschen von Absätzen, XLSX-Formatierung und Excel-Datumsregeln, berechnete Formeln/Zyklen/Fehler, dauerhaftes Rückgängig/Wiederholen und fehlgeschlagene Prüfpunkte, XML-Grenzen und Seitenbereichsvalidierung ab. Android-Tests prüfen PDF-Zuschnitt-/Drehungsausrichtung, Signaturen und Seitenverwaltung sowie das tatsächliche Hangul-zu-PDF-Rendering. CI führt Tests, lint, APK-Kompilierung und Emulatortests aus. Tests auf einem physischen Gerät bleiben vor einer Produktionsveröffentlichung ratsam.

## Version 0.3.0

- Neues helles/dunkles/System-Erscheinungsbild, abgerundete Karten und blaue Akzente, 48dp-Steuerelemente, umbrechende Werkzeuggruppen, Tablet-Seitenleiste, System-/Aussparungs-/Tastatur-Insets und Wiederherstellung nach Fensteränderungen.
- Leeres HWP/XLSX/PDF oder eine XLSX-Budgetvorlage erstellen. Separater Original-Snapshot, Originalexport/-wiederherstellung, Rückgängig/Wiederholen und geprüfte Prüfpunkt-Speicherungen.
- 116 Tabellenfunktionen: Nachschlagen, bedingte Aggregation, Text, Daten, Statistik, Logik, Mathematik und grundlegende Finanzfunktionen. Die genaue unterstützte Teilmenge finden Sie in [FUNCTIONS.md](FUNCTIONS.md).
- Tabulatorgetrenntes Kopieren/Einfügen von Bereichen (Formelbezüge bleiben wörtlich), Massenformatierung/Löschen, neue Blätter, CSV-Werteexport und paginierter Tabellen-PDF-Export des aktiven Blatts.
- Seitenzoom per Pinch/Schaltflächen, PDF-Textsuche/-kopie, konfigurierbare Tinte, eingeschränktes Teilen und Systemdruck mit Seitenauswahl.
- Gespeicherter HWP-Text, Blattnamen/Stichprobenzellen und PDF-Seitenzahlen werden erneut geparst; exportierte Provider-Bytes werden per SHA-256 geprüft. Dies prüft Struktur/Inhaltsübertragung, nicht die vollständige Wiedergabetreue.
- CI-Prüfungen für API 26/30/35 umfassen schmale Fenster/vergrößerten Text, Tablets/dunkles Erscheinungsbild, Querformat, Dokumenterstellung, Bearbeitung, Rückgängig/Wiederholen, Neuerstellung und Zoom. Screenshots begleiten die Geräteberichte.

Dies bleibt ein Kompatibilitätseditor und kein Ersatz für jede Hancom-/Excel-Funktion. Komplexes HWP-Layout, Excel-Makros/Diagramme/dynamische Arrays/ganze Spaltenbereiche, OCR und das Umschreiben vorhandenen PDF-Texts sind nicht implementiert. Verwenden Sie exportierte Kopien und bestätigen Sie wichtige Dokumente in ihrer Originalanwendung. Das separate Original kann zusätzlich zum Verlaufsbudget von 192MB bis zu 96MB belegen.

## Lizenz

[MIT](LICENSE). Drittanbieterbibliotheken sind in [THIRD_PARTY.md](THIRD_PARTY.md) aufgeführt.
