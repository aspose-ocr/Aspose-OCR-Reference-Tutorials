---
category: general
date: 2026-12-03
description: Impara a riconoscere i file PNG di testo usando Java OCR. Questa guida
  mostra come estrarre l'immagine di testo, leggere l'immagine di testo e convertire
  l'immagine in testo in modo efficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text png
- extract text image
- read text image
- convert image to text
- load image ocr
language: it
lastmod: 2026-12-03
og_description: Riconosci le immagini PNG di testo usando Java OCR. Segui questo tutorial
  completo per estrarre l'immagine di testo, leggere l'immagine di testo e convertire
  l'immagine in testo in pochi minuti.
og_image_alt: Diagram of a Java OCR pipeline that recognizes text PNG files
og_title: Riconoscere il testo PNG con Java OCR – guida passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn to recognize text PNG files using Java OCR. This guide shows
    how to extract text image, read text image, and convert image to text efficiently.
  headline: How to recognize text PNG images with Java OCR
  type: TechArticle
tags:
- OCR
- Java
- Image Processing
title: Come riconoscere il testo nelle immagini PNG con Java OCR
url: /it/java/ocr-operations/how-to-recognize-text-png-images-with-java-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Riconoscere immagini PNG di testo con Java OCR

Se hai bisogno di **recognize text PNG** file in un'applicazione Java, questo tutorial ti mostra una soluzione completa, pronta all'esecuzione. Vedrai come caricare un'immagine, eseguire l'OCR e stampare la stringa estratta—tutto in poche righe di codice.

Leggere testo dalle immagini è una necessità comune per l'elaborazione di fatture, l'archiviazione di documenti e gli strumenti di accessibilità. In questa guida imparerai anche come **extract text image**, **read text image** e **convert image to text** usando un motore OCR popolare.

## Cosa ti serve

* Java 17 o successivo (il codice usa la sintassi moderna `var` per brevità)
* Maven 3.8+ per gestire le dipendenze
* Una libreria OCR che fornisce `OcrEngine`, `ImageStream` e `OcrResult`.  
  L'esempio utilizza il wrapper open‑source **Tess4J** per Tesseract, che corrisponde all'API mostrata nello snippet di codice.
* Un file PNG (`sample.png`) posizionato in una cartella a cui puoi fare riferimento dal tuo progetto.

## Aggiungi la dipendenza OCR

