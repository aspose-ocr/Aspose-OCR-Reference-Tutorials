---
category: general
date: 2026-01-10
description: เรียนรู้วิธีจดจำข้อความจากภาพ ดึงพิกัดข้อความ และแปลงใบเสร็จเป็น JSON
  ด้วย Aspose OCR ใน C# คู่มือทีละขั้นตอน.
draft: false
keywords:
- recognize text from image
- how to extract text
- extract text coordinates
- convert receipt to json
language: th
og_description: รับรู้ข้อความจากภาพใน C# ด้วย Aspose OCR. คู่มือนี้แสดงวิธีการดึงข้อความ,
  รับพิกัด, และแปลงใบเสร็จเป็น JSON.
og_title: แยกข้อความจากภาพ – บทเรียน OCR C# เต็มรูปแบบ
tags:
- OCR
- C#
- Aspose
title: แยกข้อความจากภาพใน C# – คู่มือฉบับสมบูรณ์ของ OCR และ JSON
url: /th/net/text-recognition/recognize-text-from-image-in-c-complete-guide-to-ocr-and-jso/
---

# จดจำข้อความจากภาพ – คู่มือเต็ม C# OCR

เคยต้องการจดจำข้อความจากภาพแต่ไม่แน่ใจว่าจะเลือกไลบรารีไหนไหม? คุณไม่ได้อยู่คนเดียว ในแอปพลิเคชันจริงหลาย ๆ ตัว—เช่น ตัวติดตามค่าใช้จ่าย, ตัวสแกนใบเสร็จ, หรือระบบจัดเก็บเอกสาร—การดึงข้อความอย่างแม่นยำเป็นอุปสรรคแรก  

ในบทเรียนนี้เราจะอธิบาย **วิธีดึงข้อความ**, ดึงกล่องขอบเขต (bounding boxes) ของมัน, และสุดท้าย **แปลงใบเสร็จเป็น JSON** ด้วย Aspose.OCR สำหรับ .NET. เมื่อเสร็จแล้วคุณจะมีโปรเจกต์ C# ที่ทำงานได้เองซึ่งรับภาพถ่ายของใบเสร็จและสร้างไฟล์ JSON ที่เรียบร้อยพร้อมคะแนนความมั่นใจและพิกัด

## สิ่งที่คุณต้องเตรียม

ก่อนที่เราจะเริ่ม, ตรวจสอบให้แน่ใจว่าคุณมีสิ่งต่อไปนี้บนเครื่องของคุณ:

- **.NET 6.0 SDK** (หรือเวอร์ชันใหม่กว่า). เฟรมเวิร์กเก่าก็ใช้ได้, แต่ .NET 6 เป็นจุดที่เหมาะสมสำหรับไลบรารีสมัยใหม่
- **Visual Studio 2022** หรือ VS Code พร้อมส่วนขยาย C#
- **Aspose.OCR for .NET** NuGet package (`Aspose.OCR` และ `Aspose.OCR.Output`). คุณสามารถติดตั้งได้ผ่าน Package Manager Console:

```powershell
Install-Package Aspose.OCR
Install-Package Aspose.OCR.Output
```

- ตัวอย่างภาพใบเสร็จ (เช่น `receipt.jpg`) ที่วางไว้ในโฟลเดอร์ที่คุณจะอ้างอิงต่อไป

เท่านี้—ไม่มี SDK เพิ่มเติม, ไม่มีไบนารีเนทีฟ, เพียงโค้ดที่จัดการโดย .NET เท่านั้น

## ขั้นตอนที่ 1: สร้างโปรเจกต์คอนโซลใหม่

เริ่มต้นด้วยการสร้างแอปคอนโซล. นี่เป็นวิธีที่เร็วที่สุดในการทดสอบ OCR โดยไม่ต้องมี UI

```csharp
// Program.cs
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // We'll fill this in later.
        }
    }
}
```

