---
category: general
date: 2026-12-18
description: Adja hozzá a Java OCR Maven függőséget, állítson be egy érdeklődési területet,
  és nyerjen ki szöveget egy nyugta képből az Aspose OCR Java használatával.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Adja hozzá az Aspose OCR-hez a Java OCR Maven függőséget, és tanulja
  meg, hogyan konfigurálja a könyvtárat, állítson be egy érdeklődési területet, és
  néhány sor kóddal nyerjen ki szöveget egy nyugta képből.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Java OCR Maven függőség – Hogyan adja hozzá az Aspose OCR könyvtárat
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Add the java ocr maven dependency, set a region of interest, and extract
    text from a receipt image using Aspose OCR in Java.
  headline: How to add the Java OCR Maven dependency and define ROI
  type: TechArticle
- questions:
  - answer: Yes—just add the Maven artifact to your `pom.xml` and inject `OcrEngine`
      as a Spring bean.
    question: Can I use the Java OCR Maven dependency in a Spring Boot application?
  - answer: The library can rasterise PDF pages to images internally, allowing you
      to set an ROI on any page.
    question: Does Aspose OCR work with PDF files directly?
  - answer: Aspose OCR can process images up to **20 MB** without needing additional
      configuration.
    question: What is the maximum image size supported?
  - answer: A commercial license is mandatory for production deployments; a free evaluation
      license is available for testing.
    question: Is a license required for production use?
  - answer: There is no hard limit; the engine returns the full text found within
      the ROI, typically up to several thousand characters for large regions.
    question: How many characters can be extracted per call?
  type: FAQPage
tags:
- java ocr
- maven dependency
- receipt extraction
- Aspose OCR
- OCR
title: Hogyan adja hozzá a Java OCR Maven függőséget és határozza meg a ROI-t
url: /hu/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan adhatja hozzá a Java OCR Maven függőséget és definiálja a ROI-t

Ha **szöveget szeretne felismerni Java-ban**, de korlátozni akarja a beolvasást egy kép egy meghatározott részére, az első lépés az **java ocr maven dependency** hozzáadása az Aspose OCR-hez. Ez az útmutató végigvezet a Maven artefakt hozzáadásán, a érdeklődési terület (ROI) konfigurálásán, és a kívánt szöveg kinyerésén—tökéletes nyugták, számlák vagy bármely olyan dokumentum feldolgozásához, ahol a releváns szöveg előre meghatározott helyen található.

## Gyors válaszok
- **Mely Maven koordináta adja hozzá az OCR motorját?** `com.aspose:aspose-ocr:24.10` (vagy legújabb).
- **Melyik osztály képviseli az OCR motort?** `OcrEngine`.
- **Hogyan korlátozza az OCR-t egy téglalapra?** Adjon át egy `java.awt.Rectangle` objektumot a `RecognitionSettings.setRegionOfInterest` metódusnak.
- **Kinyerhetek szöveget egy nyugta képből?** Igen—állítsa be a ROI-t a total sor körül, és hívja a `recognizeImage` metódust.
- **Szükség van licencre a termeléshez?** Kereskedelmi licenc szükséges; egy ingyenes próbaverzió is elérhető értékeléshez.

## Mi a Java OCR Maven függőség?
A `java ocr maven dependency` a Maven artefakt, amely az Aspose OCR könyvtárat hozza be a Java projektjébe. A hozzáadása letölti az összes szükséges binárist, nyelvi csomagot és natív erőforrást, lehetővé téve az OCR végrehajtását külső szolgáltatások nélkül.

## Miért használjon érdeklődési területet (ROI) az Aspose OCR-rel?
Az OCR-t egy meghatározott téglalapra fókuszálva megszünteti a felesleges feldolgozást a kép irreleváns részein, ami akár 70 %-os CPU használatcsökkenést és körülbelül 40 %-os hamis‑pozitív felismerések csökkenést eredményez. Ez különösen előnyös nagy mennyiségű nyugták vagy számlák feldolgozásakor, ahol csak egy kis terület tartalmazza a szükséges szöveget.

## Amire szüksége lesz
- Java 17 (vagy bármely friss JDK).  
- Az Aspose.OCR Maven függőség (lásd a következő szekciót).  
- Egy képfájl, például `receipt.png`, amely tartalmazza a kinyerni kívánt szöveget.  
- Egy IDE, mint például IntelliJ IDEA, Eclipse vagy VS Code.

Ennyi. Nincs külső szolgáltatás, nincs nehéz keretrendszer.

## Hogyan adja hozzá a Java OCR Maven függőséget?
Az Aspose OCR projektbe való beillesztéséhez adja hozzá a könyvtár Maven koordinátáit függőségként. A Maven ezután letölti a szükséges JAR fájlokat és natív erőforrásokat a build során, így az OCR osztályok elérhetők lesznek a kódban.

Adja hozzá a következő bejegyzést a `pom.xml` fájl `<dependencies>` szekciójához:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

A fájl mentése után a Maven automatikusan letölti a könyvtárat. Most már importálhatja az Aspose OCR osztályokat a Java forrásfájlokba.

## 1. lépés: az OCR motor inicializálása – bármely Java OCR útmutató alapja

