---
category: general
date: 2026-12-03
description: exécuter le post‑processeur de vérification orthographique avec Aspose
  OCR – guide étape par étape qui couvre également la configuration d’Aspose AI, le
  téléchargement du modèle et la gestion des résultats.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: fr
lastmod: 2026-12-03
og_description: Exécutez le post-processeur de vérification orthographique instantanément.
  Apprenez comment configurer Aspose AI, attacher un processeur de vérification orthographique
  et récupérer le texte OCR corrigé en C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Exécuter le post‑traitement de vérification orthographique avec Aspose OCR
  – guide complet C#
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  headline: How to run spellcheck postprocessor using Aspose OCR and AI
  type: TechArticle
- description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  name: How to run spellcheck postprocessor using Aspose OCR and AI
  steps:
  - name: The first console line should read `CORRECTED RESULT`.
    text: The first console line should read `CORRECTED RESULT`.
  - name: The second line must contain the spell‑checked text.
    text: The second line must contain the spell‑checked text.
  - name: If the model folder is empty, the console will display download progress
      (thanks to the logger).
    text: If the model folder is empty, the console will display download progress
      (thanks to the logger).
  type: HowTo
tags:
- OCR
- AI
- spellcheck
- Aspose
- C#
title: Comment exécuter le post‑traitement de vérification orthographique avec Aspose
  OCR et l’IA
url: /fr/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment exécuter le post‑processeur de vérification orthographique avec Aspose OCR et AI

Si vous devez **exécuter le post‑processeur de vérification orthographique** sur la sortie OCR, ce guide vous montre une solution complète, prête à l’emploi. Que vous nettoyiez des factures numérisées, traitiez des formulaires ou amélioriez le texte extrait de photos, les étapes ci‑dessous vous permettent d’attacher le processeur de vérification orthographique alimenté par l’AI d’Aspose à n’importe quel objet `OcrResult`.

Vous verrez comment configurer le modèle AI, activer les téléchargements automatiques et récupérer le texte corrigé sans quitter l’environnement C#. Le tutoriel couvre également la journalisation optionnelle, le nettoyage des ressources et les pièges courants.

## Prérequis

* .NET 6.0 ou ultérieur (le code fonctionne également avec .NET Framework 4.7+)
* Une licence Aspose OCR valide (ou une licence d’évaluation temporaire)
* Les packages NuGet `Aspose.OCR` et `Aspose.OCR.AI`
* Une connaissance de base de C# async/await (non requise pour cet exemple synchrone, mais utile pour des charges de travail plus importantes)

> **Astuce :** Conservez votre dossier de modèles sur un stockage SSD rapide ; les fichiers de modèle AI peuvent atteindre plusieurs centaines de mégaoctets.

## Ce que couvre le tutoriel

* Configurer un journaliseur optionnel pour la sortie diagnostique  
* Configurer `AsposeAIModelConfig` pour télécharger automatiquement le dernier modèle de vérification orthographique  
* Initialiser `AsposeAI` et attacher un `SpellCheckAIProcessor`  
* Exécuter l’étape **run spellcheck postprocessor** sur un `OcrResult` pré‑existant  
* Extraire et afficher le texte corrigé  
* Libérer correctement le moteur AI pour libérer les ressources natives  

Vous terminerez avec une application console exécutable qui affiche le texte OCR corrigé dans la console.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagramme montrant comment exécuter le post‑processeur de vérification orthographique sur les résultats OCR à l’aide d’Aspose OCR"}

## Étape 1 : Installer les packages NuGet requis

Ouvrez le dossier de votre projet dans un terminal et exécutez :

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Ces packages apportent le moteur OCR de base, l’extension AI et les abstractions de journalisation nécessaires pour le **processeur de vérification orthographique**.

## Étape 2 : Créer un journaliseur optionnel

La journalisation est utile pendant que vous ajustez les chemins des modèles ou dépannez les téléchargements réseau. Si vous préférez une exécution silencieuse, définissez le journaliseur sur `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Le journaliseur implémente `ILogger` ; Aspose AI écrit des messages d’information tels que « Downloading model … » uniquement lorsqu’un journaliseur est présent.

## Étape 3 : Configurer le modèle AI

Le modèle de vérification orthographique se trouve dans un dossier que vous spécifiez. Mettre `AllowAutoDownload` à `true` indique au SDK de récupérer le modèle automatiquement s’il est manquant.

```csharp
using Aspose.OCR.AI;

AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
{
    // Automatically download the model when it is not found locally
    AllowAutoDownload = true,

    // Folder where the model files are stored (must be writable)
    DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
};
```

> **Pourquoi c’est important :** Sans un `DirectoryModelPath` valide, le moteur AI ne peut pas localiser les fichiers du modèle, et `RunPostprocessor` lèvera une exception. Le téléchargement automatique vous évite de copier manuellement de grandes archives de modèles.

## Étape 4 : Initialiser AsposeAI et attacher le processeur de vérification orthographique

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` lie le processeur au moteur et garantit que la configuration du modèle n’est appliquée qu’à ce processeur. Vous pouvez attacher plusieurs post‑processeurs (par ex., détection de langue) en appelant à nouveau `SetPostProcessor` avec une instance différente.

## Étape 5 : Obtenir un `OcrResult` du moteur OCR de base

