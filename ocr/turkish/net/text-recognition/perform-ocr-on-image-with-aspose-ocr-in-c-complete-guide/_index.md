---
category: general
date: 2026-12-18
description: Aspose.OCR kullanarak C#'ta görüntüde OCR gerçekleştirin. Görüntüden
  metin nasıl çıkarılır, görüntüyü metne nasıl dönüştürülür ve PNG dosyalarından metin
  nasıl tanınır öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: tr
lastmod: 2026-12-18
og_description: Aspose.OCR kullanarak C#'de görüntüde OCR gerçekleştirin. Bu öğreticide,
  görüntüden metin çıkarmayı, görüntüyü metne dönüştürmeyi ve PNG dosyalarından metin
  okumayı öğrenirsiniz.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Aspose.OCR ile Görüntüde OCR Yapın – Adım Adım C# Rehberi
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: Aspose.OCR ile C#'ta Görüntüde OCR Yapma – Tam Kılavuz
url: /tr/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Resim üzerinde OCR gerçekleştirme Aspose.OCR ile C# – tam kılavuz

Bir .NET projesinde **perform OCR on image** dosyalarına ihtiyacınız varsa, bu kılavuz size hazır‑çalıştır bir çözüm sunar. Aspose.OCR kullanarak **extract text from image**, **convert image to text** ve **recognize text from PNG** varlıklarını sadece birkaç satır C# kodu ile yapabilirsiniz.

Tam bir uçtan‑uca örnek göreceksiniz; bu örnek bir Kiril dili modülünü yükler, PNG resmini motorun içine verir ve tanınan dizeyi konsola yazdırır. Harici hizmetler yok, gizli yapılandırma yok—sadece kopyalayıp yapıştırıp çalıştırabileceğiniz kod.

Kılavuzun sonunda, desteklenen herhangi bir formatta **read text from image** dosyalarından metin okuyabilecek ve sonucu kendi uygulamalarınıza entegre edebileceksiniz.

---

## İhtiyacınız olanlar

