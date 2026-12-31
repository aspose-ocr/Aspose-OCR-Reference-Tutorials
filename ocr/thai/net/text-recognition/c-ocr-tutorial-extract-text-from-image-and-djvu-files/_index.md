---
category: general
date: 2026-01-09
description: บทเรียน OCR ด้วย C# ที่แสดงวิธีดึงข้อความจากไฟล์รูปภาพและแปลง DJVU เป็นข้อความโดยใช้
  Aspose.OCR เรียนรู้การดึงข้อมูลแบบขั้นตอนต่อขั้นตอนในไม่กี่นาที
draft: false
keywords:
- c# OCR tutorial
- extract text from image
- how to extract text
- convert djvu to text
- extract text from djvu
language: th
og_description: บทเรียน OCR ด้วย C# ที่สาธิตอย่างรวดเร็วว่าการดึงข้อความจากไฟล์รูปภาพและแปลง
  DJVU เป็นข้อความโดยใช้ Aspose.OCR ทำตามคำแนะนำเพื่อรับโซลูชันที่ทำงานได้
og_title: บทเรียน OCR ด้วย C# – ดึงข้อความจากภาพและ DJVU
tags:
- OCR
- C#
- Aspose
title: 'บทเรียน OCR ด้วย C#: ดึงข้อความจากภาพและไฟล์ DJVU'
url: /th/net/text-recognition/c-ocr-tutorial-extract-text-from-image-and-djvu-files/
---

# c# OCR tutorial – ดึงข้อความจากรูปภาพและไฟล์ DJVU

เคยสงสัยไหมว่าจะแยกข้อความจากไฟล์รูปภาพอย่างไรโดยไม่ทำให้หัวของคุณบิด? ใน **c# OCR tutorial** นี้เราจะพาคุณผ่านตัวอย่างที่สมบูรณ์และพร้อมรันที่ดึงข้อความออกจากรูปภาพทั่วไป *และ* เอกสาร DJVU  

หากคุณกำลังมองหาวิธีรวดเร็วเพื่อ **convert DJVU to text** คุณมาถูกที่แล้ว—ไม่มีตัวแปลงเพิ่มเติม เพียงโค้ด C# แท้ๆ  

## สิ่งที่คุณจะได้เรียนรู้

- วิธีตั้งค่าไลบรารี Aspose.OCR ในโครงการ .NET  
- โค้ดที่จำเป็นเพื่อ **extract text from image** ไฟล์  
- วิธีสั้นๆ สำหรับ **extracting text from DJVU** ไฟล์ (ใช่, เอนจินเดียวกันทำได้)  
- ข้อผิดพลาดทั่วไป (ไฟล์ขนาดใหญ่, ฟอนต์หาย, ใบอนุญาต) และวิธีหลีกเลี่ยง  

ทั้งหมดที่คุณต้องการคือ .NET SDK ล่าสุดและการเชื่อมต่ออินเทอร์เน็ตเพื่อดาวน์โหลดแพคเกจ NuGet. ไม่จำเป็นต้องมีประสบการณ์ OCR มาก่อน  

## ข้อกำหนดเบื้องต้น

| ความต้องการ | ทำไมจึงสำคัญ |
|-------------|----------------|
| .NET 6.0 หรือใหม่กว่า | Aspose.OCR รองรับ .NET Standard 2.0, ดังนั้น .NET 6+ จะให้ประสิทธิภาพที่ดีที่สุด |
| Visual Studio 2022 (หรือ VS Code) | IDE ทำให้การจัดการแพคเกจง่ายดาย, แต่โปรแกรมแก้ไขใดก็ได้ก็ใช้ได้ |
| แพคเกจ NuGet **Aspose.OCR** | นี่คือเอนจินที่ทำงานหนักจริงๆ |
| ภาพตัวอย่าง (`sample.png`) และไฟล์ DJVU (`sample.djvu`) | เราจะใช้เหล่านี้เพื่อสาธิตทั้งสองสถานการณ์การดึงข้อมูล |

คุณสามารถติดตั้งแพคเกจด้วยคำสั่งต่อไปนี้:

```bash
dotnet add package Aspose.OCR
```

> **เคล็ดลับ:** หากคุณอยู่บนเซิร์ฟเวอร์ CI, เพิ่ม `--no-restore` ไปยังขั้นตอนการสร้างและทำการ restore ครั้งเดียวที่เริ่มต้นเพื่อเร่งความเร็ว  

## ขั้นตอนที่ 1: เริ่มต้น OCR engine – ใจกลางของ c# OCR tutorial

สิ่งแรกที่เราทำคือสร้างอินสแตนซ์ของ `OcrEngine`. คิดว่าเป็นการเปิดสแกนเนอร์ในซอฟต์แวร์ของคุณ  

```csharp
using Aspose.OCR;

var ocrEngine = new OcrEngine();
```

