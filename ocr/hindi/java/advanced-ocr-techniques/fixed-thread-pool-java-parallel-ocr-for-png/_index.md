---
category: general
date: 2026-12-07
description: जानिए कैसे एक Fixed thread pool java का उपयोग करके PNG छवियों से समानांतर
  OCR प्रक्रिया के साथ टेक्स्ट निकालें, स्कैन किए गए पृष्ठों को संपादन योग्य टेक्स्ट
  में बदलें, और Executor service को सुरक्षित रूप से बंद करें।
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java PNG फ़ाइलों के लिए समानांतर OCR सक्षम करता
  है, जिससे आप तेज़ी से टेक्स्ट निकाल सकते हैं, स्कैन किए गए पृष्ठों को बदल सकते हैं,
  और Executor service को सुरक्षित रूप से बंद कर सकते हैं।
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – PNG छवियों के लिए समानांतर OCR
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
title: Fixed thread pool java – PNG के लिए समानांतर OCR
url: /hi/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# स्थिर थ्रेड पूल जावा – PNG के लिए समानांतर OCR

यदि आपको **PNG फ़ाइलों के बड़े संग्रह पर OCR को तेज़ करने** की आवश्यकता है, तो **स्थिर थ्रेड पूल जावा** आपको आवश्यक समवर्तीता प्रदान करता है जबकि संसाधन उपयोग को पूर्वानुमेय रखता है। इस ट्यूटोरियल में आप सीखेंगे कि **PNG** छवियों से समानांतर रूप से **पाठ निकालना**, **स्कैन किए गए पृष्ठों के पाठ को** साफ़ स्ट्रिंग्स में बदलना, और सही तरीके से **एक्ज़ीक्यूटर सर्विस को बंद करना** ताकि आपका एप्लिकेशन सुगमता से समाप्त हो सके। आप देखेंगे कि यह विधि मल्टी‑कोर CPU पर कैसे स्केल करती है और Aspose OCR कार्यान्वयन को कितनी सरल बनाता है।

## त्वरित उत्तर
- **स्थिर थ्रेड पूल जावा क्या करता है?** यह एक निश्चित संख्या में कार्यकर्ता थ्रेड बनाता है जो कई कार्यों के लिए समान थ्रेड को पुनः उपयोग करते हैं, जिससे लगातार थ्रेड बनाने और नष्ट करने के ओवरहेड से बचा जा सके।  
- **OCR कितनी तेज़ हो सकता है?** 8‑कोर मशीन पर, 200 PNG पृष्ठों को प्रोसेस करना ~15 मिनट (सिंगल‑थ्रेडेड) से घटकर समानांतर निष्पादन के साथ 3 मिनट से कम हो सकता है।  
- **क्या मुझे Aspose OCR के लिए लाइसेंस चाहिए?** ट्रायल लाइसेंस बिना लाइसेंस के काम करता है, लेकिन एक वाणिज्यिक लाइसेंस मूल्यांकन वॉटरमार्क हटाता है और पूर्ण भाषा समर्थन सक्षम करता है।  
- **कौन सा Java संस्करण आवश्यक है?** Java 17 या कोई भी नवीनतम JDK; कोड Java 11 पर भी छोटे सिंटैक्स बदलावों के साथ संकलित हो जाता है।  
- **मैं थ्रेड्स को सुरक्षित रूप से कैसे रोकूँ?** एक्ज़ीक्यूटर पर `shutdown()` कॉल करें, फिर `awaitTermination` का उपयोग करके चल रहे कार्यों को समाप्त होने दें इससे पहले कि JVM बंद हो।

## स्थिर थ्रेड पूल जावा क्या है?
**स्थिर थ्रेड पूल जावा** एक Java `ExecutorService` है जो `Executors.newFixedThreadPool(int)` द्वारा बनाया जाता है। यह प्रदान किए गए आकार के बराबर स्थिर संख्या में थ्रेड बनाए रखता है, और उन्हें सबमिट किए गए `Runnable` या `Callable` कार्यों के लिए पुनः उपयोग करता है। यह डिज़ाइन थ्रेड निर्माण के प्रदर्शन दंड को समाप्त करता है और पूर्वानुमेय मेमोरी खपत प्रदान करता है, जो समानांतर रूप से सैकड़ों छवियों को प्रोसेस करने पर आवश्यक है।

