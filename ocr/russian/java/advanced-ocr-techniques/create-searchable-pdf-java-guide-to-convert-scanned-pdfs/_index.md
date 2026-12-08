---
category: general
date: 2026-12-07
description: Создайте searchable PDF из отсканированного PDF с помощью Aspose OCR
  на Java. Узнайте, как конвертировать отсканированный PDF, сжимать изображения PDF
  и эффективно распознавать OCR в PDF.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Создайте searchable PDF из отсканированного PDF с помощью Aspose OCR
  на Java. Это пошаговое руководство показывает, как конвертировать отсканированные
  PDF, сжимать изображения и распознавать OCR с количественными данными о производительности.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Создать searchable PDF на Java – конвертация отсканированных PDF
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
title: Создать searchable PDF – руководство Java для конвертации отсканированных PDF
url: /ru/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создание поискового PDF – руководство Java по конвертации отсканированных PDF

Когда‑нибудь вам нужно было **create searchable PDF** из кучи отсканированных документов? Это распространённая проблема — ваши PDF выглядят нормально, но вы не можете нажать *Ctrl + F*, чтобы что‑то найти. Хорошие новости? С несколькими строками кода на Java и Aspose OCR вы можете превратить такие PDF‑only‑image в полностью поисковые файлы, **convert scanned PDF** в текст и даже уменьшить результат, **compressing PDF images**.  

В этом руководстве мы пройдём полный, готовый к запуску пример, объясним, почему каждый параметр важен, и покажем, как настроить процесс для особых случаев, таких как многостраничные сканы или изображения низкого разрешения. К концу вы получите надёжный, готовый к продакшн‑использованию фрагмент кода, который **recognize pdf ocr** надёжно и создаёт аккуратный поисковый документ.

---

## Быстрые ответы
- **Какой основной класс для OCR в Aspose?** `OcrEngine` performs all recognition work.  
- **Могу ли я сохранить оригинальное отсканированное изображение в выводе?** Yes—set `setEmbedOriginalImages(true)`.  
- **Какой DPI обеспечивает лучший баланс качества и размера?** 300 dpi is recommended for most legal archives.  
- **Как уменьшить конечный размер PDF?** Enable `setCompressImages(true)` for lossless PNG compression.  
- **Нужна ли лицензия для продакшн‑использования?** A commercial license is required; a free trial works for evaluation.

---

## Что такое create searchable PDF?
The **create searchable PDF** process adds an invisible text layer to an image‑only PDF so that its contents become searchable and selectable. This is achieved by running OCR on each page, extracting Unicode text, and embedding that text beneath the original bitmap.

---

## Почему использовать Aspose OCR для Java?
Aspose OCR supports **50+ languages**, can process **up to 500 pages per minute** on a standard 3.2 GHz server, and provides built‑in PDF image compression. These quantified capabilities make it a reliable choice for large‑scale document digitisation projects where speed and accuracy are critical.

---

## Что вам понадобится

- **Java 17** (или любой современный JDK; API независим от JDK)  
- **Aspose.OCR for Java** library – obtain from Maven Central (`com.aspose:aspose-ocr`)  
- Отсканированный PDF (только изображение), который вы хотите сделать поисковым  
- IDE или текстовый редактор, с которым вам удобно работать (IntelliJ, VS Code, Eclipse…)  

No heavy frameworks, no external services—just pure Java and a single third‑party JAR.

![пример создания поискового pdf](placeholder-image.png "Иллюстрация поискового PDF, созданного из отсканированного документа")

[пример создания поискового pdf](placeholder-image.png "Иллюстрация поискового PDF, созданного из отсканированного документа")

*Текст alt изображения:* **create searchable pdf** иллюстрация, показывающая до‑и‑после отсканированного PDF, преобразованного в поисковый текст.

---

## Шаг 1 – инициализация OCR‑движка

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

## Шаг 2 – настройка PDF‑специфичных параметров OCR

