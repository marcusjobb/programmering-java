---
title: Adapter
description: "Du har ett gränssnitt din kod förväntar sig och en klass som gör det du behöver men med ett helt annat gränssnitt, till exempel ett tredjepartsbibliotek."
parent: "Strukturmönster (Structural)"
nav_order: 10
---

# Adapter

## Problemet

Du har ett gränssnitt din kod förväntar sig (`Target`), och en annan klass som gör det du behöver men med ett helt annat gränssnitt (`Adaptee`), till exempel ett tredjepartsbibliotek du inte kan ändra.

## Lösningen

```java
// Gränssnittet din kod förväntar sig
interface Target {
    void request();
}

// Den befintliga klassen: inkompatibelt gränssnitt, går inte att ändra
class Adaptee {
    public void specificRequest() {
        System.out.println("Specifik begäran hanterad");
    }
}

// Adaptern översätter mellan de två
class Adapter implements Target {
    private final Adaptee adaptee;

    Adapter(Adaptee adaptee) {
        this.adaptee = adaptee;
    }

    @Override
    public void request() {
        adaptee.specificRequest();
    }
}
```

```java
Target target = new Adapter(new Adaptee());
target.request();   // Anropar specificRequest() bakom kulisserna
```

Klientkoden pratar bara med `Target`. Den vet aldrig att `Adaptee` med sitt annorlunda gränssnitt finns bakom.

## Ett verkligt exempel — en strömadapter

Precis som en fysisk reseadapter (svenskt eluttag till amerikanskt) inte ändrar väggkontakten eller laddaren, utan bara översätter mellan dem, gör kod-adaptern samma sak mellan två API:er som inte var designade att prata med varandra.

Javas eget exempel är `InputStreamReader`. Den tar en byteström (`InputStream`) och ger dig en teckenström (`Reader`):

```java
var bytes = new ByteArrayInputStream("Hej från en byteström".getBytes(StandardCharsets.UTF_8));
try (var reader = new BufferedReader(new InputStreamReader(bytes, StandardCharsets.UTF_8))) {
    System.out.println(reader.readLine());   // Hej från en byteström
}
```

## TL;DR

Adapter lägger ett översättande lager mellan ett gränssnitt din kod förväntar sig och en klass som redan gör jobbet men talar "fel språk", utan att ändra någon av de två.
