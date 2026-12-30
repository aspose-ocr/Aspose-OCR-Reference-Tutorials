---
category: general
date: 2026-12-29
description: Μάθετε πώς να αναγνωρίζετε κείμενο από εικόνα σε C# χρησιμοποιώντας το
  Aspose.OCR. Ο οδηγός καλύπτει την εξαγωγή κειμένου από jpg, τη μετατροπή εικόνας
  σε κείμενο, τη λήψη δεδομένων γλώσσας και τη ρύθμιση της γλώσσας OCR.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: el
lastmod: 2026-12-29
og_description: Αναγνωρίστε κείμενο από εικόνα σε C# με το Aspose.OCR. Ακολουθήστε
  αυτό το βήμα‑βήμα οδηγό για να εξάγετε κείμενο από jpg, να μετατρέψετε την εικόνα
  σε κείμενο, να κατεβάσετε τα δεδομένα γλώσσας και να ορίσετε τη γλώσσα OCR.
og_image_alt: Console window showing recognized text output from an image
og_title: Αναγνώριση κειμένου από εικόνα σε C# – πλήρης οδηγός Aspose.OCR
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  headline: How to recognize text from image in C# with Aspose.OCR
  type: TechArticle
- description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  name: How to recognize text from image in C# with Aspose.OCR
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 SDK or later
      | Provides the runtime for the console app. | | Visual Studio 2022 (or any C#
      IDE) | Allows you to compile and run the sample. | | Aspose.OCR for .NET NuGet
      package | Supplies the `OcrEngine` class used to **recognize text fro'
  - name: Why each line matters
    text: '* **Create an OCR engine instance** – `OcrEngine` encapsulates all OCR
      functionality; you need one per recognition task. * **Set OCR language** – Selecting
      the proper language improves accuracy. Aspose.OCR supports over 70 languages;
      the example uses Russian. * **Automatic language data download** –'
  - name: Recognizing other languages
    text: 'Replace the language assignment with any other `OcrLanguage` enum value:'
  - name: Auto‑detecting language
    text: Aspose.OCR can auto‑detect the script if you set `OcrLanguage.Auto`. The
      engine will try to **download language data** for each detected language.
  - name: Processing PNG, BMP, or TIFF files
    text: The same code works for PNG, BMP, TIFF, or even PDF pages (when converted
      to images first). Just change the file extension in `FromFile`.
  - name: Downscaling large images
    text: 'For very high‑resolution pictures you may want to downscale to improve
      speed:'
  - name: Error handling
    text: 'Wrap the recognition call in a try‑catch block to handle network failures
      during **download language data**:'
  - name: Next steps
    text: '* Loop over a folder of images to **extract text from jpg** in bulk. *
      Combine OCR output with Azure Cognitive Search to make scanned documents searchable.
      * Experiment with **set OCR language** to `OcrLanguage.Auto` for multilingual
      documents.'
  type: HowTo
tags:
- Aspose.OCR
- C#
- OCR
title: Πώς να αναγνωρίσετε κείμενο από εικόνα σε C# με το Aspose.OCR
url: /el/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αναγνωρίσετε κείμενο από εικόνα σε C# με Aspose.OCR

Αν χρειάζεστε **αναγνώριση κειμένου από εικόνα σε C#**, αυτό το tutorial παρουσιάζει μια έτοιμη λύση. Χρησιμοποιώντας το Aspose.OCR μπορείτε να εξάγετε κείμενο από αρχεία jpg, να μετατρέψετε εικόνα σε κείμενο, να κατεβάσετε αυτόματα τα δεδομένα γλώσσας και να ορίσετε τη γλώσσα OCR με λίγες μόνο γραμμές κώδικα.

Θα ολοκληρώσετε τον οδηγό με ένα πλήρες πρόγραμμα κονσόλας που εκτυπώνει τους αναγνωρισμένους χαρακτήρες στο τερματικό. Χωρίς εξωτερικά εργαλεία, χωρίς χειροκίνητα πακέτα γλώσσας—το Aspose.OCR διαχειρίζεται τα πάντα για εσάς.

## Τι θα δημιουργήσετε

* Μια εφαρμογή κονσόλας C# που φορτώνει μια εικόνα JPEG.  
* Η εφαρμογή δημιουργεί μια μηχανή OCR, επιλέγει τη ζητούμενη γλώσσα και εκτελεί την αναγνώριση.  
* Η αναγνωρισμένη συμβολοσειρά γράφεται στην κονσόλα, δείχνοντας μια αξιόπιστη ροή εργασίας **extract text from jpg**.

