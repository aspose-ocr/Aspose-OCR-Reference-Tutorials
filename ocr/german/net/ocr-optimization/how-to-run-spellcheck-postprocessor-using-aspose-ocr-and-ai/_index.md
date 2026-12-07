---
category: general
date: 2026-12-03
description: Führen Sie den Rechtschreibprüfungs-Postprozessor mit Aspose OCR aus
  – Schritt‑für‑Schritt‑Anleitung, die auch die Einrichtung von Aspose AI, den Modell‑Download
  und die Ergebnisverarbeitung abdeckt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: de
lastmod: 2026-12-03
og_description: Führen Sie den Rechtschreibprüfungs-Postprozessor sofort aus. Erfahren
  Sie, wie Sie Aspose AI konfigurieren, einen Rechtschreibprüfungsprozessor anhängen
  und korrigierten OCR‑Text in C# abrufen.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Spellcheck-Postprozessor mit Aspose OCR ausführen – vollständige C#‑Anleitung
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  headline: How to run spellcheck postprocessor using Aspose OCR and AI
  type: TechArticle
- description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  name: How to run spellcheck postprocessor using Aspose OCR and AI
  steps:
  - name: The first console line should read `CORRECTED RESULT`.
    text: The first console line should read `CORRECTED RESULT`.
  - name: The second line must contain the spell‑checked text.
    text: The second line must contain the spell‑checked text.
  - name: If the model folder is empty, the console will display download progress
      (thanks to the logger).
    text: If the model folder is empty, the console will display download progress
      (thanks to the logger).
  type: HowTo
tags:
- OCR
- AI
- spellcheck
- Aspose
- C#
title: Wie man den Rechtschreibprüfungs-Postprozessor mit Aspose OCR und KI ausführt
url: /de/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man den spellcheck‑Postprozessor mit Aspose OCR und KI ausführt

Wenn Sie einen **spellcheck‑Postprozessor** auf OCR‑Ausgaben ausführen müssen, zeigt Ihnen dieser Leitfaden eine komplette, sofort einsatzbereite Lösung. Egal, ob Sie gescannte Rechnungen bereinigen, Formulare verarbeiten oder Text, der aus Fotos extrahiert wurde, verbessern – die nachfolgenden Schritte ermöglichen es Ihnen, Asposes KI‑gestützten spell‑check‑Prozessor an jedes `OcrResult`‑Objekt anzuhängen.

Sie sehen, wie Sie das KI‑Modell konfigurieren, automatische Downloads aktivieren und den korrigierten Text abrufen, ohne die C#‑Umgebung zu verlassen. Das Tutorial behandelt außerdem optionales Logging, das Aufräumen von Ressourcen und häufige Fallstricke.

## Voraussetzungen

* .NET 6.0 oder höher (der Code funktioniert auch mit .NET Framework 4.7+)
* Eine gültige Aspose OCR‑Lizenz (oder eine temporäre Evaluierungslizenz)
* Die NuGet‑Pakete `Aspose.OCR` und `Aspose.OCR.AI`
* Grundlegende Kenntnisse von C# async/await (für dieses synchrone Beispiel nicht erforderlich, aber für größere Workloads nützlich)

> **Pro‑Tipp:** Halten Sie Ihren Modellordner auf einem schnellen SSD‑Speicher; KI‑Modelldateien können mehrere hundert Megabyte groß sein.

## Was das Tutorial abdeckt

* Einrichten eines optionalen Loggers für Diagnoseausgaben  
* Konfigurieren von `AsposeAIModelConfig` zum automatischen Herunterladen des neuesten spell‑check‑Modells  
* Initialisieren von `AsposeAI` und Anhängen eines `SpellCheckAIProcessor`  
* Ausführen des **run spellcheck postprocessor**‑Schritts auf einem bereits vorhandenen `OcrResult`  
* Extrahieren und Anzeigen des korrigierten Textes  
* Richtige Entsorgung der KI‑Engine, um native Ressourcen freizugeben  

