---
category: general
date: 2026-12-18
description: Java OCR Maven bağımlılığını ekleyin, bir region of interest ayarlayın
  ve Java'da Aspose OCR kullanarak bir makbuz görüntüsünden metin çıkarın.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Aspose OCR için Java OCR Maven bağımlılığını ekleyin ve kütüphaneyi
  nasıl yapılandıracağınızı, bir region of interest ayarlamayı ve birkaç satır kodla
  bir makbuz görüntüsünden metin çıkarmayı öğrenin.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Java OCR Maven bağımlılığı – Aspose OCR kütüphanesini ekleme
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
title: Java OCR Maven bağımlılığını ekleme ve ROI tanımlama
url: /tr/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java OCR Maven bağımlılığını ekleme ve ROI tanımlama

Java'da **metin tanıma** ihtiyacınız varsa ancak taramayı bir görüntünün belirli bir kısmıyla sınırlamak istiyorsanız, ilk adım Aspose OCR için **java ocr maven dependency** eklemektir. Bu öğretici, Maven artefaktını eklemenizi, ilgi bölgesi (ROI) yapılandırmanızı ve istenen metni çıkarmanızı adım adım gösterir—makbuz, fatura veya ilgili metnin öngörülebilir bir konumda bulunduğu herhangi bir belge işleme için mükemmeldir.

## Hızlı cevaplar
- **OCR motorunu ekleyen Maven koordinatı nedir?** `com.aspose:aspose-ocr:24.10` (or latest).
- **OCR motorunu temsil eden sınıf hangisidir?** `OcrEngine`.
- **OCR'ı bir dikdörtgene nasıl sınırlarsınız?** Pass a `java.awt.Rectangle` to `RecognitionSettings.setRegionOfInterest`.
- **Bir makbuz görüntüsünden metin çıkarabilir miyim?** Yes—set the ROI around the total line and call `recognizeImage`.
- **Üretim için lisans gerekli mi?** A commercial license is required; a free trial works for evaluation.

## Java OCR Maven bağımlılığı nedir?
`java ocr maven dependency`, Aspose OCR kütüphanesini Java projenize getiren Maven artefaktıdır. Bunu eklemek, gerekli tüm ikili dosyaları, dil paketlerini ve yerel kaynakları çeker ve dış hizmetler olmadan OCR yapmanıza olanak tanır.

## Aspose OCR ile ilgi bölgesi (ROI) neden kullanılır?
OCR'ı belirli bir dikdörtgene odaklamak, gereksiz görüntü bölümlerinin işlenmesini ortadan kaldırır; bu, CPU kullanımını %70'e kadar azaltabilir ve yanlış‑pozitif tanıma oranını yaklaşık %40 azaltabilir. Bu, yalnızca küçük bir alanın gerekli metni içerdiği büyük miktarda makbuz veya fatura işlediğinizde özellikle faydalıdır.

## Gerekenler
- Java 17 (veya herhangi bir güncel JDK).  
- Aspose.OCR Maven bağımlılığı (bir sonraki bölüme bakın).  
- `receipt.png` gibi, çıkarmak istediğiniz metni içeren bir görüntü dosyası.  
- IntelliJ IDEA, Eclipse veya VS Code gibi bir IDE.

Hepsi bu. Dış hizmet yok, ağır çerçeveler yok.

## Java OCR Maven bağımlılığı nasıl eklenir?
Aspose OCR'ı projenize dahil etmek için, kütüphane için Maven koordinatlarını bir bağımlılık olarak ekleyin. Maven, derleme sırasında gerekli JAR dosyalarını ve yerel kaynakları indirir ve OCR sınıflarını kodunuzda kullanılabilir hâle getirir.

`pom.xml` dosyanızdaki `<dependencies>` bölümünün içine aşağıdaki girişi ekleyin:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

Dosyayı kaydettikten sonra Maven kütüphaneyi otomatik olarak indirir. Artık Java kaynak dosyalarınıza Aspose OCR sınıflarını içe aktarabilirsiniz.

## Adım 1: OCR motorunu başlatma – herhangi bir Java OCR öğreticisinin temeli

`OcrEngine`, dil verilerini yükleyen ve metin çıkarmak için görüntü analizini gerçekleştiren Aspose OCR'in ana sınıfıdır.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Pro ipucu:** Birçok görüntü işlediğinizde motoru singleton olarak tutun; bu, dil paketlerinin tekrar tekrar yüklenmesini önler.

## Adım 2: İlgi bölgesini tanımlama – Java'da metni tanıyacak kesin alanı belirleme

`java.awt.Rectangle`, üst‑sol köşe koordinatları (x, y) ve piksel cinsinden genişlik ve yükseklik ile tanımlanan bir dikdörtgen alanı temsil eder.  
`RecognitionSettings.setRegionOfInterest`, OCR motoruna işleme belirtilen dikdörtgenle sınırlı olmasını söyler.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

