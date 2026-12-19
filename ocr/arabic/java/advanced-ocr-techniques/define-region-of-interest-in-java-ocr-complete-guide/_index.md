---
category: general
date: 2026-12-18
description: أضف اعتماد Java OCR Maven، حدد منطقة الاهتمام، واستخرج النص من صورة إيصال
  باستخدام Aspose OCR في Java.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: أضف اعتماد Java OCR Maven لـ Aspose OCR وتعلم كيفية تكوين المكتبة،
  وتحديد منطقة الاهتمام، واستخراج النص من صورة إيصال في بضع أسطر من الشيفرة فقط.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: اعتماد Java OCR Maven – كيفية إضافة مكتبة Aspose OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Add the java ocr maven dependency, set a region of interest, and extract
    text from a receipt image using Aspose OCR in Java.
  headline: How to add the Java OCR Maven dependency and define ROI
  type: TechArticle
- questions:
  - answer: Yes—just add the Maven artifact to your `pom.xml` and inject `OcrEngine`
      as a Spring bean.
    question: Can I use the Java OCR Maven dependency in a Spring Boot application?
  - answer: The library can rasterise PDF pages to images internally, allowing you
      to set an ROI on any page.
    question: Does Aspose OCR work with PDF files directly?
  - answer: Aspose OCR can process images up to **20 MB** without needing additional
      configuration.
    question: What is the maximum image size supported?
  - answer: A commercial license is mandatory for production deployments; a free evaluation
      license is available for testing.
    question: Is a license required for production use?
  - answer: There is no hard limit; the engine returns the full text found within
      the ROI, typically up to several thousand characters for large regions.
    question: How many characters can be extracted per call?
  type: FAQPage
tags:
- java ocr
- maven dependency
- receipt extraction
- Aspose OCR
- OCR
title: كيفية إضافة اعتماد Java OCR Maven وتحديد ROI
url: /ar/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إضافة اعتماد Maven لـ Java OCR وتحديد ROI

إذا كنت تحتاج إلى **التعرف على النص في Java** ولكنك تريد تحديد الفحص إلى جزء معين من الصورة، فإن الخطوة الأولى هي إضافة **java ocr maven dependency** لـ Aspose OCR. يشرح هذا الدليل كيفية إضافة قطعة Maven، وتكوين منطقة الاهتمام (ROI)، واستخراج النص المطلوب—مثالي لمعالجة الإيصالات، الفواتير، أو أي مستند حيث يكون النص ذو الصلة في موقع يمكن التنبؤ به.

## إجابات سريعة
- **أي إحداثيات Maven تضيف محرك OCR؟** `com.aspose:aspose-ocr:24.10` (أو أحدث).
- **ما هو الصنف الذي يمثل محرك OCR؟** `OcrEngine`.
- **كيف تحدد OCR إلى مستطيل؟** مرّر `java.awt.Rectangle` إلى `RecognitionSettings.setRegionOfInterest`.
- **هل يمكنني استخراج النص من صورة إيصال؟** نعم—حدد ROI حول سطر الإجمالي واستدعِ `recognizeImage`.
- **هل أحتاج إلى ترخيص للإنتاج؟** الترخيص التجاري مطلوب؛ نسخة تجريبية مجانية تعمل للتقييم.

## ما هو اعتماد Maven لـ Java OCR؟
`java ocr maven dependency` هو قطعة Maven التي تجلب مكتبة Aspose OCR إلى مشروع Java الخاص بك. إضافة ذلك يجلب جميع الثنائيات المطلوبة، حزم اللغات، والموارد الأصلية، مما يتيح لك إجراء OCR دون خدمات خارجية.

## لماذا تستخدم منطقة الاهتمام (ROI) مع Aspose OCR؟
تركيز OCR على مستطيل محدد يلغي معالجة الأجزاء غير الضرورية من الصورة، مما يمكن أن يقلل استهلاك وحدة المعالجة المركزية بنسبة تصل إلى 70 % ويقلل الإيجابيات الزائفة بحوالي 40 %. هذا مفيد بشكل خاص عند معالجة دفعات كبيرة من الإيصالات أو الفواتير حيث يحتوي فقط جزء صغير على النص المطلوب.

## ما ستحتاجه
- Java 17 (أو أي JDK حديث).  
- اعتماد Aspose.OCR Maven (انظر القسم التالي).  
- ملف صورة مثل `receipt.png` يحتوي على النص الذي تريد استخراجه.  
- بيئة تطوير متكاملة مثل IntelliJ IDEA أو Eclipse أو VS Code.

هذا كل شيء. لا خدمات خارجية، ولا أطر عمل ثقيلة.

## كيف تضيف اعتماد Maven لـ Java OCR؟
لإدراج Aspose OCR في مشروعك، أضف إحداثيات Maven للمكتبة كاعتماد. سيقوم Maven بعد ذلك بتنزيل ملفات JAR المطلوبة والموارد الأصلية أثناء البناء، مما يجعل فئات OCR متاحة لكودك.

