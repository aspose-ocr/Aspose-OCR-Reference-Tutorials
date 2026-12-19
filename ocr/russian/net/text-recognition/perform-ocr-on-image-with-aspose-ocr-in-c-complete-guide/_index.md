---
category: general
date: 2026-12-18
description: Выполните OCR изображения с помощью Aspose.OCR в C#. Узнайте, как извлекать
  текст из изображения, преобразовывать изображение в текст и распознавать текст из
  файлов PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- perform OCR on image
- extract text from image
- convert image to text
- recognize text from PNG
- read text from image
language: ru
lastmod: 2026-12-18
og_description: Выполните OCR изображения с помощью Aspose.OCR в C#. Этот учебник
  покажет, как извлечь текст из изображения, преобразовать изображение в текст и прочитать
  текст из файлов PNG.
og_image_alt: Console screenshot displaying recognized text extracted from a PNG image
og_title: Выполните OCR изображения с помощью Aspose.OCR – пошаговое руководство на
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Perform OCR on image using Aspose.OCR in C#. Learn how to extract text
    from image, convert image to text, and recognize text from PNG files.
  headline: Perform OCR on image with Aspose.OCR in C# – complete guide
  type: TechArticle
- questions:
  - answer: Yes. The `Image.Load` method automatically detects the format, so the
      same code works for JPEG, BMP, TIFF, and GIF.
    question: Can I recognize text from JPEG or BMP files?
  - answer: Set the language to a script that covers both, such as `Language.Cyrillic`.
      Aspose.OCR can handle mixed scripts without additional calls.
    question: What if my image contains both Cyrillic and English characters?
  - answer: 'Starting with Aspose.OCR 23.3, the `OcrResult` object provides a `Words`
      collection where each `Word` has a `Confidence` property. Replace the simple
      `result.Text` output with a loop that reads those values if you need fine‑grained
      scoring. --- ## Conclusion You now have a complete, production‑ready'
    question: Is there a way to get a confidence score for each word?
  type: FAQPage
tags:
- OCR
- C#
- Aspose
- Image Processing
title: Выполните OCR изображения с помощью Aspose.OCR в C# — полное руководство
url: /ru/net/text-recognition/perform-ocr-on-image-with-aspose-ocr-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Выполнение OCR на изображении с Aspose.OCR в C# – полное руководство

Если вам нужно **perform OCR on image** файлы в .NET проекте, это руководство предоставляет готовое к запуску решение. С помощью Aspose.OCR вы можете **extract text from image**, **convert image to text** и **recognize text from PNG** ресурсы всего несколькими строками кода на C#.

Вы увидите полный, сквозной пример, который загружает модуль кириллического языка, передаёт PNG‑изображение в движок и выводит распознанную строку в консоль. Без внешних сервисов, без скрытой конфигурации — только код, который вы можете скопировать, вставить и запустить.

К концу руководства вы сможете **read text from image** файлы любого поддерживаемого формата и интегрировать результат в свои приложения.

---

