---
category: general
date: 2026-01-01
description: ทำการเตรียมภาพ OCR เพื่อเพิ่มความแม่นยำ เรียนรู้วิธีการจดจำข้อความในภาพ
  ปรับปรุงความแม่นยำของ OCR โหลดภาพ OCR และแสดงข้อความ OCR ด้วย Aspose OCR.
draft: false
keywords:
- preprocess image ocr
- recognize text image
- improve ocr accuracy
- display ocr text
- load image ocr
language: th
og_description: ทำการประมวลผลล่วงหน้าภาพ OCR เพื่อเพิ่มความแม่นยำ คู่มือนี้แสดงวิธีการจดจำข้อความในภาพ
  โหลดภาพ OCR ใช้ตัวกรอง และแสดงข้อความ OCR
og_title: การเตรียมภาพ OCR ใน C# – เพิ่มความแม่นยำด้วย Aspose OCR
tags:
- Aspose OCR
- C#
- Image preprocessing
title: การเตรียมภาพ OCR ใน C# – เพิ่มความแม่นยำด้วย Aspose OCR
url: /th/net/ocr-optimization/preprocess-image-ocr-in-c-boost-accuracy-with-aspose-ocr/
---

# preprocess image OCR ใน C# – เพิ่มความแม่นยำด้วย Aspose OCR

เคยสงสัยไหมว่า **preprocess image OCR** อย่างไรให้เครื่องอ่านเนื้อหาในหน้าได้จริง? คุณไม่ได้อยู่คนเดียว—นักพัฒนาส่วนใหญ่เจออุปสรรคเมื่อสแกนที่มีเสียงรบกวนและเอียงไม่ยอมทำงาน ข่าวดีคือขั้นตอนการเตรียมภาพอัจฉริยะไม่กี่ขั้นตอนสามารถเปลี่ยนภาพที่เป็นโซนภัยพิบัติให้เป็นข้อความที่สะอาดและอ่านได้

ในบทแนะนำนี้ เราจะเดินผ่านตัวอย่างที่สมบูรณ์และพร้อมรันที่ **recognize text image** ไฟล์, **improve OCR accuracy**, และสุดท้าย **display OCR text** บนคอนโซล. เมื่อจบคุณจะรู้วิธี **load image OCR** แอสเซท, แนบฟิลเตอร์เช่นการแก้ไขเอียงและการลดสัญญาณรบกวน, และได้ผลลัพธ์ที่เชื่อถือได้—ทั้งหมดด้วย Aspose.OCR สำหรับ .NET.

## สิ่งที่คุณจะได้เรียนรู้

- วิธีสร้างอินสแตนซ์ `OcrEngine` และกำหนดค่าฟิลเตอร์การเตรียมภาพ
- ทำไมการแก้ไขเอียงและฟิลเตอร์ลดสัญญาณรบกวนถึงสำคัญสำหรับ **improve OCR accuracy**
- โค้ดที่แม่นยำเพื่อ **load image OCR** ไฟล์และรันการจดจำ
- วิธี **display OCR text** อย่างเป็นมิตรต่อผู้ใช้
- เคล็ดลับ, จุดบกพร่อง, และการปรับแต่งเพิ่มเติมที่คุณสามารถใช้ในโครงการจริง

### ข้อกำหนดเบื้องต้น

- .NET 6+ (หรือ .NET Framework 4.7+) ติดตั้งบนเครื่องของคุณ
- ลิขสิทธิ์สำหรับ Aspose.OCR (รุ่นทดลองฟรีใช้งานได้สำหรับการสาธิตนี้)
- ความรู้พื้นฐาน C#—ไม่ต้องการเทคนิคขั้นสูง

หากส่วนใดส่วนหนึ่งฟังดูไม่คุ้นเคย ให้หยุดและติดตั้งส่วนที่ขาดหายไป; ส่วนที่เหลือของคู่มือสมมติว่ามีพร้อมแล้ว

