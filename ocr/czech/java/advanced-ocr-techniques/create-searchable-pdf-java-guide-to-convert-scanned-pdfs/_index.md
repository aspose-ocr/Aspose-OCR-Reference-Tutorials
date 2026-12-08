---
category: general
date: 2026-12-07
description: Vytvořte prohledávatelný PDF ze skenovaného PDF pomocí Aspose OCR v Java.
  Naučte se převádět skenované PDF, komprimovat obrázky PDF a efektivně rozpoznávat
  OCR v PDF.
draft: false
keywords:
- create searchable pdf
- convert scanned pdf
- compress pdf images
- recognize pdf ocr
- extract text pdf
lastmod: 2026-12-07
og_description: Vytvořte prohledávatelný PDF ze skenovaného PDF pomocí Aspose OCR
  v Java. Tento podrobný průvodce ukazuje, jak převádět skenované PDF, komprimovat
  obrázky a rozpoznávat OCR s kvantifikovanými výkonnostními údaji.
og_image_alt: Searchable PDF created from scanned document – before and after illustration
og_title: Vytvořte prohledávatelný PDF v Java – převod naskenovaných PDF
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
title: Vytvořte prohledávatelný PDF – Java průvodce pro převod naskenovaných PDF
url: /cs/java/advanced-ocr-techniques/create-searchable-pdf-java-guide-to-convert-scanned-pdfs/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření prohledávatelného PDF – Java průvodce převodem naskenovaných PDF

Už jste někdy potřebovali **vytvořit prohledávatelný PDF** z hromady naskenovaných dokumentů? Je to častý problém—vaše PDF vypadají v pořádku, ale nemůžete použít *Ctrl + F* k vyhledání čehokoli. Dobrá zpráva? Několika řádky Java a Aspose OCR můžete proměnit tyto PDF obsahující jen obrázky na plně prohledávatelné soubory, **převést naskenovaný PDF** na text a dokonce výsledek zmenšit **kompresí obrázků PDF**.  

V tomto tutoriálu projdeme kompletním, spustitelným příkladem, vysvětlíme, proč je každé nastavení důležité, a ukážeme vám, jak upravit proces pro okrajové případy jako vícestránkové skeny nebo obrázky s nízkým rozlišením. Na konci budete mít robustní, připravený k nasazení úryvek kódu, který **recognize pdf ocr** spolehlivě rozpozná a vytvoří úhledný prohledávatelný dokument.

---

## Rychlé odpovědi
- **Jaká je hlavní třída pro OCR v Aspose?** `OcrEngine` provádí veškerou rozpoznávací práci.  
- **Mohu zachovat původní naskenovaný obrázek ve výstupu?** Ano—nastavte `setEmbedOriginalImages(true)`.  
- **Které DPI poskytuje nejlepší rovnováhu mezi kvalitou a velikostí?** 300 dpi se doporučuje pro většinu právních archivů.  
- **Jak mohu snížit konečnou velikost PDF?** Aktivujte `setCompressImages(true)` pro bezztrátovou PNG kompresi.  
- **Potřebuji licenci pro produkční použití?** Je vyžadována komerční licence; pro hodnocení stačí bezplatná zkušební verze.

## Co je vytvoření prohledávatelného PDF?
Proces **vytvoření prohledávatelného PDF** přidá neviditelnou textovou vrstvu do PDF obsahujícího jen obrázek, aby se jeho obsah stal prohledávatelným a výběrným. To se dosáhne spuštěním OCR na každé stránce, extrahováním Unicode textu a vložením tohoto textu pod původní bitmapu.

## Proč použít Aspose OCR pro Javu?
Aspose OCR podporuje **více než 50 jazyků**, dokáže zpracovat **až 500 stránek za minutu** na standardním 3,2 GHz serveru a poskytuje vestavěnou kompresi obrázků PDF. Tyto kvantifikované schopnosti z něj činí spolehlivou volbu pro rozsáhlé projekty digitalizace dokumentů, kde jsou rychlost a přesnost kritické.

## Co budete potřebovat

- **Java 17** (nebo jakýkoli aktuální JDK; API je nezávislé na JDK)  
- **Aspose.OCR pro Javu** knihovna – získáte z Maven Central (`com.aspose:aspose-ocr`)  
- Naskenovaný PDF (pouze obrázek), který chcete učinit prohledávatelným  
- IDE nebo textový editor, ve kterém se cítíte pohodlně (IntelliJ, VS Code, Eclipse…)  

Žádné těžké frameworky, žádné externí služby—pouze čistá Java a jediný třetí‑stranný JAR.

![příklad vytvoření prohledávatelného PDF](placeholder-image.png "Ilustrace prohledávatelného PDF vytvořeného ze skenovaného dokumentu")

[příklad vytvoření prohledávatelného PDF](placeholder-image.png "Ilustrace prohledávatelného PDF vytvořeného ze skenovaného dokumentu")

