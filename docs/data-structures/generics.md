---
title: Generics
description: "Du har redan använt generics: varje gång du skrivit List<String> eller Map<String, Integer> har <T>-innehållet varit generics. Den här sidan förklarar vad som faktiskt händer."
author: Marcus Ackre Medina
parent: Datastrukturer
nav_order: 10
---

# Generics

Du har redan använt generics: varje gång du skrivit `List<String>` eller `Map<String, Integer>` har det som står inom `<>` varit generics i praktiken. Den här sidan förklarar vad som faktiskt händer.

## När du läst detta ska du kunna

- Förklara vad `<T>` betyder och varför det finns
- Skriva en egen generisk klass och en egen generisk metod
- Använda `extends` för att begränsa vilka typer som får användas

## Problemet generics löser

Utan generics skulle du antingen skriva en separat klass per typ...

```java
public class IntBox {
    public int value;
}

public class StringBox {
    public String value;
}
// ... en klass per typ du någonsin kommer behöva
```

...eller använda `Object` och tappa typsäkerheten:

```java
public class ObjectBox {
    public Object value;
}

ObjectBox box = new ObjectBox();
box.value = 5;
String text = (String) box.value;  // Kraschar vid körning: ClassCastException
```

Koden kompilerar utan en enda varning, men när den körs får du `ClassCastException`. Generics ger dig det bästa av båda: **en** klass, som fungerar för **valfri typ**, med **full typsäkerhet** kvar vid kompilering.

## En egen generisk klass

```java
public class Box<T> {
    private T value;

    public Box(T value) {
        this.value = value;
    }

    public T getValue() { return value; }
    public void setValue(T value) { this.value = value; }
}

Box<Integer> intBox    = new Box<>(5);
Box<String>  stringBox = new Box<>("hej");

// intBox.setValue("text");  // Kompileringsfel: Box<Integer> accepterar bara Integer
// stringBox.setValue(5);    // Kompileringsfel: Box<String> accepterar bara text
```

`T` är en platshållare för en typ som bestäms först när klassen används. Namnet `T` är konvention (Type), inte ett krav, men du kommer se `T` överallt i Java-kod. Andra vanliga bokstäver är `E` (element), `K` och `V` (key och value).

Lägg också märke till `new Box<>(5)`. De tomma `<>` kallas *diamond operator*: kompilatorn räknar ut typen från vänstersidan, så du slipper skriva den två gånger.

Typargumentet måste vara en referenstyp. `Box<int>` går inte, du skriver `Box<Integer>` och Java packar in och ut talet åt dig (*autoboxing*).

## En egen generisk metod

Generics fungerar lika bra på enskilda metoder, utan att hela klassen behöver vara generisk. Typparametern skrivs före returtypen:

```java
public static <T> T forsta(List<T> lista) {
    return lista.get(0);
}

int tal    = forsta(List.of(1, 2, 3));        // T blir Integer
String ord = forsta(List.of("a", "b"));       // T blir String
```

Kompilatorn räknar oftast ut `T` själv utifrån argumentet. Du behöver sällan skriva `Main.<Integer>forsta(...)` explicit.

## Begränsa T med `extends`

Ibland behöver din generiska kod göra mer än bara lagra värdet, till exempel jämföra det. Då måste du tala om vilka typer som är tillåtna:

```java
public static <T extends Comparable<T>> T storstaVarde(List<T> lista) {
    T storst = lista.get(0);
    for (T item : lista) {
        if (item.compareTo(storst) > 0) {
            storst = item;
        }
    }
    return storst;
}

System.out.println(storstaVarde(List.of(3, 9, 4)));                    // 9
System.out.println(storstaVarde(List.of("päron", "banan", "äpple")));  // äpple
```

Utan `extends Comparable<T>` vet kompilatorn inte att `compareTo` finns, och koden kompilerar inte.

| Begränsning | Betyder |
|---|---|
| `<T extends Comparable<T>>` | T måste implementera det gränssnittet |
| `<T extends Number>` | T måste vara `Number` eller ärva från den |
| `<T extends Animal & Comparable<T>>` | T måste uppfylla flera krav (klassen först, sedan gränssnitt med `&`) |
| `<?>`, `<? extends Number>` | *Wildcard*: "någon typ", respektive "någon typ som är en `Number`" |

Java har ingen motsvarighet till `where T : new()` eller `where T : struct`. Skälet förklaras längre ner under *type erasure*.

Wildcards används oftast i parametrar när du bara ska läsa:

```java
public static double summa(List<? extends Number> tal) {
    double s = 0;
    for (Number n : tal) s += n.doubleValue();
    return s;
}

System.out.println(summa(List.of(1, 2.5, 3L)));   // 6.5
```

