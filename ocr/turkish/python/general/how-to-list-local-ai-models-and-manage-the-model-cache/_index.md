---
category: general
date: 2026-12-03
description: Yerel AI modellerini listelemeyi, model depolama yolunu almayı ve AI
  motorunun başlatıldığını birkaç basit adımda doğrulamayı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- list local ai models
- retrieve model storage path
- check AI engine initialization
- ai model cache management
- list cached ai models
language: tr
lastmod: 2026-12-03
og_description: Yerel AI modellerini hızlı ve güvenli bir şekilde listeleyin. Bu öğreticide
  model depolama yolunu nasıl alacağınızı, motorun hazır olup olmadığını nasıl doğrulayacağınızı
  ve boş bir önbelleği nasıl yöneteceğinizi gösteriyoruz.
og_image_alt: Python console output displaying cached AI models and storage path
og_title: Yerel AI modellerini listeleme – adım adım tam rehber
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  headline: How to list local AI models and manage the model cache
  type: TechArticle
- description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  name: How to list local AI models and manage the model cache
  steps:
  - name: Prerequisites
    text: '* Python 3.8 or newer. * The `ai` package (replace with the actual library
      name you use). * Basic familiarity with running Python scripts.'
  - name: Why this matters
    text: '* **Visibility:** Knowing which models are present helps you avoid loading
      unnecessary files. * **Debugging:** If a model you expect is missing, you can
      spot the issue instantly.'
  - name: Why you need the path
    text: '* **Manual inspection:** Open the folder in a file explorer to verify file
      integrity. * **Custom cleanup:** Scripts can delete old versions or move files
      to a backup location.'
  - name: What happens if the engine isn’t ready?
    text: 'If `is_initialized()` returns `False`, you typically need to call an initialization
      routine (the exact name varies by SDK). Example:'
  - name: Expected output
    text: 'When the script runs on a system with two cached models (`gpt‑mini`, `bert‑base`)
      and a valid storage directory, you’ll see something like:'
  type: HowTo
tags:
- AI
- Python
- Model management
title: Yerel AI modellerini listeleme ve model önbelleğini yönetme
url: /tr/python/general/how-to-list-local-ai-models-and-manage-the-model-cache/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Yerel AI modellerini listeleme ve model önbelleğini yönetme

Eğer **yerel AI modellerini listelemeniz** gerekiyorsa, bu kılavuz önbelleği incelemenin, modellerin saklandığı klasörü bulmanın ve AI motorunun çalışmaya hazır olduğunu doğrulamanın güvenilir bir yolunu gösterir. Geliştirme ortamını hata ayıklıyor olun ya da model kullanılabilirliğini raporlayan bir araç geliştiriyor olun, aşağıdaki adımlar ihtiyacınız olan her şeyi kapsar.

Bu öğreticide model depolama yolunu nasıl alacağınızı, AI motoru başlatmasını nasıl kontrol edeceğinizi ve önbellekte model bulunmadığında nasıl hareket edeceğinizi öğreneceksiniz. Öğretici, `ai` SDK'sının kurulu olduğunu ve temel bir Python ortamına sahip olduğunuzu varsayar.

## Bu öğreticide neler ele alınır

* Önbelleğe alınmış modellerin listesini almak için `ai.list_local()` nasıl çağrılır.  
* Model depolama için kullanılan dizini keşfetmek için `ai.get_local_path()` nasıl kullanılır.  
* Motor durumunu `ai.is_initialized()` ile nasıl doğrularsınız.  
* Boş önbellek ve başlatılmamış motor için kenar durumları yönetimi.  
* Temiz bir AI model önbelleği sürdürmek için pratik ipuçları.

### Önkoşullar

* Python 3.8 ve üzeri.  
* `ai` paketi (kullandığınız gerçek kütüphane adıyla değiştirin).  
* Python betikleri çalıştırma konusunda temel bilgi.

> **Pro tip:** SDK'nızı güncel tutun (`pip install --upgrade ai`) böylece en yeni önbellek‑yönetim özelliklerine sahip olursunuz.

## Adım 1: SDK'yı içe aktarın ve bir `ai` istemcisi oluşturun

