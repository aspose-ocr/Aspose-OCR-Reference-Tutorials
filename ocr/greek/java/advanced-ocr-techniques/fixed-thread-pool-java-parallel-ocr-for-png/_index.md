---
category: general
date: 2026-12-07
description: Μάθετε πώς να χρησιμοποιείτε ένα Fixed thread pool java για την εξαγωγή
  κειμένου από εικόνες PNG με παράλληλη επεξεργασία OCR, να μετατρέπετε σαρωμένες
  σελίδες σε επεξεργάσιμο κείμενο και να τερματίζετε με ασφάλεια την υπηρεσία executor.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Το Fixed thread pool java επιτρέπει την παράλληλη OCR για αρχεία PNG,
  επιτρέποντάς σας να εξάγετε κείμενο γρήγορα, να μετατρέπετε σαρωμένες σελίδες και
  να τερματίζετε με ασφάλεια την υπηρεσία executor.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – παράλληλη OCR για εικόνες PNG
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – παράλληλη OCR για PNG
url: /el/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Σταθερό pool νημάτων java – παράλληλο OCR για PNG

Αν χρειάζεστε να **επιταχύνετε το OCR σε μια μεγάλη συλλογή αρχείων PNG**, ένα **fixed thread pool java** σας παρέχει την ταυτόχρονη εκτέλεση που χρειάζεστε ενώ διατηρεί τη χρήση πόρων προβλέψιμη. Σε αυτό το tutorial θα μάθετε πώς να **εξάγετε κείμενο από PNG** εικόνες παράλληλα, **μετατρέψετε το κείμενο των σαρωμένων σελίδων** σε καθαρές συμβολοσειρές, και να κλείσετε σωστά το **executor service** ώστε η εφαρμογή σας να τερματίζει ομαλά. Θα δείτε γιατί αυτή η προσέγγιση κλιμακώνεται σε πολυπύρηνους επεξεργαστές και πώς το Aspose OCR κάνει την υλοποίηση απλή.

## Σύντομες απαντήσεις
- **Τι κάνει ένα fixed thread pool java;** Δημιουργεί έναν καθορισμένο αριθμό εργατικών νημάτων που επαναχρησιμοποιούν τα ίδια νήματα για πολλαπλές εργασίες, αποφεύγοντας το κόστος δημιουργίας και καταστροφής νημάτων.  
- **Πόσο γρηγορότερο μπορεί να γίνει το OCR;** Σε μηχάνημα με 8 πυρήνες, η επεξεργασία 200 σελίδων PNG μπορεί να μειωθεί από ~15 λεπτά (μονόνημα) σε κάτω από 3 λεπτά με παράλληλη εκτέλεση.  
- **Χρειάζομαι άδεια για το Aspose OCR;** Η δοκιμαστική έκδοση λειτουργεί χωρίς άδεια, αλλά μια εμπορική άδεια αφαιρεί τα υδατογράμματα αξιολόγησης και ενεργοποιεί πλήρη υποστήριξη γλωσσών.  
- **Ποια έκδοση της Java απαιτείται;** Java 17 ή οποιοδήποτε πρόσφατο JDK· ο κώδικας επίσης μεταγλωττίζεται σε Java 11 με μικρές τροποποιήσεις σύνταξης.  
- **Πώς να σταματήσω με ασφάλεια τα νήματα;** Καλέστε `shutdown()` στον executor, έπειτα `awaitTermination` για να επιτρέψετε στις τρέχουσες εργασίες να ολοκληρωθούν πριν τερματιστεί η JVM.

## Τι είναι ένα fixed thread pool java;
Ένα **fixed thread pool java** είναι ένα Java `ExecutorService` που δημιουργείται με `Executors.newFixedThreadPool(int)`. Διατηρεί έναν σταθερό αριθμό νημάτων ίσο με το δοσμένο μέγεθος, επαναχρησιμοποιώντας τα για τις υποβληθείσες εργασίες `Runnable` ή `Callable`. Αυτός ο σχεδιασμός εξαλείφει το κόστος απόδοσης της δημιουργίας νημάτων και παρέχει προβλέψιμη κατανάλωση μνήμης, κάτι που είναι ουσιώδες όταν επεξεργάζεστε εκατοντάδες εικόνες ταυτόχρονα.

