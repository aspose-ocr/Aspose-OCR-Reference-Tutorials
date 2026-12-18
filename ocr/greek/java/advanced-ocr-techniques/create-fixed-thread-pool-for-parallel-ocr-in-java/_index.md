---
category: general
date: 2026-12-18
description: Μάθετε πώς να δημιουργήσετε ένα σταθερό σύνολο νημάτων σε Java για παράλληλο
  OCR, να εξάγετε κείμενο από εικόνες γρήγορα και να ενισχύσετε την απόδοση με πολυνηματική
  επεξεργασία.
draft: false
keywords:
- create fixed thread pool java
- convert image to text java
- extract text from images java
- parallel OCR processing java
- Aspose OCR Java
lastmod: 2026-12-18
og_description: Μάθετε πώς να δημιουργήσετε ένα σταθερό σύνολο νημάτων σε Java για
  παράλληλο OCR, να εξάγετε κείμενο από εικόνες γρήγορα και να ενισχύσετε την απόδοση
  με πολυνηματική επεξεργασία.
og_image_alt: Developer guide showing Java code for parallel OCR using a fixed thread
  pool
og_title: Πώς να δημιουργήσετε σταθερό σύνολο νημάτων σε Java για παράλληλο OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create a fixed thread pool in Java for parallel OCR, extract
    text from images quickly, and boost performance with multithreaded processing.
  headline: How to create fixed thread pool in Java for parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The Java runtime and Aspose OCR are cross‑platform, so the same code
      runs unchanged on all major operating systems.
    question: Does this approach work on Windows, Linux, and macOS?
  - answer: Match the pool size to `Runtime.getRuntime().availableProcessors()`. Using
      more threads than logical cores usually yields diminishing returns due to context
      switching.
    question: How many cores can I safely use?
  - answer: Aspose OCR focuses on raster images. For PDFs, extract each page as an
      image first (e.g., with Aspose PDF) and then feed the images to the OCR pipeline.
    question: Can I process PDFs directly?
  - answer: Yes. Each `Future` can be queried with `isDone()` or you can attach a
      `CompletionService` to receive callbacks as tasks finish.
    question: Is there a way to monitor progress?
  - answer: The sample was compiled and run against Aspose OCR for Java 23.10.
    question: What version of Aspose OCR was tested?
  type: FAQPage
tags:
- Java
- OCR
- multithreading
- Aspose OCR
title: Πώς να δημιουργήσετε σταθερό σύνολο νημάτων σε Java για παράλληλο OCR
url: /el/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε σταθερό pool νημάτων στην Java για παράλληλο OCR

Αν χρειάζεστε **create fixed thread pool java** για να επιταχύνετε τις εργασίες OCR, βρίσκεστε στο σωστό μέρος. Το OCR με ένα μόνο νήμα γρήγορα γίνεται bottleneck όταν έχετε δεκάδες εικόνες προς επεξεργασία. Δημιουργώντας ένα pool εργαζόμενων νημάτων που εκτελούνται παράλληλα, μπορείτε να μειώσετε δραστικά το συνολικό χρόνο επεξεργασίας ενώ διατηρείτε τη χρήση CPU υπό έλεγχο. Αυτός ο οδηγός σας καθοδηγεί στη εξαγωγή κειμένου από εικόνες, στην αποδοτική εκτέλεση OCR και στη μετατροπή εικόνας σε κείμενο java χωρίς να υπερφορτώνετε το σύστημά σας.

## Γρήγορες απαντήσεις
- **Ποιο είναι το κύριο όφελος;** Parallel OCR μειώνει το συνολικό χρόνο επεξεργασίας περίπου κατά τον αριθμό των πυρήνων CPU που διαθέτετε.  
- **Πόσα νήματα πρέπει να χρησιμοποιήσω;** Ταιριάξτε το μέγεθος του pool με `Runtime.getRuntime().availableProcessors()`.  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή του Aspose OCR λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγή.  
- **Μπορώ να αλλάξω τη γλώσσα του OCR;** Ναι – ορίστε τη σημαία γλώσσας στο `OcrEngine` πριν καλέσετε το `recognize()`.  
- **Θα λειτουργήσει με μεγάλες εικόνες;** Το Aspose OCR διαχειρίζεται εικόνες έως 200 MB· σκεφτείτε τη μείωση κλίμακας αν φτάσετε τα όρια μνήμης.

