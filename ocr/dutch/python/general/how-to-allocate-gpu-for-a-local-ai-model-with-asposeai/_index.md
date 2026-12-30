---
category: general
date: 2026-12-30
description: Leer hoe je GPU‑lagen toewijst, een lokaal model laadt en modelkwantisatie
  int8 instelt in AsposeAI. Stapsgewijze handleiding voor AI‑modelconfiguratie.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: nl
lastmod: 2026-12-30
og_description: Hoe GPU-lagen toe te wijzen, een lokaal model te laden en int8-kwantisatie
  toe te passen in AsposeAI. Volg deze volledige gids voor een robuuste AI-modelconfiguratie.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: Hoe GPU toe te wijzen aan een lokaal AI‑model met AsposeAI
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
title: Hoe GPU toewijzen aan een lokaal AI‑model met AsposeAI
url: /nl/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe GPU toe te wijzen voor een lokaal AI‑model met AsposeAI

Als je **hoe GPU toe te wijzen** nodig hebt bij het lokaal uitvoeren van een AI‑model, laat deze tutorial je de exacte stappen zien. Je leert hoe je **lokale model** bestanden **laadt**, **modelpad opgeeft**, en **model quantization int8** toepast met de configuratie‑API van AsposeAI.

We lopen een volledig, uitvoerbaar voorbeeld door, leggen uit waarom elke instelling belangrijk is, en behandelen veelvoorkomende valkuilen zoals GPU‑geheugenlimieten en terugvallen op CPU‑executie. Aan het einde van deze gids heb je een volledig geconfigureerde `AsposeAI`‑instantie klaar voor inferentie.

## Vereisten

* Python 3.9+ (het voorbeeld gebruikt standaard Python‑syntaxis)
* Het AsposeAI Python‑pakket geïnstalleerd (`pip install asposeai`)
* Een compatibele GPU met CUDA‑ondersteuning (optioneel maar aanbevolen voor snelheid)
* Een lokale map die de modelbestanden bevat die je wilt gebruiken (bijv. een Qwen2‑checkpoint)

> **Pro tip:** Controleer of je GPU wordt herkend door `nvidia-smi` in een terminal uit te voeren. Als het commando mislukt, valt het script automatisch terug op de CPU voor de lagen die je niet toewijst.

## Stap 1: Importeer de vereiste klassen

De eerste stap is het importeren van `AsposeAIModelConfig` en `AsposeAI`. Deze klassen bevinden zich in de `asposeai`‑module.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*Waarom dit belangrijk is:* Het importeren van de juiste klassen geeft je toegang tot het configuratie‑object dat het laden van modellen, de GPU‑toewijzing en kwantisatie regelt.

## Stap 2: Definieer de AI‑modelconfiguratie

Hier maken we een `AsposeAIModelConfig`‑instantie. Dit is de kern van het **ai model configuration**‑proces. Elk argument wordt direct gekoppeld aan een runtime‑gedrag.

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

### Uitleg van elk veld

| Parameter | Doel | Typische waarden | Tips |
|-----------|------|------------------|------|
| **directory_model_path** | **specify model path** naar een lokale map die `*.bin`‑ en configuratiebestanden bevat. | Absoluut of relatief pad | Gebruik een absoluut pad om verwarring te voorkomen wanneer het script vanuit een andere werkmap wordt uitgevoerd. |
| **hugging_face_repo_id** | Referentie naar een Hugging Face‑repository voor modelmetadata. | `"openai/gpt2"`, `"meta-llama/Llama-2-7b"` | Zelfs bij lokaal laden helpt de repo‑ID AsposeAI om tokenizer‑bestanden te downloaden als ze ontbreken. |
| **hugging_face_quantization** | **model quantization int8** verkleint de modelgrootte en versnelt inferentie op beperkte hardware. | `"int8"`, `"float16"` | `int8` biedt het kleinste geheugenverbruik maar kan de nauwkeurigheid iets beïnvloeden. |
| **gpu_layers** | **how to allocate gpu** – het aantal transformer‑lagen dat op de GPU zal draaien. | `0` (alleen CPU) tot het totale aantal lagen | Begin met een bescheiden aantal (bijv. 10‑20) en verhoog dit totdat je GPU‑geheugenlimieten bereikt. |

