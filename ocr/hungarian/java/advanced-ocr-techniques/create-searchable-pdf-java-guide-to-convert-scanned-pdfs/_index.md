---
category: general
date: 2026-12-07
description: Kereshető PDF létrehozása beolvasott PDF-ből az Aspose OCR Java használatával.
  Tanulja meg, hogyan konvertáljon beolvasott PDF-et, tömörítse a PDF képeket, és
  hatékonyan ismerje fel a PDF OCR-t.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Kereshető PDF létrehozása beolvasott PDF-ből az Aspose OCR Java használatával.
  Ez a lépésről‑lépésre útmutató bemutatja, hogyan konvertálhat beolvasott PDF-eket,
  tömörítheti a képeket, és a teljesítményadatokkal alátámasztott OCR-t ismerhet fel.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Kereshető PDF létrehozása Java-ban – beolvasott PDF-ek konvertálása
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
title: Kereshető PDF létrehozása – Java útmutató a beolvasott PDF-ek konvertálásához
url: /hu/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Kereshető PDF létrehozása – Java útmutató beolvasott PDF-ek konvertálásához

Valaha is szükséged volt **kereshető PDF** létrehozására egy halom beolvasott dokumentumból? Ez egy gyakori fejfájás—PDF-jeid rendben néznek ki, de nem tudod használni a *Ctrl + F* keresést. A jó hír? Néhány Java sorral és az Aspose OCR-rel átalakíthatod ezeket a csak képet tartalmazó PDF-eket teljesen kereshető fájlokká, **beolvasott PDF** szöveggé konvertálhatod, és még a **PDF képek tömörítésével** is csökkentheted az eredményt.

Ebben az útmutatóban végigvezetünk egy teljes, futtatható példán, elmagyarázzuk, miért fontos minden beállítás, és megmutatjuk, hogyan finomíthatod a folyamatot olyan szélsőséges esetekben, mint a többoldalas beolvasások vagy az alacsony felbontású képek. A végére egy stabil, termelésre kész kódrészletet kapsz, amely **recognize pdf ocr** megbízhatóan végzi, és rendezett kereshető dokumentumot hoz létre.

---

## Gyors válaszok
- **Mi az Aspose OCR fő osztálya?** `OcrEngine` végzi az összes felismerési feladatot.  
- **Megtarthatom az eredeti beolvasott képet a kimenetben?** Igen—állítsd be a `setEmbedOriginalImages(true)`-t.  
- **Melyik DPI biztosítja a legjobb minőség‑méret egyensúlyt?** 300 dpi ajánlott a legtöbb jogi archívumnál.  
- **Hogyan csökkenthetem a végleges PDF méretét?** Engedélyezd a `setCompressImages(true)`-t a veszteségmentes PNG tömörítéshez.  
- **Szükségem van licencre a termeléshez?** Kereskedelmi licenc szükséges; egy ingyenes próba a kiértékeléshez elegendő.

## Mi a kereshető PDF létrehozása?
A **kereshető PDF létrehozása** folyamat egy láthatatlan szövegréteget ad egy csak képet tartalmazó PDF-hez, így annak tartalma kereshető és kijelölhető lesz. Ezt úgy éri el, hogy minden oldalon OCR-t futtat, Unicode szöveget nyer ki, és azt az eredeti bitmap alá ágyazza.

## Miért használjuk az Aspose OCR-t Java-hoz?
Az Aspose OCR **50+ nyelvet** támogat, képes **akár 500 oldal per perc** feldolgozására egy standard 3,2 GHz szerveren, és beépített PDF kép tömörítést biztosít. Ezek a számszerű képességek megbízható választássá teszik nagy léptékű dokumentumdigitalizációs projektekhez, ahol a sebesség és a pontosság kritikus.

## Amire szükséged lesz
- **Java 17** (vagy bármely friss JDK; az API JDK‑agnosztikus)  
- **Aspose.OCR for Java** könyvtár – szerezd be a Maven Centralból (`com.aspose:aspose-ocr`)  
- Egy beolvasott PDF (csak kép), amelyet kereshetővé szeretnél tenni  
- Egy IDE vagy szövegszerkesztő, amivel kényelmesen dolgozol (IntelliJ, VS Code, Eclipse…)  

Nincs nehéz keretrendszer, nincs külső szolgáltatás—csak tiszta Java és egyetlen harmadik fél JAR.

![kereshető pdf példa](placeholder-image.png "Illusztráció egy beolvasott dokumentumból létrehozott kereshető PDF-ről")

