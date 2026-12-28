---
category: general
date: 2025-12-29
description: استخراج النص الروسي باستخدام Aspose OCR في C#. تعلم كيفية تعيين مسار
  الموارد، تحميل صورة OCR وقراءة جواز السفر الروسي بسرعة.
draft: false
keywords:
- extract russian text
- set resource path
- read russian passport
- load image ocr
- extract text image
language: ar
og_description: استخراج النص الروسي باستخدام Aspose OCR في C#. اتبع هذا الدليل خطوة
  بخطوة لتعيين مسار الموارد، تحميل صورة OCR وقراءة جواز السفر الروسي بكفاءة.
og_title: استخراج النص الروسي وتعيين مسار الموارد في C# – دليل Aspose OCR
tags:
- Aspose OCR
- C#
- Image Processing
title: استخراج النص الروسي وتعيين مسار الموارد في C# – دليل Aspose OCR
url: /ar/net/ocr-configuration/extract-russian-text-set-resource-path-in-c-aspose-ocr-guide/
---

# استخراج النص الروسي وتعيين مسار الموارد في C# – دليل Aspose OCR

هل احتجت يوماً إلى **استخراج النص الروسي** من جواز سفر ممسوح ضوئياً لكنك لم تعرف من أين تبدأ؟ في هذا الدرس سنرشدك خلال العملية بالكامل — كيفية استخراج النص الروسي باستخدام Aspose OCR، كيفية تعيين مسار الموارد، وكيفية تحميل الصورة بشكل صحيح لتتمكن من قراءة بيانات جواز السفر الروسي بسرعة.

سترى مثالاً كاملاً قابلاً للتنفيذ، وتتعرف على سبب أهمية كل سطر، وتكتسب بعض النصائح العملية التي تحميك من المشكلات الشائعة. لا روابط غامضة “انظر الوثائق” — مجرد حل مستقل يمكنك نسخه ولصقه وتشغيله اليوم.

## ما الذي ستحتاجه قبل أن نبدأ

- **.NET 6.0** (أو أي نسخة حديثة من .NET؛ الـ API ثابت عبر 5.x‑7.x)
- حزمة NuGet **Aspose.OCR for .NET** (`Install-Package Aspose.OCR`)
- مجلد على القرص يحتوي على نموذج اللغة الروسية المرفق مع Aspose OCR (عادةً `Resources\Russian` بعد فك ضغط الحزمة)
- صورة لجواز سفر روسي (مثال: `russian_passport.jpg`) موجودة في ذلك المجلد

هذا كل ما تحتاجه. لا خدمات إضافية، لا مفاتيح سحابية، مجرد إعداد محلي.

## استخراج النص الروسي – نظرة عامة خطوة بخطوة

فيما يلي خارطة سريعة لما سنحققه:

1. **تعيين مسار الموارد** حتى يتمكن المحرك من العثور على نموذج اللغة الروسية.  
2. **إنشاء كائن OcrEngine** وتحديد أنه يعمل مع اللغة الروسية.  
3. **تحميل صورة جواز السفر** باستخدام `Image.Load` من Aspose.  
4. **تشغيل التعرف الضوئي** والتقاط النتيجة.  
5. **طباعة النص المستخرج** إلى وحدة التحكم (أو استخدامه كما تشاء).

كل خطوة مفصلة في قسمها الخاص، مع كود، شروحات، وصندوق “نصيحة احترافية”.

---

## تعيين مسار الموارد لنموذج اللغة الروسية

تُرسل Aspose OCR ملفات بيانات اللغة منفصلة عن الـ DLL الأساسي. إذا لم تُشير إلى المجلد الصحيح، ستحصل على استثناء مثل *“Unable to find language resources”*. استدعاء `ResourceManager.SetLocalResourcePath` يحل هذه المشكلة.

```csharp
using Aspose.OCR;
using Aspose.OCR.Models;
using Aspose.OCR.Resources;

// 👉 Replace this with the absolute path on your machine
string resourceFolder = @"C:\AsposeOCR\Resources";

// Step 1: Tell Aspose where to find the language models
ResourceManager.SetLocalResourcePath(resourceFolder);
```

