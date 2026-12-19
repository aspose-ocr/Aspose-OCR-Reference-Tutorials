---
category: general
date: 2026-12-18
description: Fügen Sie die Java OCR Maven-Abhängigkeit hinzu, setzen Sie eine Region
  von Interesse und extrahieren Sie Text aus einem Belegbild mit Aspose OCR in Java.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Fügen Sie die Java OCR Maven-Abhängigkeit für Aspose OCR hinzu und
  lernen Sie, wie Sie die Bibliothek konfigurieren, eine Region von Interesse festlegen
  und Text aus einem Belegbild mit nur wenigen Codezeilen extrahieren.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Java OCR Maven-Abhängigkeit – So fügen Sie die Aspose OCR-Bibliothek hinzu
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Add the java ocr maven dependency, set a region of interest, and extract
    text from a receipt image using Aspose OCR in Java.
  headline: How to add the Java OCR Maven dependency and define ROI
  type: TechArticle
- questions:
  - answer: Yes—just add the Maven artifact to your `pom.xml` and inject `OcrEngine`
      as a Spring bean.
    question: Can I use the Java OCR Maven dependency in a Spring Boot application?
  - answer: The library can rasterise PDF pages to images internally, allowing you
      to set an ROI on any page.
    question: Does Aspose OCR work with PDF files directly?
  - answer: Aspose OCR can process images up to **20 MB** without needing additional
      configuration.
    question: What is the maximum image size supported?
  - answer: A commercial license is mandatory for production deployments; a free evaluation
      license is available for testing.
    question: Is a license required for production use?
  - answer: There is no hard limit; the engine returns the full text found within
      the ROI, typically up to several thousand characters for large regions.
    question: How many characters can be extracted per call?
  type: FAQPage
tags:
- java ocr
- maven dependency
- receipt extraction
- Aspose OCR
- OCR
title: So fügen Sie die Java OCR Maven-Abhängigkeit hinzu und definieren ROI
url: /de/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man die Java OCR Maven-Abhängigkeit hinzufügt und ROI definiert

Wenn Sie **Text in Java erkennen** müssen, aber den Scan auf einen bestimmten Teil eines Bildes beschränken möchten, ist der erste Schritt, die **java ocr maven dependency** für Aspose OCR hinzuzufügen. Dieses Tutorial führt Sie durch das Hinzufügen des Maven‑Artifacts, das Konfigurieren einer Region of Interest (ROI) und das Extrahieren des gewünschten Textes – ideal für die Verarbeitung von Quittungen, Rechnungen oder jedem Dokument, bei dem der relevante Text an einer vorhersehbaren Stelle steht.

## Schnelle Antworten
- **Welche Maven-Koordinate fügt die OCR‑Engine hinzu?** `com.aspose:aspose-ocr:24.10` (oder neueste).
- **Welche Klasse repräsentiert die OCR‑Engine?** `OcrEngine`.
- **Wie begrenzen Sie OCR auf ein Rechteck?** Übergeben Sie ein `java.awt.Rectangle` an `RecognitionSettings.setRegionOfInterest`.
- **Kann ich Text aus einem Quittungs‑Bild extrahieren?** Ja – setzen Sie die ROI um die Gesamtsumme und rufen Sie `recognizeImage` auf.
- **Benötige ich eine Lizenz für die Produktion?** Eine kommerzielle Lizenz ist erforderlich; eine kostenlose Testlizenz funktioniert für Evaluierungen.

## Was ist die Java OCR Maven‑Abhängigkeit?
Die `java ocr maven dependency` ist das Maven‑Artifact, das die Aspose OCR‑Bibliothek in Ihr Java‑Projekt einbindet. Durch das Hinzufügen werden alle erforderlichen Binärdateien, Sprachpakete und nativen Ressourcen geladen, sodass Sie OCR ohne externe Dienste ausführen können.

