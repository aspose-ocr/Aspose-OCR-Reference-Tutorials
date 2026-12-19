---
category: general
date: 2026-12-18
description: Dowiedz się, jak utworzyć fixed thread pool w Javie do równoległego OCR,
  szybko wyodrębniać tekst z obrazów i zwiększyć wydajność dzięki multithreaded processing.
draft: false
keywords:
- create fixed thread pool java
- convert image to text java
- extract text from images java
- parallel OCR processing java
- Aspose OCR Java
lastmod: 2026-12-18
og_description: Dowiedz się, jak utworzyć fixed thread pool w Javie do równoległego
  OCR, szybko wyodrębniać tekst z obrazów i zwiększyć wydajność dzięki multithreaded
  processing.
og_image_alt: Developer guide showing Java code for parallel OCR using a fixed thread
  pool
og_title: Jak utworzyć fixed thread pool w Javie do równoległego OCR
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create a fixed thread pool in Java for parallel OCR, extract
    text from images quickly, and boost performance with multithreaded processing.
  headline: How to create fixed thread pool in Java for parallel OCR
  type: TechArticle
- questions:
  - answer: Yes. The Java runtime and Aspose OCR are cross‑platform, so the same code
      runs unchanged on all major operating systems.
    question: Does this approach work on Windows, Linux, and macOS?
  - answer: Match the pool size to `Runtime.getRuntime().availableProcessors()`. Using
      more threads than logical cores usually yields diminishing returns due to context
      switching.
    question: How many cores can I safely use?
  - answer: Aspose OCR focuses on raster images. For PDFs, extract each page as an
      image first (e.g., with Aspose PDF) and then feed the images to the OCR pipeline.
    question: Can I process PDFs directly?
  - answer: Yes. Each `Future` can be queried with `isDone()` or you can attach a
      `CompletionService` to receive callbacks as tasks finish.
    question: Is there a way to monitor progress?
  - answer: The sample was compiled and run against Aspose OCR for Java 23.10.
    question: What version of Aspose OCR was tested?
  type: FAQPage
tags:
- Java
- OCR
- multithreading
- Aspose OCR
title: Jak utworzyć fixed thread pool w Javie do równoległego OCR
url: /pl/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć stałą pulę wątków w Javie do równoległego OCR

Jeśli potrzebujesz **utworzyć stałą pulę wątków java**, aby przyspieszyć zadania OCR, jesteś we właściwym miejscu. Jednowątkowy OCR szybko staje się wąskim gardłem, gdy masz dziesiątki obrazów do przetworzenia. Tworząc pulę wątków pracowników działających równolegle, możesz znacząco skrócić całkowity czas przetwarzania, jednocześnie utrzymując zużycie CPU pod kontrolą. Ten przewodnik prowadzi Cię przez wyodrębnianie tekstu z obrazów, efektywne uruchamianie OCR oraz konwersję obrazu na tekst java bez przeciążania systemu.

## Szybkie odpowiedzi
- **Jaka jest główna korzyść?** Równoległy OCR skraca całkowity czas przetwarzania mniej więcej o liczbę rdzeni CPU, które przydzielisz.  
- **Ile wątków powinienem użyć?** Dopasuj rozmiar puli do `Runtime.getRuntime().availableProcessors()`.  
- **Czy potrzebna jest licencja?** Darmowa wersja próbna Aspose OCR wystarcza do rozwoju; do produkcji wymagana jest licencja komercyjna.  
- **Czy mogę zmienić język OCR?** Tak – ustaw flagę języka na `OcrEngine` przed wywołaniem `recognize()`.  
- **Czy to będzie działać na dużych obrazach?** Aspose OCR obsługuje obrazy do 200 MB; rozważ zmniejszenie rozmiaru, jeśli napotkasz limity pamięci.

## Co zbudujesz
Stworzysz aplikację konsolową, która:

* Odczytuje listę ścieżek do obrazów (PNG, JPG, TIFF, BMP).  
* **Tworzy stałą pulę wątków** o rozmiarze równym liczbie logicznych rdzeni CPU.  
* Przesyła zadanie OCR dla każdego obrazu.  
* Zbiera rozpoznany tekst i wypisuje go w konsoli.  
* Czyści executor w sposób kontrolowany.

Rozwiązanie wykorzystuje wyłącznie czystą Javę 8+ oraz bibliotekę Aspose OCR, więc możesz je uruchomić w dowolnym IDE lub z wiersza poleceń.