### Προαπαιτούμενα

| Απαίτηση | Λόγος |
|-------------|--------|
| .NET 6.0 SDK ή νεότερο | Παρέχει το runtime για την εφαρμογή κονσόλας. |
| Visual Studio 2022 (ή οποιοδήποτε IDE C#) | Σας επιτρέπει να μεταγλωττίσετε και να εκτελέσετε το δείγμα. |
| Aspose.OCR for .NET πακέτο NuGet | Παρέχει την κλάση `OcrEngine` που χρησιμοποιείται για **recognize text from image**. |
| Μια εικόνα JPEG που περιέχει καθαρό κείμενο (Αγγλικά, Ρωσικά κ.λπ.) | Χρησιμοποιείται για **extract text from jpg** και **convert image to text**. |

> **Pro tip:** Την πρώτη φορά που εκτελείτε το πρόγραμμα, το Aspose.OCR θα **download language data** αυτόματα, οπότε δεν χρειάζεται να συμπεριλάβετε πακέτα γλώσσας στην εφαρμογή σας.

## Βήμα 1: Εγκατάσταση του πακέτου NuGet Aspose.OCR

Ανοίξτε ένα τερματικό στο φάκελο του έργου σας και εκτελέστε:

```bash
dotnet add package Aspose.OCR
```

Η εντολή προσθέτει τη νεότερη βιβλιοθήκη Aspose.OCR στο αρχείο του έργου, ενεργοποιώντας την κλάση `OcrEngine`.

## Βήμα 2: Δημιουργία νέου έργου κονσόλας (αν δεν έχετε ήδη)

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

Αυτό δημιουργεί ένα ελάχιστο πρόγραμμα C# όπου θα τοποθετήσετε τον κώδικα OCR.

## Βήμα 3: Γράψτε τον κώδικα OCR

Αντικαταστήστε το παραγόμενο `Program.cs` με το παρακάτω πλήρες παράδειγμα. Κάθε γραμμή είναι σχολιασμένη ώστε να καταλάβετε **γιατί** απαιτείται.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // 1️⃣ Create an OCR engine instance.
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Set the language you want to recognize.
        // The required language data will be downloaded automatically on first use.
        ocrEngine.Language = OcrLanguage.Russian;   // use OcrLanguage.English, OcrLanguage.Spanish, etc.

        // 3️⃣ Load the image that contains the text.
        // ImageStream.FromFile works with JPEG, PNG, BMP, and many other formats.
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // 4️⃣ Run the OCR operation.
        // Recognize() returns the plain string that the engine detected.
        string recognizedText = ocrEngine.Recognize();

        // 5️⃣ Output the result to the console.
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

### Γιατί κάθε γραμμή είναι σημαντική

* **Δημιουργία στιγμιοτύπου μηχανής OCR** – Η `OcrEngine` περιλαμβάνει όλη τη λειτουργικότητα OCR· χρειάζεστε μία ανά εργασία αναγνώρισης.  
* **Ορισμός γλώσσας OCR** – Η επιλογή της σωστής γλώσσας βελτιώνει την ακρίβεια. Το Aspose.OCR υποστηρίζει πάνω από 70 γλώσσες· το παράδειγμα χρησιμοποιεί Ρωσικά.  
* **Αυτόματο κατέβασμα δεδομένων γλώσσας** – Αν τα δεδομένα γλώσσας δεν υπάρχουν τοπικά, η μηχανή επικοινωνεί με το cloud αποθετήριο του Aspose, κατεβάζει τα δεδομένα και τα αποθηκεύει στην cache για μελλοντικές εκτελέσεις.  
* **Φόρτωση της εικόνας** – Η `ImageStream.FromFile` διαβάζει το αρχείο από το δίσκο. Μπορείτε να αντικαταστήσετε τη διαδρομή με οποιοδήποτε JPEG χρειάζεστε για **extract text from jpg**.  
* **Αναγνώριση** – Αυτή η μοναδική κλήση εκτελεί το βαρέως βάρους έργο, μετατρέποντας το οπτικό περιεχόμενο σε συμβολοσειρά, δηλαδή **convert image to text**.  
* **Εκτύπωση του αποτελέσματος** – Η προβολή του αποτελέσματος επιβεβαιώνει ότι η OCR πέτυχε.

## Βήμα 4: Εκτέλεση του προγράμματος

Από το φάκελο του έργου εκτελέστε:

```bash
dotnet run
```

Κατά την πρώτη εκτέλεση θα δείτε μια μικρή μπάρα προόδου λήψης καθώς κατεβαίνουν τα δεδομένα γλώσσας Ρωσικά. Μετά το τέλος της λήψης, η κονσόλα εκτυπώνει κάτι όπως:

```
Recognized text:
Пример текста на изображении
```

Αν η έξοδος φαίνεται ακατάληπτη, ελέγξτε ότι η εικόνα περιέχει πράγματι καθαρούς χαρακτήρες και ότι η διαδρομή του αρχείου είναι σωστή.

## Βήμα 5: Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

### Αναγνώριση άλλων γλωσσών

Αντικαταστήστε την ανάθεση γλώσσας με οποιαδήποτε άλλη τιμή του enum `OcrLanguage`:

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### Αυτόματη ανίχνευση γλώσσας

Το Aspose.OCR μπορεί να ανιχνεύσει αυτόματα το σενάριο αν ορίσετε `OcrLanguage.Auto`. Η μηχανή θα προσπαθήσει να **download language data** για κάθε ανιχνευθείσα γλώσσα.

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### Επεξεργασία αρχείων PNG, BMP ή TIFF

Ο ίδιος κώδικας λειτουργεί για PNG, BMP, TIFF ή ακόμη και σελίδες PDF (όταν μετατραπούν πρώτα σε εικόνες). Απλώς αλλάξτε την επέκταση αρχείου στην `FromFile`.

### Μείωση ανάλυσης μεγάλων εικόνων

Για πολύ υψηλής ανάλυσης εικόνες μπορεί να θέλετε να μειώσετε την ανάλυση για να βελτιώσετε την ταχύτητα:

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### Διαχείριση σφαλμάτων

Τυλίξτε την κλήση αναγνώρισης σε μπλοκ try‑catch για να αντιμετωπίσετε αποτυχίες δικτύου κατά τη **download language data**:

```csharp
try
{
    string recognizedText = ocrEngine.Recognize();
    Console.WriteLine(recognizedText);
}
catch (Exception ex)
{
    Console.Error.WriteLine($"OCR failed: {ex.Message}");
}
```

## Βήμα 6: Πλήρες αρχείο πηγαίου κώδικα για αντιγραφή‑επικόλληση

Παρακάτω βρίσκεται το ολοκληρωμένο, αυτόνομο `Program.cs`. Αντιγράψτε το στο έργο κονσόλας, αντικαταστήστε τη διαδρομή της εικόνας και είστε έτοιμοι να **recognize text from image** αμέσως.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // Create OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Set language (download language data automatically if needed)
        ocrEngine.Language = OcrLanguage.Russian; // change to English, Spanish, etc. as required

        // Load JPEG image (you can also use PNG, BMP, etc.)
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // Perform OCR
        string recognizedText = ocrEngine.Recognize();

        // Display result
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

## Συμπέρασμα

Τώρα ξέρετε πώς να **recognize text from image in C#** χρησιμοποιώντας το Aspose.OCR. Το tutorial κάλυψε κάθε βήμα—από την εγκατάσταση του πακέτου NuGet, **set OCR language**, την αυτόματη **download language data**, μέχρι το **extract text from jpg** και **convert image to text**. Με αυτή τη βάση μπορείτε να επεκτείνετε τη λύση σε επεξεργασία δέσμης, να την ενσωματώσετε σε web APIs ή να τη συνδυάσετε με άλλες υπηρεσίες AI.

### Επόμενα βήματα

* Επανάληψη σε φάκελο εικόνων για **extract text from jpg** μαζικά.  
* Συνδυάστε την έξοδο OCR με Azure Cognitive Search για να κάνετε τα σαρωμένα έγγραφα αναζητήσιμα.  
* Πειραματιστείτε με **set OCR language** στο `OcrLanguage.Auto` για πολυγλωσσικά έγγραφα.  

Καλή προγραμματιστική, και απολαύστε τη μετατροπή εικόνων σε αναζητήσιμο κείμενο!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην δική σας υλοποίηση.

- [How to download OCR language and extract text from an image](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [recognize text from image in C# using Aspose OCR – Complete Guide](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [recognize arabic text from image – Complete C# Guide Using Aspose OCR](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}