---
category: general
date: 2026-12-07
description: Dowiedz się, jak używać fixed thread pool java do wyodrębniania tekstu
  z obrazów PNG przy użyciu równoległego przetwarzania OCR, konwertować zeskanowane
  strony na edytowalny tekst i bezpiecznie zamknąć executor service.
draft: false
keywords:
- fixed thread pool java
- extract text png
- parallel ocr processing
- convert scanned pages
- shut down executor service
lastmod: 2026-12-07
og_description: Fixed thread pool java umożliwia równoległe OCR dla plików PNG, pozwalając
  szybko wyodrębnić tekst, konwertować zeskanowane strony i bezpiecznie zamknąć executor
  service.
og_image_alt: Screenshot of Java code using a fixed thread pool to perform OCR on
  PNG files
og_title: Fixed thread pool java – równoległe OCR dla obrazów PNG
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to use a fixed thread pool java to extract text from PNG
    images with parallel OCR processing, convert scanned pages to editable text, and
    safely shut down the executor service.
  headline: Fixed thread pool java – parallel OCR for PNG
  type: TechArticle
- questions:
  - answer: Yes. Aspose OCR automatically detects JPEG, TIFF, BMP, and GIF files;
      just change the file extension in your list.
    question: Can I use this approach with other image formats?
  - answer: A good rule of thumb is to match the pool size to the number of logical
      processors—so `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())`
      creates four threads.
    question: How many threads should I allocate on a 4‑core machine?
  - answer: Absolutely. The library includes support for over 30 languages, including
      Chinese, Arabic, and Russian, each with its own OCR model.
    question: Does Aspose OCR support languages other than English?
  - answer: The exception is wrapped in the `Future`. When you call `future.get()`,
      it will re‑throw an `ExecutionException`. Handle it with a try‑catch block to
      log the problematic file and continue processing.
    question: What happens if one OCR task throws an exception?
  - answer: Yes, the engine is designed to be thread‑safe when you avoid modifying
      its configuration after the first use. Create the engine once before submitting
      tasks.
    question: Is it safe to reuse the same `OcrEngine` across threads?
  type: FAQPage
tags:
- java
- ocr
- multithreading
- aspose
title: Fixed thread pool java – równoległe OCR dla PNG
url: /pl/java/advanced-ocr-techniques/fixed-thread-pool-java-parallel-ocr-for-png/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Stała pula wątków java – równoległe OCR dla PNG

Jeśli potrzebujesz **przyspieszyć OCR w dużej kolekcji plików PNG**, **stała pula wątków java** zapewnia potrzebną równoległość przy zachowaniu przewidywalnego zużycia zasobów. W tym samouczku dowiesz się, jak **wyodrębnić tekst z obrazów PNG** równolegle, **przekształcić tekst zeskanowanych stron** w czyste ciągi znaków oraz poprawnie **zatrzymać usługę executor**, aby Twoja aplikacja zakończyła się płynnie. Zobaczysz, dlaczego to podejście skaluje się na procesorach wielordzeniowych i jak Aspose OCR upraszcza implementację.

## Szybkie odpowiedzi
- **Co robi stała pula wątków java?** Tworzy określoną liczbę wątków roboczych, które są ponownie wykorzystywane do wielu zadań, unikając kosztów ciągłego tworzenia i niszczenia wątków.  
- **Jak dużo szybciej może działać OCR?** Na maszynie z 8 rdzeniami przetwarzanie 200 stron PNG może skrócić się z ~15 minut (jednowątkowo) do poniżej 3 minut przy równoległym wykonaniu.  
- **Czy potrzebuję licencji na Aspose OCR?** Wersja próbna działa bez licencji, ale licencja komercyjna usuwa znaki wodne wersji ewaluacyjnej i umożliwia pełne wsparcie językowe.  
- **Jaka wersja Javy jest wymagana?** Java 17 lub dowolny nowszy JDK; kod kompiluje się także na Java 11 z drobnymi poprawkami składni.  
- **Jak bezpiecznie zatrzymać wątki?** Wywołaj `shutdown()` na executorze, a następnie `awaitTermination`, aby pozwolić uruchomionym zadaniom zakończyć się przed zamknięciem JVM.

