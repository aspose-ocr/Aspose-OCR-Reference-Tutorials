---
category: general
date: 2026-12-29
description: تعلم كيفية التعرف على النص من الصورة في C# باستخدام Aspose.OCR. يغطي
  الدليل استخراج النص من ملفات JPG، تحويل الصورة إلى نص، تنزيل بيانات اللغة وتعيين
  لغة OCR.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: ar
lastmod: 2026-12-29
og_description: التعرف على النص من الصورة في C# باستخدام Aspose.OCR. اتبع هذا الدليل
  خطوة بخطوة لاستخراج النص من ملف jpg، تحويل الصورة إلى نص، تنزيل بيانات اللغة وتعيين
  لغة OCR.
og_image_alt: Console window showing recognized text output from an image
og_title: التعرف على النص من الصورة في C# – دليل Aspose.OCR الكامل
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  headline: How to recognize text from image in C# with Aspose.OCR
  type: TechArticle
- description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  name: How to recognize text from image in C# with Aspose.OCR
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 SDK or later
      | Provides the runtime for the console app. | | Visual Studio 2022 (or any C#
      IDE) | Allows you to compile and run the sample. | | Aspose.OCR for .NET NuGet
      package | Supplies the `OcrEngine` class used to **recognize text fro'
  - name: Why each line matters
    text: '* **Create an OCR engine instance** – `OcrEngine` encapsulates all OCR
      functionality; you need one per recognition task. * **Set OCR language** – Selecting
      the proper language improves accuracy. Aspose.OCR supports over 70 languages;
      the example uses Russian. * **Automatic language data download** –'
  - name: Recognizing other languages
    text: 'Replace the language assignment with any other `OcrLanguage` enum value:'
  - name: Auto‑detecting language
    text: Aspose.OCR can auto‑detect the script if you set `OcrLanguage.Auto`. The
      engine will try to **download language data** for each detected language.
  - name: Processing PNG, BMP, or TIFF files
    text: The same code works for PNG, BMP, TIFF, or even PDF pages (when converted
      to images first). Just change the file extension in `FromFile`.
  - name: Downscaling large images
    text: 'For very high‑resolution pictures you may want to downscale to improve
      speed:'
  - name: Error handling
    text: 'Wrap the recognition call in a try‑catch block to handle network failures
      during **download language data**:'
  - name: Next steps
    text: '* Loop over a folder of images to **extract text from jpg** in bulk. *
      Combine OCR output with Azure Cognitive Search to make scanned documents searchable.
      * Experiment with **set OCR language** to `OcrLanguage.Auto` for multilingual
      documents.'
  type: HowTo
tags:
- Aspose.OCR
- C#
- OCR
title: كيفية التعرف على النص من صورة في C# باستخدام Aspose.OCR
url: /ar/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية التعرف على النص من صورة في C# باستخدام Aspose.OCR

إذا كنت بحاجة إلى **التعرف على النص من صورة في C#**، فإن هذا الدليل يوضح حلاً جاهزًا للتنفيذ. باستخدام Aspose.OCR يمكنك استخراج النص من ملفات jpg، تحويل الصورة إلى نص، تنزيل بيانات اللغة تلقائيًا، وتعيين لغة OCR ببضع أسطر من الشيفرة فقط.

ستنتهي من الدليل ببرنامج كونسول كامل يطبع الأحرف التي تم التعرف عليها إلى الطرفية. لا أدوات خارجية، لا حزم لغات يدوية—Aspose.OCR يتولى كل شيء نيابةً عنك.

## ما ستبنيه

* تطبيق كونسول C# يقوم بتحميل صورة JPEG.  
* التطبيق ينشئ محرك OCR، يختار اللغة المطلوبة، ويجري عملية التعرف.  
* السلسلة التي تم التعرف عليها تُكتب إلى الكونسول، لتوضيح سير عمل موثوق **استخراج النص من jpg**.