Am Ende erhalten Sie eine ausführbare Konsolenanwendung, die den korrigierten OCR‑Text in der Konsole ausgibt.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagramm, das zeigt, wie man den spellcheck‑Postprozessor auf OCR‑Ergebnissen mit Aspose OCR ausführt"}

## Schritt 1: Erforderliche NuGet‑Pakete installieren

Öffnen Sie Ihren Projektordner in einem Terminal und führen Sie aus:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

## Schritt 2: Optionalen Logger erstellen

Logging ist hilfreich, während Sie Modellpfade anpassen oder Netzwerkdownloads Fehlersuche betreiben. Wenn Sie einen stillen Durchlauf bevorzugen, setzen Sie den Logger auf `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Der Logger implementiert `ILogger`; Aspose AI schreibt Informationsmeldungen wie „Downloading model …“ nur, wenn ein Logger vorhanden ist.

## Schritt 3: KI‑Modell konfigurieren

Das spell‑check‑Modell befindet sich in einem von Ihnen angegebenen Ordner. Das Setzen von `AllowAutoDownload` auf `true` weist das SDK an, das Modell automatisch zu holen, falls es fehlt.

```csharp
using Aspose.OCR.AI;

AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
{
    // Automatically download the model when it is not found locally
    AllowAutoDownload = true,

    // Folder where the model files are stored (must be writable)
    DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
};
```

> **Warum das wichtig ist:** Ohne einen gültigen `DirectoryModelPath` kann die KI‑Engine die Modelldateien nicht finden, und `RunPostprocessor` wirft eine Ausnahme. Auto‑download erspart Ihnen das manuelle Kopieren großer Modellarchive.

## Schritt 4: AsposeAI initialisieren und den spell‑check‑Prozessor anhängen

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` verbindet den Prozessor mit der Engine und stellt sicher, dass die Modellkonfiguration nur auf diesen Prozessor angewendet wird. Sie können mehrere Post‑Prozessoren (z. B. Spracherkennung) anhängen, indem Sie `SetPostProcessor` erneut mit einer anderen Instanz aufrufen.

## Schritt 5: Ein `OcrResult` von der Kern‑OCR‑Engine erhalten

Der **run spellcheck postprocessor**‑Schritt erwartet ein von `OcrEngine` erzeugtes `OcrResult`. Unten ist ein minimales Beispiel, das eine Bilddatei einliest und OCR ausführt.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Randfall:** Wenn das Bild unscharf ist oder nicht‑lateinische Zeichen enthält, kann die OCR‑Engine Text mit niedriger Vertrauenswürdigkeit zurückgeben. Der spell‑check‑Prozessor funktioniert am besten bei hoch‑vertrauenswürdigem lateinischem Skript; andernfalls sollten Sie das Bild vor der OCR vorverarbeiten (Entzerren, Binärisieren).

## Schritt 6: Den spell‑check‑Postprozessor ausführen

Jetzt rufen Sie die Kernoperation auf, um die das Tutorial aufgebaut ist – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

Die Methode verändert den internen Zustand von `spellChecker`. Es wird kein Rückgabewert benötigt, da der Prozessor seine Ausgabe intern speichert.

## Schritt 7: Den korrigierten Text abrufen und anzeigen

Nachdem der Post‑Prozessor abgeschlossen ist, können Sie den korrigierten Text aus der Ergebnis‑Sammlung des Prozessors lesen.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Erwartete Ausgabe** (Beispiel für ein einfaches Bild mit dem Text „Ths is a test“):

```
CORRECTED RESULT
This is a test
```

Das KI‑Modell korrigiert automatisch häufige Rechtschreibfehler, Interpunktionsfehler und Tokenisierungsprobleme.

## Schritt 8: Ressourcen bereinigen

`AsposeAI` reserviert nativen Speicher für das Modell. Durch das Entsorgen werden diese Ressourcen sofort freigegeben, was in langlaufenden Diensten essenziell ist.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Wenn Sie vergessen, `Dispose` aufzurufen, kann im Prozessmonitor ein steigender Speicherverbrauch sichtbar werden.

## Vollständiges ausführbares Beispiel

