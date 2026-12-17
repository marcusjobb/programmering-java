---
title: "Class, record eller enum: vilken?"
description: "Du har nu läst om klasser, records och enum var för sig. Den här sidan samlar dem i en beslutstabell."
parent: Objektorienterad programmering (OOP)
nav_order: 280
---

# Class, record eller enum: vilken?

Du har nu läst om [Klasser](classes.md) och [Records](../data-structures/records.md) separat, och du vet att Java inte har någon egen `struct` (se [Struct](struct.md)). Den här sidan samlar valen i en beslutstabell.

## De tre alternativen

| | `class` | `record` | `enum` |
|---|---|---|---|
| Semantik | Referens | Referens | Referens (fasta instanser) |
| `equals` jämför | Identitet (om du inte skriver egen) | Innehåll | Identitet (finns bara en av varje) |
| Kan ärvas | Ja (om inte `final`) | Nej (alltid `final`) | Nej |
| Kan vara `null` | Ja | Ja | Ja |
| Tänkt att muteras | Ja, ofta | Nej: fälten är `final` | Nej (helst) |
| Kan implementera interface | Ja | Ja | Ja |
| Typisk storlek | Valfri | Valfri | Fast lista med värden |

Alla tre är referenstyper. Java har inga värdetyper som kopieras vid tilldelning, förutom de primitiva typerna (`int`, `double` och så vidare). Ett record är alltså inte en struct, även om det ofta används där en struct hade passat i C#.

## Beslutsvägen

**Har typen identitet och beteende som ändras över tid?** `class`.

```java
class Account {
    private double balance;
    void deposit(double amount) { balance += amount; }
    double balance() { return balance; }
}
```

Två konton med samma saldo är fortfarande två olika konton:

```java
var a = new Account(); var b = new Account();
System.out.println(a.equals(b));   // false
```

**Är typen ett värde som ska jämföras på innehåll och helst inte ändras efter skapandet?** `record`.

```java
record Transaction(double amount, LocalDateTime time) { }

var t1 = new Transaction(100, LocalDateTime.of(2026, 12, 17, 9, 0));
var t2 = new Transaction(100, LocalDateTime.of(2026, 12, 17, 9, 0));
System.out.println(t1.equals(t2) + " " + (t1 == t2));   // true false
```

`equals` ser på innehållet, `==` ser på om det är samma objekt i minnet. Så här ser en liten punkt ut:

```java
record Point(int x, int y) { }
System.out.println(new Point(1, 2));   // Point[x=1, y=2]
```

**Är det en fast, liten mängd namngivna värden?** `enum`.

```java
enum Weekday { MON, TUE, WED }
System.out.println(Weekday.valueOf("TUE").ordinal());   // 1
```

**Är det "ett av flera alternativ" där alternativen bär olika data?** Ett `sealed interface` med records. Se [Union-typer](union-types.md) och [Slutna hierarkier](closed-hierarchies.md).

## Konkreta exempel ur den här boken

| Typ | Vad den var | Val |
|---|---|---|
| `Person` (i [Records](../data-structures/records.md)) | Data som jämförs på innehåll | `record` |
| `Account` (ovan) | Har beteende och muterbart tillstånd | `class` |
| Fasta tillstånd som `Status` | Känd lista med värden | `enum` |
| Svar som antingen lyckas eller misslyckas | Alternativ med olika data | `sealed interface` + records |

Står du och velar? Ta `class`. Du byter när du har en anledning.

## TL;DR

`class` är standardvalet för allt med beteende eller identitet. `record` när du vill ha värdelikhet och oföränderlighet gratis. `enum` för en fast lista. Java har ingen `struct`, så frågan "class eller struct?" finns inte: du väljer mellan referenstyper.
