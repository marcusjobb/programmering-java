---
title: "Ordförklaringar"
description: "Termer du möter när du arbetar med databaser i Java — SQL, NoSQL, JDBC, ORM och Docker."
parent: "SQL"
nav_order: 240
---

# Ordförklaringar

---

## Allmänna databastermer

| Term | Förklaring |
|------|------------|
| **ACID** | Atomicity, Consistency, Isolation, Durability — garantier för transaktioner |
| **Connection String** | Text som innehåller information för att ansluta till databas |
| **CRUD** | Create, Read, Update, Delete — grundläggande databasoperationer |
| **Index** | Datastruktur som gör queries snabbare |
| **Migration** | Fil som beskriver ändringar i databasschema |
| **ORM** | Object-Relational Mapping — mappar objekt till databastabeller |
| **Query** | Förfrågan till databas för att hämta eller ändra data |
| **Schema** | Struktur som definierar tabeller, kolumner, datatyper |
| **Transaction** | Grupp av operationer som utförs som en enhet |

---

## SQL-specifika termer

| Term | Förklaring |
|------|------------|
| **Foreign Key** | Kolumn som refererar till primärnyckel i annan tabell |
| **JOIN** | Kombinerar rader från flera tabeller |
| **Primary Key** | Unik identifierare för rad i tabell |
| **Stored Procedure** | Fördefinierad SQL-kod som kan återanvändas |
| **Trigger** | Automatisk åtgärd vid INSERT/UPDATE/DELETE |
| **View** | Virtuell tabell baserad på query |

---

## JDBC- och ORM-termer

| Term | Förklaring |
|------|------------|
| **JDBC** | Javas standard-API för att prata med relationsdatabaser (`java.sql`) |
| **Driver** | Drivrutin: biblioteket som låter JDBC prata med en viss databas |
| **Connection** | En koppling till databasen |
| **Statement / PreparedStatement** | En SQL-sats; `PreparedStatement` tar parametrar (`?`) och skyddar mot SQL injection |
| **ResultSet** | Svaret på en SELECT, som du läser rad för rad med `next()` |
| **Transaction** | Flera operationer som antingen lyckas alla eller ingen (`commit` / `rollback`) |
| **JPA** | Javas standard för ORM (objekt ↔ tabeller) |
| **Hibernate** | Den vanligaste implementationen av JPA |
| **EntityManager** | JPA:s motsvarighet till en databassession |
| **Entity** | Klass som motsvarar en tabell |

---

## Docker-termer

| Term | Förklaring |
|------|------------|
| **Container** | Isolerad körande instans av en image |
| **Image** | Mall för att skapa containers |
| **Volume** | Persistent lagring för containers |
| **docker-compose** | Verktyg för att definiera multi-container-appar |
| **Port Mapping** | Exponera container-port till host |
