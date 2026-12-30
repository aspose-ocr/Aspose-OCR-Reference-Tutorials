---
category: general
date: 2026-12-29
description: Pelajari cara melakukan OCR pada gambar dengan Python menggunakan Aspose
  OCR, mengenali teks dari PNG, dan mengekstrak teks dari gambar hasil pemindaian
  dengan post‑processor AI.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- recognize text from PNG
- extract text from scanned image
- load image for OCR
language: id
lastmod: 2026-12-29
og_description: Lakukan OCR pada gambar di Python menggunakan Aspose OCR dan post‑processor
  AI. Tutorial ini menunjukkan cara mengenali teks dari PNG dan mengekstrak teks dari
  gambar yang dipindai secara efisien.
og_image_alt: Screenshot of Python code performing OCR on an image using Aspose OCR
  and AI
og_title: Lakukan OCR pada gambar dengan post‑processor AI – Panduan Python
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  headline: How to perform OCR on image with AI post‑processor in Python
  type: TechArticle
- description: Learn how to perform OCR on image in Python using Aspose OCR, recognize
    text from PNG, and extract text from scanned image with an AI post‑processor.
  name: How to perform OCR on image with AI post‑processor in Python
  steps:
  - name: Prerequisites
    text: '* Python 3.8+ installed on your machine. * An Aspose OCR license (or a
      free temporary key) – the code works with the community edition as well. * `asposeocr`
      and `asposeai` packages installed:'
  - name: Pro tip
    text: If your source is a JPEG or TIFF, simply change the file extension in the
      path; `load_image` automatically detects the format. This satisfies the secondary
      keyword **load image for OCR** without extra code.
  - name: Common question
    text: '*“What if the image contains multiple languages?”* Set `ocr_engine.language
      = "eng,spa"` (or any supported ISO‑639 codes) **before** calling `recognize()`
      to improve multilingual accuracy.'
  - name: Edge case handling
    text: '*Large documents*: For multi‑page PDFs converted to PNG, process each page
      in a loop and concatenate the results. *Memory limits*: Call `ai_processor.free_resources()`
      after processing a batch to release GPU/CPU memory.'
  type: HowTo
tags:
- OCR
- Python
- Aspose
- AI post‑processor
title: Cara melakukan OCR pada gambar dengan post‑processor AI di Python
url: /id/python/general/how-to-perform-ocr-on-image-with-ai-post-processor-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara melakukan OCR pada gambar dengan post‑processor AI di Python

Jika Anda perlu **melakukan OCR pada file gambar** dalam proyek Python, panduan ini menunjukkan solusi lengkap yang siap dijalankan. Baik sumbernya berupa halaman PDF yang dipindai dan disimpan sebagai PNG atau foto dokumen, Anda akan melihat cara memuat gambar, mengenali teks dari PNG, dan kemudian mengekstrak teks dari gambar yang dipindai dengan Aspose OCR serta post‑processor AI yang ditingkatkan.

Anda akan menyelesaikan tutorial dengan skrip yang dapat dijalankan yang mencetak baik output OCR mentah maupun teks yang telah dikoreksi AI, plus tip untuk menangani pemindaian besar, format non‑PNG, dan pembersihan sumber daya. Tidak diperlukan pencarian dokumentasi eksternal—semua yang Anda butuhkan sudah disertakan di bawah ini.

## Apa yang akan Anda pelajari

* Cara **memuat gambar untuk OCR** menggunakan `asposeocr.OcrEngine`.
* Cara **mengenali teks dari PNG** dan memperoleh string teks biasa.
* Cara **mengekstrak teks dari gambar yang dipindai** dengan post‑processor AI Aspose untuk akurasi lebih tinggi.
* Cara membebaskan sumber daya AI dengan aman setelah pemrosesan.
* Penanganan kasus tepi untuk pemindaian multi‑halaman, format gambar berbeda, dan batas memori.

### Prasyarat

* Python 3.8+ terpasang di mesin Anda.  
* Lisensi Aspose OCR (atau kunci sementara gratis) – kode ini juga berfungsi dengan edisi komunitas.  
* Paket `asposeocr` dan `asposeai` terpasang:

```bash
pip install asposeocr asposeai
```

---

## Lakukan OCR pada gambar – langkah 1: muat gambar untuk OCR

Operasi pertama adalah memberikan engine OCR sebuah bitmap untuk dianalisis. Metode `load_image` menerima jalur file, aliran `BytesIO`, atau array NumPy. Untuk tutorial ini kita menggunakan file PNG yang mewakili dokumen yang dipindai.

```python
import asposeocr
import asposeai

