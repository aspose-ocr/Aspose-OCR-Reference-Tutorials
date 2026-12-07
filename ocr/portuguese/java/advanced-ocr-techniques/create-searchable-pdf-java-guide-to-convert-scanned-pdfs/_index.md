---
category: general
date: 2026-12-07
description: Crie PDF pesquisável a partir de um PDF escaneado usando Aspose OCR em
  Java. Aprenda a converter PDFs escaneados, compactar imagens de PDF e reconhecer
  OCR de PDF de forma eficiente.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Crie PDF pesquisável a partir de um PDF escaneado usando Aspose OCR
  em Java. Este guia passo a passo mostra como converter PDFs escaneados, compactar
  imagens e reconhecer OCR com dados de desempenho quantificados.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Criar PDF pesquisável em Java – converter PDFs escaneados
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
title: Criar PDF pesquisável – Guia Java para converter PDFs escaneados
url: /pt/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar PDF pesquisável – Guia Java para converter PDFs digitalizados

Já precisou **criar PDF pesquisável** a partir de uma pilha de documentos digitalizados? É um problema comum—seus PDFs parecem bons, mas você não consegue usar *Ctrl + F* para encontrar nada. A boa notícia? Com algumas linhas de Java e Aspose OCR você pode transformar esses PDFs apenas de imagem em arquivos totalmente pesquisáveis, **converter PDF digitalizado** em texto e ainda reduzir o resultado ao **compactar imagens PDF**.  

Neste tutorial, percorreremos um exemplo completo e executável, explicaremos por que cada configuração importa e mostraremos como ajustar o processo para casos extremos, como digitalizações de várias páginas ou imagens de baixa resolução. Ao final, você terá um trecho sólido, pronto para produção, que **recognize pdf ocr** de forma confiável e produz um documento pesquisável organizado.

---

## Respostas rápidas
- **Qual é a classe principal para OCR no Aspose?** `OcrEngine` realiza todo o trabalho de reconhecimento.  
- **Posso manter a imagem escaneada original na saída?** Sim—defina `setEmbedOriginalImages(true)`.  
- **Qual DPI oferece o melhor equilíbrio entre qualidade e tamanho?** 300 dpi é recomendado para a maioria dos arquivos legais.  
- **Como reduzo o tamanho final do PDF?** Ative `setCompressImages(true)` para compressão PNG sem perdas.  
- **Preciso de licença para uso em produção?** É necessária uma licença comercial; um teste gratuito funciona para avaliação.

---

## O que é criar PDF pesquisável?
O processo de **criar PDF pesquisável** adiciona uma camada de texto invisível a um PDF apenas de imagem, de modo que seu conteúdo se torne pesquisável e selecionável. Isso é conseguido executando OCR em cada página, extraindo texto Unicode e incorporando esse texto abaixo do bitmap original.

---

## Por que usar Aspose OCR para Java?
Aspose OCR suporta **mais de 50 idiomas**, pode processar **até 500 páginas por minuto** em um servidor padrão de 3.2 GHz e fornece compressão de imagens PDF integrada. Essas capacidades quantificadas tornam‑no uma escolha confiável para projetos de digitalização de documentos em larga escala, onde velocidade e precisão são críticas.

---

## O que você precisará

- **Java 17** (ou qualquer JDK recente; a API é agnóstica ao JDK)  
- **Aspose.OCR for Java** library – obtenha do Maven Central (`com.aspose:aspose-ocr`)  
- Um PDF digitalizado (apenas imagem) que você deseja tornar pesquisável  
- Uma IDE ou editor de texto com o qual você se sinta confortável (IntelliJ, VS Code, Eclipse…)  

Sem frameworks pesados, sem serviços externos—apenas Java puro e um único JAR de terceiros.

![exemplo de pdf pesquisável](placeholder-image.png "Ilustração de um PDF pesquisável criado a partir de um documento digitalizado")

