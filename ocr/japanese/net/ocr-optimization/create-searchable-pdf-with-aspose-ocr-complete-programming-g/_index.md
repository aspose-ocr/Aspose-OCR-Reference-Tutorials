---
category: general
date: 2026-05-21
description: Aspose OCR を使用して検索可能な PDF を作成し、OCR の精度を向上させながら、C# で OCR 用に画像を読み込む方法を学びましょう。ステップバイステップのチュートリアル。
draft: false
keywords:
- create searchable PDF
- improve OCR accuracy
- load image for OCR
- Aspose OCR C#
- PDF output with OCR
language: ja
og_description: Aspose OCRで検索可能なPDFを作成します。OCRの精度向上方法と画像の読み込み方法を、単一の実行可能なサンプルで学びましょう。
og_title: Aspose OCRで検索可能なPDFを作成する – 完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-05-21'
  description: Create searchable PDF using Aspose OCR while you improve OCR accuracy
    and learn how to load image for OCR in C#. Step‑by‑step tutorial.
  headline: Create Searchable PDF with Aspose OCR – Complete Programming Guide
  type: TechArticle
tags:
- OCR
- Aspose
- PDF
- C#
title: Aspose OCRで検索可能なPDFを作成する – 完全プログラミングガイド
url: /ja/net/ocr-optimization/create-searchable-pdf-with-aspose-ocr-complete-programming-g/
---

# Aspose OCR を使用した検索可能 PDF の作成 – 完全プログラミングガイド

スキャンした画像から **検索可能な PDF** を作成したいと思ったことはありますか？しかし、どこから始めればよいか分からないことも多いでしょう。最初に OCR プロジェクトに取り組む多くの開発者が同じ壁にぶつかります。良いニュースは、Aspose OCR が画像の読み込み、結果向上のための画像調整、そして最終的に検索可能な PDF の保存という全パイプラインを非常にシンプルにしてくれることです。

このガイドでは、**検索可能 PDF を作成** する方法だけでなく、**OCR 精度を向上** させる方法と **OCR 用に画像を正しくロード** する適切な手順を示す、フルエンドツーエンドのサンプルを順を追って解説します。最後まで実行すれば、元画像が埋め込まれた検索可能 PDF を出力する C# コンソール アプリが完成します。

## 学べること

- Aspose OCR のセットアップ（オプションの GPU 加速を含む）  
- エンジンをフランス語（または任意の言語）に設定して **OCR 精度を向上** させる  
- `ImageStream` を使用して **OCR 用に画像を正しくロード** する  
- 認識前に画像をクリーンアップするフィルターパイプラインの構築  
- 元画像を埋め込んだ検索可能 PDF として結果を保存する  

Aspose OCR 以外の外部依存関係は不要で、コードは .NET 6+（または .NET Framework 4.6+）で動作します。それでは始めましょう。

---



## Step 1: Create Searchable PDF – Enable GPU & Set Resources Path  

対応 GPU がある場合、GPU を有効にすると認識速度が劇的に向上します。これをスキップしても、残りのコードは問題なく動作します。

```csharp
using Aspose.OCR;
using Aspose.OCR.Gpu;          // optional GPU support
using Aspose.OCR.Pdf;          // PDF output
using Aspose.OCR.Filters;     // pre‑processing filters

// Enable GPU acceleration (optional)
OcrEngine.EnableGpu(true);

// Tell Aspose where to find language data files (offline mode)
OcrEngine.SetResourcesPath(@"YOUR_DIRECTORY/Resources");
```

**Why this matters:** GPU 加速は大量バッチでのレイテンシを削減し、リソース パスを設定することでエンジンがインターネット接続なしでも動作できるようになります。CI パイプラインやエアギャップ環境に最適です。

> **Pro tip:** ヘッドレス サーバーで実行する場合、CUDA ドライバーが Aspose OCR に同梱されているバージョンと一致していることを確認してください。バージョンが合わないとサイレント失敗が発生することがあります。

## Step 2: Improve OCR Accuracy – Choose the Right Language  

正しい言語モデルを選択するだけで精度が大幅に向上します。ここではフランス語を選んでいますが、`OcrLanguage.French` を任意のサポート言語に置き換えることができます。

```csharp
var ocrEngine = new OcrEngine
{
    Language = OcrLanguage.French   // improves OCR accuracy for French documents
};
```

**Why this matters:** 言語固有の辞書はエンジンが曖昧な文字（例: “œ” と “oe”）を正しく判別するのに役立ちます。このステップを省略するとエンジンはデフォルトで英語になるため、英語以外のテキストでは **OCR 精度を向上** させる効果が大きく低下します。

## Step 3: Load Image for OCR – Using ImageStream  

ここで **OCR 用に画像をロード** します。`ImageStream.FromFile` ヘルパーは生のビットマップ処理を抽象化し、JPG、PNG、TIFF などの一般的なフォーマットに対応します。

```csharp
ocrEngine.Image = ImageStream.FromFile(@"YOUR_DIRECTORY/input.jpg");
```

**Why this matters:** この方法で画像をロードすると、Aspose が効率的に処理できる形式で画像が渡されます。生の `Bitmap` を直接渡すと、大容量ファイルでメモリ管理の問題が発生する可能性があります。

## Step 4: Build an Image‑Filter Pipeline to Boost Accuracy  

