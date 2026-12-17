---
title: Sealed
description: "I Java låser du arv med final och styr det med sealed och permits. Det är ett sätt att säga: \"Designen slutar här.\""
parent: Objektorienterad programmering (OOP)
nav_order: 200
---
# Sealed

I Java finns två verktyg för att stänga arv: `final` stänger helt, `sealed` stänger nästan helt. Båda säger samma sak: "Designen slutar här. Inga fler ändringar neråt i arvshierarkin."

## När du läst detta ska du kunna

- Deklarera en `final class` som inte kan ärvas
- Använda `final` på en metod för att låsa den i subklasser
- Använda `sealed` och `permits` för att tala om exakt vilka som får ärva
- Förklara när du väljer `final`, `sealed` eller `non-sealed`

## Final class: ingen ärver vidare

En `final class` kan inte användas som basklass. Försöker du ärva från den får du ett kompileringsfel.

```java
final class LicenseKey {
    private final String value;

    LicenseKey(String value) {
        this.value = value;
    }

    String value() {
        return value;
    }
}

// Kompileringsfel: cannot inherit from final LicenseKey
class CrackedKey extends LicenseKey { }
```

`String` i Java är ett känt exempel. Den är `final` och kan inte subklassas.

> I C# heter motsvarigheten `sealed class`. Det är lätt att blanda ihop: i Java betyder `sealed` något annat (se längre ner).

## Final metod: låser en enskild metod

Du kan också sätta `final` på en enskild metod. Det tillåter arv av klassen, men förhindrar att just den metoden skrivs över längre ner i hierarkin.

```java
class Animal {
    String sound() { return "..."; }
}

class Dog extends Animal {
    @Override
    final String sound() { return "Voff!"; }  // låst här
}

class Labrador extends Dog {
    // Kompileringsfel: sound() in Labrador cannot override sound() in Dog
    // String sound() { return "Woof!"; }

    String fetch() { return "Hämtar pinnen"; }
}
```

`Labrador` kan fortfarande ärva från `Dog` och lägga till egna metoder, men just `sound()` är låst. Kör vi `new Labrador().sound()` får vi `Voff!`.

## Sealed och permits: en guest list för subklasser

Från Java 17 finns `sealed`. En `sealed` klass eller ett `sealed` interface listar vilka som *får* ärva, med `permits`. Alla andra stoppas av kompilatorn.

```java
sealed interface Shape permits Circle, Square, Blob { }

record Circle(double radius) implements Shape { }
record Square(double side) implements Shape { }
non-sealed class Blob implements Shape { }

class Amoeba extends Blob { }   // tillåtet: Blob är non-sealed
```

Varje tillåten subtyp måste välja hur den fortsätter:

| Modifierare | Betyder |
|-------------|---------|
| `final` | Hierarkin slutar här (records är alltid `final`) |
| `sealed` | Även den här har en egen lista med tillåtna subtyper |
| `non-sealed` | Härifrån är arv öppet igen |

Tillåtna subtyper måste ligga i samma paket (eller samma modul). Ligger de i samma fil kan du hoppa över `permits`, då räknar kompilatorn ut listan själv.

Du kan fråga hierarkin vid körning också:

```java
System.out.println(Shape.class.isSealed());   // true
for (Class<?> c : Shape.class.getPermittedSubclasses()) {
    System.out.println(c.getSimpleName());
}
```

```
true
Circle
Square
Blob
```

Den stora vinsten med `sealed` är att `switch` kan kontrolleras fullt ut. Mer om det i [Slutna hierarkier](closed-hierarchies.md).

## När är det ett bra val?

**Säkerhet och kontroll.** Hanterar klassen kryptering, licensvalidering eller betalningar minskar `final` risken att någon skriver en subklass som beter sig fel.

**Tydlig design.** `final` kommunicerar: den här klassen är inte tänkt att utökas. Det är dokumentation i koden. Effective Java rekommenderar att du antingen designar för arv och dokumenterar det, eller förbjuder det.

**En känd uppsättning varianter.** Behöver du säga "en form är antingen cirkel, kvadrat eller blob, och inget annat" är `sealed` rätt verktyg.

## final och sealed jämfört med abstract

| | `final` | `sealed` | `abstract` |
|-|---------|----------|------------|
| Kan instansieras | Ja | Ja, om den inte är abstrakt eller ett interface | Nej |
| Kan ärvas | Nej | Bara av de listade | Ja (måste) |
| Syfte | Stäng arvet | Styr arvet | Tvinga subklasser |

## TL;DR

`final class` kan inte ärvas. `final` på en metod kan inte skrivas över. `sealed` med `permits` släpper bara in de subtyper du listar, och varje subtyp väljer `final`, `sealed` eller `non-sealed`. Använd det när designen är färdig och du inte vill att någon ändrar beteendet via arv.
