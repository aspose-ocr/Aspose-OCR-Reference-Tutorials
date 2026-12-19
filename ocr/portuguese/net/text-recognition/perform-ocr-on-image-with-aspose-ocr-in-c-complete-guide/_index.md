---
category: general
date: 2026-12-18
description: Execute OCR em imagem usando Aspose.OCR em C#. Aprenda como extrair texto
  de uma imagem, converter a imagem em texto e reconhecer texto em arquivos PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: pt
lastmod: 2026-12-18
og_description: Execute OCR em imagem usando Aspose.OCR em C#. Este tutorial mostra
  como extrair texto de uma imagem, converter a imagem em texto e ler texto de arquivos
  PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Realize OCR em imagem com Aspose.OCR – guia passo a passo em C#
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: Realizar OCR em imagem com Aspose.OCR em C# – guia completo
url: /pt/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Realizar OCR em imagem com Aspose.OCR em C# – guia completo

Se você precisa **realizar OCR em imagem** em arquivos em um projeto .NET, este guia oferece uma solução pronta‑para‑usar. Usando Aspose.OCR você pode **extrair texto de imagem**, **converter imagem em texto** e **reconhecer texto de PNG** com apenas algumas linhas de código C#.

Você verá um exemplo completo, de ponta a ponta, que carrega um módulo de idioma cirílico, fornece uma imagem PNG ao motor e imprime a string reconhecida no console. Sem serviços externos, sem configuração oculta — apenas o código que você pode copiar, colar e executar.

Ao final do tutorial, você será capaz de **ler texto de imagem** em arquivos de qualquer formato suportado e integrar o resultado em suas próprias aplicações.

---

## O que você precisará

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR tem como alvo .NET Standard 2.0+, portanto .NET 6+ oferece a melhor experiência de tempo de execução |
| Visual Studio 2022 (or any C# IDE) | Para compilar e depurar o exemplo |
| Aspose.OCR NuGet package | Fornece a classe `OcrEngine` e suporte a idiomas |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Demonstrar **reconhecer texto de PNG** e **ler texto de imagem** |

Instale o pacote a partir da linha de comando:

```bash
dotnet add package Aspose.OCR
```

---

## Etapa 1 – criar e configurar o motor OCR

O primeiro passo é instanciar o motor OCR. Este objeto possui toda a configuração necessária para o reconhecimento, como seleção de idioma e manipulação de imagem.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Dica profissional:** Se você planeja processar muitas imagens em um loop, mantenha a mesma instância `OcrEngine` e altere apenas a propriedade `Image` entre as chamadas. Isso evita a sobrecarga de recarregar os dados de idioma repetidamente.

---

## Etapa 2 – selecionar o módulo de idioma

Aspose.OCR suporta mais de 60 idiomas. Para obter resultados precisos, você deve informar ao motor qual(is) idioma(s) esperar. A API moderna usa a propriedade `Language` em vez de um método separado `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Se a imagem contiver vários idiomas, atribua o idioma que cobre a maioria dos caracteres; Aspose.OCR pode lidar com scripts mistos automaticamente.

---

## Etapa 3 – carregar a imagem fonte

O motor OCR trabalha com a classe `Image` fornecida pela Aspose.OCR. Você pode carregar JPEG, BMP, PNG, TIFF e muitos outros formatos. Aqui carregamos um arquivo PNG localizado na pasta `Resources` do projeto.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Erro comum:** Esquecer o caminho relativo correto resulta em uma `FileNotFoundException`. Usar `Path.Combine` como mostrado evita esse problema.

---

## Etapa 4 – executar o processo de reconhecimento

Chamar `Recognize()` inicia o pipeline OCR. Ele retorna `true` quando o texto é detectado com sucesso.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

Se `success` for `false`, você pode recuperar informações de diagnóstico do objeto `OcrResult`.

---

## Etapa 5 – exibir a string reconhecida

Quando o reconhecimento tem sucesso, a propriedade `Text` do resultado contém os caracteres extraídos. Isso atende ao requisito de **converter imagem em texto**.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### Saída esperada no console

```
Recognized text:
Привет мир!
```

A saída exata depende do conteúdo de `sample_cyrillic.png`. Se a imagem contiver texto em inglês, o resultado será a string correspondente em inglês.

---

## Opcional: processar um lote de imagens

Se você precisar **extrair texto de imagem** em arquivos de uma pasta, envolva a lógica em um loop. A mesma instância `OcrEngine` é reutilizada para cada arquivo.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

Esse padrão mantém o uso de memória baixo e demonstra como **ler texto de imagem** em lotes de forma eficiente.

---

## Dicas para maior precisão

| Dica | Explicação |
|-----|-------------|
| **Pré‑processar a imagem** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` melhora o contraste antes do reconhecimento. |
| **Ajustar a configuração OCR** | Defina `ocrEngine.Config.Deskew` ou `ocrEngine.Config.NoiseRemoval` ao lidar com digitalizações inclinadas. |
| **Usar uma fonte de alta resolução** | Imagens com resolução ≥ 300 dpi produzem resultados mais confiáveis. |
| **Validar a saída** | Faça pós‑processamento de `result.Text` com regex ou bibliotecas de verificação ortográfica para capturar artefatos de OCR. |

---

## Perguntas frequentes

**Q: Posso reconhecer texto de arquivos JPEG ou BMP?**  
A: Sim. O método `Image.Load` detecta automaticamente o formato, portanto o mesmo código funciona para JPEG, BMP, TIFF e GIF.

**Q: E se minha imagem contiver caracteres tanto cirílicos quanto ingleses?**  
A: Defina o idioma para um script que cubra ambos, como `Language.Cyrillic`. Aspose.OCR pode lidar com scripts mistos sem chamadas adicionais.

**Q: Existe uma maneira de obter uma pontuação de confiança para cada palavra?**  
A: A partir do Aspose.OCR 23.3, o objeto `OcrResult` fornece uma coleção `Words` onde cada `Word` possui a propriedade `Confidence`. Substitua a simples saída `result.Text` por um loop que lê esses valores se precisar de pontuação detalhada.

---

## Conclusão

Agora você tem um exemplo completo, pronto para produção, que **realiza OCR em imagem** usando Aspose.OCR em C#. O guia percorreu a criação do motor, a seleção do idioma apropriado, o carregamento de uma imagem PNG e a impressão da string extraída — cobrindo todas as etapas necessárias para **extrair texto de imagem**, **converter imagem em texto** e **reconhecer texto de PNG**.

A partir daqui você pode:

* Explorar módulos de idioma adicionais (`Language.Spanish`, `Language.Arabic`, etc.)  
* Armazenar o resultado OCR em um banco de dados ou índice de busca  
* 

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como Realizar OCR em C# – Extrair Texto de Imagem Usando Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Como Realizar OCR em C# – Converter Imagem em Texto com Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Realizar OCR em Imagens com Aspose.OCR para .NET – Converter Imagem em Texto](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}