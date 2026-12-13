---
category: general
date: 2026-12-13
description: Μάθετε πώς να εξάγετε κείμενο από αρχεία PNG σε Java χρησιμοποιώντας
  το παράλληλο μηχανισμό του Aspose OCR. Γρήγορο, αξιόπιστο OCR για επεξεργασία εικόνων
  σε δέσμες.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: Μάθετε πώς να εξάγετε κείμενο από αρχεία PNG σε Java με το παράλληλο
  επεξεργασία του Aspose OCR. Αυτό το βήμα‑βήμα παράδειγμα Aspose OCR Java δείχνει
  γρήγορη μετατροπή εικόνων σε κείμενο.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: Πώς να εξάγετε κείμενο από PNG σε Java χρησιμοποιώντας παράλληλο OCR
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to extract text from PNG files in Java using Aspose OCR’s
    parallel engine. Fast, reliable OCR for batch image processing.
  headline: How to extract text from PNG in Java using parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The OCR engine auto‑detects JPEG, BMP, TIFF, and many more formats
      without code changes.
    question: Can I use this code with other image formats?
  - answer: Start with the number of physical CPU cores (e.g., 4). Increase only after
      monitoring CPU and memory usage.
    question: How many threads should I allocate for optimal performance?
  - answer: A full Aspose OCR license removes evaluation watermarks and unlocks all
      features; a temporary license is sufficient for testing.
    question: Do I need a paid license for production use?
  - answer: Verify that the image has sufficient contrast and that the text is not
      too small. Pre‑processing with image sharpening can improve results.
    question: What if some PNGs return empty text?
  - answer: Yes. The `ParallelOptions` configuration ensures thread‑safe operation
      across multiple OCR calls.
    question: Is the library thread‑safe?
  type: FAQPage
tags:
- extract text from png
- aspose ocr
- java ocr
- parallel processing
- image to text
title: Πώς να εξάγετε κείμενο από PNG σε Java χρησιμοποιώντας παράλληλο OCR
url: /el/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να εξάγετε κείμενο από PNG σε Java χρησιμοποιώντας παράλληλο OCR

Αν χρειάζεστε να **εξάγετε κείμενο από PNG** αρχεία γρήγορα και αξιόπιστα, βρίσκεστε στο σωστό μέρος. Είτε ψηφιοποιείτε τιμολόγια, είτε μετατρέπετε στιγμιότυπα οθόνης σε αναζητήσιμα αρχεία, είτε δημιουργείτε ένα μεγάλης κλίμακας αρχείο, η μετατροπή εικόνων σε κείμενο είναι ένα κρίσιμο βήμα. Σε αυτό το tutorial θα λάβετε ένα πλήρες, έτοιμο‑για‑εκτέλεση παράδειγμα Java που χρησιμοποιεί τη ενσωματωμένη παράλληλη μηχανή του Aspose OCR για **εξαγωγή κειμένου από PNG** αρχείων σε κλίμακα.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη χρησιμοποιεί αυτό το tutorial;** Aspose OCR for Java.  
- **Μπορεί να επεξεργαστεί πολλά αρχεία ταυτόχρονα;** Ναι – η παράλληλη μηχανή διανέμει την εργασία σε πολλούς πυρήνες CPU.  
- **Ποια μορφή εικόνας παρουσιάζεται;** PNG, αλλά ο ίδιος κώδικας λειτουργεί για JPEG, BMP, TIFF κ.λπ.  
- **Χρειάζομαι άδεια;** Μια προσωρινή άδεια αφαιρεί τα υδατογραφήματα αξιολόγησης· απαιτείται πλήρης άδεια για παραγωγή.  
- **Ποια έκδοση της Java απαιτείται;** Java 8 ή νεότερη.

## Τι θα μάθετε
- Ρυθμίστε το Aspose OCR σε ένα έργο Java  
- Ενεργοποιήστε την παράλληλη επεξεργασία για να επιταχύνετε τις εργασίες δέσμης  
- Φορτώστε μια συλλογή αρχείων PNG και **εξάγετε κείμενο από png** αποδοτικά  
- Αντιμετωπίστε κοινά προβλήματα (μεγάλα αρχεία, κενά αποτελέσματα, περιορισμούς νημάτων)  
- Δείτε τον πλήρη, εκτελέσιμο πηγαίο κώδικα στο τέλος του άρθρου  

Στο τέλος αυτού του οδηγού θα έχετε μια λύση copy‑paste που μπορείτε να προσαρμόσετε σε οποιαδήποτε ροή εργασίας εξαγωγής κειμένου από εικόνες.

