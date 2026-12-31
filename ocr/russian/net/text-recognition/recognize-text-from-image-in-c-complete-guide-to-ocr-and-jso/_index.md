---
category: general
date: 2026-01-10
description: Узнайте, как распознавать текст с изображения, извлекать координаты текста
  и преобразовывать чек в JSON с помощью Aspose OCR в C#. Пошаговое руководство.
draft: false
keywords:
- recognize text from image
- how to extract text
- extract text coordinates
- convert receipt to json
language: ru
og_description: Распознавать текст с изображения в C# с помощью Aspose OCR. Это руководство
  показывает, как извлекать текст, получать координаты и преобразовывать чек в JSON.
og_title: распознавание текста с изображения – Полный учебник по OCR на C#
tags:
- OCR
- C#
- Aspose
title: Распознавание текста с изображения в C# – Полное руководство по OCR и JSON
url: /ru/net/text-recognition/recognize-text-from-image-in-c-complete-guide-to-ocr-and-jso/
---

# распознавание текста с изображения – Полный учебник по OCR на C#

Когда‑нибудь вам нужно было распознать текст с изображения, но вы не знали, какую библиотеку выбрать? Вы не одиноки. Во многих реальных приложениях — трекерах расходов, сканерах чеков или архиваторах документов — надёжное извлечение текста является первой преградой.  

В этом учебнике мы пройдемся по **как извлечь текст**, получим ограничивающие рамки и, наконец, **конвертировать чек в JSON** с использованием Aspose.OCR для .NET. К концу вы получите автономный проект C#, который берёт фото чека и выдаёт аккуратный JSON‑файл с оценками уверенности и координатами.

## Что понадобится

- **.NET 6.0 SDK** (или более поздняя версия). Старые фреймворки тоже работают, но .NET 6 — оптимальный вариант для современных библиотек.
- **Visual Studio 2022** или VS Code с расширением C#.
- **Aspose.OCR for .NET** пакет NuGet (`Aspose.OCR` и `Aspose.OCR.Output`). Вы можете установить его через консоль диспетчера пакетов:

```powershell
Install-Package Aspose.OCR
Install-Package Aspose.OCR.Output
```

- Пример изображения чека (например, `receipt.jpg`), помещённый в папку, которую вы укажете позже.

И всё—без дополнительных SDK, без нативных бинарных файлов, только чистый управляемый код.

## Шаг 1: Создать новый консольный проект

Для начала создайте консольное приложение. Это самый быстрый способ протестировать OCR без нагрузки UI.

```csharp
// Program.cs
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // We'll fill this in later.
        }
    }
}
```

> **Совет:** Держите папку проекта в порядке; создайте подпапку `Resources` и поместите туда `receipt.jpg`. Это упрощает работу с путями.

## Шаг 2: Загрузить изображение чека

Теперь мы действительно **распознаём текст с изображения**. Первый шаг — указать OCR‑движку файл.

```csharp
// Inside Main()
string imagePath = @"Resources/receipt.jpg";
if (!System.IO.File.Exists(imagePath))
{
    Console.WriteLine($"❌ Image not found at {imagePath}");
    return;
}

// Initialise the OCR engine
OcrEngine ocrEngine = new OcrEngine
{
    Image = ImageStream.FromFile(imagePath)
};

Console.WriteLine("✅ Image loaded successfully.");
```

Зачем мы оборачиваем загрузку простой проверкой существования? Потому что в продакшене вы часто имеете дело с пользовательскими загрузками, которые могут отсутствовать или быть повреждены. Раннее обнаружение проблемы спасает от непонятных исключений позже.

## Шаг 3: Выполнить OCR – **распознавание текста с изображения**

Имея изображение в памяти, мы просим Aspose **распознать текст с изображения**. Эта операция синхронна и возвращает богатый набор результатов.

```csharp
// Still inside Main()
try
{
    ocrEngine.Recognize();
    Console.WriteLine("🧠 OCR completed.");
}
catch (Exception ex)
{
    Console.WriteLine($"❗ OCR failed: {ex.Message}");
    return;
}
```

За кулисами Aspose запускает нейронную сеть, обученную на миллионах символов. Движок заполняет `ocrEngine.Text`, `ocrEngine.RecognitionResult` и коллекцию объектов `OcrRegion`, содержащих координаты. Именно это нам нужно для следующего шага.

## Шаг 4: **Как извлечь текст** – Получение сырой строки

Если вам нужен только простой текст (например, для быстрого поиска), вы можете взять его напрямую из движка:

```csharp
string plainText = ocrEngine.Text;
Console.WriteLine("\n--- Extracted Text ---");
Console.WriteLine(plainText);
```

Вы заметите разрывы строк там, где OCR обнаружил границы абзацев. Во многих сценариях сканирования чеков сырой текст достаточно, чтобы извлечь суммы, даты или названия продавцов с помощью простых регулярных выражений.

## Шаг 5: **извлечение координат текста** – Ограничивающие рамки для каждого слова

Часто необходимо знать *где* на изображении находится конкретный фрагмент текста — например, чтобы подсветить общую сумму в интерфейсе. Aspose предоставляет это через объекты `OcrRegion`.

```csharp
Console.WriteLine("\n--- Text Coordinates (extract text coordinates) ---");
foreach (var region in ocrEngine.RecognitionResult.Regions)
{
    // Each region represents a word or a line depending on the engine settings.
    string word = region.Text;
    var bounds = region.BoundingBox; // X, Y, Width, Height
    Console.WriteLine($"Word: \"{word}\" | Box: X={bounds.X}, Y={bounds.Y}, W={bounds.Width}, H={bounds.Height}");
}
```

