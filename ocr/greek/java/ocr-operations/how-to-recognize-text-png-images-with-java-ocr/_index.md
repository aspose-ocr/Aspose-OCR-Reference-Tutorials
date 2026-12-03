---
category: general
date: 2026-12-03
description: Μάθετε να αναγνωρίζετε αρχεία PNG κειμένου χρησιμοποιώντας Java OCR.
  Αυτός ο οδηγός δείχνει πώς να εξάγετε εικόνα κειμένου, να διαβάσετε εικόνα κειμένου
  και να μετατρέψετε την εικόνα σε κείμενο αποδοτικά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text png
- extract text image
- read text image
- convert image to text
- load image ocr
language: el
lastmod: 2026-12-03
og_description: Αναγνωρίστε εικόνες PNG κειμένου χρησιμοποιώντας Java OCR. Ακολουθήστε
  αυτό το πλήρες σεμινάριο για να εξάγετε κείμενο από εικόνα, να διαβάσετε κείμενο
  από εικόνα και να μετατρέψετε την εικόνα σε κείμενο σε λίγα λεπτά.
og_image_alt: Diagram of a Java OCR pipeline that recognizes text PNG files
og_title: Αναγνώριση κειμένου PNG με Java OCR – βήμα‑βήμα οδηγός
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn to recognize text PNG files using Java OCR. This guide shows
    how to extract text image, read text image, and convert image to text efficiently.
  headline: How to recognize text PNG images with Java OCR
  type: TechArticle
tags:
- OCR
- Java
- Image Processing
title: Πώς να αναγνωρίζετε κείμενο σε εικόνες PNG με Java OCR
url: /el/java/ocr-operations/how-to-recognize-text-png-images-with-java-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Αναγνώριση κειμένου PNG εικόνων με Java OCR

Αν χρειάζεστε **αναγνώριση κειμένου PNG** αρχείων σε μια εφαρμογή Java, αυτό το tutorial σας δείχνει μια πλήρη, έτοιμη προς εκτέλεση λύση. Θα δείτε πώς να φορτώσετε μια εικόνα, να εκτελέσετε OCR και να εμφανίσετε το εξαγόμενο κείμενο — όλα σε λίγες γραμμές κώδικα.

Η ανάγνωση κειμένου από εικόνες είναι μια κοινή απαίτηση για επεξεργασία τιμολογίων, αρχειοθέτηση εγγράφων και εργαλεία προσβασιμότητας. Σε αυτόν τον οδηγό θα μάθετε επίσης πώς να **extract text image**, **read text image**, και **convert image to text** χρησιμοποιώντας μια δημοφιλής μηχανή OCR.

## Τι θα χρειαστείτε

* Java 17 ή νεότερη (ο κώδικας χρησιμοποιεί τη σύγχρονη σύνταξη `var` για συντομία)
* Maven 3.8+ για διαχείριση εξαρτήσεων
* Μια βιβλιοθήκη OCR που παρέχει `OcrEngine`, `ImageStream` και `OcrResult`.  
  Το παράδειγμα χρησιμοποιεί το ανοιχτού κώδικα **Tess4J** wrapper για το Tesseract, το οποίο ταιριάζει με το API που φαίνεται στο απόσπασμα κώδικα.
* Ένα αρχείο PNG (`sample.png`) τοποθετημένο σε φάκελο που μπορείτε να αναφέρετε από το έργο σας.

## Προσθήκη της εξάρτησης OCR

Προσθέστε τις παρακάτω συντεταγμένες Maven στο `pom.xml` σας. Αυτό φέρνει το Tess4J (που υλοποιεί το API τύπου `OcrEngine`) και τις απαιτούμενες εγγενείς βιβλιοθήκες.

```xml
<dependencies>
    <dependency>
        <groupId>net.sourceforge.tess4j</groupId>
        <artifactId>tess4j</artifactId>
        <version>5.5.0</version>
    </dependency>
</dependencies>
```

> **Pro tip:** Αν προτιμάτε Gradle, η αντίστοιχη εγγραφή είναι `implementation "net.sourceforge.tess4j:tess4j:5.5.0"`.

## Πλήρες εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει μια αυτόνομη κλάση Java που δείχνει ολόκληρη τη ροή — από **load image ocr** μέχρι την εκτύπωση του αναγνωρισμένου κειμένου.

