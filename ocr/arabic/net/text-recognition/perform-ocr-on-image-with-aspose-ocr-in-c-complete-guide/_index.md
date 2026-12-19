---
category: general
date: 2026-12-18
description: أجرِ التعرف الضوئي على الأحرف (OCR) على الصورة باستخدام Aspose.OCR في
  C#. تعلّم كيفية استخراج النص من الصورة، تحويل الصورة إلى نص، والتعرف على النص من
  ملفات PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: ar
lastmod: 2026-12-18
og_description: أجرِ التعرف الضوئي على الأحرف (OCR) على الصورة باستخدام Aspose.OCR
  في C#. يوضح لك هذا الدرس كيفية استخراج النص من الصورة، تحويل الصورة إلى نص، وقراءة
  النص من ملفات PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: تنفيذ التعرف الضوئي على الحروف (OCR) على صورة باستخدام Aspose.OCR – دليل
  خطوة بخطوة بلغة C#
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: تنفيذ التعرف الضوئي على الحروف (OCR) على صورة باستخدام Aspose.OCR في C# – دليل
  كامل
url: /ar/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إجراء التعرف الضوئي على الأحرف (OCR) على الصورة باستخدام Aspose.OCR في C# – دليل كامل

إذا كنت بحاجة إلى **perform OCR on image** ملفات في مشروع .NET، فإن هذا الدليل يزوّدك بحل جاهز للتنفيذ. باستخدام Aspose.OCR يمكنك **extract text from image**، **convert image to text**، و **recognize text from PNG** ببضع أسطر من كود C#.

سترى مثالًا كاملاً من البداية إلى النهاية يقوم بتحميل وحدة لغة سيريليكية، يمرّر صورة PNG إلى المحرك، ويطبع السلسلة المعترف بها إلى وحدة التحكم. لا خدمات خارجية، لا إعدادات مخفية—فقط الكود الذي يمكنك نسخه، لصقه، وتشغيله.

بنهاية هذا الشرح ستكون قادرًا على **read text from image** ملفات بأي تنسيق مدعوم ودمج النتيجة في تطبيقاتك الخاصة.

---

## ما ستحتاجه

