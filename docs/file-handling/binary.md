---
title: Binära filer
description: "Skapa och läsa binära filer i Java med DataOutputStream, DataInputStream och ObjectOutputStream."
parent: Filhantering
nav_order: 50
---
# Binära filer

Binära filer är filer som består av bytes. I stället för att spara data som text kan vi spara allt möjligt: tal, bilder, ljud eller en hel lista med objekt. Det är faktiskt ganska coolt.

## När du läst detta ska du kunna

- Skriva och läsa primitiva värden och strängar med `DataOutputStream` och `DataInputStream`.
- Spara och läsa hela objekt med `ObjectOutputStream` och `ObjectInputStream`.
- Förklara varför ordningen du skriver i måste vara samma som ordningen du läser i.
- Förklara varför du inte ska läsa objektströmmar från filer du inte litar på.

## Vi bestämmer formatet själva: Data-strömmar

`DataOutputStream` skriver Javas grundtyper som bytes. `DataInputStream` läser tillbaka dem. Det finns inga rubriker eller fält i filen, bara bytes. Därför måste du läsa i exakt samma ordning som du skrev.

Vi sparar några skurkar och hjältar från Nakatomi Plaza:

```java
import java.io.*;
import java.util.*;

public class Binary {
    record Person(String name, int age) implements Serializable {}

    public static void main(String[] args) throws Exception {
        List<Person> persons = List.of(
            new Person("Bruce Willis", 32),
            new Person("Bonnie Bedelia", 39),
            new Person("Alan Rickman", 42));

        // Skriv: först antalet, sedan varje person
        try (var out = new DataOutputStream(
                new BufferedOutputStream(new FileOutputStream("diehard.bin")))) {
            out.writeInt(persons.size());
            for (Person p : persons) {
                out.writeUTF(p.name());
                out.writeInt(p.age());
            }
        }

        // Läs: exakt samma ordning
        try (var in = new DataInputStream(
                new BufferedInputStream(new FileInputStream("diehard.bin")))) {
            int antal = in.readInt();
            for (int i = 0; i < antal; i++) {
                String name = in.readUTF();
                int age = in.readInt();
                System.out.println("Namn: " + name + ", Ålder: " + age);
            }
        }
        System.out.println("Filstorlek: " + new File("diehard.bin").length() + " bytes");
    }
}
```

Utskrift:

```text
Namn: Bruce Willis, Ålder: 32
Namn: Bonnie Bedelia, Ålder: 39
Namn: Alan Rickman, Ålder: 42
Filstorlek: 60 bytes
```

Vi skriver antalet först. Utan det vet läsaren inte när det är slut. `try`-med-resurser stänger strömmarna åt oss, även om något går fel. `BufferedOutputStream` gör att vi inte pratar med disken för varje liten `writeInt`.

## Hela objekt: ObjectOutputStream

Vill du spara hela objektgrafer behöver du inte skriva fält för hand. Klassen måste implementera `Serializable` (en `record` kan göra det), så sköter Java resten:

```java
try (var out = new ObjectOutputStream(new FileOutputStream("diehard-objekt.bin"))) {
    out.writeObject(new ArrayList<>(persons));
}

try (var in = new ObjectInputStream(new FileInputStream("diehard-objekt.bin"))) {
    @SuppressWarnings("unchecked")
    List<Person> fromFile = (List<Person>) in.readObject();
    fromFile.forEach(System.out::println);
}
```

Utskrift:

```text
Person[name=Bruce Willis, age=32]
Person[name=Bonnie Bedelia, age=39]
Person[name=Alan Rickman, age=42]
```

Vi skickar in en `ArrayList` och inte `List.of(...)`. Den oföränderliga listan från `List.of` är serialiserbar, men en vanlig `ArrayList` är det tydligaste valet när du vill ha tillbaka något du kan ändra.

## Varning: lita inte på filen du läser

`ObjectInputStream` skapar objekt åt den som skrev filen. En fil som någon annan har gjort kan få ditt program att köra kod du aldrig tänkt dig. Använd den bara på filer som ditt eget program skrivit. Kommer datan utifrån, välj ett format som JSON ([JSON](json.md)) eller ett eget format med `DataInputStream`.

## Vilket ska jag välja?

| Behov | Verktyg |
|-------|---------|
| Eget, litet filformat med tal och text | `DataOutputStream` / `DataInputStream` |
| Spara en objektgraf snabbt, bara för ditt eget program | `ObjectOutputStream` / `ObjectInputStream` |
| Utbyte med andra program | JSON, XML eller CSV |
| Bilder och annan rådata | `Files.readAllBytes` / `Files.write` |

## TL;DR

```java
// Skriv och läs i samma ordning
out.writeInt(42);
out.writeUTF("Hej");
int tal = in.readInt();
String text = in.readUTF();

// Hela objekt (bara dina egna filer)
out.writeObject(lista);
var tillbaka = (List<Person>) in.readObject();
```

Öppna `diehard.bin` i en textredigerare efteråt. Ser det ut som om katten gått på tangentbordet? Då har du gjort rätt.

## Obligatorisk Dad-joke

Vet du vad som är binärens favoritdryck?

Byte-kaffe! ☕️
