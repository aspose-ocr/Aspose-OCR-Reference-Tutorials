---
category: general
date: 2026-12-07
description: Pelajari cara menggunakan Fixed thread pool java untuk mengekstrak teks
  dari gambar PNG dengan pemrosesan OCR paralel, mengonversi halaman yang dipindai
  menjadi teks yang dapat diedit, dan mematikan Executor service dengan aman.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java memungkinkan OCR paralel untuk file PNG, memungkinkan
  Anda mengekstrak teks dengan cepat, mengonversi halaman yang dipindai, dan mematikan
  Executor service dengan aman.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – OCR paralel untuk gambar PNG
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – OCR paralel untuk PNG
url: /id/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fixed thread pool java – OCR paralel untuk PNG

Jika Anda perlu **mempercepat OCR pada koleksi besar file PNG**, sebuah **fixed thread pool java** memberikan konkruensi yang Anda butuhkan sambil menjaga penggunaan sumber daya tetap dapat diprediksi. Dalam tutorial ini Anda akan belajar cara **mengekstrak teks dari PNG** secara paralel, **mengonversi teks halaman yang dipindai** menjadi string bersih, dan **mematikan executor service** dengan benar sehingga aplikasi Anda keluar dengan mulus. Anda akan melihat mengapa pendekatan ini skalabel pada CPU multi‑core dan bagaimana Aspose OCR membuat implementasinya sederhana.

## Jawaban Cepat
- **Apa yang dilakukan fixed thread pool java?** Ia membuat sejumlah thread pekerja yang tetap dan menggunakan kembali thread yang sama untuk banyak tugas, menghindari overhead pembuatan dan penghancuran thread secara terus‑menerus.  
- **Seberapa cepat OCR dapat menjadi?** Pada mesin 8‑core, memproses 200 halaman PNG dapat berkurang dari ~15 menit (single‑threaded) menjadi kurang dari 3 menit dengan eksekusi paralel.  
- **Apakah saya memerlukan lisensi untuk Aspose OCR?** Versi percobaan berfungsi tanpa lisensi, tetapi lisensi komersial menghapus watermark evaluasi dan mengaktifkan dukungan bahasa penuh.  
- **Versi Java apa yang diperlukan?** Java 17 atau JDK terbaru apa saja; kode juga dapat dikompilasi pada Java 11 dengan sedikit penyesuaian sintaks.  
- **Bagaimana cara menghentikan thread dengan aman?** Panggil `shutdown()` pada executor, lalu `awaitTermination` untuk membiarkan tugas yang sedang berjalan selesai sebelum JVM keluar.

## Apa itu fixed thread pool java?
Sebuah **fixed thread pool java** adalah `ExecutorService` Java yang dibuat dengan `Executors.newFixedThreadPool(int)`. Ia mempertahankan jumlah thread yang konstan sesuai ukuran yang diberikan, menggunakan kembali thread tersebut untuk tugas `Runnable` atau `Callable` yang diajukan. Desain ini menghilangkan penalti kinerja akibat pembuatan thread dan menyediakan konsumsi memori yang dapat diprediksi, yang penting saat memproses ratusan gambar secara bersamaan.

## Mengapa menggunakan fixed thread pool java untuk OCR?
Aspose OCR dapat memproses hingga **30 bahasa** dan menangani **500 halaman per menit** pada server 8‑core tipikal. Dengan mencocokkan ukuran pool dengan jumlah prosesor logis, Anda memanfaatkan siklus CPU secara penuh, mencapai percepatan hampir linier tanpa membebani sistem. Dibandingkan dengan cached thread pool, fixed pool mencegah lonjakan “out‑of‑memory” yang terjadi ketika ribuan tugas pendek membuat thread baru.

## Apa yang Anda butuhkan
Anda akan membutuhkan lingkungan pengembangan Java, pustaka Aspose OCR, sebuah direktori berisi gambar PNG untuk diproses, dan pengetahuan dasar tentang konkruensi Java. JDK menyediakan kerangka kerja executor, sementara Aspose OCR menyediakan mesin OCR; bersama-sama keduanya memungkinkan ekstraksi teks secara paralel.

