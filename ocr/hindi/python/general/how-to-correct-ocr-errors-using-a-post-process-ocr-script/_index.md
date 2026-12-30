---
category: general
date: 2026-12-30
description: Python में एक पोस्ट‑प्रोसेस OCR चरण जोड़कर OCR त्रुटियों को जल्दी सुधारें।
  यह गाइड एक न्यूनतम स्क्रिप्ट दिखाता है जो सामान्य गलत पढ़ाई को ठीक करती है।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: hi
lastmod: 2026-12-30
og_description: एक छोटे Python स्क्रिप्ट से OCR त्रुटियों को सुधारें। जानिए कैसे OCR
  परिणामों को पोस्ट‑प्रोसेस करके गलत पढ़ाइयों को साफ़ किया जाए और सटीकता बढ़ाई जाए।
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: Python में पोस्ट‑प्रोसेस OCR स्क्रिप्ट के साथ OCR त्रुटियों को सुधारें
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
title: पोस्ट‑प्रोसेस OCR स्क्रिप्ट का उपयोग करके OCR त्रुटियों को कैसे सुधारें
url: /hi/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# OCR त्रुटियों को सुधारने के लिए पोस्ट‑प्रोसेस OCR स्क्रिप्ट का उपयोग कैसे करें

यदि आपको OCR त्रुटियों को सुधारने की आवश्यकता है, तो एक छोटा पोस्ट‑प्रोसेस OCR चरण शोरयुक्त टेक्स्ट को साफ़, पढ़ने योग्य आउटपुट में बदल सकता है। यह ट्यूटोरियल आपको एक पूर्ण Python उदाहरण के माध्यम से ले जाता है जो स्वचालित रूप से सामान्य अंक‑अक्षर भ्रमों को बदलता है।

आप देखेंगे कि कैसे कच्चा OCR टेक्स्ट प्राप्त किया जाता है, पोस्ट‑प्रोसेस OCR फ़ंक्शन बनाया जाता है, उसे हेल्पर ऑब्जेक्ट के साथ रजिस्टर किया जाता है, और प्रोसेसर को चलाकर सुधरा हुआ टेक्स्ट प्राप्त किया जाता है। अंत तक आप इस पैटर्न को किसी भी OCR पाइपलाइन में एकीकृत कर सकते हैं।

## आप क्या बनाएँगे

* एक पुन: उपयोग योग्य `ocr_correction_processor` जो सामान्य अंक‑अक्षर स्वैप को ठीक करता है।  
* `ai` हेल्पर के साथ प्रोसेसर का रजिस्ट्रेशन ताकि इसे कई कॉल में पुन: उपयोग किया जा सके।  
* एक नमूना स्ट्रिंग पर पोस्ट‑प्रोसेस OCR चरण का निष्पादन, जिससे एक साफ़ परिणाम प्राप्त हो।

### आवश्यकताएँ

* Python 3.7+ स्थापित हो।  
* एक OCR लाइब्रेरी जो कच्चा टेक्स्ट लौटाती है (जैसे, Tesseract, Azure OCR, Google Vision)।  
* आपके प्रोजेक्ट का `ai` हेल्पर ऑब्जेक्ट – कोड मानता है कि यह `set_post_processor` और `run_postprocessor` को एक्सपोज़ करता है।

सुधार लॉजिक के लिए कोई बाहरी पैकेज आवश्यक नहीं है।

## चरण 1: सुधार की आवश्यकता वाले कच्चे OCR टेक्स्ट को प्राप्त करें

वास्तविक एप्लिकेशन में OCR इंजन एक स्ट्रिंग लौटाता है जिसमें “0” को “O” या “1” को “I” जैसे अंक‑अक्षर मिश्रण हो सकते हैं। प्रदर्शन के लिए हम एक हार्ड‑कोडेड उदाहरण का उपयोग करेंगे:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

वेरिएबल `raw_text` वह अपरिष्कृत परिणाम दर्शाता है जिसे आप सामान्यतः OCR सेवा से प्राप्त करेंगे।

## चरण 2: एक पोस्ट‑प्रोसेस OCR फ़ंक्शन परिभाषित करें

समाधान का मूल एक छोटा फ़ंक्शन है जो सबसे आम गलतियों को बदलता है। आप बाद में इसे अतिरिक्त पैटर्न संभालने के लिए विस्तारित कर सकते हैं।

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

**यह क्यों काम करता है:** OCR इंजन अक्सर अंक “0” को बड़े अक्षर “O” और अंक “1” को बड़े अक्षर “I” के रूप में गलत पढ़ते हैं। एक निर्धारित प्रतिस्थापन लागू करके हम इच्छित अक्षरों को पुनः प्राप्त कर लेते हैं, बिना पूर्ण भाषा मॉडल की आवश्यकता के।

## चरण 3: AI हेल्पर के साथ पोस्ट‑प्रोसेस OCR फ़ंक्शन को रजिस्टर करें

अधिकांश प्रोजेक्ट एक हेल्पर ऑब्जेक्ट प्रदान करते हैं जो पाइपलाइन को प्रबंधित करता है। फ़ंक्शन को रजिस्टर करने से बाकी कोड इसे एकीकृत API के माध्यम से कॉल कर सकता है।

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*`custom_settings` आर्ग्यूमेंट वैकल्पिक है; आप भाषा संकेत या अन्य फ़्लैग्स स्टोर कर सकते हैं जो प्रोसेसर को बाद में आवश्यकता हो सकती है।*