Kopieren Sie den folgenden Code in ein neues Konsolenprojekt (`dotnet new console`) und führen Sie es aus. Passen Sie `imagePath` und `DirectoryModelPath` nach Bedarf an.

```csharp
using System;
using System.IO;
using System.Drawing;               // Requires System.Drawing.Common on .NET Core
using Aspose.OCR;
using Aspose.OCR.AI;
using Aspose.OCR.Logging;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // Step 1: Optional logger
        // -------------------------------------------------
        ILogger logger = new ConsoleLogger();   // set to null to silence output

        // -------------------------------------------------
        // Step 2: Model configuration
        // -------------------------------------------------
        AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
        {
            AllowAutoDownload = true,
            DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
        };

        // -------------------------------------------------
        // Step 3: Initialise AI engine and spell‑check processor
        // -------------------------------------------------
        AsposeAI ai = new AsposeAI(logger);
        SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();
        ai.SetPostProcessor(spellChecker, modelConfig);

        // -------------------------------------------------
        // Step 4: Perform OCR on an image
        // -------------------------------------------------
        string imagePath = "sample-image.png";   // replace with your image file
        using var ocrEngine = new OcrEngine();
        ocrEngine.Image = Image.FromFile(imagePath);
        OcrResult ocrResult = ocrEngine.Recognize();

        // -------------------------------------------------
        // Step 5: Run spell‑check post‑processor
        // -------------------------------------------------
        ai.RunPostprocessor(ocrResult);

        // -------------------------------------------------
        // Step 6: Retrieve corrected text
        // -------------------------------------------------
        string corrected = spellChecker.GetResult()[0].RecognitionText;
        Console.WriteLine("CORRECTED RESULT");
        Console.WriteLine(corrected);

        // -------------------------------------------------
        // Step 7: Dispose of AI engine
        // -------------------------------------------------
        ai.Dispose();
    }
}
```

### Was zu überprüfen ist

1. Die erste Konsolenzeile sollte `CORRECTED RESULT` anzeigen.  
2. Die zweite Zeile muss den spell‑checked‑Text enthalten.  
3. Wenn der Modellordner leer ist, zeigt die Konsole den Download‑Fortschritt an (dank des Loggers).  

Falls Sie eine Ausnahme wie `ModelNotFoundException` erhalten, überprüfen Sie, ob `DirectoryModelPath` auf einen beschreibbaren Ort zeigt und Ihre Internetverbindung dem SDK den Zugriff auf Asposes CDN erlaubt.

## Häufige Fragen und Fehlersuche

| Frage | Antwort |
|----------|--------|
| **Brauche ich eine Internetverbindung?** | Nur beim ersten Durchlauf, wenn das Modell automatisch heruntergeladen wird. Nachfolgende Durchläufe verwenden die zwischengespeicherten Dateien. |
| **Kann ich den Prozessor auf mehreren Seiten ausführen?** | Ja. Nach `RunPostprocessor` ist der korrigierte Text jeder Seite über `spellChecker.GetResult()[i]` zugänglich. |
| **Ist der spell‑check‑Prozessor thread‑sicher?** | Die `AsposeAI`‑Instanz ist nicht thread‑sicher. Erstellen Sie pro Thread eine separate Instanz oder schützen Sie Aufrufe mit einem Lock. |
| **Was ist, wenn ich das Auto‑Download deaktivieren möchte?** | Setzen Sie `AllowAutoDownload = false` und legen Sie die Modelldateien manuell in `DirectoryModelPath` ab. |
| **Wie ändere ich die Sprache des spell‑check‑Modells?** | Verwenden Sie ein anderes Modellpaket (z. B. `en‑spell‑check.bin` für Englisch, `fr‑spell‑check.bin` für Französisch |

## Was Sie als Nächstes lernen sollten

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Spell‑Check‑Prozessor mit Aspose OCR AI erstellen – Vollständige Anleitung](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Wie man OCR mit Aspose ausführt – Vollständige Anleitung zum Hinzufügen eines Postprozessors](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [Wie man OCR mit Aspose AI ausführt – Schritt‑für‑Schritt‑Anleitung](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}