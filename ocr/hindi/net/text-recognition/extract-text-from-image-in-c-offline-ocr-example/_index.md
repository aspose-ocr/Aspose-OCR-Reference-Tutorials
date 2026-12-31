---
category: general
date: 2026-02-09
description: C# ऑफ़लाइन OCR का उपयोग करके छवि से टेक्स्ट निकालें। एक पूर्ण C# OCR
  उदाहरण दिखाता है कि OCR के लिए छवि कैसे लोड करें, सायरिलिक टेक्स्ट को पहचानें और
  पासपोर्ट से टेक्स्ट निकालें।
draft: false
keywords:
- extract text from image
- c# ocr example
- load image for ocr
- recognize cyrillic text
- recognize text from passport
language: hi
og_description: C# ऑफलाइन OCR के साथ छवि से टेक्स्ट निकालें। एक चरण‑दर‑चरण C# OCR
  उदाहरण सीखें जो OCR के लिए छवि लोड करता है, सायरिलिक टेक्स्ट को पहचानता है और पासपोर्ट
  से टेक्स्ट निकालता है।
og_title: C# में इमेज से टेक्स्ट निकालें – ऑफ़लाइन OCR गाइड
tags:
- OCR
- C#
- Aspose
title: C# में इमेज से टेक्स्ट निकालें – ऑफ़लाइन OCR उदाहरण
url: /hi/net/text-recognition/extract-text-from-image-in-c-offline-ocr-example/
---

# छवि से टेक्स्ट निकालें C# में – ऑफ़लाइन OCR उदाहरण

क्या आपको कभी **छवि से टेक्स्ट निकालने** की ज़रूरत पड़ी है लेकिन नेटवर्क‑निर्भर API के कारण अटके रहे? आप अकेले नहीं हैं। कई डेवलपर्स को समस्या आती है जब OCR सेवा रनटाइम पर भाषा पैक डाउनलोड करने की कोशिश करती है, विशेषकर प्रतिबंधित वातावरण में।

इस गाइड में हम एक **c# ocr example** के माध्यम से चलेंगे जो पूरी तरह ऑफ़लाइन चलता है, OCR के लिए एक छवि लोड करता है, और पासपोर्ट से सिरिलिक टेक्स्ट पहचानता है। अंत तक आपके पास एक तैयार‑चलाने‑योग्य प्रोग्राम होगा जो किसी भी समर्थित छवि की प्लेन‑टेक्स्ट सामग्री को सीधे कंसोल में प्रिंट करेगा।

## आप क्या सीखेंगे

- ऑफ़लाइन प्रोसेसिंग के लिए Aspose.OCR को सेट अप कैसे करें।  
- डिस्क से **OCR के लिए छवि लोड करने** का सटीक कोड।  
- इंजन को **सिरिलिक टेक्स्ट पहचानने** के लिए कैसे कॉन्फ़िगर करें।  
- एक पूर्ण, कॉपी‑पेस्ट‑तैयार **c# ocr example** जो पासपोर्ट‑स्टाइल फोटो से टेक्स्ट निकालता है।  

Aspose के साथ कोई पूर्व अनुभव आवश्यक नहीं है; केवल .NET 6 (या बाद का) SDK और Visual Studio 2022 (या VS Code) पर्याप्त हैं।

---

![पासपोर्ट फोटो पर Aspose OCR का उपयोग करके छवि से टेक्स्ट निकालें](/images/ocr-passport.jpg "छवि से टेक्स्ट निकालें")

## चरण 1: छवि से टेक्स्ट निकालने के लिए प्रोजेक्ट सेट अप करें

कोड लिखने से पहले, सुनिश्चित करें कि Aspose.OCR NuGet पैकेज आपके प्रोजेक्ट में जोड़ा गया है:

```bash
dotnet add package Aspose.OCR
```

> **Pro tip:** नवीनतम स्थिर रिलीज़ (जैसे `13.9.0`) को लॉक करने के लिए `--version` फ़्लैग का उपयोग करें। यह .NET 6 के साथ संगतता सुनिश्चित करता है।

एक नया कंसोल ऐप बनाना इतना ही सरल है:

```bash
dotnet new console -n OfflineOcrDemo
cd OfflineOcrDemo
```

अब आपके पास एक साफ़ प्रारंभिक बिंदु है जहाँ हम **छवि से टेक्स्ट निकालेंगे** बिना इंटरनेट के संपर्क में आए।

