---
category: general
date: 2026-12-30
description: Perbaiki kesalahan OCR dengan cepat dengan menambahkan langkah OCR pasca‑proses
  di Python. Panduan ini menunjukkan skrip minimal yang memperbaiki kesalahan pembacaan
  umum.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: id
lastmod: 2026-12-30
og_description: Perbaiki kesalahan OCR dengan skrip Python singkat. Pelajari cara
  memproses hasil OCR untuk membersihkan kesalahan pembacaan dan meningkatkan akurasi.
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: Perbaiki kesalahan OCR dengan skrip OCR pasca‑proses di Python
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Correct OCR errors quickly by adding a post‑process OCR step in Python.
    This guide shows a minimal script that fixes common mis‑reads.
  headline: How to correct OCR errors using a post‑process OCR script
  type: TechArticle
- questions:
  - answer: Extend the processor to handle lowercase variants (`text.replace("0",
      "o")`, etc.) or use case‑insensitive regular expressions.
    question: What if the OCR output contains both uppercase and lowercase errors?
  - answer: The example uses English‑specific patterns. For other languages, adjust
      the replacement map and pass the appropriate `lang` setting when registering
      the processor.
    question: Does this approach work with non‑English languages?
  - answer: 'Write unit tests that feed known noisy strings into `ai.run_postprocessor`
      and assert the corrected output matches expectations. ```python def test_correction():
      input_text = "L0g0 1n 7h3 d4rk" expected = "LoGo In ThE dArk" assert ai.run_postprocessor(input_text)
      == expected ``` ## Full script for q'
    question: How can I test the post‑process OCR step automatically?
  type: FAQPage
tags:
- OCR
- Python
- text‑processing
title: Cara memperbaiki kesalahan OCR menggunakan skrip OCR pasca‑proses
url: /id/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memperbaiki kesalahan OCR menggunakan skrip OCR pasca‑proses

Jika Anda perlu memperbaiki kesalahan OCR, langkah pasca‑proses OCR yang kecil dapat mengubah teks yang berisik menjadi output yang bersih dan dapat dibaca. Tutorial ini memandu Anda melalui contoh lengkap Python yang secara otomatis mengganti kebingungan digit‑huruf yang umum.

Anda akan melihat cara memperoleh teks OCR mentah, membuat fungsi pasca‑proses OCR, mendaftarkannya dengan objek pembantu, dan menjalankan pemroses untuk mendapatkan teks yang telah diperbaiki. Pada akhir tutorial Anda dapat mengintegrasikan pola ini ke dalam pipeline OCR apa pun.

## Apa yang akan Anda bangun

* Sebuah `ocr_correction_processor` yang dapat digunakan kembali untuk memperbaiki pertukaran digit‑huruf yang umum.  
* Pendaftaran pemroses dengan pembantu `ai` sehingga dapat digunakan kembali di berbagai pemanggilan.  
* Eksekusi langkah pasca‑proses OCR pada string contoh, menghasilkan hasil yang telah dibersihkan.

### Prasyarat

* Python 3.7+ terpasang.  
* Sebuah pustaka OCR yang mengembalikan teks mentah (misalnya Tesseract, Azure OCR, Google Vision).  
* Objek pembantu `ai` dari proyek Anda – kode mengasumsikan objek tersebut menyediakan `set_post_processor` dan `run_postprocessor`.

Tidak ada paket eksternal yang diperlukan untuk logika koreksi itu sendiri.

## Langkah 1: Dapatkan teks OCR mentah yang perlu dikoreksi

Dalam aplikasi nyata mesin OCR mengembalikan string yang mungkin berisi campuran digit‑huruf seperti “0” untuk “O” atau “1” untuk “I”. Untuk demonstrasi kami menggunakan contoh yang ditulis secara langsung:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

Variabel `raw_text` mewakili hasil yang belum diproses yang biasanya Anda terima dari layanan OCR.

## Langkah 2: Definisikan fungsi pasca‑proses OCR

Inti solusi adalah fungsi kecil yang menggantikan kesalahan paling sering. Anda dapat memperluasnya nanti untuk menangani pola tambahan.

```python
def ocr_correction_processor(text, settings=None):
    """
    Post‑process OCR output to correct common digit‑letter confusions.

    Args:
        text (str): The raw OCR string.
        settings (dict, optional): Extra configuration (e.g., language).

    Returns:
        str: The corrected text.
    """
    # Replace zero with capital O and one with capital I.
    corrected = text.replace("0", "O").replace("1", "I")
    return corrected
```

**Mengapa ini berhasil:** Mesin OCR sering salah menafsirkan digit “0” sebagai huruf kapital “O” dan digit “1” sebagai huruf kapital “I”. Dengan menerapkan penggantian deterministik kami memulihkan huruf yang dimaksud tanpa memerlukan model bahasa lengkap.

## Langkah 3: Daftarkan fungsi pasca‑proses OCR dengan pembantu AI

Sebagian besar proyek menyediakan objek pembantu yang mengelola pipeline. Mendaftarkan fungsi memungkinkan kode lain memanggilnya melalui API terpadu.

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*Argumen `custom_settings` bersifat opsional; Anda dapat menyimpan petunjuk bahasa atau flag lain yang mungkin dibutuhkan pemroses di kemudian hari.*

