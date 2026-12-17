---
title: REST
description: "REST (Representational State Transfer) är den arkitekturstil de flesta moderna webb-API:er bygger på. Det är inte ett protokoll eller ett bibliotek — det…"
parent: APIer
nav_order: 10
---
# REST

REST (Representational State Transfer) är den arkitekturstil de flesta moderna webb-API:er bygger på. Det är inte ett protokoll eller ett bibliotek — det är en samling principer för hur ett API bör vara strukturerat, byggt ovanpå vanlig HTTP.

## När du läst detta ska du kunna

- Förklara vad som gör ett API "RESTful"
- Använda rätt HTTP-verb för rätt operation
- Läsa och tolka en REST-URL och dess statuskod

## Allt är en resurs

I REST modellerar du API:et kring **resurser** — substantiv, inte handlingar. En "student", en "produkt", en "bokning". Varje resurs har en egen URL:

```
GET /api/students          → alla studenter
GET /api/students/42       → studenten med id 42
POST /api/students         → skapa en ny student
PUT /api/students/42       → uppdatera studenten med id 42
DELETE /api/students/42    → ta bort studenten med id 42
```

Lägg märke till att URL:en aldrig innehåller ett verb som "hämta" eller "skapa" — det är **HTTP-metoden** (GET, POST, PUT, DELETE) som talar om vilken handling som ska utföras på resursen.

## HTTP-verben och vad de betyder

| Verb | Betydelse | Idempotent? |
|------|-----------|-------------|
| `GET` | Hämta data, ändrar ingenting | Ja |
| `POST` | Skapa något nytt | Nej |
| `PUT` | Ersätt en resurs helt | Ja |
| `PATCH` | Uppdatera delar av en resurs | Nej |
| `DELETE` | Ta bort en resurs | Ja |

**Idempotent** betyder att du kan köra samma anrop flera gånger utan att resultatet blir annorlunda efter första gången. Skickar du samma `PUT`-anrop tre gånger blir slutresultatet detsamma som om du skickat det en gång. Skickar du samma `POST`-anrop tre gånger skapar du tre nya resurser.

## Statuskoder — svaret berättar vad som hände

Ett REST-API svarar med en HTTP-statuskod som talar om resultatet utan att du behöver läsa hela svarskroppen:

| Kod | Betyder |
|-----|---------|
| `200 OK` | Lyckades |
| `201 Created` | Ny resurs skapad (svar på POST) |
| `204 No Content` | Lyckades, inget att returnera (vanligt för DELETE) |
| `400 Bad Request` | Förfrågan var felaktigt formad |
| `401 Unauthorized` | Du måste logga in |
| `404 Not Found` | Resursen finns inte |
| `500 Internal Server Error` | Något gick sönder på servern |

## Ett minimalt exempel i Java