## OCR के लिए स्थिर थ्रेड पूल जावा का उपयोग क्यों करें?
Aspose OCR एक सामान्य 8‑कोर सर्वर पर **30 भाषाओं** तक प्रोसेस कर सकता है और **500 पृष्ठ प्रति मिनट** संभाल सकता है। पूल आकार को लॉजिकल प्रोसेसर की संख्या से मिलाकर, आप CPU चक्रों का पूर्ण उपयोग करते हैं, जिससे सिस्टम को अधिक बोझिल किए बिना लगभग रैखिक गति वृद्धि प्राप्त होती है। कैश्ड थ्रेड पूल की तुलना में, एक स्थिर पूल “out‑of‑memory” स्पाइक्स को रोकता है जो हजारों छोटे‑जीवित कार्यों द्वारा नए थ्रेड बनाते समय होते हैं।

## आपको क्या चाहिए
आपको एक Java विकास वातावरण, Aspose OCR लाइब्रेरी, प्रोसेस करने के लिए PNG छवियों की एक डायरेक्टरी, और Java समवर्तीता का मूल ज्ञान चाहिए। JDK एक्ज़ीक्यूटर फ्रेमवर्क प्रदान करता है, जबकि Aspose OCR OCR इंजन प्रदान करता है; साथ में वे समानांतर पाठ निष्कर्षण को सक्षम बनाते हैं।

- **Java 17** (या कोई भी नवीनतम JDK) – नमूना `var` कीवर्ड का उपयोग करता है, लेकिन आप पुराने रिलीज़ के लिए स्पष्ट प्रकारों से बदल सकते हैं।  
- **Aspose.OCR for Java** – Maven Central से JAR प्राप्त करें या Aspose से ट्रायल डाउनलोड करें।  
- एक फ़ोल्डर जिसमें आप प्रोसेस करना चाहते हैं **PNG** फ़ाइलें हों (स्कैन किए गए रसीदें, पुस्तक पृष्ठ, स्क्रीनशॉट आदि)।  
- Java समवर्तीता अवधारणाओं की बुनियादी परिचितता (वैकल्पिक लेकिन सहायक)।

बस इतना ही चाहिए—कोई बाहरी सेवाएँ, Docker कंटेनर, या अतिरिक्त लाइब्रेरी नहीं।

## चरण 1: aspose ocr निर्भरता और लाइसेंस जोड़ें (वैकल्पिक)
सबसे पहले, सुनिश्चित करें कि Aspose OCR JAR आपके क्लासपाथ पर है। यदि आप Maven उपयोग करते हैं, तो जोड़ें:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

यदि आपके पास लाइसेंस नहीं है, तो लाइब्रेरी मूल्यांकन मोड में चलती है; कोड उसी तरह काम करता है। लाइसेंस लोड करने के लिए (उत्पादन के लिए अनुशंसित), `Aspose.OCR.lic` को अपने resources फ़ोल्डर में रखें और उपयोग करें:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **प्रो टिप:** लाइसेंस फ़ाइल को संस्करण नियंत्रण से बाहर रखें ताकि आकस्मिक एक्सपोज़र से बचा जा सके।

## चरण 2: थ्रेड‑सेफ़ `OcrEngine` इंस्टेंस बनाएं
`OcrEngine` Aspose OCR की कोर क्लास है। यह **थ्रेड‑सेफ़** है जब एक ही इंस्टेंस को कार्यों के बीच साझा किया जाता है, क्योंकि अंतर्निहित भाषा मॉडल एक बार लोड होते हैं और पुनः उपयोग होते हैं।

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

एक ही इंजन को पुनः उपयोग करने से मेमोरी बचती है—इसे ऐसे सोचें जैसे एक भारी वजन वाला विशेषज्ञ जो हर पृष्ठ के लिए नया विशेषज्ञ नियुक्त करने के बजाय काम पर बना रहता है।

