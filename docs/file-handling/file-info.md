---
title: Filinformation
description: "Hämta namn, storlek, tidpunkter och attribut för en fil i Java. Java har ingen FileInfo-klass: Files och BasicFileAttributes gör jobbet."
parent: Filhantering
nav_order: 90
---
# Filinformation

I C# finns klassen `FileInfo` som du pekar på en fil en gång och sedan frågar om allt. Java har ingen klass med det namnet. Du får samma information med `Path`, `Files` och `BasicFileAttributes`.

## När du läst detta ska du kunna

- Hämta en fils namn, storlek och tidpunkter.
- Läsa alla grundattribut i ett enda anrop med `Files.readAttributes`.
- Kontrollera om en fil är skrivbar, gömd eller en vanlig fil.

## Exempelkod

Vi skapar en liten fil och frågar den om allt:

```java
import java.io.IOException;
import java.nio.file.*;
import java.nio.file.attribute.BasicFileAttributes;

public class FileInfoDemo {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("test.txt");
        Files.writeString(file, "Hej Java!");

        // Ett anrop hämtar alla grundattribut på en gång
        BasicFileAttributes attr = Files.readAttributes(file, BasicFileAttributes.class);

        String namn = file.getFileName().toString();
        System.out.println("Namn:       " + namn);
        System.out.println("Storlek:    " + attr.size() + " bytes");
        System.out.println("Skapad:     " + attr.creationTime());
        System.out.println("Ändrad:     " + attr.lastModifiedTime());
        System.out.println("Åtkomst:    " + attr.lastAccessTime());
        System.out.println("Katalog?    " + attr.isDirectory());
        System.out.println("Vanlig fil? " + attr.isRegularFile());
        System.out.println("Ändelse:    " + namn.substring(namn.lastIndexOf('.')));
        System.out.println("Skrivbar?   " + Files.isWritable(file));
        System.out.println("Gömd?       " + Files.isHidden(file));
        System.out.println("Fullständig sökväg: " + file.toAbsolutePath());
        System.out.println("Katalog:    " + file.toAbsolutePath().getParent());
    }
}
```

Utskrift (tidpunkterna och sökvägarna blir dina egna, därför visar vi dem inte här):

```text
Namn:       test.txt
Storlek:    9 bytes
Skapad:     <tidpunkt>
Ändrad:     <tidpunkt>
Åtkomst:    <tidpunkt>
Katalog?    false
Vanlig fil? true
Ändelse:    .txt
Skrivbar?   true
Gömd?       false
Fullständig sökväg: <din mapp>/test.txt
Katalog:    <din mapp>
```

Vi körde koden och kontrollerade alla rader utom de tre med tidpunkter och de två sökvägarna, vars värden beror på var du kör.

## Så här översätter du FileInfo

| `FileInfo` i C# | Java |
|-----------------|------|
| `Name` | `path.getFileName()` |
| `Length` | `Files.size(path)` eller `attr.size()` |
| `CreationTime` | `attr.creationTime()` |
| `LastWriteTime` | `attr.lastModifiedTime()` |
| `LastAccessTime` | `attr.lastAccessTime()` |
| `FullName` | `path.toAbsolutePath()` |
| `DirectoryName` | `path.toAbsolutePath().getParent()` |
| `Extension` | Finns inte. Klipp ur filnamnet själv, som i exemplet |
| `IsReadOnly` | `!Files.isWritable(path)` |
| `Attributes` | `attr.isRegularFile()`, `attr.isDirectory()`, `Files.isHidden(path)` |

Tidpunkterna är `FileTime`. Vill du ha en vanlig `Instant` anropar du `.toInstant()`.

## Begränsningar

- **Skapandetid:** alla filsystem lagrar inte den. På vissa Linux-system returnerar `creationTime()` samma värde som ändringstiden.
- **Behörigheter och fel:** saknas filen kastar `Files.readAttributes` `NoSuchFileException`. Fånga `IOException` när det är rimligt att filen kan saknas.
- **Gamla vägen:** `java.io.File` har metoder som `length()`, `getName()` och `canWrite()` ([File-klassen](file-class.md)). De fungerar men ger sämre felmeddelanden än `Files`.

## Termtabell

| Term | Förklaring |
|------|------------|
| Attribut | Information om en fil, till exempel storlek och tidpunkter. |
| `FileTime` | Javas typ för en tidpunkt i filsystemet. |
| Filsystem | En strukturerad metod för att lagra, organisera och komma åt filer och kataloger. |

## Obligatorisk Dad-joke

Varför klagade filen på att den var trött?

Den sa att den hade jobbat i många "byte"!