*Popisek obrázku:* **create searchable pdf** ilustrace ukazující před‑a‑po naskenovaného PDF převedeného na prohledávatelný text.

## Krok 1 – inicializace OCR enginu

`OcrEngine` je jádrová třída Aspose.OCR, která provádí optické rozpoznávání znaků na obrázcích a PDF.  
První věc, kterou musíte udělat, je vytvořit instanci `OcrEngine`. Považujte ji za mozek, který bude analyzovat každou bitmapu v PDF a vydávat Unicode znaky.  

```java
import com.aspose.ocr.*;

public class PdfToSearchableDemo {
    public static void main(String[] args) throws Exception {

        // Initialise the OCR engine – this object holds licensing info and global settings
        OcrEngine ocrEngine = new OcrEngine();
```

> **Tip:** Pokud plánujete zpracovávat mnoho PDF po sobě, znovu použijte stejný `OcrEngine` místo vytváření nového při každém spuštění. Ušetří to několik milisekund a sníží zatížení paměti.

## Krok 2 – konfigurace OCR možností specifických pro PDF

Aspose vám umožňuje jemně doladit, jak je výstupní PDF vytvořeno. Tři níže uvedená nastavení jsou nejvíce vlivná pro **compress pdf images**, zatímco zachovávají prohledatelnost.

```java
        // Configure PDF‑specific options
        PdfOcrOptions pdfOcrOptions = new PdfOcrOptions();
        pdfOcrOptions.setOutputDpi(300);                 // Higher DPI = better text recognition
        pdfOcrOptions.setCompressImages(true);           // Shrinks the final file size
        pdfOcrOptions.setEmbedOriginalImages(true);      // Keeps the visual look of the original scan
```

- **Výstupní DPI** – 300 dpi je optimální; nižší hodnoty zrychlí proces, ale mohou minout malé fonty.  
- **CompressImages** – aktivuje pod kapotou bezztrátovou PNG kompresi; prohledávatelné PDF zůstane ostré, ale lehčí.  
- **EmbedOriginalImages** – bez tohoto příznaku by engine zahodil původní rastr, zanechávajíc jen neviditelný text. Zachování obrázku zajišťuje, že PDF vypadá přesně jako sken, což vyžaduje mnoho týmů pro shodu.

## Krok 3 – načtení vašeho naskenovaného PDF do `OcrInput`

`OcrInput` je obal, který umožňuje Aspose číst jeden nebo více zdrojových souborů (PDF, PNG, JPEG) jako jediné OCR úkol.  
Aspose čte zdrojový soubor přes obal `OcrInput`. Můžete přidat více souborů, ale pro tuto ukázku se zaměříme na jediný **image PDF**.

```java
        // Load the scanned PDF (image‑only) into an OcrInput object
        OcrInput ocrInput = new OcrInput();
        ocrInput.add("YOUR_DIRECTORY/input.pdf");   // <- replace with the path to your file
```

> **Proč nepředat jen `File`?** Použití `OcrInput` vám dává flexibilitu spojit několik PDF nebo dokonce smíchat soubory obrázků (PNG, JPEG) před OCR. Je to doporučený vzor, když **convert scanned pdf**, který může být rozdělen do více zdrojů.

## Krok 4 – provedení OCR a získání prohledávatelného PDF jako pole bytů

Metoda `recognize` vrací pole bytů, které obsahuje nově vytvořené PDF.  

```java
        // Perform OCR – the result is a byte array representing the searchable PDF
        byte[] searchablePdfBytes = ocrEngine.recognizePdf(ocrInput, pdfOcrOptions);
```

Pokud potřebujete surový text pro jiné účely (např. indexování), můžete také zavolat `ocrEngine.recognize(ocrInput)`, která vrací `String`. Pro cíl **create searchable pdf** je však pole bytů to, co zapíšete na disk.

## Krok 5 – uložení prohledávatelného PDF na disk

Java NIO umožňuje zápis pole bytů jedním řádkem.  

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

Když otevřete `searchable_output.pdf` v Adobe Acrobat nebo jakémkoli moderním prohlížeči, všimnete si, že nyní můžete text vybírat, kopírovat a vyhledávat—přesně to, co slibuje transformace **image pdf to text**.

## Volitelné: převod naskenovaného PDF na prostý text

Někdy potřebujete jen extrahovaný prostý text, ne nové PDF. Můžete znovu použít stejný engine:

```java
        // Optional: extract plain text from the scanned PDF
        String extractedText = ocrEngine.recognize(ocrInput).getText();
        java.nio.file.Files.write(
                java.nio.file.Paths.get("YOUR_DIRECTORY/extracted_text.txt"),
                extractedText.getBytes()
        );
```

Tento úryvek ukazuje, jak snadné je **recognize pdf ocr** pro následné zpracování, jako je napájení vyhledávacího indexu nebo provádění analýzy přirozeného jazyka.