## Προαπαιτούμενα

| Απαίτηση | Γιατί είναι σημαντικό |
|----------|-----------------------|
| Java 8 or newer | Το Java API του Aspose OCR στοχεύει σε Java 8+ |
| Maven ή Gradle (για διαχείριση εξαρτήσεων) | Απλοποιεί την προσθήκη της βιβλιοθήκης Aspose OCR |
| Μερικές εικόνες PNG που θέλετε να επεξεργαστείτε | Το tutorial χρησιμοποιεί τα `doc1.png`‑`doc4.png` ως παραδείγματα |
| Βασικές γνώσεις σύνταξης Java | Ο κώδικας είναι απλός, αλλά θα χρειαστεί να τον μεταγλωττίσετε και να τον εκτελέσετε |

Αν λείπει κάποιο από αυτά, κατεβάστε το πιο πρόσφατο JDK από την Oracle ή το AdoptOpenJDK και δημιουργήστε ένα απλό έργο Maven — τίποτα περίπλοκο.

![recognize text from images diagram](image.png){alt="διάγραμμα αναγνώρισης κειμένου από εικόνες"}
[διάγραμμα αναγνώρισης κειμένου από εικόνες](image.png)

## Ορισμός βιβλιοθήκης Aspose OCR
Το Aspose OCR είναι μια βιβλιοθήκη Java που μετατρέπει εικόνες —συμπεριλαμβανομένου του PNG— σε αναζητήσιμο, επεξεργάσιμο κείμενο χρησιμοποιώντας τεχνολογία οπτικής αναγνώρισης χαρακτήρων. Υποστηρίζει **50+ μορφές εικόνας** και μπορεί να επεξεργαστεί έγγραφα με εκατοντάδες σελίδες χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη.

## Βήμα 1 – προσθέστε το Aspose OCR στο έργο σας

Πρώτα, ενημερώστε το Maven (ή το Gradle) να κατεβάσει τη βιβλιοθήκη Aspose OCR. Σε ένα αρχείο `pom.xml`, προσθέστε:

The `OcrEngine` class performs OCR operations on images.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