ทำไมต้องสร้างเอนจินใหม่ทุกครั้ง? เพราะเอนจินเก็บการตั้งค่า (ภาษา, โหมดการตรวจจับ, ฯลฯ). การเริ่มใหม่ช่วยหลีกเลี่ยงการตั้งค่าเก่าที่รั่วไหลระหว่างการรัน  

## ขั้นตอนที่ 2: โหลดและจดจำภาพ – วิธี **extract text from image**

ตอนนี้เราจะป้อนบิตแมพทั่วไป (PNG, JPEG, BMP…) ให้กับเอนจิน. เมธอด `RecognizeImage` จะคืนสตริงที่ตรวจพบ  

```csharp
// Path to your image file
string imagePath = @"C:\OCR\sample.png";

// Perform OCR
string imageText = ocrEngine.RecognizeImage(imagePath);

// Show the result
Console.WriteLine("=== Text extracted from image ===");
Console.WriteLine(imageText);
```

* **File existence** – หากเส้นทางผิดเมธอดจะโยน `FileNotFoundException`. ห่อไว้ใน `try/catch` หากคาดว่าจะได้รับเส้นทางจากผู้ใช้.  
* **Image quality** – OCR ทำงานดีที่สุดที่ 300 dpi หรือสูงกว่า. การสแกนความละเอียดต่ำอาจให้ผลลัพธ์เป็นข้อความผิดพลาด.  
* **Language support** – โดยค่าเริ่มต้น Aspose.OCR สมมติเป็นภาษาอังกฤษ. หากต้องการเปลี่ยน ให้ตั้ง `ocrEngine.Language = Language.Spanish;` ก่อน `RecognizeImage`.  

## ขั้นตอนที่ 3: จดจำข้อความจากเอกสาร DJVU – convert DJVU to text

DJVU เป็นรูปแบบคอนเทนเนอร์ที่สามารถเก็บหลายหน้า. Aspose.OCR สามารถจัดการได้โดยตรง; คุณเพียงชี้ไปที่ไฟล์  

```csharp
// Path to your DJVU file
string djvuPath = @"C:\OCR\sample.djvu";

// Perform OCR on the DJVU file
string djvuText = ocrEngine.RecognizeImage(djvuPath);

// Output the result
Console.WriteLine("\n=== Text extracted from DJVU ===");
Console.WriteLine(djvuText);
```

ภายในเอนจินจะดึงแต่ละหน้าเป็นภาพและรันไพพ์ไลน์การจดจำเดียวกัน. นั่นคือเหตุผลที่คุณไม่ต้องมีขั้นตอน “convert DJVU to text” แยกต่างหาก—OCR engine ทำให้คุณแล้ว  

### การจัดการไฟล์ DJVU หลายหน้า

หาก DJVU ของคุณมีหลายหน้า, `RecognizeImage` จะต่อข้อความตามลำดับ. หากต้องการแต่ละหน้าแยกกัน, คุณสามารถใช้ overload ที่คืนค่า `List<string>`:  

```csharp
var pagesText = ocrEngine.RecognizeImage(djvuPath, true); // true = return per‑page list
for (int i = 0; i < pagesText.Count; i++)
{
    Console.WriteLine($"\n--- Page {i + 1} ---");
    Console.WriteLine(pagesText[i]);
}
```

## ขั้นตอนที่ 4: ปรับจูนเอนจินเพื่อความแม่นยำที่ดียิ่งขึ้น – ทำไมจึงสำคัญ

ผลลัพธ์จากการใช้งานโดยตรงค่อนข้างดี, แต่คุณสามารถเพิ่มประสิทธิภาพได้โดยปรับการตั้งค่าบางอย่าง:  

```csharp
ocrEngine.Language = Language.English;      // set detection language
ocrEngine.Dpi = 300;                        // enforce 300 DPI processing
ocrEngine.IsDetectOrientation = true;      // auto‑rotate tilted pages
ocrEngine.IsDetectSkew = true;              // correct slanted text
```

แฟล็กเหล่านี้มีประโยชน์เป็นพิเศษเมื่อ **how to extract text** จาก PDF ที่สแกนแล้วและบันทึกเป็น DJVU ก่อน. การเปิดการตรวจจับการวางแนวช่วยคุณไม่ต้องหมุนภาพด้วยตนเอง.  

## ขั้นตอนที่ 5: จัดการกับใบอนุญาตและข้อผิดพลาดขณะรันไทม์

Aspose.OCR มาพร้อมกับรุ่นทดลองฟรีที่ใส่ลายน้ำ “Demo” บนผลลัพธ์หลังจากหลายหน้า. เพื่อเอาลายน้ำออก, เพิ่มไฟล์ใบอนุญาตของคุณ:  

```csharp
// Assuming you have a license.xml in the project root
var license = new Aspose.OCR.License();
license.SetLicense("license.xml");
```

