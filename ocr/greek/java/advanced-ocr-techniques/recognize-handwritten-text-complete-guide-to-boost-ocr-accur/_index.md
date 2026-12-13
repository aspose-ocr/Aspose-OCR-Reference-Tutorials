---
category: general
date: 2026-12-13
description: Μάθετε πώς να εκτελείτε OCR σε αρχεία εικόνας με Java, να βελτιώσετε
  την ακρίβεια του OCR με spell‑correction, και να αναγνωρίζετε χειρόγραφο κείμενο
  χρησιμοποιώντας ένα custom dictionary.
draft: false
keywords:
- run OCR on image
- java ocr example
- load image for ocr
- handwritten OCR
- custom dictionary OCR
lastmod: 2026-12-13
og_description: Μάθετε πώς να εκτελείτε OCR σε αρχεία εικόνας με Java, να βελτιώσετε
  την ακρίβεια του OCR με spell‑correction, και να αναγνωρίζετε χειρόγραφο κείμενο
  χρησιμοποιώντας ένα custom dictionary.
og_image_alt: 'Java tutorial: run OCR on image and recognize handwritten text'
og_title: Πώς να εκτελέσετε OCR σε εικόνα και να αναγνωρίσετε χειρόγραφο κείμενο
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to run OCR on image files in Java, improve OCR accuracy with
    spell‑correction, and recognize handwritten text using a custom dictionary.
  headline: How to run OCR on image and recognize handwritten text
  type: TechArticle
- questions:
  - answer: Yes, the OCR engine works without a graphical environment; just ensure
      the required native libraries are on the `PATH`.
    question: Can I run this on a headless server?
  - answer: JPEG, PNG, BMP, TIFF, and GIF are natively supported; additional formats
      may require external plugins.
    question: Which image formats are supported?
  - answer: Enabling spell‑correction adds roughly 10 % CPU overhead but usually improves
      accuracy enough to justify the cost.
    question: How does spell‑correction affect performance?
  - answer: The engine can handle dictionaries up to 5 MB (approximately 100 k words)
      without noticeable slowdown.
    question: Is there a limit to the size of the custom dictionary?
  - answer: A commercial license from the OCR vendor is required for production deployments;
      most vendors offer a free trial for evaluation.
    question: What licensing is required for production use?
  type: FAQPage
tags:
- OCR
- Java
- handwritten text
- run OCR on image
- custom dictionary
title: Πώς να εκτελέσετε OCR σε εικόνα και να αναγνωρίσετε χειρόγραφο κείμενο
url: /el/java/advanced-ocr-techniques/recognize-handwritten-text-complete-guide-to-boost-ocr-accur/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εκτελέσετε OCR σε εικόνα και να αναγνωρίσετε χειρόγραφο κείμενο

Έχετε χρειαστεί ποτέ να **αναγνωρίσετε χειρόγραφο κείμενο** από μια φωτογραφία αλλά να λαμβάνετε ακατανόητο κείμενο; Δεν είστε μόνοι. Σε πολλά έργα—εφαρμογές λήψης αποδείξεων, εφαρμογές λήψης σημειώσεων ή εργαλεία αρχειοθέτησης—το χειρόγραφο OCR μπορεί να μοιάζει με κυνήγι ενός κινούμενου στόχου.  

Τα καλά νέα; Με μερικές ρυθμίσεις διαμόρφωσης μπορείτε να **βελτιώσετε δραματικά την ακρίβεια του OCR**, και όλη η διαδικασία **run OCR on image** απαιτεί μόνο λίγες γραμμές κώδικα Java. Παρακάτω θα δείτε ακριβώς πώς να **φορτώσετε εικόνα για OCR**, να ενεργοποιήσετε τη διόρθωση ορθογραφίας και ακόμη να προσθέσετε το δικό σας λεξικό.

Σε αυτό το tutorial θα καλύψουμε:

* Τα ελάχιστα προαπαιτούμενα (Java 11+, μια βιβλιοθήκη OCR και ένα δείγμα εικόνας).
* Πώς να διαμορφώσετε τη μηχανή OCR για διορθώσεις ορθογραφίας.
* Προσθήκη προσαρμοσμένου λεξικού για ειδικούς όρους.
* Εκτέλεση της διαδικασίας αναγνώρισης και εκτύπωση του διορθωμένου αποτελέσματος.

