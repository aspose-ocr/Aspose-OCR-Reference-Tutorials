---
category: general
date: 2026-12-30
description: Corrija erros de OCR rapidamente adicionando uma etapa de pós‑processamento
  de OCR em Python. Este guia mostra um script mínimo que corrige leituras incorretas
  comuns.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: pt
lastmod: 2026-12-30
og_description: Corrija erros de OCR com um pequeno script em Python. Aprenda como
  pós-processar os resultados de OCR para limpar leituras incorretas e melhorar a
  precisão.
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: Corrija erros de OCR com um script de pós‑processamento de OCR em Python
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Correct OCR errors quickly by adding a post‑process OCR step in Python.
    This guide shows a minimal script that fixes common mis‑reads.
  headline: How to correct OCR errors using a post‑process OCR script
  type: TechArticle
- questions:
  - answer: Extend the processor to handle lowercase variants (`text.replace("0",
      "o")`, etc.) or use case‑insensitive regular expressions.
    question: What if the OCR output contains both uppercase and lowercase errors?
  - answer: The example uses English‑specific patterns. For other languages, adjust
      the replacement map and pass the appropriate `lang` setting when registering
      the processor.
    question: Does this approach work with non‑English languages?
  - answer: 'Write unit tests that feed known noisy strings into `ai.run_postprocessor`
      and assert the corrected output matches expectations. ```python def test_correction():
      input_text = "L0g0 1n 7h3 d4rk" expected = "LoGo In ThE dArk" assert ai.run_postprocessor(input_text)
      == expected ``` ## Full script for q'
    question: How can I test the post‑process OCR step automatically?
  type: FAQPage
tags:
- OCR
- Python
- text‑processing
title: Como corrigir erros de OCR usando um script de pós‑processamento de OCR
url: /pt/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como corrigir erros de OCR usando um script de pós‑processamento OCR

Se você precisa corrigir erros de OCR, uma pequena etapa de pós‑processamento OCR pode transformar texto ruidoso em uma saída limpa e legível. Este tutorial orienta você através de um exemplo completo em Python que substitui confusões típicas entre dígitos e letras automaticamente.

Você verá como obter o texto OCR bruto, criar uma função de pós‑processamento OCR, registrá‑la em um objeto auxiliar e executar o processador para obter o texto corrigido. Ao final, você poderá integrar esse padrão em qualquer pipeline de OCR.

## O que você vai construir

* Um `ocr_correction_processor` reutilizável que corrige trocas comuns entre dígitos e letras.  
* Registro do processador em um helper `ai` para que ele possa ser reutilizado em diferentes chamadas.  
* Execução da etapa de pós‑processamento OCR em uma string de exemplo, produzindo um resultado limpo.

### Pré‑requisitos

* Python 3.7+ instalado.  
* Uma biblioteca de OCR que retorne texto bruto (por exemplo, Tesseract, Azure OCR, Google Vision).  
* O objeto helper `ai` do seu projeto – o código assume que ele expõe `set_post_processor` e `run_postprocessor`.

Nenhum pacote externo é necessário para a lógica de correção em si.

## Etapa 1: Obter o texto OCR bruto que precisa de correção

Em uma aplicação real, o motor de OCR retorna uma string que pode conter confusões entre dígitos e letras, como “0” por “O” ou “1” por “I”. Para demonstração, usamos um exemplo codificado:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

A variável `raw_text` representa o resultado não processado que você normalmente receberia de um serviço de OCR.

## Etapa 2: Definir uma função de pós‑processamento OCR

O núcleo da solução é uma função pequena que substitui os erros mais frequentes. Você pode expandi‑la depois para lidar com padrões adicionais.

```python
def ocr_correction_processor(text, settings=None):
    """
    Post‑process OCR output to correct common digit‑letter confusions.

    Args:
        text (str): The raw OCR string.
        settings (dict, optional): Extra configuration (e.g., language).

    Returns:
        str: The corrected text.
    """
    # Replace zero with capital O and one with capital I.
    corrected = text.replace("0", "O").replace("1", "I")
    return corrected
```

**Por que isso funciona:** Motores de OCR costumam interpretar erroneamente o dígito “0” como a letra maiúscula “O” e o dígito “1” como a letra maiúscula “I”. Aplicando uma substituição determinística, recuperamos as letras pretendidas sem precisar de um modelo de linguagem completo.

## Etapa 3: Registrar a função de pós‑processamento OCR no helper AI

A maioria dos projetos expõe um objeto helper que gerencia pipelines. Registrar a função permite que o restante do código a chame através de uma API unificada.

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*O argumento `custom_settings` é opcional; você pode armazenar dicas de idioma ou outras flags que o processador possa precisar mais tarde.*

