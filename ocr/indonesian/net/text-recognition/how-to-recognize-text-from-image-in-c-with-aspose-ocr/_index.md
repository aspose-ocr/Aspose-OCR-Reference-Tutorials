---
category: general
date: 2026-12-29
description: Pelajari cara mengenali teks dari gambar dalam C# menggunakan Aspose.OCR.
  Panduan ini mencakup mengekstrak teks dari JPG, mengonversi gambar menjadi teks,
  mengunduh data bahasa, dan mengatur bahasa OCR.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: id
lastmod: 2026-12-29
og_description: Mengenali teks dari gambar di C# dengan Aspose.OCR. Ikuti tutorial
  langkah demi langkah ini untuk mengekstrak teks dari jpg, mengonversi gambar menjadi
  teks, mengunduh data bahasa, dan mengatur bahasa OCR.
og_image_alt: Console window showing recognized text output from an image
og_title: Mengenali teks dari gambar di C# – panduan lengkap Aspose.OCR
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
title: Cara mengenali teks dari gambar di C# dengan Aspose.OCR
url: /id/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengenali teks dari gambar di C# dengan Aspose.OCR

Jika Anda perlu **mengenali teks dari gambar di C#**, tutorial ini menampilkan solusi siap‑jalankan. Menggunakan Aspose.OCR Anda dapat mengekstrak teks dari file jpg, mengonversi gambar menjadi teks, secara otomatis mengunduh data bahasa, dan mengatur bahasa OCR hanya dengan beberapa baris kode.

Anda akan menyelesaikan panduan dengan program konsol lengkap yang mencetak karakter yang dikenali ke terminal. Tanpa alat eksternal, tanpa paket bahasa manual—Aspose.OCR menangani semuanya untuk Anda.

## Apa yang akan Anda bangun

* Aplikasi konsol C# yang memuat gambar JPEG.  
* Aplikasi membuat mesin OCR, memilih bahasa yang diinginkan, dan menjalankan proses pengenalan.  
* String yang dikenali ditulis ke konsol, memperlihatkan alur kerja **extract text from jpg** yang dapat diandalkan.

### Prasyarat

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK atau yang lebih baru | Menyediakan runtime untuk aplikasi konsol. |
| Visual Studio 2022 (atau IDE C# apa saja) | Memungkinkan Anda mengompilasi dan menjalankan contoh. |
| Paket NuGet Aspose.OCR untuk .NET | Menyediakan kelas `OcrEngine` yang digunakan untuk **recognize text from image**. |
| Gambar JPEG yang berisi teks jelas (Inggris, Rusia, dll.) | Digunakan untuk **extract text from jpg** dan **convert image to text**. |

> **Pro tip:** Pada kali pertama Anda menjalankan program, Aspose.OCR akan **download language data** secara otomatis, jadi Anda tidak perlu menyertakan paket bahasa bersama aplikasi Anda.

## Langkah 1: Instal paket NuGet Aspose.OCR

Buka terminal di folder proyek Anda dan jalankan:

```bash
dotnet add package Aspose.OCR
```

Perintah ini menambahkan pustaka Aspose.OCR terbaru ke file proyek Anda, mengaktifkan kelas `OcrEngine`.

## Langkah 2: Buat proyek konsol baru (jika belum ada)

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

Ini membuat program C# minimal tempat Anda akan menempatkan kode OCR.

## Langkah 3: Tulis kode OCR

Ganti `Program.cs` yang dihasilkan dengan contoh lengkap berikut. Setiap baris diberi komentar sehingga Anda memahami **mengapa** setiap langkah diperlukan.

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

### Mengapa setiap baris penting

* **Create an OCR engine instance** – `OcrEngine` mengenkapsulasi semua fungsi OCR; Anda memerlukan satu instance per tugas pengenalan.  
* **Set OCR language** – Memilih bahasa yang tepat meningkatkan akurasi. Aspose.OCR mendukung lebih dari 70 bahasa; contoh ini menggunakan bahasa Rusia.  
* **Automatic language data download** – Jika data bahasa tidak ada secara lokal, mesin akan menghubungi repositori cloud Aspose, mengunduh data, dan menyimpannya untuk penggunaan selanjutnya.  
* **Load the image** – `ImageStream.FromFile` membaca file dari disk. Anda dapat mengganti path dengan JPEG apa pun yang ingin **extract text from jpg**-nya.  
* **Recognize** – Panggilan tunggal ini melakukan pekerjaan berat, mengubah konten visual menjadi string, yaitu **convert image to text**.  
* **Print the result** – Melihat output memastikan OCR berhasil.

## Langkah 4: Jalankan program

Dari folder proyek, eksekusi:

```bash
dotnet run
```

Pada eksekusi pertama Anda akan melihat bar kemajuan singkat saat data bahasa Rusia diunduh. Setelah unduhan selesai, konsol mencetak sesuatu seperti:

```
Recognized text:
Пример текста на изображении
```

Jika output terlihat berantakan, pastikan gambar memang berisi karakter yang jelas dan path file sudah benar.

## Langkah 5: Variasi umum dan kasus tepi

### Mengenali bahasa lain

Ganti penetapan bahasa dengan nilai enum `OcrLanguage` lainnya:

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### Deteksi otomatis bahasa

Aspose.OCR dapat mendeteksi skrip secara otomatis jika Anda mengatur `OcrLanguage.Auto`. Mesin akan mencoba **download language data** untuk setiap bahasa yang terdeteksi.

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### Memproses file PNG, BMP, atau TIFF

Kode yang sama bekerja untuk PNG, BMP, TIFF, atau bahkan halaman PDF (setelah dikonversi menjadi gambar terlebih dahulu). Cukup ubah ekstensi file pada `FromFile`.

### Menurunkan skala gambar besar

Untuk gambar beresolusi sangat tinggi Anda mungkin ingin menurunkan skala demi meningkatkan kecepatan:

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### Penanganan error

Bungkus pemanggilan pengenalan dalam blok try‑catch untuk menangani kegagalan jaringan selama **download language data**:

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

## Langkah 6: File sumber lengkap untuk copy‑paste

Berikut adalah `Program.cs` lengkap yang berdiri sendiri. Salin ke proyek konsol Anda, ganti path gambar, dan Anda siap **recognize text from image** secara instan.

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

## Kesimpulan

Anda kini tahu cara **recognize text from image in C#** menggunakan Aspose.OCR. Tutorial ini mencakup setiap langkah—dari menginstal paket NuGet, **set OCR language**, secara otomatis **download language data**, hingga **extract text from jpg** dan **convert image to text**. Dengan fondasi ini Anda dapat memperluas solusi ke pemrosesan batch, mengintegrasikannya ke API web, atau menggabungkannya dengan layanan AI lainnya.

### Langkah selanjutnya

* Loop melalui folder gambar untuk **extract text from jpg** secara massal.  
* Gabungkan output OCR dengan Azure Cognitive Search agar dokumen yang dipindai dapat dicari.  
* Bereksperimen dengan **set OCR language** ke `OcrLanguage.Auto` untuk dokumen multibahasa.  

Selamat coding, dan nikmati mengubah gambar menjadi teks yang dapat dicari!

## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to download OCR language and extract text from an image](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [recognize text from image in C# using Aspose OCR – Complete Guide](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [recognize arabic text from image – Complete C# Guide Using Aspose OCR](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}