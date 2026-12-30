---
category: general
date: 2026-12-30
description: Sửa lỗi OCR nhanh chóng bằng cách thêm bước xử lý hậu kỳ OCR trong Python.
  Hướng dẫn này trình bày một script tối thiểu để khắc phục các lỗi đọc thường gặp.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- correct OCR errors
- post process OCR
- OCR post‑processing
- Python OCR correction
- clean OCR output
language: vi
lastmod: 2026-12-30
og_description: Sửa lỗi OCR bằng một đoạn script Python ngắn. Tìm hiểu cách xử lý
  hậu kỳ kết quả OCR để loại bỏ các đọc sai và cải thiện độ chính xác.
og_image_alt: Screenshot showing corrected OCR errors after running a post‑process
  OCR script
og_title: Sửa lỗi OCR bằng script xử lý hậu kỳ trong Python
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
title: Cách sửa lỗi OCR bằng script xử lý hậu kỳ OCR
url: /vi/python/general/how-to-correct-ocr-errors-using-a-post-process-ocr-script/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sửa lỗi OCR bằng script xử lý hậu‑xử lý OCR

Nếu bạn cần sửa lỗi OCR, một bước xử lý hậu‑xử lý OCR nhỏ có thể biến văn bản nhiễu thành đầu ra sạch sẽ, dễ đọc. Hướng dẫn này sẽ dẫn bạn qua một ví dụ Python hoàn chỉnh, tự động thay thế các nhầm lẫn thường gặp giữa chữ số và chữ cái.

Bạn sẽ thấy cách lấy văn bản OCR thô, tạo một hàm xử lý hậu‑xử lý OCR, đăng ký nó với một đối tượng trợ giúp, và chạy bộ xử lý để nhận văn bản đã được sửa. Khi hoàn thành, bạn có thể tích hợp mẫu này vào bất kỳ pipeline OCR nào.

## Những gì bạn sẽ xây dựng

* Một `ocr_correction_processor` có thể tái sử dụng, sửa các hoán đổi chữ số‑chữ cái phổ biến.  
* Đăng ký bộ xử lý với trợ giúp `ai` để có thể tái sử dụng trong nhiều lần gọi.  
* Thực thi bước xử lý hậu‑xử lý OCR trên một chuỗi mẫu, tạo ra kết quả đã được làm sạch.

### Yêu cầu trước

* Python 3.7+ đã được cài đặt.  
* Thư viện OCR trả về văn bản thô (ví dụ: Tesseract, Azure OCR, Google Vision).  
* Đối tượng trợ giúp `ai` từ dự án của bạn – mã giả định nó cung cấp `set_post_processor` và `run_postprocessor`.

Không cần gói bên ngoài nào cho logic sửa lỗi này.

## Bước 1: Lấy văn bản OCR thô cần sửa

Trong một ứng dụng thực tế, engine OCR trả về một chuỗi có thể chứa các nhầm lẫn chữ số‑chữ cái như “0” thay cho “O” hoặc “1” thay cho “I”. Để minh họa, chúng ta sẽ sử dụng một ví dụ được mã hoá sẵn:

```python
# Raw OCR output with typical mis‑reads
raw_text = "Th1s 1s an 0CR 3xample w1th m1stakes."
```

Biến `raw_text` đại diện cho kết quả chưa xử lý mà bạn thường nhận được từ dịch vụ OCR.

## Bước 2: Định nghĩa hàm xử lý hậu‑xử lý OCR

Cốt lõi của giải pháp là một hàm nhỏ thay thế các lỗi thường gặp nhất. Bạn có thể mở rộng nó sau này để xử lý các mẫu bổ sung.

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

**Tại sao cách này hoạt động:** Các engine OCR thường nhầm lẫn chữ số “0” thành chữ hoa “O” và chữ số “1” thành chữ hoa “I”. Bằng cách áp dụng việc thay thế xác định, chúng ta khôi phục các ký tự mong muốn mà không cần mô hình ngôn ngữ đầy đủ.

## Bước 3: Đăng ký hàm xử lý hậu‑xử lý OCR với trợ giúp AI

Hầu hết các dự án cung cấp một đối tượng trợ giúp quản lý pipeline. Đăng ký hàm cho phép phần còn lại của mã gọi nó thông qua một API thống nhất.

```python
# Assume `ai` is an instance of your pipeline helper.
ai.set_post_processor(
    ocr_correction_processor,
    custom_settings={"lang": "en"}  # Example of passing additional options
)
```

*Tham số `custom_settings` là tùy chọn; bạn có thể lưu các gợi ý ngôn ngữ hoặc các cờ khác mà bộ xử lý có thể cần sau này.*

## Bước 4: Chạy bước xử lý hậu‑xử lý OCR trên kết quả thô

