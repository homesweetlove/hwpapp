<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — 오프라인 Android HWP/HWPX 뷰어 및 편집기 (한글·PDF·엑셀 뷰어)

**HWP Desk**는 기기에서 **HWP, HWPX, PDF, XLSX, XLS** 파일을 열고, 보고, 편집하는 오프라인 Android 앱(Android 8.0+)입니다. 안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. 서버, 계정, API 키, 네트워크 권한이 필요 없습니다.

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **테스트 빌드 (v0.3.0):** 연결된 성공한 워크플로 실행을 열고, Artifacts에서 **HWP-Desk-debug-apk**를 다운로드한 뒤 압축을 해제하고 `app-debug.apk`를 설치하세요. GitHub 로그인이 필요할 수 있습니다. 아티팩트는 만료되므로, 더 새로운 빌드는 [Android APK 워크플로](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)를 이용하세요. 정식 서명 릴리스가 아닙니다.

## 기능

| 형식 | 보기 및 편집 | 내보내기 |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | 텍스트, 찾기/바꾸기, 글꼴, 크기, 굵게, 정렬, 문단 삽입/삭제; 표와 포함된 이미지가 있는 페이지 레이아웃 미리보기 | 원래 형식 또는 PDF |
| **PDF** | 렌더링된 페이지, 한국어 텍스트 및 잉크 주석, 크기와 배치를 지정하는 투명 서명 이미지; 페이지 회전, 삭제, 순서 변경, 병합, 추출; 텍스트 검색 및 현재 페이지 텍스트 복사 | PDF |
| **XLSX / XLS** (엑셀) | 시트 및 셀 탐색, 글꼴/크기/굵게/정렬, 일반/숫자/통화/날짜/백분율 서식; 116개 스프레드시트 함수의 수식과 계산 결과; 찾기/바꾸기 | 원래 형식, CSV, 또는 표 PDF |

- **설계상 오프라인입니다.** 매니페스트는 `INTERNET` 권한을 선언하지 않습니다. 파일은 앱에서 열거나, Android의 `VIEW` 인텐트를 통해 다른 앱에서 엽니다(PDF, HWP, HWPX, XLSX, XLS).
- **HWP/HWPX를 PDF로.** 로컬 한글 렌더러가 용지 크기, 여백, 서식이 적용된 문단, 표 열 너비, 포함된 래스터 이미지를 배치한 뒤, Android의 PDF 캔버스로 페이지가 나뉜 PDF를 작성합니다.
- **자동 저장과 실행 취소.** 완료된 편집마다 기기에 남는 비공개 체크포인트가 생성됩니다. 다시 시작한 뒤 최신 문서를 복구하거나, 최대 20개 체크포인트를 실행 취소/다시 실행하거나, 도구에서 복구 데이터를 삭제할 수 있습니다. 처음 연 파일은 별도로 보관되며, 원본 내보내기/복원을 지원합니다. 새 문서를 열면 이전 문서의 복구 기록이 바뀝니다. 파일은 Android 문서 선택기를 통해 내보냅니다.
- **새 문서.** 빈 HWP, XLSX, PDF 또는 XLSX 예산 템플릿을 만듭니다.
- **스프레드시트.** 함수 사전과 검색, 같은 시트 및 다른 시트 참조, 새 시트, 탭으로 구분된 범위 복사/붙여넣기(수식 참조는 문자 그대로 유지), 일괄 서식 및 지우기, 계산된 값의 UTF-8 BOM CSV 내보내기, 활성 시트의 페이지별 표 PDF.
- **PDF 도구.** 핀치 및 버튼 확대/축소(100–300%), 설정 가능한 잉크 색과 두께, 투명 PNG에서 서명 배치(페이지 대비 너비를 백분율로 지정한 뒤 위치를 탭), 범위로 페이지 추출(문서를 나누려면 반복).
- **공유와 인쇄.** 편집본을 공유하거나, 페이지를 선택해 시스템 인쇄를 사용합니다. 공유는 선택한 앱에만 임시 읽기 권한을 부여합니다.
- **모양.** 밝은 테마, 어두운 테마 또는 시스템 테마, 둥근 카드, 48dp 컨트롤, 줄바꿈되는 도구 그룹, 태블릿 사이드바, 시스템/컷아웃/키보드 인셋. 회전 및 창 변경 후 위치가 복원됩니다.
- **저장 검사.** 자동 저장 전에 저장된 HWP 텍스트, 시트 이름과 표본 셀, PDF 페이지 수를 다시 파싱합니다. 내보낸 제공자 바이트는 SHA-256으로 검사합니다. 이는 구조와 내용 전송을 확인하며, 완전한 렌더링 충실도를 확인하지는 않습니다.

문단이나 셀을 탭하면 편집 메뉴가 열립니다. 찾기/바꾸기, 한글 레이아웃/PDF 내보내기, PDF 페이지 및 서명 작업에는 **도구**를 사용하세요. 이미 배치한 서명을 바꾸려면 실행 취소한 뒤 다시 삽입하세요.

