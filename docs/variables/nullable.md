---
title: Null och Optional
author: Marcus Ackre Medina
description: "Alla referenstyper i Java kan vara null. Så hanterar du det: null-kontroller, Objects och Optional."
parent: Variabler
nav_order: 280
---
# Null och Optional

I Java kan **varje** referenstyp vara `null`, och språket hjälper dig inte att hålla reda på vilka som får vara det. Det är en av de vanligaste felkällorna i Java-program. Den här sidan visar hur du skyddar dig.

## När du läst detta ska du kunna

- Förstå varför `NullPointerException` uppstår
- Läsa de hjälpsamma NPE-meddelandena
- Använda `Objects.requireNonNull` och `Objects.requireNonNullElse`
- Använda `Optional` för returvärden som ibland saknas
- Förstå att Java saknar `?.` och `??`

## null och primitiva typer

Primitiva typer (`int`, `boolean`, `double`) kan aldrig vara `null`. Deras "boxade" motsvarigheter (`Integer`, `Boolean`, `Double`) är klasser och kan vara det. Det är Javas motsvarighet till C#:s `int?`:

```java
int a = null;       // kompileringsfel
Integer b = null;   // OK

Integer age = null;

if (age != null) {
    System.out.println("Ålder: " + age);
} else {
    System.out.println("Ålder okänd");
}
```

```text
Ålder okänd
```

Se upp med att pakera upp en `null`. `int a = age;` kompilerar fint men kraschar:

```java
Integer age = null;
int a = age;   // NullPointerException
```

```text
Cannot invoke "java.lang.Integer.intValue()" because "<local1>" is null
```

## NullPointerException

Anropar du en metod på något som är `null` får du `NullPointerException` (NPE). Sedan Java 14 berättar meddelandet **vad** som var `null`:

```java
record Address(String city) { }
record Person(String name, Address address) { }

Person p = new Person("Kim", null);
System.out.println(p.address().city());
```

```text
Cannot invoke "Address.city()" because the return value of "Person.address()" is null
```

Namn på lokala variabler visas bara om du kompilerar med `javac -g`, annars står där `"<local1>"` som ovan. Maven gör det åt dig.

`null` är inte noll och inte tom text. Det är en tom hylla där lådan borde stå.

## Skyddet du har: if och Objects

Java har inga null-operatorer som C#:s `?.`, `??` och `??=`. Du skriver det för hand:

```java
String name = null;

String displayName = name != null ? name : "Gäst";
System.out.println(displayName);   // Gäst
```

Det finns hjälpare i klassen `Objects`:

```java
System.out.println(Objects.requireNonNullElse(name, "Gäst"));   // Gäst
System.out.println(Objects.toString(name, "Gäst"));             // Gäst
System.out.println(Objects.equals(name, null));                 // true
```

`Objects.equals(a, b)` är null-säker, så den kraschar inte som `a.equals(b)` gör om `a` är `null`. Ett annat knep: ställ den som aldrig är `null` först, `"hej".equals(s)`, så blir svaret `false` även om `s` är `null`.

## Kolla inputen först

Operatorerna ovan hanterar `null` som du **förväntar** dig. Ibland är `null` helt enkelt fel, och då är det bättre att stoppa direkt än att låta det krypa vidare. Som när du bakar: titta i skafferiet innan du smälter chokladen.

```java
Objects.requireNonNull(order, "order får inte vara null");
```

`requireNonNull` kastar `NullPointerException` med ditt meddelande om värdet är `null`, och felet kommer direkt och tydligt i stället för långt därifrån. Det visas mer utförligt i [Typer](types.md).

## Optional: när null är ett förväntat svar

Är `null` ett *vanligt* svar, till exempel "det finns kanske inget smeknamn", är `Optional` ett tydligare sätt att säga det än att returnera `null`. Typen signalerar för den som anropar: "här kan det saknas något, hantera det".

```java
static Optional<String> findNickname(String name) {
    return name.equals("Clark") ? Optional.of("Superman") : Optional.empty();
}

Optional<String> nick = findNickname("Clark");
System.out.println(nick.isPresent() + " " + nick.get());
System.out.println(findNickname("Lois").orElse("inget smeknamn"));
findNickname("Clark").ifPresent(n -> System.out.println("Hej " + n));
System.out.println(findNickname("Clark").map(String::toUpperCase).orElse("?"));
```

```text
true Superman
inget smeknamn
Hej Superman
SUPERMAN
```

Anropar du `get()` eller `orElseThrow()` på en tom `Optional` får du `NoSuchElementException: No value present`. Den som ropar på `get()` utan kontroll har bara bytt en NPE mot ett annat undantag. Föredra `orElse`, `ifPresent`, `map` och `orElseThrow` med eget undantag.

Skriver du ut en `Optional` ser den ut så här:

```text
Optional[Superman]
Optional.empty
```

`Optional.ofNullable(x)` gör en `Optional` av något som *kan* vara `null`, och kedjor med `map` motsvarar C#:s `?.`:

```java
String city = Optional.ofNullable(p)
        .map(Person::address)
        .map(Address::city)
        .orElse("Okänd stad");
System.out.println(city);
```

```text
Okänd stad
```

Läs det: hämta `p.address().city()`, och om något längs vägen är `null`, använd `"Okänd stad"`.

### Tumregler för Optional

- Använd den som **returtyp** när värdet ibland saknas.
- Använd den **inte** som fält, parameter eller i samlingar. Där gör den mest koden krångligare.
- Returnera aldrig `null` från en metod som returnerar `Optional`.
- `requireNonNull` för det som aldrig får vara `null`, `Optional` för returvärden som ibland saknas.

Det finns också annotationer som `@Nullable` och `@NonNull` (till exempel från JSpecify) som verktyg och IDE:n kan varna med, men språket i sig kontrollerar dem inte.

## TL;DR

| Behov | Java |
|-------|------|
| Värdetyp som kan vara null | `Integer`, `Boolean` ... (boxade typer) |
| Defaultvärde om null | `x != null ? x : y` eller `Objects.requireNonNullElse(x, y)` |
| Stoppa om null | `Objects.requireNonNull(x, "meddelande")` |
| Returvärde som kan saknas | `Optional<T>` |
| Null-säker jämförelse | `Objects.equals(a, b)` eller `"konstant".equals(x)` |
| Kedja `?.` | `Optional.ofNullable(x).map(...).orElse(...)` |
