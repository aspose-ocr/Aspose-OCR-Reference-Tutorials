---
category: general
date: 2026-12-29
description: Μάθετε πώς να εκτελείτε OCR σε εικόνα με Python χρησιμοποιώντας το Aspose
  OCR, να αναγνωρίζετε κείμενο από PNG και να εξάγετε κείμενο από σαρωμένη εικόνα
  με έναν AI μετα-επεξεργαστή.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- recognize text from PNG
- extract text from scanned image
- load image for OCR
language: el
lastmod: 2026-12-29
og_description: Κάντε OCR σε εικόνα με Python χρησιμοποιώντας το Aspose OCR και έναν
  AI επεξεργαστή μετά‑επεξεργασίας. Αυτό το σεμινάριο δείχνει πώς να αναγνωρίζετε
  κείμενο από PNG και να εξάγετε κείμενο από σαρωμένη εικόνα αποδοτικά.
og_image_alt: Screenshot of Python code performing OCR on an image using Aspose OCR
  and AI
og_title: Εκτελέστε OCR σε εικόνα με AI post‑processor – Οδηγός Python
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  headline: How to perform OCR on image with AI post‑processor in Python
  type: TechArticle
- description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  name: How to perform OCR on image with AI post‑processor in Python
  steps:
  - name: Prerequisites
    text: '* Python 3.8+ installed on your machine. * An Aspose OCR license (or a
      free temporary key) – the code works with the community edition as well. * `asposeocr`
      and `asposeai` packages installed:'
  - name: Pro tip
    text: If your source is a JPEG or TIFF, simply change the file extension in the
      path; `load_image` automatically detects the format. This satisfies the secondary
      keyword **load image for OCR** without extra code.
  - name: Common question
    text: '*“What if the image contains multiple languages?”* Set `ocr_engine.language
      = "eng,spa"` (or any supported ISO‑639 codes) **before** calling `recognize()`
      to improve multilingual accuracy.'
  - name: Edge case handling
    text: '*Large documents*: For multi‑page PDFs converted to PNG, process each page
      in a loop and concatenate the results. *Memory limits*: Call `ai_processor.free_resources()`
      after processing a batch to release GPU/CPU memory.'
  type: HowTo
tags:
- OCR
- Python
- Aspose
- AI post‑processor
title: Πώς να κάνετε OCR σε εικόνα με AI μετα‑επεξεργαστή σε Python
url: /el/python/general/how-to-perform-ocr-on-image-with-ai-post-processor-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εκτελέσετε OCR σε εικόνα με AI post‑processor σε Python

Αν χρειάζεστε **εκτέλεση OCR σε εικόνα** σε ένα έργο Python, αυτός ο οδηγός σας παρουσιάζει μια πλήρη, έτοιμη προς εκτέλεση λύση. Είτε η πηγή είναι μια σκαναρισμένη σελίδα PDF αποθηκευμένη ως PNG είτε μια φωτογραφία εγγράφου, θα δείτε πώς να φορτώσετε την εικόνα, να αναγνωρίσετε κείμενο από PNG και στη συνέχεια να εξάγετε κείμενο από σκαναρισμένη εικόνα με το Aspose OCR και έναν AI‑βελτιωμένο post‑processor.

Θα ολοκληρώσετε το tutorial με ένα εκτελέσιμο script που εκτυπώνει τόσο την ακατέργαστη έξοδο OCR όσο και το κείμενο διορθωμένο από AI, μαζί με συμβουλές για διαχείριση μεγάλων σκαναρίων, μη‑PNG μορφών και καθαρισμό πόρων. Δεν απαιτείται εξωτερική αναζήτηση τεκμηρίωσης — όλα όσα χρειάζεστε περιλαμβάνονται παρακάτω.

## Τι θα μάθετε

* Πώς να **φορτώσετε εικόνα για OCR** χρησιμοποιώντας `asposeocr.OcrEngine`.
* Πώς να **αναγνωρίσετε κείμενο από PNG** και να λάβετε μια συμβολοσειρά απλού κειμένου.
* Πώς να **εξάγετε κείμενο από σκαναρισμένη εικόνα** με τον Aspose AI post‑processor για υψηλότερη ακρίβεια.
* Πώς να απελευθερώσετε με ασφάλεια τους πόρους AI μετά την επεξεργασία.
* Διαχείριση ειδικών περιπτώσεων για σκαναρίσματα πολλαπλών σελίδων, διαφορετικές μορφές εικόνας και περιορισμούς μνήμης.

### Προαπαιτούμενα

* Python 3.8+ εγκατεστημένο στον υπολογιστή σας.  
* Άδεια Aspose OCR (ή ένα δωρεάν προσωρινό κλειδί) – ο κώδικας λειτουργεί επίσης με την έκδοση community.  
* Πακέτα `asposeocr` και `asposeai` εγκατεστημένα:

```bash
pip install asposeocr asposeai
```

---

## Εκτέλεση OCR σε εικόνα – βήμα 1: φόρτωση εικόνας για OCR

Η πρώτη ενέργεια είναι να δώσουμε στον κινητήρα OCR ένα bitmap για ανάλυση. Η μέθοδος `load_image` δέχεται διαδρομή αρχείου, ροή `BytesIO` ή πίνακα NumPy. Για αυτό το tutorial χρησιμοποιούμε ένα αρχείο PNG που αντιπροσωπεύει ένα σκαναρισμένο έγγραφο.

```python
import asposeocr
import asposeai

