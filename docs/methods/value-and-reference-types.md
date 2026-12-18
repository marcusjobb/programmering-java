---
title: Värde- och referenstyper
author: Marcus Ackre Medina
description: "Java skickar alltid en kopia: av talet för primitiva typer, av adressen för objekt. Därför kan en metod ändra ett objekt men aldrig byta ut anroparens variabel."
parent: Metoder
nav_order: 30
---
# Värde- och referenstyper: vem skickas hur?

I vissa språk finns `ref` och `out` för att låta en metod ändra anroparens variabel. Java har inget av dem. Ändå kan en metod ändra en lista eller ett objekt som du skickar in. Hur går det ihop? Svaret är att **Java alltid skickar en kopia**, men vad kopian *innehåller* beror på typen.

## När du läst detta ska du kunna

- Förklara skillnaden mellan primitiva typer och referenstyper
- Förklara varför Java sägs skicka allt "by value"
- Avgöra om en ändring i en metod syns hos anroparen
- Förklara varför `String` inte går att ändra inifrån en metod
- Undvika den klassiska "klona en array"-buggen

## Primitiva typer: kopian är själva värdet

`int`, `double`, `boolean`, `char` och de andra primitiva typerna innehåller själva värdet. När du skickar en sådan till en metod får metoden en kopia av talet. Ändrar metoden kopian är originalet opåverkat:

```java
static void doubleIt(int number) {
    number *= 2;   // ändrar bara kopian
}

int mine = 5;
doubleIt(mine);
System.out.println(mine);
```

```text
5
```

## String: en referenstyp som beter sig som ett värde

`String` är en klass och alltså en referenstyp, men den är **oföränderlig** (*immutable*). Ingen metod kan någonsin ändra en existerande sträng. Varje "ändring" (`+`, `toUpperCase()`, `replace()`) skapar en helt **ny** sträng i minnet:

```java
static void tryChange(String text) {
    text = text.toUpperCase();   // skapar en NY sträng, pekar bara om den lokala variabeln
}

String name = "kim";
tryChange(name);
System.out.println(name);
```

```text
kim
```

Eftersom ingen kan skriva över en strängs innehåll bakom din rygg spelar det ingen roll att `String` egentligen är en referens. Den *känns* som en primitiv typ. Samma sak gäller omslagsklasserna `Integer`, `Double` och `Boolean`: `Integer i2 = i1; i2++;` ger `i2` ett nytt objekt och lämnar `i1` ifred.

## Objekt: kopian är adressen

Klasser, arrayer, `List`, `Map` och allt annat som skapas med `new` är **referenstyper**. Variabeln innehåller inte objektet utan en *adress* till det. Skickar du den till en metod kopieras adressen, och metoden och anroparen pekar därefter på **samma** objekt. Ändrar metoden objektets innehåll syns det hos anroparen:

```java
class Person {
    String name = "";
}

static void changeName(Person p) {
    p.name = "Ändrad";   // ändrar det delade objektet
}

Person person = new Person();
person.name = "Original";
changeName(person);
System.out.println(person.name);
```

```text
Ändrad
```

## Men du kan aldrig byta ut anroparens variabel

Här kommer det som förvirrar mest. Metoden fick en *kopia av adressen*. Pekar den om sin kopia på ett nytt objekt påverkas inte anroparens variabel:

```java
static void replacePerson(Person p) {
    p = new Person();        // den lokala kopian pekar nu på något nytt
    p.name = "Ny person";
}

Person kept = new Person();
kept.name = "Kvar";
replacePerson(kept);
System.out.println(kept.name);
```

```text
Kvar
```

Därför går det inte heller att skriva en `swap` som byter plats på två variabler:

```java
static void swap(Person a, Person b) {
    Person temp = a;
    a = b;
    b = temp;      // byter bara metodens egna kopior
}
```

