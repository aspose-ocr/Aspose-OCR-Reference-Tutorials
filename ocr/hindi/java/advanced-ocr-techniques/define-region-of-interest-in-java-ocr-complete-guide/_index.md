---
category: general
date: 2026-12-18
description: Java OCR Maven dependency जोड़ें, region of interest सेट करें, और Java
  में Aspose OCR का उपयोग करके रसीद छवि से टेक्स्ट निकालें।
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Aspose OCR के लिए Java OCR Maven dependency जोड़ें और लाइब्रेरी को
  कॉन्फ़िगर करना, region of interest सेट करना, तथा कुछ ही कोड लाइनों में रसीद छवि
  से टेक्स्ट निकालना सीखें।
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Java OCR Maven dependency – Aspose OCR लाइब्रेरी को कैसे जोड़ें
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
title: Java OCR Maven dependency को कैसे जोड़ें और ROI निर्धारित करें
url: /hi/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# जावा OCR Maven निर्भरता कैसे जोड़ें और ROI परिभाषित करें

यदि आपको **Java में टेक्स्ट पहचानने** की आवश्यकता है लेकिन छवि के एक विशिष्ट भाग तक स्कैन को सीमित करना चाहते हैं, तो पहला कदम Aspose OCR के लिए **java ocr maven dependency** जोड़ना है। यह ट्यूटोरियल आपको Maven आर्टिफैक्ट जोड़ने, ROI (Region of Interest) को कॉन्फ़िगर करने, और वांछित टेक्स्ट निकालने की प्रक्रिया दिखाता है—रसीदें, इनवॉइस, या किसी भी दस्तावेज़ के लिए उपयुक्त जहाँ संबंधित टेक्स्ट पूर्वनिर्धारित स्थान पर होता है।

## त्वरित उत्तर
- **कौन सा Maven कोऑर्डिनेट OCR इंजन जोड़ता है?** `com.aspose:aspose-ocr:24.10` (या नवीनतम)।
- **OCR इंजन को दर्शाने वाली क्लास कौन सी है?** `OcrEngine`।
- **OCR को एक आयत तक सीमित कैसे करें?** `java.awt.Rectangle` को `RecognitionSettings.setRegionOfInterest` में पास करें।
- **क्या मैं रसीद की छवि से टेक्स्ट निकाल सकता हूँ?** हाँ—कुल लाइन के आसपास ROI सेट करें और `recognizeImage` कॉल करें।
- **उत्पादन के लिए लाइसेंस चाहिए?** एक व्यावसायिक लाइसेंस आवश्यक है; मूल्यांकन के लिए फ्री ट्रायल काम करता है।

## Java OCR Maven निर्भरता क्या है?
`java ocr maven dependency` वह Maven आर्टिफैक्ट है जो Aspose OCR लाइब्रेरी को आपके Java प्रोजेक्ट में लाता है। इसे जोड़ने से सभी आवश्यक बाइनरीज़, भाषा पैक्स, और नेटिव रिसोर्सेज़ शामिल हो जाते हैं, जिससे आप बाहरी सेवाओं के बिना OCR कर सकते हैं।

## Aspose OCR के साथ Region of Interest (ROI) क्यों उपयोग करें?
विशिष्ट आयत पर OCR केंद्रित करने से छवि के अप्रासंगिक भागों की अनावश्यक प्रोसेसिंग समाप्त हो जाती है, जिससे CPU उपयोग में 70 % तक कमी और फ़ॉल्स‑पॉज़िटिव पहचान में लगभग 40 % तक कमी आती है। यह विशेष रूप से बड़ी संख्या में रसीदें या इनवॉइस प्रोसेस करते समय लाभदायक है जहाँ केवल छोटा क्षेत्र आवश्यक टेक्स्ट रखता है।

## आपको क्या चाहिए
- Java 17 (या कोई भी नवीनतम JDK)।
- Aspose.OCR Maven निर्भरता (अगले सेक्शन देखें)।
- `receipt.png` जैसी इमेज फ़ाइल जिसमें वह टेक्स्ट हो जिसे आप निकालना चाहते हैं।
- IntelliJ IDEA, Eclipse, या VS Code जैसे IDE।

