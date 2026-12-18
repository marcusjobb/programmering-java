---
title: Undantagshantering
author: Marcus Ackre Medina
description: "Kod kan misslyckas av skäl du inte kan förutse vid kompilering: en fil saknas, nätet hänger sig, användaren skriver text där du väntade dig ett tal. Så fångar och hanterar du det i Java."
parent: Java
nav_order: 62
has_children: true
---
# Undantagshantering

Kod kan misslyckas av skäl du inte kan förutse vid kompilering: en fil finns inte, ett nätverksanrop tar för lång tid, en användare skriver in text där du väntade dig ett tal. Undantagshantering (exception handling) är hur Java låter dig fånga sånt och hantera det, i stället för att programmet bara kraschar.

## Sidor i detta avsnitt

- [Try, catch och finally](try-catch-finally.md) — fånga fel, städa upp med `finally`, och skillnaden mellan checked och unchecked exceptions
- [Egna exceptions](custom-exceptions.md) — gör fel till egna typer som anroparen kan fånga, kasta vidare och bygga orsakskedjor

Rött i konsolen? Oh noes! Lugnt, vi löser det. Programmet försöker berätta något för dig.
