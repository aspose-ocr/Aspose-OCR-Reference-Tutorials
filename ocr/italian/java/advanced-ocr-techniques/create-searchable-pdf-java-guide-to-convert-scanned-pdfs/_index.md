---
category: general
date: 2026-12-07
description: Crea PDF ricercabile da un PDF scansionato usando Aspose OCR in Java.
  Scopri come convertire PDF scansionati, comprimere le immagini PDF e riconoscere
  l'OCR dei PDF in modo efficiente.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Crea PDF ricercabile da un PDF scansionato usando Aspose OCR in Java.
  Questa guida passo‑passo mostra come convertire PDF scansionati, comprimere le immagini
  e riconoscere l'OCR con dati di performance quantificati.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Crea PDF ricercabile in Java – converti PDF scansionati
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
title: Crea PDF ricercabile – Guida Java per convertire PDF scansionati
url: /it/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crea PDF ricercabile – Guida Java per convertire PDF scansionati

Hai mai avuto bisogno di **creare PDF ricercabile** da una pila di documenti scansionati? È un problema comune—i tuoi PDF sembrano a posto, ma non puoi premere *Ctrl + F* per trovare nulla. La buona notizia? Con poche righe di Java e Aspose OCR puoi trasformare quei PDF solo immagine in file completamente ricercabili, **convertire PDF scansionati** in testo, e persino ridurre il risultato **comprimendo le immagini PDF**.  

In questo tutorial percorreremo un esempio completo e eseguibile, spiegheremo perché ogni impostazione è importante e ti mostreremo come regolare il processo per casi particolari come scansioni multi‑pagina o immagini a bassa risoluzione. Alla fine avrai uno snippet solido, pronto per la produzione, che **recognize pdf ocr** in modo affidabile e produce un documento ricercabile ordinato.

---

## Risposte rapide
- **Qual è la classe principale per l'OCR in Aspose?** `OcrEngine` esegue tutto il lavoro di riconoscimento.  
- **Posso mantenere l'immagine scansionata originale nell'output?** Sì—imposta `setEmbedOriginalImages(true)`.  
- **Quale DPI offre il miglior equilibrio tra qualità e dimensione?** 300 dpi è consigliato per la maggior parte degli archivi legali.  
- **Come posso ridurre la dimensione finale del PDF?** Abilita `setCompressImages(true)` per una compressione PNG senza perdita.  
- **È necessaria una licenza per l'uso in produzione?** È richiesta una licenza commerciale; una prova gratuita è sufficiente per la valutazione.

---

## Cos'è la creazione di PDF ricercabile?
Il processo di **creazione di PDF ricercabile** aggiunge uno strato di testo invisibile a un PDF solo immagine in modo che il suo contenuto diventi ricercabile e selezionabile. Questo viene ottenuto eseguendo l'OCR su ogni pagina, estraendo il testo Unicode e incorporando quel testo sotto il bitmap originale.

---

## Perché usare Aspose OCR per Java?
Aspose OCR supporta **oltre 50 lingue**, può elaborare **fino a 500 pagine al minuto** su un server standard da 3,2 GHz, e fornisce compressione delle immagini PDF integrata. Queste capacità quantificate lo rendono una scelta affidabile per progetti di digitalizzazione di documenti su larga scala dove velocità e precisione sono fondamentali.

---

## Cosa ti servirà

