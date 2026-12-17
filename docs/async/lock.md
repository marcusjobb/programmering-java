---
title: Lock och trådsäkerhet
description: "synchronized, ReentrantLock och AtomicInteger: skydda delad data när flera trådar arbetar samtidigt."
parent: Asynkron
nav_order: 20
---
# Lock och trådsäkerhet

När flera trådar delar på data måste du skydda åtkomsten. Java har tre vanliga verktyg: nyckelordet `synchronized`, klassen `ReentrantLock` och de atomära klasserna som `AtomicInteger`.

## När du läst detta ska du kunna

- Förklara vad en race condition är.
- Använda `synchronized` för att skydda ett kritiskt avsnitt.
- Använda `ReentrantLock` när du behöver mer kontroll.
- Välja `AtomicInteger` när du bara räknar.

## Problemet: race condition

Utan lås kan trådar skriva över varandras ändringar. Här ökar tio trådar en räknare 1000 gånger var:

```java
static int counter = 0;

static void runTen(Runnable r) throws Exception {
    try (var pool = Executors.newFixedThreadPool(10)) {
        List<Future<?>> fs = new ArrayList<>();
        for (int i = 0; i < 10; i++) fs.add(pool.submit(r));
        for (var f : fs) f.get();
    }
}

runTen(() -> { for (int i = 0; i < 1000; i++) counter++; });
System.out.println("Utan lås:   " + counter + " (borde vara 10000)");
```

En körning gav:

```text
Utan lås:   8247 (borde vara 10000)
```

Siffran blir olika varje gång. `counter++` är inte atomär: läs, addera, skriv. Två trådar kan läsa samma värde och båda skriva tillbaka samma värde plus ett.

## synchronized

Varje objekt i Java kan användas som lås. Bara en tråd i taget kommer in i ett `synchronized`-block för samma objekt:

```java
static class SafeCounter {
    private final Object lock = new Object();
    private int count;

    void increment() {
        synchronized (lock) {
            count++;
        }
    }

    int count() {
        synchronized (lock) {
            return count;
        }
    }
}
```

```text
synchronized: 10000
```

Vi låser på ett privat objekt (`lock`) och inte på `this`. Då kan ingen utanför klassen råka ta samma lås. Läsningen skyddas också, annars kan en annan tråd se ett gammalt värde.

Du kan också skriva `synchronized` på en hel metod, men då låser du hela metoden. Ett block ger kortare lås.

## ReentrantLock: mer kontroll

`ReentrantLock` gör samma sak men ger dig mer: `tryLock` med timeout, rättvis kö och separata läs- och skrivlås. Priset är att du själv måste låsa upp, alltid i `finally`:

```java
static class LockCounter {
    private final ReentrantLock lock = new ReentrantLock();
    private int count;

    void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();   // även om något kastar undantag
        }
    }
}
```

```text
ReentrantLock: 10000
```

Glömmer du `finally` kan en tråd som kraschar hålla låset för alltid. Det är den stora skillnaden mot `synchronized`, som släpper låset åt dig.

Med `tryLock` väntar du bara en stund:

```java
var l = new ReentrantLock();
if (l.tryLock(100, TimeUnit.MILLISECONDS)) {
    try {
        System.out.println("tryLock fick låset");
    } finally {
        l.unlock();
    }
}
```

För data som läses ofta och skrivs sällan finns `ReentrantReadWriteLock`, där många trådar får läsa samtidigt men en skrivare får vara ensam.

## AtomicInteger: när du bara räknar

För en enkel räknare behövs inget lås alls:

```java
var atomic = new AtomicInteger();
runTen(() -> { for (int i = 0; i < 1000; i++) atomic.incrementAndGet(); });
System.out.println("AtomicInteger: " + atomic.get());   // 10000
```

Atomära klasser använder processorns egna instruktioner och är ofta snabbare än lås.

## Jämförelse

| | `synchronized` | `ReentrantLock` | `AtomicInteger` |
|--|----------------|-----------------|-----------------|
| Släpper låset automatiskt | Ja | Nej, `finally` | Inget lås |
| Timeout (`tryLock`) | Nej | Ja | Nej |
| Passar för | Enkla kritiska avsnitt | Behov av extra kontroll | Räknare och flaggor |

## Vad ett lås inte löser

- **Deadlock:** tråd A håller lås 1 och väntar på lås 2, tråd B håller lås 2 och väntar på lås 1. Båda väntar för alltid. Ta alltid lås i samma ordning.
- **Starvation:** en tråd får aldrig låset för att andra alltid hinner först.
- **Onödig serialisering:** för stora låsblock tar bort fördelen med trådar. Håll blocken korta.

Tänk toalettnyckeln på en bensinmack: en i taget, och lämna tillbaka den direkt efteråt.

## TL;DR

```java
synchronized (lock) { count++; }          // enkelt, släpper själv

lock.lock();                               // ReentrantLock
try { count++; } finally { lock.unlock(); }

atomic.incrementAndGet();                  // bara en räknare
```

Se också [Threading och ExecutorService](threading.md).
