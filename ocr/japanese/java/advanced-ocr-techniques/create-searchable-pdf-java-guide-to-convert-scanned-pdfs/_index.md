---
category: general
date: 2026-12-07
description: JavaでAspose OCRを使用してスキャンしたPDFから検索可能なPDFを作成します。スキャンしたPDFの変換、PDF画像の圧縮、そしてPDF
  OCRの効率的な認識方法を学びましょう。
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: JavaでAspose OCRを使用してスキャンしたPDFから検索可能なPDFを作成します。このステップバイステップガイドでは、スキャンしたPDFの変換、画像の圧縮、そしてquantified
  performance dataを伴うOCRの認識方法を示します。
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Javaで検索可能なPDFを作成 – スキャンしたPDFを変換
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
title: 検索可能なPDFを作成 – スキャンしたPDFを変換するJavaガイド
url: /ja/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 検索可能なPDFを作成 – スキャンしたPDFを変換するJavaガイド

スキャンした文書の山から **検索可能なPDF** を作成したことがありますか？これはよくある頭痛の種です—PDFは見た目は問題ないのに、*Ctrl + F* で検索できません。良いニュースは？数行のJavaコードと Aspose OCR を使えば、画像だけのPDFを完全に検索可能なファイルに変換し、**スキャンしたPDF** をテキストに変換し、さらに **PDF画像を圧縮** して結果を小さくできます。

このチュートリアルでは、完全に実行可能なサンプルを順に解説し、各設定がなぜ重要かを説明し、マルチページスキャンや低解像度画像といったエッジケースに対応する方法を示します。最後まで読めば、**recognize pdf ocr** を確実に実行し、きれいな検索可能文書を生成する、堅牢な本番レベルのコードスニペットが手に入ります。

---

## クイック回答
- **Aspose の OCR の主要クラスは何ですか？** `OcrEngine` がすべての認識処理を行います。  
- **出力に元のスキャン画像を残すことはできますか？** はい—`setEmbedOriginalImages(true)` を設定します。  
- **品質とサイズのバランスが最適な DPI はどれですか？** ほとんどの法務アーカイブでは 300 dpi が推奨されます。  
- **最終的な PDF サイズを減らすには？** ロスレス PNG 圧縮のために `setCompressImages(true)` を有効にします。  
- **本番環境で使用するにはライセンスが必要ですか？** 商用ライセンスが必要です；評価用の無料トライアルは評価目的で使用できます。

---

## 検索可能なPDFを作成するとは？
**検索可能なPDF** のプロセスは、画像だけのPDFに見えないテキスト層を追加し、内容を検索・選択できるようにすることです。各ページに OCR を実行し、Unicode テキストを抽出し、そのテキストを元のビットマップの下に埋め込むことで実現します。

---

## なぜ Aspose OCR for Java を使うのか？
Aspose OCR は **50 以上の言語** をサポートし、標準的な 3.2 GHz サーバー上で **1 分あたり最大 500 ページ** を処理でき、組み込みの PDF 画像圧縮機能も提供します。これらの定量的な能力により、速度と精度が重要な大規模文書デジタル化プロジェクトに信頼できる選択肢となります。

---

## 必要なもの

- **Java 17**（または最近の JDK；API は JDK 非依存）  
- **Aspose.OCR for Java** ライブラリ – Maven Central から取得 (`com.aspose:aspose-ocr`)  
- 検索可能にしたいスキャン済み PDF（画像のみ）  
- お好みの IDE またはテキストエディタ（IntelliJ、VS Code、Eclipse など）  

重いフレームワークや外部サービスは不要—純粋な Java と単一のサードパーティ JAR だけです。

---

![検索可能なPDFの例](placeholder-image.png "スキャン文書から作成された検索可能なPDFのイラスト")

[検索可能なPDFの例](placeholder-image.png "スキャン文書から作成された検索可能なPDFのイラスト")

*画像代替テキスト:* **検索可能なPDF** のイラスト。スキャンされた PDF が検索可能テキストに変換された前後を示しています。

---

## 手順 1 – OCR エンジンを初期化する

`OcrEngine` は Aspose.OCR のコアクラスで、画像や PDF 上で光学文字認識を実行します。  
最初にすべきことは `OcrEngine` インスタンスを作成することです。これは PDF 内の各ビットマップを解析し、Unicode 文字を出力する「脳」のようなものです。

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **プロのコツ:** 連続して多数の PDF を処理する場合は、毎回新しいインスタンスを作るのではなく同じ `OcrEngine` を再利用してください。数ミリ秒の節約とメモリ使用量の削減につながります。

---

## 手順 2 – PDF 固有の OCR オプションを設定する

Aspose では出力 PDF の構築方法を細かく調整できます。以下の 3 つの設定が **PDF画像を圧縮** しつつ検索可能性を保つ上で最も効果的です。

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **出力 DPI** – 300 dpi がバランスの良いポイントです。低い値は処理速度を上げますが、小さなフォントが抜け落ちる可能性があります。  
- **CompressImages** – 背後でロスレス PNG 圧縮を有効にします。検索可能な PDF は鮮明さを保ちつつ軽量化されます。  
- **EmbedOriginalImages** – このフラグが無いとエンジンは元のラスタ画像を破棄し、見えないテキストだけが残ります。画像を残すことで、スキャンと全く同じ外観を保ち、コンプライアンスチームの要件を満たします。

---

## 手順 3 – スキャン済み PDF を `OcrInput` にロードする

