---
category: general
date: 2026-12-03
description: Kör stavningskontroll‑efterprocessor med Aspose OCR – steg‑för‑steg‑guide
  som också täcker Aspose AI‑installation, modellnedladdning och resultathantering.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: sv
lastmod: 2026-12-03
og_description: Kör stavningskontrollens efterprocessor omedelbart. Lär dig hur du
  konfigurerar Aspose AI, bifogar en stavningskontrollprocessor och hämtar korrigerad
  OCR‑text i C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Kör stavningskontroll‑efterprocessor med Aspose OCR – komplett C#‑guide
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
title: Hur man kör stavningskontroll‑postprocessor med Aspose OCR och AI
url: /sv/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man kör stavningskontroll‑postprocessor med Aspose OCR och AI

Om du behöver **run spellcheck postprocessor** på OCR‑utdata, visar den här guiden en komplett, färdig‑att‑köra lösning. Oavsett om du rensar skannade fakturor, bearbetar formulär eller förbättrar text som extraherats från foton, låter stegen nedan dig bifoga Asposes AI‑drivna stavningskontroll‑processor till vilket `OcrResult`‑objekt som helst.

Du kommer att se hur du konfigurerar AI‑modellen, aktiverar automatiska nedladdningar och hämtar den korrigerade texten utan att lämna C#‑miljön. Handledningen täcker också valfri loggning, resurshantering och vanliga fallgropar.

## Förutsättningar

* .NET 6.0 eller senare (koden fungerar också med .NET Framework 4.7+)
* En giltig Aspose OCR‑licens (eller en tillfällig utvärderingslicens)
* NuGet‑paketen `Aspose.OCR` och `Aspose.OCR.AI`
* Grundläggande kunskap om C# async/await (krävs inte för detta synkrona exempel, men är användbart för större arbetsbelastningar)

> **Pro tip:** Förvara din modellmapp på snabb SSD‑lagring; AI‑modellfiler kan vara flera hundra megabyte.

## Vad handledningen täcker

* Ställa in en valfri logger för diagnostisk utskrift  
* Konfigurera `AsposeAIModelConfig` för att automatiskt ladda ner den senaste stavningskontrollmodellen  
* Initiera `AsposeAI` och bifoga en `SpellCheckAIProcessor`  
* Köra **run spellcheck postprocessor**‑steget på ett befintligt `OcrResult`  
* Extrahera och visa den korrigerade texten  
* På ett korrekt sätt avyttra AI‑motorn för att frigöra inhemska resurser  

Du avslutar med en körbar konsolapplikation som skriver ut den korrigerade OCR‑texten till konsolen.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagram som visar hur man kör stavningskontroll‑postprocessor på OCR‑resultat med Aspose OCR"}

## Steg 1: Installera erforderliga NuGet‑paket

Öppna din projektmapp i en terminal och kör:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Dessa paket inkluderar kärn‑OCR‑motorn, AI‑tillägget och logg‑abstraktionerna som behövs för **spell check processor**.

## Steg 2: Skapa en valfri logger

Loggning är hjälpsamt medan du finjusterar modellvägar eller felsöker nätverksnedladdningar. Om du föredrar en tyst körning, sätt loggern till `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Loggern implementerar `ILogger`; Aspose AI skriver informationsmeddelanden som “Downloading model …” endast när en logger finns.

## Steg 3: Konfigurera AI‑modellen

Stavningskontrollmodellen finns i en mapp du anger. Genom att sätta `AllowAutoDownload` till `true` instruerar du SDK:n att automatiskt hämta modellen om den saknas.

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

> **Varför detta är viktigt:** Utan en giltig `DirectoryModelPath` kan AI‑motorn inte hitta modellfilerna, och `RunPostprocessor` kommer att kasta ett undantag. Automatisk nedladdning sparar dig från att manuellt kopiera stora modellarkiv.

## Steg 4: Initiera AsposeAI och bifoga stavningskontroll‑processorn

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` länkar processorn till motorn och säkerställer att modellkonfigurationen endast tillämpas på denna processor. Du kan bifoga flera post‑processorer (t.ex. språkdetection) genom att anropa `SetPostProcessor` igen med en annan instans.

## Steg 5: Hämta ett `OcrResult` från kärn‑OCR‑motorn

Steget **run spellcheck postprocessor** förväntar sig ett `OcrResult` som produceras av `OcrEngine`. Nedan är ett minimalt exempel som läser en bildfil och utför OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Edge case:** Om bilden är suddig eller innehåller icke‑latinska tecken, kan OCR‑motorn returnera text med låg förtroendegrad. Stavningskontrollprocessorn fungerar bäst på hög‑förtroende latinskt skript; annars, överväg att förbehandla bilden (räta upp, binarisera) innan OCR.

## Steg 6: Kör stavningskontroll‑post‑processorn

Nu anropar du kärnoperationen som handledningen är byggd kring – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

Metoden modifierar det interna tillståndet för `spellChecker`. Inget returvärde behövs eftersom processorn lagrar sitt resultat internt.

## Steg 7: Hämta och visa den korrigerade texten

När post‑processorn är klar kan du läsa den korrigerade texten från processorns resultatsamling.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Förväntad utskrift** (exempel för en enkel bild som innehåller “Ths is a test”):

```
CORRECTED RESULT
This is a test
```

AI‑modellen korrigerar automatiskt vanliga stavfel, interpunktion och tokeniseringsproblem.

## Steg 8: Rensa resurser

`AsposeAI` allokerar inhemskt minne för modellen. Att avyttra den frigör dessa resurser omedelbart, vilket är viktigt i långvariga tjänster.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Om du glömmer att anropa `Dispose` kan du se ökande minnesanvändning i processövervakaren.

## Fullt körbart exempel

Kopiera följande kod till ett nytt konsolprojekt (`dotnet new console`) och kör det. Justera `imagePath` och `DirectoryModelPath` efter behov.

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

### Vad du ska verifiera

1. Den första konsolraden ska vara `CORRECTED RESULT`.  
2. Den andra raden måste innehålla den stavningskontrollerade texten.  
3. Om modellmappen är tom kommer konsolen att visa nedladdningsförlopp (tack vare loggern).  

Om du stöter på ett undantag som `ModelNotFoundException`, dubbelkolla att `DirectoryModelPath` pekar på en skrivbar plats och att din internetanslutning tillåter SDK:n att nå Asposes CDN.

## Vanliga frågor och felsökning

| Question | Answer |
|----------|--------|
| **Behöver jag en internetanslutning?** | Endast för den första körningen när modellen laddas ner automatiskt. Efterföljande körningar använder de cachade filerna. |
| **Kan jag köra processorn på flera sidor?** | Ja. Efter `RunPostprocessor` är varje sidas korrigerade text åtkomlig via `spellChecker.GetResult()[i]`. |
| **Är stavningskontrollprocessorn trådsäker?** | `AsposeAI`‑instansen är inte trådsäker. Skapa en separat instans per tråd eller skydda anrop med en lås. |
| **Vad händer om jag vill inaktivera automatisk nedladdning?** | Sätt `AllowAutoDownload = false` och placera manuellt modellfilerna i `DirectoryModelPath`. |
| **Hur ändrar jag språk för stavningskontrollmodellen?** | Använd ett annat modellpaket (t.ex. `en‑spell‑check.bin` för engelska, `fr‑spell‑check.bin` för franska) |

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Skapa stavningskontrollprocessor med Aspose OCR AI – Fullständig guide](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Hur man kör OCR med Aspose – Komplett guide för att lägga till en postprocessor](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [hur man kör OCR med Aspose AI – Steg‑för‑steg‑guide](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}