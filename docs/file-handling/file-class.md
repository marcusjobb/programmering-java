---
title: File-klassen
description: "Skapa, skriv, läs och ta bort filer med File-klassen i java.io."
author: Marcus Ackre Medina
parent: Filhantering
nav_order: 70
---
# File-klassen

Ditt program glömmer allt när du stänger det. Lite tråkigt. Med File-klassen i `java.io` får det ett minne: vi skapar, skriver, läser och tar bort filer.

## TL;DR - Filhantering med Java

Innan vi tar vår fil-resa, låt oss ge en snabb sammanfattning av vad du kommer att lära dig:

- Läsa och skriva filer med Java.
- Skapa, flytta och ta bort filer med Java.
- Utforska andra metoder för att hantera filer i Java.

## Beskrivning

File-klassen i Java erbjuder ett brett utbud av användbara metoder som underlättar filhantering i dina Java-program. Med dessa metoder kan du enkelt skapa nya filer, kontrollera om filer existerar, skriva innehåll i filer, läsa data från filer, byta namn på filer och ta bort filer från filsystemet.

Vi har förberett en tabell som visar några av de vanligaste metoderna och deras funktioner:

| Metod                 | Funktion                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------- |
| `createNewFile`       | Skapar en ny fil på den angivna sökvägen.                                                   |
| `delete`              | Tar bort en befintlig fil.                                                                  |
| `exists`              | Kontrollerar om en fil existerar.                                                           |
| `renameTo`            | Byter namn på en fil.                                                                       |
| `length`              | Returnerar storleken på en fil i bytes.                                                     |
| `canRead`             | Kontrollerar om en fil kan läsas.                                                           |
| `canWrite`            | Kontrollerar om en fil kan skrivas till.                                                    |
| `canExecute`          | Kontrollerar om en fil kan köras som ett program.                                           |
| `isFile`              | Kontrollerar om en fil är en vanlig fil.                                                    |
| `isDirectory`         | Kontrollerar om en fil är en mapp.                                                          |
| `getParent`           | Returnerar sökvägen till filens överordnade mapp.                                           |
| `getName`             | Returnerar filens namn.                                                                     |
| `getPath`             | Returnerar filens sökväg.                                                                   |
| `lastModified`        | Returnerar tidpunkten för senaste ändring av en fil.                                        |
| `list`                | Returnerar en array av filer och mappar i en mapp.                                          |
| `mkdir`               | Skapar en ny mapp på den angivna sökvägen.                                                  |
| `listFiles`           | Returnerar en array av `File`-objekt som representerar filer och mappar i en mapp.          |
| `FileReader`          | Öppnar en befintlig textfil för läsning.                                                    |
| `FileWriter`          | Öppnar en fil för skrivning.                                                                |
| `Files.readAllBytes`  | Läser innehållet i en binär fil som en byte-array.                                          |
| `Files.readAllLines`  | Läser innehållet i en textfil och returnerar det som en `List<String>`.                     |
| `Files.readString`    | Läser innehållet i en textfil och returnerar det som en sträng.                             |
| `Files.lines`         | Läser innehållet i en textfil rad för rad som en `Stream<String>`.                          |
| `Files.write`         | Skriver en byte-array, eller en lista av rader, till en fil.                                |
| `Files.copy`          | Kopierar en fil till en ny plats.                                                           |
| `Files.writeString`   | Skriver en sträng till en textfil (med `StandardOpenOption.APPEND` lägger den till sist).   |
| `Files.move`          | Flyttar eller döper om en fil.                                                              |

Med dessa metoder kan du utföra en mängd olika filrelaterade operationer för att hantera dina Java-program.

## Exempel

Låt oss nu ta några praktiska exempel för att visa hur vi kan använda några av metoderna i File-klassen.

### Exempel 1: Skapa och skriva till en fil

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

