---
category: general
date: 2026-12-18
description: Führen Sie OCR auf einem Bild mit Aspose.OCR in C# durch. Erfahren Sie,
  wie Sie Text aus einem Bild extrahieren, ein Bild in Text konvertieren und Text
  aus PNG‑Dateien erkennen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: de
lastmod: 2026-12-18
og_description: Führen Sie OCR auf einem Bild mit Aspose.OCR in C# durch. Dieses Tutorial
  zeigt Ihnen, wie Sie Text aus einem Bild extrahieren, ein Bild in Text umwandeln
  und Text aus PNG‑Dateien lesen.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: OCR auf Bild mit Aspose.OCR durchführen – Schritt‑für‑Schritt C#‑Anleitung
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
title: OCR auf einem Bild mit Aspose.OCR in C# durchführen – vollständiger Leitfaden
url: /de/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# OCR auf Bild mit Aspose.OCR in C# – vollständige Anleitung

Wenn Sie **OCR auf Bild**‑Dateien in einem .NET‑Projekt durchführen müssen, bietet Ihnen dieser Leitfaden eine sofort einsatzbereite Lösung. Mit Aspose.OCR können Sie **Text aus Bild extrahieren**, **Bild in Text umwandeln** und **Text aus PNG**‑Assets erkennen, und das mit nur wenigen Zeilen C#‑Code.

Sie sehen ein vollständiges End‑to‑End‑Beispiel, das ein kyrillisches Sprachmodul lädt, ein PNG‑Bild an die Engine übergibt und die erkannte Zeichenkette in der Konsole ausgibt. Keine externen Dienste, keine versteckte Konfiguration – nur der Code, den Sie kopieren, einfügen und ausführen können.

Am Ende des Tutorials können Sie **Text aus Bild**‑Dateien jedes unterstützten Formats lesen und das Ergebnis in Ihre eigenen Anwendungen integrieren.

---