## Τι θα δημιουργήσετε
* Διαβάζει μια λίστα διαδρομών εικόνων (PNG, JPG, TIFF, BMP).  
* **Creates a fixed thread pool** προσαρμοσμένο στον αριθμό των λογικών πυρήνων CPU.  
* Υποβάλλει μια εργασία OCR για κάθε εικόνα.  
* Συλλέγει το αναγνωρισμένο κείμενο και το εκτυπώνει στην κονσόλα.  
* Κλείνει τον executor καθαρά.

Η λύση χρησιμοποιεί μόνο απλή Java 8+ και τη βιβλιοθήκη Aspose OCR, ώστε να μπορείτε να την εκτελέσετε από οποιοδήποτε IDE ή γραμμή εντολών.

## Προαπαιτούμενα
- **Java Development Kit (JDK) 8 ή νεότερο** – το tutorial χρησιμοποιεί lambdas, που απαιτούν Java 8+.  
- **Aspose OCR for Java** – αποκτήστε το JAR από τον ιστότοπο Aspose ή προσθέστε το Maven artifact `com.aspose:aspose-ocr`.  
- Ένας φάκελος που περιέχει μερικές δείγμα εικόνων (ο κώδικας δείχνει στο `YOUR_DIRECTORY`).  
- Βασική εξοικείωση με τη σύγχρονη Java· ο οδηγός εξηγεί όλα όσα χρειάζεστε.

> *Pro tip:* Όταν χρησιμοποιείτε Maven, προσθέστε την εξάρτηση στο `pom.xml`; το IDE θα επιλύσει αυτόματα το classpath.

## Τι είναι ένα σταθερό pool νημάτων στην Java;
Ένα **fixed thread pool** είναι ένα `ExecutorService` που διατηρεί έναν προκαθορισμένο αριθμό εργαζόμενων νημάτων. Αντί να δημιουργείται νέο νήμα για κάθε εργασία, το pool επαναχρησιμοποιεί αδρανή νήματα, αποτρέποντας το πρόβλημα της «έκρηξης νημάτων», μειώνοντας το κόστος και διατηρώντας τη χρήση CPU προβλέψιμη, ενώ επιτρέπει την ουρά εργασιών όταν όλα τα νήματα είναι απασχολημένα.

## Γιατί ένα σταθερό pool νημάτων βελτιώνει την απόδοση του OCR;
Η εκτέλεση OCR παράλληλα επιτρέπει σε κάθε πυρήνα να επεξεργάζεται μια ξεχωριστή εικόνα, έτσι ο συνολικός χρόνος είναι περίπου ίσος με τον χρόνο της πιο μακράς μεμονωμένης εργασίας OCR αντί για το άθροισμα όλων των εργασιών. Για παράδειγμα, σε μηχάνημα με 8 πυρήνες που επεξεργάζεται οκτώ εικόνες των 2 δευτερολέπτων, ο συνολικός χρόνος μειώνεται από ~16 δευτερόλεπτα (διαδοχικά) σε ~2 δευτερόλεπτα (παράλληλα).

## Βήμα 1: προσθέστε τις απαιτούμενες εισαγωγές
Το πρώτο που χρειάζεστε είναι να εισάγετε τις κλάσεις που θα χρησιμοποιήσει το tutorial.  
`com.aspose.ocr.*` σας δίνει πρόσβαση στη μηχανή OCR, ενώ `java.util.concurrent.*` παρέχει τις χρήσιμες λειτουργίες του pool νημάτων.

