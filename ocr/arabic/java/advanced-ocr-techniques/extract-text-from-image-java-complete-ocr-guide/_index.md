---
category: general
date: 2026-12-13
description: استخراج النص من صورة Java باستخدام Aspose OCR. يوضح هذا الدليل كيفية
  تحميل الصورة لـ OCR ويقودك عبر دليل OCR للـ Java.
draft: false
keywords:
- extract text from image
- load image for ocr
- java ocr tutorial
- aspose ocr java
- multilingual ocr java
lastmod: 2026-12-13
og_description: استخراج النص باستخدام Aspose OCR في Java. اتبع هذا الدليل المختصر
  لتحميل image، اختيار اللغة الصحيحة، تشغيل محرك OCR والحصول على نص موثوق—كل ذلك في
  أقل من 30 سطرًا من code.
og_image_alt: 'Developer guide: extract text from image using Aspose OCR in Java'
og_title: استخراج النص من الصورة – دليل OCR للـ Java مع Aspose
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Extract text from image java with Aspose OCR. This guide shows how
    to load image for OCR and walk you through a java ocr tutorial.
  headline: Extract Text from Image Java – Complete OCR Guide
  type: TechArticle
- questions:
  - answer: Aspose OCR for Java.
    question: What library handles OCR in Java?
  - answer: About 30 lines total, including setup.
    question: How many lines of code are needed?
  - answer: Java 8+ (Java 17 recommended).
    question: Which Java version is required?
  - answer: Yes – over 60 languages, including Malayalam and Hindi.
    question: Can I process non‑Latin scripts?
  - answer: No, the API is pure Java.
    question: Do I need native dependencies?
  type: FAQPage
tags:
- OCR
- Java
- Aspose
- image processing
- text extraction
title: استخراج النص من صورة Java – دليل OCR كامل
url: /ar/java/advanced-ocr-techniques/extract-text-from-image-java-complete-ocr-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# استخراج النص من الصورة Java – دليل OCR كامل

هل احتجت يومًا إلى **استخراج النص من الصورة** لكن لم تكن متأكدًا أي مكتبة تختار؟ لست وحدك—العديد من المطورين يواجهون ذلك عندما يحاولون قراءة المالايالام أو الهندية أو أي نص غير لاتيني من صورة. الخبر السار؟ مع Aspose OCR يمكنك القيام بذلك في بضع أسطر، وسيوضح لك هذا الدليل بالضبط كيف.

في هذا **دليل java ocr** سنقوم بتحميل صورة للـ OCR، تحديد اللغة، تشغيل التعرف، وطباعة النتائج. في النهاية ستحصل على برنامج قابل للتنفيذ يستخراج النص من أي صورة تشير إليها، سواء كانت فاتورة ممسوحة أو ملاحظة مكتوبة يدويًا.

## إجابات سريعة
- **ما المكتبة التي تتعامل مع OCR في Java؟** Aspose OCR for Java.  
- **كم عدد أسطر الكود المطلوبة؟** حوالي 30 سطرًا إجمالًا، بما في ذلك الإعداد.  
- **ما نسخة Java المطلوبة؟** Java 8+ (يوصى بـ Java 17).  
- **هل يمكنني معالجة النصوص غير اللاتينية؟** نعم – أكثر من 60 لغة، بما في ذلك المالايالام والهندية.  
- **هل أحتاج إلى تبعيات أصلية؟** لا، الـ API خالصة Java.

## ما هو استخراج النص من الصورة؟
تشير العبارة “استخراج النص من الصورة” إلى تقنية التعرف الضوئي على الأحرف (OCR)، وهي تقنية تحول النص المرئي في الصور إلى سلاسل قابلة للتحرير والبحث. يعمل OCR بتحليل أنماط البكسل، ومطابقتها مع نماذج الأحرف المدربة، وإخراج الأحرف المعترف بها كنص عادي يمكن تخزينه أو البحث فيه أو معالجته لاحقًا بواسطة التطبيقات.

## لماذا تستخدم Aspose OCR for Java؟
يدعم Aspose OCR **أكثر من 50 صيغة إدخال** (PNG، JPEG، BMP، TIFF، PDF) ويمكنه معالجة **مستندات مئات الصفحات** دون تحميل الملف بالكامل إلى الذاكرة، مع تحقيق **دقة >95 %** على المسحات النظيفة عندما يتم ضبط رمز اللغة الصحيح. كما يوفر درجات الثقة، بيانات الصناديق المحيطة، ويعمل بالكامل في Java، لذا تتجنب مشاكل المكتبات الأصلية ويمكنك دمجه مباشرةً في أي خلفية أو تطبيق سطح مكتب مبني على Java.