बस इतना ही। कोई बाहरी सेवाएँ नहीं, कोई भारी फ्रेमवर्क नहीं।

## Java OCR Maven निर्भरता कैसे जोड़ें?
अपने प्रोजेक्ट में Aspose OCR को शामिल करने के लिए, लाइब्रेरी के Maven कोऑर्डिनेट्स को डिपेंडेंसी के रूप में जोड़ें। Maven बिल्ड के दौरान आवश्यक JAR फ़ाइलें और नेटिव रिसोर्सेज़ डाउनलोड कर लेगा, जिससे OCR क्लासेज़ आपके कोड में उपलब्ध हो जाएँगी।

अपने `pom.xml` के `<dependencies>` सेक्शन के भीतर निम्न एंट्री जोड़ें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

फ़ाइल सहेजने के बाद, Maven लाइब्रेरी को स्वचालित रूप से डाउनलोड कर लेगा। अब आप अपने Java स्रोत फ़ाइलों में Aspose OCR क्लासेज़ इम्पोर्ट कर सकते हैं।

## चरण 1: OCR इंजन को इनिशियलाइज़ करें – किसी भी Java OCR ट्यूटोरियल की नींव

`OcrEngine` Aspose OCR की मुख्य क्लास है जो भाषा डेटा लोड करती है और टेक्स्ट निकालने के लिए इमेज विश्लेषण करती है।

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Pro tip:** कई इमेज प्रोसेस करते समय इंजन को सिंगलटन रखें; इससे भाषा पैक्स का बार‑बार लोड होना बचता है।

## चरण 2: Region of Interest परिभाषित करें – Java में टेक्स्ट पहचानने के लिए सटीक क्षेत्र निर्धारित करें

`java.awt.Rectangle` एक आयताकार क्षेत्र को दर्शाता है जो उसके शीर्ष‑बाएँ कोने के निर्देशांक (x, y) और पिक्सेल में उसकी चौड़ाई व ऊँचाई से परिभाषित होता है।  
`RecognitionSettings.setRegionOfInterest` OCR इंजन को बताता है कि प्रोसेसिंग को निर्दिष्ट आयत तक सीमित किया जाए।

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

रसीद पर कुल राशि वाले आयत पर फोकस करके आप OCR को तेज़ बनाते हैं और अनावश्यक शब्दों को लौटने से रोकते हैं।

## चरण 3: पहचान चलाएँ – हमारे Java OCR ट्यूटोरियल का मूल

`OcrResult` OCR ऑपरेशन का परिणाम रखता है, जिसमें निकाला गया टेक्स्ट और कॉन्फिडेंस जानकारी शामिल है।

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

यदि आपको मजबूत एरर हैंडलिंग चाहिए तो कॉल को try‑catch ब्लॉक में रखें; इस गाइड के लिए सीधा तरीका प्रवाह को स्पष्ट रखता है।

## चरण 4: निकाले गए टेक्स्ट को आउटपुट करें – पुष्टि करें कि आपने ROI सफलतापूर्वक परिभाषित किया है

`ocrResult.getText()` से परिणाम प्रिंट करें। कंसोल केवल ROI के भीतर मौजूद टेक्स्ट दिखाएगा।

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### अपेक्षित आउटपुट
यदि नीचे‑दाएँ आयत में शब्द **TOTAL $12.34** है, तो कंसोल प्रिंट करेगा:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

खाली स्ट्रिंग दर्शाती है कि आयत किसी भी पहचान योग्य अक्षर से नहीं मिलती—इसे अपने कोऑर्डिनेट्स की त्वरित जाँच के रूप में उपयोग करें।