**Definition anchor:** `OcrEngine` είναι η βασική κλάση του Aspose OCR που φορτώνει μια εικόνα, εκτελεί αναγνώριση μέσω της μεθόδου `recognize()` και παρέχει το εξαγόμενο κείμενο μέσω του `getText()`· κάθε παρουσία είναι thread‑safe όταν χρησιμοποιείται ξεχωριστά.

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;
```

* `java.util.*` – συλλογές για αποθήκευση διαδρομών εικόνων και αποτελεσμάτων.  
* `java.util.concurrent.*` – το πακέτο σύγχρονης εκτέλεσης που περιέχει `ExecutorService` και `Future`.

## Βήμα 2: ορίστε τις εικόνες προς επεξεργασία
Εδώ δημιουργούμε μια απλή λίστα διαδρομών αρχείων. Μπορείτε να αντικαταστήσετε τις σκληρά κωδικοποιημένες καταχωρήσεις με σάρωση καταλόγου αν προτιμάτε.

```java
List<String> imagePaths = Arrays.asList(
        "YOUR_DIRECTORY/image1.png",
        "YOUR_DIRECTORY/image2.jpg",
        "YOUR_DIRECTORY/image3.tif",
        "YOUR_DIRECTORY/image4.bmp"
);
```

Μη διστάσετε να προσθέσετε περισσότερες καταχωρήσεις· το pool νημάτων θα διαχειριστεί αυτόματα οποιονδήποτε αριθμό εικόνων.

## Βήμα 3: δημιουργήστε σταθερό pool νημάτων που ταιριάζει στους πυρήνες CPU
Αναζητούμε στο runtime τον αριθμό των λογικών επεξεργαστών και ζητάμε από το `Executors` να δημιουργήσει ένα pool ακριβώς αυτού του μεγέθους.

**Definition anchor:** `Executors.newFixedThreadPool(int n)` δημιουργεί και επιστρέφει ένα `ExecutorService` που διατηρεί ακριβώς `n` εργατικά νήματα, τα επαναχρησιμοποιεί για κάθε υποβληθείσα εργασία, τοποθετεί επιπλέον εργασίες σε ουρά όταν όλα τα νήματα είναι απασχολημένα, και αποτρέπει τη δημιουργία νέων νημάτων πέρα από το καθορισμένο όριο, βοηθώντας στον έλεγχο της χρήσης πόρων.

```java
int coreCount = Runtime.getRuntime().availableProcessors();
ExecutorService executor = Executors.newFixedThreadPool(coreCount);
```

* `availableProcessors()` επιστρέφει τον αριθμό λογικών πυρήνων, συμπεριλαμβανομένων των hyper‑threads.  
* Η χρήση σταθερού μεγέθους αποτρέπει το OS από υπερφόρτωση, που είναι ο ασφαλέστερος τρόπος για **run OCR** παράλληλα.

## Βήμα 4: υποβάλετε μια εργασία OCR για κάθε εικόνα
Κάθε διαδρομή εικόνας τυλίγεται σε ένα `Callable<String>` που δημιουργεί το δικό του `OcrEngine`, εκτελεί `recognize()` και επιστρέφει το ανιχνευμένο κείμενο. Η δημιουργία μιας νέας μηχανής μέσα στο lambda αποτρέπει την κοινή χρήση που δεν είναι thread‑safe.

**Definition anchor:** `Callable<V>` είναι μια λειτουργική διεπαφή που αντιπροσωπεύει μια εργασία ικανή να επιστρέψει ένα αποτέλεσμα τύπου `V` και μπορεί να ρίξει ελεγχόμενη εξαίρεση· είναι κατάλληλη για ασύγχρονες λειτουργίες όπως εργασίες OCR επειδή το αποτέλεσμα μπορεί να ανακτηθεί αργότερα μέσω ενός αντικειμένου `Future`.

```java
List<Future<String>> ocrResults = new ArrayList<>();
for (String path : imagePaths) {
    ocrResults.add(executor.submit(() -> {
        OcrEngine engine = new OcrEngine();          // fresh engine per task
        engine.setImage(ImageStream.fromFile(path));
        engine.getLanguage().setEnglish(true);
        return engine.recognize() ? engine.getText()
                                   : "Failed: " + path;
    }));
}
```

* Το lambda παραδίδεται στο pool μέσω του `submit`, το οποίο επιστρέφει ένα `Future<String>` για μετέπειτα ανάκτηση.  
* Τα αντικείμενα `Future` διατηρούν τη σειρά των αποτελεσμάτων αν επαναλάβετε τη λίστα στην ίδια σειρά.

## Βήμα 5: ανακτήστε και εμφανίστε το αναγνωρισμένο κείμενο
Αφού όλες οι εργασίες είναι στην ουρά, επαναλαμβάνουμε τη λίστα `Future` και καλούμε το `get()` για να μπλοκάρουμε μέχρι να ολοκληρωθεί κάθε εργασία OCR. Η κλήση στο `engine.getText()` εκτελεί το βήμα **convert image to text java**.

**Definition anchor:** `OcrEngine.getText()` επιστρέφει ένα `String` που περιέχει το κείμενο που αναγνωρίστηκε από την προηγούμενη επεξεργασμένη εικόνα· πρέπει να κληθεί μετά την επιτυχή ολοκλήρωση του `recognize()`, και το επιστρεφόμενο string μπορεί στη συνέχεια να εμφανιστεί ή να υποβληθεί σε περαιτέρω επεξεργασία.

```java
for (Future<String> result : ocrResults) {
    System.out.println("OCR result:\n" + result.get());
}
```

Η τυπική έξοδος της κονσόλας μοιάζει με:

```
OCR result:
Hello world!
OCR result:
Invoice #12345
Date: 2026‑04‑30
...
```

Αν ένα αρχείο δεν μπορεί να επεξεργαστεί, το μπλοκ catch εκτυπώνει μια γραμμή που ξεκινά με `Failed:` ακολουθούμενη από τη διαδρομή του αρχείου, βοηθώντας σας να εντοπίσετε γρήγορα προβληματικές εικόνες.

## Βήμα 6: καθαρίστε την υπηρεσία executor
Μην ξεχνάτε ποτέ να κλείσετε το pool· διαφορετικά η JVM μπορεί να παραμείνει ενεργή περιμένοντας μη‑υπάρχουσα εργασία. Ένα καλοσχεδιασμένο κλείσιμο επιτρέπει σε τυχόν ενεργές εργασίες OCR να ολοκληρωθούν πριν τερματιστεί η εφαρμογή.

**Definition anchor:** `ExecutorService.shutdown()` ξεκινά μια τακτοποιημένη διακοπή όπου οι προηγουμένως υποβληθείσες εργασίες εκτελούνται, αλλά δεν γίνονται αποδεκτές νέες εργασίες· η μέθοδος επιστρέφει αμέσως, και η υπηρεσία θα τερματιστεί μόλις ολοκληρωθούν όλες οι ενεργές εργασίες.

```java
executor.shutdown();
```

Για πιο αυστηρό έλεγχο μπορείτε να ακολουθήσετε το `shutdown()` με `awaitTermination` και ένα χρονικό όριο, αλλά για τις περισσότερες εντολές γραμμής εντολών ένα απλό shutdown είναι επαρκές.

## Πώς το pool νημάτων διαχειρίζεται περισσότερες εικόνες από τα νήματα;
Όταν υποβάλετε περισσότερες εργασίες από όσα νήματα υπάρχουν, οι επιπλέον εργασίες τοποθετούνται σε εσωτερική ουρά. Μόλις ένα νήμα ολοκληρώσει την τρέχουσα εργασία OCR, αυτόματα αντλεί την επόμενη εργασία από την ουρά. Αυτός ο μηχανισμός ουράς είναι ο πυρήνας της **parallel OCR processing** και εξασφαλίζει μέγιστη αξιοποίηση CPU χωρίς υπερβολική δέσμευση πόρων.

## Μπορώ να αλλάξω τη γλώσσα OCR εν κινήσει;
Ναι. Πριν καλέσετε το `engine.recognize()`, ορίστε τη σημαία της επιθυμητής γλώσσας, για παράδειγμα `engine.getLanguage().setFrench(true);`. Μπορείτε να ενεργοποιήσετε πολλαπλές γλώσσες ταυτόχρονα καλώντας διάφορους setters. Η μηχανή θα προσπαθήσει τότε να αναγνωρίσει κείμενο σε όλες τις ενεργοποιημένες γλώσσες.

## Ποιο είναι το όριο μνήμης για μεγάλες εικόνες;
Το Aspose OCR μπορεί να διαχειριστεί εικόνες έως **200 MB** ανά αρχείο χωρίς να φορτώνει ολόκληρη την εικόνα στη μνήμη, χάρη στην αρχιτεκτονική ροής του. Αν αντιμετωπίσετε `OutOfMemoryError`, σκεφτείτε να αλλάξετε το μέγεθος της εικόνας σε χαμηλότερη ανάλυση ή να αυξήσετε τη μνήμη heap της JVM με `-Xmx2g`.

## Συνηθισμένα προβλήματα και αντιμετώπιση
- **Thread starvation:** Βεβαιωθείτε ότι δεν δημιουργείτε περισσότερα νήματα από λογικούς πυρήνες· διαφορετικά το κόστος εναλλαγής περιεχομένου μπορεί να μειώσει την απόδοση.  
- **License errors:** Η δωρεάν δοκιμή λειτουργεί για έως 100 σελίδες· για παραγωγική χρήση πρέπει να εφαρμόσετε έγκυρη άδεια, διαφορετικά θα εμφανιστεί υδατογράφημα στην έξοδο.  
- **Unsupported formats:** Το Aspose OCR υποστηρίζει **100+ μορφές εικόνας**· αν λάβετε το μήνυμα “unsupported format”, ελέγξτε την επέκταση του αρχείου και σκεφτείτε τη μετατροπή σε PNG πρώτα.

## Συχνές ερωτήσεις

**Q: Λειτουργεί αυτή η προσέγγιση σε Windows, Linux και macOS;**  
A: Ναι. Το Java runtime και το Aspose OCR είναι cross‑platform, έτσι ο ίδιος κώδικας εκτελείται αμετάβλητος σε όλα τα κύρια λειτουργικά συστήματα.

**Q: Πόσους πυρήνες μπορώ να χρησιμοποιήσω με ασφάλεια;**  
A: Ταιριάξτε το μέγεθος του pool με `Runtime.getRuntime().availableProcessors()`. Η χρήση περισσότερων νημάτων από λογικούς πυρήνες συνήθως αποδίδει μειωμένα οφέλη λόγω εναλλαγής περιεχομένου.

**Q: Μπορώ να επεξεργαστώ PDFs απευθείας;**  
A: Το Aspose OCR εστιάζει σε raster εικόνες. Για PDFs, εξάγετε κάθε σελίδα ως εικόνα πρώτα (π.χ., με Aspose PDF) και μετά δώστε τις εικόνες στην αλυσίδα OCR.

**Q: Υπάρχει τρόπος παρακολούθησης προόδου;**  
A: Ναι. Κάθε `Future` μπορεί να ελεγχθεί με `isDone()` ή μπορείτε να συνδέσετε ένα `CompletionService` για να λαμβάνετε callbacks καθώς οι εργασίες ολοκληρώνονται.

**Q: Ποια έκδοση του Aspose OCR δοκιμάστηκε;**  
A: Το παράδειγμα μεταγλωττίστηκε και εκτελέστηκε με Aspose OCR for Java 23.10.

---

**Τελευταία ενημέρωση:** 2026-12-18  
**Δοκιμάστηκε με:** Aspose OCR for Java 23.10  
**Συγγραφέας:** Aspose  






```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;

