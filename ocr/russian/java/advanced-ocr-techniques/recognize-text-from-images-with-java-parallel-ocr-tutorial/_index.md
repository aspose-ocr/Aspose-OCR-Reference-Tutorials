---
category: general
date: 2026-12-13
description: Узнайте, как извлекать текст из файлов PNG в Java с помощью параллельного
  движка Aspose OCR. Быстрый и надёжный OCR для пакетной обработки изображений.
keywords:
- extract text from png
- convert png to text
- aspose ocr java example
lastmod: 2026-12-13
og_description: Узнайте, как извлекать текст из файлов PNG в Java с помощью параллельной
  обработки Aspose OCR. Этот пошаговый пример Aspose OCR для Java демонстрирует быструю
  конвертацию изображений в текст.
og_image_alt: Diagram showing Java parallel OCR extracting text from PNG images
og_title: Как извлечь текст из PNG в Java с использованием параллельного OCR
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
title: Как извлечь текст из PNG в Java с использованием параллельного OCR
url: /ru/java/advanced-ocr-techniques/recognize-text-from-images-with-java-parallel-ocr-tutorial/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как извлечь текст из PNG в Java с использованием параллельного OCR

Если вам нужно **извлекать текст из PNG** файлов быстро и надёжно, вы попали по адресу. Будь то оцифровка счетов, преобразование скриншотов в поисковые записи или создание крупномасштабного архива, конвертация изображений в текст — критически важный шаг. В этом руководстве вы получите полностью готовый пример Java, использующий встроенный параллельный движок Aspose OCR для **извлечения текста из PNG** файлов в масштабе.

## Быстрые ответы
- **Какую библиотеку использует этот урок?** Aspose OCR for Java.  
- **Можно ли обрабатывать много файлов одновременно?** Да — параллельный движок распределяет работу по ядрам CPU.  
- **Какой формат изображения демонстрируется?** PNG, но тот же код работает с JPEG, BMP, TIFF и т.д.  
- **Нужна ли лицензия?** Временная лицензия убирает водяные знаки оценки; полная лицензия требуется для продакшна.  
- **Какая версия Java требуется?** Java 8 или новее.

## Что вы узнаете

- Настроить Aspose OCR в Java‑проекте  
- Включить параллельную обработку для ускорения пакетных задач  
- Загрузить набор PNG‑файлов и **извлекать текст из png** эффективно  
- Обработать распространённые подводные камни (большие файлы, пустые результаты, ограничения потоков)  
- Посмотреть полный исполняемый исходный код в конце статьи  

К концу этого руководства у вас будет готовое решение, которое можно скопировать и адаптировать под любой рабочий процесс извлечения текста из изображений.

## Требования

| Требование | Почему это важно |
|-------------|----------------|
| Java 8 или новее | API Aspose OCR для Java рассчитан на Java 8+ |
| Maven или Gradle (для управления зависимостями) | Упрощает добавление библиотеки Aspose OCR |
| Несколько PNG‑изображений, которые вы хотите обработать | В руководстве используются `doc1.png`‑`doc4.png` в качестве примеров |
| Базовые знания синтаксиса Java | Код простой, но вам потребуется его скомпилировать и запустить |

Если у вас чего‑то не хватает, скачайте последнюю JDK с сайта Oracle или AdoptOpenJDK и настройте простой Maven‑проект — ничего сложного.

![распознавание текста с изображений диаграмма](image.png){alt="распознавание текста с изображений диаграмма"}
[распознавание текста с изображений диаграмма](image.png)

## Определение библиотеки Aspose OCR
Aspose OCR — это библиотека Java, которая преобразует изображения, включая PNG, в поисковый, редактируемый текст с помощью технологии оптического распознавания символов. Она поддерживает **более 50 форматов изображений** и может обрабатывать документы в сотни страниц без загрузки всего файла в память.

## Шаг 1 – добавить Aspose OCR в ваш проект

Сначала укажите Maven (или Gradle) загрузить библиотеку Aspose OCR. В файле `pom.xml` добавьте:

Класс `OcrEngine` выполняет OCR‑операции над изображениями.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

Если вы предпочитаете Gradle, эквивалент выглядит так:

```gradle
implementation 'com.aspose:aspose-ocr:23.9'
```

