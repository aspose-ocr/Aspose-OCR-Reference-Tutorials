---
category: general
date: 2026-12-07
description: Buat PDF yang dapat dicari dari PDF yang dipindai menggunakan Aspose
  OCR dalam Java. Pelajari cara mengonversi PDF yang dipindai, mengompres gambar PDF,
  dan mengenali OCR PDF secara efisien.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Buat PDF yang dapat dicari dari PDF yang dipindai menggunakan Aspose
  OCR dalam Java. Panduan langkah demi langkah ini menunjukkan cara mengonversi PDF
  yang dipindai, mengompres gambar, dan mengenali OCR dengan data kinerja yang terkuantifikasi.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Buat PDF yang dapat dicari dalam Java – konversi PDF yang dipindai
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
title: Buat PDF yang dapat dicari – Panduan Java untuk mengonversi PDF yang dipindai
url: /id/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat PDF yang Dapat Dicari – Panduan Java untuk Mengonversi PDF yang Dipindai

Pernah perlu **create searchable PDF** dari tumpukan dokumen yang dipindai? Itu masalah umum—PDF Anda terlihat baik, tetapi Anda tidak dapat menekan *Ctrl + F* untuk menemukan apa pun. Kabar baik? Dengan beberapa baris Java dan Aspose OCR Anda dapat mengubah PDF yang hanya berisi gambar menjadi file yang sepenuhnya dapat dicari, **convert scanned PDF** ke teks, dan bahkan memperkecil hasilnya dengan **compressing PDF images**.  

Dalam tutorial ini kami akan membahas contoh lengkap yang dapat dijalankan, menjelaskan mengapa setiap pengaturan penting, dan menunjukkan cara menyesuaikan proses untuk kasus tepi seperti pemindaian multi‑halaman atau gambar beresolusi rendah. Pada akhir tutorial Anda akan memiliki potongan kode yang solid dan siap produksi yang **recognize pdf ocr** secara andal serta menghasilkan dokumen yang dapat dicari dengan rapi.

---

## Jawaban Cepat
- **Apa kelas utama untuk OCR di Aspose?** `OcrEngine` melakukan semua pekerjaan pengenalan.  
- **Apakah saya dapat mempertahankan gambar hasil pemindaian asli dalam output?** Ya—set `setEmbedOriginalImages(true)`.  
- **DPI mana yang memberikan keseimbangan terbaik antara kualitas dan ukuran?** 300 dpi direkomendasikan untuk kebanyakan arsip hukum.  
- **Bagaimana cara mengurangi ukuran akhir PDF?** Aktifkan `setCompressImages(true)` untuk kompresi PNG tanpa kehilangan.  
- **Apakah saya memerlukan lisensi untuk penggunaan produksi?** Lisensi komersial diperlukan; percobaan gratis dapat digunakan untuk evaluasi.

---

## Apa itu create searchable PDF?
Proses **create searchable PDF** menambahkan lapisan teks tak terlihat ke PDF yang hanya berisi gambar sehingga isinya menjadi dapat dicari dan dapat dipilih. Hal ini dicapai dengan menjalankan OCR pada setiap halaman, mengekstrak teks Unicode, dan menyematkan teks tersebut di bawah bitmap asli.

---

## Mengapa menggunakan Aspose OCR untuk Java?
Aspose OCR mendukung **50+ bahasa**, dapat memproses **hingga 500 halaman per menit** pada server standar 3.2 GHz, dan menyediakan kompresi gambar PDF bawaan. Kemampuan terukur ini menjadikannya pilihan yang dapat diandalkan untuk proyek digitalisasi dokumen berskala besar di mana kecepatan dan akurasi sangat penting.

---

## Apa yang Anda butuhkan

- **Java 17** (atau JDK terbaru apa pun; API bersifat agnostik terhadap JDK)  
- **Aspose.OCR for Java** library – dapatkan dari Maven Central (`com.aspose:aspose-ocr`)  
- PDF yang dipindai (hanya gambar) yang ingin Anda jadikan dapat dicari  
- IDE atau editor teks yang Anda nyaman gunakan (IntelliJ, VS Code, Eclipse…)  

Tidak ada kerangka kerja berat, tidak ada layanan eksternal—hanya Java murni dan satu JAR pihak ketiga.

---

![create searchable pdf example](placeholder-image.png "Illustration of a searchable PDF created from a scanned document")