## Jak mohu dále komprimovat obrázky PDF pro menší soubory?

Pro dosažení menší velikosti souboru nejprve povolte vestavěný příznak komprese obrázků, poté zvažte down‑sampling zdrojových obrázků před OCR. Snížení DPI z 300 na 150 sníží rasterová data přibližně na polovinu, přičemž většina textu zůstane čitelná. Po OCR můžete také použít další kompresi na úrovni PDF, jako je optimalizace objektových streamů. Otestujte různá nastavení DPI na reprezentativním vzorku, abyste našli optimální rovnováhu mezi velikostí a přesností rozpoznání.

```java
        // Downscale each page image to 150 dpi before OCR (reduces size dramatically)
        pdfOcrOptions.setOutputDpi(150);
```

Snížení DPI sníží velikost souboru přibližně na polovinu, ale otestujte čitelnost—některé fonty se pod 150 dpi stanou nečitelnými. Kompromis mezi **compress pdf images** a přesností OCR je něco, co rozhodnete na základě vašich úložných omezení.

## Vysvětlení nastavení Recognize PDF OCR

| Nastavení                | Účinek na výstup                         | Typický případ použití                                   |
|--------------------------|------------------------------------------|----------------------------------------------------------|
| `setOutputDpi(int)`      | Řídí rozlišení rastru výstupu OCR        | Archiv s vysokou kvalitou (300 dpi) vs. lehké webové PDF (150 dpi) |
| `setCompressImages`      | Povoluje PNG kompresi                     | Když potřebujete posílat PDF e-mailem nebo ukládat do cloudu |
| `setEmbedOriginalImages` | Udržuje původní sken viditelný            | Právní nebo shodové dokumenty, které musí zachovat původní vzhled |
| `setLanguage` (optional) | Vynutí jazykový model (např. "eng")      | Vícejazyčné korpusy, kde výchozí automatické rozpoznání může selhat |

## Image PDF na text – běžné úskalí a jak se jim vyhnout

1. **Nízké rozlišení skenů** – přesnost OCR výrazně klesá pod 150 dpi. Před předáním Aspose zdroj upscale, nebo požádejte skener o vyšší DPI.  
2. **Otočené stránky** – pokud jsou stránky naskenovány na bok, povolte auto‑rotaci: `pdfOcrOptions.setAutoRotate(true);`.  
3. **Šifrované PDF** – engine nemůže číst soubory chráněné heslem; nejprve je dešifrujte pomocí `PdfDocument` z Aspose.PDF.  
4. **Smíšený rastr a text** – některé PDF již obsahují skrytou textovou vrstvu. Opětovné spuštění OCR může duplikovat text. Použijte `PdfOcrOptions.setSkipExistingText(true);` pro zachování původní vrstvy.  

Řešením těchto problémů zajistíte, že vaše pipeline **create searchable pdf** bude robustní napříč reálnými kolekcemi dokumentů.

## Často kladené otázky

**Q: Můžu to spustit na bezhlavém Linux serveru?**  
A: Ano. Aspose.OCR pro Javu nemá žádné UI závislosti a funguje plně v headless režimu.

**Q: Podporuje knihovna jazyky kromě angličtiny?**  
A: Podporuje více než 50 jazyků, včetně francouzštiny, němčiny, čínštiny a arabštiny. Jazyk nastavíte pomocí `ocrEngine.setLanguage("eng")` nebo příslušného ISO kódu.

**Q: Jak velké PDF mohu zpracovat najednou?**  
A: Aspose.OCR zvládne PDF až do velikosti 2 GB; pro větší soubory rozdělte dokument na menší části před OCR.

**Q: Zůstane po kompresi zachována původní kvalita obrázku?**  
A: Aktivace `setCompressImages(true)` použije bezztrátovou PNG kompresi, takže vizuální kvalita zůstane identická, zatímco velikost souboru klesne o 30‑40 %.

**Q: Potřebuji licenci pro vývojové testování?**  
A: Bezplatná evaluační licence stačí pro testování; pro produkční nasazení je vyžadována komerční licence.

---

**Poslední aktualizace:** 2026-12-07  
**Testováno s:** Aspose.OCR for Java 24.11  
**Autor:** Aspose

## Související tutoriály

- [Extrahovat a rozpoznat PDF text pomocí Aspose.OCR Java API](/ocr/java/ocr-operations/)
- [Komprimovat obrázky PDF pomocí Java Full Batch OCR do PDF průvodce](/ocr/java/advanced-ocr-techniques/compress-pdf-images-with-java-full-batch-ocr-to-pdf-guide/)
- [Vytvořit OCR engine Java rozpoznat text z velkých obrázků](/ocr/java/advanced-ocr-techniques/create-ocr-engine-java-recognize-text-from-large-images/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}