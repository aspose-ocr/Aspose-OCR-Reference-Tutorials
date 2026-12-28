---
category: general
date: 2026-01-09
description: دليل C# OCR لقراءة النص من PNG، تحويل الصورة إلى نص، والتعرف على النص
  الهندي في إيصال باستخدام Aspose OCR.
draft: false
keywords:
- c# ocr tutorial
- read text from png
- convert image to text
- recognize hindi text
- extract text from receipt
language: ar
og_description: دروس OCR بلغة C# تعلمك كيفية قراءة النص من PNG، تحويل الصورة إلى نص،
  والتعرف على النص الهندي في إيصال باستخدام Aspose OCR.
og_title: دورة OCR بلغة C# – استخراج النص الهندي من إيصالات PNG
tags:
- OCR
- C#
- Aspose
- Image Processing
title: دورة OCR بلغة C# – استخراج النص الهندي من إيصالات PNG
url: /ar/net/text-recognition/c-ocr-tutorial-extract-hindi-text-from-png-receipts/
---

# دليل OCR بلغة C# – استخراج النص الهندي من إيصالات PNG

هل تساءلت يومًا كيف **قراءة النص من ملفات PNG** في تطبيق C#؟ ربما لديك مجموعة من إيصالات الهندية وتحتاج إلى سحب المبالغ تلقائيًا. هذا بالضبط ما يتناوله دليل OCR بلغة C#—تحويل الصورة إلى نص قابل للبحث ببضع أسطر من الشيفرة.

في هذا الدليل سنستعرض تثبيت Aspose OCR، تحميل إيصال PNG، التعرف على الأحرف الهندية، وأخيرًا طباعة السلسلة المستخرجة إلى وحدة التحكم. بنهاية القراءة ستكون قادرًا على **تحويل الصورة إلى نص**، **التعرف على النص الهندي**، وحتى **استخراج النص من إيصال** دون مغادرة بيئة التطوير المتكاملة.

> **ملاحظة المتطلبات المسبقة:** تحتاج إلى ترخيص صالح لـ Aspose OCR (أو يمكنك استخدام النسخة التجريبية المجانية) وتثبيت .NET 6+ . إذا كنت جديدًا على NuGet، لا تقلق—سنغطي ذلك أيضًا.

---

## ما ستحتاجه

