---
title: Statiska klasser och metoder
description: "static betyder att något tillhör själva klassen och inte ett enskilt objekt. Du behöver inget objekt för att använda det."
grand_parent: Objektorienterad programmering (OOP)
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 130
---
# Static

I Java är `static` en modifierare (men ingen åtkomstmodifierare, den styr inte vem som får se medlemmen) som gör att en variabel eller metod tillhör själva klassen i stället för ett enskilt objekt. Det betyder inte att värdet är oföränderligt: det är `final` som gör något oföränderligt. Genom att använda `static` kan vi dela data mellan olika klasser utan att behöva skapa flera instanser av en klass. Detta sparar minnesutrymme och gör våra program mer effektiva.

Välkommen till denna övning om Java's `static` - en kraftfull modifierare som ger oss möjligheten att göra klassmedlemmar tillhörande själva klassen istället för instanser av klassen. I den här övningen kommer vi att utforska vad `static` innebär och hur det kan användas för att dela data mellan olika klasser utan att behöva skapa flera instanser av en klass. Låt oss dyka in och upptäcka kraften bakom detta mäktiga verktyg i Java-programmering!

## TL;DR

I denna övning har vi utforskat `static` i Java, en modifierare som låter oss skapa gemensamma klassmedlemmar som delas av alla instanser av klassen. Genom att använda `static` kan vi dela data mellan olika klasser utan att behöva skapa flera instanser av samma klass. Det ger oss större flexibilitet och möjligheter att strukturera våra program på ett effektivt sätt!

## När du läst detta ska du kunna

- Förstå och förklara vad `static` är och hur det fungerar i Java-programmering.
- Använda `static` för att skapa gemensamma klassmedlemmar som delas av alla instanser av en klass.
- Identifiera situationer där `static` kan vara till nytta för att effektivisera ditt Java-programmeringsprojekt.

## Vad är `static`?

I Java är `static` en modifierare som används för att definiera gemensamma egenskaper och metoder som delas av alla instanser av en klass. När vi deklarerar en medlem som `static`, tillhör den själva klassen och inte något specifikt objekt som skapas från klassen. Detta innebär att vi kan nå de statiska medlemmarna direkt genom klassnamnet, utan att behöva skapa en instans av klassen först.

## Fördelar

Användningen av `static` i Java ger oss flera fördelar:

1. **Dela data mellan klasser:** Genom att använda `static` kan vi dela data mellan olika klasser utan att behöva skapa flera instanser av en klass. Detta sparar minnesutrymme och gör våra program mer effektiva.

2. **Skapa gemensamma metoder:** Med `static` kan vi skapa gemensamma metoder som kan användas över hela programmet utan att behöva duplicera kod. Detta förbättrar underhållbarheten och strukturen av vår kodbas.

3. **Lättåtkomliga verktyg:** Genom att använda `static` kan vi skapa hjälputilitys och verktyg som kan nås överallt i vårt program, vilket gör det enklare att använda dem när de behövs.

## Begränsningar

Även om `static` är ett kraftfullt verktyg i Java, bör det användas med omsorg. Här är några saker att tänka på:

1. **Risk för globalt tillstånd:** Eftersom statiska medlemmar delas av alla instanser av en klass, finns risken för globalt tillstånd, vilket kan leda till svårigheter att spåra och felsöka problem i större projekt.

2. **Trådsäkerhet:** Om flera trådar ändrar en statisk variabel samtidigt kan det uppstå trådighetsproblem. Detta kan undvikas genom att använda synkroniseringsmekanismer när det behövs.

## Exempel

Låt oss utforska ett exempel på hur vi kan använda `static` i Java:

```java
public class UserSettings {
    public static String userName;
    public static boolean darkMode = true;
}
```

I detta exempel har vi en klass som heter `UserSettings`, och vi har definierat två statiska fält: `userName` och `darkMode`. Eftersom de är `public` kan alla klasser nå dem via klassnamnet.

För att använda `UserSettings`-klassen kan vi tilldela värden till de statiska egenskaperna innan vi använder dem:

```java
UserSettings.userName = "JohnDoe";
UserSettings.darkMode = true;
```

Och sedan kan vi använda dessa värden i andra delar av koden:

```java
System.out.println("Användarnamn: " + UserSettings.userName);
System.out.println("Mörkt läge: " + UserSettings.darkMode);
```

Genom att använda `static` i detta exempel kan vi dela användarinställningar mellan olika delar av programmet utan att behöva skapa flera instanser av `UserSettings`-klassen.

Statiska fält som ändras (som `userName` ovan) är globalt tillstånd. Det är bekvämt i ett litet exempel och en källa till svåra buggar i ett stort program. Lägg aldrig lösenord eller annan känslig data i statiska fält.

## Statiska metoder och hjälpklasser

Statiska metoder anropas via klassnamnet. De passar för tillståndslösa hjälpfunktioner, där resultatet bara beror på argumenten. En hjälpklass brukar vara `final` med en privat konstruktor, så ingen råkar skapa ett objekt av den:

```java
final class Matte {
    private Matte() { }   // ingen ska skapa ett Matte-objekt

    public static double square(double number) { return number * number; }
    public static double absoluteValue(double number) { return number < 0 ? -number : number; }
}

System.out.println(Matte.square(5));            // 25.0
System.out.println(Matte.absoluteValue(-7.3));  // 7.3
```

Java har ingen `static class` som i C#. En hel klass blir inte statisk av ett nyckelord. Konstruktionen ovan ger samma resultat. I standardbiblioteket ser du mönstret i `Math`, `Arrays`, `Collections` och `Files`.

## Statiskt fält mot instansfält

Ett instansfält finns en gång per objekt, ett statiskt fält finns en gång per klass:

```java
class Counter {
    private int count = 0;                  // ett tal per objekt
    private static int created = 0;         // ett tal för hela klassen
    public static final int MAX = 100;      // konstant: static + final

    public Counter() { created++; }

    public void increase() { count++; }
    public int value() { return count; }
    public static int created() { return created; }
}

Counter r = new Counter();
Counter s = new Counter();
r.increase();
r.increase();
System.out.println(r.value());          // 2
System.out.println(s.value());          // 0
System.out.println(Counter.created());  // 2
```

Två objekt, två `count`, men bara ett `created`. En statisk metod kan inte läsa `count`, eftersom den inte vet vilket objekts `count` den skulle läsa.

## När är statisk ett bra val?

Passar: tillståndslösa hjälpmetoder, konstanter (`static final`) och fabriksmetoder som skapar objekt. Undvik: metoder som beror på tillstånd som hör hemma i ett objekt, och statiska fält som ändras. Statiska metoder är också svåra att byta ut i tester.

## Slutsats

Grattis! Du har nu utforskat den spännande världen av `static` i Java-programmering. Vi har lärt oss hur vi kan använda `static` för att skapa gemensamma klassmedlemmar och dela data mellan olika delar av vårt program. Genom att använda `static` på rätt sätt kan vi strukturera våra projekt mer effektivt och skapa lättåtkomliga verktyg som underlättar vår kodning.

Fortsätt utforska Java och dess fantastiska funktioner! Med ditt engagemang och övning kan du bli en mästare på att skapa imponerande program och applikationer. Glöm aldrig att programmering är roligt och att lära sig mer är en spännande resa mot att bli en skicklig utvecklare!

Lurigt? Tänk klassrum: varje elev har sitt eget namn, men det finns bara en klocka på väggen. Klockan är `static`.

## Obligatorisk Dad-joke

Varför var den statiska metoden så dålig på att socialisera?

För att den aldrig kunde få någon att "dynamiskt" intressera sig för den! 😄
