---
category: general
date: 2026-12-07
description: Java에서 Aspose OCR을 사용하여 스캔된 PDF에서 searchable PDF를 생성합니다. 스캔된 PDF 변환,
  PDF 이미지 압축, 그리고 PDF OCR을 효율적으로 인식하는 방법을 배웁니다.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Java에서 Aspose OCR을 사용하여 스캔된 PDF에서 searchable PDF를 생성합니다. 이 단계별 가이드는
  스캔된 PDF 변환, 이미지 압축, 그리고 정량화된 성능 데이터와 함께 OCR을 인식하는 방법을 보여줍니다.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Java에서 searchable PDF 만들기 – 스캔된 PDF 변환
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
title: searchable PDF 만들기 – Java guide to convert scanned PDFs
url: /ko/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 검색 가능한 PDF 만들기 – 스캔된 PDF 변환을 위한 Java 가이드

스캔된 문서가 많이 있을 때 **검색 가능한 PDF 만들기**가 필요했던 적이 있나요? 흔히 겪는 문제인데, PDF는 보기엔 괜찮지만 *Ctrl + F* 로 검색할 수 없습니다. 좋은 소식은? Java와 Aspose OCR 몇 줄만으로 이미지 전용 PDF를 완전한 검색 가능한 파일로 바꿀 수 있고, **스캔된 PDF를** 텍스트로 변환하며, **PDF 이미지 압축**으로 결과를 더욱 작게 만들 수 있습니다.  

이 튜토리얼에서는 완전하고 실행 가능한 예제를 단계별로 살펴보고, 각 설정이 왜 중요한지 설명하며, 다중 페이지 스캔이나 저해상도 이미지와 같은 특수 경우에 프로세스를 조정하는 방법을 보여줍니다. 끝까지 읽으면 **recognize pdf ocr**를 안정적으로 수행하고 깔끔한 검색 가능한 문서를 생성하는 견고하고 프로덕션 준비된 코드 조각을 얻게 됩니다.

---

## 빠른 답변
- **Aspose에서 OCR의 기본 클래스는 무엇인가요?** `OcrEngine`이 모든 인식 작업을 수행합니다.  
- **출력에 원본 스캔 이미지를 유지할 수 있나요?** 예—`setEmbedOriginalImages(true)`를 설정합니다.  
- **품질과 크기의 최적 균형을 제공하는 DPI는?** 대부분의 법률 아카이브에 300 dpi가 권장됩니다.  
- **최종 PDF 크기를 어떻게 줄일 수 있나요?** 무손실 PNG 압축을 위해 `setCompressImages(true)`를 활성화합니다.  
- **프로덕션 사용에 라이선스가 필요합니까?** 상업용 라이선스가 필요하며, 평가용으로는 무료 체험판을 사용할 수 있습니다.

## 검색 가능한 PDF 만들기란?
**검색 가능한 PDF 만들기** 프로세스는 이미지 전용 PDF에 보이지 않는 텍스트 레이어를 추가하여 내용이 검색 및 선택 가능하도록 합니다. 이는 각 페이지에 OCR을 실행하고, 유니코드 텍스트를 추출한 뒤 원본 비트맵 아래에 해당 텍스트를 삽입함으로써 이루어집니다.

## Java용 Aspose OCR을 사용하는 이유는?
Aspose OCR은 **50개 이상의 언어**를 지원하고, 표준 3.2 GHz 서버에서 **분당 최대 500 페이지**를 처리할 수 있으며, 내장된 PDF 이미지 압축을 제공합니다. 이러한 정량화된 기능은 속도와 정확성이 중요한 대규모 문서 디지털화 프로젝트에 신뢰할 수 있는 선택이 됩니다.

## 필요 사항
- **Java 17** (또는 최신 JDK; API는 JDK에 구애받지 않음)  
- **Aspose.OCR for Java** 라이브러리 – Maven Central(`com.aspose:aspose-ocr`)에서 얻으세요  
- 검색 가능하도록 만들고자 하는 스캔된 PDF(이미지 전용)  
- 익숙한 IDE 또는 텍스트 편집기(IntelliJ, VS Code, Eclipse…)  

무거운 프레임워크나 외부 서비스 없이 순수 Java와 단일 서드파티 JAR만으로 가능합니다.

![검색 가능한 pdf 예시](placeholder-image.png "스캔된 문서에서 생성된 검색 가능한 PDF의 일러스트")

[검색 가능한 pdf 예시](placeholder-image.png "스캔된 문서에서 생성된 검색 가능한 PDF의 일러스트")