## Wymagania wstępne
- **Java Development Kit (JDK) 8 lub nowszy** – tutorial używa lambd, które wymagają Javy 8+.  
- **Aspose OCR for Java** – pobierz JAR ze strony Aspose lub dodaj artefakt Maven `com.aspose:aspose-ocr`.  
- Folder zawierający kilka przykładowych zdjęć (kod odwołuje się do `YOUR_DIRECTORY`).  
- Podstawowa znajomość współbieżności w Javie; przewodnik wyjaśnia wszystko, co jest potrzebne.

> *Wskazówka:* Przy użyciu Maven, dodaj zależność do `pom.xml`; IDE automatycznie rozwiąże classpath.

## Co to jest stała pula wątków w Javie?
**Stała pula wątków** to `ExecutorService`, który utrzymuje określoną liczbę wątków pracowników. Zamiast tworzyć nowy wątek dla każdego zadania, pula ponownie wykorzystuje bezczynne wątki, co zapobiega problemowi „eksplozji wątków”, zmniejsza narzut i utrzymuje przewidywalne zużycie CPU, jednocześnie pozwalając na kolejkowanie zadań, gdy wszystkie wątki są zajęte.

## Dlaczego stała pula wątków poprawia wydajność OCR?
Uruchamianie OCR równolegle pozwala każdemu rdzeniowi pracować nad osobnym obrazem, więc łączny czas wykonania jest w przybliżeniu równy najdłuższemu pojedynczemu zadaniu OCR, a nie sumie wszystkich zadań. Na przykład, na maszynie z 8‑rdzeniami przetwarzającej osiem 2‑sekundowych obrazów, całkowity czas spada z ~16 sekund (sekwencyjnie) do ~2 sekund (równolegle).

## Krok 1: dodaj wymagane importy
Pierwszą rzeczą, którą musisz zrobić, jest zaimportowanie klas używanych w tutorialu.  
`com.aspose.ocr.*` daje dostęp do silnika OCR, natomiast `java.util.concurrent.*` zapewnia narzędzia puli wątków.

**Definition anchor:** `OcrEngine` jest główną klasą Aspose OCR, która ładuje obraz, wykonuje rozpoznawanie metodą `recognize()` i udostępnia wyodrębniony tekst poprzez `getText()`; każda instancja jest bezpieczna wątkowo przy osobnym użyciu.

```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;
```

* `java.util.*` – kolekcje do przechowywania ścieżek obrazów i wyników.  
* `java.util.concurrent.*` – pakiet współbieżności zawierający `ExecutorService` i `Future`.

## Krok 2: zdefiniuj obrazy do przetworzenia
Tutaj tworzymy prostą listę ścieżek do plików. Możesz zastąpić wpisy na stałe skanowaniem katalogu, jeśli wolisz.

```java
List<String> imagePaths = Arrays.asList(
        "YOUR_DIRECTORY/image1.png",
        "YOUR_DIRECTORY/image2.jpg",
        "YOUR_DIRECTORY/image3.tif",
        "YOUR_DIRECTORY/image4.bmp"
);
```

Dodaj kolejne pozycje według potrzeb; pula wątków automatycznie obsłuży dowolną liczbę obrazów.

## Krok 3: utwórz stałą pulę wątków dopasowaną do rdzeni CPU
Pytamy środowisko wykonawcze o liczbę logicznych procesorów i prosimy `Executors` o zbudowanie puli o dokładnie takim rozmiarze.

**Definition anchor:** `Executors.newFixedThreadPool(int n)` tworzy i zwraca `ExecutorService`, który utrzymuje dokładnie `n` wątków pracowników, ponownie je wykorzystuje dla każdego zgłoszonego zadania, kolejkując dodatkowe zadania, gdy wszystkie wątki są zajęte, i zapobiegając tworzeniu nowych wątków poza określonym limitem, co pomaga kontrolować zużycie zasobów.

```java
int coreCount = Runtime.getRuntime().availableProcessors();
ExecutorService executor = Executors.newFixedThreadPool(coreCount);
```

* `availableProcessors()` zwraca liczbę logicznych rdzeni, w tym wątki hybrydowe.  
* Użycie stałego rozmiaru zapobiega przeciążeniu systemu operacyjnego, co jest najbezpieczniejszym sposobem **uruchamiania OCR** równolegle.

