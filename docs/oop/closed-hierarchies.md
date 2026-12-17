---
title: Slutna hierarkier
description: "Slutna hierarkier i Java: sealed interface, records och switch som kompilatorn kontrollerar åt dig."
parent: Objektorienterad programmering (OOP)
nav_order: 250
---
# Slutna hierarkier

En sluten hierarki talar om för kompilatorn exakt vilka subtyper som finns. Då kan den kontrollera att en `switch` täcker alla fall. I Java bygger du det med `sealed`, ofta tillsammans med `record`.

## När du läst detta ska du kunna

- Bygga en sluten hierarki med `sealed interface` och records
- Skriva switch-uttryck utan `default` när hierarkin är sluten
- Förklara att en `enum` redan är en sluten uppsättning värden
- Förklara skillnaden mot en vanlig `sealed`-klass

## Sealed interface med records

```java
sealed interface Notification {
    record Email(String to, String subject) implements Notification { }
    record Push(String deviceId, String title) implements Notification { }
    record Sms(String phoneNumber, String text) implements Notification { }
}
```

När subtyperna ligger i samma fil som interfacet (här som nästlade records) behövs ingen `permits`. `Notification` kan bara ha dessa tre subtyper, och kod i andra filer kan inte lägga till fler.

### Switch som kompilatorn kontrollerar

```java
static void send(Notification notification) {
    switch (notification) {
        case Notification.Email(var to, var subject) ->
            System.out.println("E-post till " + to + ": " + subject);
        case Notification.Push(var device, var title) ->
            System.out.println("Push till " + device + ": " + title);
        case Notification.Sms(var phone, var text) ->
            System.out.println("SMS till " + phone + ": " + text);
        // Inget default behövs: kompilatorn vet att dessa tre täcker allt
    }
}
```

```java
send(new Notification.Email("kalle@example.com", "Hej"));
send(new Notification.Push("pixel-7", "Ny kommentar"));
send(new Notification.Sms("070-1234567", "Din kod är 4711"));
```

```
E-post till kalle@example.com: Hej
Push till pixel-7: Ny kommentar
SMS till 070-1234567: Din kod är 4711
```

Lägger du till `Webhook` i hierarkin utan att uppdatera switchen får du ett kompileringsfel: `the switch expression does not cover all possible input values` (för en switch-sats lyder felet `the switch statement does not cover all possible input values`).

Sätter du ett `default` i en sådan switch tystar du kompilatorn. Då hittar den inte längre luckan när du lägger till en ny subtyp. Låt bli.

## Enum är redan sluten

En `enum` har fasta värden, och ett switch-*uttryck* över en enum behöver inget `default`:

```java
enum Status { ACTIVE, INACTIVE, PENDING, ARCHIVED }

static String label(Status s) {
    return switch (s) {
        case ACTIVE -> "Aktiv";
        case INACTIVE -> "Inaktiv";
        case PENDING -> "Väntande";
        case ARCHIVED -> "Arkiverad";
    };
}
```

Det är en skillnad mot C#, där en vanlig `enum` kräver ett `default` eftersom någon kan casta ett godtyckligt heltal till den. Java har inga sådana casts, så uppsättningen är verkligt sluten. Du behöver alltså inget motsvarande `closed enum`.

## Hierarki med beteende

En sealed hierarki kan ha metoder, precis som vanliga klasser:

```java
sealed interface Color {
    String hexCode();

    record Red() implements Color   { public String hexCode() { return "#FF0000"; } }
    record Green() implements Color { public String hexCode() { return "#00FF00"; } }
    record Blue() implements Color  { public String hexCode() { return "#0000FF"; } }
}

System.out.println(new Color.Green().hexCode());   // #00FF00
```

## Skillnad mot final

| | `final` | `sealed` |
|--|---------|----------|
| Påverkar | En enskild klass, inga subklasser | Hela hierarkin, kompilatorn vet alla subtyper |
| Exhaustive switch | Nej | Ja |
| Kan användas på | Klasser och metoder | Klasser och interfaces |

`final` stoppar arv från en specifik klass. `sealed` ger kompilatorn information om den *fulla* mängden möjliga subtyper. Se även [Sealed](sealed.md) och [Union-typer](union-types.md).

## TL;DR

```java
enum Direction { NORTH, SOUTH, EAST, WEST }

static String arrow(Direction d) {
    return switch (d) {
        case NORTH -> "↑";
        case SOUTH -> "↓";
        case EAST  -> "→";
        case WEST  -> "←";
        // Inget default: kompilatorn garanterar att alla fall täcks
    };
}
```

Använd `sealed` när du vill att kompilatorn ska hjälpa dig att inte missa ett fall i en switch. Tillsammans med records är det Javas sätt att få slutna hierarkier.