### المتطلبات المسبقة

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK أو أحدث | يوفر بيئة التشغيل لتطبيق الكونسول. |
| Visual Studio 2022 (أو أي بيئة تطوير C#) | يسمح لك بتجميع وتشغيل العينة. |
| حزمة Aspose.OCR لـ .NET عبر NuGet | توفر الفئة `OcrEngine` المستخدمة لـ **التعرف على النص من صورة**. |
| صورة JPEG تحتوي على نص واضح (إنجليزي، روسي، إلخ) | تُستخدم لـ **استخراج النص من jpg** و **تحويل الصورة إلى نص**. |

> **نصيحة احترافية:** في المرة الأولى التي تشغل فيها البرنامج، سيقوم Aspose.OCR **بتنزيل بيانات اللغة** تلقائيًا، لذا لا تحتاج إلى تضمين حزم اللغة مع تطبيقك.

## الخطوة 1: تثبيت حزمة Aspose.OCR عبر NuGet

افتح الطرفية في مجلد المشروع الخاص بك وشغّل:

```bash
dotnet add package Aspose.OCR
```

## الخطوة 2: إنشاء مشروع كونسول جديد (إذا لم يكن لديك واحد)

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

## الخطوة 3: كتابة كود OCR

استبدل ملف `Program.cs` المُولد بالمثال الكامل التالي. كل سطر مُعلق لتفهم **سبب** ضرورة كل خطوة.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // 1️⃣ Create an OCR engine instance.
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Set the language you want to recognize.
        // The required language data will be downloaded automatically on first use.
        ocrEngine.Language = OcrLanguage.Russian;   // use OcrLanguage.English, OcrLanguage.Spanish, etc.

        // 3️⃣ Load the image that contains the text.
        // ImageStream.FromFile works with JPEG, PNG, BMP, and many other formats.
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // 4️⃣ Run the OCR operation.
        // Recognize() returns the plain string that the engine detected.
        string recognizedText = ocrEngine.Recognize();

        // 5️⃣ Output the result to the console.
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

### لماذا كل سطر مهم

* **إنشاء مثيل لمحرك OCR** – `OcrEngine` يضم جميع وظائف OCR؛ تحتاج إلى واحد لكل مهمة تعرّف.  
* **تعيين لغة OCR** – اختيار اللغة المناسبة يحسن الدقة. Aspose.OCR يدعم أكثر من 70 لغة؛ المثال يستخدم اللغة الروسية.  
* **تنزيل بيانات اللغة تلقائيًا** – إذا لم تكن بيانات اللغة موجودة محليًا، يتواصل المحرك مع مستودع سحابة Aspose، ينزل البيانات، ويخزنها مؤقتًا للتشغيلات المستقبلية.  
* **تحميل الصورة** – `ImageStream.FromFile` يقرأ الملف من القرص. يمكنك استبدال المسار بأي صورة JPEG تحتاج إلى **استخراج النص من jpg**.  
* **التعرف** – هذه الاستدعاءة الواحدة تقوم بالعمل الشاق، تحول المحتوى البصري إلى سلسلة نصية، أي **تحويل الصورة إلى نص**.  
* **طباعة النتيجة** – رؤية المخرجات تؤكد نجاح عملية OCR.  

## الخطوة 4: تشغيل البرنامج

من مجلد المشروع نفّذ:

```bash
dotnet run
```

في التنفيذ الأول ستظهر شريط تقدم قصير أثناء جلب بيانات اللغة الروسية. بعد اكتمال التنزيل، يطبع الكونسول شيئًا مثل:

```
Recognized text:
Пример текста на изображении
```

إذا كان المخرجات مشوشة، تحقق من أن الصورة تحتوي فعليًا على أحرف واضحة وأن مسار الملف صحيح.

## الخطوة 5: الاختلافات الشائعة وحالات الحافة

### التعرف على لغات أخرى

استبدل تعيين اللغة بأي قيمة أخرى من تعداد `OcrLanguage`:

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### الكشف التلقائي عن اللغة

يمكن لـ Aspose.OCR الكشف التلقائي عن النص إذا قمت بتعيين `OcrLanguage.Auto`. سيحاول المحرك **تنزيل بيانات اللغة** لكل لغة مكتشفة.

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### معالجة ملفات PNG أو BMP أو TIFF

نفس الكود يعمل مع PNG أو BMP أو TIFF أو حتى صفحات PDF (عند تحويلها إلى صور أولاً). فقط غيّر امتداد الملف في `FromFile`.

### تصغير حجم الصور الكبيرة

للصور ذات الدقة العالية جدًا قد ترغب في تصغير الحجم لتحسين السرعة:

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### معالجة الأخطاء

غلف استدعاء التعرف داخل كتلة try‑catch لمعالجة فشل الشبكة أثناء **تنزيل بيانات اللغة**:

```csharp
try
{
    string recognizedText = ocrEngine.Recognize();
    Console.WriteLine(recognizedText);
}
catch (Exception ex)
{
    Console.Error.WriteLine($"OCR failed: {ex.Message}");
}
```

## الخطوة 6: ملف المصدر الكامل للنسخ واللصق

فيما يلي ملف `Program.cs` الكامل والمستقل. انسخه إلى مشروع الكونسول الخاص بك، استبدل مسار الصورة، وستكون جاهزًا لـ **التعرف على النص من صورة** فورًا.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // Create OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Set language (download language data automatically if needed)
        ocrEngine.Language = OcrLanguage.Russian; // change to English, Spanish, etc. as required

        // Load JPEG image (you can also use PNG, BMP, etc.)
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // Perform OCR
        string recognizedText = ocrEngine.Recognize();

        // Display result
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

## الخلاصة

أنت الآن تعرف كيف **تتعرف على النص من صورة في C#** باستخدام Aspose.OCR. يغطي الدليل كل خطوة — من تثبيت حزمة NuGet، **تعيين لغة OCR**، تنزيل **بيانات اللغة** تلقائيًا، إلى **استخراج النص من jpg** و **تحويل الصورة إلى نص**. مع هذه الأساسيات يمكنك توسيع الحل لمعالجة دفعات، دمجه في واجهات برمجة الويب، أو دمجه مع خدمات AI أخرى.

### الخطوات التالية

* تكرار عبر مجلد من الصور لـ **استخراج النص من jpg** بشكل جماعي.  
* دمج مخرجات OCR مع Azure Cognitive Search لجعل المستندات الممسوحة قابلة للبحث.  
* تجربة **تعيين لغة OCR** إلى `OcrLanguage.Auto` للوثائق متعددة اللغات.  

برمجة سعيدة، واستمتع بتحويل الصور إلى نص قابل للبحث!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية تنزيل لغة OCR واستخراج النص من صورة](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [التعرف على النص من صورة في C# باستخدام Aspose OCR – دليل كامل](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [التعرف على النص العربي من صورة – دليل C# كامل باستخدام Aspose OCR](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}