## 동작 방식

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

## 빠른 시작

JDK 17, Android SDK 35, Gradle 8.9가 있는 Android Studio를 사용하세요(래퍼가 8.9로 고정합니다):

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

APK는 `app/build/outputs/apk/debug/app-debug.apk`입니다.

`main`에 대한 푸시, 풀 리퀘스트, 수동 실행은 [GitHub Actions](../../actions)에서 APK를 빌드합니다. 성공한 **Android APK** 실행을 열고 **HWP-Desk-debug-apk**를 다운로드하세요. 개인 테스트용 디버그 서명 APK이며, 해당 다운로드 출처에서의 설치를 허용해야 합니다. 프로덕션 릴리스에는 직접 만든 안정적인 서명 키가 필요하며, 이 키는 절대 커밋되지 않습니다. 현재 GitHub Releases에는 서명된 프로덕션 APK가 없습니다. 프로덕션 릴리스 전에 API 26/30/35 기기 테스트와 실제 기기에서의 열기/편집/저장/다시 열기 확인을 마치고, [서드파티 재배포 의무](THIRD_PARTY.md)를 검토하세요. 서명 키나 비밀번호는 절대 커밋하지 마세요.

## 기술 스택

| 영역 | 선택 |
| --- | --- |
| 언어 | Java 17 |
| 플랫폼 | Android, minSdk 26, targetSdk / compileSdk 35 |
| 빌드 | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: 단위 테스트, lint, 디버그 APK, API 26, 30, 35 에뮬레이터 테스트 |

[THIRD_PARTY.md](THIRD_PARTY.md)를 참고하세요. 앱 코드는 MIT 라이선스입니다.

## 저장소 구조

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

## 지원 범위

- 로컬 한글 렌더러는 실제 용지 크기/여백, 서식이 적용된 문단, 열 너비, 표 셀, 포함된 래스터 이미지를 읽습니다. Android의 네이티브 PDF 캔버스로 페이지가 나뉜 PDF를 만듭니다. 이는 호환 렌더러이며 한컴 레이아웃 엔진이 아닙니다. 떠 있거나 감싸진 개체 위치, 행 병합 셀, 고급 테두리, 수식, 벡터 그림, 다단 레이아웃은 다르거나 지원되지 않을 수 있습니다. 행 병합 셀은 행으로 펼쳐지고, 머리말/꼬리말/주는 본문 흐름에 배치됩니다. 미리보기는 감지된 제한에 대한 안내를 표시합니다. 복잡한 문서는 PDF를 공유하기 전에 확인하세요.
- 글꼴 이름은 원본 문서에 저장됩니다. 기기는 미리보기/PDF에서 없는 글꼴을 대체합니다. 렌더러는 기존 한글 줄 나눔을 재현하지 않고 페이지 매김을 다시 계산합니다. 원본 형식 내보내기 시 기존 HWP 컨트롤과 포함된 자산은 유지됩니다. HWP 텍스트 블록 서식은 해당 문단에 적용되며, 그 안의 다른 run에도 적용됩니다. HWPX 서식은 해당 run과 문단 정렬에 적용됩니다.
- HWP 5 이전 버전, 암호화/배포용 문서, 영역 태그 텍스트 편집은 지원하지 않습니다. 구조 컨트롤이 있는 문단은 삭제할 수 없습니다. 컨테이너의 마지막 문단은 삭제할 수 없습니다. 자식 컨트롤이 있는 HWPX 텍스트 노드는 읽기 전용입니다. 찾기/바꾸기는 편집 가능한 텍스트 run에서 동작하며, 서로 다른 run에 걸친 일치는 이어지지 않습니다.
- PDF 텍스트/잉크/서명은 평탄화된 오버레이입니다. 원본 PDF 텍스트는 다시 작성되지 않습니다. 모든 편집은 해당 체크포인트에 반영되며, 실행 취소는 이전 체크포인트를 복원합니다. 페이지 추출은 선택한 부분 집합을 저장합니다(문서를 나누려면 다른 범위로 반복). 회전과 이미지 배치는 회전된 자르기 상자를 따릅니다. 암호화/제한된 PDF, 일부 JPX 이미지, 서명 유효성 유지는 지원하지 않습니다. 순서를 바꾸거나 병합한 문서의 개요/페이지 레이블 업데이트는 구현되어 있지 않습니다.
- 수식 해석기는 산술, 거듭제곱, 백분율, 비교, 연결, 같은/다른 시트 참조, 제한된 범위를 지원합니다. 함수: 문서화된 함수 116개([지원 표](FUNCTIONS.md)). 지원하지 않는 함수는 임의 결과 대신 `#UNSUPPORTED(name)`을 표시합니다. 순환, 잘못된 참조, 0으로 나누기는 명시적 오류를 만듭니다. Excel의 부분 집합이며 전체 Excel 계산 엔진이 아닙니다. Excel은 내보낸 파일을 다시 열 때 재계산하며, 앱은 계산된 캐시를 쓰지 않습니다.
- Excel 날짜/숫자/통화/백분율 표시와 기본 스타일 편집을 지원합니다. 복잡한 사용자 지정 서식은 근사합니다. XLSX 그림/차트는 유지되지만 표시되지 않으며, 병합 셀은 기본 셀로 표시됩니다. 공유/배열 수식 편집, 보호된 시트, Strict OOXML은 지원하지 않습니다. 찾기/바꾸기는 값을 바꾸며 수식 식은 바꾸지 않습니다. 앞자리 0이 있는 식별자와 유효 숫자 15자리를 넘는 숫자는 텍스트로 유지됩니다.
- XLS는 JExcelAPI의 BIFF8 복사 작성기를 사용합니다. 지원하지 않는 레거시 그림/매크로는 내보내기 후 남지 않을 수 있습니다. 해당 문서는 Excel에서 확인하세요.
- 입력 한도: 64 MB; 압축 해제된 XML 패키지: 128 MB / 10,000개 항목; PDF 레이아웃/병합: 300페이지. 복구 스냅샷은 96 MB로 제한됩니다. 기록은 최대 20개 체크포인트를 유지하고 192 MB를 넘으면 가장 오래된 기록부터 정리하며, 현재 체크포인트 하나는 유지합니다. 내보내기 오류는 편집을 이전 체크포인트로 되돌립니다. 진행 중인 마지막 획/대화 상자는 적용하기 전까지 커밋되지 않습니다. 복구 파일은 Android의 비공개 애플리케이션 파일에 저장되며, 앱 데이터 삭제/제거 시 사라집니다.