Efter `swap(x, y)` pekar `x` och `y` precis där de gjorde förut. (I C# löser man det med `ref`. I Java returnerar man i stället ett resultat, eller byter innehållet i en array eller ett objekt, se [Returnera flera värden](out.md).)

Tänk på det så här: skickar du en kopia av nyckeln eller en fotokopia av huset? I Java är det alltid en kopia av *nyckeln*. Med nyckeln kan metoden gå in och flytta på möblerna, men den kan inte byta ut ditt hus.

## Den klassiska buggen: "klona" en array

Det här mönstret dyker upp om och om igen hos nybörjare, oftast av misstag:

```java
static int[] cloneArray(int[] source) {
    int[] result = source;   // kopierar bara REFERENSEN, inte innehållet
    return result;
}

int[] numbers = {1, 2, 3, 4, 5};
int[] copy = cloneArray(numbers);

copy[0] = 999;

System.out.println(Arrays.toString(numbers));
```

```text
[999, 2, 3, 4, 5]
```

`cloneArray` ser ut som att den skapar en kopia, men `int[] result = source;` kopierar bara adressen. `numbers` och `copy` är två namn på samma array, och ändrar du `copy[0]` ändrar du `numbers[0]` också.

### Så klonar du på riktigt

```java
static int[] cloneArray(int[] source) {
    int[] result = new int[source.length];
    for (int i = 0; i < source.length; i++) {
        result[i] = source[i];
    }
    return result;
}
```

Eller kortare med inbyggda verktyg:

```java
int[] copy1 = numbers.clone();                              // arrayens egen clone()
int[] copy2 = Arrays.copyOf(numbers, numbers.length);       // vanligast
int[] copy3 = Arrays.stream(numbers).toArray();             // via en stream
```

Alla tre skapar en **ny** array med samma innehåll. För listor gäller samma sak: `new ArrayList<>(original)` ger en ny föränderlig lista och `List.copyOf(original)` en oföränderlig kopia. Aldrig `List<Integer> copy = original;`.

Obs: det här är *ytliga* kopior. Innehåller arrayen eller listan objekt delar kopian och originalet fortfarande samma objekt.

## Tumregel

| Typ | Kategori | Kopian innehåller | Effekt |
|-----|----------|-------------------|--------|
| `int`, `double`, `boolean`, `char` m.fl. | Primitiv | Själva värdet | Ändring i metoden syns inte hos anroparen |
| `String`, `Integer` m.fl. | Referenstyp, oföränderlig | Adressen | Kan aldrig ändras: "ändring" skapar ett nytt objekt |
| Egna klasser | Referenstyp | Adressen | Ändring av objektets fält syns hos anroparen |
| Arrayer (`int[]`) | Referenstyp | Adressen | Ändring av ett element syns hos anroparen |
| `List`, `Map` osv. | Referenstyp | Adressen | Samma som arrayer |

Lurigt? Ja, första gången. Det som aldrig händer i Java är att en metod kan peka om *din* variabel.

## TL;DR

Java skickar alltid en kopia. För primitiva typer är kopian själva värdet, så ändringar stannar i metoden. För objekt är kopian adressen, så metoden kan ändra objektets innehåll men aldrig byta ut anroparens variabel. `String` är oföränderlig, så den kan inte ändras alls. Vill du ha en riktig kopia av en array eller lista måste du skapa den explicit: `a = b` kopierar bara adressen.

## Övning

🟢 Vad skrivs ut? Tänk först, kör sedan.

```java
static void change(int[] arr, int number) {
    arr[0] = 100;
    number = 100;
}

int[] data = {1, 2, 3};
int n = 1;
change(data, n);
System.out.println(data[0] + " " + n);
```

<details>
<summary>Lösningsförslag</summary>

```text
100 1
```

Arrayen delas, så `arr[0] = 100` syns hos anroparen. Talet `n` skickades som en kopia, så `number = 100` ändrar bara kopian.

</details>

## Nästa steg

[Överlagring](overloading.md), [Returnera flera värden](out.md) och [Testa dig själv](test-yourself.md).