[create searchable pdf example](placeholder-image.png "Illustration of a searchable PDF created from a scanned document")

*Image alt text:* **create searchable pdf** illustration showing before‑and‑after of a scanned PDF turned into searchable text.

---

## Langkah 1 – inisialisasi mesin OCR

`OcrEngine` adalah kelas inti Aspose.OCR yang melakukan pengenalan karakter optik pada gambar dan PDF.  
Hal pertama yang harus Anda lakukan adalah membuat instance `OcrEngine`. Anggaplah itu sebagai otak yang akan menganalisis setiap bitmap di dalam PDF dan menghasilkan karakter Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

**Pro tip:** Jika Anda berencana memproses banyak PDF secara berurutan, gunakan kembali `OcrEngine` yang sama daripada membuat yang baru setiap kali. Ini menghemat beberapa milidetik dan mengurangi beban memori.

---

## Langkah 2 – konfigurasikan opsi OCR khusus PDF

Aspose memungkinkan Anda menyesuaikan secara detail bagaimana PDF output dibangun. Tiga pengaturan di bawah ini paling berpengaruh untuk **compress pdf images** sambil mempertahankan kemampuan pencarian.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi adalah titik optimal; nilai lebih rendah mempercepat proses tetapi dapat melewatkan font kecil.  
- **CompressImages** – mengaktifkan kompresi PNG tanpa kehilangan di balik layar; PDF yang dapat dicari tetap tajam namun lebih ringan.  
- **EmbedOriginalImages** – tanpa flag ini mesin akan membuang raster asli, meninggalkan hanya teks tak terlihat. Menyimpan gambar memastikan PDF terlihat persis seperti hasil pemindaian, yang banyak tim kepatuhan minta.

---

## Langkah 3 – muat PDF yang dipindai ke dalam `OcrInput`

`OcrInput` adalah pembungkus yang memungkinkan Aspose membaca satu atau lebih file sumber (PDF, PNG, JPEG) sebagai satu pekerjaan OCR.  
Aspose membaca file sumber melalui pembungkus `OcrInput`. Anda dapat menambahkan beberapa file, tetapi untuk demo ini kami fokus pada satu **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

**Mengapa tidak langsung melewatkan `File`?** Menggunakan `OcrInput` memberi Anda fleksibilitas untuk menggabungkan beberapa PDF atau bahkan mencampur file gambar (PNG, JPEG) sebelum OCR. Ini adalah pola yang direkomendasikan ketika Anda **convert scanned pdf** yang mungkin terbagi di beberapa sumber.

---

## Langkah 4 – lakukan OCR dan dapatkan PDF yang dapat dicari sebagai array byte

Metode `recognize` mengembalikan array byte yang berisi PDF yang baru dibuat.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Jika Anda membutuhkan teks mentah untuk keperluan lain (mis., pengindeksan), Anda juga dapat memanggil `ocrEngine.recognize(ocrInput)` yang mengembalikan `String`. Tetapi untuk tujuan **create searchable pdf**, array byte adalah yang akan Anda tulis ke disk.

---

## Langkah 5 – simpan PDF yang dapat dicari ke disk

NIO Java memudahkan penulisan array byte menjadi satu baris kode.  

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

Saat Anda membuka `searchable_output.pdf` di Adobe Acrobat atau penampil modern lainnya, Anda akan melihat bahwa kini Anda dapat memilih, menyalin, dan mencari teks—tepat seperti yang dijanjikan oleh transformasi **image pdf to text**.

---

## Opsional: konversi PDF yang dipindai ke teks biasa

Kadang-kadang Anda hanya membutuhkan teks biasa yang diekstrak, bukan PDF baru. Anda dapat menggunakan kembali mesin yang sama:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Potongan kode ini menunjukkan betapa mudahnya **recognize pdf ocr** untuk pemrosesan lanjutan seperti mengisi indeks pencarian atau melakukan analisis bahasa alami.

---

## Bagaimana saya dapat lebih mengompres gambar PDF untuk file yang lebih kecil?

