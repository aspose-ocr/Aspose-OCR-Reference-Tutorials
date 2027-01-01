---
category: general
date: 2026-05-21
description: Skapa sökbar PDF med Aspose OCR samtidigt som du förbättrar OCR‑noggrannheten
  och lär dig hur du laddar en bild för OCR i C#. Steg‑för‑steg‑handledning.
draft: false
keywords:
- create searchable PDF
- improve OCR accuracy
- load image for OCR
- Aspose OCR C#
- PDF output with OCR
language: sv
og_description: Skapa sökbar PDF med Aspose OCR. Lär dig hur du förbättrar OCR‑noggrannheten
  och laddar en bild för OCR i ett enda körbart exempel.
og_title: Skapa sökbar PDF med Aspose OCR – Komplett guide
schemas:
- author: Aspose
  dateModified: '2026-05-21'
  description: Create searchable PDF using Aspose OCR while you improve OCR accuracy
    and learn how to load image for OCR in C#. Step‑by‑step tutorial.
  headline: Create Searchable PDF with Aspose OCR – Complete Programming Guide
  type: TechArticle
tags:
- OCR
- Aspose
- PDF
- C#
title: Skapa sökbar PDF med Aspose OCR – Komplett programmeringsguide
url: /sv/net/ocr-optimization/create-searchable-pdf-with-aspose-ocr-complete-programming-g/
---

# Skapa sökbar PDF med Aspose OCR – Komplett programmeringsguide

Har du någonsin behövt **skapa sökbar PDF** från en skannad bild men inte vetat var du skulle börja? Du är inte ensam—många utvecklare stöter på samma hinder när de först ger sig in i OCR‑projekt. Den goda nyheten är att Aspose OCR gör hela kedjan—laddning av bilden, förbättring av bilden för bättre resultat, och slutligen sparande av en sökbar PDF—ganska enkel.

I den här guiden går vi igenom ett fullständigt, end‑to‑end‑exempel som inte bara visar hur du **skapar sökbar PDF**, utan också demonstrerar hur du **förbättrar OCR‑noggrannhet** och det korrekta sättet att **ladda bild för OCR**. I slutet har du en färdig C#‑konsolapp som genererar en sökbar PDF med den ursprungliga bilden inbäddad.

## Vad du kommer att lära dig

- Installera Aspose OCR (inklusive valfri GPU‑acceleration)  
- Konfigurera motorn för franska (eller vilket språk som helst) för att **förbättra OCR‑noggrannhet**  
- Korrekt **ladda bild för OCR** med `ImageStream`  
- Bygga en filter‑pipeline för att rensa bilden innan igenkänning  
- Spara resultatet som en sökbar PDF med källbilden inbäddad  

Inga externa beroenden utöver Aspose OCR behövs, och koden fungerar på .NET 6+ (eller .NET Framework 4.6+). Låt oss dyka in.

---



## Steg 1: Skapa sökbar PDF – Aktivera GPU & ange resurssökväg  

Om du har ett kompatibelt GPU kan du slå på det för att dramatiskt snabba upp igenkänning. Även om du hoppar över detta fungerar resten av koden bra.

```csharp
using Aspose.OCR;
using Aspose.OCR.Gpu;          // optional GPU support
using Aspose.OCR.Pdf;          // PDF output
using Aspose.OCR.Filters;     // pre‑processing filters

// Enable GPU acceleration (optional)
OcrEngine.EnableGpu(true);

// Tell Aspose where to find language data files (offline mode)
OcrEngine.SetResourcesPath(@"YOUR_DIRECTORY/Resources");
```

**Varför detta är viktigt:** GPU‑acceleration minskar latensen på stora batcher, och att ange resurssökvägen säkerställer att motorn kan arbeta utan internetanslutning—perfekt för CI‑pipelines eller luftgapade miljöer.

> **Proffstips:** Om du kör på en huvudlös server, kontrollera att CUDA‑drivrutinerna matchar versionen som levereras med Aspose OCR; fel version kan orsaka tysta fel.

## Steg 2: Förbättra OCR‑noggrannhet – Välj rätt språk  

Att välja rätt språkmodell är en snabb vinst för noggrannheten. Här väljer vi franska, men du kan byta `OcrLanguage.French` mot vilket stödjande språk som helst.

```csharp
var ocrEngine = new OcrEngine
{
    Language = OcrLanguage.French   // improves OCR accuracy for French documents
};
```

**Varför detta är viktigt:** Språkspecifika ordböcker hjälper motorn att lösa tvetydiga tecken (t.ex. “œ” vs “oe”). Om du hoppar över detta steg använder motorn engelska som standard, vilket kan sänka **förbättra OCR‑noggrannhet** kraftigt för icke‑engelska texter.

## Steg 3: Ladda bild för OCR – Använd ImageStream  

Nu **laddar vi bild för OCR**. Hjälpklassen `ImageStream.FromFile` abstraherar bort rå bitmap‑hantering och fungerar med de vanligaste formaten (JPG, PNG, TIFF).

```csharp
ocrEngine.Image = ImageStream.FromFile(@"YOUR_DIRECTORY/input.jpg");
```

**Varför detta är viktigt:** Att ladda bilden på detta sätt garanterar att Aspose får bilden i ett format som den kan bearbeta effektivt. Om du försöker skicka en rå `Bitmap` direkt kan du stöta på minneshanteringsproblem med stora filer.

## Steg 4: Bygg en bild‑filter‑pipeline för att öka noggrannheten  

En ren bild är hälften av striden. Pipen nedan räta upp bilden och tar bort bakgrundsbrus—två klassiska bovar som saboterar **förbättra OCR‑noggrannhet**.

