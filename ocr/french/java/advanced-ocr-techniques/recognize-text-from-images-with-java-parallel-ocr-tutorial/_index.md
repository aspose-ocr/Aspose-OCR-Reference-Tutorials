---
category: general
date: 2026-12-13
description: Apprenez à extraire du texte des fichiers PNG en Java en utilisant le
  moteur parallèle d'Aspose OCR. OCR rapide et fiable pour le traitement d'images
  par lots.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: Apprenez à extraire du texte des fichiers PNG en Java avec le traitement
  parallèle d'Aspose OCR. Cet exemple Java d'Aspose OCR étape par étape montre une
  conversion rapide des images en texte.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: Comment extraire du texte d'un PNG en Java avec OCR parallèle
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to extract text from PNG files in Java using Aspose OCR’s
    parallel engine. Fast, reliable OCR for batch image processing.
  headline: How to extract text from PNG in Java using parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The OCR engine auto‑detects JPEG, BMP, TIFF, and many more formats
      without code changes.
    question: Can I use this code with other image formats?
  - answer: Start with the number of physical CPU cores (e.g., 4). Increase only after
      monitoring CPU and memory usage.
    question: How many threads should I allocate for optimal performance?
  - answer: A full Aspose OCR license removes evaluation watermarks and unlocks all
      features; a temporary license is sufficient for testing.
    question: Do I need a paid license for production use?
  - answer: Verify that the image has sufficient contrast and that the text is not
      too small. Pre‑processing with image sharpening can improve results.
    question: What if some PNGs return empty text?
  - answer: Yes. The `ParallelOptions` configuration ensures thread‑safe operation
      across multiple OCR calls.
    question: Is the library thread‑safe?
  type: FAQPage
tags:
- extract text from png
- aspose ocr
- java ocr
- parallel processing
- image to text
title: Comment extraire du texte d'un PNG en Java avec OCR parallèle
url: /fr/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment extraire du texte d'un PNG en Java avec OCR parallèle

Si vous devez **extraire du texte d'un PNG** rapidement et de manière fiable, vous êtes au bon endroit. Que vous numérisiez des factures, transformiez des captures d'écran en enregistrements consultables, ou construisiez une archive à grande échelle, convertir des images en texte est une étape cruciale. Dans ce tutoriel, vous obtiendrez un exemple Java complet, prêt à l'exécution, qui utilise le moteur parallèle intégré d'Aspose OCR pour **extraire du texte d'un PNG** à grande échelle.

## Réponses rapides
- **Quelle bibliothèque ce tutoriel utilise-t-il ?** Aspose OCR for Java.  
- **Peut-il traiter de nombreux fichiers à la fois ?** Oui – le moteur parallèle répartit le travail sur les cœurs CPU.  
- **Quel format d'image est démontré ?** PNG, mais le même code fonctionne pour JPEG, BMP, TIFF, etc.  
- **Ai‑je besoin d'une licence ?** Une licence temporaire supprime les filigranes d'évaluation ; une licence complète est requise pour la production.  
- **Quelle version de Java est requise ?** Java 8 ou plus récent.

## Ce que vous allez apprendre
- Configurer Aspose OCR dans un projet Java  
- Activer le traitement parallèle pour accélérer les travaux par lots  
- Charger une collection de fichiers PNG et **extraire du texte d'un png** efficacement  
- Gérer les pièges courants (fichiers volumineux, résultats vides, limites de threads)  
- Voir le code source complet et exécutable à la fin de l'article  

À la fin de ce guide, vous disposerez d'une solution copier‑coller que vous pourrez adapter à tout flux de travail d'extraction de texte basé sur des images.

## Prérequis

| Exigence | Pourquoi c'est important |
|----------|--------------------------|
| Java 8 ou plus récent | L'API Java d'Aspose OCR cible Java 8+ |
| Maven ou Gradle (pour la gestion des dépendances) | Simplifie l'ajout de la bibliothèque Aspose OCR |
| Quelques images PNG que vous souhaitez traiter | Le tutoriel utilise `doc1.png`‑`doc4.png` comme exemples |
| Connaissances de base de la syntaxe Java | Le code est simple, mais vous devrez le compiler et l'exécuter |

Si l'un de ces éléments vous manque, téléchargez le dernier JDK auprès d'Oracle ou d'AdoptOpenJDK et configurez un projet Maven simple — rien de compliqué.