## सामान्य समस्याएँ और उन्हें कैसे टालें – Java OCR ट्यूटोरियल के लिए एक छोटा FAQ
- **कोऑर्डिनेट्स एक से ऑफ़ हैं?** `Rectangle` शून्य‑आधारित इंडेक्सिंग उपयोग करता है; यदि अक्षर कट रहे हों तो चौड़ाई/ऊँचाई को कुछ पिक्सेल बढ़ाएँ।
- **इमेज स्केलिंग समस्याएँ?** ROI को *स्केल्ड* इमेज डाइमेंशन पर गणना करें, मूल आकार पर नहीं।
- **एकाधिक भाषाएँ?** `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (या कोई अन्य समर्थित भाषा) को `recognizeImage` कॉल से पहले सेट करें। Aspose OCR **30+ भाषाओं** का समर्थन करता है, जो बहुभाषी रसीदों को निकालते समय सटीकता बढ़ाता है।

## उदाहरण का विस्तार – बुनियादी Java OCR ट्यूटोरियल से आगे
- **बैच प्रोसेसिंग:** रसीद इमेज के फ़ोल्डर पर इटरेट करें जबकि वही `OcrEngine` इंस्टेंस पुनः उपयोग करें।
- **डायनामिक ROI:** OpenCV का उपयोग करके कुल लाइन का स्थान पता करें, फिर उन कोऑर्डिनेट्स को Aspose OCR को दें।
- **पोस्ट‑प्रोसेसिंग:** रेगेक्स लागू करके संख्यात्मक राशि निकालें, या निकाले गए स्ट्रिंग्स को डेटाबेस में संग्रहीत करें आगे के विश्लेषण के लिए।

## अक्सर पूछे जाने वाले प्रश्न
**Q: क्या मैं Java OCR Maven निर्भरता को Spring Boot एप्लिकेशन में उपयोग कर सकता हूँ?**  
A: हाँ—सिर्फ Maven आर्टिफैक्ट को अपने `pom.xml` में जोड़ें और `OcrEngine` को Spring bean के रूप में इंजेक्ट करें।

**Q: क्या Aspose OCR सीधे PDF फ़ाइलों के साथ काम करता है?**  
A: लाइब्रेरी PDF पेजों को आंतरिक रूप से इमेज में रास्टराइज़ कर सकती है, जिससे आप किसी भी पेज पर ROI सेट कर सकते हैं।

**Q: अधिकतम समर्थित इमेज आकार क्या है?**  
A: Aspose OCR अतिरिक्त कॉन्फ़िगरेशन की आवश्यकता के बिना **20 MB** तक की इमेज प्रोसेस कर सकता है।

**Q: क्या उत्पादन उपयोग के लिए लाइसेंस आवश्यक है?**  
A: उत्पादन डिप्लॉयमेंट के लिए व्यावसायिक लाइसेंस अनिवार्य है; परीक्षण के लिए एक फ्री इवैल्यूएशन लाइसेंस उपलब्ध है।

**Q: प्रति कॉल कितने अक्षर निकाले जा सकते हैं?**  
A: कोई कठोर सीमा नहीं है; इंजन ROI के भीतर पाया गया पूरा टेक्स्ट लौटाता है, आमतौर पर बड़े क्षेत्रों के लिए कई हजार अक्षर तक।

## निष्कर्ष

अब आप जानते हैं कि **java ocr maven dependency** कैसे जोड़ें, ROI कैसे कॉन्फ़िगर करें, और Aspose OCR का उपयोग करके रसीद इमेज से आवश्यक टेक्स्ट कैसे निकालें। यह वर्कफ़्लो प्रदर्शन को बढ़ाता है, शोर को कम करता है, और आपको पहचान में सूक्ष्म नियंत्रण देता है। विभिन्न आयत आकारों के साथ प्रयोग करें, बैच प्रोसेसिंग आज़माएँ, या OCR चरण को बड़े Java सर्विस में इंटीग्रेट करें—आपकी अगली OCR‑सक्षम सुविधा कुछ ही लाइनों दूर है।

---

**अंतिम अपडेट:** 2026-12-18  
**परीक्षित संस्करण:** Aspose.OCR 24.10 for Java  
**लेखक:** Aspose  

```
ROI text: TOTAL $12.34
```

## संबंधित ट्यूटोरियल

- [Aspose Ocr Java क्विक गाइड के साथ इमेज से टेक्स्ट निकालें](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Aspose Ocr Java उदाहरण: एक क्षेत्र से टेक्स्ट निकालें](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [OCR के लिए इमेज लोड करें और जावा में क्षेत्र से टेक्स्ट निकालें](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}