İlk olarak, SDK'yı içe aktarın ve önbellek‑ile ilgili yöntemleri sağlayan istemci nesnesini örnekleyin. Tam içe aktarma adı kütüphanenize bağlıdır; aşağıdaki örnek genel bir `ai` modülü kullanır.

```python
# Step 1: Set up the AI client
from ai_sdk import ai  # Replace `ai_sdk` with the actual package name

# Optional: configure logging for easier debugging
import logging
logging.basicConfig(level=logging.INFO)
```

`ai` nesnesi artık ihtiyacımız olan fonksiyonları sunar: `list_local()`, `get_local_path()` ve `is_initialized()`.

## Adım 2: Yerel olarak önbelleğe alınmış tüm AI modellerini listeleyin

`ai.list_local()` çağrısı, diskte saklanan her modelin tanımlayıcısını içeren bir Python listesi döndürür. Bu, **yerel AI modellerini listeleme** işleminin çekirdeğidir.

```python
# Step 2: List all locally cached AI models
models = ai.list_local()
print("Cached models:", models)
```

### Neden önemli

* **Görünürlük:** Hangi modellerin mevcut olduğunu bilmek, gereksiz dosyaları yüklemenizi önler.  
* **Hata ayıklama:** Beklediğiniz bir model eksikse, sorunu anında fark edebilirsiniz.

#### Boş önbellek yönetimi

Hiç model önbelleğe alınmamışsa, `list_local()` boş bir liste döndürür. Buna göre hareket edebilirsiniz:

```python
if not models:
    print("No AI models are cached locally.")
else:
    print(f"{len(models)} model(s) found in the cache.")
```

## Adım 3: Model depolama için kullanılan klasör yolunu alın

Depolama konumu, SDK'nın model dosyalarını yazdığı yerdir. Mutlak dizin yolunu elde etmek için `ai.get_local_path()` kullanın.

```python
# Step 3: Get the folder path used for model storage
model_path = ai.get_local_path()
print("Model storage path:", model_path)
```

### Neden bu yola ihtiyacınız var

* **Manuel inceleme:** Dosya bütünlüğünü doğrulamak için klasörü bir dosya gezginiyle açın.  
* **Özel temizlik:** Betikler eski sürümleri silebilir veya dosyaları bir yedek konumuna taşıyabilir.

#### Dizin varlığını doğrulama

SDK genellikle dizinin var olduğunu garanti eder, yine de iki kez kontrol edebilirsiniz:

```python
import os

if os.path.isdir(model_path):
    print("Storage directory is valid.")
else:
    print("Warning: storage directory does not exist.")
```

## Adım 4: AI motorunun ve modelin hazır olduğunu doğrulayın

Çıkarım yapmaya çalışmadan önce, motorun `ai.is_initialized()` ile başlatıldığını onaylayın. Bu adım **AI motoru başlatma kontrolü** gereksinimini karşılar.

```python
# Step 4: Verify that the AI engine and model are ready
if ai.is_initialized():
    print("AI engine ready")
else:
    print("AI engine not initialized – call ai.initialize() first.")
```

### Motor hazır değilse ne olur?

