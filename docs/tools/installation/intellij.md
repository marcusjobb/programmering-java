---
title: "IntelliJ"
description: "Installera IntelliJ IDEA, JetBrains IDE för Java."
parent: "Installation"
nav_order: 50
---

# IntelliJ installation

[Installera IntelliJ IDEA](https://www.jetbrains.com/idea/)

## Beskrivning

IntelliJ IDEA är JetBrains IDE för Java, och den som de flesta Java-utvecklare använder. Den har kodkomplettering, refaktorering, debugger, Git, Maven och testkörning inbyggt. Vilka versioner som är gratis och vilka som kräver licens ändras över tid, så kolla på JetBrains webbplats vad som gäller när du installerar (studerande brukar ha möjlighet till gratis licens).

## Första projektet

1. Starta IntelliJ och välj **New Project**
2. Välj **Java** som språk och **Maven** som build system
3. Under **JDK**: välj en JDK 21 du redan installerat, eller låt IntelliJ ladda ner en åt dig
4. Ge projektet ett namn och klicka **Create**

IntelliJ läser `pom.xml` och hämtar biblioteken själv. Behöver du ladda om efter att du ändrat filen: klicka på Maven-ikonen som dyker upp i editorn.

## Genvägar värda att kunna

| Vad | Genväg |
|-----|--------|
| Kör programmet | `Shift+F10` |
| Sök var som helst | `Shift` två gånger |
| Generera kod (getters, konstruktorer) | `Alt+Insert` |
| Formatera koden | `Ctrl+Alt+L` |
| Byt namn överallt | `Shift+F6` |

(Genvägarna gäller standardinställningen på Windows och Linux. På Mac använder du `Cmd` i stället för `Ctrl`.)

## Addons till IntelliJ som jag rekommenderar

- [GitHub Copilot](https://plugins.jetbrains.com/plugin/17718-github-copilot)

Behöver du JDK och Maven? Se [JDK och Maven](jdk-and-maven.md).