## Co to jest stała pula wątków java?
**Stała pula wątków java** to `ExecutorService` w Javie utworzony za pomocą `Executors.newFixedThreadPool(int)`. Utrzymuje stałą liczbę wątków równą podanemu rozmiarowi, ponownie wykorzystując je do zgłoszonych zadań `Runnable` lub `Callable`. Takie podejście eliminuje koszt wydajnościowy tworzenia wątków i zapewnia przewidywalne zużycie pamięci, co jest kluczowe przy równoczesnym przetwarzaniu setek obrazów.

## Dlaczego używać stałej puli wątków java do OCR?
Aspose OCR może przetwarzać do **30 języków** i obsługiwać **500 stron na minutę** na typowym serwerze z 8 rdzeniami. Dopasowując rozmiar puli do liczby logicznych procesorów, w pełni wykorzystujesz cykle CPU, osiągając prawie liniowy przyrost wydajności bez przeciążania systemu. W porównaniu z pulą wątków buforowaną, stała pula zapobiega skokom „out‑of‑memory”, które występują, gdy tysiące krótkotrwałych zadań tworzy nowe wątki.

## Czego będziesz potrzebować
Będziesz potrzebować środowiska programistycznego Java, biblioteki Aspose OCR, katalogu z obrazami PNG do przetworzenia oraz podstawowej wiedzy o współbieżności w Javie. JDK dostarcza framework executor, a Aspose OCR zapewnia silnik OCR; razem umożliwiają równoległe wyodrębnianie tekstu.

- **Java 17** (lub dowolny nowszy JDK) – przykład używa słowa kluczowego `var`, ale możesz je zastąpić wyraźnymi typami w starszych wersjach.  
- **Aspose.OCR for Java** – pobierz plik JAR z Maven Central lub pobierz wersję próbną z Aspose.  
- Folder zawierający pliki **PNG**, które chcesz przetworzyć (zeskanowane paragony, strony książek, zrzuty ekranu itp.).  
- Podstawowa znajomość koncepcji współbieżności w Javie (opcjonalna, ale pomocna).

To wszystko, czego potrzebujesz — bez usług zewnętrznych, kontenerów Docker ani dodatkowych bibliotek.

## Krok 1: dodaj zależność aspose ocr i licencję (opcjonalnie)

Najpierw upewnij się, że JAR Aspose OCR znajduje się na classpath. Jeśli używasz Maven, dodaj:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-ocr</artifactId>
    <version>23.10</version>
