---
category: general
date: 2026-12-07
description: Fixed thread pool java kullanarak PNG görüntülerinden paralel OCR işleme
  ile metin çıkarmayı, taranmış sayfaları düzenlenebilir metne dönüştürmeyi ve executor
  service'i güvenli bir şekilde kapatmayı öğrenin.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java, PNG dosyaları için paralel OCR sağlar, metni
  hızlıca çıkarmanıza, taranmış sayfaları dönüştürmenize ve executor service'i güvenli
  bir şekilde kapatmanıza olanak tanır.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – PNG görüntüleri için paralel OCR
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – PNG için paralel OCR
url: /tr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Sabit iş parçacığı havuzu java – PNG için paralel OCR

Büyük bir PNG dosyası koleksiyonunda **OCR'ı hızlandırmanız** gerekiyorsa, bir **fixed thread pool java** ihtiyacınız olan eşzamanlılığı sağlar ve kaynak kullanımını öngörülebilir tutar. Bu öğreticide **PNG** görüntülerinden metni paralel olarak **çıkarma**, **taranan sayfaların metnini** temiz dizelere dönüştürme ve uygulamanızın sorunsuz bir şekilde kapanması için **executor hizmetini** doğru bir şekilde **kapatmayı** öğreneceksiniz. Bu yaklaşımın çok çekirdekli CPU'larda nasıl ölçeklendiğini ve Aspose OCR'nin uygulamayı ne kadar basitleştirdiğini göreceksiniz.

## Hızlı cevaplar
- **fixed thread pool java ne yapar?** Belirli sayıda işçi iş parçacığı oluşturur ve bu iş parçacıklarını birden çok görevde yeniden kullanır, sürekli iş parçacığı oluşturma ve yok etme maliyetinden kaçınır.  
- **OCR ne kadar daha hızlı olabilir?** 8‑çekirdekli bir makinede, 200 PNG sayfasının işlenmesi tek iş parçacıklı ~15 dakikadan paralel yürütme ile 3 dakikadan az bir sürede tamamlanabilir.  
- **Aspose OCR için bir lisansa ihtiyacım var mı?** Deneme sürümü lisans olmadan çalışır, ancak ticari lisans değerlendirme filigranlarını kaldırır ve tam dil desteği sağlar.  
- **Hangi Java sürümü gereklidir?** Java 17 veya daha yeni bir JDK; kod Java 11'de de küçük sözdizimi değişiklikleriyle derlenebilir.  
- **İş parçacıklarını güvenli bir şekilde nasıl durdururum?** Executor üzerinde `shutdown()` çağırın, ardından `awaitTermination` ile JVM kapanmadan önce çalışan görevlerin bitmesine izin verin.

## Sabit iş parçacığı havuzu java nedir?
**fixed thread pool java**, `Executors.newFixedThreadPool(int)` ile oluşturulan bir Java `ExecutorService`'dir. Sağlanan boyuta eşit sabit bir iş parçacığı sayısını tutar ve gönderilen `Runnable` veya `Callable` görevleri için bu iş parçacıklarını yeniden kullanır. Bu tasarım, iş parçacığı oluşturmanın performans cezasını ortadan kaldırır ve aynı anda yüzlerce görüntü işlenirken kritik olan öngörülebilir bellek tüketimini sağlar.

## OCR için sabit iş parçacığı havuzu java neden kullanılmalı?
Aspose OCR, tipik bir 8‑çekirdekli sunucuda **30 dil** işleyebilir ve **dakikada 500 sayfa** işleyebilir. Havuz boyutunu mantıksal işlemci sayısına eşleştirerek CPU döngülerini tam olarak kullanır, sistemi aşırı yüklemeden neredeyse doğrusal bir hız artışı elde edersiniz. Önbellekli bir iş parçacığı havuzu ile karşılaştırıldığında, sabit bir havuz, binlerce kısa ömürlü görevin yeni iş parçacıkları oluşturmasıyla ortaya çıkan “bellek dışı” dalgalanmalarını önler.

## Gerekenler
Bir Java geliştirme ortamına, Aspose OCR kütüphanesine, işlenecek PNG görüntülerinin bulunduğu bir dizine ve Java eşzamanlılığına temel bir bilgiye ihtiyacınız olacak. JDK executor çerçevesini sağlar, Aspose OCR ise OCR motorunu sunar; birlikte paralel metin çıkarımını mümkün kılar.

