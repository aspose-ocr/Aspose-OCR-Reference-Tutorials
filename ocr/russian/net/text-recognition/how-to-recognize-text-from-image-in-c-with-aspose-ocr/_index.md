---
category: general
date: 2026-12-29
description: Узнайте, как распознавать текст с изображения в C# с помощью Aspose.OCR.
  Руководство охватывает извлечение текста из JPG, преобразование изображения в текст,
  загрузку языковых данных и настройку языка OCR.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- recognize text from image in C#
- extract text from jpg
- convert image to text
- download language data
- set OCR language
language: ru
lastmod: 2026-12-29
og_description: Распознавайте текст с изображения в C# с помощью Aspose.OCR. Следуйте
  этому пошаговому руководству, чтобы извлечь текст из JPG, преобразовать изображение
  в текст, загрузить языковые данные и установить язык OCR.
og_image_alt: Console window showing recognized text output from an image
og_title: Распознавание текста на изображении в C# — полное руководство по Aspose.OCR
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  headline: How to recognize text from image in C# with Aspose.OCR
  type: TechArticle
- description: Learn how to recognize text from image in C# using Aspose.OCR. The
    guide covers extracting text from jpg, converting image to text, downloading language
    data and setting OCR language.
  name: How to recognize text from image in C# with Aspose.OCR
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 SDK or later
      | Provides the runtime for the console app. | | Visual Studio 2022 (or any C#
      IDE) | Allows you to compile and run the sample. | | Aspose.OCR for .NET NuGet
      package | Supplies the `OcrEngine` class used to **recognize text fro'
  - name: Why each line matters
    text: '* **Create an OCR engine instance** – `OcrEngine` encapsulates all OCR
      functionality; you need one per recognition task. * **Set OCR language** – Selecting
      the proper language improves accuracy. Aspose.OCR supports over 70 languages;
      the example uses Russian. * **Automatic language data download** –'
  - name: Recognizing other languages
    text: 'Replace the language assignment with any other `OcrLanguage` enum value:'
  - name: Auto‑detecting language
    text: Aspose.OCR can auto‑detect the script if you set `OcrLanguage.Auto`. The
      engine will try to **download language data** for each detected language.
  - name: Processing PNG, BMP, or TIFF files
    text: The same code works for PNG, BMP, TIFF, or even PDF pages (when converted
      to images first). Just change the file extension in `FromFile`.
  - name: Downscaling large images
    text: 'For very high‑resolution pictures you may want to downscale to improve
      speed:'
  - name: Error handling
    text: 'Wrap the recognition call in a try‑catch block to handle network failures
      during **download language data**:'
  - name: Next steps
    text: '* Loop over a folder of images to **extract text from jpg** in bulk. *
      Combine OCR output with Azure Cognitive Search to make scanned documents searchable.
      * Experiment with **set OCR language** to `OcrLanguage.Auto` for multilingual
      documents.'
  type: HowTo
tags:
- Aspose.OCR
- C#
- OCR
title: Как распознать текст на изображении в C# с помощью Aspose.OCR
url: /ru/net/text-recognition/how-to-recognize-text-from-image-in-c-with-aspose-ocr/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как распознать текст на изображении в C# с помощью Aspose.OCR

Если вам нужно **распознать текст на изображении в C#**, этот учебник покажет готовое решение. С помощью Aspose.OCR вы можете извлекать текст из jpg‑файлов, преобразовывать изображение в текст, автоматически загружать языковые данные и задавать язык OCR всего несколькими строками кода.

Вы завершите руководство полным консольным приложением, которое выводит распознанные символы в терминал. Никаких внешних инструментов, никаких ручных языковых пакетов — Aspose.OCR делает всё за вас.

## Что вы создадите

* Консольное приложение C#, которое загружает JPEG‑изображение.  
* Приложение создаёт OCR‑движок, выбирает нужный язык и запускает распознавание.  
* Распознанная строка выводится в консоль, демонстрируя надёжный рабочий процесс **extract text from jpg**.

### Требования