| المتطلب | السبب |
|-------------|--------|
| .NET 6.0 أو أحدث | Aspose.OCR تستهدف .NET Standard 2.0+، لذا .NET 6+ يوفر أفضل تجربة تشغيل |
| Visual Studio 2022 (أو أي بيئة تطوير C#) | لتجميع وتصحيح العينة |
| حزمة Aspose.OCR NuGet | توفر الفئة `OcrEngine` ودعم اللغات |
| عينة PNG تحتوي على نص (مثال: `sample_cyrillic.png`) | يوضح **recognize text from PNG** و **read text from image** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## الخطوة 1 – إنشاء وتكوين محرك OCR

الخطوة الأولى هي إنشاء مثيل لمحرك OCR. هذا الكائن يمتلك جميع الإعدادات اللازمة للتعرف، مثل اختيار اللغة ومعالجة الصورة.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Pro tip:** إذا كنت تخطط لمعالجة العديد من الصور في حلقة، احتفظ بنفس مثيل `OcrEngine` وقم بتغيير خاصية `Image` فقط بين الاستدعاءات. هذا يتجنب عبء إعادة تحميل بيانات اللغة بشكل متكرر.

---

## الخطوة 2 – اختيار وحدة اللغة

Aspose.OCR يدعم أكثر من 60 لغة. للحصول على نتائج دقيقة يجب إخبار المحرك بأي لغة (لغات) يتوقعها. API الحديثة تستخدم الخاصية `Language` بدلاً من طريقة `LoadModule` المنفصلة.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

إذا كانت الصورة تحتوي على عدة لغات، عيّن اللغة التي تغطي معظم الأحرف؛ Aspose.OCR يمكنه التعامل مع النصوص المختلطة تلقائيًا.

---

## الخطوة 3 – تحميل صورة المصدر

محرك OCR يعمل مع الفئة `Image` التي توفرها Aspose.OCR. يمكنك تحميل JPEG، BMP، PNG، TIFF، والعديد من الصيغ الأخرى. هنا نقوم بتحميل ملف PNG موجود في مجلد `Resources` الخاص بالمشروع.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Common error:** نسيان المسار النسبي الصحيح يؤدي إلى `FileNotFoundException`. استخدام `Path.Combine` كما هو موضح يمنع هذه المشكلة.

---

## الخطوة 4 – تشغيل عملية التعرف

استدعاء `Recognize()` يبدأ خط أنابيب OCR. يُعيد `true` عندما يتم اكتشاف النص بنجاح.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

إذا كان `success` يساوي `false`، يمكنك استرجاع معلومات التشخيص من كائن `OcrResult`.

---

## الخطوة 5 – إخراج السلسلة المعترف بها

عند نجاح التعرف، خاصية `Text` في النتيجة تحتوي على الأحرف المستخرجة. هذا يحقق متطلب **convert image to text**.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### النتيجة المتوقعة في وحدة التحكم

```
Recognized text:
Привет мир!
```

المخرجات الفعلية تعتمد على محتوى `sample_cyrillic.png`. إذا كانت الصورة تحتوي على نص إنجليزي، ستكون النتيجة السلسلة الإنجليزية المقابلة.

---

## اختياري: معالجة دفعة من الصور

إذا كنت بحاجة إلى **extract text from image** ملفات في مجلد، قم بلف المنطق داخل حلقة. يتم إعادة استخدام نفس مثيل `OcrEngine` لكل ملف.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

هذا النمط يحافظ على انخفاض استهلاك الذاكرة ويظهر كيفية **read text from image** دفعات بكفاءة.

---

## نصائح للحصول على دقة أعلى

| النصيحة | الشرح |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` يحسن التباين قبل التعرف. |
| **Adjust the OCR configuration** | قم بتعيين `ocrEngine.Config.Deskew` أو `ocrEngine.Config.NoiseRemoval` عند التعامل مع مسحات مائلة. |
| **Use a high‑resolution source** | الصور ذات الدقة ≥ 300 dpi تنتج نتائج أكثر موثوقية. |
| **Validate the output** | قم بمعالجة `result.Text` لاحقًا باستخدام regex أو مكتبات التدقيق الإملائي لالتقاط عيوب OCR. |

---

## الأسئلة المتكررة

**س: هل يمكنني التعرف على النص من ملفات JPEG أو BMP؟**  
ج: نعم. طريقة `Image.Load` تكتشف الصيغة تلقائيًا، لذا يعمل نفس الكود مع JPEG، BMP، TIFF، و GIF.

**س: ماذا لو كانت صورتي تحتوي على أحرف سيريليكية وإنجليزية معًا؟**  
ج: عيّن اللغة إلى سكريبت يغطي كلاهما، مثل `Language.Cyrillic`. Aspose.OCR يمكنه التعامل مع النصوص المختلطة دون استدعاءات إضافية.

**س: هل هناك طريقة للحصول على درجة الثقة لكل كلمة؟**  
ج: بدءًا من Aspose.OCR 23.3، يوفر كائن `OcrResult` مجموعة `Words` حيث يحتوي كل `Word` على خاصية `Confidence`. استبدل إخراج `result.Text` البسيط بحلقة تقرأ تلك القيم إذا كنت تحتاج إلى تقييم دقيق.

---

## الخلاصة

أصبح لديك الآن مثال كامل وجاهز للإنتاج يتيح **perform OCR on image** ملفات باستخدام Aspose.OCR في C#. استعرض الدليل إنشاء المحرك، اختيار اللغة المناسبة، تحميل صورة PNG، وطباعة السلسلة المستخرجة—مُغطيًا كل خطوة لازمة لـ **extract text from image**، **convert image to text**، و **recognize text from PNG**.

From here you can:

* استكشاف وحدات اللغة الإضافية (`Language.Spanish`, `Language.Arabic`, إلخ)  
* تخزين نتيجة OCR في قاعدة بيانات أو فهرس بحث  
* 

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة كود كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إجراء OCR في C# – استخراج النص من الصورة باستخدام Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [كيفية إجراء OCR في C# – تحويل الصورة إلى نص باستخدام Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [إجراء OCR على الصور باستخدام Aspose.OCR لـ .NET – تحويل الصورة إلى نص](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}