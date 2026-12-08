---
category: general
date: 2026-12-07
description: Ismerje meg, hogyan használhatja a fixed thread pool java-t a PNG képek
  szövegének kinyerésére párhuzamos OCR feldolgozással, a beolvasott oldalak szerkeszthető
  szöveggé konvertálására, és az executor service biztonságos leállítására.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: A fixed thread pool java lehetővé teszi a párhuzamos OCR-t PNG fájlokhoz,
  gyors szövegkinyerést, a beolvasott oldalak konvertálását, és az executor service
  biztonságos leállítását.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – párhuzamos OCR PNG képekhez
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – párhuzamos OCR PNG-hez
url: /hu/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fixált szálkészlet Java – párhuzamos OCR PNG-hez

Ha nagy mennyiségű PNG fájl gyűjteményén szeretnél **gyorsítani az OCR-t**, egy **fixed thread pool java** biztosítja a szükséges párhuzamosságot, miközben az erőforrás-felhasználás kiszámítható marad. Ebben az útmutatóban megtanulod, hogyan **vonj ki szöveget PNG** képekből párhuzamosan, hogyan **alakítsd át a beolvasott oldalak szövegét** tiszta karakterláncokká, és hogyan **állítsd le helyesen az executor szolgáltatást**, hogy az alkalmazásod zökkenőmentesen kilépjen. Meg fogod érteni, miért skálázható ez a megközelítés többmagos CPU-ken, és hogyan teszi egyszerűvé az Aspose OCR a megvalósítást.

## Gyors válaszok
- **Mi a feladata egy fixed thread pool java-nak?** Létrehoz egy meghatározott számú munkás szálat, amely ugyanazokat a szálakat újrahasználja több feladatnál, elkerülve a szálak folyamatos létrehozásának és megsemmisítésének terheit.  
- **Mennyivel gyorsabbá válhat az OCR?** Egy 8‑magos gépen a 200 PNG oldal feldolgozása ~15 perc (egyszálú) helyett párhuzamos végrehajtással 3 perc alá csökken.  
- **Szükségem van licencre az Aspose OCR-hez?** A próbaverzió licenc nélkül is működik, de egy kereskedelmi licenc eltávolítja a kiértékelési vízjeleket és teljes nyelvtámogatást biztosít.  
- **Melyik Java verzió szükséges?** Java 17 vagy bármely újabb JDK; a kód Java 11-re is lefordítható kisebb szintaktikai módosításokkal.  
- **Hogyan állíthatom le biztonságosan a szálakat?** Hívd meg az executor `shutdown()` metódusát, majd az `awaitTermination`-t, hogy a futó feladatok befejeződhessenek a JVM kilépése előtt.

## Mi az a fixed thread pool java?
A **fixed thread pool java** egy Java `ExecutorService`, amelyet a `Executors.newFixedThreadPool(int)` hoz létre. Állandó számú szálat tart fenn, amely megegyezik a megadott mérettel, és újra felhasználja őket a benyújtott `Runnable` vagy `Callable` feladatokhoz. Ez a tervezés megszünteti a szálak létrehozásának teljesítménybeli költségét, és kiszámítható memóriafogyasztást biztosít, ami elengedhetetlen a több száz kép egyidejű feldolgozásához.

## Miért használjunk fixed thread pool java-t OCR-hez?
Az Aspose OCR akár **30 nyelvet** is képes feldolgozni, és **500 oldalt percenként** kezel egy tipikus 8‑magos szerveren. A pool méretének a logikai processzorok számához igazításával teljes mértékben kihasználod a CPU ciklusokat, közel lineáris gyorsulást érve el anélkül, hogy a rendszert túlterhelnéd. Egy gyorsítótárazott szálkészlettel összehasonlítva a fix pool megakadályozza az „out‑of‑memory” csúcsokat, amelyek akkor jelentkeznek, amikor ezrek rövid életű feladatok új szálakat hoznak létre.

