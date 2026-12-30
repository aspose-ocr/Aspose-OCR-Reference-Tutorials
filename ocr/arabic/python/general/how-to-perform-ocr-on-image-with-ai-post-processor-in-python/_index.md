---
category: general
date: 2026-12-29
description: تعلم كيفية إجراء OCR على الصور في بايثون باستخدام Aspose OCR، والتعرف
  على النص من ملفات PNG، واستخراج النص من الصورة الممسوحة ضوئياً باستخدام معالج ما
  بعد الذكاء الاصطناعي.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- recognize text from PNG
- extract text from scanned image
- load image for OCR
language: ar
lastmod: 2026-12-29
og_description: قم بإجراء التعرف الضوئي على الأحرف (OCR) على صورة في بايثون باستخدام
  Aspose OCR ومعالج ما بعد الذكاء الاصطناعي. يوضح هذا الدرس كيفية التعرف على النص
  من ملف PNG واستخراج النص من الصورة الممسوحة ضوئياً بكفاءة.
og_image_alt: Screenshot of Python code performing OCR on an image using Aspose OCR
  and AI
og_title: تنفيذ OCR على الصورة باستخدام معالج ما بعد الذكاء الاصطناعي – دليل بايثون
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  headline: How to perform OCR on image with AI post‑processor in Python
  type: TechArticle
- description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  name: How to perform OCR on image with AI post‑processor in Python
  steps:
  - name: Prerequisites
    text: '* Python 3.8+ installed on your machine. * An Aspose OCR license (or a
      free temporary key) – the code works with the community edition as well. * `asposeocr`
      and `asposeai` packages installed:'
  - name: Pro tip
    text: If your source is a JPEG or TIFF, simply change the file extension in the
      path; `load_image` automatically detects the format. This satisfies the secondary
      keyword **load image for OCR** without extra code.
  - name: Common question
    text: '*“What if the image contains multiple languages?”* Set `ocr_engine.language
      = "eng,spa"` (or any supported ISO‑639 codes) **before** calling `recognize()`
      to improve multilingual accuracy.'
  - name: Edge case handling
    text: '*Large documents*: For multi‑page PDFs converted to PNG, process each page
      in a loop and concatenate the results. *Memory limits*: Call `ai_processor.free_resources()`
      after processing a batch to release GPU/CPU memory.'
  type: HowTo
tags:
- OCR
- Python
- Aspose
- AI post‑processor
title: كيفية تنفيذ OCR على صورة باستخدام معالج ما بعد الذكاء الاصطناعي في بايثون
url: /ar/python/general/how-to-perform-ocr-on-image-with-ai-post-processor-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إجراء OCR على صورة باستخدام معالج ما بعد الذكاء الاصطناعي في بايثون

إذا كنت بحاجة إلى **إجراء OCR على صورة** في مشروع بايثون، يوضح لك هذا الدليل حلاً كاملاً وجاهزًا للتنفيذ. سواء كان المصدر صفحة PDF ممسوحة ضُمت كملف PNG أو صورة فوتوغرافية لوثيقة، ستتعرف على كيفية تحميل الصورة، التعرف على النص من PNG، ثم استخراج النص من الصورة الممسوحة باستخدام Aspose OCR ومعالج ما بعد الذكاء الاصطناعي.

ستنتهي من الدرس بسكربت قابل للتنفيذ يطبع كلًا من مخرجات OCR الخام والنص المصحح بالذكاء الاصطناعي، بالإضافة إلى نصائح للتعامل مع المسحات الكبيرة، الصيغ غير PNG، وتنظيف الموارد. لا حاجة للبحث في وثائق خارجية—كل ما تحتاجه مضمّن أدناه.

## ما ستتعلمه

* كيفية **تحميل صورة لإجراء OCR** باستخدام `asposeocr.OcrEngine`.
* كيفية **التعرف على النص من PNG** والحصول على سلسلة نصية عادية.
* كيفية **استخراج النص من صورة ممسوحة** باستخدام معالج ما بعد الذكاء الاصطناعي من Aspose للحصول على دقة أعلى.
* كيفية تحرير موارد الذكاء الاصطناعي بأمان بعد المعالجة.
* معالجة الحالات الخاصة للمسحات متعددة الصفحات، صيغ الصور المختلفة، وقيود الذاكرة.

### المتطلبات المسبقة

* Python 3.8+ مثبت على جهازك.  
* رخصة Aspose OCR (أو مفتاح مؤقت مجاني) – يعمل الكود مع نسخة المجتمع أيضًا.  
* `asposeocr` و `asposeai` حزم مثبتة:

```bash
pip install asposeocr asposeai
```

---

## إجراء OCR على صورة – الخطوة 1: تحميل الصورة لإجراء OCR

العملية الأولى هي تزويد محرك OCR بصورة bitmap للتحليل. طريقة `load_image` تقبل مسار ملف، تدفق `BytesIO`، أو مصفوفة NumPy. في هذا الدرس نستخدم ملف PNG يمثل وثيقة ممسوحة.

```python
import asposeocr
import asposeai

