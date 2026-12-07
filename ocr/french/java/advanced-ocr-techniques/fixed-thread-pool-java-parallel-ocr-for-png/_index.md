---
category: general
date: 2026-12-07
description: Apprenez à utiliser un Fixed thread pool java pour extraire du texte
  d'images PNG avec un traitement OCR parallèle, convertir des pages numérisées en
  texte éditable et arrêter en toute sécurité l'executor service.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java permet l'OCR parallèle pour les fichiers PNG,
  vous permettant d'extraire du texte rapidement, de convertir des pages numérisées
  et d'arrêter en toute sécurité l'executor service.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – OCR parallèle pour images PNG
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – OCR parallèle pour PNG
url: /fr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Pool de threads fixe java – OCR parallèle pour PNG

Si vous devez **accélérer l’OCR sur une grande collection de fichiers PNG**, un **fixed thread pool java** vous offre la concurrence dont vous avez besoin tout en maintenant une utilisation des ressources prévisible. Dans ce tutoriel, vous apprendrez comment **extraire du texte à partir de PNG** en parallèle, **convertir le texte des pages numérisées** en chaînes propres, et correctement **arrêter le service d’exécution** afin que votre application se ferme proprement. Vous verrez pourquoi cette approche se met à l’échelle sur des CPU multi‑cœurs et comment Aspose OCR rend l’implémentation simple.

## Réponses rapides
- **Que fait un fixed thread pool java ?** Il crée un nombre fixe de threads de travail qui réutilisent les mêmes threads pour plusieurs tâches, évitant le surcoût de création et de destruction constante des threads.  
- **À quel point l’OCR peut‑il devenir plus rapide ?** Sur une machine à 8 cœurs, le traitement de 200 pages PNG peut passer d’environ 15 minutes (mono‑thread) à moins de 3 minutes avec l’exécution parallèle.  
- **Ai‑je besoin d’une licence pour Aspose OCR ?** Une version d’essai fonctionne sans licence, mais une licence commerciale supprime les filigranes d’évaluation et active la prise en charge complète des langues.  
- **Quelle version de Java est requise ?** Java 17 ou tout JDK récent ; le code compile également avec Java 11 avec quelques ajustements mineurs de syntaxe.  
- **Comment arrêter les threads en toute sécurité ?** Appelez `shutdown()` sur l’exécuteur, puis `awaitTermination` pour laisser les tâches en cours se terminer avant que la JVM ne s’arrête.

## Qu’est‑ce qu’un fixed thread pool java ?
Un **fixed thread pool java** est un `ExecutorService` Java créé avec `Executors.newFixedThreadPool(int)`. Il maintient un nombre constant de threads égal à la taille fournie, les réutilisant pour les tâches `Runnable` ou `Callable` soumises. Cette conception élimine le coût de performance lié à la création de threads et fournit une consommation mémoire prévisible, essentielle lors du traitement simultané de centaines d’images.

## Pourquoi utiliser un fixed thread pool java pour l’OCR ?
Aspose OCR peut traiter jusqu’à **30 langues** et gérer **500 pages par minute** sur un serveur typique à 8 cœurs. En adaptant la taille du pool au nombre de processeurs logiques, vous exploitez pleinement les cycles CPU, obtenant un gain de vitesse quasi‑linéaire sans surcharger le système. Comparé à un pool de threads en cache, un pool fixe empêche les pics de « out‑of‑memory » qui surviennent lorsque des milliers de tâches de courte durée créent de nouveaux threads.

## Ce dont vous aurez besoin
Vous aurez besoin d’un environnement de développement Java, de la bibliothèque Aspose OCR, d’un répertoire d’images PNG à traiter, et de connaissances de base en concurrence Java. Le JDK fournit le cadre d’exécution, tandis qu’Aspose OCR fournit le moteur OCR ; ensemble ils permettent l’extraction de texte en parallèle.

- **Java 17** (ou tout JDK récent) – l’exemple utilise le mot‑clé `var`, mais vous pouvez le remplacer par des types explicites pour les versions plus anciennes.  
- **Aspose.OCR for Java** – obtenez le JAR depuis Maven Central ou téléchargez une version d’essai depuis Aspose.  
- Un dossier contenant les fichiers **PNG** que vous souhaitez traiter (reçus numérisés, pages de livre, captures d’écran, etc.).  
- Familiarité de base avec les concepts de concurrence Java (optionnel mais utile).

C’est tout ce dont vous avez besoin — aucune dépendance externe, aucun conteneur Docker, ni bibliothèque supplémentaire.

## Étape 1 : ajouter la dépendance aspose ocr & licence (optionnel)

Tout d’abord, assurez‑vous que le JAR Aspose OCR est dans votre classpath. Si vous utilisez Maven, ajoutez :

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Si vous n’avez pas de licence, la bibliothèque fonctionne en mode d’évaluation ; le code fonctionne de la même façon. Pour charger une licence (recommandé en production), placez `Aspose.OCR.lic` dans votre dossier resources et utilisez :

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Astuce :** Gardez le fichier de licence hors du contrôle de version pour éviter toute exposition accidentelle.

## Étape 2 : créer une instance `OcrEngine` thread‑safe

`OcrEngine` est la classe centrale d’Aspose OCR. Elle est **thread‑safe** lorsqu’une seule instance est partagée entre les tâches, car les modèles linguistiques sous‑jacents sont chargés une fois et réutilisés.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Réutiliser un seul moteur économise de la mémoire — pensez‑y comme à un spécialiste lourd qui reste sur le poste plutôt que d’engager un nouvel expert pour chaque page.

