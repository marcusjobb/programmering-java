---
title: Arv
description: "Arv låter en klass återanvända kod från en annan klass med extends. Här bygger du en djurhierarki och lär dig super, @Override och fällorna."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 80
---
# Arv

## Introduktion

Arv är en viktig princip inom objektorienterad programmering (OOP) där en klass kan ärva egenskaper och beteenden från en annan överordnad klass. Detta möjliggör återanvändning av kod och skapar hierarkier av klasser. I den här artikeln kommer vi att utforska arvets fördelar, begränsningar och olika användningsområden inom programmering.

### Vad är arv?

Arv är en relation mellan två klasser i OOP, där en subklass (nedärvande klass) kan ärva egenskaper och metoder från en superklass (överordnad klass). Superklassen fungerar som en mall eller ritning för de nedärvande klasserna och innehåller gemensamma egenskaper och beteenden som kan återanvändas.

En subklass kan sedan lägga till sina egna unika egenskaper och beteenden, vilket gör att den kan specialisera funktionaliteten från superklassen. Genom denna hierarkiska struktur kan vi organisera vår kod på ett mer modulärt sätt och undvika kodupprepning.

### TL;DR

Arv i Java är en princip där en klass kan ärva egenskaper och beteenden från en annan klass. Det möjliggör kodåteranvändning och skapar hierarkier av klasser.

## När du läst detta ska du kunna

- Förstå och förklara vad arv är och dess betydelse inom programmering.
- Diskutera fördelar och begränsningar med arv.
- Identifiera olika användningsområden där arv kan tillämpas.
- Förstå hur arv implementeras i Java genom kodexempel.

## Vad är arv och hur fungerar det?

Inom OOP är arv en fundamental princip som låter oss skapa hierarkier av klasser. Superklassen innehåller generella egenskaper och metoder som är gemensamma för flera nedärvande klasser, medan subklasserna kan specialisera funktionaliteten genom att lägga till egna unika egenskaper och metoder.

Arv möjliggör även polymorfism, vilket innebär att en instans av en subklass kan användas där en instans av superklassen förväntas. Detta ger oss möjligheten att skriva generell kod som kan hantera olika typer av objekt.

## Fördelar med arv

Arv erbjuder flera fördelar inom programmering:

1. **Kodåteranvändning**: Genom att använda arv kan vi återanvända kod från överordnade klasser i de nedärvande klasserna. Detta minskar behovet av att skriva samma kod flera gånger och förbättrar därmed kodens underhållbarhet och läsbarhet.

2. **Modulär design**: Arv bidrar till en modulär design av program. Genom att dela upp funktionaliteten i olika klasser och använda arv kan vi separera olika ansvarsområden och skapa en hierarki av klasser som är enklare att förstå och hantera.

3. **Kodens struktur**: Arv kan förbättra kodens struktur och organisering. Genom att placera gemensam funktionalitet i överordnade klasser och specialisera den i nedärvande klasser blir koden mer lättläslig och intuitiv.

4. **Utbytbarhet**: Arv möjliggör att objekt av en nedärvande klass kan användas där objekt av en överordnad klass förväntas. Detta skapar möjligheten att behandla objekt på ett enhetligt sätt och gör koden mer flexibel och skalbar.

## Begränsningar med arv

Trots sina fördelar har arv vissa begränsningar och kompromisser:

1. **Tätt kopplade klasser**: Genom att använda arv skapas en tät koppling mellan överordnade och nedärvande klasser. Om du gör ändringar i överordnade klasser kan det påverka alla nedärvande klasser, vilket kan vara komplicerat att hantera och underhålla.

2. **Brist på flexibilitet**: Arv kan begränsa flexibiliteten i en kodbas. Om hierarkin av klasser inte är korrekt utformad kan det bli svårt att lägga till eller ändra funktionalitet på ett smidigt sätt.

3. **Ökad komplexitet**: När hierarkin av klasser blir djup och komplex kan det bli svårt att förstå och hantera koden. Det är viktigt att noggrant planera och organisera klasshierarkin för att undvika överflödig komplexitet.

## Användningsområden för arv

Arv kan tillämpas i olika scenarier och användningsområden inom programmering:

