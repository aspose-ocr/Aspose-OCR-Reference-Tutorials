---
category: general
date: 2026-01-10
description: Aspose OCR का उपयोग करके C# में छवि से टेक्स्ट को पहचानना, टेक्स्ट के
  निर्देशांक निकालना, और रसीद को JSON में बदलना सीखें। चरण‑दर‑चरण ट्यूटोरियल।
draft: false
keywords:
- recognize text from image
- how to extract text
- extract text coordinates
- convert receipt to json
language: hi
og_description: Aspose OCR का उपयोग करके C# में छवि से टेक्स्ट पहचानें। यह गाइड दिखाता
  है कि टेक्स्ट कैसे निकालें, निर्देशांक कैसे प्राप्त करें, और रसीद को JSON में कैसे
  बदलें।
og_title: छवि से टेक्स्ट पहचानें – पूर्ण C# OCR ट्यूटोरियल
tags:
- OCR
- C#
- Aspose
title: C# में छवि से टेक्स्ट पहचानें – OCR और JSON का पूर्ण गाइड
url: /hi/net/text-recognition/recognize-text-from-image-in-c-complete-guide-to-ocr-and-jso/
---

# इमेज से टेक्स्ट पहचानें – पूर्ण C# OCR ट्यूटोरियल

क्या आपको कभी इमेज से टेक्स्ट पहचानने की ज़रूरत पड़ी है लेकिन यह नहीं पता था कि कौन सी लाइब्रेरी चुनें? आप अकेले नहीं हैं। कई वास्तविक‑दुनिया के ऐप्स—जैसे खर्च ट्रैकर, रसीद स्कैनर, या दस्तावेज़ आर्काइवर—में टेक्स्ट को विश्वसनीय रूप से निकालना पहला बाधा है।  

इस ट्यूटोरियल में हम **टेक्स्ट कैसे निकालें** को समझेंगे, उसके बाउंडिंग बॉक्स निकालेंगे, और अंत में Aspose.OCR for .NET का उपयोग करके **रसीद को JSON में बदलें**। अंत तक आपके पास एक स्व-निहित C# प्रोजेक्ट होगा जो रसीद की फोटो लेता है और विश्वसनीयता स्कोर और निर्देशांक के साथ एक साफ़ JSON फ़ाइल बनाता है।

## आपको क्या चाहिए

- **.NET 6.0 SDK** (या कोई भी बाद का संस्करण)। पुराने फ्रेमवर्क भी काम करेंगे, लेकिन .NET 6 आधुनिक लाइब्रेरीज़ के लिए उपयुक्त है।
- **Visual Studio 2022** या VS Code के साथ C# एक्सटेंशन।
- **Aspose.OCR for .NET** NuGet पैकेज (`Aspose.OCR` और `Aspose.OCR.Output`)। आप इसे पैकेज मैनेजर कंसोल के माध्यम से इंस्टॉल कर सकते हैं:

```powershell
Install-Package Aspose.OCR
Install-Package Aspose.OCR.Output
```

- एक नमूना रसीद इमेज (जैसे, `receipt.jpg`) जिसे आप बाद में संदर्भित करने वाले फ़ोल्डर में रखें।

बस इतना ही—कोई अतिरिक्त SDK नहीं, कोई नेटिव बाइनरी नहीं, सिर्फ शुद्ध मैनेज्ड कोड।

## चरण 1: नया कंसोल प्रोजेक्ट बनाएं

सबसे पहले, एक कंसोल ऐप बनाएं। यह UI ओवरहेड के बिना OCR का परीक्षण करने का सबसे तेज़ तरीका है।

```csharp
// Program.cs
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // We'll fill this in later.
        }
    }
}
```

> **Pro tip:** प्रोजेक्ट फ़ोल्डर को व्यवस्थित रखें; `Resources` नामक एक सब‑फ़ोल्डर बनाएं और उसमें `receipt.jpg` रखें। इससे पाथ हैंडलिंग आसान हो जाती है।

## चरण 2: रसीद इमेज लोड करें

अब हम वास्तव में **इमेज से टेक्स्ट पहचानते** हैं। पहला कदम OCR इंजन को फ़ाइल की ओर इंगित करना है।

```csharp
// Inside Main()
string imagePath = @"Resources/receipt.jpg";
if (!System.IO.File.Exists(imagePath))
{
    Console.WriteLine($"❌ Image not found at {imagePath}");
    return;
}

// Initialise the OCR engine
OcrEngine ocrEngine = new OcrEngine
{
    Image = ImageStream.FromFile(imagePath)
};

Console.WriteLine("✅ Image loaded successfully.");
```

हम लोड को सरल अस्तित्व जाँच में क्यों लपेटते हैं? क्योंकि प्रोडक्शन में अक्सर उपयोगकर्ता अपलोड्स होते हैं जो गायब या भ्रष्ट हो सकते हैं। समस्या को जल्दी पकड़ना बाद में अस्पष्ट अपवादों से बचाता है।

## चरण 3: OCR निष्पादित करें – **इमेज से टेक्स्ट पहचानें**

