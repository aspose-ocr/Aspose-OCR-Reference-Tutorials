---
category: general
date: 2026-12-07
description: تعلم كيفية استخدام Fixed thread pool java لاستخراج النص من صور PNG باستخدام
  معالجة OCR متوازية، وتحويل الصفحات الممسوحة ضوئياً إلى نص قابل للتحرير، وإيقاف خدمة
  Executor Service بأمان.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: يتيح Fixed thread pool java تنفيذ OCR متوازي لملفات PNG، مما يمكنك
  من استخراج النص بسرعة، وتحويل الصفحات الممسوحة ضوئياً، وإيقاف خدمة Executor Service
  بأمان.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – OCR متوازي لصور PNG
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – OCR متوازي لملفات PNG
url: /ar/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# مجموعة خيوط ثابتة في جافا – OCR متوازي لملفات PNG

إذا كنت بحاجة إلى **تسريع OCR على مجموعة كبيرة من ملفات PNG**، فإن **مجموعة خيوط ثابتة في جافا** توفر لك التزامن الذي تحتاجه مع الحفاظ على استهلاك الموارد بشكل يمكن التنبؤ به. في هذا الدرس ستتعلم كيفية **استخراج النص من صور PNG** بشكل متوازي، **تحويل نص الصفحات الممسوحة** إلى سلاسل نظيفة، وإغلاق **خدمة الـ executor** بشكل صحيح حتى يخرج تطبيقك بسلاسة. سترى لماذا يتوسع هذا النهج على المعالجات متعددة النوى وكيف تجعل Aspose OCR التنفيذ بسيطًا.

## إجابات سريعة
- **ماذا يفعل مجموعة خيوط ثابتة في جافا؟** إنها تنشئ عددًا ثابتًا من خيوط العمل التي تعيد استخدام نفس الخيوط لمهام متعددة، متجنبةً العبء الناتج عن إنشاء وتدمير الخيوط باستمرار.  
- **ما مدى السرعة التي يمكن أن يصبح فيها OCR؟** على جهاز بثمانية نوى، يمكن أن ينخفض وقت معالجة 200 صفحة PNG من ~15 دقيقة (بخيط واحد) إلى أقل من 3 دقائق باستخدام التنفيذ المتوازي.  
- **هل أحتاج إلى ترخيص لـ Aspose OCR؟** النسخة التجريبية تعمل بدون ترخيص، لكن الترخيص التجاري يزيل علامات التقييم المائية ويفعل الدعم الكامل للغات.  
- **ما نسخة جافا المطلوبة؟** Java 17 أو أي JDK حديث؛ الكود يترجم أيضًا على Java 11 مع بعض التعديلات البسيطة في الصياغة.  
- **كيف يمكن إيقاف الخيوط بأمان؟** استدعِ `shutdown()` على الـ executor، ثم `awaitTermination` للسماح للمهام الجارية بالانتهاء قبل خروج JVM.

## ما هي مجموعة خيوط ثابتة في جافا؟
إن **مجموعة خيوط ثابتة في جافا** هي `ExecutorService` في جافا تُنشأ باستخدام `Executors.newFixedThreadPool(int)`. تحافظ على عدد ثابت من الخيوط يساوي الحجم المحدد، وتعيد استخدامها للمهام `Runnable` أو `Callable` المقدمة. يلغي هذا التصميم عقوبة الأداء الناتجة عن إنشاء الخيوط ويوفر استهلاكًا ذاكرةً يمكن التنبؤ به، وهو أمر أساسي عند معالجة مئات الصور بشكل متزامن.

## لماذا نستخدم مجموعة خيوط ثابتة في جافا لـ OCR؟
يمكن لـ Aspose OCR معالجة ما يصل إلى **30 لغة** والتعامل مع **500 صفحة في الدقيقة** على خادم بثمانية نوى نموذجية. من خلال مطابقة حجم المجموعة مع عدد المعالجات المنطقية، تستغل دورات المعالج بالكامل، محققًا تسارعًا شبه خطي دون إغراق النظام. بالمقارنة مع مجموعة خيوط مخزنة (cached)، تمنع المجموعة الثابتة spikes الذاكرة “out‑of‑memory” التي تحدث عندما تنشئ آلاف المهام القصيرة الخيوط الجديدة.

