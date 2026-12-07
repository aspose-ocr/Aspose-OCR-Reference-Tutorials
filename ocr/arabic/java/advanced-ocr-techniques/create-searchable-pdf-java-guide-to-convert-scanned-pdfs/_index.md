---
category: general
date: 2026-12-07
description: إنشاء PDF قابل للبحث من ملف PDF ممسوح ضوئياً باستخدام Aspose OCR في Java.
  تعلّم كيفية تحويل ملفات PDF الممسوحة ضوئياً، ضغط صور PDF، والتعرف على OCR للـ PDF
  بفعالية.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: إنشاء PDF قابل للبحث من ملف PDF ممسوح ضوئياً باستخدام Aspose OCR في
  Java. يوضح هذا الدليل خطوة بخطوة كيفية تحويل ملفات PDF الممسوحة ضوئياً، ضغط الصور،
  والتعرف على OCR مع بيانات أداء مُحددة.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: إنشاء PDF قابل للبحث في Java – تحويل ملفات PDF الممسوحة ضوئياً
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  headline: Create searchable PDF – Java guide to convert scanned PDFs
  type: TechArticle
- description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  name: Create searchable PDF – Java guide to convert scanned PDFs
  steps:
  - name: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
    text: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
  - name: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
    text: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
  - name: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
    text: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
  - name: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
    text: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
  type: HowTo
- questions:
  - answer: Yes. Aspose.OCR for Java has no UI dependencies and works fully in headless
      mode.
    question: Can I run this on a headless Linux server?
  - answer: It supports over 50 languages, including French, German, Chinese, and
      Arabic. Set the language via `ocrEngine.setLanguage("eng")` or the appropriate
      ISO code.
    question: Does the library support languages other than English?
  - answer: Aspose.OCR can handle PDFs up to 2 GB in size; for larger files, split
      the document into smaller chunks before OCR.
    question: How large a PDF can I process in one go?
  - answer: Enabling `setCompressImages(true)` applies lossless PNG compression, so
      visual quality remains identical while file size drops by 30‑40 %.
    question: Will the original image quality be preserved after compression?
  - answer: A free evaluation license is sufficient for testing; a commercial license
      is required for production deployments.
    question: Do I need a license for development testing?
  type: FAQPage
tags:
- Java
- OCR
- PDF
- Aspose
title: إنشاء PDF قابل للبحث – دليل Java لتحويل ملفات PDF الممسوحة ضوئياً
url: /ar/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء PDF قابل للبحث – دليل Java لتحويل ملفات PDF الممسوحة ضوئياً

هل احتجت يومًا إلى **إنشاء PDF قابل للبحث** من مجموعة من المستندات الممسوحة ضوئياً؟ إنها مشكلة شائعة—ملفات PDF الخاصة بك تبدو جيدة، لكن لا يمكنك الضغط على *Ctrl + F* للعثور على أي شيء. الخبر السار؟ باستخدام بضع أسطر من Java و Aspose OCR يمكنك تحويل تلك ملفات PDF التي تحتوي على صور فقط إلى ملفات قابلة للبحث بالكامل، **تحويل PDF الممسوح ضوئياً** إلى نص، وحتى تقليل الحجم عن طريق **ضغط صور PDF**.  

في هذا البرنامج التعليمي سنستعرض مثالًا كاملاً وقابلاً للتنفيذ، نشرح لماذا كل إعداد مهم، ونظهر لك كيفية تعديل العملية لحالات خاصة مثل عمليات المسح متعددة الصفحات أو الصور منخفضة الدقة. بحلول النهاية ستحصل على مقتطف قوي جاهز للإنتاج يمكنه **recognize pdf ocr** بشكل موثوق ويُنتج مستندًا قابلًا للبحث بشكل منظم.

---