Bây giờ gọi bộ xử lý đã đăng ký. Trợ giúp sẽ chuyển văn bản thô tới `ocr_correction_processor` và trả về phiên bản đã được làm sạch.

```python
corrected_text = ai.run_postprocessor(raw_text)

# Display the outcome
print(corrected_text)   # Output: "ThIs Is an OCR 3xample wIth mIstakes."
```

**Kết quả mong đợi**

```
ThIs Is an OCR 3xample wIth mIstakes.
```

Chú ý rằng mọi “1” đã trở thành “I” và “0” chuyển thành “O”, trong khi phần còn lại của chuỗi không bị thay đổi.

## Bước 5: Mở rộng logic xử lý hậu‑xử lý OCR (tùy chọn)

Các lỗi OCR trong thực tế bao gồm:

| Sai đọc | Thay thế |
|----------|-------------|
| `5` → `S` | `text.replace("5", "S")` |
| `8` → `B` | `text.replace("8", "B")` |
| `l` (lowercase L) → `I` | `text.replace("l", "I")` |

Bạn có thể nối thêm các lời gọi `replace` hoặc sử dụng biểu thức chính quy cho các sửa chữa dựa trên mẫu:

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

Đăng ký `advanced_ocr_correction` theo cùng cách nếu bạn cần bao phủ rộng hơn.

## Các câu hỏi thường gặp và khắc phục sự cố

**Q: Nếu đầu ra OCR chứa cả lỗi chữ hoa và chữ thường thì sao?**  
A: Mở rộng bộ xử lý để xử lý các biến thể chữ thường (`text.replace("0", "o")`, v.v.) hoặc sử dụng biểu thức chính quy không phân biệt chữ hoa/chữ thường.

**Q: Cách tiếp cận này có hoạt động với các ngôn ngữ không phải tiếng Anh không?**  
A: Ví dụ sử dụng các mẫu đặc thù cho tiếng Anh. Đối với các ngôn ngữ khác, hãy điều chỉnh bản đồ thay thế và truyền thiết lập `lang` phù hợp khi đăng ký bộ xử lý.

**Q: Làm sao tôi có thể tự động kiểm tra bước xử lý hậu‑xử lý OCR?**  
A: Viết các kiểm thử đơn vị cung cấp các chuỗi nhiễu đã biết vào `ai.run_postprocessor` và khẳng định đầu ra đã sửa khớp với mong đợi.

```python
def test_correction():
    input_text = "L0g0 1n 7h3 d4rk"
    expected = "LoGo In ThE dArk"
    assert ai.run_postprocessor(input_text) == expected
```

## Script đầy đủ để sao chép nhanh

Dưới đây là toàn bộ ví dụ có thể chạy được. Lưu lại dưới tên `ocr_postprocess.py` và thực thi bằng `python ocr_postprocess.py`.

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

Chạy script sẽ in ra chuỗi đã được sửa, minh họa quy trình **sửa lỗi OCR** hoàn chỉnh.

## Kết luận

Bây giờ bạn đã có một mẫu sẵn sàng sử dụng để sửa lỗi OCR bằng cách thêm một giai đoạn xử lý hậu‑xử lý OCR vào pipeline của mình. Ví dụ minh họa việc đăng ký, thực thi và mở rộng dễ dàng cho các mẫu lỗi bổ sung. Tích hợp đoạn mã này vào các dự án lớn hơn, điều chỉnh các quy tắc thay thế cho ngôn ngữ của bạn, và tận hưởng đầu ra OCR sạch hơn mà không cần đào tạo lại mô hình tốn kém.

**Các bước tiếp theo**

* Khám phá các kỹ thuật **xử lý hậu‑xử lý OCR** khác như kiểm tra chính tả với `pyspellchecker`.  
* Kết hợp hàm sửa lỗi với bộ lọc độ tin cậy để chỉ chỉnh sửa các ký tự có độ tin cậy thấp.  
* Đánh giá tác động lên các tác vụ NLP downstream (ví dụ: trích xuất thực thể) để định lượng lợi ích của việc sửa lỗi OCR.

Chúc lập trình vui!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách sửa lỗi OCR bằng bộ xử lý hậu‑xử lý tùy chỉnh trong Python](/ocr/english/python/general/how-to-fix-ocr-errors-with-a-custom-post-processor-in-python/)
- [Sửa lỗi OCR trong Python – Hướng dẫn làm sạch văn bản OCR](/ocr/english/python/general/fix-ocr-errors-in-python-clean-ocr-text-guide/)
- [Cách sử dụng AsposeAI cho xử lý hậu‑xử lý OCR trong Python](/ocr/english/python/general/how-to-use-asposeai-for-ocr-post-processing-in-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}