## ما ستحتاجه
ستحتاج إلى بيئة تطوير جافا، مكتبة Aspose OCR، دليل يحتوي على صور PNG لمعالجتها، ومعرفة أساسية بمفاهيم التزامن في جافا. يوفر JDK إطار الـ executor، بينما توفر Aspose OCR محرك OCR؛ معًا يتيحان استخراج النص بشكل متوازي.

- **Java 17** (أو أي JDK حديث) – العينة تستخدم كلمة المفتاح `var`، لكن يمكنك استبدالها بأنواع صريحة للإصدارات الأقدم.  
- **Aspose.OCR for Java** – احصل على ملف JAR من Maven Central أو حمّل نسخة تجريبية من Aspose.  
- مجلد يحتوي على ملفات **PNG** التي تريد معالجتها (إيصالات ممسوحة، صفحات كتب، لقطات شاشة، إلخ).  
- إلمام أساسي بمفاهيم التزامن في جافا (اختياري لكن مفيد).

هذا كل ما تحتاجه—لا خدمات خارجية، ولا حاويات Docker، ولا مكتبات إضافية.

## الخطوة 1: إضافة تبعية aspose ocr والترخيص (اختياري)
أولاً، تأكد من أن ملف JAR الخاص بـ Aspose OCR موجود في مسار الفئات الخاص بك. إذا كنت تستخدم Maven، أضف:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

إذا لم يكن لديك ترخيص، تعمل المكتبة في وضع التقييم؛ الكود يعمل بنفس الطريقة. لتحميل ترخيص (مُوصى به للإنتاج)، ضع `Aspose.OCR.lic` في مجلد الموارد الخاص بك واستخدم:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **نصيحة احترافية:** احتفظ بملف الترخيص خارج نظام التحكم في الإصدارات لتجنب كشفه عن طريق الخطأ.

## الخطوة 2: إنشاء مثيل `OcrEngine` آمن للخيوط
`OcrEngine` هو الفئة الأساسية في Aspose OCR. إنها **آمنة للخيوط** عندما يتم مشاركة مثيل واحد عبر المهام، لأن نماذج اللغة الأساسية تُحمَّل مرة واحدة وتُعاد استخدامها.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

إعادة استخدام محرك واحد يوفر الذاكرة—فكر فيه كخبير ثقيل الوزن يبقى في المهمة بدلاً من توظيف خبير جديد لكل صفحة.

## الخطوة 3: إعداد مجموعة خيوط ثابتة في جافا
`Executors.newFixedThreadPool(int)` ينشئ مجموعة خيوط بعدد ثابت من الخيوط.
الآن نقوم بإنشاء المجموعة التي ستنفذ وظائف OCR بشكل متوازي. نقوم بضبط حجمها ليتطابق مع عدد المعالجات المنطقية بحيث يحصل كل نواة على عمل دون زيادة التحميل.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

توفر المجموعة الثابتة استخدام موارد حتمي، وهو أمر حاسم عند معالجة دفعات كبيرة من الصور.

## الخطوة 4: سرد ملفات PNG التي تريد معالجتها (استخراج النص من PNG)
اجمع مسارات الملفات التي تنوي تطبيق OCR عليها. في الإنتاج قد تقوم بمسح دليل أو استعلام قاعدة بيانات؛ هنا نعرض ببساطة بعض الأمثلة.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **ملاحظة:** الامتداد `.png` مطلوب للكشف التلقائي عن الصيغة، لكن ملفات JPEG أو TIFF تعمل بنفس الكفاءة مع Aspose OCR.

## الخطوة 5: تقديم مهام OCR – معالجة OCR متوازية
`Callable` هو واجهة وظيفية مشابهة لـ `Runnable` لكنها يمكن أن تُعيد نتيجة وتُطلق استثناءات مُفحوصة.
كل صورة تتحول إلى `Callable<String>` تُعيد النص المُعترف به. لأن مثيل `OcrEngine` مشترك، نحتاج فقط لتمرير مسار الملف إلى المهمة.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

تغليف العمل في `Future` يتيح لنا إطلاق جميع الوظائف فورًا ثم جمع النتائج لاحقًا بالترتيب الأصلي—مناسب تمامًا لـ **تحويل نص الصفحات الممسوحة** إلى مستند واحد.

## الخطوة 6: استرجاع النتائج وعرضها (تحويل نص الصفحات الممسوحة)
`Future` يمثل نتيجة حساب غير متزامن.
الآن ننتظر كل `Future` لتنتهي ونطبع ناتج OCR. استدعاء `get()` يحجب فقط المهمة المحددة، وليس كل المجموعة.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

