---
category: general
date: 2026-12-07
description: เรียนรู้วิธีใช้ Fixed thread pool java เพื่อดึงข้อความจากภาพ PNG ด้วยการประมวลผล
  OCR ขนาน, แปลงหน้าสแกนเป็นข้อความที่แก้ไขได้, และปิด Executor service อย่างปลอดภัย
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java ทำให้สามารถทำ OCR ขนานสำหรับไฟล์ PNG ได้, ช่วยให้คุณดึงข้อความได้อย่างรวดเร็ว,
  แปลงหน้าสแกน, และปิด Executor service อย่างปลอดภัย
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – OCR ขนานสำหรับภาพ PNG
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
title: Fixed thread pool java – OCR ขนานสำหรับ PNG
url: /th/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fixed thread pool java – OCR ขนานสำหรับ PNG

หากคุณต้องการ **เร่งความเร็ว OCR บนชุดไฟล์ PNG ขนาดใหญ่**, **fixed thread pool java** จะให้การทำงานพร้อมกันที่คุณต้องการพร้อมกับการใช้ทรัพยากรที่คาดการณ์ได้ ในบทแนะนำนี้คุณจะได้เรียนรู้วิธี **ดึงข้อความจากภาพ PNG** อย่างขนาน, **แปลงข้อความจากหน้าที่สแกน** ให้เป็นสตริงที่สะอาด, และการ **ปิดการทำงานของ executor service** อย่างถูกต้องเพื่อให้แอปพลิเคชันของคุณออกจากการทำงานอย่างราบรื่น คุณจะเห็นว่าทำไมวิธีนี้จึงขยายได้บน CPU แบบหลายคอร์และ Aspose OCR ทำให้การนำไปใช้เป็นเรื่องง่าย

## คำตอบด่วน
- **Fixed thread pool java ทำอะไร?** มันสร้างจำนวนเธรดทำงานที่กำหนดไว้ล่วงหน้า ซึ่งจะใช้เธรดเดียวกันซ้ำสำหรับหลายงาน เพื่อลดภาระการสร้างและทำลายเธรดอย่างต่อเนื่อง.  
- **OCR จะเร็วขึ้นเท่าไหร่?** บนเครื่อง 8‑คอร์ การประมวลผล 200 หน้า PNG สามารถลดเวลาได้จากประมาณ 15 นาที (แบบเดี่ยวเธรด) เหลือน้อยกว่า 3 นาทีด้วยการทำงานขนาน.  
- **ต้องการไลเซนส์สำหรับ Aspose OCR หรือไม่?** รุ่นทดลองทำงานได้โดยไม่มีไลเซนส์ แต่ไลเซนส์เชิงพาณิชย์จะลบลายน้ำการประเมินและเปิดการสนับสนุนภาษาทั้งหมด.  
- **ต้องการเวอร์ชัน Java ใด?** Java 17 หรือ JDK ล่าสุดใดก็ได้; โค้ดยังสามารถคอมไพล์บน Java 11 ด้วยการปรับไวยากรณ์เล็กน้อย.  
- **จะหยุดเธรดอย่างปลอดภัยอย่างไร?** เรียก `shutdown()` บน executor แล้วตามด้วย `awaitTermination` เพื่อให้งานที่กำลังทำเสร็จก่อน JVM ปิด.

## Fixed thread pool java คืออะไร?
**fixed thread pool java** คือ `ExecutorService` ของ Java ที่สร้างด้วย `Executors.newFixedThreadPool(int)` มันรักษาจำนวนเธรดคงที่เท่ากับขนาดที่กำหนดไว้ และใช้ซ้ำสำหรับงาน `Runnable` หรือ `Callable` ที่ส่งเข้าไป การออกแบบนี้ขจัดค่าใช้จ่ายด้านประสิทธิภาพจากการสร้างเธรดและให้การใช้หน่วยความจำที่คาดการณ์ได้ ซึ่งสำคัญเมื่อประมวลผลภาพหลายร้อยภาพพร้อมกัน.

