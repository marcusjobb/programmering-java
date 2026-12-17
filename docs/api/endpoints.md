---
title: Endpoints
description: "En endpoint är som en speciell webbadress som används för att prata med en webbapplikation. Tänk på det som en dörr till webbapplikationen där du kan…"
parent: APIer
nav_order: 40
---
# Endpoints

En endpoint är som en speciell webbadress som används för att prata med en webbapplikation. Tänk på det som en dörr till webbapplikationen där du kan skicka och hämta information. Varje endpoint har en specifik uppgift och gör något särskilt, som att visa information, skapa nya saker eller uppdatera befintliga saker.

## Vad är en Endpoint?

En endpoint består av några delar:

- **Protokoll**: Regler för hur vi ska prata med webbapplikationen (http/https)
- **Domän**: Adressen till webbapplikationens server
- **Sökväg**: Vilken funktion vi vill använda eller vilken information vi vill ha
- **Parametrar**: Extra bitar av information vi kan skicka med

Exempel på endpoints:

- `https://api.example.com/användare` — hämta information om användare
- `https://api.example.com/produkter/123` — information om produkt med ID 123
- `https://api.example.com/beställningar` — skicka en ny beställning

## HTTP-metoder

| Metod | Används för |
|-------|-------------|
| `GET` | Hämta data |
| `POST` | Skapa ny data |
| `PUT` | Uppdatera befintlig data |
| `DELETE` | Radera data |

## Exempel i Java

I [REST-exemplet](rest.md) registreras en endpoint med en rad:

```java
server.createContext("/api/students", StudentApi::handle);
```

Sökvägen `/api/students` är endpointens adress. Metoden `handle` tar emot varje anrop till den adressen och tittar på HTTP-metoden för att avgöra vad som ska göras:

```java
if (method.equals("GET")) {
    send(ex, 200, mapper.writeValueAsString(students));
} else if (method.equals("POST")) {
    // skapa en ny student
}
```

`GET /api/students` hämtar alla studenter, och `POST /api/students` skapar en ny. Samma adress, två olika endpoints, eftersom en endpoint är kombinationen av adress *och* metod.

La du märke till att adressen säger *var* och HTTP-metoden säger *vad*? Håll isär dem, så blir mycket enklare.

## Obligatorisk Dad-joke

Varför hade webbapplikationen så svårt att hitta vägen hem?

För att alla endpoints ständigt skickade den i olika riktningar! 😄
