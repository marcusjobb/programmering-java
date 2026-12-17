---
title: Guid och UUID
author: Marcus Ackre Medina
description: "Ett UUID (Universally Unique Identifier) är ett 128-bitars tal som genereras så att sannolikheten för kollision är astronomiskt liten."
parent: Variabler
nav_order: 310
---
# Guid och UUID

Det som kallas **Guid** i C# heter **UUID** i Java (och i resten av världen). Det är samma sak: ett 128-bitars tal som genereras så att sannolikheten för kollision är astronomiskt liten. I praktiken kan du generera ett UUID var som helst i världen och det kommer aldrig att krocka med ett annat.

```text
3f2504e0-4f89-11d3-9a0c-0305e82c3301
```

Det ser konstigt ut, men det är exakt vad det är: ett unikt id.

## När du läst detta ska du kunna

- Generera ett nytt UUID med `UUID.randomUUID()`
- Formatera och läsa in ett UUID
- Veta när UUID är rätt val för ett id
- Skapa ett "tomt" UUID

## Skapa ett UUID

```java
import java.util.UUID;

UUID id = UUID.randomUUID();
System.out.println(id);   // T.ex. 7c9e6679-7425-40de-944b-e07fc1f90ae7
```

Varje anrop till `randomUUID()` ger ett unikt värde. Det som skapas är version 4, där alla bitar utom några versionsbitar är slump. `id.version()` ger `4`.

## UUID som typ

`UUID` är en vanlig klass (en referenstyp, till skillnad från C#:s `Guid` som är en `struct`). Jämför därför med `equals`, inte `==`:

```java
UUID id = UUID.randomUUID();
UUID id2 = UUID.randomUUID();

System.out.println(id.equals(id2));   // false, alltid unika
System.out.println(id.equals(id));    // true
```

```text
false
true
```

## Formatera

`toString()` ger alltid samma format: 36 tecken med bindestreck, gemener. Vill du ha något annat får du bearbeta strängen själv:

```java
UUID id = UUID.randomUUID();

String standard = id.toString();                   // 3f2504e0-4f89-11d3-9a0c-0305e82c3301
String compact = standard.replace("-", "");        // 3f2504e04f8911d39a0c0305e82c3301 (32 tecken)
String upper = standard.toUpperCase();
```

Det finns inga format som `"N"` eller `"B"` som i C#.

## Läsa in ett UUID

```java
UUID parsed = UUID.fromString("3f2504e0-4f89-11d3-9a0c-0305e82c3301");
System.out.println(parsed);
```

```text
3f2504e0-4f89-11d3-9a0c-0305e82c3301
```

Det finns ingen `TryParse`. Ogiltig text ger `IllegalArgumentException`:

```java
try {
    UUID.fromString("inte-ett-uuid");
} catch (IllegalArgumentException e) {
    System.out.println("Ogiltigt UUID: " + e.getMessage());
}
```

```text
Ogiltigt UUID: Invalid UUID string: inte-ett-uuid
```

## Det tomma UUID:t

C# har `Guid.Empty`. Java har ingen färdig konstant, men du gör ett med två nollor:

```java
UUID empty = new UUID(0L, 0L);
System.out.println(empty);
System.out.println(empty.equals(new UUID(0L, 0L)));
```

```text
00000000-0000-0000-0000-000000000000
true
```

Det används ofta som "inget id satt ännu". I Java är det vanligare att använda `null` eller `Optional` för det. Se [Null och Optional](nullable.md).

## Praktiskt exempel

```java
class Order {
    private final UUID id = UUID.randomUUID();
    private final String product;

    Order(String product) { this.product = product; }

    UUID id() { return id; }
    String product() { return product; }
}

var order1 = new Order("Kaffe");
var order2 = new Order("Te");

System.out.println("Order " + order1.id() + ": " + order1.product());
System.out.println("Order " + order2.id() + ": " + order2.product());
```

```text
Order 7c9e6679-7425-40de-944b-e07fc1f90ae7: Kaffe
Order 0c08add9-7a9e-4b30-9e1d-3c7cc2c5c6a7: Te
```

(Dina id:n blir andra. Det är ju poängen.)

## Samma indata, samma UUID

Ibland vill du ha ett UUID som alltid blir detsamma för samma text, till exempel för att undvika dubbletter vid import. Då finns en namnbaserad variant (version 3):

```java
UUID n1 = UUID.nameUUIDFromBytes("kaffe".getBytes(StandardCharsets.UTF_8));
UUID n2 = UUID.nameUUIDFromBytes("kaffe".getBytes(StandardCharsets.UTF_8));

System.out.println(n1);
System.out.println(n1.equals(n2));
```

```text
a51a0cac-0ce3-34a8-93d2-359417debc28
true
```

## När ska du använda UUID?

| Situation | Lämpligt ID |
|-----------|-------------|
| Databas utan distribuerat system | Auto-increment (`int`/`long`), enkelt och kompakt |
| Distribuerat system / flera databaser | `UUID`, genereras lokalt, garanterat unikt |
| URL som inte ska gissas | `UUID`, svårt att gissa |
| Temporära filer | `UUID`, enkelt unikt filnamn |

```java
String fileName = "export_" + UUID.randomUUID() + ".csv";
```

Ett nackdelsfall: slumpmässiga UUID är dåliga som primärnyckel i en stor databas, eftersom nya rader hamnar på slumpmässiga platser i indexet. Tidssorterade varianter (UUID version 7) finns men ingår inte i Javas standardbibliotek i Java 21.

Kan två bli lika? I teorin. I praktiken lär du få vänta väldigt, väldigt länge.

## TL;DR

`UUID.randomUUID()` genererar ett globalt unikt id. Jämför med `equals`. Läs in med `UUID.fromString` (kastar `IllegalArgumentException` vid fel) och använd det när du behöver unika identifierare utan en central räknare: databaser i distribuerade system, temporära filer eller resurser som skapas lokalt.