`OcrEngine` az Aspose OCR fő osztálya, amely betölti a nyelvi adatokat és képelemzést végez a szöveg kinyeréséhez.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Pro tipp:** Tartsa a motort singletonként, ha sok képet dolgoz fel; elkerüli a nyelvi csomagok többszöri betöltését.

## 2. lépés: az érdeklődési terület meghatározása – a szövegfelismerés pontos területének kijelölése Java-ban

`java.awt.Rectangle` egy téglalap alakú területet jelöl, amelyet a bal‑felső sarok koordinátái (x, y) és a szélesség és magasság pixelben határoz meg.  
`RecognitionSettings.setRegionOfInterest` azt mondja az OCR motorának, hogy korlátozza a feldolgozást a megadott téglalapra.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

A téglalapra fókuszálva, amely a nyugta összegét tartalmazza, felgyorsítja az OCR-t és minimalizálja a nem releváns szavak visszaadását.

## 3. lépés: a felismerés futtatása – a Java OCR útmutatónk központja

`OcrResult` tartalmazza az OCR művelet eredményét, beleértve a kinyert szöveget és a megbízhatósági információkat.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Tegye a hívást try‑catch blokkba, ha robusztus hibakezelésre van szüksége; ebben az útmutatóban az egyszerű megközelítés tiszta folyamatot biztosít.

## 4. lépés: a kinyert szöveg kiírása – ellenőrizze, hogy sikeresen definiálta-e a ROI-t

Írassa ki az eredményt a `ocrResult.getText()` segítségével. A konzol csak a ROI-n belüli szöveget jeleníti meg.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Várható kimenet
Ha a jobb‑alsó téglalap tartalmazza a **TOTAL $12.34** szót, a konzol ezt írja ki:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

Üres karakterlánc azt jelzi, hogy a téglalap nem metszi a felismerhető karaktereket—használja gyors ellenőrzésként a koordinátáknál.

## Gyakori buktatók és elkerülési tippek – mini GYIK a Java OCR útmutatóhoz
- **Koordináták egyel eltolva?** `Rectangle` null‑alapú indexelést használ; növelje a szélességet/magasságot néhány pixellel, ha a karakterek levágottak.  
- **Kép méretezési problémák?** Számolja ki az ROI-t a *méretezett* kép dimenzióiban, nem az eredeti méretben.  
- **Több nyelv?** `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (vagy egy másik támogatott nyelv) beállítása a `recognizeImage` hívása előtt. Az Aspose OCR **30+ nyelvet** támogat, ami javítja a pontosságot többnyelvű nyugták kinyerésekor.

## Példa kibővítése – a alap Java OCR útmutatón túl
- **Kötegelt feldolgozás:** Iteráljon egy nyugta képek mappáján, miközben ugyanazt az `OcrEngine` példányt használja újra.  
- **Dinamikus ROI:** Használjon OpenCV-t a total sor helyének meghatározásához, majd adja át ezeket a koordinátákat az Aspose OCR-nek.  
- **Utófeldolgozás:** Alkalmazzon regex-et a numerikus összegek kinyeréséhez, vagy tárolja a kinyert karakterláncokat egy adatbázisban későbbi elemzéshez.

## Gyakran ismételt kérdések
**Q: Használhatom a Java OCR Maven függőséget egy Spring Boot alkalmazásban?**  
A: Igen—csak adja hozzá a Maven artefaktot a `pom.xml`-hez, és injektálja az `OcrEngine`-t Spring bean‑ként.

**Q: Az Aspose OCR közvetlenül működik PDF fájlokkal?**  
A: A könyvtár képes a PDF oldalakat belsőleg képekké rasterizálni, lehetővé téve, hogy bármely oldalon ROI-t állítson be.

**Q: Mi a maximálisan támogatott képméret?**  
A: Az Aspose OCR **20 MB**-ig képes képeket feldolgozni további konfiguráció nélkül.

**Q: Szükséges licenc a termelési használathoz?**  
A: Kereskedelmi licenc kötelező a termelési környezetben; ingyenes értékelő licenc elérhető teszteléshez.

**Q: Hány karaktert lehet kinyerni egy hívás során?**  
A: Nincs szigorú korlát; a motor visszaadja az ROI-n belül megtalált teljes szöveget, általában több ezer karaktert nagy területek esetén.

## Következtetés
Most már tudja, hogyan adja hozzá a **java ocr maven dependency**-t, hogyan konfiguráljon egy érdeklődési területet, és hogyan nyerje ki a szükséges szöveget egy nyugta képből az Aspose OCR használatával. Ez a munkafolyamat növeli a teljesítményt, csökkenti a zajt, és finomhangolt vezérlést biztosít a felismert tartalom felett. Kísérletezzen különböző téglalapméretekkel, próbálja ki a kötegelt feldolgozást, vagy integrálja az OCR lépést egy nagyobb Java szolgáltatásba—következő OCR‑alapú funkciója csak néhány sorra van.

---

**Legutóbb frissítve:** 2026-12-18  
**Tesztelve:** Aspose.OCR 24.10 for Java  
**Szerző:** Aspose  

```
ROI text: TOTAL $12.34
```

## Kapcsolódó útmutatók

- [Szöveg kinyerése képből Aspose Ocr Java gyors útmutatóval](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Aspose Ocr Java példa: szöveg kinyerése egy régióból](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Kép betöltése OCR-hez: szöveg kinyerése régióból Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}