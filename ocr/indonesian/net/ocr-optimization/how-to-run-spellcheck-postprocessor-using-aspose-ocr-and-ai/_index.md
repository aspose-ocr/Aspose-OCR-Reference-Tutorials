---
category: general
date: 2026-12-03
description: Jalankan postprocessor pemeriksaan ejaan dengan Aspose OCR – panduan
  langkah demi langkah yang juga mencakup penyiapan Aspose AI, pengunduhan model,
  dan penanganan hasil.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- run spellcheck postprocessor
- Aspose OCR
- Aspose AI
- spell check processor
- OCR postprocessor
language: id
lastmod: 2026-12-03
og_description: Jalankan postprocessor pemeriksaan ejaan secara instan. Pelajari cara
  mengonfigurasi Aspose AI, melampirkan processor pemeriksaan ejaan, dan mengambil
  teks OCR yang telah dikoreksi dalam C#.
og_image_alt: Diagram showing how to run spellcheck postprocessor on OCR results using
  Aspose OCR
og_title: Jalankan postprocessor pemeriksaan ejaan dengan Aspose OCR – panduan lengkap
  C#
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
title: Cara menjalankan postprocessor pemeriksaan ejaan menggunakan Aspose OCR dan
  AI
url: /id/net/ocr-optimization/how-to-run-spellcheck-postprocessor-using-aspose-ocr-and-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menjalankan postprocessor pemeriksaan ejaan menggunakan Aspose OCR dan AI

Jika Anda perlu **menjalankan postprocessor pemeriksaan ejaan** pada output OCR, panduan ini menunjukkan solusi lengkap yang siap dijalankan. Baik Anda membersihkan faktur yang dipindai, memproses formulir, atau meningkatkan teks yang diekstrak dari foto, langkah‑langkah di bawah ini memungkinkan Anda melampirkan processor pemeriksaan ejaan berbasis AI dari Aspose ke objek `OcrResult` mana pun.

Anda akan melihat cara mengonfigurasi model AI, mengaktifkan unduhan otomatis, dan mengambil teks yang telah diperbaiki tanpa meninggalkan lingkungan C#. Tutorial ini juga mencakup logging opsional, pembersihan sumber daya, dan jebakan umum.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 atau lebih baru (kode ini juga berfungsi dengan .NET Framework 4.7+)
* Lisensi Aspose OCR yang valid (atau lisensi evaluasi sementara)
* Paket NuGet `Aspose.OCR` dan `Aspose.OCR.AI`
* Familiaritas dasar dengan C# async/await (tidak diperlukan untuk contoh sinkron ini, tetapi berguna untuk beban kerja yang lebih besar)

> **Pro tip:** Simpan folder model Anda di penyimpanan SSD yang cepat; file model AI dapat berukuran beberapa ratus megabyte.

## Apa yang dibahas dalam tutorial ini

* Menyiapkan logger opsional untuk output diagnostik  
* Mengonfigurasi `AsposeAIModelConfig` untuk mengunduh otomatis model pemeriksaan ejaan terbaru  
* Menginisialisasi `AsposeAI` dan melampirkan `SpellCheckAIProcessor`  
* Menjalankan langkah **run spellcheck postprocessor** pada `OcrResult` yang sudah ada  
* Mengekstrak dan menampilkan teks yang telah diperbaiki  
* Membuang engine AI dengan benar untuk membebaskan sumber daya native  

Anda akan selesai dengan aplikasi konsol yang dapat dijalankan dan mencetak teks OCR yang telah diperbaiki ke konsol.