## ทำไมต้องใช้ fixed thread pool java สำหรับ OCR?
Aspose OCR สามารถประมวลผลได้สูงสุด **30 languages** และจัดการ **500 pages per minute** บนเซิร์ฟเวอร์ 8‑คอร์ทั่วไป โดยการจับขนาดของ pool กับจำนวนโปรเซสเซอร์ลอจิก คุณจะใช้วงจร CPU อย่างเต็มที่ ทำให้ได้ความเร็วเพิ่มเกือบเชิงเส้นโดยไม่ทำให้ระบบอัดแน่น เมื่อเทียบกับ cached thread pool, fixed pool ป้องกันการพุ่งของ “out‑of‑memory” ที่เกิดจากงานสั้น ๆ จำนวนพันงานที่สร้างเธรดใหม่.

## สิ่งที่คุณต้องการ
คุณจะต้องมีสภาพแวดล้อมการพัฒนา Java, ไลบรารี Aspose OCR, โฟลเดอร์ของภาพ PNG ที่ต้องประมวลผล, และความรู้พื้นฐานเกี่ยวกับการทำงานพร้อมกันของ Java. JDK มีเฟรมเวิร์ก executor, ส่วน Aspose OCR มีเครื่องยนต์ OCR; ทั้งสองทำให้สามารถดึงข้อความแบบขนานได้.

- **Java 17** (หรือ JDK ล่าสุดใดก็ได้) – ตัวอย่างใช้คีย์เวิร์ด `var` แต่คุณสามารถเปลี่ยนเป็นประเภทที่ระบุชัดเจนสำหรับรุ่นเก่าได้.  
- **Aspose.OCR for Java** – รับ JAR จาก Maven Central หรือดาวน์โหลดรุ่นทดลองจาก Aspose.  
- โฟลเดอร์ที่มีไฟล์ **PNG** ที่คุณต้องการประมวลผล (ใบเสร็จสแกน, หน้าในหนังสือ, ภาพหน้าจอ ฯลฯ).  
- ความคุ้นเคยพื้นฐานกับแนวคิดการทำงานพร้อมกันของ Java (ไม่บังคับแต่เป็นประโยชน์).

เท่านี้ก็พอ—ไม่มีบริการภายนอก, Docker containers, หรือไลบรารีเพิ่มเติม.

## ขั้นตอนที่ 1: เพิ่มการพึ่งพา aspose ocr & ไลเซนส์ (ไม่บังคับ)
ขั้นแรก ให้แน่ใจว่า JAR ของ Aspose OCR อยู่ใน classpath ของคุณ หากคุณใช้ Maven ให้เพิ่ม:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

หากคุณไม่มีไลเซนส์ ไลบรารีจะทำงานในโหมดประเมินผล; โค้ดทำงานเช่นเดียวกัน เพื่อโหลดไลเซนส์ (แนะนำสำหรับการใช้งานจริง) ให้วางไฟล์ `Aspose.OCR.lic` ในโฟลเดอร์ resources ของคุณและใช้:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **เคล็ดลับ:** เก็บไฟล์ไลเซนส์ให้อยู่ไกลจากระบบควบคุมเวอร์ชันเพื่อหลีกเลี่ยงการเปิดเผยโดยบังเอิญ.

## ขั้นตอนที่ 2: สร้างอินสแตนซ์ `OcrEngine` ที่ปลอดภัยต่อเธรด
`OcrEngine` คือคลาสหลักของ Aspose OCR. มันเป็น **thread‑safe** เมื่ออินสแตนซ์เดียวถูกแชร์ระหว่างงาน เนื่องจากโมเดลภาษาพื้นฐานถูกโหลดครั้งเดียวและใช้ซ้ำ.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

การใช้เอนจิ้นเดียวซ้ำช่วยประหยัดหน่วยความจำ—คิดว่าเป็นผู้เชี่ยวชาญหนักที่อยู่ทำงานต่อเนื่องแทนการจ้างผู้เชี่ยวชาญใหม่สำหรับแต่ละหน้า.