---

## preprocess image OCR – การตั้งค่าฟิลเตอร์

สิ่งแรกที่คุณต้องเข้าใจคือ **why preprocessing matters**. เครื่อง OCR มีความสามารถในการอ่านข้อความที่คมชัดและตรงแนวได้ดี แต่การสแกนในโลกจริงมักมีปัญหาการหมุน, เบลอ, หรือสัญญาณรบกวนพื้นหลัง. การป้อนภาพที่ทำความสะอาดให้กับเครื่องจะเพิ่มโอกาสในการแปลงข้อความให้ถูกต้องอย่างมาก

```csharp
using Aspose.OCR;
using Aspose.OCR.Filters;
using System;

class PreprocessDemo
{
    static void Main()
    {
        // 1️⃣ Create the OCR engine.
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Add preprocessing filters.
        //    • SkewCorrectionFilter: straightens tilted text.
        //    • DenoiseFilter: removes speckles and grain.
        ocrEngine.Settings.PreprocessingFilters.Add(new SkewCorrectionFilter());
        ocrEngine.Settings.PreprocessingFilters.Add(new DenoiseFilter());

        // 3️⃣ (Optional) Fine‑tune filter parameters.
        // ((SkewCorrectionFilter)ocrEngine.Settings.PreprocessingFilters[0]).MaxAngle = 25;

        // 4️⃣ Load the image you want to run OCR on.
        OcrImage inputImage = OcrImage.FromFile(@"YOUR_DIRECTORY/skewed_noisy.jpg");

        // 5️⃣ Run the recognition.
        OcrResult ocrResult = ocrEngine.Recognize(inputImage);

        // 6️⃣ Show the recognized text.
        Console.WriteLine("Corrected text:");
        Console.WriteLine(ocrResult.Text);
    }
}
```

**เกิดอะไรขึ้นที่นี่?**  
- **Step 1** สร้างเอนจิน—หัวใจของไลบรารี Aspose OCR.  
- **Step 2** แนบฟิลเตอร์สองตัว. `SkewCorrectionFilter` หมุนภาพกลับเป็นแนวนอน, ส่วน `DenoiseFilter` ทำให้สัญญาณรบกวนระดับพิกเซลเรียบขึ้น.  
- **Step 3** เป็นขั้นตอนเสริมแต่มีประโยชน์; คุณสามารถกำหนดมุมสูงสุดที่เอนจินจะพยายามแก้ไข, ป้องกันการหมุนเกินไปบนหน้าที่ตรงอยู่แล้ว.  
- **Step 4** คือที่คุณ **load image OCR** ข้อมูล. แทนที่ `YOUR_DIRECTORY/skewed_noisy.jpg` ด้วยพาธของไฟล์ทดสอบของคุณ.  
- **Step 5** รัน OCR จริงและสร้าง `OcrResult`.  
- **Step 6** **display OCR text** บนคอนโซล, ให้คุณได้รับฟีดแบ็กทันที.

> **เคล็ดลับ:** หากคุณสังเกตว่าผลลัพธ์ยังมีอักขระผิดรูป, ลองเพิ่มค่า `MaxAngle` หรือเพิ่ม `ContrastFilter` ก่อนขั้นตอนการลดสัญญาณรบกวน

---

## recognize text image – การโหลดไฟล์ของคุณอย่างถูกต้อง

อุปสรรคทั่วไปคือการ **load image OCR** ด้วยรูปแบบหรือ DPI ที่ไม่ถูกต้อง. Aspose.OCR รองรับ PNG, JPEG, TIFF, BMP, และแม้กระทั่งภาพที่มาจาก PDF. อย่างไรก็ตาม, เอนจินทำงานได้ดีที่สุดกับ 300 DPI หรือสูงกว่า สำหรับเอกสารที่พิมพ์