L’étape **run spellcheck postprocessor** attend un `OcrResult` produit par `OcrEngine`. Voici un exemple minimal qui lit un fichier image et effectue l’OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Cas limite :** Si l’image est floue ou contient des caractères non latins, le moteur OCR peut renvoyer un texte à faible confiance. Le processeur de vérification orthographique fonctionne mieux sur des scripts latins à haute confiance ; sinon, envisagez de pré‑traiter l’image (redressement, binarisation) avant l’OCR.

## Étape 6 : Exécuter le post‑processeur de vérification orthographique

Vous invoquez maintenant l’opération principale sur laquelle le tutoriel est construit – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

La méthode modifie l’état interne de `spellChecker`. Aucun valeur de retour n’est nécessaire car le processeur stocke sa sortie en interne.

## Étape 7 : Récupérer et afficher le texte corrigé

Après la fin du post‑processeur, vous pouvez lire le texte corrigé à partir de la collection de résultats du processeur.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Sortie attendue** (exemple pour une image simple contenant « Ths is a test » ) :

```
CORRECTED RESULT
This is a test
```

Le modèle AI corrige automatiquement les fautes d’orthographe courantes, les erreurs de ponctuation et les problèmes de tokenisation.

## Étape 8 : Nettoyer les ressources

`AsposeAI` alloue de la mémoire native pour le modèle. Le libérer libère ces ressources rapidement, ce qui est essentiel dans les services de longue durée.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Si vous oubliez d’appeler `Dispose`, vous pouvez constater une augmentation de l’utilisation de la mémoire dans le moniteur de processus.

## Exemple complet exécutable

Copiez le code suivant dans un nouveau projet console (`dotnet new console`) et exécutez‑le. Ajustez `imagePath` et `DirectoryModelPath` selon vos besoins.

```csharp
using System;
using System.IO;
using System.Drawing;               // Requires System.Drawing.Common on .NET Core
using Aspose.OCR;
using Aspose.OCR.AI;
using Aspose.OCR.Logging;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // Step 1: Optional logger
        // -------------------------------------------------
        ILogger logger = new ConsoleLogger();   // set to null to silence output

        // -------------------------------------------------
        // Step 2: Model configuration
        // -------------------------------------------------
        AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
        {
            AllowAutoDownload = true,
            DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
        };

        // -------------------------------------------------
        // Step 3: Initialise AI engine and spell‑check processor
        // -------------------------------------------------
        AsposeAI ai = new AsposeAI(logger);
        SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();
        ai.SetPostProcessor(spellChecker, modelConfig);

        // -------------------------------------------------
        // Step 4: Perform OCR on an image
        // -------------------------------------------------
        string imagePath = "sample-image.png";   // replace with your image file
        using var ocrEngine = new OcrEngine();
        ocrEngine.Image = Image.FromFile(imagePath);
        OcrResult ocrResult = ocrEngine.Recognize();

        // -------------------------------------------------
        // Step 5: Run spell‑check post‑processor
        // -------------------------------------------------
        ai.RunPostprocessor(ocrResult);

        // -------------------------------------------------
        // Step 6: Retrieve corrected text
        // -------------------------------------------------
        string corrected = spellChecker.GetResult()[0].RecognitionText;
        Console.WriteLine("CORRECTED RESULT");
        Console.WriteLine(corrected);

        // -------------------------------------------------
        // Step 7: Dispose of AI engine
        // -------------------------------------------------
        ai.Dispose();
    }
}
```

### Ce qu’il faut vérifier

1. La première ligne de la console doit afficher `CORRECTED RESULT`.  
2. La deuxième ligne doit contenir le texte corrigé.  
3. Si le dossier du modèle est vide, la console affichera la progression du téléchargement (grâce au journaliseur).  

Si vous rencontrez une exception comme `ModelNotFoundException`, vérifiez que le `DirectoryModelPath` pointe vers un emplacement accessible en écriture et que votre connexion Internet permet au SDK d’atteindre le CDN d’Aspose.

## Questions fréquentes et dépannage

| Question | Réponse |
|----------|--------|
| **Ai‑je besoin d’une connexion Internet ?** | Seulement lors de la première exécution lorsque le modèle est téléchargé automatiquement. Les exécutions suivantes utilisent les fichiers en cache. |
| **Puis‑je exécuter le processeur sur plusieurs pages ?** | Oui. Après `RunPostprocessor`, le texte corrigé de chaque page est accessible via `spellChecker.GetResult()[i]`. |
| **Le processeur de vérification orthographique est‑il thread‑safe ?** | L’instance `AsposeAI` n’est pas thread‑safe. Créez une instance distincte par thread ou protégez les appels avec un verrou. |
| **Que faire si je veux désactiver le téléchargement automatique ?** | Définissez `AllowAutoDownload = false` et placez manuellement les fichiers du modèle dans `DirectoryModelPath`. |
| **Comment changer la langue du modèle de vérification orthographique ?** | Utilisez un package de modèle différent (par ex., `en‑spell‑check.bin` pour l’anglais, `fr‑spell‑check.bin` pour le français |

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d’API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un processeur de vérification orthographique avec Aspose OCR AI – Guide complet](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Comment exécuter l’OCR avec Aspose – Guide complet pour ajouter un post‑processeur](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [Comment exécuter l’OCR avec Aspose AI – Guide étape par étape](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}