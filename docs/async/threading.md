---
title: Threading och ExecutorService
description: "Trådar, trådpooler, virtuella trådar och CompletableFuture i Java: skillnaden mellan väntan och parallellism."
parent: Asynkron
nav_order: 30
---
# Threading och ExecutorService

Att vänta på något (en fil, ett nätverkssvar) är inte samma sak som **parallellism**, att faktiskt köra flera saker samtidigt på flera processorkärnor. Den här sidan visar Javas verktyg för båda.

## När du läst detta ska du kunna

- Förklara skillnaden mellan en tråd, en trådpool och en virtuell tråd.
- Köra flera oberoende uppgifter samtidigt med en `ExecutorService`.
- Kombinera resultat med `CompletableFuture.allOf` och `anyOf`.
- Använda en parallell ström för CPU-tungt arbete.

## Tråd, pool eller virtuell tråd?

| | Plattformstråd | Virtuell tråd (Java 21) |
|---|---|---|
| Vad det är | En riktig OS-tråd, dyr att skapa | En lätt tråd som JVM:en schemalägger |
| Skapas med | `new Thread(...)`, trådpool | `Thread.ofVirtual().start(...)`, `Executors.newVirtualThreadPerTaskExecutor()` |
| Bra för | CPU-tungt arbete | Massor av uppgifter som mest väntar (nätverk, filer) |

Du skriver sällan `new Thread()` för hand. Du ger i stället jobb till en `ExecutorService` som äger trådarna.

## Sekventiellt eller samtidigt

Tre uppgifter som tar en halv sekund var:

```java
static String hämtaVäder(String stad) throws InterruptedException { Thread.sleep(500); return "Soligt i " + stad; }
static String hämtaNyheter() throws InterruptedException { Thread.sleep(500); return "Inga nyheter är goda nyheter"; }
static String hämtaKurs(String valuta) throws InterruptedException { Thread.sleep(500); return "1 " + valuta + " = 10,5 kr"; }
```

En i taget:

```java
hämtaVäder("Göteborg"); hämtaNyheter(); hämtaKurs("USD");
// Total tid ≈ summan: cirka 1500 ms
```

Alla tre samtidigt, med virtuella trådar:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> väder   = executor.submit(() -> hämtaVäder("Göteborg"));
    Future<String> nyheter = executor.submit(() -> hämtaNyheter());
    Future<String> kurs    = executor.submit(() -> hämtaKurs("USD"));

    System.out.println(väder.get());
    System.out.println(nyheter.get());
    System.out.println(kurs.get());
}
// Total tid ≈ den långsammaste: cirka 500 ms
```

Utskrift:

```text
Soligt i Göteborg
Inga nyheter är goda nyheter
1 USD = 10,5 kr
```

Vi mätte cirka 1500 ms respektive cirka 500 ms. `submit` startar uppgiften direkt. Först `get()` väntar på svaret, så alla tre hinner starta innan vi väntar på någon. Blocket med `try` stänger executorn och väntar tills uppgifterna är klara.

## CompletableFuture

`CompletableFuture` är Javas motsvarighet till att kedja och kombinera väntande resultat:

```java
var v = CompletableFuture.supplyAsync(() -> {
    try { return hämtaVäder("Malmö"); } catch (InterruptedException e) { throw new RuntimeException(e); }
});
var n = CompletableFuture.supplyAsync(() -> {
    try { return hämtaNyheter(); } catch (InterruptedException e) { throw new RuntimeException(e); }
});

CompletableFuture.allOf(v, n).join();            // vänta på alla
System.out.println(v.join() + " / " + n.join());
```

`supplyAsync` kör på en delad pool och tillåter inte checked exceptions, så vi kastar om `InterruptedException` som `RuntimeException`. Utskriften blev:

```text
Soligt i Malmö / Inga nyheter är goda nyheter
```

Det snabbaste av flera, till exempel för en timeout, får du med `anyOf`:

```java
var snabbast = CompletableFuture.anyOf(
    CompletableFuture.supplyAsync(() -> { try { Thread.sleep(300); } catch (InterruptedException e) {} return "sköldpaddan"; }),
    CompletableFuture.supplyAsync(() -> { try { Thread.sleep(50); } catch (InterruptedException e) {} return "haren"; }));
System.out.println("Först klar: " + snabbast.join());   // haren
```

## Parallell ström: CPU-tunga loopar

Virtuella trådar och `CompletableFuture` är till för väntan. För CPU-tungt arbete över en samling finns `parallel()`:

```java
long summa = IntStream.rangeClosed(1, 1_000_000)
    .parallel()
    .asLongStream()
    .map(x -> x % 7)
    .sum();
System.out.println("Parallel stream: " + summa);   // 2999998
```

Strömmen delar upp arbetet över kärnorna åt dig. Lägg inte skrivningar till delad data i en parallell ström utan lås, se [Lock och trådsäkerhet](lock.md).

## När ska du använda vad?

| Situation | Verktyg |
|---|---|
| Många uppgifter som väntar på nätverk eller disk | Virtuella trådar |
| Flera oberoende resultat som ska kombineras | `CompletableFuture.allOf` / `thenCombine` |
| Reagera på det snabbaste | `CompletableFuture.anyOf` |
| CPU-tung bearbetning av en samling | `parallel()` eller en fast trådpool |

Fler kockar ger inte alltid snabbare middag. Mät först.

## TL;DR

Ge jobb till en `ExecutorService` i stället för att skapa trådar själv. Virtuella trådar (Java 21) passar för väntan, `CompletableFuture` för att kombinera resultat och `parallel()` för CPU-tungt arbete. Blanda inte ihop dem: det ena löser väntan, det andra löser beräkningskraft.
