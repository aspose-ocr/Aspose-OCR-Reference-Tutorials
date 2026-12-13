---
category: general
date: 2026-12-13
description: Lär dig hur du extraherar text från PNG‑filer i Java med Aspose OCR:s
  parallella motor. Snabb, pålitlig OCR för batch‑bildbehandling.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: Lär dig hur du extraherar text från PNG‑filer i Java med Aspose OCR:s
  parallella bearbetning. Detta steg‑för‑steg Aspose OCR Java‑exempel visar snabb
  konvertering av bilder till text.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: Hur man extraherar text från PNG i Java med parallell OCR
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to extract text from PNG files in Java using Aspose OCR’s
    parallel engine. Fast, reliable OCR for batch image processing.
  headline: How to extract text from PNG in Java using parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The OCR engine auto‑detects JPEG, BMP, TIFF, and many more formats
      without code changes.
    question: Can I use this code with other image formats?
  - answer: Start with the number of physical CPU cores (e.g., 4). Increase only after
      monitoring CPU and memory usage.
    question: How many threads should I allocate for optimal performance?
  - answer: A full Aspose OCR license removes evaluation watermarks and unlocks all
      features; a temporary license is sufficient for testing.
    question: Do I need a paid license for production use?
  - answer: Verify that the image has sufficient contrast and that the text is not
      too small. Pre‑processing with image sharpening can improve results.
    question: What if some PNGs return empty text?
  - answer: Yes. The `ParallelOptions` configuration ensures thread‑safe operation
      across multiple OCR calls.
    question: Is the library thread‑safe?
  type: FAQPage
tags:
- extract text from png
- aspose ocr
- java ocr
- parallel processing
- image to text
title: Hur man extraherar text från PNG i Java med parallell OCR
url: /sv/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man extraherar text från PNG i Java med parallell OCR

Om du behöver **extrahera text från PNG**‑filer snabbt och pålitligt, har du kommit till rätt ställe. Oavsett om du digitaliserar fakturor, omvandlar skärmbilder till sökbara poster eller bygger ett storskaligt arkiv, är konvertering av bilder till text ett kritiskt steg. I den här handledningen får du ett komplett, färdigt körbart Java‑exempel som använder Aspose OCR:s inbyggda parallella motor för att **extrahera text från PNG**‑filer i stor skala.

## Snabba svar
- **Vilket bibliotek använder den här handledningen?** Aspose OCR for Java.  
- **Kan den bearbeta många filer samtidigt?** Ja – den parallella motorn sprider arbete över CPU‑kärnor.  
- **Vilket bildformat demonstreras?** PNG, men samma kod fungerar för JPEG, BMP, TIFF osv.  
- **Behöver jag en licens?** En tillfällig licens tar bort utvärderingsvattenstämplar; en full licens krävs för produktion.  
- **Vilken Java‑version krävs?** Java 8 eller nyare.

## Vad du kommer att lära dig

- Installera Aspose OCR i ett Java‑projekt  
- Aktivera parallell bearbetning för att snabba upp batchjobb  
- Läs in en samling PNG‑filer och **extrahera text från png** effektivt  
- Hantera vanliga fallgropar (stora filer, tomma resultat, tråbegränsningar)  
- Se den fullständiga, körbara källkoden i slutet av artikeln  

I slutet av den här guiden har du en kopiera‑och‑klistra‑lösning som du kan anpassa till vilket bildbaserat textutvinningsflöde som helst.

## Förutsättningar

| Krav | Varför det är viktigt |
|------|-----------------------|
| Java 8 eller nyare | Aspose OCR:s Java‑API riktar sig mot Java 8+ |
| Maven eller Gradle (för beroendehantering) | Förenklar att lägga till Aspose OCR‑biblioteket |
| Några PNG‑bilder du vill bearbeta | Handledningen använder `doc1.png`‑`doc4.png` som exempel |
| Grundläggande kunskap om Java‑syntax | Koden är enkel, men du måste kompilera och köra den |

Om du saknar någon av dessa, hämta den senaste JDK:n från Oracle eller AdoptOpenJDK och sätt upp ett enkelt Maven‑projekt – inget krångligt.

![igenkänna text från bilder diagram](image.png){alt="igenkänna text från bilder diagram"}
[igenkänna text från bilder diagram](image.png)

## Definition av Aspose OCR‑biblioteket