public class FileExample {
    public static void main(String[] args) {
        String filePath = "C:\\Temp\\example.txt";

        try {
            // Skapar en ny fil
            Files.createFile(Paths.get(filePath));

            // Skriver text till filen
            String content = "Detta är innehållet i filen.";
            Files.write(Paths.get(filePath), content.getBytes());

            System.out.println("Filen har skapats och innehållet har skrivits.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

I detta exempel skapar vi en ny fil med hjälp av metoden `Files.createFile` på sökvägen "C:\\Temp\\example.txt". Sedan använder vi metoden `Files.write` för att skriva strängen "Detta är innehållet i filen." till filen. Om allt går smidigt, skriver vi ut ett meddelande som bekräftar att filen har skapats och innehållet har skrivits.

### Exempel 2: Läs innehållet från en fil

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;

public class FileExample {
    public static void main(String[] args) {
        String filePath = "C:\\Temp\\example.txt";

        try {
            // Läser innehållet i filen
            String content = Files.readString(Paths.get(filePath));

            // Skriver ut innehållet
            System.out.println("Innehållet i filen är: " + content);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

I detta exempel använder vi metoden `Files.readString` för att läsa innehållet från filen "C:\\Temp\\example.txt" och spara det i en str

ängvariabel. Sedan skriver vi ut innehållet till konsolen.

### Exempel 3: Ta bort en fil

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;

public class FileExample {
    public static void main(String[] args) {
        String filePath = "C:\\Temp\\example.txt";

        try {
            // Tar bort filen
            Files.delete(Paths.get(filePath));

            System.out.println("Filen har tagits bort.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

I detta exempel använder vi metoden `Files.delete` för att ta bort filen "C:\\Temp\\example.txt" från filsystemet. Om allt går som det ska, skriver vi ut ett meddelande som bekräftar att filen har tagits bort.

### Exempel 4: Kopiera, flytta och lägga till

Det här är de tre saker du gör mest efter att filen finns. Alla tre ligger i `Files`, och de kastar `IOException` när något går fel:

```java
import java.io.IOException;
import java.nio.file.*;

public class Fc {
    public static void main(String[] args) throws IOException {
        Path a = Path.of("a.txt");
        Files.writeString(a, "Hej");
        Files.writeString(a, " igen", StandardOpenOption.APPEND);   // lägg till sist
        Files.copy(a, Path.of("b.txt"), StandardCopyOption.REPLACE_EXISTING);
        Files.move(Path.of("b.txt"), Path.of("c.txt"), StandardCopyOption.REPLACE_EXISTING);

        System.out.println(Files.readString(Path.of("c.txt")));
        System.out.println(Files.exists(Path.of("b.txt")));
    }
}
```

Utskrift:

```text
Hej igen
false
```

`b.txt` finns inte längre, eftersom `move` flyttade den till `c.txt`. Utan `REPLACE_EXISTING` kastar både `copy` och `move` ett `FileAlreadyExistsException` om målet redan finns. Samma gäller `Files.createFile` i exemplen ovan: skapar du en fil som redan finns blir det undantag, så ta bort filen först eller kontrollera med `Files.exists`.

## Termer

| Term    | Beskrivning                                                                     |
| ------- | ------------------------------------------------------------------------------- |
| File    | En klass i `java.io`-paketet som innehåller metoder för att hantera filer.      |
| Kopiera | Att skapa en kopia av en fil eller mapp.                                        |
| Delete  | Att ta bort en fil eller mapp från filsystemet.                                 |
| Fil     | En samling av data som lagras på en dator.                                      |
| Mapp    | En samling av filer och mappar.                                                 |
| Flytta  | Att flytta en fil eller mapp till en annan plats. Det används för att byta namn |
| Rename  | Att byta namn på en fil eller mapp.                                             |
| Skapa   | Att skapa en ny fil eller mapp.                                                 |
| Sökväg  | En sträng som representerar en fil eller mapp på filsystemet.                   |

## Slutsats

Vad har vi lärt oss? Skapa, skriva, läsa, ta bort. Och kontrollera att filen finns innan du gör något med den.
Tänk på att `delete` inte har någon papperskorg. Borta är borta, så öva på testfiler och inte på semesterbilderna!