**لماذا هذا مهم:**  
تعيين مسار الموارد مرة واحدة في البداية يُخزن ملفات اللغة في الذاكرة طوال عمر العملية، لذا لن تدفع تكلفة I/O في كل مرة تستدعي فيها التعرف.

**نصيحة احترافية:** احتفظ بالمسار في ملف إعدادات (`appsettings.json`) إذا كنت تخطط لنقل التطبيق بين بيئات مختلفة. بهذه الطريقة تتجنب الترميز الصلب للمسارات.

---

## إنشاء محرك OCR وتحديد اللغة الروسية

الآن بعد أن علم المحرك أين يبحث، نقوم بإنشاء `OcrEngine` ونضبط خاصية `Language` إلى `Language.Russian`. هذا يخبر المُعرّف أي مجموعة أحرف واستخدامات إحصائية يجب أن يعتمدها.

```csharp
// Step 2: Initialize the OCR engine for Russian
OcrEngine ocrEngine = new OcrEngine
{
    Language = Language.Russian
};
```

**لماذا هذا مهم:**  
تدعم Aspose OCR أكثر من 30 لغة، لكن عليك اختيار واحدة صراحة. اختيار لغة خاطئة قد يقلل الدقة بشكل كبير لأن المحرك سيستخدم قاموسًا ومنطق تقسيم مختلف.

---

## تحميل صورة OCR – قراءة صورة جواز سفر روسي

مع جاهزية المحرك، الخطوة التالية هي تحميل صورة جواز السفر. `Image.Load` من Aspose يدعم معظم صيغ الصور النقطية (JPEG, PNG, BMP, TIFF).

```csharp
// Step 3: Load the passport image you want to process
string imagePath = Path.Combine(resourceFolder, "russian_passport.jpg");
Image sourceImage = Image.Load(imagePath);
```

**حالة شائعة:** إذا كانت صورتك ملف TIFF متعدد الصفحات، ستحتاج إلى اختيار الإطار الصحيح (`sourceImage.GetFrame(0)`). بالنسبة لمعظم جوازات السفر صورة JPEG واحدة تكفي.

---

## قراءة جواز السفر الروسي واستخراج النص من الصورة

الآن الجزء الأساسي: تشغيل `Recognize` والتقاط النص. تُعيد الطريقة كائن `OcrResult` يحتوي على السلسلة النصية، درجات الثقة، ومعلومات تخطيطية اختيارية.

```csharp
// Step 4: Perform OCR on the loaded image
OcrResult ocrResult = ocrEngine.Recognize(sourceImage);
```

**لماذا قد تحتاج إلى المزيد:**  
إذا كنت تحتاج إلى إطارات حدودية لكل كلمة (مفيدة للتظليل)، استدعِ `ocrEngine.Recognize(sourceImage, true)` وتفحص `ocrResult.Regions`.

---

## إخراج النص المستخرج – التحقق من النتيجة

أخيراً، اطبع السلسلة التي تم التعرف عليها إلى وحدة التحكم. في تطبيق واقعي قد تقوم بتخزينها في قاعدة بيانات أو تمريرها إلى روتين تحقق.

```csharp
// Step 5: Print the recognized Russian text
Console.WriteLine("=== Extracted Russian Text ===");
Console.WriteLine(ocrResult.Text);
```

عند تشغيل البرنامج، يجب أن ترى شيئاً مشابهًا لـ:

```
=== Extracted Russian Text ===
ПАСПОРТ РОССИЙСКОЙ ФЕДЕРАЦИИ
Серия 45 12 № 1234567
Дата выдачи: 12.03.2015
...
```

إذا كان الإخراج مشوشًا، تحقق من أن الصورة عالية الدقة (≥300 dpi) وأنك أشرت فعلاً إلى مجلد نموذج اللغة الروسية.

---

## مثال كامل جاهز للتنفيذ

فيما يلي البرنامج بالكامل مجمعًا في ملف `Program.cs` واحد. انسخه، عدل مسار `resourceFolder`، ثم اضغط **F5**.