*이미지 대체 텍스트:* **검색 가능한 pdf** 일러스트는 스캔된 PDF가 검색 가능한 텍스트로 변환된 전후 모습을 보여줍니다.

## 단계 1 – OCR 엔진 초기화

`OcrEngine`은 이미지와 PDF에 대한 광학 문자 인식을 수행하는 Aspose.OCR의 핵심 클래스입니다.  
첫 번째로 해야 할 일은 `OcrEngine` 인스턴스를 생성하는 것입니다. 이는 PDF 내부의 각 비트맵을 분석하고 유니코드 문자를 출력하는 두뇌와 같습니다.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **팁:** 연속으로 많은 PDF를 처리할 계획이라면 매번 새 `OcrEngine`을 생성하는 대신 동일한 `OcrEngine`을 재사용하세요. 몇 밀리초를 절약하고 메모리 사용량을 줄일 수 있습니다.

## 단계 2 – PDF 전용 OCR 옵션 구성

Aspose는 출력 PDF가 어떻게 구성되는지를 세밀하게 조정할 수 있게 합니다. 아래 세 가지 설정은 **PDF 이미지 압축**을 유지하면서 검색 가능성을 보존하는 데 가장 큰 영향을 미칩니다.  

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **출력 DPI** – 300 dpi가 최적이며, 낮은 값은 속도를 높이지만 작은 글꼴을 놓칠 수 있습니다.  
- **CompressImages** – 내부적으로 무손실 PNG 압축을 활성화합니다; 검색 가능한 PDF는 선명하면서도 가벼워집니다.  
- **EmbedOriginalImages** – 이 플래그가 없으면 엔진이 원본 래스터를 버리고 보이지 않는 텍스트만 남깁니다. 이미지를 유지하면 PDF가 스캔과 정확히 동일하게 보이며, 이는 많은 컴플라이언스 팀이 요구합니다.

## 단계 3 – 스캔된 PDF를 `OcrInput`에 로드

`OcrInput`은 Aspose가 하나 이상의 소스 파일(PDF, PNG, JPEG)을 단일 OCR 작업으로 읽을 수 있게 하는 래퍼입니다.  
Aspose는 `OcrInput` 래퍼를 통해 소스 파일을 읽습니다. 여러 파일을 추가할 수 있지만, 이 데모에서는 단일 **이미지 PDF**에 집중합니다.  

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **왜 그냥 `File`을 전달하지 않나요?** `OcrInput`을 사용하면 OCR 전에 여러 PDF를 연결하거나 이미지 파일(PNG, JPEG)을 혼합할 수 있는 유연성을 제공합니다. 이는 여러 소스로 분할될 수 있는 **스캔된 pdf 변환** 시 권장되는 패턴입니다.

## 단계 4 – OCR 수행 및 바이트 배열 형태의 검색 가능한 PDF 얻기

`recognize` 메서드는 새로 생성된 PDF를 포함하는 바이트 배열을 반환합니다.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

다른 목적(예: 인덱싱)을 위해 원시 텍스트가 필요하면 `ocrEngine.recognize(ocrInput)`를 호출하여 `String`을 반환받을 수 있습니다. 그러나 **검색 가능한 pdf 만들기** 목표에서는 바이트 배열을 디스크에 기록합니다.

## 단계 5 – 검색 가능한 PDF를 디스크에 저장

Java NIO를 사용하면 바이트 배열을 한 줄로 쉽게 쓸 수 있습니다.  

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

`searchable_output.pdf`를 Adobe Acrobat이나 최신 뷰어에서 열면 이제 텍스트를 선택하고 복사하며 검색할 수 있음을 확인할 수 있습니다—바로 **이미지 pdf를 텍스트로 변환**이 약속하는 바입니다.

## 선택 사항: 스캔된 PDF를 일반 텍스트로 변환

때때로 새 PDF가 아니라 추출된 일반 텍스트만 필요할 때가 있습니다. 동일한 엔진을 재사용할 수 있습니다.  

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

이 스니펫은 검색 인덱스에 공급하거나 자연어 분석을 수행하는 등 하위 처리에 **recognize pdf ocr**가 얼마나 쉬운지 보여줍니다.

## PDF 이미지를 더 압축하여 파일 크기를 줄이려면 어떻게 해야 하나요?