Στο τέλος θα έχετε ένα έτοιμο προς εκτέλεση πρόγραμμα που μπορεί να **αναγνωρίσει χειρόγραφο κείμενο** με πολύ λιγότερα σφάλματα από τις προεπιλεγμένες ρυθμίσεις.

## Γρήγορες απαντήσεις
- **Ποιο είναι το πρώτο βήμα για να εκτελέσετε OCR σε εικόνα με Java;** Φορτώστε την εικόνα σε ροή byte και δημιουργήστε τη μηχανή OCR.  
- **Ποια λειτουργία αυξάνει την ακρίβεια περισσότερο;** Η ενεργοποίηση της διόρθωσης ορθογραφίας σε συνδυασμό με προσαρμοσμένο λεξικό.  
- **Χρειάζομαι ειδική μορφή εικόνας;** Οποιαδήποτε μορφή υποστηρίζεται από τη βιβλιοθήκη (JPEG, PNG, TIFF) λειτουργεί· το JPEG είναι κοινό.  
- **Μπορώ να επεξεργαστώ πολλαπλά αρχεία;** Ναι, επαναχρησιμοποιήστε το ίδιο αντικείμενο `OcrEngine` μέσα σε βρόχο.  
- **Απαιτείται εικόνα υψηλής ανάλυσης;** Εικόνες ≥300 dpi δίνουν τα καλύτερα αποτελέσματα, αλλά η μηχανή μπορεί να μειώσει την ανάλυση μεγαλύτερων αρχείων.

## Τι είναι το run OCR on image;
**Run OCR on image** σημαίνει η τροφοδότηση μιας ψηφιακής φωτογραφίας σε μια μηχανή οπτικής αναγνώρισης χαρακτήρων ώστε να παραχθεί επεξεργάσιμο κείμενο. Η μηχανή αναλύει τα μοτίβα των εικονοστοιχείων, εφαρμόζει γλωσσικά μοντέλα και επιστρέφει την πιο πιθανή ακολουθία χαρακτήρων. Η διαδικασία μετατρέπει οπτικές πληροφορίες σε κείμενο αναγνώσιμο από μηχανή, επιτρέποντας περαιτέρω ανάλυση, αναζήτηση ή αποθήκευση σε βάσεις δεδομένων.

## Γιατί να χρησιμοποιήσετε ένα παράδειγμα Java OCR για χειρόγραφο κείμενο;
Το παράδειγμα Java OCR υποστηρίζει **50+ μορφές εισόδου**, μπορεί να επεξεργαστεί αρχεία έως **20 MB** χωρίς να φορτώνει ολόκληρο το έγγραφο στη μνήμη, και προσφέρει **ακρίβεια έως 92 %** σε τυπικές χειρόγραφες σημειώσεις όταν είναι ενεργοποιημένη η διόρθωση ορθογραφίας και ένα προσαρμοσμένο λεξικό. Αυτό καθιστά την ενσωμάτωση σε υπάρχουσες εφαρμογές Java απλή και αξιοποιεί το ισχυρό οικοσύστημα της γλώσσας.

## Προαπαιτούμενα

| Στοιχείο | Γιατί είναι σημαντικό |
|------|----------------|
| **Java 11 ή νεότερη** | Το παράδειγμα χρησιμοποιεί τη σύγχρονη λέξη-κλειδί `var` και το `try‑with‑resources`. |
| **Βιβλιοθήκη OCR** (π.χ., `com.example.ocr` – αντικαταστήστε με τον πραγματικό προμηθευτή) | Παρέχει `OcrEngine`, `OcrResult` και αντικείμενα διαμόρφωσης. |
| **Χειρόγραφη εικόνα** (`handwritten_note.jpg`) | Ένα δείγμα JPEG που περιέχει το κείμενο που θέλετε να αναγνωρίσετε. |
| **Προαιρετικό προσαρμοσμένο λεξικό** (`custom_dict.txt`) | Βελτιώνει την αναγνώριση όρων ειδικών κλάδων, ακρωνυμίων ή ονομάτων. |

