<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — 离线 Android HWP/HWPX 查看器与编辑器 (한글·PDF·엑셀 뷰어)

**HWP Desk** 是一款离线 Android 应用（Android 8.0+），可在设备上打开、查看和编辑 **HWP、HWPX、PDF、XLSX 和 XLS** 文件。안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. 无需服务器、账户、API 密钥或网络权限。

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **测试构建 (v0.3.0)：** 打开所链接的成功工作流运行，在 Artifacts 下下载 **HWP-Desk-debug-apk**，解压后安装 `app-debug.apk`。可能需要登录 GitHub。构件会过期；如需更新的构建，请使用 [Android APK 工作流](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)。这不是生产签名发布版。

## 功能

| 格式 | 查看与编辑 | 导出 |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | 文本、查找/替换、字体、大小、加粗、对齐、插入/删除段落；带表格和嵌入图像的页面布局预览 | 原始格式或 PDF |
| **PDF** | 渲染页面、韩文文本和墨迹批注、可设置大小与位置的透明签名图像；旋转、删除、重排、合并和提取页面；文本搜索和复制当前页文本 | PDF |
| **XLSX / XLS** (엑셀) | 工作表和单元格导航、字体/大小/加粗/对齐、常规/数字/货币/日期/百分比格式；来自 116 个电子表格函数的公式和计算结果；查找/替换 | 原始格式、CSV 或表格 PDF |

- **按设计离线运行。** 清单未声明 `INTERNET` 权限。文件可从本应用打开，也可通过 Android 的 `VIEW` intent 从其他应用打开（PDF、HWP、HWPX、XLSX、XLS）。
- **HWP/HWPX 转 PDF。** 本地 Hangul 渲染器会排版纸张大小、页边距、带样式的段落、表格列宽和嵌入的光栅图像，然后使用 Android 的 PDF 画布写出分页 PDF。
- **自动保存与撤销。** 每次完成的编辑都会创建持久的设备内私有检查点。重启后可恢复最新文档，最多撤销/重做 20 个检查点，或从工具中删除恢复数据。最初打开的文件会单独保留，并支持导出/还原原始文件。打开新文档会替换上一文档的恢复历史。文件通过 Android 文档选择器导出。
- **新建文档。** 创建空白 HWP、XLSX 或 PDF，或创建 XLSX 预算模板。
- **电子表格。** 函数词典与搜索、同表和跨表引用、新建工作表、以制表符分隔的区域复制/粘贴（公式引用保持原样）、批量设置格式和清除、计算值的 UTF-8 BOM CSV 导出，以及当前工作表的分页表格 PDF。
- **PDF 工具。** 捏合和按钮缩放（100–300%）、可配置的墨迹颜色和粗细、从透明 PNG 放置签名（宽度为页面百分比，然后点按位置）、按范围提取页面（重复操作可拆分文档）。
- **分享与打印。** 分享已编辑副本，或使用带页面选择的系统打印。分享仅向所选应用授予临时读取权限。
- **外观。** 浅色、深色或系统主题、圆角卡片、48dp 控件、可换行的工具组、平板侧边栏，以及系统/挖孔/键盘边衬。旋转和窗口变化后会恢复位置。
- **保存检查。** 自动保存前会重新解析已保存的 HWP 文本、工作表名称和抽样单元格，以及 PDF 页数。导出的提供程序字节会进行 SHA-256 校验。这验证的是结构和内容传输，而不是完整的渲染保真度。

点按段落或单元格可打开其编辑菜单。查找/替换、Hangul 布局/PDF 导出，或 PDF 页面与签名操作，请使用 **工具**。若要更改已放置的签名，请撤销后重新插入。

## 工作原理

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

## 快速开始

请使用配备 JDK 17、Android SDK 35 和 Gradle 8.9 的 Android Studio（wrapper 固定为 8.9）：

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

推送到 `main`、拉取请求和手动运行会在 [GitHub Actions](../../actions) 中构建 APK。打开一次成功的 **Android APK** 运行并下载 **HWP-Desk-debug-apk**。这是用于个人测试的调试签名 APK；请允许从该下载来源安装。生产发布需要你自己的稳定签名密钥，该密钥绝不会被提交。目前 GitHub Releases 中没有已签名的生产 APK。生产发布前，请确认 API 26/30/35 设备测试以及真机上的打开/编辑/保存/重新打开检查，并审阅 [第三方再分发义务](THIRD_PARTY.md)。切勿提交签名密钥或密码。

## 技术栈

| 领域 | 选择 |
| --- | --- |
| 语言 | Java 17 |
| 平台 | Android, minSdk 26, targetSdk / compileSdk 35 |
| 构建 | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: 单元测试、lint、调试 APK、API 26、30 和 35 上的模拟器测试 |

请参阅 [THIRD_PARTY.md](THIRD_PARTY.md)。应用代码采用 MIT 许可证。

## 仓库结构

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

## 支持范围

