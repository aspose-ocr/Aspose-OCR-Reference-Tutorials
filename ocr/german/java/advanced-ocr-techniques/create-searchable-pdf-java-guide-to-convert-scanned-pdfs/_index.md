---
category: general
date: 2026-12-07
description: Erstellen Sie ein durchsuchbares PDF aus einem gescannten PDF mit Aspose
  OCR in Java. Erfahren Sie, wie Sie gescannte PDFs konvertieren, PDF‑Bilder komprimieren
  und PDF‑OCR effizient erkennen.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Erstellen Sie ein durchsuchbares PDF aus einem gescannten PDF mit
  Aspose OCR in Java. Dieser Schritt‑für‑Schritt‑Leitfaden zeigt, wie gescannte PDFs
  konvertiert, Bilder komprimiert und OCR mit quantifizierten Leistungsdaten erkannt
  wird.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Durchsuchbares PDF in Java erstellen – gescannte PDFs konvertieren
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
title: Durchsuchbares PDF erstellen – Java‑Leitfaden zum Konvertieren gescannter PDFs
url: /de/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Durchsuchbare PDF erstellen – Java‑Leitfaden zum Konvertieren gescannter PDFs

Haben Sie jemals **durchsuchbare PDF** aus einem Stapel gescannter Dokumente erstellen müssen? Das ist ein häufiges Ärgernis – Ihre PDFs sehen gut aus, aber Sie können nicht *Strg + F* drücken, um etwas zu finden. Die gute Nachricht? Mit ein paar Zeilen Java und Aspose OCR können Sie diese rein bildbasierten PDFs in vollständig durchsuchbare Dateien verwandeln, **gescannte PDF** in Text **konvertieren** und das Ergebnis sogar verkleinern, indem Sie **PDF‑Bilder komprimieren**.  

In diesem Tutorial führen wir Sie durch ein vollständiges, ausführbares Beispiel, erklären, warum jede Einstellung wichtig ist, und zeigen Ihnen, wie Sie den Prozess für Randfälle wie mehrseitige Scans oder Bilder mit niedriger Auflösung anpassen können. Am Ende haben Sie einen soliden, produktionsbereiten Code‑Snippet, der **recognize pdf ocr** zuverlässig erkennt und ein ordentliches durchsuchbares Dokument erzeugt.

---

## Schnelle Antworten
- **Was ist die primäre Klasse für OCR in Aspose?** `OcrEngine` führt alle Erkennungsarbeiten aus.  
- **Kann ich das ursprüngliche gescannte Bild in der Ausgabe behalten?** Ja – setzen Sie `setEmbedOriginalImages(true)`.  
- **Welcher DPI bietet das beste Gleichgewicht zwischen Qualität und Größe?** 300 dpi wird für die meisten juristischen Archive empfohlen.  
- **Wie reduziere ich die endgültige PDF‑Größe?** Aktivieren Sie `setCompressImages(true)` für verlustfreie PNG‑Kompression.  
- **Benötige ich eine Lizenz für den Produktionseinsatz?** Eine kommerzielle Lizenz ist erforderlich; eine kostenlose Testversion funktioniert für die Evaluierung.

## Was ist das Erstellen durchsuchbarer PDFs?
Der **create searchable PDF**‑Prozess fügt einer rein bildbasierten PDF eine unsichtbare Textebene hinzu, sodass deren Inhalt durchsuchbar und auswählbar wird. Dies wird erreicht, indem OCR auf jeder Seite ausgeführt, Unicode‑Text extrahiert und dieser Text unter dem ursprünglichen Bitmap eingebettet wird.

## Warum Aspose OCR für Java verwenden?
Aspose OCR unterstützt **über 50 Sprachen**, kann **bis zu 500 Seiten pro Minute** auf einem Standard‑3,2‑GHz‑Server verarbeiten und bietet integrierte PDF‑Bildkompression. Diese quantifizierten Fähigkeiten machen es zu einer zuverlässigen Wahl für groß angelegte Dokumentdigitalisierungsprojekte, bei denen Geschwindigkeit und Genauigkeit entscheidend sind.

## Was Sie benötigen
- **Java 17** (oder ein aktuelles JDK; die API ist JDK‑agnostisch)  
- **Aspose.OCR für Java** Bibliothek – erhalten Sie von Maven Central (`com.aspose:aspose-ocr`)  
- Ein gescanntes PDF (nur Bild), das Sie durchsuchbar machen möchten  
- Eine IDE oder ein Texteditor, mit dem Sie vertraut sind (IntelliJ, VS Code, Eclipse…)  

Keine schweren Frameworks, keine externen Dienste – nur reines Java und ein einzelnes Drittanbieter‑JAR.

