---
category: general
date: 2026-12-03
description: executar o pós‑processador de verificação ortográfica com Aspose OCR
  – guia passo a passo que também cobre a configuração do Aspose AI, download do modelo
  e tratamento dos resultados.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: pt
lastmod: 2026-12-03
og_description: Execute o pós-processador de verificação ortográfica instantaneamente.
  Aprenda como configurar o Aspose AI, anexar um processador de verificação ortográfica
  e recuperar o texto OCR corrigido em C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Execute o pós-processador de verificação ortográfica com Aspose OCR – guia
  completo em C#
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  headline: How to run spellcheck postprocessor using Aspose OCR and AI
  type: TechArticle
- description: run spellcheck postprocessor with Aspose OCR – step‑by‑step guide that
    also covers Aspose AI setup, model download and result handling.
  name: How to run spellcheck postprocessor using Aspose OCR and AI
  steps:
  - name: The first console line should read `CORRECTED RESULT`.
    text: The first console line should read `CORRECTED RESULT`.
  - name: The second line must contain the spell‑checked text.
    text: The second line must contain the spell‑checked text.
  - name: If the model folder is empty, the console will display download progress
      (thanks to the logger).
    text: If the model folder is empty, the console will display download progress
      (thanks to the logger).
  type: HowTo
tags:
- OCR
- AI
- spellcheck
- Aspose
- C#
title: Como executar o pós-processador de verificação ortográfica usando Aspose OCR
  e IA
url: /pt/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como executar o pós-processador de verificação ortográfica usando Aspose OCR e IA

Se você precisa **executar o pós-processador de verificação ortográfica** na saída de OCR, este guia mostra uma solução completa e pronta‑para‑usar. Seja limpando faturas digitalizadas, processando formulários ou aprimorando texto extraído de fotos, as etapas abaixo permitem anexar o processador de verificação ortográfica alimentado por IA da Aspose a qualquer objeto `OcrResult`.

Você verá como configurar o modelo de IA, habilitar downloads automáticos e recuperar o texto corrigido sem sair do ambiente C#. O tutorial também aborda registro opcional, limpeza de recursos e armadilhas comuns.

## Pré-requisitos

* .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.7+)
* Uma licença válida do Aspose OCR (ou uma licença de avaliação temporária)
* Os pacotes NuGet `Aspose.OCR` e `Aspose.OCR.AI`
* Familiaridade básica com C# async/await (não é necessário para este exemplo síncrono, mas é útil para cargas de trabalho maiores)

> **Dica profissional:** Mantenha a pasta do modelo em armazenamento SSD rápido; os arquivos do modelo de IA podem ter várias centenas de megabytes.

## O que o tutorial cobre

* Configurar um logger opcional para saída de diagnóstico  
* Configurar `AsposeAIModelConfig` para baixar automaticamente o modelo de verificação ortográfica mais recente  
* Inicializar `AsposeAI` e anexar um `SpellCheckAIProcessor`  
* Executar a etapa **run spellcheck postprocessor** em um `OcrResult` pré‑existente  
* Extrair e exibir o texto corrigido  
* Dispor corretamente do mecanismo de IA para liberar recursos nativos  

Você terminará com um aplicativo de console executável que imprime o texto OCR corrigido no console.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagrama mostrando como executar o pós-processador de verificação ortográfica nos resultados de OCR usando Aspose OCR"}

## Etapa 1: Instalar os pacotes NuGet necessários

Abra a pasta do seu projeto em um terminal e execute:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Esses pacotes trazem o mecanismo central de OCR, a extensão de IA e as abstrações de registro necessárias para o **processador de verificação ortográfica**.

## Etapa 2: Criar um logger opcional

O registro é útil enquanto você ajusta os caminhos dos modelos ou resolve problemas de downloads de rede. Se preferir uma execução silenciosa, defina o logger como `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

O logger implementa `ILogger`; a Aspose AI grava mensagens informativas como “Downloading model …” somente quando um logger está presente.

## Etapa 3: Configurar o modelo de IA

O modelo de verificação ortográfica reside em uma pasta que você especifica. Definir `AllowAutoDownload` como `true` indica ao SDK que busque o modelo automaticamente se ele estiver ausente.

```csharp
using Aspose.OCR.AI;

AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
{
    // Automatically download the model when it is not found locally
    AllowAutoDownload = true,

    // Folder where the model files are stored (must be writable)
    DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
};
```

> **Por que isso importa:** Sem um `DirectoryModelPath` válido, o mecanismo de IA não pode localizar os arquivos do modelo, e `RunPostprocessor` lançará uma exceção. O download automático evita que você copie manualmente grandes arquivos de modelo.

## Etapa 4: Inicializar AsposeAI e anexar o processador de verificação ortográfica

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` vincula o processador ao mecanismo e garante que a configuração do modelo seja aplicada apenas a esse processador. Você pode anexar vários pós‑processadores (por exemplo, detecção de idioma) chamando `SetPostProcessor` novamente com uma instância diferente.

## Etapa 5: Obter um `OcrResult` do mecanismo central de OCR

