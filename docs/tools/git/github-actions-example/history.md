---
title: Commit historik
description: "En action som skriver en markdown-fil med alla commits i repot och vem som gjort dem. Skriven som ett Java-program."
author: Marcus Ackre Medina
parent: GitHub Actions, exempel
nav_order: 20
---
# Commit historik

Den här actionen skriver en markdown-fil med en lista över alla commits som gjorts i repot, och av vem. Som på [förra sidan](commits.md) gör ett litet Java-program jobbet, och workflowet kör det.

## Programmet

```java
import java.io.IOException;

public class History {

    public static void main(String[] args) throws IOException, InterruptedException {
        Process process = new ProcessBuilder("git", "log",
                "--pretty=format:%cd%x1f%an%x1f%ae%x1f%s%x1f%h", "--date=short").start();
        String output = new String(process.getInputStream().readAllBytes());
        process.waitFor();

        System.out.println("# Commit historik");
        System.out.println();
        System.out.println("| Date | Author | Email | Message | Commit Hash |");
        System.out.println("|------|--------|-------|---------|-------------|");
        for (String line : output.split("\n")) {
            if (line.isBlank()) {
                continue;
            }
            String[] p = line.split("\u001f");
            // en push från Actions själv ska inte synas i historiken
            if (p[2].equals("action@github.com")) {
                continue;
            }
            System.out.println("| " + p[0] + " | " + p[1] + " | " + p[2] + " | "
                    + p[3].replace("|", "\\|") + " | " + p[4] + " |");
        }
    }
}
```

Commit-meddelanden kan innehålla `|`, som annars förstör tabellen. Därför byter programmet ut det mot `\|`, och därför delar vi på `\u001f` (`%x1f` i git) i stället för på `|`. Det här hittade jag när jag testade med ett meddelande som innehöll just ett lodrätt streck.

Körd lokalt (Java 21) mot ett testrepo (actionens egna commits filtreras bort):

```plaintext
| Date | Author | Email | Message | Commit Hash |
|------|--------|-------|---------|-------------|
| 2026-12-17 | Batman | batman@cave.org | Removed Robin's dance | 7b4452f |
| 2026-12-17 | Robin | robin@batcave.org | Robin \| idea | 99e7f42 |
| 2026-12-17 | Batman | batman@cave.org | Added Joker's laugh | 66520f1 |
```

## Workflowet

```yaml
name: Generate Commit History

on:
  push:
    branches:
      - main

jobs:
  generate-history:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    if: github.event.pusher.email != 'action@github.com'

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Set up Git user
        run: |
          git config user.name "GitHub Action"
          git config user.email "action@github.com"

      - name: Generate commit history
        run: java tools/History.java > HISTORY.md

      - name: Commit and push
        run: |
          git add HISTORY.md
          git commit -m "Update HISTORY.md file" || echo "No changes to commit"
          git push

      - name: Yay!
        run: echo Marcus Was Here!
```

Workflowet i sig är inte körd på GitHub.

## Förklaring av workflowet

- **`on: push` till `main`:** körs när någon pushar till main. Man kan också köra vid `pull_request`.
- **`permissions: contents: write`:** actionen får skriva till repot. Utan det kan den inte pusha filen.
- **`if: github.event.pusher.email != 'action@github.com'`:** vi vill inte att actionens egen commit startar actionen igen. (Pushar som görs med det inbyggda `GITHUB_TOKEN` startar normalt inga nya workflows, så det här är ett extra skyddsnät.)
- **`fetch-depth: 0`:** hämtar hela historiken. Utan det får du bara den senaste commiten och statistiken blir fel.
- **`setup-java`:** installerar Java 21 på maskinen.
- **`java tools/History.java > HISTORY.md`:** programmet skriver markdown till standard ut, och `>` sparar det i filen. Därför får programmet inte skriva något annat till standard ut.
- **`git commit ... || echo`:** finns inget nytt att committa ger `git commit` ett fel, och `||` gör att steget ändå går igenom.
- **`git push`:** skickar tillbaka filen till repot.

Och här ser du varför det lönar sig att skriva vettiga commit-meddelanden. Allt syns. Allt!

## Exempel på resultat

| Date | Author | Email | Message | Commit Hash |
| ---------- | ------ | ----------------- | ----------------------------------------------------------------------- | ----------- |
| 2021-10-08 | Batman | batman@cave.org | Fixed Riddler's riddle in README | 7d7e8f9 |
| 2021-10-08 | Robin | robin@batcave.org | Added a riddle to the README by the Riddler, seems legit? | 6e6f7g8 |
| 2021-10-07 | Robin | robin@batcave.org | Added support for Bat-Signal via SMS. Cool, right? | 4c4d5e6 |
| 2021-10-06 | Batman | batman@cave.org | Removed API key from code :-/ | 2a2b3c4 |
| 2021-10-04 | Robin | robin@batcave.org | Added Joker's laugh as an error sound. Haha, fun, right? | 8f8g9h0 |
| 2021-10-04 | Batman | batman@cave.org | Renamed variables: batSomething instead of robinsIdea | 7e7f8g9 |
| 2021-10-03 | Robin | robin@batcave.org | Renamed all variables to robinsIdea to make it clear whose idea it was! | 6d6e7f8 |
| 2021-10-02 | Batman | batman@cave.org | Removed Robin's "Super Cool Dance Function." This is serious business. | 5c5d6e7 |
| 2021-09-29 | Robin | robin@batcave.org | Added Batmobile Flight Mode. Fly, Batmobile, Fly!! | 0a0b1c2 |

## Slutsats

En historik är bara så bra som meddelandena i den. "Removed API key from code :-/" är ärligt, men en nyckel som legat i historiken är redan läckt: byt den.

## Obligatorisk dad joke

Varför blev commit-meddelandet "fix" aldrig befordrat? För att ingen visste vad det hade gjort!