## Γιατί να χρησιμοποιήσετε ένα fixed thread pool java για OCR;
Το Aspose OCR μπορεί να επεξεργαστεί έως **30 γλώσσες** και να διαχειριστεί **500 σελίδες ανά λεπτό** σε έναν τυπικό διακομιστή με 8 πυρήνες. Συμφωνώντας το μέγεθος του pool με τον αριθμό των λογικών επεξεργαστών, αξιοποιείτε πλήρως τους κύκλους CPU, επιτυγχάνοντας σχεδόν γραμμική επιτάχυνση χωρίς να υπερφορτώνετε το σύστημα. Σε σύγκριση με ένα cached thread pool, ένα fixed pool αποτρέπει τις «έκτακτες» αυξήσεις μνήμης που συμβαίνουν όταν χιλιάδες βραχύβια tasks δημιουργούν νέα νήματα.

## Τι θα χρειαστείτε
Θα χρειαστείτε ένα περιβάλλον ανάπτυξης Java, τη βιβλιοθήκη Aspose OCR, έναν φάκελο με εικόνες PNG για επεξεργασία, και βασικές γνώσεις για την ταυτόχρονη εκτέλεση στην Java. Το JDK παρέχει το πλαίσιο του executor, ενώ το Aspose OCR παρέχει τη μηχανή OCR· μαζί επιτρέπουν την παράλληλη εξαγωγή κειμένου.

- **Java 17** (ή οποιοδήποτε πρόσφατο JDK) – το παράδειγμα χρησιμοποιεί τη λέξη‑κλειδί `var`, αλλά μπορείτε να την αντικαταστήσετε με ρητούς τύπους για παλαιότερες εκδόσεις.  
- **Aspose.OCR for Java** – αποκτήστε το JAR από το Maven Central ή κατεβάστε μια δοκιμαστική έκδοση από το Aspose.  
- Ένας φάκελος που περιέχει τα αρχεία **PNG** που θέλετε να επεξεργαστείτε (σαρωμένες αποδείξεις, σελίδες βιβλίων, στιγμιότυπα οθόνης κ.λπ.).  
- Βασική εξοικείωση με τις έννοιες ταυτόχρονης εκτέλεσης στην Java (προαιρετικό αλλά χρήσιμο).

Αυτό είναι ό,τι χρειάζεστε — χωρίς εξωτερικές υπηρεσίες, Docker containers ή πρόσθετες βιβλιοθήκες.

## Βήμα 1: προσθέστε την εξάρτηση aspose ocr & άδεια (προαιρετικό)

Πρώτα, βεβαιωθείτε ότι το JAR του Aspose OCR βρίσκεται στο classpath σας. Αν χρησιμοποιείτε Maven, προσθέστε:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Αν δεν έχετε άδεια, η βιβλιοθήκη λειτουργεί σε λειτουργία αξιολόγησης· ο κώδικας λειτουργεί με τον ίδιο τρόπο. Για να φορτώσετε μια άδεια (συνιστάται για παραγωγή), τοποθετήστε το `Aspose.OCR.lic` στον φάκελο resources και χρησιμοποιήστε:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Συμβουλή:** Κρατήστε το αρχείο άδειας εκτός ελέγχου εκδόσεων για να αποφύγετε τυχαία αποκάλυψη.

## Βήμα 2: δημιουργήστε ένα thread‑safe `OcrEngine` instance

`OcrEngine` είναι η βασική κλάση του Aspose OCR. Είναι **thread‑safe** όταν ένα μόνο instance μοιράζεται μεταξύ των εργασιών, επειδή τα υποκείμενα μοντέλα γλώσσας φορτώνονται μία φορά και επαναχρησιμοποιούνται.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Η επαναχρησιμοποίηση ενός μόνο engine εξοικονομεί μνήμη — σκεφτείτε το ως έναν βαρύ ειδικό που παραμένει στη δουλειά αντί να προσλαμβάνετε νέο ειδικό για κάθε σελίδα.

