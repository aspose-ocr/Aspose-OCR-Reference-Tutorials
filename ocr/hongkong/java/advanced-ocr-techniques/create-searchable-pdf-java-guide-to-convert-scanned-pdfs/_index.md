---
category: general
date: 2026-12-07
description: 使用 Aspose OCR 於 Java，將掃描的 PDF 轉換為可搜尋的 PDF。了解如何轉換掃描 PDF、壓縮 PDF 圖像，並高效辨識
  PDF OCR。
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: 使用 Aspose OCR 於 Java，將掃描的 PDF 轉換為可搜尋的 PDF。本分步指南說明如何轉換掃描 PDF、壓縮圖像，並以量化效能數據辨識
  OCR。
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: 在 Java 中建立可搜尋的 PDF – 轉換掃描 PDF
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
title: 建立可搜尋的 PDF – Java 轉換掃描 PDF 指南
url: /zh-hant/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 建立可搜尋的 PDF – Java 指南：將掃描的 PDF 轉換

Ever needed to **create searchable PDF** from a pile of scanned documents? It’s a common headache—your PDFs look fine, but you can’t hit *Ctrl + F* to find anything. The good news? With a few lines of Java and Aspose OCR you can turn those image‑only PDFs into fully searchable files, **convert scanned PDF** to text, and even shrink the result by **compressing PDF images**.  

In this tutorial we’ll walk through a complete, runnable example, explain why each setting matters, and show you how to tweak the process for edge cases like multi‑page scans or low‑resolution images. By the end you’ll have a solid, production‑ready snippet that **recognize pdf ocr** reliably and produces a tidy searchable document.

---

## 快速答案
- **What is the primary class for OCR in Aspose?** `OcrEngine` performs all recognition work.  
- **Can I keep the original scanned image in the output?** Yes—set `setEmbedOriginalImages(true)`.  
- **Which DPI gives the best balance of quality and size?** 300 dpi is recommended for most legal archives.  
- **How do I reduce the final PDF size?** Enable `setCompressImages(true)` for lossless PNG compression.  
- **Do I need a license for production use?** A commercial license is required; a free trial works for evaluation.

---

## 什麼是建立可搜尋的 PDF？
The **create searchable PDF** process adds an invisible text layer to an image‑only PDF so that its contents become searchable and selectable. This is achieved by running OCR on each page, extracting Unicode text, and embedding that text beneath the original bitmap.

---

## 為什麼要在 Java 中使用 Aspose OCR？
Aspose OCR supports **50+ languages**, can process **up to 500 pages per minute** on a standard 3.2 GHz server, and provides built‑in PDF image compression. These quantified capabilities make it a reliable choice for large‑scale document digitisation projects where speed and accuracy are critical.

---

## 您需要的環境

- **Java 17** (or any recent JDK; the API is JDK‑agnostic)  
- **Aspose.OCR for Java** library – obtain from Maven Central (`com.aspose:aspose-ocr`)  
- A scanned PDF (image‑only) you want to make searchable  
- An IDE or text editor you’re comfortable with (IntelliJ, VS Code, Eclipse…)  

No heavy frameworks, no external services—just pure Java and a single third‑party JAR.

---

![建立可搜尋的 PDF 範例](placeholder-image.png "掃描文件建立可搜尋 PDF 的示意圖")

[建立可搜尋的 PDF 範例](placeholder-image.png "掃描文件建立可搜尋 PDF 的示意圖")

*Image alt text:* **create searchable pdf** illustration showing before‑and‑after of a scanned PDF turned into searchable text.

---

## 步驟 1 – 初始化 OCR 引擎

`OcrEngine` is Aspose.OCR's core class that performs optical character recognition on images and PDFs.  
The first thing you must do is spin up an `OcrEngine` instance. Think of it as the brain that will analyse each bitmap inside the PDF and spit out Unicode characters.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Pro tip:** If you plan to process many PDFs in a row, reuse the same `OcrEngine` rather than creating a new one each time. It saves a few milliseconds and reduces memory churn.

---

## 步驟 2 – 設定 PDF 專屬的 OCR 選項

Aspose lets you fine‑tune how the output PDF is built. The three settings below are the most impactful for **compress pdf images** while preserving searchability.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi is a sweet spot; lower values speed things up but can miss small fonts.  
- **CompressImages** – activates lossless PNG compression under the hood; the searchable PDF stays crisp yet lighter.  
- **EmbedOriginalImages** – without this flag the engine would discard the original raster, leaving only invisible text. Keeping the image ensures the PDF looks exactly like the scan, which many compliance teams demand.

---

## 步驟 3 – 將掃描的 PDF 載入 `OcrInput`

