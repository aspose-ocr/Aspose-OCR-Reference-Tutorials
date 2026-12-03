---
category: general
date: 2026-12-03
description: Scopri come elencare i modelli AI locali, recuperare il percorso di archiviazione
  del modello e verificare che il motore AI sia inizializzato in pochi semplici passaggi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- list local ai models
- retrieve model storage path
- check AI engine initialization
- ai model cache management
- list cached ai models
language: it
lastmod: 2026-12-03
og_description: Elenca i modelli AI locali rapidamente e in modo sicuro. Questo tutorial
  ti mostra come recuperare il percorso di archiviazione del modello, verificare la
  disponibilità del motore e gestire una cache vuota.
og_image_alt: Python console output displaying cached AI models and storage path
og_title: Come elencare i modelli di IA locali – guida completa passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  headline: How to list local AI models and manage the model cache
  type: TechArticle
- description: Learn how to list local AI models, retrieve the model storage path,
    and verify the AI engine is initialized in a few simple steps.
  name: How to list local AI models and manage the model cache
  steps:
  - name: Prerequisites
    text: '* Python 3.8 or newer. * The `ai` package (replace with the actual library
      name you use). * Basic familiarity with running Python scripts.'
  - name: Why this matters
    text: '* **Visibility:** Knowing which models are present helps you avoid loading
      unnecessary files. * **Debugging:** If a model you expect is missing, you can
      spot the issue instantly.'
  - name: Why you need the path
    text: '* **Manual inspection:** Open the folder in a file explorer to verify file
      integrity. * **Custom cleanup:** Scripts can delete old versions or move files
      to a backup location.'
  - name: What happens if the engine isn’t ready?
    text: 'If `is_initialized()` returns `False`, you typically need to call an initialization
      routine (the exact name varies by SDK). Example:'
  - name: Expected output
    text: 'When the script runs on a system with two cached models (`gpt‑mini`, `bert‑base`)
      and a valid storage directory, you’ll see something like:'
  type: HowTo
tags:
- AI
- Python
- Model management
title: Come elencare i modelli AI locali e gestire la cache dei modelli
url: /it/python/general/how-to-list-local-ai-models-and-manage-the-model-cache/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come elencare i modelli AI locali e gestire la cache dei modelli

Se hai bisogno di **elencare i modelli AI locali**, questa guida ti mostra un modo affidabile per ispezionare la cache, individuare la cartella dove sono memorizzati i modelli e confermare che il motore AI sia pronto per l'esecuzione. Che tu stia facendo debug di un ambiente di sviluppo o costruendo uno strumento che segnala la disponibilità dei modelli, i passaggi seguenti coprono tutto ciò di cui hai bisogno.

Imparerai come recuperare il percorso di archiviazione dei modelli, verificare l'inizializzazione del motore AI e gestire le situazioni in cui non ci sono modelli nella cache. Il tutorial presuppone che tu abbia installato l'SDK `ai` e una configurazione Python di base.

## Cosa copre questo tutorial

* Come chiamare `ai.list_local()` per ottenere un elenco dei modelli nella cache.  
* Come usare `ai.get_local_path()` per scoprire la directory utilizzata per l'archiviazione dei modelli.  
* Come verificare lo stato del motore con `ai.is_initialized()`.  
* Gestione dei casi limite per una cache vuota e un motore non inizializzato.  
* Consigli pratici per mantenere una cache dei modelli AI pulita.

### Prerequisiti

* Python 3.8 o superiore.  
* Il pacchetto `ai` (sostituisci con il nome effettivo della libreria che usi).  
* Familiarità di base con l'esecuzione di script Python.

> **Suggerimento professionale:** Mantieni il tuo SDK aggiornato (`pip install --upgrade ai`) per assicurarti di avere le ultime funzionalità di gestione della cache.

## Passo 1: Importare l'SDK e creare un client `ai`

Per prima cosa, importa l'SDK e istanzia l'oggetto client che fornisce i metodi relativi alla cache. Il nome esatto dell'import dipende dalla tua libreria; l'esempio seguente utilizza un modulo generico `ai`.

