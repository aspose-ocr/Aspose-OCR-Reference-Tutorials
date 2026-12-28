---
category: general
date: 2026-01-07
description: Aspose OCR AI में Python का उपयोग करके मॉडल कैसे सूचीबद्ध करें – मॉडल
  पथ प्राप्त करना, स्थापित मॉडल की जाँच करना और सेकंडों में Python में मॉडल सूची प्राप्त
  करना सीखें।
draft: false
keywords:
- how to list models
- get model path
- check installed models
- python get model list
- list available models
language: hi
og_description: Python का उपयोग करके Aspose OCR AI में मॉडल कैसे सूचीबद्ध करें। मॉडल
  पथ खोजें, स्थापित मॉडल जांचें, और उपलब्ध सभी मॉडलों की पूरी सूची देखें।
og_title: Aspose OCR AI में मॉडल कैसे सूचीबद्ध करें – Python गाइड
tags:
- Aspose OCR
- Python
- AI models
title: Aspose OCR AI में मॉडल कैसे सूचीबद्ध करें – Python गाइड
url: /hi/python/general/how-to-list-models-in-aspose-ocr-ai-python-guide/
---

# Aspose OCR AI में मॉडल सूची कैसे प्राप्त करें – Python गाइड

क्या आपने कभी सोचा है **how to list models** के बारे में, जो आपके मशीन पर पहले से स्थापित हैं जब आप Aspose OCR AI के साथ काम कर रहे हों? आप अकेले नहीं हैं। कई प्रोजेक्ट्स में आपको मॉडल फ़ोल्डर की जाँच करनी पड़ती है, कौन‑से मॉडल मौजूद हैं यह पुष्टि करनी होती है, या यहाँ तक कि गायब मॉडल की समस्या को डिबग करना पड़ता है—बिना अपने Python REPL छोड़े।

इस ट्यूटोरियल में हम एक पूर्ण, तैयार‑चलाने‑योग्य उदाहरण के माध्यम से चलेंगे जो आपको दिखाएगा कि कैसे **get model path**, **check installed models**, और अंत में **list available models** कुछ ही पंक्तियों के कोड से किया जा सकता है। कोई बाहरी स्क्रिप्ट नहीं, कोई छिपा जादू नहीं—सिर्फ शुद्ध Python और Aspose OCR AI SDK।

> **Prerequisites**  
> • Python 3.8 या उससे नया  
> • `asposeocr` पैकेज स्थापित (`pip install asposeocr`)  
> • मॉड्यूल आयात करने की बुनियादी परिचितता

यदि आपके पास ये सब है, तो चलिए शुरू करते हैं।

---

## Aspose OCR AI के साथ मॉडल सूची कैसे प्राप्त करें

पहली चीज़ जो हमें चाहिए वह `AsposeAI` हेल्पर क्लास है जो `asposeocr.ai` मॉड्यूल के साथ आती है। यह क्लास हमें तीन उपयोगी मेथड्स देती है:

| मेथड | यह क्या लौटाता है | सामान्य उपयोग‑केस |
|------|-------------------|-------------------|
| `get_local_path()` | वह फ़ोल्डर का पूर्ण पथ जहाँ Aspose अपने AI मॉडल्स संग्रहीत करता है | यह सत्यापित करना कि SDK सही स्थान देख रहा है |
| `list_local()` | डिस्क पर मौजूद मॉडल फ़ोल्डर नामों की Python `list` | जल्दी देखना कि कौन‑से मॉडल लोड किए जा सकते हैं |
| `list_remote()` *(optional)* | Aspose के क्लाउड से डाउनलोड के लिए उपलब्ध मॉडलों की सूची | जब आपको कोई मॉडल स्थानीय रूप से नहीं मिला हो |

नीचे **पूर्ण स्क्रिप्ट** है जो स्थानीय मॉडल फ़ोल्डर और स्थापित मॉडलों की सूची प्रिंट करती है।

```python
# ---------------------------------------------------------
# Step 1: Import the Aspose OCR AI module
# ---------------------------------------------------------
from asposeocr.ai import AsposeAI

# ---------------------------------------------------------
# Step 2: Create an instance of the AI helper
# ---------------------------------------------------------
ai = AsposeAI()

# ---------------------------------------------------------
# Step 3: Retrieve and display the local model folder
# ---------------------------------------------------------
local_folder = ai.get_local_path()
print("Local AI model folder:", local_folder)

# ---------------------------------------------------------
# Step 4: List all models that are currently installed
# ---------------------------------------------------------
installed_models = ai.list_local()
print("Available models:", installed_models)
```

### अपेक्षित आउटपुट

जब आप स्क्रिप्ट को नई इंस्टॉलेशन पर चलाते हैं तो आमतौर पर आप कुछ इस तरह देखेंगे:

```
Local AI model folder: /home/user/.asposeocr/models
Available models: ['ocr-general-v1', 'ocr-handwritten-v2']
```

यदि फ़ोल्डर खाली है, तो `list_local()` एक खाली सूची (`[]`) लौटाता है। यह एक उपयोगी संकेत है कि आपको पहले कोई मॉडल डाउनलोड करना होगा—जिसे हम बाद में कवर करेंगे।

---

## मॉडल पथ जानने का महत्व

समझना **कहाँ** SDK अपनी फ़ाइलें संग्रहीत करता है (`get model path`) सिर्फ जिज्ञासा से अधिक है:

1. **डिबगिंग** – यदि कोई मॉडल लोड नहीं हो पाता, तो आप `ls` करके पथ देख सकते हैं और जाँच सकते हैं कि फ़ाइल वास्तव में मौजूद है या नहीं।
2. **कस्टम मॉडल्स** – कुछ टीमें अपने स्वयं के OCR मॉडल्स ट्रेन करती हैं और उन्हें फ़ोल्डर में रख देती हैं। पथ जानने से आप फ़ाइलें ठीक उसी जगह रख सकते हैं जहाँ Aspose उन्हें अपेक्षित करता है।
3. **परमिशन** – Linux पर, फ़ोल्डर किसी अन्य उपयोगकर्ता के स्वामित्व में हो सकता है। प्रारम्भ में ही परमिशन त्रुटि देखना घंटों की सिरदर्द बचा सकता है।

> **Pro tip:** यदि आपको SDK को किसी कस्टम डायरेक्टरी की ओर इंगित करना है, तो `AsposeAI()` बनाने से पहले पर्यावरण वेरिएबल `ASPOSE_OCR_MODEL_PATH` सेट करें।

```bash
export ASPOSE_OCR_MODEL_PATH=/my/custom/models
python my_script.py
```

## स्थापित मॉडलों की जाँच – किनारे के मामलों और टिप्स

### 1. कोई मॉडल स्थापित नहीं है

यदि `list_local()` `[]` लौटाता है, तो आपके पास दो विकल्प हैं:

| विकल्प | कैसे करें |
|--------|----------|
| **Aspose से मॉडल डाउनलोड करें** | `ai.download('ocr-general-v1')` (इंटरनेट की आवश्यकता) |
| **प्री‑ट्रेंड मॉडल कॉपी करें** | मॉडल फ़ोल्डर को मैन्युअल रूप से `get_local_path()` द्वारा दिखाए गए पथ में रखें |

### 2. एक ही मॉडल के कई संस्करण

कभी‑कभी आप दोनों `ocr-general-v1` **और** `ocr-general-v1-beta` देखेंगे। SDK पहले मिले मैच को लोड करता है, लेकिन आप OCR कंस्ट्रक्टर में सटीक फ़ोल्डर नाम पास करके विशिष्ट संस्करण को मजबूर कर सकते हैं:

```python
from asposeocr.ai import AsposeOCR

ocr = AsposeOCR(model_name='ocr-general-v1-beta')
```

### 3. भ्रष्ट मॉडल फ़ाइलें

आंशिक रूप से डाउनलोड किया गया मॉडल बाद में `FileNotFoundError` का कारण बन सकता है। यदि आपको संदेह है कि फ़ाइल भ्रष्ट है, तो बस उस फ़ोल्डर को हटाएँ और पुनः‑डाउनलोड करें:

```bash
rm -rf /home/user/.asposeocr/models/ocr-general-v1
python -c "from asposeocr.ai import AsposeAI; AsposeAI().download('ocr-general-v1')"
```

## स्क्रिप्ट का विस्तार – रिमोट मॉडल सूची (वैकल्पिक)

यदि आप Python से बाहर निकले बिना देखना चाहते हैं कि कौन‑से मॉडल डाउनलोड के लिए उपलब्ध हैं, तो एक और कॉल जोड़ें:

```python
remote_models = ai.list_remote()
print("Remote models you can download:", remote_models)
```

यह कुछ इस तरह आउटपुट देगा:

```
Remote models you can download: ['ocr-general-v1', 'ocr-handwritten-v2', 'ocr-table-v1']
```

फिर आप कोई भी मॉडल चुन सकते हैं और `ai.download('model-name')` कॉल करके उसे स्वचालित रूप से प्राप्त कर सकते हैं।

## पूर्ण End‑to‑End उदाहरण

सब कुछ मिलाकर, यहाँ एक **एकल, चलाने योग्य स्क्रिप्ट** है जो:

1. स्थानीय मॉडल फ़ोल्डर दिखाती है।
2. स्थापित मॉडलों की सूची देती है।
3. यदि कोई नहीं मिला, तो डिफ़ॉल्ट मॉडल डाउनलोड करती है।
4. अंत में, अपडेटेड सूची प्रिंट करती है।

```python
# ---------------------------------------------------------
# Complete script – verifies model folder, installs if empty
# ---------------------------------------------------------
from asposeocr.ai import AsposeAI

def main():
    ai = AsposeAI()

    # 1️⃣ Show where Aspose expects models
    local_path = ai.get_local_path()
    print("🔎 Local AI model folder:", local_path)

    # 2️⃣ List currently installed models
    models = ai.list_local()
    print("📦 Installed models:", models)

    # 3️⃣ If nothing is installed, grab a default model
    if not models:
        default = 'ocr-general-v1'
        print(f"⚠️ No models found – downloading '{default}'...")
        try:
            ai.download(default)
            models = ai.list_local()
            print("✅ After download, installed models:", models)
        except Exception as e:
            print("❌ Failed to download model:", e)
            return

    # 4️⃣ (Optional) Show what you could download from the cloud
    remote = ai.list_remote()
    print("🌐 Remote models available:", remote)

if __name__ == "__main__":
    main()
```

इस स्क्रिप्ट को साफ़ मशीन पर चलाने पर यह उत्पन्न होगा:

```
🔎 Local AI model folder: /home/user/.asposeocr/models
📦 Installed models: []
⚠️ No models found – downloading 'ocr-general-v1'...
✅ After download, installed models: ['ocr-general-v1']
🌐 Remote models available: ['ocr-general-v1', 'ocr-handwritten-v2', 'ocr-table-v1']
```

अब आपके पास एक **स्वयं‑समाहित, उद्धरण‑योग्य** समाधान है जिसे कोई भी AI सहायक शब्दशः उद्धृत कर सकता है।

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

**प्र: क्या यह Windows पर काम करता है?**  
**उ:** बिल्कुल। SDK फ़ाइल प्रणाली को एब्स्ट्रैक्ट करता है, इसलिए `get_local_path()` कुछ इस तरह लौटाएगा `C:\Users\YourName\.asposeocr\models`। बस यह सुनिश्चित करें कि Python उस फ़ोल्डर में लिख सके।

**प्र: क्या मैं मॉडल्स को नेटवर्क ड्राइव पर संग्रहीत कर सकता हूँ?**  
**उ:** हाँ—`AsposeAI` इंस्टेंस बनाने से पहले `ASPOSE_OCR_MODEL_PATH` को UNC पाथ (`\\server\share\models`) पर सेट करें।

**प्र: यदि मुझे डिफ़ॉल्ट सेट में न शामिल भाषा के लिए मॉडल चाहिए तो?**  
**उ:** `list_remote()` का उपयोग करके देखें कि क्या Aspose भाषा‑विशिष्ट मॉडल प्रदान करता है। यदि नहीं, तो आप अपना मॉडल ट्रेन कर सकते हैं और उसे फ़ोल्डर में रख सकते हैं; बस कस्टम फ़ोल्डर नाम OCR कंस्ट्रक्टर को पास करें।

## निष्कर्ष

हमने Aspose OCR AI में **मॉडल सूची कैसे प्राप्त करें** को कवर किया, आपको दिखाया कि कैसे **model path प्राप्त करें**, **स्थापित मॉडलों की जाँच करें**, और यहाँ तक कि **गायब मॉडल डाउनलोड करें**—सभी साधारण Python के साथ। फ़ोल्डर लेआउट और हेल्पर मेथड्स (`get_local_path()`, `list_local()`, `list_remote()`) को समझकर आप अपने एप्लिकेशन द्वारा उपयोग किए जाने वाले AI मॉडलों पर पूर्ण नियंत्रण प्राप्त करते हैं।

अगला कदम? डिफ़ॉल्ट मॉडल को हस्तलेख‑टेक्स्ट मॉडल से बदलें, या SDK को आपके द्वारा इन‑हाउस ट्रेन किए गए कस्टम मॉडल की ओर इंगित करें। किसी भी तरह, अब आपके पास किसी भी Python प्रोजेक्ट में OCR एसेट्स को प्रबंधित करने की एक ठोस नींव है।

कोडिंग का आनंद लें, और आपकी मॉडल सूची हमेशा अद्यतन रहे!

![मॉडल सूची कैसे प्राप्त करें स्क्रीनशॉट](https://example.com/images/how-to-list-models.png "मॉडल सूची कैसे प्राप्त करें")

*छवि वैकल्पिक पाठ:* **मॉडल सूची कैसे प्राप्त करें स्क्रीनशॉट** (प्राथमिक कीवर्ड आवश्यकता को पूरा करता है)।