![Beispiel für durchsuchbare PDF](placeholder-image.png "Illustration einer durchsuchbaren PDF, erstellt aus einem gescannten Dokument")

[Beispiel für durchsuchbare PDF](placeholder-image.png "Illustration einer durchsuchbaren PDF, erstellt aus einem gescannten Dokument")

*Bild‑Alt‑Text:* **create searchable pdf** Illustration, die Vorher‑Nachher eines gescannten PDFs zeigt, das in durchsuchbaren Text umgewandelt wurde.

## Schritt 1 – OCR‑Engine initialisieren
`OcrEngine` ist die Kernklasse von Aspose.OCR, die optische Zeichenerkennung auf Bildern und PDFs durchführt.  
Das Erste, was Sie tun müssen, ist eine `OcrEngine`‑Instanz zu erstellen. Denken Sie daran als das Gehirn, das jedes Bitmap im PDF analysiert und Unicode‑Zeichen ausgibt.

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro‑Tipp:** Wenn Sie planen, viele PDFs nacheinander zu verarbeiten, verwenden Sie dieselbe `OcrEngine` erneut, anstatt jedes Mal eine neue zu erstellen. Das spart ein paar Millisekunden und reduziert den Speicherverbrauch.

## Schritt 2 – PDF‑spezifische OCR‑Optionen konfigurieren
Aspose ermöglicht es Ihnen, das Erstellen des Ausgabe‑PDFs fein abzustimmen. Die drei nachstehenden Einstellungen haben den größten Einfluss auf **compress pdf images**, während die Durchsuchbarkeit erhalten bleibt.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Ausgabe‑DPI** – 300 dpi ist ein guter Kompromiss; niedrigere Werte beschleunigen, können jedoch kleine Schriftarten übersehen.  
- **CompressImages** – aktiviert im Hintergrund verlustfreie PNG‑Kompression; das durchsuchbare PDF bleibt scharf, aber leichter.  
- **EmbedOriginalImages** – ohne dieses Flag würde die Engine das ursprüngliche Raster verwerfen und nur unsichtbaren Text belassen. Das Beibehalten des Bildes sorgt dafür, dass das PDF exakt wie der Scan aussieht, was von vielen Compliance‑Teams gefordert wird.

## Schritt 3 – Laden Sie Ihr gescanntes PDF in ein `OcrInput`
`OcrInput` ist ein Wrapper, der Aspose ermöglicht, eine oder mehrere Quelldateien (PDFs, PNG, JPEG) als einen einzigen OCR‑Job zu lesen.  
Aspose liest die Quelldatei über einen `OcrInput`‑Wrapper. Sie können mehrere Dateien hinzufügen, aber für diese Demo konzentrieren wir uns auf ein einzelnes **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Warum nicht einfach ein `File` übergeben?** Die Verwendung von `OcrInput` bietet Ihnen die Flexibilität, mehrere PDFs zu verketten oder sogar Bilddateien (PNG, JPEG) vor dem OCR zu mischen. Es ist das empfohlene Muster, wenn Sie **convert scanned pdf** verwenden, das über mehrere Quellen verteilt sein könnte.

## Schritt 4 – OCR ausführen und ein durchsuchbares PDF als Byte‑Array erhalten
Die Methode `recognize` gibt ein Byte‑Array zurück, das das neu erstellte PDF enthält.

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Wenn Sie den Rohtext für andere Zwecke benötigen (z. B. Indexierung), können Sie auch `ocrEngine.recognize(ocrInput)` aufrufen, das einen `String` zurückgibt. Für das Ziel **create searchable pdf** ist jedoch das Byte‑Array das, was Sie auf die Festplatte schreiben.

## Schritt 5 – Das durchsuchbare PDF auf die Festplatte speichern
Javas NIO ermöglicht das Schreiben eines Byte‑Arrays in einer einzigen Zeile.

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

Wenn Sie `searchable_output.pdf` in Adobe Acrobat oder einem modernen Viewer öffnen, werden Sie feststellen, dass Sie jetzt Text auswählen, kopieren und durchsuchen können – genau das, was die **image pdf to text**‑Transformation verspricht.

## Optional: gescanntes PDF in Klartext konvertieren
Manchmal benötigen Sie nur den extrahierten Klartext, nicht ein neues PDF. Sie können dieselbe Engine wiederverwenden:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Dieses Snippet zeigt, wie einfach es ist, **recognize pdf ocr** für nachgelagerte Verarbeitung wie das Befüllen eines Suchindexes oder die Durchführung von Natural‑Language‑Analyse zu nutzen.

