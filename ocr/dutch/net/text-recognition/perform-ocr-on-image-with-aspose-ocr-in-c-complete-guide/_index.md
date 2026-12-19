---
category: general
date: 2026-12-18
description: Voer OCR uit op een afbeelding met Aspose.OCR in C#. Leer hoe je tekst
  uit een afbeelding kunt extraheren, een afbeelding naar tekst kunt converteren en
  tekst uit PNG‑bestanden kunt herkennen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: nl
lastmod: 2026-12-18
og_description: Voer OCR uit op een afbeelding met Aspose.OCR in C#. Deze tutorial
  laat zien hoe je tekst uit een afbeelding kunt extraheren, een afbeelding naar tekst
  kunt converteren en tekst uit PNG‑bestanden kunt lezen.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Voer OCR uit op afbeelding met Aspose.OCR – stapsgewijze C#‑handleiding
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
title: Voer OCR uit op afbeelding met Aspose.OCR in C# – volledige gids
url: /nl/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Voer OCR uit op afbeelding met Aspose.OCR in C# – volledige gids

Als je **OCR op afbeelding** wilt uitvoeren op bestanden in een .NET‑project, biedt deze gids een kant‑klaar werkende oplossing. Met Aspose.OCR kun je **tekst uit afbeelding extraheren**, **afbeelding naar tekst converteren** en **tekst uit PNG**‑assets herkennen met slechts een paar regels C#‑code.

Je ziet een volledig end‑to‑end voorbeeld dat een Cyrillisch taalmodule laadt, een PNG‑afbeelding aan de engine geeft, en de herkende tekenreeks naar de console print. Geen externe services, geen verborgen configuratie—alleen de code die je kunt kopiëren, plakken en uitvoeren.

Aan het einde van de tutorial kun je **tekst uit afbeelding** lezen van elk ondersteund formaat en het resultaat integreren in je eigen applicaties.

---

## Wat je nodig hebt