```python
# Step 1: Set up the AI client
from ai_sdk import ai  # Replace `ai_sdk` with the actual package name

# Optional: configure logging for easier debugging
import logging
logging.basicConfig(level=logging.INFO)
```

L'oggetto `ai` ora espone le funzioni di cui abbiamo bisogno: `list_local()`, `get_local_path()` e `is_initialized()`.

## Passo 2: Elencare tutti i modelli AI memorizzati localmente

Chiamare `ai.list_local()` restituisce una lista Python contenente gli identificatori di tutti i modelli memorizzati su disco. Questo è il fulcro di **elencare i modelli AI locali**.

```python
# Step 2: List all locally cached AI models
models = ai.list_local()
print("Cached models:", models)
```

### Perché è importante

* **Visibilità:** Sapere quali modelli sono presenti ti aiuta a evitare di caricare file inutili.  
* **Debug:** Se un modello che ti aspetti è mancante, puoi individuare il problema immediatamente.

#### Gestione di una cache vuota

Se non ci sono modelli nella cache, `list_local()` restituisce una lista vuota. Puoi reagire di conseguenza:

```python
if not models:
    print("No AI models are cached locally.")
else:
    print(f"{len(models)} model(s) found in the cache.")
```

## Passo 3: Recuperare il percorso della cartella usata per l'archiviazione dei modelli

Il percorso di archiviazione è dove l'SDK scrive i file dei modelli. Usa `ai.get_local_path()` per ottenere il percorso assoluto della directory.

```python
# Step 3: Get the folder path used for model storage
model_path = ai.get_local_path()
print("Model storage path:", model_path)
```

### Perché ti serve il percorso

* **Ispezione manuale:** Apri la cartella in un file explorer per verificare l'integrità dei file.  
* **Pulizia personalizzata:** Gli script possono eliminare versioni vecchie o spostare i file in una posizione di backup.

#### Verifica che la directory esista

Anche se l'SDK solitamente garantisce che la directory esista, puoi ricontrollare:

```python
import os

if os.path.isdir(model_path):
    print("Storage directory is valid.")
else:
    print("Warning: storage directory does not exist.")
```

## Passo 4: Verificare che il motore AI e il modello siano pronti

Prima di tentare l'inferenza, conferma che il motore sia stato inizializzato con `ai.is_initialized()`. Questo passaggio soddisfa il requisito di **verifica dell'inizializzazione del motore AI**.

```python
# Step 4: Verify that the AI engine and model are ready
if ai.is_initialized():
    print("AI engine ready")
else:
    print("AI engine not initialized – call ai.initialize() first.")
```

### Cosa succede se il motore non è pronto?