## كيف أُعدّ المشروع لاستخراج النص من الصورة في Java؟
أولاً، أنشئ مشروع Maven جديد (أو مجلدًا عاديًا إذا كنت تفضل). أضف تبعية Aspose OCR إلى ملف `pom.xml`. تضمن هذه الخطوة أن المترجم يستطيع العثور على فئات OCR وأن وقت التشغيل سيحصل على ملفات JAR اللازمة في مسار الفئة. بعد تحديث `pom.xml`، شغّل `mvn clean install` لتنزيل التبعية والتحقق من نجاح بناء المشروع.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version> <!-- check for the latest version -->
</dependency>
```

> **نصيحة احترافية:** إذا لم تكن تستخدم Maven، فقط ضع ملف `aspose-ocr-23.10.jar` في مسار الفئة وستكون جاهزًا.

الآن أنشئ فئة Java تسمى `LanguageOcrExample`. الهيكل الأساسي يبدو هكذا:

```java
import com.aspose.ocr.*;

public class LanguageOcrExample {
    public static void main(String[] args) throws Exception {
        // code will go here
    }
}
```

## كيف يقوم محرك OCR بتحميل صورة للـ OCR؟
طريقة `setImage` تخبر محرك OCR أي صورة يجب تحليلها. تقبل مسار ملف، أو `java.io.InputStream`، أو عنوان URL. هنا سنبقي الأمر بسيطًا ونستخدم مسار ملف، وهو السيناريو الأكثر شيوعًا عند معالجة الملفات المحلية على خادم أو محطة عمل.

```java
ocrEngine.setImage("path/to/your/image.png");
```

> **لماذا هذا مهم:** `setImage` تقبل العديد من الصيغ (PNG، JPEG، BMP، TIFF). إذا قمت بتمرير ملف معطوب، سيطرح المحرك استثناءً، لذا تحقق دائمًا من المسار أولاً.

## كيف يمكنني تحديد اللغة للحصول على دقة أفضل؟
يدعم Aspose OCR أكثر من 60 لغة. كل لغة لها رمز ISO‑639‑1. بالنسبة للمالايالام، الرمز هو `"ml"`. تحديد اللغة صراحةً يحسن قدرة نموذج OCR على التعرف على الأحرف بشكل صحيح، خاصةً للخطوط ذات الحروف المعقدة.

```java
ocrEngine.setLanguage(OcrLanguage.fromCode("ml"));
```

`setLanguage` يحدد نموذج اللغة الذي يستخدمه محرك OCR، مما يسمح له بتطبيق خوارزميات خاصة بالخط أثناء التعرف.

## كيف أشغّل محرك OCR وأستخرج النص؟
طريقة `recognize` تشغّل خوارزمية OCR وتعيد كائن `OcrResult`. يحتوي هذا الكائن على النص العادي، درجات الثقة، وحتى الصناديق المحيطة إذا احتجتها لاحقًا.

```java
OcrResult result = ocrEngine.recognize();
```

`recognize` ينفّذ عملية OCR الأساسية وينتج المخرجات النصية النهائية، والتي يمكنك بعدها الاستعلام عنها للحصول على بيانات وصفية إضافية.

## كيف يمكنني عرض اللغة المكتشفة والنص المستخرج؟
بعد التعرف، يمكنك استرجاع اللغة المكتشفة (إذا تم استخدام الاكتشاف التلقائي) والنص المستخرج عبر طرق الحصول في كائن النتيجة. هذه الخطوة تكمل تدفق **استخراج النص من الصورة** وتسمح لك بإخراج أو تخزين المعلومات حسب الحاجة.

```java
System.out.println("Detected language: " + result.getLanguage());
System.out.println("Extracted text:");
System.out.println(result.getText());
```

`getText` تُعيد السلسلة العادية التي تعرف عليها محرك OCR من الصورة، بينما `getLanguage` تُبلغ عن رمز اللغة الذي تم تطبيقه أثناء المعالجة.

### النتيجة المتوقعة

بافتراض أن `malayalam-sample.png` يحتوي على العبارة “സ്വാഗതം”، يجب أن ترى شيئًا مثل:

```
Detected language: Malayalam
സ്വാഗതം
```

إذا كانت الصورة تحتوي على عدة أسطر، فستظهر مفصولة بأحرف سطر جديد في مخرجات وحدة التحكم.

## مثال كامل يعمل
بجمع كل ذلك معًا، إليك البرنامج الكامل الجاهز للتنفيذ. انسخه والصقه في `LanguageOcrExample.java`، عدّل مسار الصورة، وشغّله.

```java
import com.aspose.ocr.*;