## चरण 3: स्थिर थ्रेड पूल जावा सेट अप करें
`Executors.newFixedThreadPool(int)` एक निश्चित संख्या में थ्रेड वाले थ्रेड पूल बनाता है।  
अब हम वह पूल बनाते हैं जो OCR कार्यों को समानांतर रूप से निष्पादित करेगा। हम इसे लॉजिकल प्रोसेसर की संख्या के अनुसार आकार देते हैं ताकि हर कोर को काम मिले बिना ओवरसब्सक्राइब किए।

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

एक स्थिर पूल आपको निर्धारक संसाधन उपयोग देता है, जो बड़ी मात्रा में छवियों को प्रोसेस करने पर महत्वपूर्ण है।

## चरण 4: उन PNG फ़ाइलों की सूची बनाएं जिन्हें आप प्रोसेस करना चाहते हैं (PNG से पाठ निकालें)
उन फ़ाइल पाथों को एकत्र करें जिन्हें आप OCR करना चाहते हैं। उत्पादन में आप एक डायरेक्टरी स्कैन कर सकते हैं या डेटाबेस क्वेरी कर सकते हैं; यहाँ हम बस कुछ उदाहरण सूचीबद्ध करते हैं।

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **नोट:** स्वचालित फ़ॉर्मेट पहचान के लिए `.png` एक्सटेंशन आवश्यक है, लेकिन JPEG या TIFF फ़ाइलें भी Aspose OCR के साथ समान रूप से काम करती हैं।

## चरण 5: OCR कार्य सबमिट करें – समानांतर OCR प्रोसेसिंग
`Callable` एक फ़ंक्शनल इंटरफ़ेस है जो `Runnable` के समान है लेकिन परिणाम लौटाता है और जाँचित अपवाद फेंक सकता है।  
प्रत्येक छवि एक `Callable<String>` बन जाती है जो पहचाना गया पाठ लौटाती है। क्योंकि `OcrEngine` इंस्टेंस साझा किया गया है, हमें केवल फ़ाइल पाथ को कार्य में पास करने की आवश्यकता है।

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

काम को `Future` में लपेटने से हम सभी कार्यों को तुरंत शुरू कर सकते हैं और बाद में मूल क्रम में परिणाम एकत्र कर सकते हैं—**स्कैन किए गए पृष्ठों के पाठ को** एकल दस्तावेज़ में वापस बदलने के लिए परिपूर्ण।

## चरण 6: परिणाम प्राप्त करें और प्रदर्शित करें (स्कैन किए गए पृष्ठों के पाठ को बदलें)
`Future` असिंक्रोनस गणना के परिणाम को दर्शाता है।  
अब हम प्रत्येक `Future` के समाप्त होने की प्रतीक्षा करते हैं और OCR आउटपुट को प्रिंट करते हैं। `get()` कॉल केवल विशिष्ट कार्य के लिए ब्लॉक करता है, पूरे पूल के लिए नहीं।

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

सामान्य कंसोल आउटपुट इस प्रकार दिखता है:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

यदि आप परिणामों को फ़ाइलों में लिखना पसंद करते हैं, तो `System.out.println` को `Files.writeString` से बदलें।

## चरण 7: एक्ज़ीक्यूटर सर्विस को साफ़-सुथरे ढंग से बंद करें
जब सभी कार्य पूर्ण हो जाएँ, तो आपको **एक्ज़ीक्यूटर सर्विस को बंद** करना चाहिए; अन्यथा नॉन‑डेमन थ्रेड JVM को जीवित रखेंगे और मेमोरी लीक का कारण बन सकते हैं।

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

`awaitTermination` पैटर्न पूल को फोर्स्ड शटडाउन से पहले चल रहे कार्य को समाप्त करने का अवसर देता है—किसी भी लंबी अवधि चलने वाले Java एप्लिकेशन के लिए एक सर्वोत्तम प्रथा।