Se `is_initialized()` restituisce `False`, di solito è necessario chiamare una routine di inizializzazione (il nome esatto varia a seconda dell'SDK). Esempio:

```python
if not ai.is_initialized():
    ai.initialize()  # Adjust parameters as needed
    print("AI engine has been initialized.")
```

## Passo 5: Unire i passaggi in un unico script di utilità

Di seguito trovi uno script completo e eseguibile che incorpora tutti i passaggi precedenti, aggiunge la gestione degli errori e stampa un riepilogo conciso.

```python
"""
Complete utility to list local AI models, show the storage path,
and verify engine readiness.
"""

from ai_sdk import ai  # Replace with your actual SDK import
import os
import logging

logging.basicConfig(level=logging.INFO)

def main():
    # Retrieve cached models
    try:
        models = ai.list_local()
    except Exception as e:
        logging.error(f"Failed to list models: {e}")
        return

    # Display models
    if models:
        logging.info(f"Cached models ({len(models)}): {models}")
    else:
        logging.info("No AI models are cached locally.")

    # Show storage path
    try:
        model_path = ai.get_local_path()
        logging.info(f"Model storage path: {model_path}")
    except Exception as e:
        logging.error(f"Could not retrieve storage path: {e}")
        return

    # Verify directory existence
    if os.path.isdir(model_path):
        logging.info("Storage directory is valid.")
    else:
        logging.warning("Storage directory does not exist; creating it now.")
        try:
            os.makedirs(model_path, exist_ok=True)
            logging.info("Directory created.")
        except Exception as e:
            logging.error(f"Failed to create directory: {e}")
            return

    # Check engine initialization
    if ai.is_initialized():
        logging.info("AI engine ready for inference.")
    else:
        logging.info("AI engine not initialized – attempting initialization.")
        try:
            ai.initialize()  # Adjust according to SDK docs
            logging.info("AI engine successfully initialized.")
        except Exception as e:
            logging.error(f"Engine initialization failed: {e}")

if __name__ == "__main__":
    main()
```

### Output previsto

Quando lo script viene eseguito su un sistema con due modelli nella cache (`gpt‑mini`, `bert‑base`) e una directory di archiviazione valida, vedrai qualcosa di simile:

```
INFO:root:Cached models (2): ['gpt-mini', 'bert-base']
INFO:root:Model storage path: /home/user/.ai/models
INFO:root:Storage directory is valid.
INFO:root:AI engine ready for inference.
```

Se la cache è vuota, la prima riga sarà `INFO:root:No AI models are cached locally.` Lo script segnalerà comunque il percorso di archiviazione e proverà a inizializzare il motore.

## Domande comuni e casi limite

| Question | Answer |
|----------|--------|
| **Cosa succede se `list_local()` solleva un'eccezione?** | Avvolgi la chiamata in un blocco `try/except` (come mostrato) per registrare l'errore e impedire che lo script si arresti. |
| **Posso filtrare l'elenco per tipo di modello?** | L'elenco grezzo contiene gli identificatori dei modelli; puoi applicare comprensioni di lista Python, ad esempio `[m for m in models if m.startswith('gpt')]`. |
| **Come svuoto la cache?** | Elimina i file all'interno della directory restituita da `get_local_path()`. Assicurati che il motore non stia usando alcuno di questi modelli al momento. |
| **Il percorso di archiviazione dipende dalla piattaforma?** | Sì. Su Windows spesso si risolve in `%APPDATA%\ai\models`; su Linux/macOS il valore predefinito è `$HOME/.ai/models`. L'SDK astrae questo per te. |
| **Cosa succede se il motore non si inizializza mai?** | Verifica che le librerie native richieste siano installate e che l'hardware soddisfi i prerequisiti dell'SDK (ad esempio, CUDA per l'accelerazione GPU). |

## Conclusione

Ora sai come **elencare i modelli AI locali**, recuperare il **percorso di archiviazione dei modelli** e eseguire una **verifica dell'inizializzazione del motore AI** prima di eseguire l'inferenza. Gestendo le cache vuote, verificando le directory e inizializzando il motore quando necessario, mantieni il tuo flusso di lavoro AI robusto e pronto per l'uso in produzione.

Prossimi passi potrebbero includere:

* Automatizzare la pulizia della cache in base all'età del modello (**ai model cache management**).  
* Estendere lo script per scaricare i modelli mancanti su richiesta.  
* Integrare l'utilità in una dashboard di monitoraggio più ampia che segnala lo stato dei modelli su più server.

Sentiti libero di adattare lo script al tuo ambiente, sperimentare con funzionalità aggiuntive dell'SDK e condividere i tuoi miglioramenti con la community!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come visualizzare le informazioni – Elencare i modelli locali, nome, dimensione, ultimo utilizzo](/ocr/english/python/general/how-to-display-info-list-local-models-name-size-last-used/)
- [elencare i modelli nella cache – come visualizzare la cartella della cache e mostrare la directory della cache](/ocr/english/python/general/list-cached-models-how-to-view-cache-folder-and-show-cache-d/)
- [come eliminare file in Python – tutorial per svuotare la cache dei modelli](/ocr/english/python/general/how-to-delete-files-in-python-clear-model-cache-tutorial/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}