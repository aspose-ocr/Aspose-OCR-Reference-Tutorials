---
category: general
date: 2026-12-03
description: Μάθετε πώς να παραθέτετε τα τοπικά μοντέλα AI, να ανακτάτε τη διαδρομή
  αποθήκευσης του μοντέλου και να επαληθεύετε ότι η μηχανή AI έχει αρχικοποιηθεί σε
  λίγα απλά βήματα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- list local ai models
- retrieve model storage path
- check AI engine initialization
- ai model cache management
- list cached ai models
language: el
lastmod: 2026-12-03
og_description: Καταγράψτε τα τοπικά μοντέλα AI γρήγορα και με ασφάλεια. Αυτό το σεμινάριο
  σας δείχνει πώς να ανακτήσετε τη διαδρομή αποθήκευσης του μοντέλου, να επαληθεύσετε
  την ετοιμότητα της μηχανής και να διαχειριστείτε μια κενή κρυφή μνήμη.
og_image_alt: Python console output displaying cached AI models and storage path
og_title: Πώς να καταγράψετε τα τοπικά μοντέλα AI – πλήρης οδηγός βήμα‑προς‑βήμα
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  headline: How to list local AI models and manage the model cache
  type: TechArticle
- description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  name: How to list local AI models and manage the model cache
  steps:
  - name: Prerequisites
    text: '* Python 3.8 or newer. * The `ai` package (replace with the actual library
      name you use). * Basic familiarity with running Python scripts.'
  - name: Why this matters
    text: '* **Visibility:** Knowing which models are present helps you avoid loading
      unnecessary files. * **Debugging:** If a model you expect is missing, you can
      spot the issue instantly.'
  - name: Why you need the path
    text: '* **Manual inspection:** Open the folder in a file explorer to verify file
      integrity. * **Custom cleanup:** Scripts can delete old versions or move files
      to a backup location.'
  - name: What happens if the engine isn’t ready?
    text: 'If `is_initialized()` returns `False`, you typically need to call an initialization
      routine (the exact name varies by SDK). Example:'
  - name: Expected output
    text: 'When the script runs on a system with two cached models (`gpt‑mini`, `bert‑base`)
      and a valid storage directory, you’ll see something like:'
  type: HowTo
tags:
- AI
- Python
- Model management
title: Πώς να καταγράψετε τα τοπικά μοντέλα AI και να διαχειριστείτε την κρυφή μνήμη
  μοντέλων
url: /el/python/general/how-to-list-local-ai-models-and-manage-the-model-cache/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εμφανίσετε τη λίστα των τοπικών μοντέλων AI και να διαχειριστείτε την κρυφή μνήμη μοντέλων

Αν χρειάζεστε **λίστα τοπικών μοντέλων AI**, αυτός ο οδηγός σας δείχνει έναν αξιόπιστο τρόπο να ελέγξετε την κρυφή μνήμη, να εντοπίσετε το φάκελο όπου αποθηκεύονται τα μοντέλα και να επιβεβαιώσετε ότι η μηχανή AI είναι έτοιμη να λειτουργήσει. Είτε εντοπίζετε σφάλματα σε περιβάλλον ανάπτυξης είτε χτίζετε ένα εργαλείο που αναφέρει τη διαθεσιμότητα μοντέλων, τα παρακάτω βήματα καλύπτουν όλα όσα χρειάζεστε.

Θα μάθετε πώς να ανακτήσετε τη διαδρομή αποθήκευσης μοντέλων, να ελέγξετε την αρχικοποίηση της μηχανής AI και να αντιμετωπίσετε καταστάσεις όπου δεν υπάρχει κανένα μοντέλο στην κρυφή μνήμη. Το tutorial υποθέτει ότι έχετε εγκατεστημένο το SDK `ai` και μια βασική εγκατάσταση Python.

## Τι καλύπτει αυτό το tutorial

