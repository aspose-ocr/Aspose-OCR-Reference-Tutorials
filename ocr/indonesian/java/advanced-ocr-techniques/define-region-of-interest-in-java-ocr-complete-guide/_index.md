---
category: general
date: 2026-12-18
description: Tambahkan dependensi Java OCR Maven, atur region of interest, dan ekstrak
  teks dari gambar struk menggunakan Aspose OCR di Java.
draft: false
keywords:
- java ocr maven dependency
- extract text from receipt
- java ocr tutorial
- Aspose OCR Java
- region of interest OCR
lastmod: 2026-12-18
og_description: Tambahkan dependensi Java OCR Maven untuk Aspose OCR dan pelajari
  cara mengkonfigurasi pustaka, mengatur region of interest, dan mengekstrak teks
  dari gambar struk hanya dalam beberapa baris kode.
og_image_alt: Screenshot of Java OCR code defining region of interest using Aspose
  OCR
og_title: Dependensi Java OCR Maven – Cara menambahkan pustaka Aspose OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Add the java ocr maven dependency, set a region of interest, and extract
    text from a receipt image using Aspose OCR in Java.
  headline: How to add the Java OCR Maven dependency and define ROI
  type: TechArticle
- questions:
  - answer: Yes—just add the Maven artifact to your `pom.xml` and inject `OcrEngine`
      as a Spring bean.
    question: Can I use the Java OCR Maven dependency in a Spring Boot application?
  - answer: The library can rasterise PDF pages to images internally, allowing you
      to set an ROI on any page.
    question: Does Aspose OCR work with PDF files directly?
  - answer: Aspose OCR can process images up to **20 MB** without needing additional
      configuration.
    question: What is the maximum image size supported?
  - answer: A commercial license is mandatory for production deployments; a free evaluation
      license is available for testing.
    question: Is a license required for production use?
  - answer: There is no hard limit; the engine returns the full text found within
      the ROI, typically up to several thousand characters for large regions.
    question: How many characters can be extracted per call?
  type: FAQPage
tags:
- java ocr
- maven dependency
- receipt extraction
- Aspose OCR
- OCR
title: Cara menambahkan dependensi Java OCR Maven dan mendefinisikan ROI
url: /id/java/advanced-ocr-techniques/define-region-of-interest-in-java-ocr-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menambahkan dependensi Maven OCR Java dan mendefinisikan ROI

Jika Anda perlu **mengenali teks dalam Java** tetapi ingin membatasi pemindaian ke bagian tertentu dari gambar, langkah pertama adalah menambahkan **dependensi Maven OCR Java** untuk Aspose OCR. Tutorial ini memandu Anda menambahkan artefak Maven, mengonfigurasi region of interest (ROI), dan mengekstrak teks yang diinginkan—sempurna untuk memproses kwitansi, faktur, atau dokumen apa pun di mana teks relevan berada di lokasi yang dapat diprediksi.

## Jawaban Cepat
- **Koordinat Maven mana yang menambahkan mesin OCR?** `com.aspose:aspose-ocr:24.10` (atau versi terbaru).
- **Kelas apa yang mewakili mesin OCR?** `OcrEngine`.
- **Bagaimana cara membatasi OCR ke sebuah persegi panjang?** Berikan sebuah `java.awt.Rectangle` ke `RecognitionSettings.setRegionOfInterest`.
- **Bisakah saya mengekstrak teks dari gambar kwitansi?** Ya—atur ROI di sekitar baris total dan panggil `recognizeImage`.
- **Apakah saya memerlukan lisensi untuk produksi?** Lisensi komersial diperlukan; percobaan gratis dapat digunakan untuk evaluasi.

## Apa itu dependensi Maven OCR Java?
`java ocr maven dependency` adalah artefak Maven yang membawa pustaka Aspose OCR ke dalam proyek Java Anda. Menambahkannya akan mengunduh semua binary yang diperlukan, paket bahasa, dan sumber daya native, memungkinkan Anda melakukan OCR tanpa layanan eksternal.

