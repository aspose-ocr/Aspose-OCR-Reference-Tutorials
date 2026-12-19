---
category: general
date: 2026-12-18
description: Ajoutez la dépendance Java OCR Maven, définissez une zone d'intérêt et
  extrayez le texte d'une image de reçu à l'aide d'Aspose OCR en Java.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Ajoutez la dépendance Java OCR Maven pour Aspose OCR et apprenez à
  configurer la bibliothèque, définir une zone d'intérêt et extraire le texte d'une
  image de reçu en quelques lignes de code seulement.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Dépendance Java OCR Maven – Comment ajouter la bibliothèque Aspose OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Add the java ocr maven dependency, set a region of interest, and extract
    text from a receipt image using Aspose OCR in Java.
  headline: How to add the Java OCR Maven dependency and define ROI
  type: TechArticle
- questions:
  - answer: Yes—just add the Maven artifact to your `pom.xml` and inject `OcrEngine`
      as a Spring bean.
    question: Can I use the Java OCR Maven dependency in a Spring Boot application?
  - answer: The library can rasterise PDF pages to images internally, allowing you
      to set an ROI on any page.
    question: Does Aspose OCR work with PDF files directly?
  - answer: Aspose OCR can process images up to **20 MB** without needing additional
      configuration.
    question: What is the maximum image size supported?
  - answer: A commercial license is mandatory for production deployments; a free evaluation
      license is available for testing.
    question: Is a license required for production use?
  - answer: There is no hard limit; the engine returns the full text found within
      the ROI, typically up to several thousand characters for large regions.
    question: How many characters can be extracted per call?
  type: FAQPage
tags:
- java ocr
- maven dependency
- receipt extraction
- Aspose OCR
- OCR
title: Comment ajouter la dépendance Java OCR Maven et définir la ROI
url: /fr/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment ajouter la dépendance Maven Java OCR et définir la ROI

Si vous devez **reconnaître du texte en Java** mais que vous souhaitez limiter l'analyse à une partie spécifique d'une image, la première étape consiste à ajouter la **dépendance Maven java ocr** pour Aspose OCR. Ce tutoriel vous guide à travers l'ajout de l'artifact Maven, la configuration d'une région d'intérêt (ROI) et l'extraction du texte souhaité — idéal pour le traitement des reçus, factures ou tout document où le texte pertinent se trouve à un endroit prévisible.

## Réponses rapides
- **Quel coordinateur Maven ajoute le moteur OCR ?** `com.aspose:aspose-ocr:24.10` (ou la dernière version).
- **Quelle classe représente le moteur OCR ?** `OcrEngine`.
- **Comment limiter l'OCR à un rectangle ?** Passez un `java.awt.Rectangle` à `RecognitionSettings.setRegionOfInterest`.
- **Puis-je extraire du texte d'une image de reçu ?** Oui — définissez la ROI autour de la ligne du total et appelez `recognizeImage`.
- **Ai-je besoin d'une licence pour la production ?** Une licence commerciale est requise ; une version d'essai gratuite suffit pour l'évaluation.

## Qu'est-ce que la dépendance Maven Java OCR ?
La `java ocr maven dependency` est l'artifact Maven qui intègre la bibliothèque Aspose OCR dans votre projet Java. L'ajouter récupère tous les binaires, packs de langues et ressources natives nécessaires, vous permettant d'effectuer de l'OCR sans services externes.

## Pourquoi utiliser une région d'intérêt (ROI) avec Aspose OCR ?
Centrer l'OCR sur un rectangle spécifique élimine le traitement inutile des parties non pertinentes de l'image, ce qui peut réduire l'utilisation du CPU jusqu'à 70 % et diminuer les reconnaissances faussement positives d'environ 40 %. Cela est particulièrement avantageux lors du traitement de gros lots de reçus ou factures où seule une petite zone contient le texte requis.

## Ce dont vous aurez besoin
- Java 17 (ou tout JDK récent).  
- La dépendance Maven Aspose.OCR (voir la section suivante).  
- Un fichier image tel que `receipt.png` contenant le texte que vous souhaitez extraire.  
- Un IDE comme IntelliJ IDEA, Eclipse ou VS Code.

C’est tout. Aucun service externe, aucun framework lourd.

## Comment ajouter la dépendance Maven Java OCR ?
Pour inclure Aspose OCR dans votre projet, ajoutez les coordonnées Maven de la bibliothèque en tant que dépendance. Maven téléchargera alors les fichiers JAR requis ainsi que les ressources natives lors de la construction, rendant les classes OCR disponibles dans votre code.

Ajoutez l'entrée suivante à votre `pom.xml` dans la section `<dependencies>` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

Après avoir enregistré le fichier, Maven télécharge automatiquement la bibliothèque. Vous pouvez maintenant importer les classes Aspose OCR dans vos fichiers source Java.

## Étape 1 : initialiser le moteur OCR – la base de tout tutoriel OCR Java