| Gereksinim | Sebep |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR, .NET Standard 2.0+ hedefler, bu yüzden .NET 6+ en iyi çalışma zamanı deneyimini sağlar |
| Visual Studio 2022 (or any C# IDE) | Örneği derlemek ve hata ayıklamak için |
| Aspose.OCR NuGet package | `OcrEngine` sınıfını ve dil desteğini sağlar |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | **recognize text from PNG** ve **read text from image** gösterir |

Paketi komut satırından yükleyin:

```bash
dotnet add package Aspose.OCR
```

---

## Adım 1 – OCR motorunu oluşturma ve yapılandırma

İlk adım OCR motorunu örneklemektir. Bu nesne, dil seçimi ve görüntü işleme gibi tanıma için gereken tüm yapılandırmayı içerir.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Pro tip:** Bir döngüde birden çok görüntü işleyecekseniz, aynı `OcrEngine` örneğini tutun ve çağrılar arasında yalnızca `Image` özelliğini değiştirin. Bu, dil verilerinin tekrar tekrar yeniden yüklenmesinin getirdiği yükü önler.

---

## Adım 2 – Dil modülünü seçme

Aspose.OCR 60'tan fazla dili destekler. Doğru sonuçlar elde etmek için motorun hangi dil(ler)i bekleyeceğini belirtmelisiniz. Modern API, ayrı bir `LoadModule` yöntemi yerine `Language` özelliğini kullanır.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Görüntü birden çok dil içeriyorsa, karakterlerin çoğunluğunu kapsayan dili atayın; Aspose.OCR karışık yazı tiplerini otomatik olarak işleyebilir.

---

## Adım 3 – Kaynak görüntüyü yükleme

OCR motoru, Aspose.OCR tarafından sağlanan `Image` sınıfı ile çalışır. JPEG, BMP, PNG, TIFF ve birçok diğer formatı yükleyebilirsiniz. Burada, projenin `Resources` klasöründe bulunan bir PNG dosyasını yüklüyoruz.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Common error:** Doğru göreli yolu unutmak `FileNotFoundException` hatasına yol açar. Gösterildiği gibi `Path.Combine` kullanmak bu sorunu önler.

---

## Adım 4 – Tanıma sürecini çalıştırma

`Recognize()` çağrısı OCR hattını başlatır. Metin başarıyla algılandığında `true` döner.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

`success` `false` ise, tanılayıcı bilgileri `OcrResult` nesnesinden alabilirsiniz.

---

## Adım 5 – Tanınan dizeyi çıktı olarak verme

Tanıma başarılı olduğunda, sonucun `Text` özelliği çıkarılan karakterleri içerir. Bu, **convert image to text** gereksinimini karşılar.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### Beklenen konsol çıktısı

```
Recognized text:
Привет мир!
```

Tam çıktı, `sample_cyrillic.png` içeriğine bağlıdır. Görüntü İngilizce metin içeriyorsa, sonuç ilgili İngilizce dize olacaktır.

---

## İsteğe Bağlı: bir grup görüntüyü işleme

Bir klasördeki **extract text from image** dosyalarını işlemeniz gerekiyorsa, mantığı bir döngüye sarın. Aynı `OcrEngine` örneği her dosya için yeniden kullanılır.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

Bu desen bellek kullanımını düşük tutar ve **read text from image** toplu işlemlerini verimli bir şekilde nasıl yapacağınızı gösterir.

---

## Daha yüksek doğruluk için ipuçları

| Tip | Açıklama |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` tanımadan önce kontrastı artırır. |
| **Adjust the OCR configuration** | Eğik taramalarla başa çıkarken `ocrEngine.Config.Deskew` veya `ocrEngine.Config.NoiseRemoval` ayarlayın. |
| **Use a high‑resolution source** | Çözünürlüğü ≥ 300 dpi olan görüntüler daha güvenilir sonuçlar üretir. |
| **Validate the output** | `result.Text`i regex veya yazım denetimi kütüphaneleriyle post‑process ederek OCR hatalarını yakalayın. |

---

## Sıkça Sorulan Sorular

**S: JPEG veya BMP dosyalarından metin tanıyabilir miyim?**  
C: Evet. `Image.Load` yöntemi formatı otomatik olarak algılar, bu yüzden aynı kod JPEG, BMP, TIFF ve GIF için çalışır.

**S: Görüntüm hem Kiril hem de İngilizce karakterler içeriyorsa ne olur?**  
C: Her iki karakteri de kapsayan bir betik seçin, örneğin `Language.Cyrillic`. Aspose.OCR ek çağrılar olmadan karışık betikleri işleyebilir.

**S: Her kelime için bir güven puanı almak mümkün mü?**  
C: Aspose.OCR 23.3 ile başlayan sürümlerde, `OcrResult` nesnesi her `Word`'ün `Confidence` özelliğine sahip olduğu bir `Words` koleksiyonu sağlar. Daha ayrıntılı puanlama gerekiyorsa, basit `result.Text` çıktısını bu değerleri okuyan bir döngüyle değiştirin.

---

## Sonuç

Artık Aspose.OCR kullanarak C# içinde **perform OCR on image** dosyaları için tam, üretim‑hazır bir örneğe sahipsiniz. Kılavuz, motoru oluşturmayı, uygun dili seçmeyi, bir PNG resmini yüklemeyi ve çıkarılan dizeyi yazdırmayı adım adım gösterdi—**extract text from image**, **convert image to text** ve **recognize text from PNG** için gereken tüm adımları kapsar.

From here you can:

* Ek dil modüllerini keşfedin (`Language.Spanish`, `Language.Arabic`, vb.)  
* OCR sonucunu bir veritabanına veya arama indeksine kaydedin  
* 

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [How to Perform OCR in C# – Extract Text from Image Using Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [How to Perform OCR in C# – Convert Image to Text with Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Perform OCR on Images with Aspose.OCR for .NET – Convert Image to Text](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}