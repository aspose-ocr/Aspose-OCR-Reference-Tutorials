---
category: general
date: 2026-12-30
description: Tìm hiểu cách phân bổ các lớp GPU, tải mô hình cục bộ và thiết lập lượng
  tử hoá mô hình int8 trong AsposeAI. Hướng dẫn từng bước cho việc cấu hình mô hình
  AI.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to allocate gpu
- load local model
- ai model configuration
- specify model path
- model quantization int8
language: vi
lastmod: 2026-12-30
og_description: Cách phân bổ các lớp GPU, tải mô hình cục bộ và áp dụng lượng tử int8
  trong AsposeAI. Hãy theo dõi hướng dẫn đầy đủ này để cấu hình mô hình AI mạnh mẽ.
og_image_alt: Diagram showing GPU layer allocation for a local AI model in AspiseAI
og_title: Cách phân bổ GPU cho mô hình AI cục bộ sử dụng AsposeAI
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
title: Cách phân bổ GPU cho mô hình AI cục bộ với AsposeAI
url: /vi/python/general/how-to-allocate-gpu-for-a-local-ai-model-with-asposeai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách phân bổ GPU cho mô hình AI cục bộ với AsposeAI

Nếu bạn cần **cách phân bổ gpu** khi chạy mô hình AI cục bộ, hướng dẫn này sẽ chỉ cho bạn các bước chính xác. Bạn sẽ học cách **tải mô hình cục bộ** các tệp, **chỉ định đường dẫn mô hình**, và áp dụng **model quantization int8** bằng API cấu hình của AsposeAI.

Chúng tôi sẽ đi qua một ví dụ hoàn chỉnh, có thể chạy được, giải thích tại sao mỗi thiết lập lại quan trọng, và đề cập đến các lỗi thường gặp như giới hạn bộ nhớ GPU và chuyển sang thực thi trên CPU. Khi kết thúc hướng dẫn này, bạn sẽ có một instance `AsposeAI` được cấu hình đầy đủ, sẵn sàng cho việc suy luận.

## Các điều kiện tiên quyết

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* Python 3.9+ (ví dụ sử dụng cú pháp Python chuẩn)
* Gói AsposeAI cho Python đã được cài đặt (`pip install asposeai`)
* Một GPU tương thích có hỗ trợ CUDA (không bắt buộc nhưng khuyến nghị để tăng tốc)
* Thư mục cục bộ chứa các tệp mô hình bạn muốn sử dụng (ví dụ: checkpoint Qwen2)

> **Mẹo chuyên nghiệp:** Kiểm tra GPU của bạn có được nhận diện bằng cách chạy `nvidia-smi` trong terminal. Nếu lệnh này thất bại, script sẽ tự động chuyển sang CPU cho các lớp bạn không phân bổ.

## Bước 1: Nhập các lớp cần thiết

Bước đầu tiên là nhập `AsposeAIModelConfig` và `AsposeAI`. Các lớp này nằm trong module `asposeai`.

```python
# Import AsposeAI classes
from asposeai import AsposeAIModelConfig, AsposeAI
```

*Lý do quan trọng:* Nhập đúng các lớp sẽ cho phép bạn truy cập vào đối tượng cấu hình, nơi kiểm soát việc tải mô hình, phân bổ GPU và quantization.

## Bước 2: Định nghĩa cấu hình mô hình AI

Ở đây chúng ta tạo một thể hiện `AsposeAIModelConfig`. Đây là trung tâm của quá trình **cấu hình mô hình AI**. Mỗi đối số sẽ ánh xạ trực tiếp tới hành vi thời gian chạy.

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

### Giải thích từng trường

| Tham số | Mục đích | Giá trị thường gặp | Mẹo |
|-----------|---------|----------------|------|
| **directory_model_path** | **chỉ định đường dẫn mô hình** tới thư mục cục bộ chứa các tệp `*.bin` và cấu hình. | Đường dẫn tuyệt đối hoặc tương đối | Sử dụng đường dẫn tuyệt đối để tránh nhầm lẫn khi script chạy từ thư mục làm việc khác. |
| **hugging_face_repo_id** | Tham chiếu tới repository trên Hugging Face để lấy siêu dữ liệu mô hình. | `"openai/gpt2"`, `"meta-llama/Llama-2-7b"` | Ngay cả khi tải mô hình cục bộ, repo ID vẫn giúp AsposeAI tải các tệp tokenizer nếu chúng thiếu. |
| **hugging_face_quantization** | **model quantization int8** giảm kích thước mô hình và tăng tốc suy luận trên phần cứng hạn chế. | `"int8"`, `"float16"` | `int8` mang lại mức sử dụng bộ nhớ thấp nhất nhưng có thể ảnh hưởng nhẹ đến độ chính xác. |
| **gpu_layers** | **cách phân bổ gpu** – số lượng lớp transformer sẽ chạy trên GPU. | `0` (chỉ CPU) tới tổng số lớp | Bắt đầu với số lượng vừa phải (ví dụ: 10‑20) và tăng dần cho đến khi gặp giới hạn bộ nhớ GPU. |

> **Tại sao chỉ phân bổ một phần mô hình lên GPU?**  
> Việc chia mô hình cho phép bạn chạy các mô hình lớn trên GPU có VRAM hạn chế. Các lớp còn lại sẽ ở trên CPU, ngăn ngừa lỗi hết bộ nhớ.

## Bước 3: Khởi tạo engine AsposeAI

Khi cấu hình đã sẵn sàng, tạo một instance của engine `AsposeAI`. Bước này **tải mô hình cục bộ** các tệp dựa trên đường dẫn bạn cung cấp.

