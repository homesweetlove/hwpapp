<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# HWP Desk — Visor y editor HWP/HWPX sin conexión para Android (한글·PDF·엑셀 뷰어)

**HWP Desk** es una aplicación Android sin conexión (Android 8.0+) que abre, visualiza y edita archivos **HWP, HWPX, PDF, XLSX y XLS** en el dispositivo. 안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. No requiere servidor, cuenta, clave de API ni permiso de red.

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **Compilación de prueba (v0.3.0):** Abra la ejecución correcta del flujo de trabajo enlazado, descargue **HWP-Desk-debug-apk** en Artifacts, descomprímalo e instale `app-debug.apk`. Puede ser necesario iniciar sesión en GitHub. Los artefactos caducan; para compilaciones más recientes use el [flujo de trabajo Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml). Esta no es una versión firmada para producción.

## Funciones

| Formato | Ver y editar | Exportar |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | Texto, buscar/reemplazar, fuente, tamaño, negrita, alineación, insertar/eliminar párrafos; vista previa del diseño de página con tablas e imágenes incrustadas | Formato original o PDF |
| **PDF** | Páginas renderizadas, texto en coreano y anotaciones de tinta, imágenes de firma transparentes con tamaño y colocación; rotar, eliminar, reordenar, combinar y extraer páginas; búsqueda de texto y copia del texto de la página actual | PDF |
| **XLSX / XLS** (엑셀) | Navegación por hojas y celdas, fuente/tamaño/negrita/alineación, formato general/número/moneda/fecha/porcentaje; fórmulas y resultados calculados de 116 funciones de hoja de cálculo; buscar/reemplazar | Formato original, CSV o PDF de tabla |

- **Sin conexión por diseño.** El manifiesto no declara el permiso `INTERNET`. Los archivos se abren desde la aplicación o desde otra aplicación mediante el intent `VIEW` de Android (PDF, HWP, HWPX, XLSX, XLS).
- **HWP/HWPX a PDF.** Un renderizador Hangul local dispone el tamaño del papel, los márgenes, los párrafos con estilo, el ancho de las columnas de tabla y las imágenes rasterizadas incrustadas, y luego escribe un PDF paginado con el lienzo PDF de Android.
- **Guardado automático y deshacer.** Cada edición completada crea un punto de control privado y persistente en el dispositivo. Recupere el documento más reciente tras reiniciar, deshaga/rehaga hasta 20 puntos de control o elimine los datos de recuperación desde Herramientas. El archivo abierto originalmente se conserva por separado, con exportación/restauración del original. Abrir un documento nuevo reemplaza el historial de recuperación del documento anterior. Los archivos se exportan mediante el selector de documentos de Android.
- **Documentos nuevos.** Cree un HWP, XLSX o PDF en blanco, o una plantilla de presupuesto XLSX.
- **Hojas de cálculo.** Diccionario y búsqueda de funciones, referencias a la misma hoja y a otras hojas, hojas nuevas, copiar/pegar de rangos separados por tabulaciones (las referencias de fórmula permanecen literales), formato y borrado masivos, exportación CSV UTF-8 BOM de valores calculados y un PDF de tabla paginado de la hoja activa.
- **Herramientas PDF.** Zoom por pellizco y botones (100–300%), color y grosor de tinta configurables, colocación de firma desde un PNG transparente (ancho como porcentaje de la página y luego toque la ubicación), extracción de páginas por rango (repita para dividir un documento).
- **Compartir e imprimir.** Comparta una copia editada o use la impresión del sistema con selección de páginas. Compartir concede acceso de lectura temporal solo a la aplicación elegida.
- **Apariencia.** Tema claro, oscuro o del sistema, tarjetas redondeadas, controles de 48dp, grupos de herramientas con ajuste de línea, barra lateral en tabletas e insets de sistema/recorte/teclado. La posición se restaura tras la rotación y los cambios de ventana.
- **Comprobaciones de guardado.** Antes del guardado automático, se vuelven a analizar el texto HWP guardado, los nombres de hoja y celdas muestreadas, y el recuento de páginas PDF. Los bytes exportados del proveedor se comprueban con SHA-256. Esto verifica la estructura y la transferencia de contenido, no la fidelidad completa del renderizado.

Toque un párrafo o una celda para abrir su menú de edición. Use **Herramientas** para buscar/reemplazar, el diseño Hangul/exportación a PDF o las operaciones de páginas y firmas PDF. Para cambiar una firma ya colocada, deshaga e insértela de nuevo.