> **Waarom alleen een deel van het model naar de GPU toewijzen?**  
> Het splitsen van het model maakt het mogelijk grote modellen op GPU's met beperkte VRAM uit te voeren. De resterende lagen blijven op de CPU, waardoor out‑of‑memory‑crashes worden voorkomen.

## Stap 3: Initialiseert de AsposeAI‑engine

Met de configuratie klaar, instantieer je de `AsposeAI`‑engine. Deze stap **load local model** bestanden op basis van het opgegeven pad.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

Wanneer `AsposeAI` wordt aangemaakt, doet het:

1. Verifieert het bestaan van `directory_model_path`.
2. Downloadt eventuele ontbrekende tokenizer‑bestanden van Hugging Face.
3. Past de `int8`‑kwantisatie toe op de modelgewichten.
4. Verplaatst de eerste `gpu_layers` transformer‑blokken naar de GPU (indien een GPU wordt gedetecteerd).

Als een stap mislukt, werpt AsposeAI een beschrijvende uitzondering, waardoor debuggen eenvoudig is.

## Stap 4: Verifieer de configuratie (optioneel maar aanbevolen)

Het afdrukken van de configuratie helpt je bevestigen dat de GPU‑toewijzing geslaagd is en dat de modelbestanden correct zijn geplaatst.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**Verwachte output**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

Als `ai.device.type` `cpu` toont, is er geen GPU gedetecteerd of overschrijdt het aangevraagde aantal lagen het beschikbare VRAM. Verlaag `gpu_layers` en probeer opnieuw.

## Stap 5: Voer een snelle inferentietest uit

Nu de engine klaar is, kun je een korte prompt uitvoeren om te bevestigen dat het model werkt.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

De oproep naar `generate` gebruikt eerst de GPU‑versnelde lagen, en valt vervolgens terug op de CPU voor de resterende lagen, wat een gebalanceerde snelheid‑nauwkeurigheid‑afweging oplevert.

## Omgaan met veelvoorkomende randgevallen

### 1. GPU‑geheugen‑overloop

Als je een fout ziet zoals `CUDA out of memory`, verlaag dan de `gpu_layers`‑waarde:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. Ontbrekende tokenizer‑bestanden

Wanneer de lokale map geen tokenizer‑bestanden bevat, downloadt AsposeAI ze automatisch van de Hugging Face‑repo die wordt geïdentificeerd door `hugging_face_repo_id`. Zorg ervoor dat je internettoegang hebt bij de eerste uitvoering van het script.

### 3. Wisselen van kwantisatie‑formaten

Als `int8`‑kwantisatie leidt tot onaanvaardbaar verlies in nauwkeurigheid, schakel dan over naar `float16`:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` gebruikt meer geheugen maar behoudt meer van de oorspronkelijke precisie van het model.

### 4. Uitvoeren op alleen‑CPU‑machines

Stel `gpu_layers` in op `0` om een pure CPU‑executie af te dwingen:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

De rest van de workflow blijft ongewijzigd.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat het volledige script dat je kunt kopiëren‑plakken in een bestand genaamd `run_asposeai.py`. Vervang `YOUR_DIRECTORY/qwen2` door het daadwerkelijke pad naar je modelbestanden.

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

Voer het script uit:

```bash
python run_asposeai.py
```

Je zou de configuratiesamenvatting moeten zien, gevolgd door een kort AI‑gegenereerd antwoord.

## Conclusie

Deze gids toonde **how to allocate gpu**‑bronnen bij het configureren van een AsposeAI‑model, hoe **load local model** bestanden te **specify model path**, en **model quantization int8** toe te passen. Door `gpu_layers` en `hugging_face_quantization` aan te passen, kun je de balans tussen snelheid, geheugengebruik en nauwkeurigheid afstemmen op je hardware.

### Wat is het volgende?

* Verken grotere modellen en experimenteer met verschillende `gpu_layers`‑waarden.
* Probeer andere kwantisatieschema's (`float16`, `bfloat16`) voor hogere precisie.
* Integreer de `AsposeAI`‑engine in een webservice met FastAPI of Flask.
* Bekijk de geavanceerde instellingen van AsposeAI, zoals batch‑inference en streaming‑outputs.

Voel je vrij het voorbeeld aan te passen aan je eigen projecten, en happy coding!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids zijn gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak AsposeAI Model Config – Stapsgewijze gids](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Stel Modelmap in AsposeAI – Complete gids](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Voer model uit op GPU met Aspose OCR – Stapsgewijze gids](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}