Aspose OCR är ett Java‑bibliotek som konverterar bilder—inklusive PNG—till sökbar, redigerbar text med hjälp av optisk teckenigenkänningsteknik. Det stödjer **50+ bildformat** och kan bearbeta dokument med flera hundra sidor utan att ladda in hela filen i minnet.

## Steg 1 – lägg till Aspose OCR i ditt projekt

Först, låt Maven (eller Gradle) hämta Aspose OCR‑biblioteket. I en `pom.xml`‑fil, lägg till:

Klassen `OcrEngine` utför OCR‑operationer på bilder.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

Om du föredrar Gradle, är motsvarande:

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **Pro tip:** Kontrollera [Aspose OCR Maven‑repo](https://repo.aspose.com/repo) för den senaste versionen. Att hålla biblioteket uppdaterat ger dig de senaste förbättringarna i OCR‑noggrannhet och buggfixar.

## Steg 2 – aktivera parallell bearbetning (den hemliga såsen)

Aspose OCR kan fördela arbetsbelastningen över flera CPU‑kärnor. Det är så vi håller **extrahera text från png**‑operationen snabb, även när du har dussintals filer.

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

Varför sätta en gräns? Att överbelasta trådar kan svälta andra processer, särskilt på delade servrar. Fyra kärnor är en säker standard för de flesta stationära datorer; öka den om du vet att din hårdvara kan hantera mer.

## Hur förbättrar parallell bearbetning OCR‑hastigheten?

Parallell bearbetning delar upp bildlistan i delar som körs på separata trådar, vilket låter varje kärna arbeta självständigt. Detta minskar den totala körtiden ungefär proportionellt mot antalet kärnor, så ett batch på 20 PNG‑filer som tar 40 sekunder på en enda tråd kan slutföras på cirka 10 sekunder på en fyrkärnig konfiguration.

## Steg 3 – förbered listan med PNG‑filer

Handledningen fokuserar på **extrahera text från png**‑filer, men samma kod fungerar för JPEG, BMP osv. Placera dina bilder i en mapp och referera dem så här:

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **Obs:** Ersätt `YOUR_DIRECTORY` med den absoluta eller relativa sökvägen där PNG‑filerna finns. Om du behöver bearbeta en dynamisk mapp kan du använda `Files.list(Paths.get("YOUR_DIRECTORY"))` för att automatiskt bygga arrayen.

## Steg 4 – kör OCR på varje bild (motorn gör det tunga lyftet)

Även om vi aktiverade parallellism, loopar vi fortfarande över filarrayen. Aspose OCR distribuerar internt igenkänningsarbetet över de trådar vi konfigurerat.

```java
for (String imagePath : imageFiles) {
    // Load the image into the engine
    ocrEngine.setImage(imagePath);
    
    // Perform recognition
    OcrResult result = ocrEngine.recognize();
    
    // Guard against empty results
    String text = result.getText();
    if (text == null || text.isEmpty()) {
        System.out.println("[" + imagePath + "] => No text found.");
        continue;
    }
    
    // Print a short preview (first 50 characters)
    System.out.println("[" + imagePath + "] => " +
        text.substring(0, Math.min(50, text.length())) + "...");
}
```

### Varför en loop och inte en parallel stream?

Aspose OCR delar redan bildbehandlingen internt baserat på `ParallelOptions`. Att omsluta anropet i ett externt parallel stream skulle dubblera arbetet och kan faktiskt försämra prestandan. Lita på att biblioteket hanterar trådarna.

## Steg 5 – kantfall & praktiska tips

Klassen `License` registrerar din Aspose OCR‑licens hos biblioteket.

| Situation | Vad man ska göra |
|-----------|-------------------|
| **Stor PNG ( > 10 MB )** | Öka JVM‑heapen (`-Xmx2g`) eller ändra storlek på bilden innan den matas till motorn. |
| **Blandade bildformat** | Använd `ocrEngine.setImage(new File(imagePath))` – motorn autodetekterar formatet. |
| **Behöver hela texten, inte bara en förhandsgranskning** | Spara `result.getText()` i en `StringBuilder` eller skriv till en fil för senare analys. |
| **Kör på en CI‑server utan GUI** | Inga extra steg – Aspose OCR är helt huvudlös. |
| **Licensutgång** | Registrera en tillfällig licens med `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` för att undvika utvärderingsvattenstämplar. |

## Fullt fungerande exempel

Nedan är den kompletta Java‑klassen du kan kopiera, klistra in och köra. Den innehåller alla delar vi diskuterat, plus några kommentarer för tydlighet.

```java
import com.aspose.ocr.*;
import com.aspose.ocr.parallel.*;

public class ParallelOcrExample {
    public static void main(String[] args) throws Exception {

        // Step 1: Create and initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Step 2: Enable parallel processing (up to 4 CPU cores)
        ParallelOptions parallelOptions = new ParallelOptions();
        parallelOptions.setMaxDegreeOfParallelism(4); // Adjust as needed
        ocrEngine.setParallelOptions(parallelOptions);

        // Step 3: Define the PNG files to be processed
        String[] imageFiles = {
            "YOUR_DIRECTORY/doc1.png",
            "YOUR_DIRECTORY/doc2.png",
            "YOUR_DIRECTORY/doc3.png",
            "YOUR_DIRECTORY/doc4.png"
        };

        // Step 4: Recognize text from each image (engine handles parallelism internally)
        for (String imagePath : imageFiles) {
            // Load the image
            ocrEngine.setImage(imagePath);

            // Perform OCR
            OcrResult result = ocrEngine.recognize();

            // Extract the recognized text
            String text = result.getText();

            // Guard against empty results
            if (text == null || text.isEmpty()) {
                System.out.println("[" + imagePath + "] => No text found.");
                continue;
            }

            // Step 5: Output a short preview (first 50 characters)
            System.out.println("[" + imagePath + "] => " +
                text.substring(0, Math.min(50, text.length())) + "...");
        }
    }
}
```

### Förväntad output

Om `doc1.png` innehåller frasen “Invoice #12345 – Total $250.00”, kommer du att se något liknande:

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

Förhandsgranskningen trunkeras efter 50 tecken, men hela strängen finns i `result.getText()` för eventuell efterföljande bearbetning du behöver.

## Vanliga frågor

**Q: Kan jag använda den här koden med andra bildformat?**  
A: Ja. OCR‑motorn autodetekterar JPEG, BMP, TIFF och många fler format utan kodändringar.

**Q: Hur många trådar bör jag allokera för optimal prestanda?**  
A: Börja med antalet fysiska CPU‑kärnor (t.ex. 4). Öka bara efter att ha övervakat CPU‑ och minnesanvändning.

**Q: Behöver jag en betald licens för produktionsanvändning?**  
A: En full Aspose OCR‑licens tar bort utvärderingsvattenstämplar och låser upp alla funktioner; en tillfällig licens räcker för testning.

**Q: Vad händer om vissa PNG‑filer returnerar tom text?**  
A: Verifiera att bilden har tillräcklig kontrast och att texten inte är för liten. Förbehandling med bildskärpning kan förbättra resultatet.

**Q: Är biblioteket trådsäkert?**  
A: Ja. `ParallelOptions`‑konfigurationen säkerställer trådsäker drift över flera OCR‑anrop.

## Slutsats

Du har nu ett robust, produktionsklart mönster för att **extrahera text från PNG** med Aspose OCR i Java, och du har sett exakt hur du aktiverar parallell bearbetning för hastighet. De primära stegen—motorinställning, parallell konfiguration, förberedelse av bildlista och resultat‑hantering—är alla täckta, plus ett antal praktiska tips för att undvika vanliga huvudvärk.

Vad blir nästa steg? Prova att byta PNG‑listan mot en dynamisk katalogskanning, skicka OCR‑utdata till ett sökindex som Elasticsearch, eller experimentera med språk‑specifika OCR‑inställningar (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). Himlen är gränsen när du har bemästrat huvudarbetsflödet.

Om du stöter på några problem eller har idéer för att utöka den här handledningen, lämna en kommentar nedanför. Lycka till med kodandet, och njut av att förvandla dessa envisa bilder till sökbar text!

---

**Senast uppdaterad:** 2026-12-13  
**Testad med:** Aspose OCR 24.11 for Java  
**Författare:** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## Relaterade handledningar

- [Aspose OCR Java‑exempel Konvertera bild till text snabbt](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Konvertera bilder till text i Java – Batch OCR‑bearbetningsguide](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Aspose OCR Java‑exempel Extrahera text från bild med GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}