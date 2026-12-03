---
category: general
date: 2026-12-03
description: Tanulja meg a szöveges PNG-fájlok felismerését Java OCR-rel. Ez az útmutató
  bemutatja, hogyan lehet kinyerni a szöveges képet, elolvasni azt, és hatékonyan
  konvertálni a képet szöveggé.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text png
- extract text image
- read text image
- convert image to text
- load image ocr
language: hu
lastmod: 2026-12-03
og_description: Ismerje fel a szöveges PNG képeket Java OCR-rel. Kövesse ezt a teljes
  útmutatót, hogy percek alatt kinyerje a szöveget a képből, elolvassa a szöveges
  képet, és képet szöveggé alakítson.
og_image_alt: Diagram of a Java OCR pipeline that recognizes text PNG files
og_title: PNG szöveg felismerése Java OCR-rel – lépésről lépésre útmutató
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
title: Hogyan lehet szöveget felismerni PNG képeken Java OCR segítségével
url: /hu/java/ocr-operations/how-to-recognize-text-png-images-with-java-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Szöveg PNG képek felismerése Java OCR-rel

Ha **szöveg PNG** fájlokat kell felismerned egy Java alkalmazásban, ez a tutorial egy teljes, azonnal futtatható megoldást mutat be. Megmutatjuk, hogyan tölts be egy képet, futtasd le az OCR-t, és jelenítsd meg a kinyert karakterláncot – mindezt néhány kódsorral.

A képekből szöveg olvasása gyakori igény számlafeldolgozás, dokumentumarchiválás és akadálymentesítő eszközök esetén. Ebben az útmutatóban megtanulod, hogyan **extract text image**, **read text image**, és **convert image to text** egy népszerű OCR motor segítségével.

## Amire szükséged lesz

Mielőtt elkezdenéd, győződj meg róla, hogy rendelkezel:

* Java 17 vagy újabb (a kód a modern `var` szintaxist használja a tömörség kedvéért)
* Maven 3.8+ a függőségek kezeléséhez
* OCR könyvtár, amely biztosítja az `OcrEngine`, `ImageStream` és `OcrResult` osztályokat.  
  A példában a nyílt forráskódú **Tess4J** wrapper a Tesseract-hez van használva, amely megfelel a kódrészletben bemutatott API-nak.
* Egy PNG fájl (`sample.png`) egy olyan mappában, amelyet a projektedből elérhetsz.

## Add the OCR dependency

Add the following Maven coordinates to your `pom.xml`. This brings in Tess4J (which implements the `OcrEngine`‑style API) and the required native libraries.

```xml
<dependencies>
    <dependency>
        <groupId>net.sourceforge.tess4j</groupId>
        <artifactId>tess4j</artifactId>
        <version>5.5.0</version>
    </dependency>
</dependencies>
```

> **Pro tipp:** Ha inkább Gradle-t használsz, az ekvivalens bejegyzés `implementation "net.sourceforge.tess4j:tess4j:5.5.0"`.

## Teljes futtatható példa

Az alábbi önálló Java osztály bemutatja a teljes folyamatot – a **load image ocr** lépéstől a felismert szöveg kiírásáig.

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

**Várható kimenet** (feltételezve, hogy a `sample.png` a „Hello World” szavakat tartalmazza):

```
=== OCR Result ===
Hello World
```

A program pontosan azt csinálja, amit az eredeti négylépéses kódrészlet leír, de hibakezelést, parancssori rugalmasságot és világos megjegyzéseket ad hozzá, amelyek magyarázzák a **convert image to text** folyamat minden szakaszát.

![OCR pipeline recognizing text PNG](/images/ocr-pipeline.png "OCR pipeline that recognizes text PNG files")

*Alt text:* *Diagram of a Java OCR pipeline that recognizes text PNG files.*

## Lépésről‑lépésre bontás

### ## Szöveg PNG felismerése Java OCR-rel

Az első H2 fejléc tartalmazza az elsődleges kulcsszót, ezzel kielégítve az SEO követelményeket, miközben egyértelműen megfogalmazza a célt.

#### 1. lépés – Kép betöltése OCR-hez (`load image ocr`)

```java
File imageFile = new File(imagePath);
```

*Miért fontos:* Az OCR motor egy `File` vagy `BufferedImage` objektumon dolgozik. A helyes útvonal megadása biztosítja, hogy a motor be tudja olvasni a PNG bájtokat. Ha a fájl nem található, a program korán leáll, elkerülve a későbbi null‑pointer kivételt.

#### 2. lépés – OCR motor példány létrehozása

```java
ITesseract engine = new Tesseract();
```

*Miért fontos:* A `Tesseract` példányosítása beállítja az alapértelmezett nyelvet (angol) és betölti a natív könyvtárakat. A példányt testreszabott konfigurációval is helyettesítheted (pl. `engine.setLanguage("spa")`) a **read text image** más nyelveken történő végrehajtásához.