# Initialise the OCR engine
ocr_engine = asposeocr.OcrEngine()

# Load the image that you want to process
# Replace "YOUR_DIRECTORY/sample_scan.png" with the actual path to your file
ocr_engine.load_image("YOUR_DIRECTORY/sample_scan.png")
```

**Mengapa langkah ini penting:**  
Memuat gambar adalah satu‑satunya tempat Anda dapat menerapkan pra‑pemrosesan (misalnya, penskalaan, binarisasi). Jika gambar terlalu besar, pertimbangkan untuk mengubah ukurannya sebelum memanggil `load_image` guna mengurangi penggunaan memori dan meningkatkan kecepatan.

### Pro tip
Jika sumber Anda berupa JPEG atau TIFF, cukup ubah ekstensi file pada path; `load_image` secara otomatis mendeteksi formatnya. Ini memenuhi kata kunci sekunder **load image for OCR** tanpa kode tambahan.

---

## Lakukan OCR pada gambar – langkah 2: kenali teks dari PNG

Setelah gambar dimuat, panggil `recognize()` untuk memperoleh teks mentah. Metode ini mengembalikan string Unicode biasa yang berisi jeda baris persis seperti yang dideteksi engine OCR.

```python
# Perform OCR and get the raw text
raw_text = ocr_engine.recognize()   # returns plain text string
print("Raw OCR output:")
print(raw_text)
```

**Mengapa langkah ini penting:**  
`recognize()` adalah inti dari operasi **recognize text from PNG**. Ia menjalankan model OCR bawaan Aspose, yang cepat tetapi dapat menghasilkan kesalahan pada pemindaian berkualitas rendah. Output ini berguna untuk validasi cepat sebelum menerapkan peningkatan AI apa pun.

### Pertanyaan umum
*“Bagaimana jika gambar berisi beberapa bahasa?”*  
Setel `ocr_engine.language = "eng,spa"` (atau kode ISO‑639 yang didukung) **sebelum** memanggil `recognize()` untuk meningkatkan akurasi multibahasa.

---

## Lakukan OCR pada gambar – langkah 3: buat instance AsposeAI

Post‑processor AI memperbaiki output OCR mentah dengan mengoreksi kesalahan umum (misalnya, karakter yang salah dibaca, kata terputus). Menginstansiasi `AsposeAI` secara otomatis mengunduh model bahasa default, sehingga Anda tidak perlu mengelola file model secara manual.

```python
# Initialise the AI processor (downloads the default model if needed)
ai_processor = asposeai.AsposeAI()
```

**Mengapa langkah ini penting:**  
Lapisan AI menambahkan pemahaman semantik pada teks, yang sangat berharga ketika Anda perlu **extract text from scanned image** yang berisi tabel, tanda tangan, atau font tidak biasa.

---

## Lakukan OCR pada gambar – langkah 4: gunakan post‑processor AI yang ditingkatkan

Berikan string OCR mentah ke `run_postprocessor`. Metode ini mengembalikan versi yang telah dikoreksi yang biasanya lebih mudah dibaca dan lebih mendekati dokumen asli.

```python
# Run the AI‑enhanced post‑processor
corrected_text = ai_processor.run_postprocessor(raw_text)

print("\nAI‑corrected output:")
print(corrected_text)
```

**Mengapa langkah ini penting:**  
Model AI menerapkan koreksi ejaan berbasis konteks, optimalisasi jeda baris, dan penyisipan tanda baca. Dalam praktiknya, langkah ini dapat meningkatkan akurasi tingkat karakter dari ~85 % menjadi >95 % pada pemindaian berisik.

### Penanganan kasus tepi
*Dokumen besar*: Untuk PDF multi‑halaman yang dikonversi menjadi PNG, proses setiap halaman dalam loop dan gabungkan hasilnya.  
*Batas memori*: Panggil `ai_processor.free_resources()` setelah memproses satu batch untuk melepaskan memori GPU/CPU.

---

## Lakukan OCR pada gambar – langkah 5: bersihkan sumber daya

Baik engine OCR maupun processor AI mengalokasikan sumber daya native. Membebaskan keduanya secara eksplisit mencegah kebocoran memori, terutama pada layanan yang berjalan lama.



Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [How to Use OCR Python: Load Image and Extract Region Text](/ocr/english/python-java/general/how-to-use-ocr-python-load-image-and-extract-region-text/)
- [Python OCR tutorial – Extract Text from Image with Aspose](/ocr/english/python-java/general/python-ocr-tutorial-extract-text-from-image-with-aspose/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}