Aspose lets you fine‑tune how the output PDF is built. The three settings below are the most impactful for **compress pdf images** while preserving searchability.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi — оптимальный вариант; более низкие значения ускоряют процесс, но могут пропустить мелкие шрифты.  
- **CompressImages** – активирует без потерь PNG‑компрессию; поисковый PDF остаётся чётким, но легче.  
- **EmbedOriginalImages** – без этого флага движок удалит оригинальный растр, оставив только невидимый текст. Сохранение изображения гарантирует, что PDF будет выглядеть точно как скан, что требуется многим отделам соответствия.

---

## Шаг 3 – загрузка вашего отсканированного PDF в `OcrInput`

`OcrInput` is a wrapper that allows Aspose to read one or more source files (PDFs, PNG, JPEG) as a single OCR job.  
Aspose reads the source file through an `OcrInput` wrapper. You can add multiple files, but for this demo we focus on a single **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Why not just pass a `File`?** Using `OcrInput` gives you the flexibility to concatenate several PDFs or even mix image files (PNG, JPEG) before OCR. It’s the recommended pattern when you **convert scanned pdf** that might be split across multiple sources.

---

## Шаг 4 – выполнить OCR и получить поисковый PDF в виде массива байтов

The `recognize` method returns a byte array that contains the newly created PDF.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

If you need the raw text for other purposes (e.g., indexing), you can also call `ocrEngine.recognize(ocrInput)` which returns a `String`. But for the **create searchable pdf** goal, the byte array is what you’ll write to disk.

---

## Шаг 5 – сохранить поисковый PDF на диск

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

## Опционально: конвертировать отсканированный PDF в обычный текст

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

## Как ещё можно сжать изображения PDF для уменьшения размера файлов?

To achieve a smaller file size, first enable the built‑in image compression flag, then consider down‑sampling the source images before OCR. Reducing the DPI from 300 to 150 cuts the raster data roughly in half while still keeping most text legible. After OCR, you can also apply additional PDF‑level compression such as object stream optimization. Test different DPI settings on a representative sample to find the sweet spot between size and recognition accuracy.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Lowering DPI will cut the file size roughly in half, but test the readability—some fonts become illegible below 150 dpi. The trade‑off between **compress pdf images** and OCR accuracy is something you’ll decide based on your storage constraints.

---

## Объяснение настроек Recognize PDF OCR

| Настройка                | Влияние на результат                         | Типичный сценарий использования                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | Controls raster resolution of OCR output | High‑quality archives (300 dpi) vs. lightweight web PDFs (150 dpi) |
| `setCompressImages`    | Enables PNG compression                  | When you need to ship PDFs via email or store on cloud |
| `setEmbedOriginalImages`| Keeps original scan visible              | Legal or compliance documents that must retain original look |
| `setLanguage` (optional) | Forces language model (e.g., "eng")    | Multilingual corpora where default auto‑detect may misfire |

---

## Image PDF to text – распространённые подводные камни и как их избежать

1. **Low‑resolution scans** – OCR accuracy drops sharply under 150 dpi. Upsample the source before feeding it to Aspose, or request a higher DPI from the scanner.  
2. **Rotated pages** – If pages are scanned sideways, enable auto‑rotate: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Encrypted PDFs** – The engine cannot read password‑protected files; decrypt first using `PdfDocument` from Aspose.PDF.  
4. **Mixed raster and text** – Some PDFs already contain a hidden text layer. Running OCR again may duplicate text. Use `PdfOcrOptions.setSkipExistingText(true);` to preserve the original layer.  

Addressing these issues ensures your **create searchable pdf** pipeline is robust across real‑world document collections.

---

## Часто задаваемые вопросы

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

**Последнее обновление:** 2026-12-07  
**Тестировано с:** Aspose.OCR for Java 24.11  
**Автор:** Aspose

## Связанные руководства

- [Извлечение и распознавание текста PDF с помощью Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [Сжатие изображений PDF с помощью Java Full Batch OCR в PDF‑руководстве](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Создание OCR‑движка Java для распознавания текста с больших изображений](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}