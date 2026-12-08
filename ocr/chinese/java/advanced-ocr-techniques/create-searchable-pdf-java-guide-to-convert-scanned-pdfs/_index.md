---
category: general
date: 2026-12-07
description: 使用 Aspose OCR 在 Java 中从扫描的 PDF 创建可搜索 PDF。了解如何转换扫描 PDF、压缩 PDF 图像，并高效识别
  PDF OCR。
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: 使用 Aspose OCR 在 Java 中从扫描的 PDF 创建可搜索 PDF。本分步指南展示了如何转换扫描 PDF、压缩图像，并通过量化的性能数据识别
  OCR。
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: 在 Java 中创建可搜索 PDF – 转换扫描 PDF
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
title: 创建可搜索 PDF – Java 转换扫描 PDF 的指南
url: /zh/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 创建可搜索 PDF – Java 指南：将扫描的 PDF 转换

是否曾经需要从一堆扫描文档中**创建可搜索 PDF**？这是一件常见的烦恼——你的 PDF 看起来不错，但无法使用 *Ctrl + F* 来查找任何内容。好消息是？只需几行 Java 代码和 Aspose OCR，你就可以将这些仅包含图像的 PDF 转换为完全可搜索的文件，**将扫描的 PDF**转换为文本，甚至通过**压缩 PDF 图像**来缩小结果。  

在本教程中，我们将逐步演示一个完整的可运行示例，解释每个设置为何重要，并展示如何针对多页扫描或低分辨率图像等边缘情况进行微调。完成后，你将拥有一个可靠的、可用于生产环境的代码片段，能够可靠地**recognize pdf ocr**并生成整洁的可搜索文档。

---

## 快速答案
- **Aspose 中 OCR 的主要类是什么？** `OcrEngine` 执行所有识别工作。  
- **我可以在输出中保留原始扫描图像吗？** 可以——设置 `setEmbedOriginalImages(true)`。  
- **哪种 DPI 在质量和大小之间提供最佳平衡？** 对大多数法律档案推荐使用 300 dpi。  
- **如何减小最终 PDF 的大小？** 启用 `setCompressImages(true)` 以实现无损 PNG 压缩。  
- **生产环境使用是否需要许可证？** 需要商业许可证；免费试用可用于评估。

---

## 什么是创建可搜索 PDF？
**创建可搜索 PDF** 过程会在仅包含图像的 PDF 上添加一个不可见的文本层，使其内容可搜索且可选择。通过对每页运行 OCR，提取 Unicode 文本，并将该文本嵌入原始位图下方来实现。

## 为什么在 Java 中使用 Aspose OCR？
Aspose OCR 支持 **50+ 种语言**，在标准 3.2 GHz 服务器上每分钟可处理 **多达 500 页**，并提供内置的 PDF 图像压缩。这些可量化的能力使其成为速度和准确性至关重要的大规模文档数字化项目的可靠选择。

## 您需要的环境
- **Java 17**（或任何近期的 JDK；API 与 JDK 无关）  
- **Aspose.OCR for Java** 库 – 从 Maven Central 获取 (`com.aspose:aspose-ocr`)  
- 您想要使其可搜索的扫描 PDF（仅图像）  
- 您熟悉的 IDE 或文本编辑器（IntelliJ、VS Code、Eclipse…）  

无需繁重的框架，也不需要外部服务——仅使用纯 Java 和一个第三方 JAR。

![创建可搜索 PDF 示例](placeholder-image.png "从扫描文档创建的可搜索 PDF 的示意图")

[创建可搜索 PDF 示例](placeholder-image.png "从扫描文档创建的可搜索 PDF 的示意图")

*图片替代文字:* **create searchable pdf** 插图，展示扫描 PDF 转换为可搜索文本的前后对比。

## 步骤 1 – 初始化 OCR 引擎

`OcrEngine` 是 Aspose.OCR 的核心类，执行图像和 PDF 的光学字符识别。  
您必须做的第一件事是创建一个 `OcrEngine` 实例。可以把它看作大脑，它会分析 PDF 中的每个位图并输出 Unicode 字符。  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **专业提示:** 如果计划连续处理许多 PDF，请重复使用同一个 `OcrEngine`，而不是每次都创建新的实例。这可以节省几毫秒并降低内存消耗。

## 步骤 2 – 配置 PDF 特定的 OCR 选项

Aspose 允许您微调输出 PDF 的构建方式。以下三个设置对在保持可搜索性的同时**压缩 PDF 图像**影响最大。  

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **输出 DPI** – 300 dpi 是一个折中点；较低的值可以加快速度，但可能会漏掉小字体。  
- **CompressImages** – 在内部启用无损 PNG 压缩；可搜索的 PDF 保持清晰同时文件更轻。  
- **EmbedOriginalImages** – 若不设置此标志，引擎会丢弃原始光栅图像，仅留下不可见的文本。保留图像可确保 PDF 与扫描件外观完全一致，这是许多合规团队的要求。

## 步骤 3 – 将扫描的 PDF 加载到 `OcrInput` 中