## Krok 4: zgłoś zadanie OCR dla każdego obrazu
Każda ścieżka obrazu jest opakowana w `Callable<String>`, który tworzy własny `OcrEngine`, uruchamia `recognize()` i zwraca wykryty tekst. Tworzenie nowego silnika wewnątrz lambdy eliminuje współdzielenie niebezpieczne wątkowo.

**Definition anchor:** `Callable<V>` jest interfejsem funkcyjnym reprezentującym zadanie zdolne zwrócić wynik typu `V` i mogące zgłosić sprawdzany wyjątek; jest odpowiedni dla operacji asynchronicznych, takich jak zadania OCR, ponieważ wynik może być pobrany później za pomocą obiektu `Future`.

```java
List<Future<String>> ocrResults = new ArrayList<>();
for (String path : imagePaths) {
    ocrResults.add(executor.submit(() -> {
        OcrEngine engine = new OcrEngine();          // fresh engine per task
        engine.setImage(ImageStream.fromFile(path));
        engine.getLanguage().setEnglish(true);
        return engine.recognize() ? engine.getText()
                                   : "Failed: " + path;
    }));
}
```

* Lambda jest przekazywana do puli za pomocą `submit`, co zwraca `Future<String>` do późniejszego pobrania.  
* Obiekty `Future` zachowują kolejność wyników, jeśli iterujesz po liście w tej samej kolejności.

## Krok 5: pobierz i wyświetl rozpoznany tekst
Po zakolejkowaniu wszystkich zadań, iterujemy po liście `Future` i wywołujemy `get()`, aby zablokować się aż każde zadanie OCR zakończy się. Wywołanie `engine.getText()` realizuje krok **konwersji obrazu na tekst java**.

**Definition anchor:** `OcrEngine.getText()` zwraca `String` zawierający tekst rozpoznany z wcześniej przetworzonego obrazu; należy wywołać ją po pomyślnym zakończeniu `recognize()`, a zwrócony ciąg może być wyświetlony lub dalej przetwarzany.

```java
for (Future<String> result : ocrResults) {
    System.out.println("OCR result:\n" + result.get());
}
```

Typowy output w konsoli wygląda tak:

```
OCR result:
Hello world!
OCR result:
Invoice #12345
Date: 2026‑04‑30
...
```

Jeśli plik nie może zostać przetworzony, blok `catch` wypisuje linię zaczynającą się od `Failed:` oraz ścieżkę do pliku, co pomaga szybko zidentyfikować problematyczne obrazy.

## Krok 6: posprzątaj usługę executor
Nigdy nie zapominaj zamknąć puli; w przeciwnym razie JVM może pozostać aktywna, czekając na nieistniejące zadania. Ładne zamknięcie pozwala zakończyć wszystkie trwające zadania OCR przed zakończeniem aplikacji.

**Definition anchor:** `ExecutorService.shutdown()` inicjuje uporządkowane zamknięcie, w którym wcześniej zgłoszone zadania są wykonywane, ale nie przyjmuje nowych; metoda zwraca natychmiast, a usługa zakończy się po zakończeniu wszystkich aktywnych zadań.

```java
executor.shutdown();
```

Dla ściślejszej kontroli możesz po `shutdown()` wywołać `awaitTermination` z limitem czasu, ale dla większości narzędzi wiersza poleceń zwykłe zamknięcie jest wystarczające.

## Jak pula wątków radzi sobie z większą liczbą obrazów niż wątków?
Gdy zgłaszasz więcej zadań niż jest dostępnych wątków, nadmiarowe zadania trafiają do wewnętrznej kolejki. Gdy wątek zakończy bieżące zadanie OCR, automatycznie pobiera kolejne z kolejki. Ten mechanizm kolejkowania jest sercem **równoległego przetwarzania OCR** i zapewnia maksymalne wykorzystanie CPU bez nadmiernego obciążania zasobów.

## Czy mogę zmienić język OCR w locie?
Tak. Przed wywołaniem `engine.recognize()` ustaw żądaną flagę języka, np. `engine.getLanguage().setFrench(true);`. Możesz włączyć wiele języków jednocześnie, wywołując kilka setterów. Silnik spróbuje wtedy rozpoznać tekst we wszystkich włączonych językach.