## Langkah 4: Jalankan langkah pasca‑proses OCR pada hasil mentah

Sekarang panggil pemroses yang telah didaftarkan. Pembantu meneruskan teks mentah ke `ocr_correction_processor` dan mengembalikan versi yang telah dibersihkan.

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**Output yang diharapkan**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

Perhatikan bahwa setiap “1” menjadi “I” dan “0” berubah menjadi “O”, sementara sisanya tetap tidak berubah.

## Langkah 5: Perluas logika pasca‑proses OCR (opsional)

Kesalahan OCR di dunia nyata meliputi:

| Salah Baca | Penggantian |
|------------|-------------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (huruf L kecil) → `I` | `text.replace("l", "I")` |

Anda dapat menambahkan panggilan `replace` tambahan atau menggunakan ekspresi reguler untuk perbaikan berbasis pola:

```python
import re

def advanced_ocr_correction(text, settings=None):
    # Basic digit‑letter fixes
    text = text.replace("0", "O").replace("1", "I")
    # Replace isolated numbers that look like letters
    text = re.sub(r"\b5\b", "S", text)
    text = re.sub(r"\b8\b", "B", text)
    return text
```

Daftarkan `advanced_ocr_correction` dengan cara yang sama jika Anda memerlukan cakupan yang lebih luas.

## Pertanyaan umum dan pemecahan masalah

**T: Bagaimana jika output OCR berisi kesalahan huruf besar dan kecil?**  
J: Perluas pemroses untuk menangani varian huruf kecil (`text.replace("0", "o")`, dll.) atau gunakan ekspresi reguler yang tidak sensitif terhadap huruf besar/kecil.

**T: Apakah pendekatan ini bekerja dengan bahasa non‑Inggris?**  
J: Contoh ini menggunakan pola khusus bahasa Inggris. Untuk bahasa lain, sesuaikan peta penggantian dan berikan pengaturan `lang` yang tepat saat mendaftarkan pemroses.

**T: Bagaimana saya dapat menguji langkah pasca‑proses OCR secara otomatis?**  
J: Tulis unit test yang memberi string berisik yang diketahui ke `ai.run_postprocessor` dan pastikan output yang diperbaiki sesuai dengan harapan.

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## Skrip lengkap untuk salin‑tempel cepat

Berikut adalah contoh lengkap yang dapat dijalankan. Simpan sebagai `ocr_postprocess.py` dan jalankan dengan `python ocr_postprocess.py`.

```python
# ocr_postprocess.py

# -------------------------------------------------
# Step 1: Simulated raw OCR output
# -------------------------------------------------
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."

# -------------------------------------------------
# Step 2: Define the post‑process OCR function
# -------------------------------------------------
def ocr_correction_processor(text, settings=None):
    """
    Correct common OCR digit‑letter mis‑reads.
    """
    return text.replace("0", "O").replace("1", "I")

# -------------------------------------------------
# Step 3: Mock AI helper that manages processors
# -------------------------------------------------
class AIHelper:
    def __init__(self):
        self.processor = None
        self.settings = {}

    def set_post_processor(self, func, custom_settings=None):
        self.processor = func
        if custom_settings:
            self.settings.update(custom_settings)

    def run_postprocessor(self, text):
        if not self.processor:
            raise RuntimeError("No post‑process OCR function registered.")
        return self.processor(text, self.settings)

# Create an instance of the helper
ai = AIHelper()

# Register the processor
ai.set_post_processor(ocr_correction_processor, custom_settings={"lang": "en"})

# -------------------------------------------------
# Step 4: Execute the post‑process OCR step
# -------------------------------------------------
corrected_text = ai.run_postprocessor(raw_text)

# -------------------------------------------------
# Step 5: Show the result
# -------------------------------------------------
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

Menjalankan skrip akan mencetak string yang telah diperbaiki, memperlihatkan alur kerja **memperbaiki kesalahan OCR** yang lengkap.

## Kesimpulan

Anda kini memiliki pola siap pakai untuk memperbaiki kesalahan OCR dengan menambahkan tahap pasca‑proses OCR ke pipeline Anda. Contoh ini menunjukkan pendaftaran, eksekusi, dan cara mudah memperluas pola untuk tambahan kesalahan. Integrasikan potongan kode ini ke dalam proyek yang lebih besar, sesuaikan aturan penggantian dengan bahasa Anda, dan nikmati output OCR yang lebih bersih tanpa harus melatih ulang model secara mahal.

**Langkah selanjutnya**

* Jelajahi teknik **post process OCR** lainnya seperti pemeriksaan ejaan dengan `pyspellchecker`.  
* Gabungkan fungsi koreksi dengan filter kepercayaan untuk hanya mengedit karakter dengan kepercayaan rendah.  
* Ukur dampak pada tugas NLP downstream (misalnya ekstraksi entitas) untuk mengkuantifikasi manfaat memperbaiki kesalahan OCR.

Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang berhubungan erat dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang dapat dijalankan dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [How to fix OCR errors with a custom post‑processor in Python](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Fix OCR Errors in Python – Clean OCR Text Guide](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [How to use AsposeAI for OCR post‑processing in Python](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}