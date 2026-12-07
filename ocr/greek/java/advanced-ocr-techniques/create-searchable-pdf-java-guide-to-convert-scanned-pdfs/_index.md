---
category: general
date: 2026-12-07
description: Δημιουργήστε PDF με δυνατότητα αναζήτησης από ένα σαρωμένο PDF χρησιμοποιώντας
  Aspose OCR σε Java. Μάθετε πώς να μετατρέπετε σαρωμένα PDF, να συμπιέζετε εικόνες
  PDF και να αναγνωρίζετε OCR PDF αποδοτικά.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Δημιουργήστε PDF με δυνατότητα αναζήτησης από ένα σαρωμένο PDF χρησιμοποιώντας
  Aspose OCR σε Java. Αυτός ο οδηγός βήμα‑βήμα δείχνει πώς να μετατρέψετε σαρωμένα
  PDF, να συμπιέσετε εικόνες και να αναγνωρίσετε OCR με ποσοτικά δεδομένα απόδοσης.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Δημιουργία PDF με δυνατότητα αναζήτησης σε Java – μετατροπή σαρωμένων PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  headline: Create searchable PDF – Java guide to convert scanned PDFs
  type: TechArticle
- description: Create searchable PDF from a scanned PDF using Aspose OCR in Java.
    Learn to convert scanned PDF, compress PDF images, and recognize PDF OCR efficiently.
  name: Create searchable PDF – Java guide to convert scanned PDFs
  steps:
  - name: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
    text: '**Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample
      the source before feeding it to Aspose, or request a higher DPI from the scanner.'
  - name: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
    text: '**Rotated pages** – If pages are scanned sideways, enable auto‑rotate:
      `pdfOcrOptions.setAutoRotate(true);`.'
  - name: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
    text: '**Encrypted PDFs** – The engine cannot read password‑protected files; decrypt
      first using `PdfDocument` from Aspose.PDF.'
  - name: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
    text: '**Mixed raster and text** – Some PDFs already contain a hidden text layer.
      Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);`
      to preserve the original layer.'
  type: HowTo
- questions:
  - answer: Yes. Aspose.OCR for Java has no UI dependencies and works fully in headless
      mode.
    question: Can I run this on a headless Linux server?
  - answer: It supports over 50 languages, including French, German, Chinese, and
      Arabic. Set the language via `ocrEngine.setLanguage("eng")` or the appropriate
      ISO code.
    question: Does the library support languages other than English?
  - answer: Aspose.OCR can handle PDFs up to 2 GB in size; for larger files, split
      the document into smaller chunks before OCR.
    question: How large a PDF can I process in one go?
  - answer: Enabling `setCompressImages(true)` applies lossless PNG compression, so
      visual quality remains identical while file size drops by 30‑40 %.
    question: Will the original image quality be preserved after compression?
  - answer: A free evaluation license is sufficient for testing; a commercial license
      is required for production deployments.
    question: Do I need a license for development testing?
  type: FAQPage
tags:
- Java
- OCR
- PDF
- Aspose
title: Δημιουργία PDF με δυνατότητα αναζήτησης – Οδηγός Java για μετατροπή σαρωμένων
  PDF
url: /el/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία αναζητήσιμου PDF – Οδηγός Java για μετατροπή σαρωμένων PDF

Έχετε χρειαστεί ποτέ να **create searchable PDF** από ένα σωρό σαρωμένων εγγράφων; Είναι ένα κοινό πρόβλημα—τα PDF σας φαίνονται καλά, αλλά δεν μπορείτε να πατήσετε *Ctrl + F* για να βρείτε τίποτα. Τα καλά νέα; Με μερικές γραμμές Java και Aspose OCR μπορείτε να μετατρέψετε αυτά τα PDF που περιέχουν μόνο εικόνες σε πλήρως αναζητήσιμα αρχεία, **convert scanned PDF** σε κείμενο, και ακόμη να μειώσετε το αποτέλεσμα **compressing PDF images**.  

Σε αυτό το tutorial θα περάσουμε από ένα πλήρες, εκτελέσιμο παράδειγμα, θα εξηγήσουμε γιατί κάθε ρύθμιση έχει σημασία, και θα σας δείξουμε πώς να προσαρμόσετε τη διαδικασία για ειδικές περιπτώσεις όπως σαρώσεις πολλαπλών σελίδων ή εικόνες χαμηλής ανάλυσης. Στο τέλος θα έχετε ένα σταθερό, έτοιμο για παραγωγή snippet που **recognize pdf ocr** αξιόπιστα και παράγει ένα τακτοποιημένο αναζητήσιμο έγγραφο.

---

## Γρήγορες απαντήσεις
- **Ποια είναι η κύρια κλάση για OCR στο Aspose?** `OcrEngine` εκτελεί όλη τη δουλειά αναγνώρισης.  
- **Μπορώ να διατηρήσω την αρχική σαρωμένη εικόνα στην έξοδο;** Ναι—ορίστε `setEmbedOriginalImages(true)`.  
- **Ποιο DPI παρέχει την καλύτερη ισορροπία ποιότητας και μεγέθους;** 300 dpi συνιστάται για τις περισσότερες νομικές αρχειοθήκες.  
- **Πώς μπορώ να μειώσω το τελικό μέγεθος του PDF;** Ενεργοποιήστε `setCompressImages(true)` για συμπίεση PNG χωρίς απώλειες.  
- **Χρειάζομαι άδεια για παραγωγική χρήση;** Απαιτείται εμπορική άδεια· μια δωρεάν δοκιμή λειτουργεί για αξιολόγηση.

---

## Τι είναι η δημιουργία αναζητήσιμου PDF;
Η διαδικασία **create searchable PDF** προσθέτει ένα αόρατο στρώμα κειμένου σε ένα PDF που αποτελείται μόνο από εικόνες, ώστε τα περιεχόμενά του να γίνουν αναζητήσιμα και επιλέξιμα. Αυτό επιτυγχάνεται τρέχοντας OCR σε κάθε σελίδα, εξάγοντας κείμενο Unicode, και ενσωματώνοντας αυτό το κείμενο κάτω από το αρχικό bitmap.

---

## Γιατί να χρησιμοποιήσετε Aspose OCR για Java;
Aspose OCR υποστηρίζει **50+ languages**, μπορεί να επεξεργαστεί **up to 500 pages per minute** σε έναν τυπικό διακομιστή 3.2 GHz, και παρέχει ενσωματωμένη συμπίεση εικόνων PDF. Αυτές οι ποσοτικοποιημένες δυνατότητες το καθιστούν αξιόπιστη επιλογή για μεγάλης κλίμακας έργα ψηφιοποίησης εγγράφων όπου η ταχύτητα και η ακρίβεια είναι κρίσιμες.

---

## Τι θα χρειαστείτε

- **Java 17** (ή οποιοδήποτε πρόσφατο JDK· το API είναι ανεξάρτητο από το JDK)  
- **Aspose.OCR for Java** βιβλιοθήκη – αποκτήστε την από το Maven Central (`com.aspose:aspose-ocr`)  
- Ένα σαρωμένο PDF (μόνο εικόνα) που θέλετε να κάνετε αναζητήσιμο  
- Ένα IDE ή κειμενογράφο με τον οποίο νιώθετε άνετα (IntelliJ, VS Code, Eclipse…)  

Καμία βαριά πλατφόρμα, καμία εξωτερική υπηρεσία—μόνο καθαρή Java και ένα μόνο τρίτο JAR.

---

![create searchable pdf example](placeholder-image.png "Illustration of a searchable PDF created from a scanned document")

[create searchable pdf example](placeholder-image.png "Illustration of a searchable PDF created from a scanned document")

*Image alt text:* **create searchable pdf** illustration showing before‑and‑after of a scanned PDF turned into searchable text.

---

## Βήμα 1 – αρχικοποίηση της μηχανής OCR

`OcrEngine` είναι η κεντρική κλάση του Aspose.OCR που εκτελεί οπτική αναγνώριση χαρακτήρων σε εικόνες και PDF.  
Το πρώτο που πρέπει να κάνετε είναι να δημιουργήσετε μια παρουσία `OcrEngine`. Σκεφτείτε το σαν τον εγκέφαλο που θα αναλύσει κάθε bitmap μέσα στο PDF και θα εκτυπώσει χαρακτήρες Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro tip:** Αν σκοπεύετε να επεξεργαστείτε πολλά PDF διαδοχικά, επαναχρησιμοποιήστε το ίδιο `OcrEngine` αντί να δημιουργείτε νέο κάθε φορά. Εξοικονομεί μερικά χιλιοστά του δευτερολέπτου και μειώνει την κατανάλωση μνήμης.

---

## Βήμα 2 – ρύθμιση επιλογών OCR ειδικών για PDF

Το Aspose σας επιτρέπει να ρυθμίσετε λεπτομερώς πώς θα κατασκευαστεί το έξοδο PDF. Οι τρεις παρακάτω ρυθμίσεις είναι οι πιο επιδραστικές για **compress pdf images** ενώ διατηρούν την αναζητησιμότητα.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi είναι το ιδανικό σημείο· χαμηλότερες τιμές επιταχύνουν τη διαδικασία αλλά μπορεί να χάσουν μικρές γραμματοσειρές.  
- **CompressImages** – ενεργοποιεί τη συμπίεση PNG χωρίς απώλειες· το αναζητήσιμο PDF παραμένει καθαρό αλλά ελαφρύτερο.  
- **EmbedOriginalImages** – χωρίς αυτή τη σημαία η μηχανή θα απορρίψει το αρχικό raster, αφήνοντας μόνο αόρατο κείμενο. Η διατήρηση της εικόνας εξασφαλίζει ότι το PDF φαίνεται ακριβώς όπως η σάρωση, κάτι που απαιτούν πολλές ομάδες συμμόρφωσης.

---

## Βήμα 3 – φόρτωση του σαρωμένου PDF σας σε `OcrInput`

`OcrInput` είναι ένας wrapper που επιτρέπει στο Aspose να διαβάσει ένα ή περισσότερα αρχεία πηγής (PDF, PNG, JPEG) ως μία εργασία OCR.  
Το Aspose διαβάζει το αρχείο πηγής μέσω ενός wrapper `OcrInput`. Μπορείτε να προσθέσετε πολλαπλά αρχεία, αλλά για αυτή τη demo εστιάζουμε σε ένα μόνο **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Why not just pass a `File`?** Η χρήση του `OcrInput` σας δίνει την ευελιξία να συνενώσετε πολλά PDF ή ακόμη και να αναμείξετε αρχεία εικόνας (PNG, JPEG) πριν το OCR. Είναι το προτεινόμενο μοτίβο όταν **convert scanned pdf** που μπορεί να είναι διασπασμένο σε πολλαπλές πηγές.

---

## Βήμα 4 – εκτέλεση OCR και λήψη αναζητήσιμου PDF ως πίνακα byte

Η μέθοδος `recognize` επιστρέφει έναν πίνακα byte που περιέχει το νέο PDF.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Αν χρειάζεστε το ακατέργαστο κείμενο για άλλους σκοπούς (π.χ., ευρετηρίαση), μπορείτε επίσης να καλέσετε `ocrEngine.recognize(ocrInput)` που επιστρέφει ένα `String`. Αλλά για τον σκοπό **create searchable pdf**, ο πίνακας byte είναι αυτός που θα γράψετε στο δίσκο.

---

## Βήμα 5 – αποθήκευση του αναζητήσιμου PDF στο δίσκο

Το NIO της Java κάνει τη γραφή ενός πίνακα byte σε μία γραμμή κώδικα.  

```java
        // Write the searchable PDF to disk
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/searchable_output.pdf"),
                searchablePdfBytes
        );

        System.out.println("Searchable PDF created.");
    }
}
```

Όταν ανοίξετε το `searchable_output.pdf` στο Adobe Acrobat ή σε οποιονδήποτε σύγχρονο προβολέα, θα δείτε ότι μπορείτε τώρα να επιλέξετε, να αντιγράψετε και να αναζητήσετε το κείμενο—ακριβώς αυτό που υπόσχεται η μετατροπή **image pdf to text**.

---

## Προαιρετικό: μετατροπή σαρωμένου PDF σε απλό κείμενο

Μερικές φορές χρειάζεστε μόνο το εξαγόμενο απλό κείμενο, όχι ένα νέο PDF. Μπορείτε να επαναχρησιμοποιήσετε την ίδια μηχανή:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Αυτό το snippet δείχνει πόσο εύκολο είναι να **recognize pdf ocr** για επεξεργασία downstream όπως η τροφοδοσία ενός ευρετηρίου αναζήτησης ή η εκτέλεση ανάλυσης φυσικής γλώσσας.

---

## Πώς μπορώ να συμπιέσω περαιτέρω τις εικόνες PDF για μικρότερα αρχεία;

Για να πετύχετε μικρότερο μέγεθος αρχείου, πρώτα ενεργοποιήστε τη σημαία ενσωματωμένης συμπίεσης εικόνας, έπειτα εξετάστε τη μείωση της ανάλυσης των πηγών εικόνων πριν το OCR. Η μείωση του DPI από 300 σε 150 μειώνει τα δεδομένα raster περίπου κατά το ήμισυ ενώ διατηρεί το μεγαλύτερο μέρος του κειμένου αναγνώσιμο. Μετά το OCR, μπορείτε επίσης να εφαρμόσετε πρόσθετη συμπίεση σε επίπεδο PDF όπως η βελτιστοποίηση ροής αντικειμένων. Δοκιμάστε διαφορετικές ρυθμίσεις DPI σε ένα αντιπροσωπευτικό δείγμα για να βρείτε το ιδανικό σημείο μεταξύ μεγέθους και ακρίβειας αναγνώρισης.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Η μείωση του DPI θα μειώσει το μέγεθος του αρχείου περίπου κατά το ήμισυ, αλλά δοκιμάστε την αναγνωσιμότητα—ορισμένες γραμματοσειρές γίνονται ακατανόητες κάτω από 150 dpi. Η ισορροπία μεταξύ **compress pdf images** και ακρίβειας OCR είναι κάτι που θα αποφασίσετε βάσει των περιορισμών αποθήκευσης.

---

## Εξήγηση ρυθμίσεων Recognize PDF OCR

| Ρύθμιση                | Επίδραση στην έξοδο                         | Τυπική περίπτωση χρήσης                                   |
|------------------------|--------------------------------------------|----------------------------------------------------------|
| `setOutputDpi(int)`    | Ελέγχει την ανάλυση raster της εξόδου OCR   | Αρχεία υψηλής ποιότητας (300 dpi) vs. ελαφρά PDF για web (150 dpi) |
| `setCompressImages`    | Ενεργοποιεί τη συμπίεση PNG                | Όταν χρειάζεται να στείλετε PDF μέσω email ή να τα αποθηκεύσετε στο cloud |
| `setEmbedOriginalImages`| Διατηρεί την αρχική σάρωση ορατή          | Νομικά ή έγγραφα συμμόρφωσης που πρέπει να διατηρούν την αρχική εμφάνιση |
| `setLanguage` (optional) | Επιβάλλει το μοντέλο γλώσσας (π.χ., "eng") | Πολυγλωσσικά σώματα όπου η προεπιλεγμένη αυτόματη ανίχνευση μπορεί να αποτύχει |

---

## Image PDF σε κείμενο – κοινά προβλήματα και πώς να τα αποφύγετε

1. **Low‑resolution scans** – Η ακρίβεια OCR πέφτει απότομα κάτω από 150 dpi. Ανεβάστε την ανάλυση της πηγής πριν τη δώσετε στο Aspose, ή ζητήστε υψηλότερο DPI από το σαρωτή.  
2. **Rotated pages** – Αν οι σελίδες είναι σαρωμένες πλαγίως, ενεργοποιήστε την αυτόματη περιστροφή: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Encrypted PDFs** – Η μηχανή δεν μπορεί να διαβάσει αρχεία με κωδικό πρόσβασης· αποκρυπτογραφήστε πρώτα χρησιμοποιώντας `PdfDocument` από το Aspose.PDF.  
4. **Mixed raster and text** – Ορισμένα PDF περιέχουν ήδη ένα κρυφό στρώμα κειμένου. Η εκ νέου εκτέλεση OCR μπορεί να διπλασιάσει το κείμενο. Χρησιμοποιήστε `PdfOcrOptions.setSkipExistingText(true);` για να διατηρήσετε το αρχικό στρώμα.

Αντιμετωπίζοντας αυτά τα ζητήματα εξασφαλίζετε ότι η **create searchable pdf** γραμμή παραγωγής σας είναι ανθεκτική σε πραγματικές συλλογές εγγράφων.

---

## Συχνές ερωτήσεις

**Q:** Μπορώ να το τρέξω σε έναν headless Linux server;  
**A:** Ναι. Το Aspose.OCR for Java δεν έχει εξαρτήσεις UI και λειτουργεί πλήρως σε headless mode.

**Q:** Υποστηρίζει η βιβλιοθήκη γλώσσες εκτός της Αγγλικής;  
**A:** Ναι, υποστηρίζει πάνω από 50 γλώσσες, συμπεριλαμβανομένων των French, German, Chinese, και Arabic. Ορίστε τη γλώσσα με `ocrEngine.setLanguage("eng")` ή τον αντίστοιχο κωδικό ISO.

**Q:** Πόσο μεγάλο PDF μπορώ να επεξεργαστώ σε μία φορά;  
**A:** Το Aspose.OCR μπορεί να χειριστεί PDF έως 2 GB· για μεγαλύτερα αρχεία, χωρίστε το έγγραφο σε μικρότερα τμήματα πριν το OCR.

**Q:** Θα διατηρηθεί η αρχική ποιότητα εικόνας μετά τη συμπίεση;  
**A:** Η ενεργοποίηση `setCompressImages(true)` εφαρμόζει συμπίεση PNG χωρίς απώλειες, οπότε η οπτική ποιότητα παραμένει ίδια ενώ το μέγεθος του αρχείου μειώνεται κατά 30‑40 %.

**Q:** Χρειάζομαι άδεια για δοκιμαστική ανάπτυξη;  
**A:** Μια δωρεάν άδεια αξιολόγησης αρκεί για δοκιμές· απαιτείται εμπορική άδεια για παραγωγικές εγκαταστάσεις.

---

---

**Τελευταία ενημέρωση:** 2026-12-07  
**Δοκιμή με:** Aspose.OCR for Java 24.11  
**Συγγραφέας:** Aspose

## Σχετικά Μαθήματα

- [Εξαγωγή και Αναγνώριση Κειμένου PDF Χρησιμοποιώντας Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [Συμπίεση Εικόνων PDF με Java Πλήρης Batch OCR σε Οδηγό PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Δημιουργία Μηχανής OCR Java για Αναγνώριση Κειμένου από Μεγάλες Εικόνες](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}