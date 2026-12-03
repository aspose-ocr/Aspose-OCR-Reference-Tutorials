---
category: general
date: 2026-12-03
description: Spusťte postprocesor kontroly pravopisu s Aspose OCR – krok za krokem
  průvodce, který také zahrnuje nastavení Aspose AI, stažení modelu a zpracování výsledků.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: cs
lastmod: 2026-12-03
og_description: Okamžitě spusťte postprocesor kontroly pravopisu. Naučte se, jak nakonfigurovat
  Aspose AI, připojit procesor kontroly pravopisu a získat opravený OCR text v C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Spusťte postprocesor kontroly pravopisu s Aspose OCR – kompletní průvodce
  C#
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
title: Jak spustit postprocesor kontroly pravopisu pomocí Aspose OCR a AI
url: /cs/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak spustit postprocesor kontrola pravopisu pomocí Aspose OCR a AI

Pokud potřebujete **spustit postprocesor kontrola pravopisu** na výstupu OCR, tento průvodce vám ukáže kompletní, připravené řešení. Ať už čistíte naskenované faktury, zpracováváte formuláře nebo vylepšujete text získaný z fotografií, níže uvedené kroky vám umožní připojit AI‑poháněný procesor kontroly pravopisu od Aspose k libovolnému objektu `OcrResult`.

Uvidíte, jak nakonfigurovat AI model, povolit automatické stahování a získat opravený text, aniž byste opustili prostředí C#. Tutoriál také pokrývá volitelné logování, úklid prostředků a běžné úskalí.

## Požadavky

* .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.7+)
* Platná licence Aspose OCR (nebo dočasná zkušební licence)
* Balíčky NuGet `Aspose.OCR` a `Aspose.OCR.AI`
* Základní znalost C# async/await (není vyžadována pro tento synchronní příklad, ale je užitečná pro větší objemy práce)

> **Tip:** Uchovávejte složku s modelem na rychlém SSD úložišti; soubory AI modelu mohou mít několik set megabajtů.

## Co tutoriál pokrývá

* Nastavení volitelného loggeru pro diagnostické výstupy  
* Konfigurace `AsposeAIModelConfig` pro automatické stažení nejnovějšího modelu kontroly pravopisu  
* Inicializace `AsposeAI` a připojení `SpellCheckAIProcessor`  
* Spuštění kroku **run spellcheck postprocessor** na předexistujícím `OcrResult`  
* Extrahování a zobrazení opraveného textu  
* Správné uvolnění AI enginu pro uvolnění nativních prostředků  

Na konci budete mít spustitelnou konzolovou aplikaci, která vypíše opravený OCR text do konzole.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagram ukazující, jak spustit postprocesor kontroly pravopisu na výsledcích OCR pomocí Aspose OCR"}

## Krok 1: Nainstalujte požadované NuGet balíčky

Otevřete složku projektu v terminálu a spusťte:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Tyto balíčky přidávají jádro OCR enginu, AI rozšíření a abstrakce pro logování potřebné pro **procesor kontroly pravopisu**.

## Krok 2: Vytvořte volitelný logger

Logování je užitečné při ladění cest k modelům nebo řešení problémů se stahováním ze sítě. Pokud preferujete tichý běh, nastavte logger na `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Logger implementuje `ILogger`; Aspose AI zapisuje informační zprávy jako „Stahování modelu …“ pouze když je logger přítomen.

## Krok 3: Nakonfigurujte AI model

Model kontroly pravopisu se nachází ve složce, kterou určíte. Nastavením `AllowAutoDownload` na `true` řeknete SDK, aby model automaticky stáhlo, pokud chybí.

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

> **Proč je to důležité:** Bez platné `DirectoryModelPath` AI engine nemůže najít soubory modelu a `RunPostprocessor` vyhodí výjimku. Automatické stažení vás ušetří ručního kopírování velkých archivů modelů.

## Krok 4: Inicializujte AsposeAI a připojte procesor kontroly pravopisu

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` propojí procesor s enginem a zajistí, že konfigurace modelu bude použita pouze pro tento procesor. Můžete připojit více post‑procesorů (např. detekci jazyka) voláním `SetPostProcessor` znovu s jinou instancí.