[exemplo de pdf pesquisável](placeholder-image.png "Ilustração de um PDF pesquisável criado a partir de um documento digitalizado")

*Texto alternativo da imagem:* **pdf pesquisável** ilustração mostrando antes‑e‑depois de um PDF digitalizado transformado em texto pesquisável.

---

## Etapa 1 – inicializar o mecanismo OCR

`OcrEngine` é a classe central do Aspose.OCR que realiza reconhecimento óptico de caracteres em imagens e PDFs.  
A primeira coisa que você deve fazer é criar uma instância de `OcrEngine`. Pense nela como o cérebro que analisará cada bitmap dentro do PDF e gerará caracteres Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Dica:** Se você planeja processar muitos PDFs consecutivamente, reutilize o mesmo `OcrEngine` em vez de criar um novo a cada vez. Isso economiza alguns milissegundos e reduz o consumo de memória.

---

## Etapa 2 – configurar opções OCR específicas para PDF

Aspose permite ajustar finamente como o PDF de saída é construído. As três configurações abaixo são as mais impactantes para **compactar imagens pdf** enquanto preservam a pesquisabilidade.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **DPI de Saída** – 300 dpi é um ponto ideal; valores menores aceleram o processo, mas podem perder fontes pequenas.  
- **CompressImages** – ativa compressão PNG sem perdas; o PDF pesquisável permanece nítido, porém mais leve.  
- **EmbedOriginalImages** – sem essa flag o mecanismo descartaria o raster original, deixando apenas texto invisível. Manter a imagem garante que o PDF tenha exatamente a aparência da digitalização, o que muitas equipes de conformidade exigem.

---

## Etapa 3 – carregar seu PDF digitalizado em um `OcrInput`

`OcrInput` é um wrapper que permite ao Aspose ler um ou mais arquivos de origem (PDFs, PNG, JPEG) como um único trabalho de OCR.  
Aspose lê o arquivo de origem através de um wrapper `OcrInput`. Você pode adicionar vários arquivos, mas para esta demonstração nos concentramos em um único **PDF de imagem**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Por que não passar apenas um `File`?** Usar `OcrInput` oferece a flexibilidade de concatenar vários PDFs ou até misturar arquivos de imagem (PNG, JPEG) antes do OCR. É o padrão recomendado quando você **converte pdf digitalizado** que pode estar dividido em várias fontes.

---

## Etapa 4 – executar OCR e obter um PDF pesquisável como array de bytes

O método `recognize` retorna um array de bytes que contém o PDF recém‑criado.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Se precisar do texto bruto para outros fins (por exemplo, indexação), também pode chamar `ocrEngine.recognize(ocrInput)` que retorna uma `String`. Mas para o objetivo de **criar pdf pesquisável**, o array de bytes é o que você gravará no disco.

---

## Etapa 5 – salvar o PDF pesquisável no disco

O NIO do Java torna a gravação de um array de bytes em uma única linha.  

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

Ao abrir `searchable_output.pdf` no Adobe Acrobat ou em qualquer visualizador moderno, você perceberá que agora pode selecionar, copiar e pesquisar o texto—exatamente o que a transformação **imagem pdf para texto** promete.

---

## Opcional: converter PDF digitalizado para texto simples

Às vezes você só precisa do texto simples extraído, não de um novo PDF. Você pode reutilizar o mesmo mecanismo:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Este trecho demonstra como é fácil **recognize pdf ocr** para processamento posterior, como alimentar um índice de busca ou realizar análise de linguagem natural.

---

## Como posso compactar ainda mais as imagens PDF para arquivos menores?

