---
category: general
date: 2026-12-30
description: Python'da bir post‑işlem OCR adımı ekleyerek OCR hatalarını hızlıca düzeltin.
  Bu kılavuz, yaygın yanlış okumaları düzelten minimal bir betiği gösterir.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: tr
lastmod: 2026-12-30
og_description: Kısa bir Python betiğiyle OCR hatalarını düzeltin. OCR sonuçlarını
  işleyerek yanlış okumalardan arındırmayı ve doğruluğu artırmayı öğrenin.
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: Python'da bir son‑işlem OCR betiği ile OCR hatalarını düzeltin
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
title: Post‑process OCR betiği kullanarak OCR hatalarını nasıl düzeltiriz
url: /tr/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# OCR hatalarını bir post‑process OCR betiği ile nasıl düzeltilir

OCR hatalarını düzeltmeniz gerekiyorsa, küçük bir post‑process OCR adımı gürültülü metni temiz, okunabilir bir çıktıya dönüştürebilir. Bu öğretici, tipik rakam‑harf karışıklıklarını otomatik olarak değiştiren tam bir Python örneği üzerinden sizi yönlendirecek.

Ham OCR metnini nasıl elde edeceğinizi, bir post‑process OCR işlevi oluşturmayı, bunu bir yardımcı nesneye kaydetmeyi ve işleyiciyi çalıştırarak düzeltilmiş metni almayı göreceksiniz. Sonunda bu deseni herhangi bir OCR hattına entegre edebileceksiniz.

## Ne oluşturacaksınız

* Yaygın rakam‑harf değişimlerini düzelten yeniden kullanılabilir bir `ocr_correction_processor`.  
* `ai` yardımcı nesnesiyle işleyicinin kaydedilmesi, böylece çağrılar arasında yeniden kullanılabilmesi.  
* Örnek bir dize üzerinde post‑process OCR adımının yürütülmesi ve temizlenmiş bir sonuç üretilmesi.

### Önkoşullar

* Python 3.7+ yüklü.  
* Ham metin döndüren bir OCR kütüphanesi (ör. Tesseract, Azure OCR, Google Vision).  
* Projenizdeki `ai` yardımcı nesnesi – kodun `set_post_processor` ve `run_postprocessor` metodlarını sunduğunu varsayar.

Düzeltme mantığı için harici paketler gerekmez.

## Adım 1: Düzeltme gerektiren ham OCR metnini elde edin

Gerçek bir uygulamada OCR motoru, “0” harfi “O” yerine veya “1” harfi “I” yerine gibi rakam‑harf karışıklıkları içerebilen bir dize döndürür. Demonstrasyon için sabit bir örnek kullanalım:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

`raw_text` değişkeni, normalde bir OCR hizmetinden alacağınız işlenmemiş sonucu temsil eder.

## Adım 2: Bir post‑process OCR işlevi tanımlayın

Çözümün çekirdeği, en sık yapılan hataları değiştiren küçük bir işlevdir. Daha sonra ek desenleri işlemek için genişletebilirsiniz.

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

**Neden bu çalışıyor:** OCR motorları genellikle “0” rakamını büyük “O” harfiyle, “1” rakamını büyük “I” harfiyle karıştırır. Belirli bir değişim uygulayarak, tam bir dil modeli gerektirmeden amaçlanan harfleri geri kazanırız.

## Adım 3: Post‑process OCR işlevini AI yardımcı nesnesiyle kaydedin

Çoğu proje, boru hatlarını yöneten bir yardımcı nesne sunar. İşlevi kaydetmek, kodun geri kalanının tek bir API üzerinden ona erişmesini sağlar.

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*`custom_settings` argümanı isteğe bağlıdır; işlemcinin daha sonra ihtiyaç duyabileceği dil ipuçları veya diğer bayrakları burada saklayabilirsiniz.*

## Adım 4: Ham sonuç üzerinde post‑process OCR adımını çalıştırın

Şimdi kaydedilen işlemciyi çağırın. Yardımcı, ham metni `ocr_correction_processor`a yönlendirir ve temizlenmiş sürümü döndürür.

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**Beklenen çıktı**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

Her “1” harfinin “I”, “0” harfinin ise “O” olarak değiştiğini, geri kalan dizenin ise dokunulmadığını görebilirsiniz.

## Adım 5: Post‑process OCR mantığını genişletin (isteğe bağlı)

Gerçek dünyadaki OCR hataları şunları içerir:

| Yanlış okuma | Değiştirme |
|--------------|------------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (küçük L) → `I` | `text.replace("l", "I")` |

Ek `replace` çağrıları zincirleyebilir veya desen‑tabanlı düzeltmeler için düzenli ifadeler kullanabilirsiniz:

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

Daha fazla kapsama ihtiyacınız varsa `advanced_ocr_correction`ı aynı şekilde kaydedin.

## Yaygın sorular ve sorun giderme

**S: OCR çıktısı hem büyük hem de küçük harf hataları içerirse ne yapmalıyım?**  
C: İşlemciyi küçük harf varyantlarını (`text.replace("0", "o")` vb.) ele alacak şekilde genişletin veya büyük/küçük harfe duyarsız düzenli ifadeler kullanın.

**S: Bu yaklaşım İngilizce dışı dillerde işe yarar mı?**  
C: Örnek, İngilizce‑özel desenler kullanır. Diğer diller için değiştirme haritasını ayarlayın ve işlemciyi kaydederken uygun `lang` ayarını geçin.

**S: Post‑process OCR adımını otomatik olarak nasıl test edebilirim?**  
C: Bilinen gürültülü dizeleri `ai.run_postprocessor`a besleyen birim testleri yazın ve düzeltilmiş çıktının beklentileri karşıladığını doğrulayın.

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## Hızlı kopyala‑yapıştır için tam betik

Aşağıda çalıştırılabilir tam örnek yer alıyor. `ocr_postprocess.py` olarak kaydedin ve `python ocr_postprocess.py` ile çalıştırın.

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

Betik çalıştırıldığında düzeltilmiş dize yazdırılır ve tam bir **OCR hatalarını düzelt** iş akışı gösterilir.

## Sonuç

Artık bir post‑process OCR aşaması ekleyerek OCR hatalarını nasıl düzelteceğinize dair kullanıma hazır bir deseniniz var. Örnek, kaydetme, yürütme ve ek hata desenleri için kolay genişletmeyi gösteriyor. Bu kod parçacığını daha büyük projelere entegre edin, değiştirme kurallarını dilinize uyarlayın ve modelleri yeniden eğitmenin maliyetine girmeden daha temiz OCR çıktılarının keyfini çıkarın.

**Sonraki adımlar**

* `pyspellchecker` ile imla denetimi gibi diğer **post process OCR** tekniklerini keşfedin.  
* Düzeltme işlevini bir güven puanı filtresiyle birleştirerek yalnızca düşük güvenilir karakterleri düzenleyin.  
* Düzeltmenin aşağı akış NLP görevlerine (ör. varlık çıkarımı) etkisini ölçerek OCR hatalarını düzeltmenin faydasını nicel olarak ortaya koyun.

Kodlamanın keyfini çıkarın!

## Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanıza ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [Python’da özel bir post‑processor ile OCR hatalarını nasıl düzeltirsiniz](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Python’da OCR Hatalarını Düzelt – Temiz OCR Metin Kılavuzu](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [Python’da OCR post‑processing için AsposeAI nasıl kullanılır](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}