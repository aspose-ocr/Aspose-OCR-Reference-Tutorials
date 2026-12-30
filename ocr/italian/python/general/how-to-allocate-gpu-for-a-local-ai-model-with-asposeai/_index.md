---
category: general
date: 2026-12-30
description: Scopri come assegnare i layer GPU, caricare un modello locale e impostare
  la quantizzazione del modello int8 in AsposeAI. Guida passo‑passo per la configurazione
  del modello AI.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: it
lastmod: 2026-12-30
og_description: Come allocare i layer della GPU, caricare un modello locale e applicare
  la quantizzazione int8 in AsposeAI. Segui questa guida completa per una configurazione
  robusta del modello AI.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: Come assegnare la GPU a un modello AI locale usando AsposeAI
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  headline: How to allocate GPU for a local AI model with AsposeAI
  type: TechArticle
- description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  name: How to allocate GPU for a local AI model with AsposeAI
  steps:
  - name: Explanation of each field
    text: '| Parameter | Purpose | Typical values | Tips | |-----------|---------|----------------|------|
      | **directory_model_path** | **specify model path** to a local folder containing
      `*.bin` and config files. | Absolute or relative path | Use an absolute path
      to avoid confusion when the script runs from a'
  - name: 1. GPU memory overflow
    text: 'If you see an error like `CUDA out of memory`, lower the `gpu_layers` value:'
  - name: 2. Missing tokenizer files
    text: When the local directory lacks tokenizer files, AsposeAI automatically downloads
      them from the Hugging Face repo identified by `hugging_face_repo_id`. Ensure
      you have internet access the first time you run the script.
  - name: 3. Switching quantization formats
    text: 'If `int8` quantization leads to unacceptable accuracy loss, switch to `float16`:'
  - name: 4. Running on CPU‑only machines
    text: 'Set `gpu_layers` to `0` to force a pure CPU execution:'
  - name: What’s next?
    text: '* Explore larger models and experiment with different `gpu_layers` values.
      * Try other quantization schemes (`float16`, `bfloat16`) for higher precision.
      * Integrate the `AsposeAI` engine into a web service using FastAPI or Flask.
      * Review AsposeAI’s advanced settings such as batch inference and str'
  type: HowTo
tags:
- AsposeAI
- GPU
- Model loading
- Quantization
title: Come assegnare la GPU a un modello AI locale con AsposeAI
url: /it/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come allocare la GPU per un modello AI locale con AsposeAI

Se hai bisogno di **come allocare gpu** quando esegui un modello AI localmente, questo tutorial ti mostra i passaggi esatti. Imparerai a **caricare modello locale** file, **specificare il percorso del modello**, e applicare **quantizzazione del modello int8** usando l'API di configurazione di AsposeAI.

Percorreremo un esempio completo e eseguibile, spiegheremo perché ogni impostazione è importante e tratteremo le difficoltà più comuni come i limiti di memoria della GPU e il fallback all'esecuzione su CPU. Alla fine di questa guida avrai un'istanza `AsposeAI` completamente configurata pronta per l'inferenza.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* Python 3.9+ (l'esempio utilizza la sintassi standard di Python)
* Il pacchetto Python AsposeAI installato (`pip install asposeai`)
* Una GPU compatibile con supporto CUDA (opzionale ma consigliato per le prestazioni)
* Una directory locale che contiene i file del modello che vuoi usare (ad esempio, un checkpoint Qwen2)

> **Suggerimento:** Verifica che la tua GPU sia riconosciuta eseguendo `nvidia-smi` in un terminale. Se il comando fallisce, lo script ricadrà automaticamente su CPU per gli strati che non hai allocato.

## Passo 1: Importare le classi necessarie

Il primo passo è importare `AsposeAIModelConfig` e `AsposeAI`. Queste classi si trovano nel modulo `asposeai`.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*Perché è importante:* Importare le classi corrette ti dà accesso all'oggetto di configurazione che controlla il caricamento del modello, l'allocazione della GPU e la quantizzazione.

## Passo 2: Definire la configurazione del modello AI

Qui creiamo un'istanza di `AsposeAIModelConfig`. Questo è il fulcro del **processo di configurazione del modello AI**. Ogni argomento corrisponde direttamente a un comportamento a runtime.

```python
# Step 2: Define the AI model configuration
config = AsposeAIModelConfig(
    # 1️⃣ Specify the folder that holds the model files on disk
    directory_model_path="YOUR_DIRECTORY/qwen2",

    # 2️⃣ Identify the model on Hugging Face (used for metadata lookup)
    hugging_face_repo_id="openai/gpt2",

    # 3️⃣ Choose int8 quantization to shrink memory footprint
    hugging_face_quantization="int8",

    # 4️⃣ Allocate the first 20 transformer layers to the GPU
    gpu_layers=20
)
```

### Spiegazione di ciascun campo

| Parametro | Scopo | Valori tipici | Suggerimenti |
|-----------|-------|---------------|--------------|
| **directory_model_path** | **specificare il percorso del modello** a una cartella locale contenente file `*.bin` e file di configurazione. | Percorso assoluto o relativo | Usa un percorso assoluto per evitare ambiguità quando lo script viene eseguito da una directory di lavoro diversa. |
| **hugging_face_repo_id** | Riferimento a un repository Hugging Face per i metadati del modello. | `"openai/gpt2"`, `"meta-llama/Llama-2-7b"` | Anche quando carichi localmente, l'ID del repository aiuta AsposeAI a recuperare i file del tokenizer se mancanti. |
| **hugging_face_quantization** | **quantizzazione del modello int8** riduce le dimensioni del modello e velocizza l'inferenza su hardware limitato. | `"int8"`, `"float16"` | `int8` offre il minor utilizzo di memoria ma può influire leggermente sulla precisione. |
| **gpu_layers** | **come allocare gpu** – il numero di layer transformer che verranno eseguiti sulla GPU. | `0` (solo CPU) fino al numero totale di layer | Inizia con un numero modesto (ad es., 10‑20) e aumentalo finché non raggiungi i limiti di memoria della GPU. |

