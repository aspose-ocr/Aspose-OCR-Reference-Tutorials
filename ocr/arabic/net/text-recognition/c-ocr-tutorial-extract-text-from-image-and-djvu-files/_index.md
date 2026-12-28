---
category: general
date: 2026-01-09
description: دورة تعليمية في C# للـ OCR تُظهر كيفية استخراج النص من ملفات الصور وتحويل
  ملفات DJVU إلى نص باستخدام Aspose.OCR. تعلم استخراج النص خطوة بخطوة في دقائق.
draft: false
keywords:
- c# OCR tutorial
- extract text from image
- how to extract text
- convert djvu to text
- extract text from djvu
language: ar
og_description: دروس C# OCR تُظهر بسرعة كيفية استخراج النص من ملفات الصور وتحويل DJVU
  إلى نص باستخدام Aspose.OCR. اتبع الدليل للحصول على حل عملي.
og_title: دليل c# OCR – استخراج النص من الصورة و DJVU
tags:
- OCR
- C#
- Aspose
title: 'دليل C# للتعرف الضوئي على الأحرف: استخراج النص من الصور وملفات DJVU'
url: /ar/net/text-recognition/c-ocr-tutorial-extract-text-from-image-and-djvu-files/
---

# دليل OCR بلغة C# – استخراج النص من الصور وملفات DJVU

هل تساءلت يومًا كيف تستخرج النص من ملفات الصور دون أن تشعر بالإحباط؟ في هذا **c# OCR tutorial** سنستعرض مثالًا كاملًا وجاهزًا للتنفيذ ي استخراج النص من صورة عادية *و* مستند DJVU.  

إذا كنت تبحث أيضًا عن طريقة سريعة لـ **convert DJVU to text**، فأنت في المكان الصحيح—بدون محولات إضافية، فقط كود C# نقي.

## ما ستتعلمه

- كيفية إعداد مكتبة Aspose.OCR في مشروع .NET.  
- الكود الدقيق الذي تحتاجه لـ **extract text from image** الملفات.  
- طريقة مختصرة لـ **extracting text from DJVU** الملفات (نعم، نفس المحرك يقوم بذلك).  
- المشكلات الشائعة (الملفات الكبيرة، الخطوط المفقودة، الترخيص) وكيفية تجنبها.  

كل ما تحتاجه هو .NET SDK حديث واتصال بالإنترنت للحصول على حزمة NuGet. لا حاجة لخبرة سابقة في OCR.

## المتطلبات المسبقة

| المتطلب | لماذا يهم |
|-------------|----------------|
| .NET 6.0 أو أحدث | Aspose.OCR تستهدف .NET Standard 2.0، لذا .NET 6+ يمنحك أفضل أداء. |
| Visual Studio 2022 (or VS Code) | بيئات التطوير المتكاملة تجعل إدارة الحزم سهلة، لكن أي محرر يعمل. |
| حزمة NuGet **Aspose.OCR** | هذا هو المحرك الذي يقوم بالعمل الشاق فعليًا. |
| صورة نموذجية (`sample.png`) وملف DJVU (`sample.djvu`) | سنستخدمهما لعرض كلا سيناريوهى الاستخراج. |

يمكنك تثبيت الحزمة باستخدام الأمر التالي:

```bash
dotnet add package Aspose.OCR
```

> **نصيحة احترافية:** إذا كنت على خادم CI، أضف `--no-restore` إلى خطوة البناء واستعد مرة واحدة في البداية لتسريع العملية.

## الخطوة 1: تهيئة محرك OCR – قلب دليل c# OCR

أول شيء نفعله هو إنشاء نسخة من `OcrEngine`. فكر فيه كتشغيل الماسح الضوئي في برنامجك.

```csharp
using Aspose.OCR;

var ocrEngine = new OcrEngine();
```

لماذا ننشئ محركًا جديدًا في كل مرة؟ لأن المحرك يحتفظ بالإعدادات (اللغة، وضع الكشف، إلخ). ببدء تشغيل جديد تتجنب تسرب الإعدادات القديمة بين التشغيلات.

## الخطوة 2: تحميل وتعرف على صورة – كيفية استخراج النص من الصورة

الآن سنقوم بتمرير صورة نقطية عادية (PNG، JPEG، BMP…) إلى المحرك. طريقة `RecognizeImage` تُعيد السلسلة المكتشفة.

```csharp
// Path to your image file
string imagePath = @"C:\OCR\sample.png";

// Perform OCR
string imageText = ocrEngine.RecognizeImage(imagePath);

// Show the result
Console.WriteLine("=== Text extracted from image ===");
Console.WriteLine(imageText);
```

* **وجود الملف** – إذا كان المسار غير صحيح، تُطلق الطريقة استثناء `FileNotFoundException`. غلفها بـ `try/catch` إذا كنت تتوقع مسارات مقدمة من المستخدم.  
* **جودة الصورة** – يعمل OCR بأفضل شكل على 300 dpi أو أعلى. قد تُنتج المسحات منخفضة الدقة مخرجات مشوشة.  
* **دعم اللغة** – بشكل افتراضي، تفترض Aspose.OCR اللغة الإنجليزية. لتغيير ذلك، اضبط `ocrEngine.Language = Language.Spanish;` قبل `RecognizeImage`.

## الخطوة 3: التعرف على النص من مستند DJVU – تحويل DJVU إلى نص

DJVU هو تنسيق حاوية يمكنه احتواء عدة صفحات. يمكن لـ Aspose.OCR التعامل معه مباشرة؛ كل ما عليك هو الإشارة إلى الملف.