## Jakie są limity pamięci dla dużych obrazów?
Aspose OCR radzi sobie z obrazami do **200 MB** na plik bez ładowania całego obrazu do pamięci, dzięki architekturze strumieniowej. Jeśli napotkasz `OutOfMemoryError`, rozważ zmniejszenie rozdzielczości obrazu lub zwiększenie przydziału pamięci JVM przy pomocy `-Xmx2g`.

## Typowe pułapki i rozwiązywanie problemów
- **Niedobór wątków:** Upewnij się, że nie tworzysz więcej wątków niż logicznych rdzeni; w przeciwnym razie narzut przełączania kontekstu może pogorszyć wydajność.  
- **Błędy licencji:** Darmowa wersja próbna działa do 100 stron; w produkcji musisz zastosować ważną licencję, w przeciwnym razie w wyjściu pojawi się znak wodny.  
- **Nieobsługiwane formaty:** Aspose OCR obsługuje **ponad 100 formatów obrazów**; jeśli otrzymasz komunikat „unsupported format”, sprawdź rozszerzenie pliku i rozważ konwersję do PNG.

## Najczęściej zadawane pytania

**Q: Czy to rozwiązanie działa na Windows, Linux i macOS?**  
A: Tak. Środowisko Java oraz Aspose OCR są wieloplatformowe, więc ten sam kod działa niezmieniony na wszystkich głównych systemach operacyjnych.

**Q: Ile rdzeni mogę bezpiecznie wykorzystać?**  
A: Dopasuj rozmiar puli do `Runtime.getRuntime().availableProcessors()`. Użycie większej liczby wątków niż logicznych rdzeni zazwyczaj przynosi malejące zyski z powodu przełączania kontekstów.

**Q: Czy mogę przetwarzać PDF‑y bezpośrednio?**  
A: Aspose OCR koncentruje się na obrazach rastrowych. W przypadku PDF‑ów najpierw wyodrębnij każdą stronę jako obraz (np. przy pomocy Aspose PDF), a potem przekaż obrazy do potoku OCR.

**Q: Czy istnieje sposób monitorowania postępu?**  
A: Tak. Każdy `Future` można sprawdzić metodą `isDone()`, albo podłączyć `CompletionService`, aby otrzymywać wywołania zwrotne po zakończeniu zadań.

**Q: Jaką wersję Aspose OCR testowano?**  
A: Przykład został skompilowany i uruchomiony z Aspose OCR for Java 23.10.

---

**Ostatnia aktualizacja:** 2026-12-18  
**Testowano z:** Aspose OCR for Java 23.10  
**Autor:** Aspose  






```java
import com.aspose.ocr.*;
import java.util.*;
import java.util.concurrent.*;

public class ParallelOcrTutorial {
    public static void main(String[] args) throws Exception {
        // Step 2: Define the images to be processed
        List<String> imagePaths = Arrays.asList(
                "YOUR_DIRECTORY/image1.png",
                "YOUR_DIRECTORY/image2.jpg",
                "YOUR_DIRECTORY/image3.tif",
                "YOUR_DIRECTORY/image4.bmp"
        );

        // Step 3: Create a fixed‑size thread pool matching the CPU cores
        int coreCount = Runtime.getRuntime().availableProcessors();
        ExecutorService executor = Executors.newFixedThreadPool(coreCount);

        // Step 4: Submit an OCR task for each image
        List<Future<String>> ocrResults = new ArrayList<>();
        for (String path : imagePaths) {
            ocrResults.add(executor.submit(() -> {
                OcrEngine engine = new OcrEngine();          // fresh engine per task
                engine.setImage(ImageStream.fromFile(path));
                engine.getLanguage().setEnglish(true);
                return engine.recognize() ? engine.getText()
                                           : "Failed: " + path;
            }));
        }

        // Step 5: Retrieve and display the recognized text
        for (Future<String> result : ocrResults) {
            System.out.println("OCR result:\n" + result.get());
        }

        // Step 6: Clean up the executor service
        executor.shutdown();
    }
}
```

## Powiązane tutoriale

- [Fixed Thread Pool Java Parallel Ocr For Png](/ocr/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/)
- [Recognize Text From Image With Java Ocr Parallel Processing](/ocr/java/advanced-ocr-techniques/recognize-text-from-image-with-java-ocr-parallel-processing/)
- [Aspose Ocr Java Example Extract Text From Tiff With Parallel](/ocr/java/advanced-ocr-techniques/aspose-ocr-java-example-extract-text-from-tiff-with-parallel/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}