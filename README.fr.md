<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# HWP Desk — Visionneuse et éditeur HWP/HWPX Android hors ligne (한글·PDF·엑셀 뷰어)

**HWP Desk** est une application Android hors ligne (Android 8.0+) qui ouvre, affiche et modifie les fichiers **HWP, HWPX, PDF, XLSX et XLS** sur l'appareil. 안드로이드에서 한글(HWP·HWPX) 문서와 PDF, 엑셀 파일을 인터넷 없이 열고 수정하는 오프라인 문서 뷰어·편집기입니다. Aucun serveur, compte, clé d'API ni autorisation réseau.

[![Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml/badge.svg)](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml)
![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Version](https://img.shields.io/badge/version-0.3.0-2563EB)
![License](https://img.shields.io/badge/license-MIT-blue)
[![Download test APK](https://img.shields.io/badge/Download-Android_APK_(debug)-2563EB?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/hwpapp/actions/runs/43785549392)

> **Build de test (v0.3.0) :** Ouvrez l'exécution réussie du workflow lié, téléchargez **HWP-Desk-debug-apk** sous Artifacts, décompressez-le et installez `app-debug.apk`. Une connexion GitHub peut être requise. Les artefacts expirent ; pour des builds plus récents, utilisez le [workflow Android APK](https://github.com/homesweetlove/hwpapp/actions/workflows/android.yml). Il ne s'agit pas d'une version signée pour la production.

## Fonctionnalités

| Format | Afficher et modifier | Exporter |
| --- | --- | --- |
| **HWP 5 / HWPX** (한글 문서) | Texte, rechercher/remplacer, police, taille, gras, alignement, insertion/suppression de paragraphes ; aperçu de la mise en page avec tableaux et images incorporées | Format d'origine ou PDF |
| **PDF** | Pages rendues, texte coréen et annotations à l'encre, images de signature transparentes avec taille et placement ; rotation, suppression, réorganisation, fusion et extraction de pages ; recherche de texte et copie du texte de la page actuelle | PDF |
| **XLSX / XLS** (엑셀) | Navigation dans les feuilles et les cellules, police/taille/gras/alignement, format général/nombre/devise/date/pourcentage ; formules et résultats calculés issus de 116 fonctions de tableur ; rechercher/remplacer | Format d'origine, CSV ou PDF tabulaire |

- **Hors ligne par conception.** Le manifeste ne déclare pas l'autorisation `INTERNET`. Les fichiers s'ouvrent depuis l'application ou depuis une autre application via l'intent `VIEW` d'Android (PDF, HWP, HWPX, XLSX, XLS).
- **HWP/HWPX vers PDF.** Un moteur de rendu Hangul local dispose la taille du papier, les marges, les paragraphes stylés, la largeur des colonnes de tableau et les images raster incorporées, puis écrit un PDF paginé avec le canevas PDF d'Android.
- **Enregistrement automatique et annulation.** Chaque modification terminée crée un point de contrôle privé et durable sur l'appareil. Récupérez le dernier document après un redémarrage, annulez/rétablissez jusqu'à 20 points de contrôle, ou supprimez les données de récupération depuis Outils. Le fichier ouvert à l'origine est conservé séparément, avec export/restauration de l'original. L'ouverture d'un nouveau document remplace l'historique de récupération du document précédent. Les fichiers sont exportés via le sélecteur de documents d'Android.
- **Nouveaux documents.** Créez un HWP, XLSX ou PDF vide, ou un modèle de budget XLSX.
- **Tableurs.** Dictionnaire et recherche de fonctions, références à la même feuille et à d'autres feuilles, nouvelles feuilles, copier/coller de plages séparées par des tabulations (les références de formule restent littérales), mise en forme et effacement en masse, export CSV UTF-8 BOM des valeurs calculées, et PDF tabulaire paginé de la feuille active.
- **Outils PDF.** Zoom par pincement et boutons (100–300%), couleur et épaisseur d'encre configurables, placement de signature à partir d'un PNG transparent (largeur en pourcentage de la page, puis touchez l'emplacement), extraction de pages par plage (répétez pour scinder un document).
- **Partage et impression.** Partagez une copie modifiée, ou utilisez l'impression système avec sélection de pages. Le partage n'accorde un accès en lecture temporaire qu'à l'application choisie.
- **Apparence.** Thème clair, sombre ou système, cartes arrondies, contrôles de 48dp, groupes d'outils avec retour à la ligne, barre latérale sur tablette, et insets système/encoche/clavier. La position est restaurée après une rotation et un changement de fenêtre.
- **Contrôles d'enregistrement.** Avant l'enregistrement automatique, le texte HWP enregistré, les noms de feuilles et les cellules échantillonnées, ainsi que le nombre de pages PDF sont réanalysés. Les octets exportés du fournisseur sont vérifiés par SHA-256. Cela vérifie la structure et le transfert du contenu, et non la fidélité complète du rendu.

Touchez un paragraphe ou une cellule pour ouvrir son menu d'édition. Utilisez **Outils** pour rechercher/remplacer, la mise en page Hangul/l'export PDF, ou les opérations de pages et de signatures PDF. Pour modifier une signature déjà placée, annulez puis insérez-la à nouveau.

## Fonctionnement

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

## Démarrage rapide

Utilisez Android Studio avec JDK 17, Android SDK 35 et Gradle 8.9 (le wrapper fixe 8.9) :

```sh
git clone https://github.com/homesweetlove/hwpapp.git
cd hwpapp
./gradlew testDebugUnitTest lintDebug assembleDebug
```

Windows: `gradlew.bat testDebugUnitTest lintDebug assembleDebug`.

L'APK se trouve dans `app/build/outputs/apk/debug/app-debug.apk`.

Les poussées vers `main`, les pull requests et les exécutions manuelles compilent l'APK dans [GitHub Actions](../../actions). Ouvrez une exécution **Android APK** réussie et téléchargez **HWP-Desk-debug-apk**. Il s'agit d'un APK signé en débogage pour des tests personnels ; activez l'installation depuis cette source de téléchargement. Une version de production nécessite votre propre clé de signature stable, qui n'est jamais commitée. Il n'existe actuellement aucun APK de production signé dans GitHub Releases. Avant une version de production, confirmez les tests sur appareils API 26/30/35 et les vérifications d'ouverture/modification/enregistrement/réouverture sur un appareil physique, et examinez les [obligations de redistribution tierces](THIRD_PARTY.md). Ne commitez jamais de clés de signature ni de mots de passe.

## Pile technique

| Domaine | Choix |
| --- | --- |
| Langage | Java 17 |
| Plateforme | Android, minSdk 26, targetSdk / compileSdk 35 |
| Build | Android Gradle Plugin 8.7.3, Gradle 8.9 |
| HWP | [HWPLib](https://github.com/neolord0/hwplib) 1.1.11 (Apache-2.0) |
| PDF | [PDFBox Android](https://github.com/TomRoush/PdfBox-Android) 2.0.27.0 (Apache-2.0) |
| XLS | [JExcelAPI](https://jexcelapi.sourceforge.net/) 2.6.12 (LGPL-2.1) |
| UI | AndroidX Core 1.15.0 |
| CI | GitHub Actions : tests unitaires, lint, APK de débogage, tests d'émulateur sur API 26, 30 et 35 |

Voir [THIRD_PARTY.md](THIRD_PARTY.md). Le code de l'application est sous licence MIT.

## Structure du dépôt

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

## Périmètre pris en charge

- Le moteur de rendu Hangul local lit la taille/les marges physiques du papier, les paragraphes stylés, la largeur des colonnes, les cellules de tableau et les images raster incorporées. Il produit un PDF paginé à l'aide du canevas PDF natif d'Android. Il s'agit d'un moteur de rendu de compatibilité, et non du moteur de mise en page Hancom : les positions d'objets flottants/habillés, les cellules fusionnées sur plusieurs lignes, les bordures avancées, les équations, les dessins vectoriels et les mises en page multicolonnes peuvent différer ou ne pas être pris en charge. Les cellules fusionnées sur plusieurs lignes sont développées en lignes ; les en-têtes/pieds/notes sont placés dans le flux du contenu. L'aperçu affiche des avis sur les limitations détectées. Vérifiez les documents complexes avant de partager leur PDF.
- Les noms de police sont stockés dans le document source. L'appareil substitue les polices manquantes dans l'aperçu/PDF. Le moteur de rendu recalcule la pagination au lieu de reproduire la segmentation de lignes Hangul existante. Les contrôles HWP existants et les ressources incorporées sont conservés lors de l'export au format source. La mise en forme d'un bloc de texte HWP s'applique à son paragraphe, y compris ses autres runs. La mise en forme HWPX s'applique à son run et à l'alignement du paragraphe.
- Les HWP antérieurs à la version 5, les documents chiffrés/de distribution et l'édition de texte balisé par plage ne sont pas pris en charge. Les paragraphes contenant des contrôles structurels ne peuvent pas être supprimés. Le dernier paragraphe d'un conteneur ne peut pas être supprimé. Les nœuds de texte HWPX contenant des contrôles enfants sont en lecture seule. Rechercher/remplacer opère sur les runs de texte modifiables ; les correspondances s'étendant sur des runs distincts ne sont pas jointes.
- Le texte/l'encre/les signatures PDF sont des superpositions aplaties. Le texte PDF d'origine n'est pas réécrit. Chaque modification est intégrée à son point de contrôle ; l'annulation restaure le point de contrôle précédent. L'extraction de pages enregistre un sous-ensemble choisi (répétez avec d'autres plages pour scinder un document). La rotation et le placement d'images respectent les cadres de recadrage pivotés. Les PDF chiffrés/restreints, certaines images JPX et la conservation de la validité de signature ne sont pas pris en charge. Les mises à jour du plan/des étiquettes de page ne sont pas implémentées pour les documents réorganisés/fusionnés.
- L'interpréteur de formules prend en charge l'arithmétique, les puissances, les pourcentages, les comparaisons, la concaténation, les références à la même feuille ou à d'autres feuilles et les plages bornées. Fonctions : 116 fonctions documentées ([matrice de prise en charge](FUNCTIONS.md)). Les fonctions non prises en charge affichent `#UNSUPPORTED(name)` plutôt qu'un résultat inventé. Les cycles, les références non valides et la division par zéro produisent des erreurs explicites. Il s'agit d'un sous-ensemble d'Excel, et non d'un moteur de calcul Excel complet. Excel recalcule à la réouverture des exports ; l'application n'écrit pas de caches calculés.
- L'affichage Excel des dates/nombres/devises/pourcentages et l'édition de style de base sont pris en charge. Les formats personnalisés complexes sont approximés. Les dessins/graphiques XLSX sont conservés mais non affichés ; les cellules fusionnées sont affichées comme les cellules sous-jacentes. L'édition de formules partagées/matricielles, les feuilles protégées et Strict OOXML ne sont pas pris en charge. Rechercher/remplacer modifie les valeurs, et non les expressions de formule. Les identifiants avec des zéros initiaux et les nombres de plus de 15 chiffres significatifs restent du texte.
- XLS utilise l'écrivain de copie BIFF8 de JExcelAPI. Les dessins/macros hérités non pris en charge peuvent ne pas survivre à l'export. Vérifiez ces documents dans Excel.
- Limite d'entrée : 64 MB ; paquets XML développés : 128 MB / 10,000 entrées ; mise en page/fusion PDF : 300 pages. Un instantané de récupération est limité à 96 MB. L'historique conserve au plus 20 points de contrôle et élague les enregistrements les plus anciens au-delà de 192 MB ; un seul point de contrôle actuel est conservé. Les erreurs d'export rétablissent les modifications au point de contrôle précédent. Le dernier trait/dialogue en cours n'est pas validé tant qu'il n'est pas appliqué. Les fichiers de récupération sont stockés dans les fichiers d'application privés d'Android et disparaissent lors de la suppression des données de l'application/de la désinstallation.

## Vérification

Les tests unitaires couvrent les allers-retours au format source, la conservation d'Unicode et des contrôles, les styles HWP/HWPX et l'insertion/suppression de paragraphes, la mise en forme XLSX et les règles de date Excel, les formules calculées/cycles/erreurs, l'annulation/rétablissement durable et les points de contrôle en échec, les limites XML et la validation des plages de pages. Les tests Android exercent l'alignement de recadrage/rotation PDF, les signatures et la gestion des pages, ainsi que le rendu réel de Hangul vers PDF. La CI exécute les tests, lint, la compilation de l'APK et les tests d'émulateur. Des tests sur appareil physique restent conseillés avant une version de production.

## Version 0.3.0

- Nouvelle apparence claire/sombre/système, cartes arrondies et accents bleus, contrôles de 48dp, groupes d'outils avec retour à la ligne, barre latérale sur tablette, insets système/encoche/clavier et restauration après changement de fenêtre.
- Créer un HWP/XLSX/PDF vide ou un modèle de budget XLSX. Instantané original distinct, export/restauration de l'original, annulation/rétablissement et enregistrements de points de contrôle vérifiés.
- 116 fonctions de tableur : recherches, agrégation conditionnelle, texte, dates, statistiques, logique, mathématiques et fonctions financières de base. Voir [FUNCTIONS.md](FUNCTIONS.md) pour le sous-ensemble exact pris en charge.
- Copier/coller de plages séparées par des tabulations (les références de formule restent littérales), mise en forme/effacement en masse, nouvelles feuilles, export des valeurs CSV et export PDF tabulaire paginé de la feuille active.
- Zoom de page par pincement/boutons, recherche/copie de texte PDF, encre configurable, partage à portée limitée et impression système avec sélection de pages.
- Le texte HWP enregistré, les noms de feuilles/cellules échantillonnées et le nombre de pages PDF sont réanalysés ; les octets exportés du fournisseur sont vérifiés par SHA-256. Cela vérifie la structure/le transfert du contenu, et non la fidélité complète du rendu.
- Les contrôles CI API 26/30/35 vérifient les fenêtres étroites/le texte agrandi, les tablettes/l'apparence sombre, le mode paysage, la création de documents, l'édition, l'annulation/le rétablissement, la recréation et le zoom. Des captures d'écran accompagnent les rapports d'appareil.

Il s'agit toujours d'un éditeur de compatibilité, et non d'un remplacement de chaque fonctionnalité Hancom/Excel. La mise en page HWP complexe, les macros/graphiques/tableaux dynamiques/plages de colonnes entières Excel, l'OCR et la réécriture du texte PDF existant ne sont pas implémentés. Utilisez des copies exportées et confirmez les documents importants dans leur application d'origine. L'original distinct peut utiliser jusqu'à 96MB en plus du budget d'historique de 192MB.

## Licence

[MIT](LICENSE). Les bibliothèques tierces sont listées dans [THIRD_PARTY.md](THIRD_PARTY.md).