مخرجات وحدة التحكم النموذجية تبدو كالتالي:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

إذا كنت تفضّل كتابة النتائج إلى ملفات، استبدل `System.out.println` بـ `Files.writeString`.

## الخطوة 7: إغلاق خدمة الـ executor بشكل نظيف
عند إكمال جميع المهام، يجب عليك **إغلاق خدمة الـ executor**؛ وإلا ستبقى الخيوط غير الـ daemon نشطة وتبقي JVM قيد التشغيل وقد تسبب تسربات الذاكرة.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

نمط `awaitTermination` يمنح المجموعة فرصة لإنهاء العمل الجاري قبل فرض الإغلاق—وهو أفضل ممارسة لأي تطبيق جافا طويل التشغيل.

## المشكلات الشائعة واستكشاف الأخطاء
- **أخطاء نفاد الذاكرة** – تأكد من استخدام مجموعة ثابتة بحجم يطابق عدد الأنوية؛ مجموعة مخزنة (cached) يمكن أن تنشئ آلاف الخيوط عند معالجة العديد من الملفات.  
- **الترخيص غير موجود** – تحقق من أن `Aspose.OCR.lic` موجود في مسار الفئات وأن المسار الذي تمرره إلى `License.load` يطابق الموقع.  
- **اكتشاف لغة غير صحيح** – اضبط `engine.getLanguage()` صراحةً إذا فشل اكتشاف اللغة الافتراضي للوثائق غير الإنجليزية.  
- **الملف غير موجود** – استخدم مسارات مطلقة أو تحقق من أن دليل العمل لعملية جافا يشير إلى المجلد الذي يحتوي على ملفات PNG.

## الأسئلة المتكررة
**س: هل يمكنني استخدام هذا النهج مع صيغ صور أخرى؟**  
ج: نعم. Aspose OCR يكتشف تلقائيًا ملفات JPEG و TIFF و BMP و GIF؛ فقط غيّر امتداد الملف في القائمة الخاصة بك.

**س: كم عدد الخيوط التي يجب تخصيصها على جهاز بأربع نوى؟**  
ج: قاعدة جيدة هي مطابقة حجم المجموعة مع عدد المعالجات المنطقية—لذا `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` ينشئ أربع خيوط.

**س: هل يدعم Aspose OCR لغات غير الإنجليزية؟**  
ج: بالتأكيد. المكتبة تدعم أكثر من 30 لغة، بما في ذلك الصينية والعربية والروسية، كل منها يمتلك نموذج OCR خاص به.

**س: ماذا يحدث إذا ألقى أحد مهام OCR استثناءً؟**  
ج: يتم تغليف الاستثناء داخل الـ `Future`. عند استدعاء `future.get()`، سيعيد رمي `ExecutionException`. عالجه باستخدام كتلة try‑catch لتسجيل الملف المسبب للمشكلة ومواصلة المعالجة.

**س: هل من الآمن إعادة استخدام نفس `OcrEngine` عبر الخيوط؟**  
ج: نعم، تم تصميم المحرك ليكون آمنًا للخيوط عندما تتجنب تعديل تكوينه بعد الاستخدام الأول. أنشئ المحرك مرة واحدة قبل تقديم المهام.

## الخلاصة
من خلال دمج **مجموعة خيوط ثابتة في جافا** مع `OcrEngine` الآمن للخيوط في Aspose OCR، يمكنك تقليل الوقت المطلوب لاستخراج النص من مجموعات PNG الكبيرة بشكل كبير. النمط يتوسع مع عدد نوى المعالج، يحافظ على استهلاك الذاكرة بشكل يمكن التنبؤ به، ويضمن إغلاقًا نظيفًا لخدمة الـ executor. لا تتردد في تعديل الكود لكتابة النتائج إلى ملفات، أو دمجه مع قاعدة بيانات، أو ربط النص المستخرج مع خطوط معالجة اللغة الطبيعية (NLP) اللاحقة.

---
**آخر تحديث:** 2026-12-07  
**تم الاختبار مع:** Aspose.OCR 23.9 for Java  
**المؤلف:** Aspose

## دروس ذات صلة
- [إنشاء مجموعة خيوط ثابتة لمعالجة OCR المتوازية في جافا](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [OCR للصور دفعةً في جافا استخراج النص من ملفات PNG بسرعة](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [تحويل الصور إلى نص في جافا دليل معالجة OCR دفعةً](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}