## चरण 2: OCR के लिए छवि लोड करें – पासपोर्ट फोटो पढ़ना

OCR इंजन को सबसे पहले एक बिटमैप या स्ट्रीम चाहिए जो चित्र का प्रतिनिधित्व करे। हमारे परिदृश्य में हम **OCR के लिए छवि लोड करेंगे** स्थानीय फ़ाइल `cyrillic_passport.jpg` से।

```csharp
using Aspose.OCR;
using Aspose.OCR.Models;
using System;

// Step 2: Load the image file (this is the “load image for ocr” part)
var imagePath = @"YOUR_DIRECTORY\cyrillic_passport.jpg";

// Validate the file exists – helpful when the path is wrong.
if (!System.IO.File.Exists(imagePath))
{
    Console.WriteLine($"❌ Image not found at {imagePath}");
    return;
}

// ImageStream abstracts the underlying format; it works with JPEG, PNG, etc.
var image = ImageStream.FromFile(imagePath);
```

> **यह क्यों महत्वपूर्ण है:** एक स्ट्रीम प्रदान करने से, न कि कच्चे `Bitmap` को, Aspose को आंतरिक रूप से फ़ॉर्मेट डिटेक्शन संभालने देता है, जिससे बायलरप्लेट और संभावित बग कम होते हैं।

## चरण 3: ऑफ़लाइन मोड कॉन्फ़िगर करें और सिरिलिक भाषा चुनें

Aspose.OCR ऑन‑द‑फ़्लाई भाषा मॉडल डाउनलोड कर सकता है, लेकिन यह ऑफ़लाइन समाधान के उद्देश्य को नकारता है। नेटवर्क कॉल्स को बंद करें और स्पष्ट रूप से इंजन को बताएं कि कौन सी भाषा उपयोग करनी है।

```csharp
// Step 3: Create the OCR engine and switch to offline mode
var ocrEngine = new OcrEngine
{
    Configuration =
    {
        OfflineMode = true,               // No network traffic – perfect for secure environments
        Language = new[] { OcrLanguage.Cyrillic } // We want to **recognize cyrillic text**
    }
};
```

> **विशेष मामला:** यदि बाद में आपको उसी दस्तावेज़ में लैटिन अक्षर पहचानने की आवश्यकता हो, तो बस `OcrLanguage.English` को एरे में जोड़ें। इंजन स्वचालित रूप से बहु‑भाषा पहचान को संभालेगा।

## चरण 4: OCR इंजन चलाएँ और सिरिलिक टेक्स्ट पहचानें

अब हम वास्तव में **पासपोर्ट‑स्टाइल छवियों से टेक्स्ट पहचानते** हैं। `Recognize` मेथड एक समृद्ध परिणाम ऑब्जेक्ट लौटाता है जिसमें प्लेन टेक्स्ट, कॉन्फिडेंस स्कोर, और बाउंडिंग बॉक्स शामिल होते हैं।

```csharp
// Step 4: Perform the OCR operation
OcrResult result = ocrEngine.Recognize(image);

// Step 5: Output the plain text – this is where we finally **extract text from image**
Console.WriteLine("📝 Extracted Text:");
Console.WriteLine("-------------------");
Console.WriteLine(result.PlainText);
```

### अपेक्षित कंसोल आउटपुट

```
📝 Extracted Text:
-------------------
ПАСПОРТ РФ
Иванов Иван Иванович
01.01.1990
...
```

यदि परिणाम गड़बड़ दिखता है, तो दोबारा जांचें कि स्रोत छवि स्पष्ट है और `OfflineMode` के लिए सिरिलिक भाषा पैक Aspose इंस्टॉलेशन फ़ोल्डर में मौजूद है (आमतौर पर `\Aspose.OCR\resources\languages`)।

## पूर्ण C# OCR उदाहरण – संपूर्ण स्रोत कोड

नीचे **c# ocr example** का पूरा कोड दिया गया है। इसे `Program.cs` में कॉपी‑पेस्ट करें और `dotnet run` चलाएँ। **छवि से टेक्स्ट निकालने** के लिए आपको जो कुछ भी चाहिए वह यहाँ है।