- 本地 Hangul 渲染器会读取实际纸张大小/页边距、带样式的段落、列宽、表格单元格和嵌入的光栅图像。它使用 Android 原生 PDF 画布生成分页 PDF。这是兼容渲染器，不是 Hancom 布局引擎：浮动/环绕对象位置、跨行单元格、高级边框、公式、矢量图形和多栏布局可能不同或不受支持。跨行单元格会展开为多行；页眉/页脚/注释会放入正文流。预览会显示检测到的限制说明。分享复杂文档的 PDF 前请先核对。
- 字体名称存储在源文档中。设备会在预览/PDF 中替换缺失字体。渲染器会重新计算分页，而不是复现现有的 Hangul 分行。按源格式导出时会保留现有 HWP 控件和嵌入资源。对 HWP 文本块设置格式会应用于其段落，包括其中的其他 run。HWPX 格式会应用于其 run 以及段落对齐。
- 不支持 HWP 第 5 版之前的版本、加密/分发文档以及带范围标记的文本编辑。包含结构控件的段落无法删除。容器的最后一个段落无法删除。包含子控件的 HWPX 文本节点为只读。查找/替换作用于可编辑文本 run；跨越不同 run 的匹配不会合并。
- PDF 文本/墨迹/签名是扁平化叠加层。原始 PDF 文本不会被改写。每次编辑都会写入其检查点；撤销会恢复上一检查点。页面提取会保存所选子集（用其他范围重复操作可拆分文档）。旋转和图像放置会遵循已旋转的裁剪框。不支持加密/受限 PDF、部分 JPX 图像以及保持签名有效性。尚未实现重排/合并文档的大纲/页标签更新。
- 公式解释器支持算术、乘方、百分比、比较、连接、同表/跨表引用和有界区域。函数：116 个已记录函数（[支持矩阵](FUNCTIONS.md)）。不受支持的函数会显示 `#UNSUPPORTED(name)`，而不是编造结果。循环、无效引用和除以零会产生明确错误。它是 Excel 的子集，不是完整的 Excel 计算引擎。Excel 会在重新打开导出文件时重新计算；本应用不会写入计算缓存。
- 支持 Excel 日期/数字/货币/百分比显示和基本样式编辑。复杂的自定义格式会近似显示。XLSX 图形/图表会保留但不显示；合并单元格显示为底层单元格。不支持共享/数组公式编辑、受保护工作表和 Strict OOXML。查找/替换更改的是值，而不是公式表达式。带前导零的标识符以及超过 15 位有效数字的数字会保持为文本。
- XLS 使用 JExcelAPI 的 BIFF8 复制写入器。不受支持的旧版图形/宏可能无法在导出后保留。请在 Excel 中核对这些文档。
- 输入上限：64 MB；展开后的 XML 包：128 MB / 10,000 个条目；PDF 排版/合并：300 页。恢复快照上限为 96 MB。历史最多保留 20 个检查点，超过 192 MB 时从最旧记录开始裁剪；会保留一个当前检查点。导出错误会将编辑回滚到上一检查点。最后一次进行中的笔画/对话框在应用之前不会提交。恢复文件存储在 Android 的私有应用文件中，删除应用数据/卸载后会消失。

## 验证

单元测试覆盖源格式往返、Unicode 和控件保留、HWP/HWPX 样式与段落插入/删除、XLSX 格式和 Excel 日期规则、计算后的公式/循环/错误、持久撤销/重做和失败的检查点、XML 边界和页面范围验证。Android 测试会检查 PDF 裁剪/旋转对齐、签名和页面管理，以及实际的 Hangul 到 PDF 渲染。CI 会运行测试、lint、APK 编译和模拟器测试。生产发布前仍建议进行真机测试。

## 版本 0.3.0

- 新的浅色/深色/系统外观、圆角卡片和蓝色强调、48dp 控件、可换行的工具组、平板侧边栏、系统/挖孔/键盘边衬，以及窗口变化后的恢复。
- 创建空白 HWP/XLSX/PDF 或 XLSX 预算模板。独立的原始快照、原始导出/还原、撤销/重做以及经过验证的检查点保存。
- 116 个电子表格函数：查找、条件聚合、文本、日期、统计、逻辑、数学和基本财务函数。确切支持的子集见 [FUNCTIONS.md](FUNCTIONS.md)。
- 以制表符分隔的区域复制/粘贴（公式引用保持原样）、批量设置格式/清除、新建工作表、CSV 值导出，以及当前工作表的分页表格 PDF 导出。
- 捏合/按钮页面缩放、PDF 文本搜索/复制、可配置墨迹、限定范围的分享，以及带页面选择的系统打印。
- 会重新解析已保存的 HWP 文本、工作表名称/抽样单元格和 PDF 页数；导出的提供程序字节会进行 SHA-256 校验。这验证的是结构/内容传输，而不是完整的渲染保真度。
- API 26/30/35 CI 会检查窄窗口/放大文本、平板/深色外观、横屏、文档创建、编辑、撤销/重做、重建和缩放。设备报告附有屏幕截图。

这仍然是兼容编辑器，并不能替代每一项 Hancom/Excel 功能。尚未实现复杂 HWP 布局、Excel 宏/图表/动态数组/整列区域、OCR 以及改写现有 PDF 文本。请使用导出的副本，并在原始应用程序中确认重要文档。独立原始文件最多可额外占用 96MB，另加 192MB 历史预算。

## 许可证

[MIT](LICENSE)。第三方库列于 [THIRD_PARTY.md](THIRD_PARTY.md)。