- **Java 17** (veya daha yeni bir JDK) – örnek `var` anahtar kelimesini kullanıyor, ancak daha eski sürümler için açık tiplerle değiştirebilirsiniz.  
- **Aspose.OCR for Java** – JAR dosyasını Maven Central'dan edinin veya Aspose'tan bir deneme sürümü indirin.  
- İstemediğiniz **PNG** dosyalarını içeren bir klasör (taran makbuzlar, kitap sayfaları, ekran görüntüleri vb.).  
- Java eşzamanlılık kavramlarına temel aşinalık (isteğe bağlı ancak faydalı).

Bu kadar yeter—harici hizmetler, Docker konteynerleri veya ek kütüphaneler gerekmez.

## Adım 1: aspose ocr bağımlılığını ekleyin ve lisans (isteğe bağlı)
İlk olarak, Aspose OCR JAR dosyasının sınıf yolunuzda olduğundan emin olun. Maven kullanıyorsanız, ekleyin:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Bir lisansınız yoksa, kütüphane değerlendirme modunda çalışır; kod aynı şekilde çalışır. Bir lisans yüklemek (üretim için önerilir) için `Aspose.OCR.lic` dosyasını kaynak klasörünüze yerleştirin ve şu şekilde kullanın:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Pro ipucu:** Lisans dosyasını sürüm kontrolünden uzak tutarak yanlışlıkla ifşa edilmesini önleyin.

## Adım 2: thread‑safe bir `OcrEngine` örneği oluşturun
`OcrEngine`, Aspose OCR'nin temel sınıfıdır. Tek bir örnek görevler arasında paylaşıldığında **thread‑safe** (iş parçacığı güvenli) olur, çünkü temel dil modelleri bir kez yüklenir ve yeniden kullanılır.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Tek bir motoru yeniden kullanmak belleği tasarruf eder—her sayfa için yeni bir uzman işe almak yerine işte kalan ağır hizmetli bir uzmana benzetin.

## Adım 3: sabit iş parçacığı havuzu java'yı kurun
`Executors.newFixedThreadPool(int)` sabit sayıda iş parçacığına sahip bir havuz oluşturur.  
Şimdi OCR görevlerini paralel olarak çalıştıracak havuzu oluşturuyoruz. Mantıksal işlemci sayısına göre boyutlandırıyoruz, böylece her çekirdek aşırı yüklenmeden iş alır.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Sabit bir havuz, büyük görüntü topluluklarını işlerken kritik olan deterministik kaynak kullanımını sağlar.

## Adım 4: İşlemek istediğiniz PNG dosyalarını listeleyin (PNG'den metin çıkarma)
OCR yapmayı planladığınız dosya yollarını toplayın. Üretimde bir dizini tarayabilir veya bir veritabanına sorgu gönderebilirsiniz; burada sadece birkaç örnek listeliyoruz.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Not:** Otomatik format algılaması için `.png` uzantısı gereklidir, ancak JPEG veya TIFF dosyaları da Aspose OCR ile aynı şekilde çalışır.

## Adım 5: OCR görevlerini gönderin – paralel OCR işleme
`Callable`, `Runnable`a benzer bir fonksiyonel arayüzdür ancak bir sonuç döndürebilir ve denetlenen istisnalar fırlatabilir.  
Her görüntü, tanınan metni döndüren bir `Callable<String>` olur. `OcrEngine` örneği paylaşıldığı için göreve sadece dosya yolunu geçmemiz yeterlidir.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

İşi bir `Future` içinde sarmak, tüm işleri anında başlatmamıza ve daha sonra sonuçları orijinal sırayla toplamamıza olanak tanır—**tarama sayfalarının metnini** tek bir belgeye dönüştürmek için mükemmeldir.

## Adım 6: Sonuçları alın ve gösterin (tarama sayfalarının metnini dönüştürme)
`Future`, eşzamanlı bir hesaplamanın sonucunu temsil eder.  
Şimdi her `Future`'ın bitmesini bekliyor ve OCR çıktısını yazdırıyoruz. `get()` çağrısı sadece ilgili görev için bloklanır, tüm havuz için değil.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

