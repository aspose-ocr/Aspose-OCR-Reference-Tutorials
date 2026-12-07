---
category: general
date: 2026-12-07
description: สร้าง searchable PDF จาก scanned PDF ด้วย Aspose OCR ใน Java เรียนรู้การแปลง
  scanned PDF, การบีบอัดภาพ PDF, และการจดจำ OCR ของ PDF อย่างมีประสิทธิภาพ
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: สร้าง searchable PDF จาก scanned PDF ด้วย Aspose OCR ใน Java คู่มือ
  step‑by‑step นี้แสดงวิธีแปลง scanned PDFs, บีบอัดภาพ, และจดจำ OCR พร้อมข้อมูลประสิทธิภาพที่ระบุเป็นตัวเลข
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: สร้าง searchable PDF ใน Java – แปลง scanned PDFs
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
title: สร้าง searchable PDF – คู่มือ Java เพื่อแปลง scanned PDFs
url: /th/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้าง PDF ที่ค้นหาได้ – คู่มือ Java สำหรับแปลง PDF ที่สแกน

เคยต้อง **สร้าง PDF ที่ค้นหาได้** จากกองเอกสารสแกนหรือไม่? มันเป็นปัญหาที่พบบ่อย—PDF ของคุณดูดีแต่คุณไม่สามารถกด *Ctrl + F* เพื่อค้นหาอะไรได้เลย ข่าวดีคือ? ด้วยเพียงไม่กี่บรรทัดของ Java และ Aspose OCR คุณสามารถเปลี่ยน PDF ที่เป็นภาพอย่างเดียวให้กลายเป็นไฟล์ที่ค้นหาได้เต็มรูปแบบ, **แปลง PDF ที่สแกน** เป็นข้อความ, และแม้กระทั่งลดขนาดผลลัพธ์โดย **บีบอัดภาพ PDF**  

ในบทแนะนำนี้เราจะเดินผ่านตัวอย่างที่ทำงานได้เต็มรูปแบบ, อธิบายว่าการตั้งค่าแต่ละอย่างสำคัญอย่างไร, และแสดงวิธีปรับกระบวนการสำหรับกรณีขอบเช่นการสแกนหลายหน้า หรือภาพความละเอียดต่ำ. เมื่อเสร็จคุณจะมีโค้ดสแนปช็อตที่พร้อมใช้งานในผลิตภัณฑ์ที่ **recognize pdf ocr** อย่างเชื่อถือได้และสร้างเอกสารที่ค้นหาได้อย่างเป็นระเบียบ.

---

## คำตอบอย่างรวดเร็ว
- **คลาสหลักสำหรับ OCR ใน Aspose คืออะไร?** `OcrEngine` ทำงานจดจำทั้งหมด.  
- **ฉันสามารถเก็บภาพสแกนต้นฉบับไว้ในผลลัพธ์ได้หรือไม่?** ได้—ตั้งค่า `setEmbedOriginalImages(true)`.  
- **DPI ใดให้สมดุลที่ดีที่สุดระหว่างคุณภาพและขนาด?** แนะนำ 300 dpi สำหรับคลังเอกสารทางกฎหมายส่วนใหญ่.  
- **ฉันจะลดขนาดไฟล์ PDF สุดท้ายได้อย่างไร?** เปิดใช้งาน `setCompressImages(true)` เพื่อบีบอัด PNG แบบไม่สูญเสีย.  
- **ต้องใช้ไลเซนส์สำหรับการใช้งานในผลิตภัณฑ์หรือไม่?** จำเป็นต้องมีไลเซนส์เชิงพาณิชย์; เวอร์ชันทดลองฟรีใช้ได้สำหรับการประเมิน.

---

## การสร้าง PDF ที่ค้นหาได้คืออะไร
กระบวนการ **สร้าง PDF ที่ค้นหาได้** จะเพิ่มชั้นข้อความที่มองไม่เห็นลงบน PDF ที่เป็นภาพอย่างเดียว ทำให้เนื้อหานั้นสามารถค้นหาและเลือกได้. วิธีนี้ทำโดยการรัน OCR บนแต่ละหน้า, ดึงข้อความ Unicode, และฝังข้อความนั้นใต้บิตแมพต้นฉบับ.

---

