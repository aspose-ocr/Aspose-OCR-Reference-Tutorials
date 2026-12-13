---
category: general
date: 2026-12-13
description: เรียนรู้วิธีดึงข้อความจากไฟล์ PNG ใน Java ด้วย parallel engine ของ Aspose
  OCR. OCR ที่เร็วและเชื่อถือได้สำหรับ batch image processing.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: เรียนรู้วิธีดึงข้อความจากไฟล์ PNG ใน Java ด้วย parallel processing
  ของ Aspose OCR. ตัวอย่าง Aspose OCR Java แบบ step‑by‑step นี้แสดง fast conversion
  of images to text.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: วิธีดึงข้อความจากไฟล์ PNG ใน Java ด้วย parallel OCR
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
title: วิธีดึงข้อความจากไฟล์ PNG ใน Java ด้วย parallel OCR
url: /th/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีดึงข้อความจาก PNG ใน Java ด้วย OCR แบบขนาน

## คำตอบเร็ว
- **ไลบรารีที่บทเรียนนี้ใช้คืออะไร?** Aspose OCR for Java.  
- **สามารถประมวลผลหลายไฟล์พร้อมกันได้หรือไม่?** ใช่ – เอนจินแบบขนานจะกระจายงานไปยังคอร์ของ CPU  
- **รูปแบบภาพที่แสดงคืออะไร?** PNG, แต่โค้ดเดียวกันทำงานกับ JPEG, BMP, TIFF ฯลฯ  
- **ต้องการไลเซนส์หรือไม่?** ไลเซนส์ชั่วคราวจะลบลายน้ำการประเมิน; ไลเซนส์เต็มจำเป็นสำหรับการใช้งานในผลิตภัณฑ์  
- **ต้องการเวอร์ชัน Java อะไร?** Java 8 หรือใหม่กว่า

## สิ่งที่คุณจะได้เรียนรู้

- ตั้งค่า Aspose OCR ในโครงการ Java  
- เปิดใช้งานการประมวลผลแบบขนานเพื่อเร่งความเร็วของงานแบช  
- โหลดชุดไฟล์ PNG และ **ดึงข้อความจาก png** อย่างมีประสิทธิภาพ  
- จัดการกับปัญหาทั่วไป (ไฟล์ขนาดใหญ่, ผลลัพธ์ว่าง, ขีดจำกัดของเธรด)  
- ดูซอร์สโค้ดเต็มที่สามารถรันได้ที่ส่วนท้ายของบทความ  

โดยตอนจบของคู่มือนี้คุณจะมีโซลูชันคัดลอก‑วางที่สามารถปรับใช้กับกระบวนการดึงข้อความจากภาพใด ๆ

## ข้อกำหนดเบื้องต้น

| ความต้องการ | ทำไมจึงสำคัญ |
|-------------|----------------|
| Java 8 หรือใหม่กว่า | Aspose OCR’s Java API targets Java 8+ |
| Maven หรือ Gradle (สำหรับการจัดการ dependencies) | Simplifies adding the Aspose OCR library |
| ภาพ PNG จำนวนไม่กี่ไฟล์ที่คุณต้องการประมวลผล | The tutorial uses `doc1.png`‑`doc4.png` as examples |
| ความรู้พื้นฐานของไวยากรณ์ Java | The code is straightforward, but you’ll need to compile and run it |

หากคุณขาดสิ่งใดสิ่งหนึ่ง ให้ดาวน์โหลด JDK ล่าสุดจาก Oracle หรือ AdoptOpenJDK แล้วตั้งค่าโครงการ Maven ง่าย ๆ — ไม่ต้องซับซ้อน.

![แผนภาพการจดจำข้อความจากภาพ](image.png){alt="แผนภาพการจดจำข้อความจากภาพ"}
[แผนภาพการจดจำข้อความจากภาพ](image.png)

## คำอธิบายไลบรารี Aspose OCR
Aspose OCR เป็นไลบรารี Java ที่แปลงภาพ—รวมถึง PNG—เป็นข้อความที่สามารถค้นหาและแก้ไขได้โดยใช้เทคโนโลยีการจดจำอักขระด้วยแสง (OCR) มันรองรับ **รูปแบบภาพกว่า 50** และสามารถประมวลผลเอกสารหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ

## ขั้นตอน 1 – เพิ่ม Aspose OCR ไปยังโครงการของคุณ

ขั้นแรก ให้บอก Maven (หรือ Gradle) ให้ดึงไลบรารี Aspose OCR. ในไฟล์ `pom.xml` ให้เพิ่ม:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

คลาส `OcrEngine` ทำการดำเนินการ OCR บนภาพ

