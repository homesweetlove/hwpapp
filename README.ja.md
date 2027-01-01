<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — オフライン Android HWP/HWPX ビューアーおよびエディター (한글·PDF·엑셀 뷰어)

**HWP Desk** は、端末上で **HWP、HWPX、PDF、XLSX、XLS** ファイルを開き、表示し、編集するオフライン Android アプリ（Android 8.0+）です。안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. サーバー、アカウント、API キー、ネットワーク権限は不要です。

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **テストビルド (v0.3.0):** リンク先の成功したワークフロー実行を開き、Artifacts から **HWP-Desk-debug-apk** をダウンロードして解凍し、`app-debug.apk` をインストールしてください。GitHub へのサインインが必要な場合があります。アーティファクトは期限切れになるため、より新しいビルドには [Android APK ワークフロー](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml) を使用してください。これは本番署名済みリリースではありません。

## 機能

| 形式 | 表示と編集 | エクスポート |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | テキスト、検索/置換、フォント、サイズ、太字、配置、段落の挿入/削除。表と埋め込み画像を含むページレイアウトプレビュー | 元の形式または PDF |
| **PDF** | レンダリングされたページ、韓国語テキストとインク注釈、サイズと配置を指定できる透明な署名画像。ページの回転、削除、並べ替え、結合、抽出。テキスト検索と現在のページのテキストコピー | PDF |
| **XLSX / XLS** (엑셀) | シートとセルの移動、フォント/サイズ/太字/配置、標準/数値/通貨/日付/パーセント書式。116 個のスプレッドシート関数による数式と計算結果。検索/置換 | 元の形式、CSV、または表 PDF |

- **設計上オフラインです。** マニフェストは `INTERNET` 権限を宣言しません。ファイルはアプリから、または Android の `VIEW` インテントを通じて他のアプリから開きます（PDF、HWP、HWPX、XLSX、XLS）。
- **HWP/HWPX から PDF へ。** ローカルの Hangul レンダラーが用紙サイズ、余白、スタイル付き段落、表の列幅、埋め込みラスター画像を配置し、Android の PDF キャンバスでページ分割された PDF を書き出します。
- **自動保存と元に戻す。** 完了した編集ごとに、端末内の永続的なプライベートチェックポイントが作成されます。再起動後に最新の文書を復元するか、最大 20 個のチェックポイントを元に戻す/やり直すか、ツールから復元データを削除できます。最初に開いたファイルは別に保持され、原本のエクスポート/復元ができます。新しい文書を開くと、以前の文書の復元履歴は置き換わります。ファイルは Android のドキュメントピッカー経由でエクスポートされます。
- **新規文書。** 空の HWP、XLSX、PDF、または XLSX の予算テンプレートを作成します。
- **スプレッドシート。** 関数辞書と検索、同一シートおよび他シート参照、新しいシート、タブ区切りの範囲コピー/貼り付け（数式参照は文字どおり保持）、一括書式設定とクリア、計算値の UTF-8 BOM CSV エクスポート、アクティブシートのページ分割された表 PDF。
- **PDF ツール。** ピンチおよびボタンによるズーム（100–300%）、設定可能なインクの色と太さ、透明 PNG からの署名配置（ページに対する幅をパーセントで指定し、位置をタップ）、範囲によるページ抽出（文書を分割するには繰り返す）。
- **共有と印刷。** 編集済みコピーを共有するか、ページ選択付きのシステム印刷を使用します。共有は選択したアプリにのみ一時的な読み取りアクセスを付与します。
- **外観。** ライト、ダーク、またはシステムテーマ、角丸カード、48dp コントロール、折り返すツールグループ、タブレットのサイドバー、システム/カットアウト/キーボードのインセット。回転やウィンドウ変更の後に位置が復元されます。
- **保存チェック。** 自動保存の前に、保存された HWP テキスト、シート名とサンプルセル、PDF のページ数を再解析します。エクスポートされたプロバイダーのバイトは SHA-256 で検査されます。これは構造と内容の転送を検証するものであり、完全な描画忠実度を検証するものではありません。