> **เคล็ดลับ:** รักษาโฟลเดอร์โปรเจกต์ให้เป็นระเบียบ; สร้างโฟลเดอร์ย่อยชื่อ `Resources` แล้ววาง `receipt.jpg` ไว้ที่นั่น. จะทำให้การจัดการพาธง่ายขึ้นมาก

## ขั้นตอนที่ 2: โหลดภาพใบเสร็จ

ตอนนี้เราจะ **จดจำข้อความจากภาพ** จริง ๆ ขั้นตอนแรกคือการชี้เครื่อง OCR ไปที่ไฟล์

```csharp
// Inside Main()
string imagePath = @"Resources/receipt.jpg";
if (!System.IO.File.Exists(imagePath))
{
    Console.WriteLine($"❌ Image not found at {imagePath}");
    return;
}

// Initialise the OCR engine
OcrEngine ocrEngine = new OcrEngine
{
    Image = ImageStream.FromFile(imagePath)
};

Console.WriteLine("✅ Image loaded successfully.");
```

ทำไมเราต้องห่อการโหลดด้วยการตรวจสอบการมีอยู่? เพราะในสภาพการผลิตคุณมักต้องจัดการกับไฟล์ที่ผู้ใช้อัปโหลดซึ่งอาจหายไปหรือเสียหาย. การตรวจจับปัญหาแต่เนิ่น ๆ จะช่วยหลีกเลี่ยงข้อยกเว้นที่ทำให้สับสนในภายหลัง

## ขั้นตอนที่ 3: ทำ OCR – **จดจำข้อความจากภาพ**

เมื่อภาพอยู่ในหน่วยความจำแล้ว, เราขอให้ Aspose **จดจำข้อความจากภาพ**. การทำงานนี้เป็นแบบ synchronous และจะคืนผลลัพธ์ที่เต็มไปด้วยข้อมูล

```csharp
// Still inside Main()
try
{
    ocrEngine.Recognize();
    Console.WriteLine("🧠 OCR completed.");
}
catch (Exception ex)
{
    Console.WriteLine($"❗ OCR failed: {ex.Message}");
    return;
}
```

เบื้องหลัง Aspose จะรันเครือข่ายประสาทเทียมที่ฝึกด้วยตัวอักษรหลายล้านตัว. เครื่องจะเติมค่า `ocrEngine.Text`, `ocrEngine.RecognitionResult`, และคอลเลกชันของอ็อบเจกต์ `OcrRegion` ที่เก็บพิกัด. นี่คือข้อมูลที่เราต้องการสำหรับขั้นตอนต่อไป

## ขั้นตอนที่ 4: **วิธีดึงข้อความ** – รับสตริงดิบ

หากคุณต้องการเพียงข้อความธรรมดา (อาจใช้สำหรับการค้นหาอย่างรวดเร็ว), คุณสามารถดึงมันโดยตรงจาก engine:

```csharp
string plainText = ocrEngine.Text;
Console.WriteLine("\n--- Extracted Text ---");
Console.WriteLine(plainText);
```

คุณจะสังเกตเห็นการขึ้นบรรทัดใหม่ที่ OCR ตรวจจับขอบเขตย่อหน้า. ในหลายกรณีของการสแกนใบเสร็จ, สตริงดิบเพียงพอที่จะดึงยอดรวม, วันที่, หรือชื่อผู้ขายด้วย regex ง่าย ๆ

## ขั้นตอนที่ 5: **ดึงพิกัดข้อความ** – กล่องขอบเขตสำหรับแต่ละคำ

บ่อยครั้งที่คุณต้องรู้ว่า *ที่ไหน* บนภาพที่ข้อความชิ้นนั้นอยู่—เช่น การไฮไลท์ยอดรวมใน UI. Aspose ให้ข้อมูลนี้ผ่านอ็อบเจกต์ `OcrRegion`

