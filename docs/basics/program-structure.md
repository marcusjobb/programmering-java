---
title: Programstruktur
author: Marcus Ackre Medina
description: "Varje Java-program börjar med samma kod, men vad betyder den egentligen?"
parent: Grunder
nav_order: 40
---
# Programstruktur

Varje Java-program börjar med samma kod, men vad betyder den egentligen?

```java
package myprogram;

public class Program {
    public static void main(String[] args) {
        System.out.println("Hej!");
    }
}
```

Här är delarna som alltid är med, och det är värt att förstå vad var och en gör.

## När du läst detta ska du kunna

- Förklara vad `package`, `class` och `main` är
- Koppla paket till mappstruktur
- Förklara varför `main` är `public static void`
- Känna till den förenklade startpunkten i nyare Java

---

## package

```java
package myprogram;
```

Ett paket är en kategorisering som bestämmer var dina klasser "bor". Tänk på det som en mapp i filsystemet. Två klasser med samma namn kan samexistera om de ligger i olika paket.

```java
package invoicing;
class Customer { }
```

```java
package warehouse;
class Customer { }   // Ingen krock, de bor i olika paket
```

### Mappar och paket hänger ihop

I Java **måste** paketet följa mappstrukturen. Paketet `myproject.utils` ligger i mappen `myproject/utils/`:

```text
src/main/java/
└── myproject/
    ├── utils/          →  package myproject.utils;
    ├── helpers/        →  package myproject.helpers;
    │   └── strings/    →  package myproject.helpers.strings;
    └── models/         →  package myproject.models;
```

Paketnamn skrivs med gemener. Punkten är en separator: `myproject.utils` läses som "utils-delen av myproject". I företag vänder man ofta på sin domän, så `se.nionit.kursportal` är ett vanligt namn.

### Vanliga paketnamn

| Paket | Innehåller vanligtvis |
|-------|----------------------|
| `util` / `helpers` | Hjälpklasser för återkommande uppgifter |
| `model` | Dataklasser som representerar information |
| `service` | Klasser som hanterar affärslogik |
| `repository` | Klasser som pratar med databasen |
| `controller` | Klasser som tar emot HTTP-förfrågningar (Spring) |

Det ser ut som mycket, och det är det. Du lär dig dem ett i taget när du behöver dem.

---

## class

```java
public class Program
```

`Program` är en helt vanlig klass, precis som alla andra klasser du kommer att skriva. I Java **måste** en `public`-klass ligga i en fil som heter exakt som klassen: `Program.java`. Klassen kan heta vad som helst, `Program` är bara en konvention.

---

## public static void main(String[] args)

```java
public static void main(String[] args)
```

Det här är startpunkten. När du kör programmet är det den här metoden som körs först.

| Del | Vad det gör |
|-----|-------------|
| `public` | Metoden är synlig utifrån, så att JVM:en kan hitta den |
| `static` | Metoden tillhör klassen, inte ett objekt, så den kan anropas utan att skapa något först |
| `void` | Returnerar ingenting |
| `main` | Exakt det här namnet letar JVM:en efter |
| `String[] args` | Argumenten från kommandoraden, som en array av strängar |

Skriver du `java Program Kalle Pelle` innehåller `args` två element: `"Kalle"` och `"Pelle"`.

### Varför är main static?

Eftersom `main` är startpunkten måste den kunna anropas utan att något objekt finns. Det finns ju inget som kan skapa ett objekt innan programmet startat. `static` löser det: metoden finns direkt på klassen.

---

Du behöver inte förstå varje ord idag. `static` och `void` får vara trollformler en liten stund, vi kommer tillbaka till dem.

## Modern Java: utan ramverket

Att behöva skriva klass, `public static void main(String[] args)` för att skriva ut en rad har länge varit en av Javas mest klagade-på detaljer för nybörjare. Därför har språket fått en förenklad startpunkt. I Java 21 var den en förhandsfunktion (preview) och den blev slutgiltig i Java 25, så koden nedan körs utan klass och utan `static`:

```java
void main() {
    System.out.println("Hej utan ramverk!");
}
```

Spara som `Compact.java` och kör `java Compact.java`. Kompilatorn lägger själv in klassen runt din metod. Den här formen är tänkt för små program och för att lära sig. I Java 21 krävs `--enable-preview --source 21` för att köra den.

Klassen och `main(String[] args)` finns kvar i bakgrunden och är det du ser i alla riktiga projekt, så lär dig den fullständiga formen.

## TL;DR

`package` säger var klassen bor och måste följa mappstrukturen. En `public class` ligger i en fil med samma namn. `public static void main(String[] args)` är startpunkten, och `static` behövs för att den ska kunna anropas innan något objekt finns.
