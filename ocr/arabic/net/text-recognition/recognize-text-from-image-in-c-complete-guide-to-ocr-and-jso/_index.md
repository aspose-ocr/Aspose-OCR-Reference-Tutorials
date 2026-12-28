---
category: general
date: 2026-01-10
description: تعلم كيفية التعرف على النص من الصورة، استخراج إحداثيات النص، وتحويل الإيصال
  إلى JSON باستخدام Aspose OCR في C#. دليل خطوة بخطوة.
draft: false
keywords:
- recognize text from image
- how to extract text
- extract text coordinates
- convert receipt to json
language: ar
og_description: التعرف على النص من الصورة في C# باستخدام Aspose OCR. يوضح هذا الدليل
  كيفية استخراج النص، الحصول على الإحداثيات، وتحويل الإيصال إلى JSON.
og_title: التعرف على النص من الصورة – دليل OCR كامل بلغة C#
tags:
- OCR
- C#
- Aspose
title: التعرف على النص من صورة في C# – دليل كامل لتقنية OCR و JSON
url: /ar/net/text-recognition/recognize-text-from-image-in-c-complete-guide-to-ocr-and-jso/
---

# التعرف على النص من الصورة – دليل OCR كامل بلغة C#

هل احتجت يومًا إلى التعرف على النص من صورة لكن لم تكن متأكدًا أي مكتبة تختار؟ لست وحدك. في العديد من التطبيقات الواقعية—متتبعات النفقات، ماسحات الفواتير، أو أرشفة المستندات—استخراج النص بشكل موثوق هو العائق الأول.

في هذا الدليل سنستعرض **كيفية استخراج النص**، استخراج الصناديق المحيطة به، وأخيرًا **تحويل الفاتورة إلى JSON** باستخدام Aspose.OCR لـ .NET. في النهاية ستحصل على مشروع C# مستقل يأخذ صورة لفاتورة ويولد ملف JSON منظم يحتوي على درجات الثقة والإحداثيات.

## ما ستحتاجه

- **.NET 6.0 SDK** (أو أي نسخة أحدث). الإطارات الأقدم تعمل أيضًا، لكن .NET 6 هو الخيار المثالي للمكتبات الحديثة.
- **Visual Studio 2022** أو VS Code مع امتداد C#.
- حزمة NuGet **Aspose.OCR for .NET** (`Aspose.OCR` و `Aspose.OCR.Output`). يمكنك تثبيتها عبر وحدة تحكم مدير الحزم:

```powershell
Install-Package Aspose.OCR
Install-Package Aspose.OCR.Output
```

- صورة عينة لفاتورة (مثلاً `receipt.jpg`) موجودة في مجلد ستشير إليه لاحقًا.

هذا كل شيء—لا حاجة ل SDK إضافية، ولا ثنائيات أصلية، فقط شفرة مُدارة صافية.

## الخطوة 1: إنشاء مشروع وحدة تحكم جديد

أولًا، أنشئ تطبيق وحدة تحكم. إنها أسرع طريقة لاختبار OCR دون الحاجة إلى واجهة مستخدم.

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

> **نصيحة احترافية:** حافظ على تنظيم مجلد المشروع؛ أنشئ مجلدًا فرعيًا باسم `Resources` وضع فيه `receipt.jpg`. هذا يجعل التعامل مع المسارات سهلًا.

## الخطوة 2: تحميل صورة الفاتورة

الآن سنقوم فعليًا **بالتعرف على النص من الصورة**. الخطوة الأولى هي توجيه محرك OCR إلى الملف.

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

لماذا نغلف عملية التحميل بفحص بسيط للوجود؟ لأنك في بيئة الإنتاج غالبًا ما تتعامل مع ملفات يرفعها المستخدم قد تكون مفقودة أو تالفة. اكتشاف المشكلة مبكرًا يحفظك من استثناءات غامضة لاحقًا.

## الخطوة 3: تنفيذ OCR – **التعرف على النص من الصورة**

مع وجود الصورة في الذاكرة، نطلب من Aspose **التعرف على النص من الصورة**. هذه العملية متزامنة وتعيد مجموعة نتائج غنية.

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

خلف الكواليس، يستخدم Aspose شبكة عصبية تم تدريبها على ملايين الأحرف. يقوم المحرك بملء `ocrEngine.Text`، `ocrEngine.RecognitionResult`، ومجموعة من كائنات `OcrRegion` التي تحتوي على الإحداثيات. هذا بالضبط ما نحتاجه للخطوة التالية.

## الخطوة 4: **كيفية استخراج النص** – الحصول على السلسلة الخام

إذا كنت تهتم فقط بالنص العادي (ربما للبحث السريع)، يمكنك سحبه مباشرةً من المحرك:

