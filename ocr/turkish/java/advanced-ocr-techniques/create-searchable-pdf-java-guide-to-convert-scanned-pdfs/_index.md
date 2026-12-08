---
category: general
date: 2026-12-07
description: Java'da Aspose OCR kullanarak taranmış bir PDF'den aranabilir PDF oluşturun.
  Tarama PDF'lerini dönüştürmeyi, PDF görüntülerini sıkıştırmayı ve PDF OCR'ı verimli
  bir şekilde tanımayı öğrenin.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Java'da Aspose OCR kullanarak taranmış bir PDF'den aranabilir PDF
  oluşturun. Bu adım adım rehber, tarama PDF'lerini nasıl dönüştüreceğinizi, görüntüleri
  nasıl sıkıştıracağınızı ve ölçülmüş performans verileriyle OCR'ı nasıl tanıyacağınızı
  gösterir.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Java'da aranabilir PDF oluştur – tarama PDF'lerini dönüştür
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
title: Aranabilir PDF Oluştur – Java rehberi ile tarama PDF'lerini dönüştür
url: /tr/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aranabilir PDF Oluştur – Tarama PDF'lerini Dönüştürmek için Java Rehberi

Hiç bir yığın taranmış belgeden **aranabilir PDF** oluşturmanız gerekti mi? Bu yaygın bir baş ağrısı—PDF'leriniz iyi görünüyor ama *Ctrl + F* ile bir şey bulamıyorsunuz. İyi haber? Birkaç Java satırı ve Aspose OCR ile bu yalnızca görüntü PDF'lerini tamamen aranabilir dosyalara dönüştürebilir, **taranmış PDF'yi** metne çevirebilir ve hatta sonucu **PDF görüntülerini sıkıştırarak** küçültebilirsiniz.  

Bu öğreticide, eksiksiz, çalıştırılabilir bir örnek üzerinden adım adım ilerleyecek, her ayarın neden önemli olduğunu açıklayacak ve çok sayfalı taramalar ya da düşük çözünürlüklü görüntüler gibi uç durumlar için süreci nasıl ayarlayacağınızı göstereceğiz. Sonunda, **recognize pdf ocr**'ı güvenilir bir şekilde yapan ve düzenli bir aranabilir belge üreten sağlam, üretim‑hazır bir kod parçacığına sahip olacaksınız.

---

## Hızlı Yanıtlar
- **Aspose'ta OCR için birincil sınıf nedir?** `OcrEngine` tüm tanıma işlemini gerçekleştirir.  
- **Çıktıda orijinal taranmış görüntüyü tutabilir miyim?** Evet—`setEmbedOriginalImages(true)` ayarlayın.  
- **Kalite ve boyut arasında en iyi dengeyi hangi DPI verir?** Çoğu yasal arşiv için 300 dpi önerilir.  
- **Son PDF boyutunu nasıl küçültebilirim?** Kayıpsız PNG sıkıştırması için `setCompressImages(true)` etkinleştirin.  
- **Üretim kullanımında lisansa ihtiyacım var mı?** Ticari bir lisans gereklidir; değerlendirme için ücretsiz deneme sürümü çalışır.

## Aranabilir PDF Oluşturma Nedir?
**Aranabilir PDF oluşturma** süreci, bir yalnızca görüntü PDF'ine görünmez bir metin katmanı ekleyerek içeriğinin aranabilir ve seçilebilir olmasını sağlar. Bu, her sayfada OCR çalıştırılarak, Unicode metni çıkarılarak ve bu metnin orijinal bitmap'in altına yerleştirilmesiyle gerçekleşir.

## Aspose OCR for Java Neden Kullanılmalı?
Aspose OCR **50+ dili** destekler, standart 3.2 GHz sunucuda **dakikada 500 sayfaya kadar** işleyebilir ve yerleşik PDF görüntü sıkıştırması sunar. Bu ölçülebilir yetenekler, hız ve doğruluğun kritik olduğu büyük ölçekli belge dijitalleştirme projeleri için güvenilir bir seçim olmasını sağlar.

## Gerekenler

- **Java 17** (veya herhangi bir yeni JDK; API JDK‑bağımsızdır)  
- **Aspose.OCR for Java** kütüphanesi – Maven Central'dan edinin (`com.aspose:aspose-ocr`)  
- Aranabilir hâle getirmek istediğiniz taranmış PDF (yalnızca görüntü)  
- Rahat olduğunuz bir IDE veya metin editörü (IntelliJ, VS Code, Eclipse…)  

Ağır çerçeveler, harici hizmetler yok—sadece saf Java ve tek bir üçüncü‑taraf JAR.