## Cómo funciona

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

## Inicio rápido

Use Android Studio con JDK 17, Android SDK 35 y Gradle 8.9 (el wrapper fija 8.9):

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

El APK está en `app/build/outputs/apk/debug/app-debug.apk`.

Los envíos a `main`, las solicitudes de extracción y las ejecuciones manuales compilan el APK en [GitHub Actions](../../actions). Abra una ejecución correcta de **Android APK** y descargue **HWP-Desk-debug-apk**. Este es un APK firmado en modo de depuración para pruebas personales; habilite la instalación desde esa fuente de descarga. Una versión de producción necesita su propia clave de firma estable, que nunca se confirma en el repositorio. Actualmente no hay un APK de producción firmado en GitHub Releases. Antes de una versión de producción, confirme las pruebas en dispositivos API 26/30/35 y las comprobaciones de abrir/editar/guardar/volver a abrir en un dispositivo físico, y revise las [obligaciones de redistribución de terceros](THIRD_PARTY.md). Nunca confirme claves de firma ni contraseñas.

## Pila tecnológica

| Área | Elección |
| --- | --- |
| Lenguaje | Java 17 |
| Plataforma | Android, minSdk 26, targetSdk / compileSdk 35 |
| Compilación | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions: pruebas unitarias, lint, APK de depuración, pruebas en emulador en API 26, 30 y 35 |

Consulte [THIRD_PARTY.md](THIRD_PARTY.md). El código de la aplicación tiene licencia MIT.

## Estructura del repositorio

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

## Alcance admitido

- El renderizador Hangul local lee el tamaño/márgenes físicos del papel, los párrafos con estilo, el ancho de columnas, las celdas de tabla y las imágenes rasterizadas incrustadas. Produce un PDF paginado con el lienzo PDF nativo de Android. Es un renderizador de compatibilidad, no el motor de diseño de Hancom: las posiciones de objetos flotantes/con ajuste, las celdas que abarcan filas, los bordes avanzados, las ecuaciones, los dibujos vectoriales y los diseños de varias columnas pueden diferir o no estar admitidos. Las celdas que abarcan filas se expanden en filas; los encabezados/pies/notas se colocan en el flujo del contenido. La vista previa muestra avisos sobre las limitaciones detectadas. Verifique los documentos complejos antes de compartir su PDF.
- Los nombres de fuente se almacenan en el documento de origen. El dispositivo sustituye las fuentes que faltan en la vista previa/PDF. El renderizador recalcula la paginación en lugar de reproducir la segmentación de líneas Hangul existente. Los controles HWP existentes y los recursos incrustados se conservan al exportar en el formato de origen. Aplicar formato a un bloque de texto HWP se aplica a su párrafo, incluidos sus otros runs. El formato HWPX se aplica a su run y a la alineación del párrafo.
- No se admiten HWP anteriores a la versión 5, documentos cifrados/de distribución ni la edición de texto con etiquetas de rango. No se pueden eliminar los párrafos que contienen controles estructurales. No se puede eliminar el último párrafo de un contenedor. Los nodos de texto HWPX que contienen controles secundarios son de solo lectura. Buscar/reemplazar opera sobre runs de texto editables; las coincidencias que abarcan runs distintos no se unen.
- El texto/tinta/firmas PDF son superposiciones aplanadas. El texto PDF original no se reescribe. Cada edición se incorpora a su punto de control; deshacer restaura el punto de control anterior. La extracción de páginas guarda un subconjunto elegido (repita con otros rangos para dividir un documento). La rotación y la colocación de imágenes respetan los cuadros de recorte rotados. No se admiten PDF cifrados/restringidos, algunas imágenes JPX ni la conservación de la validez de la firma. No están implementadas las actualizaciones de esquema/etiquetas de página para documentos reordenados/combinados.
- El intérprete de fórmulas admite aritmética, potencias, porcentajes, comparaciones, concatenación, referencias a la misma hoja o a otras hojas y rangos acotados. Funciones: 116 funciones documentadas ([matriz de soporte](FUNCTIONS.md)). Las funciones no admitidas muestran `#UNSUPPORTED(name)` en lugar de un resultado inventado. Los ciclos, las referencias no válidas y la división por cero producen errores explícitos. Es un subconjunto de Excel, no un motor de cálculo Excel completo. Excel recalcula al volver a abrir las exportaciones; la aplicación no escribe cachés calculadas.
- Se admiten la visualización de fecha/número/moneda/porcentaje de Excel y la edición básica de estilos. Los formatos personalizados complejos se aproximan. Los dibujos/gráficos XLSX se conservan pero no se muestran; las celdas combinadas se muestran como las celdas subyacentes. No se admiten la edición de fórmulas compartidas/de matriz, las hojas protegidas ni Strict OOXML. Buscar/reemplazar cambia valores, no expresiones de fórmula. Los identificadores con ceros a la izquierda y los números de más de 15 dígitos significativos permanecen como texto.
- XLS usa el escritor de copia BIFF8 de JExcelAPI. Es posible que los dibujos/macros heredados no admitidos no sobrevivan a la exportación. Verifique esos documentos en Excel.
- Límite de entrada: 64 MB; paquetes XML expandidos: 128 MB / 10,000 entradas; diseño/combinación PDF: 300 páginas. Una instantánea de recuperación está limitada a 96 MB. El historial conserva como máximo 20 puntos de control y recorta los registros más antiguos por encima de 192 MB; se conserva un único punto de control actual. Los errores de exportación revierten las ediciones al punto de control anterior. El último trazo/diálogo en curso no se confirma hasta aplicarlo. Los archivos de recuperación se almacenan en los archivos privados de la aplicación de Android y desaparecen al borrar los datos de la aplicación o desinstalarla.