クリーンな画像は成功の半分です。以下のパイプラインは画像の傾きを補正し、背景ノイズを除去します——これらは **OCR 精度を向上** させる典型的な要因です。

```csharp
var filterPipeline = new ImageFilterPipeline();
filterPipeline.Add(new DeskewFilter());   // corrects rotation
filterPipeline.Add(new DenoiseFilter()); // reduces grainy artifacts

// Apply the pipeline and replace the original image
ocrEngine.Image = filterPipeline.Apply(ocrEngine.Image);
```

**Why this matters:** デスキューによりテキスト行が水平になり、デノイズにより誤認識の原因となる不要なブロブが減ります。スキャン品質が特に低い場合は `ContrastFilter` などの追加フィルタを検討してください。

## Step 5: Perform OCR Recognition  

画像の前処理が完了したら、いよいよエンジンに認識させます。

```csharp
ocrEngine.Recognize();
```

この一行で Aspose OCR のディープラーニングモデルが起動し、`ocrEngine.Text` にプレーンテキストが格納され、PDF 出力の準備も整います。

> **What if the text looks garbled?** Step 2 の言語設定を再確認し、パイプラインに `BinarizeFilter` を追加することを検討してください。

## Step 6: Save the Result as a Searchable PDF  

最後に **検索可能 PDF** を保存します。抽出されたテキストは元画像の背後に埋め込まれ、法的文書やアーカイブに最適です。

```csharp
ocrEngine.Save(@"YOUR_DIRECTORY/output.pdf",
    new PdfSaveOptions { EmbedOriginalImage = true });
```

**Why this matters:** `EmbedOriginalImage = true` にするとスキャンのビジュアル fidelity を保ちつつ、テキスト検索が可能になります。`false` に設定すると PDF は抽出テキストのみとなり、軽量アーカイブに向いています。

### Optional: Print Recognized Text & JSON  

生の出力を確認したい場合は、以下の行でプレーンテキストと構造化された JSON ペイロードをダンプできます。

```csharp
Console.WriteLine(ocrEngine.Text);               // plain text
Console.WriteLine(ocrEngine.GetResultAsJson());  // JSON with layout info
```

**Expected output:** プログラム実行後、コンソールにフランス語の文が表示され、その後にバウンディング ボックス、信頼度スコア、言語メタデータを含む JSON オブジェクトが出力されます。

---

## Full Working Example (Copy‑Paste Ready)

```csharp
using Aspose.OCR;
using Aspose.OCR.Gpu;          // optional GPU support
using Aspose.OCR.Pdf;          // PDF output
using Aspose.OCR.Filters;     // pre‑processing filters

// 1️⃣ Enable GPU (optional) and set resources path
OcrEngine.EnableGpu(true);
OcrEngine.SetResourcesPath(@"YOUR_DIRECTORY/Resources");

// 2️⃣ Create and configure the OCR engine (improve OCR accuracy)
var ocrEngine = new OcrEngine { Language = OcrLanguage.French };

// 3️⃣ Load the source image (load image for OCR)
ocrEngine.Image = ImageStream.FromFile(@"YOUR_DIRECTORY/input.jpg");

// 4️⃣ Build filter pipeline (deskew + denoise)
var filterPipeline = new ImageFilterPipeline();
filterPipeline.Add(new DeskewFilter());
filterPipeline.Add(new DenoiseFilter());
ocrEngine.Image = filterPipeline.Apply(ocrEngine.Image);

// 5️⃣ Recognize text
ocrEngine.Recognize();

// 6️⃣ Save as searchable PDF (create searchable PDF)
ocrEngine.Save(@"YOUR_DIRECTORY/output.pdf",
    new PdfSaveOptions { EmbedOriginalImage = true });

// Optional: output text and JSON
Console.WriteLine(ocrEngine.Text);
Console.WriteLine(ocrEngine.GetResultAsJson());
```

プログラムを実行し、`YOUR_DIRECTORY` を `input.jpg` と Aspose OCR リソースが入っているフォルダーに設定すれば、同じディレクトリに `output.pdf` が生成されます。

---

## Conclusion

これで Aspose OCR を使って **検索可能 PDF** を作成しつつ、**OCR 精度を向上** させ、正しく **OCR 用に画像をロード** するための実践的なレシピが手に入りました。パイプラインは GPU（オプション）→言語選択→画像ロード→フィルターチェーン→認識→PDF 保存という重要ステップを網羅しているので、他言語や大規模バッチ、別の出力形式にも容易に拡張できます。

次は `PdfSaveOptions` を `DocxSaveOptions` に置き換えて検索可能な Word 文書を生成したり、`ContrastFilter` などの追加フィルタを試したり、ASP.NET Core API に組み込んでオンデマンドで PDF を生成したりしてみてください。可能性は無限大です。この土台があれば、どんな OCR 関連の課題にも自信を持って取り組めます。

質問や問題があればコメントを残してください。Happy coding!

## Related Tutorials

- [How to OCR PDF in .NET with Aspose.OCR](/ocr/ja/net/text-recognition/recognize-pdf/)
- [How to extract table from image using Aspose.OCR for .NET](/ocr/ja/net/text-recognition/recognize-table/)
- [How to OCR Image Text with Language Using Aspose.OCR](/ocr/ja/java/ocr-operations/perform-ocr-language-selection/)
