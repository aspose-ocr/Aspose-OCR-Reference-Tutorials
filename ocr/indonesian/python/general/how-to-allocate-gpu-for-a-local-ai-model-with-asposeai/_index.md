---
category: general
date: 2026-12-30
description: Pelajari cara mengalokasikan lapisan GPU, memuat model lokal, dan mengatur
  kuantisasi model int8 di AsposeAI. Panduan langkah demi langkah untuk konfigurasi
  model AI.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: id
lastmod: 2026-12-30
og_description: Cara mengalokasikan lapisan GPU, memuat model lokal, dan menerapkan
  kuantisasi int8 di AsposeAI. Ikuti panduan lengkap ini untuk konfigurasi model AI
  yang kuat.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: Cara mengalokasikan GPU untuk model AI lokal menggunakan AsposeAI
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  headline: How to allocate GPU for a local AI model with AsposeAI
  type: TechArticle
- description: Learn how to allocate GPU layers, load a local model, and set model
    quantization int8 in AsposeAI. Step‑by‑step guide for AI model configuration.
  name: How to allocate GPU for a local AI model with AsposeAI
  steps:
  - name: Explanation of each field
    text: '| Parameter | Purpose | Typical values | Tips | |-----------|---------|----------------|------|
      | **directory_model_path** | **specify model path** to a local folder containing
      `*.bin` and config files. | Absolute or relative path | Use an absolute path
      to avoid confusion when the script runs from a'
  - name: 1. GPU memory overflow
    text: 'If you see an error like `CUDA out of memory`, lower the `gpu_layers` value:'
  - name: 2. Missing tokenizer files
    text: When the local directory lacks tokenizer files, AsposeAI automatically downloads
      them from the Hugging Face repo identified by `hugging_face_repo_id`. Ensure
      you have internet access the first time you run the script.
  - name: 3. Switching quantization formats
    text: 'If `int8` quantization leads to unacceptable accuracy loss, switch to `float16`:'
  - name: 4. Running on CPU‑only machines
    text: 'Set `gpu_layers` to `0` to force a pure CPU execution:'
  - name: What’s next?
    text: '* Explore larger models and experiment with different `gpu_layers` values.
      * Try other quantization schemes (`float16`, `bfloat16`) for higher precision.
      * Integrate the `AsposeAI` engine into a web service using FastAPI or Flask.
      * Review AsposeAI’s advanced settings such as batch inference and str'
  type: HowTo
tags:
- AsposeAI
- GPU
- Model loading
- Quantization
title: Cara mengalokasikan GPU untuk model AI lokal dengan AsposeAI
url: /id/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengalokasikan GPU untuk model AI lokal dengan AsposeAI

Jika Anda perlu **how to allocate gpu** saat menjalankan model AI secara lokal, tutorial ini menunjukkan langkah‑langkah tepatnya. Anda akan belajar cara **load local model** file, **specify model path**, dan menerapkan **model quantization int8** menggunakan API konfigurasi AsposeAI.

Kami akan membahas contoh lengkap yang dapat dijalankan, menjelaskan mengapa setiap pengaturan penting, dan membahas jebakan umum seperti batas memori GPU serta fallback ke eksekusi CPU. Pada akhir panduan ini Anda akan memiliki instance `AsposeAI` yang sepenuhnya dikonfigurasi dan siap untuk inferensi.

## Prasyarat

* Python 3.9+ (contoh ini menggunakan sintaks Python standar)
* Paket Python AsposeAI terpasang (`pip install asposeai`)
* GPU yang kompatibel dengan dukungan CUDA (opsional tetapi disarankan untuk kecepatan)
* Direktori lokal yang berisi file model yang ingin Anda gunakan (misalnya, checkpoint Qwen2)

> **Pro tip:** Verifikasi GPU Anda terdeteksi dengan menjalankan `nvidia-smi` di terminal. Jika perintah gagal, skrip akan otomatis fallback ke CPU untuk lapisan yang tidak Anda alokasikan.

## Langkah 1: Impor kelas yang diperlukan

