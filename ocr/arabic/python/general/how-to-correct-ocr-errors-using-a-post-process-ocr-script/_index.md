---
category: general
date: 2026-12-30
description: صحّح أخطاء OCR بسرعة بإضافة خطوة ما بعد المعالجة في Python. يوضح هذا
  الدليل سكريبتًا بسيطًا يُصلح الأخطاء الشائعة في القراءة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: ar
lastmod: 2026-12-30
og_description: صحح أخطاء OCR باستخدام برنامج بايثون قصير. تعلم كيفية معالجة نتائج
  OCR لاحقًا لتنظيف الأخطاء وتحسين الدقة.
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: تصحيح أخطاء OCR باستخدام سكريبت ما بعد المعالجة في بايثون
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Correct OCR errors quickly by adding a post‑process OCR step in Python.
    This guide shows a minimal script that fixes common mis‑reads.
  headline: How to correct OCR errors using a post‑process OCR script
  type: TechArticle
- questions:
  - answer: Extend the processor to handle lowercase variants (`text.replace("0",
      "o")`, etc.) or use case‑insensitive regular expressions.
    question: What if the OCR output contains both uppercase and lowercase errors?
  - answer: The example uses English‑specific patterns. For other languages, adjust
      the replacement map and pass the appropriate `lang` setting when registering
      the processor.
    question: Does this approach work with non‑English languages?
  - answer: 'Write unit tests that feed known noisy strings into `ai.run_postprocessor`
      and assert the corrected output matches expectations. ```python def test_correction():
      input_text = "L0g0 1n 7h3 d4rk" expected = "LoGo In ThE dArk" assert ai.run_postprocessor(input_text)
      == expected ``` ## Full script for q'
    question: How can I test the post‑process OCR step automatically?
  type: FAQPage
tags:
- OCR
- Python
- text‑processing
title: كيفية تصحيح أخطاء OCR باستخدام سكريبت ما بعد المعالجة للـ OCR
url: /ar/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تصحيح أخطاء OCR باستخدام برنامج نصي لمرحلة ما بعد المعالجة OCR

إذا كنت بحاجة إلى تصحيح أخطاء OCR، فإن خطوة صغيرة لمرحلة ما بعد المعالجة OCR يمكنها تحويل النص المشوش إلى مخرجات نظيفة وقابلة للقراءة. يشرح هذا الدرس مثالًا كاملاً بلغة Python يستبدل الأخطاء الشائعة بين الأرقام والحروف تلقائيًا.

ستتعرف على كيفية الحصول على نص OCR الخام، وإنشاء دالة ما بعد المعالجة OCR، وتسجيلها مع كائن مساعد، وتشغيل المعالج للحصول على النص المصحح. في النهاية يمكنك دمج هذا النمط في أي خط أنابيب OCR.

## ما ستبنيه

* معالج `ocr_correction_processor` قابل لإعادة الاستخدام يُصحح تبديلات الأرقام والحروف الشائعة.  
* تسجيل المعالج مع مساعد `ai` ليُعاد استخدامه عبر الاستدعاءات.  
* تنفيذ خطوة ما بعد المعالجة OCR على سلسلة مثال، وإنتاج نتيجة مُنقاة.

### المتطلبات المسبقة

* تثبيت Python 3.7+.  
* مكتبة OCR تُعيد نصًا خامًا (مثل Tesseract، Azure OCR، Google Vision).  
* كائن المساعد `ai` من مشروعك – يفترض الكود أن يحتوي على `set_post_processor` و `run_postprocessor`.

لا توجد حزم خارجية مطلوبة لمنطق التصحيح نفسه.

## الخطوة 1: الحصول على نص OCR الخام الذي يحتاج إلى تصحيح

في تطبيق حقيقي، يُعيد محرك OCR سلسلة قد تحتوي على خلطات بين الأرقام والحروف مثل “0” بدلًا من “O” أو “1” بدلًا من “I”. للعرض نستخدم مثالًا ثابتًا:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

المتغير `raw_text` يمثل النتيجة غير المعالجة التي ستحصل عليها عادةً من خدمة OCR.

## الخطوة 2: تعريف دالة ما بعد المعالجة OCR

جوهر الحل هو دالة صغيرة تستبدل الأخطاء الأكثر شيوعًا. يمكنك توسيعها لاحقًا لمعالجة أنماط إضافية.

```python
def ocr_correction_processor(text, settings=None):
    """
    Post‑process OCR output to correct common digit‑letter confusions.

    Args:
        text (str): The raw OCR string.
        settings (dict, optional): Extra configuration (e.g., language).

    Returns:
        str: The corrected text.
    """
    # Replace zero with capital O and one with capital I.
    corrected = text.replace("0", "O").replace("1", "I")
    return corrected
```

**لماذا يعمل هذا:** غالبًا ما تُخطئ محركات OCR بين الرقم “0” والحرف الكبير “O” وبين الرقم “1” والحرف الكبير “I”. من خلال استبدال حتمي نستعيد الحروف المقصودة دون الحاجة إلى نموذج لغة كامل.

## الخطوة 3: تسجيل دالة ما بعد المعالجة OCR مع مساعد AI

معظم المشاريع تُوفر كائنًا مساعدًا يدير خطوط الأنابيب. تسجيل الدالة يتيح لبقية الكود استدعاؤها عبر واجهة موحدة.

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*معامل `custom_settings` اختياري؛ يمكنك تخزين تلميحات اللغة أو علامات أخرى قد يحتاجها المعالج لاحقًا.*

