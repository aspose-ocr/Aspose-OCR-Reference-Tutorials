---
category: general
date: 2026-12-03
description: Leer hoe je lokale AI-modellen kunt opsommen, het opslagpad van het model
  kunt ophalen en kunt verifiëren dat de AI-engine is geïnitialiseerd in een paar
  eenvoudige stappen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- list local ai models
- retrieve model storage path
- check AI engine initialization
- ai model cache management
- list cached ai models
language: nl
lastmod: 2026-12-03
og_description: Lijst lokale AI-modellen snel en veilig. Deze tutorial laat zien hoe
  je het opslagpad van het model kunt ophalen, de gereedheid van de engine kunt verifiëren
  en een lege cache kunt afhandelen.
og_image_alt: Python console output displaying cached AI models and storage path
og_title: Hoe lokale AI-modellen te vermelden – volledige stap‑voor‑stapgids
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
title: Hoe lokale AI-modellen te tonen en de modelcache te beheren
url: /nl/python/general/how-to-list-local-ai-models-and-manage-the-model-cache/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe lokale AI-modellen weergeven en de modelcache beheren

Als je **lokale AI-modellen wilt weergeven**, laat deze gids je een betrouwbare manier zien om de cache te inspecteren, de map te vinden waar modellen worden opgeslagen, en te bevestigen dat de AI‑engine klaar is om te draaien. Of je nu een ontwikkelomgeving debugt of een tool bouwt die de beschikbaarheid van modellen rapporteert, de onderstaande stappen behandelen alles wat je nodig hebt.

Je leert hoe je het opslagpad van het model opvraagt, de initialisatie van de AI‑engine controleert, en situaties afhandelt waarin er geen modellen in de cache staan. De tutorial gaat ervan uit dat je de `ai` SDK geïnstalleerd hebt en een basis‑Python‑omgeving beschikbaar is.

## Wat deze tutorial behandelt

* Hoe je `ai.list_local()` aanroept om een lijst van gecachte modellen te verkrijgen.  
* Hoe je `ai.get_local_path()` gebruikt om de map te ontdekken die voor modelopslag wordt gebruikt.  
* Hoe je de engine‑status verifieert met `ai.is_initialized()`.  
* Afhandeling van randgevallen voor een lege cache en een niet‑geïnitieerde engine.  
* Praktische tips voor het onderhouden van een schone AI‑modelcache.

### Vereisten

* Python 3.8 of nieuwer.  
* Het `ai`‑pakket (vervang door de daadwerkelijke bibliotheeknaam die je gebruikt).  
* Basiskennis van het uitvoeren van Python‑scripts.

> **Pro tip:** Houd je SDK up‑to‑date (`pip install --upgrade ai`) om er zeker van te zijn dat je de nieuwste cache‑beheersfuncties hebt.

## Stap 1: Importeer de SDK en maak een `ai`‑client

Importeer eerst de SDK en instantiateer het client‑object dat de cache‑gerelateerde methoden biedt. De exacte importnaam hangt af van je bibliotheek; het voorbeeld hieronder gebruikt een generieke `ai`‑module.

```python
# Step 1: Set up the AI client
from ai_sdk import ai  # Replace `ai_sdk` with the actual package name

# Optional: configure logging for easier debugging
import logging
logging.basicConfig(level=logging.INFO)
```

Het `ai`‑object biedt nu de functies die we nodig hebben: `list_local()`, `get_local_path()`, en `is_initialized()`.

## Stap 2: Alle lokaal gecachte AI-modellen weergeven

Het aanroepen van `ai.list_local()` retourneert een Python‑list met de identifiers van elk model dat op schijf is opgeslagen. Dit is de kern van **lokale AI-modellen weergeven**.

```python
# Step 2: List all locally cached AI models
models = ai.list_local()
print("Cached models:", models)
```

### Waarom dit belangrijk is

* **Zichtbaarheid:** Weten welke modellen aanwezig zijn helpt je onnodige bestanden te vermijden.  
* **Debuggen:** Als een model dat je verwacht ontbreekt, kun je het probleem direct spotten.

#### Een lege cache afhandelen

Als er geen modellen zijn gecached, retourneert `list_local()` een lege lijst. Je kunt hierop reageren:

```python
if not models:
    print("No AI models are cached locally.")
else:
    print(f"{len(models)} model(s) found in the cache.")
```

## Stap 3: Het mappad ophalen dat voor modelopslag wordt gebruikt

De opslaglocatie is waar de SDK modelbestanden schrijft. Gebruik `ai.get_local_path()` om het absolute mappad te verkrijgen.

```python
# Step 3: Get the folder path used for model storage
model_path = ai.get_local_path()
print("Model storage path:", model_path)
```

### Waarom je het pad nodig hebt

