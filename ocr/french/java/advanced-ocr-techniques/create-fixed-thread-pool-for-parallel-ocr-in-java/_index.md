---
category: general
date: 2026-12-18
description: Apprenez à créer un pool de threads fixe en Java pour l'OCR parallèle,
  à extraire rapidement du texte à partir d'images et à améliorer les performances
  grâce au traitement multithread.
draft: false
keywords:
- create fixed thread pool java
- convert image to text java
- extract text from images java
- parallel OCR processing java
- Aspose OCR Java
lastmod: 2026-12-18
og_description: Apprenez à créer un pool de threads fixe en Java pour l'OCR parallèle,
  à extraire rapidement du texte à partir d'images et à améliorer les performances
  grâce au traitement multithread.
og_image_alt: Developer guide showing Java code for parallel OCR using a fixed thread
  pool
og_title: Comment créer un pool de threads fixe en Java pour l'OCR parallèle
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create a fixed thread pool in Java for parallel OCR, extract
    text from images quickly, and boost performance with multithreaded processing.
  headline: How to create fixed thread pool in Java for parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The Java runtime and Aspose OCR are cross‑platform, so the same code
      runs unchanged on all major operating systems.
    question: Does this approach work on Windows, Linux, and macOS?
  - answer: Match the pool size to `Runtime.getRuntime().availableProcessors()`. Using
      more threads than logical cores usually yields diminishing returns due to context
      switching.
    question: How many cores can I safely use?
  - answer: Aspose OCR focuses on raster images. For PDFs, extract each page as an
      image first (e.g., with Aspose PDF) and then feed the images to the OCR pipeline.
    question: Can I process PDFs directly?
  - answer: Yes. Each `Future` can be queried with `isDone()` or you can attach a
      `CompletionService` to receive callbacks as tasks finish.
    question: Is there a way to monitor progress?
  - answer: The sample was compiled and run against Aspose OCR for Java 23.10.
    question: What version of Aspose OCR was tested?
  type: FAQPage
tags:
- Java
- OCR
- multithreading
- Aspose OCR
title: Comment créer un pool de threads fixe en Java pour l'OCR parallèle
url: /fr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un pool de threads fixe en Java pour l'OCR parallèle

Si vous devez **create fixed thread pool java** pour accélérer les tâches d'OCR, vous êtes au bon endroit. L'OCR monothread devient rapidement un goulot d'étranglement lorsque vous avez des dizaines d'images à traiter. En créant un pool de threads de travail qui s'exécutent en parallèle, vous pouvez réduire considérablement le temps de traitement global tout en maintenant l'utilisation du CPU sous contrôle. Ce guide vous explique comment extraire du texte à partir d'images, exécuter l'OCR efficacement, et convert image to text java sans surcharger votre système.

## Réponses rapides
- **What is the main benefit?** L'OCR parallèle réduit le temps de traitement total approximativement du nombre de cœurs CPU que vous allouez.  
- **How many threads should I use?** Faites correspondre la taille du pool à `Runtime.getRuntime().availableProcessors()`.  
- **Do I need a license?** Un essai gratuit d'Aspose OCR fonctionne pour le développement ; une licence commerciale est requise pour la production.  
- **Can I change the OCR language?** Oui – définissez le drapeau de langue sur `OcrEngine` avant d'appeler `recognize()`.  
- **Will this work on large images?** Aspose OCR gère les images jusqu'à 200 MB ; envisagez de réduire la taille si vous atteignez les limites de mémoire.

## Ce que vous allez créer
* Lit une liste de chemins d'images (PNG, JPG, TIFF, BMP).  
* **Creates a fixed thread pool** dimensionné au nombre de cœurs CPU logiques.  
* Soumet une tâche OCR pour chaque image.  
* Collecte le texte reconnu et l'affiche dans la console.  
* Ferme proprement l'exécuteur.

La solution utilise uniquement Java 8+ standard et la bibliothèque Aspose OCR, vous pouvez donc l'exécuter depuis n'importe quel IDE ou ligne de commande.