```csharp
using Aspose.OCR;
using Aspose.OCR.Models;
using System;

class OfflineExample
{
    static void Main()
    {
        // --------------------------------------------------------------
        // Step 1: Create the OCR engine (offline mode)
        // --------------------------------------------------------------
        var ocrEngine = new OcrEngine
        {
            Configuration =
            {
                OfflineMode = true,                     // No network calls
                Language = new[] { OcrLanguage.Cyrillic } // Recognize Cyrillic text
            }
        };

        // --------------------------------------------------------------
        // Step 2: Load the image for OCR (passport photo)
        // --------------------------------------------------------------
        var imagePath = @"YOUR_DIRECTORY\cyrillic_passport.jpg";

        if (!System.IO.File.Exists(imagePath))
        {
            Console.WriteLine($"❌ Image not found at {imagePath}");
            return;
        }

        var image = ImageStream.FromFile(imagePath);

        // --------------------------------------------------------------
        // Step 3: Recognize the text
        // --------------------------------------------------------------
        var result = ocrEngine.Recognize(image);

        // --------------------------------------------------------------
        // Step 4: Output the plain text (the final extraction)
        // --------------------------------------------------------------
        Console.WriteLine("📝 Extracted Text:");
        Console.WriteLine("-------------------");
        Console.WriteLine(result.PlainText);
    }
}
```

### उदाहरण चलाना

```bash
dotnet run
```

आपको कंसोल में सिरिलिक में पासपोर्ट विवरण प्रिंट होते दिखेंगे। यही वह क्षण है जब आप जानते हैं कि आपका **छवि से टेक्स्ट निकालने** पाइपलाइन काम कर रहा है।

## सामान्य समस्याएँ और उनके समाधान

| लक्षण | संभावित कारण | समाधान |
|---------|--------------|-----|
| खाली `PlainText` | गलत भाषा मॉडल या छवि बहुत धुंधली | `OfflineMode` भाषा में `Cyrillic` शामिल है यह सुनिश्चित करें और छवि कंट्रास्ट बढ़ाएँ |
| `System.DllNotFoundException` | नेटीव Aspose OCR बाइनरीज़ गायब हैं | NuGet पैकेज को पुनः‑इंस्टॉल करें या `Aspose.OCR.Native.dll` को आउटपुट फ़ोल्डर में कॉपी करें |
| बड़ी छवियों पर धीमी प्रदर्शन | इंजन पूरी रेज़ोल्यूशन प्रोसेस करता है | `ImageStream` में देने से पहले छवि को ≤ 1500 px चौड़ाई तक डाउनस्केल करें |
| गड़बड़ अक्षर | छवि गलत दिशा में घुमी हुई | स्ट्रीम बनाने से पहले `Image.RotateFlip(RotateFlipType.Rotate90FlipNone)` का उपयोग करें |

## अगले कदम – ऑफ़लाइन OCR वर्कफ़्लो का विस्तार

- `ASP.NET Core` में अपलोड की गई फ़ाइलों से निपटते समय `MemoryStream` से **OCR के लिए छवि लोड करें**।  
- पासपोर्ट स्कैन की फ़ोल्डर पर लूप करके बैच मोड में **पासपोर्ट से टेक्स्ट पहचानने** में स्विच करें।  
- परिणाम को **रेगुलर एक्सप्रेशन** के साथ मिलाकर पासपोर्ट नंबर या जन्म तिथि जैसे फ़ील्ड निकालें।  
- मल्टी‑कोर स्पीड‑अप के लिए `ocrEngine.Configuration.UseParallelProcessing = true` के साथ प्रयोग करें।

### निष्कर्ष

हमने अभी आपको दिखाया है कि कैसे एक पूरी तरह ऑफ़लाइन C# OCR पाइपलाइन का उपयोग करके **छवि से टेक्स्ट निकालें**। यह छोटा, स्व-निहित **c# ocr example** एक छवि लोड करता है, इंजन को **सिरिलिक टेक्स्ट पहचानने** के लिए कॉन्फ़िगर करता है, और निकाले गए पासपोर्ट डेटा को प्रिंट करता है—बिना किसी नेटवर्क अनुरोध के।

कोड को अपनी मर्ज़ी से बदलें, अधिक भाषाएँ जोड़ें, या आउटपुट को डेटाबेस में प्लग करें। एक बार जब आप OCR के लिए छवि लोड करने और पासपोर्ट‑स्टाइल फोटो से टेक्स्ट पहचानने की बुनियादों में महारत हासिल कर लेते हैं, तो संभावनाएँ असीमित हैं।

कोई प्रश्न हैं या अपने बदलाव साझा करना चाहते हैं? नीचे टिप्पणी छोड़ें, और कोडिंग का आनंद लें!