## सामान्य समस्याएँ और ट्रबलशूटिंग
- **Out‑of‑memory त्रुटियाँ** – सुनिश्चित करें कि आप कोर की संख्या के अनुसार आकार वाला स्थिर पूल उपयोग कर रहे हैं; एक कैश्ड पूल कई फ़ाइलों को प्रोसेस करते समय हजारों थ्रेड बना सकता है।  
- **लाइसेंस नहीं मिला** – पुष्टि करें कि `Aspose.OCR.lic` क्लासपाथ पर है और `License.load` को दिया गया पाथ वास्तविक स्थान से मेल खाता है।  
- **गलत भाषा पहचान** – यदि डिफ़ॉल्ट भाषा पहचान गैर‑अंग्रेज़ी दस्तावेज़ों के लिए विफल हो, तो `engine.getLanguage()` को स्पष्ट रूप से सेट करें।  
- **फ़ाइल नहीं मिली** – पूर्ण पाथ उपयोग करें या जांचें कि आपके Java प्रक्रिया की कार्यशील डायरेक्टरी PNG फ़ाइलों वाले फ़ोल्डर की ओर इशारा कर रही है।

## अक्सर पूछे जाने वाले प्रश्न
**Q: क्या मैं इस विधि को अन्य इमेज फ़ॉर्मेट्स के साथ उपयोग कर सकता हूँ?**  
A: हाँ। Aspose OCR स्वचालित रूप से JPEG, TIFF, BMP, और GIF फ़ाइलों का पता लगाता है; बस अपनी सूची में फ़ाइल एक्सटेंशन बदल दें।

**Q: 4‑कोर मशीन पर मुझे कितने थ्रेड्स आवंटित करने चाहिए?**  
A: एक सामान्य नियम यह है कि पूल आकार को लॉजिकल प्रोसेसर की संख्या से मिलाएँ—इसलिए `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` चार थ्रेड बनाता है।

**Q: क्या Aspose OCR अंग्रेज़ी के अलावा अन्य भाषाओं को समर्थन देता है?**  
A: बिल्कुल। लाइब्रेरी 30 से अधिक भाषाओं का समर्थन करती है, जिसमें चीनी, अरबी, और रूसी शामिल हैं, प्रत्येक का अपना OCR मॉडल है।

**Q: यदि एक OCR कार्य अपवाद फेंके तो क्या होता है?**  
A: अपवाद `Future` में लिपटा होता है। जब आप `future.get()` कॉल करते हैं, तो यह `ExecutionException` को पुनः फेंकेगा। इसे try‑catch ब्लॉक से संभालें ताकि समस्या वाली फ़ाइल को लॉग किया जा सके और प्रोसेसिंग जारी रखी जा सके।

**Q: क्या एक ही `OcrEngine` को थ्रेड्स के बीच पुनः उपयोग करना सुरक्षित है?**  
A: हाँ, इंजन को थ्रेड‑सेफ़ डिज़ाइन किया गया है जब आप पहली बार उपयोग के बाद उसकी कॉन्फ़िगरेशन को बदलने से बचते हैं। कार्य सबमिट करने से पहले इंजन को एक बार बनाएं।

## निष्कर्ष
**स्थिर थ्रेड पूल जावा** को Aspose OCR के थ्रेड‑सेफ़ `OcrEngine` के साथ मिलाकर, आप बड़े PNG संग्रह से पाठ निकालने में लगने वाले समय को काफी घटा सकते हैं। यह पैटर्न CPU कोर की संख्या के साथ स्केल करता है, मेमोरी उपयोग को पूर्वानुमेय रखता है, और एक्ज़ीक्यूटर सर्विस के साफ़ शटडाउन को सुनिश्चित करता है। आप कोड को फ़ाइलों में परिणाम लिखने, डेटाबेस के साथ एकीकृत करने, या निकाले गए पाठ को डाउनस्ट्रीम NLP पाइपलाइन में जोड़ने के लिए स्वतंत्र रूप से अनुकूलित कर सकते हैं।

---

**अंतिम अपडेट:** 2026-12-07  
**परीक्षण किया गया:** Aspose.OCR 23.9 for Java  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल
- [जावा में समानांतर OCR के लिए स्थिर थ्रेड पूल बनाएं](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [जावा में बैच इमेज OCR - PNG फ़ाइलों से तेज़ी से पाठ निकालें](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [जावा में इमेज को टेक्स्ट में बदलें - बैच OCR प्रोसेसिंग गाइड](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}