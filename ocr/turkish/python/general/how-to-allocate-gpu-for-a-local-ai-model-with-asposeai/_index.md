---
category: general
date: 2026-12-30
description: AsposeAI'de GPU katmanlarını nasıl tahsis edeceğinizi, yerel bir modeli
  nasıl yükleyeceğinizi ve model kuantizasyonunu int8 olarak nasıl ayarlayacağınızı
  öğrenin. AI modeli yapılandırması için adım adım rehber.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: tr
lastmod: 2026-12-30
og_description: GPU katmanlarını nasıl tahsis eder, yerel bir modeli nasıl yüklersiniz
  ve AsposeAI'de int8 kuantizasyonunu nasıl uygularsınız. Sağlam bir AI model yapılandırması
  için bu kapsamlı rehberi izleyin.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: AsposeAI kullanarak yerel bir AI modeli için GPU nasıl tahsis edilir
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
title: AsposeAI ile yerel bir AI modeline GPU nasıl tahsis edilir
url: /tr/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# AsposeAI ile yerel bir AI modeline GPU nasıl tahsis edilir

Yerel bir AI modeli çalıştırırken **how to allocate gpu** ihtiyacınız varsa, bu öğretici tam adımları gösterir. **load local model** dosyalarını nasıl **specify model path** edeceğinizi ve AsposeAI’nin yapılandırma API’si ile **model quantization int8** uygulamayı öğreneceksiniz.

Tam bir çalıştırılabilir örnek üzerinden ilerleyecek, her ayarın neden önemli olduğunu açıklayacak ve GPU bellek sınırları ve CPU’ya geri dönüş gibi yaygın tuzakları ele alacağız. Bu rehberin sonunda, çıkarım için hazır, tamamen yapılandırılmış bir `AsposeAI` örneğine sahip olacaksınız.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* Python 3.9+ (örnek standart Python sözdizimini kullanır)
* AsposeAI Python paketi (`pip install asposeai`) kurulmuş
* CUDA desteği olan uyumlu bir GPU (isteğe bağlı ama hız için önerilir)
* Kullanmak istediğiniz model dosyalarını içeren yerel bir dizin (ör. bir Qwen2 checkpoint)

> **İpucu:** Terminalde `nvidia-smi` komutunu çalıştırarak GPU’nuzun tanınıp tanınmadığını doğrulayın. Komut başarısız olursa, script otomatik olarak tahsis etmediğiniz katmanlar için CPU’ya geri dönecektir.

## Adım 1: Gerekli sınıfları içe aktarın

İlk adım `AsposeAIModelConfig` ve `AsposeAI` sınıflarını içe aktarmaktır. Bu sınıflar `asposeai` modülünde bulunur.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*Neden önemli:* Doğru sınıfları içe aktarmak, model yükleme, GPU tahsisi ve kuantizasyonu kontrol eden yapılandırma nesnesine erişmenizi sağlar.

## Adım 2: AI model yapılandırmasını tanımlayın

Burada bir `AsposeAIModelConfig` örneği oluşturuyoruz. Bu, **ai model configuration** sürecinin çekirdeğidir. Her argüman doğrudan çalışma zamanındaki davranışa karşılık gelir.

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

### Her alanın açıklaması

| Parameter | Purpose | Typical values | Tips |
|-----------|---------|----------------|------|
| **directory_model_path** | **specify model path** yerel klasördeki `*.bin` ve konfigürasyon dosyalarını gösterir. | Mutlak ya da göreli yol | Script farklı bir çalışma dizininden çalıştırıldığında karışıklığı önlemek için mutlak yol kullanın. |
| **hugging_face_repo_id** | Model meta verileri için bir Hugging Face deposuna referans. | `"openai/gpt2"`, `"meta-llama/Llama-2-7b"` | Yerel olarak yüklense bile, eksik tokenizer dosyaları varsa AsposeAI bu repo ID’siyle indirir. |
| **hugging_face_quantization** | **model quantization int8** model boyutunu küçültür ve sınırlı donanımda çıkarımı hızlandırır. | `"int8"`, `"float16"` | `int8` en az bellek kullanır ancak doğrulukta hafif bir düşüşe yol açabilir. |
| **gpu_layers** | **how to allocate gpu** – GPU’da çalıştırılacak transformer katman sayısı. | `0` (sadece CPU) ile toplam katman sayısı arasında | Başlangıçta mütevazı bir sayı (ör. 10‑20) seçin ve GPU bellek sınırına ulaşana kadar artırın. |