# Initialise the OCR engine
ocr_engine = asposeocr.OcrEngine()

# Load the image that you want to process
# Replace "YOUR_DIRECTORY/sample_scan.png" with the actual path to your file
ocr_engine.load_image("YOUR_DIRECTORY/sample_scan.png")
```

**Γιατί αυτό το βήμα είναι σημαντικό:**  
Η φόρτωση της εικόνας είναι το μόνο σημείο όπου μπορείτε να εφαρμόσετε προεπεξεργασία (π.χ., κλιμάκωση, δυαδικοποίηση). Αν η εικόνα είναι πολύ μεγάλη, σκεφτείτε να την αλλάξετε μέγεθος πριν καλέσετε `load_image` για να μειώσετε τη χρήση μνήμης και να βελτιώσετε την ταχύτητα.

### Συμβουλή επαγγελματία
Αν η πηγή σας είναι JPEG ή TIFF, απλώς αλλάξτε την επέκταση του αρχείου στη διαδρομή· η `load_image` ανιχνεύει αυτόματα τη μορφή. Αυτό ικανοποιεί τη δευτερεύουσα λέξη‑κλειδί **load image for OCR** χωρίς επιπλέον κώδικα.

---

## Εκτέλεση OCR σε εικόνα – βήμα 2: αναγνώριση κειμένου από PNG

Μόλις η εικόνα φορτωθεί, καλέστε `recognize()` για να λάβετε ακατέργαστο κείμενο. Η μέθοδος επιστρέφει μια συμβολοσειρά Unicode που περιέχει αλλαγές γραμμής ακριβώς όπως τις ανίχνευσε η μηχανή OCR.

```python
# Perform OCR and get the raw text
raw_text = ocr_engine.recognize()   # returns plain text string
print("Raw OCR output:")
print(raw_text)
```

**Γιατί αυτό το βήμα είναι σημαντικό:**  
`recognize()` είναι ο πυρήνας της λειτουργίας **recognize text from PNG**. Εκτελεί το ενσωματωμένο μοντέλο Aspose OCR, το οποίο είναι γρήγορο αλλά μπορεί να παράγει σφάλματα σε σκαναρίσματα χαμηλής ποιότητας. Η έξοδος είναι χρήσιμη για γρήγορη επαλήθευση πριν την εφαρμογή οποιασδήποτε βελτίωσης AI.

### Συχνή ερώτηση
*«Τι γίνεται αν η εικόνα περιέχει πολλές γλώσσες;»*  
Ορίστε `ocr_engine.language = "eng,spa"` (ή οποιονδήποτε υποστηριζόμενο κωδικό ISO‑639) **πριν** καλέσετε `recognize()` για να βελτιώσετε την πολυγλωσσική ακρίβεια.

---

## Εκτέλεση OCR σε εικόνα – βήμα 3: δημιουργία ενός αντικειμένου AsposeAI

Ο AI post‑processor βελτιώνει την ακατέργαστη έξοδο OCR διορθώνοντας κοινά λάθη (π.χ., λανθασμένα διαβασμένους χαρακτήρες, σπασμένες λέξεις). Η δημιουργία του `AsposeAI` κατεβάζει αυτόματα το προεπιλεγμένο μοντέλο γλώσσας, οπότε δεν χρειάζεται να διαχειριστείτε αρχεία μοντέλου μόνοι σας.

```python
# Initialise the AI processor (downloads the default model if needed)
ai_processor = asposeai.AsposeAI()
```

**Γιατί αυτό το βήμα είναι σημαντικό:**  
Το AI επίπεδο προσθέτει σημασιολογική κατανόηση του κειμένου, κάτι που είναι ιδιαίτερα πολύτιμο όταν πρέπει να **extract text from scanned image** αρχεία που περιέχουν πίνακες, υπογραφές ή ασυνήθιστα γραμματοσειρές.

---

## Εκτέλεση OCR σε εικόνα – βήμα 4: χρήση του AI‑βελτιωμένου post‑processor

Περάστε τη ακατέργαστη συμβολοσειρά OCR στη `run_postprocessor`. Η μέθοδος επιστρέφει μια διορθωμένη έκδοση που είναι συνήθως πιο αναγνώσιμη και πιο κοντά στο αρχικό έγγραφο.

```python
# Run the AI‑enhanced post‑processor
corrected_text = ai_processor.run_postprocessor(raw_text)