![Run spellcheck postprocessor example](https://example.com/diagram.png){alt="Diagram yang menunjukkan cara menjalankan postprocessor pemeriksaan ejaan pada hasil OCR menggunakan Aspose OCR"}

## Langkah 1: Instal paket NuGet yang diperlukan

Buka folder proyek Anda di terminal dan jalankan:

```bash
dotnet add package Aspose.OCR
dotnet add package Aspose.OCR.AI
```

Paket-paket ini membawa mesin OCR inti, ekstensi AI, dan abstraksi logging yang diperlukan untuk **processor pemeriksaan ejaan**.

## Langkah 2: Buat logger opsional

Logging berguna saat Anda menyesuaikan jalur model atau memecahkan masalah unduhan jaringan. Jika Anda lebih suka menjalankan secara diam, set logger ke `null`.

```csharp
using Aspose.OCR.Logging;

// Choose a console logger or disable logging
ILogger logger = new ConsoleLogger();   // prints progress to the console
// ILogger logger = null;               // uncomment to disable logging
```

Logger mengimplementasikan `ILogger`; Aspose AI menulis pesan informatif seperti “Downloading model …” hanya ketika logger tersedia.

## Langkah 3: Konfigurasikan model AI

Model pemeriksaan ejaan berada di folder yang Anda tentukan. Menetapkan `AllowAutoDownload` ke `true` memberi tahu SDK untuk mengambil model secara otomatis jika tidak ada.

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

> **Mengapa ini penting:** Tanpa `DirectoryModelPath` yang valid, engine AI tidak dapat menemukan file model, dan `RunPostprocessor` akan melempar pengecualian. Unduhan otomatis menyelamatkan Anda dari menyalin arsip model besar secara manual.

## Langkah 4: Inisialisasi AsposeAI dan lampirkan processor pemeriksaan ejaan

```csharp
using Aspose.OCR.AI;

// Initialise the AI engine with the logger from Step 2
AsposeAI ai = new AsposeAI(logger);

// Create the spell‑check processor that will modify OCR text
SpellCheckAIProcessor spellChecker = new SpellCheckAIProcessor();

// Register the processor with the AI engine and supply the model configuration
ai.SetPostProcessor(spellChecker, modelConfig);
```

`SetPostProcessor` menghubungkan processor ke engine dan memastikan konfigurasi model diterapkan hanya pada processor ini. Anda dapat melampirkan beberapa post‑processor (misalnya, deteksi bahasa) dengan memanggil `SetPostProcessor` lagi menggunakan instance yang berbeda.

## Langkah 5: Dapatkan `OcrResult` dari mesin OCR inti

Langkah **run spellcheck postprocessor** mengharapkan `OcrResult` yang dihasilkan oleh `OcrEngine`. Di bawah ini contoh minimal yang membaca file gambar dan melakukan OCR.

```csharp
using Aspose.OCR;

// Load the image you want to process
string imagePath = "sample-image.png";
using var ocrEngine = new OcrEngine();
ocrEngine.Image = Image.FromFile(imagePath);

// Perform OCR; the result contains raw recognized text
OcrResult ocrResult = ocrEngine.Recognize();
```

> **Edge case:** Jika gambar blur atau berisi karakter non‑Latin, engine OCR mungkin mengembalikan teks dengan kepercayaan rendah. Processor pemeriksaan ejaan bekerja paling baik pada skrip Latin dengan kepercayaan tinggi; jika tidak, pertimbangkan pra‑pemrosesan gambar (deskew, binarize) sebelum OCR.

## Langkah 6: Jalankan post‑processor pemeriksaan ejaan

Sekarang Anda memanggil operasi inti yang menjadi dasar tutorial – **run spellcheck postprocessor**.

```csharp
// Execute the spell‑check processor on the OCR result
ai.RunPostprocessor(ocrResult);
```

Metode ini memodifikasi status internal `spellChecker`. Tidak diperlukan nilai kembali karena processor menyimpan outputnya secara internal.

## Langkah 7: Ambil dan tampilkan teks yang telah diperbaiki

Setelah post‑processor selesai, Anda dapat membaca teks yang telah diperbaiki dari koleksi hasil processor.

```csharp
// The processor returns a list; the first element corresponds to the input page
var corrected = spellChecker.GetResult()[0].RecognitionText;

// Show the corrected text in the console
Console.WriteLine("CORRECTED RESULT");
Console.WriteLine(corrected);
```

**Output yang diharapkan** (contoh untuk gambar sederhana yang berisi “Ths is a test”):

```
CORRECTED RESULT
This is a test
```

Model AI secara otomatis memperbaiki kesalahan ejaan umum, kesalahan tanda baca, dan masalah tokenisasi.

## Langkah 8: Bersihkan sumber daya

`AsposeAI` mengalokasikan memori native untuk model. Membuangnya melepaskan sumber daya tersebut dengan cepat, yang penting dalam layanan yang berjalan lama.

```csharp
// Release native resources; always call Dispose when you are done
ai.Dispose();
```

Jika Anda lupa memanggil `Dispose`, Anda mungkin melihat penggunaan memori yang meningkat di monitor proses.

## Contoh lengkap yang dapat dijalankan

Salin kode berikut ke proyek konsol baru (`dotnet new console`) dan jalankan. Sesuaikan `imagePath` dan `DirectoryModelPath` sesuai kebutuhan.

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

### Hal yang harus diverifikasi

1. Baris konsol pertama harus menampilkan `CORRECTED RESULT`.  
2. Baris kedua harus berisi teks yang telah diperiksa ejaannya.  
3. Jika folder model kosong, konsol akan menampilkan progres unduhan (berkat logger).  

Jika Anda menemui pengecualian seperti `ModelNotFoundException`, periksa kembali bahwa `DirectoryModelPath` mengarah ke lokasi yang dapat ditulisi dan bahwa koneksi internet Anda mengizinkan SDK mengakses CDN Aspose.

## Pertanyaan umum dan pemecahan masalah

| Question | Answer |
|----------|--------|
| **Apakah saya memerlukan koneksi internet?** | Hanya untuk run pertama ketika model diunduh otomatis. Run berikutnya menggunakan file yang sudah di‑cache. |
| **Bisakah saya menjalankan processor pada beberapa halaman?** | Ya. Setelah `RunPostprocessor`, teks yang telah diperbaiki untuk setiap halaman dapat diakses melalui `spellChecker.GetResult()[i]`. |
| **Apakah processor pemeriksaan ejaan thread‑safe?** | Instance `AsposeAI` tidak thread‑safe. Buat instance terpisah per thread atau lindungi pemanggilan dengan lock. |
| **Bagaimana jika saya ingin menonaktifkan auto‑download?** | Set `AllowAutoDownload = false` dan letakkan file model secara manual di `DirectoryModelPath`. |
| **Bagaimana cara mengubah bahasa model pemeriksaan ejaan?** | Gunakan paket model yang berbeda (misalnya, `en‑spell‑check.bin` untuk Bahasa Inggris, `fr‑spell‑check.bin` untuk Bahasa Prancis |

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang erat dengan teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat Processor Pemeriksaan Ejaan dengan Aspose OCR AI – Panduan Lengkap](/ocr/english/net/ocr-configuration/create-spell-check-processor-with-aspose-ocr-ai-full-guide/)
- [Cara Menjalankan OCR dengan Aspose – Panduan Lengkap Menambahkan Postprocessor](/ocr/english/python/general/how-to-run-ocr-with-aspose-complete-guide-to-adding-a-postpr/)
- [cara menjalankan OCR dengan Aspose AI – Panduan Langkah‑demi‑Langkah](/ocr/english/python/general/how-to-run-ocr-with-aspose-ai-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}