## Warum eine Region of Interest (ROI) mit Aspose OCR verwenden?
Das Fokussieren von OCR auf ein bestimmtes Rechteck eliminiert die unnötige Verarbeitung irrelevanter Bildteile, was den CPU‑Verbrauch um bis zu 70 % senken und falsche Positive um etwa 40 % reduzieren kann. Das ist besonders vorteilhaft bei der Verarbeitung großer Stapel von Quittungen oder Rechnungen, bei denen nur ein kleiner Bereich den benötigten Text enthält.

## Was Sie benötigen
- Java 17 (oder ein aktuelles JDK).  
- Die Aspose.OCR Maven‑Abhängigkeit (siehe den nächsten Abschnitt).  
- Eine Bilddatei wie `receipt.png`, die den Text enthält, den Sie extrahieren möchten.  
- Eine IDE wie IntelliJ IDEA, Eclipse oder VS Code.

Das ist alles. Keine externen Dienste, keine schweren Frameworks.

## Wie fügen Sie die Java OCR Maven‑Abhängigkeit hinzu?
Um Aspose OCR in Ihr Projekt einzubinden, fügen Sie die Maven‑Koordinaten der Bibliothek als Abhängigkeit hinzu. Maven lädt dann während des Builds die erforderlichen JAR‑Dateien und nativen Ressourcen herunter, sodass die OCR‑Klassen in Ihrem Code verfügbar sind.

Fügen Sie den folgenden Eintrag zu Ihrer `pom.xml` im Abschnitt `<dependencies>` hinzu:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

Nach dem Speichern der Datei lädt Maven die Bibliothek automatisch herunter. Sie können nun Aspose OCR‑Klassen in Ihren Java‑Quellcode importieren.

## Schritt 1: OCR‑Engine initialisieren – die Grundlage jedes Java OCR‑Tutorials

`OcrEngine` ist die Hauptklasse in Aspose OCR, die Sprachdaten lädt und Bildanalysen durchführt, um Text zu extrahieren.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Pro‑Tipp:** Halten Sie die Engine als Singleton, wenn Sie viele Bilder verarbeiten; das verhindert wiederholtes Laden von Sprachpaketen.

## Schritt 2: Region of Interest definieren – den genauen Bereich zum Erkennen von Text in Java festlegen

`java.awt.Rectangle` repräsentiert einen rechteckigen Bereich, definiert durch die Koordinaten seiner oberen linken Ecke (x, y) sowie seine Breite und Höhe in Pixeln.  
`RecognitionSettings.setRegionOfInterest` weist die OCR‑Engine an, die Verarbeitung auf das angegebene Rechteck zu beschränken.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

Indem Sie sich auf das Rechteck konzentrieren, das den Gesamtbetrag auf einer Quittung enthält, beschleunigen Sie die OCR und minimieren die Rückgabe nicht verwandter Wörter.

## Schritt 3: Erkennung ausführen – das Kernstück unseres Java OCR‑Tutorials

`OcrResult` enthält das Ergebnis der OCR‑Operation, einschließlich des extrahierten Textes und der Konfidenzinformationen.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Umhüllen Sie den Aufruf in einem try‑catch‑Block, wenn Sie eine robuste Fehlerbehandlung benötigen; für diese Anleitung hält der unkomplizierte Ansatz den Ablauf klar.

## Schritt 4: Extrahierten Text ausgeben – überprüfen, ob Sie die ROI erfolgreich definiert haben

Geben Sie das Ergebnis mit `ocrResult.getText()` aus. Die Konsole zeigt nur den Text an, der innerhalb der ROI liegt.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Erwartete Ausgabe
Wenn das rechte untere Rechteck das Wort **TOTAL $12.34** enthält, gibt die Konsole aus:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

Ein leerer String zeigt an, dass das Rechteck keine erkennbaren Zeichen schneidet – verwenden Sie dies als schnelle Plausibilitätsprüfung Ihrer Koordinaten.