```csharp
string plainText = ocrEngine.Text;
Console.WriteLine("\n--- Extracted Text ---");
Console.WriteLine(plainText);
```

ستلاحظ فواصل أسطر حيث اكتشف OCR حدود الفقرات. في العديد من سيناريوهات مسح الفواتير، تكون السلسلة الخام كافية لاستخراج الإجماليات، التواريخ، أو أسماء البائعين باستخدام تعبيرات regex بسيطة.

## الخطوة 5: **استخراج إحداثيات النص** – الصناديق المحيطة لكل كلمة

غالبًا ما تحتاج إلى معرفة *أين* على الصورة يقع جزء معين من النص—مثلاً لتسليط الضوء على المبلغ الإجمالي في واجهة المستخدم. يوفر لنا Aspose ذلك عبر كائنات `OcrRegion`.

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

لاحظ أننا نكرر **استخراج إحداثيات النص** لكل مقطع تم التعرف عليه. الإحداثيات نسبية للصورة الأصلية، لذا يمكنك وضعها فوقها في لوحة رسومات أو عنصر HTML `<canvas>`.

## الخطوة 6: **تحويل الفاتورة إلى JSON** – حفظ النتائج التفصيلية

الآن يأتي الجزء الذي يجمع كل شيء معًا: نريد هيكلًا قابلاً للقراءة آليًا يتضمن النص، درجات الثقة، والصناديق المحيطة. يأتي Aspose مع `JsonSaveOptions` التي تجعل هذا سهلًا.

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

الملف الناتج يبدو كالتالي (مقتطع للاختصار):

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

الآن لديك قطعة **تحويل الفاتورة إلى JSON** يمكن تمريرها إلى الخدمات اللاحقة—مثل واجهات برمجة تطبيقات تقارير النفقات، خطوط التحليل، أو حتى واجهة بسيطة ترسم مستطيلات حول كل كلمة.

## مثال عملي كامل

بجمع كل الأجزاء معًا، إليك ملف `Program.cs` الكامل الذي يمكنك نسخه ولصقه في مشروعك:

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

شغّل البرنامج (`dotnet run`) وتابع مخرجات وحدة التحكم. افتح `Resources/receipt.json` للتحقق من البنية.

## أسئلة شائعة وحالات خاصة

- **ماذا لو كانت الصورة غير واضحة؟**  
  يعمل Aspose OCR بأفضل شكل مع 300 dpi أو أعلى. إذا حصلت على درجات ثقة منخفضة، فكر في تطبيق مرشح تحسين الحدة قبل تمرير الصورة إلى المحرك.

- **هل يمكنني التعرف على لغات متعددة؟**  
  نعم. اضبط `ocrEngine.Language = Language.English | Language.Spanish;` قبل استدعاء `Recognize()`.

- **كيف أقصر الإخراج على الأرقام فقط (مثل الإجماليات)؟**  
  بعد الحصول على النص العادي، نفّذ تعبير regex مثل `\d+\.\d{2}` على `ocrEngine.Text`. بما أننا نملك الإحداثيات، يمكنك ربط السلسلة المطابقة بمنطقتها لتسليط الضوء بصريًا.

- **هل يمكن تخصيص صيغة JSON؟**  
  تُظهر فئة `JsonSaveOptions` مجموعة من العلامات القابلة للتعديل. إذا كنت بحاجة إلى مخطط مخصص تمامًا، يمكنك التجول عبر `ocrEngine.RecognitionResult.Regions` وتسلسل الكائنات بنفسك باستخدام `System.Text.Json`.

## الخلاصة

لقد أوضحنا للتو كيفية **التعرف على النص من الصورة** في C# باستخدام Aspose.OCR، **كيفية استخراج النص**، استخراج **إحداثيات النص**، وأخيرًا **تحويل الفاتورة إلى JSON**. جميع الخطوات موجودة في تطبيق وحدة تحكم واحد سهل التشغيل، مما يجعله مثاليًا للنماذج الأولية أو ككتلة بناء في أنظمة أكبر.

ما الخطوات التالية؟ جرّب تمرير JSON إلى واجهة أمامية ترسم الصناديق المحيطة، أو ربط الناتج بخدمة تقارير النفقات. يمكنك أيضًا تجربة صيغ صور مختلفة (PNG، TIFF) أو معالجة مجموعة من الفواتير دفعة واحدة.

هل لديك أسئلة إضافية حول OCR أو Aspose أو معالجة JSON؟ اترك تعليقًا أدناه، وتمنياتنا لك بالبرمجة السعيدة! 

![مثال صورة فاتورة للتعرف على النص من الصورة](receipt.jpg "مثال صورة الفاتورة")