```csharp
Console.WriteLine("\n--- Text Coordinates (extract text coordinates) ---");
foreach (var region in ocrEngine.RecognitionResult.Regions)
{
    // Each region represents a word or a line depending on the engine settings.
    string word = region.Text;
    var bounds = region.BoundingBox; // X, Y, Width, Height
    Console.WriteLine($"Word: \"{word}\" | Box: X={bounds.X}, Y={bounds.Y}, W={bounds.Width}, H={bounds.Height}");
}
```

สังเกตว่าเรากำลังวนลูป **ดึงพิกัดข้อความ** สำหรับทุกส่วนที่ถูกจดจำ. พิกัดเหล่านี้เป็นค่าที่สัมพันธ์กับภาพต้นฉบับ, ดังนั้นคุณสามารถวางซ้อนบนแคนวาสกราฟิกหรือองค์ประกอบ `<canvas>` ของ HTML ได้

## ขั้นตอนที่ 6: **แปลงใบเสร็จเป็น JSON** – บันทึกผลลัพธ์ละเอียด

ตอนนี้มาถึงส่วนที่เชื่อมทุกอย่างเข้าด้วยกัน: เราต้องการโครงสร้างที่เครื่องอ่านได้ซึ่งรวมถึงข้อความ, คะแนนความมั่นใจ, และกล่องขอบเขต. Aspose มี `JsonSaveOptions` ที่ทำให้ขั้นตอนนี้ง่ายดาย

```csharp
// Define where the JSON will be saved
string jsonPath = @"Resources/receipt.json";

// Configure JSON options to keep confidence and bounding boxes
JsonSaveOptions jsonOptions = new JsonSaveOptions
{
    IncludeConfidence = true,
    IncludeBoundingBoxes = true
};

// Save the OCR result
ocrEngine.Save(jsonPath, jsonOptions);
Console.WriteLine($"\n💾 Detailed OCR results saved to {jsonPath}");
```

ไฟล์ที่ได้จะมีลักษณะประมาณนี้ (ตัดให้สั้นเพื่อความกระชับ):

```json
{
  "Regions": [
    {
      "Text": "Store",
      "Confidence": 0.99,
      "BoundingBox": { "X": 45, "Y": 120, "Width": 80, "Height": 20 }
    },
    {
      "Text": "Total",
      "Confidence": 0.97,
      "BoundingBox": { "X": 300, "Y": 560, "Width": 70, "Height": 22 }
    }
    // ... more regions ...
  ]
}
```

ตอนนี้คุณมีผลลัพธ์ **แปลงใบเสร็จเป็น JSON** ที่สามารถส่งต่อให้บริการ downstream—เช่น API รายงานค่าใช้จ่าย, pipeline การวิเคราะห์, หรือแม้แต่ UI ง่าย ๆ ที่วาดสี่เหลี่ยมรอบแต่ละคำ

## ตัวอย่างทำงานเต็มรูปแบบ

รวมทุกส่วนเข้าด้วยกัน, นี่คือไฟล์ `Program.cs` ฉบับเต็มที่คุณสามารถคัดลอก‑วางลงในโปรเจกต์ของคุณได้:

```csharp
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Load the image
            // -------------------------------------------------
            string imagePath = @"Resources/receipt.jpg";
            if (!System.IO.File.Exists(imagePath))
            {
                Console.WriteLine($"❌ Image not found at {imagePath}");
                return;
            }

            OcrEngine ocrEngine = new OcrEngine
            {
                Image = ImageStream.FromFile(imagePath)
            };
            Console.WriteLine("✅ Image loaded.");

            // -------------------------------------------------
            // 2️⃣ Run OCR – recognize text from image
            // -------------------------------------------------
            try
            {
                ocrEngine.Recognize();
                Console.WriteLine("🧠 OCR completed.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❗ OCR failed: {ex.Message}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Extract plain text (how to extract text)
            // -------------------------------------------------
            Console.WriteLine("\n--- Extracted Text ---");
            Console.WriteLine(ocrEngine.Text);

            // -------------------------------------------------
            // 4️⃣ Get coordinates (extract text coordinates)
            // -------------------------------------------------
            Console.WriteLine("\n--- Text Coordinates ---");
            foreach (var region in ocrEngine.RecognitionResult.Regions)
            {
                var box = region.BoundingBox;
                Console.WriteLine($"Word: \"{region.Text}\" | Box: X={box.X}, Y={box.Y}, W={box.Width}, H={box.Height}");
            }

            // -------------------------------------------------
            // 5️⃣ Save detailed JSON (convert receipt to json)
            // -------------------------------------------------
            string jsonPath = @"Resources/receipt.json";
            JsonSaveOptions jsonOptions = new JsonSaveOptions
            {
                IncludeConfidence = true,
                IncludeBoundingBoxes = true
            };
            ocrEngine.Save(jsonPath, jsonOptions);
            Console.WriteLine($"\n💾 JSON saved at {jsonPath}");
        }
    }
}
```