1. **GUI-ramverk**: I grafiska användargränssnittsramverk används arv för att skapa hierarkier av användargränssnittskomponenter. Till exempel kan en överordnad klass "Komponent" innehålla grundläggande egenskaper och beteenden, medan nedärvande klasser som "Knapp" och "Textfält" specialiserar funktionaliteten.

2. **Spelprogrammering**: I spelutveckling kan arv användas för att skapa en hierarki av spelobjekt. Till exempel kan en överordnad klass "Spelobjekt" innehålla gemensamma egenskaper och beteenden, medan nedärvande klasser som "Fiende" och "Spelare" specialiserar funktionaliteten för specifika spelkaraktärer.

3. **Databashanterare**: I en databashanterare kan arv användas för att skapa en hierarki av databasobjekt. Till exempel kan en överordnad klass "DatabaseObject" innehålla generella funktioner för att hantera databasoperationer, medan nedärvande klasser som "Tabell" (Table) och "Fråga" (Query) specialiserar funktionaliteten för specifika databasentiteter.

Detta är bara några exempel på användningsområden där arv kan tillämpas inom programmering. Principen om arv kan vara användbar i olika typer av program och system, oavsett om det är grafiska användargränssnitt, spel eller databashantering.

## Exempelkod - Arv i en spelvärlden

För att bättre förstå arv kan vi titta på ett kodexempel som illustrerar användningen av arv genom spelkaraktärer.

Anta att vi bygger ett spel där vi har olika typer av karaktärer, inklusive fiender och hjältar. Vi kan använda arv för att skapa en hierarki av karaktärsklasser.

```java
// Överordnad klass: det som alla karaktärer har gemensamt
public class Character {
    private final String name;
    private int health;

    public Character(String name, int health) {
        this.name = name;
        this.health = health;
    }

    public String getName() { return name; }
    public int getHealth() { return health; }

    public void takeDamage(int damage) { health -= damage; }
}

// Hjälten ärver allt från Character och lägger till en egen nivå och en egen förmåga
public class Hero extends Character {
    private final int heroLevel;

    public Hero(String name, int health, int heroLevel) {
        super(name, health);   // anropar basklassens konstruktor
        this.heroLevel = heroLevel;
    }

    public void useSuperpower() {
        System.out.println(getName() + " (nivå " + heroLevel + ") använder sin superkraft!");
    }
}

// Skurken har en egen förmåga men ingen nivå
public class Villain extends Character {
    public Villain(String name, int health) {
        super(name, health);
    }

    public void makeEvilPlan() {
        System.out.println(getName() + " smider en ondskefull plan.");
    }
}
```

Användning:

```java
Hero hero = new Hero("Superman", 100, 5);
Villain villain = new Villain("Joker", 80);

hero.useSuperpower();
villain.makeEvilPlan();
villain.takeDamage(30);                // ärvd från Character
System.out.println(villain.getName() + " har " + villain.getHealth() + " i hälsa kvar.");
```

### Utskrift

```text
Superman (nivå 5) använder sin superkraft!
Joker smider en ondskefull plan.
Joker har 50 i hälsa kvar.
```