## Wie kann ich PDF‑Bilder weiter komprimieren, um kleinere Dateien zu erhalten?
Um eine kleinere Dateigröße zu erreichen, aktivieren Sie zunächst das integrierte Bildkompressions‑Flag und überlegen Sie dann, die Quellbilder vor dem OCR herunterzusampeln. Das Reduzieren des DPI von 300 auf 150 halbiert die Rasterdaten grob, während die meisten Texte lesbar bleiben. Nach dem OCR können Sie zusätzlich PDF‑seitige Kompression wie Objekt‑Stream‑Optimierung anwenden. Testen Sie verschiedene DPI‑Einstellungen an einer repräsentativen Probe, um den optimalen Kompromiss zwischen Größe und Erkennungsgenauigkeit zu finden.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Das Senken des DPI reduziert die Dateigröße etwa um die Hälfte, aber prüfen Sie die Lesbarkeit – einige Schriftarten werden unter 150 dpi unlesbar. Der Kompromiss zwischen **compress pdf images** und OCR‑Genauigkeit ist etwas, das Sie basierend auf Ihren Speicherbeschränkungen entscheiden.

## Erläuterung der Recognize PDF OCR‑Einstellungen

| Einstellung                | Wirkung auf die Ausgabe                     | Typischer Anwendungsfall                                   |
|----------------------------|---------------------------------------------|------------------------------------------------------------|
| `setOutputDpi(int)`        | Steuert die Rasterauflösung der OCR‑Ausgabe | Hochwertige Archive (300 dpi) vs. leichte Web‑PDFs (150 dpi) |
| `setCompressImages`        | Aktiviert PNG‑Kompression                   | Wenn Sie PDFs per E‑Mail versenden oder in der Cloud speichern müssen |
| `setEmbedOriginalImages`   | Behält den ursprünglichen Scan sichtbar     | Rechtliche oder Compliance‑Dokumente, die das Originalaussehen beibehalten müssen |
| `setLanguage` (optional)   | Erzwingt das Sprachmodell (z. B. "eng")     | Mehrsprachige Korpora, bei denen die automatische Erkennung fehlschlagen kann |

## Bild‑PDF zu Text – häufige Stolperfallen und wie man sie vermeidet
1. **Scans mit niedriger Auflösung** – Die OCR‑Genauigkeit sinkt stark unter 150 dpi. Skalieren Sie die Quelle hoch, bevor Sie sie an Aspose übergeben, oder verlangen Sie ein höheres DPI vom Scanner.  
2. **Gedrehte Seiten** – Wenn Seiten seitlich gescannt wurden, aktivieren Sie die Auto‑Drehung: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Verschlüsselte PDFs** – Die Engine kann passwortgeschützte Dateien nicht lesen; entschlüsseln Sie sie zuerst mit `PdfDocument` aus Aspose.PDF.  
4. **Gemischtes Raster‑ und Text‑PDF** – Einige PDFs enthalten bereits eine versteckte Textebene. Ein erneutes OCR kann Text duplizieren. Verwenden Sie `PdfOcrOptions.setSkipExistingText(true);`, um die ursprüngliche Ebene zu erhalten.

## Häufig gestellte Fragen
**Q: Kann ich das auf einem headless Linux‑Server ausführen?**  
A: Ja. Aspose.OCR für Java hat keine UI‑Abhängigkeiten und funktioniert vollständig im headless‑Modus.

**Q: Unterstützt die Bibliothek andere Sprachen als Englisch?**  
A: Sie unterstützt über 50 Sprachen, darunter Französisch, Deutsch, Chinesisch und Arabisch. Setzen Sie die Sprache über `ocrEngine.setLanguage("eng")` oder den entsprechenden ISO‑Code.

**Q: Wie groß darf ein PDF sein, das ich auf einmal verarbeiten kann?**  
A: Aspose.OCR kann PDFs bis zu 2 GB verarbeiten; für größere Dateien teilen Sie das Dokument in kleinere Abschnitte vor dem OCR.

**Q: Wird die ursprüngliche Bildqualität nach der Kompression erhalten bleiben?**  
A: Das Aktivieren von `setCompressImages(true)` wendet verlustfreie PNG‑Kompression an, sodass die visuelle Qualität identisch bleibt, während die Dateigröße um 30‑40 % sinkt.

**Q: Benötige ich eine Lizenz für Entwicklungstests?**  
A: Eine kostenlose Evaluationslizenz reicht für Tests aus; für Produktions‑Deployments ist eine kommerzielle Lizenz erforderlich.

**Zuletzt aktualisiert:** 2026-12-07  
**Getestet mit:** Aspose.OCR für Java 24.11  
**Autor:** Aspose

## Verwandte Tutorials
- [PDF‑Text extrahieren und erkennen mit Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [PDF‑Bilder mit Java Full Batch OCR zu PDF komprimieren – Anleitung](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [OCR‑Engine in Java erstellen – Text aus großen Bildern erkennen](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}