Обратите внимание, что мы перебираем **извлечение координат текста** для каждого распознанного сегмента. Координаты относительны оригинальному изображению, поэтому их можно накладывать на графический холст или элемент HTML `<canvas>`.

## Шаг 6: **конвертировать чек в JSON** – Сохранение детальных результатов

Теперь наступает часть, связывающая всё вместе: нам нужна машинно‑читаемая структура, включающая текст, оценки уверенности и ограничивающие рамки. Aspose поставляется с `JsonSaveOptions`, что упрощает задачу.

```csharp
// Define where the JSON will be saved
string jsonPath = @"Resources/receipt.json";

// Configure JSON options to keep confidence and bounding boxes
JsonSaveOptions jsonOptions = new JsonSaveOptions
{
    IncludeConfidence = true,
    IncludeBoundingBoxes = true
};

// Save the OCR result
ocrEngine.Save(jsonPath, jsonOptions);
Console.WriteLine($"\n💾 Detailed OCR results saved to {jsonPath}");
```

Получившийся файл выглядит примерно так (сокращён для краткости):

```json
{
  "Regions": [
    {
      "Text": "Store",
      "Confidence": 0.99,
      "BoundingBox": { "X": 45, "Y": 120, "Width": 80, "Height": 20 }
    },
    {
      "Text": "Total",
      "Confidence": 0.97,
      "BoundingBox": { "X": 300, "Y": 560, "Width": 70, "Height": 22 }
    }
    // ... more regions ...
  ]
}
```

Теперь у вас есть артефакт **конвертировать чек в JSON**, который можно передать в последующие сервисы — например, API отчетов расходов, аналитические конвейеры или даже простой UI, рисующий прямоугольники вокруг каждого слова.

## Полный рабочий пример

Собрав все части вместе, представляем полный `Program.cs`, который вы можете скопировать‑вставить в свой проект:

```csharp
using System;
using Aspose.OCR;
using Aspose.OCR.Output;

namespace ReceiptOcrDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Load the image
            // -------------------------------------------------
            string imagePath = @"Resources/receipt.jpg";
            if (!System.IO.File.Exists(imagePath))
            {
                Console.WriteLine($"❌ Image not found at {imagePath}");
                return;
            }

            OcrEngine ocrEngine = new OcrEngine
            {
                Image = ImageStream.FromFile(imagePath)
            };
            Console.WriteLine("✅ Image loaded.");

            // -------------------------------------------------
            // 2️⃣ Run OCR – recognize text from image
            // -------------------------------------------------
            try
            {
                ocrEngine.Recognize();
                Console.WriteLine("🧠 OCR completed.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❗ OCR failed: {ex.Message}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Extract plain text (how to extract text)
            // -------------------------------------------------
            Console.WriteLine("\n--- Extracted Text ---");
            Console.WriteLine(ocrEngine.Text);

            // -------------------------------------------------
            // 4️⃣ Get coordinates (extract text coordinates)
            // -------------------------------------------------
            Console.WriteLine("\n--- Text Coordinates ---");
            foreach (var region in ocrEngine.RecognitionResult.Regions)
            {
                var box = region.BoundingBox;
                Console.WriteLine($"Word: \"{region.Text}\" | Box: X={box.X}, Y={box.Y}, W={box.Width}, H={box.Height}");
            }

            // -------------------------------------------------
            // 5️⃣ Save detailed JSON (convert receipt to json)
            // -------------------------------------------------
            string jsonPath = @"Resources/receipt.json";
            JsonSaveOptions jsonOptions = new JsonSaveOptions
            {
                IncludeConfidence = true,
                IncludeBoundingBoxes = true
            };
            ocrEngine.Save(jsonPath, jsonOptions);
            Console.WriteLine($"\n💾 JSON saved at {jsonPath}");
        }
    }
}
```

Запустите программу (`dotnet run`) и наблюдайте вывод в консоли. Откройте `Resources/receipt.json`, чтобы проверить структуру.

## Часто задаваемые вопросы и особые случаи

- **Что если изображение размыто?**  
  Aspose OCR работает лучше всего при 300 dpi и выше. Если получаете низкие оценки уверенности, рассмотрите применение фильтра резкости перед передачей изображения в движок.

- **Можно ли распознавать несколько языков?**  
  Да. Установите `ocrEngine.Language = Language.English | Language.Spanish;` перед вызовом `Recognize()`.

- **Как ограничить вывод только числами (например, суммами)?**  
  После получения простого текста выполните регулярное выражение вроде `\d+\.\d{2}` на `ocrEngine.Text`. Поскольку у нас уже есть координаты, вы можете сопоставить найденную строку с её регионом для визуального выделения.

- **Можно ли настроить формат JSON?**  
  Класс `JsonSaveOptions` предоставляет несколько флагов. Если нужен полностью кастомный схемат, вы можете пройтись по `ocrEngine.RecognitionResult.Regions` и сериализовать объекты самостоятельно с помощью `System.Text.Json`.

## Заключение

Мы только что продемонстрировали, как **распознавать текст с изображения** в C# с помощью Aspose.OCR, **как извлекать текст**, получать **координаты извлечённого текста**, и, наконец, **конвертировать чек в JSON**. Весь процесс реализован в одном простом в запуске консольном приложении, что делает его идеальным для прототипов или в качестве строительного блока в более крупных системах.

Следующие шаги? Попробуйте передать JSON во фронтенд, который рисует ограничивающие рамки, или подключить вывод к сервису отчётов расходов. Вы также можете поэкспериментировать с различными форматами изображений (PNG, TIFF) или пакетно обрабатывать папку с чеками.

Есть ещё вопросы по OCR, Aspose или работе с JSON? Оставьте комментарий ниже, и удачной разработки! 

![Пример изображения чека для распознавания текста с изображения](receipt.jpg "Пример изображения чека")