## Etapa 4: Executar a etapa de pós‑processamento OCR no resultado bruto

Agora invoque o processador registrado. O helper encaminha o texto bruto para `ocr_correction_processor` e devolve a versão limpa.

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**Saída esperada**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

Observe que todo “1” se tornou “I” e o “0” virou “O”, enquanto o restante da string permanece intacto.

## Etapa 5: Expandir a lógica de pós‑processamento OCR (opcional)

Erros de OCR do mundo real incluem:

| Leitura errada | Substituição |
|----------------|--------------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (L minúsculo) → `I` | `text.replace("l", "I")` |

Você pode encadear chamadas adicionais de `replace` ou usar expressões regulares para correções baseadas em padrões:

```python
import re

def advanced_ocr_correction(text, settings=None):
    # Basic digit‑letter fixes
    text = text.replace("0", "O").replace("1", "I")
    # Replace isolated numbers that look like letters
    text = re.sub(r"\b5\b", "S", text)
    text = re.sub(r"\b8\b", "B", text)
    return text
```

Registre `advanced_ocr_correction` da mesma forma se precisar de maior cobertura.

## Perguntas comuns e solução de problemas

**Q: E se a saída do OCR contiver erros tanto em maiúsculas quanto em minúsculas?**  
A: Expanda o processador para lidar com variantes minúsculas (`text.replace("0", "o")`, etc.) ou use expressões regulares que ignorem maiúsculas/minúsculas.

**Q: Essa abordagem funciona com idiomas que não são o inglês?**  
A: O exemplo usa padrões específicos do inglês. Para outros idiomas, ajuste o mapa de substituições e passe a configuração `lang` apropriada ao registrar o processador.

**Q: Como testar a etapa de pós‑processamento OCR automaticamente?**  
A: Escreva testes unitários que alimentem strings ruidosas conhecidas em `ai.run_postprocessor` e verifiquem se a saída corrigida corresponde às expectativas.

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## Script completo para copiar e colar rapidamente

A seguir está o exemplo completo e executável. Salve como `ocr_postprocess.py` e execute com `python ocr_postprocess.py`.

```python
# ocr_postprocess.py

# -------------------------------------------------
# Step 1: Simulated raw OCR output
# -------------------------------------------------
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."

# -------------------------------------------------
# Step 2: Define the post‑process OCR function
# -------------------------------------------------
def ocr_correction_processor(text, settings=None):
    """
    Correct common OCR digit‑letter mis‑reads.
    """
    return text.replace("0", "O").replace("1", "I")

# -------------------------------------------------
# Step 3: Mock AI helper that manages processors
# -------------------------------------------------
class AIHelper:
    def __init__(self):
        self.processor = None
        self.settings = {}

    def set_post_processor(self, func, custom_settings=None):
        self.processor = func
        if custom_settings:
            self.settings.update(custom_settings)

    def run_postprocessor(self, text):
        if not self.processor:
            raise RuntimeError("No post‑process OCR function registered.")
        return self.processor(text, self.settings)

# Create an instance of the helper
ai = AIHelper()

# Register the processor
ai.set_post_processor(ocr_correction_processor, custom_settings={"lang": "en"})

# -------------------------------------------------
# Step 4: Execute the post‑process OCR step
# -------------------------------------------------
corrected_text = ai.run_postprocessor(raw_text)

# -------------------------------------------------
# Step 5: Show the result
# -------------------------------------------------
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

Executar o script imprime a string corrigida, demonstrando um fluxo de trabalho completo de **correção de erros de OCR**.

## Conclusão

Agora você tem um padrão pronto para usar que corrige erros de OCR adicionando uma etapa de pós‑processamento OCR ao seu pipeline. O exemplo mostra registro, execução e fácil extensão para padrões de erro adicionais. Integre este trecho em projetos maiores, adapte as regras de substituição ao seu idioma e desfrute de uma saída de OCR mais limpa sem a necessidade de re‑treinar modelos caros.

**Próximos passos**

* Explore outras técnicas de **pós‑processamento OCR** como verificação ortográfica com `pyspellchecker`.  
* Combine a função de correção com um filtro de confiança para editar apenas caracteres de baixa confiança.  
* Meça o impacto nas tarefas de NLP subsequentes (por exemplo, extração de entidades) para quantificar o benefício de corrigir erros de OCR.

Happy coding!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [How to fix OCR errors with a custom post‑processor in Python](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Fix OCR Errors in Python – Clean OCR Text Guide](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [How to use AsposeAI for OCR post‑processing in Python](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}