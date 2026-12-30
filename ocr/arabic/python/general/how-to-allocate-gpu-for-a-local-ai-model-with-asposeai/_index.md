---
category: general
date: 2026-12-30
description: تعلم كيفية تخصيص طبقات GPU، وتحميل نموذج محلي، وتعيين تقليل دقة النموذج
  إلى int8 في AsposeAI. دليل خطوة بخطوة لتكوين نموذج الذكاء الاصطناعي.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: ar
lastmod: 2026-12-30
og_description: كيفية تخصيص طبقات GPU، تحميل نموذج محلي، وتطبيق تقليل الدقة إلى int8
  في AsposeAI. اتبع هذا الدليل الكامل لتكوين نموذج AI قوي.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: كيفية تخصيص وحدة معالجة الرسومات لنموذج ذكاء اصطناعي محلي باستخدام AsposeAI
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  headline: How to allocate GPU for a local AI model with AsposeAI
  type: TechArticle
- description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  name: How to allocate GPU for a local AI model with AsposeAI
  steps:
  - name: Explanation of each field
    text: '| Parameter | Purpose | Typical values | Tips | |-----------|---------|----------------|------|
      | **directory_model_path** | **specify model path** to a local folder containing
      `*.bin` and config files. | Absolute or relative path | Use an absolute path
      to avoid confusion when the script runs from a'
  - name: 1. GPU memory overflow
    text: 'If you see an error like `CUDA out of memory`, lower the `gpu_layers` value:'
  - name: 2. Missing tokenizer files
    text: When the local directory lacks tokenizer files, AsposeAI automatically downloads
      them from the Hugging Face repo identified by `hugging_face_repo_id`. Ensure
      you have internet access the first time you run the script.
  - name: 3. Switching quantization formats
    text: 'If `int8` quantization leads to unacceptable accuracy loss, switch to `float16`:'
  - name: 4. Running on CPU‑only machines
    text: 'Set `gpu_layers` to `0` to force a pure CPU execution:'
  - name: What’s next?
    text: '* Explore larger models and experiment with different `gpu_layers` values.
      * Try other quantization schemes (`float16`, `bfloat16`) for higher precision.
      * Integrate the `AsposeAI` engine into a web service using FastAPI or Flask.
      * Review AsposeAI’s advanced settings such as batch inference and str'
  type: HowTo
tags:
- AsposeAI
- GPU
- Model loading
- Quantization
title: كيفية تخصيص وحدة معالجة الرسومات لنموذج AI محلي باستخدام AsposeAI
url: /ar/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تخصيص GPU لنموذج AI محلي باستخدام AsposeAI

إذا كنت بحاجة إلى **كيفية تخصيص GPU** عند تشغيل نموذج AI محليًا، فإن هذا الدليل يوضح لك الخطوات الدقيقة. ستتعلم كيفية **تحميل نموذج محلي**، **تحديد مسار النموذج**، وتطبيق **تقليل حجم النموذج int8** باستخدام واجهة إعدادات AsposeAI.

سنستعرض مثالًا كاملاً قابلًا للتنفيذ، نشرح لماذا كل إعداد مهم، ونتناول المشكلات الشائعة مثل حدود ذاكرة GPU والعودة إلى التنفيذ على CPU. في نهاية هذا الدليل ستحصل على نسخة مكوَّنة بالكامل من `AsposeAI` جاهزة للاستدلال.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* Python 3.9+ (يستخدم المثال بنية Python القياسية)
* حزمة AsposeAI للـ Python مثبتة (`pip install asposeai`)
* GPU متوافق يدعم CUDA (اختياري لكن يُنصح به للسرعة)
* دليل محلي يحتوي على ملفات النموذج التي تريد استخدامها (مثل نقطة تفتيش Qwen2)

> **نصيحة احترافية:** تحقق من أن GPU الخاص بك مُعترف به عبر تشغيل `nvidia-smi` في الطرفية. إذا فشل الأمر، سيعود السكربت تلقائيًا إلى CPU للطبقات التي لم تخصصها.

## الخطوة 1: استيراد الفئات المطلوبة