Du behöver inget ramverk för att bygga ett REST-API. JDK:n har en inbyggd webbserver (`com.sun.net.httpserver.HttpServer`) som räcker för att se principerna. Resurserna ligger i en lista, och metoden `handle` väljer vad som ska hända utifrån HTTP-verb och sökväg:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public class StudentApi {
    record Student(int id, String name) {}

    private static final ObjectMapper mapper = new ObjectMapper();
    private static final List<Student> students = new ArrayList<>(List.of(
            new Student(1, "Kim"), new Student(42, "Alex")));

    public static void main(String[] args) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/api/students", StudentApi::handle);
        server.start();
        System.out.println("Lyssnar på http://localhost:8080/api/students");
    }

    private static void handle(HttpExchange ex) throws IOException {
        // CORS: tala om vilket ursprung som får anropa oss
        ex.getResponseHeaders().add("Access-Control-Allow-Origin", "http://localhost:3000");

        String method = ex.getRequestMethod();
        String path = ex.getRequestURI().getPath();          // /api/students eller /api/students/42

        if (method.equals("OPTIONS")) {                       // preflight
            ex.getResponseHeaders().add("Access-Control-Allow-Methods", "GET, POST, DELETE");
            ex.getResponseHeaders().add("Access-Control-Allow-Headers", "Content-Type");
            ex.sendResponseHeaders(204, -1);
            return;
        }

        if (path.equals("/api/students")) {
            if (method.equals("GET")) {
                send(ex, 200, mapper.writeValueAsString(students));
            } else if (method.equals("POST")) {
                Student created = mapper.readValue(ex.getRequestBody(), Student.class);
                students.add(created);
                ex.getResponseHeaders().add("Location", "/api/students/" + created.id());
                send(ex, 201, mapper.writeValueAsString(created));
            } else {
                send(ex, 405, "{\"error\":\"Metoden stöds inte\"}");
            }
            return;
        }

        int id = Integer.parseInt(path.substring("/api/students/".length()));
        Optional<Student> found = students.stream().filter(s -> s.id() == id).findFirst();
        if (method.equals("GET")) {
            if (found.isPresent()) send(ex, 200, mapper.writeValueAsString(found.get()));
            else send(ex, 404, "{\"error\":\"Studenten finns inte\"}");
        } else if (method.equals("DELETE")) {
            found.ifPresent(students::remove);
            ex.sendResponseHeaders(found.isPresent() ? 204 : 404, -1);
        } else {
            send(ex, 405, "{\"error\":\"Metoden stöds inte\"}");
        }
    }

    private static void send(HttpExchange ex, int status, String json) throws IOException {
        byte[] bytes = json.getBytes(StandardCharsets.UTF_8);
        ex.getResponseHeaders().add("Content-Type", "application/json; charset=utf-8");
        ex.sendResponseHeaders(status, bytes.length);
        ex.getResponseBody().write(bytes);
        ex.close();
    }
}
```

Programmet läser JSON med Jackson (`jackson-databind`). Starta det och anropa det med `curl`.

Hämta en student som finns:

```
$ curl -i http://localhost:8080/api/students/42
HTTP/1.1 200 OK
Content-type: application/json; charset=utf-8

{"id":42,"name":"Alex"}
```

Hämta en som saknas:

```
$ curl -i http://localhost:8080/api/students/7
HTTP/1.1 404 Not Found

{"error":"Studenten finns inte"}
```

Skapa en ny student med `POST`:

```
$ curl -i -X POST -H Content-Type:application/json -d '{"id":7,"name":"Robin"}' http://localhost:8080/api/students
HTTP/1.1 201 Created
Location: /api/students/7

{"id":7,"name":"Robin"}
```

Och ta bort den igen:

```
$ curl -i -X DELETE http://localhost:8080/api/students/7
HTTP/1.1 204 No Content
```

Lägg märke till hur statuskoden väljs i koden: `404` när `Optional` är tom, `201` plus en `Location`-header efter `POST`, `204` när det inte finns något att skicka tillbaka. I ett riktigt projekt gör ett ramverk som Spring Boot det här jobbet mindre pratigt, men det är samma HTTP under huven.

## Statslöst (stateless)

Varje REST-anrop ska innehålla all information servern behöver för att förstå det — servern sparar inget "minne" av tidigare anrop från samma klient. Inloggningsstatus, om det behövs, skickas med i varje anrop (t.ex. som en token i en header), inte via en session servern håller reda på mellan anropen. Det gör REST-API:er enkla att skala — vilken server som helst i en pool kan svara på nästa anrop, eftersom ingen server "äger" en specifik klients tillstånd.

Glöm inte att servern har guldfiskminne: den kommer inte ihåg dig, så säg vem du är varje gång.

## TL;DR

REST bygger API:er kring resurser (substantiv) och HTTP-verb (verb) — `GET /students/42` istället för `/getStudent?id=42`. Statuskoder berättar utfallet, och varje anrop är självständigt (statslöst). Se även [GraphQL](graphql.md) och [SOAP](soap.md) för alternativa sätt att strukturera API-kommunikation.