[kereshető pdf példa](placeholder-image.png "Illusztráció egy beolvasott dokumentumból létrehozott kereshető PDF-ről")

*Kép alternatív szöveg:* **kereshető pdf** illusztráció, amely a beolvasott PDF átalakítását mutatja kereshető szöveggé előtte‑utána.

## 1. lépés – az OCR motor inicializálása
`OcrEngine` az Aspose.OCR központi osztálya, amely optikai karakterfelismerést végez képeken és PDF-eken.  
Az első dolog, amit tenned kell, hogy elindíts egy `OcrEngine` példányt. Gondolj rá úgy, mint egy agyra, amely elemzi a PDF-ben lévő minden bitmapet, és Unicode karaktereket ad ki.

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro tipp:** Ha sok PDF-et szeretnél egymás után feldolgozni, használd újra ugyanazt a `OcrEngine`-t, ahelyett, hogy minden alkalommal újat hoznál létre. Ez néhány milliszekundumot takarít meg és csökkenti a memóriahasználat ingadozását.

## 2. lépés – PDF‑specifikus OCR beállítások konfigurálása
Az Aspose lehetővé teszi, hogy finomhangold, hogyan épül fel a kimeneti PDF. Az alábbi három beállítás a legnagyobb hatással van a **pdf képek tömörítésére**, miközben megőrzi a kereshetőséget.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Kimeneti DPI** – 300 dpi az ideális érték; alacsonyabb értékek gyorsabbak, de elmaradhatnak a kis betűk.  
- **CompressImages** – aktiválja a veszteségmentes PNG tömörítést a háttérben; a kereshető PDF éles marad, de könnyebb lesz.  
- **EmbedOriginalImages** – ez a jelző nélkül a motor eldobná az eredeti rasztert, csak a láthatatlan szöveget hagyva meg. Az eredeti kép megtartása biztosítja, hogy a PDF pontosan úgy nézzen ki, mint a beolvasás, amit sok megfelelőségi csapat megkövetel.

## 3. lépés – a beolvasott PDF betöltése egy `OcrInput`-ba
`OcrInput` egy csomagoló, amely lehetővé teszi az Aspose számára, hogy egy vagy több forrásfájlt (PDF, PNG, JPEG) egyetlen OCR feladatként olvasson be.  
Az Aspose a forrásfájlt egy `OcrInput` csomagolón keresztül olvassa. Több fájlt is hozzáadhatsz, de ebben a demóban egyetlen **kép PDF**-re koncentrálunk.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Miért ne csak egy `File`-t adjunk át?** Az `OcrInput` használata rugalmasságot biztosít, hogy több PDF-et összefűzz vagy akár képfájlokat (PNG, JPEG) keverj az OCR előtt. Ez a javasolt minta, amikor **beolvasott pdf**-et konvertálsz, amely több forrásra is szétosztható.

## 4. lépés – OCR végrehajtása és kereshető PDF lekérése bájt tömbként
A `recognize` metódus egy bájt tömböt ad vissza, amely a frissen létrehozott PDF-et tartalmazza.

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Ha a nyers szövegre más célokra (pl. indexelés) van szükséged, meghívhatod a `ocrEngine.recognize(ocrInput)`-t is, amely egy `String`-et ad vissza. De a **kereshető pdf létrehozása** célhoz a bájt tömb az, amit a lemezre írsz.

## 5. lépés – a kereshető PDF mentése lemezre
A Java NIO egy soros kóddal teszi lehetővé a bájt tömb írását.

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

Amikor megnyitod a `searchable_output.pdf`-et az Adobe Acrobatban vagy bármely modern megjelenítőben, észre fogod venni, hogy most már ki tudod jelölni, másolni és keresni a szöveget—pontosan azt ígéri a **image pdf to text** átalakítás.

## Opcionális: beolvasott PDF konvertálása egyszerű szöveggé
Néha csak a kinyert egyszerű szövegre van szükség, nem új PDF-re. Újra felhasználhatod ugyanazt a motort:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Ez a kódrészlet bemutatja, milyen egyszerű a **recognize pdf ocr** végrehajtása a további feldolgozáshoz, például keresőindex feltöltéséhez vagy természetes nyelv elemzéshez.