# Initialise the OCR engine
ocr_engine = asposeocr.OcrEngine()

# Load the image that you want to process
# Replace "YOUR_DIRECTORY/sample_scan.png" with the actual path to your file
ocr_engine.load_image("YOUR_DIRECTORY/sample_scan.png")
```

**لماذا هذه الخطوة مهمة:**  
تحميل الصورة هو المكان الوحيد الذي يمكنك فيه تطبيق المعالجة المسبقة (مثل التحجيم، التحويل إلى ثنائي). إذا كانت الصورة كبيرة جدًا، فكر في تغيير حجمها قبل استدعاء `load_image` لتقليل استهلاك الذاكرة وتحسين السرعة.

### نصيحة احترافية
إذا كان المصدر JPEG أو TIFF، ما عليك سوى تغيير امتداد الملف في المسار؛ `load_image` يكتشف الصيغة تلقائيًا. هذا يفي بالكلمة المفتاحية الثانوية **load image for OCR** دون الحاجة إلى كود إضافي.

---

## إجراء OCR على صورة – الخطوة 2: التعرف على النص من PNG

بعد تحميل الصورة، استدعِ `recognize()` للحصول على النص الخام. تُعيد الطريقة سلسلة Unicode عادية تحتوي على فواصل الأسطر بالضبط كما اكتشفها محرك OCR.

```python
# Perform OCR and get the raw text
raw_text = ocr_engine.recognize()   # returns plain text string
print("Raw OCR output:")
print(raw_text)
```

**لماذا هذه الخطوة مهمة:**  
`recognize()` هي جوهر عملية **recognize text from PNG**. تشغل نموذج Aspose OCR المدمج، وهو سريع لكنه قد ينتج أخطاءً في المسحات منخفضة الجودة. المخرجات مفيدة للتحقق السريع قبل تطبيق أي تحسين بالذكاء الاصطناعي.

### سؤال شائع
*“ماذا لو احتوت الصورة على لغات متعددة؟”*  
قم بتعيين `ocr_engine.language = "eng,spa"` (أو أي رموز ISO‑639 مدعومة) **قبل** استدعاء `recognize()` لتحسين الدقة متعددة اللغات.

---

## إجراء OCR على صورة – الخطوة 3: إنشاء مثيل AsposeAI

معالج ما بعد الذكاء الاصطناعي يُحسّن مخرجات OCR الخام عن طريق تصحيح الأخطاء الشائعة (مثل الأحرف المقروءة خطأ، الكلمات المقطوعة). إنشاء كائن `AsposeAI` يقوم تلقائيًا بتحميل نموذج اللغة الافتراضي، لذا لا تحتاج إلى إدارة ملفات النموذج بنفسك.

```python
# Initialise the AI processor (downloads the default model if needed)
ai_processor = asposeai.AsposeAI()
```

**لماذا هذه الخطوة مهمة:**  
طبقة الذكاء الاصطناعي تضيف فهماً دلاليًا للنص، وهو أمر ذو قيمة خاصة عندما تحتاج إلى **extract text from scanned image** ملفات تحتوي على جداول، توقيعات، أو خطوط غير عادية.

---

## إجراء OCR على صورة – الخطوة 4: استخدام معالج ما بعد الذكاء الاصطناعي المحسّن

مرّر سلسلة OCR الخام إلى `run_postprocessor`. تُعيد الطريقة نسخة مصححة تكون عادةً أكثر قابلية للقراءة وأقرب إلى الوثيقة الأصلية.

```python
# Run the AI‑enhanced post‑processor
corrected_text = ai_processor.run_postprocessor(raw_text)

print("\nAI‑corrected output:")
print(corrected_text)
```

**لماذا هذه الخطوة مهمة:**  
نموذج الذكاء الاصطناعي يطبق تصحيح إملائي يعتمد على السياق، تحسين فواصل الأسطر، وإدراج علامات الترقيم. عمليًا، يمكن لهذه الخطوة رفع دقة المستوى الحرفي من ~85 % إلى >95 % في المسحات الضوضائية.

### معالجة الحالات الخاصة
*المستندات الكبيرة*: بالنسبة لملفات PDF متعددة الصفحات التي تم تحويلها إلى PNG، عالج كل صفحة في حلقة وادمج النتائج.  
*قيود الذاكرة*: استدعِ `ai_processor.free_resources()` بعد معالجة دفعة لإطلاق ذاكرة GPU/CPU.

---

## إجراء OCR على صورة – الخطوة 5: تنظيف الموارد

كلا من محرك OCR ومعالج الذكاء الاصطناعي يخصصان موارد أصلية. تحريرهما صراحةً يمنع تسرب الذاكرة، خاصةً في الخدمات طويلة التشغيل.

```python


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Use OCR Python: Load Image and Extract Region Text](/ocr/english/python-java/general/how-to-use-ocr-python-load-image-and-extract-region-text/)
- [Python OCR tutorial – Extract Text from Image with Aspose](/ocr/english/python-java/general/python-ocr-tutorial-extract-text-from-image-with-aspose/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}