```csharp
// Path to your DJVU file
string djvuPath = @"C:\OCR\sample.djvu";

// Perform OCR on the DJVU file
string djvuText = ocrEngine.RecognizeImage(djvuPath);

// Output the result
Console.WriteLine("\n=== Text extracted from DJVU ===");
Console.WriteLine(djvuText);
```

في الخلفية، يستخرج المحرك كل صفحة كصورة ويشغل نفس خط أنابيب التعرف. لهذا لا تحتاج إلى خطوة منفصلة “convert DJVU to text”—محرك OCR يقوم بذلك لك.

### معالجة ملفات DJVU متعددة الصفحات

إذا كان DJVU يحتوي على عدة صفحات، فإن `RecognizeImage` يدمجها بترتيبها. إذا كنت تحتاج كل صفحة على حدة، يمكنك استخدام النسخة التي تُعيد `List<string>`:

```csharp
var pagesText = ocrEngine.RecognizeImage(djvuPath, true); // true = return per‑page list
for (int i = 0; i < pagesText.Count; i++)
{
    Console.WriteLine($"\n--- Page {i + 1} ---");
    Console.WriteLine(pagesText[i]);
}
```

## الخطوة 4: ضبط المحرك بدقة للحصول على دقة أفضل – لماذا هذا مهم

النتائج الافتراضية مقبولة، لكن يمكنك تحسينها بتعديل بعض الإعدادات:

```csharp
ocrEngine.Language = Language.English;      // set detection language
ocrEngine.Dpi = 300;                        // enforce 300 DPI processing
ocrEngine.IsDetectOrientation = true;      // auto‑rotate tilted pages
ocrEngine.IsDetectSkew = true;              // correct slanted text
```

هذه العلامات مفيدة خصوصًا عندما **how to extract text** من ملفات PDF الممسوحة التي تم حفظها أولاً كـ DJVU. تشغيل كشف الاتجاه يوفر عليك تدوير الصور يدويًا.

## الخطوة 5: التعامل مع الترخيص وأخطاء وقت التشغيل

تأتي Aspose.OCR بإصدار تجريبي مجاني يضع علامة “Demo” على المخرجات بعد بضع صفحات. لإزالة العلامة المائية، أضف ملف الترخيص الخاص بك:

```csharp
// Assuming you have a license.xml in the project root
var license = new Aspose.OCR.License();
license.SetLicense("license.xml");
```

إذا نسيت هذه الخطوة، سيظل المحرك يعمل، لكن النتيجة ستحتوي على كلمة “Demo”. كذلك، احذر من `OutOfMemoryException` عند معالجة ملفات DJVU الضخمة—فكر في معالجة كل صفحة على حدة كما هو موضح سابقًا.

## مثال كامل قابل للتنفيذ

فيما يلي برنامج وحدة تحكم مستقل يجمع كل شيء معًا. انسخه، عدل مسارات الملفات، واضغط **Run**.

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

**الناتج المتوقع** (بافتراض أن الملفات تحتوي على العبارة “Hello World”):

```
=== Text extracted from image ===
Hello World

=== Text extracted from DJVU ===
Hello World
```

إذا كان المصدر يحتوي على عدة أسطر، فستظهر تمامًا كما في المستند الأصلي.

## أسئلة شائعة ومعالجة الحالات الخاصة

* **ماذا لو كانت الصورة بالأبيض والأسود؟**  
  OCR يعمل جيدًا، لكن يمكنك تحسين التباين باستخدام `ocrEngine.ImagePreprocessOptions = ImagePreprocessOptions.Contrast;`.

* **هل يمكن استخراج الأرقام فقط؟**  
  نعم—اضبط `ocrEngine.CharWhitelist = "0123456789";` قبل استدعاء `RecognizeImage`.

* **هل هناك حد لحجم الملف؟**  
  المحرك يقرأ الملف بالكامل إلى الذاكرة. للملفات الأكبر من ~100 MB، عالجها صفحة بصفحة (انظر نسخة القائمة في الخطوة 3).

* **كيف يختلف هذا عن Tesseract؟**  
  Aspose.OCR هي مكتبة تجارية تدعم DJVU مدمجًا ولا تحتاج إلى تبعيات أصلية، بينما يتطلب Tesseract ملفات ثنائية أصلية وأدوات تحويل DJVU منفصلة.

## الخلاصة

لقد أكملت للتو **c# OCR tutorial** الذي يوضح كيفية **extract text from image** الملفات وتحويل DJVU إلى نص بسلاسة باستخدام Aspose.OCR. يغطي المثال كل شيء من تثبيت الحزمة إلى الترخيص، من استخراج صورة صفحة واحدة إلى معالجة DJVU متعددة الصفحات، وحتى نصائح لتحسين الدقة.

بعد ذلك، قد تستكشف **how to extract text** من ملفات PDF، دمج خطوة OCR في واجهة برمجة تطبيقات ويب، أو تجربة حزم اللغات للمستندات متعددة اللغات. السماء هي الحد—فقط تذكر النقاط الأساسية: اضبط المحرك، وزّده بملف، واقرأ السلسلة المستخرجة.

هل لديك المزيد من الأسئلة؟ اترك تعليقًا، جرّب الكود على مستنداتك الخاصة، وتمنياتنا لك ببرمجة سعيدة! 

![لقطة شاشة من دليل c# OCR تُظهر مخرجات وحدة التحكم](/images/csharp-ocr-tutorial.png "دليل c# OCR – مثال مخرجات وحدة التحكم")