![aranabilir pdf örneği](placeholder-image.png "Taranmış bir belgeden oluşturulan aranabilir PDF'nin illüstrasyonu")

[aranabilir pdf örneği](placeholder-image.png "Taranmış bir belgeden oluşturulan aranabilir PDF'nin illüstrasyonu")

*Görsel alt metni:* **aranabilir pdf** illüstrasyonu, taranmış bir PDF'nin aranabilir metne dönüştürülmeden önce ve sonra gösterir.

## Adım 1 – OCR motorunu başlatma

`OcrEngine`, Aspose.OCR'un görüntüler ve PDF'lerde optik karakter tanıma yapan temel sınıfıdır.  
İlk yapmanız gereken bir `OcrEngine` örneği oluşturmak. Bunu, PDF içindeki her bitmap'i analiz edip Unicode karakterler üreten bir beyin olarak düşünün.

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro tip:** Ardışık olarak birçok PDF işleme planlıyorsanız, her seferinde yeni bir `OcrEngine` oluşturmak yerine aynı `OcrEngine`'i yeniden kullanın. Bu birkaç milisaniye tasarruf sağlar ve bellek tüketimini azaltır.

## Adım 2 – PDF‑özel OCR seçeneklerini yapılandırma

Aspose, çıktı PDF'inin nasıl oluşturulacağını ince ayar yapmanıza izin verir. Aşağıdaki üç ayar, **compress pdf images** yaparken arama özelliğini korumak için en etkili olanlardır.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Çıktı DPI** – 300 dpi ideal bir noktadır; daha düşük değerler hızı artırır ancak küçük yazı tiplerini kaçırabilir.  
- **CompressImages** – arka planda kayıpsız PNG sıkıştırmasını etkinleştirir; aranabilir PDF net kalır ancak daha hafif olur.  
- **EmbedOriginalImages** – bu bayrak olmadan motor orijinal raster'ı atar ve sadece görünmez metin kalır. Görüntüyü tutmak, PDF'nin tarama gibi görünmesini sağlar; bu, birçok uyumluluk ekibinin talep ettiği bir özelliktir.

## Adım 3 – Taranmış PDF'nizi bir `OcrInput` içine yükleyin

`OcrInput`, Aspose'un bir veya daha fazla kaynak dosyayı (PDF, PNG, JPEG) tek bir OCR işi olarak okumasını sağlayan bir sarmalayıcıdır.  
Aspose, kaynak dosyayı bir `OcrInput` sarmalayıcı aracılığıyla okur. Birden fazla dosya ekleyebilirsiniz, ancak bu demoda tek bir **görüntü PDF**'ye odaklanıyoruz.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Neden sadece bir `File` geçmeyelim?** `OcrInput` kullanmak, OCR'den önce birkaç PDF'yi birleştirme veya görüntü dosyalarını (PNG, JPEG) karıştırma esnekliği sağlar. Birden fazla kaynaktan bölünmüş **convert scanned pdf**'yi işlerken önerilen desendir.

## Adım 4 – OCR'ı gerçekleştir ve aranabilir PDF'yi bayt dizisi olarak al

`recognize` yöntemi, yeni oluşturulan PDF'yi içeren bir bayt dizisi döndürür.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Diğer amaçlar (ör. indeksleme) için ham metne ihtiyacınız varsa, `ocrEngine.recognize(ocrInput)` metodunu çağırabilirsiniz; bu bir `String` döndürür. Ancak **create searchable pdf** hedefi için, bayt dizisi diske yazacağınız şeydir.

## Adım 5 – Aranabilir PDF'yi diske kaydet

Java'nın NIO'su, bir bayt dizisini tek satırda yazmayı sağlar.  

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

`searchable_output.pdf` dosyasını Adobe Acrobat veya herhangi bir modern görüntüleyicide açtığınızda, artık metni seçebildiğinizi, kopyalayabildiğinizi ve arayabildiğinizi fark edeceksiniz—tam olarak **image pdf to text** dönüşümünün vaat ettiği gibi.

## İsteğe Bağlı: Taranmış PDF'yi Düz Metne Dönüştür

Bazen yeni bir PDF yerine yalnızca çıkarılan düz metne ihtiyacınız olur. Aynı motoru yeniden kullanabilirsiniz:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Bu kod parçacığı, **recognize pdf ocr**'ı bir arama indeksine besleme veya doğal dil analizi yapma gibi sonraki işlemler için ne kadar kolay olduğunu gösterir.

## PDF Görüntülerini Daha Küçük Dosyalar İçin Nasıl Daha Fazla Sıkıştırabilirim?

