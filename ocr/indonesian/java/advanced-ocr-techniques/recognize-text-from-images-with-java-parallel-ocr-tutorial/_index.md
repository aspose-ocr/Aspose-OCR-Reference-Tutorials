---
category: general
date: 2026-12-13
description: Pelajari cara mengekstrak teks dari file PNG di Java menggunakan mesin
  paralel Aspose OCR. OCR cepat dan andal untuk pemrosesan gambar secara batch.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: Pelajari cara mengekstrak teks dari file PNG di Java dengan pemrosesan
  paralel Aspose OCR. Contoh langkah‑demi‑langkah Aspose OCR Java ini menunjukkan
  konversi cepat gambar menjadi teks.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: Cara mengekstrak teks dari PNG di Java menggunakan OCR paralel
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
title: Cara mengekstrak teks dari PNG di Java menggunakan OCR paralel
url: /id/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengekstrak teks dari PNG di Java menggunakan OCR paralel

Jika Anda perlu **mengekstrak teks dari PNG** dengan cepat dan dapat diandalkan, Anda berada di tempat yang tepat. Baik Anda mendigitalkan faktur, mengubah tangkapan layar menjadi catatan yang dapat dicari, atau membangun arsip berskala besar, mengonversi gambar menjadi teks adalah langkah penting. Dalam tutorial ini Anda akan mendapatkan contoh Java lengkap yang siap dijalankan yang menggunakan mesin paralel bawaan Aspose OCR untuk **mengekstrak teks dari PNG** secara skala.

## Jawaban Cepat
- **Perpustakaan apa yang digunakan tutorial ini?** Aspose OCR for Java.  
- **Bisakah memproses banyak file sekaligus?** Ya – mesin paralel menyebarkan pekerjaan ke seluruh inti CPU.  
- **Format gambar apa yang ditunjukkan?** PNG, tetapi kode yang sama bekerja untuk JPEG, BMP, TIFF, dll.  
- **Apakah saya memerlukan lisensi?** Lisensi sementara menghapus watermark evaluasi; lisensi penuh diperlukan untuk produksi.  
- **Versi Java apa yang diperlukan?** Java 8 atau lebih baru.

## Apa yang akan Anda pelajari

- Menyiapkan Aspose OCR dalam proyek Java  
- Mengaktifkan pemrosesan paralel untuk mempercepat pekerjaan batch  
- Memuat kumpulan file PNG dan **mengekstrak teks dari png** secara efisien  
- Menangani jebakan umum (file besar, hasil kosong, batas thread)  
- Lihat kode sumber lengkap yang dapat dijalankan di akhir artikel  

Pada akhir panduan ini Anda akan memiliki solusi salin‑tempel yang dapat Anda sesuaikan untuk alur kerja ekstraksi teks berbasis gambar apa pun.

## Prasyarat

| Persyaratan | Mengapa penting |
|-------------|-----------------|
| Java 8 atau lebih baru | API Java Aspose OCR menargetkan Java 8+ |
| Maven atau Gradle (untuk manajemen dependensi) | Menyederhanakan penambahan pustaka Aspose OCR |
| Beberapa gambar PNG yang ingin Anda proses | Tutorial ini menggunakan `doc1.png`‑`doc4.png` sebagai contoh |
| Pengetahuan dasar tentang sintaks Java | Kode ini sederhana, tetapi Anda perlu mengompilasi dan menjalankannya |

Jika Anda kekurangan salah satu dari ini, dapatkan JDK terbaru dari Oracle atau AdoptOpenJDK dan siapkan proyek Maven sederhana—tidak perlu yang rumit.

![recognize text from images diagram](image.png){alt="diagram mengenali teks dari gambar"}
[diagram mengenali teks dari gambar](image.png)

## Definisi pustaka Aspose OCR
Aspose OCR adalah pustaka Java yang mengonversi gambar—termasuk PNG—menjadi teks yang dapat dicari dan dapat diedit menggunakan teknologi pengenalan karakter optik. Ini mendukung **lebih dari 50 format gambar** dan dapat memproses dokumen ratusan halaman tanpa memuat seluruh file ke dalam memori.

## Langkah 1 – tambahkan Aspose OCR ke proyek Anda

Pertama, beri tahu Maven (atau Gradle) untuk mengambil pustaka Aspose OCR. Dalam file `pom.xml`, tambahkan:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

Kelas `OcrEngine` melakukan operasi OCR pada gambar.

