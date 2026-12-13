---
category: general
date: 2026-12-13
description: Εξαγωγή κειμένου από εικόνα Java με Aspose OCR. Αυτός ο οδηγός δείχνει
  πώς να φορτώσετε μια εικόνα για OCR και σας καθοδηγεί μέσα από ένα tutorial OCR
  Java.
draft: false
keywords:
- extract text from image
- load image for ocr
- java ocr tutorial
- aspose ocr java
- multilingual ocr java
lastmod: 2026-12-13
og_description: Εξαγωγή κειμένου χρησιμοποιώντας Aspose OCR σε Java. Ακολουθήστε αυτό
  το σύντομο tutorial για να φορτώσετε μια εικόνα, να επιλέξετε τη σωστή γλώσσα, να
  εκτελέσετε τη μηχανή OCR και να λάβετε αξιόπιστο κείμενο—όλα σε λιγότερο από 30
  γραμμές κώδικα.
og_image_alt: 'Developer guide: extract text from image using Aspose OCR in Java'
og_title: Εξαγωγή κειμένου από εικόνα – Java OCR tutorial με Aspose
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Extract text from image java with Aspose OCR. This guide shows how
    to load image for OCR and walk you through a java ocr tutorial.
  headline: Extract Text from Image Java – Complete OCR Guide
  type: TechArticle
- questions:
  - answer: Aspose OCR for Java.
    question: What library handles OCR in Java?
  - answer: About 30 lines total, including setup.
    question: How many lines of code are needed?
  - answer: Java 8+ (Java 17 recommended).
    question: Which Java version is required?
  - answer: Yes – over 60 languages, including Malayalam and Hindi.
    question: Can I process non‑Latin scripts?
  - answer: No, the API is pure Java.
    question: Do I need native dependencies?
  type: FAQPage
tags:
- OCR
- Java
- Aspose
- image processing
- text extraction
title: Εξαγωγή κειμένου από εικόνα Java – Πλήρης οδηγός OCR
url: /el/java/advanced-ocr-techniques/extract-text-from-image-java-complete-ocr-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Εξαγωγή κειμένου από εικόνα Java – Πλήρης Οδηγός OCR

Έχετε ποτέ χρειαστεί να **εξάγετε κείμενο από εικόνα** αλλά δεν ήσασταν σίγουροι ποια βιβλιοθήκη να επιλέξετε; Δεν είστε μόνοι—πολλοί προγραμματιστές αντιμετωπίζουν αυτό το πρόβλημα όταν προσπαθούν για πρώτη φορά να διαβάσουν Malayalam, Hindi ή οποιοδήποτε μη‑λατινικό σύστημα γραφής από μια εικόνα. Τα καλά νέα; Με το Aspose OCR μπορείτε να το κάνετε σε λίγες γραμμές, και αυτό το **java ocr tutorial** θα σας δείξει ακριβώς πώς.

Σε αυτό το **java ocr tutorial** θα φορτώσουμε μια εικόνα για OCR, θα καθορίσουμε τη γλώσσα, θα εκτελέσουμε την αναγνώριση και θα εκτυπώσουμε τα αποτελέσματα. Στο τέλος θα έχετε ένα εκτελέσιμο πρόγραμμα που εξάγει κείμενο από οποιαδήποτε εικόνα του δείξετε, είτε είναι σκαναρισμένο τιμολόγιο είτε χειρόγραφη σημείωση.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη διαχειρίζεται το OCR σε Java;** Aspose OCR for Java.  
- **Πόσες γραμμές κώδικα χρειάζονται;** Περίπου 30 γραμμές συνολικά, συμπεριλαμβανομένης της ρύθμισης.  
- **Ποια έκδοση Java απαιτείται;** Java 8+ (Java 17 recommended).  
- **Μπορώ να επεξεργαστώ μη‑λατινικά σενάρια;** Ναι – πάνω από 60 γλώσσες, συμπεριλαμβανομένων των Malayalam και Hindi.  
- **Χρειάζομαι εγγενείς εξαρτήσεις;** No, the API is pure Java.

## Τι είναι η εξαγωγή κειμένου από εικόνα;
Η φράση “extract text from image” αναφέρεται στην οπτική αναγνώριση χαρακτήρων (OCR), μια τεχνολογία που μετατρέπει το οπτικό κείμενο σε εικόνες σε επεξεργάσιμες, αναζητήσιμες συμβολοσειρές. Το OCR λειτουργεί αναλύοντας μοτίβα εικονοστοιχείων, ταιριάζοντάς τα με εκπαιδευμένα μοντέλα χαρακτήρων και εξάγοντας τους αναγνωρισμένους χαρακτήρες ως απλό κείμενο που μπορεί να αποθηκευτεί, να αναζητηθεί ή να υποστεί περαιτέρω επεξεργασία από εφαρμογές.

