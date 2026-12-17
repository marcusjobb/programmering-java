---
title: Grunderna — arv och @Override
description: "Innan interfaces och abstrakta klasser: den enklaste formen av polymorfism bygger bara på vanligt arv och @Override. Det här är fundamentet resten av kapitlet bygger vidare på."
author: Marcus Ackre Medina
parent: Polymorfism
nav_order: 10
---
# Grunderna — arv och @Override

Innan interfaces och abstrakta klasser: den enklaste formen av polymorfism bygger bara på vanligt arv och `@Override`. Det här är fundamentet resten av kapitlet bygger vidare på.

## När du läst detta ska du kunna

- Förklara vad `@Override` gör och varför Java inte behöver `virtual`
- Förklara skillnaden på deklarerad typ och faktisk typ
- Skapa en `List<BasKlass>` med blandade subklasser och loopa polymorft
- Använda `instanceof` för att komma åt medlemmar som bara finns på subklassen

## Vad polymorfism faktiskt betyder

Ordet kommer från grekiskans *poly* (många) och *morphe* (form) — många former av samma sak. I praktiken: samma metodanrop ger olika resultat beroende på vilket objekt som faktiskt tar emot det.

I Java är alla vanliga instansmetoder redan "virtuella": en subklass får skriva sin egen version av en metod i basklassen, och det är den som körs. Du behöver inget nyckelord i basklassen (till skillnad från `virtual` i C#). Vill du förbjuda det markerar du metoden `final`. I subklassen skriver du `@Override` ovanför metoden. Annotationen är inte obligatorisk, men den gör att kompilatorn säger ifrån om du stavar fel eller om metoden inte finns i basklassen. Skriv alltid `@Override`.

```java
static class Animal {
    final String name;
    Animal(String name) { this.name = name; }
    public void makeSound() { }
}

static class Dog extends Animal {
    Dog(String name) { super(name); }
    @Override public void makeSound() { System.out.println(name + ": Voff!"); }
}

static class Cat extends Animal {
    Cat(String name) { super(name); }
    @Override public void makeSound() { System.out.println(name + ": Mjau!"); }
}
```

## Deklarerad typ och faktisk typ är inte samma sak

Skriver du `Animal myAnimal = new Dog("Fido");` har variabeln en **deklarerad** typ (`Animal` — det du får skriva och vad kompilatorn tillåter) och en **faktisk** typ (`Dog` — vad objektet verkligen är). Java håller reda på båda samtidigt. När du anropar `myAnimal.makeSound()` är det den faktiska typen som avgör vilken kod som körs — det blir "Voff!", inte tystnad, trots att variabeln bara vet att den är en `Animal`.

```
Fido: Voff!
```

Att spara ett `Dog`-objekt i en `Animal`-variabel kallas **uppcastning**, och det är alltid säkert eftersom en `Dog` per definition är en `Animal`. Java gör den automatiskt.

## Varför det här är användbart

Utan polymorfism tvingas du hålla en separat lista och en separat loop per djurtyp — en för hundar, en för katter, och en till för varje ny typ du lägger till. Med polymorfism räcker en enda `List<Animal>` med blandat innehåll och en enda loop:

```java
List<Animal> animals = List.of(new Dog("Fido"), new Cat("Luna"), new Dog("Buster"), new Worm("Orm"));

for (Animal a : animals) {
    a.makeSound();   // kör automatiskt rätt override, oavsett faktisk typ
}
```

### Utskrift

```
Fido: Voff!
Luna: Mjau!
Buster: Voff!
Orm: ...
```

Lägg till `class Worm extends Animal` med sin egen `makeSound()`, och loopen ändras aldrig. Det är kärnan i principen "öppen för utökning, stängd för ändring" — ny funktionalitet utan att röra befintlig kod.

## När basklassen inte räcker till

`makeSound()` fungerar rakt av i loopen eftersom den finns på `Animal`. Men lägger du en metod som `bite()` bara på `Dog`, vet `Animal` inget om den — `a.bite()` kompilerar inte när `a` är deklarerad som `Animal`. Då behöver du fråga vad objektet faktiskt är, och Java ger dig `instanceof` med mönstermatchning för det:

```java
for (Animal a : animals) {
    a.makeSound();
    if (a instanceof Dog dog) {   // kollar typen och skapar variabeln dog
        dog.bite();
    }
}
```

`a instanceof Dog dog` kollar den faktiska typen och skapar samtidigt en färdigt typad variabel (`dog`) att jobba med om det stämmer. Det finns också en explicit cast, `(Dog) cat`, som kraschar med en `ClassCastException` om typen inte stämmer:

```java
Animal cat = new Cat("Tiger");
try {
    Dog notADog = (Dog) cat;
} catch (ClassCastException e) {
    System.out.println("ClassCastException: en Cat är ingen Dog");
}
```

`instanceof`-mönstret är det säkrare valet av de två, eftersom det aldrig kraschar, bara svarar nej.

Tumregeln är enkel: metoder som finns på basklassen och skrivs över behöver aldrig `instanceof` eller cast — polymorfismen sköter det automatiskt. Först när du vill åt något som bara finns på en specifik subklass behöver du fråga vilken typ det faktiskt är.

Säg "låt" till en hund och en katt och du får två olika konserter. Samma uppmaning, olika svar.

## TL;DR

| Begrepp | Vad det gör |
|---------|-------------|
| Vanlig instansmetod | Kan skrivas över i subklasser, ingen `virtual` behövs |
| `@Override` (subklass) | Skriver den egna versionen, kompilatorn kontrollerar |
| `final` (metod) | Förbjuder att metoden skrivs över |
| Uppcastning | Subklass-objekt sparas i basklass-variabel — alltid säkert |
| `List<BasKlass>` | En lista, blandade subklasser, en loop |
| `instanceof` med mönster | Kollar faktisk typ, ger dig en typad variabel att jobba med |
| `(Typ) objekt` | Explicit nedcastning — kan kasta `ClassCastException` om fel |