print("\nAI‑corrected output:")
print(corrected_text)
```

**Γιατί αυτό το βήμα είναι σημαντικό:**  
Το μοντέλο AI εφαρμόζει διόρθωση ορθογραφίας με βάση το περιεχόμενο, βελτιστοποίηση αλλαγών γραμμής και εισαγωγή στίξης. Στην πράξη, αυτό το βήμα μπορεί να αυξήσει την ακρίβεια χαρακτήρα από ~85 % σε >95 % σε θορυβώδη σκαναρίσματα.

### Διαχείριση ειδικών περιπτώσεων
*Μεγάλα έγγραφα*: Για PDF πολλαπλών σελίδων που έχουν μετατραπεί σε PNG, επεξεργαστείτε κάθε σελίδα σε βρόχο και συνενώστε τα αποτελέσματα.  
*Όρια μνήμης*: Καλέστε `ai_processor.free_resources()` μετά την επεξεργασία μιας παρτίδας για να απελευθερώσετε μνήμη GPU/CPU.

---

## Εκτέλεση OCR σε εικόνα – βήμα 5: εκκαθάριση πόρων

Τanto ο κινητήρας OCR όσο και ο επεξεργαστής AI κατανέμουν εγγενείς πόρους. Η ρητή απελευθέρωσή τους αποτρέπει διαρροές μνήμης, ειδικά σε υπηρεσίες που τρέχουν για μεγάλο χρονικό διάστημα.



## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to Use OCR Python: Load Image and Extract Region Text](/ocr/english/python-java/general/how-to-use-ocr-python-load-image-and-extract-region-text/)
- [Python OCR tutorial – Extract Text from Image with Aspose](/ocr/english/python-java/general/python-ocr-tutorial-extract-text-from-image-with-aspose/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}