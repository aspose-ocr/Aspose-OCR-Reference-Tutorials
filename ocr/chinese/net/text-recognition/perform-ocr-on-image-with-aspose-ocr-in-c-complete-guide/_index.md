---
category: general
date: 2026-12-18
description: 使用 Aspose.OCR 在 C# 中对图像执行 OCR。了解如何从图像中提取文本、将图像转换为文本，以及识别 PNG 文件中的文本。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: zh
lastmod: 2026-12-18
og_description: 使用 Aspose.OCR 在 C# 中对图像执行 OCR。本教程展示如何从图像中提取文本、将图像转换为文本，以及读取 PNG 文件中的文本。
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: 使用 Aspose.OCR 对图像进行 OCR – 步骤式 C# 指南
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
title: 使用 Aspose.OCR 在 C# 中对图像进行 OCR – 完整指南
url: /zh/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中使用 Aspose.OCR 对图像执行 OCR – 完整指南

如果您需要在 .NET 项目中 **对图像执行 OCR**，本指南提供了一个可直接运行的解决方案。使用 Aspose.OCR，您可以 **从图像中提取文本**、**将图像转换为文本**，以及 **识别 PNG 资源中的文本**，只需几行 C# 代码。

您将看到一个完整的端到端示例，它加载西里尔语语言模块，将 PNG 图片输入引擎，并将识别的字符串打印到控制台。无需外部服务，也没有隐藏的配置——只需复制、粘贴并运行的代码。

通过本教程，您将能够 **从图像中读取文本**（支持的任何格式），并将结果集成到您自己的应用程序中。

---

## 您需要的条件

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR 目标为 .NET Standard 2.0+，因此 .NET 6+ 提供最佳运行时体验 |
| Visual Studio 2022 (or any C# IDE) | 用于编译和调试示例 |
| Aspose.OCR NuGet package | 提供 `OcrEngine` 类和语言支持 |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | 演示 **从 PNG 识别文本** 和 **从图像读取文本** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## 步骤 1 – 创建并配置 OCR 引擎

The first step is to instantiate the OCR engine. This object owns all the configuration needed for recognition, such as language selection and image handling.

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

**技巧提示：** 如果您计划在循环中处理大量图像，请保持同一个 `OcrEngine` 实例，仅在调用之间更改 `Image` 属性。这可以避免重复加载语言数据的开销。

---

## 步骤 2 – 选择语言模块

Aspose.OCR 支持超过 60 种语言。要获得准确的结果，必须告知引擎预期的语言。现代 API 使用 `Language` 属性，而不是单独的 `LoadModule` 方法。

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

如果图像包含多种语言，请指定覆盖大多数字符的语言；Aspose.OCR 能自动处理混合脚本。

---

## 步骤 3 – 加载源图像

OCR 引擎使用 Aspose.OCR 提供的 `Image` 类。您可以加载 JPEG、BMP、PNG、TIFF 等多种格式。这里我们加载项目 `Resources` 文件夹中的 PNG 文件。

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

**常见错误：** 忘记正确的相对路径会导致 `FileNotFoundException`。如示例所示使用 `Path.Combine` 可避免此问题。

---

## 步骤 4 – 运行识别过程

调用 `Recognize()` 开始 OCR 流程。当成功检测到文本时返回 `true`。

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

如果 `success` 为 `false`，可以从 `OcrResult` 对象获取诊断信息。

---

## 步骤 5 – 输出识别的字符串

识别成功后，结果的 `Text` 属性包含提取的字符。这满足了 **将图像转换为文本** 的需求。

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

### 预期的控制台输出

```
Recognized text:
Привет мир!
```

确切的输出取决于 `sample_cyrillic.png` 的内容。如果图像包含英文文本，结果将是相应的英文字符串。

---

## 可选：批量处理图像

如果您需要在文件夹中 **从图像中提取文本**，可以将逻辑包装在循环中。每个文件都复用同一个 `OcrEngine` 实例。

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

此模式保持低内存使用，并演示了如何高效 **从图像批量读取文本**。

---

## 提高准确性的技巧

| Tip | Explanation |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` 在识别前提升对比度。 |
| **Adjust the OCR configuration** | 在处理倾斜扫描时，设置 `ocrEngine.Config.Deskew` 或 `ocrEngine.Config.NoiseRemoval`。 |
| **Use a high‑resolution source** | 分辨率 ≥ 300 dpi 的图像可产生更可靠的结果。 |
| **Validate the output** | 使用正则表达式或拼写检查库对 `result.Text` 进行后处理，以捕获 OCR 产生的错误。 |

---

## 常见问题

**问：我可以识别 JPEG 或 BMP 文件中的文本吗？**  
**答：** 可以。`Image.Load` 方法会自动检测格式，因此相同的代码适用于 JPEG、BMP、TIFF 和 GIF。

**问：如果我的图像同时包含西里尔文和英文字符怎么办？**  
**答：** 将语言设置为覆盖两者的脚本，例如 `Language.Cyrillic`。Aspose.OCR 能在不额外调用的情况下处理混合脚本。

**问：有没有办法获取每个单词的置信度分数？**  
**答：** 从 Aspose.OCR 23.3 开始，`OcrResult` 对象提供了 `Words` 集合，每个 `Word` 都有 `Confidence` 属性。如果需要细粒度评分，可用循环读取这些值，替代简单的 `result.Text` 输出。

---

## 结论

现在您拥有一个完整的、可用于生产的示例，使用 Aspose.OCR 在 C# 中 **对图像执行 OCR**。本指南演示了创建引擎、选择合适的语言、加载 PNG 图片以及打印提取的字符串——涵盖了实现 **从图像中提取文本**、**将图像转换为文本** 和 **从 PNG 识别文本** 所需的每一步。

从这里您可以：

* 探索更多语言模块（`Language.Spanish`、`Language.Arabic` 等）  
* 将 OCR 结果存储到数据库或搜索索引中  
* 

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，基于本指南展示的技术。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方案。

- [如何在 C# 中执行 OCR – 使用 Aspose OCR 从图像提取文本](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [如何在 C# 中执行 OCR – 使用 Aspose OCR 将图像转换为文本](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [使用 Aspose.OCR for .NET 对图像执行 OCR – 将图像转换为文本](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}