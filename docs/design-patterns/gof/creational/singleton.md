---
title: Singleton
description: "Ibland vill du garantera att exakt en instans av en klass finns i hela applikationen, till exempel en loggningsklass eller en konfigurationshanterare."
parent: "Skapande mönster (Creational)"
nav_order: 50
---

# Singleton

## Problemet

Ibland vill du garantera att exakt **en** instans av en klass finns i hela applikationen, till exempel en loggningsklass eller en konfigurationshanterare.

## Lösningen

```java
public final class Logger {
    private static Logger instance;

    private Logger() { }   // Privat konstruktor: ingen utanför kan skapa fler

    public static synchronized Logger getInstance() {
        if (instance == null) {
            instance = new Logger();
        }
        return instance;
    }

    public void log(String message) {
        System.out.println("Log: " + message);
    }
}
```

```java
Logger.getInstance().log("Applikationen startade.");
System.out.println(Logger.getInstance() == Logger.getInstance());   // true
```

Den privata konstruktorn stoppar `new Logger()` utanför klassen. `synchronized` skyddar mot att två trådar skapar varsin instans samtidigt vid första anropet.

## Enum-singleton

Java har ett kortare sätt som är trådsäkert utan extra kod. En `enum` med ett enda värde skapas av JVM exakt en gång:

```java
enum EnumLogger {
    INSTANCE;

    public void log(String message) {
        System.out.println("Log: " + message);
    }
}
```

```java
EnumLogger.INSTANCE.log("Samma sak, som enum.");
```

En enum kan också implementera ett interface, vilket klassen med bara statiska metoder inte kan:

```java
interface Greeter { String greet(); }

enum SwedishGreeter implements Greeter {
    INSTANCE;

    public String greet() { return "Hej!"; }
}
```

## Varför inte bara en klass med statiska metoder?

En rimlig fråga. Skillnaden:

| | Klass med statiska metoder | Singleton |
|---|---|---|
| Kan implementera interface | Nej | Ja, viktigt för DI och testning |
| Kan bytas ut i test | Nej | Ja, via interfacet |
| Kontrollerad skapandetidpunkt | Nej, klassen initieras vid första användning | Ja, explicit i `getInstance()` |

## Varning — Singleton är kontroversiellt

Singleton är det mest kritiserade GoF-mönstret, och med rätta: det introducerar **globalt, delat tillstånd**. Det gör kod svårare att enhetstesta (du kan inte lätt byta ut singletonen mot en testdubblett) och skapar dolda beroenden mellan orelaterade delar av koden. Behovet "en instans för hela appen" löses oftast bättre med en singleton-livstid i en DI-container, se [Livstider och captive dependency](../../di-lifetimes.md). Du får samma garanti, men via ett interface som går att byta ut vid test, i stället för hårdkodad global åtkomst.

Se [Singleton-fällan](../../singleton-trap.md) för hur en föränderlig Singleton gör tester flaky. Tänk efter en gång till innan du gör en. Den är lätt att lägga dit och lurig att bli av med.

## TL;DR

Singleton garanterar exakt en instans via en privat konstruktor och en statisk åtkomstpunkt, eller i Java ännu enklare som en `enum` med ett värde. Föredra en singleton-livstid i en DI-container framför att skriva mönstret för hand när du kan: samma effekt, mindre globalt tillstånd att felsöka.
