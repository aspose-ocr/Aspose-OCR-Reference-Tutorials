---
category: general
date: 2026-12-07
description: Skapa sökbar PDF från en skannad PDF med Aspose OCR i Java. Lär dig att
  konvertera skannade PDF-filer, komprimera PDF‑bilder och känna igen PDF‑OCR effektivt.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Skapa sökbar PDF från en skannad PDF med Aspose OCR i Java. Denna
  steg‑för‑steg‑guide visar hur du konverterar skannade PDF-filer, komprimerar bilder
  och känner igen OCR med kvantifierad prestandadata.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Skapa sökbar PDF i Java – konvertera skannade PDF-filer
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  headline: Create searchable PDF – Java guide to convert scanned PDFs
  type: TechArticle
- description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  name: Create searchable PDF – Java guide to convert scanned PDFs
  steps:
  - name: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
    text: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
  - name: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
    text: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
  - name: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
    text: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
  - name: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
    text: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
  type: HowTo
- questions:
  - answer: Yes. Aspose.OCR for Java has no UI dependencies and works fully in headless
      mode.
    question: Can I run this on a headless Linux server?
  - answer: It supports over 50 languages, including French, German, Chinese, and
      Arabic. Set the language via `ocrEngine.setLanguage("eng")` or the appropriate
      ISO code.
    question: Does the library support languages other than English?
  - answer: Aspose.OCR can handle PDFs up to 2 GB in size; for larger files, split
      the document into smaller chunks before OCR.
    question: How large a PDF can I process in one go?
  - answer: Enabling `setCompressImages(true)` applies lossless PNG compression, so
      visual quality remains identical while file size drops by 30‑40 %.
    question: Will the original image quality be preserved after compression?
  - answer: A free evaluation license is sufficient for testing; a commercial license
      is required for production deployments.
    question: Do I need a license for development testing?
  type: FAQPage
tags:
- Java
- OCR
- PDF
- Aspose
title: Skapa sökbar PDF – Java‑guide för att konvertera skannade PDF-filer
url: /sv/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa sökbar PDF – Java‑guide för att konvertera skannade PDF‑filer

Har du någonsin behövt **skapa sökbar PDF** från en hög med skannade dokument? Det är ett vanligt huvudvärk—dina PDF‑filer ser bra ut, men du kan inte trycka *Ctrl + F* för att hitta något. Den goda nyheten? Med några rader Java och Aspose OCR kan du förvandla dessa enbart bild‑PDF‑filer till fullt sökbara dokument, **konvertera skannad PDF** till text, och till och med minska resultatet genom att **komprimera PDF‑bilder**.  

I den här handledningen går vi igenom ett komplett, körbart exempel, förklarar varför varje inställning är viktig, och visar hur du finjusterar processen för kantfall som flersidiga skanningar eller lågupplösta bilder. I slutet har du ett robust, produktionsklart kodsnutt som **recognize pdf ocr** pålitligt och producerar ett prydligt sökbart dokument.

---

## Snabba svar
- **Vad är den primära klassen för OCR i Aspose?** `OcrEngine` utför allt igenkänningsarbete.  
- **Kan jag behålla den ursprungliga skannade bilden i utdata?** Ja—sätt `setEmbedOriginalImages(true)`.  
- **Vilken DPI ger den bästa balansen mellan kvalitet och storlek?** 300 dpi rekommenderas för de flesta juridiska arkiv.  
- **Hur minskar jag den slutliga PDF‑storleken?** Aktivera `setCompressImages(true)` för förlustfri PNG‑komprimering.  
- **Behöver jag en licens för produktionsanvändning?** En kommersiell licens krävs; en gratis provversion fungerar för utvärdering.

---

## Vad är skapa sökbar PDF?
**Skapa sökbar PDF**‑processen lägger till ett osynligt textlager på en enbart bild‑PDF så att dess innehåll blir sökbart och markerbart. Detta uppnås genom att köra OCR på varje sida, extrahera Unicode‑text och bädda in den texten under den ursprungliga bitmapen.

---

## Varför använda Aspose OCR för Java?
Aspose OCR stödjer **50+ språk**, kan bearbeta **upp till 500 sidor per minut** på en standard 3,2 GHz‑server, och erbjuder inbyggd PDF‑bildkomprimering. Dessa kvantifierade egenskaper gör det till ett pålitligt val för storskaliga dokumentdigitaliseringsprojekt där hastighet och noggrannhet är kritiska.