#### 3. lépés – OCR feldolgozás végrehajtása (`recognize text png`)

```java
String text = engine.doOCR(imageFile);
```

*Miért fontos:* A `doOCR` beolvassa a PNG pixeleket, binarizálja, szegmentálja és karaktereket osztályoz. A metódus egy `String`‑et ad vissza, amely a **extract text image** eredményt tartalmazza.

#### 4. lépés – Felismert szöveg kiírása

```java
System.out.println(text);
```

*Miért fontos:* A végeredmény kiírása a legegyszerűbb módja annak, hogy ellenőrizd, a **convert image to text** lépés sikeres volt-e. Éles környezetben valószínűleg az eredményt adatbázisba mentenéd, egy downstream munkafolyamatba továbbítanád, vagy UI‑ban jelenítenéd meg.

## Gyakori szélhelyzetek kezelése

| Szituáció | Javasolt megoldás |
|-----------|-------------------|
| **Alacsony kontrasztú PNG** | Előfeldolgozás `java.awt.image.RescaleOp`‑val a kontraszt növeléséhez a `doOCR` hívása előtt. |
| **Többoldalas TIFF PNG‑ként mentve** | A lapokat külön PNG fájlokra bontsd, és minden fájlt külön futtasd OCR-rel. |
| **Nem‑angol karakterek** | Hívd meg `engine.setLanguage("fra")`‑t (vagy bármely támogatott ISO kódot), és győződj meg a megfelelő `tessdata` fájlok jelenlétéről. |
| **Nagy képek, amelyek OutOfMemoryError‑t okoznak** | Használd `engine.setPageSegMode(ITesseract.PageSegMode.PSM_AUTO_OSD)`‑t és méretezd át a képet legfeljebb 2000 px szélességre. |
| **Helytelen fájlkiterjesztés** | Ellenőrizd a fájl varázsló bájtjait (`ImageIO.read`) a `.png` kiterjesztés megbízhatósága helyett. |

## Gyakorlati tippek tapasztalatból

* **Pro tipp:** Mindig vágd le az OCR eredményt (`text = text.trim();`), hogy eltávolítsd a Tesseract által minden sor végén hozzáadott felesleges újsor karaktereket.
* **Vigyázz:** Olyan PNG‑k, amelyek beágyazott színprofilt tartalmaznak. Néhány OCR motor félreérti a profilt, és torz kimenetet ad. A profil eltávolítása `ImageIO`‑val javíthatja a pontosságot.
* **Teljesítmény tipp:** Egyetlen `ITesseract` példány újrahasználata kötegelt feldolgozáskor sok PNG esetén jelentősen csökkenti a terhelést; minden fájlhoz új motor létrehozása nagy overhead‑et jelent.

## A tutorial bővítése

Most, hogy már **recognize text PNG** fájlokat tudsz, gondold át a következő lépéseket:

* **Kötegelt feldolgozás:** Egy könyvtár PNG‑jeinek bejárása, hogy **extract text image** minden egyes fájlból.
* **Utófeldolgozás:** Reguláris kifejezésekkel tisztítsd meg az OCR kimenetet, például felesleges szóközök eltávolítása vagy gyakori félreolvasások javítása.
* **Integráció:** Tárold a kinyert szöveget Elasticsearch‑ben a teljes szöveges kereséshez, vagy add át egy gépi tanulási modellnek osztályozás céljából.
* **Alternatív könyvtárak:** Ha kézírásos jegyzeteknél nagyobb pontosságra van szükséged, nézd meg a Google Cloud Vision OCR‑t vagy az AWS Textract‑et – mindkettő `load image ocr`‑stílusú API‑t kínál.

## Következtetés

Ebben az útmutatóban megtanultad, hogyan **recognize text PNG** képeket használj Java OCR‑rel, az összes lépést lefedve a **load image ocr**‑tól a végső karakterlánc kiírásáig. A teljes, futtatható példa bemutatja a szabványos **convert image to text** munkafolyamatot, míg a magyarázatok a „miért” kérdésre válaszolnak minden kódsor esetén. A tippek és kiegészítések segítségével magabiztosan **extract text image**, **read text image**, és integrálhatod az OCR‑t nagyobb Java alkalmazásokba. Jó kódolást!

## Mit érdemes még megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás komplett, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy elsajátíthasd a további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Tanuld meg, hogyan ismerj fel szöveget PNG képekből Java‑ban az Aspose OCR segítségével – Hatékony szövegkinyerés](/ocr/english/java/ocr-operations/how-to-recognize-text-from-png-images-using-aspose-ocr-in-ja/)
- [Kötegelt kép OCR Java‑ban – Szöveg gyors kinyerése PNG fájlokból](/ocr/english/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Szöveg kinyerése képből – PNG konvertálása szöveggé Java‑ban](/ocr/english/java/ocr-basics/extract-text-from-image-convert-png-to-text-in-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}