---
category: general
date: 2026-12-03
description: تشغيل معالج ما بعد التدقيق الإملائي باستخدام Aspose OCR – دليل خطوة بخطوة
  يغطي أيضًا إعداد Aspose AI، تنزيل النموذج ومعالجة النتائج.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: ar
lastmod: 2026-12-03
og_description: تشغيل معالج ما بعد التدقيق الإملائي فورًا. تعلّم كيفية تكوين Aspose
  AI، وإرفاق معالج تدقيق إملائي، واسترجاع النص المصحح من OCR باستخدام C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: تشغيل معالج ما بعد التدقيق الإملائي باستخدام Aspose OCR – دليل كامل بلغة
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  headline: How to run spellcheck postprocessor using Aspose OCR and AI
  type: TechArticle
- description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  name: How to run spellcheck postprocessor using Aspose OCR and AI
  steps:
  - name: The first console line should read `CORRECTED RESULT`.
    text: The first console line should read `CORRECTED RESULT`.
  - name: The second line must contain the spell‑checked text.
    text: The second line must contain the spell‑checked text.
  - name: If the model folder is empty, the console will display download progress
      (thanks to the logger).
    text: If the model folder is empty, the console will display download progress
      (thanks to the logger).
  type: HowTo
tags:
- OCR
- AI
- spellcheck
- Aspose
- C#
title: كيفية تشغيل معالج ما بعد التدقيق الإملائي باستخدام Aspose OCR والذكاء الاصطناعي
url: /ar/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تشغيل معالج ما بعد التدقيق الإملائي باستخدام Aspose OCR و AI

إذا كنت بحاجة إلى **run spellcheck postprocessor** على مخرجات OCR، يوضح لك هذا الدليل حلاً كاملاً وجاهزًا للتنفيذ. سواءً كنت تقوم بتنظيف الفواتير الممسوحة ضوئيًا، أو معالجة النماذج، أو تحسين النص المستخرج من الصور، فإن الخطوات أدناه تسمح لك بربط معالج التدقيق الإملائي المدعوم بالذكاء الاصطناعي من Aspose بأي كائن `OcrResult`.

سترى كيفية تكوين نموذج الذكاء الاصطناعي، وتمكين التحميلات التلقائية، واسترجاع النص المصحح دون مغادرة بيئة C#. يغطي الدليل أيضًا التسجيل الاختياري، وتنظيف الموارد، والمشكلات الشائعة.

## المتطلبات المسبقة

* .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.7+)
* ترخيص Aspose OCR صالح (أو ترخيص تقييم مؤقت)
* حزم NuGet `Aspose.OCR` و `Aspose.OCR.AI`
* إلمام أساسي بـ C# async/await (ليس مطلوبًا لهذا المثال المتزامن، لكنه مفيد للأحمال الأكبر)

> **نصيحة احترافية:** احتفظ بمجلد النموذج على تخزين SSD سريع؛ ملفات نموذج الذكاء الاصطناعي قد تكون بضع مئات من الميجابايت.

## ما يغطيه الدليل

* إعداد مسجل اختياري لإخراج التشخيص  
* تكوين `AsposeAIModelConfig` لتنزيل النموذج الأخير للتدقيق الإملائي تلقائيًا  
* تهيئة `AsposeAI` وربط `SpellCheckAIProcessor`  
* تشغيل خطوة **run spellcheck postprocessor** على `OcrResult` موجود مسبقًا  
* استخراج وعرض النص المصحح  
* التخلص بشكل صحيح من محرك الذكاء الاصطناعي لتحرير الموارد الأصلية  

ستنتهي بتطبيق وحدة تحكم قابل للتنفيذ يطبع النص المصحح من OCR إلى وحدة التحكم.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="مخطط يوضح كيفية تشغيل معالج ما بعد التدقيق الإملائي على نتائج OCR باستخدام Aspose OCR"}

## الخطوة 1: تثبيت حزم NuGet المطلوبة

افتح مجلد المشروع في الطرفية ونفّذ:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