## Hogyan tudom tovább tömöríteni a PDF képeket kisebb fájlokért?
A kisebb fájlméret eléréséhez először engedélyezd a beépített kép tömörítés jelzőt, majd fontold meg a forrásképek lecsökkentését az OCR előtt. A DPI 300‑ról 150‑ra csökkentése nagyjából felére vágja a raszter adatot, miközben a legtöbb szöveg olvasható marad. OCR után további PDF‑szintű tömörítést is alkalmazhatsz, például objektumfolyam optimalizálást. Tesztelj különböző DPI beállításokat egy reprezentatív mintán, hogy megtaláld az egyensúlyt a méret és a felismerési pontosság között.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

A DPI csökkentése nagyjából felére csökkenti a fájlméretet, de teszteld az olvashatóságot—néhány betűtípus 150 dpi alatt olvashatatlanná válik. A **compress pdf images** és az OCR pontosság közötti kompromisszumot a tárolási korlátaid alapján kell eldöntened.

## A PDF OCR beállítások magyarázata

| Beállítás                | Hatás a kimenetre                         | Tipikus felhasználási eset                                   |
|--------------------------|-------------------------------------------|--------------------------------------------------------------|
| `setOutputDpi(int)`      | A OCR kimenetének raszter felbontását szabályozza | Magas minőségű archívumok (300 dpi) vs. könnyű web PDF-ek (150 dpi) |
| `setCompressImages`      | PNG tömörítést aktivál                     | Amikor PDF-eket e‑mailben kell küldeni vagy felhőben tárolni |
| `setEmbedOriginalImages` | Az eredeti beolvasást láthatóvá teszi       | Jogi vagy megfelelőségi dokumentumok, amelyeknek meg kell őrizniük az eredeti megjelenést |
| `setLanguage` (optional) | Kényszeríti a nyelvi modellt (pl. "eng")   | Többnyelvű korpuszok, ahol az alapértelmezett automatikus felismerés hibás lehet |

## Kép PDF szöveggé – gyakori buktatók és elkerülésük módja
1. **Alacsony felbontású beolvasások** – az OCR pontosság drámaian csökken 150 dpi alatt. Növeld fel a forrást az Aspose-nek való átadás előtt, vagy kérj magasabb DPI-t a szkennertől.  
2. **Elforgatott oldalak** – Ha az oldalak oldalra vannak beolvasva, engedélyezd az automatikus forgatást: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Titkosított PDF-ek** – A motor nem tudja olvasni a jelszóval védett fájlokat; először dekódold a `PdfDocument`-et az Aspose.PDF-ből.  
4. **Keverett raszter és szöveg** – Néhány PDF már tartalmaz egy rejtett szövegréteget. Az OCR újbóli futtatása megduplázhatja a szöveget. Használd a `PdfOcrOptions.setSkipExistingText(true);`-t az eredeti réteg megőrzéséhez.

## Gyakran ismételt kérdések
**Q: Futtatható ez egy fej nélküli Linux szerveren?**  
A: Igen. Az Aspose.OCR for Java nem tartalmaz UI függőségeket, és teljesen fej nélküli módban működik.

**Q: Támogatja a könyvtár az angolon kívüli nyelveket?**  
A: Több mint 50 nyelvet támogat, köztük franciát, németet, kínait és arabul is. A nyelvet a `ocrEngine.setLanguage("eng")` vagy a megfelelő ISO kóddal állíthatod be.

**Q: Mekkora PDF-et tudok egyszerre feldolgozni?**  
A: Az Aspose.OCR akár 2 GB méretű PDF-eket is képes kezelni; nagyobb fájlok esetén oszd fel a dokumentumot kisebb darabokra az OCR előtt.

**Q: Megmarad az eredeti képminőség a tömörítés után?**  
A: A `setCompressImages(true)` engedélyezése veszteségmentes PNG tömörítést alkalmaz, így a vizuális minőség azonos marad, míg a fájlméret 30‑40 %-kal csökken.

**Q: Szükségem van licencre a fejlesztői teszteléshez?**  
A: Egy ingyenes értékelő licenc elegendő a teszteléshez; a termelési környezethez kereskedelmi licenc szükséges.

**Last Updated:** 2026-12-07  
**Tested With:** Aspose.OCR for Java 24.11  
**Author:** Aspose

## Kapcsolódó útmutatók

- [PDF szöveg kinyerése és felismerése Aspose.OCR Java API-val](/ocr/java/ocr-operations/)
- [PDF képek tömörítése Java teljes kötegelt OCR PDF útmutatóval](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [OCR motor létrehozása Java-ban nagy képek szövegének felismeréséhez](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}