```csharp
// Program.cs
using System;
using System.IO;
using Aspose.OCR;
using Aspose.OCR.Models;
using Aspose.OCR.Resources;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // 1️⃣ Set the path to the language resources folder
        // -------------------------------------------------
        string resourceFolder = @"C:\AsposeOCR\Resources";
        ResourceManager.SetLocalResourcePath(resourceFolder);

        // -------------------------------------------------
        // 2️⃣ Create an OCR engine for Russian language
        // -------------------------------------------------
        OcrEngine ocrEngine = new OcrEngine
        {
            Language = Language.Russian
        };

        // -------------------------------------------------
        // 3️⃣ Load the passport image you want to process
        // -------------------------------------------------
        string imagePath = Path.Combine(resourceFolder, "russian_passport.jpg");
        Image sourceImage = Image.Load(imagePath);

        // -------------------------------------------------
        // 4️⃣ Run the OCR recognizer
        // -------------------------------------------------
        OcrResult ocrResult = ocrEngine.Recognize(sourceImage);

        // -------------------------------------------------
        // 5️⃣ Show the extracted text
        // -------------------------------------------------
        Console.WriteLine("=== Extracted Russian Text ===");
        Console.WriteLine(ocrResult.Text);
    }
}
```

**الإخراج المتوقع في وحدة التحكم** (مقتطع للوضوح):

```
=== Extracted Russian Text ===
ПАСПОРТ РОССИЙСКОЙ ФЕДЕРАЦИИ
Серия 45 12 № 1234567
Дата рождения: 01.01.1990
...
```

شغّل البرنامج عدة مرات باستخدام مسحات جوازات مختلفة لترى كيف يتعامل المحرك مع ظروف إضاءة متباينة. ستتعلم سريعًا أي جودة صورة تعطي أفضل نتائج **استخراج النص الروسي**.

---

## قائمة التحقق من استكشاف الأخطاء – المشكلات الشائعة

| العرض | السبب المحتمل | الحل |
|---------|--------------|-----|
| `Unable to find language resources` | مسار `resourceFolder` غير صحيح | تأكد أن المجلد يحتوي على ملفات `Russian\*.dat` |
| إخراج فارغ | دقة الصورة منخفضة (<300 dpi) | استخدم مسح بدقة أعلى أو قم بزيادة الحجم باستخدام `Image.Resize` |
| نص سيريلي مشوه (علامات استفهام) | ترميز وحدة التحكم ليس UTF‑8 | أضف `Console.OutputEncoding = System.Text.Encoding.UTF8;` في البداية |
| درجات ثقة منخفضة | الصورة بها انعكاس أو ضبابية | عالج مسبقًا باستخدام `Image.AdjustContrast` أو نظّف المسح |

---

## الخطوات التالية – ما بعد الاستخراج الأساسي

الآن بعد أن أصبحت قادرًا على **استخراج النص الروسي** وتعرفت على **تعيين مسار الموارد**، فكر في هذه التوسعات:

- **معالجة دفعات** – حلقة تمر عبر مجلد من صور جوازات السفر، وتخزن كل نتيجة في CSV.  
- **التحقق من البيانات** – استخدم تعبيرات نمطية لاستخراج أرقام الجواز، التواريخ، والأسماء من النص الخام.  
- **نهج هجين** – دمج Aspose OCR مع نموذج شبكة عصبية للمناطق الصعبة القراءة.  
- **التعريب** – غيّر `Language` إلى `Language.English` أو `Language.Ukrainian` وأعد استخدام نفس القاعدة البرمجية.

كل فكرة من هذه تعتمد على الخطوات الأساسية التي غطيناها: تعيين مسار الموارد، تحميل الصورة، واستدعاء `Recognize`.

---

## الخاتمة

في هذا الدليل أظهرنا لك كيفية **استخراج النص الروسي** من صورة جواز سفر باستخدام Aspose OCR، خطوة بخطوة — من **تعيين مسار الموارد** إلى **تحميل صورة OCR** وأخيرًا **قراءة جواز السفر الروسي**. الكود الكامل القابل للنسخ واللصق يتيح لك البدء في دقائق، ونصائح استكشاف الأخطاء تحافظ عليك من العقبات الشائعة.

لا تتردد في تعديل المثال، تجربة جودة صور مختلفة، أو دمج النتيجة في نظام أكبر للتحقق من الهوية. إذا واجهت أي مشكلة، راجع قائمة التحقق أو اترك تعليقًا أدناه — happy coding!