## Amire szükséged lesz
Szükséged lesz egy Java fejlesztői környezetre, az Aspose OCR könyvtárra, egy PNG képeket tartalmazó könyvtárra a feldolgozáshoz, és alapvető Java párhuzamossági ismeretekre. A JDK biztosítja az executor keretrendszert, míg az Aspose OCR biztosítja az OCR motorját; együtt lehetővé teszik a párhuzamos szövegkinyerést.

- **Java 17** (vagy bármely újabb JDK) – a példa a `var` kulcsszót használja, de régebbi kiadásoknál helyettesítheted explicit típusokkal.  
- **Aspose.OCR for Java** – szerezd be a JAR-t a Maven Centralból vagy tölts le egy próbaverziót az Aspose-tól.  
- Egy mappa, amely a **PNG** fájlokat tartalmazza, amelyeket feldolgozni szeretnél (beolvasott nyugták, könyvoldalak, képernyőképek stb.).  
- Alapvető ismeretek a Java párhuzamossági koncepciókról (opcionális, de hasznos).

Ez minden, amire szükséged van – nincs szükség külső szolgáltatásokra, Docker konténerekre vagy további könyvtárakra.

## 1. lépés: add aspose ocr függőség & licenc (opcionális)

Először győződj meg róla, hogy az Aspose OCR JAR a classpath-odon van. Ha Maven-t használsz, add hozzá:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Ha nincs licenced, a könyvtár értékelő módban fut; a kód ugyanúgy működik. Licenc betöltéséhez (ajánlott éles környezetben) helyezd a `Aspose.OCR.lic` fájlt a resources mappádba, és használd:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Pro tipp:** Tartsd a licencfájlt a verziókezelésen kívül, hogy elkerüld a véletlen nyilvánosságra hozatalt.

## 2. lépés: create a thread‑safe `OcrEngine` instance

`OcrEngine` az Aspose OCR központi osztálya. **Thread‑safe**, ha egyetlen példányt osztunk meg a feladatok között, mivel az alaprendszer nyelvi modellei egyszer töltődnek be és újrahasználódnak.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Egyetlen motor újrahasználata memóriát takarít meg – gondolj rá úgy, mint egy nehézszakemberre, aki a feladaton marad, ahelyett, hogy minden oldalra új szakértőt alkalmazna.

## 3. lépés: set up a fixed thread pool java

`Executors.newFixedThreadPool(int)` egy fix számú szálat tartalmazó szálkészletet hoz létre.  
Most létrehozzuk a pool-t, amely párhuzamosan végrehajtja az OCR feladatokat. A méretét a logikai processzorok számához igazítjuk, hogy minden mag munkát kapjon túlterhelés nélkül.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Egy fix pool determinisztikus erőforrás-használatot biztosít, ami kulcsfontosságú nagy mennyiségű kép feldolgozásakor.

## 4. lépés: list the PNG files you want to process (extract text from PNG)

Gyűjtsd össze a fájlútvonalakat, amelyeket OCR-ozni szeretnél. Éles környezetben egy könyvtárat szkennelhetsz vagy adatbázist kérdezhetsz le; itt egyszerűen néhány példát sorolunk fel.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Megjegyzés:** A `.png` kiterjesztés szükséges az automatikus formátumfelismeréshez, de a JPEG vagy TIFF fájlok is egyenlően jól működnek az Aspose OCR-rel.

## 5. lépés: submit OCR tasks – parallel OCR processing

`Callable` egy funkcionális interfész, amely hasonló a `Runnable`-hoz, de vissza tud adni eredményt és ellenőrzött kivételeket dobhat.  
Minden kép egy `Callable<String>` lesz, amely visszaadja a felismert szöveget. Mivel az `OcrEngine` példány meg van osztva, csak a fájlútvonalat kell átadni a feladatnak.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

A munka `Future`-be csomagolása lehetővé teszi, hogy az összes feladatot azonnal elindítsuk, majd később az eredményeket az eredeti sorrendben gyűjtsük össze – tökéletes a **convert scanned pages text** visszaalakításához egyetlen dokumentummá.

## 6. lépés: retrieve results and display (convert scanned pages text)

`Future` egy aszinkron számítás eredményét képviseli.  
Most megvárjuk, hogy minden `Future` befejeződjön, és kiírjuk az OCR kimenetet. A `get()` hívás csak az adott feladatra blokkol, nem az egész poolra.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