- **Visual Studio 2022** (أو أي محرر يدعم C#)
- **.NET 6 SDK** (أو أحدث)
- حزمة **Aspose.OCR** من NuGet  
  ```bash
  dotnet add package Aspose.OCR
  ```
- صورة عينة لإيصال، مثل `hindi-receipt.png`، محفوظة في مجلد المشروع.

وجود هذه المتطلبات يعني أنه يمكنك نسخ‑لصق الشيفرة النهائية والضغط على **F5** فورًا.

---

## الخطوة 1: إعداد المشروع واستيراد المساحات الاسمية

أولاً، أنشئ مشروع وحدة تحكم إذا لم يكن لديك واحد بالفعل:

```bash
dotnet new console -n HindiReceiptOcr
cd HindiReceiptOcr
dotnet add package Aspose.OCR
```

الآن افتح `Program.cs`. في الأعلى، استورد مساحات أسماء Aspose OCR حتى يعرف المترجم أين يجد الفئات:

```csharp
using System;
using Aspose.OCR;
using Aspose.OCR.Settings;
```

> **لماذا هذا مهم:** فئة `OcrEngine` موجودة في `Aspose.OCR`، بينما القيم المرتبطة باللغات موجودة في `Aspose.OCR.Settings`. نسيان أي منهما سيسبب خطأً في وقت التجميع.

---

## الخطوة 2: تهيئة محرك OCR واختيار نموذج اللغة

يحتاج محرك OCR إلى معرفة **أي لغة** يبحث عنها. توفر Aspose العديد من حزم اللغات؛ تحديد `OcrLanguage.Hindi` يخبر المحرك بتحميل (إذا كان مفقودًا) واستخدام نموذج اللغة الهندية.

```csharp
// Step 2: Create and configure the OCR engine
var ocrEngine = new OcrEngine
{
    // The library will auto‑download the model the first time it runs.
    Language = OcrLanguage.Hindi
};
```

> **نصيحة محترف:** إذا كنت تخطط لمعالجة إيصالات بعدة لغات، يمكنك تبديل `Language` في وقت التشغيل أو حتى تمكين وضع `MultiLanguage`.

---

## الخطوة 3: إمداد محرك OCR بصورة الإيصال PNG

هنا نـ **قراءة النص من PNG**. قدم المسار الكامل (المسار النسبي إلى الملف التنفيذي يعمل جيدًا). تُعيد الطريقة سلسلة نصية عادية تحتوي على كل ما استطاع المحرك فك شفرةه.

```csharp
// Step 3: Perform OCR on the target image file
string imagePath = @"hindi-receipt.png";   // adjust if your file lives elsewhere
string recognizedText = ocrEngine.RecognizeImage(imagePath);
```

إذا كانت الصورة عالية الدقة والنص واضحًا، ستحصل على نتائج شبه مثالية. بالنسبة للماسحات الضوضائية، فكر في ما قبل المعالجة (مثل الثنائيات) – Aspose تقدم طرق `PreprocessImage` يمكنك استكشافها لاحقًا.

---

## الخطوة 4: عرض أو حفظ النص المستخرج

معظم المطورين يطبعون النتيجة إلى وحدة التحكم أثناء الاختبار. في سيناريو الإنتاج قد تكتب إلى قاعدة بيانات أو ملف CSV.

```csharp
// Step 4: Show the OCR result
Console.WriteLine("=== OCR Output ===");
Console.WriteLine(recognizedText);
```

تشغيل البرنامج مع عينة الإيصال يطبع شيئًا مشابهًا لـ:

```
=== OCR Output ===
दिनांक: 09/01/2026
बिल no: 12345
रक्कम: ₹ 1,250.00
धन्यवाद!
```

هذا هو الجزء المتعلق بـ **تحويل الصورة إلى نص** عمليًا—بدون الحاجة إلى كتابة يدوية.

---

## مثال كامل يعمل (جاهز للنسخ‑اللصق)

فيما يلي البرنامج الكامل المتكامل. الصقه في `Program.cs`، ضع `hindi-receipt.png` بجوار ملف `.exe` المُجمع، واضغط **Ctrl + F5**.

```csharp
// Program.cs
using System;
using Aspose.OCR;
using Aspose.OCR.Settings;

namespace HindiReceiptOcr
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Initialize the OCR engine with Hindi language
            var ocrEngine = new OcrEngine
            {
                Language = OcrLanguage.Hindi
            };

            // 2️⃣ Path to the PNG receipt (adjust if needed)
            string imagePath = @"hindi-receipt.png";

            // 3️⃣ Run OCR – this will download the Hindi model on first run
            string recognizedText = ocrEngine.RecognizeImage(imagePath);

            // 4️⃣ Output the result – you can also write to a file or DB
            Console.WriteLine("=== OCR Output ===");
            Console.WriteLine(recognizedText);
        }
    }
}
```

### النتيجة المتوقعة

عندما تحتوي صورة الإيصال على أحرف هندية واضحة، ستعرض وحدة التحكم السطور المستخرجة مع الحفاظ على فواصل الأسطر. إذا فشل OCR في التعرف على كلمة ما، سترى جزءًا مشوشًا—إشارة لتحسين جودة الصورة أو تعديل ما قبل المعالجة.

---

## الخطوة 5: ما بعد ذلك – استخراج النص من الإيصال برمجيًا

إذا كان هدفك هو **استخراج النص من إيصال** (التاريخ، الإجمالي، رقم الفاتورة)، يمكنك معالجة سلسلة OCR باستخدام تعبيرات نمطية:

```csharp
using System.Text.RegularExpressions;

// Example: pull the amount (₹) from the OCR result
var amountMatch = Regex.Match(recognizedText, @"रक्कम:\s*₹\s*([\d,]+\.\d{2})");
if (amountMatch.Success)
{
    Console.WriteLine($"Detected amount: {amountMatch.Groups[1].Value}");
}
```

هذا المقتطف الصغير يوضح كيفية تحويل مخرجات OCR الخام إلى بيانات منظمة—مثالي لتغذيتها إلى برنامج محاسبة.

---

## الأخطاء الشائعة وكيفية تجنبها

| المشكلة | لماذا يحدث | الحل |
|-------|----------------|-----|
| **إخراج فارغ** | مسار الصورة غير صحيح أو الملف لم يُنسخ إلى مجلد الإخراج. | استخدم `Path.GetFullPath` وتأكد من وجود الملف (`File.Exists`). |
| **حروف غير مفهومة** | PNG منخفض الدقة أو ألوان مضغوطة. | قم بزيادة حجم الصورة، اضبط DPI إلى 300+، أو استخدم `ocrEngine.ImagePreprocessor`. |
| **نموذج اللغة غير محمل** | لا يوجد اتصال بالإنترنت في التشغيل الأول. | حمّل نموذج الهندية مسبقًا عبر بوابة Aspose أو استضفه محليًا. |
| **بطء الأداء** | معالجة العديد من الصفحات في حلقة دون تحرير الموارد. | ضع `OcrEngine` داخل كتلة `using` أو أعد استخدام نسخة واحدة فقط. |

---

## توضيح الصورة

![c# ocr tutorial reading Hindi text from PNG receipt](https://example.com/placeholder-image.png "c# ocr tutorial – read text from png receipt")

*تُظهر اللقطة إيصالًا هنديًا قبل وبعد تحويل OCR.*

---

## ملخص ما تم تغطيته

- إعداد تطبيق وحدة تحكم C# وإضافة حزمة Aspose OCR من NuGet.  
- تهيئة `OcrEngine` بنموذج اللغة **recognize hindi text**.  
- **قراءة النص من PNG** باستخدام `RecognizeImage`.  
- **تحويل الصورة إلى نص** وطباعة النتيجة.  
- عرض نمط بسيط لـ **استخراج النص من إيصال**.

كل ذلك تم تقديمه في ملف واحد قابل للتنفيذ—بالضبط ما يجب أن يقدمه **دليل OCR بلغة C#**.

---

## الخطوات التالية والمواضيع ذات الصلة

1. **المعالجة الدفعية** – تكرار عبر مجلد من صور الإيصالات وتخزين النتائج في CSV.  
2. **ما قبل المعالجة** – استكشف `ocrEngine.ImagePreprocessor` لإزالة الضوضاء، تصحيح الميل، أو تحسين التباين.  
3. **OCR متعدد اللغات** – فعّل `OcrLanguage.Multilingual` للتعامل مع إيصالات تمزج بين الهندية والإنجليزية.  
4. **التكامل** – ادفع البيانات المستخرجة إلى نموذج Entity Framework Core للتخزين المستمر.

إذا أثارتك أي من هذه المواضيع، تفقد دليلنا حول **تحويل الصورة إلى نص في C#** و**استخراج البيانات المهيكلة من نتائج OCR**.

---

### برمجة سعيدة!

لا تتردد في ترك تعليق إذا واجهت أي صعوبات، أو مشاركة كيف قمت بتوسيع هذا **دليل OCR بلغة C#** في مشاريعك. تذكر، OCR هو الخطوة الأولى فقط—البيانات النظيفة هي حيث يحدث السحر الحقيقي. 🚀