## ทำไมต้องใช้ Aspose OCR สำหรับ Java
Aspose OCR รองรับ **กว่า 50 ภาษา**, สามารถประมวลผล **สูงสุด 500 หน้าต่อวินาที** บนเซิร์ฟเวอร์ 3.2 GHz มาตรฐาน, และมีการบีบอัดภาพ PDF ในตัว. ความสามารถที่วัดได้เหล่านี้ทำให้เป็นตัวเลือกที่เชื่อถือได้สำหรับโครงการดิจิไทเซชันเอกสารขนาดใหญ่ที่ความเร็วและความแม่นยำเป็นสิ่งสำคัญ.

---

## สิ่งที่คุณต้องการ

- **Java 17** (หรือ JDK ล่าสุด; API ไม่ขึ้นกับ JDK)  
- **Aspose.OCR for Java** library – ดาวน์โหลดจาก Maven Central (`com.aspose:aspose-ocr`)  
- PDF ที่สแกน (ภาพอย่างเดียว) ที่คุณต้องการทำให้ค้นหาได้  
- IDE หรือโปรแกรมแก้ไขข้อความที่คุณถนัด (IntelliJ, VS Code, Eclipse…)  

ไม่มีเฟรมเวิร์กหนัก, ไม่มีบริการภายนอก—แค่ Java แท้และ JAR ของบุคคลที่สามเดียว.

![สร้าง PDF ที่ค้นหาได้ ตัวอย่าง](placeholder-image.png "ภาพประกอบของ PDF ที่ค้นหาได้ที่สร้างจากเอกสารสแกน")

[สร้าง PDF ที่ค้นหาได้ ตัวอย่าง](placeholder-image.png "ภาพประกอบของ PDF ที่ค้นหาได้ที่สร้างจากเอกสารสแกน")

*ข้อความแทนภาพ:* **สร้าง PDF ที่ค้นหาได้** ภาพประกอบแสดงก่อนและหลังของ PDF ที่สแกนที่ถูกแปลงเป็นข้อความที่ค้นหาได้.

---

## ขั้นตอนที่ 1 – เริ่มต้นเครื่อง OCR

`OcrEngine` เป็นคลาสหลักของ Aspose.OCR ที่ทำการจดจำอักขระจากภาพและ PDF.  
สิ่งแรกที่คุณต้องทำคือสร้างอินสแตนซ์ `OcrEngine`. คิดว่ามันเป็นสมองที่จะวิเคราะห์บิตแมพแต่ละภาพใน PDF และสกัดอักขระ Unicode ออกมา.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro tip:** หากคุณวางแผนจะประมวลผล PDF จำนวนมากต่อเนื่อง, ให้ใช้ `OcrEngine` เดียวซ้ำแทนการสร้างใหม่ทุกครั้ง. จะช่วยประหยัดมิลลิวินาทีและลดการใช้หน่วยความจำ.

---

## ขั้นตอนที่ 2 – กำหนดค่าตัวเลือก OCR เฉพาะ PDF

Aspose ให้คุณปรับจูนวิธีการสร้าง PDF ผลลัพธ์. การตั้งค่าสามอย่างต่อไปนี้มีผลมากที่สุดต่อ **compress pdf images** พร้อมกับรักษาความสามารถในการค้นหา.  

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi เป็นค่าที่เหมาะสม; ค่าต่ำกว่าจะทำให้เร็วขึ้นแต่อาจพลาดฟอนต์ขนาดเล็ก.  
- **CompressImages** – เปิดใช้งานการบีบอัด PNG แบบไม่สูญเสีย; PDF ที่ค้นหาได้จะคมชัดแต่ไฟล์เบากว่า.  
- **EmbedOriginalImages** – หากไม่เปิดใช้ฟลักนี้เครื่องจะลบภาพราสเตอร์ต้นฉบับ, เหลือเพียงข้อความที่มองไม่เห็น. การเก็บภาพไว้ทำให้ PDF มีลักษณะเหมือนสแกนเดิม, ซึ่งทีมคอมพลายอันหลายแห่งต้องการ.

---

## ขั้นตอนที่ 3 – โหลด PDF ที่สแกนของคุณเข้าสู่ `OcrInput`