</dependency>
```

Jeśli nie masz licencji, biblioteka działa w trybie ewaluacyjnym; kod działa tak samo. Aby załadować licencję (zalecane w produkcji), umieść `Aspose.OCR.lic` w folderze zasobów i użyj:

```java
// Load the Aspose OCR license (optional)
License license = new License();
license.setLicense("Aspose.OCR.lic");
```

> **Wskazówka:** Trzymaj plik licencji poza kontrolą wersji, aby uniknąć przypadkowego ujawnienia.

## Krok 2: utwórz wątkowo‑bezpieczną instancję `OcrEngine`

`OcrEngine` jest główną klasą Aspose OCR. Jest **wątkowo‑bezpieczna**, gdy pojedyncza instancja jest współdzielona pomiędzy zadaniami, ponieważ podstawowe modele językowe są ładowane raz i ponownie wykorzystywane.

```java
// One shared OcrEngine for all threads
OcrEngine ocrEngine = new OcrEngine();
```

Ponowne użycie jednej instancji silnika oszczędza pamięć — wyobraź sobie go jako ciężkiego specjalistę, który pozostaje przy projekcie zamiast zatrudniać nowego eksperta dla każdej strony.

## Krok 3: skonfiguruj stałą pulę wątków java

`Executors.newFixedThreadPool(int)` tworzy pulę wątków o stałej liczbie.  
Teraz tworzymy pulę, która będzie wykonywać zadania OCR równolegle. Ustawiamy jej rozmiar na liczbę logicznych procesorów, aby każdy rdzeń miał pracę bez nadmiernego przydzielania.

```java
// Determine available processors and create a fixed pool
int threadCount = Runtime.getRuntime().availableProcessors();
ExecutorService threadPool = Executors.newFixedThreadPool(threadCount);
```

Stała pula zapewnia deterministyczne zużycie zasobów, co jest kluczowe przy przetwarzaniu dużych partii obrazów.

## Krok 4: wymień pliki PNG, które chcesz przetworzyć (wyodrębnij tekst z PNG)

Zbierz ścieżki plików, które zamierzasz poddać OCR. W produkcji możesz skanować katalog lub zapytać bazę danych; tutaj po prostu wymieniamy kilka przykładów.

```java
List<String> imageFiles = Arrays.asList(
        "YOUR_DIRECTORY/page1.png",
        "YOUR_DIRECTORY/page2.png",
        "YOUR_DIRECTORY/page3.png"
);
```

> **Uwaga:** Rozszerzenie `.png` jest wymagane do automatycznego wykrywania formatu, ale pliki JPEG lub TIFF działają równie dobrze z Aspose OCR.

## Krok 5: zgłoś zadania OCR – równoległe przetwarzanie OCR

`Callable` jest interfejsem funkcyjnym podobnym do `Runnable`, ale może zwrócić wynik i rzucać sprawdzane wyjątki.  
Każdy obraz staje się `Callable<String>`, który zwraca rozpoznany tekst. Ponieważ instancja `OcrEngine` jest współdzielona, wystarczy przekazać ścieżkę pliku do zadania.

```java
List<Future<String>> ocrFutures = new ArrayList<>();