หากคุณต้องการใช้ Gradle, รูปแบบที่เทียบเท่าคือ:

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **เคล็ดลับ:** ตรวจสอบ [Aspose OCR Maven repository](https://repo.aspose.com/repo) เพื่อดูเวอร์ชันล่าสุด การอัปเดตไลบรารีให้เป็นเวอร์ชันใหม่ที่สุดจะทำให้คุณได้รับการปรับปรุงความแม่นยำของ OCR และการแก้ไขบั๊กล่าสุด

## ขั้นตอน 2 – เปิดใช้งานการประมวลผลแบบขนาน (สูตรลับ)

Aspose OCR สามารถกระจายภาระงานไปยังหลายคอร์ของ CPU นั่นคือวิธีที่เราทำให้การ **ดึงข้อความจาก png** ทำงานได้เร็ว แม้คุณจะมีหลายสิบไฟล์

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

ทำไมต้องตั้งขีดจำกัด? การใช้เธรดเกินจำนวนอาจทำให้กระบวนการอื่นขาดแคลนทรัพยากร โดยเฉพาะบนเซิร์ฟเวอร์ที่แชร์ คอร์สี่คอร์เป็นค่าเริ่มต้นที่ปลอดภัยสำหรับเดสก์ท็อปส่วนใหญ่; เพิ่มขึ้นหากคุณทราบว่าอุปกรณ์ของคุณรับได้มากกว่า

## การประมวลผลแบบขนานทำให้ความเร็ว OCR ดีขึ้นอย่างไร?

การประมวลผลแบบขนานจะแบ่งรายการภาพเป็นส่วนย่อยที่ทำงานบนเธรดแยกกัน ทำให้แต่ละคอร์ทำงานอิสระกัน การลดระยะเวลารวมโดยประมาณตามจำนวนคอร์ ดังนั้นชุด 20 PNG ที่ใช้เวลา 40 วินาทีบนเธรดเดียวอาจเสร็จในประมาณ 10 วินาทีบนระบบสี่คอร์

## ขั้นตอน 3 – เตรียมรายการไฟล์ PNG

บทเรียนนี้มุ่งเน้นที่การ **ดึงข้อความจาก png** แต่โค้ดเดียวกันทำงานกับ JPEG, BMP ฯลฯ วางภาพของคุณในโฟลเดอร์และอ้างอิงดังนี้:

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **หมายเหตุ:** แทนที่ `YOUR_DIRECTORY` ด้วยพาธแบบ absolute หรือ relative ที่ไฟล์ PNG อยู่ หากต้องการประมวลผลโฟลเดอร์แบบไดนามิก คุณสามารถใช้ `Files.list(Paths.get("YOUR_DIRECTORY"))` เพื่อสร้างอาร์เรย์โดยอัตโนมัติ

## ขั้นตอน 4 – รัน OCR บนแต่ละภาพ (เอนจินทำงานหนัก)

แม้ว่าเราจะเปิดการทำงานแบบขนานแล้ว เรายังวนลูปผ่านอาร์เรย์ไฟล์ Aspose OCR ภายในจะกระจายงานการจดจำไปยังเธรดที่เราตั้งค่า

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

### ทำไมต้องใช้ลูปแทน parallel stream?

Aspose OCR ได้แยกการประมวลผลภาพภายในแล้วโดยอิงจาก `ParallelOptions` การห่อการเรียกใน parallel stream ภายนอกจะทำให้ทำงานซ้ำสองครั้งและอาจทำให้ประสิทธิภาพลดลง เชื่อใจไลบรารีในการจัดการเธรด

## ขั้นตอน 5 – กรณีขอบและเคล็ดลับปฏิบัติ

คลาส `License` ลงทะเบียนไลเซนส์ Aspose OCR ของคุณกับไลบรารี

| สถานการณ์ | วิธีทำ |
|-----------|------------|
| **PNG ขนาดใหญ่ ( > 10 MB )** | เพิ่มขนาด heap ของ JVM (`-Xmx2g`) หรือปรับขนาดภาพก่อนส่งให้เอนจิน |
| **รูปแบบภาพผสม** | ใช้ `ocrEngine.setImage(new File(imagePath))` – เอนจินจะตรวจจับรูปแบบโดยอัตโนมัติ |
| **ต้องการข้อความเต็ม ไม่ใช่แค่ตัวอย่าง** | เก็บ `result.getText()` ใน `StringBuilder` หรือเขียนลงไฟล์เพื่อการวิเคราะห์ต่อไป |
| **รันบนเซิร์ฟเวอร์ CI ที่ไม่มี GUI** | ไม่ต้องทำขั้นตอนเพิ่มเติม—Aspose OCR ทำงานแบบ headless อย่างเต็มที่ |
| **ไลเซนส์หมดอายุ** | ลงทะเบียนไลเซนส์ชั่วคราวด้วย `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` เพื่อหลีกเลี่ยงลายน้ำการประเมิน |

## ตัวอย่างทำงานเต็ม

ด้านล่างเป็นคลาส Java เต็มรูปแบบที่คุณสามารถคัดลอก, วาง, และรันได้ รวมทุกส่วนที่เราได้พูดถึง พร้อมคอมเมนต์บางส่วนเพื่อความชัดเจน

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

### ผลลัพธ์ที่คาดหวัง

หาก `doc1.png` มีข้อความ “Invoice #12345 – Total $250.00”, คุณจะเห็นประมาณนี้:

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

ตัวอย่างแสดงผลจะตัดที่ 50 ตัวอักษร แต่สตริงเต็มอยู่ใน `result.getText()` สำหรับการประมวลผลต่อไปที่คุณต้องการ

## คำถามที่พบบ่อย

**ถาม: ฉันสามารถใช้โค้ดนี้กับรูปแบบภาพอื่นได้หรือไม่?**  
**ตอบ:** ใช่. เอนจิน OCR จะตรวจจับ JPEG, BMP, TIFF และรูปแบบอื่น ๆ อีกหลายแบบโดยไม่ต้องแก้ไขโค้ด  

**ถาม: ควรจัดสรรเธรดจำนวนเท่าไหร่เพื่อประสิทธิภาพที่ดีที่สุด?**  
**ตอบ:** เริ่มจากจำนวนคอร์ CPU จริง (เช่น 4) เพิ่มขึ้นเฉพาะหลังจากตรวจสอบการใช้ CPU และหน่วยความจำ  

**ถาม: ต้องการไลเซนส์แบบชำระเงินสำหรับการใช้งานในผลิตภัณฑ์หรือไม่?**  
**ตอบ:** ไลเซนส์ Aspose OCR แบบเต็มจะลบลายน้ำการประเมินและเปิดใช้งานคุณสมบัติทั้งหมด; ไลเซนส์ชั่วคราวเพียงพอสำหรับการทดสอบ  

**ถาม: ถ้าบาง PNG ให้ผลลัพธ์เป็นข้อความว่างจะทำอย่างไร?**  
**ตอบ:** ตรวจสอบว่าภาพมีคอนทราสต์เพียงพอและข้อความไม่เล็กเกินไป การประมวลผลล่วงหน้าด้วยการทำให้ภาพคมชัดสามารถปรับปรุงผลลัพธ์ได้  

**ถาม: ไลบรารีนี้ปลอดภัยต่อการทำงานหลายเธรดหรือไม่?**  
**ตอบ:** ใช่. การตั้งค่า `ParallelOptions` ทำให้การทำงานหลายการเรียก OCR ปลอดภัยต่อเธรด  

## สรุป

คุณมีรูปแบบที่มั่นคงและพร้อมใช้งานในผลิตภัณฑ์เพื่อ **ดึงข้อความจาก PNG** ด้วย Aspose OCR ใน Java แล้ว และคุณได้เห็นวิธีเปิดการประมวลผลแบบขนานเพื่อความเร็ว ขั้นตอนหลัก—การตั้งค่าเอนจิน, การกำหนดค่าขนาน, การเตรียมรายการภาพ, และการจัดการผลลัพธ์—ทั้งหมดได้อธิบาย พร้อมเคล็ดลับปฏิบัติเพื่อหลีกเลี่ยงปัญหาที่พบบ่อย

ต่อไปคุณจะทำอะไร? ลองเปลี่ยนรายการ PNG เป็นการสแกนไดเรกทอรีแบบไดนามิก, ส่งผลลัพธ์ OCR ไปยังดัชนีการค้นหาเช่น Elasticsearch, หรือทดลองตั้งค่า OCR ตามภาษา (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). ไม่มีขีดจำกัดเมื่อคุณเชี่ยวชาญกระบวนการหลัก

หากคุณเจอข้อผิดพลาดหรือมีไอเดียในการขยายบทเรียนนี้ โปรดแสดงความคิดเห็นด้านล่าง ขอให้สนุกกับการเขียนโค้ดและเพลิดเพลินกับการแปลงภาพที่ท้าทายให้เป็นข้อความที่ค้นหาได้!

---

**Last Updated:** 2026-12-13  
**Tested With:** Aspose OCR 24.11 for Java  
**Author:** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## บทเรียนที่เกี่ยวข้อง

- [Aspose Ocr Java ตัวอย่างแปลงภาพเป็นข้อความอย่างรวดเร็ว](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [แปลงภาพเป็นข้อความใน Java คู่มือการประมวลผล OCR แบบแบช](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Aspose Ocr Java ตัวอย่างดึงข้อความจากภาพด้วย GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}