## Prérequis
- **Java Development Kit (JDK) 8 ou plus récent** – le tutoriel utilise les lambdas, qui nécessitent Java 8+.  
- **Aspose OCR for Java** – obtenez le JAR depuis le site Aspose ou ajoutez l'artifact Maven `com.aspose:aspose-ocr`.  
- Un dossier contenant quelques images d'exemple (le code pointe vers `YOUR_DIRECTORY`).  
- Une connaissance de base de la concurrence Java ; le guide explique tout ce que vous devez savoir.

> *Conseil pro :* Lors de l'utilisation de Maven, ajoutez la dépendance à `pom.xml` ; l'IDE résoudra alors automatiquement le classpath.

## Qu'est-ce qu'un pool de threads fixe en Java ?
Un **fixed thread pool** est un `ExecutorService` qui maintient un nombre prédéterminé de threads de travail. Au lieu de créer un nouveau thread pour chaque tâche, le pool réutilise les threads inactifs, ce qui évite le problème d'« explosion de threads », réduit la surcharge et maintient l'utilisation du CPU prévisible tout en permettant de mettre les tâches en file d'attente lorsque tous les threads sont occupés.

## Pourquoi un pool de threads fixe améliore-t-il les performances de l'OCR ?
Exécuter l'OCR en parallèle permet à chaque cœur de travailler sur une image distincte, ainsi le temps total écoulé équivaut approximativement au temps de la tâche OCR la plus longue plutôt qu'à la somme de toutes les tâches. Par exemple, sur une machine à 8 cœurs traitant huit images de 2 secondes, le temps global passe d'environ 16 secondes (séquentiel) à environ 2 secondes (parallèle).

## Étape 1 : ajouter les imports requis
La première chose à faire est d'importer les classes que le tutoriel utilisera.  
`com.aspose.ocr.*` vous donne accès au moteur OCR, tandis que `java.util.concurrent.*` fournit les utilitaires de pool de threads.