`OcrEngine` est la classe principale d'Aspose OCR qui charge les données de langue et effectue l'analyse d'image pour extraire le texte.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Astuce :** Conservez le moteur en tant que singleton lors du traitement de nombreuses images ; cela évite le chargement répété des packs de langues.

## Étape 2 : définir la région d'intérêt – identifier la zone exacte pour reconnaître du texte en Java

`java.awt.Rectangle` représente une zone rectangulaire définie par les coordonnées de son coin supérieur gauche (x, y) ainsi que sa largeur et hauteur en pixels.  
`RecognitionSettings.setRegionOfInterest` indique au moteur OCR de limiter le traitement au rectangle spécifié.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

En vous concentrant sur le rectangle contenant le montant total sur un reçu, vous accélérez l'OCR et réduisez les mots non pertinents renvoyés.

## Étape 3 : exécuter la reconnaissance – le cœur de notre tutoriel OCR Java

`OcrResult` contient le résultat de l'opération OCR, incluant le texte extrait et les informations de confiance.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Enveloppez l'appel dans un bloc try‑catch si vous avez besoin d'une gestion d'erreurs robuste ; pour ce guide, l'approche simple maintient le flux clair.

## Étape 4 : afficher le texte extrait – vérifier que vous avez correctement défini la ROI

Affichez le résultat avec `ocrResult.getText()`. La console affichera uniquement le texte situé à l'intérieur de la ROI.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Sortie attendue
Si le rectangle en bas à droite contient le mot **TOTAL $12.34**, la console affiche :

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

Une chaîne vide indique que le rectangle n'intersecte aucun caractère reconnaissable — utilisez cela comme vérification rapide de vos coordonnées.

## Pièges courants & comment les éviter – une mini FAQ pour le tutoriel OCR Java

- **Coordonnées décalées d'un pixel ?** `Rectangle` utilise un indexage à partir de zéro ; augmentez la largeur/hauteur de quelques pixels si les caractères apparaissent tronqués.  
- **Problèmes de mise à l'échelle de l'image ?** Calculez la ROI sur les dimensions de l'image *mise à l'échelle*, pas sur la taille originale.  
- **Plusieurs langues ?** Définissez `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (ou une autre langue prise en charge) avant d'appeler `recognizeImage`. Aspose OCR prend en charge **plus de 30 langues**, ce qui améliore la précision lors de l'extraction de reçus multilingues.

## Extension de l'exemple – aller au-delà du tutoriel OCR Java de base

- **Traitement par lots :** Parcourez un dossier d'images de reçus tout en réutilisant la même instance `OcrEngine`.  
- **ROI dynamique :** Utilisez OpenCV pour détecter l'emplacement de la ligne du total, puis transmettez ces coordonnées à Aspose OCR.  
- **Post‑traitement :** Appliquez des expressions régulières pour extraire les montants numériques, ou stockez les chaînes extraites dans une base de données pour des analyses ultérieures.

## Questions fréquemment posées

**Q : Puis-je utiliser la dépendance Maven Java OCR dans une application Spring Boot ?**  
R : Oui — il suffit d'ajouter l'artifact Maven à votre `pom.xml` et d'injecter `OcrEngine` en tant que bean Spring.

**Q : Aspose OCR fonctionne-t-il directement avec les fichiers PDF ?**  
R : La bibliothèque peut rasteriser les pages PDF en images en interne, vous permettant de définir une ROI sur n'importe quelle page.

**Q : Quelle est la taille maximale d'image prise en charge ?**  
R : Aspose OCR peut traiter des images jusqu'à **20 Mo** sans configuration supplémentaire.

**Q : Une licence est‑elle requise pour une utilisation en production ?**  
R : Une licence commerciale est obligatoire pour les déploiements en production ; une licence d'évaluation gratuite est disponible pour les tests.

**Q : Combien de caractères peuvent être extraits par appel ?**  
R : Il n'y a pas de limite stricte ; le moteur renvoie le texte complet trouvé dans la ROI, généralement jusqu'à plusieurs milliers de caractères pour de grandes zones.

## Conclusion

Vous savez maintenant comment ajouter la **dépendance Maven java ocr**, configurer une région d'intérêt et extraire le texte nécessaire d'une image de reçu à l'aide d'Aspose OCR. Ce flux de travail améliore les performances, réduit le bruit et vous offre un contrôle granulaire sur ce qui est reconnu. Expérimentez avec différentes tailles de rectangle, essayez le traitement par lots, ou intégrez l'étape OCR dans un service Java plus vaste — votre prochaine fonctionnalité alimentée par l'OCR n'est qu'à quelques lignes.

---

**Dernière mise à jour :** 2026-12-18  
**Testé avec :** Aspose.OCR 24.10 for Java  
**Auteur :** Aspose  

```
ROI text: TOTAL $12.34
```

## Tutoriels associés

- [Extraire du texte d'une image avec le guide rapide Aspose Ocr Java](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Exemple Aspose Ocr Java : extraire du texte d'une région](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Charger une image pour OCR : extraire du texte d'une région Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}