รันโปรแกรม (`dotnet run`) แล้วดูผลลัพธ์ในคอนโซล. เปิด `Resources/receipt.json` เพื่อตรวจสอบโครงสร้าง

## คำถามทั่วไป & กรณีขอบ

- **ภาพเบลอจะทำอย่างไร?**  
  Aspose OCR ทำงานได้ดีที่สุดที่ 300 dpi หรือสูงกว่า. หากคุณได้รับคะแนนความมั่นใจต่ำ, ลองใช้ฟิลเตอร์เพิ่มความคมชัดก่อนส่งภาพให้ engine

- **สามารถจดจำหลายภาษาได้หรือไม่?**  
  ได้. ตั้งค่า `ocrEngine.Language = Language.English | Language.Spanish;` ก่อนเรียก `Recognize()`

- **จะจำกัดผลลัพธ์ให้เป็นตัวเลขเท่านั้น (เช่น ยอดรวม) อย่างไร?**  
  หลังจากได้ข้อความธรรมดา, ใช้ regex เช่น `\d+\.\d{2}` บน `ocrEngine.Text`. เนื่องจากเรามีพิกัดอยู่แล้ว, คุณสามารถแมปสตริงที่จับได้กลับไปยัง region ของมันเพื่อไฮไลท์ภาพได้

- **รูปแบบ JSON สามารถปรับแต่งได้หรือไม่?**  
  คลาส `JsonSaveOptions` มี flag หลายตัวให้เลือก. หากต้องการสคีมาที่กำหนดเองอย่างสมบูรณ์, คุณสามารถวนลูป `ocrEngine.RecognitionResult.Regions` แล้วทำการ serialize ด้วย `System.Text.Json` เอง

## สรุป

เราได้สาธิตวิธี **จดจำข้อความจากภาพ** ด้วย C# และ Aspose.OCR, **วิธีดึงข้อความ**, ดึง **ดึงพิกัดข้อความ**, และสุดท้าย **แปลงใบเสร็จเป็น JSON**. ทั้งหมดอยู่ในแอปคอนโซลเดียวที่ง่ายต่อการรัน, ทำให้เหมาะสำหรับต้นแบบหรือเป็นบล็อกสร้างในระบบที่ใหญ่ขึ้น

ขั้นตอนต่อไป? ลองนำ JSON ไปใช้กับฟรอนท์‑เอนด์ที่วาดกล่องขอบเขต, หรือเชื่อมต่อผลลัพธ์กับบริการรายงานค่าใช้จ่าย. คุณยังสามารถทดลองกับรูปแบบภาพต่าง ๆ (PNG, TIFF) หรือประมวลผลหลายใบเสร็จในโฟลเดอร์ได้

มีคำถามเพิ่มเติมเกี่ยวกับ OCR, Aspose, หรือการจัดการ JSON? แสดงความคิดเห็นด้านล่าง, แล้วขอให้สนุกกับการเขียนโค้ด!

![ตัวอย่างภาพใบเสร็จสำหรับจดจำข้อความจากภาพ](receipt.jpg "ตัวอย่างภาพใบเสร็จสำหรับจดจำข้อความจากภาพ")