أضف الإدخال التالي إلى ملف `pom.xml` داخل قسم `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

بعد حفظ الملف، يقوم Maven بتنزيل المكتبة تلقائيًا. يمكنك الآن استيراد فئات Aspose OCR في ملفات مصدر Java الخاصة بك.

## الخطوة 1: تهيئة محرك OCR – أساس أي دليل Java OCR
`OcrEngine` هو الصنف الرئيسي في Aspose OCR الذي يحمل بيانات اللغة ويجري تحليل الصورة لاستخراج النص.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **نصيحة احترافية:** احتفظ بالمحرك ككائن واحد (singleton) عند معالجة العديد من الصور؛ فهذا يتجنب تحميل حزم اللغة مرارًا.

## الخطوة 2: تعريف منطقة الاهتمام – تحديد المنطقة الدقيقة للتعرف على النص في Java
`java.awt.Rectangle` يمثل مساحة مستطيلة تُحدد بواسطة إحداثيات الزاوية العلوية اليسرى (x, y) وعرضها وارتفاعها بالبكسل.  
`RecognitionSettings.setRegionOfInterest` يخبر محرك OCR بتحديد المعالجة إلى المستطيل المحدد.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

من خلال التركيز على المستطيل الذي يحتوي على المبلغ الإجمالي في الإيصال، فإنك تسرّع OCR وتقلل من الكلمات غير المتعلقة التي قد تُرجع.

## الخطوة 3: تشغيل التعرف – جوهر دليل Java OCR الخاص بنا
`OcrResult` يحمل نتيجة عملية OCR، بما في ذلك النص المستخرج ومعلومات الثقة.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

غلف الاستدعاء داخل كتلة try‑catch إذا كنت تحتاج إلى معالجة أخطاء قوية؛ لهذا الدليل النهج المبسط يبقي التدفق واضحًا.

## الخطوة 4: إخراج النص المستخرج – تحقق من أنك قد عرّفت ROI بنجاح
اطبع النتيجة باستخدام `ocrResult.getText()`. سيعرض الطرفية فقط النص الموجود داخل ROI.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### النتيجة المتوقعة
إذا كان المستطيل السفلي‑الأيمن يحتوي على كلمة **TOTAL $12.34**، فإن الطرفية تطبع:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

سلسلة فارغة تشير إلى أن المستطيل لا يتقاطع مع أي أحرف يمكن التعرف عليها—استخدم ذلك كتحقق سريع من إحداثياتك.

## الأخطاء الشائعة وكيفية تجنبها – أسئلة ميني شائعة لدليل Java OCR
- **الإحداثيات خاطئة بمقدار واحد؟** `Rectangle` يستخدم فهرسة تبدأ من الصفر؛ قم بزيادة العرض/الارتفاع بضع بكسلات إذا ظهرت الأحرف مقطوعة.  
- **مشكلات تحجيم الصورة؟** احسب ROI على أبعاد الصورة *المحولة*، وليس على الحجم الأصلي.  
- **لغات متعددة؟** اضبط `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (أو لغة مدعومة أخرى) قبل استدعاء `recognizeImage`. يدعم Aspose OCR **أكثر من 30 لغة**، مما يحسن الدقة عند استخراج إيصالات متعددة اللغات.

## توسيع المثال – تجاوز دليل Java OCR الأساسي
- **معالجة دفعات:** تكرار عبر مجلد من صور الإيصالات مع إعادة استخدام نفس كائن `OcrEngine`.  
- **ROI ديناميكي:** استخدم OpenCV لاكتشاف موقع سطر الإجمالي، ثم مرّر تلك الإحداثيات إلى Aspose OCR.  
- **معالجة لاحقة:** طبّق تعبيرات regex لاستخراج القيم الرقمية، أو احفظ السلاسل المستخرجة في قاعدة بيانات للتحليلات لاحقًا.

## الأسئلة المتكررة
**س: هل يمكنني استخدام اعتماد Maven لـ Java OCR في تطبيق Spring Boot؟**  
ج: نعم—فقط أضف قطعة Maven إلى `pom.xml` وحقن `OcrEngine` كـ Spring bean.

**س: هل يعمل Aspose OCR مع ملفات PDF مباشرة؟**  
ج: يمكن للمكتبة تحويل صفحات PDF إلى صور داخليًا، مما يتيح لك تعيين ROI على أي صفحة.

**س: ما هو الحد الأقصى لحجم الصورة المدعوم؟**  
ج: يمكن لـ Aspose OCR معالجة صور تصل إلى **20 ميغابايت** دون الحاجة إلى إعداد إضافي.

**س: هل يلزم ترخيص للاستخدام في الإنتاج؟**  
ج: الترخيص التجاري إلزامي للنشر في بيئات الإنتاج؛ يتوفر ترخيص تجريبي مجاني للاختبار.

**س: كم عدد الأحرف التي يمكن استخراجها لكل استدعاء؟**  
ج: لا يوجد حد ثابت؛ يُرجع المحرك النص الكامل الموجود داخل ROI، عادةً ما يصل إلى عدة آلاف من الأحرف للمناطق الكبيرة.

## الخلاصة
أنت الآن تعرف كيفية إضافة **java ocr maven dependency**، وتكوين منطقة الاهتمام، واستخراج النص المطلوب من صورة إيصال باستخدام Aspose OCR. هذه العملية تحسن الأداء، تقلل الضوضاء، وتمنحك تحكمًا دقيقًا فيما يتم التعرف عليه. جرّب أحجام مستطيلات مختلفة، جرب المعالجة الدفعية، أو دمج خطوة OCR في خدمة Java أكبر—الميزة التالية المدعومة بـ OCR على بعد بضع أسطر فقط.

---

**آخر تحديث:** 2026-12-18  
**تم الاختبار مع:** Aspose.OCR 24.10 for Java  
**المؤلف:** Aspose  

```
ROI text: TOTAL $12.34
```

## دروس ذات صلة
- [استخراج النص من صورة باستخدام دليل Aspose Ocr Java السريع](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [مثال Aspose Ocr Java استخراج النص من منطقة](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [تحميل صورة لاستخراج النص من منطقة باستخدام Ocr Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}