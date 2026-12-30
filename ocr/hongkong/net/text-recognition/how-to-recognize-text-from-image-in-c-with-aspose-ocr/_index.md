---
category: general
date: 2026-12-29
description: 學習如何在 C# 中使用 Aspose.OCR 從圖像識別文字。指南涵蓋從 jpg 提取文字、將圖像轉換為文字、下載語言資料以及設定 OCR
  語言。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: zh-hant
lastmod: 2026-12-29
og_description: 使用 Aspose.OCR 在 C# 中進行圖片文字辨識。跟隨此一步一步的教學，從 jpg 提取文字、將圖片轉換為文字、下載語言資料並設定
  OCR 語言。
og_image_alt: Console window showing recognized text output from an image
og_title: 在 C# 中從圖像辨識文字 – 完整 Aspose.OCR 指南
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  headline: How to recognize text from image in C# with Aspose.OCR
  type: TechArticle
- description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  name: How to recognize text from image in C# with Aspose.OCR
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 SDK or later
      | Provides the runtime for the console app. | | Visual Studio 2022 (or any C#
      IDE) | Allows you to compile and run the sample. | | Aspose.OCR for .NET NuGet
      package | Supplies the `OcrEngine` class used to **recognize text fro'
  - name: Why each line matters
    text: '* **Create an OCR engine instance** – `OcrEngine` encapsulates all OCR
      functionality; you need one per recognition task. * **Set OCR language** – Selecting
      the proper language improves accuracy. Aspose.OCR supports over 70 languages;
      the example uses Russian. * **Automatic language data download** –'
  - name: Recognizing other languages
    text: 'Replace the language assignment with any other `OcrLanguage` enum value:'
  - name: Auto‑detecting language
    text: Aspose.OCR can auto‑detect the script if you set `OcrLanguage.Auto`. The
      engine will try to **download language data** for each detected language.
  - name: Processing PNG, BMP, or TIFF files
    text: The same code works for PNG, BMP, TIFF, or even PDF pages (when converted
      to images first). Just change the file extension in `FromFile`.
  - name: Downscaling large images
    text: 'For very high‑resolution pictures you may want to downscale to improve
      speed:'
  - name: Error handling
    text: 'Wrap the recognition call in a try‑catch block to handle network failures
      during **download language data**:'
  - name: Next steps
    text: '* Loop over a folder of images to **extract text from jpg** in bulk. *
      Combine OCR output with Azure Cognitive Search to make scanned documents searchable.
      * Experiment with **set OCR language** to `OcrLanguage.Auto` for multilingual
      documents.'
  type: HowTo
tags:
- Aspose.OCR
- C#
- OCR
title: 如何在 C# 中使用 Aspose.OCR 從圖像辨識文字
url: /zh-hant/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.OCR 識別圖像文字

如果您需要在 C# 中**識別圖像文字**，本教學提供一個即用即跑的解決方案。使用 Aspose.OCR，您可以從 jpg 檔案提取文字、將圖像轉換為文字、自動下載語言資料，並僅透過幾行程式碼設定 OCR 語言。

您將以完整的 console 程式結束本指南，該程式會將識別出的字元印到終端機。無需外部工具，亦不需手動語言套件——Aspose.OCR 為您全程處理。

## 您將建立的內容

* 一個載入 JPEG 圖片的 C# console 應用程式。  
* 該應用程式會建立 OCR 引擎、選擇目標語言，並執行識別。  
* 識別後的字串會寫入 console，示範可靠的 **從 jpg 提取文字** 工作流程。

### 前置條件

| 需求 | 原因 |
|-------------|--------|
| .NET 6.0 SDK 或更新版本 | 提供執行 console 應用程式的執行環境。 |
| Visual Studio 2022（或任何 C# IDE） | 讓您能編譯並執行範例。 |
| Aspose.OCR for .NET NuGet 套件 | 提供用於**識別圖像文字**的 `OcrEngine` 類別。 |
| 包含清晰文字的 JPEG 圖片（英文、俄文等） | 用於**從 jpg 提取文字**以及**將圖像轉換為文字**。 |

> **專業提示：** 第一次執行程式時，Aspose.OCR 會自動**下載語言資料**，因此您不必隨應用程式一起發佈語言套件。

## Step 1: 安裝 Aspose.OCR NuGet 套件

在專案資料夾的終端機中執行：

```bash
dotnet add package Aspose.OCR
```

此指令會將最新的 Aspose.OCR 程式庫加入您的專案檔，啟用 `OcrEngine` 類別。

## Step 2: 建立新的 console 專案（如果尚未有）

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

此指令會產生一個最小的 C# 程式，您可以在其中放入 OCR 程式碼。

## Step 3: 撰寫 OCR 程式碼