الخطوة الأولى هي استيراد `AsposeAIModelConfig` و `AsposeAI`. هاتان الفئتان موجودتان في وحدة `asposeai`.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*لماذا هذا مهم:* استيراد الفئات الصحيحة يمنحك الوصول إلى كائن الإعدادات الذي يتحكم في تحميل النموذج، تخصيص GPU، وتقليل الحجم.

## الخطوة 2: تعريف إعدادات نموذج AI

هنا نقوم بإنشاء نسخة من `AsposeAIModelConfig`. هذه هي جوهر عملية **إعداد نموذج AI**. كل وسيط يطابق سلوكًا في وقت التشغيل مباشرة.

```python
# Step 2: Define the AI model configuration
config = AsposeAIModelConfig(
    # 1️⃣ Specify the folder that holds the model files on disk
    directory_model_path="YOUR_DIRECTORY/qwen2",

    # 2️⃣ Identify the model on Hugging Face (used for metadata lookup)
    hugging_face_repo_id="openai/gpt2",

    # 3️⃣ Choose int8 quantization to shrink memory footprint
    hugging_face_quantization="int8",

    # 4️⃣ Allocate the first 20 transformer layers to the GPU
    gpu_layers=20
)
```

### شرح كل حقل

| المعامل | الغرض | القيم النموذجية | ملاحظات |
|-----------|---------|----------------|------|
| **directory_model_path** | **تحديد مسار النموذج** إلى مجلد محلي يحتوي على ملفات `*.bin` وملفات الإعداد. | مسار مطلق أو نسبي | استخدم مسارًا مطلقًا لتجنب الالتباس عندما يُشغَّل السكربت من دليل عمل مختلف. |
| **hugging_face_repo_id** | إشارة إلى مستودع Hugging Face لبيانات النموذج الوصفية. | `"openai/gpt2"`، `"meta-llama/Llama-2-7b"` | حتى عند التحميل محليًا، يساعد معرف المستودع AsposeAI في جلب ملفات الـ tokenizer إذا كانت مفقودة. |
| **hugging_face_quantization** | **تقليل حجم النموذج int8** يقلل من حجم النموذج ويسرّع الاستدلال على الأجهزة المحدودة. | `"int8"`، `"float16"` | `int8` يقدّم أصغر استهلاك للذاكرة لكنه قد يؤثر قليلًا على الدقة. |
| **gpu_layers** | **كيفية تخصيص GPU** – عدد طبقات الـ transformer التي ستعمل على الـ GPU. | `0` (CPU فقط) حتى عدد الطبقات الكلي | ابدأ بعدد معتدل (مثلاً 10‑20) وزد تدريجيًا حتى تصل إلى حدود ذاكرة GPU. |

> **لماذا نخصص جزءًا فقط من النموذج إلى GPU؟**  
> تقسيم النموذج يتيح لك تشغيل نماذج كبيرة على GPUs ذات VRAM محدود. تبقى الطبقات المتبقية على CPU، مما يمنع حدوث أعطال نفاد الذاكرة.

## الخطوة 3: تهيئة محرك AsposeAI

بعد إعداد التكوين، أنشئ محرك `AsposeAI`. هذه الخطوة **تحميل نموذج محلي** بناءً على المسار الذي قدمته.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

عند إنشاء `AsposeAI`، يتم:

1. التحقق من وجود `directory_model_path`.
2. تحميل أي ملفات tokenizer مفقودة من Hugging Face.
3. تطبيق تقليل الحجم `int8` على أوزان النموذج.
4. نقل أول `gpu_layers` من كتل الـ transformer إلى الـ GPU (إذا تم اكتشاف GPU).

إذا فشل أي خطوة، يرفع AsposeAI استثناءً وصفيًا، مما يجعل عملية التصحيح مباشرة.

## الخطوة 4: التحقق من الإعدادات (اختياري لكن يُنصح به)

طباعة الإعدادات تساعدك على التأكد من نجاح تخصيص GPU وأن ملفات النموذج موجودة في المكان الصحيح.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**الناتج المتوقع**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

إذا أظهر `ai.device.type` القيمة `cpu`، فإما أن لا GPU تم اكتشافه أو أن عدد الطبقات المطلوب يتجاوز الذاكرة المتاحة. قلل `gpu_layers` وأعد المحاولة.

## الخطوة 5: تشغيل اختبار استدلال سريع