Makbuzdaki toplam tutarı içeren dikdörtgene odaklanarak OCR'ı hızlandırır ve alakasız kelimelerin döndürülmesini en aza indirirsiniz.

## Adım 3: Tanıma çalıştırma – Java OCR öğreticimizin çekirdeği

`OcrResult`, çıkarılan metin ve güven puanı bilgileri dahil olmak üzere OCR işleminin sonucunu tutar.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Güçlü hata yönetimi gerekiyorsa çağrıyı bir try‑catch bloğuna sarın; bu rehberde basit yaklaşım akışı net tutar.

## Adım 4: Çıkarılan metni çıktı olarak verme – ROI'yi başarıyla tanımladığınızı doğrulayın

Sonucu `ocrResult.getText()` ile yazdırın. Konsol, yalnızca ROI içinde bulunan metni gösterecektir.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Beklenen çıktı
Eğer sağ‑alt dikdörtgen **TOTAL $12.34** kelimesini içeriyorsa, konsol şu çıktıyı verir:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

Boş bir dize, dikdörtgenin tanınabilir karakterlerle kesişmediğini gösterir—koordinatlarınızı hızlı bir doğrulama olarak bunu kullanın.

## Yaygın tuzaklar ve nasıl kaçınılır – Java OCR öğreticisi için mini SSS
- **Koordinatlar bir birim kaymış mı?** `Rectangle` sıfır‑tabanlı indeksleme kullanır; karakterler kesik görünüyorsa genişliği/yüksekliği birkaç piksel artırın.  
- **Görüntü ölçekleme sorunları?** ROI'yi *ölçeklenmiş* görüntü boyutları üzerinden, orijinal boyut yerine hesaplayın.  
- **Birden fazla dil?** `recognizeImage` çağırmadan önce `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (veya başka bir desteklenen dil) ayarlayın. Aspose OCR **30+ dili** destekler; bu, çok dilli makbuzları çıkarırken doğruluğu artırır.

## Örneği genişletme – temel Java OCR öğreticisinin ötesine geçmek
- **Toplu işleme:** Aynı `OcrEngine` örneğini yeniden kullanarak bir klasördeki makbuz görüntülerini döngüyle işleyin.  
- **Dinamik ROI:** Toplam satırının konumunu tespit etmek için OpenCV kullanın, ardından bu koordinatları Aspose OCR'a aktarın.  
- **Son‑işleme:** Sayısal tutarları çıkarmak için regex uygulayın veya çıkarılan dizeleri daha sonraki analizler için bir veritabanına kaydedin.

## Sıkça sorulan sorular

**S: Java OCR Maven bağımlılığını bir Spring Boot uygulamasında kullanabilir miyim?**  
C: Evet—sadece Maven artefaktını `pom.xml` dosyanıza ekleyin ve `OcrEngine`'i bir Spring bean'i olarak enjekte edin.

**S: Aspose OCR doğrudan PDF dosyalarıyla çalışır mı?**  
C: Kütüphane, PDF sayfalarını dahili olarak görüntülere rasterleştirir, böylece herhangi bir sayfada ROI ayarlayabilirsiniz.

**S: Desteklenen maksimum görüntü boyutu nedir?**  
C: Aspose OCR, ek yapılandırma gerektirmeden **20 MB**'a kadar görüntüyü işleyebilir.

**S: Üretim kullanımı için lisans gerekli mi?**  
C: Üretim dağıtımları için ticari lisans zorunludur; test için ücretsiz bir değerlendirme lisansı mevcuttur.

**S: Bir çağrıda kaç karakter çıkarılabilir?**  
C: Katı bir limit yoktur; motor ROI içinde bulunan tüm metni döndürür, genellikle büyük bölgeler için birkaç bin karaktere kadar.

## Sonuç

Artık **java ocr maven dependency**'yi nasıl ekleyeceğinizi, ilgi bölgesini nasıl yapılandıracağınızı ve Aspose OCR kullanarak bir makbuz görüntüsünden gerekli metni nasıl çıkaracağınızı biliyorsunuz. Bu iş akışı performansı artırır, gürültüyü azaltır ve tanınan şeyler üzerinde ince ayar kontrolü sağlar. Farklı dikdörtgen boyutlarıyla deneyler yapın, toplu işleme deneyin veya OCR adımını daha büyük bir Java servisine entegre edin—bir sonraki OCR‑güçlü özelliğiniz sadece birkaç satır uzakta.

---

**Last Updated:** 2026-12-18  
**Tested With:** Aspose.OCR 24.10 for Java  
**Author:** Aspose  

```
ROI text: TOTAL $12.34
```

## İlgili Öğreticiler

- [Aspose Ocr Java Hızlı Kılavuz ile Görüntüden Metin Çıkarma](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Aspose Ocr Java Örneği: Bir Bölgeden Metin Çıkarma](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Görüntüyü Yükle ve Bölgeden Metin Çıkarma Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}