## ขั้นตอนที่ 3: ตั้งค่า fixed thread pool java
`Executors.newFixedThreadPool(int)` สร้าง thread pool ที่มีจำนวนเธรดคงที่.  
ตอนนี้เราจะสร้าง pool ที่จะดำเนินการงาน OCR แบบขนาน เรากำหนดขนาดให้เท่ากับจำนวนโปรเซสเซอร์ลอจิกเพื่อให้ทุกคอร์ทำงานโดยไม่เกินขนาด.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

fixed pool ให้การใช้ทรัพยากรที่กำหนดได้อย่างแน่นอน ซึ่งสำคัญเมื่อประมวลผลชุดภาพขนาดใหญ่.

## ขั้นตอนที่ 4: รายการไฟล์ PNG ที่ต้องการประมวลผล (ดึงข้อความจาก PNG)
รวบรวมเส้นทางไฟล์ที่คุณต้องการ OCR ในการใช้งานจริงคุณอาจสแกนโฟลเดอร์หรือสอบถามฐานข้อมูล; ที่นี่เราแค่รายการตัวอย่างบางไฟล์.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **หมายเหตุ:** ส่วนขยาย `.png` จำเป็นสำหรับการตรวจจับรูปแบบอัตโนมัติ, แต่ไฟล์ JPEG หรือ TIFF ก็ทำงานได้เช่นกันกับ Aspose OCR.

## ขั้นตอนที่ 5: ส่งงาน OCR – การประมวลผล OCR แบบขนาน
`Callable` คืออินเทอร์เฟซฟังก์ชันที่คล้ายกับ `Runnable` แต่สามารถคืนค่าผลลัพธ์และโยนข้อยกเว้นที่ตรวจสอบได้.  
แต่ละภาพจะกลายเป็น `Callable<String>` ที่คืนข้อความที่จดจำได้ เนื่องจากอินสแตนซ์ `OcrEngine` ถูกแชร์ เราแค่ต้องส่งเส้นทางไฟล์เข้าไปในงาน.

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

การห่อหุ้มงานใน `Future` ทำให้เราสามารถส่งงานทั้งหมดทันทีและเก็บผลลัพธ์ในลำดับเดิมได้—เหมาะสำหรับ **convert scanned pages text** กลับเป็นเอกสารเดียว.

## ขั้นตอนที่ 6: ดึงผลลัพธ์และแสดง (convert scanned pages text)
`Future` แสดงผลลัพธ์ของการคำนวณแบบอะซิงโครนัส.  
ตอนนี้เรารอแต่ละ `Future` ให้เสร็จและพิมพ์ผล OCR การเรียก `get()` จะบล็อกเฉพาะงานนั้น ไม่ใช่ทั้ง pool.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

ผลลัพธ์คอนโซลทั่วไปจะเป็นเช่นนี้:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

หากคุณต้องการเขียนผลลัพธ์ลงไฟล์ ให้แทนที่ `System.out.println` ด้วย `Files.writeString`.

## ขั้นตอนที่ 7: ปิดการทำงานของ executor service อย่างสะอาด
เมื่อทุกงานเสร็จสิ้น คุณต้อง **ปิดการทำงานของ executor service**; มิฉะนั้นเธรด non‑daemon จะทำให้ JVM ยังคงทำงานและอาจทำให้เกิดการรั่วของหน่วยความจำ.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

รูปแบบ `awaitTermination` ให้ pool มีโอกาสทำงานที่กำลังทำให้เสร็จก่อนบังคับปิด—เป็นแนวปฏิบัติที่ดีที่สุดสำหรับแอปพลิเคชัน Java ที่ทำงานนาน.