Αν προτιμάτε Gradle, το ισοδύναμο είναι:

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **Pro tip:** Ελέγξτε το [Aspose OCR Maven repository](https://repo.aspose.com/repo) για τη νεότερη έκδοση. Η ενημέρωση της βιβλιοθήκης σας παρέχει τις τελευταίες βελτιώσεις στην ακρίβεια OCR και διορθώσεις σφαλμάτων.

## Βήμα 2 – ενεργοποιήστε την παράλληλη επεξεργασία (το μυστικό συστατικό)

Το Aspose OCR μπορεί να διανείμει το φορτίο εργασίας σε πολλούς πυρήνες CPU. Έτσι διατηρούμε τη λειτουργία **extract text from png** γρήγορη, ακόμη και όταν έχετε δεκάδες αρχεία.

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

Γιατί να ορίσετε όριο; Η υπερβολική δέσμευση νημάτων μπορεί να στερήσει πόρους άλλες διεργασίες, ειδικά σε κοινόχρηστους διακομιστές. Τέσσερις πυρήνες είναι μια ασφαλής προεπιλογή για τις περισσότερες επιφάνειες εργασίας· αυξήστε το αν γνωρίζετε ότι το υλικό σας μπορεί να διαχειριστεί περισσότερα.

## Πώς η παράλληλη επεξεργασία βελτιώνει την ταχύτητα OCR;

Η παράλληλη επεξεργασία διαιρεί τη λίστα εικόνων σε τμήματα που εκτελούνται σε ξεχωριστά νήματα, επιτρέποντας σε κάθε πυρήνα να δουλεύει ανεξάρτητα. Αυτό μειώνει το συνολικό χρόνο εκτέλεσης περίπου ανάλογα με τον αριθμό των πυρήνων, έτσι ώστε μια δέσμη 20 PNG που διαρκεί 40 δευτερόλεπτα σε ένα νήμα να ολοκληρωθεί σε περίπου 10 δευτερόλεπτα σε σύστημα με τέσσερις πυρήνες.

## Βήμα 3 – προετοιμάστε τη λίστα των αρχείων PNG

Το tutorial εστιάζει στην **extract text from png** αρχεία, αλλά ο ίδιος κώδικας λειτουργεί για JPEG, BMP κ.λπ. Τοποθετήστε τις εικόνες σας σε έναν φάκελο και αναφερθείτε σε αυτές ως εξής:

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **Note:** Αντικαταστήστε το `YOUR_DIRECTORY` με την απόλυτη ή σχετική διαδρομή όπου βρίσκονται τα αρχεία PNG. Αν χρειάζεται να επεξεργαστείτε έναν δυναμικό φάκελο, μπορείτε να χρησιμοποιήσετε `Files.list(Paths.get("YOUR_DIRECTORY"))` για να δημιουργήσετε τον πίνακα αυτόματα.

## Βήμα 4 – εκτελέστε OCR σε κάθε εικόνα (η μηχανή κάνει τη βαριά δουλειά)

Ακόμη και αν ενεργοποιήσαμε την παράλληλη λειτουργία, εξακολουθούμε να επαναλαμβάνουμε τον πίνακα αρχείων. Το Aspose OCR εσωτερικά διανέμει την εργασία αναγνώρισης στα νήματα που διαμορφώσαμε.

```java
for (String imagePath : imageFiles) {
    // Load the image into the engine
    ocrEngine.setImage(imagePath);
    
    // Perform recognition
    OcrResult result = ocrEngine.recognize();
    
    // Guard against empty results
    String text = result.getText();
    if (text == null || text.isEmpty()) {
        System.out.println("[" + imagePath + "] => No text found.");
        continue;
    }
    
    // Print a short preview (first 50 characters)
    System.out.println("[" + imagePath + "] => " +
        text.substring(0, Math.min(50, text.length())) + "...");
}
```

### Γιατί ένας βρόχος και όχι ένα parallel stream;

Το Aspose OCR ήδη χωρίζει την επεξεργασία εικόνας εσωτερικά βάσει του `ParallelOptions`. Η περιτύλιξη της κλήσης σε εξωτερικό parallel stream θα διπλασιάσει την εργασία και μπορεί να μειώσει την απόδοση. Εμπιστευτείτε τη βιβλιοθήκη να διαχειρίζεται τα νήματα.

## Βήμα 5 – ειδικές περιπτώσεις & πρακτικές συμβουλές

Η κλάση `License` καταχωρεί την άδεια Aspose OCR στη βιβλιοθήκη.

| Κατάσταση | Τι πρέπει να κάνετε |
|-----------|---------------------|
| **Μεγάλο PNG ( > 10 MB )** | Αυξήστε τη μνήμη heap της JVM (`-Xmx2g`) ή αλλάξτε το μέγεθος της εικόνας πριν τη δώσετε στη μηχανή. |
| **Μικτές μορφές εικόνας** | Χρησιμοποιήστε `ocrEngine.setImage(new File(imagePath))` – η μηχανή ανιχνεύει αυτόματα τη μορφή. |
| **Απαιτείται το πλήρες κείμενο, όχι μόνο μια προεπισκόπηση** | Αποθηκεύστε το `result.getText()` σε ένα `StringBuilder` ή γράψτε το σε αρχείο για μετέπειτα ανάλυση. |
| **Εκτέλεση σε διακομιστή CI χωρίς GUI** | Δεν απαιτούνται επιπλέον βήματα — το Aspose OCR λειτουργεί πλήρως χωρίς γραφικό περιβάλλον. |
| **Λήξη άδειας** | Καταχωρήστε μια προσωρινή άδεια με `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` για να αποφύγετε τα υδατογραφήματα αξιολόγησης. |

## Πλήρες λειτουργικό παράδειγμα

Παρακάτω βρίσκεται η πλήρης κλάση Java που μπορείτε να αντιγράψετε, επικολλήσετε και εκτελέσετε. Περιλαμβάνει όλα τα στοιχεία που συζητήσαμε, καθώς και μερικά σχόλια για σαφήνεια.

```java
import com.aspose.ocr.*;
import com.aspose.ocr.parallel.*;

public class ParallelOcrExample {
    public static void main(String[] args) throws Exception {

        // Step 1: Create and initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Step 2: Enable parallel processing (up to 4 CPU cores)
        ParallelOptions parallelOptions = new ParallelOptions();
        parallelOptions.setMaxDegreeOfParallelism(4); // Adjust as needed
        ocrEngine.setParallelOptions(parallelOptions);

        // Step 3: Define the PNG files to be processed
        String[] imageFiles = {
            "YOUR_DIRECTORY/doc1.png",
            "YOUR_DIRECTORY/doc2.png",
            "YOUR_DIRECTORY/doc3.png",
            "YOUR_DIRECTORY/doc4.png"
        };

        // Step 4: Recognize text from each image (engine handles parallelism internally)
        for (String imagePath : imageFiles) {
            // Load the image
            ocrEngine.setImage(imagePath);

            // Perform OCR
            OcrResult result = ocrEngine.recognize();

            // Extract the recognized text
            String text = result.getText();

            // Guard against empty results
            if (text == null || text.isEmpty()) {
                System.out.println("[" + imagePath + "] => No text found.");
                continue;
            }

            // Step 5: Output a short preview (first 50 characters)
            System.out.println("[" + imagePath + "] => " +
                text.substring(0, Math.min(50, text.length())) + "...");
        }
    }
}
```

### Αναμενόμενο αποτέλεσμα

Αν το `doc1.png` περιέχει τη φράση “Invoice #12345 – Total $250.00”, θα δείτε κάτι όπως:

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

## Συχνές ερωτήσεις

**Q: Μπορώ να χρησιμοποιήσω αυτόν τον κώδικα με άλλες μορφές εικόνας;**  
A: Ναι. Η μηχανή OCR ανιχνεύει αυτόματα JPEG, BMP, TIFF και πολλές άλλες μορφές χωρίς αλλαγές κώδικα.

**Q: Πόσα νήματα πρέπει να εκχωρήσω για βέλτιστη απόδοση;**  
A: Ξεκινήστε με τον αριθμό των φυσικών πυρήνων CPU (π.χ., 4). Αυξήστε μόνο μετά από παρακολούθηση της χρήσης CPU και μνήμης.

**Q: Χρειάζομαι πληρωμένη άδεια για παραγωγική χρήση;**  
A: Μια πλήρης άδεια Aspose OCR αφαιρεί τα υδατογραφήματα αξιολόγησης και ξεκλειδώνει όλες τις λειτουργίες· μια προσωρινή άδεια είναι επαρκής για δοκιμές.

**Q: Τι γίνεται αν κάποια PNG επιστρέψουν κενό κείμενο;**  
A: Επαληθεύστε ότι η εικόνα έχει επαρκή αντίθεση και ότι το κείμενο δεν είναι πολύ μικρό. Η προεπεξεργασία με ενίσχυση της εικόνας μπορεί να βελτιώσει τα αποτελέσματα.

**Q: Η βιβλιοθήκη είναι ασφαλής ως προς τα νήματα;**  
A: Ναι. Η διαμόρφωση `ParallelOptions` εξασφαλίζει ασφαλή λειτουργία νήματος κατά τις πολλαπλές κλήσεις OCR.

## Συμπέρασμα

Τώρα έχετε ένα σταθερό, έτοιμο για παραγωγή πρότυπο για **extract text from PNG** χρησιμοποιώντας το Aspose OCR σε Java, και έχετε δει ακριβώς πώς να ενεργοποιήσετε την παράλληλη επεξεργασία για ταχύτητα. Τα κύρια βήματα — ρύθμιση μηχανής, διαμόρφωση παράλληλης λειτουργίας, προετοιμασία λίστας εικόνων και διαχείριση αποτελεσμάτων — καλύπτονται, καθώς και μια σειρά πρακτικών συμβουλών για να αποφύγετε κοινά προβλήματα.

Τι ακολουθεί; Δοκιμάστε να αντικαταστήσετε τη λίστα PNG με μια δυναμική σάρωση καταλόγου, να διοχετεύσετε την έξοδο OCR σε έναν δείκτη αναζήτησης όπως το Elasticsearch, ή να πειραματιστείτε με ρυθμίσεις OCR ειδικές για γλώσσες (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). Ο ουρανός είναι το όριο μόλις κυριαρχήσετε στη βασική ροή εργασίας.

Αν αντιμετωπίσατε οποιεσδήποτε ιδιομορφίες ή έχετε ιδέες για την επέκταση αυτού του tutorial, αφήστε ένα σχόλιο παρακάτω. Καλή προγραμματιστική, και απολαύστε τη μετατροπή αυτών των επίμονων εικόνων σε αναζητήσιμο κείμενο!

---

**Τελευταία ενημέρωση:** 2026-12-13  
**Δοκιμή με:** Aspose OCR 24.11 for Java  
**Συγγραφέας:** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## Σχετικά tutorials

- [Παράδειγμα Aspose Ocr Java Μετατροπή Εικόνας σε Κείμενο Γρήγορα](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Οδηγός Επεξεργασίας Batch OCR σε Java για Μετατροπή Εικόνων σε Κείμενο](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Παράδειγμα Aspose Ocr Java Εξαγωγή Κειμένου από Εικόνα με GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}