Langkah pertama adalah mengimpor `AsposeAIModelConfig` dan `AsposeAI`. Kelas‑kelas ini berada di modul `asposeai`.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*Mengapa ini penting:* Mengimpor kelas yang tepat memberi Anda akses ke objek konfigurasi yang mengontrol pemuatan model, alokasi GPU, dan kuantisasi.

## Langkah 2: Definisikan konfigurasi model AI

Di sini kami membuat instance `AsposeAIModelConfig`. Ini adalah inti dari proses **ai model configuration**. Setiap argumen langsung memetakan ke perilaku runtime.

```python
# Step 2: Define the AI model configuration
config = AsposeAIModelConfig(
    # 1️⃣ Specify the folder that holds the model files on disk
    directory_model_path="YOUR_DIRECTORY/qwen2",

    # 2️⃣ Identify the model on Hugging Face (used for metadata lookup)
    hugging_face_repo_id="openai/gpt2",

    # 3️⃣ Choose int8 quantization to shrink memory footprint
    hugging_face_quantization="int8",

    # 4️⃣ Allocate the first 20 transformer layers to the GPU
    gpu_layers=20
)
```

### Penjelasan setiap bidang

| Parameter | Tujuan | Nilai umum | Tips |
|-----------|--------|------------|------|
| **directory_model_path** | **specify model path** ke folder lokal yang berisi `*.bin` dan file konfigurasi. | Jalur absolut atau relatif | Gunakan jalur absolut untuk menghindari kebingungan ketika skrip dijalankan dari direktori kerja yang berbeda. |
| **hugging_face_repo_id** | Referensi ke repositori Hugging Face untuk metadata model. | `"openai/gpt2"`, `"meta-llama/Llama-2-7b"` | Bahkan saat memuat secara lokal, repo ID membantu AsposeAI mengambil file tokenizer jika tidak ada. |
| **hugging_face_quantization** | **model quantization int8** mengurangi ukuran model dan mempercepat inferensi pada perangkat keras terbatas. | `"int8"`, `"float16"` | `int8` menawarkan penggunaan memori terkecil tetapi mungkin sedikit memengaruhi akurasi. |
| **gpu_layers** | **how to allocate gpu** – jumlah lapisan transformer yang akan dijalankan di GPU. | `0` (hanya CPU) hingga total jumlah lapisan | Mulailah dengan jumlah yang wajar (mis., 10‑20) dan tingkatkan sampai Anda mencapai batas memori GPU. |

> **Mengapa mengalokasikan hanya sebagian model ke GPU?**  
> Membagi model memungkinkan Anda menjalankan model besar pada GPU dengan VRAM terbatas. Lapisan yang tersisa tetap di CPU, mencegah crash karena kehabisan memori.

## Langkah 3: Inisialisasi mesin AsposeAI

Dengan konfigurasi siap, buat instance mesin `AsposeAI`. Langkah ini **load local model** file berdasarkan jalur yang Anda berikan.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

Ketika `AsposeAI` dibuat, ia:

1. Memverifikasi keberadaan `directory_model_path`.
2. Mengunduh file tokenizer yang hilang dari Hugging Face.
3. Menerapkan kuantisasi `int8` pada bobot model.
4. Memindahkan blok transformer pertama `gpu_layers` ke GPU (jika GPU terdeteksi).

Jika ada langkah yang gagal, AsposeAI akan mengeluarkan exception yang deskriptif, memudahkan proses debugging.

## Langkah 4: Verifikasi konfigurasi (opsional tetapi disarankan)

Mencetak konfigurasi membantu Anda memastikan alokasi GPU berhasil dan file model berada di lokasi yang tepat.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**Output yang diharapkan**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

Jika `ai.device.type` menunjukkan `cpu`, berarti tidak ada GPU yang terdeteksi atau jumlah lapisan yang diminta melebihi VRAM yang tersedia. Kurangi `gpu_layers` dan coba lagi.

## Langkah 5: Jalankan tes inferensi cepat

Sekarang mesin sudah siap, Anda dapat menjalankan prompt singkat untuk memastikan model berfungsi.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

