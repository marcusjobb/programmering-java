---
title: "VS Code"
description: "Installera Visual Studio Code och Java-tillägget."
parent: "Installation"
nav_order: 40
---

# VS Code installation

[Installera Visual Studio Code](https://code.visualstudio.com/)

## Beskrivning

VS Code är en gratis editor med öppen källkod. Den är mer anpassningsbar än en fullskalig IDE men har inte lika många funktioner färdigt. Java-stödet kommer från tillägg, så du installerar dem själv.

Du måste ha en [JDK](jdk-and-maven.md) installerad innan Java fungerar i VS Code.

## Addons till VS Code som jag rekommenderar

- [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack): samlar språkstöd, debugger, testkörning och Maven på ett ställe
- [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)

## Så använder du det

1. Installera VS Code och tillägget ovan.
2. Öppna **mappen** med ditt Maven-projekt (där `pom.xml` ligger) via *File → Open Folder*.
3. Vänta tills tillägget läst in projektet. Sedan dyker en **Run**-knapp upp ovanför `main`-metoden.

Är du osäker på vilken editor du ska välja: IntelliJ ger mest hjälp i Java, VS Code är lättare och fungerar för många andra språk också.