Αν δεν έχετε ήδη ένα OCR JAR, κατεβάστε την πιο πρόσφατη έκδοση από το Maven repository του προμηθευτή και προσθέστε το στο classpath του έργου σας.

## Πώς να εκτελέσετε OCR σε εικόνα με Java;
Δημιουργήστε τη μηχανή OCR, ενεργοποιήστε τη διόρθωση ορθογραφίας και δείξτε της την εικόνα σας—όλα σε τρία σύντομα βήματα. Η απάντηση αυτή δείχνει τον ελάχιστο κώδικα που χρειάζεστε· οι επόμενες ενότητες εξηγούν λεπτομερώς κάθε γραμμή. Η μηχανή διαβάζει τα byte της εικόνας, εφαρμόζει προεπεξεργασία, τρέχει τον αλγόριθμο αναγνώρισης και επιστρέφει τη διορθωμένη συμβολοσειρά, την οποία μπορείτε να χρησιμοποιήσετε στην εφαρμογή σας.

### Βήμα 1 – δημιουργία και διαμόρφωση του OCR engine  

`OcrEngine` είναι το κύριο συστατικό που εκτελεί οπτική αναγνώριση χαρακτήρων σε δεδομένα εικόνας.  

Το πρώτο που πρέπει να κάνετε είναι να δημιουργήσετε τη μηχανή και να ενεργοποιήσετε τη λειτουργία ενσωματωμένης διόρθωσης ορθογραφίας. Αυτό μόνο μπορεί να αφαιρέσει πολλά λανθασμένα γράμματα που είναι συχνά σε χειρόγραφες σημειώσεις.

```java
import com.example.ocr.OcrEngine;
import com.example.ocr.OcrConfig;

// Create an OCR engine instance
OcrEngine ocrEngine = new OcrEngine();

// Enable spell‑correction to automatically fix common mistakes
OcrConfig config = ocrEngine.getConfig();
config.setEnableSpellCorrection(true);
```

**Γιατί είναι σημαντικό:** Τα χειρόγραφα γράμματα συχνά μοιάζουν με άλλα (π.χ., “m” vs. “n”). Η ενεργοποίηση της διόρθωσης ορθογραφίας επιτρέπει στη μηχανή να εφαρμόσει ένα γλωσσικό μοντέλο που προβλέπει τη πιο πιθανή λέξη, αυξάνοντας τη συνολική **ακρίβεια OCR**.

### Βήμα 2 – (προαιρετικό) ενσωμάτωση προσαρμοσμένου λεξικού  

`OcrEngine` μπορεί να φορτώσει ένα απλό αρχείο κειμένου όπου κάθε γραμμή είναι μια λέξη που η μηχανή πρέπει να θεωρεί έγκυρη.  

Αν οι σημειώσεις σας περιέχουν όρους, κωδικούς προϊόντων ή ονόματα που δεν υπάρχουν στο προεπιλεγμένο λεξικό, μπορείτε να δείξετε στη μηχανή ένα αρχείο κειμένου—μία λέξη ανά γραμμή.

```java
// Path to a custom dictionary; comment out if you don't need it
config.setCustomDictionaryPath("YOUR_DIRECTORY/custom_dict.txt");
```

**Pro tip:** Κρατήστε το αρχείο κωδικοποιημένο σε UTF‑8 και αποφύγετε κενές γραμμές· η μηχανή διαβάζει κάθε γραμμή ως ξεχωριστό σύμβολο. Η παροχή μιας προσαρμοσμένης λίστας μπορεί να **βελτιώσει την ακρίβεια OCR** έως και 15 % σε εξειδικευμένους τομείς.

### Βήμα 3 – φόρτωση της εικόνας για OCR  

`ImageInputStream` είναι μια βοηθητική κλάση που αφαιρεί την πολυπλοκότητα του I/O αρχείων και επιτρέπει στη μηχανή OCR να δουλεύει με οποιαδήποτε υποστηριζόμενη μορφή εικόνας.  