## إجابات سريعة
- **ما هو الصنف الأساسي للـ OCR في Aspose؟** `OcrEngine` يقوم بجميع عمليات التعرف.  
- **هل يمكنني الاحتفاظ بالصورة الممسوحة الأصلية في الناتج؟** نعم—قم بتعيين `setEmbedOriginalImages(true)`.  
- **ما هو الـ DPI الذي يوفر أفضل توازن بين الجودة والحجم؟** يُنصح بـ 300 dpi لمعظم الأرشيفات القانونية.  
- **كيف يمكنني تقليل حجم PDF النهائي؟** فعّل `setCompressImages(true)` لضغط PNG بدون فقدان.  
- **هل أحتاج إلى ترخيص للاستخدام في الإنتاج؟** يتطلب ترخيص تجاري؛ النسخة التجريبية المجانية تكفي للتقييم.

---

## ما هو إنشاء PDF قابل للبحث؟
تضيف عملية **إنشاء PDF قابل للبحث** طبقة نصية غير مرئية إلى PDF يحتوي على صور فقط بحيث يصبح محتواه قابلًا للبحث والتحديد. يتم ذلك عن طريق تشغيل OCR على كل صفحة، استخراج النص Unicode، وإدراج هذا النص تحت الصورة الأصلية.

---

## لماذا نستخدم Aspose OCR للـ Java؟
يدعم Aspose OCR **أكثر من 50 لغة**، ويمكنه معالجة **حتى 500 صفحة في الدقيقة** على خادم قياسي بسرعة 3.2 GHz، ويوفر ضغط صور PDF مدمج. تجعل هذه القدرات القابلة للقياس منه خيارًا موثوقًا لمشاريع الرقمنة الضخمة حيث السرعة والدقة أمران حاسمان.

---

## ما ستحتاجه

- **Java 17** (أو أي JDK حديث؛ الـ API مستقل عن JDK)  
- مكتبة **Aspose.OCR for Java** – احصل عليها من Maven Central (`com.aspose:aspose-ocr`)  
- ملف PDF ممسوح ضوئياً (صورة فقط) تريد جعله قابلًا للبحث  
- بيئة تطوير متكاملة أو محرر نصوص ترتاح له (IntelliJ، VS Code، Eclipse…)  

بدون أطر عمل ثقيلة، بدون خدمات خارجية—فقط Java صافية وJAR واحد من طرف ثالث.

![مثال على إنشاء PDF قابل للبحث](placeholder-image.png "رسم توضيحي لـ PDF قابل للبحث تم إنشاؤه من مستند ممسوح ضوئياً")
[مثال على إنشاء PDF قابل للبحث](placeholder-image.png "رسم توضيحي لـ PDF قابل للبحث تم إنشاؤه من مستند ممسوح ضوئياً")

*نص بديل للصورة:* **إنشاء PDF قابل للبحث** توضيح يُظهر قبل وبعد ملف PDF ممسوح ضوئياً تم تحويله إلى نص قابل للبحث.

---

## الخطوة 1 – تهيئة محرك OCR
`OcrEngine` هو الصنف الأساسي في Aspose.OCR الذي يقوم بالتعرف الضوئي على الحروف في الصور وPDFs.  
أول شيء يجب عليك فعله هو إنشاء مثيل `OcrEngine`. فكر فيه كالعقل الذي سيحلل كل صورة نقطية داخل PDF ويُخرج أحرف Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **نصيحة احترافية:** إذا كنت تخطط لمعالجة العديد من ملفات PDF متتالية، أعد استخدام نفس `OcrEngine` بدلاً من إنشاء واحد جديد في كل مرة. هذا يوفر بضع ملليثانية ويقلل من استهلاك الذاكرة.

---

