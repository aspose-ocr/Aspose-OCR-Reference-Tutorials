---
category: general
date: 2026-05-21
description: Vytvořte prohledávatelný PDF pomocí Aspose OCR, zlepšete přesnost OCR
  a naučte se, jak načíst obrázek pro OCR v C#. Krok za krokem tutoriál.
draft: false
keywords:
- create searchable PDF
- improve OCR accuracy
- load image for OCR
- Aspose OCR C#
- PDF output with OCR
language: cs
og_description: Vytvořte prohledávatelný PDF pomocí Aspose OCR. Naučte se, jak zlepšit
  přesnost OCR a načíst obrázek pro OCR v jednom spustitelném příkladu.
og_title: Vytvořte prohledávatelný PDF s Aspose OCR – kompletní průvodce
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
title: Vytvořte prohledávatelný PDF pomocí Aspose OCR – kompletní programovací průvodce
url: /cs/net/ocr-optimization/create-searchable-pdf-with-aspose-ocr-complete-programming-g/
---

# Vytvoření prohledávatelného PDF pomocí Aspose OCR – Kompletní programovací průvodce

Už jste někdy potřebovali **vytvořit prohledávatelné PDF** ze skenovaného obrázku, ale nevedeli jste, kde začít? Nejste v tom sami – mnoho vývojářů narazí na tuto překážku, když poprvé řeší OCR projekty. Dobrou zprávou je, že Aspose OCR dělá celý proces – načtení obrázku, vylepšení snímku pro lepší výsledky a nakonec uložení prohledávatelného PDF – poměrně jednoduchý.

V tomto průvodci projdeme kompletním, end‑to‑end příkladem, který nejen ukazuje, jak **vytvořit prohledávatelné PDF**, ale také demonstruje, jak **zlepšit přesnost OCR** a správný způsob **načtení obrázku pro OCR**. Na konci budete mít připravenou C# konzolovou aplikaci, která vygeneruje prohledávatelné PDF s vloženým původním obrázkem.

## Co se naučíte

- Nastavení Aspose OCR (včetně volitelného GPU zrychlení)  
- Konfigurace enginu pro francouzštinu (nebo jakýkoli jazyk) za účelem **zlepšení přesnosti OCR**  
- Správné **načtení obrázku pro OCR** pomocí `ImageStream`  
- Vytvoření filtračního řetězce pro vyčištění obrázku před rozpoznáním  
- Uložení výsledku jako prohledávatelné PDF se zabudovaným zdrojovým obrázkem  

Žádné externí závislosti kromě Aspose OCR nejsou potřeba a kód funguje na .NET 6+ (nebo .NET Framework 4.6+). Pojďme na to.

---



## Krok 1: Vytvoření prohledávatelného PDF – Povolení GPU a nastavení cesty ke zdrojům  

Pokud máte kompatibilní GPU, jeho zapnutí může rozpoznávání dramaticky zrychlit. I když tento krok přeskočíte, zbytek kódu bude fungovat bez problémů.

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

**Proč je to důležité:** GPU akcelerace snižuje latenci u velkých dávkových úloh a nastavení cesty ke zdrojům zajišťuje, že engine může pracovat bez internetového připojení – ideální pro CI pipeline nebo prostředí bez přístupu k síti.

> **Pro tip:** Pokud běžíte na headless serveru, ověřte, že CUDA ovladače odpovídají verzi zabalené v Aspose OCR; nesoulad verzí může způsobit tiché selhání.

## Krok 2: Zlepšení přesnosti OCR – Vyberte správný jazyk  

Výběr správného jazykového modelu je rychlý způsob, jak zvýšit přesnost. Zde používáme francouzštinu, ale můžete nahradit `OcrLanguage.French` libovolným podporovaným jazykem.

```csharp
var ocrEngine = new OcrEngine
{
    Language = OcrLanguage.French   // improves OCR accuracy for French documents
};
```

**Proč je to důležité:** Jazykově specifické slovníky pomáhají enginu rozpoznat nejednoznačné znaky (např. „œ“ vs. „oe“). Pokud tento krok přeskočíte, engine použije výchozí angličtinu, což může výrazně snížit **zlepšení přesnosti OCR** pro texty v jiných jazycích.

## Krok 3: Načtení obrázku pro OCR – Použití ImageStream  

Nyní **načteme obrázek pro OCR**. Pomocník `ImageStream.FromFile` abstrahuje práci s bitmapou a funguje s většinou běžných formátů (JPG, PNG, TIFF).

```csharp
ocrEngine.Image = ImageStream.FromFile(@"YOUR_DIRECTORY/input.jpg");
```