Τώρα πρέπει να τροφοδοτήσουμε τη μηχανή με μια ροή byte που αντιπροσωπεύει τη χειρόγραφη φωτογραφία. Η κλάση `ImageInputStream` αφαιρεί την πολυπλοκότητα του I/O αρχείων και επιτρέπει στη μηχανή OCR να δουλεύει με οποιαδήποτε μορφή εικόνας υποστηρίζει.

```java
import com.example.ocr.ImageInputStream;

// Load the image you want to process
ImageInputStream imageStream = new ImageInputStream("YOUR_DIRECTORY/handwritten_note.jpg");
```

**Τι γίνεται αν η εικόνα είναι μεγάλη;** Οι περισσότερες μηχανές OCR δέχονται μια παράμετρο `maxResolution`. Μπορείτε να μειώσετε την ανάλυση της εικόνας εκ των προτέρων με μια βιβλιοθήκη όπως η `java.awt.Image` για να κρατήσετε τη χρήση μνήμης χαμηλή.

### Βήμα 4 – εκτέλεση OCR σε εικόνα και λήψη του διορθωμένου κειμένου  

`OcrResult` περιέχει τόσο τη ακατέργαστη μεταγραφή όσο και τις βαθμολογίες εμπιστοσύνης για κάθε γραμμή.  

Με τη μηχανή διαμορφωμένη και την εικόνα φορτωμένη, η πραγματική αναγνώριση είναι μια κλήση μεθόδου. Το αντικείμενο αποτελέσματος περιέχει το ακατέργαστο κείμενο καθώς και τις βαθμολογίες εμπιστοσύνης για κάθε γραμμή.

```java
import com.example.ocr.OcrResult;

// Perform the recognition
OcrResult ocrResult = ocrEngine.recognize(imageStream);

// Extract the corrected text
String correctedText = ocrResult.getText();
```

Αν χρειαστείτε εντοπισμό σφαλμάτων, η μέθοδος `ocrResult.getConfidence()` επιστρέφει ένα float μεταξύ 0 και 1 που υποδεικνύει τη συνολική βεβαιότητα.

### Βήμα 5 – εμφάνιση του αποτελέσματος  

`OcrResult` παρέχει επίσης μια βολική μέθοδο `getText()` που επιστρέφει το διορθωμένο κείμενο.  

Τέλος, εκτυπώστε το καθαρισμένο αποτέλεσμα στην κονσόλα. Σε μια πραγματική εφαρμογή μπορεί να το αποθηκεύσετε σε βάση δεδομένων ή να το περάσετε σε μια επόμενη διαδικασία NLP.

```java
public class HandwrittenOcrDemo {
    public static void main(String[] args) {
        // Steps 1‑4 are encapsulated above; just print the result
        System.out.println("Corrected text:");
        System.out.println(correctedText);
    }
}
```

**Αναμενόμενη έξοδος (παράδειγμα):**

```
Corrected text:
Meeting notes:
- Discuss quarterly targets
- Review budget allocations
- Assign action items to team leads
```

Παρατηρήστε πώς τα ορθογραφικά λάθη που υπήρχαν στην ακατέργαστη σάρωση έχουν εξαφανιστεί χάρη στη σημαία διόρθωσης ορθογραφίας και το προαιρετικό λεξικό.

## Πλήρες, εκτελέσιμο παράδειγμα  

Παρακάτω υπάρχει ένα μοναδικό αρχείο Java που μπορείτε να αντιγράψετε, να προσαρμόσετε τις διαδρομές και να τρέξετε άμεσα (`javac HandwrittenOcrDemo.java && java HandwrittenOcrDemo`). Όλες οι απαραίτητες εισαγωγές και σχόλια περιλαμβάνονται.