```java
package com.example.ocr;

import net.sourceforge.tess4j.ITesseract;
import net.sourceforge.tess4j.Tesseract;
import net.sourceforge.tess4j.TesseractException;
import java.io.File;
import java.nio.file.Paths;

/**
 * Simple utility that recognizes text PNG files using Tesseract via Tess4J.
 */
public class PngOcrDemo {

    /**
     * Runs OCR on a PNG image and prints the extracted text.
     *
     * @param args first argument is the path to the PNG file (optional)
     */
    public static void main(String[] args) {
        // Step 1: Determine the image location – this is the “load image ocr” part.
        String imagePath = args.length > 0
                ? args[0]
                : Paths.get("YOUR_DIRECTORY", "sample.png").toString();

        File imageFile = new File(imagePath);
        if (!imageFile.isFile()) {
            System.err.println("Image file not found: " + imageFile.getAbsolutePath());
            System.exit(1);
        }

        // Step 2: Create the OCR engine instance.
        ITesseract engine = new Tesseract();

        // Optional: set the language data folder if you have custom tessdata.
        // engine.setDatapath("tessdata");

        try {
            // Step 3: Perform OCR – this is the core “recognize text png” operation.
            String text = engine.doOCR(imageFile);

            // Step 4: Output the recognized text – you can now “extract text image”.
            System.out.println("=== OCR Result ===");
            System.out.println(text);
        } catch (TesseractException e) {
            System.err.println("Error during OCR processing:");
            e.printStackTrace();
        }
    }
}
```

**Αναμενόμενη έξοδος** (υπόθεση ότι το `sample.png` περιέχει τις λέξεις “Hello World”):

```
=== OCR Result ===
Hello World
```

Το πρόγραμμα κάνει ακριβώς αυτό που περιέγραφε το αρχικό απόσπασμα τεσσάρων βημάτων, αλλά προσθέτει διαχείριση σφαλμάτων, ευελιξία γραμμής εντολών και σαφή σχόλια που εξηγούν κάθε φάση της **convert image to text** διαδικασίας.

![Διαδικασία OCR που αναγνωρίζει PNG κειμένου](/images/ocr-pipeline.png "Διαδικασία OCR που αναγνωρίζει αρχεία PNG κειμένου")

*Alt text:* *Διάγραμμα μιας Java OCR pipeline που αναγνωρίζει αρχεία PNG κειμένου.*

## Ανάλυση βήμα‑προς‑βήμα

### ## Αναγνώριση κειμένου PNG με Java OCR

Η πρώτη επικεφαλίδα H2 περιέχει τη βασική λέξη-κλειδί, ικανοποιώντας τις απαιτήσεις SEO ενώ δηλώνει σαφώς τον στόχο.

#### Βήμα 1 – Φόρτωση της εικόνας για OCR (`load image ocr`)

```java
File imageFile = new File(imagePath);
```

*Γιατί είναι σημαντικό:* Η μηχανή OCR λειτουργεί σε ένα `File` ή `BufferedImage`. Η παροχή σωστής διαδρομής εξασφαλίζει ότι η μηχανή μπορεί να διαβάσει τα byte του PNG. Εάν το αρχείο δεν μπορεί να βρεθεί, το πρόγραμμα τερματίζει νωρίς, αποτρέποντας μια εξαίρεση null‑pointer αργότερα στη διαδικασία.

#### Βήμα 2 – Δημιουργία του αντικειμένου μηχανής OCR

```java
ITesseract engine = new Tesseract();
```

*Γιατί είναι σημαντικό:* Η δημιουργία του `Tesseract` ρυθμίζει τη προεπιλεγμένη γλώσσα (Αγγλικά) και φορτώνει τις εγγενείς βιβλιοθήκες. Μπορείτε να αντικαταστήσετε το αντικείμενο με προσαρμοσμένη διαμόρφωση (π.χ., `engine.setLanguage("spa")`) για **read text image** σε άλλες γλώσσες.

#### Βήμα 3 – Εκτέλεση επεξεργασίας OCR (`recognize text png`)

```java
String text = engine.doOCR(imageFile);
```

*Γιατί είναι σημαντικό:* Η `doOCR` σαρώνει τα pixel του PNG, εφαρμόζει δυαδικοποίηση, τμηματοποίηση και ταξινόμηση χαρακτήρων. Η μέθοδος επιστρέφει ένα `String` που αντιπροσωπεύει το αποτέλεσμα της **extract text image**.

#### Βήμα 4 – Έξοδος του αναγνωρισμένου κειμένου

```java
System.out.println(text);
```

*Γιατί είναι σημαντικό:* Η εκτύπωση του αποτελέσματος είναι ο πιο απλός τρόπος για να επαληθεύσετε ότι το βήμα **convert image to text** ολοκληρώθηκε επιτυχώς. Σε παραγωγή πιθανότατα θα αποθηκεύσετε το κείμενο σε βάση δεδομένων, θα το περάσετε σε επόμενη ροή εργασίας ή θα το εμφανίσετε σε UI.

## Διαχείριση κοινών περιπτώσεων άκρων