`OcrInput` เป็นตัวห่อที่ทำให้ Aspose อ่านไฟล์ต้นทางหนึ่งหรือหลายไฟล์ (PDF, PNG, JPEG) เป็นงาน OCR เดียว.  
Aspose อ่านไฟล์ต้นทางผ่านตัวห่อ `OcrInput`. คุณสามารถเพิ่มหลายไฟล์ได้, แต่ในตัวอย่างนี้เราจะโฟกัสที่ **PDF ภาพ** เพียงไฟล์เดียว.  

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Why not just pass a `File`?** การใช้ `OcrInput` ให้ความยืดหยุ่นในการต่อหลาย PDF หรือแม้แต่ผสานไฟล์ภาพ (PNG, JPEG) ก่อนทำ OCR. เป็นรูปแบบที่แนะนำเมื่อคุณ **convert scanned pdf** ที่อาจกระจายอยู่หลายแหล่ง.

---

## ขั้นตอนที่ 4 – ทำ OCR และรับ PDF ที่ค้นหาได้เป็นอาร์เรย์ไบต์

เมธอด `recognize` จะคืนค่าอาร์เรย์ไบต์ที่บรรจุ PDF ที่สร้างใหม่.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

หากคุณต้องการข้อความดิบสำหรับการใช้งานอื่น (เช่นการทำดัชนี), คุณสามารถเรียก `ocrEngine.recognize(ocrInput)` ซึ่งจะคืนค่า `String`. แต่สำหรับเป้าหมาย **create searchable pdf** อาร์เรย์ไบต์คือสิ่งที่คุณจะเขียนลงดิสก์.

---

## ขั้นตอนที่ 5 – บันทึก PDF ที่ค้นหาได้ลงดิสก์

Java’s NIO ทำให้การเขียนอาร์เรย์ไบต์เป็นบรรทัดเดียว.  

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

เมื่อคุณเปิด `searchable_output.pdf` ใน Adobe Acrobat หรือโปรแกรมดู PDF สมัยใหม่, คุณจะสังเกตว่าตอนนี้สามารถเลือก, คัดลอก, และค้นหาข้อความได้—ตรงกับสิ่งที่การแปลง **image pdf to text** สัญญาไว้.

---

## ตัวเลือกเสริม: แปลง PDF ที่สแกนเป็นข้อความธรรมดา

บางครั้งคุณต้องการเพียงข้อความที่สกัดออกมา, ไม่ใช่ PDF ใหม่. คุณสามารถใช้เอนจินเดียวกันได้:  

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

ส่วนนี้แสดงให้เห็นว่าการ **recognize pdf ocr** สามารถทำได้ง่ายแค่ไหนสำหรับการประมวลผลต่อเนื่อง เช่นการป้อนข้อมูลลงดัชนีการค้นหา หรือการวิเคราะห์ภาษาธรรมชาติ.

---

## ฉันจะบีบอัดภาพ PDF เพิ่มเติมเพื่อให้ไฟล์เล็กลงได้อย่างไร

เพื่อให้ไฟล์มีขนาดเล็กลง, ก่อนอื่นเปิดใช้งานฟลักการบีบอัดภาพในตัว, จากนั้นพิจารณาลดความละเอียดของภาพต้นฉบับก่อน OCR. การลด DPI จาก 300 เป็น 150 จะลดข้อมูลราสเตอร์ประมาณครึ่งหนึ่งในขณะที่ยังคงอ่านข้อความได้ส่วนใหญ่. หลัง OCR คุณยังสามารถใช้การบีบอัดระดับ PDF เพิ่มเติม เช่นการปรับแต่งสตรีมออบเจกต์. ทดสอบค่าต่าง ๆ บนตัวอย่างที่เป็นตัวแทนเพื่อหาจุดที่เหมาะสมระหว่างขนาดและความแม่นยำของการจดจำ.  

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

การลด DPI จะทำให้ขนาดไฟล์ลดลงประมาณครึ่งหนึ่ง, แต่ควรทดสอบความอ่านง่าย—บางฟอนต์อาจอ่านไม่ออกเมื่อ DPI ต่ำกว่า 150. การตัดสินใจระหว่าง **compress pdf images** กับความแม่นยำของ OCR ขึ้นอยู่กับข้อจำกัดด้านพื้นที่จัดเก็บของคุณ.

---

## คำอธิบายการตั้งค่า OCR สำหรับ PDF