## الخطوة 4: تشغيل خطوة ما بعد المعالجة OCR على النتيجة الخام

الآن استدعِ المعالج المسجل. يقوم المساعد بتمرير النص الخام إلى `ocr_correction_processor` ويعيد النسخة المنقاة.

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**الناتج المتوقع**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

لاحظ أن كل “1” تحولت إلى “I” و“0” تحولت إلى “O”، بينما بقي باقي السلسلة دون تغيير.

## الخطوة 5: توسيع منطق ما بعد المعالجة OCR (اختياري)

أخطاء OCR الواقعية تشمل:

| الخطأ المقروء | الاستبدال |
|--------------|-----------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (الحرف الصغير L) → `I` | `text.replace("l", "I")` |

يمكنك ربط استدعاءات `replace` إضافية أو استخدام تعبيرات نمطية لإصلاحات تعتمد على الأنماط:

```python
import re

def advanced_ocr_correction(text, settings=None):
    # Basic digit‑letter fixes
    text = text.replace("0", "O").replace("1", "I")
    # Replace isolated numbers that look like letters
    text = re.sub(r"\b5\b", "S", text)
    text = re.sub(r"\b8\b", "B", text)
    return text
```

سجِّل `advanced_ocr_correction` بنفس الطريقة إذا احتجت إلى تغطية أوسع.

## أسئلة شائعة واستكشاف الأخطاء

**س: ماذا لو كان مخرجات OCR تحتوي على أخطاء في الحروف الكبيرة والصغيرة؟**  
ج: وسِّع المعالج لمعالجة المتغيرات الصغيرة (`text.replace("0", "o")`، إلخ) أو استخدم تعبيرات نمطية غير حساسة لحالة الأحرف.

**س: هل يعمل هذا النهج مع لغات غير الإنجليزية؟**  
ج: المثال يستخدم أنماطًا خاصة بالإنجليزية. للغات أخرى، عدِّل خريطة الاستبدال ومرّر الإعداد المناسب `lang` عند تسجيل المعالج.

**س: كيف يمكن اختبار خطوة ما بعد المعالجة OCR تلقائيًا؟**  
ج: اكتب اختبارات وحدة تُدخل سلاسل مشوشة معروفة إلى `ai.run_postprocessor` وتتحقق من أن المخرجات المصححة تطابق التوقعات.

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## البرنامج الكامل للنسخ السريع

فيما يلي المثال الكامل القابل للتنفيذ. احفظه باسم `ocr_postprocess.py` وشغّله باستخدام `python ocr_postprocess.py`.

```python
# ocr_postprocess.py

# -------------------------------------------------
# Step 1: Simulated raw OCR output
# -------------------------------------------------
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."

# -------------------------------------------------
# Step 2: Define the post‑process OCR function
# -------------------------------------------------
def ocr_correction_processor(text, settings=None):
    """
    Correct common OCR digit‑letter mis‑reads.
    """
    return text.replace("0", "O").replace("1", "I")

# -------------------------------------------------
# Step 3: Mock AI helper that manages processors
# -------------------------------------------------
class AIHelper:
    def __init__(self):
        self.processor = None
        self.settings = {}

    def set_post_processor(self, func, custom_settings=None):
        self.processor = func
        if custom_settings:
            self.settings.update(custom_settings)

    def run_postprocessor(self, text):
        if not self.processor:
            raise RuntimeError("No post‑process OCR function registered.")
        return self.processor(text, self.settings)

# Create an instance of the helper
ai = AIHelper()

# Register the processor
ai.set_post_processor(ocr_correction_processor, custom_settings={"lang": "en"})

# -------------------------------------------------
# Step 4: Execute the post‑process OCR step
# -------------------------------------------------
corrected_text = ai.run_postprocessor(raw_text)

# -------------------------------------------------
# Step 5: Show the result
# -------------------------------------------------
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

عند تشغيل البرنامج سيطبع السلسلة المصححة، مما يُظهر سير عمل **تصحيح أخطاء OCR** بالكامل.

## الخلاصة

أصبح لديك الآن نمط جاهز للاستخدام لتصحيح أخطاء OCR بإضافة مرحلة ما بعد المعالجة OCR إلى خط الأنابيب الخاص بك. يوضح المثال التسجيل، التنفيذ، وسهولة التوسيع لأنماط الأخطاء الإضافية. دمج هذا المقتطف في مشاريع أكبر، عدِّل قواعد الاستبدال لتناسب لغتك، واستمتع بمخرجات OCR أنظف دون الحاجة إلى إعادة تدريب نماذج مكلفة.

**الخطوات التالية**

* استكشف تقنيات **ما بعد معالجة OCR** أخرى مثل التدقيق الإملائي باستخدام `pyspellchecker`.  
* دمج دالة التصحيح مع مرشح ثقة لتعديل الأحرف ذات الثقة المنخفضة فقط.  
* قيّم الأثر على مهام NLP اللاحقة (مثل استخراج الكيانات) لتحديد فائدة تصحيح أخطاء OCR.

برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [How to fix OCR errors with a custom post‑processor in Python](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Fix OCR Errors in Python – Clean OCR Text Guide](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [How to use AsposeAI for OCR post‑processing in Python](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}