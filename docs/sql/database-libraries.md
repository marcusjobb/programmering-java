---
title: "Maven-beroenden för databaser"
description: "Vilka Maven-beroenden du behöver för SQLite, MySQL, PostgreSQL, SQL Server och MongoDB — med JDBC och med ORM."
parent: "SQL"
nav_order: 200
---

# Maven-beroenden för databaser

Snabbreferens: välj beroende utifrån databastyp. Alla koordinater nedan är kontrollerade mot Maven Central, och de går att hämta med Maven. Versionsnumren ändras, så kolla Maven Central (search.maven.org) efter den senaste.

I JDBC lägger du till en drivrutin i `pom.xml` under `<dependencies>`. Själva koden skriver du mot `java.sql` som redan ingår i JDK:n.

---

## SQLite

```xml
<!-- JDBC -->
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.55.0.0</version>
</dependency>
```

---

## H2 (databas skriven i Java, kan köra i minnet)

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.5.252</version>
</dependency>
```

---

## MySQL

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>26.10.0</version>
</dependency>
```

---

## PostgreSQL

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.15</version>
</dependency>
```

---

## SQL Server

```xml
<dependency>
    <groupId>com.microsoft.sqlserver</groupId>
    <artifactId>mssql-jdbc</artifactId>
    <version>13.6.3.jre11</version>
</dependency>
```

Namnet på versionen slutar med `.jre11` eller `.jre8`: välj den som matchar din Java-version (för Java 21 passar `jre11`).

---

## MongoDB

```xml
<!-- MongoDB Driver (INTE JDBC: MongoDB har eget API) -->
<dependency>
    <groupId>org.mongodb</groupId>
    <artifactId>mongodb-driver-sync</artifactId>
    <version>5.17.0</version>
</dependency>
```

---

## ORM

Vill du ha objekt i stället för `ResultSet` används en ORM som Hibernate/JPA ovanpå JDBC. Det hör till kapitlet om ORM och ingår inte här. Drivrutinen i listan ovan behövs fortfarande, eftersom ORM:en pratar med databasen via JDBC.

---

## Bygga och hämta beroenden

```bash
mvn compile
```

Maven hämtar drivrutinerna första gången och sparar dem i din lokala mapp `~/.m2`. Vill du se alla beroenden, även de som följer med:

```bash
mvn dependency:tree
```
