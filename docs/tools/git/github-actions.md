---
title: GitHub Actions — CI/CD
description: "GitHub Actions: automatisera bygge, test och leverans direkt i ditt repo."
author: Marcus Ackre Medina
parent: Git
nav_order: 30
has_children: true
---
# GitHub Actions

Github Actions är ett automatiseringsverktyg som tillåter utvecklare att automatisera, anpassa och utföra arbetsflöden direkt i sina GitHub-repositorier. Det används för att hantera allt från att bygga, testa och leverera kod till att hantera projektets arbetsflöden. Men hur fungerar GitHub Actions egentligen? Och varför har det blivit så populärt bland programmerare som arbetar med Java?

Har du någonsin glömt att köra testerna innan du pushade? Välkommen i klubben. Tänk om någon annan alltid gjorde det åt dig.

## Introduktion

GitHub Actions är ett kraftfullt verktyg som ger oss möjligheten att skapa automatiserade arbetsflöden inom våra GitHub-projekt. Men vad innebär det? Hur kan vi använda GitHub Actions för att effektivisera vårt arbete med Java? Dessa frågor kommer att besvaras under avsnittets gång.

## TL;DR

GitHub Actions ger utvecklare möjlighet att automatisera olika delar av sin utvecklingsprocess direkt i GitHub. Det erbjuder flexibilitet och kraft att skräddarsy arbetsflöden, som exempelvis bygga, testa och distribuera Java-applikationer.

## När du läst detta ska du kunna

- Förstå och förklara vad GitHub Actions är och dess relevans inom programmering.
- Diskutera fördelar och begränsningar med GitHub Actions.
- Identifiera olika användningsområden där GitHub Actions kan tillämpas.
- Förstå och tolka ett kodexempel som använder GitHub Actions.
- Sammanfatta viktiga insikter och rekommendationer för vidare läsning.

## Vad är GitHub Actions?

GitHub Actions är en automatiseringsfunktion som finns inbyggd i GitHub. Det gör att du kan skapa anpassade arbetsflöden för att bygga, testa, och distribuera din Java-kod. Det sparar tid, ökar produktiviteten och gör att du kan fokusera på att skriva bra kod.

## Fördelar

- **Automatisering**: Du kan automatisera nästan alla delar av din utvecklingscykel.
- **Flexibilitet**: Skapa anpassade arbetsflöden som passar just ditt projekt.
- **Integration**: Fungerar sömlöst med GitHub och många andra verktyg och tjänster.
- **Tidsbesparing**: Minimera repetitiva uppgifter och fokusera på kreativ kodning.

## Begränsningar

- Kan vara överväldigande för nybörjare.
- Kostnad kan vara en faktor beroende på arbetsflödens komplexitet och resursförbrukning.

## Användningsområden

- Automatisk byggning och testning av Java-projekt.
- Continuous Integration (CI) och Continuous Deployment (CD).
- Automatisering av arbetsuppgifter som issue-tracking och meddelanden.

## Exempelkod - GitHub Actions i en berättelse

Tänk dig ett Java-projekt där du vill automatisera testningen och distributionen av koden. Med GitHub Actions kan du skapa ett arbetsflöde som gör just detta:

```yaml
name: Java CI
on:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        distribution: temurin
        java-version: '21'
    - name: Build with Maven
      run: mvn clean verify
```

Läs workflown som en receptlista, uppifrån och ner:

- **`on:`** säger när den ska köras. Exemplet ovan körs bara vid push till `main`. Lägg till `pull_request:` (med `branches: [ main ]`) så körs den också på varje pull request, innan koden hamnar i `main`.
- **`runs-on:`** väljer maskin: en färsk virtuell Ubuntu-maskin, varje gång.
- **`steps:`** är de faktiska kommandona, i ordning. `mvn clean verify` är samma kommando du redan kör lokalt, bara att GitHub kör det åt dig. `cache: maven` sparar de nedladdade beroendena till nästa körning så att bygget går fortare.

## Vad du faktiskt ser hända

Pusha en commit eller öppna en pull request, och GitHub kör hela workflown i bakgrunden. Resultatet syns direkt i GitHub: en grön bock när alla steg lyckades, ett rött kryss när något misslyckades (ofta ett test). Klickar du på resultatet ser du exakt vilket steg som gick fel och hela loggen, samma information du hade fått lokalt men körd på GitHubs servrar.

## Varför en PR-gate spelar roll

Kombinerar du workflown med en branch protection-regel ("kräv gröna checks innan merge till `main`") blir det omöjligt att av misstag merga in kod som inte kompilerar eller vars tester failar. Det är skillnaden mellan "vi hoppas att alla kört testerna innan de pushade" och "det går inte att komma runt testerna": en regel i stället för en förhoppning.

## Utöka workflown

Samma mönster går att bygga vidare på. Det här steget sparar den färdiga jar-filen, men bara på `main`:

```yaml
      - name: Spara jar-filen
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: app
          path: target/*.jar
```

`if: github.ref == 'refs/heads/main'` gör att steget bara körs efter merge, inte på varje förslag på en ändring. Workflow-filerna är kontrollerade som YAML, men inte körda på GitHub här.

Vilka tester som ska köras i pipelinen, och hur du mäter täckning där med JaCoCo, står i [Tester i CI](../../testing/tests-in-ci.md).

## Termer

| Term           | Förklaring                                           |
| -------------- | ---------------------------------------------------- |
| Workflow       | En samling regler som definierar automationsprocessen |
| Action         | En individuell uppgift i ett arbetsflöde             |
| Runner         | En maskin där ett arbetsflöde körs                   |

## Slutsats

GitHub Actions är ett kraftfullt verktyg som erbjuder mångsidighet och effektivitet för Java-utvecklare. Genom att använda detta verktyg kan du spara tid, öka kvaliteten på din kod och fokusera på det som verkligen betyder något: att skapa fantastiska program. Fortsätt utforska och ha roligt med att automatisera med GitHub Actions!

Blir det ett rött kryss första gången? Helt normalt. YAML är petigt med indrag, börja leta där.

## Obligatorisk dad joke:

Varför använde Java-utvecklaren alltid GitHub Actions? För att han ville ha allt i rätt ordning, hela tiden!