## Häufige Fallstricke & wie man sie vermeidet – ein Mini‑FAQ für das Java OCR‑Tutorial
- **Koordinaten um eins verschoben?** `Rectangle` verwendet nullbasierte Indizierung; vergrößern Sie Breite/Höhe um ein paar Pixel, wenn Zeichen abgeschnitten erscheinen.  
- **Probleme mit Bildskalierung?** Berechnen Sie die ROI anhand der *skalierten* Bildabmessungen, nicht der Originalgröße.  
- **Mehrere Sprachen?** Setzen Sie `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (oder eine andere unterstützte Sprache), bevor Sie `recognizeImage` aufrufen. Aspose OCR unterstützt **30+ Sprachen**, was die Genauigkeit beim Extrahieren mehrsprachiger Quittungen verbessert.

## Beispiel erweitern – über das grundlegende Java OCR‑Tutorial hinausgehen
- **Batch‑Verarbeitung:** Durchlaufen Sie einen Ordner mit Quittungs‑Bildern und verwenden Sie dabei dieselbe `OcrEngine`‑Instanz.  
- **Dynamische ROI:** Verwenden Sie OpenCV, um die Position der Gesamtsumme zu erkennen, und übergeben Sie diese Koordinaten an Aspose OCR.  
- **Nachbearbeitung:** Wenden Sie Regex an, um numerische Beträge zu extrahieren, oder speichern Sie die extrahierten Zeichenketten in einer Datenbank für spätere Analysen.

## Häufig gestellte Fragen

**Q: Kann ich die Java OCR Maven‑Abhängigkeit in einer Spring‑Boot‑Anwendung verwenden?**  
A: Ja – fügen Sie einfach das Maven‑Artifact zu Ihrer `pom.xml` hinzu und injizieren Sie `OcrEngine` als Spring‑Bean.

**Q: Arbeitet Aspose OCR direkt mit PDF‑Dateien?**  
A: Die Bibliothek kann PDF‑Seiten intern in Bilder rasterisieren, sodass Sie eine ROI auf jeder Seite festlegen können.

**Q: Was ist die maximal unterstützte Bildgröße?**  
A: Aspose OCR kann Bilder bis zu **20 MB** verarbeiten, ohne zusätzliche Konfiguration zu benötigen.

**Q: Ist für den Produktionseinsatz eine Lizenz erforderlich?**  
A: Eine kommerzielle Lizenz ist für den Produktionseinsatz zwingend erforderlich; eine kostenlose Evaluationslizenz steht für Tests zur Verfügung.

**Q: Wie viele Zeichen können pro Aufruf extrahiert werden?**  
A: Es gibt keine feste Obergrenze; die Engine gibt den gesamten im ROI gefundenen Text zurück, typischerweise bis zu mehreren tausend Zeichen für große Bereiche.

## Fazit

Sie wissen jetzt, wie Sie die **java ocr maven dependency** hinzufügen, eine Region of Interest konfigurieren und den benötigten Text aus einem Quittungs‑Bild mit Aspose OCR extrahieren. Dieser Workflow steigert die Leistung, reduziert Rauschen und gibt Ihnen eine feinkörnige Kontrolle darüber, was erkannt wird. Experimentieren Sie mit verschiedenen Rechteckgrößen, probieren Sie die Batch‑Verarbeitung aus oder integrieren Sie den OCR‑Schritt in einen größeren Java‑Dienst – Ihre nächste OCR‑gestützte Funktion ist nur ein paar Zeilen entfernt.

---

**Zuletzt aktualisiert:** 2026-12-18  
**Getestet mit:** Aspose.OCR 24.10 for Java  
**Autor:** Aspose  

```
ROI text: TOTAL $12.34
```

## Verwandte Tutorials

- [Text aus Bild mit Aspose OCR Java Schnellleitfaden extrahieren](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Aspose OCR Java Beispiel: Text aus einer Region extrahieren](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Bild für OCR laden – Text aus Region Java extrahieren](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}