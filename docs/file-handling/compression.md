---
title: Komprimering (GZip, Base64)
description: "Komprimera och dekomprimera data i Java med java.util.zip, och koda bytes som text med Base64."
parent: Filhantering
nav_order: 60
---
# Komprimering (GZip, Base64)

Paketet `java.util.zip` innehåller klasser för att komprimera och dekomprimera data. Du kan använda det för att spara diskutrymme, snabba upp nätverksöverföring eller hantera filer som `.gz`. `java.util.Base64` hjälper dig när bytes ska resa som text.

## När du läst detta ska du kunna

- Komprimera och dekomprimera en sträng med `GZIPOutputStream` och `GZIPInputStream`.
- Komprimera och dekomprimera en hel fil.
- Välja kompressionsnivå med `Deflater`.
- Koda och avkoda bytes med `Base64`.

## GZip: standardvalet

GZip stöds överallt. Strömmarna sitter som ett lager utanpå en annan ström:

```java
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.util.zip.*;

static byte[] compress(String text) throws IOException {
    var output = new ByteArrayOutputStream();
    try (var gzip = new GZIPOutputStream(output)) {
        gzip.write(text.getBytes(StandardCharsets.UTF_8));
    }
    return output.toByteArray();
}

static String decompress(byte[] compressed) throws IOException {
    try (var gzip = new GZIPInputStream(new ByteArrayInputStream(compressed))) {
        return new String(gzip.readAllBytes(), StandardCharsets.UTF_8);
    }
}
```

Anropa dem:

```java
String original = "Hej, det här är en lång text som komprimeras! ".repeat(20);
byte[] compressed = compress(original);

System.out.println("Original:    " + original.getBytes(StandardCharsets.UTF_8).length + " bytes");
System.out.println("Komprimerad: " + compressed.length + " bytes");
System.out.println("Lika:        " + original.equals(decompress(compressed)));
```

Utskrift:

```text
Original:    980 bytes
Komprimerad: 77 bytes
Lika:        true
```

Strömmen måste stängas innan du läser `output.toByteArray()`. GZip skriver sin avslutning när strömmen stängs, och `try`-med-resurser ser till att det sker.

Texten upprepas medvetet. Komprimering lever på upprepningar: slumpmässig data blir knappt mindre.

## Komprimera en fil

```java
import java.nio.file.*;

static void compressFile(Path in, Path out) throws IOException {
    try (var input = Files.newInputStream(in);
         var gzip = new GZIPOutputStream(Files.newOutputStream(out))) {
        input.transferTo(gzip);
    }
}

static void decompressFile(Path in, Path out) throws IOException {
    try (var gzip = new GZIPInputStream(Files.newInputStream(in))) {
        Files.copy(gzip, out, StandardCopyOption.REPLACE_EXISTING);
    }
}
```

```java
compressFile(Path.of("rapport.txt"), Path.of("rapport.txt.gz"));
decompressFile(Path.of("rapport.txt.gz"), Path.of("rapport-restored.txt"));
```

Vi kontrollerade att `rapport-restored.txt` blev identisk med originalet.

## Kompressionsnivå med Deflater

`GZIPOutputStream` har ingen nivåinställning i konstruktorn. Vill du styra nivån använder du `Deflater` direkt (det är algoritmen GZip bygger på):

```java
var deflater = new Deflater(Deflater.BEST_COMPRESSION);
deflater.setInput(original.getBytes(StandardCharsets.UTF_8));
deflater.finish();

byte[] buf = new byte[4096];
int n = deflater.deflate(buf);
System.out.println("Deflater BEST_COMPRESSION: " + n + " bytes");   // 65 bytes
deflater.end();
```

| Konstant | Betydelse |
|----------|-----------|
| `Deflater.BEST_SPEED` | Snabbt, sämre kompression |
| `Deflater.DEFAULT_COMPRESSION` | Balans |
| `Deflater.BEST_COMPRESSION` | Långsamt, bäst kompression |
| `Deflater.NO_COMPRESSION` | Ingen komprimering, bara overhead |