> **Совет:** Проверьте [репозиторий Aspose OCR Maven](https://repo.aspose.com/repo) на наличие последней версии. Обновление библиотеки обеспечивает последние улучшения точности OCR и исправления ошибок.

## Шаг 2 – включить параллельную обработку (секретный соус)

Aspose OCR может распределять нагрузку по нескольким ядрам CPU. Именно так мы сохраняем быструю работу **извлечения текста из png**, даже при наличии десятков файлов.

```java
// Create the OCR engine
OcrEngine ocrEngine = new OcrEngine();

// Configure parallel options – up to 4 cores in this demo
ParallelOptions parallelOptions = new ParallelOptions();
parallelOptions.setMaxDegreeOfParallelism(4); // Adjust based on your machine
ocrEngine.setParallelOptions(parallelOptions);
```

Зачем устанавливать ограничение? Перегрузка потоков может лишать ресурсов другие процессы, особенно на общих серверах. Четыре ядра — безопасное значение по умолчанию для большинства настольных ПК; увеличьте его, если знаете, что ваше оборудование справится с большим количеством.

## Как параллельная обработка ускоряет OCR?

Параллельная обработка делит список изображений на части, которые выполняются в отдельных потоках, позволяя каждому ядру работать независимо. Это сокращает общее время выполнения примерно пропорционально количеству ядер, так что пакет из 20 PNG, который занимает 40 секунд в одном потоке, может завершиться за ~10 секунд на четырёхъядерной системе.

## Шаг 3 – подготовить список PNG‑файлов

В руководстве акцент делается на **извлечение текста из png** файлов, но тот же код работает с JPEG, BMP и т.д. Поместите изображения в папку и укажите их так:

```java
String[] imageFiles = {
    "YOUR_DIRECTORY/doc1.png",
    "YOUR_DIRECTORY/doc2.png",
    "YOUR_DIRECTORY/doc3.png",
    "YOUR_DIRECTORY/doc4.png"
};
```

> **Примечание:** Замените `YOUR_DIRECTORY` на абсолютный или относительный путь к папке с PNG‑файлами. Если нужно обрабатывать динамическую папку, можно использовать `Files.list(Paths.get("YOUR_DIRECTORY"))` для автоматического построения массива.

## Шаг 4 – выполнить OCR для каждого изображения (движок делает тяжёлую работу)

Несмотря на включённый параллелизм, мы всё равно проходим по массиву файлов в цикле. Aspose OCR внутри распределяет работу распознавания по настроенным потокам.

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

### Почему цикл, а не параллельный поток?

Aspose OCR уже разбивает обработку изображений внутри на основе `ParallelOptions`. Оборачивание вызова во внешний параллельный поток удвоит работу и может фактически ухудшить производительность. Доверьтесь библиотеке в управлении потоками.

## Шаг 5 – крайние случаи и практические советы

Класс `License` регистрирует вашу лицензию Aspose OCR в библиотеке.

| Ситуация | Что делать |
|-----------|------------|
| **Большой PNG ( > 10 МБ )** | Увеличьте размер кучи JVM (`-Xmx2g`) или измените размер изображения перед передачей его в движок. |
| **Смешанные форматы изображений** | Используйте `ocrEngine.setImage(new File(imagePath))` — движок автоматически определяет формат. |
| **Нужен полный текст, а не только превью** | Сохраните `result.getText()` в `StringBuilder` или запишите в файл для последующего анализа. |
| **Запуск на CI‑сервере без GUI** | Никаких дополнительных шагов — Aspose OCR полностью безголовый. |
| **Истечение лицензии** | Зарегистрируйте временную лицензию с помощью `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` чтобы избежать водяных знаков оценки. |

## Полный рабочий пример

Ниже представлен полный Java‑класс, который вы можете скопировать, вставить и запустить. Он включает все обсуждённые части, а также несколько комментариев для ясности.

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

### Ожидаемый вывод

Если `doc1.png` содержит фразу “Invoice #12345 – Total $250.00”, вы увидите что‑то вроде:

```
[YOUR_DIRECTORY/doc1.png] => Invoice #12345 – Total $250.00...
[YOUR_DIRECTORY/doc2.png] => No text found.
[YOUR_DIRECTORY/doc3.png] => Customer Name: John Doe...
[YOUR_DIRECTORY/doc4.png] => ...
```

Превью обрезается до 50 символов, но полная строка находится в `result.getText()` для любой последующей обработки.

## Часто задаваемые вопросы

**В: Можно ли использовать этот код с другими форматами изображений?**  
О: Да. OCR‑движок автоматически определяет JPEG, BMP, TIFF и многие другие форматы без изменений кода.

**В: Сколько потоков следует выделить для оптимальной производительности?**  
О: Начните с количества физических ядер CPU (например, 4). Увеличивайте только после мониторинга загрузки CPU и памяти.

**В: Нужна ли платная лицензия для продакшн‑использования?**  
О: Полная лицензия Aspose OCR убирает водяные знаки оценки и открывает все функции; временная лицензия достаточна для тестирования.

**В: Что делать, если некоторые PNG возвращают пустой текст?**  
О: Убедитесь, что изображение имеет достаточный контраст и текст не слишком мелкий. Предобработка с повышением резкости может улучшить результаты.

**В: Является ли библиотека потокобезопасной?**  
О: Да. Конфигурация `ParallelOptions` обеспечивает потокобезопасную работу при множественных вызовах OCR.

## Заключение

Теперь у вас есть надёжный, готовый к продакшну шаблон для **извлечения текста из PNG** с помощью Aspose OCR в Java, и вы точно знаете, как включить параллельную обработку для ускорения. Основные шаги — настройка движка, конфигурация параллелизма, подготовка списка изображений и обработка результатов — полностью описаны, а также добавлены практические советы, помогающие избежать распространённых проблем.

Что дальше? Попробуйте заменить список PNG на динамический сканирование каталога, передать вывод OCR в поисковый индекс, например Elasticsearch, или поэкспериментировать с настройками OCR для конкретных языков (`ocrEngine.getLanguage().setLanguage(OcrLanguage.FRENCH)`). Возможности безграничны, как только вы освоите основной рабочий процесс.

Если вы столкнулись с какими‑либо странностями или у вас есть идеи по расширению этого руководства, оставьте комментарий ниже. Приятного кодинга и наслаждайтесь преобразованием упорных изображений в поисковый текст!

---

**Последнее обновление:** 2026-12-13  
**Тестировано с:** Aspose OCR 24.11 for Java  
**Автор:** Aspose

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.9</version> <!-- Use the latest stable version -->
</dependency>
```

## Связанные руководства

- [Пример Aspose OCR Java: быстрое преобразование изображения в текст](/ocr/java/ocr-operations/aspose-ocr-java-example-convert-image-to-text-fast/)
- [Руководство по пакетной обработке OCR в Java: преобразование изображений в текст](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)
- [Пример Aspose OCR Java: извлечение текста из изображения с GPU](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-image-with-gpu/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}