## 검증

단위 테스트는 원본 형식 왕복, 유니코드 및 컨트롤 보존, HWP/HWPX 스타일과 문단 삽입/삭제, XLSX 서식과 Excel 날짜 규칙, 계산된 수식/순환/오류, 지속되는 실행 취소/다시 실행과 실패한 체크포인트, XML 한도와 페이지 범위 검증을 다룹니다. Android 테스트는 PDF 자르기/회전 정렬, 서명과 페이지 관리, 실제 한글-PDF 렌더링을 실행합니다. CI는 테스트, lint, APK 컴파일, 에뮬레이터 테스트를 실행합니다. 프로덕션 릴리스 전에는 실제 기기 테스트를 권장합니다.

## 버전 0.3.0

- 새로운 밝은/어두운/시스템 모양, 둥근 카드와 파란 강조, 48dp 컨트롤, 줄바꿈되는 도구 그룹, 태블릿 사이드바, 시스템/컷아웃/키보드 인셋, 창 변경 후 복원.
- 빈 HWP/XLSX/PDF 또는 XLSX 예산 템플릿 생성. 별도의 원본 스냅샷, 원본 내보내기/복원, 실행 취소/다시 실행, 검증된 체크포인트 저장.
- 스프레드시트 함수 116개: 조회, 조건부 집계, 텍스트, 날짜, 통계, 논리, 수학, 기본 금융 함수. 정확한 지원 부분 집합은 [FUNCTIONS.md](FUNCTIONS.md)를 참고하세요.
- 탭으로 구분된 범위 복사/붙여넣기(수식 참조는 문자 그대로 유지), 일괄 서식/지우기, 새 시트, CSV 값 내보내기, 활성 시트의 페이지별 표 PDF 내보내기.
- 핀치/버튼 페이지 확대/축소, PDF 텍스트 검색/복사, 설정 가능한 잉크, 범위가 제한된 공유, 페이지 선택이 있는 시스템 인쇄.
- 저장된 HWP 텍스트, 시트 이름/표본 셀, PDF 페이지 수를 다시 파싱하고, 내보낸 제공자 바이트는 SHA-256으로 검사합니다. 이는 구조/내용 전송을 확인하며, 완전한 렌더링 충실도를 확인하지는 않습니다.
- API 26/30/35 CI는 좁은 창/큰 텍스트, 태블릿/어두운 모양, 가로 방향, 문서 생성, 편집, 실행 취소/다시 실행, 재생성, 확대/축소를 검사합니다. 기기 보고서에 스크린샷이 첨부됩니다.

이는 호환 편집기이며, 모든 한컴/Excel 기능을 대체하지는 않습니다. 복잡한 HWP 레이아웃, Excel 매크로/차트/동적 배열/전체 열 범위, OCR, 기존 PDF 텍스트 다시 쓰기는 구현되어 있지 않습니다. 내보낸 복사본을 사용하고, 중요한 문서는 원래 응용 프로그램에서 확인하세요. 별도의 원본은 192MB 기록 예산에 더해 최대 96MB를 사용할 수 있습니다.

## 라이선스

[MIT](LICENSE). 서드파티 라이브러리는 [THIRD_PARTY.md](THIRD_PARTY.md)에 정리되어 있습니다.