Tipik konsol çıktısı şu şekildedir:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Sonuçları dosyalara yazmayı tercih ederseniz, `System.out.println` yerine `Files.writeString` kullanın.

## Adım 7: executor hizmetini düzgün bir şekilde kapatın
Tüm görevler tamamlandığında **executor hizmetini** **kapatmalısınız**; aksi takdirde daemon olmayan iş parçacıkları JVM'i canlı tutar ve bellek sızıntılarına yol açabilir.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

`awaitTermination` deseni, zorla kapatmadan önce havuzun devam eden işi bitirme şansı verir—herhangi bir uzun süren Java uygulaması için en iyi uygulamadır.

## Yaygın sorunlar ve hata ayıklama
- **Out‑of‑memory hataları** – Çekirdek sayısına göre boyutlandırılmış bir sabit havuz kullandığınızdan emin olun; önbellekli bir havuz, birçok dosya işlenirken binlerce iş parçacığı oluşturabilir.  
- **Lisans bulunamadı** – `Aspose.OCR.lic`'in sınıf yolunda olduğundan ve `License.load`'a verdiğiniz yolun konumla eşleştiğinden emin olun.  
- **Yanlış dil algılama** – Varsayılan dil algılaması İngilizce dışı belgelerde başarısız olursa `engine.getLanguage()`'i açıkça ayarlayın.  
- **Dosya bulunamadı** – Mutlak yollar kullanın veya Java sürecinizin çalışma dizininin PNG dosyalarını içeren klasöre işaret ettiğini kontrol edin.

## Sıkça sorulan sorular
**S: Bu yaklaşımı diğer görüntü formatlarıyla kullanabilir miyim?**  
**C:** Evet. Aspose OCR JPEG, TIFF, BMP ve GIF dosyalarını otomatik olarak algılar; sadece listenizdeki dosya uzantısını değiştirin.

**S: 4‑çekirdekli bir makinede kaç iş parçacığı ayırmalıyım?**  
**C:** İyi bir kural, havuz boyutunu mantıksal işlemci sayısına eşitlemektir—bu yüzden `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` dört iş parçacığı oluşturur.

**S: Aspose OCR İngilizce dışındaki dilleri destekliyor mu?**  
**C:** Kesinlikle. Kütüphane, Çince, Arapça ve Rusça dahil olmak üzere 30'dan fazla dili, her biri kendi OCR modeliyle destekler.

**S: Bir OCR görevi bir istisna fırlatırsa ne olur?**  
**C:** İstisna `Future` içinde sarılır. `future.get()` çağırdığınızda bir `ExecutionException` yeniden fırlatılır. Sorunlu dosyayı kaydetmek ve işlemeye devam etmek için bir try‑catch bloğu ile yakalayın.

**S: Aynı `OcrEngine`'i iş parçacıkları arasında yeniden kullanmak güvenli mi?**  
**C:** Evet, motor ilk kullanım sonrası konfigürasyonunu değiştirmediğiniz sürece thread‑safe olacak şekilde tasarlanmıştır. Görevleri göndermeden önce motoru bir kez oluşturun.

## Sonuç
Bir **fixed thread pool java** ile Aspose OCR'nin thread‑safe `OcrEngine`'ini birleştirerek, büyük PNG koleksiyonlarından metin çıkarma süresini büyük ölçüde azaltabilirsiniz. Bu desen CPU çekirdek sayısıyla ölçeklenir, bellek kullanımını öngörülebilir tutar ve executor hizmetinin temiz bir şekilde kapatılmasını sağlar. Kodu sonuçları dosyalara yazmak, bir veritabanına entegre etmek veya çıkarılan metni sonraki NLP boru hatlarına bağlamak için özgürce uyarlayabilirsiniz.

---

**Last updated:** 2026-12-07  
**Tested with:** Aspose.OCR 23.9 for Java  
**Author:** Aspose

## İlgili Öğreticiler

- [Java'da Paralel OCR İçin Sabit İş Parçacığı Havuzu Oluşturma](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [Java'da Toplu Görüntü OCR - PNG Dosyalarından Metni Hızlı Çıkarma](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Java'da Görüntüleri Metne Dönüştürme - Toplu OCR İşleme Rehberi](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}