هذه الحزم تجلب محرك OCR الأساسي، وامتداد الذكاء الاصطناعي، وتجريدات التسجيل المطلوبة لمعالج **spell check processor**.

## الخطوة 2: إنشاء مسجل اختياري

التسجيل مفيد أثناء ضبط مسارات النموذج أو استكشاف أخطاء تنزيل الشبكة. إذا كنت تفضّل تشغيل صامت، اضبط المسجل على `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

المسجل يطبق `ILogger`؛ يكتب Aspose AI رسائل معلوماتية مثل “Downloading model …” فقط عندما يكون هناك مسجل.

## الخطوة 3: تكوين نموذج الذكاء الاصطناعي

نموذج التدقيق الإملائي موجود في مجلد تحدده. ضبط `AllowAutoDownload` على `true` يخبر SDK بجلب النموذج تلقائيًا إذا كان مفقودًا.

```csharp
using Aspose.OCR.AI;

AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
{
    // Automatically download the model when it is not found locally
    AllowAutoDownload = true,

    // Folder where the model files are stored (must be writable)
    DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
};
```

> **لماذا هذا مهم:** بدون `DirectoryModelPath` صالح، لا يستطيع محرك الذكاء الاصطناعي تحديد موقع ملفات النموذج، وستطرح `RunPostprocessor` استثناءً. التحميل التلقائي يحفظك من نسخ أرشيفات النموذج الكبيرة يدويًا.

## الخطوة 4: تهيئة AsposeAI وربط معالج التدقيق الإملائي

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` يربط المعالج بالمحرك ويضمن تطبيق تكوين النموذج فقط على هذا المعالج. يمكنك ربط معالجات ما بعد متعددة (مثل اكتشاف اللغة) عن طريق استدعاء `SetPostProcessor` مرة أخرى مع نسخة مختلفة.

## الخطوة 5: الحصول على `OcrResult` من محرك OCR الأساسي

خطوة **run spellcheck postprocessor** تتوقع `OcrResult` ناتج عن `OcrEngine`. أدناه مثال بسيط يقرأ ملف صورة ويجري OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **حالة حافة:** إذا كانت الصورة غير واضحة أو تحتوي على أحرف غير لاتينية، قد يُرجع محرك OCR نصًا منخفض الثقة. يعمل معالج التدقيق الإملائي بأفضل شكل على نص لاتيني عالي الثقة؛ وإلا، فكر في معالجة مسبقة للصورة (تصحيح الميل، تحويل إلى ثنائي) قبل OCR.

## الخطوة 6: تشغيل معالج ما بعد التدقيق الإملائي

الآن تستدعي العملية الأساسية التي يبنى حولها الدليل – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

الطريقة تعدل الحالة الداخلية لـ `spellChecker`. لا تحتاج إلى قيمة إرجاع لأن المعالج يخزن ناتجه داخليًا.

## الخطوة 7: استرجاع وعرض النص المصحح

بعد انتهاء المعالج، يمكنك قراءة النص المصحح من مجموعة نتائج المعالج.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**الناتج المتوقع** (مثال لصورة بسيطة تحتوي على “Ths is a test”):

```
CORRECTED RESULT
This is a test
```

نموذج الذكاء الاصطناعي يصلح تلقائيًا الأخطاء الشائعة في الإملاء، وأخطاء الترقيم، ومشكلات التجزئة.

## الخطوة 8: تنظيف الموارد

`AsposeAI` يخصص ذاكرة أصلية للنموذج. التخلص منه يحرر تلك الموارد فورًا، وهو أمر أساسي في الخدمات طويلة التشغيل.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

إذا نسيت استدعاء `Dispose`، قد تلاحظ زيادة في استهلاك الذاكرة في مراقب العمليات.

## مثال كامل قابل للتنفيذ

انسخ الشيفرة التالية إلى مشروع وحدة تحكم جديد (`dotnet new console`) وشغّله. عدّل `imagePath` و `DirectoryModelPath` حسب الحاجة.