將產生的 `Program.cs` 替換為以下完整範例。每一行都有註解，讓您了解**為何**需要此步驟。

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // 1️⃣ Create an OCR engine instance.
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Set the language you want to recognize.
        // The required language data will be downloaded automatically on first use.
        ocrEngine.Language = OcrLanguage.Russian;   // use OcrLanguage.English, OcrLanguage.Spanish, etc.

        // 3️⃣ Load the image that contains the text.
        // ImageStream.FromFile works with JPEG, PNG, BMP, and many other formats.
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // 4️⃣ Run the OCR operation.
        // Recognize() returns the plain string that the engine detected.
        string recognizedText = ocrEngine.Recognize();

        // 5️⃣ Output the result to the console.
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

### 為何每一行都很重要

* **建立 OCR 引擎實例** – `OcrEngine` 包含所有 OCR 功能；每個識別任務都需要一個實例。  
* **設定 OCR 語言** – 選擇正確的語言可提升準確度。Aspose.OCR 支援超過 70 種語言；此範例使用俄文。  
* **自動下載語言資料** – 若本機未有語言資料，引擎會連線至 Aspose 雲端儲存庫下載，並快取供未來使用。  
* **載入圖像** – `ImageStream.FromFile` 從磁碟讀取檔案。您可以將路徑換成任何需要**從 jpg 提取文字**的 JPEG。  
* **執行識別** – 這一行完成繁重的工作，將視覺內容轉換為字串，即**將圖像轉換為文字**。  
* **印出結果** – 看到輸出即表示 OCR 成功。

## Step 4: 執行程式

在專案資料夾中執行：

```bash
dotnet run
```

首次執行時，您會看到一個短暫的下載進度條，顯示俄文語言資料的取得情況。下載完成後，console 會印出類似以下內容：

```
Recognized text:
Пример текста на изображении
```

如果輸出呈現亂碼，請確認圖像本身確實包含清晰的字元，且檔案路徑正確。

## Step 5: 常見變化與邊緣案例

### 識別其他語言

將語言指派換成任何其他 `OcrLanguage` 列舉值：

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### 自動偵測語言

若將 `OcrLanguage.Auto` 設為語言，Aspose.OCR 會自動偵測文字腳本，並為每個偵測到的語言**下載語言資料**。

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### 處理 PNG、BMP 或 TIFF 檔案

相同程式碼同樣適用於 PNG、BMP、TIFF，甚至是先轉為影像的 PDF 頁面。只要在 `FromFile` 中更改副檔名即可。

### 縮小大型圖像

對於超高解析度的圖片，您可能想先縮小以提升速度：

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### 錯誤處理

將識別呼叫包在 try‑catch 區塊中，以處理在**下載語言資料**時可能發生的網路失敗：

```csharp
try
{
    string recognizedText = ocrEngine.Recognize();
    Console.WriteLine(recognizedText);
}
catch (Exception ex)
{
    Console.Error.WriteLine($"OCR failed: {ex.Message}");
}
```

## Step 6: 完整程式碼供直接複製

以下是完整、獨立的 `Program.cs`。將它複製到您的 console 專案，替換圖像路徑，即可立即**識別圖像文字**。

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // Create OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Set language (download language data automatically if needed)
        ocrEngine.Language = OcrLanguage.Russian; // change to English, Spanish, etc. as required

        // Load JPEG image (you can also use PNG, BMP, etc.)
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // Perform OCR
        string recognizedText = ocrEngine.Recognize();

        // Display result
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

## 結論

您現在已掌握如何使用 Aspose.OCR 在 C# 中**識別圖像文字**。本教學涵蓋了從安裝 NuGet 套件、**設定 OCR 語言**、自動**下載語言資料**，到**從 jpg 提取文字**與**將圖像轉換為文字**的每一步。憑藉此基礎，您可以擴充至批次處理、整合至 Web API，或與其他 AI 服務結合。

### 後續步驟

* 迴圈處理資料夾內的多張圖片，以批次**從 jpg 提取文字**。  
* 結合 OCR 輸出與 Azure Cognitive Search，讓掃描文件可被搜尋。  
* 嘗試將 **設定 OCR 語言** 為 `OcrLanguage.Auto`，以支援多語言文件。  

祝開發順利，盡情將圖像轉換為可搜尋的文字吧！

## 您接下來該學什麼？

以下教學與本指南的技巧緊密相關，能幫助您進一步掌握 API 功能並探索其他實作方式。每篇資源皆提供完整可執行的程式碼範例與逐步說明，讓您在自己的專案中快速上手。

- [如何下載 OCR 語言並從圖像提取文字](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [在 C# 中使用 Aspose OCR 識別圖像文字 – 完整指南](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [識別阿拉伯文字圖像 – 使用 Aspose OCR 的完整 C# 指南](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}