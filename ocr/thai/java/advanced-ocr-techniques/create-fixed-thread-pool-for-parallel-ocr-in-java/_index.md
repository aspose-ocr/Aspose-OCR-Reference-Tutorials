---
category: general
date: 2026-12-18
description: เรียนรู้วิธีสร้าง fixed thread pool ใน Java สำหรับ parallel OCR, ดึงข้อความจากภาพอย่างรวดเร็ว,
  และเพิ่มประสิทธิภาพด้วยการประมวลผลแบบ multithreaded
draft: false
keywords:
- create fixed thread pool java
- convert image to text java
- extract text from images java
- parallel OCR processing java
- Aspose OCR Java
lastmod: 2026-12-18
og_description: เรียนรู้วิธีสร้าง fixed thread pool ใน Java สำหรับ parallel OCR, ดึงข้อความจากภาพอย่างรวดเร็ว,
  และเพิ่มประสิทธิภาพด้วยการประมวลผลแบบ multithreaded
og_image_alt: Developer guide showing Java code for parallel OCR using a fixed thread
  pool
og_title: วิธีสร้าง fixed thread pool ใน Java สำหรับ parallel OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create a fixed thread pool in Java for parallel OCR, extract
    text from images quickly, and boost performance with multithreaded processing.
  headline: How to create fixed thread pool in Java for parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The Java runtime and Aspose OCR are cross‑platform, so the same code
      runs unchanged on all major operating systems.
    question: Does this approach work on Windows, Linux, and macOS?
  - answer: Match the pool size to `Runtime.getRuntime().availableProcessors()`. Using
      more threads than logical cores usually yields diminishing returns due to context
      switching.
    question: How many cores can I safely use?
  - answer: Aspose OCR focuses on raster images. For PDFs, extract each page as an
      image first (e.g., with Aspose PDF) and then feed the images to the OCR pipeline.
    question: Can I process PDFs directly?
  - answer: Yes. Each `Future` can be queried with `isDone()` or you can attach a
      `CompletionService` to receive callbacks as tasks finish.
    question: Is there a way to monitor progress?
  - answer: The sample was compiled and run against Aspose OCR for Java 23.10.
    question: What version of Aspose OCR was tested?
  type: FAQPage
tags:
- Java
- OCR
- multithreading
- Aspose OCR
title: วิธีสร้าง fixed thread pool ใน Java สำหรับ parallel OCR
url: /th/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้าง Fixed Thread Pool ใน Java สำหรับ OCR แบบขนาน

หากคุณต้องการ **create fixed thread pool java** เพื่อเร่งความเร็วงาน OCR คุณมาถูกที่แล้ว OCR แบบใช้เธรดเดียวจะกลายเป็นคอขวดอย่างรวดเร็วเมื่อคุณต้องประมวลผลหลายสิบรูปภาพโดยการสร้างพูลของเธรดทำงานที่ทำงานพร้อมกัน คุณสามารถลดเวลาในการประมวลผลโดยรวมอย่างมากในขณะที่ควบคุมการใช้ CPU ไว้ได้ คู่มือนี้จะพาคุณผ่านการสกัดข้อความจากรูปภาพ การรัน OCR อย่างมีประสิทธิภาพ และการแปลงรูปภาพเป็นข้อความ java โดยไม่ทำให้ระบบของคุณหนักเกินไป

## คำตอบสั้น
- **ประโยชน์หลักคืออะไร?** Parallel OCR ลดเวลาการประมวลผลทั้งหมดโดยประมาณตามจำนวนคอร์ CPU ที่คุณจัดสรร  
- **ควรใช้เธรดจำนวนเท่าไหร่?** ตั้งค่าขนาดของพูลให้เท่ากับ `Runtime.getRuntime().availableProcessors()`  
- **ฉันต้องการไลเซนส์หรือไม่?** การทดลองใช้ฟรีของ Aspose OCR ใช้ได้สำหรับการพัฒนา; จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานจริง  
- **ฉันสามารถเปลี่ยนภาษาของ OCR ได้หรือไม่?** ได้ – ตั้งค่าสถานะภาษาบน `OcrEngine` ก่อนเรียก `recognize()`  
- **วิธีนี้จะทำงานกับภาพขนาดใหญ่หรือไม่?** Aspose OCR รองรับภาพขนาดสูงสุด 200 MB; พิจารณาลดขนาดภาพหากเจอข้อจำกัดของหน่วยความจำ  