## चरण 4: कच्चे परिणाम पर पोस्ट‑प्रोसेस OCR चरण चलाएँ

अब रजिस्टर किए गए प्रोसेसर को कॉल करें। हेल्पर कच्चा टेक्स्ट `ocr_correction_processor` को फॉरवर्ड करता है और साफ़ संस्करण लौटाता है।

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**अपेक्षित आउटपुट**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

ध्यान दें कि हर “1” “I” में बदल गया और “0” “O” में बदल गया, जबकि स्ट्रिंग का बाकी हिस्सा अपरिवर्तित रहा।

## चरण 5: पोस्ट‑प्रोसेस OCR लॉजिक को विस्तारित करें (वैकल्पिक)

वास्तविक दुनिया में OCR त्रुटियों में शामिल हैं:

| गलत पढ़ा गया | प्रतिस्थापन |
|--------------|-------------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (निचला L) → `I` | `text.replace("l", "I")` |

आप अतिरिक्त `replace` कॉल्स को चेन कर सकते हैं या पैटर्न‑आधारित सुधारों के लिए रेगुलर एक्सप्रेशन का उपयोग कर सकते हैं:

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

यदि आपको अधिक कवरेज चाहिए तो `advanced_ocr_correction` को उसी तरह रजिस्टर करें।

## सामान्य प्रश्न और समस्या निवारण

**प्रश्न: यदि OCR आउटपुट में बड़े और छोटे दोनों अक्षरों की त्रुटियाँ हों तो क्या करें?**  
उत्तर: प्रोसेसर को छोटे अक्षर के वैरिएंट संभालने के लिए विस्तारित करें (`text.replace("0", "o")` आदि) या केस‑इन्सेंसिटिव रेगुलर एक्सप्रेशन का उपयोग करें।

**प्रश्न: क्या यह तरीका गैर‑अंग्रेज़ी भाषाओं के साथ काम करता है?**  
उत्तर: उदाहरण में अंग्रेज़ी‑विशिष्ट पैटर्न उपयोग किए गए हैं। अन्य भाषाओं के लिए प्रतिस्थापन मैप को समायोजित करें और प्रोसेसर रजिस्टर करते समय उपयुक्त `lang` सेटिंग पास करें।

**प्रश्न: पोस्ट‑प्रोसेस OCR चरण को स्वचालित रूप से कैसे टेस्ट करें?**  
उत्तर: यूनिट टेस्ट लिखें जो ज्ञात शोरयुक्त स्ट्रिंग्स को `ai.run_postprocessor` में फीड करें और सत्यापित करें कि सुधरा हुआ आउटपुट अपेक्षित परिणाम से मेल खाता है।

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## त्वरित कॉपी‑पेस्ट के लिए पूर्ण स्क्रिप्ट

नीचे पूरा चलाने योग्य उदाहरण दिया गया है। इसे `ocr_postprocess.py` के रूप में सेव करें और `python ocr_postprocess.py` के साथ चलाएँ।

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

स्क्रिप्ट चलाने पर सुधरा हुआ स्ट्रिंग प्रिंट होगा, जो **सही OCR त्रुटियों** वर्कफ़्लो को दर्शाता है।

## निष्कर्ष

अब आपके पास एक तैयार‑उपयोग पैटर्न है जिससे आप अपने पाइपलाइन में पोस्ट‑प्रोसेस OCR चरण जोड़कर OCR त्रुटियों को सुधार सकते हैं। उदाहरण में रजिस्ट्रेशन, निष्पादन, और अतिरिक्त त्रुटि पैटर्न के लिए आसान विस्तार दिखाया गया है। इस स्निपेट को बड़े प्रोजेक्ट्स में एकीकृत करें, प्रतिस्थापन नियमों को अपनी भाषा के अनुसार अनुकूलित करें, और मॉडल को पुनः‑ट्रेन किए बिना साफ़ OCR आउटपुट का आनंद लें।

**अगले कदम**

* `pyspellchecker` के साथ स्पेल‑चेकिंग जैसी अन्य **post process OCR** तकनीकों का अन्वेषण करें।  
* केवल कम‑विश्वास वाले अक्षरों को संपादित करने के लिए सुधार फ़ंक्शन को कॉन्फिडेंस फ़िल्टर के साथ मिलाएँ।  
* डाउनस्ट्रीम NLP कार्यों (जैसे, एंटिटी एक्सट्रैक्शन) पर प्रभाव को मापें ताकि OCR त्रुटियों को सुधारने के लाभ को परिमाणित किया जा सके।

हैप्पी कोडिंग!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण कर सकें।

- [Python में कस्टम पोस्ट‑प्रोसेसर के साथ OCR त्रुटियों को कैसे ठीक करें](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Python में OCR त्रुटियों को ठीक करें – क्लीन OCR टेक्स्ट गाइड](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [Python में OCR पोस्ट‑प्रोसेसिंग के लिए AsposeAI का उपयोग कैसे करें](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}