![recognize text from images diagram](image.png){alt="diagramme de reconnaissance de texte à partir d'images"}
[diagramme de reconnaissance de texte à partir d'images](image.png)

## Définition de la bibliothèque Aspose OCR
Aspose OCR est une bibliothèque Java qui convertit les images — y compris les PNG — en texte consultable et modifiable grâce à la technologie de reconnaissance optique de caractères. Elle prend en charge **plus de 50 formats d'image** et peut traiter des documents de plusieurs centaines de pages sans charger le fichier complet en mémoire.

## Étape 1 – ajouter Aspose OCR à votre projet
Tout d'abord, indiquez à Maven (ou Gradle) de récupérer la bibliothèque Aspose OCR. Dans un fichier `pom.xml`, ajoutez :

La classe `OcrEngine` effectue les opérations OCR sur les images.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

Si vous préférez Gradle, l'équivalent est :

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **Astuce :** Consultez le [Aspose OCR Maven repository](https://repo.aspose.com/repo) pour la version la plus récente. Garder la bibliothèque à jour vous donne les dernières améliorations de précision OCR et les corrections de bugs.

## Étape 2 – activer le traitement parallèle (la sauce secrète)
Aspose OCR peut répartir la charge de travail sur plusieurs cœurs CPU. C’est ainsi que nous maintenons l’opération **extraire du texte d'un png** rapide, même lorsque vous avez des dizaines de fichiers.

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

Pourquoi définir une limite ? Surcharger les threads peut priver d’autres processus de ressources, surtout sur des serveurs partagés. Quatre cœurs constituent une valeur sûre par défaut pour la plupart des ordinateurs de bureau ; augmentez-la si vous savez que votre matériel peut en supporter davantage.

## Comment le traitement parallèle améliore-t-il la vitesse de l'OCR ?
Le traitement parallèle divise la liste d'images en morceaux qui s'exécutent sur des threads séparés, permettant à chaque cœur de travailler indépendamment. Cela réduit le temps d'exécution total proportionnellement au nombre de cœurs, ainsi un lot de 20 PNGs qui prend 40 secondes sur un seul thread peut se terminer en environ 10 secondes sur une configuration à quatre cœurs.

## Étape 3 – préparer la liste des fichiers PNG
Le tutoriel se concentre sur les fichiers **extraire du texte d'un png**, mais le même code fonctionne pour JPEG, BMP, etc. Placez vos images dans un dossier et référencez‑les ainsi :

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **Note :** Remplacez `YOUR_DIRECTORY` par le chemin absolu ou relatif où se trouvent les fichiers PNG. Si vous devez traiter un dossier dynamique, vous pouvez utiliser `Files.list(Paths.get("YOUR_DIRECTORY"))` pour construire le tableau automatiquement.

## Étape 4 – exécuter l'OCR sur chaque image (le moteur fait le travail lourd)
Même si nous avons activé le parallélisme, nous parcourons toujours le tableau de fichiers. Aspose OCR distribue en interne le travail de reconnaissance sur les threads que nous avons configurés.

```java
for (String imagePath : imageFiles) {
    // Load the image into the engine
    ocrEngine.setImage(imagePath);
    
    // Perform recognition
    OcrResult result = ocrEngine.recognize();
    
    // Guard against empty results
    String text = result.getText();
    if (text == null || text.isEmpty()) {
        System.out.println("[" + imagePath + "] => No text found.");
        continue;
    }
    
    // Print a short preview (first 50 characters)
    System.out.println("[" + imagePath + "] => " +
        text.substring(0, Math.min(50, text.length())) + "...");
}
```

### Pourquoi une boucle et non un flux parallèle ?
Aspose OCR divise déjà le traitement des images en interne en fonction de `ParallelOptions`. Envelopper l'appel dans un flux parallèle externe doublerait le travail et pourrait même dégrader les performances. Faites confiance à la bibliothèque pour gérer les threads.

## Étape 5 – cas limites & conseils pratiques
La classe `License` enregistre votre licence Aspose OCR auprès de la bibliothèque.

| Situation | Action à entreprendre |
|-----------|------------------------|
| **PNG volumineux ( > 10 Mo )** | Augmenter le tas JVM (`-Xmx2g`) ou redimensionner l'image avant de la fournir au moteur. |
| **Formats d'image mixtes** | Utilisez `ocrEngine.setImage(new File(imagePath))` – le moteur détecte automatiquement le format. |
| **Besoin du texte complet, pas seulement d'un aperçu** | Stockez `result.getText()` dans un `StringBuilder` ou écrivez-le dans un fichier pour une analyse ultérieure. |
| **Exécution sur un serveur CI sans interface graphique** | Aucune étape supplémentaire — Aspose OCR fonctionne entièrement en mode headless. |
| **Expiration de licence** | Enregistrez une licence temporaire avec `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` pour éviter les filigranes d'évaluation. |

## Exemple complet fonctionnel
Voici la classe Java complète que vous pouvez copier, coller et exécuter. Elle inclut toutes les parties que nous avons abordées, ainsi que quelques commentaires pour plus de clarté.

```java
import com.aspose.ocr.*;
import com.aspose.ocr.parallel.*;

public class ParallelOcrExample {
    public static void main(String[] args) throws Exception {

        // Step 1: Create and initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Step 2: Enable parallel processing (up to 4 CPU cores)
        ParallelOptions parallelOptions = new ParallelOptions();
        parallelOptions.setMaxDegreeOfParallelism(4); // Adjust as needed
        ocrEngine.setParallelOptions(parallelOptions);

        // Step 3: Define the PNG files to be processed
        String[] imageFiles = {
            "YOUR_DIRECTORY/doc1.png",
            "YOUR_DIRECTORY/doc2.png",
            "YOUR_DIRECTORY/doc3.png",
            "YOUR_DIRECTORY/doc4.png"
        };

        // Step 4: Recognize text from each image (engine handles parallelism internally)
        for (String imagePath : imageFiles) {
            // Load the image
            ocrEngine.setImage(imagePath);

            // Perform OCR
            OcrResult result = ocrEngine.recognize();

            // Extract the recognized text
            String text = result.getText();

            // Guard against empty results
            if (text == null || text.isEmpty()) {
                System.out.println("[" + imagePath + "] => No text found.");
                continue;
            }

            // Step 5: Output a short preview (first 50 characters)
            System.out.println("[" + imagePath + "] => " +
                text.substring(0, Math.min(50, text.length())) + "...");
        }
    }
}
```

### Résultat attendu
Si `doc1.png` contient la phrase « Facture #12345 – Total 250,00 $ », vous verrez quelque chose comme :

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

L'aperçu est tronqué à 50 caractères, mais la chaîne complète se trouve dans `result.getText()` pour tout traitement en aval dont vous avez besoin.

## Questions fréquemment posées
**Q : Puis‑je utiliser ce code avec d’autres formats d’image ?**  
R : Oui. Le moteur OCR détecte automatiquement JPEG, BMP, TIFF et bien d’autres formats sans modification du code.

**Q : Combien de threads devrais‑je allouer pour des performances optimales ?**  
R : Commencez avec le nombre de cœurs CPU physiques (par ex., 4). Augmentez uniquement après avoir surveillé l’utilisation du CPU et de la mémoire.

**Q : Ai‑je besoin d’une licence payante pour une utilisation en production ?**  
R : Une licence complète Aspose OCR supprime les filigranes d'évaluation et débloque toutes les fonctionnalités ; une licence temporaire suffit pour les tests.

**Q : Que faire si certains PNG renvoient du texte vide ?**  
R : Vérifiez que l'image a un contraste suffisant et que le texte n'est pas trop petit. Un pré‑traitement avec un renforcement de l'image peut améliorer les résultats.

**Q : La bibliothèque est‑elle thread‑safe ?**  
R : Oui. La configuration `ParallelOptions` garantit une opération thread‑safe sur plusieurs appels OCR.

## Conclusion
Vous disposez maintenant d'un modèle solide, prêt pour la production, pour **extraire du texte d'un PNG** en utilisant Aspose OCR en Java, et vous avez vu exactement comment activer le traitement parallèle pour la vitesse. Les étapes principales — configuration du moteur, configuration parallèle, préparation de la liste d'images et gestion des résultats — sont toutes couvertes, ainsi qu'une poignée de conseils pratiques pour éviter les problèmes courants.

Et après ? Essayez de remplacer la liste de PNG par une analyse dynamique du répertoire, canalisez la sortie OCR vers un index de recherche comme Elasticsearch, ou expérimentez les paramètres OCR spécifiques à une langue (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). Le ciel est la limite une fois que vous avez maîtrisé le flux de travail principal.

Si vous avez rencontré des particularités ou avez des idées pour étendre ce tutoriel, laissez un commentaire ci‑dessous. Bon codage, et profitez de la transformation de ces images récalcitrantes en texte consultable !

---

**Dernière mise à jour :** 2026-12-13  
**Testé avec :** Aspose OCR 24.11 for Java  
**Auteur :** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## Tutoriels associés

- [Exemple Aspose Ocr Java Convertir Image en Texte Rapide](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Convertir des Images en Texte en Java Guide de Traitement OCR par Lots](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Exemple Aspose Ocr Java Extraire le Texte d'une Image avec GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}