## Verificación

Las pruebas unitarias cubren viajes de ida y vuelta del formato de origen, conservación de Unicode y controles, estilos HWP/HWPX e inserción/eliminación de párrafos, formato XLSX y reglas de fecha de Excel, fórmulas calculadas/ciclos/errores, deshacer/rehacer persistente y puntos de control fallidos, límites XML y validación de rangos de página. Las pruebas de Android ejercitan la alineación de recorte/rotación PDF, las firmas y la gestión de páginas, y el renderizado real de Hangul a PDF. CI ejecuta pruebas, lint, compilación del APK y pruebas en emulador. Sigue siendo recomendable probar en un dispositivo físico antes de una versión de producción.

## Versión 0.3.0

- Nueva apariencia clara/oscura/del sistema, tarjetas redondeadas y acentos azules, controles de 48dp, grupos de herramientas con ajuste de línea, barra lateral en tabletas, insets de sistema/recorte/teclado y restauración tras cambios de ventana.
- Crear HWP/XLSX/PDF en blanco o una plantilla de presupuesto XLSX. Instantánea original independiente, exportación/restauración del original, deshacer/rehacer y guardados de punto de control verificados.
- 116 funciones de hoja de cálculo: búsquedas, agregación condicional, texto, fechas, estadística, lógica, matemáticas y funciones financieras básicas. Consulte [FUNCTIONS.md](FUNCTIONS.md) para el subconjunto exacto admitido.
- Copiar/pegar de rangos separados por tabulaciones (las referencias de fórmula permanecen literales), formato/borrado masivos, hojas nuevas, exportación de valores CSV y exportación a PDF de tabla paginado de la hoja activa.
- Zoom de página por pellizco/botones, búsqueda/copia de texto PDF, tinta configurable, uso compartido con alcance limitado e impresión del sistema con selección de páginas.
- Se vuelven a analizar el texto HWP guardado, los nombres de hoja/celdas muestreadas y el recuento de páginas PDF; los bytes exportados del proveedor se comprueban con SHA-256. Esto verifica la estructura/transferencia de contenido, no la fidelidad completa del renderizado.
- Las comprobaciones de CI en API 26/30/35 cubren ventanas estrechas/texto ampliado, tabletas/apariencia oscura, orientación horizontal, creación de documentos, edición, deshacer/rehacer, recreación y zoom. Las capturas de pantalla acompañan a los informes del dispositivo.

Sigue siendo un editor de compatibilidad, no un reemplazo de todas las funciones de Hancom/Excel. No están implementados el diseño HWP complejo, las macros/gráficos/matrices dinámicas/rangos de columna completa de Excel, el OCR ni la reescritura del texto PDF existente. Use copias exportadas y confirme los documentos importantes en su aplicación original. El original independiente puede usar hasta 96MB además del presupuesto de historial de 192MB.

## Licencia

[MIT](LICENSE). Las bibliotecas de terceros se enumeran en [THIRD_PARTY.md](THIRD_PARTY.md).