```csharp
// Example: loading a high‑resolution PNG
string imagePath = @"C:\Images\invoice_300dpi.png";
OcrImage highRes = OcrImage.FromFile(imagePath);
```

หากคุณทำงานกับ TIFF หลายหน้า, คุณสามารถวนลูปผ่านแต่ละเฟรมได้:

```csharp
var tiff = Aspose.OCR.ImageProcessing.TiffImage.FromFile(@"multi_page.tif");
foreach (var frame in tiff.Frames)
{
    OcrResult pageResult = ocrEngine.Recognize(frame);
    Console.WriteLine(pageResult.Text);
}
```

**ทำไมเรื่องนี้ถึงสำคัญสำหรับ improve OCR accuracy?** ความละเอียดที่สูงกว่าจะรักษารูปร่างของแต่ละอักขระ, ให้ตัวจดจำมีข้อมูลจุดมากขึ้น. ภาพที่ DPI ต่ำมักทำให้ตัวอักษรรวมกันหรือแตกหัก, ซึ่งเอนจินจะตีความผิด

---

## improve OCR accuracy – การปรับพารามิเตอร์ฟิลเตอร์

การตั้งค่าฟิลเตอร์เริ่มต้นเป็นจุดเริ่มต้นที่ดี, แต่คุณสามารถดึงประสิทธิภาพเพิ่มจากมันได้

| ฟิลเตอร์ | คุณสมบัติหลัก | ค่าทั่วไป | เมื่อควรปรับ |
|--------|--------------|---------------|----------------|
| `SkewCorrectionFilter` | `MaxAngle` | `15` (degrees) | ภาพที่เอียงอย่างมาก (สูงสุด 30°). |
| `DenoiseFilter` | `Strength` | `0.5` (0‑1) | สแกนที่มีสัญญาณรบกวนมาก; เพิ่มเป็น `0.8`. |
| `ContrastFilter` (optional) | `Level` | `1.2` | ภาพหน้าจอที่คอนทราสต์ต่ำ. |

ตัวอย่างการปรับแต่งทั้งสอง:

```csharp
var skew = new SkewCorrectionFilter { MaxAngle = 25 };
var denoise = new DenoiseFilter { Strength = 0.8 };
ocrEngine.Settings.PreprocessingFilters.Clear(); // start fresh
ocrEngine.Settings.PreprocessingFilters.Add(skew);
ocrEngine.Settings.PreprocessingFilters.Add(denoise);
```

**กรณีพิเศษ:** หากภาพของคุณมีทั้งโน้ตมือเขียนและข้อความพิมพ์, คุณอาจต้องเพิ่ม `BinarizationFilter` ก่อนการลดสัญญาณรบกวนเพื่อแยกพื้นหน้าออกจากพื้นหลัง.

---

## display OCR text – การจัดรูปแบบผลลัพธ์

การแสดงผลบนคอนโซลแบบธรรมดาใช้งานได้สำหรับการสาธิต, แต่โค้ดในผลิตภัณฑ์มักต้องการสตริงที่ทำความสะอาด, การขึ้นบรรทัดใหม่, หรือแม้กระทั่ง JSON.

```csharp
// Remove extra whitespace and line breaks
string cleaned = System.Text.RegularExpressions.Regex
    .Replace(ocrResult.Text, @"\s+", " ")
    .Trim();

Console.WriteLine("📝 Recognized Text:");
Console.WriteLine(cleaned);
```

หากคุณต้องการ JSON สำหรับการตอบสนอง API:

```csharp
var payload = new {
    source = imagePath,
    text = cleaned,
    confidence = ocrResult.Confidence // overall confidence score
};
string json = System.Text.Json.JsonSerializer.Serialize(payload, new JsonSerializerOptions { WriteIndented = true });
Console.WriteLine(json);
```

ตอนนี้คุณได้ **display OCR text** ในรูปแบบที่บริการต่อไปสามารถใช้ได้

---