```csharp
var filterPipeline = new ImageFilterPipeline();
filterPipeline.Add(new DeskewFilter());   // corrects rotation
filterPipeline.Add(new DenoiseFilter()); // reduces grainy artifacts

// Apply the pipeline and replace the original image
ocrEngine.Image = filterPipeline.Apply(ocrEngine.Image);
```

**Varför detta är viktigt:** Att räta upp bilden säkerställer att textraderna är horisontella, medan brusreducering minskar falska teckenklumpar. Du kan lägga till fler filter (t.ex. `ContrastFilter`) om dina källskanningar är särskilt dåliga.

## Steg 5: Utför OCR‑igenkänning  

Med bilden förbehandlad låter vi slutligen motorn göra sitt magi.

```csharp
ocrEngine.Recognize();
```

Den där enda raden triggar den djupinlärningsmodell som ligger bakom Aspose OCR. Den fyller `ocrEngine.Text` med vanlig text och förbereder även PDF‑utdata.

> **Vad händer om texten ser förvrängd ut?** Dubbelkolla språkinställningen från Steg 2 och överväg att lägga till ett `BinarizeFilter` i pipen.

## Steg 6: Spara resultatet som en sökbar PDF  

Den sista delen är att spara en **sökbar PDF** där den extraherade texten ligger bakom den ursprungliga bilden—precis vad du behöver för juridiska dokument eller arkivering.

```csharp
ocrEngine.Save(@"YOUR_DIRECTORY/output.pdf",
    new PdfSaveOptions { EmbedOriginalImage = true });
```

**Varför detta är viktigt:** `EmbedOriginalImage = true` bevarar den visuella kvaliteten på skanningen samtidigt som texten blir sökbar. Om du sätter den till `false` kommer PDF‑filen endast innehålla den extraherade texten, vilket kan vara användbart för lätta arkiv.

### Valfritt: Skriv ut igenkänd text & JSON  

Om du vill inspektera råutdata, dumpar dessa rader den rena texten och ett strukturerat JSON‑payload.

```csharp
Console.WriteLine(ocrEngine.Text);               // plain text
Console.WriteLine(ocrEngine.GetResultAsJson());  // JSON with layout info
```

**Förväntad utdata:** Efter att programmet körts ser du de franska meningarna skrivas ut i konsolen, följt av ett JSON‑objekt som innehåller avgränsningsrutor, förtroendescore och språkmetadata.

---

## Fullt fungerande exempel (Kopiera‑klistra‑klart)

```csharp
using Aspose.OCR;
using Aspose.OCR.Gpu;          // optional GPU support
using Aspose.OCR.Pdf;          // PDF output
using Aspose.OCR.Filters;     // pre‑processing filters

// 1️⃣ Enable GPU (optional) and set resources path
OcrEngine.EnableGpu(true);
OcrEngine.SetResourcesPath(@"YOUR_DIRECTORY/Resources");

// 2️⃣ Create and configure the OCR engine (improve OCR accuracy)
var ocrEngine = new OcrEngine { Language = OcrLanguage.French };

// 3️⃣ Load the source image (load image for OCR)
ocrEngine.Image = ImageStream.FromFile(@"YOUR_DIRECTORY/input.jpg");

// 4️⃣ Build filter pipeline (deskew + denoise)
var filterPipeline = new ImageFilterPipeline();
filterPipeline.Add(new DeskewFilter());
filterPipeline.Add(new DenoiseFilter());
ocrEngine.Image = filterPipeline.Apply(ocrEngine.Image);

// 5️⃣ Recognize text
ocrEngine.Recognize();

// 6️⃣ Save as searchable PDF (create searchable PDF)
ocrEngine.Save(@"YOUR_DIRECTORY/output.pdf",
    new PdfSaveOptions { EmbedOriginalImage = true });

// Optional: output text and JSON
Console.WriteLine(ocrEngine.Text);
Console.WriteLine(ocrEngine.GetResultAsJson());
```

Kör programmet, peka `YOUR_DIRECTORY` till en mapp som innehåller `input.jpg` och Aspose OCR‑resurserna, så får du `output.pdf` precis bredvid.

---

## Slutsats

Du har nu ett robust, produktionsklart recept för att **skapa sökbar PDF** med Aspose OCR, samtidigt som du lär dig hur du **förbättrar OCR‑noggrannhet** och korrekt **laddar bild för OCR**. Pipen—GPU (valfritt) → språkval → bildladdning → filterkedja → igenkänning → PDF‑sparande—täcker varje kritiskt steg, så du kan anpassa den till andra språk, större batcher eller olika utdataformat.

Vad blir nästa steg? Prova att byta `PdfSaveOptions` mot `DocxSaveOptions` för att generera sökbara Word‑dokument, experimentera med ytterligare filter som `ContrastFilter`, eller integrera koden i ett ASP.NET Core‑API för on‑the‑fly PDF‑generering. Möjligheterna är oändliga, och med grunden lagd här är du väl rustad att tackla alla OCR‑relaterade utmaningar.

Har du frågor eller stöter på problem? Lämna en kommentar, och lycka till med kodandet!

## Relaterade handledningar

- [Hur man OCR:ar PDF i .NET med Aspose.OCR](/ocr/sv/net/text-recognition/recognize-pdf/)
- [Hur man extraherar tabell från bild med Aspose.OCR för .NET](/ocr/sv/net/text-recognition/recognize-table/)
- [Hur man OCR:ar bildtext med språk med Aspose.OCR](/ocr/sv/java/ocr-operations/perform-ocr-language-selection/)
