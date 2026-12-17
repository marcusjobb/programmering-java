---
title: SOLID
description: "SOLID är fem designprinciper för objektorienterad kod. Den här avdelningen visar vilket problem varje princip löser, och när den gör mer skada än nytta."
parent: Designmönster
nav_order: 5
has_children: true
---

# SOLID

SOLID är fem designprinciper som Robert C. Martin samlade i början av 2000-talet. Namnet myntades av Michael Feathers. Du har säkert hört dem rabblas på en intervju. Det här är inte den sortens genomgång. Här är frågan **vilket problem** varje princip löser, och när den gör mer skada än nytta.

| Bokstav | Princip | Kort | Sida |
|---|---|---|---|
| S | Single Responsibility | En modul svarar inför en aktör | [SRP](srp.md) |
| O | Open/Closed | Öppen för utökning, stängd för ändring | [OCP och LSP](ocp-lsp.md) |
| L | Liskov Substitution | En subtyp ska gå att använda där bastypen förväntas | [OCP och LSP](ocp-lsp.md) |
| I | Interface Segregation | Ingen ska tvingas bero på metoder den inte använder | [ISP och DIP](isp-dip.md) |
| D | Dependency Inversion | Bero på abstraktioner, inte på konkreta klasser | [ISP och DIP](isp-dip.md) |

Principerna är verktyg, inte lagar. Varje sida här slutar därför med samma fråga: när är det här för mycket?

Alla exempel följer en regel som hör till clean code: **en typ per fil**. Klasser, interfaces, `record`-typer och `enum` får var sin fil, och filen heter som typen. Under varje kodblock står filnamnet. I Java tvingar kompilatorn dig redan till det för publika typer, så här finns inget undantag att komma ihåg. `package`-raden högst upp i varje fil är utelämnad för att exemplen ska bli kortare.

Tre saker skiljer sig från C#-boken, så att koden ser ut som Java-kod:

- Interfaces heter inte `I...`. Ett interface som beskriver ett register heter `OrderRegister`, och implementationen får ett namn som säger vad den gör, till exempel `InMemoryOrderRegister`.
- Java har ingen `decimal`. För att hålla exemplen korta räknas pengar och vikt i heltal (hela kronor, hela kilon). I en riktig butik använder du `BigDecimal` för pengar.
- Testerna skrivs med JUnit 5. Alla exempel på sidorna är kompilerade och körda med JDK 21.

Vill du se hur principerna hänger ihop med mönstren? [Repository och Dependency Inversion](../repository-dependency-inversion.md) tar dependency inversion ett steg längre, och [Factory och Strategy](../factory-strategy.md) visar mönstren som OCP ofta slutar i.