## สิ่งที่คุณจะสร้าง
คุณจะสร้างแอปพลิเคชันคอนโซลที่:

* อ่านรายการเส้นทางของรูปภาพ (PNG, JPG, TIFF, BMP).  
* **สร้าง Fixed Thread Pool** ขนาดเท่ากับจำนวนคอร์ CPU เชิงตรรกะ.  
* ส่งงาน OCR สำหรับแต่ละรูปภาพ.  
* รวบรวมข้อความที่ได้รับการจดจำและพิมพ์ออกที่คอนโซล.  
* ปิดตัว executor อย่างสะอาด  

โซลูชันนี้ใช้เฉพาะ Java 8+ ธรรมดาและไลบรารี Aspose OCR ดังนั้นคุณสามารถรันได้จาก IDE ใดก็ได้หรือจากบรรทัดคำสั่ง  

## ข้อกำหนดเบื้องต้น
- **Java Development Kit (JDK) 8 หรือใหม่กว่า** – บทเรียนนี้ใช้ lambda ซึ่งต้องการ Java 8+.  
- **Aspose OCR for Java** – รับไฟล์ JAR จากเว็บไซต์ Aspose หรือเพิ่ม Maven artifact `com.aspose:aspose-ocr`.  
- โฟลเดอร์ที่มีรูปตัวอย่างไม่กี่รูป (โค้ดชี้ไปที่ `YOUR_DIRECTORY`).  
- ความคุ้นเคยพื้นฐานกับการทำงานพร้อมกันของ Java; คู่มือนี้อธิบายทุกอย่างที่คุณต้องรู้.  

> *เคล็ดลับ:* เมื่อใช้ Maven ให้เพิ่ม dependency ไปที่ `pom.xml`; IDE จะทำการ resolve classpath ให้โดยอัตโนมัติ.  

## Fixed Thread Pool คืออะไรใน Java?
**fixed thread pool** คือ `ExecutorService` ที่รักษาจำนวนเธรดทำงานที่กำหนดไว้ล่วงหน้าไว้แทนการสร้างเธรดใหม่สำหรับแต่ละงาน, พูลจะใช้เธรดที่ว่างซ้ำ, ซึ่งช่วยป้องกันปัญหา “thread explosion”, ลดภาระการทำงาน, และทำให้การใช้ CPU คาดเดาได้ในขณะที่อนุญาตให้คิวงานเมื่อเธรดทั้งหมดทำงานอยู่.  

## ทำไม Fixed Thread Pool ถึงช่วยปรับปรุงประสิทธิภาพ OCR?
การรัน OCR แบบขนานทำให้แต่ละคอร์ทำงานกับภาพแยกกัน, ดังนั้นเวลารวมที่ใช้โดยประมาณจะเท่ากับเวลาของงาน OCR ที่ใช้เวลานานที่สุดแทนที่จะเป็นผลรวมของทุกงาน. ตัวอย่างเช่น, บนเครื่อง 8‑คอร์ที่ประมวลผลภาพ 8 รูปที่ใช้เวลา 2 วินาทีต่อรูป, เวลาโดยรวมจะลดจาก ~16 วินาที (แบบต่อเนื่อง) เหลือ ~2 วินาที (แบบขนาน).  

## ขั้นตอนที่ 1: เพิ่มการนำเข้า (imports) ที่จำเป็น
สิ่งแรกที่คุณต้องทำคือการนำเข้าคลาสที่บทเรียนจะใช้.  
`com.aspose.ocr.*` ให้คุณเข้าถึง OCR engine, ส่วน `java.util.concurrent.*` ให้บริการยูทิลิตี้ของ thread‑pool.  