## Krok 5: Získejte `OcrResult` z jádra OCR enginu

Krok **run spellcheck postprocessor** očekává `OcrResult` vytvořený pomocí `OcrEngine`. Níže je minimální příklad, který načte soubor s obrázkem a provede OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Hraniční případ:** Pokud je obrázek rozmazaný nebo obsahuje ne‑latinské znaky, OCR engine může vrátit text s nízkou důvěrou. Procesor kontroly pravopisu funguje nejlépe na latinském skriptu s vysokou důvěrou; jinak zvažte předzpracování obrázku (odklonění, binarizaci) před OCR.

## Krok 6: Spusťte post‑procesor kontroly pravopisu

Nyní vyvoláte hlavní operaci, na které je tutoriál postaven – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

Metoda mění vnitřní stav `spellChecker`. Návratová hodnota není potřeba, protože procesor ukládá svůj výstup interně.

## Krok 7: Získejte a zobrazte opravený text

Po dokončení post‑procesoru můžete číst opravený text ze sbírky výsledků procesoru.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Očekávaný výstup** (příklad pro jednoduchý obrázek obsahující „Ths is a test“):

```
CORRECTED RESULT
This is a test
```

AI model automaticky opravuje běžné překlepy, chyby interpunkce a problémy s tokenizací.

## Krok 8: Vyčistěte prostředky

`AsposeAI` alokuje nativní paměť pro model. Jeho uvolnění (Dispose) okamžitě uvolní tyto prostředky, což je nezbytné v dlouhodobě běžících službách.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Pokud zapomenete zavolat `Dispose`, můžete v monitoru procesů vidět rostoucí využití paměti.

## Kompletní spustitelný příklad

Zkopírujte následující kód do nového konzolového projektu (`dotnet new console`) a spusťte jej. Podle potřeby upravte `imagePath` a `DirectoryModelPath`.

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

### Co ověřit

1. První řádek v konzoli by měl obsahovat `CORRECTED RESULT`.  
2. Druhý řádek musí obsahovat text po kontrole pravopisu.  
3. Pokud je složka s modelem prázdná, konzole zobrazí průběh stahování (díky loggeru).  

Pokud narazíte na výjimku jako `ModelNotFoundException`, zkontrolujte, že `DirectoryModelPath` ukazuje na zapisovatelnou lokaci a že vaše internetové připojení umožňuje SDK dosáhnout na CDN Aspose.

## Časté otázky a řešení problémů

| Otázka | Odpověď |
|----------|--------|
| **Potřebuji internetové připojení?** | Pouze při prvním spuštění, kdy je model automaticky stažen. Následující spuštění používají soubory v cache. |
| **Mohu spustit procesor na více stránkách?** | Ano. Po `RunPostprocessor` je opravený text každé stránky dostupný přes `spellChecker.GetResult()[i]`. |
| **Je procesor kontroly pravopisu thread‑safe?** | `AsposeAI` instance není thread‑safe. Vytvořte samostatnou instanci pro každý vlákno nebo chraňte volání zámkem. |
| **Co když chci zakázat automatické stahování?** | Nastavte `AllowAutoDownload = false` a ručně umístěte soubory modelu do `DirectoryModelPath`. |
| **Jak změním jazyk modelu kontroly pravopisu?** | Použijte jiný balíček modelu (např. `en‑spell‑check.bin` pro angličtinu, `fr‑spell‑check.bin` pro francouzštinu |

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit procesor kontroly pravopisu s Aspose OCR AI – Kompletní průvodce](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Jak spustit OCR s Aspose – Kompletní průvodce přidáním postprocesoru](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [Jak spustit OCR s Aspose AI – Krok za krokem průvodce](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}