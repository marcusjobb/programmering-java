---
title: Struct
description: "Java har ingen struct. Här ser du vad som gäller i stället: klasser, referenser och record, och hur det skiljer sig från C#."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 270
---
# Struct

## Introduktion

Structs är en vanlig datastruktur i vissa programmeringsspråk, men i Java, använder vi oftast klasser för att uppnå liknande funktionalitet. Så vad är egentligen en struct och hur relaterar det till Java? Kan man likställa en Java-klass med en struct från andra språk, och om ja, varför inte bara använda termen "struct"? Dessa frågor kommer att utforskas och besvaras i detta avsnitt.

## TL;DR

I Java används klasser för att representera en struktur liknande structs i andra programmeringsspråk. Medan det tekniskt sett inte finns en "struct" i Java, kan vi uppnå samma mål genom att använda klasser.

## När du läst detta ska du kunna

- Förstå vad en struct är i programmeringskontext.
- Se sambandet mellan structs och klasser i Java.
- Diskutera varför Java valde att inte ha en dedikerad struct.
- Identifiera när och hur man kan använda en klass som en struct i Java.
- Skriva en enkel Java-klass som representerar en struct från andra språk.

## Vad är Struct?

I programmeringsspråk som C och C++, representerar en struct en samling av variabler (kan vara av olika datatyper) under ett enda namn. Structs kan användas för att gruppera data som hör ihop. I Java uppnår vi liknande funktionalitet med klasser.

## Fördelar

Att använda klasser i Java som structs:

1. Ökar läsbarheten: Gruppering av relaterad data under ett enda namn gör koden mer lättläst.
2. Modularitet: Tillåter återanvändning av kod.
3. Utökbarhet: Till skillnad från traditionella structs, kan Java-klasser utökas med metoder, konstruktorer och mycket mer.

## Begränsningar

Även om Java-klasser erbjuder en bredare funktionalitet jämfört med structs, finns det några begränsningar:

1. Större overhead: Klasser i Java kan ha en större overhead jämfört med lättviktiga structs i språk som C.
2. Saknad av stack-allocated objekt: I Java allokeras alla objekt på heapen, vilket kan vara mindre effektivt än stack-allocated structs i vissa scenarier.

## Användningsområden

Java-klasser används i stort sett överallt inom Java-programmering. De kan representera allt från komplexa datastrukturer till enkla objekt som representerar en punkt i 2D-rymden.

## Exempelkod - "Struct" i Java berättad genom en punkt

I detta exempel kommer vi att skapa en Java-klass som representerar en 2D-punkt, liknande hur en struct skulle användas i C.

```java
public class Point {
    public int x; // x-koordinat
    public int y; // y-koordinat

    // Konstruktor
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

## Den avgörande skillnaden: referens i stället för kopia

I C# är en `struct` en värdetyp som kopieras vid tilldelning. Java har ingen egen struct, och det avgör hur objekt beter sig: en variabel av klasstyp innehåller en **referens**, så en tilldelning kopierar bara adressen. Det är däremot samma sak som för C#:s `class`.

```java
// Primitiva typer kopieras, precis som en struct i C#
int a = 1;
int b = a;
b = 99;
System.out.println(a);          // 1

// Objekt delas: c2 pekar på SAMMA objekt som c1
PointClass c1 = new PointClass(1, 1);
PointClass c2 = c1;
c2.x = 99;
System.out.println(c1.x);       // 99 — c1 ändrades också!
```

(Här är `PointClass` klassen `Point` ovan, med publika fält `x` och `y`.) Primitiva typer som `int`, `double` och `boolean` är alltså Javas värdetyper, men du kan inte skriva en egen. Samma sak gäller `null`: en klassvariabel kan vara `null`, en `int` kan inte.

## Det närmaste du kommer: `record`

Det som en C#-utvecklare använder en liten `struct` eller `readonly struct` till, ett enkelt värde som en koordinat eller en färg, skriver man i Java oftast som en `record`. En record är oföränderlig, jämförs på innehåll och kopieras genom att du skapar en ny:

```java
record PointRecord(int x, int y) {
    PointRecord withX(int newX) { return new PointRecord(newX, y); }
}

PointRecord p1 = new PointRecord(1, 2);
PointRecord p2 = p1.withX(99);      // ny kopia, p1 är orörd
System.out.println(p1);             // PointRecord[x=1, y=2]
System.out.println(p2);             // PointRecord[x=99, y=2]
System.out.println(p1.equals(new PointRecord(1, 2)));   // true — jämförs på innehåll
```

En vanlig klass jämförs på identitet. Två objekt med samma innehåll är ändå olika, om du inte skriver `equals` själv:

```java
PointClass k1 = new PointClass(1, 2);
PointClass k2 = new PointClass(1, 2);
System.out.println(k1 == k2);        // false
System.out.println(k1.equals(k2));   // false
```

Skillnaden mot en C#-struct är att en record fortfarande är ett objekt på heapen: du får ingen garanti för att den ligger "inline" och slipper allokeringen. Det du får är värdesemantiken (jämförelse på innehåll, ingen oväntad delning eftersom den inte kan ändras), inte en prestandavinst. Mer om det i [Record i Java](../data-structures/records.md) och i [Records, class och enum](records-structs-classes.md).

## Struct i C# jämfört med Java

| | C# `struct` | Java |
|---|---|---|
| Egen värdetyp | Ja | Nej, bara de primitiva typerna |
| Tilldelning | Kopierar hela värdet | Kopierar referensen (objekt) eller värdet (primitiv) |
| Kan vara `null` | Nej (utan `?`) | Klasser och records ja, primitiver nej |
| Jämförelse | På innehåll | `==` jämför identitet, `equals` innehåll, `record` gör det åt dig |
| Oföränderligt värde | `readonly struct`, `record struct` | `record` |

## Termer

| Term | Förklaring |
| --- | --- |
| Struct | En samling av variabler under ett enda namn, oftast används i språk som C och C++. |
| Klass | En mall för att skapa objekt i Java, kan fungera som en struct med utökad funktionalitet. |

## Slutsats

Även om Java tekniskt sett inte har en "struct", kan dess klasser fungera som en. Medan det finns några skillnader och begränsningar, erbjuder Java-klasser en flexibel och kraftfull mekanism för att gruppera relaterad data under ett enda namn, precis som en struct skulle göra i andra språk.

Har du kommit hit från C eller C++ och saknar din struct? Ta en klass, ge den det den behöver och inget mer.

## Obligatorisk dad joke:

Varför kunde Javabönan inte programmera? Den var inte bryggd än!