## Étape 3 : configurer un fixed thread pool java

`Executors.newFixedThreadPool(int)` crée un pool de threads avec un nombre fixe de threads.  
Nous créons maintenant le pool qui exécutera les jobs OCR en parallèle. Nous le dimensionnons au nombre de processeurs logiques afin que chaque cœur reçoive du travail sans sur‑souscription.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Un pool fixe vous donne une utilisation des ressources déterministe, ce qui est crucial lors du traitement de gros lots d’images.

## Étape 4 : lister les fichiers PNG à traiter (extraire le texte des PNG)

Collectez les chemins de fichiers que vous prévoyez d’OCR. En production vous pourriez parcourir un répertoire ou interroger une base de données ; ici nous listons simplement quelques exemples.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Note :** L’extension `.png` est requise pour la détection automatique du format, mais les fichiers JPEG ou TIFF fonctionnent tout aussi bien avec Aspose OCR.

## Étape 5 : soumettre les tâches OCR – traitement OCR parallèle

`Callable` est une interface fonctionnelle similaire à `Runnable` mais pouvant retourner un résultat et lever des exceptions vérifiées.  
Chaque image devient un `Callable<String>` qui renvoie le texte reconnu. Comme l’instance `OcrEngine` est partagée, nous n’avons besoin de passer que le chemin du fichier dans la tâche.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

Envelopper le travail dans un `Future` nous permet de lancer toutes les jobs instantanément et de récupérer les résultats plus tard dans l’ordre original — parfait pour **convertir le texte des pages numérisées** en un seul document.

## Étape 6 : récupérer les résultats et les afficher (convertir le texte des pages numérisées)

`Future` représente le résultat d’un calcul asynchrone.  
Nous attendons maintenant que chaque `Future` se termine et affichons la sortie OCR. L’appel `get()` ne bloque que pour la tâche spécifique, pas pour tout le pool.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

Un exemple de sortie console typique ressemble à :

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Si vous préférez écrire les résultats dans des fichiers, remplacez `System.out.println` par `Files.writeString`.

## Étape 7 : arrêter proprement le service d’exécution

Lorsque chaque tâche est terminée, vous devez **arrêter le service d’exécution** ; sinon les threads non‑daemon maintiennent la JVM en vie et peuvent provoquer des fuites de mémoire.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

Le pattern `awaitTermination` donne au pool la chance de finir le travail en cours avant de forcer l’arrêt — une bonne pratique pour toute application Java de longue durée.

## Problèmes courants et dépannage

- **Out‑of‑memory errors** – Assurez‑vous d’utiliser un pool fixe dimensionné au nombre de cœurs ; un pool en cache peut créer des milliers de threads lors du traitement de nombreux fichiers.  
- **License not found** – Vérifiez que `Aspose.OCR.lic` est dans le classpath et que le chemin passé à `License.load` correspond à son emplacement.  
- **Incorrect language detection** – Définissez explicitement `engine.getLanguage()` si la détection automatique échoue pour des documents non‑anglais.  
- **File not found** – Utilisez des chemins absolus ou vérifiez que le répertoire de travail de votre processus Java pointe vers le dossier contenant les fichiers PNG.

## Questions fréquentes

**Q :** *Puis‑je utiliser cette approche avec d’autres formats d’image ?*  
**A :** Oui. Aspose OCR détecte automatiquement les fichiers JPEG, TIFF, BMP et GIF ; il suffit de changer l’extension dans votre liste.

**Q :** *Combien de threads devrais‑je allouer sur une machine à 4 cœurs ?*  
**A :** Une bonne règle est d’ajuster la taille du pool au nombre de processeurs logiques — ainsi `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` crée quatre threads.

**Q :** *Aspose OCR prend‑il en charge des langues autres que l’anglais ?*  
**A :** Absolument. La bibliothèque supporte plus de 30 langues, dont le chinois, l’arabe et le russe, chacune avec son propre modèle OCR.

**Q :** *Que se passe‑t‑il si une tâche OCR lève une exception ?*  
**A :** L’exception est encapsulée dans le `Future`. Lorsque vous appelez `future.get()`, elle sera re‑levée sous forme d’`ExecutionException`. Gérez‑la avec un bloc try‑catch pour consigner le fichier problématique et poursuivre le traitement.

**Q :** *Est‑il sûr de réutiliser le même `OcrEngine` entre les threads ?*  
**A :** Oui, le moteur est conçu pour être thread‑safe tant que vous évitez de modifier sa configuration après la première utilisation. Créez le moteur une fois avant de soumettre les tâches.

## Conclusion

En combinant un **fixed thread pool java** avec le `OcrEngine` thread‑safe d’Aspose OCR, vous pouvez réduire drastiquement le temps nécessaire à l’extraction de texte à partir de grandes collections de PNG. Le modèle s’adapte au nombre de cœurs CPU, maintient une utilisation mémoire prévisible et assure un arrêt propre du service d’exécution. N’hésitez pas à adapter le code pour écrire les résultats dans des fichiers, l’intégrer à une base de données, ou chaîner le texte extrait dans des pipelines NLP en aval.

---

**Dernière mise à jour :** 2026-12-07  
**Testé avec :** Aspose.OCR 23.9 for Java  
**Auteur :** Aspose

## Tutoriels associés

- [Créer un pool de threads fixe pour l’OCR parallèle en Java](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [OCR d’images en lot en Java – Extraire rapidement le texte des fichiers PNG](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Convertir des images en texte en Java – Guide de traitement OCR en lot](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}