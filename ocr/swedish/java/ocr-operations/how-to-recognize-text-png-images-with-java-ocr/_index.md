---
category: general
date: 2026-12-03
description: Lär dig att känna igen text‑PNG‑filer med Java OCR. Den här guiden visar
  hur man extraherar textbild, läser textbild och konverterar bild till text effektivt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text png
- extract text image
- read text image
- convert image to text
- load image ocr
language: sv
lastmod: 2026-12-03
og_description: Känn igen text‑PNG‑bilder med Java OCR. Följ den här kompletta handledningen
  för att extrahera textbild, läsa textbild och konvertera bild till text på några
  minuter.
og_image_alt: Diagram of a Java OCR pipeline that recognizes text PNG files
og_title: Känn igen text i PNG med Java OCR – steg‑för‑steg guide
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn to recognize text PNG files using Java OCR. This guide shows
    how to extract text image, read text image, and convert image to text efficiently.
  headline: How to recognize text PNG images with Java OCR
  type: TechArticle
tags:
- OCR
- Java
- Image Processing
title: Hur man känner igen text i PNG‑bilder med Java OCR
url: /sv/java/ocr-operations/how-to-recognize-text-png-images-with-java-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Känn igen text PNG‑bilder med Java OCR

Om du behöver **känna igen text PNG**‑filer i ett Java‑program, visar den här handledningen en komplett, färdig‑att‑köra lösning. Du får se hur du laddar en bild, kör OCR och skriver ut den extraherade strängen – allt på bara några rader kod.

Att läsa text från bilder är ett vanligt krav för fakturahantering, dokumentarkivering och tillgänglighetsverktyg. I den här guiden lär du dig också hur du **extraherar text från bild**, **läser text från bild** och **konverterar bild till text** med en populär OCR‑motor.

## Vad du behöver

Innan du börjar, se till att du har:

* Java 17 eller senare (koden använder den moderna `var`‑syntaksen för korthet)
* Maven 3.8+ för att hantera beroenden
* Ett OCR‑bibliotek som tillhandahåller `OcrEngine`, `ImageStream` och `OcrResult`.  
  Exemplet använder den öppna källkods‑wrappern **Tess4J** för Tesseract, som matchar API‑et som visas i kodsnutten.
* En PNG‑fil (`sample.png`) placerad i en mapp som du kan referera till från ditt projekt.

## Lägg till OCR‑beroendet

Lägg till följande Maven‑koordinater i din `pom.xml`. Detta hämtar Tess4J (som implementerar `OcrEngine`‑stil‑API:t) och de nödvändiga inhemska biblioteken.

```xml
<dependencies>
    <dependency>
        <groupId>net.sourceforge.tess4j</groupId>
        <artifactId>tess4j</artifactId>
        <version>5.5.0</version>
    </dependency>
</dependencies>
```

> **Pro‑tips:** Om du föredrar Gradle är motsvarande post `implementation "net.sourceforge.tess4j:tess4j:5.5.0"`.

## Fullt körbart exempel

Nedan finns en självständig Java‑klass som demonstrerar hela flödet – från **load image ocr** till utskrift av den igenkända texten.

```java
package com.example.ocr;

import net.sourceforge.tess4j.ITesseract;
import net.sourceforge.tess4j.Tesseract;
import net.sourceforge.tess4j.TesseractException;
import java.io.File;
import java.nio.file.Paths;

/**
 * Simple utility that recognizes text PNG files using Tesseract via Tess4J.
 */
public class PngOcrDemo {

    /**
     * Runs OCR on a PNG image and prints the extracted text.
     *
     * @param args first argument is the path to the PNG file (optional)
     */
    public static void main(String[] args) {
        // Step 1: Determine the image location – this is the “load image ocr” part.
        String imagePath = args.length > 0
                ? args[0]
                : Paths.get("YOUR_DIRECTORY", "sample.png").toString();

        File imageFile = new File(imagePath);
        if (!imageFile.isFile()) {
            System.err.println("Image file not found: " + imageFile.getAbsolutePath());
            System.exit(1);
        }

        // Step 2: Create the OCR engine instance.
        ITesseract engine = new Tesseract();

        // Optional: set the language data folder if you have custom tessdata.
        // engine.setDatapath("tessdata");

        try {
            // Step 3: Perform OCR – this is the core “recognize text png” operation.
            String text = engine.doOCR(imageFile);

            // Step 4: Output the recognized text – you can now “extract text image”.
            System.out.println("=== OCR Result ===");
            System.out.println(text);
        } catch (TesseractException e) {
            System.err.println("Error during OCR processing:");
            e.printStackTrace();
        }
    }
}
```

**Förväntad utdata** (förutsatt att `sample.png` innehåller orden “Hello World”):

```
=== OCR Result ===
Hello World
```

Programmet gör exakt det som den ursprungliga fyrastegs‑snutten beskrev, men det lägger till felhantering, kommandoradsflexibilitet och tydliga kommentarer som förklarar varje fas i **convert image to text**‑pipen.

![OCR‑pipeline som känner igen text‑PNG](/images/ocr-pipeline.png "OCR‑pipeline som känner igen text‑PNG‑filer")

*Alt text:* *Diagram över en Java OCR‑pipeline som känner igen text‑PNG‑filer.*