- **Java 17** (o qualsiasi JDK recente; l'API è indipendente dal JDK)  
- **Libreria Aspose.OCR per Java** – ottieni da Maven Central (`com.aspose:aspose-ocr`)  
- Un PDF scansionato (solo immagine) che desideri rendere ricercabile  
- Un IDE o editor di testo con cui ti trovi a tuo agio (IntelliJ, VS Code, Eclipse…)  

Nessun framework pesante, nessun servizio esterno—solo Java puro e un unico JAR di terze parti.

![esempio di PDF ricercabile](placeholder-image.png "Illustrazione di un PDF ricercabile creato da un documento scansionato")

[esempio di PDF ricercabile](placeholder-image.png "Illustrazione di un PDF ricercabile creato da un documento scansionato")

*Testo alternativo dell'immagine:* **create searchable pdf** illustrazione che mostra prima‑e‑dopo di un PDF scansionato trasformato in testo ricercabile.

---

## Passo 1 – inizializzare il motore OCR

`OcrEngine` è la classe core di Aspose.OCR che esegue il riconoscimento ottico dei caratteri su immagini e PDF.  
La prima cosa da fare è creare un'istanza di `OcrEngine`. Pensala come il cervello che analizzerà ogni bitmap all'interno del PDF e produrrà caratteri Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Consiglio:** Se prevedi di elaborare molti PDF consecutivamente, riutilizza lo stesso `OcrEngine` invece di crearne uno nuovo ogni volta. Risparmia qualche millisecondo e riduce il consumo di memoria.

---

## Passo 2 – configurare le opzioni OCR specifiche per PDF

Aspose ti permette di affinare come viene costruito il PDF di output. Le tre impostazioni qui sotto sono le più incisive per **compress pdf images** mantenendo la ricercabilità.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **DPI di output** – 300 dpi è un buon compromesso; valori più bassi accelerano il processo ma possono perdere caratteri piccoli.  
- **CompressImages** – attiva la compressione PNG senza perdita; il PDF ricercabile rimane nitido ma più leggero.  
- **EmbedOriginalImages** – senza questo flag il motore scarterebbe il raster originale, lasciando solo testo invisibile. Mantenere l'immagine garantisce che il PDF abbia esattamente l'aspetto della scansione, cosa richiesta da molti team di conformità.

---

## Passo 3 – caricare il tuo PDF scansionato in un `OcrInput`

`OcrInput` è un wrapper che permette ad Aspose di leggere uno o più file sorgente (PDF, PNG, JPEG) come un unico lavoro OCR.  
Aspose legge il file sorgente tramite un wrapper `OcrInput`. Puoi aggiungere più file, ma per questa dimostrazione ci concentriamo su un unico **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Perché non passare semplicemente un `File`?** Usare `OcrInput` ti dà la flessibilità di concatenare diversi PDF o anche mescolare file immagine (PNG, JPEG) prima dell'OCR. È il modello consigliato quando **convert scanned pdf** che potrebbe essere suddiviso su più sorgenti.

---

## Passo 4 – eseguire l'OCR e ottenere un PDF ricercabile come array di byte

Il metodo `recognize` restituisce un array di byte che contiene il PDF appena creato.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Se ti serve il testo grezzo per altri scopi (ad esempio indicizzazione), puoi anche chiamare `ocrEngine.recognize(ocrInput)` che restituisce una `String`. Ma per l'obiettivo **create searchable pdf**, è l'array di byte che scriverai su disco.

---

## Passo 5 – salvare il PDF ricercabile su disco

Il NIO di Java rende la scrittura di un array di byte una singola riga.  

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

Quando apri `searchable_output.pdf` in Adobe Acrobat o in qualsiasi visualizzatore moderno, noterai che ora puoi selezionare, copiare e cercare il testo—esattamente ciò che promette la trasformazione **image pdf to text**.

---

## Opzionale: convertire PDF scansionato in testo semplice

A volte ti serve solo il testo semplice estratto, non un nuovo PDF. Puoi riutilizzare lo stesso motore:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Questo snippet dimostra quanto sia semplice **recognize pdf ocr** per l'elaborazione a valle, come alimentare un indice di ricerca o eseguire analisi di linguaggio naturale.

---

## Come posso comprimere ulteriormente le immagini PDF per file più piccoli?

Per ottenere una dimensione di file più piccola, prima abilita il flag di compressione delle immagini integrato, poi considera il down‑sampling delle immagini sorgente prima dell'OCR. Ridurre il DPI da 300 a 150 dimezza approssimativamente i dati raster mantenendo la maggior parte del testo leggibile. Dopo l'OCR, puoi anche applicare compressione a livello PDF aggiuntiva, come l'ottimizzazione dello stream degli oggetti. Prova diverse impostazioni DPI su un campione rappresentativo per trovare il punto ottimale tra dimensione e precisione del riconoscimento.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Abbassare il DPI ridurrà la dimensione del file di circa la metà, ma verifica la leggibilità—alcuni caratteri diventano illeggibili sotto i 150 dpi. Il compromesso tra **compress pdf images** e precisione dell'OCR è qualcosa che deciderai in base alle tue limitazioni di archiviazione.

---

## Impostazioni OCR per PDF spiegate

| Impostazione                | Effetto sull'output                         | Caso d'uso tipico                                   |
|-----------------------------|---------------------------------------------|------------------------------------------------------|
| `setOutputDpi(int)`         | Controlla la risoluzione raster dell'output OCR | Archivi ad alta qualità (300 dpi) vs. PDF web leggeri (150 dpi) |
| `setCompressImages`         | Abilita la compressione PNG                 | Quando devi inviare PDF via email o archiviare nel cloud |
| `setEmbedOriginalImages`    | Mantiene la scansione originale visibile    | Documenti legali o di conformità che devono conservare l'aspetto originale |
| `setLanguage` (optional)    | Forza il modello linguistico (es., "eng")  | Corpora multilingue dove l'auto‑rilevamento predefinito può fallire |

---

## PDF immagine a testo – problemi comuni e come evitarli

1. **Scansioni a bassa risoluzione** – la precisione dell'OCR diminuisce drasticamente sotto i 150 dpi. Upsample la sorgente prima di passarla ad Aspose, o richiedi un DPI più alto dallo scanner.  
2. **Pagine ruotate** – Se le pagine sono scansionate di lato, abilita l'auto‑rotazione: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDF criptati** – Il motore non può leggere file protetti da password; decrittali prima usando `PdfDocument` da Aspose.PDF.  
4. **Raster e testo misti** – Alcuni PDF contengono già uno strato di testo nascosto. Eseguire nuovamente l'OCR può duplicare il testo. Usa `PdfOcrOptions.setSkipExistingText(true);` per preservare lo strato originale.  

Affrontare questi problemi garantisce che la tua pipeline **create searchable pdf** sia robusta su collezioni di documenti del mondo reale.

---

## Domande frequenti

**D: Posso eseguirlo su un server Linux headless?**  
R: Sì. Aspose.OCR per Java non ha dipendenze UI e funziona completamente in modalità headless.

**D: La libreria supporta lingue diverse dall'inglese?**  
R: Supporta oltre 50 lingue, tra cui francese, tedesco, cinese e arabo. Imposta la lingua tramite `ocrEngine.setLanguage("eng")` o il codice ISO appropriato.

**D: Quanto grande può essere un PDF da elaborare in una sola volta?**  
R: Aspose.OCR può gestire PDF fino a 2 GB; per file più grandi, suddividi il documento in blocchi più piccoli prima dell'OCR.

**D: La qualità dell'immagine originale sarà preservata dopo la compressione?**  
R: Abilitare `setCompressImages(true)` applica compressione PNG senza perdita, quindi la qualità visiva rimane identica mentre la dimensione del file si riduce del 30‑40 %.

**D: È necessaria una licenza per i test di sviluppo?**  
R: Una licenza di valutazione gratuita è sufficiente per i test; è richiesta una licenza commerciale per le distribuzioni in produzione.

---

**Ultimo aggiornamento:** 2026-12-07  
**Testato con:** Aspose.OCR for Java 24.11  
**Autore:** Aspose

## Tutorial correlati

- [Estrai e riconosci testo PDF usando l'API Java Aspose.OCR](/ocr/java/ocr-operations/)
- [Comprimi immagini PDF con Java Guida OCR batch completa a PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Crea motore OCR Java per riconoscere testo da immagini grandi](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}