```csharp
using System;
using System.IO;
using System.Drawing;               // Requires System.Drawing.Common on .NET Core
using Aspose.OCR;
using Aspose.OCR.AI;
using Aspose.OCR.Logging;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // Step 1: Optional logger
        // -------------------------------------------------
        ILogger logger = new ConsoleLogger();   // set to null to silence output

        // -------------------------------------------------
        // Step 2: Model configuration
        // -------------------------------------------------
        AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
        {
            AllowAutoDownload = true,
            DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
        };

        // -------------------------------------------------
        // Step 3: Initialise AI engine and spell‑check processor
        // -------------------------------------------------
        AsposeAI ai = new AsposeAI(logger);
        SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();
        ai.SetPostProcessor(spellChecker, modelConfig);

        // -------------------------------------------------
        // Step 4: Perform OCR on an image
        // -------------------------------------------------
        string imagePath = "sample-image.png";   // replace with your image file
        using var ocrEngine = new OcrEngine();
        ocrEngine.Image = Image.FromFile(imagePath);
        OcrResult ocrResult = ocrEngine.Recognize();

        // -------------------------------------------------
        // Step 5: Run spell‑check post‑processor
        // -------------------------------------------------
        ai.RunPostprocessor(ocrResult);

        // -------------------------------------------------
        // Step 6: Retrieve corrected text
        // -------------------------------------------------
        string corrected = spellChecker.GetResult()[0].RecognitionText;
        Console.WriteLine("CORRECTED RESULT");
        Console.WriteLine(corrected);

        // -------------------------------------------------
        // Step 7: Dispose of AI engine
        // -------------------------------------------------
        ai.Dispose();
    }
}
```

### ما يجب التحقق منه

1. يجب أن تكون السطر الأول في وحدة التحكم هو `CORRECTED RESULT`.  
2. يجب أن يحتوي السطر الثاني على النص المدقق إملائيًا.  
3. إذا كان مجلد النموذج فارغًا، ستظهر وحدة التحكم تقدم التحميل (بفضل المسجل).  

إذا صادفت استثناءً مثل `ModelNotFoundException`، فتأكد من أن `DirectoryModelPath` يشير إلى موقع قابل للكتابة وأن اتصال الإنترنت يسمح للـ SDK بالوصول إلى CDN الخاص بـ Aspose.

## الأسئلة الشائعة وحلول المشكلات

| السؤال | الجواب |
|----------|--------|
| **هل أحتاج إلى اتصال بالإنترنت؟** | فقط في التشغيل الأول عندما يتم تنزيل النموذج تلقائيًا. التشغيلات اللاحقة تستخدم الملفات المخزنة مؤقتًا. |
| **هل يمكنني تشغيل المعالج على صفحات متعددة؟** | نعم. بعد `RunPostprocessor`، يمكن الوصول إلى النص المصحح لكل صفحة عبر `spellChecker.GetResult()[i]`. |
| **هل معالج التدقيق الإملائي آمن من حيث الخيوط؟** | كائن `AsposeAI` غير آمن من حيث الخيوط. أنشئ نسخة منفصلة لكل خيط أو احمِ الاستدعاءات باستخدام قفل. |
| **ماذا لو أردت تعطيل التحميل التلقائي؟** | اضبط `AllowAutoDownload = false` وضع ملفات النموذج يدويًا في `DirectoryModelPath`. |
| **كيف أغير لغة نموذج التدقيق الإملائي؟** | استخدم حزمة نموذج مختلفة (مثال: `en‑spell‑check.bin` للإنجليزية، `fr‑spell‑check.bin` للفرنسية |

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شاملة للكود مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إنشاء معالج تدقيق إملائي باستخدام Aspose OCR AI – دليل كامل](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [كيفية تشغيل OCR باستخدام Aspose – دليل كامل لإضافة معالج ما بعد المعالجة](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [كيفية تشغيل OCR باستخدام Aspose AI – دليل خطوة بخطوة](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}