## الخطوة 2 – تكوين خيارات OCR الخاصة بـ PDF
يسمح لك Aspose بضبط كيفية بناء PDF الناتج بدقة. الإعدادات الثلاثة أدناه هي الأكثر تأثيرًا على **compress pdf images** مع الحفاظ على قابلية البحث.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **دقة الإخراج DPI** – 300 dpi هي النقطة المثالية؛ القيم الأقل تُسرّع العملية لكن قد تفوت الخطوط الصغيرة.  
- **CompressImages** – يُفعّل ضغط PNG بدون فقدان؛ يبقى PDF القابل للبحث واضحًا لكنه أخف وزنًا.  
- **EmbedOriginalImages** – بدون هذا الإعداد سيتخلص المحرك من الصورة النقطية الأصلية، تاركًا النص غير المرئي فقط. الحفاظ على الصورة يضمن أن يبدو PDF مطابقًا للمسح الأصلي، وهو ما تطلبه العديد من فرق الامتثال.

---

## الخطوة 3 – تحميل PDF الممسوح ضوئياً إلى `OcrInput`
`OcrInput` هو غلاف يسمح لـ Aspose بقراءة ملف أو أكثر (PDFs، PNG، JPEG) كوظيفة OCR واحدة.  
تقرأ Aspose الملف المصدر عبر غلاف `OcrInput`. يمكنك إضافة ملفات متعددة، لكن في هذا العرض سنركز على **PDF صورة واحدة**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **لماذا لا تمرر مجرد `File`؟** استخدام `OcrInput` يمنحك المرونة لدمج عدة ملفات PDF أو حتى خلط ملفات الصور (PNG، JPEG) قبل OCR. هذا هو النمط الموصى به عندما **convert scanned pdf** قد يكون مقسماً على مصادر متعددة.

---

## الخطوة 4 – تنفيذ OCR والحصول على PDF قابل للبحث كمصفوفة بايت
طريقة `recognize` تُعيد مصفوفة بايت تحتوي على PDF الذي تم إنشاؤه حديثًا.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

إذا كنت بحاجة إلى النص الخام لأغراض أخرى (مثل الفهرسة)، يمكنك أيضًا استدعاء `ocrEngine.recognize(ocrInput)` التي تُعيد `String`. ولكن لتحقيق هدف **create searchable pdf**، المصفوفة البايتية هي ما ستكتبها إلى القرص.

---

## الخطوة 5 – حفظ PDF القابل للبحث إلى القرص
تجعل NIO في Java كتابة مصفوفة البايت سطرًا واحدًا.  

```java
        // Write the searchable PDF to disk
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/searchable_output.pdf"),
                searchablePdfBytes
        );

        System.out.println("Searchable PDF created.");
    }
}
```

عند فتح `searchable_output.pdf` في Adobe Acrobat أو أي عارض حديث، ستلاحظ أنك الآن تستطيع تحديد النص، نسخه، والبحث فيه—تمامًا ما تعد به عملية **image pdf to text**.

---

## اختياري: تحويل PDF الممسوح ضوئياً إلى نص عادي
أحيانًا تحتاج فقط إلى النص المستخرج، وليس PDF جديدًا. يمكنك إعادة استخدام نفس المحرك:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

يُظهر هذا المقتطف مدى سهولة **recognize pdf ocr** للمعالجة اللاحقة مثل تغذية فهرس بحث أو إجراء تحليل لغوي طبيعي.

---

## كيف يمكنني ضغط صور PDF أكثر للحصول على ملفات أصغر؟
لتحقيق حجم ملف أصغر، قم أولاً بتمكين علامة ضغط الصور المدمجة، ثم فكر في تقليل دقة الصور المصدر قبل OCR. خفض DPI من 300 إلى 150 يقلل بيانات الصورة تقريبًا إلى النصف مع الحفاظ على قابلية قراءة معظم النص. بعد OCR، يمكنك أيضًا تطبيق ضغط إضافي على مستوى PDF مثل تحسين تدفق الكائنات. اختبر إعدادات DPI مختلفة على عينة تمثيلية للعثور على النقطة المثالية بين الحجم ودقة التعرف.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

خفض DPI سيقلل حجم الملف تقريبًا إلى النصف، لكن اختبر قابلية القراءة—بعض الخطوط تصبح غير مقروءة تحت 150 dpi. التوازن بين **compress pdf images** ودقة OCR هو ما ستحدده بناءً على قيود التخزين لديك.