الآن بعد أن أصبح المحرك جاهزًا، يمكنك تشغيل موجه قصير للتأكد من عمل النموذج.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

يستخدم استدعاء `generate` الطبقات المسرَّعة بالـ GPU أولًا، ثم يعود إلى CPU للطبقات المتبقية، ما يوفّر توازنًا بين السرعة والدقة.

## التعامل مع الحالات الطرفية الشائعة

### 1. تجاوز ذاكرة GPU

إذا ظهرت رسالة خطأ مثل `CUDA out of memory`، قلل قيمة `gpu_layers`:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. ملفات tokenizer مفقودة

عندما يفتقر الدليل المحلي إلى ملفات tokenizer، يقوم AsposeAI بتنزيلها تلقائيًا من مستودع Hugging Face المحدد بـ `hugging_face_repo_id`. تأكد من وجود اتصال إنترنت في المرة الأولى التي تشغّل فيها السكربت.

### 3. تغيير صيغة التقليل

إذا أدى تقليل `int8` إلى فقدان دقة غير مقبول، غيّر إلى `float16`:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` يستهلك ذاكرة أكبر لكنه يحافظ على جزء أكبر من دقة النموذج الأصلية.

### 4. التشغيل على أجهزة لا تدعم GPU

عيّن `gpu_layers` إلى `0` لإجبار التنفيذ على CPU فقط:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

بقية سير العمل تظل دون تغيير.

## مثال كامل قابل للتنفيذ

فيما يلي السكربت الكامل الذي يمكنك نسخه ولصقه في ملف باسم `run_asposeai.py`. استبدل `YOUR_DIRECTORY/qwen2` بالمسار الفعلي لملفات النموذج الخاصة بك.

```python
# run_asposeai.py
# Complete example: allocate GPU, load a local model, and use int8 quantization.

from asposeai import AsposeAIModelConfig, AsposeAI

# -------------------------------------------------
# 1️⃣ Define the configuration
# -------------------------------------------------
config = AsposeAIModelConfig(
    directory_model_path="YOUR_DIRECTORY/qwen2",   # Local folder with model binaries
    hugging_face_repo_id="openai/gpt2",           # Repo ID for tokenizer metadata
    hugging_face_quantization="int8",             # Apply int8 quantization
    gpu_layers=20                                 # Allocate first 20 layers to GPU
)

# -------------------------------------------------
# 2️⃣ Create the AI engine
# -------------------------------------------------
ai = AsposeAI(config)

# -------------------------------------------------
# 3️⃣ Verify the setup (optional)
# -------------------------------------------------
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)

# -------------------------------------------------
# 4️⃣ Test inference
# -------------------------------------------------
prompt = "Why does allocating GPU layers speed up model inference?"
response = ai.generate(prompt, max_tokens=60)

print("\nAI response:")
print(response)
```

تشغيل السكربت:

```bash
python run_asposeai.py
```

ستظهر لك ملخص الإعدادات متبوعًا بإجابة مختصرة تم توليدها بواسطة AI.

## الخلاصة

يُظهر هذا الدليل **كيفية تخصيص GPU** عند إعداد نموذج AsposeAI، وكيفية **تحميل نموذج محلي**، **تحديد مسار النموذج**، وتطبيق **تقليل حجم النموذج int8**. من خلال تعديل `gpu_layers` و `hugging_face_quantization`، يمكنك ضبط التوازن بين السرعة، استهلاك الذاكرة، والدقة وفقًا لمواصفات جهازك.

### ما الخطوة التالية؟

* استكشف نماذج أكبر وجرب قيمًا مختلفة لـ `gpu_layers`.
* جرّب صيغ تقليل أخرى (`float16`، `bfloat16`) للحصول على دقة أعلى.
* دمج محرك `AsposeAI` في خدمة ويب باستخدام FastAPI أو Flask.
* راجع إعدادات AsposeAI المتقدمة مثل الاستدلال الدفعي وتدفق المخرجات.

لا تتردد في تعديل المثال ليتناسب مع مشاريعك، ونتمنى لك برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم استعراضها في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Create AsposeAI Model Config – Step‑by‑Step Guide](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Set Model Directory in AsposeAI – Complete Guide](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Run model on GPU with Aspose OCR – Step‑by‑Step Guide](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}