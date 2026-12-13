---
category: general
date: 2026-12-13
description: 了解如何在 Java 中使用 Aspose OCR 的平行引擎從 PNG 檔案提取文字。快速、可靠的 OCR，適用於批次影像處理。
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: 了解如何在 Java 中使用 Aspose OCR 的平行處理從 PNG 檔案提取文字。此逐步 Aspose OCR Java 範例展示了快速的影像轉文字。
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: 如何在 Java 中使用平行 OCR 從 PNG 提取文字
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to extract text from PNG files in Java using Aspose OCR’s
    parallel engine. Fast, reliable OCR for batch image processing.
  headline: How to extract text from PNG in Java using parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The OCR engine auto‑detects JPEG, BMP, TIFF, and many more formats
      without code changes.
    question: Can I use this code with other image formats?
  - answer: Start with the number of physical CPU cores (e.g., 4). Increase only after
      monitoring CPU and memory usage.
    question: How many threads should I allocate for optimal performance?
  - answer: A full Aspose OCR license removes evaluation watermarks and unlocks all
      features; a temporary license is sufficient for testing.
    question: Do I need a paid license for production use?
  - answer: Verify that the image has sufficient contrast and that the text is not
      too small. Pre‑processing with image sharpening can improve results.
    question: What if some PNGs return empty text?
  - answer: Yes. The `ParallelOptions` configuration ensures thread‑safe operation
      across multiple OCR calls.
    question: Is the library thread‑safe?
  type: FAQPage
tags:
- extract text from png
- aspose ocr
- java ocr
- parallel processing
- image to text
title: 如何在 Java 中使用平行 OCR 從 PNG 提取文字
url: /zh-hant/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用平行 OCR 從 PNG 提取文字

如果您需要快速且可靠地**從 PNG 提取文字**，您來對地方了。無論是數位化發票、將螢幕截圖轉換為可搜尋的記錄，或是建立大規模檔案庫，將影像轉換為文字都是關鍵步驟。在本教學中，您將獲得完整、可直接執行的 Java 範例，使用 Aspose OCR 內建的平行引擎**大規模從 PNG 提取文字**。

## 快速回答
- **本教學使用哪個函式庫？** Aspose OCR for Java.  
- **它能一次處理多個檔案嗎？** Yes – the parallel engine spreads work across CPU cores.  
- **示範使用哪種影像格式？** PNG, but the same code works for JPEG, BMP, TIFF, etc.  
- **需要授權嗎？** A temporary license removes evaluation watermarks; a full license is required for production.  
- **需要哪個 Java 版本？** Java 8 or newer.

## 您將學習
- 在 Java 專案中設定 Aspose OCR  
- 啟用平行處理以加速批次工作  
- 載入 PNG 檔案集合並**有效率地從 png 提取文字**  
- 處理常見陷阱（大型檔案、空結果、執行緒限制）  
- 在文章結尾查看完整、可執行的原始碼  

完成本指南後，您將擁有一個可直接複製貼上的解決方案，能夠套用於任何基於影像的文字提取工作流程。

## 前置條件

| 需求 | 為何重要 |
|------|----------|
| Java 8 或更新版本 | Aspose OCR 的 Java API 目標為 Java 8 以上 |
| Maven 或 Gradle（用於相依管理） | 簡化 Aspose OCR 函式庫的加入 |
| 您想處理的幾張 PNG 圖片 | 本教學以 `doc1.png`‑`doc4.png` 為範例 |
| 基本的 Java 語法知識 | 程式碼相當簡單，但您需要編譯並執行它 |

如果您缺少上述任一項，請從 Oracle 或 AdoptOpenJDK 下載最新的 JDK，並建立一個簡單的 Maven 專案——不需要任何花俏的設定。

![辨識影像文字示意圖](image.png){alt="辨識影像文字示意圖"}
[辨識影像文字示意圖](image.png)