* Πώς να καλέσετε `ai.list_local()` για να λάβετε μια λίστα των μοντέλων στην κρυφή μνήμη.  
* Πώς να χρησιμοποιήσετε `ai.get_local_path()` για να ανακαλύψετε τον φάκελο αποθήκευσης μοντέλων.  
* Πώς να επαληθεύσετε την κατάσταση της μηχανής με `ai.is_initialized()`.  
* Διαχείριση edge‑case για κενή κρυφή μνήμη και μη‑αρχικοποιημένη μηχανή.  
* Πρακτικές συμβουλές για τη διατήρηση μιας καθαρής κρυφής μνήμης μοντέλων AI.

### Προαπαιτούμενα

* Python 3.8 ή νεότερη.  
* Το πακέτο `ai` (αντικαταστήστε με το πραγματικό όνομα της βιβλιοθήκης που χρησιμοποιείτε).  
* Βασική εξοικείωση με την εκτέλεση Python scripts.

> **Pro tip:** Κρατήστε το SDK σας ενημερωμένο (`pip install --upgrade ai`) για να έχετε τις πιο πρόσφατες δυνατότητες διαχείρισης κρυφής μνήμης.

## Βήμα 1: Εισαγωγή του SDK και δημιουργία πελάτη `ai`

Πρώτα, εισάγετε το SDK και δημιουργήστε το αντικείμενο πελάτη που παρέχει τις μεθόδους σχετικές με την κρυφή μνήμη. Το ακριβές όνομα εισαγωγής εξαρτάται από τη βιβλιοθήκη· το παρακάτω παράδειγμα χρησιμοποιεί ένα γενικό module `ai`.

```python
# Step 1: Set up the AI client
from ai_sdk import ai  # Replace `ai_sdk` with the actual package name

# Optional: configure logging for easier debugging
import logging
logging.basicConfig(level=logging.INFO)
```

Το αντικείμενο `ai` τώρα εκθέτει τις συναρτήσεις που χρειαζόμαστε: `list_local()`, `get_local_path()` και `is_initialized()`.

## Βήμα 2: Λίστα όλων των τοπικά αποθηκευμένων μοντέλων AI

Η κλήση `ai.list_local()` επιστρέφει μια λίστα Python που περιέχει τα αναγνωριστικά κάθε μοντέλου που είναι αποθηκευμένο στο δίσκο. Αυτό αποτελεί τον πυρήνα της **list local AI models**.

```python
# Step 2: List all locally cached AI models
models = ai.list_local()
print("Cached models:", models)
```

### Γιατί είναι σημαντικό

* **Ορατότητα:** Η γνώση των μοντέλων που υπάρχουν σας βοηθά να αποφύγετε τη φόρτωση περιττών αρχείων.  
* **Ανίχνευση σφαλμάτων:** Αν λείπει κάποιο μοντέλο που περιμένετε, μπορείτε αμέσως να εντοπίσετε το πρόβλημα.

#### Διαχείριση κενής κρυφής μνήμης

Αν δεν υπάρχουν μοντέλα στην κρυφή μνήμη, το `list_local()` επιστρέφει μια κενή λίστα. Μπορείτε να αντιδράσετε ανάλογα:

```python
if not models:
    print("No AI models are cached locally.")
else:
    print(f"{len(models)} model(s) found in the cache.")
```

## Βήμα 3: Ανάκτηση της διαδρομής φακέλου που χρησιμοποιείται για αποθήκευση μοντέλων

Η θέση αποθήκευσης είναι όπου το SDK γράφει τα αρχεία μοντέλων. Χρησιμοποιήστε `ai.get_local_path()` για να λάβετε τη απόλυτη διαδρομή του καταλόγου.

```python
# Step 3: Get the folder path used for model storage
model_path = ai.get_local_path()
print("Model storage path:", model_path)
```

### Γιατί χρειάζεστε τη διαδρομή