- **Java 17** (atau JDK terbaru apa saja) – contoh menggunakan kata kunci `var`, tetapi Anda dapat menggantinya dengan tipe eksplisit untuk rilis yang lebih lama.  
- **Aspose.OCR for Java** – dapatkan JAR dari Maven Central atau unduh versi percobaan dari Aspose.  
- Sebuah folder yang berisi file **PNG** yang ingin Anda proses (kwitansi yang dipindai, halaman buku, tangkapan layar, dll.).  
- Familiaritas dasar dengan konsep konkruensi Java (opsional tetapi membantu).

Itu saja yang Anda butuhkan—tanpa layanan eksternal, kontainer Docker, atau pustaka tambahan.

## Langkah 1: tambahkan dependensi aspose ocr & lisensi (opsional)

Pertama, pastikan JAR Aspose OCR berada di classpath Anda. Jika Anda menggunakan Maven, tambahkan:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Jika Anda tidak memiliki lisensi, pustaka berjalan dalam mode evaluasi; kode berfungsi dengan cara yang sama. Untuk memuat lisensi (disarankan untuk produksi), letakkan `Aspose.OCR.lic` di folder resources Anda dan gunakan:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Pro tip:** Simpan file lisensi di luar kontrol versi untuk menghindari paparan tidak sengaja.

## Langkah 2: buat instance `OcrEngine` yang thread‑safe

`OcrEngine` adalah kelas inti Aspose OCR. Ia **thread‑safe** ketika satu instance dibagikan di seluruh tugas, karena model bahasa yang mendasarinya dimuat sekali dan digunakan kembali.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Menggunakan kembali satu engine menghemat memori—bayangkan sebagai spesialis berat yang tetap berada di pekerjaan daripada mempekerjakan ahli baru untuk setiap halaman.

## Langkah 3: siapkan fixed thread pool java

`Executors.newFixedThreadPool(int)` membuat thread pool dengan jumlah thread tetap.  
Sekarang kita membuat pool yang akan mengeksekusi pekerjaan OCR secara paralel. Kami menyesuaikannya dengan jumlah prosesor logis sehingga setiap core mendapatkan pekerjaan tanpa oversubscribing.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Fixed pool memberikan penggunaan sumber daya yang deterministik, yang penting saat memproses batch besar gambar.

## Langkah 4: daftar file PNG yang ingin diproses (ekstrak teks dari PNG)

Kumpulkan jalur file yang ingin Anda OCR. Dalam produksi Anda mungkin memindai sebuah direktori atau kueri basis data; di sini kami hanya mencantumkan beberapa contoh.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Catatan:** Ekstensi `.png` diperlukan untuk deteksi format otomatis, tetapi file JPEG atau TIFF juga bekerja dengan baik dengan Aspose OCR.

## Langkah 5: kirim tugas OCR – pemrosesan OCR paralel

`Callable` adalah antarmuka fungsional yang mirip dengan `Runnable` tetapi dapat mengembalikan hasil dan melempar pengecualian yang diperiksa.  
Setiap gambar menjadi `Callable<String>` yang mengembalikan teks yang dikenali. Karena instance `OcrEngine` dibagikan, kita hanya perlu melewatkan jalur file ke dalam tugas.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

Membungkus pekerjaan dalam `Future` memungkinkan kami meluncurkan semua pekerjaan secara instan dan kemudian mengumpulkan hasil dalam urutan asli—sempurna untuk **mengonversi teks halaman yang dipindai** kembali menjadi satu dokumen.

## Langkah 6: ambil hasil dan tampilkan (konversi teks halaman yang dipindai)

`Future` mewakili hasil dari komputasi asynchronous.  
Sekarang kami menunggu setiap `Future` selesai dan mencetak output OCR. Pemanggilan `get()` hanya memblokir untuk tugas spesifik, bukan seluruh pool.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

