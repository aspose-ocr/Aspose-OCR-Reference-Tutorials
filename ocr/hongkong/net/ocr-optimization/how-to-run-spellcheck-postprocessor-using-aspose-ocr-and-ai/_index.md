---
category: general
date: 2026-12-03
description: 使用 Aspose OCR 執行拼字檢查後處理器 – 包含 Aspose AI 設定、模型下載與結果處理的逐步指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: zh-hant
lastmod: 2026-12-03
og_description: 即時執行拼寫檢查後處理器。了解如何設定 Aspose AI、附加拼寫檢查處理器，並在 C# 中取得已校正的 OCR 文字。
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: 使用 Aspose OCR 執行拼寫檢查後置處理 – 完整 C# 指南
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
title: 如何使用 Aspose OCR 與 AI 執行拼寫檢查後處理器
url: /zh-hant/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose OCR 和 AI 執行拼寫檢查後處理器

如果您需要在 OCR 輸出上 **執行拼寫檢查後處理器**，本指南將向您展示一個完整、可直接執行的解決方案。無論您是要清理掃描的發票、處理表單，或是改善從相片中提取的文字，以下步驟都能讓您將 Aspose 的 AI 驅動拼寫檢查處理器附加到任何 `OcrResult` 物件上。

您將會看到如何設定 AI 模型、啟用自動下載，並在不離開 C# 環境的情況下取得校正後的文字。本教學亦涵蓋可選的日誌記錄、資源清理以及常見的陷阱。

## 前置條件

* .NET 6.0 或更新版本（此程式碼亦可於 .NET Framework 4.7+ 執行）
* 有效的 Aspose OCR 授權（或臨時評估授權）
* NuGet 套件 `Aspose.OCR` 與 `Aspose.OCR.AI`
* 基本了解 C# async/await（此同步範例不需要，但對較大工作負載很有幫助）

> **專業提示：** 請將模型資料夾放在快速 SSD 儲存裝置上；AI 模型檔案可能高達數百 MB。

## 本教學涵蓋內容

* 設定可選的日誌記錄器以輸出診斷資訊  
* 設定 `AsposeAIModelConfig` 以自動下載最新的拼寫檢查模型  
* 初始化 `AsposeAI` 並附加 `SpellCheckAIProcessor`  
* 在已有的 `OcrResult` 上執行 **run spellcheck postprocessor** 步驟  
* 取得並顯示校正後的文字  
* 正確釋放 AI 引擎以釋放原生資源  

您將完成一個可執行的主控台應用程式，將校正後的 OCR 文字輸出至主控台。

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="說明如何使用 Aspose OCR 在 OCR 結果上執行拼寫檢查後處理器的圖示"}

## 步驟 1：安裝必要的 NuGet 套件

在終端機中開啟您的專案資料夾，並執行以下指令：

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

這些套件會加入核心 OCR 引擎、AI 擴充功能，以及 **拼寫檢查處理器** 所需的日誌抽象層。

## 步驟 2：建立可選的日誌記錄器

在調整模型路徑或排除網路下載問題時，日誌記錄非常有幫助。如果您偏好靜默執行，請將日誌記錄器設為 `null`。

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

此日誌記錄器實作 `ILogger`；Aspose AI 只會在有日誌記錄器時寫入資訊訊息，例如「Downloading model …」。

## 步驟 3：設定 AI 模型

拼寫檢查模型位於您指定的資料夾中。將 `AllowAutoDownload` 設為 `true`，即告訴 SDK 若模型缺失時自動下載。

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

> **為什麼重要：** 若未提供有效的 `DirectoryModelPath`，AI 引擎將無法找到模型檔案，`RunPostprocessor` 會拋出例外。自動下載可免除手動複製大型模型檔案的麻煩。

## 步驟 4：初始化 AsposeAI 並附加拼寫檢查處理器

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` 會將處理器連結至引擎，並確保模型設定僅套用於此處理器。您可以透過再次呼叫 `SetPostProcessor` 並傳入不同的實例，附加多個後處理器（例如語言偵測）。

## 步驟 5：從核心 OCR 引擎取得 `OcrResult`

**run spellcheck postprocessor** 步驟需要由 `OcrEngine` 產生的 `OcrResult`。以下是一個最小範例，讀取影像檔並執行 OCR。

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **邊緣情況：** 若影像模糊或包含非拉丁字元，OCR 引擎可能回傳低信心的文字。拼寫檢查處理器在高信心的拉丁文字上表現最佳；否則，請在 OCR 前先對影像進行前處理（去斜、二值化）。

## 步驟 6：執行拼寫檢查後處理器

現在您可以呼叫本教學核心的操作 – **run spellcheck postprocessor**。

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

此方法會修改 `spellChecker` 的內部狀態。無需回傳值，因為處理器會將輸出儲存在內部。

## 步驟 7：取得並顯示校正後的文字

後處理器完成後，您可以從處理器的結果集合中讀取校正後的文字。

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**預期輸出**（以下為包含 “Ths is a test” 的簡單影像示例）：

```
CORRECTED RESULT
This is a test
```

AI 模型會自動修正常見的拼寫錯誤、標點符號錯誤以及斷詞問題。

## 步驟 8：清理資源

`AsposeAI` 為模型分配原生記憶體。釋放它可即時釋放這些資源，對長時間執行的服務至關重要。

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

若忘記呼叫 `Dispose`，您可能會在工作管理員中看到記憶體使用量持續上升。

## 完整可執行範例

將以下程式碼複製到新的主控台專案（`dotnet new console`）中並執行。視需要調整 `imagePath` 與 `DirectoryModelPath`。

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

### 驗證項目

1. 第一行主控台輸出應為 `CORRECTED RESULT`。  
2. 第二行必須包含拼寫檢查後的文字。  
3. 若模型資料夾為空，主控台會顯示下載進度（感謝日誌記錄器）。  

若您遇到類似 `ModelNotFoundException` 的例外，請再次確認 `DirectoryModelPath` 指向可寫入的位置，且您的網路連線允許 SDK 存取 Aspose 的 CDN。

## 常見問題與疑難排解

| Question | Answer |
|----------|--------|
| **我需要網際網路連線嗎？** | 僅在第一次執行且模型自動下載時需要網路連線。之後的執行會使用快取的檔案。 |
| **我可以在多頁上執行此處理器嗎？** | 可以。執行 `RunPostprocessor` 後，可透過 `spellChecker.GetResult()[i]` 取得每一頁校正後的文字。 |
| **拼寫檢查處理器是執行緒安全的嗎？** | `AsposeAI` 實例並非執行緒安全。請為每個執行緒建立獨立的實例，或使用鎖定保護呼叫。 |
| **如果我要停用自動下載該怎麼辦？** | 將 `AllowAutoDownload = false`，並手動將模型檔案放置於 `DirectoryModelPath`。 |
| **如何變更拼寫檢查模型的語言？** | 使用不同的模型套件（例如英文使用 `en‑spell‑check.bin`，法文使用 `fr‑spell‑check.bin`）。 |

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通其他 API 功能，並在自己的專案中探索替代實作方式。

- [使用 Aspose OCR AI 建立拼寫檢查處理器 – 完整指南](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [如何使用 Aspose 執行 OCR – 完整的加入後處理器指南](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [如何使用 Aspose AI 執行 OCR – 步驟說明指南](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}