`OcrInput` is a wrapper that allows Aspose to read one or more source files (PDFs, PNG, JPEG) as a single OCR job.  
Aspose reads the source file through an `OcrInput` wrapper. You can add multiple files, but for this demo we focus on a single **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Why not just pass a `File`?** Using `OcrInput` gives you the flexibility to concatenate several PDFs or even mix image files (PNG, JPEG) before OCR. It’s the recommended pattern when you **convert scanned pdf** that might be split across multiple sources.

---

## 步驟 4 – 執行 OCR 並取得可搜尋 PDF 的位元組陣列

The `recognize` method returns a byte array that contains the newly created PDF.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

If you need the raw text for other purposes (e.g., indexing), you can also call `ocrEngine.recognize(ocrInput)` which returns a `String`. But for the **create searchable pdf** goal, the byte array is what you’ll write to disk.

---

## 步驟 5 – 將可搜尋的 PDF 儲存至磁碟

Java’s NIO makes writing a byte array a one‑liner.  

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

When you open `searchable_output.pdf` in Adobe Acrobat or any modern viewer, you’ll notice you can now select, copy, and search the text—exactly what the **image pdf to text** transformation promises.

---

## 可選：將掃描的 PDF 轉換為純文字

Sometimes you only need the extracted plain text, not a new PDF. You can reuse the same engine:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

This snippet demonstrates how easy it is to **recognize pdf ocr** for downstream processing like feeding a search index or performing natural‑language analysis.

---

## 如何進一步壓縮 PDF 圖片以減少檔案大小？

To achieve a smaller file size, first enable the built‑in image compression flag, then consider down‑sampling the source images before OCR. Reducing the DPI from 300 to 150 cuts the raster data roughly in half while still keeping most text legible. After OCR, you can also apply additional PDF‑level compression such as object stream optimization. Test different DPI settings on a representative sample to find the sweet spot between size and recognition accuracy.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Lowering DPI will cut the file size roughly in half, but test the readability—some fonts become illegible below 150 dpi. The trade‑off between **compress pdf images** and OCR accuracy is something you’ll decide based on your storage constraints.

---

## Recognize PDF OCR 設定說明

| Setting                | Effect on output                         | Typical use‑case                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | Controls raster resolution of OCR output | High‑quality archives (300 dpi) vs. lightweight web PDFs (150 dpi) |
| `setCompressImages`    | Enables PNG compression                  | When you need to ship PDFs via email or store on cloud |
| `setEmbedOriginalImages`| Keeps original scan visible              | Legal or compliance documents that must retain original look |
| `setLanguage` (optional) | Forces language model (e.g., "eng")    | Multilingual corpora where default auto‑detect may misfire |

Understanding these knobs helps you **recognize pdf ocr** more intelligently and avoid the “blurry text” trap.

---

## Image PDF 轉文字 – 常見陷阱與避免方法

1. **Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample the source before feeding it to Aspose, or request a higher DPI from the scanner.  
2. **Rotated pages** – If pages are scanned sideways, enable auto‑rotate: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Encrypted PDFs** – The engine cannot read password‑protected files; decrypt first using `PdfDocument` from Aspose.PDF.  
4. **Mixed raster and text** – Some PDFs already contain a hidden text layer. Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);` to preserve the original layer.

Addressing these issues ensures your **create searchable pdf** pipeline is robust across real‑world document collections.

---

## 常見問答

**Q: Can I run this on a headless Linux server?**  
A: Yes. Aspose.OCR for Java has no UI dependencies and works fully in headless mode.

**Q: Does the library support languages other than English?**  
A: It supports over 50 languages, including French, German, Chinese, and Arabic. Set the language via `ocrEngine.setLanguage("eng")` or the appropriate ISO code.

**Q: How large a PDF can I process in one go?**  
A: Aspose.OCR can handle PDFs up to 2 GB in size; for larger files, split the document into smaller chunks before OCR.

**Q: Will the original image quality be preserved after compression?**  
A: Enabling `setCompressImages(true)` applies lossless PNG compression, so visual quality remains identical while file size drops by 30‑40 %.

**Q: Do I need a license for development testing?**  
A: A free evaluation license is sufficient for testing; a commercial license is required for production deployments.

---

---

**最後更新：** 2026-12-07  
**測試環境：** Aspose.OCR for Java 24.11  
**作者：** Aspose

## 相關教學

- [使用 Aspose.OCR Java API 提取與辨識 PDF 文字](/ocr/java/ocr-operations/)
- [使用 Java 完整批次 OCR 轉 PDF 壓縮 PDF 圖片指南](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [建立 OCR 引擎 Java 從大型圖像辨識文字](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}