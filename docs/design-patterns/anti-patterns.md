---
title: Antipatterns
description: "Ett antipattern är motsatsen till ett designmönster: en vanlig lösning som kanske till och med fungerar, men som skapar fler problem än den löser."
parent: Designmönster
nav_order: 50
---

# Antipatterns

Ett antipattern är motsatsen till ett designmönster: en lösning som är vanlig, kanske till och med "fungerar", men som i praktiken skapar fler problem än den löser. Se [Anti-pattern i ordlistan](../glossary/programming.md).

## Katten och fönstret — en illustration

Det finns en klassisk anekdot om ett kontor där fönstren ständigt stod öppna och drog in kyla på vintern. Lösningen som växte fram: en katt satte sig vid fönstret när det var kallt, och människor som gick förbi öppnade och stängde fönstret åt katten efter behov. Det "fungerade", kylan minskade. Men det var en hemsk lösning: katten visste om problemet, löste det indirekt, och alla på kontoret anpassade sig runt den utan att någonsin fråga *varför* fönstret behövde stängas manuellt varje gång. Ingen byggde faktiskt en fungerande stängningsmekanism.

Det är precis vad ett antipattern är: en lösning som "råkar funka" genom att alla anpassar sig runt ett underliggande problem, i stället för att lösa det. Designmönster är motsatsen: strukturerade, namngivna, begripliga lösningar, inte "det bara funkar om vi gör så här".

## God Object (God Class)

En enda klass som vet och gör alldeles för mycket.

```java
public class App {
    public void connectDb() { /* ... */ }
    public void saveUser(User user) { /* ... */ }
    public void sendEmail(String to, String subject, String body) { /* ... */ }
    public void generateReport() { /* ... */ }
    public void calculateTax(double amount) { /* ... */ }
    public void renderHomepage() { /* ... */ }
}
```

En ändring i e-postleverantören rör samma klass som en ändring i skatteberäkningen. Sammanslagningskonflikter i git blir vanliga eftersom alla ändrar samma fil. Klassen går inte att testa isolerat: vill du testa `calculateTax` drar du med dig hela klassens övriga beroenden. Den växer och växer, och ingen vågar röra den.

**Fix:** Bryt isär enligt Single Responsibility-principen (se [SRP — vem ringer?](solid/srp.md), [Interfaces](../oop/polymorphism/interfaces/index.md), [Repository](repository-dependency-inversion.md)): en klass, ett ansvar.

## Spaghetti Code

Ingen tydlig struktur: allt anropar allt, inga lager.

- UI-kod anropar databasfunktioner direkt, utan lager emellan.
- Affärslogik ligger inbäddad i event-hanterare i stället för i egna klasser.
- Globala variabler delas mellan helt orelaterade delar av applikationen.

Symptomet märks vid felsökning: en bugg i ett UI-element kräver att du förstår databaslogik, e-postutskick och rapportgenerering samtidigt, eftersom allt är hoptrasslat i samma kodväg.

**Fix:** Inför lager (UI → affärslogik → datalager) med tydliga gränser. Se [Facade](gof/structural/facade.md) och [Repository](repository-dependency-inversion.md) för konkreta sätt att dra de gränserna.

## Copy-Paste Inheritance (Copy-Paste-programmering)

Att kopiera en klass och ändra kopian, i stället för att faktiskt återanvända kod via arv eller komposition.

```java
// Kopierad och lätt ändrad, i stället för återanvändning
public class EmailValidator { public boolean validate(String s) { return s.contains("@"); } }
public class UsernameValidator { public boolean validate(String s) { return s.length() > 3; } }
// ... och nu finns samma struktur duplicerad fem gånger, med fem separata buggar att fixa
```

Hittar du en bugg i en av kopiorna måste du komma ihåg att fixa den i *alla* kopior, och det är precis det som glöms bort.

**Fix:** Extrahera ett gemensamt interface eller en basklass, och använd [komposition eller arv](../oop/composition-over-inheritance.md) på riktigt i stället för att duplicera.

## Golden Hammer

Att använda samma verktyg eller mönster på allt, oavsett om det passar. Det är samma fälla som [generics](../data-structures/generics.md#vanliga-antipatterns) kan ge, men den gäller inte bara där. Att tvinga in Singleton (se [Singleton-fällan](singleton-trap.md)), Factory eller Observer överallt "för att det är ett mönster" är samma antipattern, bara med ett annat verktyg i handen.

## Magic Numbers och Magic Strings

Hårdkodade värden utan förklaring, utspridda i koden:

```java
if (user.role() == 3) { /* ... */ }               // Vad är 3?
if (status.equals("PROC_CMPLT")) { /* ... */ }    // Vad betyder detta?
```

Sex månader senare vet ingen, inte ens den som skrev det, vad `3` eller `"PROC_CMPLT"` faktiskt representerar.

**Fix:** Namnge värdet med en konstant eller ett [enum](../variables/enum.md):

```java
if (user.role() == UserRole.ADMIN) { /* ... */ }
```

## Lava Flow

Död kod som ingen vågar ta bort, eftersom ingen längre vet om den faktiskt används eller varför den finns. Namnet kommer av att den "stelnat" som lava: svår att röra utan att riskera att något går sönder.

**Fix:** Testtäckning gör det säkert att ta bort. Om testerna fortfarande är gröna efter borttagning var koden faktiskt död. Se [Testa din kod](../testing/index.md).

Känner du igen din egen kod någonstans? Välkommen i klubben. Det viktiga är att du ser det nu.

## TL;DR

Ett antipattern är en lösning som "fungerar" ytligt men bygger på att alla anpassar sig runt ett olöst problem, i stället för att lösa det. De vanligaste: God Object (en klass gör allt), Spaghetti Code (inga lager), Copy-Paste Inheritance (duplicering i stället för återanvändning), Golden Hammer (fel verktyg används på allt), Magic Numbers (oförklarade värden) och Lava Flow (död kod ingen vågar röra).
