---
category: general
date: 2026-12-18
description: Proveďte OCR na obrázku pomocí Aspose.OCR v C#. Naučte se, jak extrahovat
  text z obrázku, převést obrázek na text a rozpoznat text z PNG souborů.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: cs
lastmod: 2026-12-18
og_description: Proveďte OCR na obrázku pomocí Aspose.OCR v C#. Tento tutoriál vám
  ukáže, jak extrahovat text z obrázku, převést obrázek na text a číst text z PNG
  souborů.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Proveďte OCR na obrázku pomocí Aspose.OCR – krok za krokem průvodce C#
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
title: Proveďte OCR na obrázku pomocí Aspose.OCR v C# – kompletní průvodce
url: /cs/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Provádění OCR na obrázku pomocí Aspose.OCR v C# – kompletní průvodce

Pokud potřebujete **perform OCR on image** soubory v .NET projektu, tento průvodce vám poskytne připravené řešení k okamžitému spuštění. Pomocí Aspose.OCR můžete **extract text from image**, **convert image to text** a **recognize text from PNG** aktiva pomocí několika řádků C# kódu.

Uvidíte kompletní, end‑to‑end příklad, který načte modul cyrilické jazykové sady, předá PNG obrázek motoru a vytiskne rozpoznaný řetězec do konzole. Žádné externí služby, žádná skrytá konfigurace—pouze kód, který můžete zkopírovat, vložit a spustit.

Na konci tutoriálu budete schopni **read text from image** soubory libovolného podporovaného formátu a integrovat výsledek do vlastních aplikací.

---

## Co budete potřebovat

| Požadavek | Důvod |
|-------------|--------|
| .NET 6.0 nebo novější | Aspose.OCR cílí na .NET Standard 2.0+, takže .NET 6+ poskytuje nejlepší běhové prostředí |
| Visual Studio 2022 (nebo jakékoli C# IDE) | Pro kompilaci a ladění ukázky |
| Aspose.OCR NuGet package | Poskytuje třídu `OcrEngine` a podporu jazyků |
| Ukázkový PNG obsahující text (např. `sample_cyrillic.png`) | Ukazuje **recognize text from PNG** a **read text from image** |

Nainstalujte balíček z příkazové řádky:

```bash
dotnet add package Aspose.OCR
```

---

## Krok 1 – vytvoření a konfigurace OCR enginu

Prvním krokem je vytvořit instanci OCR enginu. Tento objekt vlastní veškerou konfiguraci potřebnou pro rozpoznávání, jako je výběr jazyka a zpracování obrázku.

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

**Pro tip:** Pokud plánujete zpracovávat mnoho obrázků ve smyčce, udržujte stejnou instanci `OcrEngine` a mezi voláními měňte pouze vlastnost `Image`. Tím se vyhnete režii opakovaného načítání jazykových dat.

---

## Krok 2 – výběr jazykového modulu

Aspose.OCR podporuje více než 60 jazyků. Pro dosažení přesných výsledků musíte motoru říci, jaký jazyk(y) má očekávat. Moderní API používá vlastnost `Language` místo samostatné metody `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Pokud obrázek obsahuje více jazyků, přiřaďte jazyk, který pokrývá většinu znaků; Aspose.OCR dokáže automaticky zpracovat smíšené skripty.

---

## Krok 3 – načtení zdrojového obrázku

OCR engine pracuje s třídou `Image`, kterou poskytuje Aspose.OCR. Můžete načíst JPEG, BMP, PNG, TIFF a mnoho dalších formátů. Zde načteme PNG soubor umístěný ve složce `Resources` projektu.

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

**Common error:** Zapomenutí správné relativní cesty vede k `FileNotFoundException`. Použití `Path.Combine` jak je ukázáno tomuto problému předchází.

---

## Krok 4 – spuštění procesu rozpoznávání

Volání `Recognize()` spustí OCR pipeline. Vrátí `true`, když je text úspěšně detekován.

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

Pokud je `success` `false`, můžete získat diagnostické informace z objektu `OcrResult`.

---

## Krok 5 – výstup rozpoznaného řetězce

Když rozpoznání uspěje, vlastnost `Text` výsledku obsahuje extrahované znaky. Tím se splňuje požadavek **convert image to text**.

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

### Očekávaný výstup v konzoli

```
Recognized text:
Привет мир!
```

Přesný výstup závisí na obsahu `sample_cyrillic.png`. Pokud obrázek obsahuje anglický text, výsledek bude odpovídající anglický řetězec.

---

## Volitelné: zpracování dávky obrázků

Pokud potřebujete **extract text from image** soubory ve složce, zabalte logiku do smyčky. Stejná instance `OcrEngine` se znovu použije pro každý soubor.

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

Tento vzor udržuje nízkou spotřebu paměti a ukazuje, jak efektivně zpracovávat **read text from image** dávky.

---

## Tipy pro vyšší přesnost

| Tip | Vysvětlení |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` zlepšuje kontrast před rozpoznáním. |
| **Adjust the OCR configuration** | Nastavte `ocrEngine.Config.Deskew` nebo `ocrEngine.Config.NoiseRemoval` při práci s nakloněnými skeny. |
| **Use a high‑resolution source** | Obrázky s rozlišením ≥ 300 dpi poskytují spolehlivější výsledky. |
| **Validate the output** | Po‑zpracujte `result.Text` pomocí regexu nebo knihoven pro kontrolu pravopisu, abyste zachytili OCR artefakty. |

---

## Často kladené otázky

**Q: Můžu rozpoznat text z JPEG nebo BMP souborů?**  
A: Ano. Metoda `Image.Load` automaticky detekuje formát, takže stejný kód funguje pro JPEG, BMP, TIFF i GIF.

**Q: Co když můj obrázek obsahuje jak cyrilické, tak anglické znaky?**  
A: Nastavte jazyk na skript, který pokrývá oba, například `Language.Cyrillic`. Aspose.OCR dokáže zpracovat smíšené skripty bez dalších volání.

**Q: Existuje způsob, jak získat skóre důvěry pro každé slovo?**  
A: Od verze Aspose.OCR 23.3 objekt `OcrResult` poskytuje kolekci `Words`, kde každé `Word` má vlastnost `Confidence`. Nahraďte jednoduchý výstup `result.Text` smyčkou, která čte tyto hodnoty, pokud potřebujete detailní hodnocení.

---

## Závěr

Nyní máte kompletní, připravený příklad pro produkci, který **perform OCR on image** soubory pomocí Aspose.OCR v C#. Průvodce vás provedl vytvořením enginu, výběrem vhodného jazyka, načtením PNG obrázku a vytištěním extrahovaného řetězce — pokrývajícím každý krok potřebný k **extract text from image**, **convert image to text** a **recognize text from PNG**.

Odtud můžete:

* Prozkoumejte další jazykové moduly (`Language.Spanish`, `Language.Arabic`, atd.)
* Uložte výsledek OCR do databáze nebo vyhledávacího indexu
* 

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak provést OCR v C# – Extrahovat text z obrázku pomocí Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Jak provést OCR v C# – Převést obrázek na text s Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Provést OCR na obrázcích s Aspose.OCR pro .NET – Převést obrázek na text](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}