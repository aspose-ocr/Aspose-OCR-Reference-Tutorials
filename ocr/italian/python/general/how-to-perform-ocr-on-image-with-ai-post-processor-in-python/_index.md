---
category: general
date: 2026-12-29
description: Scopri come eseguire l'OCR su un'immagine in Python usando Aspose OCR,
  riconoscere il testo da un PNG e estrarre il testo da un'immagine scansionata con
  un post‑processore AI.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- recognize text from PNG
- extract text from scanned image
- load image for OCR
language: it
lastmod: 2026-12-29
og_description: Esegui OCR su un'immagine in Python usando Aspose OCR e un post‑processore
  AI. Questo tutorial mostra come riconoscere il testo da un PNG ed estrarre il testo
  da un'immagine scannerizzata in modo efficiente.
og_image_alt: Screenshot of Python code performing OCR on an image using Aspose OCR
  and AI
og_title: Esegui OCR su immagine con post‑processore AI – Guida Python
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  headline: How to perform OCR on image with AI post‑processor in Python
  type: TechArticle
- description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  name: How to perform OCR on image with AI post‑processor in Python
  steps:
  - name: Prerequisites
    text: '* Python 3.8+ installed on your machine. * An Aspose OCR license (or a
      free temporary key) – the code works with the community edition as well. * `asposeocr`
      and `asposeai` packages installed:'
  - name: Pro tip
    text: If your source is a JPEG or TIFF, simply change the file extension in the
      path; `load_image` automatically detects the format. This satisfies the secondary
      keyword **load image for OCR** without extra code.
  - name: Common question
    text: '*“What if the image contains multiple languages?”* Set `ocr_engine.language
      = "eng,spa"` (or any supported ISO‑639 codes) **before** calling `recognize()`
      to improve multilingual accuracy.'
  - name: Edge case handling
    text: '*Large documents*: For multi‑page PDFs converted to PNG, process each page
      in a loop and concatenate the results. *Memory limits*: Call `ai_processor.free_resources()`
      after processing a batch to release GPU/CPU memory.'
  type: HowTo
tags:
- OCR
- Python
- Aspose
- AI post‑processor
title: Come eseguire l'OCR su un'immagine con post‑processore AI in Python
url: /it/python/general/how-to-perform-ocr-on-image-with-ai-post-processor-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come eseguire OCR su immagine con post‑processore AI in Python

Se hai bisogno di **eseguire OCR su immagine** in un progetto Python, questa guida ti mostra una soluzione completa, pronta all'uso. Che la sorgente sia una pagina PDF scansionata salvata come PNG o una fotografia di un documento, vedrai come caricare l'immagine, riconoscere il testo da PNG e poi estrarre il testo da un'immagine scansionata con Aspose OCR e un post‑processore potenziato dall'AI.

Concluderai il tutorial con uno script eseguibile che stampa sia l'output OCR grezzo sia il testo corretto dall'AI, oltre a consigli per gestire scansioni di grandi dimensioni, formati non PNG e la pulizia delle risorse. Non è necessario consultare documentazione esterna—tutto ciò di cui hai bisogno è incluso qui sotto.

## Cosa imparerai

* Come **caricare l'immagine per OCR** usando `asposeocr.OcrEngine`.
* Come **riconoscere il testo da PNG** e ottenere una stringa di testo semplice.
* Come **estrarre il testo da un'immagine scansionata** con il post‑processore AI di Aspose per una maggiore precisione.
* Come liberare le risorse AI in modo sicuro dopo l'elaborazione.
* Gestione dei casi limite per scansioni multi‑pagina, diversi formati immagine e vincoli di memoria.

### Prerequisiti

* Python 3.8+ installato sulla tua macchina.  
* Una licenza Aspose OCR (o una chiave temporanea gratuita) – il codice funziona anche con l'edizione community.  
* `asposeocr` e `asposeai` pacchetti installati:

```bash
pip install asposeocr asposeai
```

---

## Eseguire OCR su immagine – passo 1: caricare l'immagine per OCR

La prima operazione è fornire al motore OCR un bitmap da analizzare. Il metodo `load_image` accetta un percorso file, uno stream `BytesIO` o un array NumPy. Per questo tutorial usiamo un file PNG che rappresenta un documento scansionato.

```python
import asposeocr
import asposeai

