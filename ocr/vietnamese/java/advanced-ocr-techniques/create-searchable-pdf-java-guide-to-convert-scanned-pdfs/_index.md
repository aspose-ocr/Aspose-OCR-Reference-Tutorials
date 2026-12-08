---
category: general
date: 2026-12-07
description: Tạo PDF có thể tìm kiếm từ PDF đã quét bằng Aspose OCR trong Java. Tìm
  hiểu cách chuyển đổi PDF đã quét, nén hình ảnh PDF và nhận dạng OCR cho PDF một
  cách hiệu quả.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Tạo PDF có thể tìm kiếm từ PDF đã quét bằng Aspose OCR trong Java.
  Hướng dẫn chi tiết này chỉ ra cách chuyển đổi PDF đã quét, nén hình ảnh và nhận
  dạng OCR với dữ liệu hiệu suất được định lượng.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Tạo PDF có thể tìm kiếm trong Java – chuyển đổi PDF đã quét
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
title: Tạo PDF có thể tìm kiếm – Hướng dẫn Java chuyển đổi PDF đã quét
url: /vi/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo PDF có thể tìm kiếm – Hướng dẫn Java để chuyển đổi PDF đã quét

Bạn đã bao giờ cần **tạo PDF có thể tìm kiếm** từ một đống tài liệu đã quét chưa? Đó là một vấn đề phổ biến—các PDF của bạn trông ổn, nhưng bạn không thể nhấn *Ctrl + F* để tìm bất cứ thứ gì. Tin tốt? Chỉ với vài dòng Java và Aspose OCR, bạn có thể biến những PDF chỉ chứa hình ảnh thành các tệp có thể tìm kiếm hoàn toàn, **chuyển đổi PDF đã quét** thành văn bản, và thậm chí thu nhỏ kết quả bằng cách **nén ảnh PDF**.

Trong hướng dẫn này, chúng tôi sẽ đi qua một ví dụ đầy đủ, có thể chạy được, giải thích tại sao mỗi cài đặt lại quan trọng, và chỉ cho bạn cách điều chỉnh quy trình cho các trường hợp đặc biệt như quét đa trang hoặc hình ảnh độ phân giải thấp. Khi kết thúc, bạn sẽ có một đoạn mã vững chắc, sẵn sàng cho môi trường sản xuất, **recognize pdf ocr** một cách đáng tin cậy và tạo ra một tài liệu có thể tìm kiếm gọn gàng.

---

## Câu trả lời nhanh
- **Lớp chính cho OCR trong Aspose là gì?** `OcrEngine` thực hiện toàn bộ công việc nhận dạng.  
- **Tôi có thể giữ lại hình ảnh quét gốc trong đầu ra không?** Có — đặt `setEmbedOriginalImages(true)`.  
- **DPI nào cung cấp cân bằng tốt nhất giữa chất lượng và kích thước?** 300 dpi được khuyến nghị cho hầu hết các kho lưu trữ pháp lý.  
- **Làm thế nào để giảm kích thước PDF cuối cùng?** Bật `setCompressImages(true)` để nén PNG không mất dữ liệu.  
- **Tôi có cần giấy phép cho việc sử dụng trong môi trường sản xuất không?** Cần giấy phép thương mại; bản dùng thử miễn phí đủ cho việc đánh giá.

---

## Tạo PDF có thể tìm kiếm là gì?
Quá trình **tạo PDF có thể tìm kiếm** thêm một lớp văn bản ẩn vào PDF chỉ chứa hình ảnh để nội dung của nó có thể được tìm kiếm và chọn được. Điều này được thực hiện bằng cách chạy OCR trên mỗi trang, trích xuất văn bản Unicode, và nhúng văn bản đó dưới bitmap gốc.

---

## Tại sao nên sử dụng Aspose OCR cho Java?
Aspose OCR hỗ trợ **hơn 50 ngôn ngữ**, có thể xử lý **lên đến 500 trang mỗi phút** trên một máy chủ tiêu chuẩn 3.2 GHz, và cung cấp tính năng nén ảnh PDF tích hợp. Những khả năng được định lượng này khiến nó trở thành lựa chọn đáng tin cậy cho các dự án số hoá tài liệu quy mô lớn, nơi tốc độ và độ chính xác là yếu tố quan trọng.

---

## Những gì bạn cần

- **Java 17** (hoặc bất kỳ JDK mới nào; API không phụ thuộc vào JDK)  
- Thư viện **Aspose.OCR for Java** – lấy từ Maven Central (`com.aspose:aspose-ocr`)  
- Một PDF đã quét (chỉ hình ảnh) mà bạn muốn làm có thể tìm kiếm  
- Một IDE hoặc trình soạn thảo văn bản mà bạn thoải mái sử dụng (IntelliJ, VS Code, Eclipse…)  

Không cần framework nặng, không có dịch vụ bên ngoài—chỉ Java thuần và một JAR của bên thứ ba.

