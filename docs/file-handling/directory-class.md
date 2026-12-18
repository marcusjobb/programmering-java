---
title: Katalogoperationer med Files
description: "Skapa, lista, flytta och ta bort mappar i Java med java.nio.file.Files. Java har ingen Directory-klass: Files gör jobbet."
parent: Filhantering
nav_order: 80
---
# Katalogoperationer med Files

Har du någonsin skapat mappar för hand, en efter en, och tänkt att datorn borde kunna göra det själv? Det kan den. I C# heter verktyget `Directory`. Java har ingen klass med det namnet. I stället gör `java.nio.file.Files` jobbet, tillsammans med `Path` ([Path-klassen](path-class.md)).

## TL;DR

`Files` har statiska metoder för att skapa, lista, flytta och ta bort kataloger och filer. Metoderna tar en `Path` och kastar `IOException` när något går fel.

## När du läst detta ska du kunna

- Skapa mappar, även flera nivåer på en gång.
- Lista innehållet i en mapp och gå igenom en hel mappstruktur.
- Flytta filer och ta bort mappar (barnen först).
- Förklara skillnaden mot `java.io.File` ([File-klassen](file-class.md)).

## Metoderna du använder mest

| Uppgift | Java | C# |
|---------|------|----|
| Skapa en mapp | `Files.createDirectory(path)` | `Directory.CreateDirectory` |
| Skapa flera nivåer | `Files.createDirectories(path)` | `Directory.CreateDirectory` |
| Finns den? | `Files.exists(path)`, `Files.isDirectory(path)` | `Directory.Exists` |
| Lista innehåll | `Files.list(path)` | `Directory.GetFiles` / `GetDirectories` |
| Gå igenom hela trädet | `Files.walk(path)` | `Directory.EnumerateFiles(..., AllDirectories)` |
| Filtrera med mönster | `Files.newDirectoryStream(path, "*.jpg")` | `GetFiles(path, "*.jpg")` |
| Flytta | `Files.move(from, to)` | `Directory.Move` |
| Ta bort | `Files.delete(path)` | `Directory.Delete` |

## Exempelkod

Vi skapar en mapp, flyttar in en fil och tittar på resultatet:

```java
import java.nio.file.*;

Files.writeString(Path.of("fil.txt"), "Hej från fil.txt\n");

// Skapa en ny katalog, med en undermapp på köpet
Path mapp = Files.createDirectories(Path.of("MittProjekt", "bilder"));

// Flytta filen till den nya katalogen
Files.move(Path.of("fil.txt"), Path.of("MittProjekt").resolve("fil.txt"),
        StandardCopyOption.REPLACE_EXISTING);

System.out.println("Filen har flyttats till den nya katalogen.");
System.out.println("Finns mappen: " + Files.isDirectory(mapp));
```

Utskrift:

```text
Filen har flyttats till den nya katalogen.
Finns mappen: true
```

`createDirectories` skapar alla mappar som saknas och klagar inte om de redan finns. `createDirectory` kastar `FileAlreadyExistsException` om mappen redan finns, och `NoSuchFileException` om föräldern saknas.

## Lista och söka

`Files.list` visar bara en nivå. `Files.walk` går igenom hela trädet. Båda returnerar en `Stream<Path>` som måste stängas, så använd `try`-med-resurser:

```java
Files.writeString(Path.of("MittProjekt", "bilder", "katt.jpg"), "inte en riktig katt");

try (var s = Files.list(Path.of("MittProjekt"))) {
    s.sorted().forEach(p -> System.out.println("list: " + p));
}
try (var s = Files.walk(Path.of("MittProjekt"))) {
    s.sorted().forEach(p -> System.out.println("walk: " + p));
}
try (var s = Files.newDirectoryStream(Path.of("MittProjekt", "bilder"), "*.jpg")) {
    for (Path p : s) System.out.println("glob: " + p.getFileName());
}
```

Utskrift (på Linux, på Windows blir snedstrecken bakåt):

```text
list: MittProjekt/bilder
list: MittProjekt/fil.txt
walk: MittProjekt
walk: MittProjekt/bilder
walk: MittProjekt/bilder/katt.jpg
walk: MittProjekt/fil.txt
glob: katt.jpg
```

