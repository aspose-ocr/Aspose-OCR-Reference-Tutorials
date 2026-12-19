---
category: general
date: 2026-12-18
description: Effectuer la reconnaissance optique de caractères (OCR) sur une image
  avec Aspose.OCR en C#. Apprenez à extraire le texte d’une image, convertir une image
  en texte et reconnaître le texte à partir de fichiers PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: fr
lastmod: 2026-12-18
og_description: Effectuez la reconnaissance optique de caractères (OCR) sur une image
  avec Aspose.OCR en C#. Ce tutoriel vous montre comment extraire du texte d’une image,
  convertir une image en texte et lire le texte à partir de fichiers PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Effectuer la reconnaissance optique de caractères (OCR) sur une image avec
  Aspose.OCR – guide C# étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: Effectuer l’OCR d’une image avec Aspose.OCR en C# – guide complet
url: /fr/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Effectuer une OCR sur une image avec Aspose.OCR en C# – guide complet

Si vous devez **effectuer une OCR sur des fichiers image** dans un projet .NET, ce guide vous fournit une solution prête à l’emploi. En utilisant Aspose.OCR, vous pouvez **extraire du texte d’une image**, **convertir une image en texte**, et **reconnaître du texte à partir d’un PNG** en quelques lignes de code C# seulement.

Vous verrez un exemple complet, de bout en bout, qui charge un module de langue cyrillique, alimente le moteur avec une image PNG, et affiche la chaîne reconnue dans la console. Aucun service externe, aucune configuration cachée – juste le code que vous pouvez copier, coller et exécuter.

À la fin du tutoriel, vous serez capable de **lire du texte à partir d’une image** de n’importe quel format supporté et d’intégrer le résultat dans vos propres applications.

---

## Ce dont vous avez besoin

| Exigence | Raison |
|----------|--------|
| .NET 6.0 ou ultérieur | Aspose.OCR cible .NET Standard 2.0+, donc .NET 6+ offre la meilleure expérience d’exécution |
| Visual Studio 2022 (ou tout IDE C#) | Pour compiler et déboguer l’exemple |
| Package NuGet Aspose.OCR | Fournit la classe `OcrEngine` et le support des langues |
| Un PNG d’exemple contenant du texte (par ex., `sample_cyrillic.png`) | Illustre **reconnaître du texte à partir d’un PNG** et **lire du texte à partir d’une image** |

Installez le package depuis la ligne de commande :

```bash
dotnet add package Aspose.OCR
```

---

## Étape 1 – créer et configurer le moteur OCR

La première étape consiste à instancier le moteur OCR. Cet objet possède toute la configuration nécessaire à la reconnaissance, comme la sélection de la langue et la gestion de l’image.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Astuce :** Si vous prévoyez de traiter de nombreuses images dans une boucle, conservez la même instance `OcrEngine` et ne changez que la propriété `Image` entre les appels. Cela évite le surcoût du rechargement répété des données de langue.

---

## Étape 2 – sélectionner le module de langue

Aspose.OCR prend en charge plus de 60 langues. Pour obtenir des résultats précis, vous devez indiquer au moteur quelle(s) langue(s) il doit attendre. L’API moderne utilise la propriété `Language` plutôt qu’une méthode séparée `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Si l’image contient plusieurs langues, attribuez la langue qui couvre la majorité des caractères ; Aspose.OCR peut gérer automatiquement les scripts mixtes.

---

## Étape 3 – charger l’image source

Le moteur OCR travaille avec la classe `Image` fournie par Aspose.OCR. Vous pouvez charger des JPEG, BMP, PNG, TIFF et bien d’autres formats. Ici, nous chargeons un fichier PNG situé dans le dossier `Resources` du projet.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Erreur fréquente :** Oublier le chemin relatif correct entraîne une `FileNotFoundException`. Utiliser `Path.Combine` comme indiqué évite ce problème.

---

## Étape 4 – exécuter le processus de reconnaissance

Appeler `Recognize()` lance la chaîne de traitement OCR. La méthode renvoie `true` lorsque du texte a été détecté avec succès.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

Si `success` vaut `false`, vous pouvez récupérer des informations de diagnostic depuis l’objet `OcrResult`.

---

## Étape 5 – afficher la chaîne reconnue

Lorsque la reconnaissance réussit, la propriété `Text` du résultat contient les caractères extraits. Cela satisfait l’exigence **convertir une image en texte**.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### Sortie console attendue

```
Recognized text:
Привет мир!
```

La sortie exacte dépend du contenu de `sample_cyrillic.png`. Si l’image contient du texte anglais, le résultat sera la chaîne correspondante en anglais.

---

## Optionnel : traiter un lot d’images

Si vous devez **extraire du texte d’images** dans un dossier, encapsulez la logique dans une boucle. La même instance `OcrEngine` est réutilisée pour chaque fichier.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

Ce modèle maintient une faible consommation mémoire et montre comment **lire du texte à partir d’images** en lot de façon efficace.

---

## Conseils pour une précision accrue

| Astuce | Explication |
|--------|-------------|
| **Pré‑traiter l’image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` améliore le contraste avant la reconnaissance. |
| **Ajuster la configuration OCR** | Définissez `ocrEngine.Config.Deskew` ou `ocrEngine.Config.NoiseRemoval` lorsqu’il s’agit de scans inclinés. |
| **Utiliser une source haute résolution** | Les images avec une résolution ≥ 300 dpi produisent des résultats plus fiables. |
| **Valider la sortie** | Post‑traitez `result.Text` avec des expressions régulières ou des bibliothèques de correction orthographique pour éliminer les artefacts OCR. |

---

## Questions fréquentes

**Q : Puis‑je reconnaître du texte à partir de fichiers JPEG ou BMP ?**  
R : Oui. La méthode `Image.Load` détecte automatiquement le format, donc le même code fonctionne pour JPEG, BMP, TIFF et GIF.

**Q : Que faire si mon image contient à la fois des caractères cyrilliques et anglais ?**  
R : Définissez la langue sur un script qui couvre les deux, par exemple `Language.Cyrillic`. Aspose.OCR gère les scripts mixtes sans appels supplémentaires.

**Q : Existe‑t‑il un moyen d’obtenir un score de confiance pour chaque mot ?**  
R : À partir d’Aspose.OCR 23.3, l’objet `OcrResult` fournit une collection `Words` où chaque `Word` possède une propriété `Confidence`. Remplacez la simple sortie `result.Text` par une boucle qui lit ces valeurs si vous avez besoin d’un scoring granulaire.

---

## Conclusion

Vous disposez maintenant d’un exemple complet, prêt pour la production, qui **effectue une OCR sur des fichiers image** en utilisant Aspose.OCR en C#. Le guide a parcouru la création du moteur, la sélection de la langue appropriée, le chargement d’une image PNG et l’affichage de la chaîne extraite — couvrant chaque étape nécessaire pour **extraire du texte d’une image**, **convertir une image en texte**, et **reconnaître du texte à partir d’un PNG**.

À partir d’ici, vous pouvez :

* Explorer des modules de langue supplémentaires (`Language.Spanish`, `Language.Arabic`, etc.)  
* Stocker le résultat OCR dans une base de données ou un index de recherche  
* 

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to Perform OCR in C# – Extract Text from Image Using Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [How to Perform OCR in C# – Convert Image to Text with Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Perform OCR on Images with Aspose.OCR for .NET – Convert Image to Text](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}