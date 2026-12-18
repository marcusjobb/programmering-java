---
title: Objektorienterad programmering (OOP)
description: "Kod organiserad som objekt med data och beteende, i stället för lösa variabler och metoder som råkar hänga ihop."
author: Marcus Ackre Medina
parent: Java
nav_order: 80
has_children: true
---
# Objektorienterad programmering (OOP)

Ett program utan struktur är en hög lösa variabler och metoder som *råkar* höra ihop, bara därför att de ligger nära varandra i filen. Objektorienterad programmering ger dig ett annat sätt att organisera det: bunta ihop data och de metoder som hör till den datan i en enda enhet, en klass, och låt klassen själv bestämma vad som får hända med sitt innehåll.

Det löser ett konkret problem, inte ett abstrakt ett. [Klasser och objekt](classes.md) bygger ett `BankAccount` steg för steg för att visa exakt varför: utan struktur blandas kontonas data ihop så snart du har fler än ett par konton. Med en klass äger varje konto sin egen data och vet själv hur den får ändras.

## Grunderna: bygg din första klass

- [Klasskomposition](class-composition.md): en klass byggd av andra klassers objekt, innan vi går in på arv
- [Struct](struct.md): Java har ingen, men här ser du vad som gäller i stället
- [Konstruktorer](constructors.md) och [Konstruktoröverlagring](constructor-overloading.md): hur ett objekt startar i ett giltigt tillstånd
- [Properties och getters/setters](properties.md): kontrollerade fönster in till ett objekts data
- [Klasser och objekt](classes.md): allt ovan satt ihop i ett komplett exempel
- [Åtkomstmoderator](access-modifiers/index.md): `public`, `protected`, package-private och `private`

## Skydda och visa data

- [Inkapsling](encapsulation.md): varför data är privat och beteende är publikt
- [toString, equals och hashCode](to-string.md): hur ett objekt beskriver sig själv som text och jämförs med andra

## Bygga vidare på klasser

- [Arv](inheritance.md): återanvänd kod genom en basklass, utan att kopiera den (med en berättelse om hjältar och skurkar)
- [Komposition över arv](composition-over-inheritance.md): när "har en" är ett bättre val än "är en"
- [Polymorfism](polymorphism/index.md), [Interfaces](polymorphism/interfaces/index.md), [Abstrakta klasser](polymorphism/abstract-classes/index.md): olika objekt, samma gränssnitt
- [Delegater](delegates/index.md) och [Händelser](events/index.md): metoder som data, via funktionella gränssnitt och lambdor
- [Sealed](sealed.md) och [Slutna hierarkier](closed-hierarchies.md): stänga en klasshierarki medvetet
- [Static](static-classes-and-methods.md): när något tillhör typen, inte ett objekt

## Data, värden och när du väljer vad

- [Record i Java](../data-structures/records.md): värdelikhet och oföränderlighet, gratis
- [Class, record eller enum: vilken?](records-structs-classes.md): beslutstabellen som samlar dem
- [POJO och DTO](poco-dto.md): enkla dataklasser i praktiken
- [Union-typer](union-types.md): sealed interfaces och records som ger samma sak som en union

## Under huven

- [Garbage Collector](garbage-collector.md): hur JVM:en faktiskt frigör minne
- [Finalizer, AutoCloseable och Cleaner](destructor.md): Java har ingen destruktor, så här städar du resurser
- [Annotations och Reflection](attributes-reflection.md): mekaniken bakom `@Override`, JUnit och ramverken
- [OOP, en kort historik](history.md): Simula, Smalltalk, C++, Java, vägen hit

## Testa dig själv

- [Testa dig själv](test-yourself.md): kontrollera att det satt sig innan du går vidare

Vi börjar lätt med en klass. Resten bygger vi ovanpå, en sak i taget.