`OcrInput` 是一个包装器，允许 Aspose 将一个或多个源文件（PDF、PNG、JPEG）作为单个 OCR 任务读取。  
Aspose 通过 `OcrInput` 包装器读取源文件。您可以添加多个文件，但在本示例中我们专注于单个 **image PDF**。  

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **为什么不直接传递 `File`？** 使用 `OcrInput` 能让您在 OCR 前将多个 PDF 合并或混合图像文件（PNG、JPEG）。当您**convert scanned pdf**可能分散在多个来源时，这是推荐的模式。

## 步骤 4 – 执行 OCR 并获取可搜索 PDF 的字节数组

`recognize` 方法返回包含新创建 PDF 的字节数组。  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

如果您需要原始文本用于其他目的（例如索引），也可以调用 `ocrEngine.recognize(ocrInput)`，它返回一个 `String`。但对于 **create searchable pdf** 的目标，字节数组才是您要写入磁盘的内容。

## 步骤 5 – 将可搜索 PDF 保存到磁盘

Java 的 NIO 让写入字节数组只需一行代码。  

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

当您在 Adobe Acrobat 或任何现代阅读器中打开 `searchable_output.pdf` 时，会发现现在可以选择、复制和搜索文本——正是 **image pdf to text** 转换所承诺的效果。

## 可选：将扫描的 PDF 转换为纯文本

有时您只需要提取的纯文本，而不是新的 PDF。您可以复用同一个引擎：

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

此代码片段演示了如何轻松实现 **recognize pdf ocr**，以便进行下游处理，例如填充搜索索引或进行自然语言分析。

## 如何进一步压缩 PDF 图像以获得更小的文件？

为了获得更小的文件大小，首先启用内置的图像压缩标志，然后考虑在 OCR 前对源图像进行降采样。将 DPI 从 300 降至 150 可将光栅数据大致减半，同时仍保持大多数文本可读。OCR 完成后，您还可以应用额外的 PDF 级别压缩，例如对象流优化。对代表性样本测试不同的 DPI 设置，以找到大小与识别准确性之间的最佳平衡点。  

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

降低 DPI 会将文件大小大致减半，但请测试可读性——某些字体在低于 150 dpi 时会变得难以辨认。**compress pdf images** 与 OCR 准确性之间的权衡取决于您的存储限制。

## 解释 Recognize PDF OCR 设置

| 设置                     | 对输出的影响                                 | 典型使用场景                                         |
|--------------------------|--------------------------------------------|------------------------------------------------------|
| `setOutputDpi(int)`      | 控制 OCR 输出的光栅分辨率                   | 高质量档案（300 dpi）与轻量级网页 PDF（150 dpi）之间的对比 |
| `setCompressImages`      | 启用 PNG 压缩                               | 当需要通过电子邮件发送 PDF 或存储在云端时               |
| `setEmbedOriginalImages` | 保留原始扫描图像可见                         | 必须保留原始外观的法律或合规文档                         |
| `setLanguage` (optional) | 强制使用语言模型（例如 “eng”）               | 多语言语料库，默认自动检测可能出错                       |

## Image PDF 转文本 – 常见陷阱及规避方法

1. **低分辨率扫描** – OCR 准确率在低于 150 dpi 时急剧下降。请在将源文件提供给 Aspose 前进行上采样，或向扫描仪请求更高的 DPI。  
2. **旋转页面** – 如果页面是横向扫描的，请启用自动旋转：`pdfOcrOptions.setAutoRotate(true);`。  
3. **加密 PDF** – 引擎无法读取受密码保护的文件；请先使用 Aspose.PDF 的 `PdfDocument` 进行解密。  
4. **光栅与文本混合** – 某些 PDF 已包含隐藏的文本层。再次运行 OCR 可能会导致文本重复。使用 `PdfOcrOptions.setSkipExistingText(true);` 可保留原始层。  

解决这些问题可确保您的 **create searchable pdf** 流程在真实文档集合中保持稳健。

## 常见问题

**Q: 我可以在无头 Linux 服务器上运行吗？**  
A: 可以。Aspose.OCR for Java 没有 UI 依赖，完全支持无头模式。

**Q: 该库是否支持除英语之外的语言？**  
A: 它支持超过 50 种语言，包括法语、德语、中文和阿拉伯语。通过 `ocrEngine.setLanguage("eng")` 或相应的 ISO 代码设置语言。

**Q: 我一次可以处理多大的 PDF？**  
A: Aspose.OCR 能处理最高达 2 GB 的 PDF；对于更大的文件，请在 OCR 前将文档拆分为更小的块。

**Q: 压缩后原始图像质量会被保留吗？**  
A: 启用 `setCompressImages(true)` 会进行无损 PNG 压缩，因此视觉质量保持不变，同时文件大小下降 30‑40 %。

**Q: 开发测试是否需要许可证？**  
A: 免费评估许可证足以用于测试；生产部署需要商业许可证。

---

**最后更新:** 2026-12-07  
**测试版本:** Aspose.OCR for Java 24.11  
**作者:** Aspose

## 相关教程

- [使用 Aspose.OCR Java API 提取并识别 PDF 文本](/ocr/java/ocr-operations/)
- [使用 Java 完整批处理 OCR 到 PDF 的压缩 PDF 图像指南](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [创建 OCR 引擎 Java 从大图像识别文本](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}