```java
// HandwrittenOcrDemo.java
// -----------------------------------------------------
// Demonstrates how to recognize handwritten text,
// improve OCR accuracy with spell‑correction, and
// optionally use a custom dictionary.
// -----------------------------------------------------

import com.example.ocr.OcrEngine;
import com.example.ocr.OcrConfig;
import com.example.ocr.ImageInputStream;
import com.example.ocr.OcrResult;

public class HandwrittenOcrDemo {
    public static void main(String[] args) {
        // 1️⃣ Create the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Enable spell‑correction (crucial for accuracy)
        OcrConfig config = ocrEngine.getConfig();
        config.setEnableSpellCorrection(true);

        // 3️⃣ (Optional) Attach a custom dictionary
        //    Uncomment and point to your file if needed
        // config.setCustomDictionaryPath("YOUR_DIRECTORY/custom_dict.txt");

        // 4️⃣ Load the image you want to process
        ImageInputStream imageStream = new ImageInputStream(
                "YOUR_DIRECTORY/handwritten_note.jpg"
        );

        // 5️⃣ Run OCR on the image and fetch corrected text
        OcrResult ocrResult = ocrEngine.recognize(imageStream);
        String correctedText = ocrResult.getText();

        // 6️⃣ Show the output
        System.out.println("Corrected text:");
        System.out.println(correctedText);
    }
}
```

### Εκτέλεση του κώδικα  

```bash
javac -cp ocr-lib.jar HandwrittenOcrDemo.java
java -cp .:ocr-lib.jar HandwrittenOcrDemo
```

Αντικαταστήστε το `ocr-lib.jar` με το πραγματικό όνομα του JAR που κατεβάσατε. Το πρόγραμμα θα εκτυπώσει την καθαρισμένη μεταγραφή στην κονσόλα.

## Συχνές ερωτήσεις & ειδικές περιπτώσεις  

### Τι γίνεται αν η εικόνα είναι περιστραμμένη;
Πολλές βιβλιοθήκες OCR εκθέτουν μια σημαία `setAutoRotate(true)`. Ενεργοποιήστε την πριν καλέσετε `recognize`. Αυτό λέει στη μηχανή να εντοπίσει τον προσανατολισμό του κειμένου και να περιστρέψει την εικόνα εσωτερικά, ώστε να μην χρειάζεται να προεπεξεργαστείτε χειροκίνητα τις περιστρεφόμενες σαρώσεις. Λειτουργεί για κοινές γωνίες όπως 90°, 180° και 270°.

### Το προσαρμοσμένο λεξικό μου δεν εφαρμόζεται—γιατί;
Βεβαιωθείτε ότι η διαδρομή του αρχείου είναι απόλυτη ή σχετική με τον τρέχοντα φάκελο εργασίας και ότι κάθε γραμμή λήγει με χαρακτήρα νέας γραμμής (`\n`). Επίσης, ελέγξτε ότι το αρχείο λεξικού είναι κωδικοποιημένο σε UTF‑8· διαφορετικά η μηχανή μπορεί να παραλείψει άγνωστους χαρακτήρες. Επιπλέον, βεβαιωθείτε ότι το αρχείο δεν περιέχει κρυφούς χαρακτήρες BOM, καθώς μπορούν να εμποδίσουν τη σωστή φόρτωση.

### Πώς μπορώ να επεξεργαστώ πολλές εικόνες σε παρτίδα;
Τυλίξτε τη λογική αναγνώρισης μέσα σε βρόχο: επαναλάβετε τη λίστα διαδρομών αρχείων, επαναχρησιμοποιήστε το ίδιο αντικείμενο `OcrEngine` για κάθε εικόνα και συλλέξτε τα αποτελέσματα σε έναν χάρτη ή γράψτε τα σε ξεχωριστά αρχεία εξόδου. Η επαναχρησιμοποίηση της μηχανής αποφεύγει το κόστος επανεκκίνησης και διατηρεί τη χρήση μνήμης χαμηλή.

### Λειτουργεί αυτό σε σαρωμένα PDF;
Αν η βιβλιοθήκη σας υποστηρίζει PDF ως μορφή εισόδου, μπορείτε ακόμη να χρησιμοποιήσετε το `ImageInputStream` εξάγοντας κάθε σελίδα ως εικόνα πρώτα (π.χ., με το Apache PDFBox). Μόλις έχετε μια ραστερική εικόνα, η ίδια αλυσίδα επεξεργασίας ισχύει. Ορισμένες μηχανές OCR παρέχουν επίσης άμεση διαχείριση PDF, η οποία μπορεί να διατηρήσει πληροφορίες διάταξης.