A tipikus konzolkimenet így néz ki:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Ha inkább fájlokba írnád az eredményeket, cseréld le a `System.out.println`-t `Files.writeString`-re.

## 7. lépés: cleanly shut down the executor service

Amikor minden feladat befejeződött, **le kell állítani az executor szolgáltatást**; különben a nem‑daemon szálak életben tartják a JVM-et, és memória szivárgást okozhatnak.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

Az `awaitTermination` minta lehetőséget ad a poolnak, hogy befejezze a folyamatban lévő munkát, mielőtt kényszerített leállítást hajtana végre – ez egy bevált gyakorlat minden hosszú futású Java alkalmazásnál.

## Gyakori problémák és hibaelhárítás
- **Out‑of‑memory hibák** – Győződj meg róla, hogy a core-ok számához igazított fix pool-t használsz; egy gyorsítótárazott pool ezrek szálat hozhat létre sok fájl feldolgozásakor.  
- **Licenc nem található** – Ellenőrizd, hogy a `Aspose.OCR.lic` a classpath-on van, és hogy a `License.load`-nak átadott útvonal megegyezik a helyével.  
- **Helytelen nyelvfelismerés** – Állítsd be explicit módon az `engine.getLanguage()`-t, ha az alapértelmezett nyelvfelismerés nem működik nem‑angol dokumentumoknál.  
- **Fájl nem található** – Használj abszolút útvonalakat, vagy ellenőrizd, hogy a Java folyamatod munkakönyvtára a PNG fájlokat tartalmazó mappára mutat.

## Gyakran ismételt kérdések

**Q: Használhatom ezt a megközelítést más képformátumokkal?**  
A: Igen. Az Aspose OCR automatikusan felismeri a JPEG, TIFF, BMP és GIF fájlokat; csak módosítsd a fájlkiterjesztést a listádban.

**Q: Hány szálat kell kiosztanom egy 4‑magos gépen?**  
A: Egy jó irányelv, hogy a pool méretét a logikai processzorok számához igazítsuk – így a `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` négy szálat hoz létre.

**Q: Támogatja az Aspose OCR az angol nyelven kívül más nyelveket is?**  
A: Teljesen. A könyvtár több mint 30 nyelvet támogat, köztük kínait, arabot és oroszt, mindegyik saját OCR modellel.

**Q: Mi történik, ha egy OCR feladat kivételt dob?**  
A: A kivétel a `Future`-ben van becsomagolva. Amikor a `future.get()`-ot hívod, újra dob egy `ExecutionException`-t. Kezeld try‑catch blokkal, hogy naplózd a problémás fájlt és folytasd a feldolgozást.

**Q: Biztonságos ugyanazt az `OcrEngine`-t több szálon újrahasználni?**  
A: Igen, a motor úgy van tervezve, hogy thread‑safe legyen, ha az első használat után nem módosítod a konfigurációját. Hozd létre a motort egyszer a feladatok benyújtása előtt.

## Összegzés

A **fixed thread pool java** és az Aspose OCR thread‑safe `OcrEngine` kombinálásával drámaian csökkentheted a nagy PNG gyűjtemények szövegkinyeréséhez szükséges időt. A minta a CPU magok számával skálázódik, a memóriahasználat kiszámítható marad, és biztosítja az executor szolgáltatás tiszta leállítását. Nyugodtan módosíthatod a kódot, hogy az eredményeket fájlokba írja, adatbázishoz integrálja, vagy a kinyert szöveget downstream NLP folyamatokba láncolja.

---

**Legutóbb frissítve:** 2026-12-07  
**Tesztelve a következővel:** Aspose.OCR 23.9 for Java  
**Szerző:** Aspose

## Kapcsolódó útmutatók

- [Fixált szálkészlet létrehozása párhuzamos OCR-hez Java-ban](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [Kötegelt kép OCR Java-ban – Szöveg gyors kinyerése PNG fájlokból](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Képek szöveggé konvertálása Java-ban – Kötegelt OCR feldolgozási útmutató](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}