Pemanggilan `generate` menggunakan lapisan yang dipercepat GPU terlebih dahulu, kemudian fallback ke CPU untuk lapisan yang tersisa, memberikan keseimbangan antara kecepatan dan akurasi.

## Menangani kasus tepi umum

### 1. Overflow memori GPU

Jika Anda melihat error seperti `CUDA out of memory`, turunkan nilai `gpu_layers`:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. File tokenizer hilang

Ketika direktori lokal tidak memiliki file tokenizer, AsposeAI secara otomatis mengunduhnya dari repositori Hugging Face yang diidentifikasi oleh `hugging_face_repo_id`. Pastikan Anda memiliki akses internet pada kali pertama menjalankan skrip.

### 3. Mengganti format kuantisasi

Jika kuantisasi `int8` menyebabkan penurunan akurasi yang tidak dapat diterima, beralih ke `float16`:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` menggunakan lebih banyak memori tetapi mempertahankan lebih banyak presisi model asli.

### 4. Menjalankan pada mesin hanya CPU

Setel `gpu_layers` ke `0` untuk memaksa eksekusi murni CPU:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

Sisa alur kerja tetap tidak berubah.

## Contoh lengkap yang dapat dijalankan

Berikut adalah skrip lengkap yang dapat Anda salin‑tempel ke dalam file bernama `run_asposeai.py`. Ganti `YOUR_DIRECTORY/qwen2` dengan jalur sebenarnya ke file model Anda.

```python
# run_asposeai.py
# Complete example: allocate GPU, load a local model, and use int8 quantization.

from asposeai import AsposeAIModelConfig, AsposeAI

# -------------------------------------------------
# 1️⃣ Define the configuration
# -------------------------------------------------
config = AsposeAIModelConfig(
    directory_model_path="YOUR_DIRECTORY/qwen2",   # Local folder with model binaries
    hugging_face_repo_id="openai/gpt2",           # Repo ID for tokenizer metadata
    hugging_face_quantization="int8",             # Apply int8 quantization
    gpu_layers=20                                 # Allocate first 20 layers to GPU
)

# -------------------------------------------------
# 2️⃣ Create the AI engine
# -------------------------------------------------
ai = AsposeAI(config)

# -------------------------------------------------
# 3️⃣ Verify the setup (optional)
# -------------------------------------------------
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)

# -------------------------------------------------
# 4️⃣ Test inference
# -------------------------------------------------
prompt = "Why does allocating GPU layers speed up model inference?"
response = ai.generate(prompt, max_tokens=60)

print("\nAI response:")
print(response)
```

Jalankan skrip:

```bash
python run_asposeai.py
```

Anda akan melihat ringkasan konfigurasi diikuti oleh jawaban singkat yang dihasilkan AI.

## Kesimpulan

Panduan ini menunjukkan **how to allocate gpu** sumber daya saat mengonfigurasi model AsposeAI, cara **load local model** file, **specify model path**, dan menerapkan **model quantization int8**. Dengan menyesuaikan `gpu_layers` dan `hugging_face_quantization`, Anda dapat menyetel keseimbangan antara kecepatan, penggunaan memori, dan akurasi sesuai perangkat keras Anda.

### Apa selanjutnya?

* Jelajahi model yang lebih besar dan bereksperimen dengan nilai `gpu_layers` yang berbeda.
* Coba skema kuantisasi lain (`float16`, `bfloat16`) untuk presisi lebih tinggi.
* Integrasikan mesin `AsposeAI` ke dalam layanan web menggunakan FastAPI atau Flask.
* Tinjau pengaturan lanjutan AsposeAI seperti inferensi batch dan output streaming.

Silakan sesuaikan contoh ini dengan proyek Anda sendiri, dan selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Buat Konfigurasi Model AsposeAI – Panduan Langkah‑per‑Langkah](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Setel Direktori Model di AsposeAI – Panduan Lengkap](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Jalankan model di GPU dengan Aspose OCR – Panduan Langkah‑per‑Langkah](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}