public class ParallelOcrTutorial {
    public static void main(String[] args) throws Exception {
        // Step 2: Define the images to be processed
        List<String> imagePaths = Arrays.asList(
                "YOUR_DIRECTORY/image1.png",
                "YOUR_DIRECTORY/image2.jpg",
                "YOUR_DIRECTORY/image3.tif",
                "YOUR_DIRECTORY/image4.bmp"
        );

        // Step 3: Create a fixed‑size thread pool matching the CPU cores
        int coreCount = Runtime.getRuntime().availableProcessors();
        ExecutorService executor = Executors.newFixedThreadPool(coreCount);

        // Step 4: Submit an OCR task for each image
        List<Future<String>> ocrResults = new ArrayList<>();
        for (String path : imagePaths) {
            ocrResults.add(executor.submit(() -> {
                OcrEngine engine = new OcrEngine();          // fresh engine per task
                engine.setImage(ImageStream.fromFile(path));
                engine.getLanguage().setEnglish(true);
                return engine.recognize() ? engine.getText()
                                           : "Failed: " + path;
            }));
        }

        // Step 5: Retrieve and display the recognized text
        for (Future<String> result : ocrResults) {
            System.out.println("OCR result:\n" + result.get());
        }

        // Step 6: Clean up the executor service
        executor.shutdown();
    }
}
```

## Σχετικά Μαθήματα

- [Σταθερό Pool Νημάτων Java Παράλληλο OCR για PNG](/ocr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/)
- [Αναγνώριση κειμένου από εικόνα με Java OCR Παράλληλη Επεξεργασία](/ocr/java/advanced-ocr-techniques/recognize-text-from-image-with-java-ocr-parallel-processing/)
- [Παράδειγμα Aspose OCR Java Εξαγωγή κειμένου από TIFF με Παράλληλο](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-tiff-with-parallel/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}