หากคุณลืมขั้นตอนนี้, เอนจินยังทำงานได้ แต่ผลลัพธ์จะมีคำว่า “Demo”. นอกจากนี้ ระวัง `OutOfMemoryException` เมื่อประมวลผลไฟล์ DJVU ขนาดใหญ่—พิจารณาประมวลผลทีละหน้าเช่นที่แสดงก่อนหน้า.  

## ตัวอย่างสมบูรณ์ที่สามารถรันได้

ด้านล่างเป็นโปรแกรมคอนโซลที่รวมทุกอย่างไว้ในไฟล์เดียว. คัดลอก-วาง, ปรับเส้นทางไฟล์, แล้วกด **Run**.  

```csharp
// Complete c# OCR tutorial – extract text from image and DJVU
using System;
using Aspose.OCR;

namespace OcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Set up licensing (optional, removes demo watermark)
            // var license = new License();
            // license.SetLicense("license.xml");

            // 2️⃣ Create the OCR engine
            var ocrEngine = new OcrEngine
            {
                Language = Language.English,
                Dpi = 300,
                IsDetectOrientation = true,
                IsDetectSkew = true
            };

            // 👉 Extract text from a regular image
            string imagePath = @"C:\OCR\sample.png";
            try
            {
                string imageText = ocrEngine.RecognizeImage(imagePath);
                Console.WriteLine("=== Text extracted from image ===");
                Console.WriteLine(imageText);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Image OCR failed: {ex.Message}");
            }

            // 👉 Extract text from a DJVU file (convert DJVU to text)
            string djvuPath = @"C:\OCR\sample.djvu";
            try
            {
                // Single string for all pages
                string djvuText = ocrEngine.RecognizeImage(djvuPath);
                Console.WriteLine("\n=== Text extracted from DJVU ===");
                Console.WriteLine(djvuText);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"DJVU OCR failed: {ex.Message}");
            }

            // Keep console open
            Console.WriteLine("\nPress any key to exit...");
            Console.ReadKey();
        }
    }
}
```

**ผลลัพธ์ที่คาดหวัง** (สมมติว่าไฟล์มีข้อความ “Hello World”):  

```
=== Text extracted from image ===
Hello World

=== Text extracted from DJVU ===
Hello World
```

หากแหล่งข้อมูลมีหลายบรรทัด, จะปรากฏตามเดิมเหมือนในเอกสารต้นฉบับ.  

## คำถามทั่วไป & การจัดการกรณีขอบ

* **What if the image is black‑and‑white?**  
  OCR ทำงานได้ดี, แต่คุณสามารถปรับคอนทราสต์ด้วย `ocrEngine.ImagePreprocessOptions = ImagePreprocessOptions.Contrast;`.  

* **Can I extract only numbers?**  
  ได้—ตั้งค่า `ocrEngine.CharWhitelist = "0123456789";` ก่อนเรียก `RecognizeImage`.  

* **Is there a limit on file size?**  
  เอนจินอ่านไฟล์ทั้งหมดเข้าสู่หน่วยความจำ. สำหรับไฟล์ที่ใหญ่กว่า ~100 MB, ให้ประมวลผลทีละหน้า (ดู overload ของรายการในขั้นตอน 3).  

* **How does this differ from Tesseract?**  
  Aspose.OCR เป็นไลบรารีเชิงพาณิชย์ที่มีการสนับสนุน DJVU ในตัวและไม่มีการพึ่งพาเนทีฟ, ในขณะที่ Tesseract ต้องการไบนารีเนทีฟและเครื่องมือแปลง DJVU แยกต่างหาก.  

## สรุป

คุณเพิ่งทำ **c# OCR tutorial** เสร็จสิ้นที่แสดงวิธี **extract text from image** ไฟล์และ **convert DJVU to text** อย่างราบรื่นโดยใช้ Aspose.OCR. ตัวอย่างครอบคลุมตั้งแต่การติดตั้งแพคเกจจนถึงการจัดการใบอนุญาต, ตั้งแต่การดึงข้อความจากภาพหน้าเดียวจนถึงการจัดการ DJVU หลายหน้า, รวมถึงเคล็ดลับเพิ่มความแม่นยำ.  

ต่อไปคุณอาจสำรวจ **how to extract text** จาก PDF, ผสานขั้นตอน OCR เข้ากับ Web API, หรือทดลองใช้ language pack สำหรับเอกสารหลายภาษา. ไม่มีขีดจำกัด—แค่จำไว้ว่า: ตั้งค่าเอนจิน, ป้อนไฟล์, แล้วอ่านสตริงกลับมา.  

มีคำถามเพิ่มเติม? แสดงความคิดเห็น, ทดลองโค้ดกับเอกสารของคุณ, และขอให้สนุกกับการเขียนโค้ด!  

![c# OCR tutorial screenshot showing console output](/images/csharp-ocr-tutorial.png "c# OCR tutorial – console output example")