## Aspose OCR 函式庫說明
Aspose OCR 是一個 Java 函式庫，可使用光學字符辨識技術將影像（包括 PNG）轉換為可搜尋、可編輯的文字。它支援**超過 50 種影像格式**，且能在不將整個檔案載入記憶體的情況下處理數百頁的文件。

## 步驟 1 – 將 Aspose OCR 加入您的專案

首先，告訴 Maven（或 Gradle）下載 Aspose OCR 函式庫。在 `pom.xml` 檔案中，加入以下內容：

`OcrEngine` 類別負責對影像執行 OCR 操作。

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

如果您偏好使用 Gradle，等價的設定如下：

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **專業提示：** 請檢查 [Aspose OCR Maven repository](https://repo.aspose.com/repo) 以取得最新版本。保持函式庫為最新可獲得最新的 OCR 準確度提升與錯誤修正。

## 步驟 2 – 啟用平行處理（祕密武器）

Aspose OCR 能將工作負載分散至多個 CPU 核心。這就是即使面對數十個檔案，我們仍能保持**從 png 提取文字**操作快速的原因。

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

為何要設定上限？過度分配執行緒可能會搶奪其他程序的資源，特別是在共享伺服器上。四核心對大多數桌面電腦而言是安全的預設值；如果您知道硬體能支援更多，可自行提升。

## 平行處理如何提升 OCR 效能？

平行處理會將影像清單切分成多個區塊，於不同執行緒上同時執行，使每個核心能獨立工作。這會使總執行時間大致與核心數成比例縮減，因此在單執行緒下需要 40 秒處理的 20 張 PNG，於四核心環境下大約只需 10 秒即可完成。

## 步驟 3 – 準備 PNG 檔案清單

本教學聚焦於**從 png 提取文字**檔案，但相同程式碼亦適用於 JPEG、BMP 等格式。將您的影像放置於資料夾中，並以如下方式引用：

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **注意：** 將 `YOUR_DIRECTORY` 替換為 PNG 檔案所在的絕對或相對路徑。若需處理動態資料夾，可使用 `Files.list(Paths.get("YOUR_DIRECTORY"))` 自動建立陣列。

## 步驟 4 – 對每張影像執行 OCR（引擎負責繁重工作）

即使已啟用平行處理，我們仍會遍歷檔案陣列。Aspose OCR 會在內部根據我們設定的執行緒分配辨識工作。

```java
for (String imagePath : imageFiles) {
    // Load the image into the engine
    ocrEngine.setImage(imagePath);
    
    // Perform recognition
    OcrResult result = ocrEngine.recognize();
    
    // Guard against empty results
    String text = result.getText();
    if (text == null || text.isEmpty()) {
        System.out.println("[" + imagePath + "] => No text found.");
        continue;
    }
    
    // Print a short preview (first 50 characters)
    System.out.println("[" + imagePath + "] => " +
        text.substring(0, Math.min(50, text.length())) + "...");
}
```

### 為何使用迴圈而非平行串流？

Aspose OCR 已根據 `ParallelOptions` 在內部分割影像處理。將呼叫再包裝於外部平行串流會造成雙重分割，甚至可能降低效能。請信任函式庫自行管理執行緒。

## 步驟 5 – 邊緣案例與實用技巧

`License` 類別用於向函式庫註冊您的 Aspose OCR 授權。

| 情況 | 處理方式 |
|------|----------|
| **大型 PNG（> 10 MB）** | 增加 JVM 堆積大小（`-Xmx2g`）或在送入引擎前縮小影像尺寸。 |
| **混合影像格式** | 使用 `ocrEngine.setImage(new File(imagePath))` —— 引擎會自動偵測格式。 |
| **需要完整文字，而非僅預覽** | 將 `result.getText()` 存入 `StringBuilder`，或寫入檔案以供後續分析。 |
| **在無 GUI 的 CI 伺服器上執行** | 不需額外步驟——Aspose OCR 完全無頭。 |
| **授權過期** | 使用 `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` 註冊臨時授權，以避免評估浮水印。 |

## 完整可執行範例

以下是完整的 Java 類別，您可以複製、貼上並執行。它包含了我們討論的所有部分，並加上少許註解以增進可讀性。

```java
import com.aspose.ocr.*;
import com.aspose.ocr.parallel.*;

public class ParallelOcrExample {
    public static void main(String[] args) throws Exception {

        // Step 1: Create and initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Step 2: Enable parallel processing (up to 4 CPU cores)
        ParallelOptions parallelOptions = new ParallelOptions();
        parallelOptions.setMaxDegreeOfParallelism(4); // Adjust as needed
        ocrEngine.setParallelOptions(parallelOptions);

        // Step 3: Define the PNG files to be processed
        String[] imageFiles = {
            "YOUR_DIRECTORY/doc1.png",
            "YOUR_DIRECTORY/doc2.png",
            "YOUR_DIRECTORY/doc3.png",
            "YOUR_DIRECTORY/doc4.png"
        };

        // Step 4: Recognize text from each image (engine handles parallelism internally)
        for (String imagePath : imageFiles) {
            // Load the image
            ocrEngine.setImage(imagePath);

            // Perform OCR
            OcrResult result = ocrEngine.recognize();

            // Extract the recognized text
            String text = result.getText();

            // Guard against empty results
            if (text == null || text.isEmpty()) {
                System.out.println("[" + imagePath + "] => No text found.");
                continue;
            }

            // Step 5: Output a short preview (first 50 characters)
            System.out.println("[" + imagePath + "] => " +
                text.substring(0, Math.min(50, text.length())) + "...");
        }
    }
}
```

### 預期輸出

如果 `doc1.png` 包含文字 “Invoice #12345 – Total $250.00”，您會看到類似以下的輸出：

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

預覽會在 50 個字元處截斷，但完整字串仍存於 `result.getText()`，供您後續的任何處理使用。

## 常見問題

**Q: 我可以將此程式碼用於其他影像格式嗎？**  
A: 是的。OCR 引擎會自動偵測 JPEG、BMP、TIFF 以及許多其他格式，無需更改程式碼。

**Q: 應分配多少執行緒才能達到最佳效能？**  
A: 從實體 CPU 核心數開始（例如 4 核心）。僅在監測 CPU 與記憶體使用情況後才增加。

**Q: 生產環境是否需要付費授權？**  
A: 完整的 Aspose OCR 授權可移除評估浮水印並解鎖全部功能；測試時使用臨時授權即可。

**Q: 若某些 PNG 回傳空文字該怎麼辦？**  
A: 請確認影像對比度足夠且文字不過小。使用影像銳化的前處理可提升結果。

**Q: 此函式庫是執行緒安全的嗎？**  
A: 是的。`ParallelOptions` 設定確保在多次 OCR 呼叫時執行緒安全。

## 結論

您現在已掌握一套穩固、可投入生產環境的**使用 Aspose OCR 在 Java 中從 PNG 提取文字**模式，並且了解如何啟用平行處理以提升速度。主要步驟——引擎設定、平行配置、影像清單準備與結果處理——皆已說明，另附上一些實用技巧，避免常見問題。

接下來可以嘗試將 PNG 清單換成動態目錄掃描，將 OCR 輸出導入如 Elasticsearch 的搜尋索引，或試驗語言特定的 OCR 設定（`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`）。掌握核心工作流程後，您可以盡情發揮。

如果您遇到任何怪異情況或有擴充本教學的想法，歡迎在下方留言。祝開發愉快，享受將頑固的影像轉換為可搜尋文字的過程！

---

**最後更新：** 2026-12-13  
**測試環境：** Aspose OCR 24.11 for Java  
**作者：** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## 相關教學

- [Aspose Ocr Java 範例：快速將影像轉換為文字](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Java 批次 OCR 處理指南：將影像轉換為文字](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Aspose Ocr Java 範例：使用 GPU 從影像提取文字](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}