| Требование | Причина |
|-------------|--------|
| .NET 6.0 SDK или новее | Предоставляет среду выполнения для консольного приложения. |
| Visual Studio 2022 (или любой IDE для C#) | Позволяет собрать и запустить пример. |
| Aspose.OCR for .NET NuGet package | Содержит класс `OcrEngine`, используемый для **recognize text from image**. |
| JPEG‑изображение с чётким текстом (английским, русским и т.д.) | Используется для **extract text from jpg** и **convert image to text**. |

> **Pro tip:** При первом запуске программы Aspose.OCR автоматически **download language data**, поэтому вам не нужно поставлять языковые пакеты вместе с приложением.

## Шаг 1: Установите пакет Aspose.OCR NuGet

Откройте терминал в папке проекта и выполните:

```bash
dotnet add package Aspose.OCR
```

Эта команда добавит последнюю библиотеку Aspose.OCR в ваш файл проекта, позволяя использовать класс `OcrEngine`.

## Шаг 2: Создайте новый консольный проект (если у вас его ещё нет)

```bash
dotnet new console -n OcrDemo
cd OcrDemo
```

Это создаст минимальную программу на C#, в которую вы вставите код OCR.

## Шаг 3: Напишите код OCR

Замените сгенерированный `Program.cs` следующим полным примером. Каждая строка прокомментирована, чтобы вы понимали **почему** она нужна.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // 1️⃣ Create an OCR engine instance.
        OcrEngine ocrEngine = new OcrEngine();

        // 2️⃣ Set the language you want to recognize.
        // The required language data will be downloaded automatically on first use.
        ocrEngine.Language = OcrLanguage.Russian;   // use OcrLanguage.English, OcrLanguage.Spanish, etc.

        // 3️⃣ Load the image that contains the text.
        // ImageStream.FromFile works with JPEG, PNG, BMP, and many other formats.
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // 4️⃣ Run the OCR operation.
        // Recognize() returns the plain string that the engine detected.
        string recognizedText = ocrEngine.Recognize();

        // 5️⃣ Output the result to the console.
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

### Почему важна каждая строка

* **Создать экземпляр OCR‑движка** – `OcrEngine` инкапсулирует всю функциональность OCR; нужен один экземпляр на задачу распознавания.  
* **Установить язык OCR** – Выбор правильного языка повышает точность. Aspose.OCR поддерживает более 70 языков; в примере используется русский.  
* **Автоматическая загрузка языковых данных** – Если данные языка отсутствуют локально, движок обращается к облачному репозиторию Aspose, скачивает их и кэширует для последующих запусков.  
* **Загрузить изображение** – `ImageStream.FromFile` читает файл с диска. Вы можете заменить путь на любой JPEG, из которого нужно **extract text from jpg**.  
* **Распознать** – Этот единственный вызов выполняет всю тяжёлую работу, превращая визуальное содержимое в строку, т.е. **convert image to text**.  
* **Вывести результат** – Показ вывода подтверждает успешное выполнение OCR.

## Шаг 4: Запустите программу

Из папки проекта выполните:

```bash
dotnet run
```

При первом запуске вы увидите небольшую полосу прогресса загрузки, пока скачиваются русские языковые данные. После завершения загрузки консоль выведет что‑то вроде:

```
Recognized text:
Пример текста на изображении
```

Если вывод выглядит «крякозябрами», проверьте, действительно ли на изображении чёткие символы и правильный ли указан путь к файлу.

## Шаг 5: Общие варианты и граничные случаи

### Распознавание других языков

Замените присвоение языка на любое другое значение перечисления `OcrLanguage`:

```csharp
ocrEngine.Language = OcrLanguage.English;   // for English text
ocrEngine.Language = OcrLanguage.Spanish;   // for Spanish
```

### Автоопределение языка

Aspose.OCR может автоматически определять скрипт, если задать `OcrLanguage.Auto`. Движок попытается **download language data** для каждого обнаруженного языка.

```csharp
ocrEngine.Language = OcrLanguage.Auto;
```

### Обработка PNG, BMP или TIFF файлов

Тот же код работает с PNG, BMP, TIFF и даже PDF‑страницами (после их преобразования в изображения). Просто измените расширение файла в `FromFile`.

### Уменьшение размеров больших изображений

Для очень высокоразрешённых картинок может потребоваться уменьшить масштаб для ускорения работы:

```csharp
ocrEngine.Image = ImageStream.FromFile("large_image.jpg")
                             .Resize(1024, 0); // width = 1024 px, height is calculated automatically
```

### Обработка ошибок

Обёрните вызов распознавания в блок `try‑catch`, чтобы обработать сетевые сбои во время **download language data**:

```csharp
try
{
    string recognizedText = ocrEngine.Recognize();
    Console.WriteLine(recognizedText);
}
catch (Exception ex)
{
    Console.Error.WriteLine($"OCR failed: {ex.Message}");
}
```

## Шаг 6: Полный исходный файл для копирования

Ниже приведён полностью самодостаточный `Program.cs`. Скопируйте его в ваш консольный проект, замените путь к изображению, и вы сразу сможете **recognize text from image**.

```csharp
using Aspose.OCR;
using System;

class Program
{
    static void Main()
    {
        // Create OCR engine
        OcrEngine ocrEngine = new OcrEngine();

        // Set language (download language data automatically if needed)
        ocrEngine.Language = OcrLanguage.Russian; // change to English, Spanish, etc. as required

        // Load JPEG image (you can also use PNG, BMP, etc.)
        ocrEngine.Image = ImageStream.FromFile("YOUR_DIRECTORY/sample_image.jpg");

        // Perform OCR
        string recognizedText = ocrEngine.Recognize();

        // Display result
        Console.WriteLine("Recognized text:");
        Console.WriteLine(recognizedText);
    }
}
```

## Заключение

Теперь вы знаете, как **recognize text from image in C#** с помощью Aspose.OCR. В руководстве рассмотрены все шаги — от установки NuGet‑пакета, **set OCR language**, автоматической **download language data**, до **extract text from jpg** и **convert image to text**. На этой основе вы можете расширять решение для пакетной обработки, интегрировать его в веб‑API или комбинировать с другими AI‑сервисами.

### Следующие шаги

* Пройтись по папке с изображениями, чтобы **extract text from jpg** массово.  
* Объединить вывод OCR с Azure Cognitive Search, чтобы сканированные документы стали поисковыми.  
* Поэкспериментировать с **set OCR language** = `OcrLanguage.Auto` для многоязычных документов.  

Счастливого кодинга и приятного превращения изображений в поисковый текст!

## Что стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы вы могли освоить дополнительные возможности API и исследовать альтернативные подходы в своих проектах.

- [Как скачать языковые данные OCR и извлечь текст из изображения](/ocr/english/net/ocr-configuration/how-to-download-ocr-language-and-extract-text-from-an-image/)
- [Распознавание текста на изображении в C# с использованием Aspose OCR – Полное руководство](/ocr/english/net/text-recognition/recognize-text-from-image-in-c-using-aspose-ocr-complete-gui/)
- [Распознавание арабского текста на изображении – Полное руководство на C# с Aspose OCR](/ocr/english/net/text-recognition/recognize-arabic-text-from-image-complete-c-guide-using-aspo/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}