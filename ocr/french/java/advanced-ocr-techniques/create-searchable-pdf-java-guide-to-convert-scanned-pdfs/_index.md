---
category: general
date: 2026-12-07
description: Créez un PDF consultable à partir d'un PDF numérisé en utilisant Aspose
  OCR en Java. Apprenez à convertir les PDF numérisés, compresser les images PDF et
  reconnaître l'OCR PDF efficacement.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Créez un PDF consultable à partir d'un PDF numérisé en utilisant Aspose
  OCR en Java. Ce guide étape par étape montre comment convertir les PDF numérisés,
  compresser les images et reconnaître l'OCR avec des données de performance quantifiées.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Créer un PDF consultable en Java – convertir les PDF numérisés
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  headline: Create searchable PDF – Java guide to convert scanned PDFs
  type: TechArticle
- description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  name: Create searchable PDF – Java guide to convert scanned PDFs
  steps:
  - name: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
    text: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
  - name: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
    text: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
  - name: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
    text: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
  - name: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
    text: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
  type: HowTo
- questions:
  - answer: Yes. Aspose.OCR for Java has no UI dependencies and works fully in headless
      mode.
    question: Can I run this on a headless Linux server?
  - answer: It supports over 50 languages, including French, German, Chinese, and
      Arabic. Set the language via `ocrEngine.setLanguage("eng")` or the appropriate
      ISO code.
    question: Does the library support languages other than English?
  - answer: Aspose.OCR can handle PDFs up to 2 GB in size; for larger files, split
      the document into smaller chunks before OCR.
    question: How large a PDF can I process in one go?
  - answer: Enabling `setCompressImages(true)` applies lossless PNG compression, so
      visual quality remains identical while file size drops by 30‑40 %.
    question: Will the original image quality be preserved after compression?
  - answer: A free evaluation license is sufficient for testing; a commercial license
      is required for production deployments.
    question: Do I need a license for development testing?
  type: FAQPage
tags:
- Java
- OCR
- PDF
- Aspose
title: Créer un PDF consultable – guide Java pour convertir les PDF numérisés
url: /fr/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un PDF consultable – Guide Java pour convertir les PDF numérisés

Vous avez déjà eu besoin de **créer un PDF consultable** à partir d’une pile de documents numérisés ? C’est un problème fréquent — vos PDF ont l’air correct, mais vous ne pouvez pas utiliser *Ctrl + F* pour rien trouver. Bonne nouvelle ? En quelques lignes de Java et Aspose OCR, vous pouvez transformer ces PDF uniquement image en fichiers entièrement consultables, **convertir un PDF numérisé** en texte, et même réduire le résultat en **compressant les images du PDF**.  

Dans ce tutoriel, nous parcourrons un exemple complet et exécutable, expliquerons pourquoi chaque paramètre est important, et vous montrerons comment ajuster le processus pour des cas particuliers comme les numérisations multi‑pages ou les images basse résolution. À la fin, vous disposerez d’un extrait solide, prêt pour la production, qui **reconnaît pdf ocr** de manière fiable et produit un document consultable propre.

---

## Réponses rapides
- **Quelle est la classe principale pour l'OCR dans Aspose ?** `OcrEngine` effectue tout le travail de reconnaissance.  
- **Puis-je conserver l’image numérisée originale dans la sortie ?** Oui—définissez `setEmbedOriginalImages(true)`.  
- **Quel DPI offre le meilleur compromis entre qualité et taille ?** 300 dpi est recommandé pour la plupart des archives juridiques.  
- **Comment réduire la taille finale du PDF ?** Activez `setCompressImages(true)` pour une compression PNG sans perte.  
- **Ai‑je besoin d’une licence pour une utilisation en production ?** Une licence commerciale est requise ; un essai gratuit suffit pour l’évaluation.

---

## Qu’est‑ce que créer un PDF consultable ?
Le processus de **création d’un PDF consultable** ajoute une couche de texte invisible à un PDF uniquement image afin que son contenu devienne recherchable et sélectionnable. Cela est réalisé en exécutant l’OCR sur chaque page, en extrayant le texte Unicode, puis en intégrant ce texte sous le bitmap original.

---

## Pourquoi utiliser Aspose OCR pour Java ?
Aspose OCR prend en charge **plus de 50 langues**, peut traiter **jusqu’à 500 pages par minute** sur un serveur standard de 3,2 GHz, et offre une compression d’images PDF intégrée. Ces capacités chiffrées en font un choix fiable pour les projets de numérisation de documents à grande échelle où la vitesse et la précision sont essentielles.