| Vereiste | Reden |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR richt zich op .NET Standard 2.0+, dus .NET 6+ biedt de beste runtime‑ervaring |
| Visual Studio 2022 (or any C# IDE) | Voor het compileren en debuggen van het voorbeeld |
| Aspose.OCR NuGet package | Biedt de `OcrEngine`‑klasse en taalondersteuning |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Toont **tekst uit PNG** herkennen en **tekst uit afbeelding** lezen |

Installeer het pakket via de opdrachtregel:

```bash
dotnet add package Aspose.OCR
```

---

## Stap 1 – maak en configureer de OCR‑engine

De eerste stap is het instantieren van de OCR‑engine. Dit object bevat alle configuratie die nodig is voor herkenning, zoals taalselectie en beeldverwerking.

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

**Pro tip:** Als je van plan bent om veel afbeeldingen in een lus te verwerken, houd dan dezelfde `OcrEngine`‑instantie en wijzig alleen de `Image`‑eigenschap tussen oproepen. Dit voorkomt de overhead van het herhaaldelijk opnieuw laden van taaldata.

---

## Stap 2 – selecteer de taalmodule

Aspose.OCR ondersteunt meer dan 60 talen. Om nauwkeurige resultaten te behalen moet je de engine vertellen welke taal/talen verwacht worden. De moderne API gebruikt de `Language`‑eigenschap in plaats van een aparte `LoadModule`‑methode.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Als de afbeelding meerdere talen bevat, wijs dan de taal toe die de meeste tekens dekt; Aspose.OCR kan gemengde scripts automatisch verwerken.

---

## Stap 3 – laad de bronafbeelding

De OCR‑engine werkt met de `Image`‑klasse die door Aspose.OCR wordt geleverd. Je kunt JPEG, BMP, PNG, TIFF en vele andere formaten laden. Hier laden we een PNG‑bestand dat zich bevindt in de `Resources`‑map van het project.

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

**Veelvoorkomende fout:** Het vergeten van het juiste relatieve pad leidt tot een `FileNotFoundException`. Het gebruik van `Path.Combine` zoals getoond voorkomt dat probleem.

---

## Stap 4 – voer het herkenningsproces uit

Het aanroepen van `Recognize()` start de OCR‑pipeline. Het retourneert `true` wanneer tekst succesvol is gedetecteerd.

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

Als `success` `false` is, kun je diagnostische informatie ophalen uit het `OcrResult`‑object.

---

## Stap 5 – geef de herkende tekenreeks weer

Wanneer herkenning slaagt, bevat de `Text`‑eigenschap van het resultaat de geëxtraheerde tekens. Dit voldoet aan de **afbeelding naar tekst converteren**‑vereiste.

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

### Verwachte console‑output

```
Recognized text:
Привет мир!
```

De exacte output hangt af van de inhoud van `sample_cyrillic.png`. Als de afbeelding Engelse tekst bevat, zal het resultaat de overeenkomstige Engelse tekenreeks zijn.

---

## Optioneel: verwerk een batch van afbeeldingen

Als je **tekst uit afbeelding**‑bestanden in een map moet **extraheren**, wikkel de logica dan in een lus. Dezelfde `OcrEngine`‑instantie wordt hergebruikt voor elk bestand.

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

Dit patroon houdt het geheugenverbruik laag en toont hoe je **tekst uit afbeelding**‑batches efficiënt kunt **lezen**.

---

## Tips voor hogere nauwkeurigheid

| Tip | Uitleg |
|-----|--------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` verbetert het contrast vóór herkenning. |
| **Adjust the OCR configuration** | Stel `ocrEngine.Config.Deskew` of `ocrEngine.Config.NoiseRemoval` in bij scheve scans. |
| **Use a high‑resolution source** | Afbeeldingen met een resolutie ≥ 300 dpi leveren betrouwbaardere resultaten. |
| **Validate the output** | Verwerk `result.Text` na afloop met regex‑ of spell‑checking‑bibliotheken om OCR‑artefacten te detecteren. |

---

## Veelgestelde vragen

**Q: Kan ik tekst herkennen uit JPEG‑ of BMP‑bestanden?**  
A: Ja. De `Image.Load`‑methode detecteert automatisch het formaat, dus dezelfde code werkt voor JPEG, BMP, TIFF en GIF.

**Q: Wat als mijn afbeelding zowel Cyrillische als Engelse tekens bevat?**  
A: Stel de taal in op een script dat beide dekt, zoals `Language.Cyrillic`. Aspose.OCR kan gemengde scripts verwerken zonder extra aanroepen.

**Q: Is er een manier om een vertrouwensscore voor elk woord te krijgen?**  
A: Vanaf Aspose.OCR 23.3 biedt het `OcrResult`‑object een `Words`‑collectie waarin elk `Word` een `Confidence`‑eigenschap heeft. Vervang de eenvoudige `result.Text`‑output door een lus die die waarden leest als je een fijnmazige score nodig hebt.

---

## Conclusie

Je hebt nu een volledig, productie‑klaar voorbeeld dat **OCR op afbeelding**‑bestanden uitvoert met Aspose.OCR in C#. De gids heeft stap voor stap laten zien hoe je de engine maakt, de juiste taal selecteert, een PNG‑afbeelding laadt en de geëxtraheerde tekenreeks afdrukt—en zo elke stap behandelt die nodig is om **tekst uit afbeelding** te **extraheren**, **afbeelding naar tekst te converteren**, en **tekst uit PNG** te **herkennen**.

Vanaf hier kun je:

* Verken extra taalmodules (`Language.Spanish`, `Language.Arabic`, etc.)  
* Sla het OCR‑resultaat op in een database of zoekindex  
* 

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids zijn gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe OCR uit te voeren in C# – Tekst uit afbeelding extraheren met Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Hoe OCR uit te voeren in C# – Afbeelding naar tekst converteren met Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [OCR uitvoeren op afbeeldingen met Aspose.OCR voor .NET – Afbeelding naar tekst converteren](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}