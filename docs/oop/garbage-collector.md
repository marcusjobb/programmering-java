---
title: Garbage Collector
description: "Garbage Collector är JVM:ens automatiska minneshanterare. Den spårar vilka objekt som används och frigör minnet för dem som inte längre nås."
parent: Objektorienterad programmering (OOP)
nav_order: 220
---
# Garbage Collector (GC)

Garbage Collector är JVM:ens automatiska minneshanterare. Den spårar vilka objekt som används och frigör minnet för dem som inte längre nås.

## När du läst detta ska du kunna

- Förklara vad Garbage Collector är och vad den gör
- Beskriva skillnaden mellan stack och heap
- Förklara vad "rotreferens" innebär
- Förstå varför du nästan aldrig behöver tänka på minne i Java

## Stack och heap

Java använder två minnesutrymmen:

| | Stack | Heap |
|-|-------|------|
| **Vad lagras** | Primitiva typer (`int`, `double`, `boolean`) och referenser i lokala variabler | Alla objekt (klasser), strängar, arrayer |
| **Livstid** | Bestäms av scope, frigörs automatiskt när metoden returnerar | Bestäms av GC |
| **Hastighet** | Snabb, LIFO | Lite långsammare |

```java
void method() {
    int x = 42;               // på stacken, frigörs när metoden returnerar
    var car = new Car("Volvo"); // referensen "car" på stacken, Car-objektet på heapen
}
// Car-objektet på heapen lever kvar tills GC städar
```

I Java hamnar *alla* objekt på heapen. Det finns inget `struct` som lever på stacken.

## Hur GC vet vad den kan ta bort

GC letar efter **rötter**: aktiva lokala variabler, statiska fält och anrop på call-stacken. Allt som kan nås från en rot är "levande". Allt som inte kan nås är skräp och kan tas bort.

```java
var a = new Car("Volvo");   // a pekar på ett Car-objekt
var b = a;                  // b pekar på samma objekt
a = null;                   // a pekar inte längre dit
                            // men b gör det: objektet lever kvar
b = null;                   // nu pekar ingen dit: kan städas av GC
```

Vi kan se det med en `WeakReference`, som inte räknas som en rot:

```java
var weak = new WeakReference<>(car);
// ... a = null; System.gc(); ...
System.out.println("efter a = null: " + (weak.get() != null));   // true
// ... b = null; System.gc(); ...
System.out.println("efter b = null: " + (weak.get() != null));   // false
```

Utskrift (körd med JDK 21):

```
efter a = null: true
efter b = null: false
```

`System.gc()` är bara en vädjan till JVM:en, men i det här lilla programmet fungerade den.

## Generationer

De flesta JVM-samlare (G1, som är standard sedan Java 9, och ZGC) delar upp heapen efter objektens ålder, för att jobba effektivt:

| Generation | Innehåller | Städas |
|------------|-----------|--------|
| **Young** | Nyskapade objekt | Ofta, snabbt |
| **Old** | Objekt som överlevt flera varv | Sällan, långsammare |

Kortlivade objekt (till exempel temporära variabler i loopar) städas snabbt från young. Då behöver GC inte gå igenom hela heapen varje gång. Hur många generationer det finns och exakt hur de heter skiljer mellan samlare och JDK-versioner. Det här är en förenkling.

## Du behöver sällan tänka på GC

I de allra flesta Java-program behöver du inte tänka på minne alls.

**Undantag:** håller du **andra resurser** än minne (filer, databasanslutningar, nätverk) behöver du hjälpa till med `AutoCloseable`:

```java
try (var reader = Files.newBufferedReader(Path.of("data.txt"))) {
    System.out.println(reader.readLine());
}   // stängs automatiskt
```

Se [Finalizer, AutoCloseable och Cleaner](destructor.md) för detaljer.

## Manuellt anropa GC (gör inte detta i produktion)

```java
System.gc();   // en förfrågan, inte ett kommando. Undvik i riktig kod
```

Anropet är en *hint*. JVM:en får ignorera det, och när den lyder kan det göra saker **långsammare** eftersom du stör GC:ns eget schema.

## Minnesläckor i Java

Trots GC kan du orsaka minnesläckor, vanligast när:

- Du registrerar lyssnare (listeners) men aldrig tar bort dem
- Du håller statiska samlingar som fortsätter växa
- Du lägger objekt i cacher utan att ta bort dem

```java
// Klassisk läcka: en statisk lista som bara växer
static final List<byte[]> cache = new ArrayList<>();
cache.add(new byte[1_000_000]);   // nås från en rot (statiskt fält): aldrig skräp
```

Någon annan städar åt dig. Men ligger strumporna kvar i handen så räknas de inte som skräp.

Vill du se hur lyssnare fungerar i Java, läs [Händelser i Java](events/index.md).

## TL;DR

- GC frigör minne automatiskt: du behöver nästan aldrig tänka på det
- Alla objekt ligger på heapen och lever tills inget refererar till dem
- GC delar upp heapen efter ålder, så att kortlivade objekt städas billigt
- Andra resurser (filer, anslutningar) hanteras med `AutoCloseable` + try-with-resources
- Undvik `System.gc()`: lita på GC:ns eget schema
