---
title: GitHub Copilot
description: "GitHub Copilot är den mest använda AI-kodningsassistenten bland professionella utvecklare. Den sitter direkt i din IDE."
parent: AI-modeller
nav_order: 50
---
# GitHub Copilot

GitHub Copilot är den mest använda AI-kodningsassistenten bland professionella utvecklare. Den sitter direkt i din IDE och kompletterar kod medan du skriver, utan att du behöver byta fönster.

## Vad är det?

Copilot ser din fil, dina kommentarer och ditt sammanhang. Baserat på det föreslår den nästa rad, nästa metod, eller hela klasser. Du accepterar med `Tab`, avvisar med `Esc`.

```java
// Skapa en metod som beräknar fakulteten av n rekursivt
↓ Copilot föreslår:
public static long factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
```

## Komma igång

1. Installera tillägget i din IDE:
   - **IntelliJ IDEA**: Settings → Plugins → sök "GitHub Copilot"
   - **VS Code**: Extensions → sök "GitHub Copilot"

2. Logga in med GitHub-konto

3. Börja koda: förslagen dyker upp automatiskt (grå text)

**Prissättning:** Gratis för studerande via GitHub Student Developer Pack. Betalt för övriga (~10 USD/mån).

## Vad Copilot kan

### Kodkomplettering i realtid

Skriver du en metodsignatur föreslår Copilot hela kroppen:

```java
public List<String> filterLongNames(List<String> names, int minLength)
// → Copilot fyller i: return names.stream().filter(n -> n.length() >= minLength).toList();
```

### Generera från kommentarer

```java
// Validera ett personnummer i format YYYYMMDD-XXXX
// Returnera true om giltigt, annars false
public boolean validateNationalIdentityNumber(String pnr)
// → Copilot skriver hela metoden
```

### Copilot Chat: fråga om din kod

I VS Code och IntelliJ finns en chattvy:

```
Du:      Vad gör den här metoden?
         [markerad kod]

Copilot: Metoden tar en lista med heltal och returnerar...
```

Du kan också:
- "Förklara det här felet"
- "Skriv tester för den här klassen"
- "Refaktorera med streams i stället"
- "Översätt kommentarerna till svenska"

### Inline chat

Markera kod → `Ctrl+I` → skriv instruktion direkt i filen:

```
/fix det finns ett null-problem här
/doc lägg till Javadoc
/tests skapa enhetstester
```

## Copilot i IntelliJ

IntelliJ har extra integration:
- **Commit message**: genererar git-meddelande automatiskt
- **Rename suggestions**: föreslår bättre variabelnamn

## Rätt mindset: du är ansvarig

Copilot genererar kod som *ser* korrekt ut. Det innebär inte att den *är* korrekt.

```java
// Copilot kanske genererar:
public void deleteUser(int id) {
    userRepository.delete(userRepository.findById(id).get());
}
// Problem: get() på en tom Optional kastar NoSuchElementException om id inte finns
```

Granska alltid:
- Fungerar det vid edge cases? (null, tom lista, noll, negativa tal)
- Är det säkert? (SQL-injection, öppen filhantering)
- Förstår du varje rad?

**Regeln:** Om du inte kan förklara koden är den inte din.

## Copilot vs. Claude Code

| | GitHub Copilot | Claude Code |
|--|----------------|-------------|
| Var | I IDE:n | I terminalen |
| Styrka | Realtids-komplettering | Hela projektet, filer, git |
| Pris | ~10 USD/mån (gratis för studerande) | Per API-token |
| Ser hela projektet | Delvis | Ja |
| Kör kommandon | Nej | Ja |

De kompletterar varandra: Copilot för snabb komplettering, [Claude Code](claude-code.md) för större uppgifter.

## TL;DR

Copilot sitter i din IDE och kodar med dig i realtid. Tab accepterar, Esc avvisar. Bäst på komplettering och att generera från kommentarer. Granska alltid vad den genererar, för du är ansvarig för koden.
