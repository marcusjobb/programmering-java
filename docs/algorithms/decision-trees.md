---
title: "Decision trees och beslutsalgoritmer"
description: "Ett decision tree är en trädstruktur där varje nod är en fråga, varje gren ett svar och varje löv ett beslut. Det gör förgrenad logik till data i stället för nästlade if-satser."
parent: Algoritmer
nav_order: 60
---

# Decision trees och beslutsalgoritmer

Ett decision tree (beslutsträd) är precis vad namnet säger: en trädstruktur där varje nod är en fråga, varje gren är ett svar, och varje löv är ett beslut. Det är samma idé oavsett om du bygger ett enkelt regelverk för hand eller om trädet lärs in automatiskt från data (maskininlärning) — den senare delen är utanför den här bokens omfång, men grundstrukturen är identisk.

## När du läst detta ska du kunna

- Förklara vad ett decision tree är och varför det är läsbarare än nästlade `if`-satser
- Modellera ett beslutsträd som en klass-struktur i Java
- Traversera trädet för att fatta ett beslut

## Problemet ett decision tree löser

Nästlade `if`-satser med många villkor blir snabbt oläsbara — och svåra att ändra utan att av misstag bryta en annan gren:

```java
// Djungeln av if-satser
if (application.age() < 18) {
    if (application.hasGuardianApproval()) {
        return "Godkänd med målsmans tillstånd";
    } else {
        return "Nekad";
    }
} else {
    if (application.creditScore() > 650) {
        return "Godkänd";
    } else if (application.hasProofOfIncome()) {
        return "Godkänd med villkor";
    } else {
        return "Nekad";
    }
}
```

Ett decision tree gör samma logik till **data** istället för hårdkodad kontrollflöde — trädet kan inspekteras, loggas, och till och med byggas dynamiskt.

## Modellera trädet

```java
record Application(int age, boolean hasGuardianApproval, int creditScore, boolean hasProofOfIncome) {}

class DecisionNode {
    private final String question;
    private final Predicate<Application> condition;
    private final String decision;   // bara satt på löv-noder
    DecisionNode ifYes;
    DecisionNode ifNo;

    // Vanlig nod: en fråga med ett villkor
    DecisionNode(String question, Predicate<Application> condition) {
        this.question = question;
        this.condition = condition;
        this.decision = null;
    }

    // Löv: ett färdigt beslut
    DecisionNode(String decision) {
        this.question = "Löv";
        this.condition = null;
        this.decision = decision;
    }

    boolean isLeaf() { return decision != null; }
    String decision() { return decision; }
    boolean test(Application a) { return condition.test(a); }
}
```

`Predicate<Application>` är ett [funktionellt gränssnitt](../oop/delegates/index.md): ett villkor som du skickar in som en lambda.

För att slippa sätta `ifYes` och `ifNo` rad för rad lägger vi till en liten hjälpmetod som bygger en nod med båda grenarna:

```java
static DecisionNode node(String question, Predicate<Application> cond,
                         DecisionNode yes, DecisionNode no) {
    DecisionNode n = new DecisionNode(question, cond);
    n.ifYes = yes;
    n.ifNo = no;
    return n;
}
```

```java
DecisionNode root = node("Är sökande under 18?", a -> a.age() < 18,
    node("Har målsmans godkännande?", Application::hasGuardianApproval,
        new DecisionNode("Godkänd med målsmans tillstånd"),
        new DecisionNode("Nekad")),
    node("Kreditscore över 650?", a -> a.creditScore() > 650,
        new DecisionNode("Godkänd"),
        node("Har inkomstbevis?", Application::hasProofOfIncome,
            new DecisionNode("Godkänd med villkor"),
            new DecisionNode("Nekad"))));
```

## Traversera trädet — fatta beslutet

```java
static String evaluate(DecisionNode node, Application application) {
    if (node.isLeaf()) {
        return node.decision();
    }

    boolean answer = node.test(application);
    DecisionNode next = answer ? node.ifYes : node.ifNo;
    return evaluate(next, application);
}
```

```java
Application application = new Application(25, false, 700, false);
String result = evaluate(root, application);

System.out.println(result);   // Godkänd
```

Samma logik som `if`-djungeln ovan — men nu som en struktur du kan gå igenom, logga varje steg i, eller till och med rita upp som ett diagram automatiskt. Vi körde båda varianterna på alla 16 kombinationer av ålder (16 eller 25), målsmansgodkännande, kreditscore (600 eller 700) och inkomstbevis: de gav samma svar varje gång.

## Varför strukturera det så här?

| Fördel | Varför det spelar roll |
|---|---|
| Läsbarhet | Varje nod är en enda fråga — trädet går att läsa som ett flödesschema |
| Spårbarhet | Du kan logga exakt vilken väg genom trädet ett beslut tog |
| Utbyggbarhet | Lägg till en ny gren utan att röra resten av strukturen |
| Testbarhet | Varje nod kan testas isolerat |

## Släktskap med State-mönstret

Ett decision tree liknar State-mönstret — båda representerar förgrenad logik som data/objekt istället för `switch`-satser. Skillnaden: State representerar *var ett objekt befinner sig* över tid, decision tree representerar *ett engångsbeslut* baserat på indata.

Har du lekt "20 frågor"? Då har du redan traverserat ett beslutsträd.

## TL;DR

Ett decision tree gör förgrenad beslutslogik till en trädstruktur av frågor och löv istället för nästlade `if`-satser — mer läsbart, spårbart och utbyggbart. Samma grundidé som ligger bakom maskininlärningens beslutsträd, bara handskriven istället för inlärd från data.
