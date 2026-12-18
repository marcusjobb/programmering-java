---
title: Filhantering
description: "Filhantering i Java: mappar och sökvägar, textfiler, CSV, JSON, XML, binära filer, komprimering och Edifact."
author: Marcus Ackre Medina
parent: Java
nav_order: 90
has_children: true
---
# Filhantering

Allt i minnet försvinner när programmet stängs. Här lär vi det att komma ihåg.

I en galax långt, långt borta, där kraften flödar och äventyr väntar, sparar vi våra hjältar på fil som riktiga jedimästare. Har du aldrig sparat något till en fil förut? Ingen fara, vi börjar med en enda liten klass och bygger vidare på den.

## Mappar och sökvägar

- [File-klassen](file-class.md): skapa, skriva, läsa, kopiera, flytta och ta bort filer
- [Path-klassen](path-class.md): bygga sökvägar som fungerar överallt
- [Katalogoperationer](directory-class.md): skapa, lista, söka bland och ta bort mappar
- [Mappar](folders.md): kolla, skapa och radera mappar med `File`
- [Filinformation](file-info.md): storlek, datum och annan metadata

## Filformat

- [Textfiler](text-files.md): läsa och skriva vanlig text
- [Binära filer](binary.md): rådata och hela objekt
- [CSV](csv.md): kommaseparerade värden, vanligt för kalkylark
- [JSON](json.md): det vanligaste utbytesformatet i moderna applikationer
- [XML](xml.md): äldre, strukturerat märkspråk
- [Komprimering](compression.md): GZip och Base64
- [ICS-filer](ics.md): kalenderfiler och hur du skapar dem
- [Edifact grundform](edifact-default.md): affärsmeddelanden som ren text
- [Edifact med XML](edifact-xml.md): samma meddelanden som XML

## Vilken sida behöver jag?

| Jag vill ... | Gå till |
|--------------|---------|
| läsa eller skriva några rader text | [Textfiler](text-files.md) |
| spara ett objekt så att det överlever att programmet stängs | [JSON](json.md) eller [Binära filer](binary.md) |
| lista, söka bland eller radera filer i en mapp | [Katalogoperationer](directory-class.md) |
| bygga en sökväg som fungerar på både Windows och Linux | [Path-klassen](path-class.md) |
| veta hur stor en fil är och när den ändrades | [Filinformation](file-info.md) |
| göra en fil mindre | [Komprimering](compression.md) |

Samma hjälte går att spara på många sätt: text, JSON eller binärt. Och glöm inte att stänga filen efter dig. Må kraften vara med dig.