public class LanguageOcrExample {
    public static void main(String[] args) throws Exception {
        // Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Load the image that contains the text to recognize
        ocrEngine.setImage("YOUR_DIRECTORY/malayalam-sample.png"); // <-- change this

        // Specify the language (Malayalam) using its ISO code "ml"
        OcrLanguage malayalamLanguage = OcrLanguage.fromCode("ml");
        ocrEngine.setLanguage(malayalamLanguage);

        // Perform the OCR operation
        OcrResult ocrResult = ocrEngine.recognize();

        // Display the detected language and the extracted text
        System.out.println("Detected language: " + malayalamLanguage.getName());
        System.out.println(ocrResult.getText());
    }
}
```

> **ملاحظة:** الشيفرة أعلاه مكتملة ذاتيًا. لا تحتاج إلى ملفات تكوين خارجية، مما يجعلها مثالية للنماذج الأولية السريعة أو اختبارات الوحدة.

## أسئلة شائعة ونصائح (FAQ)

### هل يمكنني استخراج النص من صفحة PDF بدلاً من صورة؟
بالتأكيد. حوّل صفحة PDF إلى صورة (مثلاً باستخدام Aspose.PDF) ثم قدم تلك الصورة إلى محرك OCR. سير العمل يبقى كما هو.

### ماذا لو احتجت لمعالجة دفعة من الصور؟
ضع المقتطف داخل حلقة، غيّر `setImage` لكل ملف، واجمع النتائج في قائمة أو اكتبها إلى ملف CSV. إعادة استخدام نفس كائن `OcrEngine` يحسن الأداء.

### كيف أحسن الدقة للماسحات الضوضائية؟
- زيادة DPI لصورة المصدر (300 dpi يعتبر قاعدة جيدة).
- تطبيق معالجة مسبقة أساسية (تمديد التباين، التحويل إلى ثنائي) باستخدام مكتبات مثل OpenCV قبل تمرير الصورة إلى Aspose OCR.
- استخدام رمز اللغة الصحيح؛ المحرك يضبط نماذج الأحرف وفقًا لذلك.

### هل هناك طريقة للحصول على درجات الثقة لكل سطر؟
نعم. `ocrResult.getConfidence()` تُعيد الثقة العامة. للحصول على بيانات لكل سطر، افحص `ocrResult.getSegments()` التي توفر الصناديق المحيطة والثقة لكل مقطع نصي.

## توسيع دليل java ocr
الآن بعد أن أتقنت الأساسيات، فكر في الخطوات التالية:

- **اكتشاف متعدد اللغات:** مرّر مصفوفة من كائنات `OcrLanguage` إلى `ocrEngine.setLanguage` لتسمح للمحرك باختيار الأنسب.
- **التصدير إلى JSON:** سَلّس `ocrResult` باستخدام مكتبة مثل Jackson للمعالجة اللاحقة.
- **التكامل مع Spring Boot:** قدّم نقطة نهاية HTTP تقبل تحميل الصور وتعيد النص المستخرج—ممتاز لبناء خدمة مصغرة.

كل من هذه الإضافات يبني مباشرةً على تقنية **استخراج النص من الصورة** الأساسية التي تعلمتها للتو.

## الخلاصة
لقد استعرضنا **دليل java ocr** الذي يوضح كيفية **استخراج النص من الصورة** باستخدام Aspose OCR، من تحميل الصورة إلى طباعة النص المعترف به. المثال الكامل لا يتجاوز حوالي 30 سطرًا، لكنه يتعامل مع اختيار اللغة، تحميل الصورة المعرض للأخطاء، وإخراج النتائج.

جرّبه مع لغات مختلفة، جرب المعالجة الدفعية، أو اربطه بخدمة ويب—أيا كان ما تختاره، لديك الآن أساس قوي لأي مشروع Java مرتبط بـ OCR.

---

![مثال استخراج النص من الصورة Java](/images/ocr-sample.png "مثال استخراج النص من الصورة Java")  
[مثال استخراج النص من الصورة Java](/images/ocr-sample.png "مثال استخراج النص من الصورة Java")

*برمجة سعيدة! إذا واجهت أي مشاكل، لا تتردد في ترك تعليق أدناه.*

**آخر تحديث:** 2026-12-13  
**تم الاختبار مع:** Aspose.OCR 23.10 for Java  
**المؤلف:** Aspose  

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version> <!-- check for the latest version -->
</dependency>
```

```java
// Step 2: Load the image that contains the text to recognize
OcrEngine ocrEngine = new OcrEngine();
ocrEngine.setImage("YOUR_DIRECTORY/malayalam-sample.png"); // replace with your actual path
```

```java
// Step 3: Specify the language (Malayalam) using its ISO code "ml"
OcrLanguage malayalamLanguage = OcrLanguage.fromCode("ml");
ocrEngine.setLanguage(malayalamLanguage);
```

```java
// Step 4: Perform the OCR operation
OcrResult ocrResult = ocrEngine.recognize();
```

```java
// Step 5: Display the detected language and the extracted text
System.out.println("Detected language: " + malayalamLanguage.getName());
System.out.println(ocrResult.getText());
```

## دروس ذات صلة

- [مثال Aspose Ocr Java استخراج النص من الصورة باستخدام GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)
- [اكتشاف لغة الصورة باستخدام Aspose Ocr Java دليل](/ocr/java/advanced-ocr-techniques/detect-language-image-with-aspose-ocr-java-tutorial/)
- [استخراج النص من نموذج باستخدام Aspose Ocr Java دليل كامل](/ocr/java/advanced-ocr-techniques/extract-text-from-form-with-aspose-ocr-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}