Para obter um tamanho de arquivo menor, primeiro habilite a flag de compressão de imagem integrada, depois considere reduzir a resolução das imagens de origem antes do OCR. Reduzir o DPI de 300 para 150 corta os dados raster em cerca de metade, mantendo a maior parte do texto legível. Após o OCR, você também pode aplicar compressão adicional ao nível do PDF, como otimização de fluxo de objetos. Teste diferentes configurações de DPI em uma amostra representativa para encontrar o ponto ideal entre tamanho e precisão de reconhecimento.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Reduzir o DPI reduzirá o tamanho do arquivo em cerca de metade, mas teste a legibilidade—algumas fontes se tornam ilegíveis abaixo de 150 dpi. O trade‑off entre **compactar imagens pdf** e a precisão do OCR é algo que você decidirá com base nas suas restrições de armazenamento.

---

## Configurações de OCR de PDF explicadas

| Configuração                | Efeito na saída                         | Caso de uso típico                                   |
|-----------------------------|------------------------------------------|------------------------------------------------------|
| `setOutputDpi(int)`         | Controla a resolução raster da saída OCR | Arquivos de alta qualidade (300 dpi) vs. PDFs leves para web (150 dpi) |
| `setCompressImages`         | Ativa compressão PNG                     | Quando você precisa enviar PDFs por e‑mail ou armazenar na nuvem |
| `setEmbedOriginalImages`    | Mantém a digitalização original visível  | Documentos legais ou de conformidade que devem manter a aparência original |
| `setLanguage` (opcional)    | Força o modelo de idioma (ex.: "eng")    | Corpora multilíngues onde a detecção automática padrão pode falhar |

Entender esses botões ajuda você a **recognize pdf ocr** de forma mais inteligente e evitar a armadilha do “texto borrado”.

---

## PDF de imagem para texto – armadilhas comuns e como evitá‑las

1. **Digitalizações de baixa resolução** – A precisão do OCR cai drasticamente abaixo de 150 dpi. Aumente a resolução da fonte antes de enviá‑la ao Aspose, ou solicite um DPI maior ao scanner.  
2. **Páginas giradas** – Se as páginas foram digitalizadas de lado, habilite a rotação automática: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDFs criptografados** – O mecanismo não pode ler arquivos protegidos por senha; descriptografe primeiro usando `PdfDocument` do Aspose.PDF.  
4. **Raster e texto misturados** – Alguns PDFs já contêm uma camada de texto oculta. Executar OCR novamente pode duplicar o texto. Use `PdfOcrOptions.setSkipExistingText(true);` para preservar a camada original.  

Abordar essas questões garante que seu pipeline de **criar pdf pesquisável** seja robusto em coleções de documentos do mundo real.

---

## Perguntas frequentes

**Q: Posso executar isso em um servidor Linux sem interface gráfica?**  
A: Sim. Aspose.OCR for Java não tem dependências de UI e funciona totalmente em modo headless.

**Q: A biblioteca suporta idiomas além do inglês?**  
A: Ela suporta mais de 50 idiomas, incluindo francês, alemão, chinês e árabe. Defina o idioma via `ocrEngine.setLanguage("eng")` ou o código ISO apropriado.

**Q: Qual o tamanho máximo de PDF que posso processar de uma vez?**  
A: Aspose.OCR pode lidar com PDFs de até 2 GB; para arquivos maiores, divida o documento em partes menores antes do OCR.

**Q: A qualidade da imagem original será preservada após a compressão?**  
A: Ativar `setCompressImages(true)` aplica compressão PNG sem perdas, portanto a qualidade visual permanece idêntica enquanto o tamanho do arquivo diminui em 30‑40 %.

**Q: Preciso de licença para testes de desenvolvimento?**  
A: Uma licença de avaliação gratuita é suficiente para testes; uma licença comercial é necessária para implantações em produção.

---

**Last Updated:** 2026-12-07  
**Tested With:** Aspose.OCR for Java 24.11  
**Author:** Aspose

## Tutoriais Relacionados

- [Extrair e Reconhecer Texto PDF Usando Aspose.OCR API Java](/ocr/java/ocr-operations/)
- [Compactar Imagens Pdf com Java Guia Completo de OCR em Lote para PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Criar Motor OCR Java Reconhecer Texto de Imagens Grandes](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}