> **Neden modelin sadece bir kısmını GPU’ya tahsis ediyorsunuz?**  
> Modeli bölmek, sınırlı VRAM’e sahip GPU’larda büyük modelleri çalıştırmanıza olanak tanır. Kalan katmanlar CPU’da kalır ve bellek taşması hatalarını önler.

## Adım 3: AsposeAI motorunu başlatın

Yapılandırma hazır olduğunda `AsposeAI` motorunu örnekleyin. Bu adım **load local model** dosyalarını sağladığınız yola göre yükler.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

`AsposeAI` oluşturulduğunda şu işlemler yapılır:

1. `directory_model_path` varlığı doğrulanır.
2. Hugging Face’den eksik tokenizer dosyaları indirilir.
3. Model ağırlıklarına `int8` kuantizasyonu uygulanır.
4. İlk `gpu_layers` transformer blokları GPU’ya taşınır (GPU tespit edilirse).

Herhangi bir adım başarısız olursa, AsposeAI açıklayıcı bir istisna fırlatır ve hata ayıklamayı kolaylaştırır.

## Adım 4: Yapılandırmayı doğrulayın (isteğe bağlı ama önerilir)

Yapılandırmayı yazdırmak, GPU tahsisinin başarılı olduğunu ve model dosyalarının doğru konumda olduğunu teyit etmenize yardımcı olur.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**Beklenen çıktı**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

`ai.device.type` `cpu` gösteriyorsa, ya GPU bulunamadı ya da istenen katman sayısı mevcut VRAM’i aşıyor demektir. `gpu_layers` değerini azaltıp tekrar deneyin.

## Adım 5: Hızlı bir çıkarım testi çalıştırın

Motor hazır olduğuna göre, modelin çalıştığını doğrulamak için kısa bir istem (prompt) çalıştırabilirsiniz.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

`generate` çağrısı önce GPU‑hızlandırılmış katmanları, ardından kalan katmanlar için CPU’ya geçerek dengeli bir hız‑doğruluk dengesi sağlar.

## Yaygın kenar durumlarını ele alma

### 1. GPU bellek taşması

`CUDA out of memory` hatası alırsanız, `gpu_layers` değerini düşürün:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. Eksik tokenizer dosyaları

Yerel dizinde tokenizer dosyaları yoksa, AsposeAI `hugging_face_repo_id` ile belirtilen Hugging Face deposundan otomatik olarak indirir. İlk çalıştırmada internet erişiminizin olduğundan emin olun.

### 3. Kuantizasyon formatlarını değiştirme

`int8` kuantizasyonu kabul edilemez bir doğruluk kaybına yol açıyorsa, `float16`’a geçin:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` daha fazla bellek kullanır ancak orijinal modelin hassasiyetini daha iyi korur.

### 4. Sadece CPU‑lu makinelerde çalıştırma

Saf CPU çalıştırması için `gpu_layers` değerini `0` yapın:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

İş akışının geri kalanı değişmez.

## Tam, çalıştırılabilir örnek

Aşağıda `run_asposeai.py` adlı bir dosyaya kopyalayıp yapıştırabileceğiniz tam script yer alıyor. `YOUR_DIRECTORY/qwen2` kısmını model dosyalarınızın gerçek yolu ile değiştirin.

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

Scripti çalıştırın:

```bash
python run_asposeai.py
```

Yapılandırma özetini ve ardından kısa bir AI‑tarafından üretilen yanıtı görmelisiniz.

## Sonuç

Bu kılavuz, AsposeAI modelini yapılandırırken **how to allocate gpu** kaynaklarını nasıl yöneteceğinizi, **load local model** dosyalarını nasıl **specify model path** edeceğinizi ve **model quantization int8** uygulamayı gösterdi. `gpu_layers` ve `hugging_face_quantization` ayarlarını değiştirerek, donanımınıza uygun hız, bellek kullanımı ve doğruluk dengesini ince ayar yapabilirsiniz.

### Sırada ne var?

* Daha büyük modelleri keşfedin ve farklı `gpu_layers` değerleriyle deney yapın.
* Daha yüksek hassasiyet için diğer kuantizasyon şemalarını (`float16`, `bfloat16`) deneyin.
* `AsposeAI` motorunu FastAPI veya Flask kullanarak bir web servisine entegre edin.
* Toplu çıkarım ve akış çıktıları gibi AsposeAI’nin gelişmiş ayarlarını inceleyin.

Örneği kendi projelerinize uyarlamaktan çekinmeyin, iyi kodlamalar!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve ilgili konuları kapsayan tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [Create AsposeAI Model Config – Step‑by‑Step Guide](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Set Model Directory in AsposeAI – Complete Guide](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Run model on GPU with Aspose OCR – Step‑by‑Step Guide](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}