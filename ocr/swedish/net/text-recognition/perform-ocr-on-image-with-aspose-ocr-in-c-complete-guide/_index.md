---
category: general
date: 2026-12-18
description: Utför OCR på bild med Aspose.OCR i C#. Lär dig hur du extraherar text
  från en bild, konverterar bild till text och känner igen text i PNG‑filer.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: sv
lastmod: 2026-12-18
og_description: Utför OCR på bild med Aspose.OCR i C#. Denna handledning visar hur
  du extraherar text från en bild, konverterar bild till text och läser text från
  PNG‑filer.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Utför OCR på bild med Aspose.OCR – steg‑för‑steg C#‑guide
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
title: Utför OCR på bild med Aspose.OCR i C# – komplett guide
url: /sv/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utför OCR på bild med Aspose.OCR i C# – komplett guide

Om du behöver **utföra OCR på bild**-filer i ett .NET‑projekt, ger den här guiden dig en färdig‑att‑köra‑lösning. Med Aspose.OCR kan du **extrahera text från bild**, **konvertera bild till text** och **känna igen text från PNG**‑tillgångar med bara några rader C#‑kod.

Du kommer att se ett komplett, end‑to‑end‑exempel som laddar en kyrillisk språkmodul, matar en PNG‑bild till motorn och skriver ut den igenkända strängen till konsolen. Inga externa tjänster, ingen dold konfiguration – bara koden du kan kopiera, klistra in och köra.

I slutet av handledningen kommer du att kunna **läsa text från bild**‑filer av vilket stödformat som helst och integrera resultatet i dina egna applikationer.

---

## Vad du behöver

| Krav | Orsak |
|------|-------|
| .NET 6.0 or later | Aspose.OCR riktar sig mot .NET Standard 2.0+, så .NET 6+ ger den bästa körmiljön |
| Visual Studio 2022 (or any C# IDE) | För att kompilera och felsöka exemplet |
| Aspose.OCR NuGet package | Tillhandahåller klassen `OcrEngine` och språkstöd |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Demonstrerar **recognize text from PNG** och **read text from image** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## Steg 1 – skapa och konfigurera OCR‑motorn

Det första steget är att instansiera OCR‑motorn. Detta objekt äger all konfiguration som behövs för igenkänning, såsom språkval och bildhantering.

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

**Proffstips:** Om du planerar att bearbeta många bilder i en loop, behåll samma `OcrEngine`‑instans och ändra bara `Image`‑egenskapen mellan anrop. Detta undviker overheaden av att ladda språkdata på nytt upprepade gånger.

---

## Steg 2 – välj språkmodulen

Aspose.OCR stödjer mer än 60 språk. För att uppnå korrekta resultat måste du tala om för motorn vilka språk som förväntas. Det moderna API‑et använder egenskapen `Language` istället för en separat `LoadModule`‑metod.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Om bilden innehåller flera språk, tilldela det språk som täcker majoriteten av tecknen; Aspose.OCR kan hantera blandade skript automatiskt.

---

## Steg 3 – ladda källbilden

OCR‑motorn arbetar med `Image`‑klassen som levereras av Aspose.OCR. Du kan ladda JPEG, BMP, PNG, TIFF och många andra format. Här laddar vi en PNG‑fil som ligger i projektets `Resources`‑mapp.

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

**Vanligt fel:** Att glömma rätt relativ sökväg resulterar i ett `FileNotFoundException`. Att använda `Path.Combine` som visas förhindrar det problemet.

---

## Steg 4 – kör igenkänningsprocessen

Anrop av `Recognize()` startar OCR‑pipeline. Den returnerar `true` när text har upptäckts framgångsrikt.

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

Om `success` är `false` kan du hämta diagnostisk information från `OcrResult`‑objektet.

---

## Steg 5 – skriv ut den igenkända strängen

När igenkänning lyckas innehåller `Text`‑egenskapen i resultatet de extraherade tecknen. Detta uppfyller kravet **convert image to text**.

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

### Förväntad konsolutmatning

```
Recognized text:
Привет мир!
```

Den exakta utmatningen beror på innehållet i `sample_cyrillic.png`. Om bilden innehåller engelsk text blir resultatet den motsvarande engelska strängen.

---

## Valfritt: bearbeta en batch av bilder

Om du behöver **extract text from image**‑filer i en mapp, omslut logiken i en loop. Samma `OcrEngine`‑instans återanvänds för varje fil.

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

Detta mönster håller minnesanvändningen låg och demonstrerar hur man **read text from image**‑batchar effektivt.

---

## Tips för högre noggrannhet

| Tips | Förklaring |
|------|------------|
| **Förbehandla bilden** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` förbättrar kontrasten före igenkänning. |
| **Justera OCR‑konfigurationen** | Ställ in `ocrEngine.Config.Deskew` eller `ocrEngine.Config.NoiseRemoval` när du hanterar snedvridna skanningar. |
| **Använd en högupplöst källa** | Bilder med upplösning ≥ 300 dpi ger mer pålitliga resultat. |
| **Validera utdata** | Efterbehandla `result.Text` med regex‑ eller stavningskontrollbibliotek för att fånga OCR‑artefakter. |

---

## Vanliga frågor

**Q: Kan jag känna igen text från JPEG‑ eller BMP‑filer?**  
A: Ja. Metoden `Image.Load` upptäcker automatiskt formatet, så samma kod fungerar för JPEG, BMP, TIFF och GIF.

**Q: Vad händer om min bild innehåller både kyrilliska och engelska tecken?**  
A: Ställ in språket till ett skript som täcker båda, till exempel `Language.Cyrillic`. Aspose.OCR kan hantera blandade skript utan extra anrop.

**Q: Finns det ett sätt att få en förtroendescore för varje ord?**  
A: Från och med Aspose.OCR 23.3 erbjuder `OcrResult`‑objektet en `Words`‑samling där varje `Word` har en `Confidence`‑egenskap. Ersätt den enkla `result.Text`‑utmatningen med en loop som läser dessa värden om du behöver finfördelad poängsättning.

---

## Slutsats

Du har nu ett komplett, produktionsklart exempel som **perform OCR on image**‑filer med Aspose.OCR i C#. Guiden gick igenom att skapa motorn, välja rätt språk, ladda en PNG‑bild och skriva ut den extraherade strängen – och täcker varje steg som behövs för att **extract text from image**, **convert image to text** och **recognize text from PNG**.

Från och med nu kan du:

* Utforska ytterligare språkmoduler (`Language.Spanish`, `Language.Arabic`, etc.)
* Spara OCR‑resultatet i en databas eller sökindex
* 

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man utför OCR i C# – Extrahera text från bild med Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Hur man utför OCR i C# – Konvertera bild till text med Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Utför OCR på bilder med Aspose.OCR för .NET – Konvertera bild till text](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}