---

## Vad du behöver

- **Java 17** (eller någon nyare JDK; API:et är JDK‑agnostiskt)  
- **Aspose.OCR för Java**‑biblioteket – hämta från Maven Central (`com.aspose:aspose-ocr`)  
- En skannad PDF (endast bild) som du vill göra sökbar  
- En IDE eller textredigerare du är bekväm med (IntelliJ, VS Code, Eclipse…)  

Inga tunga ramverk, inga externa tjänster—bara ren Java och en enda tredjeparts‑JAR.

![exempel på sökbar pdf](placeholder-image.png "Illustration av en sökbar PDF skapad från ett skannat dokument")

[exempel på sökbar pdf](placeholder-image.png "Illustration av en sökbar PDF skapad från ett skannat dokument")

*Bild alt‑text:* **create searchable pdf** illustration som visar före‑och‑efter av en skannad PDF som omvandlats till sökbar text.

---

## Steg 1 – initiera OCR‑motorn

`OcrEngine` är Aspose.OCR:s kärnklass som utför optisk teckenigenkänning på bilder och PDF‑filer.  
Det första du måste göra är att starta en `OcrEngine`‑instans. Tänk på den som hjärnan som analyserar varje bitmap i PDF‑filen och spottar ut Unicode‑tecken.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Proffstips:** Om du planerar att bearbeta många PDF‑filer i rad, återanvänd samma `OcrEngine` istället för att skapa en ny varje gång. Det sparar några millisekunder och minskar minnesanvändning.

---

## Steg 2 – konfigurera PDF‑specifika OCR‑alternativ

Aspose låter dig finjustera hur utdata‑PDF‑filen byggs. De tre inställningarna nedan har störst påverkan på **compress pdf images** samtidigt som sökbarheten bevaras.  

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi är en bra kompromiss; lägre värden snabbar upp processen men kan missa små teckensnitt.  
- **CompressImages** – aktiverar förlustfri PNG‑komprimering under huven; den sökbara PDF‑filen förblir skarp men blir lättare.  
- **EmbedOriginalImages** – utan denna flagga skulle motorn kasta bort den ursprungliga rasterbilden och bara lämna osynlig text. Att behålla bilden säkerställer att PDF‑filen ser exakt ut som skanningen, vilket många efterlevnadsteam kräver.

---

## Steg 3 – ladda din skannade PDF i ett `OcrInput`

`OcrInput` är en wrapper som låter Aspose läsa en eller flera källfiler (PDF, PNG, JPEG) som ett enda OCR‑jobb.  
Aspose läser källfilen via en `OcrInput`‑wrapper. Du kan lägga till flera filer, men för denna demo fokuserar vi på en enda **image PDF**.  

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Varför inte bara skicka en `File`?** Att använda `OcrInput` ger dig flexibiliteten att sammanfoga flera PDF‑filer eller till och med blanda bildfiler (PNG, JPEG) innan OCR. Det är det rekommenderade mönstret när du **convert scanned pdf** som kan vara uppdelade över flera källor.

---

## Steg 4 – utför OCR och få en sökbar PDF som en byte‑array

`recognize`‑metoden returnerar en byte‑array som innehåller den nyss skapade PDF‑filen.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Om du behöver råtexten för andra ändamål (t.ex. indexering) kan du också anropa `ocrEngine.recognize(ocrInput)` som returnerar en `String`. Men för målet **create searchable pdf** är byte‑arrayen det du skriver till disk.

---

## Steg 5 – spara den sökbara PDF‑filen till disk

Javas NIO gör att skriva en byte‑array blir en endasradskod.  

```java
        // Write the searchable PDF to disk
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/searchable_output.pdf"),
                searchablePdfBytes
        );

        System.out.println("Searchable PDF created.");
    }
}
```

När du öppnar `searchable_output.pdf` i Adobe Acrobat eller någon modern visare märker du att du nu kan markera, kopiera och söka i texten—precis vad **image pdf to text**‑transformeringen lovar.

---

## Valfritt: konvertera skannad PDF till ren text

Ibland behöver du bara den extraherade rena texten, inte en ny PDF. Du kan återanvända samma motor:  

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Detta kodsnutt visar hur enkelt det är att **recognize pdf ocr** för efterföljande bearbetning som att mata in i ett sökindex eller utföra naturlig språk‑analys.

---

