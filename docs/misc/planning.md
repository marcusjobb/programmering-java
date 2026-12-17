---
title: "Planera innan du kodar"
description: "User-first, user stories och API-design: tänk innan du kodar, med Java-exempel."
parent: "Övrigt"
nav_order: 20
---

# Planera innan du kodar

Det pratas mycket om hur man kodar: vilka verktyg, vilka mönster, vilka ramverk. Det pratas för lite om vad man tänker på **innan** det första tecknet skrivs i editorn.

## När du läst detta ska du kunna

- Förklara vad "user-first design" innebär
- Skriva user stories på formeln Som / Vill / För att
- Identifiera tekniska "måsten" innan du kodar
- Designa API:er ur anroparens perspektiv

## Steg 1: börja med användaren

Innan du öppnar IntelliJ: vem ska använda det du bygger?

Fråga dig:

1. Vad behöver användaren faktiskt göra?
2. Hur vill de att det ska kännas? (Snabbt? Enkelt?)
3. Vad vill de se på skärmen?

Det kallas ibland "user-first design" och är grunden för all bra mjukvara, oavsett om det är en mobilapp, ett API eller ett internt verktyg.

## User stories: Som / Vill / För att

En user story formulerar ett behov ur användarens perspektiv:

```
Som [vem]
Vill jag [vad]
För att [varför / vilket värde]
```

**Exempel:**

```
Som inloggad kund
Vill jag se mina tidigare beställningar
För att kunna följa upp leveransstatus

Som administratör
Vill jag kunna blockera ett konto
För att stoppa obehörig åtkomst

Som ny användare
Vill jag kunna registrera mig med min e-postadress
För att slippa ett separat konto
```

User stories håller fokus på **vad och varför**, inte hur. Tekniken väljer du sen.

## Steg 2: identifiera "måstena"

När du har en bild av användaren och deras behov kommer de tekniska besluten. Checklista:

- Autentisering? Behövs inloggning, eller är det öppet?
- Databas? Vad behöver sparas? Hur länge?
- Server eller lokal? Webbapp, skrivbord, API?
- Integrationer? Ska det prata med andra system?

## API-design: din användare är ofta en annan utvecklare

Bygger du ett API är användaren av koden en programmerare. Samma princip gäller: hur enkelt är det att använda?

```java
// Tekniker-först: vad är det för skillnad på de två boolean-parametrarna?
public Object getUserData(int id, boolean includeInternalMetadata, boolean throwOnMissing)
```

```java
// Användare-först: tydligt vad varje metod gör
public Optional<UserProfile> getUser(int id)
public UserProfile getUserOrThrow(int id)
public UserProfile getUserWithMetadata(int id)
```

Varje metod gör en sak. Namnet förklarar vad som händer, inklusive om den kastar undantag.

## Flödet: klart i huvudet innan fingrarna rör tangenterna

```java
// Innan du skriver implementationen, skriv anropet.
// Hur vill du att det ska se ut att använda din klass?

var order = new Order(42, cart.items());
orderService.place(order);

// När du gillar anropet designar du klassen och metoden.
```

Det kallas "API-first thinking" och ger renare, mer användbar kod.

## Tre frågor att ställa innan du kodar

1. **Vem är användaren?** (person, system, annan klass?)
2. **Vad försöker de uppnå?** (inte hur, utan vad)
3. **Hur enkelt ska det vara att nå dit?** (antal klick, rader kod, läsbarhet)

Är svaren klara: öppna editorn. Det tar emot att inte börja koda direkt, eller hur? Tio minuter med papper brukar spara en eftermiddag.

## TL;DR

```
Som [vem] Vill jag [vad] För att [varför]
```

- Börja alltid med användaren, inte tekniken
- Skriv user stories för att hålla fokus på behovet
- Designa API:er ur anroparens perspektiv och testa anropet innan du skriver implementationen
- Fem minuters planering sparar timmar av omskrivning