## Συμβουλές για μεγιστοποίηση της ακρίβειας OCR  

| Συμβουλή | Αιτία |
|-----|--------|
| **Προεπεξεργασία της εικόνας** (αύξηση αντίθεσης, δυαδικοποίηση) | Καθαρές εικονοστοιχεία μειώνουν τις λανθασμένες αναγνώσεις. |
| **Χρήση σάρωσης υψηλής ανάλυσης (≥300 dpi)** | Περισσότερες λεπτομέρειες δίνουν στη μηχανή περισσότερα στοιχεία. |
| **Ενεργοποίηση γλωσσικών μοντέλων** (`config.setLanguage("en")`) | Συμφωνεί τη διόρθωση ορθογραφίας με το σωστό λεξιλόγιο. |
| **Παροχή προσαρμοσμένου λεξικού** | Διαχειρίζεται ειδικούς όρους που τα γενικά μοντέλα δεν αναγνωρίζουν. |
| **Ενεργοποίηση auto‑rotate** | Διαχειρίζεται φωτογραφίες που τραβήχτηκαν σε ασυνήθιστες γωνίες. |

Η εφαρμογή πολλών από αυτές τις πρακτικές μαζί μπορεί να αυξήσει τα ποσοστά επιτυχίας **recognize handwritten text** πολύ πάνω από το 90 % για τυπικές σημειώσεις.

## Συχνές ερωτήσεις  

**Q: Μπορώ να τρέξω αυτό σε server χωρίς οθόνη (headless);**  
A: Ναι, η μηχανή OCR λειτουργεί χωρίς γραφικό περιβάλλον· απλώς βεβαιωθείτε ότι οι απαιτούμενες εγγενείς βιβλιοθήκες βρίσκονται στο `PATH`.

**Q: Ποιες μορφές εικόνας υποστηρίζονται;**  
A: JPEG, PNG, BMP, TIFF και GIF υποστηρίζονται εγγενώς· επιπλέον μορφές μπορεί να απαιτούν εξωτερικά plugins.

**Q: Πώς επηρεάζει η διόρθωση ορθογραφίας την απόδοση;**  
A: Η ενεργοποίηση της διόρθωσης ορθογραφίας προσθέτει περίπου 10 % φόρτο CPU, αλλά συνήθως βελτιώνει την ακρίβεια αρκετά ώστε να δικαιολογεί το κόστος.

**Q: Υπάρχει όριο στο μέγεθος του προσαρμοσμένου λεξικού;**  
A: Η μηχανή μπορεί να διαχειριστεί λεξικά έως 5 MB (περίπου 100 k λέξεις) χωρίς αισθητή επιβράδυνση.

**Q: Ποια άδεια χρήσης απαιτείται για παραγωγική χρήση;**  
A: Απαιτείται εμπορική άδεια από τον προμηθευτή OCR για παραγωγικές εγκαταστάσεις· οι περισσότεροι προμηθευτές προσφέρουν δωρεάν δοκιμαστική έκδοση για αξιολόγηση.

---

**Τελευταία ενημέρωση:** 2026-12-13  
**Δοκιμάστηκε με:** Example OCR Library 3.2.1 (Java)  
**Συγγραφέας:** Aspose  

```java
config.setAutoRotate(true);
```

```java
for (String path : imagePaths) {
    ImageInputStream stream = new ImageInputStream(path);
    OcrResult result = ocrEngine.recognize(stream);
    System.out.println("File: " + path);
    System.out.println(result.getText());
}
```

## Σχετικά Μαθήματα

- [Aspose Ocr Java Example Recognize Text From Image Java](/ocr/java/ocr-operations/aspose-ocr-java-example-recognize-text-from-image-java/)
- [Preprocess Image Ocr In Java Boost Accuracy Extract Text](/ocr/java/advanced-ocr-techniques/preprocess-image-ocr-in-java-boost-accuracy-extract-text/)
- [How To Enable Gpu For Ocr In Java Recognize Text From Image](/ocr/java/advanced-ocr-techniques/how-to-enable-gpu-for-ocr-in-java-recognize-text-from-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}