* **Handmatige inspectie:** Open de map in een bestandsverkenner om de bestandsintegriteit te controleren.  
* **Aangepaste opruiming:** Scripts kunnen oude versies verwijderen of bestanden naar een back‑uplocatie verplaatsen.

#### Controleren of de map bestaat

Hoewel de SDK meestal zorgt dat de map bestaat, kun je dit dubbel controleren:

```python
import os

if os.path.isdir(model_path):
    print("Storage directory is valid.")
else:
    print("Warning: storage directory does not exist.")
```

## Stap 4: Verifiëren dat de AI‑engine en het model klaar zijn

Voordat je inferentie probeert, bevestig je dat de engine is geïnitialiseerd met `ai.is_initialized()`. Deze stap voldoet aan de **check AI engine initialization**‑vereiste.

```python
# Step 4: Verify that the AI engine and model are ready
if ai.is_initialized():
    print("AI engine ready")
else:
    print("AI engine not initialized – call ai.initialize() first.")
```

### Wat gebeurt er als de engine niet klaar is?

Als `is_initialized()` `False` retourneert, moet je doorgaans een initialisatieroutine aanroepen (de exacte naam varieert per SDK). Voorbeeld:

```python
if not ai.is_initialized():
    ai.initialize()  # Adjust parameters as needed
    print("AI engine has been initialized.")
```

## Stap 5: De stappen combineren in één hulpscript

Hieronder vind je een volledig, uitvoerbaar script dat alle vorige stappen bevat, foutafhandeling toevoegt, en een beknopte samenvatting print.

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

### Verwachte output

Wanneer het script wordt uitgevoerd op een systeem met twee gecachte modellen (`gpt‑mini`, `bert‑base`) en een geldige opslagdirectory, zie je iets als:

```
INFO:root:Cached models (2): ['gpt-mini', 'bert-base']
INFO:root:Model storage path: /home/user/.ai/models
INFO:root:Storage directory is valid.
INFO:root:AI engine ready for inference.
```

Als de cache leeg is, zal de eerste regel `INFO:root:No AI models are cached locally.` weergeven. Het script meldt nog steeds het opslagpad en probeert de engine te initialiseren.

## Veelgestelde vragen en randgevallen

| Vraag | Antwoord |
|----------|--------|
| **Wat als `list_local()` een uitzondering gooit?** | Plaats de aanroep in een `try/except`‑blok (zoals getoond) om de fout te loggen en te voorkomen dat het script crasht. |
| **Kan ik de lijst filteren op modeltype?** | De ruwe lijst bevat modelidentifiers; je kunt Python‑list‑comprehensions gebruiken, bijv. `[m for m in models if m.startswith('gpt')]`. |
| **Hoe maak ik de cache leeg?** | Verwijder de bestanden in de map die door `get_local_path()` wordt geretourneerd. Zorg ervoor dat de engine op dat moment geen van die modellen gebruikt. |
| **Is het opslagpad platform‑afhankelijk?** | Ja. Op Windows wordt het vaak `%APPDATA%\ai\models`; op Linux/macOS standaard `$HOME/.ai/models`. De SDK abstraheert dit voor je. |
| **Wat als de engine nooit wordt geïnitialiseerd?** | Controleer of vereiste native libraries geïnstalleerd zijn en of je hardware voldoet aan de SDK‑vereisten (bijv. CUDA voor GPU‑versnelling). |

## Conclusie

Je weet nu hoe je **lokale AI-modellen kunt weergeven**, het **modelopslagpad** kunt ophalen, en een **check AI engine initialization** kunt uitvoeren voordat je inferentie start. Door lege caches af te handelen, mappen te verifiëren en de engine indien nodig te initialiseren, houd je je AI‑workflow robuust en klaar voor productie.

Volgende stappen kunnen zijn:

* Het automatiseren van cache‑opruiming op basis van modelleeftijd (**ai model cache management**).  
* Het uitbreiden van het script om ontbrekende modellen on‑demand te downloaden.  
* Het integreren van de utility in een groter monitoring‑dashboard dat de modelstatus over meerdere servers rapporteert.

Voel je vrij het script aan te passen aan jouw omgeving, extra SDK‑functies te verkennen, en je verbeteringen met de community te delen!


## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑features onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe info weergeven – Lijst lokale modellen, naam, grootte, laatst gebruikt](/ocr/english/python/general/how-to-display-info-list-local-models-name-size-last-used/)
- [lijst gecachte modellen – hoe cache‑map bekijken en cache‑directory tonen](/ocr/english/python/general/list-cached-models-how-to-view-cache-folder-and-show-cache-d/)
- [hoe bestanden verwijderen in Python – tutorial cache‑model wissen](/ocr/english/python/general/how-to-delete-files-in-python-clear-model-cache-tutorial/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}