## Что понадобится

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Aspose.OCR ориентирован на .NET Standard 2.0+, поэтому .NET 6+ обеспечивает лучший опыт выполнения |
| Visual Studio 2022 (or any C# IDE) | Для компиляции и отладки примера |
| Aspose.OCR NuGet package | Предоставляет класс `OcrEngine` и поддержку языков |
| A sample PNG containing text (e.g., `sample_cyrillic.png`) | Продемонстрирует **recognize text from PNG** и **read text from image** |

Install the package from the command line:

```bash
dotnet add package Aspose.OCR
```

---

## Шаг 1 – создание и настройка OCR‑движка

Первый шаг — создать экземпляр OCR‑движка. Этот объект содержит всю конфигурацию, необходимую для распознавания, такую как выбор языка и обработка изображений.

```csharp
using System;
using System.IO;
using Aspose.OCR;

class Program
{
    static void Main()
    {
        // Create an OCR engine instance – it will be reused for every image
        var ocrEngine = new OcrEngine();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The OcrEngine class abstracts the low‑level image‑processing pipeline.
        // Reusing a single instance reduces memory allocations and improves throughput.
```

**Pro tip:** Если вы планируете обрабатывать множество изображений в цикле, сохраняйте один и тот же экземпляр `OcrEngine` и меняйте только свойство `Image` между вызовами. Это избавляет от накладных расходов на повторную загрузку языковых данных.

---

## Шаг 2 – выбор языкового модуля

Aspose.OCR поддерживает более 60 языков. Чтобы получить точные результаты, необходимо указать движку, какие языки ожидать. Современный API использует свойство `Language` вместо отдельного метода `LoadModule`.

```csharp
        // Choose the language that matches the text in the picture
        ocrEngine.Language = Language.Cyrillic;   // or Language.English, Language.Japanese, etc.

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // The language module contains character dictionaries and statistical models.
        // Using the wrong language leads to garbled output, which defeats the purpose of **convert image to text**.
```

Если изображение содержит несколько языков, укажите язык, покрывающий большинство символов; Aspose.OCR автоматически обрабатывает смешанные скрипты.

---

## Шаг 3 – загрузка исходного изображения

OCR‑движок работает с классом `Image`, предоставляемым Aspose.OCR. Вы можете загружать JPEG, BMP, PNG, TIFF и многие другие форматы. Здесь мы загружаем PNG‑файл, расположенный в папке `Resources` проекта.

```csharp
        // Resolve a robust absolute path to the image file
        string imagePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources", "sample_cyrillic.png");

        // Load the image into the OCR engine
        ocrEngine.Image = Image.Load(imagePath);

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // Loading the image gives the engine direct access to pixel data,
        // which is essential for **read text from image** operations.
        // `Image.Load` also validates the file format and throws a clear
        // exception if the file is missing or corrupted.
```

**Common error:** Забытие правильного относительного пути приводит к `FileNotFoundException`. Использование `Path.Combine`, как показано, предотвращает эту проблему.

---

## Шаг 4 – запуск процесса распознавания

Вызов `Recognize()` запускает OCR‑конвейер. Он возвращает `true`, когда текст успешно обнаружен.

```csharp
        // Execute the OCR algorithm
        bool success = ocrEngine.Recognize();

        // ------------------------------------------------------------
        // Why this matters
        // ------------------------------------------------------------
        // `Recognize` performs preprocessing (binarization, noise removal),
        // segmentation, and character classification. The boolean result lets you
        // handle images that contain no readable text.
```

Если `success` равно `false`, вы можете получить диагностическую информацию из объекта `OcrResult`.

---

## Шаг 5 – вывод распознанной строки

Когда распознавание успешно, свойство `Text` результата содержит извлечённые символы. Это удовлетворяет требованию **convert image to text**.

```csharp
        if (success)
        {
            // Retrieve the OCR result object
            OcrResult result = ocrEngine.GetResult();

            // Print the recognized text to the console
            Console.WriteLine("Recognized text:");
            Console.WriteLine(result.Text);
        }
        else
        {
            // Get detailed error information from the result object
            OcrResult result = ocrEngine.GetResult();
            Console.WriteLine("OCR failed: " + result.ErrorMessage);
        }
    }
}
```

### Ожидаемый вывод в консоль

```
Recognized text:
Привет мир!
```

Точный вывод зависит от содержимого `sample_cyrillic.png`. Если изображение содержит английский текст, результат будет соответствующей английской строкой.

---

## Необязательно: обработка пакета изображений

Если вам нужно **extract text from image** файлы в папке, оберните логику в цикл. Один и тот же экземпляр `OcrEngine` переиспользуется для каждого файла.

```csharp
        // Example: read every PNG in the Resources folder
        string[] files = Directory.GetFiles(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Resources"), "*.png");

        foreach (var file in files)
        {
            ocrEngine.Image = Image.Load(file);
            if (ocrEngine.Recognize())
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] {result.Text}");
            }
            else
            {
                var result = ocrEngine.GetResult();
                Console.WriteLine($"[{Path.GetFileName(file)}] OCR failed: {result.ErrorMessage}");
            }
        }
```

Этот шаблон сохраняет низкое потребление памяти и демонстрирует, как эффективно обрабатывать пакеты **read text from image**.

---

## Советы для повышения точности

| Tip | Explanation |
|-----|-------------|
| **Pre‑process the image** | `ocrEngine.Image = Image.Load(...).ConvertToGrayscale().Binarize();` улучшает контраст перед распознаванием. |
| **Adjust the OCR configuration** | Установите `ocrEngine.Config.Deskew` или `ocrEngine.Config.NoiseRemoval` при работе со сканами, имеющими наклон. |
| **Use a high‑resolution source** | Изображения с разрешением ≥ 300 dpi дают более надёжные результаты. |
| **Validate the output** | Постобработайте `result.Text` с помощью regex или библиотек проверки орфографии, чтобы отловить артефакты OCR. |

---

## Часто задаваемые вопросы

**Q: Можно ли распознавать текст из файлов JPEG или BMP?**  
A: Да. Метод `Image.Load` автоматически определяет формат, поэтому тот же код работает с JPEG, BMP, TIFF и GIF.

**Q: Что если мое изображение содержит как кириллические, так и английские символы?**  
A: Установите язык, покрывающий оба скрипта, например `Language.Cyrillic`. Aspose.OCR может обрабатывать смешанные скрипты без дополнительных вызовов.

**Q: Есть ли способ получить оценку уверенности для каждого слова?**  
A: Начиная с Aspose.OCR 23.3, объект `OcrResult` предоставляет коллекцию `Words`, где каждый `Word` имеет свойство `Confidence`. Замените простой вывод `result.Text` на цикл, который читает эти значения, если нужна более детальная оценка.

---

## Заключение

Теперь у вас есть полный, готовый к продакшену пример, который **perform OCR on image** файлы с использованием Aspose.OCR в C#. Руководство пошагово показало создание движка, выбор подходящего языка, загрузку PNG‑изображения и вывод извлечённой строки — охватывая каждый шаг, необходимый для **extract text from image**, **convert image to text** и **recognize text from PNG**.

From here you can:

* Исследовать дополнительные языковые модули (`Language.Spanish`, `Language.Arabic` и т.д.)  
* Сохранить результат OCR в базе данных или поисковом индексе  
* 

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, которые опираются на техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как выполнять OCR в C# – извлекать текст из изображения с помощью Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-extract-text-from-image-using-aspose/)
- [Как выполнять OCR в C# – преобразовать изображение в текст с помощью Aspose OCR](/ocr/english/net/text-recognition/how-to-perform-ocr-in-c-convert-image-to-text-with-aspose-oc/)
- [Выполнение OCR на изображениях с Aspose.OCR для .NET – преобразовать изображение в текст](/ocr/english/net/image-and-drawing-recognition/perform-ocr-on-image/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}