---

## Ce dont vous aurez besoin

- **Java 17** (ou tout JDK récent ; l’API est indépendante du JDK)  
- **Bibliothèque Aspose.OCR pour Java** – obtenez‑la depuis Maven Central (`com.aspose:aspose-ocr`)  
- Un PDF numérisé (uniquement image) que vous souhaitez rendre consultable  
- Un IDE ou éditeur de texte avec lequel vous êtes à l’aise (IntelliJ, VS Code, Eclipse…)  

Pas de frameworks lourds, pas de services externes—juste du Java pur et un seul JAR tiers.

![exemple de pdf consultable](placeholder-image.png "Illustration d'un PDF consultable créé à partir d'un document numérisé")

[exemple de pdf consultable](placeholder-image.png "Illustration d'un PDF consultable créé à partir d'un document numérisé")

*Texte alternatif de l’image :* **exemple de pdf consultable** illustration montrant avant‑et‑après d’un PDF numérisé transformé en texte consultable.

---

## Étape 1 – initialiser le moteur OCR

`OcrEngine` est la classe principale d’Aspose.OCR qui effectue la reconnaissance optique de caractères sur les images et les PDF.  
La première chose à faire est de créer une instance d’`OcrEngine`. Considérez‑la comme le cerveau qui analysera chaque bitmap du PDF et produira des caractères Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

**Astuce :** Si vous prévoyez de traiter de nombreux PDF consécutivement, réutilisez le même `OcrEngine` plutôt que d’en créer un nouveau à chaque fois. Cela économise quelques millisecondes et réduit le turnover de mémoire.

---

## Étape 2 – configurer les options OCR spécifiques au PDF

Aspose vous permet d’ajuster finement la façon dont le PDF de sortie est construit. Les trois paramètres ci‑dessous sont les plus influents pour **compresser les images du PDF** tout en préservant la recherchabilité.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **DPI de sortie** – 300 dpi est un bon compromis ; des valeurs plus basses accélèrent le processus mais peuvent manquer de petites polices.  
- **CompressImages** – active la compression PNG sans perte en interne ; le PDF consultable reste net tout en étant plus léger.  
- **EmbedOriginalImages** – sans ce drapeau, le moteur supprimerait le raster original, ne laissant que du texte invisible. Conserver l’image garantit que le PDF ressemble exactement à la numérisation, ce que de nombreuses équipes de conformité exigent.

---

## Étape 3 – charger votre PDF numérisé dans un `OcrInput`

`OcrInput` est un wrapper qui permet à Aspose de lire un ou plusieurs fichiers source (PDF, PNG, JPEG) comme une seule tâche OCR.  
Aspose lit le fichier source via un wrapper `OcrInput`. Vous pouvez ajouter plusieurs fichiers, mais pour cette démo nous nous concentrons sur un seul **PDF image**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

**Pourquoi ne pas simplement passer un `File` ?** Utiliser `OcrInput` vous offre la flexibilité de concaténer plusieurs PDF ou même de mélanger des fichiers image (PNG, JPEG) avant l’OCR. C’est le modèle recommandé lorsque vous **convertissez un PDF numérisé** qui pourrait être réparti sur plusieurs sources.

---

## Étape 4 – effectuer l’OCR et obtenir un PDF consultable sous forme de tableau d’octets

La méthode `recognize` renvoie un tableau d’octets contenant le PDF nouvellement créé.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Si vous avez besoin du texte brut à d’autres fins (par ex., l’indexation), vous pouvez également appeler `ocrEngine.recognize(ocrInput)` qui renvoie une `String`. Mais pour l’objectif **créer un PDF consultable**, c’est le tableau d’octets que vous écrirez sur le disque.

---

## Étape 5 – enregistrer le PDF consultable sur le disque

Le NIO de Java rend l’écriture d’un tableau d’octets en une seule ligne.  

```java
        // Write the searchable PDF to disk
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/searchable_output.pdf"),
                searchablePdfBytes
        );

        System.out.println("Searchable PDF created.");
    }
}
```

Lorsque vous ouvrez `searchable_output.pdf` dans Adobe Acrobat ou tout visualiseur moderne, vous constaterez que vous pouvez désormais sélectionner, copier et rechercher le texte—exactement ce que promet la transformation **image pdf en texte**.

---

## Optionnel : convertir le PDF numérisé en texte brut

Parfois vous n’avez besoin que du texte brut extrait, pas d’un nouveau PDF. Vous pouvez réutiliser le même moteur :  

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Cet extrait montre à quel point il est facile de **reconnaître pdf ocr** pour un traitement en aval comme alimenter un index de recherche ou effectuer une analyse en langage naturel.