## Was Sie benötigen

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 oder neuer | Aspose.OCR zielt auf .NET Standard 2.0+ ab, daher bietet .NET 6+ das beste Laufzeit‑Erlebnis |
| Visual Studio 2022 (oder jede C#‑IDE) | Zum Kompilieren und Debuggen des Beispiels |
| Aspose.OCR NuGet‑Paket | Stellt die Klasse `OcrEngine` und Sprachunterstützung bereit |
| Ein Beispiel‑PNG mit Text (z. B. `sample_cyrillic.png`) | Demonstriert **Text aus PNG erkennen** und **Text aus Bild lesen** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## Schritt 1 – OCR‑Engine erstellen und konfigurieren

Der erste Schritt besteht darin, die OCR‑Engine zu instanziieren. Dieses Objekt enthält alle für die Erkennung erforderlichen Konfigurationen, wie die Sprachauswahl und die Bildverarbeitung.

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

**Pro‑Tipp:** Wenn Sie planen, viele Bilder in einer Schleife zu verarbeiten, behalten Sie dieselbe `OcrEngine`‑Instanz bei und ändern nur die `Image`‑Eigenschaft zwischen den Aufrufen. Das vermeidet den Aufwand, Sprachdaten wiederholt neu zu laden.

---

## Schritt 2 – Sprachmodul auswählen

Aspose.OCR unterstützt mehr als 60 Sprachen. Um genaue Ergebnisse zu erzielen, müssen Sie der Engine mitteilen, welche Sprache(n) erwartet werden. Die moderne API verwendet die `Language`‑Eigenschaft anstelle einer separaten `LoadModule`‑Methode.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Enthält das Bild mehrere Sprachen, weisen Sie die Sprache zu, die die Mehrheit der Zeichen abdeckt; Aspose.OCR kann gemischte Schriften automatisch verarbeiten.

---

## Schritt 3 – Quellbild laden

Die OCR‑Engine arbeitet mit der von Aspose.OCR bereitgestellten `Image`‑Klasse. Sie können JPEG, BMP, PNG, TIFF und viele weitere Formate laden. Hier laden wir eine PNG‑Datei aus dem `Resources`‑Ordner des Projekts.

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

**Häufiger Fehler:** Das Vergessen des korrekten relativen Pfads führt zu einer `FileNotFoundException`. Die Verwendung von `Path.Combine` wie gezeigt verhindert dieses Problem.

---

## Schritt 4 – Erkennungsprozess ausführen

Der Aufruf von `Recognize()` startet die OCR‑Pipeline. Sie gibt `true` zurück, wenn Text erfolgreich erkannt wurde.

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

Ist `success` `false`, können Sie Diagnoseinformationen aus dem `OcrResult`‑Objekt abrufen.

---

## Schritt 5 – erkannte Zeichenkette ausgeben

Wenn die Erkennung erfolgreich ist, enthält die `Text`‑Eigenschaft des Ergebnisses die extrahierten Zeichen. Dies erfüllt die Anforderung **Bild in Text umwandeln**.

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

### Erwartete Konsolenausgabe

```
Recognized text:
Привет мир!
```

Die genaue Ausgabe hängt vom Inhalt von `sample_cyrillic.png` ab. Enthält das Bild englischen Text, ist das Ergebnis die entsprechende englische Zeichenkette.

---

## Optional: Stapelverarbeitung von Bildern

Wenn Sie **Text aus Bild**‑Dateien in einem Ordner extrahieren müssen, kapseln Sie die Logik in einer Schleife. dieselbe `OcrEngine`‑Instanz wird für jede Datei wiederverwendet.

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

Dieses Muster hält den Speicherverbrauch gering und zeigt, wie **Text aus Bild**‑Stapel effizient verarbeitet werden können.

---

## Tipps für höhere Genauigkeit

| Tip | Explanation |
|-----|-------------|
| **Bild vorverarbeiten** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` verbessert den Kontrast vor der Erkennung. |
| **OCR‑Konfiguration anpassen** | Setzen Sie `ocrEngine.Config.Deskew` oder `ocrEngine.Config.NoiseRemoval`, wenn Sie mit schiefen Scans arbeiten. |
| **Hochauflösende Quelle verwenden** | Bilder mit einer Auflösung ≥ 300 dpi liefern zuverlässigere Ergebnisse. |
| **Ausgabe validieren** | Nachbearbeiten Sie `result.Text` mit Regex‑ oder Rechtschreibprüfungs‑Bibliotheken, um OCR‑Artefakte zu erkennen. |

---

## Häufig gestellte Fragen

**F: Kann ich Text aus JPEG‑ oder BMP‑Dateien erkennen?**  
A: Ja. Die Methode `Image.Load` erkennt das Format automatisch, sodass derselbe Code für JPEG, BMP, TIFF und GIF funktioniert.

**F: Was ist, wenn mein Bild sowohl kyrillische als auch englische Zeichen enthält?**  
A: Setzen Sie die Sprache auf ein Skript, das beide abdeckt, z. B. `Language.Cyrillic`. Aspose.OCR kann gemischte Schriften ohne zusätzliche Aufrufe verarbeiten.

**F: Gibt es eine Möglichkeit, für jedes Wort einen Vertrauenswert zu erhalten?**  
A: Ab Aspose.OCR 23.3 stellt das `OcrResult`‑Objekt eine `Words`‑Sammlung bereit, in der jedes `Word` über eine `Confidence`‑Eigenschaft verfügt. Ersetzen Sie die einfache `result.Text`‑Ausgabe durch eine Schleife, die diese Werte ausliest, wenn Sie eine feinkörnige Bewertung benötigen.

---

## Fazit

Sie haben nun ein vollständiges, produktionsreifes Beispiel, das **OCR auf Bild**‑Dateien mit Aspose.OCR in C# durchführt. Der Leitfaden führte Sie durch das Erstellen der Engine, das Auswählen der passenden Sprache, das Laden eines PNG‑Bildes und das Ausgeben der extrahierten Zeichenkette – und deckte jeden Schritt ab, der nötig ist, um **Text aus Bild** zu extrahieren, **Bild in Text umzuwandeln** und **Text aus PNG** zu erkennen.

Ab hier können Sie:

* Weitere Sprachmodule erkunden (`Language.Spanish`, `Language.Arabic` usw.)
* Das OCR‑Ergebnis in einer Datenbank oder einem Suchindex speichern
* 

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man OCR in C# durchführt – Text aus Bild mit Aspose OCR extrahieren](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Wie man OCR in C# durchführt – Bild in Text umwandeln mit Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [OCR auf Bildern mit Aspose.OCR für .NET – Bild in Text umwandeln](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}