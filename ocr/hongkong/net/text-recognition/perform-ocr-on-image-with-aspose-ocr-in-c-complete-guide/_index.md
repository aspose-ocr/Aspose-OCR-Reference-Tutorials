---
category: general
date: 2026-12-18
description: 使用 Aspose.OCR 於 C# 執行影像 OCR。學習如何從影像提取文字、將影像轉換為文字，以及辨識 PNG 檔案中的文字。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: zh-hant
lastmod: 2026-12-18
og_description: 使用 Aspose.OCR 在 C# 中對圖像執行 OCR。本教學示範如何從圖像提取文字、將圖像轉換為文字，以及從 PNG 檔案讀取文字。
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: 使用 Aspose.OCR 於圖像執行 OCR – 步驟式 C# 教學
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
title: 使用 Aspose.OCR 在 C# 中對圖像執行 OCR – 完整指南
url: /zh-hant/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中使用 Aspose.OCR 執行影像 OCR – 完整指南

如果您需要在 .NET 專案中 **執行影像 OCR**，本指南提供一個可直接執行的解決方案。使用 Aspose.OCR，您可以 **從影像中擷取文字**、**將影像轉換為文字**，以及 **辨識 PNG 影像文字**，只需幾行 C# 程式碼。

您將看到一個完整的端對端範例：載入西里爾語言模組、將 PNG 圖片送入引擎，並將辨識出的字串印到主控台。無需外部服務、無隱藏設定——只要複製、貼上、執行即可。

完成本教學後，您將能夠 **從影像讀取文字**（支援的任何格式），並將結果整合到自己的應用程式中。

---

## 需求條件

| 需求 | 原因 |
|------|------|
| .NET 6.0 或更新版本 | Aspose.OCR 目標為 .NET Standard 2.0+，因此 .NET 6+ 可提供最佳執行環境 |
| Visual Studio 2022（或任何 C# IDE） | 用於編譯與除錯範例 |
| Aspose.OCR NuGet 套件 | 提供 `OcrEngine` 類別與語言支援 |
| 包含文字的範例 PNG（例如 `sample_cyrillic.png`） | 示範 **辨識 PNG 影像文字** 與 **從影像讀取文字** |

在命令列安裝套件：

```bash
dotnet add package Aspose.OCR
```

---

## 步驟 1 – 建立並設定 OCR 引擎

第一步是實例化 OCR 引擎。此物件負責所有辨識所需的設定，例如語言選擇與影像處理。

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

**小技巧：** 若要在迴圈中處理大量影像，請保留同一個 `OcrEngine` 實例，僅在呼叫間變更 `Image` 屬性。這樣可避免重複載入語言資料的開銷。

---

## 步驟 2 – 選擇語言模組

Aspose.OCR 支援超過 60 種語言。為取得精確結果，必須告訴引擎預期的語言。新版 API 使用 `Language` 屬性，而非獨立的 `LoadModule` 方法。

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

如果影像包含多種語言，請指定涵蓋大多數字元的語言；Aspose.OCR 可自動處理混合文字。

---

## 步驟 3 – 載入來源影像

OCR 引擎使用 Aspose.OCR 提供的 `Image` 類別。您可以載入 JPEG、BMP、PNG、TIFF 等多種格式。此處示範載入位於專案 `Resources` 資料夾中的 PNG 檔案。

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

**常見錯誤：** 忘記使用正確的相對路徑會導致 `FileNotFoundException`。如範例使用 `Path.Combine` 可避免此問題。

---

## 步驟 4 – 執行辨識程序

呼叫 `Recognize()` 即可啟動 OCR 流程。辨識成功時會回傳 `true`。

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

如果 `success` 為 `false`，可從 `OcrResult` 物件取得診斷資訊。

---

## 步驟 5 – 輸出辨識字串

辨識成功後，結果的 `Text` 屬性即為擷取出的字元，滿足 **將影像轉換為文字** 的需求。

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

### 預期的主控台輸出

```
Recognized text:
Привет мир!
```

實際輸出取決於 `sample_cyrillic.png` 的內容。若影像為英文文字，結果將是相對應的英文字串。

---

## 可選：批次處理影像

若需在資料夾中 **從影像中擷取文字**，可將邏輯包在迴圈內。每個檔案皆使用相同的 `OcrEngine` 實例。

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

此模式可降低記憶體使用，並示範如何有效率地 **從影像讀取文字** 批次。

---

## 提升準確度的技巧

| 技巧 | 說明 |
|------|------|
| **預先處理影像** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` 在辨識前提升對比度。 |
| **調整 OCR 設定** | 在處理傾斜掃描時，設定 `ocrEngine.Config.Deskew` 或 `ocrEngine.Config.NoiseRemoval`。 |
| **使用高解析度來源** | 解析度 ≥ 300 dpi 的影像可產生更可靠的結果。 |
| **驗證輸出** | 使用正規表達式或拼寫檢查函式庫對 `result.Text` 進行後處理，以捕捉 OCR 產生的雜訊。 |

---

## 常見問題

**Q: 我可以辨識 JPEG 或 BMP 檔案的文字嗎？**  
A: 可以。`Image.Load` 方法會自動偵測格式，因此相同程式碼同時適用於 JPEG、BMP、TIFF 與 GIF。

**Q: 如果我的影像同時包含西里爾文與英文字符怎麼辦？**  
A: 將語言設定為同時涵蓋兩者的腳本，例如 `Language.Cyrillic`。Aspose.OCR 可在不額外呼叫的情況下處理混合文字。

**Q: 有沒有辦法取得每個單字的信心分數？**  
A: 從 Aspose.OCR 23.3 起，`OcrResult` 物件提供 `Words` 集合，每個 `Word` 都有 `Confidence` 屬性。若需要細部評分，可改寫輸出，遍歷該集合取得分數。

---

## 結論

您現在已擁有一個完整、可投入生產的範例，使用 Aspose.OCR 在 C# 中 **執行影像 OCR**。本指南說明了如何建立引擎、選擇適當語言、載入 PNG 圖片，並印出擷取的字串——涵蓋了 **從影像中擷取文字**、**將影像轉換為文字**、以及 **辨識 PNG 影像文字** 所需的每一步。

接下來您可以：

* 探索其他語言模組（`Language.Spanish`、`Language.Arabic` 等）  
* 將 OCR 結果儲存至資料庫或搜尋索引  
* 

## 接下來該學什麼？

以下教學與本指南的技術緊密相關，能幫助您深入掌握更多 API 功能，並在專案中探索其他實作方式。每篇資源皆提供完整可執行的程式碼範例與逐步說明。

- [如何在 C# 中執行 OCR – 使用 Aspose OCR 從影像擷取文字](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [如何在 C# 中執行 OCR – 使用 Aspose OCR 將影像轉換為文字](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [在 .NET 中使用 Aspose.OCR 執行影像 OCR – 將影像轉換為文字](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}