---
category: general
date: 2026-12-18
description: Esegui OCR su un'immagine usando Aspose.OCR in C#. Scopri come estrarre
  il testo dall'immagine, convertire l'immagine in testo e riconoscere il testo da
  file PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: it
lastmod: 2026-12-18
og_description: Esegui OCR su un'immagine usando Aspose.OCR in C#. Questo tutorial
  ti mostra come estrarre testo dall'immagine, convertire l'immagine in testo e leggere
  il testo da file PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Esegui OCR su un'immagine con Aspose.OCR – guida passo‑passo C#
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
title: Esegui OCR su immagine con Aspose.OCR in C# – guida completa
url: /it/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Eseguire OCR su immagini con Aspose.OCR in C# – guida completa

Se hai bisogno di **perform OCR on image** file in un progetto .NET, questa guida ti fornisce una soluzione pronta all'uso. Usando Aspose.OCR puoi **extract text from image**, **convert image to text** e **recognize text from PNG** asset con poche righe di codice C#.

Vedrai un esempio completo, end‑to‑end, che carica un modulo di lingua cirillica, fornisce un'immagine PNG al motore e stampa la stringa riconosciuta sulla console. Nessun servizio esterno, nessuna configurazione nascosta—solo il codice che puoi copiare, incollare ed eseguire.

Al termine del tutorial sarai in grado di **read text from image** file di qualsiasi formato supportato e integrare il risultato nelle tue applicazioni.

---

## Cosa ti servirà

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR è destinato a .NET Standard 2.0+, quindi .NET 6+ offre la migliore esperienza di runtime |
| Visual Studio 2022 (or any C# IDE) | Per compilare e fare il debug del campione |
| Aspose.OCR NuGet package | Fornisce la classe `OcrEngine` e il supporto linguistico |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Dimostra **recognize text from PNG** e **read text from image** |

Installa il pacchetto dalla riga di comando:

```bash
dotnet add package Aspose.OCR
```

---

## Passo 1 – creare e configurare il motore OCR

Il primo passo è istanziare il motore OCR. Questo oggetto possiede tutta la configurazione necessaria per il riconoscimento, come la selezione della lingua e la gestione dell'immagine.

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

**Pro tip:** Se prevedi di elaborare molte immagini in un ciclo, mantieni la stessa istanza di `OcrEngine` e cambia solo la proprietà `Image` tra le chiamate. Questo evita l'overhead di ricaricare i dati della lingua ripetutamente.

---

## Passo 2 – selezionare il modulo lingua

Aspose.OCR supporta più di 60 lingue. Per ottenere risultati accurati devi indicare al motore quale lingua/e aspettarsi. L'API moderna utilizza la proprietà `Language` invece di un metodo separato `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Se l'immagine contiene più lingue, assegna la lingua che copre la maggioranza dei caratteri; Aspose.OCR può gestire script misti automaticamente.

---

## Passo 3 – caricare l'immagine sorgente

Il motore OCR funziona con la classe `Image` fornita da Aspose.OCR. Puoi caricare JPEG, BMP, PNG, TIFF e molti altri formati. Qui carichiamo un file PNG situato nella cartella `Resources` del progetto.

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

**Common error:** Dimenticare il percorso relativo corretto genera una `FileNotFoundException`. Usare `Path.Combine` come mostrato previene questo problema.

---

## Passo 4 – eseguire il processo di riconoscimento

Chiamare `Recognize()` avvia la pipeline OCR. Restituisce `true` quando il testo è stato rilevato con successo.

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

Se `success` è `false`, puoi recuperare le informazioni diagnostiche dall'oggetto `OcrResult`.

---

## Passo 5 – output della stringa riconosciuta

Quando il riconoscimento ha successo, la proprietà `Text` del risultato contiene i caratteri estratti. Questo soddisfa il requisito **convert image to text**.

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

### Output atteso della console

```
Recognized text:
Привет мир!
```

L'output esatto dipende dal contenuto di `sample_cyrillic.png`. Se l'immagine contiene testo in inglese, il risultato sarà la corrispondente stringa in inglese.

---

## Opzionale: elaborare un batch di immagini

Se hai bisogno di **extract text from image** file in una cartella, avvolgi la logica in un ciclo. La stessa istanza di `OcrEngine` viene riutilizzata per ogni file.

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

Questo schema mantiene basso l'uso della memoria e dimostra come elaborare batch di **read text from image** in modo efficiente.

---

## Suggerimenti per una maggiore accuratezza

| Suggerimento | Spiegazione |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` migliora il contrasto prima del riconoscimento. |
| **Adjust the OCR configuration** | Imposta `ocrEngine.Config.Deskew` o `ocrEngine.Config.NoiseRemoval` quando si gestiscono scansioni inclinate. |
| **Use a high‑resolution source** | Immagini con risoluzione ≥ 300 dpi producono risultati più affidabili. |
| **Validate the output** | Post‑processa `result.Text` con regex o librerie di correzione ortografica per catturare artefatti OCR. |

---

## Domande frequenti

**Q: Posso riconoscere testo da file JPEG o BMP?**  
A: Sì. Il metodo `Image.Load` rileva automaticamente il formato, quindi lo stesso codice funziona per JPEG, BMP, TIFF e GIF.

**Q: E se la mia immagine contiene sia caratteri cirillici che inglesi?**  
A: Imposta la lingua su uno script che copre entrambi, ad esempio `Language.Cyrillic`. Aspose.OCR può gestire script misti senza chiamate aggiuntive.

**Q: È possibile ottenere un punteggio di confidenza per ogni parola?**  
A: A partire da Aspose.OCR 23.3, l'oggetto `OcrResult` fornisce una collezione `Words` dove ogni `Word` ha una proprietà `Confidence`. Sostituisci il semplice output `result.Text` con un ciclo che legge questi valori se ti serve una valutazione dettagliata.

---

## Conclusione

Ora hai un esempio completo, pronto per la produzione, che **perform OCR on image** file usando Aspose.OCR in C#. La guida ha illustrato la creazione del motore, la selezione della lingua appropriata, il caricamento di un'immagine PNG e la stampa della stringa estratta—coprendo ogni passaggio necessario per **extract text from image**, **convert image to text** e **recognize text from PNG**.

Da qui puoi:

* Esplorare moduli linguistici aggiuntivi (`Language.Spanish`, `Language.Arabic`, ecc.)  
* Memorizzare il risultato OCR in un database o indice di ricerca  
* 

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come eseguire OCR in C# – Estrarre testo da immagine usando Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Come eseguire OCR in C# – Convertire immagine in testo con Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Eseguire OCR su immagini con Aspose.OCR per .NET – Convertire immagine in testo](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}