![ví dụ tạo pdf có thể tìm kiếm](placeholder-image.png "Minh họa PDF có thể tìm kiếm được tạo từ tài liệu đã quét")

[ví dụ tạo pdf có thể tìm kiếm](placeholder-image.png "Minh họa PDF có thể tìm kiếm được tạo từ tài liệu đã quét")

*Văn bản thay thế hình ảnh:* **tạo pdf có thể tìm kiếm** minh họa cho trước‑và‑sau của một PDF đã quét được chuyển thành văn bản có thể tìm kiếm.

---

## Bước 1 – khởi tạo công cụ OCR

`OcrEngine` là lớp cốt lõi của Aspose.OCR thực hiện nhận dạng ký tự quang học trên hình ảnh và PDF.  
Điều đầu tiên bạn phải làm là tạo một thể hiện `OcrEngine`. Hãy nghĩ nó như bộ não sẽ phân tích mỗi bitmap trong PDF và xuất ra các ký tự Unicode.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

**Mẹo chuyên nghiệp:** Nếu bạn dự định xử lý nhiều PDF liên tiếp, hãy tái sử dụng cùng một `OcrEngine` thay vì tạo mới mỗi lần. Điều này tiết kiệm vài mili giây và giảm việc tiêu tốn bộ nhớ.

---

## Bước 2 – cấu hình các tùy chọn OCR dành riêng cho PDF

Aspose cho phép bạn tinh chỉnh cách PDF đầu ra được xây dựng. Ba cài đặt dưới đây là những yếu tố ảnh hưởng nhất đến **nén ảnh PDF** đồng thời vẫn giữ khả năng tìm kiếm.  

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Output DPI** – 300 dpi là mức cân bằng tốt; giá trị thấp hơn sẽ tăng tốc nhưng có thể bỏ lỡ các phông chữ nhỏ.  
- **CompressImages** – kích hoạt nén PNG không mất dữ liệu; PDF có thể tìm kiếm vẫn sắc nét nhưng nhẹ hơn.  
- **EmbedOriginalImages** – nếu không bật cờ này, engine sẽ loại bỏ raster gốc, chỉ để lại văn bản ẩn. Giữ lại hình ảnh đảm bảo PDF trông giống hệt bản quét, điều mà nhiều nhóm tuân thủ yêu cầu.

---

## Bước 3 – tải PDF đã quét của bạn vào `OcrInput`

`OcrInput` là một lớp bao bọc cho phép Aspose đọc một hoặc nhiều tệp nguồn (PDF, PNG, JPEG) như một công việc OCR duy nhất.  
Aspose đọc tệp nguồn thông qua lớp bao bọc `OcrInput`. Bạn có thể thêm nhiều tệp, nhưng trong bản demo này chúng tôi tập trung vào một **PDF hình ảnh** duy nhất.  

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

**Tại sao không chỉ truyền một `File`?** Sử dụng `OcrInput` mang lại cho bạn khả năng nối nhiều PDF hoặc thậm chí trộn các tệp hình ảnh (PNG, JPEG) trước khi OCR. Đây là mẫu được khuyến nghị khi bạn **chuyển đổi pdf đã quét** có thể được chia thành nhiều nguồn.

---

## Bước 4 – thực hiện OCR và nhận PDF có thể tìm kiếm dưới dạng mảng byte

Phương thức `recognize` trả về một mảng byte chứa PDF mới được tạo.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Nếu bạn cần văn bản thô cho các mục đích khác (ví dụ: lập chỉ mục), bạn cũng có thể gọi `ocrEngine.recognize(ocrInput)` để nhận về một `String`. Nhưng đối với mục tiêu **tạo pdf có thể tìm kiếm**, mảng byte là thứ bạn sẽ ghi ra đĩa.

---

## Bước 5 – lưu PDF có thể tìm kiếm vào đĩa

NIO của Java cho phép ghi một mảng byte chỉ trong một dòng lệnh.  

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

Khi bạn mở `searchable_output.pdf` trong Adobe Acrobat hoặc bất kỳ trình xem hiện đại nào, bạn sẽ thấy có thể chọn, sao chép và tìm kiếm văn bản—đúng như lời hứa của quá trình **hình ảnh pdf thành văn bản**.

---

## Tùy chọn: chuyển PDF đã quét sang văn bản thuần

Đôi khi bạn chỉ cần văn bản thuần đã trích xuất, không cần PDF mới. Bạn có thể tái sử dụng cùng một engine:  

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Đoạn mã này minh họa cách dễ dàng **recognize pdf ocr** cho các quy trình tiếp theo như đưa vào chỉ mục tìm kiếm hoặc thực hiện phân tích ngôn ngữ tự nhiên.

---

## Làm thế nào để tôi có thể nén ảnh PDF hơn nữa để có tệp nhỏ hơn?