Untuk mencapai ukuran file yang lebih kecil, pertama aktifkan flag kompresi gambar bawaan, lalu pertimbangkan down‑sampling gambar sumber sebelum OCR. Mengurangi DPI dari 300 ke 150 memotong data raster kira-kira setengahnya sambil tetap menjaga kebanyakan teks dapat dibaca. Setelah OCR, Anda juga dapat menerapkan kompresi tingkat PDF tambahan seperti optimisasi aliran objek. Uji berbagai pengaturan DPI pada sampel representatif untuk menemukan titik optimal antara ukuran dan akurasi pengenalan.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Menurunkan DPI akan memotong ukuran file kira-kira setengahnya, tetapi uji keterbacaan—beberapa font menjadi tidak terbaca di bawah 150 dpi. Trade‑off antara **compress pdf images** dan akurasi OCR adalah hal yang akan Anda putuskan berdasarkan batasan penyimpanan Anda.

---

## Penjelasan pengaturan Recognize PDF OCR

| Pengaturan                | Pengaruh pada output                         | Kasus penggunaan umum                                   |
|---------------------------|----------------------------------------------|----------------------------------------------------------|
| `setOutputDpi(int)`       | Mengontrol resolusi raster output OCR         | Arsip berkualitas tinggi (300 dpi) vs. PDF web ringan (150 dpi) |
| `setCompressImages`       | Mengaktifkan kompresi PNG                     | Saat Anda perlu mengirim PDF via email atau menyimpannya di cloud |
| `setEmbedOriginalImages`  | Menjaga scan asli tetap terlihat              | Dokumen hukum atau kepatuhan yang harus mempertahankan tampilan asli |
| `setLanguage` (optional)  | Memaksa model bahasa (mis., "eng")            | Korpora multibahasa di mana deteksi otomatis default dapat salah |

---

## Image PDF to text – jebakan umum dan cara menghindarinya

1. **Pemindaian beresolusi rendah** – akurasi OCR turun tajam di bawah 150 dpi. Upsample sumber sebelum memberi ke Aspose, atau minta DPI lebih tinggi dari pemindai.  
2. **Halaman terrotasi** – Jika halaman dipindai miring, aktifkan auto‑rotate: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDF terenkripsi** – Mesin tidak dapat membaca file yang dilindungi kata sandi; dekripsi terlebih dahulu menggunakan `PdfDocument` dari Aspose.PDF.  
4. **Raster dan teks campuran** – Beberapa PDF sudah mengandung lapisan teks tersembunyi. Menjalankan OCR lagi dapat menduplikasi teks. Gunakan `PdfOcrOptions.setSkipExistingText(true);` untuk mempertahankan lapisan asli.  

Menangani masalah ini memastikan alur kerja **create searchable pdf** Anda kuat di seluruh koleksi dokumen dunia nyata.

---

## Pertanyaan yang sering diajukan

**Q: Bisakah saya menjalankannya di server Linux tanpa tampilan?**  
A: Ya. Aspose.OCR untuk Java tidak memiliki ketergantungan UI dan berfungsi sepenuhnya dalam mode headless.

**Q: Apakah perpustakaan ini mendukung bahasa selain Inggris?**  
A: Ia mendukung lebih dari 50 bahasa, termasuk Prancis, Jerman, Cina, dan Arab. Atur bahasa melalui `ocrEngine.setLanguage("eng")` atau kode ISO yang sesuai.

**Q: Seberapa besar PDF yang dapat saya proses sekaligus?**  
A: Aspose.OCR dapat menangani PDF hingga 2 GB; untuk file yang lebih besar, bagi dokumen menjadi potongan lebih kecil sebelum OCR.

**Q: Apakah kualitas gambar asli akan tetap terjaga setelah kompresi?**  
A: Mengaktifkan `setCompressImages(true)` menerapkan kompresi PNG tanpa kehilangan, sehingga kualitas visual tetap identik sementara ukuran file berkurang 30‑40 %.

**Q: Apakah saya memerlukan lisensi untuk pengujian pengembangan?**  
A: Lisensi evaluasi gratis sudah cukup untuk pengujian; lisensi komersial diperlukan untuk penerapan produksi.

---

---

**Terakhir Diperbarui:** 2026-12-07  
**Diuji Dengan:** Aspose.OCR for Java 24.11  
**Penulis:** Aspose

## Tutorial Terkait

- [Ekstrak dan Kenali Teks PDF Menggunakan Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [Kompres Gambar PDF dengan Java Panduan OCR Batch Penuh ke PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Buat Mesin OCR Java Kenali Teks dari Gambar Besar](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}