## ปัญหาทั่วไปและการแก้ไข
- **Out‑of‑memory errors** – ตรวจสอบว่าคุณใช้ fixed pool ที่มีขนาดเท่ากับจำนวนคอร์; cached pool อาจสร้างเธรดหลายพันเมื่อประมวลผลไฟล์จำนวนมาก.  
- **License not found** – ตรวจสอบว่า `Aspose.OCR.lic` อยู่ใน classpath และเส้นทางที่คุณส่งให้ `License.load` ตรงกับตำแหน่งที่ตั้ง.  
- **Incorrect language detection** – ตั้งค่า `engine.getLanguage()` อย่างชัดเจนหากการตรวจจับภาษาตามค่าเริ่มต้นล้มเหลวสำหรับเอกสารที่ไม่ใช่ภาษาอังกฤษ.  
- **File not found** – ใช้เส้นทางแบบ absolute หรือตรวจสอบว่าไดเรกทอรีทำงานของโปรเซส Java ชี้ไปยังโฟลเดอร์ที่มีไฟล์ PNG.

## คำถามที่พบบ่อย
**Q: ฉันสามารถใช้วิธีนี้กับรูปแบบภาพอื่นได้หรือไม่?**  
A: ใช่. Aspose OCR ตรวจจับไฟล์ JPEG, TIFF, BMP, และ GIF โดยอัตโนมัติ; เพียงเปลี่ยนส่วนขยายไฟล์ในรายการของคุณ.

**Q: ควรจัดสรรเธรดจำนวนเท่าไหร่บนเครื่อง 4‑คอร์?**  
A: กฎทั่วไปคือให้ขนาด pool เท่ากับจำนวนโปรเซสเซอร์ลอจิก—ดังนั้น `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` จะสร้างสี่เธรด.

**Q: Aspose OCR รองรับภาษานอกเหนือจากภาษาอังกฤษหรือไม่?**  
A: แน่นอน. ไลบรารีรองรับภาษากว่า 30 ภาษา รวมถึงจีน, อาหรับ, และรัสเซีย, แต่ละภาษามีโมเดล OCR ของตนเอง.

**Q: จะเกิดอะไรขึ้นหากงาน OCR หนึ่งโยนข้อยกเว้น?**  
A: ข้อยกเว้นจะถูกห่อหุ้มใน `Future`. เมื่อคุณเรียก `future.get()` มันจะโยน `ExecutionException` อีกครั้ง. จัดการด้วยบล็อก try‑catch เพื่อบันทึกไฟล์ที่มีปัญหาและดำเนินการต่อ.

**Q: ปลอดภัยหรือไม่ที่จะใช้ `OcrEngine` เดียวกันหลายเธรด?**  
A: ใช่, เอนจิ้นออกแบบให้เป็น thread‑safe หากคุณหลีกเลี่ยงการแก้ไขการตั้งค่าหลังการใช้งานครั้งแรก. สร้างเอนจิ้นหนึ่งครั้งก่อนส่งงาน.

## สรุป
โดยการผสาน **fixed thread pool java** กับ `OcrEngine` ที่ปลอดภัยต่อเธรดของ Aspose OCR, คุณสามารถลดเวลาที่ต้องใช้ในการดึงข้อความจากชุด PNG ขนาดใหญ่ได้อย่างมาก รูปแบบนี้ขยายตามจำนวนคอร์ของ CPU, ทำให้การใช้หน่วยความจำคาดการณ์ได้, และรับประกันการปิด executor service อย่างสะอาด คุณสามารถปรับโค้ดให้เขียนผลลัพธ์ลงไฟล์, ผสานกับฐานข้อมูล, หรือเชื่อมข้อความที่ดึงได้เข้าสู่ pipeline NLP ต่อไปได้ตามต้องการ.

---

**Last updated:** 2026-12-07  
**Tested with:** Aspose.OCR 23.9 for Java  
**Author:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [สร้าง Fixed Thread Pool สำหรับ OCR ขนานใน Java](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [OCR รูปภาพเป็นชุดใน Java ดึงข้อความจากไฟล์ PNG อย่างรวดเร็ว](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [แปลงภาพเป็นข้อความใน Java คู่มือการประมวลผล OCR แบบชุด](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}