Daha küçük bir dosya boyutu elde etmek için, önce yerleşik görüntü sıkıştırma bayrağını etkinleştirin, ardından OCR'den önce kaynak görüntüleri düşük örnekleme yapmayı düşünün. DPI'yi 300'den 150'ye düşürmek, raster verisini yaklaşık yarıya indirir ve çoğu metni hâlâ okunabilir tutar. OCR'den sonra, nesne akışı optimizasyonu gibi ek PDF‑seviyesi sıkıştırma da uygulayabilirsiniz. Boyut ve tanıma doğruluğu arasındaki ideal dengeyi bulmak için temsilci bir örnek üzerinde farklı DPI ayarlarını test edin.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

DPI'yi düşürmek dosya boyutunu yaklaşık yarıya indirir, ancak okunabilirliği test edin—bazı yazı tipleri 150 dpi altında okunamaz hâle gelir. **compress pdf images** ile OCR doğruluğu arasındaki denge, depolama kısıtlamalarınıza göre karar vereceğiniz bir konudur.

## PDF OCR Ayarları Açıklaması

| Ayar                     | Çıktı üzerindeki etkisi                         | Tipik kullanım durumu                                   |
|--------------------------|------------------------------------------------|--------------------------------------------------------|
| `setOutputDpi(int)`      | OCR çıktısının raster çözünürlüğünü kontrol eder | Yüksek‑kaliteli arşivler (300 dpi) vs. hafif web PDF'leri (150 dpi) |
| `setCompressImages`      | PNG sıkıştırmasını etkinleştirir                | PDF'leri e-posta ile göndermeniz veya bulutta saklamanız gerektiğinde |
| `setEmbedOriginalImages` | Orijinal taramayı görünür tutar                 | Orijinal görünümü koruması gereken yasal veya uyumluluk belgeleri |
| `setLanguage` (optional) | Dil modelini zorlar (ör., "eng")               | Varsayılan otomatik algılamanın hatalı olabileceği çok dilli veri kümeleri |

## Görüntü PDF'den Metne – Yaygın Tuzaklar ve Nasıl Kaçınılır

1. **Düşük çözünürlüklü taramalar** – OCR doğruluğu 150 dpi altında keskin bir şekilde düşer. Kaynağı Aspose'a vermeden önce yükseltin veya tarayıcıdan daha yüksek DPI isteyin.  
2. **Döndürülmüş sayfalar** – Sayfalar yan yatıyorsa, otomatik döndürmeyi etkinleştirin: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Şifreli PDF'ler** – Motor, şifre korumalı dosyaları okuyamaz; önce Aspose.PDF'den `PdfDocument` kullanarak şifreyi kaldırın.  
4. **Karışık raster ve metin** – Bazı PDF'ler zaten gizli bir metin katmanı içerir. OCR'ı tekrar çalıştırmak metni çoğaltabilir. Orijinal katmanı korumak için `PdfOcrOptions.setSkipExistingText(true);` kullanın.

## Sık Sorulan Sorular

**S: Bunu başsız (headless) bir Linux sunucusunda çalıştırabilir miyim?**  
C: Evet. Aspose.OCR for Java, UI bağımlılıkları içermez ve tamamen başsız modda çalışır.

**S: Kütüphane İngilizce dışındaki dilleri destekliyor mu?**  
C: 50'den fazla dili destekler, Fransızca, Almanca, Çince ve Arapça dahil. Dili `ocrEngine.setLanguage("eng")` ya da uygun ISO kodu ile ayarlayın.

**S: Tek seferde ne kadar büyük bir PDF işleyebilirim?**  
C: Aspose.OCR, 2 GB'a kadar PDF'leri işleyebilir; daha büyük dosyalar için OCR'den önce belgeyi daha küçük parçalara bölün.

**S: Sıkıştırma sonrası orijinal görüntü kalitesi korunacak mı?**  
C: `setCompressImages(true)` etkinleştirildiğinde kayıpsız PNG sıkıştırması uygulanır, bu yüzden görsel kalite aynı kalır ancak dosya boyutu %30‑40 azalır.

**S: Geliştirme testi için lisansa ihtiyacım var mı?**  
C: Test için ücretsiz bir değerlendirme lisansı yeterlidir; üretim dağıtımları için ticari lisans gereklidir.

---

**Son Güncelleme:** 2026-12-07  
**Test Edilen:** Aspose.OCR for Java 24.11  
**Yazar:** Aspose

## İlgili Öğreticiler

- [Aspose.OCR Java API Kullanarak PDF Metni Çıkarma ve Tanıma](/ocr/java/ocr-operations/)
- [Java ile Tam Batch OCR'den PDF'ye PDF Görüntülerini Sıkıştırma Rehberi](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [OCR Motoru Oluşturma Java Büyük Görüntülerden Metin Tanıma](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}