इमेज मेमोरी में होने पर, हम Aspose से **इमेज से टेक्स्ट पहचानने** के लिए कहते हैं। यह ऑपरेशन सिंक्रोनस है और एक समृद्ध परिणाम सेट लौटाता है।

```csharp
// Still inside Main()
try
{
    ocrEngine.Recognize();
    Console.WriteLine("🧠 OCR completed.");
}
catch (Exception ex)
{
    Console.WriteLine($"❗ OCR failed: {ex.Message}");
    return;
}
```

पर्दे के पीछे Aspose एक न्यूरल नेटवर्क चलाता है जो लाखों अक्षरों पर प्रशिक्षित है। इंजन `ocrEngine.Text`, `ocrEngine.RecognitionResult`, और `OcrRegion` ऑब्जेक्ट्स का संग्रह भरता है जो निर्देशांक रखता है। यह अगला कदम करने के लिए बिल्कुल आवश्यक है।

## चरण 4: **टेक्स्ट कैसे निकालें** – कच्ची स्ट्रिंग प्राप्त करना

यदि आपको केवल साधारण टेक्स्ट चाहिए (शायद तेज़ खोज के लिए), तो आप इसे सीधे इंजन से निकाल सकते हैं:

```csharp
string plainText = ocrEngine.Text;
Console.WriteLine("\n--- Extracted Text ---");
Console.WriteLine(plainText);
```

आप देखेंगे कि OCR ने पैराग्राफ सीमाओं को पहचानते हुए लाइन ब्रेक्स डाले हैं। कई रसीद‑स्कैनिंग परिदृश्यों में कच्ची स्ट्रिंग पर्याप्त होती है कुल, तिथियां, या विक्रेता नाम सरल रेगेक्स से निकालने के लिए।

## चरण 5: **टेक्स्ट निर्देशांक निकालें** – प्रत्येक शब्द के लिए बाउंडिंग बॉक्स

अक्सर आपको यह जानना होता है कि इमेज पर किसी विशेष टेक्स्ट का *कहाँ* स्थित है—उदाहरण के लिए, UI में कुल राशि को हाइलाइट करने के लिए। Aspose यह `OcrRegion` ऑब्जेक्ट्स के माध्यम से देता है।

```csharp
Console.WriteLine("\n--- Text Coordinates (extract text coordinates) ---");
foreach (var region in ocrEngine.RecognitionResult.Regions)
{
    // Each region represents a word or a line depending on the engine settings.
    string word = region.Text;
    var bounds = region.BoundingBox; // X, Y, Width, Height
    Console.WriteLine($"Word: \"{word}\" | Box: X={bounds.X}, Y={bounds.Y}, W={bounds.Width}, H={bounds.Height}");
}
```

ध्यान दें कि हम प्रत्येक पहचाने गए सेगमेंट के लिए **टेक्स्ट निर्देशांक निकालने** पर लूप कर रहे हैं। निर्देशांक मूल इमेज के सापेक्ष होते हैं, इसलिए आप उन्हें ग्राफ़िक्स कैनवास या HTML `<canvas>` एलिमेंट में ओवरले कर सकते हैं।

## चरण 6: **रसीद को JSON में बदलें** – विस्तृत परिणाम सहेजना

अब वह भाग आता है जो सब कुछ जोड़ता है: हम एक मशीन‑पठनीय संरचना चाहते हैं जिसमें टेक्स्ट, विश्वसनीयता स्कोर, और बाउंडिंग बॉक्स शामिल हों। Aspose `JsonSaveOptions` के साथ आता है जो इसे आसान बनाता है।

```csharp
// Define where the JSON will be saved
string jsonPath = @"Resources/receipt.json";

// Configure JSON options to keep confidence and bounding boxes
JsonSaveOptions jsonOptions = new JsonSaveOptions
{
    IncludeConfidence = true,
    IncludeBoundingBoxes = true
};

// Save the OCR result
ocrEngine.Save(jsonPath, jsonOptions);
Console.WriteLine($"\n💾 Detailed OCR results saved to {jsonPath}");
```

परिणामी फ़ाइल कुछ इस तरह दिखती है (संक्षिप्तता के लिए छोटा किया गया):

```json
{
  "Regions": [
    {
      "Text": "Store",
      "Confidence": 0.99,
      "BoundingBox": { "X": 45, "Y": 120, "Width": 80, "Height": 20 }
    },
    {
      "Text": "Total",
      "Confidence": 0.97,
      "BoundingBox": { "X": 300, "Y": 560, "Width": 70, "Height": 22 }
    }
    // ... more regions ...
  ]
}
```

अब आपके पास एक **रसीद को JSON में बदलें** आर्टिफैक्ट है जिसे डाउनस्ट्रीम सेवाओं में फीड किया जा सकता है—जैसे खर्च‑रिपोर्ट API, एनालिटिक्स पाइपलाइन, या यहाँ तक कि एक सरल UI जो प्रत्येक शब्द के चारों ओर आयत बनाता है।

## पूर्ण कार्यशील उदाहरण

सभी भागों को जोड़ते हुए, यहाँ पूरा `Program.cs` है जिसे आप अपने प्रोजेक्ट में कॉपी‑पेस्ट कर सकते हैं:

```csharp
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Load the image
            // -------------------------------------------------
            string imagePath = @"Resources/receipt.jpg";
            if (!System.IO.File.Exists(imagePath))
            {
                Console.WriteLine($"❌ Image not found at {imagePath}");
                return;
            }

            OcrEngine ocrEngine = new OcrEngine
            {
                Image = ImageStream.FromFile(imagePath)
            };
            Console.WriteLine("✅ Image loaded.");

            // -------------------------------------------------
            // 2️⃣ Run OCR – recognize text from image
            // -------------------------------------------------
            try
            {
                ocrEngine.Recognize();
                Console.WriteLine("🧠 OCR completed.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❗ OCR failed: {ex.Message}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Extract plain text (how to extract text)
            // -------------------------------------------------
            Console.WriteLine("\n--- Extracted Text ---");
            Console.WriteLine(ocrEngine.Text);

            // -------------------------------------------------
            // 4️⃣ Get coordinates (extract text coordinates)
            // -------------------------------------------------
            Console.WriteLine("\n--- Text Coordinates ---");
            foreach (var region in ocrEngine.RecognitionResult.Regions)
            {
                var box = region.BoundingBox;
                Console.WriteLine($"Word: \"{region.Text}\" | Box: X={box.X}, Y={box.Y}, W={box.Width}, H={box.Height}");
            }

            // -------------------------------------------------
            // 5️⃣ Save detailed JSON (convert receipt to json)
            // -------------------------------------------------
            string jsonPath = @"Resources/receipt.json";
            JsonSaveOptions jsonOptions = new JsonSaveOptions
            {
                IncludeConfidence = true,
                IncludeBoundingBoxes = true
            };
            ocrEngine.Save(jsonPath, jsonOptions);
            Console.WriteLine($"\n💾 JSON saved at {jsonPath}");
        }
    }
}
```

प्रोग्राम चलाएँ (`dotnet run`) और कंसोल आउटपुट देखें। संरचना की पुष्टि के लिए `Resources/receipt.json` खोलें।

## सामान्य प्रश्न और किनारे के मामले

- **अगर इमेज धुंधली है तो?**  
  Aspose OCR 300 dpi या उससे अधिक पर सबसे अच्छा काम करता है। यदि आपको कम विश्वसनीयता स्कोर मिलते हैं, तो इमेज को इंजन में फीड करने से पहले शार्पनिंग फ़िल्टर लागू करने पर विचार करें।

- **क्या मैं कई भाषाएँ पहचान सकता हूँ?**  
  हाँ। `Recognize()` कॉल करने से पहले `ocrEngine.Language = Language.English | Language.Spanish;` सेट करें।

- **मैं आउटपुट को केवल संख्याओं (जैसे, कुल) तक कैसे सीमित करूँ?**  
  साधारण टेक्स्ट मिलने के बाद, `ocrEngine.Text` पर `\d+\.\d{2}` जैसे रेगेक्स चलाएँ। क्योंकि हमारे पास पहले से ही निर्देशांक हैं, आप मिलान किए गए स्ट्रिंग को उसके क्षेत्र में वापस मैप कर सकते हैं दृश्य हाइलाइटिंग के लिए।

- **क्या JSON फ़ॉर्मेट को कस्टमाइज़ किया जा सकता है?**  
  `JsonSaveOptions` क्लास कई फ़्लैग्स प्रदान करता है। यदि आपको पूरी तरह कस्टम स्कीमा चाहिए, तो आप `ocrEngine.RecognitionResult.Regions` पर इटररेट कर सकते हैं और `System.Text.Json` के साथ ऑब्जेक्ट्स को स्वयं सीरियलाइज़ कर सकते हैं।

## निष्कर्ष

हमने अभी दिखाया कि C# में Aspose.OCR का उपयोग करके **इमेज से टेक्स्ट कैसे पहचानें**, **टेक्स्ट कैसे निकालें**, **टेक्स्ट निर्देशांक कैसे निकालें**, और अंत में **रसीद को JSON में कैसे बदलें**। पूरी प्रक्रिया एक ही आसान‑चलाने योग्य कंसोल ऐप में रहती है, जिससे यह प्रोटोटाइप या बड़े सिस्टम में बिल्डिंग ब्लॉक के रूप में उपयुक्त है।

अगले कदम? JSON को ऐसे फ्रंट‑एंड में फीड करने का प्रयास करें जो बाउंडिंग बॉक्स ड्रॉ करता है, या आउटपुट को खर्च‑रिपोर्ट सेवा में जोड़ें। आप विभिन्न इमेज फ़ॉर्मेट (PNG, TIFF) के साथ प्रयोग कर सकते हैं या रसीदों के फ़ोल्डर को बैच‑प्रोसेस कर सकते हैं।

OCR, Aspose, या JSON हैंडलिंग के बारे में और प्रश्न हैं? नीचे टिप्पणी छोड़ें, और कोडिंग का आनंद लें! 

![इमेज से टेक्स्ट पहचानने के लिए रसीद इमेज उदाहरण](receipt.jpg "रसीद इमेज उदाहरण")