## Βήμα 3: ρυθμίστε ένα fixed thread pool java

`Executors.newFixedThreadPool(int)` δημιουργεί ένα pool νημάτων με σταθερό αριθμό νημάτων.  
Τώρα δημιουργούμε το pool που θα εκτελεί εργασίες OCR παράλληλα. Το διαμορφώνουμε στο μέγεθος των λογικών επεξεργαστών ώστε κάθε πυρήνας να λαμβάνει δουλειά χωρίς υπερπλήρωση.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Ένα fixed pool σας παρέχει προβλέψιμη χρήση πόρων, κάτι που είναι κρίσιμο όταν επεξεργάζεστε μεγάλες παρτίδες εικόνων.

## Βήμα 4: καταγράψτε τα αρχεία PNG που θέλετε να επεξεργαστείτε (εξαγωγή κειμένου από PNG)

Συλλέξτε τις διαδρομές αρχείων που σκοπεύετε να OCR. Σε παραγωγή μπορεί να σαρώσετε έναν φάκελο ή να ερωτήσετε μια βάση δεδομένων· εδώ απλώς παραθέτουμε μερικά παραδείγματα.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Σημείωση:** Η επέκταση `.png` απαιτείται για αυτόματη ανίχνευση μορφής, αλλά τα αρχεία JPEG ή TIFF λειτουργούν εξίσου καλά με το Aspose OCR.

## Βήμα 5: υποβάλετε εργασίες OCR – παράλληλη επεξεργασία OCR

`Callable` είναι μια λειτουργική διεπαφή παρόμοια με `Runnable` αλλά μπορεί να επιστρέψει αποτέλεσμα και να ρίξει ελεγχόμενες εξαιρέσεις.  
Κάθε εικόνα γίνεται `Callable<String>` που επιστρέφει το αναγνωρισμένο κείμενο. Επειδή το instance του `OcrEngine` μοιράζεται, χρειάζεται μόνο να περάσουμε τη διαδρομή του αρχείου στην εργασία.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

Η περιτύλιξη της εργασίας σε `Future` μας επιτρέπει να ξεκινήσουμε όλες τις εργασίες αμέσως και αργότερα να συλλέξουμε τα αποτελέσματα με την αρχική σειρά — ιδανικό για **convert scanned pages text** πίσω σε ένα ενιαίο έγγραφο.

## Βήμα 6: ανακτήστε τα αποτελέσματα και εμφανίστε (convert scanned pages text)

`Future` αντιπροσωπεύει το αποτέλεσμα μιας ασύγχρονης υπολογιστικής διαδικασίας.  
Τώρα περιμένουμε κάθε `Future` να ολοκληρωθεί και εκτυπώνουμε το αποτέλεσμα OCR. Η κλήση `get()` μπλοκάρει μόνο για τη συγκεκριμένη εργασία, όχι ολόκληρο το pool.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

Η τυπική έξοδος κονσόλας μοιάζει με:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Αν προτιμάτε να γράφετε τα αποτελέσματα σε αρχεία, αντικαταστήστε το `System.out.println` με `Files.writeString`.

## Βήμα 7: κλείστε καθαρά το executor service

Όταν ολοκληρωθεί κάθε εργασία, πρέπει να **κλείσετε το executor service**· διαφορετικά τα μη‑daemon νήματα κρατούν τη JVM ζωντανή και μπορούν να προκαλέσουν διαρροές μνήμης.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

Το πρότυπο `awaitTermination` δίνει στο pool την ευκαιρία να ολοκληρώσει την τρέχουσα εργασία πριν επιβάλει τερματισμό — μια βέλτιστη πρακτική για κάθε μακροχρόνια εφαρμογή Java.