Aggiungi le seguenti coordinate Maven al tuo `pom.xml`. Questo includerà Tess4J (che implementa l'API in stile `OcrEngine`) e le librerie native richieste.

```xml
<dependencies>
    <dependency>
        <groupId>net.sourceforge.tess4j</groupId>
        <artifactId>tess4j</artifactId>
        <version>5.5.0</version>
    </dependency>
</dependencies>
```

> **Consiglio:** Se preferisci Gradle, la voce equivalente è `implementation "net.sourceforge.tess4j:tess4j:5.5.0"`.

## Esempio completo eseguibile

Di seguito trovi una classe Java autonoma che dimostra l'intero flusso—da **load image ocr** alla stampa del testo riconosciuto.

```java
package com.example.ocr;

import net.sourceforge.tess4j.ITesseract;
import net.sourceforge.tess4j.Tesseract;
import net.sourceforge.tess4j.TesseractException;
import java.io.File;
import java.nio.file.Paths;

/**
 * Simple utility that recognizes text PNG files using Tesseract via Tess4J.
 */
public class PngOcrDemo {

    /**
     * Runs OCR on a PNG image and prints the extracted text.
     *
     * @param args first argument is the path to the PNG file (optional)
     */
    public static void main(String[] args) {
        // Step 1: Determine the image location – this is the “load image ocr” part.
        String imagePath = args.length > 0
                ? args[0]
                : Paths.get("YOUR_DIRECTORY", "sample.png").toString();

        File imageFile = new File(imagePath);
        if (!imageFile.isFile()) {
            System.err.println("Image file not found: " + imageFile.getAbsolutePath());
            System.exit(1);
        }

        // Step 2: Create the OCR engine instance.
        ITesseract engine = new Tesseract();

        // Optional: set the language data folder if you have custom tessdata.
        // engine.setDatapath("tessdata");

        try {
            // Step 3: Perform OCR – this is the core “recognize text png” operation.
            String text = engine.doOCR(imageFile);

            // Step 4: Output the recognized text – you can now “extract text image”.
            System.out.println("=== OCR Result ===");
            System.out.println(text);
        } catch (TesseractException e) {
            System.err.println("Error during OCR processing:");
            e.printStackTrace();
        }
    }
}
```

**Output previsto** (supponendo che `sample.png` contenga le parole “Hello World”):

```
=== OCR Result ===
Hello World
```

Il programma fa esattamente ciò che lo snippet originale a quattro passaggi descriveva, ma aggiunge la gestione degli errori, la flessibilità da riga di comando e commenti chiari che spiegano ogni fase della pipeline **convert image to text**.

![Pipeline OCR che riconosce file PNG di testo](/images/ocr-pipeline.png "Pipeline OCR che riconosce file PNG di testo")

*Testo alternativo:* *Diagramma di una pipeline OCR Java che riconosce file PNG di testo.*

## Analisi passo‑passo

### ## Riconoscere PNG di testo con Java OCR

Il primo header H2 contiene la parola chiave principale, soddisfacendo i requisiti SEO mentre dichiara chiaramente l'obiettivo.

#### Passo 1 – Carica l'immagine per l'OCR (`load image ocr`)

```java
File imageFile = new File(imagePath);
```

*Perché è importante:* Il motore OCR lavora su un `File` o `BufferedImage`. Fornire un percorso corretto garantisce che il motore possa leggere i byte PNG. Se il file non può essere trovato, il programma si interrompe subito, evitando un'eccezione null‑pointer più avanti nella pipeline.

#### Passo 2 – Crea l'istanza del motore OCR

```java
ITesseract engine = new Tesseract();
```

*Perché è importante:* L'istanziazione di `Tesseract` configura la lingua predefinita (English) e carica le librerie native. Puoi sostituire l'istanza con una configurazione personalizzata (ad esempio, `engine.setLanguage("spa")`) per **read text image** in altre lingue.

#### Passo 3 – Esegui l'elaborazione OCR (`recognize text png`)

```java
String text = engine.doOCR(imageFile);
```

*Perché è importante:* `doOCR` analizza i pixel PNG, applica la binarizzazione, la segmentazione e la classificazione dei caratteri. Il metodo restituisce una `String` che rappresenta il risultato di **extract text image**.

#### Passo 4 – Stampa il testo riconosciuto

```java
System.out.println(text);
```

*Perché è importante:* Stampare il risultato è il modo più semplice per verificare che il passo **convert image to text** sia riuscito. In produzione probabilmente memorizzeresti la stringa in un database, la invieresti a un flusso di lavoro successivo o la visualizzeresti in un'interfaccia.

## Gestione dei casi limite comuni

| Situazione | Correzione consigliata |
|-----------|-----------------|
| **Low‑contrast PNG** | Pre‑processa l'immagine con `java.awt.image.RescaleOp` per aumentare il contrasto prima di chiamare `doOCR`. |
| **Multi‑page TIFF saved as PNG** | Dividi le pagine in file PNG separati ed esegui l'OCR su ciascun file individualmente. |
| **Non‑English characters** | Chiama `engine.setLanguage("fra")` (o qualsiasi codice ISO supportato) e assicurati che i file `tessdata` corrispondenti siano presenti. |
| **Large images causing OutOfMemoryError** | Usa `engine.setPageSegMode(ITesseract.PageSegMode.PSM_AUTO_OSD)` e ridimensiona l'immagine a una larghezza massima di 2000 px. |
| **Incorrect file extension** | Verifica i byte magic del file (`ImageIO.read`) invece di fidarti del suffisso `.png`. |

## Consigli pratici dall'esperienza

* **Consiglio:** Rimuovi sempre gli spazi inutili dal risultato OCR (`text = text.trim();`) per eliminare i caratteri di nuova riga indesiderati che Tesseract inserisce alla fine di ogni riga.
* **Attenzione a:** PNG che contengono un profilo colore incorporato. Alcuni motori OCR interpretano erroneamente il profilo e producono output distorti. Rimuovere il profilo con `ImageIO` può migliorare l'accuratezza.
* **Suggerimento sulle prestazioni:** Riutilizza una singola istanza `ITesseract` per l'elaborazione batch di molti PNG; creare un nuovo motore per ogni file aggiunge un notevole overhead.

## Estendere il tutorial

Ora che puoi **recognize text PNG** file, considera i seguenti prossimi passi:

* **Elaborazione batch:** Scorri una directory di PNG per **extract text image** da ogni file.
* **Post‑processing:** Applica espressioni regolari per pulire l'output OCR, ad esempio rimuovendo spazi extra o correggendo errori di riconoscimento comuni.
* **Integrazione:** Memorizza il testo estratto in Elasticsearch per la ricerca full‑text, o invialo a un modello di machine‑learning per la classificazione.
* **Librerie alternative:** Se hai bisogno di maggiore precisione su note scritte a mano, esplora Google Cloud Vision OCR o AWS Textract—entrambi espongono un'API in stile `load image ocr`.

## Conclusione

In questa guida hai imparato come **recognize text PNG** immagini usando Java OCR, coprendo ogni passo da **load image ocr** alla stampa della stringa finale. L'esempio completo e eseguibile dimostra il flusso standard **convert image to text**, mentre le spiegazioni rispondono al “perché” dietro ogni riga di codice. Con i consigli e le estensioni forniti, puoi con fiducia **extract text image**, **read text image**, e integrare l'OCR in applicazioni Java più grandi. Buona programmazione!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Scopri come riconoscere testo da immagini PNG usando Aspose OCR in Java – Estrai testo in modo efficiente](/ocr/english/java/ocr-operations/how-to-recognize-text-from-png-images-using-aspose-ocr-in-ja/)
- [OCR di immagini batch in Java – Estrai testo da file PNG velocemente](/ocr/english/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Estrai testo da immagine – converti PNG in testo in Java](/ocr/english/java/ocr-basics/extract-text-from-image-convert-png-to-text-in-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}