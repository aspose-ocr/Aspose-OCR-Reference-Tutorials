---
category: general
date: 2026-12-03
description: esegui il post‑processore di correzione ortografica con Aspose OCR –
  guida passo‑passo che copre anche la configurazione di Aspose AI, il download del
  modello e la gestione dei risultati.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: it
lastmod: 2026-12-03
og_description: Esegui immediatamente il postprocessore di correzione ortografica.
  Scopri come configurare Aspose AI, collegare un processore di correzione ortografica
  e recuperare il testo OCR corretto in C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Esegui il post‑processore di correzione ortografica con Aspose OCR – guida
  completa C#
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
title: Come eseguire il postprocessore di correzione ortografica con Aspose OCR e
  IA
url: /it/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come eseguire il postprocessore di correzione ortografica usando Aspose OCR e AI

Se hai bisogno di **eseguire il postprocessore di correzione ortografica** sull'output OCR, questa guida ti mostra una soluzione completa, pronta all'uso. Che tu stia pulendo fatture scansionate, elaborando moduli o migliorando il testo estratto da foto, i passaggi seguenti ti consentono di collegare il processore di correzione ortografica alimentato dall'AI di Aspose a qualsiasi oggetto `OcrResult`.

Vedrai come configurare il modello AI, abilitare i download automatici e recuperare il testo corretto senza uscire dall'ambiente C#. Il tutorial copre anche la registrazione opzionale, la pulizia delle risorse e le problematiche comuni.

## Prerequisiti

* .NET 6.0 o successivo (il codice funziona anche con .NET Framework 4.7+)
* Una licenza valida di Aspose OCR (o una licenza di valutazione temporanea)
* I pacchetti NuGet `Aspose.OCR` e `Aspose.OCR.AI`
* Familiarità di base con C# async/await (non richiesto per questo esempio sincrono, ma utile per carichi di lavoro più grandi)

> **Consiglio professionale:** Conserva la cartella del modello su un'unità SSD veloce; i file del modello AI possono essere di diverse centinaia di megabyte.

## Cosa copre il tutorial

* Configurare un logger opzionale per l'output diagnostico  
* Configurare `AsposeAIModelConfig` per il download automatico del modello di correzione ortografica più recente  
* Inizializzare `AsposeAI` e collegare un `SpellCheckAIProcessor`  
* Eseguire il passaggio **run spellcheck postprocessor** su un `OcrResult` preesistente  
* Estrarre e visualizzare il testo corretto  
* Disporre correttamente del motore AI per liberare le risorse native  

Terminerai con un'applicazione console eseguibile che stampa il testo OCR corretto sulla console.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagramma che mostra come eseguire il postprocessore di correzione ortografica sui risultati OCR usando Aspose OCR"}

## Passo 1: Installare i pacchetti NuGet richiesti

Apri la cartella del tuo progetto in un terminale ed esegui:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Questi pacchetti includono il motore OCR di base, l'estensione AI e le astrazioni di logging necessarie per il **processore di correzione ortografica**.

## Passo 2: Creare un logger opzionale

Il logging è utile mentre regoli i percorsi del modello o risolvi i problemi di download di rete. Se preferisci un'esecuzione silenziosa, imposta il logger su `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Il logger implementa `ILogger`; Aspose AI scrive messaggi informativi come “Downloading model …” solo quando è presente un logger.

## Passo 3: Configurare il modello AI

Il modello di correzione ortografica risiede in una cartella che specifichi. Impostare `AllowAutoDownload` su `true` indica al SDK di scaricare automaticamente il modello se manca.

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

> **Perché è importante:** Senza un `DirectoryModelPath` valido, il motore AI non può individuare i file del modello, e `RunPostprocessor` genererà un'eccezione. Il download automatico ti salva dal copiare manualmente grandi archivi di modelli.