Ordningen från `list` och `walk` är inte garanterad av filsystemet. Vi sorterade för att få samma utskrift varje gång.

## Hitta filer: på namn och på innehåll

`Files.walk` ger dig alla filer i trädet som en ström, och då räcker vanliga `filter`-steg för att hitta det du söker. Vi bygger en liten mappstruktur och letar i den:

```java
import java.io.IOException;
import java.nio.file.*;
import java.util.stream.Stream;

public class Find {
    public static void main(String[] args) throws IOException {
        Path rot = Path.of("hemligt");
        Files.createDirectories(rot.resolve("under"));
        Files.writeString(rot.resolve("Katt.txt"), "mjau");
        Files.writeString(rot.resolve("Hemlighet.txt"), "ingen får se det här");
        Files.writeString(rot.resolve("under").resolve("anteckningar.txt"), "Mitt Lösenord är 1234");

        // Filer vars namn innehåller "Katt"
        try (Stream<Path> s = Files.walk(rot)) {
            s.filter(Files::isRegularFile)
             .filter(p -> p.getFileName().toString().contains("Katt"))
             .forEach(p -> System.out.println("Namn: " + p));
        }

        // Filer med texten "Lösenord" i sig
        try (Stream<Path> s = Files.walk(rot)) {
            s.filter(Files::isRegularFile)
             .filter(p -> innehåller(p, "Lösenord"))
             .forEach(p -> System.out.println("Text: " + p));
        }

        // Hitta och radera filen "Hemlighet"
        try (Stream<Path> s = Files.walk(rot)) {
            for (Path p : s.filter(Files::isRegularFile)
                           .filter(f -> f.getFileName().toString().contains("Hemlighet"))
                           .toList()) {
                Files.delete(p);
                System.out.println("Raderade: " + p);
            }
        }
    }

    static boolean innehåller(Path fil, String text) {
        try {
            return Files.readString(fil).contains(text);
        } catch (IOException e) {
            return false;   // binära eller oläsbara filer hoppar vi över
        }
    }
}
```

Utskrift (på Linux):

```text
Namn: hemligt/Katt.txt
Text: hemligt/under/anteckningar.txt
Raderade: hemligt/Hemlighet.txt
```

Två saker att notera. Vi samlar träffarna i en `toList()` innan vi raderar, så att vi inte ändrar mappen medan strömmen fortfarande går igenom den. Och `Files.readString` kastar `MalformedInputException` på filer som inte är UTF-8-text (bilder, till exempel), vilket vi fångar och tolkar som "ingen träff".

## Ta bort en hel mapp

`Files.delete` vägrar ta bort en mapp som inte är tom. Du måste ta bort innehållet först. Trick: sortera trädet i omvänd ordning, så kommer barnen före föräldrarna:

```java
try (var s = Files.walk(Path.of("MittProjekt"))) {
    for (Path p : s.sorted(java.util.Comparator.reverseOrder()).toList()) {
        Files.delete(p);
    }
}
System.out.println("Finns kvar: " + Files.exists(Path.of("MittProjekt")));   // false
```

Det här tar bort allt utan papperskorg. Dubbelkolla sökvägen innan du kör, särskilt om den kommer från användaren.

## Fördelar och begränsningar

- **Fördelar:** en uppsättning metoder för både filer och mappar, tydliga undantag (`NoSuchFileException`, `DirectoryNotEmptyException`) och strömmar som passar ihop med resten av Java.
- **Begränsningar:** behörigheter kan stoppa operationer, och ogiltiga filnamn ger undantag. Sökvägar skiljer sig mellan Windows och Linux, så bygg dem med `Path.of(...)` och `resolve` i stället för att skarva ihop strängar.

## Termtabell

| Term | Förklaring |
|------|------------|
| Katalog | En samling av filer och underkataloger i ett filsystem. |
| `Path` | Javas objekt för en sökväg. |
| `Files` | Hjälpklass med statiska metoder för filsystemet. |
| Glob | Enkelt filtreringsmönster, till exempel `*.jpg`. |

## Obligatorisk Dad-joke

Varför klagade katalogen över att den var trött?

Den sa att den hade för många filer att sova på!