Để đạt được kích thước tệp nhỏ hơn, trước tiên bật cờ nén ảnh tích hợp, sau đó cân nhắc giảm độ phân giải của ảnh nguồn trước khi OCR. Giảm DPI từ 300 đến 150 giảm dữ liệu raster khoảng một nửa trong khi vẫn giữ phần lớn văn bản có thể đọc được. Sau OCR, bạn cũng có thể áp dụng nén cấp PDF bổ sung như tối ưu hoá luồng đối tượng. Thử nghiệm các cài đặt DPI khác nhau trên một mẫu đại diện để tìm điểm cân bằng giữa kích thước và độ chính xác nhận dạng.  

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Giảm DPI sẽ cắt kích thước tệp khoảng một nửa, nhưng hãy kiểm tra khả năng đọc—một số phông chữ sẽ không đọc được dưới 150 dpi. Sự đánh đổi giữa **compress pdf images** và độ chính xác OCR là điều bạn sẽ quyết định dựa trên hạn chế lưu trữ.

---

## Giải thích các cài đặt OCR cho PDF

| Cài đặt                | Ảnh hưởng đến đầu ra                     | Trường hợp sử dụng điển hình                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | Kiểm soát độ phân giải raster của đầu ra OCR | Lưu trữ chất lượng cao (300 dpi) so với PDF web nhẹ (150 dpi) |
| `setCompressImages`    | Bật nén PNG                              | Khi bạn cần gửi PDF qua email hoặc lưu trữ trên đám mây |
| `setEmbedOriginalImages`| Giữ lại hình quét gốc hiển thị            | Tài liệu pháp lý hoặc tuân thủ cần giữ nguyên hình ảnh gốc |
| `setLanguage` (tùy chọn) | Buộc mô hình ngôn ngữ (ví dụ, "eng")   | Tập dữ liệu đa ngôn ngữ mà việc tự động phát hiện mặc định có thể sai |

---

## PDF hình ảnh thành văn bản – những khó khăn thường gặp và cách tránh

1. **Quét độ phân giải thấp** – Độ chính xác OCR giảm mạnh dưới 150 dpi. Tăng độ phân giải nguồn trước khi đưa vào Aspose, hoặc yêu cầu DPI cao hơn từ máy quét.  
2. **Trang bị xoay** – Nếu các trang được quét nghiêng, bật tự động xoay: `pdfOcrOptions.setAutoRotate(true);`.  
3. **PDF được mã hoá** – Engine không thể đọc các tệp được bảo vệ bằng mật khẩu; cần giải mã trước bằng `PdfDocument` từ Aspose.PDF.  
4. **Kết hợp raster và văn bản** – Một số PDF đã chứa lớp văn bản ẩn. Việc chạy OCR lại có thể tạo bản sao văn bản. Sử dụng `PdfOcrOptions.setSkipExistingText(true);` để giữ nguyên lớp gốc.  

Giải quyết những vấn đề này đảm bảo quy trình **tạo pdf có thể tìm kiếm** của bạn mạnh mẽ trong các bộ sưu tập tài liệu thực tế.

---

## Câu hỏi thường gặp

**Q: Tôi có thể chạy điều này trên máy chủ Linux không giao diện không?**  
A: Có. Aspose.OCR cho Java không có phụ thuộc giao diện người dùng và hoạt động hoàn toàn ở chế độ không giao diện.

**Q: Thư viện có hỗ trợ các ngôn ngữ khác ngoài tiếng Anh không?**  
A: Nó hỗ trợ hơn 50 ngôn ngữ, bao gồm Pháp, Đức, Trung Quốc và Ả Rập. Đặt ngôn ngữ bằng `ocrEngine.setLanguage("eng")` hoặc mã ISO phù hợp.

**Q: Tôi có thể xử lý PDF có kích thước bao nhiêu trong một lần?**  
A: Aspose.OCR có thể xử lý PDF lên đến 2 GB; đối với tệp lớn hơn, hãy chia tài liệu thành các phần nhỏ hơn trước khi OCR.

**Q: Chất lượng hình ảnh gốc có được giữ nguyên sau khi nén không?**  
A: Bật `setCompressImages(true)` áp dụng nén PNG không mất dữ liệu, vì vậy chất lượng hình ảnh vẫn giống hệt trong khi kích thước tệp giảm 30‑40 %.

**Q: Tôi có cần giấy phép cho việc thử nghiệm phát triển không?**  
A: Giấy phép đánh giá miễn phí đủ cho việc thử nghiệm; giấy phép thương mại cần thiết cho triển khai trong môi trường sản xuất.

---

**Cập nhật lần cuối:** 2026-12-07  
**Kiểm tra với:** Aspose.OCR for Java 24.11  
**Tác giả:** Aspose

## Hướng dẫn liên quan

- [Trích xuất và Nhận dạng Văn bản PDF bằng API Aspose.OCR Java](/ocr/java/ocr-operations/)
- [Nén Ảnh PDF với Java Hướng dẫn OCR Hàng loạt Đầy đủ sang PDF](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Tạo Engine OCR Java Nhận dạng Văn bản từ Hình ảnh Lớn](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}