## Passo 4: Inizializzare AsposeAI e collegare il processore di correzione ortografica

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` collega il processore al motore e garantisce che la configurazione del modello sia applicata solo a questo processore. Puoi collegare più post‑processor (ad esempio, il rilevamento della lingua) chiamando nuovamente `SetPostProcessor` con un'istanza diversa.

## Passo 5: Ottenere un `OcrResult` dal motore OCR di base

Il passaggio **run spellcheck postprocessor** si aspetta un `OcrResult` prodotto da `OcrEngine`. Di seguito è riportato un esempio minimale che legge un file immagine ed esegue l'OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Caso limite:** Se l'immagine è sfocata o contiene caratteri non latini, il motore OCR può restituire testo a bassa confidenza. Il processore di correzione ortografica funziona al meglio su script latino ad alta confidenza; altrimenti, considera di pre‑elaborare l'immagine (raddrizzare, binarizzare) prima dell'OCR.

## Passo 6: Eseguire il post‑processore di correzione ortografica

Ora invochi l'operazione principale su cui si basa il tutorial – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

Il metodo modifica lo stato interno di `spellChecker`. Non è necessario un valore di ritorno perché il processore memorizza il suo output internamente.

## Passo 7: Recuperare e visualizzare il testo corretto

Dopo che il post‑processore ha terminato, puoi leggere il testo corretto dalla collezione dei risultati del processore.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Output previsto** (esempio per un'immagine semplice contenente “Ths is a test”):

```
CORRECTED RESULT
This is a test
```

Il modello AI corregge automaticamente errori ortografici comuni, errori di punteggiatura e problemi di tokenizzazione.

## Passo 8: Pulire le risorse

`AsposeAI` allocca memoria nativa per il modello. Disporre dell'oggetto rilascia queste risorse prontamente, il che è essenziale nei servizi a lunga esecuzione.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Se dimentichi di chiamare `Dispose`, potresti vedere un aumento dell'uso di memoria nel monitor dei processi.

## Esempio completo eseguibile

Copia il codice seguente in un nuovo progetto console (`dotnet new console`) ed eseguilo. Regola `imagePath` e `DirectoryModelPath` secondo necessità.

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

### Cosa verificare

1. La prima riga della console dovrebbe leggere `CORRECTED RESULT`.  
2. La seconda riga deve contenere il testo corretto ortograficamente.  
3. Se la cartella del modello è vuota, la console mostrerà l'avanzamento del download (grazie al logger).  

Se incontri un'eccezione come `ModelNotFoundException`, verifica che `DirectoryModelPath` punti a una posizione scrivibile e che la tua connessione internet consenta al SDK di raggiungere la CDN di Aspose.

## Domande comuni e risoluzione dei problemi

| Domanda | Risposta |
|----------|--------|
| **Ho bisogno di una connessione internet?** | Solo per la prima esecuzione quando il modello viene scaricato automaticamente. Le esecuzioni successive usano i file nella cache. |
| **Posso eseguire il processore su più pagine?** | Sì. Dopo `RunPostprocessor`, il testo corretto di ogni pagina è accessibile tramite `spellChecker.GetResult()[i]`. |
| **Il processore di correzione ortografica è thread‑safe?** | L'istanza `AsposeAI` non è thread‑safe. Crea un'istanza separata per thread o proteggi le chiamate con un lock. |
| **Cosa succede se voglio disabilitare il download automatico?** | Imposta `AllowAutoDownload = false` e posiziona manualmente i file del modello in `DirectoryModelPath`. |
| **Come cambio la lingua del modello di correzione ortografica?** | Usa un pacchetto modello diverso (ad esempio, `en‑spell‑check.bin` per l'inglese, `fr‑spell‑check.bin` per il francese |

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea Processore di Correzione Ortografica con Aspose OCR AI – Guida Completa](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Come eseguire OCR con Aspose – Guida completa per aggiungere un postprocessore](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [come eseguire OCR con Aspose AI – Guida passo‑passo](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}