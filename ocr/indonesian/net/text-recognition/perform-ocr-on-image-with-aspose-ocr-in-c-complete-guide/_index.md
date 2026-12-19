---
category: general
date: 2026-12-18
description: Lakukan OCR pada gambar menggunakan Aspose.OCR di C#. Pelajari cara mengekstrak
  teks dari gambar, mengonversi gambar menjadi teks, dan mengenali teks dari file
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: id
lastmod: 2026-12-18
og_description: Lakukan OCR pada gambar menggunakan Aspose.OCR di C#. Tutorial ini
  menunjukkan cara mengekstrak teks dari gambar, mengonversi gambar menjadi teks,
  dan membaca teks dari file PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Lakukan OCR pada gambar dengan Aspose.OCR – panduan C# langkah demi langkah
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
title: Lakukan OCR pada gambar dengan Aspose.OCR di C# – panduan lengkap
url: /id/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lakukan OCR pada gambar dengan Aspose.OCR di C# – panduan lengkap

Jika Anda perlu **perform OCR on image** file dalam proyek .NET, panduan ini memberikan solusi siap‑jalankan. Menggunakan Aspose.OCR Anda dapat **extract text from image**, **convert image to text**, dan **recognize text from PNG** aset dengan hanya beberapa baris kode C#.

Anda akan melihat contoh lengkap end‑to‑end yang memuat modul bahasa Cyrillic, memberi gambar PNG ke mesin, dan mencetak string yang dikenali ke konsol. Tanpa layanan eksternal, tanpa konfigurasi tersembunyi—hanya kode yang dapat Anda salin, tempel, dan jalankan.

Pada akhir tutorial Anda akan dapat **read text from image** file dalam format apa pun yang didukung dan mengintegrasikan hasilnya ke dalam aplikasi Anda sendiri.

---

## Apa yang Anda butuhkan

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR menargetkan .NET Standard 2.0+, sehingga .NET 6+ memberikan pengalaman runtime terbaik |
| Visual Studio 2022 (or any C# IDE) | Untuk mengompilasi dan men-debug contoh |
| Aspose.OCR NuGet package | Menyediakan kelas `OcrEngine` dan dukungan bahasa |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Sebuah PNG contoh yang berisi teks (misalnya `sample_cyrillic.png`) Demonstrates **recognize text from PNG** and **read text from image** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## Langkah 1 – buat dan konfigurasikan mesin OCR

Langkah pertama adalah menginstansiasi mesin OCR. Objek ini memiliki semua konfigurasi yang diperlukan untuk pengenalan, seperti pemilihan bahasa dan penanganan gambar.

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

**Pro tip:** Jika Anda berencana memproses banyak gambar dalam sebuah loop, pertahankan instance `OcrEngine` yang sama dan hanya ubah properti `Image` di antara pemanggilan. Ini menghindari beban memuat ulang data bahasa secara berulang.

---

## Langkah 2 – pilih modul bahasa

Aspose.OCR mendukung lebih dari 60 bahasa. Untuk mendapatkan hasil yang akurat Anda harus memberi tahu mesin bahasa apa yang diharapkan. API modern menggunakan properti `Language` alih-alih metode `LoadModule` terpisah.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Jika gambar berisi beberapa bahasa, tetapkan bahasa yang mencakup mayoritas karakter; Aspose.OCR dapat menangani skrip campuran secara otomatis.

---

## Langkah 3 – muat gambar sumber

Mesin OCR bekerja dengan kelas `Image` yang disediakan oleh Aspose.OCR. Anda dapat memuat JPEG, BMP, PNG, TIFF, dan banyak format lainnya. Di sini kami memuat file PNG yang terletak di folder `Resources` proyek.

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

**Common error:** Lupa menggunakan jalur relatif yang benar menghasilkan `FileNotFoundException`. Menggunakan `Path.Combine` seperti yang ditunjukkan mencegah masalah tersebut.

---

## Langkah 4 – jalankan proses pengenalan

Memanggil `Recognize()` memulai pipeline OCR. Ia mengembalikan `true` ketika teks berhasil terdeteksi.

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

Jika `success` bernilai `false`, Anda dapat mengambil informasi diagnostik dari objek `OcrResult`.

---

## Langkah 5 – keluarkan string yang dikenali

Ketika pengenalan berhasil, properti `Text` dari hasil berisi karakter yang diekstrak. Ini memenuhi kebutuhan **convert image to text**.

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

### Output konsol yang diharapkan

```
Recognized text:
Привет мир!
```

Output tepatnya tergantung pada konten `sample_cyrillic.png`. Jika gambar berisi teks bahasa Inggris, hasilnya akan menjadi string bahasa Inggris yang sesuai.

---

## Opsional: proses sekumpulan gambar

Jika Anda perlu **extract text from image** file dalam sebuah folder, bungkus logika dalam sebuah loop. Instance `OcrEngine` yang sama digunakan kembali untuk setiap file.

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

Pola ini menjaga penggunaan memori tetap rendah dan menunjukkan cara **read text from image** batch secara efisien.

---

## Tips untuk akurasi lebih tinggi

| Tip | Explanation |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` meningkatkan kontras sebelum pengenalan. |
| **Adjust the OCR configuration** | Setel `ocrEngine.Config.Deskew` atau `ocrEngine.Config.NoiseRemoval` saat menangani pemindaian yang miring. |
| **Use a high‑resolution source** | Gambar dengan resolusi ≥ 300 dpi menghasilkan hasil yang lebih dapat diandalkan. |
| **Validate the output** | Lakukan post‑process pada `result.Text` dengan regex atau perpustakaan pemeriksaan ejaan untuk menangkap artefak OCR. |

---

## Pertanyaan yang sering diajukan

**Q: Bisakah saya mengenali teks dari file JPEG atau BMP?**  
A: Ya. Metode `Image.Load` secara otomatis mendeteksi format, sehingga kode yang sama bekerja untuk JPEG, BMP, TIFF, dan GIF.

**Q: Bagaimana jika gambar saya berisi karakter Cyrillic dan Inggris?**  
A: Tetapkan bahasa ke skrip yang mencakup keduanya, seperti `Language.Cyrillic`. Aspose.OCR dapat menangani skrip campuran tanpa panggilan tambahan.

**Q: Apakah ada cara untuk mendapatkan skor kepercayaan untuk setiap kata?**  
A: Mulai dengan Aspose.OCR 23.3, objek `OcrResult` menyediakan koleksi `Words` di mana setiap `Word` memiliki properti `Confidence`. Ganti output sederhana `result.Text` dengan loop yang membaca nilai tersebut jika Anda memerlukan penilaian yang lebih detail.

---

## Kesimpulan

Anda kini memiliki contoh lengkap yang siap produksi yang **perform OCR on image** file menggunakan Aspose.OCR di C#. Panduan ini melangkah melalui pembuatan mesin, pemilihan bahasa yang tepat, memuat gambar PNG, dan mencetak string yang diekstrak—mencakup setiap langkah yang diperlukan untuk **extract text from image**, **convert image to text**, dan **recognize text from PNG**.

Dari sini Anda dapat:

* Jelajahi modul bahasa tambahan (`Language.Spanish`, `Language.Arabic`, dll)  
* Simpan hasil OCR ke dalam basis data atau indeks pencarian  
* 

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [How to Perform OCR in C# – Extract Text from Image Using Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [How to Perform OCR in C# – Convert Image to Text with Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Perform OCR on Images with Aspose.OCR for .NET – Convert Image to Text](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}