Output konsol tipikal terlihat seperti:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Jika Anda lebih suka menulis hasil ke file, ganti `System.out.println` dengan `Files.writeString`.

## Langkah 7: matikan executor service dengan bersih

Ketika semua tugas selesai, Anda harus **mematikan executor service**; jika tidak, thread non‑daemon akan menjaga JVM tetap hidup dan dapat menyebabkan kebocoran memori.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

Pola `awaitTermination` memberi kesempatan pada pool untuk menyelesaikan pekerjaan yang sedang berlangsung sebelum memaksa shutdown—praktik terbaik untuk aplikasi Java yang berjalan lama.

## Masalah umum dan pemecahan masalah

- **Kesalahan out‑of‑memory** – Pastikan Anda menggunakan fixed pool yang berukuran sesuai jumlah core; cached pool dapat membuat ribuan thread saat memproses banyak file.  
- **Lisensi tidak ditemukan** – Verifikasi bahwa `Aspose.OCR.lic` berada di classpath dan jalur yang Anda berikan ke `License.load` sesuai dengan lokasi.  
- **Deteksi bahasa tidak tepat** – Atur `engine.getLanguage()` secara eksplisit jika deteksi bahasa default gagal untuk dokumen non‑English.  
- **File tidak ditemukan** – Gunakan jalur absolut atau periksa bahwa direktori kerja proses Java Anda mengarah ke folder yang berisi file PNG.

## Pertanyaan yang Sering Diajukan

**T: Bisakah saya menggunakan pendekatan ini dengan format gambar lain?**  
J: Ya. Aspose OCR secara otomatis mendeteksi file JPEG, TIFF, BMP, dan GIF; cukup ubah ekstensi file dalam daftar Anda.

**T: Berapa banyak thread yang harus saya alokasikan pada mesin 4‑core?**  
J: Aturan praktis yang baik adalah mencocokkan ukuran pool dengan jumlah prosesor logis—sehingga `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` membuat empat thread.

**T: Apakah Aspose OCR mendukung bahasa selain Inggris?**  
J: Tentu saja. Pustaka ini mendukung lebih dari 30 bahasa, termasuk Cina, Arab, dan Rusia, masing‑masing dengan model OCRnya sendiri.

**T: Apa yang terjadi jika satu tugas OCR melempar pengecualian?**  
J: Pengecualian dibungkus dalam `Future`. Saat Anda memanggil `future.get()`, ia akan melempar kembali `ExecutionException`. Tangani dengan blok try‑catch untuk mencatat file yang bermasalah dan melanjutkan pemrosesan.

**T: Apakah aman untuk menggunakan kembali `OcrEngine` yang sama di seluruh thread?**  
J: Ya, engine dirancang thread‑safe bila Anda menghindari mengubah konfigurasinya setelah penggunaan pertama. Buat engine sekali sebelum mengirimkan tugas.

## Kesimpulan

Dengan menggabungkan **fixed thread pool java** dengan `OcrEngine` thread‑safe milik Aspose OCR, Anda dapat secara dramatis mengurangi waktu yang diperlukan untuk mengekstrak teks dari koleksi PNG besar. Pola ini skalabel dengan jumlah core CPU, menjaga penggunaan memori tetap dapat diprediksi, dan memastikan shutdown yang bersih dari executor service. Silakan sesuaikan kode untuk menulis hasil ke file, mengintegrasikan dengan basis data, atau menghubungkan teks yang diekstrak ke pipeline NLP downstream.

---

**Terakhir diperbarui:** 2026-12-07  
**Diuji dengan:** Aspose.OCR 23.9 untuk Java  
**Author:** Aspose

## Tutorial Terkait

- [Buat Fixed Thread Pool Untuk OCR Paralel di Java](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [OCR Gambar Batch di Java Ekstrak Teks Dari File PNG Cepat](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Konversi Gambar ke Teks di Java Panduan Pemrosesan OCR Batch](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}