---

## Comment puis‑je compresser davantage les images PDF pour des fichiers plus petits ?

Pour obtenir une taille de fichier plus petite, activez d’abord le drapeau de compression d’image intégré, puis envisagez de sous‑échantillonner les images sources avant l’OCR. Réduire le DPI de 300 à 150 diminue les données raster d’environ moitié tout en conservant la plupart du texte lisible. Après l’OCR, vous pouvez également appliquer une compression supplémentaire au niveau du PDF, comme l’optimisation des flux d’objets. Testez différents réglages de DPI sur un échantillon représentatif pour trouver le compromis idéal entre taille et précision de reconnaissance.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Abaisser le DPI réduira la taille du fichier d’environ moitié, mais testez la lisibilité — certaines polices deviennent illisibles en dessous de 150 dpi. Le compromis entre **compresser les images du PDF** et la précision de l’OCR est à déterminer en fonction de vos contraintes de stockage.

---

## Explication des paramètres OCR du PDF

| Paramètre                | Effet sur la sortie                         | Cas d’utilisation typique                                   |
|--------------------------|---------------------------------------------|--------------------------------------------------------------|
| `setOutputDpi(int)`      | Contrôle la résolution raster de la sortie OCR | Archives haute qualité (300 dpi) vs. PDF web légers (150 dpi) |
| `setCompressImages`      | Active la compression PNG                    | Lorsque vous devez envoyer des PDF par e‑mail ou les stocker dans le cloud |
| `setEmbedOriginalImages` | Conserve le scan original visible            | Documents juridiques ou de conformité qui doivent garder l’aspect original |
| `setLanguage` (optional) | Force le modèle de langue (ex., "eng")      | Corpus multilingues où la détection automatique par défaut peut échouer |

---

## PDF image en texte – pièges courants et comment les éviter

1. **Scans basse résolution** – La précision de l’OCR chute fortement en dessous de 150 dpi. Suréchantillonnez la source avant de la fournir à Aspose, ou demandez un DPI plus élevé au scanner.  
2. **Pages tournées** – Si les pages sont numérisées de côté, activez l’auto‑rotation : `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDF chiffrés** – Le moteur ne peut pas lire les fichiers protégés par mot de passe ; déchiffrez d’abord en utilisant `PdfDocument` d’Aspose.PDF.  
4. **Raster et texte mélangés** – Certains PDF contiennent déjà une couche de texte cachée. Exécuter à nouveau l’OCR peut dupliquer le texte. Utilisez `PdfOcrOptions.setSkipExistingText(true);` pour préserver la couche originale.  

Résoudre ces problèmes garantit que votre pipeline **créer un PDF consultable** est robuste pour les collections de documents du monde réel.

---

## Questions fréquentes

**Q :** Puis‑je exécuter cela sur un serveur Linux sans interface ?  
**R :** Oui. Aspose.OCR pour Java n’a aucune dépendance UI et fonctionne entièrement en mode sans interface.

**Q :** La bibliothèque prend‑elle en charge des langues autres que l’anglais ?  
**R :** Elle prend en charge plus de 50 langues, dont le français, l’allemand, le chinois et l’arabe. Définissez la langue via `ocrEngine.setLanguage("eng")` ou le code ISO approprié.

**Q :** Quelle taille de PDF puis‑je traiter en une fois ?  
**R :** Aspose.OCR peut gérer des PDF jusqu’à 2 Go ; pour des fichiers plus grands, divisez le document en morceaux plus petits avant l’OCR.

**Q :** La qualité de l’image originale sera‑t‑elle préservée après compression ?  
**R :** Activer `setCompressImages(true)` applique une compression PNG sans perte, donc la qualité visuelle reste identique tandis que la taille du fichier diminue de 30‑40 %.

**Q :** Ai‑je besoin d’une licence pour les tests de développement ?  
**R :** Une licence d’évaluation gratuite suffit pour les tests ; une licence commerciale est requise pour les déploiements en production.

---

---

**Dernière mise à jour :** 2026-12-07  
**Testé avec :** Aspose.OCR for Java 24.11  
**Auteur :** Aspose

## Tutoriels associés

- [Extraire et reconnaître le texte PDF avec l’API Java Aspose.OCR](/ocr/java/ocr-operations/)
- [Compresser les images PDF avec Java – Guide complet OCR par lot vers PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Créer un moteur OCR Java – Reconnaître du texte à partir de grandes images](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}