## ตัวอย่างทำงานเต็มรูปแบบ – รวมทุกอย่างเข้าด้วยกัน

ด้านล่างเป็นโปรแกรมสุดท้ายที่เป็นอิสระคุณสามารถคัดลอกและวางลงในโปรเจกต์คอนโซลใหม่. มันรวมฟิลเตอร์เสริม, การโหลดภาพความละเอียดสูง, และผลลัพธ์ที่สะอาด

```csharp
using Aspose.OCR;
using Aspose.OCR.Filters;
using System;
using System.Text.Json;
using System.Text.RegularExpressions;

class PreprocessDemo
{
    static void Main()
    {
        // ---------- 1️⃣ Initialize OCR engine ----------
        OcrEngine ocrEngine = new OcrEngine();

        // ---------- 2️⃣ Configure preprocessing ----------
        // Skew correction (up to 25°) + strong denoise
        var skew = new SkewCorrectionFilter { MaxAngle = 25 };
        var denoise = new DenoiseFilter { Strength = 0.8 };
        ocrEngine.Settings.PreprocessingFilters.Add(skew);
        ocrEngine.Settings.PreprocessingFilters.Add(denoise);

        // Optional: increase contrast for low‑visibility scans
        // ocrEngine.Settings.PreprocessingFilters.Add(new ContrastFilter { Level = 1.3 });

        // ---------- 3️⃣ Load the image ----------
        string imagePath = @"YOUR_DIRECTORY/skewed_noisy.jpg";
        OcrImage inputImage = OcrImage.FromFile(imagePath);

        // ---------- 4️⃣ Run OCR ----------
        OcrResult result = ocrEngine.Recognize(inputImage);

        // ---------- 5️⃣ Clean & display ----------
        string cleaned = Regex.Replace(result.Text, @"\s+", " ").Trim();
        Console.WriteLine("✅ Corrected text:");
        Console.WriteLine(cleaned);

        // ---------- 6️⃣ JSON payload (if needed) ----------
        var payload = new {
            source = imagePath,
            text = cleaned,
            confidence = result.Confidence
        };
        string json = JsonSerializer.Serialize(payload, new JsonSerializerOptions { WriteIndented = true });
        Console.WriteLine("\n📦 JSON output:");
        Console.WriteLine(json);
    }
}
```

**ผลลัพธ์คอนโซลที่คาดหวัง (ตัวอย่าง):**

```
✅ Corrected text:
Invoice #12345 Date: 01/15/2026 Total: $1,250.00

📦 JSON output:
{
  "source": "YOUR_DIRECTORY/skewed_noisy.jpg",
  "text": "Invoice #12345 Date: 01/15/2026 Total: $1,250.00",
  "confidence": 0.97
}
```

หากคุณรันโปรแกรมด้วยไฟล์อื่น, ข้อความและระดับความเชื่อมั่นจะเปลี่ยนไปตามนั้น

---

## คำถามที่พบบ่อย & คำตอบ

**Q: ถ้าภาพของฉันตรงอยู่แล้วล่ะ?**  
A: ฟิลเตอร์แก้ไขเอียงจะตรวจจับมุมใกล้ศูนย์และทำงานเป็นไม่มีผล, ดังนั้นคุณสามารถเปิดใช้งานได้อย่างปลอดภัย

**Q: Aspose.OCR รองรับภาษานอกเหนือจากภาษาอังกฤษหรือไม่?**  
A: ใช่—เพียงตั้งค่า `ocrEngine.Settings.Language = OcrLanguage.Spanish;` (หรือภาษาใดที่รองรับ) ก่อนเรียก `Recognize`.

**Q: ฉันจะจัดการกับ PDF หลายหน้าอย่างไร?**  
A: แปลงแต่ละหน้เป็นภาพ (Aspose.PDF สามารถทำได้) แล้วป้อนทีละหน้าไปยังอินสแตนซ์ `OcrEngine` เดียวกัน