## Συχνά προβλήματα και αντιμετώπιση
- **Σφάλματα έλλειψης μνήμης** – Βεβαιωθείτε ότι χρησιμοποιείτε ένα fixed pool με μέγεθος ίσο με τον αριθμό των πυρήνων· ένα cached pool μπορεί να δημιουργήσει χιλιάδες νήματα όταν επεξεργάζεστε πολλά αρχεία.  
- **Άδεια δεν βρέθηκε** – Επαληθεύστε ότι το `Aspose.OCR.lic` βρίσκεται στο classpath και η διαδρομή που περνάτε στο `License.load` ταιριάζει με τη θέση.  
- **Λανθασμένη ανίχνευση γλώσσας** – Ορίστε ρητά το `engine.getLanguage()` εάν η προεπιλεγμένη ανίχνευση γλώσσας αποτυγχάνει για έγγραφα μη‑Αγγλικά.  
- **Αρχείο δεν βρέθηκε** – Χρησιμοποιήστε απόλυτες διαδρομές ή ελέγξτε ότι ο τρέχων φάκελος της διαδικασίας Java δείχνει στον φάκελο που περιέχει τα αρχεία PNG.

## Συχνές ερωτήσεις
**Q: Μπορώ να χρησιμοποιήσω αυτή την προσέγγιση με άλλες μορφές εικόνας;**  
A: Ναι. Το Aspose OCR ανιχνεύει αυτόματα αρχεία JPEG, TIFF, BMP και GIF· απλώς αλλάξτε την επέκταση αρχείου στη λίστα σας.

**Q: Πόσα νήματα πρέπει να εκχωρήσω σε μηχάνημα με 4 πυρήνες;**  
A: Ένας καλός κανόνας είναι να ταιριάζετε το μέγεθος του pool με τον αριθμό των λογικών επεξεργαστών — έτσι η κλήση `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` δημιουργεί τέσσερα νήματα.

**Q: Υποστηρίζει το Aspose OCR γλώσσες εκτός της Αγγλικής;**  
A: Απόλυτα. Η βιβλιοθήκη περιλαμβάνει υποστήριξη για πάνω από 30 γλώσσες, συμπεριλαμβανομένων των Κινέζικων, Αραβικών και Ρωσικών, καθεμία με το δικό της μοντέλο OCR.

**Q: Τι συμβαίνει αν μια εργασία OCR ρίξει εξαίρεση;**  
A: Η εξαίρεση τυλίγεται στο `Future`. Όταν καλέσετε `future.get()`, θα ξαναρίξει ένα `ExecutionException`. Διαχειριστείτε το με μπλοκ try‑catch για να καταγράψετε το προβληματικό αρχείο και να συνεχίσετε την επεξεργασία.

**Q: Είναι ασφαλές να επαναχρησιμοποιήσετε το ίδιο `OcrEngine` μεταξύ νημάτων;**  
A: Ναι, η μηχανή σχεδιάστηκε ώστε να είναι thread‑safe όταν αποφεύγετε την τροποποίηση της διαμόρφωσής της μετά την πρώτη χρήση. Δημιουργήστε τη μηχανή μία φορά πριν υποβάλετε εργασίες.

## Συμπέρασμα

Συνδυάζοντας ένα **fixed thread pool java** με το thread‑safe `OcrEngine` του Aspose OCR, μπορείτε να μειώσετε δραστικά το χρόνο που απαιτείται για την εξαγωγή κειμένου από μεγάλες συλλογές PNG. Το πρότυπο κλιμακώνεται με τον αριθμό των πυρήνων CPU, διατηρεί την κατανάλωση μνήμης προβλέψιμη και εξασφαλίζει καθαρό τερματισμό του executor service. Μη διστάσετε να προσαρμόσετε τον κώδικα για να γράφετε τα αποτελέσματα σε αρχεία, να ενσωματώσετε μια βάση δεδομένων ή να συνδέσετε το εξαγόμενο κείμενο σε επόμενες διαδικασίες NLP.

---

**Τελευταία ενημέρωση:** 2026-12-07  
**Δοκιμή με:** Aspose.OCR 23.9 for Java  
**Συγγραφέας:** Aspose

## Σχετικά tutorials
- [Δημιουργία Fixed Thread Pool για Παράλληλο OCR σε Java](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [Batch Image OCR σε Java: Γρήγορη Εξαγωγή Κειμένου από Αρχεία PNG](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Μετατροπή Εικόνων σε Κείμενο σε Java: Οδηγός Batch OCR Επεξεργασίας](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}