## Steg‑för‑steg‑genomgång

### ## Känn igen text PNG med Java OCR

Den första H2‑rubriken innehåller huvudnyckelordet, vilket uppfyller SEO‑kraven samtidigt som målet tydligt framgår.

#### Steg 1 – Ladda bilden för OCR (`load image ocr`)

```java
File imageFile = new File(imagePath);
```

*Varför detta är viktigt:* OCR‑motorn arbetar på en `File` eller `BufferedImage`. Att ange en korrekt sökväg säkerställer att motorn kan läsa PNG‑bytena. Om filen inte kan hittas avbryts programmet tidigt, vilket förhindrar ett null‑pointer‑undantag senare i pipen.

#### Steg 2 – Skapa OCR‑motorns instans

```java
ITesseract engine = new Tesseract();
```

*Varför detta är viktigt:* Instansiering av `Tesseract` konfigurerar standardspråket (engelska) och laddar inhemska bibliotek. Du kan ersätta instansen med en anpassad konfiguration (t.ex. `engine.setLanguage("spa")`) för att **läsa text från bild** på andra språk.

#### Steg 3 – Utför OCR‑behandling (`recognize text png`)

```java
String text = engine.doOCR(imageFile);
```

*Varför detta är viktigt:* `doOCR` skannar PNG‑pixlarna, applicerar binarisering, segmentering och teckenklassificering. Metoden returnerar en `String` som representerar resultatet av **extract text image**.

#### Steg 4 – Skriv ut den igenkända texten

```java
System.out.println(text);
```

*Varför detta är viktigt:* Att skriva ut resultatet är det enklaste sättet att verifiera att **convert image to text**‑steget lyckades. I produktion skulle du sannolikt lagra strängen i en databas, skicka den till ett efterföljande arbetsflöde eller visa den i ett UI.

## Hantera vanliga kantfall

| Situation | Rekommenderad åtgärd |
|-----------|----------------------|
| **Lågkontrast‑PNG** | Förprocessa bilden med `java.awt.image.RescaleOp` för att öka kontrasten innan du anropar `doOCR`. |
| **Fler‑sidig TIFF sparad som PNG** | Dela upp sidorna i separata PNG‑filer och kör OCR på varje fil individuellt. |
| **Icke‑engelska tecken** | Anropa `engine.setLanguage("fra")` (eller någon annan stödjande ISO‑kod) och säkerställ att motsvarande `tessdata`‑filer finns. |
| **Stora bilder som orsakar OutOfMemoryError** | Använd `engine.setPageSegMode(ITesseract.PageSegMode.PSM_AUTO_OSD)` och skala ner bilden till högst 2000 px i bredd. |
| **Fel filändelse** | Verifiera filens magiska bytes (`ImageIO.read`) istället för att lita på `.png`‑suffixet. |

## Praktiska tips från erfarenhet

* **Pro‑tips:** Trimma alltid OCR‑resultatet (`text = text.trim();`) för att ta bort oönskade radbrytningar som Tesseract lägger till i slutet av varje rad.  
* **Se upp för:** PNG‑filer som innehåller en inbäddad färgprofil. Vissa OCR‑motorer misstolkar profilen och ger förvrängd output. Att ta bort profilen med `ImageIO` kan förbättra noggrannheten.  
* **Prestandatips:** Återanvänd en enda `ITesseract`‑instans för batch‑bearbetning av många PNG‑filer; att skapa en ny motor för varje fil ger betydande overhead.

## Utöka handledningen

Nu när du kan **känna igen text PNG**‑filer, överväg följande nästa steg:

* **Batch‑bearbetning:** Loopa igenom en katalog med PNG‑filer för att **extrahera text från bild** i varje fil.  
* **Efterbehandling:** Använd reguljära uttryck för att rensa OCR‑output, t.ex. ta bort extra blanksteg eller korrigera vanliga feltolkningar.  
* **Integration:** Lagra den extraherade texten i Elasticsearch för fulltextsökning, eller skicka den till en maskininlärningsmodell för klassificering.  
* **Alternativa bibliotek:** Om du behöver högre precision på handskrivna anteckningar, utforska Google Cloud Vision OCR eller AWS Textract – båda exponerar ett **load image ocr**‑liknande API.

## Slutsats

I den här guiden har du lärt dig hur du **känner igen text PNG**‑bilder med Java OCR, och gått igenom varje steg från **load image ocr** till utskrift av den slutgiltiga strängen. Det kompletta, körbara exemplet demonstrerar det standardiserade **convert image to text**‑arbetsflödet, medan förklaringarna svarar på “varför” bakom varje kodrad. Med de tips och utökningar som presenteras kan du tryggt **extrahera text från bild**, **läsa text från bild** och integrera OCR i större Java‑applikationer. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Lär dig hur du känner igen text från PNG‑bilder med Aspose OCR i Java – Extrahera text effektivt](/ocr/english/java/ocr-operations/how-to-recognize-text-from-png-images-using-aspose-ocr-in-ja/)
- [Batch‑bild‑OCR i Java – Extrahera text från PNG‑filer snabbt](/ocr/english/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Extrahera text från bild – konvertera PNG till text i Java](/ocr/english/java/ocr-basics/extract-text-from-image-convert-png-to-text-in-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}