## Γιατί να χρησιμοποιήσετε το Aspose OCR για Java;
Το Aspose OCR υποστηρίζει **50+ μορφές εισόδου** (PNG, JPEG, BMP, TIFF, PDF) και μπορεί να χειριστεί **έγγραφα με εκατοντάδες σελίδες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας **>95 % ακρίβεια** σε καθαρές σκαναρισμένες εικόνες όταν έχει οριστεί ο σωστός κωδικός γλώσσας. Παρέχει επίσης βαθμολογίες εμπιστοσύνης, δεδομένα πλαισίων περιορισμού και λειτουργεί εξ ολοκλήρου σε Java, ώστε να αποφύγετε προβλήματα με εγγενείς βιβλιοθήκες και να το ενσωματώσετε απευθείας σε οποιοδήποτε backend ή desktop εφαρμογή Java.

## Πώς να ρυθμίσετε το έργο για εξαγωγή κειμένου από εικόνα σε Java;
Πρώτα, δημιουργήστε ένα νέο έργο Maven (ή έναν απλό φάκελο αν προτιμάτε). Προσθέστε την εξάρτηση Aspose OCR στο `pom.xml`. Αυτό το βήμα εξασφαλίζει ότι ο μεταγλωττιστής μπορεί να εντοπίσει τις κλάσεις OCR και ότι το runtime θα έχει τα απαραίτητα JARs στο classpath. Μετά την ενημέρωση του `pom.xml`, εκτελέστε `mvn clean install` για να κατεβάσετε την εξάρτηση και να επαληθεύσετε ότι το έργο χτίζει επιτυχώς.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version> <!-- check for the latest version -->
</dependency>
```

> **Pro tip:** Αν δεν χρησιμοποιείτε Maven, απλώς τοποθετήστε το `aspose-ocr-23.10.jar` στο classpath σας και θα είστε έτοιμοι.

Τώρα δημιουργήστε μια κλάση Java με όνομα `LanguageOcrExample`. Το σκελετό φαίνεται ως εξής:

```java
import com.aspose.ocr.*;

public class LanguageOcrExample {
    public static void main(String[] args) throws Exception {
        // code will go here
    }
}
```

## Πώς φορτώνει η μηχανή OCR μια εικόνα για OCR;
Η μέθοδος `setImage` λέει στη μηχανή OCR ποια εικόνα πρέπει να αναλύσει. Δέχεται διαδρομή αρχείου, `java.io.InputStream` ή URL. Εδώ θα το κρατήσουμε απλό και θα χρησιμοποιήσουμε διαδρομή αρχείου, που είναι το πιο κοινό σενάριο όταν επεξεργαζόμαστε τοπικά αρχεία σε διακομιστή ή σταθμό εργασίας.

```java
ocrEngine.setImage("path/to/your/image.png");
```

> **Why this matters:** `setImage` δέχεται πολλές μορφές (PNG, JPEG, BMP, TIFF). Αν τροφοδοτήσετε ένα κατεστραμμένο αρχείο, η μηχανή θα ρίξει εξαίρεση, γι' αυτό πάντα επαληθεύετε πρώτα τη διαδρομή.

## Πώς μπορώ να καθορίσω τη γλώσσα για καλύτερη ακρίβεια;
Το Aspose OCR υποστηρίζει πάνω από 60 γλώσσες. Κάθε γλώσσα έχει κωδικό ISO‑639‑1. Για το Malayalam, ο κωδικός είναι `"ml"`. Ο καθορισμός της γλώσσας ρητά βελτιώνει την ικανότητα του μοντέλου OCR να αναγνωρίζει σωστά χαρακτήρες, ειδικά για συστήματα γραφής με πολύπλογα γλύφη.

```java
ocrEngine.setLanguage(OcrLanguage.fromCode("ml"));
```

`setLanguage` ορίζει το μοντέλο γλώσσας που χρησιμοποιεί η μηχανή OCR, επιτρέποντάς της να εφαρμόσει ειδικές για το σύστημα γραφής ευρετικές κατά την αναγνώριση.

## Πώς να εκτελέσω τη μηχανή OCR και να εξάγω το κείμενο;
Η μέθοδος `recognize` εκτελεί τον αλγόριθμο OCR και επιστρέφει ένα αντικείμενο `OcrResult`. Αυτό το αντικείμενο περιέχει το απλό κείμενο, τις βαθμολογίες εμπιστοσύνης και ακόμη και τα πλαίσια περιορισμού αν τα χρειάζεστε αργότερα.

```java
OcrResult result = ocrEngine.recognize();
```

`recognize` εκτελεί τη βασική διαδικασία OCR και παράγει το τελικό κειμενικό αποτέλεσμα, το οποίο μπορείτε στη συνέχεια να ερωτήσετε για πρόσθετα μεταδεδομένα.

## Πώς μπορώ να εμφανίσω τη ανιχνευμένη γλώσσα και το εξαγόμενο κείμενο;
Μετά την αναγνώριση, μπορείτε να ανακτήσετε τη ανιχνευμένη γλώσσα (αν χρησιμοποιήθηκε αυτόματη ανίχνευση) και το εξαγόμενο κείμενο μέσω των getters του αντικειμένου αποτελέσματος. Αυτό το βήμα ολοκληρώνει τη ροή **extract text from image** και σας επιτρέπει να εμφανίσετε ή να αποθηκεύσετε τις πληροφορίες όπως χρειάζεται.

```java
System.out.println("Detected language: " + result.getLanguage());
System.out.println("Extracted text:");
System.out.println(result.getText());
```

`getText` επιστρέφει τη συμβολοσειρά που η μηχανή OCR αναγνώρισε από την εικόνα, ενώ `getLanguage` αναφέρει τον κωδικό γλώσσας που εφαρμόστηκε κατά την επεξεργασία.

### Αναμενόμενο αποτέλεσμα

Υποθέτοντας ότι το `malayalam-sample.png` περιέχει τη φράση “സ്വാഗതം”, θα πρέπει να δείτε κάτι όπως:

```
Detected language: Malayalam
സ്വാഗതം
```

Αν η εικόνα περιέχει πολλές γραμμές, θα εμφανιστούν χωρισμένες με χαρακτήρες νέας γραμμής στην έξοδο της κονσόλας.

## Πλήρες λειτουργικό παράδειγμα

Συνδυάζοντας όλα τα παραπάνω, εδώ είναι το πλήρες, έτοιμο‑για‑εκτέλεση πρόγραμμα. Αντιγράψτε‑και‑επικολλήστε το στο `LanguageOcrExample.java`, προσαρμόστε τη διαδρομή της εικόνας και τρέξτε το.

```java
import com.aspose.ocr.*;