段落またはセルをタップすると編集メニューが開きます。検索/置換、Hangul レイアウト/PDF エクスポート、PDF ページおよび署名操作には **ツール** を使用してください。すでに配置した署名を変更するには、元に戻してから再度挿入してください。

## 仕組み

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

## クイックスタート

JDK 17、Android SDK 35、Gradle 8.9 を備えた Android Studio を使用してください（ラッパーは 8.9 に固定されています）:

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

APK は `app/build/outputs/apk/debug/app-debug.apk` です。

`main` へのプッシュ、プルリクエスト、手動実行は [GitHub Actions](../../actions) で APK をビルドします。成功した **Android APK** 実行を開き、**HWP-Desk-debug-apk** をダウンロードしてください。これは個人テスト用のデバッグ署名 APK です。そのダウンロード元からのインストールを有効にしてください。本番リリースには独自の安定した署名キーが必要であり、そのキーは決してコミットされません。現在、GitHub Releases に署名済みの本番 APK はありません。本番リリースの前に、API 26/30/35 の端末テストと実機での開く/編集/保存/再度開く確認を行い、[サードパーティの再配布義務](THIRD_PARTY.md) を確認してください。署名キーやパスワードは決してコミットしないでください。

## 技術スタック

| 領域 | 選択 |
| --- | --- |
| 言語 | Java 17 |
| プラットフォーム | Android, minSdk 26, targetSdk / compileSdk 35 |
| ビルド | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: 単体テスト、lint、デバッグ APK、API 26、30、35 のエミュレーターテスト |

[THIRD_PARTY.md](THIRD_PARTY.md) を参照してください。アプリのコードは MIT ライセンスです。

## リポジトリ構成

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

## 対応範囲

- ローカルの Hangul レンダラーは、物理的な用紙サイズ/余白、スタイル付き段落、列幅、表セル、埋め込みラスター画像を読み取ります。Android のネイティブ PDF キャンバスを使ってページ分割された PDF を生成します。これは互換レンダラーであり、Hancom のレイアウトエンジンではありません。浮動/回り込みオブジェクトの位置、行結合セル、高度な罫線、数式、ベクター描画、複数段組レイアウトは異なるか、未対応の場合があります。行結合セルは行に展開され、ヘッダー/フッター/注は本文の流れに配置されます。プレビューは検出された制限についての通知を表示します。複雑な文書は PDF を共有する前に確認してください。
- フォント名は元の文書に保存されます。端末はプレビュー/PDF で不足しているフォントを代替します。レンダラーは既存の Hangul の行分割を再現せず、ページ分割を再計算します。元の形式でのエクスポートでは、既存の HWP コントロールと埋め込み資産は保持されます。HWP テキストブロックの書式設定はその段落に適用され、その中の他の run にも適用されます。HWPX の書式設定は対象の run と段落の配置に適用されます。
- バージョン 5 より前の HWP、暗号化/配布用文書、範囲タグ付きテキストの編集は未対応です。構造コントロールを含む段落は削除できません。コンテナーの最後の段落は削除できません。子コントロールを含む HWPX テキストノードは読み取り専用です。検索/置換は編集可能なテキスト run に対して動作し、別々の run にまたがる一致は結合されません。
- PDF のテキスト/インク/署名はフラット化されたオーバーレイです。元の PDF テキストは書き換えられません。すべての編集はそのチェックポイントに焼き込まれ、元に戻すと直前のチェックポイントが復元されます。ページ抽出は選択した部分集合を保存します（文書を分割するには他の範囲で繰り返します）。回転と画像配置は回転されたクロップボックスに従います。暗号化/制限付き PDF、一部の JPX 画像、署名の有効性の保持は未対応です。並べ替え/結合した文書のアウトライン/ページラベル更新は実装されていません。
- 数式インタープリターは、算術、べき乗、パーセント、比較、連結、同一/他シート参照、制限付き範囲をサポートします。関数: 文書化された関数 116 個（[サポート一覧](FUNCTIONS.md)）。未対応の関数は、作り出された結果ではなく `#UNSUPPORTED(name)` を表示します。循環、無効な参照、ゼロ除算は明示的なエラーになります。これは Excel の部分集合であり、完全な Excel 計算エンジンではありません。Excel はエクスポートを再度開いたときに再計算し、アプリは計算済みキャッシュを書き込みません。
- Excel の日付/数値/通貨/パーセント表示と基本的なスタイル編集をサポートします。複雑なカスタム書式は近似されます。XLSX の図/グラフは保持されますが表示されず、結合セルは下層のセルとして表示されます。共有/配列数式の編集、保護されたシート、Strict OOXML は未対応です。検索/置換は値を変更し、数式は変更しません。先頭ゼロの識別子と有効数字 15 桁を超える数値はテキストのまま残ります。
- XLS は JExcelAPI の BIFF8 コピーライターを使用します。未対応のレガシー図/マクロはエクスポート後に残らない場合があります。それらの文書は Excel で確認してください。
- 入力上限: 64 MB。展開された XML パッケージ: 128 MB / 10,000 エントリ。PDF レイアウト/結合: 300 ページ。復元スナップショットは 96 MB に制限されます。履歴は最大 20 個のチェックポイントを保持し、192 MB を超えると最も古い記録から削除します。現在のチェックポイント 1 つは保持されます。エクスポートエラーは編集を直前のチェックポイントに戻します。進行中の最後のストローク/ダイアログは、適用するまでコミットされません。復元ファイルは Android のプライベートアプリケーションファイルに保存され、アプリデータの削除/アンインストールで消えます。