```python
# Step 3: Initialize the Aspose AI engine with the configuration
ai = AsposeAI(config)
```

Khi `AsposeAI` được tạo, nó sẽ:

1. Kiểm tra sự tồn tại của `directory_model_path`.
2. Tải xuống bất kỳ tệp tokenizer nào còn thiếu từ Hugging Face.
3. Áp dụng quantization `int8` cho trọng số mô hình.
4. Di chuyển `gpu_layers` khối transformer đầu tiên lên GPU (nếu phát hiện GPU).

Nếu bất kỳ bước nào thất bại, AsposeAI sẽ ném ra một ngoại lệ mô tả chi tiết, giúp việc gỡ lỗi trở nên dễ dàng.

## Bước 4: Xác minh cấu hình (tùy chọn nhưng nên làm)

In ra cấu hình giúp bạn xác nhận việc phân bổ GPU đã thành công và các tệp mô hình được đặt đúng vị trí.

```python
# Optional: Print a summary of the loaded configuration
print("Model path:", config.directory_model_path)
print("Repository ID:", config.hugging_face_repo_id)
print("Quantization:", config.hugging_face_quantization)
print("GPU layers allocated:", config.gpu_layers)
print("Running on GPU:", ai.device.type)  # Expected output: cuda or cpu
```

**Kết quả mong đợi**

```
Model path: YOUR_DIRECTORY/qwen2
Repository ID: openai/gpt2
Quantization: int8
GPU layers allocated: 20
Running on GPU: cuda
```

Nếu `ai.device.type` hiển thị `cpu`, có thể không phát hiện được GPU hoặc số lớp yêu cầu vượt quá VRAM khả dụng. Hãy giảm `gpu_layers` và thử lại.

## Bước 5: Chạy thử nghiệm suy luận nhanh

Bây giờ engine đã sẵn sàng, bạn có thể chạy một prompt ngắn để kiểm tra mô hình.

```python
# Step 5: Simple inference test
prompt = "Explain why allocating GPU layers improves inference speed."
response = ai.generate(prompt, max_tokens=50)

print("AI response:", response)
```

Lệnh `generate` sẽ sử dụng các lớp được tăng tốc bởi GPU trước, sau đó chuyển sang CPU cho các lớp còn lại, mang lại sự cân bằng giữa tốc độ và độ chính xác.

## Xử lý các trường hợp ngoại lệ thường gặp

### 1. Tràn bộ nhớ GPU

Nếu bạn gặp lỗi như `CUDA out of memory`, hãy giảm giá trị `gpu_layers`:

```python
config.gpu_layers = 10  # Reduce GPU usage
ai = AsposeAI(config)   # Re‑initialize with the new setting
```

### 2. Thiếu tệp tokenizer

Khi thư mục cục bộ không có tệp tokenizer, AsposeAI sẽ tự động tải chúng từ repository Hugging Face được chỉ định bởi `hugging_face_repo_id`. Đảm bảo bạn có kết nối internet lần đầu chạy script.

### 3. Thay đổi định dạng quantization

Nếu quantization `int8` gây mất độ chính xác không chấp nhận được, chuyển sang `float16`:

```python
config.hugging_face_quantization = "float16"
ai = AsposeAI(config)
```

`float16` tiêu tốn nhiều bộ nhớ hơn nhưng giữ lại độ chính xác của mô hình gốc tốt hơn.

### 4. Chạy trên máy chỉ có CPU

Đặt `gpu_layers` thành `0` để buộc thực thi hoàn toàn trên CPU:

```python
config.gpu_layers = 0
ai = AsposeAI(config)
```

Các bước còn lại trong quy trình không thay đổi.

## Ví dụ đầy đủ, có thể chạy được

Dưới đây là script hoàn chỉnh mà bạn có thể sao chép‑dán vào một file tên `run_asposeai.py`. Thay `YOUR_DIRECTORY/qwen2` bằng đường dẫn thực tế tới các tệp mô hình của bạn.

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

Chạy script:

```bash
python run_asposeai.py
```

Bạn sẽ thấy bản tóm tắt cấu hình và một câu trả lời ngắn do AI sinh ra.

## Kết luận

Hướng dẫn này đã trình bày **cách phân bổ gpu** khi cấu hình mô hình AsposeAI, cách **tải mô hình cục bộ** các tệp, **chỉ định đường dẫn mô hình**, và áp dụng **model quantization int8**. Bằng cách điều chỉnh `gpu_layers` và `hugging_face_quantization`, bạn có thể tinh chỉnh cân bằng giữa tốc độ, sử dụng bộ nhớ và độ chính xác cho phần cứng của mình.

### Tiếp theo là gì?

* Khám phá các mô hình lớn hơn và thử nghiệm các giá trị `gpu_layers` khác nhau.
* Thử các scheme quantization khác (`float16`, `bfloat16`) để có độ chính xác cao hơn.
* Tích hợp engine `AsposeAI` vào dịch vụ web bằng FastAPI hoặc Flask.
* Xem lại các cài đặt nâng cao của AsposeAI như batch inference và streaming outputs.

Hãy tự do điều chỉnh ví dụ cho dự án của bạn, và chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create AsposeAI Model Config – Step‑by‑Step Guide](/ocr/english/net/ocr-configuration/create-asposeai-model-config-step-by-step-guide/)
- [Set Model Directory in AsposeAI – Complete Guide](/ocr/english/python/general/set-model-directory-in-asposeai-complete-guide/)
- [Run model on GPU with Aspose OCR – Step‑by‑Step Guide](/ocr/english/python/general/run-model-on-gpu-with-aspose-ocr-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}