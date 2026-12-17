---
title: OOP — en kort historik
description: "Lite kuriosa innan du går vidare: objektorienterad programmering är äldre än de flesta tror, och kommer inte från Java."
author: Marcus Ackre Medina
parent: Objektorienterad programmering (OOP)
nav_order: 10
---

# OOP — en kort historik

Lite kuriosa innan du går vidare: objektorienterad programmering är äldre än de flesta tror, och kommer inte från Java.

## Simula 67 — där det började

**Simula**, skapat 1967 av norrmännen **Kristen Nygaard** och **Ole-Johan Dahl**, var det första språket med klasser och objekt ungefär som vi känner dem idag. Det byggdes för att simulera verkliga system (därav namnet) — och begreppen som behövdes för det (objekt med eget tillstånd, klasser som mallar) visade sig vara användbara för nästan all programmering.

## Smalltalk — där termen myntades

**Alan Kay** och teamet på Xerox PARC utvecklade **Smalltalk** under 1970-talet och myntade faktiskt själva uttrycket "object-oriented programming". Smalltalk drev idén längre än Simula — *allt* är ett objekt, även tal och `true`/`false`, och objekt pratar med varandra genom att skicka meddelanden till varandra.

## C++ — OOP möter C

**Bjarne Stroustrup** byggde **C++** (första versionen 1979, kallades då "C with Classes") genom att lägga klasser och objekt ovanpå C. Det gjorde OOP tillgängligt för systemnära programmering — och gjorde C++ till det språk som spred OOP-tänket brett under 80- och 90-talet.

## Java — hanterad körning, brett genombrott

**Java** (Sun Microsystems, 1995) tog C++:s syntax men körde i en hanterad runtime, JVM, med garbage collection och utan pekare. "Write once, run anywhere" gjorde OOP till standardsättet att bygga företagssystem under 2000-talet.

Det är här du står nu. Javas klasser, `extends`, `implements` och `@Override` är ett direkt arv från den här släktlinjen, och språket har fortsatt att växa med bland annat `record`, `sealed` och mönstermatchning. Så när du skriver en klass står du på ganska gamla axlar.

## TL;DR

OOP föddes i Norge (Simula, 1967), fick sitt namn i Kalifornien (Smalltalk, 1970-tal) och spreds brett via C++ (1979) och Java (1995). Det är över 50 år av samma grundidé: objekt som bär sitt eget tillstånd.