A etapa **run spellcheck postprocessor** espera um `OcrResult` produzido por `OcrEngine`. Abaixo está um exemplo mínimo que lê um arquivo de imagem e realiza OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Caso extremo:** Se a imagem estiver borrada ou contiver caracteres não latinos, o mecanismo de OCR pode retornar texto com baixa confiança. O processador de verificação ortográfica funciona melhor em scripts latinos de alta confiança; caso contrário, considere pré‑processar a imagem (corrigir inclinação, binarizar) antes do OCR.

## Etapa 6: Executar o pós‑processador de verificação ortográfica

Agora você invoca a operação central em que o tutorial se baseia – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

O método modifica o estado interno de `spellChecker`. Nenhum valor de retorno é necessário porque o processador armazena sua saída internamente.

## Etapa 7: Recuperar e exibir o texto corrigido

Depois que o pós‑processador terminar, você pode ler o texto corrigido da coleção de resultados do processador.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Saída esperada** (exemplo para uma imagem simples contendo “Ths is a test”):

```
CORRECTED RESULT
This is a test
```

O modelo de IA corrige automaticamente erros ortográficos comuns, erros de pontuação e problemas de tokenização.

## Etapa 8: Limpar recursos

`AsposeAI` aloca memória nativa para o modelo. Dispor dele libera esses recursos prontamente, o que é essencial em serviços de longa duração.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Se você esquecer de chamar `Dispose`, pode observar um aumento no uso de memória no monitor de processos.

## Exemplo completo executável

Copie o código a seguir em um novo projeto de console (`dotnet new console`) e execute‑o. Ajuste `imagePath` e `DirectoryModelPath` conforme necessário.

```csharp
using System;
using System.IO;
using System.Drawing;               // Requires System.Drawing.Common on .NET Core
using Aspose.OCR;
using Aspose.OCR.AI;
using Aspose.OCR.Logging;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // Step 1: Optional logger
        // -------------------------------------------------
        ILogger logger = new ConsoleLogger();   // set to null to silence output

        // -------------------------------------------------
        // Step 2: Model configuration
        // -------------------------------------------------
        AsposeAIModelConfig modelConfig = new AsposeAIModelConfig
        {
            AllowAutoDownload = true,
            DirectoryModelPath = Path.Combine(Environment.CurrentDirectory, "Models")
        };

        // -------------------------------------------------
        // Step 3: Initialise AI engine and spell‑check processor
        // -------------------------------------------------
        AsposeAI ai = new AsposeAI(logger);
        SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();
        ai.SetPostProcessor(spellChecker, modelConfig);

        // -------------------------------------------------
        // Step 4: Perform OCR on an image
        // -------------------------------------------------
        string imagePath = "sample-image.png";   // replace with your image file
        using var ocrEngine = new OcrEngine();
        ocrEngine.Image = Image.FromFile(imagePath);
        OcrResult ocrResult = ocrEngine.Recognize();

        // -------------------------------------------------
        // Step 5: Run spell‑check post‑processor
        // -------------------------------------------------
        ai.RunPostprocessor(ocrResult);

        // -------------------------------------------------
        // Step 6: Retrieve corrected text
        // -------------------------------------------------
        string corrected = spellChecker.GetResult()[0].RecognitionText;
        Console.WriteLine("CORRECTED RESULT");
        Console.WriteLine(corrected);

        // -------------------------------------------------
        // Step 7: Dispose of AI engine
        // -------------------------------------------------
        ai.Dispose();
    }
}
```

### O que verificar

1. A primeira linha do console deve exibir `CORRECTED RESULT`.  
2. A segunda linha deve conter o texto verificado ortograficamente.  
3. Se a pasta do modelo estiver vazia, o console exibirá o progresso do download (graças ao logger).  

Se você encontrar uma exceção como `ModelNotFoundException`, verifique se o `DirectoryModelPath` aponta para um local gravável e se sua conexão com a internet permite que o SDK acesse o CDN da Aspose.

## Perguntas comuns e solução de problemas

| Pergunta | Resposta |
|----------|----------|
| **Preciso de conexão com a internet?** | Apenas na primeira execução, quando o modelo é baixado automaticamente. Execuções subsequentes usam os arquivos em cache. |
| **Posso executar o processador em várias páginas?** | Sim. Após `RunPostprocessor`, o texto corrigido de cada página fica acessível via `spellChecker.GetResult()[i]`. |
| **O processador de verificação ortográfica é thread‑safe?** | A instância `AsposeAI` não é thread‑safe. Crie uma instância separada por thread ou proteja as chamadas com um lock. |
| **E se eu quiser desativar o download automático?** | Defina `AllowAutoDownload = false` e coloque manualmente os arquivos do modelo em `DirectoryModelPath`. |
| **Como mudar o idioma do modelo de verificação ortográfica?** | Use um pacote de modelo diferente (por exemplo, `en‑spell‑check.bin` para Inglês, `fr‑spell‑check.bin` para Francês |

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Criar Processador de Verificação Ortográfica com Aspose OCR AI – Guia Completo](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Como Executar OCR com Aspose – Guia Completo para Adicionar um Pós‑processador](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [como executar OCR com Aspose AI – Guia Passo a Passo](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}