`is_initialized()` `False` döndürürse, genellikle bir başlatma prosedürü çağırmanız gerekir (tam ad SDK'ya göre değişir). Örnek:

```python
if not ai.is_initialized():
    ai.initialize()  # Adjust parameters as needed
    print("AI engine has been initialized.")
```

## Adım 5: Adımları tek bir yardımcı betikte birleştirin

Aşağıda, önceki tüm adımları içeren, hata yönetimi ekleyen ve öz bir özet yazdıran tam, çalıştırılabilir bir betik bulunur.

```python
"""
Complete utility to list local AI models, show the storage path,
and verify engine readiness.
"""

from ai_sdk import ai  # Replace with your actual SDK import
import os
import logging

logging.basicConfig(level=logging.INFO)

def main():
    # Retrieve cached models
    try:
        models = ai.list_local()
    except Exception as e:
        logging.error(f"Failed to list models: {e}")
        return

    # Display models
    if models:
        logging.info(f"Cached models ({len(models)}): {models}")
    else:
        logging.info("No AI models are cached locally.")

    # Show storage path
    try:
        model_path = ai.get_local_path()
        logging.info(f"Model storage path: {model_path}")
    except Exception as e:
        logging.error(f"Could not retrieve storage path: {e}")
        return

    # Verify directory existence
    if os.path.isdir(model_path):
        logging.info("Storage directory is valid.")
    else:
        logging.warning("Storage directory does not exist; creating it now.")
        try:
            os.makedirs(model_path, exist_ok=True)
            logging.info("Directory created.")
        except Exception as e:
            logging.error(f"Failed to create directory: {e}")
            return

    # Check engine initialization
    if ai.is_initialized():
        logging.info("AI engine ready for inference.")
    else:
        logging.info("AI engine not initialized – attempting initialization.")
        try:
            ai.initialize()  # Adjust according to SDK docs
            logging.info("AI engine successfully initialized.")
        except Exception as e:
            logging.error(f"Engine initialization failed: {e}")

if __name__ == "__main__":
    main()
```

### Beklenen çıktı

İki önbelleğe alınmış model (`gpt‑mini`, `bert‑base`) ve geçerli bir depolama dizini olan bir sistemde betik çalıştırıldığında aşağıdakine benzer bir çıktı görürsünüz:

```
INFO:root:Cached models (2): ['gpt-mini', 'bert-base']
INFO:root:Model storage path: /home/user/.ai/models
INFO:root:Storage directory is valid.
INFO:root:AI engine ready for inference.
```

Önbellek boşsa, ilk satır `INFO:root:No AI models are cached locally.` şeklinde olur. Betik yine de depolama yolunu raporlar ve motor başlatma girişiminde bulunur.

## Yaygın sorular ve kenar durumlar

| Soru | Cevap |
|----------|--------|
| **`list_local()` bir istisna fırlatırsa ne olur?** | Gösterildiği gibi çağrıyı bir `try/except` bloğuna sarın, hatayı kaydedin ve betiğin çökmesini önleyin. |
| **Listeyi model tipine göre filtreleyebilir miyim?** | Ham liste model tanımlayıcılarını içerir; örneğin `[m for m in models if m.startswith('gpt')]` gibi Python liste anlama ifadeleri uygulayabilirsiniz. |
| **Önbelleği nasıl temizlerim?** | `get_local_path()` tarafından döndürülen dizin içindeki dosyaları silin. Motorun o modelleri o anda kullanmadığından emin olun. |
| **Depolama yolu platforma bağlı mı?** | Evet. Windows'ta genellikle `%APPDATA%\ai\models`; Linux/macOS'ta ise `$HOME/.ai/models` olur. SDK bunu sizin için soyutlar. |
| **Motor hiç başlatılamazsa ne yapmalıyım?** | Gerekli yerel kütüphanelerin kurulu olduğunu ve donanımınızın SDK gereksinimlerini (ör. GPU hızlandırma için CUDA) karşıladığını doğrulayın. |

## Sonuç

Artık **yerel AI modellerini listeleme**, **model depolama yolunu alma** ve çıkarım yapmadan önce **AI motoru başlatma kontrolü** gerçekleştirme konusunda bilgi sahibisiniz. Boş önbellekleri yöneterek, dizinleri doğrulayarak ve gerektiğinde motoru başlatarak AI iş akışınızı sağlam ve üretim kullanıma hazır tutarsınız.

İleriki adımlar şunları içerebilir:

* Model yaşına göre önbellek temizliğini otomatikleştirme (**ai model cache management**).  
* Eksik modelleri talep üzerine indirmek için betiği genişletme.  
* Birden fazla sunucuda model sağlığını raporlayan daha büyük bir izleme panosuna yardımcı programı entegre etme.

Betik'i ortamınıza göre uyarlamaktan, ek SDK özelliklerini denemekten ve toplulukla iyileştirmelerinizi paylaşmaktan çekinmeyin!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanıza ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [How to Display Info – List Local Models, Name, Size, Last Used](/ocr/english/python/general/how-to-display-info-list-local-models-name-size-last-used/)
- [list cached models – how to view cache folder and show cache directory](/ocr/english/python/general/list-cached-models-how-to-view-cache-folder-and-show-cache-d/)
- [how to delete files in Python – clear model cache tutorial](/ocr/english/python/general/how-to-delete-files-in-python-clear-model-cache-tutorial/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}