## Flera typparametrar

`Map<K, V>` är samma idé, bara med två platshållare istället för en:

```java
public class Par<F, A> {
    public final F forsta;
    public final A andra;

    public Par(F forsta, A andra) {
        this.forsta = forsta;
        this.andra = andra;
    }
}

Par<String, Integer> par = new Par<>("ålder", 30);
System.out.println(par.forsta + "=" + par.andra);   // ålder=30
```

Behöver du bara en liten, oföränderlig datahållare som `Par` går det ännu kortare med en [record](records.md): `record Par<F, A>(F forsta, A andra) {}`.

## Generics du redan känner igen

Nu när du vet vad `<T>` betyder, gå gärna tillbaka och läs [List](list.md) och [Map](map.md) igen. `List<E>` och `Map<K, V>` är exakt det här mönstret, inbyggt i Java.

## Type erasure: Java glömmer typen

Det finns en sak i Java som skiljer sig mot många andra språk. Generics finns bara för kompilatorn. När programmet körs har typargumenten *raderats* (type erasure):

```java
List<String>  strangar = new ArrayList<>();
List<Integer> heltal   = new ArrayList<>();
System.out.println(strangar.getClass() == heltal.getClass());   // true
```

Vid körning är båda bara `ArrayList`. Konsekvensen är att du inte kan skriva `new T()`, `T[] arr = new T[10]` eller `x instanceof List<String>`. Det är också därför `<int>` inte går: bakom kulisserna blir `T` till `Object` (eller sin `extends`-gräns), och en `int` är inget objekt.

## Generics är inte lösningen på allt

Så fort du lärt dig `<T>` är det lätt att vilja använda det överallt. Men `T` vet i grunden ingenting om vilken typ den faktiskt blir, och det syns direkt om du försöker räkna:

```java
public static <T> T add(T first, T second) {
    return first + second;   // Kompileringsfel!
}
```

Kompilatorn vet bara att `T` är "någon typ". Den vet inte att `+` är definierad för den (vad skulle `+` betyda för en `Person`?). Java har dessutom ingen operatoröverlagring alls, så här finns ingen `INumber<T>` att luta sig mot. Den vanliga lösningen är en `extends Number` och att räkna med `doubleValue()`, eller att skicka in själva additionen:

```java
public static <T> T kombinera(T first, T second, BinaryOperator<T> op) {
    return op.apply(first, second);
}

Integer summa = kombinera(2, 3, (a, b) -> a + b);   // 5
```

Poängen: om du behöver en förmåga, ge koden den via en begränsning eller en funktion. Gissa inte att `T` stödjer det du vill göra.

## Vanliga mönster

| Mönster | Användning |
|---|---|
| Generisk container | `Box<T>`, `List<T>`: lagra ett värde av valfri typ typsäkert |
| Generiskt repository | `Repository<T>`: samma CRUD-logik för olika entitetstyper |
| Generisk metod med begränsning | `<T extends Comparable<T>>`: jämför utan att veta exakt typ i förväg |
| Wildcard i parameter | `List<? extends Number>`: läs från vilken lista av tal som helst |

## Vanliga antipatterns

- **Golden Hammer.** Att göra allting generiskt "för säkerhets skull", även klasser som bara någonsin kommer användas med en typ. Om `Box<T>` i praktiken alltid används som `Box<Kund>` är `T` bara komplexitet utan vinst. Skriv en vanlig `KundBox` istället.
- **Råtyper (raw types).** Att skriva `List lista = new ArrayList();` utan typargument. Det kompilerar, men du tappar all typsäkerhet och är tillbaka vid `ClassCastException`.
- **För många typparametrar.** `Converter<TInput, TOutput, TContext, TResult>` är i praktiken oläsbart. Fler än två typparametrar är ofta ett tecken på att klassen försöker göra för mycket.
- **Generisk kod som döljer en enklare lösning.** Ibland är ett gränssnitt (`Comparable`, `Shape`) rätt verktyg istället för generics. Polymorfism och generics löser besläktade men olika problem. Se [Polymorfism](../oop/polymorphism/index.md).

`T` är bara en tom etikett. Du skriver dit vad som ska i burken när du använder den.

## TL;DR

`<T>` är en platshållare för en typ som bestäms när klassen eller metoden används. Det ger dig en enda implementation som fungerar typsäkert för vilken referenstyp som helst, istället för en klass per typ eller att tappa typsäkerheten med `Object`. Typen finns bara vid kompilering (type erasure).

## Obligatorisk dad-joke

Varför är generics så bra på att hålla hemligheter?

De vet inte vad `T` faktiskt är förrän precis i sista stund. Och efter kompileringen har de glömt det igen.