# Initialise the OCR engine
ocr_engine = asposeocr.OcrEngine()

# Load the image that you want to process
# Replace "YOUR_DIRECTORY/sample_scan.png" with the actual path to your file
ocr_engine.load_image("YOUR_DIRECTORY/sample_scan.png")
```

**Perché questo passo è importante:**  
Caricare l'immagine è l'unico punto in cui è possibile applicare pre‑elaborazione (ad es., ridimensionamento, binarizzazione). Se l'immagine è troppo grande, considera di ridimensionarla prima di chiamare `load_image` per ridurre l'uso di memoria e migliorare la velocità.

### Consiglio professionale
Se la tua sorgente è un JPEG o TIFF, basta cambiare l'estensione del file nel percorso; `load_image` rileva automaticamente il formato. Questo soddisfa la keyword secondaria **load image for OCR** senza codice aggiuntivo.

---

## Eseguire OCR su immagine – passo 2: riconoscere il testo da PNG

Una volta caricata l'immagine, chiama `recognize()` per ottenere il testo grezzo. Il metodo restituisce una stringa Unicode semplice che contiene le interruzioni di riga esattamente come le ha rilevate il motore OCR.

```python
# Perform OCR and get the raw text
raw_text = ocr_engine.recognize()   # returns plain text string
print("Raw OCR output:")
print(raw_text)
```

**Perché questo passo è importante:**  
`recognize()` è il nucleo dell'operazione **recognize text from PNG**. Esegue il modello OCR integrato di Aspose, che è veloce ma può generare errori su scansioni di bassa qualità. L'output è utile per una rapida validazione prima di applicare qualsiasi miglioramento AI.

### Domanda comune
*“E se l'immagine contiene più lingue?”*  
Imposta `ocr_engine.language = "eng,spa"` (o qualsiasi codice ISO‑639 supportato) **prima** di chiamare `recognize()` per migliorare l'accuratezza multilingue.

## Eseguire OCR su immagine – passo 3: creare un'istanza AsposeAI

Il post‑processore AI affina l'output OCR grezzo correggendo errori comuni (ad es., caratteri letti erroneamente, parole interrotte). L'istanziazione di `AsposeAI` scarica automaticamente il modello linguistico predefinito, quindi non è necessario gestire i file del modello manualmente.

```python
# Initialise the AI processor (downloads the default model if needed)
ai_processor = asposeai.AsposeAI()
```

**Perché questo passo è importante:**  
Il livello AI aggiunge una comprensione semantica del testo, particolarmente utile quando è necessario **extract text from scanned image** file che contengono tabelle, firme o caratteri insoliti.

## Eseguire OCR su immagine – passo 4: usare il post‑processore potenziato dall'AI

Passa la stringa OCR grezza a `run_postprocessor`. Il metodo restituisce una versione corretta, solitamente più leggibile e più vicina al documento originale.

```python
# Run the AI‑enhanced post‑processor
corrected_text = ai_processor.run_postprocessor(raw_text)

print("\nAI‑corrected output:")
print(corrected_text)
```

**Perché questo passo è importante:**  
Il modello AI applica correzione ortografica contestuale, ottimizzazione delle interruzioni di riga e inserimento della punteggiatura. In pratica, questo passo può aumentare l'accuratezza a livello di carattere dal ~85 % al >95 % su scansioni rumorose.

### Gestione dei casi limite
*Documenti di grandi dimensioni*: Per PDF multi‑pagina convertiti in PNG, elabora ogni pagina in un ciclo e concatena i risultati.  
*Limiti di memoria*: Chiama `ai_processor.free_resources()` dopo aver elaborato un batch per rilasciare la memoria GPU/CPU.

## Eseguire OCR su immagine – passo 5: pulire le risorse

Sia il motore OCR che il processore AI allocano risorse native. Liberarle esplicitamente previene perdite di memoria, specialmente in servizi a lungo termine.

```python


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Use OCR Python: Load Image and Extract Region Text](/ocr/english/python-java/general/how-to-use-ocr-python-load-image-and-extract-region-text/)
- [Python OCR tutorial – Extract Text from Image with Aspose](/ocr/english/python-java/general/python-ocr-tutorial-extract-text-from-image-with-aspose/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}