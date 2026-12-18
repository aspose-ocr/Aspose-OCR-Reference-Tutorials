---
category: general
date: 2026-12-18
description: Aggiungi la dipendenza Maven per Java OCR, imposta una regione di interesse
  e estrai il testo da un'immagine di ricevuta utilizzando Aspose OCR in Java.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Aggiungi la dipendenza Maven per Java OCR di Aspose OCR e scopri come
  configurare la libreria, impostare una regione di interesse e estrarre il testo
  da un'immagine di ricevuta in poche righe di codice.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Dipendenza Maven per Java OCR – Come aggiungere la libreria Aspose OCR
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
title: Come aggiungere la dipendenza Maven per Java OCR e definire la ROI
url: /it/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come aggiungere la dipendenza Maven per Java OCR e definire ROI

Se hai bisogno di **riconoscere testo in Java** ma vuoi limitare la scansione a una parte specifica di un'immagine, il primo passo è aggiungere la **dipendenza Maven per Java OCR** per Aspose OCR. Questo tutorial ti guida nell'aggiungere l'artifact Maven, configurare una regione di interesse (ROI) e estrarre il testo desiderato—perfetto per elaborare ricevute, fatture o qualsiasi documento in cui il testo rilevante si trovi in una posizione prevedibile.

## Risposte rapide
- **Quale coordinata Maven aggiunge il motore OCR?** `com.aspose:aspose-ocr:24.10` (or latest).
- **Quale classe rappresenta il motore OCR?** `OcrEngine`.
- **Come limitare l'OCR a un rettangolo?** Pass a `java.awt.Rectangle` to `RecognitionSettings.setRegionOfInterest`.
- **Posso estrarre testo da un'immagine di ricevuta?** Yes—set the ROI around the total line and call `recognizeImage`.
- **È necessaria una licenza per la produzione?** A commercial license is required; a free trial works for evaluation.

## Cos'è la dipendenza Maven per Java OCR?
La `java ocr maven dependency` è l'artifact Maven che porta la libreria Aspose OCR nel tuo progetto Java. Aggiungendola vengono scaricati tutti i binari necessari, i pacchetti linguistici e le risorse native, consentendoti di eseguire OCR senza servizi esterni.

## Perché usare una regione di interesse (ROI) con Aspose OCR?
Concentrare l'OCR su un rettangolo specifico elimina l'elaborazione non necessaria di parti irrilevanti dell'immagine, il che può ridurre l'uso della CPU fino al 70 % e diminuire i riconoscimenti falsi‑positivi di circa il 40 %. Questo è particolarmente vantaggioso quando si elaborano grandi lotti di ricevute o fatture in cui solo una piccola area contiene il testo necessario.

## Cosa ti servirà
- Java 17 (o qualsiasi JDK recente).  
- La dipendenza Maven Aspose.OCR (vedi la sezione successiva).  
- Un file immagine come `receipt.png` che contiene il testo che desideri estrarre.  
- Un IDE come IntelliJ IDEA, Eclipse o VS Code.

Questo è tutto. Nessun servizio esterno, nessun framework pesante.

## Come aggiungere la dipendenza Maven per Java OCR?
Per includere Aspose OCR nel tuo progetto, aggiungi le coordinate Maven per la libreria come dipendenza. Maven scaricherà quindi i file JAR richiesti e le risorse native durante la compilazione, rendendo le classi OCR disponibili al tuo codice.

Aggiungi la seguente voce al tuo `pom.xml` all'interno della sezione `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

Dopo aver salvato il file, Maven scarica automaticamente la libreria. Ora puoi importare le classi Aspose OCR nei tuoi file sorgente Java.

## Passo 1: inizializzare il motore OCR – la base di qualsiasi tutorial Java OCR
`OcrEngine` è la classe principale in Aspose OCR che carica i dati linguistici ed esegue l'analisi delle immagini per estrarre il testo.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Consiglio:** Mantieni il motore come singleton quando elabori molte immagini; evita il caricamento ripetuto dei pacchetti linguistici.

## Passo 2: definire la regione di interesse – individuare l'area esatta per riconoscere il testo in Java
`java.awt.Rectangle` rappresenta un'area rettangolare definita dalle coordinate dell'angolo superiore sinistro (x, y) e dalla sua larghezza e altezza in pixel.  
`RecognitionSettings.setRegionOfInterest` indica al motore OCR di limitare l'elaborazione al rettangolo specificato.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

