---
category: general
date: 2026-12-18
description: Εκτελέστε OCR σε εικόνα χρησιμοποιώντας το Aspose.OCR σε C#. Μάθετε πώς
  να εξάγετε κείμενο από εικόνα, να μετατρέπετε την εικόνα σε κείμενο και να αναγνωρίζετε
  κείμενο από αρχεία PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: el
lastmod: 2026-12-18
og_description: Εκτελέστε OCR σε εικόνα χρησιμοποιώντας το Aspose.OCR σε C#. Αυτό
  το σεμινάριο σας δείχνει πώς να εξάγετε κείμενο από εικόνα, να μετατρέψετε την εικόνα
  σε κείμενο και να διαβάσετε κείμενο από αρχεία PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Εκτελέστε OCR σε εικόνα με το Aspose.OCR – βήμα‑βήμα οδηγός C#
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: Εκτέλεση OCR σε εικόνα με το Aspose.OCR σε C# – πλήρης οδηγός
url: /el/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Εκτέλεση OCR σε εικόνα με Aspose.OCR σε C# – πλήρης οδηγός

Αν χρειάζεστε **εκτέλεση OCR σε εικόνα** σε αρχεία .NET, αυτός ο οδηγός σας παρέχει μια έτοιμη λύση. Χρησιμοποιώντας το Aspose.OCR μπορείτε να **εξάγετε κείμενο από εικόνα**, **μετατρέψετε εικόνα σε κείμενο**, και **αναγνωρίσετε κείμενο από PNG** πόρους με μόνο λίγες γραμμές κώδικα C#.

Θα δείτε ένα πλήρες, ολοκληρωμένο παράδειγμα που φορτώνει ένα μοντέλο γλώσσας κυριλλικού, τροφοδοτεί μια εικόνα PNG στη μηχανή και εκτυπώνει τη αναγνωρισμένη συμβολοσειρά στην κονσόλα. Χωρίς εξωτερικές υπηρεσίες, χωρίς κρυφή διαμόρφωση — μόνο ο κώδικας που μπορείτε να αντιγράψετε, επικολλήσετε και εκτελέσετε.

Στο τέλος του tutorial θα μπορείτε να **διαβάζετε κείμενο από εικόνα** αρχεία οποιασδήποτε υποστηριζόμενης μορφής και να ενσωματώσετε το αποτέλεσμα στις δικές σας εφαρμογές.

---

