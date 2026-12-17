---
title: Prompting
description: "En prompt är instruktionen du skickar till ett AI. Kvaliteten på prompten avgör kvaliteten på svaret."
parent: AI
nav_order: 30
has_children: true
---
# Prompting

En prompt är instruktionen du skickar till ett AI. Kvaliteten på prompten avgör kvaliteten på svaret. Prompting är en professionell skill: inte magin det verkar som, utan ett hantverk med tydliga principer.

## Grundregeln

> Ge AI den kontext en duktig juniorutvecklare skulle behöva för att lösa uppgiften åt dig.

Otydliga prompts ger vaga svar. Konkreta prompts ger användbara svar.

## De viktigaste teknikerna

| Teknik | Kort beskrivning |
|--------|-----------------|
| Rollen | Säg vad AI:t är: "Du är en erfaren Java-arkitekt" |
| Kontexten | Ge bakgrund: "Vi använder Java 21, Maven och Clean Architecture" |
| Uppgiften | Var precis: "Skriv ett generiskt repository-interface" |
| Formatet | Specificera output: "Svara med Java-kod + kort förklaring" |
| Begränsningarna | "Inga externa bibliotek, inga kommentarer på engelska" |

## Vad du hittar i detta avsnitt

- [Grunderna](basics.md): struktur, roller, exempel
- [Tekniker](techniques.md): chain-of-thought, few-shot, system prompts
