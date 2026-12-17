---
title: Builder
description: "Ett objekt med många valfria delar blir snabbt en konstruktor med för många parametrar, svårt att läsa och lätt att kasta om argument i fel ordning."
parent: "Skapande mönster (Creational)"
nav_order: 20
---

# Builder

## Problemet

Ett objekt med många valfria delar blir snabbt en konstruktor med för många parametrar. Det är svårt att läsa, och lätt att kasta om argument i fel ordning av misstag. Java har dessutom inga namngivna argument, så det blir ännu tydligare här.

```java
// Vilken parameter är vilken, utan att kolla signaturen?
var email = new ClumsyEmail("Peter", "Parker", "webcrawler", "us", true, false, "Hej!");
```

## Lösningen — fluent builder

I Java skrivs en builder oftast som en statisk inre klass:

```java
public final class Email {
    private final String address;

    private Email(Builder builder) {
        address = (builder.name + "." + builder.lastName + "@" + builder.domain + "." + builder.country)
                .toLowerCase();
    }

    public String address() { return address; }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private String name = "";
        private String lastName = "";
        private String domain = "";
        private String country = "";

        public Builder withName(String name) { this.name = name; return this; }
        public Builder withLastName(String lastName) { this.lastName = lastName; return this; }
        public Builder withDomain(String domain) { this.domain = domain; return this; }
        public Builder withCountry(String country) { this.country = country; return this; }

        public Email build() { return new Email(this); }
    }
}
```

```java
var email = Email.builder()
        .withName("Peter")
        .withLastName("Parker")
        .withDomain("webcrawler")
        .withCountry("us")
        .build();

System.out.println(email.address());   // peter.parker@webcrawler.us
```

Varje `with...`-metod returnerar `this`, vilket gör att anropen kan kedjas. Ordningen spelar ingen roll, och varje del är namngiven: självdokumenterande, till skillnad från en lång parameterlista. Konstruktorn är privat, så det enda sättet att få en `Email` är via buildern.

## Inbyggt i Java

[`StringBuilder`](../../../variables/stringbuilder.md) är ett builder-mönster för strängar: bygg upp innehållet steg för steg, hämta resultatet med `toString()` när du är klar, i stället för att skapa massor av mellanliggande strängar.

Samma form finns i `java.net.http`:

```java
var request = HttpRequest.newBuilder(URI.create("https://example.com/api"))
        .header("Accept", "application/json")
        .GET()
        .build();
```

Som att beställa en hamburgare: extra ost, ingen lök, klart.

## TL;DR

Builder bryter ner konstruktionen av ett komplext objekt i namngivna, kedjebara steg. Det är läsbarare och säkrare än en lång positionsberoende konstruktor.