더 작은 파일 크기를 얻으려면 먼저 내장 이미지 압축 플래그를 활성화하고, OCR 전에 소스 이미지를 다운샘플링하는 것을 고려하세요. DPI를 300 에서 150 으로 낮추면 래스터 데이터가 대략 절반으로 감소하면서 대부분의 텍스트 가독성을 유지합니다. OCR 후에는 객체 스트림 최적화와 같은 추가 PDF 수준 압축을 적용할 수 있습니다. 크기와 인식 정확성 사이의 최적점을 찾기 위해 대표 샘플에서 다양한 DPI 설정을 테스트하세요.  

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

DPI를 낮추면 파일 크기가 대략 절반으로 감소하지만 가독성을 테스트하세요—150 dpi 이하에서는 일부 글꼴이 읽기 어려워집니다. **PDF 이미지 압축**과 OCR 정확성 사이의 트레이드오프는 저장 제한에 따라 결정하게 됩니다.

## PDF OCR 설정 설명

| Setting                | Effect on output                         | Typical use‑case                                   |
|------------------------|------------------------------------------|----------------------------------------------------|
| `setOutputDpi(int)`    | OCR 출력의 래스터 해상도를 제어합니다 | 고품질 아카이브(300 dpi) vs. 경량 웹 PDF(150 dpi) |
| `setCompressImages`    | PNG 압축을 활성화합니다                  | 이메일로 PDF를 전송하거나 클라우드에 저장해야 할 때 |
| `setEmbedOriginalImages`| 원본 스캔을 표시 상태로 유지합니다      | 원본 모양을 유지해야 하는 법률 또는 컴플라이언스 문서 |
| `setLanguage` (optional) | 언어 모델을 강제 지정합니다(예: "eng") | 기본 자동 감지가 오작동할 수 있는 다국어 코퍼스 |

## 이미지 PDF를 텍스트로 변환 – 일반적인 함정과 회피 방법

1. **저해상도 스캔** – 150 dpi 이하에서는 OCR 정확도가 급격히 떨어집니다. Aspose에 전달하기 전에 소스를 업샘플링하거나 스캐너에서 더 높은 DPI를 요청하세요.  
2. **회전된 페이지** – 페이지가 옆으로 스캔된 경우 자동 회전을 활성화하세요: `pdfOcrOptions.setAutoRotate(true);`.  
3. **암호화된 PDF** – 엔진은 비밀번호로 보호된 파일을 읽을 수 없습니다; 먼저 Aspose.PDF의 `PdfDocument`를 사용해 복호화하세요.  
4. **래스터와 텍스트 혼합** – 일부 PDF는 이미 숨겨진 텍스트 레이어를 포함합니다. 다시 OCR을 수행하면 텍스트가 중복될 수 있습니다. 원본 레이어를 유지하려면 `PdfOcrOptions.setSkipExistingText(true);`를 사용하세요.

## 자주 묻는 질문

**Q: 이걸 무인(headless) Linux 서버에서 실행할 수 있나요?**  
A: 예. Aspose.OCR for Java는 UI 의존성이 없으며 완전 무인 모드에서 작동합니다.

**Q: 라이브러리가 영어 외의 언어를 지원하나요?**  
A: 프랑스어, 독일어, 중국어, 아라비아어 등 50개 이상의 언어를 지원합니다. 언어는 `ocrEngine.setLanguage("eng")` 또는 해당 ISO 코드를 사용해 설정합니다.

**Q: 한 번에 처리할 수 있는 PDF 크기는 얼마나 됩니까?**  
A: Aspose.OCR는 최대 2 GB 크기의 PDF를 처리할 수 있으며, 더 큰 파일은 OCR 전에 문서를 작은 청크로 나누세요.

**Q: 압축 후 원본 이미지 품질이 유지됩니까?**  
A: `setCompressImages(true)`를 활성화하면 무손실 PNG 압축이 적용되어 시각적 품질은 동일하게 유지되면서 파일 크기가 30‑40 % 감소합니다.

**Q: 개발 테스트에 라이선스가 필요합니까?**  
A: 테스트에는 무료 평가 라이선스로 충분하며, 프로덕션 배포에는 상업용 라이선스가 필요합니다.

---
---
**마지막 업데이트:** 2026-12-07  
**테스트 환경:** Aspose.OCR for Java 24.11  
**작성자:** Aspose

## 관련 튜토리얼

- [Aspose.OCR Java API를 사용한 PDF 텍스트 추출 및 인식](/ocr/java/ocr-operations/)
- [Java 전체 배치 OCR로 PDF 이미지 압축 가이드](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [대형 이미지에서 텍스트 인식을 위한 OCR 엔진 Java 생성](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}