## Τι θα χρειαστείτε

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Το Aspose.OCR στοχεύει στο .NET Standard 2.0+, έτσι το .NET 6+ προσφέρει την καλύτερη εμπειρία χρόνου εκτέλεσης |
| Visual Studio 2022 (or any C# IDE) | Για τη μεταγλώττιση και αποσφαλμάτωση του δείγματος |
| Aspose.OCR NuGet package | Παρέχει την κλάση `OcrEngine` και υποστήριξη γλωσσών |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Δείχνει **αναγνώριση κειμένου από PNG** και **διάβασμα κειμένου από εικόνα** |

Εγκαταστήστε το πακέτο από τη γραμμή εντολών:

```bash
dotnet add package Aspose.OCR
```

## Βήμα 1 – δημιουργία και διαμόρφωση της μηχανής OCR

Το πρώτο βήμα είναι η δημιουργία μιας στιγμής της μηχανής OCR. Αυτό το αντικείμενο διαχειρίζεται όλη τη διαμόρφωση που απαιτείται για την αναγνώριση, όπως η επιλογή γλώσσας και η διαχείριση εικόνας.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Συμβουλή:** Αν σκοπεύετε να επεξεργαστείτε πολλές εικόνες σε βρόχο, διατηρήστε την ίδια παρουσία `OcrEngine` και αλλάξτε μόνο την ιδιότητα `Image` μεταξύ των κλήσεων. Αυτό αποφεύγει το κόστος επαναφόρτωσης των δεδομένων γλώσσας επανειλημμένα.

## Βήμα 2 – επιλογή του μοντέλου γλώσσας

Το Aspose.OCR υποστηρίζει πάνω από 60 γλώσσες. Για να επιτύχετε ακριβή αποτελέσματα πρέπει να ενημερώσετε τη μηχανή ποια γλώσσα(ες) αναμένει. Το σύγχρονο API χρησιμοποιεί την ιδιότητα `Language` αντί για ξεχωριστή μέθοδο `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Αν η εικόνα περιέχει πολλαπλές γλώσσες, ορίστε τη γλώσσα που καλύπτει την πλειοψηφία των χαρακτήρων· το Aspose.OCR μπορεί να διαχειριστεί αυτόματα μεικτά σενάρια.

## Βήμα 3 – φόρτωση της πηγαίας εικόνας

Η μηχανή OCR λειτουργεί με την κλάση `Image` που παρέχεται από το Aspose.OCR. Μπορείτε να φορτώσετε JPEG, BMP, PNG, TIFF και πολλές άλλες μορφές. Εδώ φορτώνουμε ένα αρχείο PNG που βρίσκεται στο φάκελο `Resources` του έργου.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Συνηθισμένο σφάλμα:** Η παράλειψη του σωστού σχετικού μονοπατιού οδηγεί σε `FileNotFoundException`. Η χρήση του `Path.Combine` όπως φαίνεται αποτρέπει αυτό το πρόβλημα.

## Βήμα 4 – εκτέλεση της διαδικασίας αναγνώρισης

Η κλήση του `Recognize()` ξεκινά τη γραμμή εργασίας OCR. Επιστρέφει `true` όταν το κείμενο εντοπιστεί επιτυχώς.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

Αν το `success` είναι `false`, μπορείτε να λάβετε διαγνωστικές πληροφορίες από το αντικείμενο `OcrResult`.

## Βήμα 5 – έξοδος της αναγνωρισμένης συμβολοσειράς

Όταν η αναγνώριση είναι επιτυχής, η ιδιότητα `Text` του αποτελέσματος περιέχει τους εξαγόμενους χαρακτήρες. Αυτό ικανοποιεί την απαίτηση **μετατροπής εικόνας σε κείμενο**.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### Αναμενόμενη έξοδος κονσόλας

```
Recognized text:
Привет мир!
```

Η ακριβής έξοδος εξαρτάται από το περιεχόμενο του `sample_cyrillic.png`. Αν η εικόνα περιέχει αγγλικό κείμενο, το αποτέλεσμα θα είναι η αντίστοιχη αγγλική συμβολοσειρά.

## Προαιρετικό: επεξεργασία παρτίδας εικόνων

Αν χρειάζεστε **εξαγωγή κειμένου από εικόνα** αρχείων σε φάκελο, τυλίξτε τη λογική σε βρόχο. Η ίδια παρουσία `OcrEngine` επαναχρησιμοποιείται για κάθε αρχείο.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

Αυτό το μοτίβο διατηρεί τη χρήση μνήμης χαμηλή και δείχνει πώς να **διαβάζετε κείμενο από εικόνα** σε παρτίδες αποδοτικά.

## Συμβουλές για μεγαλύτερη ακρίβεια

| Tip | Explanation |
|-----|-------------|
| **Προεπεξεργασία της εικόνας** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` βελτιώνει την αντίθεση πριν την αναγνώριση. |
| **Ρύθμιση της διαμόρφωσης OCR** | Ορίστε `ocrEngine.Config.Deskew` ή `ocrEngine.Config.NoiseRemoval` όταν αντιμετωπίζετε σκιασμένες σαρώσεις. |
| **Χρήση πηγής υψηλής ανάλυσης** | Εικόνες με ανάλυση ≥ 300 dpi παράγουν πιο αξιόπιστα αποτελέσματα. |
| **Επικύρωση της εξόδου** | Μετα-επεξεργασία του `result.Text` με regex ή βιβλιοθήκες ορθογραφικού ελέγχου για να εντοπιστούν τα artefacts του OCR. |

## Συχνές ερωτήσεις

**Ε: Μπορώ να αναγνωρίσω κείμενο από αρχεία JPEG ή BMP;**  
Α: Ναι. Η μέθοδος `Image.Load` ανιχνεύει αυτόματα τη μορφή, έτσι ο ίδιος κώδικας λειτουργεί για JPEG, BMP, TIFF και GIF.

**Ε: Τι γίνεται αν η εικόνα μου περιέχει τόσο κυριλλικούς όσο και αγγλικούς χαρακτήρες;**  
Α: Ορίστε τη γλώσσα σε ένα σύστημα γραφής που καλύπτει και τα δύο, όπως `Language.Cyrillic`. Το Aspose.OCR μπορεί να διαχειριστεί μεικτά σενάρια χωρίς πρόσθετες κλήσεις.

**Ε: Υπάρχει τρόπος να λάβω βαθμολογία εμπιστοσύνης για κάθε λέξη;**  
Α: Από την έκδοση Aspose.OCR 23.3, το αντικείμενο `OcrResult` παρέχει μια συλλογή `Words` όπου κάθε `Word` έχει ιδιότητα `Confidence`. Αντικαταστήστε την απλή έξοδο `result.Text` με έναν βρόχο που διαβάζει αυτές τις τιμές εάν χρειάζεστε λεπτομερή βαθμολόγηση.

## Συμπέρασμα

Τώρα έχετε ένα πλήρες, έτοιμο για παραγωγή παράδειγμα που **εκτελεί OCR σε εικόνα** αρχεία χρησιμοποιώντας το Aspose.OCR σε C#. Ο οδηγός περιέγραψε τη δημιουργία της μηχανής, την επιλογή της κατάλληλης γλώσσας, τη φόρτωση μιας εικόνας PNG και την εκτύπωση της εξαγόμενης συμβολοσειράς — καλύπτοντας κάθε βήμα που απαιτείται για **εξαγωγή κειμένου από εικόνα**, **μετατροπή εικόνας σε κείμενο**, και **αναγνώριση κειμένου από PNG**.

Από εδώ μπορείτε να:

* Εξερευνήσετε πρόσθετα μοντέλα γλώσσας (`Language.Spanish`, `Language.Arabic`, κλπ.)
* Αποθηκεύσετε το αποτέλεσμα OCR σε βάση δεδομένων ή ευρετήριο αναζήτησης
* 

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να εκτελέσετε OCR σε C# – Εξαγωγή κειμένου από εικόνα χρησιμοποιώντας Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Πώς να εκτελέσετε OCR σε C# – Μετατροπή εικόνας σε κείμενο με Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Εκτέλεση OCR σε εικόνες με Aspose.OCR για .NET – Μετατροπή εικόνας σε κείμενο](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}