* **Χειροκίνητος έλεγχος:** Ανοίξτε το φάκελο σε εξερευνητή αρχείων για να επαληθεύσετε την ακεραιότητα των αρχείων.  
* **Προσαρμοσμένος καθαρισμός:** Τα scripts μπορούν να διαγράψουν παλιές εκδόσεις ή να μετακινήσουν αρχεία σε εφεδρική τοποθεσία.

#### Επαλήθευση ότι ο φάκελος υπάρχει

Αν και το SDK συνήθως διασφαλίζει ότι ο φάκελος υπάρχει, μπορείτε να το ελέγξετε ξανά:

```python
import os

if os.path.isdir(model_path):
    print("Storage directory is valid.")
else:
    print("Warning: storage directory does not exist.")
```

## Βήμα 4: Επαλήθευση ότι η μηχανή AI και το μοντέλο είναι έτοιμα

Πριν επιχειρήσετε inference, βεβαιωθείτε ότι η μηχανή έχει αρχικοποιηθεί με `ai.is_initialized()`. Αυτό το βήμα καλύπτει την απαίτηση **check AI engine initialization**.

```python
# Step 4: Verify that the AI engine and model are ready
if ai.is_initialized():
    print("AI engine ready")
else:
    print("AI engine not initialized – call ai.initialize() first.")
```

### Τι συμβαίνει αν η μηχανή δεν είναι έτοιμη;

Αν το `is_initialized()` επιστρέψει `False`, συνήθως χρειάζεται να καλέσετε μια διαδικασία αρχικοποίησης (το ακριβές όνομα διαφέρει ανά SDK). Παράδειγμα:

```python
if not ai.is_initialized():
    ai.initialize()  # Adjust parameters as needed
    print("AI engine has been initialized.")
```

## Βήμα 5: Συνδυάστε τα βήματα σε ένα ενιαίο utility script

Παρακάτω υπάρχει ένα πλήρες, εκτελέσιμο script που ενσωματώνει όλα τα προηγούμενα βήματα, προσθέτει διαχείριση σφαλμάτων και εκτυπώνει μια συνοπτική αναφορά.

```python
"""
Complete utility to list local AI models, show the storage path,
and verify engine readiness.
"""

from ai_sdk import ai  # Replace with your actual SDK import
import os
import logging

logging.basicConfig(level=logging.INFO)

def main():
    # Retrieve cached models
    try:
        models = ai.list_local()
    except Exception as e:
        logging.error(f"Failed to list models: {e}")
        return

    # Display models
    if models:
        logging.info(f"Cached models ({len(models)}): {models}")
    else:
        logging.info("No AI models are cached locally.")

    # Show storage path
    try:
        model_path = ai.get_local_path()
        logging.info(f"Model storage path: {model_path}")
    except Exception as e:
        logging.error(f"Could not retrieve storage path: {e}")
        return

    # Verify directory existence
    if os.path.isdir(model_path):
        logging.info("Storage directory is valid.")
    else:
        logging.warning("Storage directory does not exist; creating it now.")
        try:
            os.makedirs(model_path, exist_ok=True)
            logging.info("Directory created.")
        except Exception as e:
            logging.error(f"Failed to create directory: {e}")
            return

    # Check engine initialization
    if ai.is_initialized():
        logging.info("AI engine ready for inference.")
    else:
        logging.info("AI engine not initialized – attempting initialization.")
        try:
            ai.initialize()  # Adjust according to SDK docs
            logging.info("AI engine successfully initialized.")
        except Exception as e:
            logging.error(f"Engine initialization failed: {e}")

if __name__ == "__main__":
    main()
```

### Αναμενόμενη έξοδος

Όταν το script εκτελείται σε σύστημα με δύο αποθηκευμένα μοντέλα (`gpt‑mini`, `bert‑base`) και έγκυρη διαδρομή αποθήκευσης, θα δείτε κάτι όπως:

```
INFO:root:Cached models (2): ['gpt-mini', 'bert-base']
INFO:root:Model storage path: /home/user/.ai/models
INFO:root:Storage directory is valid.
INFO:root:AI engine ready for inference.
```