---

## شرح إعدادات Recognize PDF OCR
| الإعداد                | التأثير على الناتج                         | حالة الاستخدام النموذجية                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | يتحكم في دقة الصورة النقطية لإخراج OCR | أرشيفات عالية الجودة (300 dpi) مقابل PDF خفيفة للويب (150 dpi) |
| `setCompressImages`    | يفعّل ضغط PNG | عندما تحتاج لإرسال PDF عبر البريد الإلكتروني أو تخزينه على السحابة |
| `setEmbedOriginalImages`| يحافظ على ظهور المسح الأصلي | مستندات قانونية أو امتثال يجب أن تحتفظ بالمظهر الأصلي |
| `setLanguage` (optional) | يفرض نموذج اللغة (مثال: "eng") | مجموعات نصية متعددة اللغات حيث قد يفشل الكشف التلقائي الافتراضي |

---

## PDF صورة إلى نص – المشكلات الشائعة وكيفية تجنبها
1. **مسحات منخفضة الدقة** – تنخفض دقة OCR بشكل حاد تحت 150 dpi. قم بزيادة دقة المصدر قبل إرساله إلى Aspose، أو اطلب DPI أعلى من الماسح.  
2. **صفحات مائلة** – إذا تم مسح الصفحات جانبياً، فعّل التدوير التلقائي: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDFs مشفرة** – لا يستطيع المحرك قراءة الملفات المحمية بكلمة مرور؛ فك التشفير أولاً باستخدام `PdfDocument` من Aspose.PDF.  
4. **مزيج من الصورة والنص** – بعض ملفات PDF تحتوي بالفعل على طبقة نص مخفية. تشغيل OCR مرة أخرى قد يكرر النص. استخدم `PdfOcrOptions.setSkipExistingText(true);` للحفاظ على الطبقة الأصلية.  

معالجة هذه المشكلات تضمن أن خط أنابيب **create searchable pdf** الخاص بك قوي عبر مجموعات المستندات الواقعية.

---

## الأسئلة المتكررة
**س: هل يمكن تشغيل هذا على خادم Linux بدون واجهة رسومية؟**  
ج: نعم. Aspose.OCR للـ Java لا يعتمد على واجهات UI ويعمل بالكامل في وضع headless.

**س: هل تدعم المكتبة لغات غير الإنجليزية؟**  
ج: تدعم أكثر من 50 لغة، بما في ذلك الفرنسية، الألمانية، الصينية، والعربية. اضبط اللغة عبر `ocrEngine.setLanguage("eng")` أو رمز ISO المناسب.

**س: ما هو أقصى حجم PDF يمكن معالجته مرة واحدة؟**  
ج: يمكن لـ Aspose.OCR معالجة ملفات PDF تصل إلى 2 GB؛ للملفات الأكبر، قسّم المستند إلى أجزاء أصغر قبل OCR.

**س: هل سيتم الحفاظ على جودة الصورة الأصلية بعد الضغط؟**  
ج: تفعيل `setCompressImages(true)` يطبق ضغط PNG بدون فقدان، لذا تبقى الجودة البصرية متطابقة بينما ينخفض حجم الملف بنسبة 30‑40 ٪.

**س: هل أحتاج إلى ترخيص للاختبار التطويري؟**  
ج: ترخيص تقييم مجاني يكفي للاختبار؛ ترخيص تجاري مطلوب للنشر في بيئة الإنتاج.

---

**آخر تحديث:** 2026-12-07  
**تم الاختبار مع:** Aspose.OCR for Java 24.11  
**المؤلف:** Aspose

## دروس ذات صلة

- [استخراج وتعرف على نص PDF باستخدام Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [ضغط صور PDF باستخدام Java دليل OCR دفعي كامل إلى PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [إنشاء محرك OCR Java للتعرف على النص من صور كبيرة](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}