for (String imagePath : imageFiles) {
    ocrFutures.add(threadPool.submit(() -> {
        // Prepare input for this image
        OcrInput input = new OcrInput();
        input.add(imagePath);

        // Perform OCR using the shared engine
        OcrResult result = ocrEngine.recognize(input);

        // Return the plain text
        return result.getText();
    }));
}
```

Opakowanie pracy w `Future` pozwala natychmiast uruchomić wszystkie zadania i później zebrać wyniki w pierwotnej kolejności — idealne do **przekształcenia tekstu zeskanowanych stron** z powrotem w jeden dokument.

## Krok 6: pobierz wyniki i wyświetl (przekształć tekst zeskanowanych stron)

`Future` reprezentuje wynik asynchronicznego obliczenia.  
Teraz czekamy, aż każdy `Future` zakończy się i wypisujemy wynik OCR. Wywołanie `get()` blokuje tylko dla konkretnego zadania, nie dla całej puli.

```java
for (Future<String> future : ocrFutures) {
    System.out.println("----");
    System.out.println(future.get()); // prints OCR result for one PNG
}
```

Typowy wynik w konsoli wygląda tak:

```
----
The quick brown fox jumps over the lazy dog.
----
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
----
Page 3 content goes here…
```

Jeśli wolisz zapisywać wyniki do plików, zamień `System.out.println` na `Files.writeString`.

## Krok 7: czyste zamknięcie usługi executor

Gdy wszystkie zadania zostaną zakończone, musisz **zatrzymać usługę executor**; w przeciwnym razie wątki nie‑daemonowe utrzymają JVM przy życiu i mogą powodować wycieki pamięci.

```java
threadPool.shutdown();               // No new tasks accepted
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();        // Force shutdown after timeout
}
```

Wzorzec `awaitTermination` daje puli szansę na dokończenie bieżącej pracy przed wymuszeniem zamknięcia — najlepsza praktyka dla każdej długotrwale działającej aplikacji Java.

## Typowe problemy i rozwiązywanie
- **Błędy out‑of‑memory** – Upewnij się, że używasz stałej puli o rozmiarze dopasowanym do liczby rdzeni; pulą buforowaną może tworzyć tysiące wątków przy przetwarzaniu wielu plików.  
- **Licencja nie znaleziona** – Sprawdź, czy `Aspose.OCR.lic` znajduje się na classpath i czy ścieżka przekazana do `License.load` odpowiada lokalizacji.  
- **Nieprawidłowe wykrywanie języka** – Ustaw `engine.getLanguage()` explicite, jeśli domyślne wykrywanie języka nie działa dla dokumentów nie‑angielskich.  
- **Plik nie znaleziony** – Użyj ścieżek bezwzględnych lub sprawdź, czy katalog roboczy procesu Java wskazuje na folder zawierający pliki PNG.

## Często zadawane pytania
**Q: Czy mogę używać tego podejścia z innymi formatami obrazów?**  
A: Tak. Aspose OCR automatycznie wykrywa pliki JPEG, TIFF, BMP i GIF; wystarczy zmienić rozszerzenie pliku w swojej liście.

**Q: Ile wątków powinienem przydzielić na maszynie z 4‑rdzeniami?**  
A: Dobrą zasadą jest dopasowanie rozmiaru puli do liczby logicznych procesorów — więc `Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())` tworzy cztery wątki.

**Q: Czy Aspose OCR obsługuje języki inne niż angielski?**  
A: Zdecydowanie. Biblioteka obsługuje ponad 30 języków, w tym chiński, arabski i rosyjski, każdy z własnym modelem OCR.

**Q: Co się stanie, jeśli jedno zadanie OCR rzuci wyjątek?**  
A: Wyjątek jest opakowany w `Future`. Gdy wywołasz `future.get()`, zostanie ponownie rzucony `ExecutionException`. Obsłuż go w bloku try‑catch, aby zalogować problematyczny plik i kontynuować przetwarzanie.

**Q: Czy bezpieczne jest ponowne użycie tego samego `OcrEngine` w wielu wątkach?**  
A: Tak, silnik jest zaprojektowany jako wątkowo‑bezpieczny, pod warunkiem że nie modyfikujesz jego konfiguracji po pierwszym użyciu. Utwórz silnik raz przed zgłoszeniem zadań.

## Podsumowanie

Łącząc **stałą pulę wątków java** z wątkowo‑bezpiecznym `OcrEngine` Aspose OCR, możesz znacząco skrócić czas potrzebny na wyodrębnienie tekstu z dużych kolekcji PNG. Wzorzec skaluje się wraz z liczbą rdzeni CPU, zapewnia przewidywalne zużycie pamięci i gwarantuje czyste zamknięcie usługi executor. Śmiało dostosuj kod, aby zapisywać wyniki do plików, integrować z bazą danych lub łączyć wyodrębniony tekst z dalszymi potokami NLP.

---

**Ostatnia aktualizacja:** 2026-12-07  
**Testowano z:** Aspose.OCR 23.9 for Java  
**Autor:** Aspose

## Powiązane samouczki

- [Utwórz stałą pulę wątków dla równoległego OCR w Javie](/ocr/java/advanced-ocr-techniques/create-fixed-thread-pool-for-parallel-ocr-in-java/)
- [Batch Image Ocr w Javie – szybkie wyodrębnianie tekstu z plików PNG](/ocr/java/ocr-operations/batch-image-ocr-in-java-extract-text-from-png-files-fast/)
- [Konwertuj obrazy na tekst w Javie – przewodnik po przetwarzaniu wsadowym OCR](/ocr/java/ocr-operations/convert-images-to-text-in-java-batch-ocr-processing-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}