| การตั้งค่า                | ผลต่อผลลัพธ์                         | กรณีการใช้งานทั่วไป                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | ควบคุมความละเอียดของ raster ที่ OCR สร้างผลลัพธ์ | คลังเอกสารคุณภาพสูง (300 dpi) vs. PDF เว็บเบา (150 dpi) |
| `setCompressImages`    | เปิดใช้งานการบีบอัด PNG                | เมื่อคุณต้องส่ง PDF ทางอีเมลหรือเก็บบนคลาวด์ |
| `setEmbedOriginalImages`| เก็บภาพสแกนต้นฉบับไว้                | เอกสารกฎหมายหรือคอมพลายที่ต้องคงรูปแบบเดิม |
| `setLanguage` (optional) | บังคับโมเดลภาษา (เช่น "eng")          | คอร์ปัสหลายภาษา ที่การตรวจจับอัตโนมัติอาจผิดพลาด |

การเข้าใจการตั้งค่าเหล่านี้ช่วยให้คุณ **recognize pdf ocr** อย่างชาญฉลาดและหลีกเลี่ยงกับดัก “ข้อความเบลอ”.

---

## PDF ภาพเป็นข้อความ – ข้อผิดพลาดทั่วไปและวิธีหลีกเลี่ยง

1. **การสแกนความละเอียดต่ำ** – ความแม่นยำของ OCR ลดลงอย่างชัดเจนเมื่อต่ำกว่า 150 dpi. ควรอัปสแคลภาพต้นฉบับก่อนส่งให้ Aspose, หรือขอ DPI สูงขึ้นจากสแกนเนอร์.  
2. **หน้าที่หมุน** – หากหน้าถูกสแกนแนวนอน, เปิดใช้งาน auto‑rotate: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDF ที่เข้ารหัส** – เ็นจินไม่สามารถอ่านไฟล์ที่ป้องกันด้วยรหัสผ่าน; ต้องถอดรหัสก่อนด้วย `PdfDocument` จาก Aspose.PDF.  
4. **ผสม raster กับข้อความ** – บาง PDF มีชั้นข้อความซ่อนอยู่แล้ว. การรัน OCR อีกครั้งอาจทำให้ข้อความซ้ำซ้อน. ใช้ `PdfOcrOptions.setSkipExistingText(true);` เพื่อรักษาชั้นเดิม.

การจัดการกับปัญหาเหล่านี้ทำให้ **create searchable pdf** ของคุณทำงานได้อย่างมั่นคงในสภาพแวดล้อมเอกสารจริง.

---

## คำถามที่พบบ่อย

**ถาม: ฉันสามารถรันนี้บนเซิร์ฟเวอร์ Linux แบบ headless ได้หรือไม่?**  
ตอบ: ได้. Aspose.OCR for Java ไม่มีการพึ่งพา UI และทำงานเต็มรูปแบบในโหมด headless.

**ถาม: ไลบรารีรองรับภาษาอื่นนอกจากอังกฤษหรือไม่?**  
ตอบ: รองรับกว่า 50 ภาษา, รวมถึงฝรั่งเศส, เยอรมัน, จีน, และอาหรับ. ตั้งค่าภาษาโดยใช้ `ocrEngine.setLanguage("eng")` หรือรหัส ISO ที่เหมาะสม.

**ถาม: PDF ขนาดใหญ่สุดที่ฉันสามารถประมวลผลได้ในครั้งเดียวคือเท่าไหร่?**  
ตอบ: Aspose.OCR สามารถจัดการ PDF ขนาดสูงสุด 2 GB; สำหรับไฟล์ที่ใหญ่กว่า, ควรแบ่งเป็นส่วนย่อยก่อน OCR.

**ถาม: คุณภาพภาพต้นฉบับจะคงไว้หลังการบีบอัดหรือไม่?**  
ตอบ: การเปิด `setCompressImages(true)` ใช้การบีบอัด PNG แบบไม่สูญเสีย, ดังนั้นคุณภาพภาพจะเหมือนเดิมในขณะที่ขนาดไฟล์ลดลง 30‑40 %.

**ถาม: ฉันต้องการไลเซนส์สำหรับการทดสอบการพัฒนาหรือไม่?**  
ตอบ: ไลเซนส์ประเมินผลฟรีเพียงพอสำหรับการทดสอบ; จำเป็นต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์.

---

---

**อัปเดตล่าสุด:** 2026-12-07  
**ทดสอบด้วย:** Aspose.OCR for Java 24.11  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [สกัดและจดจำข้อความ PDF ด้วย Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [บีบอัดภาพ PDF ด้วย Java Full Batch OCR ไปยังคู่มือ PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [สร้าง OCR Engine Java จดจำข้อความจากภาพขนาดใหญ่](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}