Den enkla koden ovan antar att allt ryms i en buffert. För större data loopar du `deflate` tills `deflater.finished()`.

## Base64: bytes som text

Komprimerad data är bytes, och bytes går dåligt att klistra in i JSON eller ett mejl. `Base64` gör om bytes till tecken som är säkra att skicka som text:

```java
import java.util.Base64;

String kodad = Base64.getEncoder().encodeToString("Hej Java!".getBytes(StandardCharsets.UTF_8));
System.out.println(kodad);   // SGVqIEphdmEh
System.out.println(new String(Base64.getDecoder().decode(kodad), StandardCharsets.UTF_8));   // Hej Java!

String kodadGz = Base64.getEncoder().encodeToString(compressed);
System.out.println("Base64 av gzip: " + kodadGz.length() + " tecken");   // 104 tecken
```

Base64 är inte kryptering. Alla kan avkoda det. Det gör bara att datan klarar resan som text, och den blir cirka en tredjedel större.

## Hela kedjan: objekt, Base64 och GZip

Vi kan sätta ihop allt: skriv ett objekt som bytes, gör bytes till text med Base64, komprimera med GZip och spara på fil. Sedan tillbaka i omvänd ordning. Klassen måste vara `Serializable` för att `ObjectOutputStream` ska få skriva den:

```java
import java.io.*;
import java.nio.file.*;
import java.util.Base64;
import java.util.zip.GZIPInputStream;
import java.util.zip.GZIPOutputStream;

public class Chain {
    record Person(String name, int age) implements Serializable {}

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        Person p = new Person("Chewbacca", 53);   // Rrrrr-ghghghghgh!

        // 1. objekt -> bytes
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
            oos.writeObject(p);
        }
        byte[] bytes = baos.toByteArray();

        // 2. bytes -> Base64 -> GZip -> fil
        byte[] base64 = Base64.getEncoder().encode(bytes);
        try (GZIPOutputStream gz = new GZIPOutputStream(new FileOutputStream("person.gzis"))) {
            gz.write(base64);
        }

        // 3. tillbaka: fil -> GZip -> Base64 -> bytes -> objekt
        byte[] read;
        try (GZIPInputStream gz = new GZIPInputStream(new FileInputStream("person.gzis"))) {
            read = gz.readAllBytes();
        }
        byte[] decoded = Base64.getDecoder().decode(read);
        try (ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(decoded))) {
            Person p2 = (Person) ois.readObject();
            System.out.println(p2);
            System.out.println("objekt: " + bytes.length + " bytes, Base64: " + base64.length
                    + ", fil: " + Files.size(Path.of("person.gzis")));
        }
    }
}
```

Utskrift:

```text
Person[name=Chewbacca, age=53]
objekt: 83 bytes, Base64: 112, fil: 118
```

Lägg märke till siffrorna: för så här lite data blev filen *större* efter GZip (118 mot 112 tecken). Komprimering har ett fast tillägg för rubriker och lönar sig först när det finns något att komprimera. Och läs `ObjectInputStream`-varningen på sidan [Binära filer](binary.md) innan du läser objekt ur filer du inte själv har skrivit.

## Jämförelse: format

| Format | Klass i Java | Användning |
|--------|--------------|------------|
| GZip | `GZIPOutputStream` | Webb, enskilda filer |
| Deflate | `Deflater`, `DeflaterOutputStream` | Inbäddat i GZip och ZIP |
| ZIP (flera filer) | `ZipOutputStream`, `ZipInputStream` | Arkiv med många filer |

Java har inget inbyggt stöd för Zstandard. Det kräver ett externt bibliotek, och det har vi inte kontrollerat här.

Som att dra ut luften ur en vakuumpåse: samma vinterkläder, mycket mindre plats.

## TL;DR

```java
// Komprimera
try (var gzip = new GZIPOutputStream(output)) { gzip.write(bytes); }

// Dekomprimera
byte[] tillbaka = new GZIPInputStream(input).readAllBytes();

// Bytes som text
String text = Base64.getEncoder().encodeToString(bytes);
byte[] bytes2 = Base64.getDecoder().decode(text);
```
