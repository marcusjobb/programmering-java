---
title: Finalizer, AutoCloseable och Cleaner
description: "Java har ingen destruktor. Finalizern är utfasad, och städning av resurser görs med AutoCloseable och try-with-resources."
parent: Objektorienterad programmering (OOP)
nav_order: 210
---
# Finalizer, AutoCloseable och Cleaner

Java har ingen destruktor som i C++. Minnet sköts av Garbage Collector, och för andra resurser (filer, databaskopplingar, nätverk) städar du själv med `AutoCloseable`.

## När du läst detta ska du kunna

- Förklara varför Java inte har en destruktor
- Veta att `finalize()` är utfasad och varför
- Använda `AutoCloseable` och try-with-resources
- Känna till `Cleaner` som säkerhetsnät

## finalize() — det gamla sättet

Alla klasser ärver `finalize()` från `Object`. Idén var att GC skulle anropa den precis innan objektet städades bort. Den metoden är sedan Java 9 **deprecated** och sedan Java 18 **deprecated for removal**. Kompilerar du den i JDK 21 får du:

```
warning: [removal] finalize() in Object has been deprecated and marked for removal
```

Problemen är desamma som för finalizers i andra språk:

- Du vet **inte när** (eller ens om) den körs
- Den fördröjer GC:n
- Ett undantag i den sväljs tyst
- Den kan råka återuppliva objektet

Skriv aldrig en ny `finalize()`. Använd det som kommer härnäst.

## AutoCloseable och try-with-resources — rätt väg

Håller din klass en resurs implementerar du `AutoCloseable` och skriver en `close()`-metod. Sedan använder du klassen i ett `try`-block med parentes.

```java
public class FilePrinter implements AutoCloseable {
    private final String name;

    public FilePrinter(String name) {
        this.name = name;
        System.out.println(name + " öppnad");
    }

    public void write(String text) {
        System.out.println(name + " skriver: " + text);
    }

    @Override
    public void close() {
        System.out.println(name + " stängd");
    }
}

try (var a = new FilePrinter("a.txt"); var b = new FilePrinter("b.txt")) {
    a.write("Hej");
    b.write("Hopp");
}
// close() har körts på båda, även om något kastat ett undantag
```

Utskrift (körd med JDK 21):

```
a.txt öppnad
b.txt öppnad
a.txt skriver: Hej
b.txt skriver: Hopp
b.txt stängd
a.txt stängd
```

Lägg märke till ordningen: resurserna stängs i **omvänd ordning**, sist öppnad stängs först. Det är samma sak som C#:s `using`, fast med parentes i `try`.

Alla JDK:s resurser (`Scanner`, `BufferedReader`, `Connection` med flera) implementerar `AutoCloseable`, så använd alltid try-with-resources för dem.

## Cleaner — säkerhetsnät

Ibland vill du ha ett nät under linan om någon glömmer `close()`. Sedan Java 9 finns `java.lang.ref.Cleaner`. Du registrerar en städuppgift som **inte får peka på själva objektet** (då kan det aldrig städas bort).

```java
public class Resource implements AutoCloseable {
    private static final Cleaner CLEANER = Cleaner.create();

    // Måste vara en statisk/fristående klass utan referens till Resource
    private record State(String name) implements Runnable {
        public void run() { System.out.println("Cleaner städar " + name); }
    }

    private final Cleaner.Cleanable cleanable;

    public Resource(String name) {
        cleanable = CLEANER.register(this, new State(name));
    }

    @Override
    public void close() {
        cleanable.clean();   // körs högst en gång
    }
}

try (var r = new Resource("res1")) {
    System.out.println("använder res1");
}
// Utskrift: använder res1 / Cleaner städar res1
```

Glömmer du `close()` körs städningen när GC upptäcker att objektet är oåtkomligt: "någon gång", och inte ens garanterat innan programmet slutar. Det är ett säkerhetsnät, inte en plan.

## Jämförelse med C#

| | C# | Java |
|-|----|------|
| Destruktor | `~Klass()` (finalizer) | `finalize()` (utfasad) |
| Deterministisk städning | `IDisposable` + `using` | `AutoCloseable` + try-with-resources |
| Säkerhetsnät | Finalizer + `GC.SuppressFinalize` | `Cleaner` |

Behöver du skriva en `Cleaner`? Oftast inte. Skönt, då kan vi gå vidare med gott samvete.

## TL;DR

- Java har ingen destruktor, och `finalize()` är utfasad: skriv inte en ny
- För resurser: implementera `AutoCloseable` och använd try-with-resources
- Resurser stängs i omvänd ordning
- `Cleaner` är ett säkerhetsnät, inte en ersättning för `close()`

Se även: [Garbage Collector](garbage-collector.md)