Αν η κρυφή μνήμη είναι κενή, η πρώτη γραμμή θα είναι `INFO:root:No AI models are cached locally.` Το script εξακολουθεί να αναφέρει τη διαδρομή αποθήκευσης και προσπαθεί την αρχικοποίηση της μηχανής.

## Συχνές ερωτήσεις και edge cases

| Ερώτηση | Απάντηση |
|----------|--------|
| **Τι γίνεται αν το `list_local()` ρίξει εξαίρεση;** | Τυλίξτε την κλήση σε μπλοκ `try/except` (όπως φαίνεται) για να καταγράψετε το σφάλμα και να αποτρέψετε την κατάρρευση του script. |
| **Μπορώ να φιλτράρω τη λίστα κατά τύπο μοντέλου;** | Η ακατέργαστη λίστα περιέχει αναγνωριστικά μοντέλων· μπορείτε να εφαρμόσετε list comprehensions, π.χ. `[m for m in models if m.startswith('gpt')]`. |
| **Πώς καθαρίζω την κρυφή μνήμη;** | Διαγράψτε τα αρχεία μέσα στον φάκελο που επιστρέφει το `get_local_path()`. Βεβαιωθείτε ότι η μηχανή δεν χρησιμοποιεί κανένα από αυτά τα μοντέλα τη δεδομένη στιγμή. |
| **Είναι η διαδρομή αποθήκευσης εξαρτημένη από την πλατφόρμα;** | Ναι. Στα Windows συνήθως λύνει σε `%APPDATA%\ai\models`, ενώ σε Linux/macOS προεπιλέγεται `$HOME/.ai/models`. Το SDK αφαιρεί αυτή τη διαφορά για εσάς. |
| **Τι κάνω αν η μηχανή ποτέ δεν αρχικοποιείται;** | Επαληθεύστε ότι οι απαιτούμενες εγγενείς βιβλιοθήκες είναι εγκατεστημένες και ότι το υλικό σας πληροί τις προϋποθέσεις του SDK (π.χ. CUDA για επιτάχυνση GPU). |

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **list local AI models**, να ανακτήσετε τη **model storage path** και να κάνετε **check AI engine initialization** πριν τρέξετε inference. Με τη διαχείριση κενών κρυφών μνημών, την επαλήθευση καταλόγων και την αρχικοποίηση της μηχανής όταν χρειάζεται, διατηρείτε τη ροή εργασίας AI σας ανθεκτική και έτοιμη για παραγωγική χρήση.

Επόμενα βήματα μπορεί να περιλαμβάνουν:

* Αυτοματοποίηση καθαρισμού κρυφής μνήμης βάσει ηλικίας μοντέλου (**ai model cache management**).  
* Επέκταση του script για λήψη ελλιπών μοντέλων κατ' απαίτηση.  
* Ενσωμάτωση του utility σε μεγαλύτερο dashboard παρακολούθησης που αναφέρει την υγεία των μοντέλων σε πολλούς servers.

Αισθανθείτε ελεύθεροι να προσαρμόσετε το script στο περιβάλλον σας, να πειραματιστείτε με πρόσθετες δυνατότητες του SDK και να μοιραστείτε τις βελτιώσεις σας με την κοινότητα!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συνδεδεμένα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να εμφανίσετε πληροφορίες – Λίστα τοπικών μοντέλων, Όνομα, Μέγεθος, Τελευταία χρήση](/ocr/english/python/general/how-to-display-info-list-local-models-name-size-last-used/)
- [Λίστα αποθηκευμένων μοντέλων – πώς να δείτε το φάκελο κρυφής μνήμης και να εμφανίσετε τη διαδρομή](/ocr/english/python/general/list-cached-models-how-to-view-cache-folder-and-show-cache-d/)
- [πώς να διαγράψετε αρχεία σε Python – tutorial καθαρισμού κρυφής μνήμης μοντέλων](/ocr/english/python/general/how-to-delete-files-in-python-clear-model-cache-tutorial/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}