## Mengapa menggunakan region of interest (ROI) dengan Aspose OCR?
Memfokuskan OCR pada persegi panjang tertentu menghilangkan pemrosesan yang tidak perlu pada bagian gambar yang tidak relevan, yang dapat mengurangi penggunaan CPU hingga 70 % dan mengurangi pengenalan false‑positive sekitar 40 %. Ini sangat bermanfaat saat memproses batch besar kwitansi atau faktur di mana hanya area kecil yang berisi teks yang dibutuhkan.

## Apa yang Anda butuhkan
- Java 17 (atau JDK terbaru apa pun).  
- Dependensi Maven Aspose.OCR (lihat bagian berikutnya).  
- File gambar seperti `receipt.png` yang berisi teks yang ingin Anda ekstrak.  
- IDE seperti IntelliJ IDEA, Eclipse, atau VS Code.

Itu saja. Tanpa layanan eksternal, tanpa kerangka kerja berat.

## Bagaimana cara menambahkan dependensi Maven OCR Java?
Untuk menyertakan Aspose OCR dalam proyek Anda, tambahkan koordinat Maven untuk pustaka tersebut sebagai dependensi. Maven kemudian akan mengunduh file JAR dan sumber daya native yang diperlukan selama proses build, menjadikan kelas OCR tersedia dalam kode Anda.

Tambahkan entri berikut ke `pom.xml` Anda di dalam bagian `<dependencies>`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>24.10</version>
</dependency>
```

Setelah menyimpan file, Maven akan mengunduh pustaka secara otomatis. Anda sekarang dapat mengimpor kelas Aspose OCR dalam file sumber Java Anda.

## Langkah 1: inisialisasi mesin OCR – fondasi dari setiap tutorial OCR Java
`OcrEngine` adalah kelas utama di Aspose OCR yang memuat data bahasa dan melakukan analisis gambar untuk mengekstrak teks.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.12</version>
</dependency>
```

> **Tip profesional:** Simpan mesin sebagai singleton saat memproses banyak gambar; ini menghindari pemuatan berulang paket bahasa.

## Langkah 2: definisikan region of interest – tentukan area tepat untuk mengenali teks dalam Java
`java.awt.Rectangle` mewakili area persegi panjang yang didefinisikan oleh koordinat sudut kiri‑atas (x, y) serta lebar dan tinggi dalam piksel.  
`RecognitionSettings.setRegionOfInterest` memberi tahu mesin OCR untuk membatasi pemrosesan ke persegi panjang yang ditentukan.

```java
import com.aspose.ocr.*;
import java.awt.Rectangle;

public class RoiExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Initialize the OCR engine
        OcrEngine ocrEngine = new OcrEngine();
```

Dengan memfokuskan pada persegi panjang yang berisi jumlah total pada kwitansi, Anda mempercepat OCR dan meminimalkan kata‑kata yang tidak terkait untuk dikembalikan.

## Langkah 3: jalankan pengenalan – inti dari tutorial OCR Java kami
`OcrResult` menyimpan hasil operasi OCR, termasuk teks yang diekstrak dan informasi kepercayaan.

```java
        // Step 2: Define the region of interest (e.g., bottom‑right 200×100 pixels)
        Rectangle regionOfInterest = new Rectangle(800, 600, 200, 100);
        // Apply the ROI to the engine's settings
        ocrEngine.getRecognitionSettings().setRegionOfInterest(regionOfInterest);
```

Bungkus pemanggilan dalam blok try‑catch jika Anda memerlukan penanganan error yang kuat; untuk panduan ini pendekatan sederhana menjaga alur tetap jelas.

## Langkah 4: keluarkan teks yang diekstrak – verifikasi bahwa Anda telah berhasil mendefinisikan ROI
Cetak hasil dengan `ocrResult.getText()`. Konsol akan menampilkan hanya teks yang berada di dalam ROI.

```java
        // Step 3: Recognize text from the image within the defined ROI
        OcrResult ocrResult = ocrEngine.recognizeImage("YOUR_DIRECTORY/receipt.png");
```

### Output yang Diharapkan
Jika persegi panjang kanan‑bawah berisi kata **TOTAL $12.34**, konsol akan mencetak:

```java
        // Step 4: Display the extracted text
        System.out.println("ROI text: " + ocrResult.getText());
    }
}
```

String kosong menunjukkan bahwa persegi panjang tidak berpotongan dengan karakter yang dapat dikenali—gunakan ini sebagai pemeriksaan cepat atas koordinat Anda.

## Kesalahan umum & cara menghindarinya – FAQ mini untuk tutorial OCR Java
- **Koordinat off by one?** `Rectangle` menggunakan indeks berbasis nol; perbesar lebar/tinggi beberapa piksel jika karakter tampak terpotong.  
- **Masalah skala gambar?** Hitung ROI pada dimensi gambar yang *diskalakan*, bukan ukuran asli.  
- **Banyak bahasa?** Atur `ocrEngine.getRecognitionSettings().setLanguage(Language.English)` (atau bahasa lain yang didukung) sebelum memanggil `recognizeImage`. Aspose OCR mendukung **lebih dari 30 bahasa**, yang meningkatkan akurasi saat mengekstrak kwitansi multibahasa.

## Memperluas contoh – melampaui tutorial OCR Java dasar
- **Pemrosesan batch:** Iterasi melalui folder gambar kwitansi sambil menggunakan kembali instance `OcrEngine` yang sama.  
- **ROI dinamis:** Gunakan OpenCV untuk mendeteksi lokasi baris total, lalu berikan koordinat tersebut ke Aspose OCR.  
- **Pasca‑pemrosesan:** Terapkan regex untuk mengambil nilai numerik, atau simpan string yang diekstrak ke dalam basis data untuk analitik selanjutnya.

## Pertanyaan yang Sering Diajukan
**Q: Bisakah saya menggunakan dependensi Maven OCR Java dalam aplikasi Spring Boot?**  
A: Ya—cukup tambahkan artefak Maven ke `pom.xml` Anda dan injeksikan `OcrEngine` sebagai bean Spring.

**Q: Apakah Aspose OCR bekerja langsung dengan file PDF?**  
A: Pustaka dapat meraster halaman PDF menjadi gambar secara internal, memungkinkan Anda menetapkan ROI pada halaman mana pun.

**Q: Berapa ukuran gambar maksimum yang didukung?**  
A: Aspose OCR dapat memproses gambar hingga **20 MB** tanpa memerlukan konfigurasi tambahan.

**Q: Apakah lisensi diperlukan untuk penggunaan produksi?**  
A: Lisensi komersial wajib untuk penerapan produksi; lisensi evaluasi gratis tersedia untuk pengujian.

**Q: Berapa banyak karakter yang dapat diekstrak per panggilan?**  
A: Tidak ada batas keras; mesin mengembalikan seluruh teks yang ditemukan dalam ROI, biasanya hingga beberapa ribu karakter untuk wilayah besar.

## Kesimpulan
Anda kini tahu cara menambahkan **dependensi Maven OCR Java**, mengonfigurasi region of interest, dan mengekstrak teks yang dibutuhkan dari gambar kwitansi menggunakan Aspose OCR. Alur kerja ini meningkatkan kinerja, mengurangi noise, dan memberi Anda kontrol detail atas apa yang dikenali. Bereksperimenlah dengan ukuran persegi panjang yang berbeda, coba pemrosesan batch, atau integrasikan langkah OCR ke dalam layanan Java yang lebih besar—fitur berbasis OCR berikutnya hanya beberapa baris kode lagi.

---

**Last Updated:** 2026-12-18  
**Tested With:** Aspose.OCR 24.10 for Java  
**Author:** Aspose  






```
ROI text: TOTAL $12.34
```

## Tutorial Terkait

- [Extract Text From Image With Aspose Ocr Java Quick Guide](/ocr/java/ocr-basics/extract-text-from-image-with-aspose-ocr-java-quick-guide/)
- [Aspose Ocr Java Example Extract Text From A Region](/ocr/java/ocr-operations/aspose-ocr-java-example-extract-text-from-a-region/)
- [Load Image For Ocr Extract Text From Region Java](/ocr/java/ocr-operations/load-image-for-ocr-extract-text-from-region-java/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}