Concentrandoti sul rettangolo che contiene l'importo totale su una ricevuta, velocizzi l'OCR e riduci al minimo le parole non correlate restituite.

## Passo 3: eseguire il riconoscimento – il cuore del nostro tutorial Java OCR
`OcrResult` contiene il risultato dell'operazione OCR, includendo il testo estratto e le informazioni di confidenza.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Avvolgi la chiamata in un blocco try‑catch se hai bisogno di una gestione degli errori robusta; per questa guida l'approccio diretto mantiene il flusso chiaro.

## Passo 4: output del testo estratto – verifica di aver definito correttamente la ROI
Stampa il risultato con `ocrResult.getText()`. La console mostrerà solo il testo che si trova all'interno della ROI.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Output previsto
Se il rettangolo in basso a destra contiene la parola **TOTAL $12.34**, la console stampa:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

Una stringa vuota indica che il rettangolo non interseca alcun carattere riconoscibile—usala come rapido controllo di coerenza per le tue coordinate.

## Problemi comuni e come evitarli – una mini FAQ per il tutorial Java OCR
- **Coordinate fuori di una unità?** `Rectangle` utilizza l'indicizzazione a zero; espandi larghezza/altezza di qualche pixel se i caratteri appaiono tagliati.  
- **Problemi di scaling dell'immagine?** Calcola la ROI sulle dimensioni dell'immagine *scalata*, non sulla dimensione originale.  
- **Lingue multiple?** Imposta `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (o un'altra lingua supportata) prima di chiamare `recognizeImage`. Aspose OCR supporta **oltre 30 lingue**, il che migliora l'accuratezza nell'estrazione di ricevute multilingue.

## Estendere l'esempio – andare oltre il tutorial base Java OCR
- **Elaborazione batch:** Itera su una cartella di immagini di ricevute riutilizzando la stessa istanza di `OcrEngine`.  
- **ROI dinamica:** Usa OpenCV per rilevare la posizione della riga del totale, quindi passa quelle coordinate ad Aspose OCR.  
- **Post‑processing:** Applica regex per estrarre gli importi numerici, o salva le stringhe estratte in un database per analisi successive.

## Domande frequenti
**Q: Posso usare la dipendenza Maven per Java OCR in un'applicazione Spring Boot?**  
A: Sì—basta aggiungere l'artifact Maven al tuo `pom.xml` e iniettare `OcrEngine` come bean Spring.

**Q: Aspose OCR funziona direttamente con file PDF?**  
A: La libreria può rasterizzare le pagine PDF in immagini internamente, consentendoti di impostare una ROI su qualsiasi pagina.

**Q: Qual è la dimensione massima dell'immagine supportata?**  
A: Aspose OCR può elaborare immagini fino a **20 MB** senza necessità di configurazioni aggiuntive.

**Q: È necessaria una licenza per l'uso in produzione?**  
A: È obbligatoria una licenza commerciale per le distribuzioni in produzione; è disponibile una licenza di valutazione gratuita per i test.

**Q: Quanti caratteri possono essere estratti per chiamata?**  
A: Non c'è un limite rigido; il motore restituisce tutto il testo trovato all'interno della ROI, tipicamente fino a diverse migliaia di caratteri per regioni ampie.

## Conclusione
Ora sai come aggiungere la **java ocr maven dependency**, configurare una regione di interesse e estrarre il testo necessario da un'immagine di ricevuta usando Aspose OCR. Questo flusso di lavoro migliora le prestazioni, riduce il rumore e ti offre un controllo fine su ciò che viene riconosciuto. Sperimenta con diverse dimensioni del rettangolo, prova l'elaborazione batch o integra lo step OCR in un servizio Java più ampio—la tua prossima funzionalità basata su OCR è a poche righe di distanza.

---

**Ultimo aggiornamento:** 2026-12-18  
**Testato con:** Aspose.OCR 24.10 per Java  
**Autore:** Aspose  

```
ROI text: TOTAL $12.34
```

## Tutorial correlati

- [Estrai testo da immagine con Aspose Ocr Java Guida rapida](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Esempio Aspose Ocr Java: estrarre testo da una regione](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Carica immagine per OCR: estrarre testo da regione Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}