**Proč je to důležité:** Načtení obrázku tímto způsobem zaručuje, že Aspose obdrží obrázek ve formátu, který může efektivně zpracovat. Pokud byste se pokusili předat surový `Bitmap` přímo, můžete narazit na problémy s řízením paměti u velkých souborů.

## Krok 4: Vytvoření filtračního řetězce pro zvýšení přesnosti  

Čistý obrázek je polovinou úspěchu. Níže uvedený řetězec vyrovnává sklon obrázku a odstraňuje šum pozadí – dva klasické viníci, kteří sabotují **zlepšení přesnosti OCR**.

```csharp
var filterPipeline = new ImageFilterPipeline();
filterPipeline.Add(new DeskewFilter());   // corrects rotation
filterPipeline.Add(new DenoiseFilter()); // reduces grainy artifacts

// Apply the pipeline and replace the original image
ocrEngine.Image = filterPipeline.Apply(ocrEngine.Image);
```

**Proč je to důležité:** Vyrovnání sklonu zajistí, že řádky textu jsou horizontální, zatímco odstranění šumu snižuje falešné znaky. Můžete přidat další filtry (např. `ContrastFilter`), pokud jsou vaše skeny zvláště špatné.

## Krok 5: Provedení OCR rozpoznání  

Po předzpracování obrázku necháme engine udělat svou magii.

```csharp
ocrEngine.Recognize();
```

Tento jediný řádek spustí deep‑learning model za Aspose OCR. Naplní `ocrEngine.Text` čistým textem a zároveň připraví výstup do PDF.

> **Co když je text nesrozumitelný?** Zkontrolujte nastavení jazyka z Kroku 2 a zvažte přidání `BinarizeFilter` do řetězce.

## Krok 6: Uložení výsledku jako prohledávatelné PDF  

Posledním krokem je uložení **prohledávatelného PDF**, kde extrahovaný text leží za původním obrázkem – přesně to, co potřebujete pro právní dokumenty nebo archivaci.

```csharp
ocrEngine.Save(@"YOUR_DIRECTORY/output.pdf",
    new PdfSaveOptions { EmbedOriginalImage = true });
```

**Proč je to důležité:** `EmbedOriginalImage = true` zachovává vizuální věrnost skenu a zároveň umožňuje vyhledávání textu. Pokud nastavíte na `false`, PDF bude obsahovat jen extrahovaný text, což může být užitečné pro lehké archivy.

### Volitelné: Vypsání rozpoznaného textu a JSON  

Pokud chcete zkontrolovat surový výstup, tyto řádky vypíšou čistý text a strukturovaný JSON payload.

```csharp
Console.WriteLine(ocrEngine.Text);               // plain text
Console.WriteLine(ocrEngine.GetResultAsJson());  // JSON with layout info
```

**Očekávaný výstup:** Po spuštění programu uvidíte ve konzoli vytištěné francouzské věty a pod nimi JSON objekt obsahující ohraničující rámečky, skóre důvěry a metadata jazyka.

## Kompletní funkční příklad (připravený ke kopírování)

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

Spusťte program, nastavte `YOUR_DIRECTORY` na složku, která obsahuje `input.jpg` a Aspose OCR zdroje, a získáte `output.pdf` vedle něj.

## Závěr

Nyní máte solidní, produkčně připravený recept na **vytvoření prohledávatelného PDF** souboru s Aspose OCR, přičemž se zároveň naučíte, jak **zlepšit přesnost OCR** a správně **načíst obrázek pro OCR**. Řetězec – GPU (volitelné) → výběr jazyka → načtení obrázku → řetězec filtrů → rozpoznání → uložení PDF – pokrývá všechny klíčové kroky, takže jej můžete přizpůsobit dalším jazykům, větším dávkám nebo jiným výstupním formátům.

Co dál? Zkuste nahradit `PdfSaveOptions` za `DocxSaveOptions` a generovat prohledávatelné Word dokumenty, experimentujte s dalšími filtry jako `ContrastFilter`, nebo integrujte tento kód do ASP.NET Core API pro generování PDF za běhu. Možnosti jsou nekonečné a s tímto základem jste dobře připraveni čelit jakémukoli OCR‑spojenému úkolu.

Máte otázky nebo narazíte na problém? Zanechte komentář a šťastné programování!

## Související tutoriály

- [How to OCR PDF in .NET with Aspose.OCR](/ocr/cs/net/text-recognition/recognize-pdf/)
- [How to extract table from image using Aspose.OCR for .NET](/ocr/cs/net/text-recognition/recognize-table/)
- [How to OCR Image Text with Language Using Aspose.OCR](/ocr/cs/java/ocr-operations/perform-ocr-language-selection/)