Jika Anda lebih suka Gradle, setaraannya adalah:

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **Tips pro:** Periksa [repositori Maven Aspose OCR](https://repo.aspose.com/repo) untuk versi terbaru. Menjaga pustaka tetap terbaru memberi Anda perbaikan akurasi OCR terbaru dan perbaikan bug.

## Langkah 2 – aktifkan pemrosesan paralel (rahasia utama)

Aspose OCR dapat menyebarkan beban kerja ke beberapa inti CPU. Itulah cara kami menjaga operasi **mengekstrak teks dari png** tetap cepat, bahkan ketika Anda memiliki puluhan file.

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

Mengapa menetapkan batas? Mengalokasikan thread secara berlebihan dapat menghambat proses lain, terutama pada server bersama. Empat inti adalah default yang aman untuk kebanyakan desktop; tingkatkan jika Anda tahu perangkat keras Anda dapat menangani lebih banyak.

## Bagaimana pemrosesan paralel meningkatkan kecepatan OCR?

Pemrosesan paralel membagi daftar gambar menjadi potongan yang dijalankan pada thread terpisah, memungkinkan setiap inti bekerja secara independen. Ini mengurangi total waktu eksekusi secara proporsional dengan jumlah inti, sehingga batch 20 PNG yang memakan 40 detik pada satu thread dapat selesai dalam sekitar 10 detik pada konfigurasi empat inti.

## Langkah 3 – siapkan daftar file PNG

Tutorial ini berfokus pada **mengekstrak teks dari png** file, tetapi kode yang sama bekerja untuk JPEG, BMP, dll. Letakkan gambar Anda dalam folder dan referensikan seperti ini:

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **Catatan:** Ganti `YOUR_DIRECTORY` dengan jalur absolut atau relatif tempat file PNG berada. Jika Anda perlu memproses folder dinamis, Anda dapat menggunakan `Files.list(Paths.get("YOUR_DIRECTORY"))` untuk membangun array secara otomatis.

## Langkah 4 – jalankan OCR pada setiap gambar (mesin melakukan pekerjaan berat)

Meskipun kami mengaktifkan paralelisme, kami tetap melakukan loop pada array file. Aspose OCR secara internal mendistribusikan pekerjaan pengenalan ke thread yang kami konfigurasi.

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

### Mengapa loop dan bukan aliran paralel?

Aspose OCR sudah membagi pemrosesan gambar secara internal berdasarkan `ParallelOptions`. Membungkus pemanggilan dalam aliran paralel eksternal akan menggandakan pekerjaan dan bahkan dapat menurunkan kinerja. Percayakan pustaka untuk mengelola thread.

## Langkah 5 – kasus tepi & tips praktis

Kelas `License` mendaftarkan lisensi Aspose OCR Anda ke pustaka.

| Situasi | Apa yang harus dilakukan |
|-----------|--------------------------|
| **PNG Besar ( > 10 MB )** | Tingkatkan heap JVM (`-Xmx2g`) atau ubah ukuran gambar sebelum memberi ke mesin. |
| **Format gambar campuran** | Gunakan `ocrEngine.setImage(new File(imagePath))` – mesin secara otomatis mendeteksi format. |
| **Butuh teks lengkap, bukan hanya preview** | Simpan `result.getText()` dalam `StringBuilder` atau tulis ke file untuk analisis selanjutnya. |
| **Menjalankan di server CI tanpa GUI** | Tidak ada langkah tambahan—Aspose OCR sepenuhnya headless. |
| **Kedaluwarsa lisensi** | Daftarkan lisensi sementara dengan `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` untuk menghindari watermark evaluasi. |

## Contoh lengkap yang dapat dijalankan

Berikut adalah kelas Java lengkap yang dapat Anda salin, tempel, dan jalankan. Ini mencakup semua bagian yang kami bahas, plus beberapa komentar untuk kejelasan.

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

### Output yang Diharapkan

Jika `doc1.png` berisi frasa “Invoice #12345 – Total $250.00”, Anda akan melihat sesuatu seperti:

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

Preview dipotong pada 50 karakter, tetapi string lengkap berada di dalam `result.getText()` untuk pemrosesan lanjutan apa pun yang Anda butuhkan.

## Pertanyaan yang Sering Diajukan

**Q: Bisakah saya menggunakan kode ini dengan format gambar lain?**  
A: Ya. Mesin OCR secara otomatis mendeteksi JPEG, BMP, TIFF, dan banyak format lainnya tanpa perubahan kode.

**Q: Berapa banyak thread yang harus saya alokasikan untuk kinerja optimal?**  
A: Mulailah dengan jumlah inti CPU fisik (mis., 4). Tingkatkan hanya setelah memantau penggunaan CPU dan memori.

**Q: Apakah saya memerlukan lisensi berbayar untuk penggunaan produksi?**  
A: Lisensi Aspose OCR penuh menghapus watermark evaluasi dan membuka semua fitur; lisensi sementara cukup untuk pengujian.

**Q: Bagaimana jika beberapa PNG mengembalikan teks kosong?**  
A: Pastikan gambar memiliki kontras yang cukup dan teks tidak terlalu kecil. Pra‑pemrosesan dengan penajaman gambar dapat meningkatkan hasil.

**Q: Apakah pustaka ini thread‑safe?**  
A: Ya. Konfigurasi `ParallelOptions` memastikan operasi thread‑safe di seluruh panggilan OCR multiple.

## Kesimpulan

Anda kini memiliki pola yang kuat dan siap produksi untuk **mengekstrak teks dari PNG** menggunakan Aspose OCR di Java, dan Anda telah melihat secara tepat cara mengaktifkan pemrosesan paralel untuk kecepatan. Langkah utama—penyiapan mesin, konfigurasi paralel, persiapan daftar gambar, dan penanganan hasil—semua telah dibahas, plus beberapa tips praktis untuk menghindari masalah umum.

Apa selanjutnya? Coba ganti daftar PNG dengan pemindaian direktori dinamis, alirkan output OCR ke indeks pencarian seperti Elasticsearch, atau bereksperimen dengan pengaturan OCR spesifik bahasa (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). Tidak ada batasan setelah Anda menguasai alur kerja inti.

Jika Anda menemukan keanehan atau memiliki ide untuk memperluas tutorial ini, tinggalkan komentar di bawah. Selamat coding, dan nikmati mengubah gambar yang membandel menjadi teks yang dapat dicari!

---

**Terakhir Diperbarui:** 2026-12-13  
**Diuji Dengan:** Aspose OCR 24.11 untuk Java  
**Penulis:** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## Tutorial Terkait

- [Contoh Aspose OCR Java Mengonversi Gambar Menjadi Teks Cepat](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Panduan Pemrosesan Batch OCR Mengonversi Gambar Menjadi Teks di Java](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Contoh Aspose OCR Java Mengekstrak Teks Dari Gambar Dengan GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}