> **Perché allocare solo parte del modello sulla GPU?**  
> Suddividere il modello ti consente di eseguire modelli grandi su GPU con VRAM limitata. I layer rimanenti rimangono su CPU, evitando crash per out‑of‑memory.

## Passo 3: Inizializzare il motore AsposeAI

Con la configurazione pronta, istanzia il motore `AsposeAI`. Questo passo **carica modello locale** file in base al percorso fornito.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

Quando viene creato `AsposeAI`, esso:

1. Verifica l'esistenza di `directory_model_path`.
2. Scarica eventuali file tokenizer mancanti da Hugging Face.
3. Applica la quantizzazione `int8` ai pesi del modello.
4. Sposta i primi blocchi transformer indicati da `gpu_layers` sulla GPU (se una GPU è rilevata).

Se qualche passaggio fallisce, AsposeAI solleva un'eccezione descrittiva, rendendo il debug semplice.

## Passo 4: Verificare la configurazione (opzionale ma consigliato)

Stampare la configurazione ti aiuta a confermare che l'allocazione della GPU sia riuscita e che i file del modello siano correttamente posizionati.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**Output previsto**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

Se `ai.device.type` mostra `cpu`, oppure nessuna GPU è stata rilevata o il numero di layer richiesto supera la VRAM disponibile. Riduci `gpu_layers` e riprova.

## Passo 5: Eseguire un rapido test di inferenza

Ora che il motore è pronto, puoi lanciare un breve prompt per verificare che il modello funzioni.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

La chiamata a `generate` utilizza prima i layer accelerati dalla GPU, poi ricade su CPU per i layer rimanenti, offrendo un compromesso equilibrato tra velocità e accuratezza.

## Gestione dei casi limite più comuni

### 1. Overflow della memoria GPU

Se vedi un errore come `CUDA out of memory`, abbassa il valore di `gpu_layers`:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. File tokenizer mancanti

Quando la directory locale non contiene i file tokenizer, AsposeAI li scarica automaticamente dal repository Hugging Face indicato da `hugging_face_repo_id`. Assicurati di avere accesso a Internet la prima volta che esegui lo script.

### 3. Cambio del formato di quantizzazione

Se la quantizzazione `int8` comporta una perdita di accuratezza inaccettabile, passa a `float16`:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` utilizza più memoria ma preserva una maggiore precisione del modello originale.

### 4. Esecuzione su macchine solo CPU

Imposta `gpu_layers` a `0` per forzare un'esecuzione esclusivamente su CPU:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

Il resto del flusso di lavoro rimane invariato.

## Esempio completo, eseguibile

Di seguito trovi lo script completo che puoi copiare‑incollare in un file chiamato `run_asposeai.py`. Sostituisci `YOUR_DIRECTORY/qwen2` con il percorso reale dei tuoi file modello.

```python
# run_asposeai.py
# Complete example: allocate GPU, load a local model, and use int8 quantization.

from asposeai import AsposeAIModelConfig, AsposeAI

# -------------------------------------------------
# 1️⃣ Define the configuration
# -------------------------------------------------
config = AsposeAIModelConfig(
    directory_model_path="YOUR_DIRECTORY/qwen2",   # Local folder with model binaries
    hugging_face_repo_id="openai/gpt2",           # Repo ID for tokenizer metadata
    hugging_face_quantization="int8",             # Apply int8 quantization
    gpu_layers=20                                 # Allocate first 20 layers to GPU
)

# -------------------------------------------------
# 2️⃣ Create the AI engine
# -------------------------------------------------
ai = AsposeAI(config)

# -------------------------------------------------
# 3️⃣ Verify the setup (optional)
# -------------------------------------------------
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)

# -------------------------------------------------
# 4️⃣ Test inference
# -------------------------------------------------
prompt = "Why does allocating GPU layers speed up model inference?"
response = ai.generate(prompt, max_tokens=60)

print("\nAI response:")
print(response)
```

Esegui lo script:

```bash
python run_asposeai.py
```

Dovresti vedere il riepilogo della configurazione seguito da una breve risposta generata dall'AI.

## Conclusione

Questa guida ha dimostrato **come allocare gpu** risorse quando configuri un modello AsposeAI, come **caricare modello locale** file, **specificare il percorso del modello**, e applicare **quantizzazione del modello int8**. Regolando `gpu_layers` e `hugging_face_quantization`, puoi perfezionare il bilanciamento tra velocità, utilizzo della memoria e accuratezza per adattarlo al tuo hardware.

### Cosa fare dopo?

* Esplora modelli più grandi e sperimenta con valori diversi di `gpu_layers`.
* Prova altri schemi di quantizzazione (`float16`, `bfloat16`) per una precisione maggiore.
* Integra il motore `AsposeAI` in un servizio web usando FastAPI o Flask.
* Consulta le impostazioni avanzate di AsposeAI come l'inferenza batch e gli output in streaming.

Sentiti libero di adattare l'esempio ai tuoi progetti, e buona programmazione!

## Cosa dovresti imparare dopo?


I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Create AsposeAI Model Config – Step‑by‑Step Guide](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Set Model Directory in AsposeAI – Complete Guide](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Run model on GPU with Aspose OCR – Step‑by‑Step Guide](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}