I detta kodexempel har vi en överordnad klass `Character` som innehåller det som är gemensamt för hjältar och skurkar: namn, hälsa och `takeDamage`. Genom att ärva med `extends` får `Hero` och `Villain` allt det gratis och kan lägga till sådant som bara de har, som `useSuperpower()` och `makeEvilPlan()`. (Klassen heter `Character` som i C#-boken, men i Java finns redan `java.lang.Character`. I ett riktigt projekt är ett annat namn, till exempel `GameCharacter`, att föredra.)

La du märke till hur lite kod barnklasserna behövde? Det mesta får de hemifrån.

## Arv i Java steg för steg

Tänk dig att du bygger `Dog` och `Cat` var för sig. `present()` blir **exakt samma** metod i båda, rad för rad. Vill du lägga till en ålder ändrar du på två ställen, och en kanin ger en tredje kopia. Det kallas ett DRY-brott (Don't Repeat Yourself), och det är det arv löser: flytta det gemensamma till en **basklass**.

### Basklassen

```java
public class Animal {
    private final String name;

    public Animal(String name) { this.name = name; }

    public String getName() { return name; }

    public void present() { System.out.println("Jag heter " + name + "."); }

    public void playSound() { }   // vet inte hur — gör ingenting
}
```

`present()` skrivs en gång. `playSound()` finns med för att subklasserna ska kunna skriva sin egen version.

### Subklasserna: `extends`, `super` och `@Override`

```java
public class Dog extends Animal {
    public Dog(String name) { super(name); }

    @Override
    public void playSound() { System.out.println("Voff!"); }
}

public class Cat extends Animal {
    public Cat(String name) { super(name); }

    @Override
    public void playSound() { System.out.println("Mjau!"); }
}
```

- `extends Animal`: en hund *är en* djur.
- `super(name)`: anropar basklassens konstruktor. Utan det vet inte `Animal` vad `name` ska vara.
- `@Override`: skriver över basklassens `playSound`. Till skillnad från C# behöver basklassen inget `virtual`, alla vanliga instansmetoder går att skriva över i Java.

```java
Dog dog = new Dog("Fido");
Cat cat = new Cat("Luna");

dog.present();      // ärvd från Animal
dog.playSound();    // Dogs egen version
cat.present();
cat.playSound();
```

```text
Jag heter Fido.
Voff!
Jag heter Luna.
Mjau!
```

### Lägg till ett nytt djur: minimal kod

Det är här arv lönar sig. En kanin behöver bara det som är unikt för den, och `present()` fungerar direkt:

```java
public class Rabbit extends Animal {
    public Rabbit(String name) { super(name); }

    @Override
    public void playSound() { System.out.println("Nöff!"); }
}
```

Eftersom en `Rabbit` är ett `Animal` kan den ligga i samma lista som de andra, och loopen behöver aldrig ändras (det är [polymorfism](polymorphism/basics.md)):

```java
for (Animal a : List.of(dog, cat, new Rabbit("Pelle"))) {
    a.playSound();
}
```

```text
Voff!
Mjau!
Nöff!
```

### Åtkomst och arv

| Nyckelord | Tillgänglig för |
|-----------|-----------------|
| `private` | Bara basklassen själv. Subklassen når fältet via en getter som `getName()` |
| `protected` | Basklassen, subklasser och klasser i samma paket |
| `public` | Alla |

Mer om det i [Åtkomstmoderator](access-modifiers/index.md).

### Fällor

**Glömd `super(...)`.** Har basklassen bara en konstruktor med parametrar måste varje subklass anropa den. Annars:

```text
error: constructor Animal in class Animal cannot be applied to given types;
  required: String
  found:    no arguments
```

**Felstavad override.** Skriver du `playsound()` i stället för `playSound()` har du inte skrivit över något, du har skapat en ny metod, och basklassens tomma version körs. Med `@Override` säger kompilatorn ifrån direkt:

```text
error: method does not override or implement a method from a supertype
```

Skriv därför alltid `@Override`.

**Bara en basklass.** En klass kan `extends` exakt en klass. Vill du ha flera sorters förmågor använder du [interfaces](polymorphism/interfaces/index.md) eller [komposition](composition-over-inheritance.md).

**Allt ärver från `Object`.** Har klassen ingen `extends` ärver den ändå från `java.lang.Object`. Därför har alla objekt `toString()`, `equals()` och `hashCode()`, se [toString, equals och hashCode](to-string.md). Vill du stänga en klass för arv skriver du `final class`, och för en kontrollerad lista över tillåtna subklasser finns [sealed](sealed.md).

### De tre sakerna att komma ihåg

```java
public class Dog extends Animal {                // arv: en hund är ett djur
    public Dog(String name) { super(name); }     // kedja konstruktorerna

    @Override                                    // skriv över basklassens metod
    public void playSound() { System.out.println("Voff!"); }
}
```

Kom ihåg: `extends` · `super(...)` · `@Override`

## Avslutning

Arv är en viktig princip inom objektorienterad programmering som möjliggör återanvändning av kod och skapar hierarkier av klasser. Genom att använda arv kan vi strukturera och organisera vår kod på ett modulärt sätt, vilket förbättrar underhållbarheten och läsbarheten.

Vi har diskuterat fördelar och begränsningar med arv, samt identifierat olika användningsområden där arv kan tillämpas. Arv är en kraftfull teknik som kan användas för att skapa effektiva och flexibla program.

För att fördjupa dina kunskaper rekommenderar vi att du fortsätter läsa om arv, utforskar mer avancerade koncept som abstrakt arv och gränssnitt, och experimenterar med att använda arv i dina egna programmeringsprojekt. Lycka till med din fortsatta inlärning!