`OcrInput` は Aspose が 1 つまたは複数のソースファイル（PDF、PNG、JPEG）を単一の OCR ジョブとして読み込むためのラッパーです。  
このデモでは単一の **画像 PDF** に焦点を当てますが、`OcrInput` を使えば複数ファイルをまとめて処理できます。

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **なぜ `File` を直接渡さないのか？** `OcrInput` を使用すると、複数の PDF を連結したり、画像ファイル（PNG、JPEG）と混在させたりできる柔軟性が得られます。**convert scanned pdf** が複数のソースに分散している場合に推奨されるパターンです。

---

## 手順 4 – OCR を実行し、バイト配列として検索可能な PDF を取得する

`recognize` メソッドは新しく作成された PDF を含むバイト配列を返します。

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

テキストインデックス作成など他の目的で生テキストが必要な場合は、`ocrEngine.recognize(ocrInput)` が `String` を返すのでそちらを使用できます。ただし **検索可能なPDFを作成** する目的では、バイト配列をディスクに書き出すのが正解です。

---

## 手順 5 – 検索可能な PDF をディスクに保存する

Java の NIO を使えばバイト配列の書き込みはワンライナーです。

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

`searchable_output.pdf` を Adobe Acrobat や最新のビューアで開くと、テキストの選択・コピー・検索が可能になっていることが確認できます—**image pdf to text** 変換が約束した通りです。

---

## オプション: スキャンした PDF をプレーンテキストに変換する

場合によっては新しい PDF が不要で、抽出したプレーンテキストだけが欲しいこともあります。同じエンジンを再利用できます。

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

このスニペットは、検索インデックスへの投入や自然言語解析といった下流処理のために **recognize pdf ocr** を簡単に実行する方法を示しています。

---

## PDF画像をさらに圧縮してファイルサイズを小さくするには？

まず組み込みの画像圧縮フラグを有効にし、次に OCR 前にソース画像をダウンサンプリングします。DPI を 300 から 150 に下げるだけでラスタデータがほぼ半分になり、ほとんどのテキストは可読性を保ちます。OCR 後にもオブジェクトストリーム最適化などの追加 PDF レベル圧縮を適用できます。代表的なサンプルでさまざまな DPI 設定をテストし、サイズと認識精度の最適なバランスを見つけてください。

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

DPI を下げるとファイルサイズは概ね半減しますが、可読性を必ず確認してください—150 dpi 未満ではフォントが読めなくなることがあります。**compress pdf images** と OCR 精度のトレードオフは、ストレージ制約に応じて判断してください。

---

## Recognize PDF OCR 設定の解説

| 設定 | 出力への影響 | 主な利用シーン |
|------|--------------|----------------|
| `setOutputDpi(int)` | OCR 出力のラスタ解像度を制御 | 高品質アーカイブ (300 dpi) と軽量ウェブ PDF (150 dpi) の使い分け |
| `setCompressImages` | PNG 圧縮を有効化 | メール送信やクラウド保存のために PDF を小さくしたい場合 |
| `setEmbedOriginalImages` | 元のスキャン画像を保持 | 法的・コンプライアンス文書で元の外観を保持する必要がある場合 |
| `setLanguage` (任意) | 言語モデルを強制指定 (例: "eng") | デフォルトの自動検出が失敗しやすい多言語コーパス |

これらのノブを理解すれば、**recognize pdf ocr** をより賢く使いこなし、「ぼやけたテキスト」罠を回避できます。

---

## Image PDF to text – よくある落とし穴と回避策

1. **低解像度スキャン** – 150 dpi 未満では OCR 精度が急激に低下します。ソースをアップサンプリングするか、スキャナで高 DPI を取得してください。  
2. **回転したページ** – 横向きにスキャンされた場合は自動回転を有効にします：`pdfOcrOptions.setAutoRotate(true);`。  
3. **暗号化された PDF** – パスワード保護されたファイルはエンジンが読めません。Aspose.PDF の `PdfDocument` で復号してください。  
4. **ラスタとテキストが混在** – すでに隠しテキスト層を持つ PDF に再度 OCR をかけるとテキストが重複します。`PdfOcrOptions.setSkipExistingText(true);` を使用して元の層を保持してください。

これらに対処すれば、実務で遭遇するさまざまな文書コレクションでも **create searchable pdf** パイプラインを堅牢に保てます。

---

## よくある質問

**Q: ヘッドレス Linux サーバーで実行できますか？**  
A: はい。Aspose.OCR for Java は UI 依存がなく、ヘッドレスモードで完全に動作します。

**Q: 英語以外の言語はサポートされていますか？**  
A: 50 以上の言語をサポートしており、フランス語、ドイツ語、中国語、アラビア語なども含まれます。`ocrEngine.setLanguage("eng")` または該当する ISO コードで設定してください。

**Q: 1 回で処理できる PDF の最大サイズは？**  
A: 最大 2 GB の PDF を処理可能です。より大きいファイルは事前に分割してください。

**Q: 圧縮後も元画像の品質は保たれますか？**  
A: `setCompressImages(true)` はロスレス PNG 圧縮を適用するため、視覚的品質はそのままでファイルサイズが 30‑40 % 程度削減されます。

**Q: 開発テストにライセンスは必要ですか？**  
A: テスト目的なら無料評価ライセンスで十分です。商用デプロイには商用ライセンスが必要です。

---

---

**最終更新日:** 2026-12-07  
**テスト環境:** Aspose.OCR for Java 24.11  
**作者:** Aspose

## 関連チュートリアル

- [Aspose.OCR Java API を使用した PDF テキストの抽出と認識](/ocr/java/ocr-operations/)
- [Java での PDF 画像圧縮とフルバッチ OCR → PDF ガイド](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [大画像からテキストを認識する OCR エンジンの作成（Java）](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}