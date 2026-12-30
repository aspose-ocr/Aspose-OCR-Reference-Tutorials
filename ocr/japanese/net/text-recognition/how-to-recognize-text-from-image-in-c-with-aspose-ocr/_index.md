---
category: general
date: 2026-12-29
description: Aspose.OCR を使用して C# で画像からテキストを認識する方法を学びましょう。このガイドでは、jpg からテキストを抽出する方法、画像をテキストに変換する方法、言語データのダウンロード方法、OCR
  言語の設定方法を取り上げています。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: ja
lastmod: 2026-12-29
og_description: Aspose.OCR を使用して C# で画像からテキストを認識します。このステップバイステップのチュートリアルに従って、jpg からテキストを抽出し、画像をテキストに変換し、言語データをダウンロードして
  OCR 言語を設定してください。
og_image_alt: Console window showing recognized text output from an image
og_title: C#で画像からテキストを認識する – 完全なAspose.OCRガイド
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
title: C# と Aspose.OCR を使用して画像からテキストを認識する方法
url: /ja/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# と Aspose.OCR を使用した画像からテキストを認識する方法

C# で **画像からテキストを認識** する必要がある場合、このチュートリアルではすぐに実行できるソリューションを示します。Aspose.OCR を使用すると、jpg ファイルからテキストを抽出し、画像をテキストに変換し、言語データを自動的にダウンロードし、数行のコードだけで OCR 言語を設定できます。

このガイドの最後には、認識された文字列をターミナルに出力する完全なコンソールプログラムが完成します。外部ツールや手動での言語パックは不要です—Aspose.OCR がすべて処理します。

## 作成するもの

* JPEG 画像を読み込む C# コンソール アプリ  
* アプリは OCR エンジンを作成し、目的の言語を選択して認識を実行  
* 認識された文字列がコンソールに出力され、**extract text from jpg** の信頼できるワークフローを実演

### 前提条件

| 要件 | 理由 |
|-------------|--------|
| .NET 6.0 SDK 以降 | コンソール アプリのランタイムを提供 |
| Visual Studio 2022（または任意の C# IDE） | サンプルのコンパイルと実行が可能 |
| Aspose.OCR for .NET NuGet パッケージ | **recognize text from image** に使用する `OcrEngine` クラスを提供 |
| 明瞭なテキストが含まれる JPEG 画像（英語、ロシア語など） | **extract text from jpg** と **convert image to text** に使用 |

> **プロのコツ：** プログラムを初めて実行すると、Aspose.OCR が **download language data** を自動的に行うため、アプリケーションに言語パックを同梱する必要はありません。

## 手順 1: Aspose.OCR NuGet パッケージをインストール

プロジェクト フォルダーでターミナルを開き、次のコマンドを実行します。

```bash
dotnet add package Aspose.OCR
```

このコマンドは最新の Aspose.OCR ライブラリをプロジェクト ファイルに追加し、`OcrEngine` クラスを利用可能にします。

## 手順 2: コンソール プロジェクトを作成（まだない場合）

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

これにより、OCR コードを配置するための最小限の C# プログラムが作成されます。

## 手順 3: OCR コードを記述

生成された `Program.cs` を以下の完全なサンプルに置き換えます。各行にコメントが付いているので、**なぜ**そのステップが必要かが分かります。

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

### 各行の重要ポイント

* **OCR エンジン インスタンスの作成** – `OcrEngine` はすべての OCR 機能をカプセル化します。認識タスクごとに 1 つ必要です。  
* **OCR 言語の設定** – 適切な言語を選択すると精度が向上します。Aspose.OCR は 70 以上の言語をサポートしており、例ではロシア語を使用しています。  
* **自動言語データダウンロード** – ローカルに言語データがない場合、エンジンは Aspose のクラウドリポジトリに接続し、データをダウンロードして将来の実行にキャッシュします。  
* **画像の読み込み** – `ImageStream.FromFile` がディスクからファイルを読み取ります。パスは **extract text from jpg** したい任意の JPEG に置き換え可能です。  
* **認識** – この 1 行で重い処理が実行され、視覚的コンテンツが文字列、すなわち **convert image to text** に変換されます。  
* **結果の出力** – 出力を確認することで OCR が正常に完了したことが分かります。

## 手順 4: プログラムを実行

プロジェクト フォルダーで次を実行します。

```bash
dotnet run
```

初回実行時には、ロシア語データの取得中に短いダウンロード プログレス バーが表示されます。ダウンロードが完了すると、コンソールに次のような出力が表示されます。

```
Recognized text:
Пример текста на изображении
```

出力が文字化けしている場合は、画像に明瞭な文字が含まれているか、ファイル パスが正しいかを確認してください。

## 手順 5: よくあるバリエーションとエッジケース

### 他言語の認識

言語割り当てを任意の `OcrLanguage` 列挙値に置き換えます。

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### 言語の自動検出

`OcrLanguage.Auto` を設定すると Aspose.OCR がスクリプトを自動検出します。エンジンは検出された各言語に対して **download language data** を試みます。

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### PNG、BMP、TIFF ファイルの処理

同じコードは PNG、BMP、TIFF、さらには PDF ページ（画像に変換した場合）でも機能します。`FromFile` の拡張子を変更するだけです。

### 大きな画像のダウンサンプリング

非常に高解像度の画像は、速度向上のためにダウンサンプリングした方が良い場合があります。

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### エラーハンドリング

**download language data** 中のネットワーク障害を処理するために、認識呼び出しを try‑catch ブロックでラップします。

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

## 手順 6: コピー＆ペースト用フル ソース ファイル

以下は完全な `Program.cs` です。コンソール プロジェクトに貼り付け、画像パスを置き換えれば **recognize text from image** がすぐに実行できます。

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

これで Aspose.OCR を使用した **C# で画像からテキストを認識** する方法が分かりました。チュートリアルでは、NuGet パッケージのインストール、**set OCR language**、自動 **download language data**、**extract text from jpg**、**convert image to text** のすべての手順を網羅しました。この基礎をもとに、バッチ処理への拡張、Web API への統合、他の AI サービスとの組み合わせなどが可能です。

### 次のステップ

* フォルダー内の画像をループ処理し、**extract text from jpg** を一括で実行  
* OCR 出力を Azure Cognitive Search と組み合わせ、スキャンした文書を検索可能にする  
* 多言語文書向けに **set OCR language** を `OcrLanguage.Auto` に設定して実験  

Happy coding, and enjoy turning images into searchable text!

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示した手法を応用した関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれており、API の追加機能を習得したり、代替実装アプローチを自分のプロジェクトに取り入れたりするのに役立ちます。

- [OCR 言語をダウンロードし、画像からテキストを抽出する方法](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [C# で Aspose OCR を使用して画像からテキストを認識する – 完全ガイド](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [画像からアラビア語テキストを認識する – Aspose OCR を使用した完全 C# ガイド](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}