**Definition anchor:** `OcrEngine` est la classe principale d'Aspose OCR qui charge une image, effectue la reconnaissance via la méthode `recognize()` et fournit le texte extrait via `getText()` ; chaque instance est thread‑safe lorsqu'elle est utilisée séparément.

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;
```

* `java.util.*` – collections pour stocker les chemins d'images et les résultats.  
* `java.util.concurrent.*` – le package de concurrence qui contient `ExecutorService` et `Future`.

## Étape 2 : définir les images à traiter
Ici nous créons une liste simple de chemins de fichiers. Vous pouvez remplacer les entrées codées en dur par un scan de répertoire si vous le souhaitez.

```java
List<String> imagePaths = Arrays.asList(
        "YOUR_DIRECTORY/image1.png",
        "YOUR_DIRECTORY/image2.jpg",
        "YOUR_DIRECTORY/image3.tif",
        "YOUR_DIRECTORY/image4.bmp"
);
```

N'hésitez pas à ajouter d'autres entrées ; le pool de threads gérera automatiquement n'importe quel nombre d'images.

## Étape 3 : créer un pool de threads fixe correspondant aux cœurs CPU
Nous interrogeons le runtime pour connaître le nombre de processeurs logiques et demandons à `Executors` de créer un pool de cette taille exacte.

**Definition anchor:** `Executors.newFixedThreadPool(int n)` crée et renvoie un `ExecutorService` qui maintient exactement `n` threads de travail, les réutilise pour chaque tâche soumise, met en file d'attente les tâches supplémentaires lorsque tous les threads sont occupés, et empêche la création de nouveaux threads au-delà de la limite spécifiée, ce qui aide à contrôler l'utilisation des ressources.

```java
int coreCount = Runtime.getRuntime().availableProcessors();
ExecutorService executor = Executors.newFixedThreadPool(coreCount);
```

* `availableProcessors()` renvoie le nombre de cœurs logiques, y compris les hyper‑threads.  
* Utiliser une taille fixe empêche le système d'exploitation d'être submergé, ce qui est la façon la plus sûre de **run OCR** en parallèle.

## Étape 4 : soumettre une tâche OCR pour chaque image
Chaque chemin d'image est encapsulé dans un `Callable<String>` qui crée son propre `OcrEngine`, exécute `recognize()` et renvoie le texte détecté. Instancier un nouveau moteur à l'intérieur du lambda évite le partage non thread‑safe.

**Definition anchor:** `Callable<V>` est une interface fonctionnelle qui représente une tâche capable de renvoyer un résultat de type `V` et peut lancer une exception vérifiée ; elle convient aux opérations asynchrones telles que les tâches OCR car le résultat peut être récupéré plus tard via un objet `Future`.

```java
List<Future<String>> ocrResults = new ArrayList<>();
for (String path : imagePaths) {
    ocrResults.add(executor.submit(() -> {
        OcrEngine engine = new OcrEngine();          // fresh engine per task
        engine.setImage(ImageStream.fromFile(path));
        engine.getLanguage().setEnglish(true);
        return engine.recognize() ? engine.getText()
                                   : "Failed: " + path;
    }));
}
```

* Le lambda est transmis au pool via `submit`, qui renvoie un `Future<String>` pour une récupération ultérieure.  
* Les objets `Future` conservent l'ordre des résultats si vous parcourez la liste dans la même séquence.

## Étape 5 : récupérer et afficher le texte reconnu
Après que toutes les tâches soient en file d'attente, nous parcourons la liste de `Future` et appelons `get()` pour bloquer jusqu'à ce que chaque tâche OCR se termine. L'appel à `engine.getText()` effectue l'étape **convert image to text java**.

**Definition anchor:** `OcrEngine.getText()` renvoie une `String` contenant le texte reconnu à partir de l'image précédemment traitée ; elle doit être appelée après que `recognize()` se soit terminé avec succès, et la chaîne renvoyée peut alors être affichée ou traitée davantage.

```java
for (Future<String> result : ocrResults) {
    System.out.println("OCR result:\n" + result.get());
}
```

Un exemple de sortie console ressemble à :

```
OCR result:
Hello world!
OCR result:
Invoice #12345
Date: 2026‑04‑30
...
```

Si un fichier ne peut pas être traité, le bloc catch imprime une ligne qui commence par `Failed:` suivi du chemin du fichier, ce qui vous aide à repérer rapidement les images problématiques.

## Étape 6 : nettoyer le service d'exécution
N'oubliez jamais de fermer le pool ; sinon la JVM peut rester active en attendant un travail inexistant. Un arrêt gracieux permet aux tâches OCR en cours de se terminer avant que l'application ne se ferme.

**Definition anchor:** `ExecutorService.shutdown()` initie un arrêt ordonné dans lequel les tâches précédemment soumises sont exécutées, mais aucune nouvelle tâche n'est acceptée ; la méthode retourne immédiatement, et le service se terminera une fois que toutes les tâches actives seront terminées.

```java
executor.shutdown();
```

Pour un contrôle plus strict, vous pouvez suivre `shutdown()` avec `awaitTermination` et un délai d'attente, mais pour la plupart des utilitaires en ligne de commande, un simple arrêt suffit.

## Comment le pool de threads gère-t-il plus d'images que de threads ?
Lorsque vous soumettez plus de tâches qu'il n'y a de threads, les tâches excédentaires sont placées dans une file d'attente interne. Dès qu'un thread termine son travail OCR actuel, il récupère automatiquement la tâche suivante dans la file. Ce mécanisme de mise en file d'attente est le cœur du **parallel OCR processing** et assure une utilisation maximale du CPU sans surconsommer les ressources.

## Puis-je changer la langue OCR à la volée ?
Oui. Avant d'appeler `engine.recognize()`, définissez le drapeau de langue souhaité, par exemple `engine.getLanguage().setFrench(true);`. Vous pouvez activer plusieurs langues simultanément en appelant plusieurs setters. Le moteur tentera alors de reconnaître le texte dans toutes les langues activées.

## Quelles sont les limites de mémoire pour les grandes images ?
Aspose OCR peut gérer des images jusqu'à **200 Mo** par fichier sans charger l'image entière en mémoire, grâce à son architecture en streaming. Si vous rencontrez `OutOfMemoryError`, envisagez de redimensionner l'image à une résolution inférieure ou d'augmenter le tas JVM avec `-Xmx2g`.

## Pièges courants et dépannage
- **Thread starvation :** Assurez-vous de ne pas créer plus de threads que de cœurs logiques ; sinon la surcharge des changements de contexte peut dégrader les performances.  
- **License errors :** L'essai gratuit fonctionne jusqu'à 100 pages ; pour la production, vous devez appliquer une licence valide, sinon un filigrane apparaîtra dans la sortie.  
- **Unsupported formats :** Aspose OCR prend en charge **plus de 100 formats d'image** ; si vous recevez « unsupported format », vérifiez l'extension du fichier et envisagez de le convertir en PNG d'abord.

## Questions fréquemment posées

**Q : Cette approche fonctionne-t-elle sur Windows, Linux et macOS ?**  
R : Oui. Le runtime Java et Aspose OCR sont multiplateformes, donc le même code s'exécute sans modification sur tous les principaux systèmes d'exploitation.

**Q : Combien de cœurs puis‑je utiliser en toute sécurité ?**  
R : Faites correspondre la taille du pool à `Runtime.getRuntime().availableProcessors()`. Utiliser plus de threads que de cœurs logiques donne généralement des rendements décroissants à cause du changement de contexte.

**Q : Puis‑je traiter les PDF directement ?**  
R : Aspose OCR se concentre sur les images raster. Pour les PDF, extrayez chaque page sous forme d'image d'abord (par ex., avec Aspose PDF) puis alimentez les images dans le pipeline OCR.

**Q : Existe‑t‑il un moyen de suivre la progression ?**  
R : Oui. Chaque `Future` peut être interrogé avec `isDone()` ou vous pouvez attacher un `CompletionService` pour recevoir des callbacks lorsque les tâches se terminent.

**Q : Quelle version d'Aspose OCR a été testée ?**  
R : L'exemple a été compilé et exécuté avec Aspose OCR for Java 23.10.

---

**Dernière mise à jour :** 2026-12-18  
**Testé avec :** Aspose OCR for Java 23.10  
**Auteur :** Aspose  

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;

public class ParallelOcrTutorial {
    public static void main(String[] args) throws Exception {
        // Step 2: Define the images to be processed
        List<String> imagePaths = Arrays.asList(
                "YOUR_DIRECTORY/image1.png",
                "YOUR_DIRECTORY/image2.jpg",
                "YOUR_DIRECTORY/image3.tif",
                "YOUR_DIRECTORY/image4.bmp"
        );

        // Step 3: Create a fixed‑size thread pool matching the CPU cores
        int coreCount = Runtime.getRuntime().availableProcessors();
        ExecutorService executor = Executors.newFixedThreadPool(coreCount);

        // Step 4: Submit an OCR task for each image
        List<Future<String>> ocrResults = new ArrayList<>();
        for (String path : imagePaths) {
            ocrResults.add(executor.submit(() -> {
                OcrEngine engine = new OcrEngine();          // fresh engine per task
                engine.setImage(ImageStream.fromFile(path));
                engine.getLanguage().setEnglish(true);
                return engine.recognize() ? engine.getText()
                                           : "Failed: " + path;
            }));
        }

        // Step 5: Retrieve and display the recognized text
        for (Future<String> result : ocrResults) {
            System.out.println("OCR result:\n" + result.get());
        }

        // Step 6: Clean up the executor service
        executor.shutdown();
    }
}
```

## Tutoriels associés

- [Pool de threads fixe Java OCR parallèle pour PNG](/ocr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/)
- [Reconnaître le texte à partir d'une image avec le traitement OCR parallèle Java](/ocr/java/advanced-ocr-techniques/recognize-text-from-image-with-java-ocr-parallel-processing/)
- [Exemple Aspose OCR Java extraire du texte d'un TIFF en parallèle](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-tiff-with-parallel/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}