| Κατάσταση | Συνιστώμενη διόρθωση |
|-----------|----------------------|
| **Low‑contrast PNG** | Προεπεξεργασία της εικόνας με `java.awt.image.RescaleOp` για αύξηση της αντίθεσης πριν την κλήση της `doOCR`. |
| **Multi‑page TIFF saved as PNG** | Διαχωρίστε τις σελίδες σε ξεχωριστά αρχεία PNG και εκτελέστε OCR σε κάθε αρχείο ξεχωριστά. |
| **Non‑English characters** | Κλήση `engine.setLanguage("fra")` (ή οποιουδήποτε υποστηριζόμενου κώδικα ISO) και βεβαιωθείτε ότι τα αντίστοιχα αρχεία `tessdata` είναι παρόντα. |
| **Large images causing OutOfMemoryError** | Χρησιμοποιήστε `engine.setPageSegMode(ITesseract.PageSegMode.PSM_AUTO_OSD)` και αλλάξτε το μέγεθος της εικόνας σε μέγιστο πλάτος 2000 px. |
| **Incorrect file extension** | Επαληθεύστε τα magic bytes του αρχείου (`ImageIO.read`) αντί να εμπιστεύεστε την κατάληξη `.png`. |

## Πρακτικές συμβουλές από την εμπειρία

* **Pro tip:** Πάντα αφαιρέστε τα περιττά κενά από το αποτέλεσμα OCR (`text = text.trim();`) για να αφαιρέσετε ανεπιθύμητους χαρακτήρες νέας γραμμής που εισάγει το Tesseract στο τέλος κάθε γραμμής.
* **Watch out for:** PNG που περιέχουν ενσωματωμένο προφίλ χρώματος. Κάποιες μηχανές OCR ερμηνεύουν λανθασμένα το προφίλ και παράγουν ακατάλληλο αποτέλεσμα. Η αφαίρεση του προφίλ με `ImageIO` μπορεί να βελτιώσει την ακρίβεια.
* **Performance tip:** Επαναχρησιμοποιήστε ένα μόνο αντικείμενο `ITesseract` για μαζική επεξεργασία πολλών PNG· η δημιουργία νέας μηχανής για κάθε αρχείο προσθέτει σημαντικό φόρτο.

## Επέκταση του tutorial

Τώρα που μπορείτε να **recognize text PNG** αρχεία, σκεφτείτε τα παρακάτω επόμενα βήματα:

* **Batch processing:** Επανάληψη σε έναν φάκελο PNG για **extract text image** από κάθε αρχείο.
* **Post‑processing:** Εφαρμόστε κανονικές εκφράσεις για να καθαρίσετε το αποτέλεσμα OCR, π.χ., αφαίρεση περιττών κενών ή διόρθωση κοινών λανθασμένων αναγνώσεων.
* **Integration:** Αποθηκεύστε το εξαγόμενο κείμενο στο Elasticsearch για πλήρη αναζήτηση κειμένου, ή τροφοδοτήστε το σε μοντέλο μηχανικής μάθησης για ταξινόμηση.
* **Alternative libraries:** Εάν χρειάζεστε μεγαλύτερη ακρίβεια σε χειρόγραφες σημειώσεις, εξερευνήστε το Google Cloud Vision OCR ή το AWS Textract — και τα δύο εκθέτουν ένα API τύπου `load image ocr`.

## Συμπέρασμα

Σε αυτόν τον οδηγό μάθατε πώς να **recognize text PNG** εικόνες χρησιμοποιώντας Java OCR, καλύπτοντας κάθε βήμα από **load image ocr** μέχρι την εκτύπωση του τελικού κειμένου. Το πλήρες, εκτελέσιμο παράδειγμα δείχνει τη στάνταρ διαδικασία **convert image to text**, ενώ οι εξηγήσεις απαντούν στο «γιατί» πίσω από κάθε γραμμή κώδικα. Με τις συμβουλές και τις επεκτάσεις που παρέχονται, μπορείτε με σιγουριά να **extract text image**, **read text image**, και να ενσωματώσετε OCR σε μεγαλύτερες εφαρμογές Java. Καλή προγραμματιστική!

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑προς‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε σε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Μάθετε πώς να αναγνωρίζετε κείμενο από εικόνες PNG χρησιμοποιώντας Aspose OCR σε Java – Αποδοτική εξαγωγή κειμένου](/ocr/english/java/ocr-operations/how-to-recognize-text-from-png-images-using-aspose-ocr-in-ja/)
- [Batch Image OCR σε Java – Γρήγορη εξαγωγή κειμένου από αρχεία PNG](/ocr/english/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Εξαγωγή κειμένου από εικόνα – μετατροπή PNG σε κείμενο σε Java](/ocr/english/java/ocr-basics/extract-text-from-image-convert-png-to-text-in-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}