## 検証

単体テストは、元形式のラウンドトリップ、Unicode とコントロールの保持、HWP/HWPX のスタイルと段落の挿入/削除、XLSX の書式と Excel の日付規則、計算された数式/循環/エラー、永続的な元に戻す/やり直すと失敗したチェックポイント、XML の上限とページ範囲の検証を対象とします。Android テストは、PDF のクロップ/回転の位置合わせ、署名とページ管理、実際の Hangul から PDF へのレンダリングを実行します。CI はテスト、lint、APK コンパイル、エミュレーターテストを実行します。本番リリースの前には実機テストを推奨します。

## バージョン 0.3.0

- 新しいライト/ダーク/システム外観、角丸カードと青のアクセント、48dp コントロール、折り返すツールグループ、タブレットのサイドバー、システム/カットアウト/キーボードのインセット、ウィンドウ変更後の復元。
- 空の HWP/XLSX/PDF または XLSX 予算テンプレートの作成。別の原本スナップショット、原本のエクスポート/復元、元に戻す/やり直す、検証済みチェックポイント保存。
- スプレッドシート関数 116 個: 検索、条件付き集計、テキスト、日付、統計、論理、数学、基本的な財務関数。正確な対応部分集合は [FUNCTIONS.md](FUNCTIONS.md) を参照してください。
- タブ区切りの範囲コピー/貼り付け（数式参照は文字どおり保持）、一括書式設定/クリア、新しいシート、CSV 値のエクスポート、アクティブシートのページ分割された表 PDF エクスポート。
- ピンチ/ボタンによるページズーム、PDF テキスト検索/コピー、設定可能なインク、範囲を限定した共有、ページ選択付きのシステム印刷。
- 保存された HWP テキスト、シート名/サンプルセル、PDF のページ数を再解析し、エクスポートされたプロバイダーのバイトは SHA-256 で検査されます。これは構造/内容の転送を検証するものであり、完全な描画忠実度を検証するものではありません。
- API 26/30/35 の CI は、狭いウィンドウ/拡大テキスト、タブレット/ダーク外観、横向き、文書作成、編集、元に戻す/やり直す、再作成、ズームを検査します。端末レポートにはスクリーンショットが添付されます。

これは互換エディターであり、すべての Hancom/Excel 機能の置き換えではありません。複雑な HWP レイアウト、Excel のマクロ/グラフ/動的配列/列全体の範囲、OCR、既存の PDF テキストの書き換えは実装されていません。エクスポートしたコピーを使用し、重要な文書は元のアプリケーションで確認してください。別の原本は、192MB の履歴予算に加えて最大 96MB を使用できます。

## ライセンス

[MIT](LICENSE)。サードパーティライブラリは [THIRD_PARTY.md](THIRD_PARTY.md) に記載されています。