public class LanguageOcrExample {
    public static void main(String[] args) throws Exception {
        // Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Load the image that contains the text to recognize
        ocrEngine.setImage("YOUR_DIRECTORY/malayalam-sample.png"); // <-- change this

        // Specify the language (Malayalam) using its ISO code "ml"
        OcrLanguage malayalamLanguage = OcrLanguage.fromCode("ml");
        ocrEngine.setLanguage(malayalamLanguage);

        // Perform the OCR operation
        OcrResult ocrResult = ocrEngine.recognize();

        // Display the detected language and the extracted text
        System.out.println("Detected language: " + malayalamLanguage.getName());
        System.out.println(ocrResult.getText());
    }
}
```

> **Note:** Ο παραπάνω κώδικας είναι πλήρως αυτόνομος. Δεν απαιτούνται εξωτερικά αρχεία ρυθμίσεων, καθιστώντας τον ιδανικό για γρήγορα πρωτότυπα ή μονάδες δοκιμών.

## Συχνές ερωτήσεις & συμβουλές (FAQ)

### Μπορώ να εξάγω κείμενο από σελίδα PDF αντί για εικόνα;
Απόλυτα. Μετατρέψτε τη σελίδα PDF σε εικόνα (π.χ., χρησιμοποιώντας Aspose.PDF) και στη συνέχεια δώστε αυτήν την εικόνα στη μηχανή OCR. Η ροή εργασίας παραμένει η ίδια.

### Τι κάνω αν χρειάζεται να επεξεργαστώ μια δέσμη εικόνων;
Τυλίξτε το απόσπασμα σε βρόχο, αλλάξτε το `setImage` για κάθε αρχείο και συλλέξτε τα αποτελέσματα σε λίστα ή γράψτε τα σε CSV. Η επαναχρησιμοποίηση του ίδιου αντικειμένου `OcrEngine` βελτιώνει την απόδοση.

### Πώς μπορώ να βελτιώσω την ακρίβεια για θορυβώδεις σάρωση;
- Αυξήστε το DPI της πηγαίας εικόνας (300 dpi είναι ένα καλό σημείο εκκίνησης).
- Εφαρμόστε βασική προεπεξεργασία (αντίθεση‑stretch, δυαδικοποίηση) χρησιμοποιώντας βιβλιοθήκες όπως το OpenCV πριν παραδώσετε την εικόνα στο Aspose OCR.
- Χρησιμοποιήστε τον σωστό κωδικό γλώσσας· η μηχανή προσαρμόζει τα μοντέλα χαρακτήρων ανάλογα.

### Υπάρχει τρόπος να λάβω βαθμολογίες εμπιστοσύνης ανά γραμμή;
Ναι. `ocrResult.getConfidence()` επιστρέφει μια συνολική βαθμολογία εμπιστοσύνης. Για δεδομένα ανά γραμμή, εξετάστε το `ocrResult.getSegments()` που παρέχει πλαίσια περιορισμού και βαθμολογίες για κάθε τμήμα κειμένου.

## Επέκταση του java ocr tutorial

Τώρα που έχετε κατακτήσει τα βασικά, σκεφτείτε τα επόμενα βήματα:

- **Multi‑language detection:** Περνάτε έναν πίνακα αντικειμένων `OcrLanguage` στη `ocrEngine.setLanguage` ώστε η μηχανή να επιλέξει την καλύτερη αντιστοιχία.
- **Export to JSON:** Σειριοποιήστε το `ocrResult` χρησιμοποιώντας μια βιβλιοθήκη όπως το Jackson για επεξεργασία downstream.
- **Integrate with Spring Boot:** Εκθέστε ένα HTTP endpoint που δέχεται μεταφορτώσεις εικόνας και επιστρέφει το εξαγόμενο κείμενο—ιδανικό για δημιουργία μικροϋπηρεσίας.

Κάθε μία από αυτές τις επεκτάσεις βασίζεται άμεσα στην κεντρική τεχνική **extract text from image** που μόλις μάθατε.

## Συμπέρασμα

Διασχίσαμε ένα **java ocr tutorial** που δείχνει πώς να **εξάγετε κείμενο από εικόνα** χρησιμοποιώντας το Aspose OCR, από τη φόρτωση της εικόνας μέχρι την εκτύπωση του αναγνωρισμένου κειμένου. Το πλήρες παράδειγμα είναι μόνο περίπου 30 γραμμές, όμως διαχειρίζεται την επιλογή γλώσσας, την πιθανή αποτυχία φόρτωσης εικόνας και την έξοδο αποτελεσμάτων.

Δοκιμάστε το με διαφορετικές γλώσσες, δοκιμάστε επεξεργασία δέσμης ή ενσωματώστε το σε μια web υπηρεσία—ό,τι και αν επιλέξετε, έχετε τώρα μια σταθερή βάση για οποιοδήποτε OCR‑σχετικό έργο Java.

---

![παράδειγμα εξαγωγής κειμένου από εικόνα java](/images/ocr-sample.png "παράδειγμα εξαγωγής κειμένου από εικόνα java")  
[παράδειγμα εξαγωγής κειμένου από εικόνα java](/images/ocr-sample.png "παράδειγμα εξαγωγής κειμένου από εικόνα java")

*Καλό προγραμματισμό! Αν αντιμετωπίσετε οποιοδήποτε πρόβλημα, μη διστάσετε να αφήσετε ένα σχόλιο παρακάτω.*

**Τελευταία ενημέρωση:** 2026-12-13  
**Δοκιμή με:** Aspose.OCR 23.10 for Java  
**Συγγραφέας:** Aspose  






```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version> <!-- check for the latest version -->
</dependency>
```

```java
// Step 2: Load the image that contains the text to recognize
OcrEngine ocrEngine = new OcrEngine();
ocrEngine.setImage("YOUR_DIRECTORY/malayalam-sample.png"); // replace with your actual path
```

```java
// Step 3: Specify the language (Malayalam) using its ISO code "ml"
OcrLanguage malayalamLanguage = OcrLanguage.fromCode("ml");
ocrEngine.setLanguage(malayalamLanguage);
```

```java
// Step 4: Perform the OCR operation
OcrResult ocrResult = ocrEngine.recognize();
```

```java
// Step 5: Display the detected language and the extracted text
System.out.println("Detected language: " + malayalamLanguage.getName());
System.out.println(ocrResult.getText());
```

## Σχετικά Μαθήματα

- [Παράδειγμα Aspose Ocr Java Εξαγωγή Κειμένου από Εικόνα με GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)
- [Ανίχνευση Γλώσσας Εικόνας με Aspose Ocr Java Tutorial](/ocr/java/advanced-ocr-techniques/detect-language-image-with-aspose-ocr-java-tutorial/)
- [Εξαγωγή Κειμένου από Φόρμα με Aspose Ocr Java Πλήρης Οδηγός](/ocr/java/advanced-ocr-techniques/extract-text-from-form-with-aspose-ocr-java-complete-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}