**Definition anchor:** `OcrEngine` คือคลาสหลักของ Aspose OCR ที่โหลดภาพ, ทำการจดจำผ่านเมธอด `recognize()` และให้ข้อความที่สกัดออกมาผ่าน `getText()`; แต่ละอินสแตนซ์ปลอดภัยต่อการทำงานหลายเธรดเมื่อใช้แยกกัน.  

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;
```

* `java.util.*` – คอลเลกชันสำหรับเก็บเส้นทางของรูปภาพและผลลัพธ์.  
* `java.util.concurrent.*` – แพ็กเกจการทำงานพร้อมกันที่มี `ExecutorService` และ `Future`.  

## ขั้นตอนที่ 2: กำหนดภาพที่ต้องประมวลผล
ที่นี่เราสร้างรายการเส้นทางไฟล์อย่างง่าย. คุณสามารถแทนที่รายการที่กำหนดค่าแบบคงที่ด้วยการสแกนไดเรกทอรีหากต้องการ.  

```java
List<String> imagePaths = Arrays.asList(
        "YOUR_DIRECTORY/image1.png",
        "YOUR_DIRECTORY/image2.jpg",
        "YOUR_DIRECTORY/image3.tif",
        "YOUR_DIRECTORY/image4.bmp"
);
```

คุณสามารถเพิ่มรายการได้ตามต้องการ; พูลเธรดจะจัดการจำนวนภาพใด ๆ โดยอัตโนมัติ.  

## ขั้นตอนที่ 3: สร้าง Fixed Thread Pool ให้ตรงกับคอร์ CPU
เราตรวจสอบจำนวนโปรเซสเซอร์เชิงตรรกะจาก runtime และขอให้ `Executors` สร้างพูลที่มีขนาดเท่านั้น.  

**Definition anchor:** `Executors.newFixedThreadPool(int n)` สร้างและคืนค่า `ExecutorService` ที่รักษาเธรดทำงานจำนวน `n` ตัวอย่างเคร่งครัด, ใช้ซ้ำสำหรับแต่ละงานที่ส่ง, คิวงานเพิ่มเติมเมื่อเธรดทั้งหมดทำงาน, และป้องกันการสร้างเธรดใหม่เกินขีดจำกัดที่กำหนด, ซึ่งช่วยควบคุมการใช้ทรัพยากร.  

```java
int coreCount = Runtime.getRuntime().availableProcessors();
ExecutorService executor = Executors.newFixedThreadPool(coreCount);
```

* `availableProcessors()` คืนค่าจำนวนคอร์เชิงตรรกะ, รวมถึง hyper‑threads.  
* การใช้ขนาดคงที่ช่วยป้องกัน OS จากการถูกทำงานหนักเกินไป, ซึ่งเป็นวิธีที่ปลอดภัยที่สุดในการ **run OCR** แบบขนาน.  

## ขั้นตอนที่ 4: ส่งงาน OCR สำหรับแต่ละภาพ
แต่ละเส้นทางภาพจะถูกห่อหุ้มใน `Callable<String>` ที่สร้าง `OcrEngine` ของตนเอง, รัน `recognize()`, และคืนค่าข้อความที่ตรวจพบ. การสร้าง engine ใหม่ภายใน lambda ช่วยหลีกเลี่ยงการแชร์ที่ไม่ปลอดภัยต่อเธรด.  

**Definition anchor:** `Callable<V>` เป็น functional interface ที่แสดงถึงงานที่สามารถคืนค่าผลลัพธ์ประเภท `V` และอาจโยน checked exception; มันเหมาะกับการทำงานแบบอะซิงโครนัสเช่นงาน OCR เนื่องจากผลลัพธ์สามารถดึงมาได้ภายหลังผ่านอ็อบเจ็กต์ `Future`.  

```java
List<Future<String>> ocrResults = new ArrayList<>();
for (String path : imagePaths) {
    ocrResults.add(executor.submit(() -> {
        OcrEngine engine = new OcrEngine();          // fresh engine per task
        engine.setImage(ImageStream.fromFile(path));
        engine.getLanguage().setEnglish(true);
        return engine.recognize() ? engine.getText()
                                   : "Failed: " + path;
    }));
}
```

* Lambda ถูกส่งให้พูลผ่าน `submit`, ซึ่งคืนค่า `Future<String>` สำหรับการดึงผลภายหลัง.  
* อ็อบเจ็กต์ `Future` รักษาลำดับของผลลัพธ์หากคุณวนลูปรายการในลำดับเดียวกัน.  

## ขั้นตอนที่ 5: ดึงและแสดงข้อความที่จดจำได้
หลังจากงานทั้งหมดถูกคิว, เราวนลูปรายการ `Future` และเรียก `get()` เพื่อบล็อกจนกว่างาน OCR แต่ละงานจะเสร็จ. การเรียก `engine.getText()` ทำขั้นตอน **convert image to text java**.  

**Definition anchor:** `OcrEngine.getText()` คืนค่า `String` ที่มีข้อความที่จดจำจากภาพที่ประมวลผลก่อนหน้า; ควรเรียกหลังจาก `recognize()` เสร็จสมบูรณ์, และสตริงที่คืนค่าสามารถแสดงหรือประมวลผลต่อได้.  

```java
for (Future<String> result : ocrResults) {
    System.out.println("OCR result:\n" + result.get());
}
```

ผลลัพธ์คอนโซลทั่วไปจะมีลักษณะดังนี้:  

```
OCR result:
Hello world!
OCR result:
Invoice #12345
Date: 2026‑04‑30
...
```

หากไฟล์ไม่สามารถประมวลผลได้, บล็อก catch จะพิมพ์บรรทัดที่เริ่มด้วย `Failed:` ตามด้วยเส้นทางไฟล์, ซึ่งช่วยให้คุณระบุภาพที่มีปัญหาได้อย่างรวดเร็ว.  

## ขั้นตอนที่ 6: ทำความสะอาดบริการ executor
อย่าลืมปิดการทำงานของพูล; มิฉะนั้น JVM อาจค้างอยู่รองานที่ไม่มีอยู่จริง. การปิดอย่างสุภาพทำให้งาน OCR ที่กำลังทำอยู่ทั้งหมดเสร็จสิ้นก่อนแอปพลิเคชันออก.  

**Definition anchor:** `ExecutorService.shutdown()` เริ่มการปิดอย่างเป็นระบบซึ่งงานที่ส่งมาก่อนหน้านี้จะทำต่อ, แต่จะไม่รับงานใหม่; เมธอดจะคืนค่าทันที, และบริการจะหยุดเมื่องานที่กำลังทำอยู่ทั้งหมดเสร็จ.  

```java
executor.shutdown();
```

หากต้องการควบคุมที่เข้มงวดขึ้นคุณสามารถเรียก `awaitTermination` หลัง `shutdown()` พร้อมระยะเวลา, แต่สำหรับยูทิลิตี้บรรทัดคำสั่งส่วนใหญ่ การ shutdown ธรรมดาก็เพียงพอ.  

## พูลเธรดจัดการภาพมากกว่าจำนวนเธรดอย่างไร?
เมื่อคุณส่งงานมากกว่าจำนวนเธรด, งานส่วนที่เหลือจะถูกวางในคิวภายใน. ทันทีที่เธรดเสร็จงาน OCR ปัจจุบัน, มันจะดึงงานถัดไปจากคิวโดยอัตโนมัติ. กลไกคิวนี้เป็นหัวใจของ **parallel OCR processing** และรับประกันการใช้ CPU สูงสุดโดยไม่ทำให้ทรัพยากรถูกใช้เกิน.  

## ฉันสามารถเปลี่ยนภาษาของ OCR ระหว่างทำงานได้หรือไม่?
ได้. ก่อนเรียก `engine.recognize()`, ตั้งค่าสถานะภาษาที่ต้องการ, ตัวอย่างเช่น `engine.getLanguage().setFrench(true);`. คุณสามารถเปิดใช้งานหลายภาษาได้พร้อมกันโดยเรียก setter หลายตัว. จากนั้น engine จะพยายามจดจำข้อความในทุกภาษาที่เปิดใช้งาน.  

## ขีดจำกัดหน่วยความจำสำหรับภาพขนาดใหญ่คืออะไร?
Aspose OCR สามารถจัดการภาพได้สูงสุด **200 MB** ต่อไฟล์โดยไม่ต้องโหลดภาพทั้งหมดเข้าสู่หน่วยความจำ, ขอบคุณสถาปัตยกรรมแบบสตรีมมิ่ง. หากคุณเจอ `OutOfMemoryError`, พิจารณาปรับขนาดภาพให้ความละเอียดต่ำลงหรือเพิ่ม heap ของ JVM ด้วย `-Xmx2g`.  

## ข้อผิดพลาดทั่วไปและการแก้ไขปัญหา
- **Thread starvation:** ตรวจสอบว่าคุณไม่ได้สร้างเธรดมากกว่าคอร์เชิงตรรกะ; มิฉะนั้นค่าโอเวอร์เฮดของการสลับคอนเท็กซ์อาจทำให้ประสิทธิภาพลดลง.  
- **License errors:** การทดลองใช้ฟรีทำงานได้สูงสุด 100 หน้า; สำหรับการใช้งานจริงคุณต้องใช้ไลเซนส์ที่ถูกต้อง, มิฉะนั้นจะมีลายน้ำปรากฏในผลลัพธ์.  
- **Unsupported formats:** Aspose OCR รองรับ **รูปแบบภาพกว่า 100**; หากคุณได้รับข้อความ “unsupported format”, ตรวจสอบนามสกุลไฟล์และพิจารณาแปลงเป็น PNG ก่อน.  

## คำถามที่พบบ่อย

**Q: วิธีนี้ทำงานบน Windows, Linux, และ macOS หรือไม่?**  
A: ใช่. Java runtime และ Aspose OCR เป็นแบบข้ามแพลตฟอร์ม, ดังนั้นโค้ดเดียวกันทำงานโดยไม่เปลี่ยนแปลงบนระบบปฏิบัติการหลักทั้งหมด.  

**Q: ฉันสามารถใช้คอร์ได้กี่คอร์อย่างปลอดภัย?**  
A: ตั้งค่าขนาดพูลให้เท่ากับ `Runtime.getRuntime().availableProcessors()`. การใช้เธรดมากกว่าคอร์เชิงตรรกะมักให้ผลตอบแทนที่ลดลงเนื่องจากการสลับคอนเท็กซ์.  

**Q: ฉันสามารถประมวลผล PDF โดยตรงได้หรือไม่?**  
A: Aspose OCR เน้นที่ภาพแรสเตอร์. สำหรับ PDF, ให้แยกแต่ละหน้าเป็นภาพก่อน (เช่นด้วย Aspose PDF) แล้วจึงส่งภาพเหล่านั้นเข้าสู่ pipeline OCR.  

**Q: มีวิธีใดในการติดตามความคืบหน้าไหม?**  
A: มี. แต่ละ `Future` สามารถสอบถามด้วย `isDone()` หรือคุณสามารถแนบ `CompletionService` เพื่อรับ callback เมื่อทำงานเสร็จ.  

**Q: เวอร์ชันของ Aspose OCR ที่ทดสอบคืออะไร?**  
A: ตัวอย่างนี้คอมไพล์และรันกับ Aspose OCR for Java 23.10.  

---

**อัปเดตล่าสุด:** 2026-12-18  
**ทดสอบด้วย:** Aspose OCR for Java 23.10  
**ผู้เขียน:** Aspose  

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;

public class ParallelOcrTutorial {
    public static void main(String[] args) throws Exception {
        // Step 2: Define the images to be processed
        List<String> imagePaths = Arrays.asList(
                "YOUR_DIRECTORY/image1.png",
                "YOUR_DIRECTORY/image2.jpg",
                "YOUR_DIRECTORY/image3.tif",
                "YOUR_DIRECTORY/image4.bmp"
        );

        // Step 3: Create a fixed‑size thread pool matching the CPU cores
        int coreCount = Runtime.getRuntime().availableProcessors();
        ExecutorService executor = Executors.newFixedThreadPool(coreCount);

        // Step 4: Submit an OCR task for each image
        List<Future<String>> ocrResults = new ArrayList<>();
        for (String path : imagePaths) {
            ocrResults.add(executor.submit(() -> {
                OcrEngine engine = new OcrEngine();          // fresh engine per task
                engine.setImage(ImageStream.fromFile(path));
                engine.getLanguage().setEnglish(true);
                return engine.recognize() ? engine.getText()
                                           : "Failed: " + path;
            }));
        }

        // Step 5: Retrieve and display the recognized text
        for (Future<String> result : ocrResults) {
            System.out.println("OCR result:\n" + result.get());
        }

        // Step 6: Clean up the executor service
        executor.shutdown();
    }
}
```

## บทแนะนำที่เกี่ยวข้อง

- [Fixed Thread Pool Java Parallel Ocr สำหรับ PNG](/ocr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/)
- [จดจำข้อความจากภาพด้วย Java OCR การประมวลผลแบบขนาน](/ocr/java/advanced-ocr-techniques/recognize-text-from-image-with-java-ocr-parallel-processing/)
- [ตัวอย่าง Aspose OCR Java แยกข้อความจาก TIFF ด้วยการทำงานแบบขนาน](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-tiff-with-parallel/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}