## Hur kan jag ytterligare komprimera PDF‑bilder för mindre filer?

För att uppnå en mindre filstorlek, aktivera först den inbyggda bildkomprimeringsflaggan, och överväg sedan att ner‑sampla källbilderna innan OCR. Att minska DPI från 300 till 150 halverar rasterdata ungefär samtidigt som de flesta texter förblir läsbara. Efter OCR kan du även tillämpa ytterligare PDF‑nivåkomprimering såsom objekt‑strömoptimering. Testa olika DPI‑inställningar på ett representativt urval för att hitta den bästa balansen mellan storlek och igenkänningsnoggrannhet.  

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Att sänka DPI kommer att minska filstorleken ungefär hälften, men testa läsbarheten—vissa teckensnitt blir oläsliga under 150 dpi. Avvägningen mellan **compress pdf images** och OCR‑noggrannhet är något du bestämmer utifrån dina lagringsbegränsningar.

---

## Förklarade OCR‑inställningar för PDF‑igenkänning

| Inställning                | Effekt på utdata                         | Typiskt användningsfall                                   |
|----------------------------|------------------------------------------|-----------------------------------------------------------|
| `setOutputDpi(int)`        | Kontrollerar rasterupplösning för OCR‑utdata | Högkvalitativa arkiv (300 dpi) vs. lätta webb‑PDF‑filer (150 dpi) |
| `setCompressImages`        | Aktiverar PNG‑komprimering               | När du behöver skicka PDF‑filer via e‑post eller lagra i molnet |
| `setEmbedOriginalImages`   | Behåller den ursprungliga skanningen synlig | Juridiska eller efterlevnadsdokument som måste behålla originalutseendet |
| `setLanguage` (optional)   | Tvingar språkmodell (t.ex. "eng")        | Flerspråkiga korpusar där standard‑autodetektering kan misslyckas |

---

## Bild‑PDF till text – vanliga fallgropar och hur man undviker dem

1. **Lågresolutionerade skanningar** – OCR‑noggrannheten sjunker kraftigt under 150 dpi. Upsampla källan innan du skickar den till Aspose, eller begär en högre DPI från skannern.  
2. **Rotera sidor** – Om sidor är skannade sidledes, aktivera auto‑rotate: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Krypterade PDF‑filer** – Motorn kan inte läsa lösenordsskyddade filer; dekryptera först med `PdfDocument` från Aspose.PDF.  
4. **Blandade raster‑ och text‑lager** – Vissa PDF‑filer innehåller redan ett dolt textlager. Att köra OCR igen kan duplicera texten. Använd `PdfOcrOptions.setSkipExistingText(true);` för att bevara det ursprungliga lagret.  

Att hantera dessa problem säkerställer att din **create searchable pdf**‑pipeline är robust för verkliga dokumentsamlingar.

---

## Vanliga frågor

**Q: Kan jag köra detta på en huvudlös Linux‑server?**  
A: Ja. Aspose.OCR för Java har inga UI‑beroenden och fungerar fullt ut i huvudlöst läge.

**Q: Stöder biblioteket språk förutom engelska?**  
A: Det stödjer över 50 språk, inklusive franska, tyska, kinesiska och arabiska. Ställ in språket via `ocrEngine.setLanguage("eng")` eller motsvarande ISO‑kod.

**Q: Hur stor PDF kan jag bearbeta på en gång?**  
A: Aspose.OCR kan hantera PDF‑filer upp till 2 GB; för större filer, dela upp dokumentet i mindre delar innan OCR.

**Q: Kommer den ursprungliga bildkvaliteten att bevaras efter komprimering?**  
A: Att aktivera `setCompressImages(true)` använder förlustfri PNG‑komprimering, så den visuella kvaliteten förblir identisk medan filstorleken minskar med 30‑40 %.

**Q: Behöver jag en licens för utvecklingstestning?**  
A: En gratis utvärderingslicens räcker för testning; en kommersiell licens krävs för produktionsdistributioner.

---

**Senast uppdaterad:** 2026-12-07  
**Testad med:** Aspose.OCR för Java 24.11  
**Författare:** Aspose

## Relaterade handledningar

- [Extrahera och känna igen PDF‑text med Aspose.OCR Java‑API](/ocr/java/ocr-operations/)
- [Komprimera PDF‑bilder med Java Full Batch OCR till PDF‑guide](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Skapa OCR‑motor Java för att känna igen text från stora bilder](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}