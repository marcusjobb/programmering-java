---
title: Cors
description: "Låt oss ta en titt på Cors, och nej, jag pratar inte om tjejgruppen Cors från 90-talet. Jag pratar om Cross-Origin Resource Sharing (Cors), en kraftfull…"
parent: APIer
nav_order: 50
---
# Cors

Låt oss ta en titt på Cors, och nej, jag pratar inte om [tjejgruppen Cors från 90-talet](https://www.thecorrsofficial.com/). Jag pratar om Cross-Origin Resource Sharing (Cors), en kraftfull teknik som möjliggör kommunikation mellan olika webbapplikationer. Cors fungerar som en nyckel som säkerställer att webbapplikationer endast kan komma åt data som de har behörighet till.

## TL;DR

Cors är en säkerhetsfunktion som ser till att webbapplikationer inte kan komma åt data som de inte har behörighet till. Detta uppnås genom att begränsa åtkomsten till resurser på andra ursprung (origins). Genom att tillämpa Cors-regler kan en webbapplikation bestämma vilka ursprung som tillåts kommunicera med den och vilka metoder och headers som är tillåtna. Detta förhindrar obehörig åtkomst till data och skyddar användarnas integritet.

## Fördjupning

Cors är avgörande för att upprätthålla säkerheten i webbapplikationer genom att begränsa åtkomsten till resurser på andra ursprung (origins). Genom att tillämpa Cors-regler kan en webbapplikation bestämma vilka ursprung som tillåts kommunicera med den och vilka metoder och headers som är tillåtna. Detta förhindrar obehörig åtkomst till data och skyddar användarnas integritet.

## Exempel

I Java-världen sätter du Cors-reglerna med HTTP-headers i svaret. Här är webbservern från [REST-exemplet](rest.md), som bara släpper in anrop från `http://localhost:3000`:

```java
// CORS: tala om vilket ursprung som får anropa oss
ex.getResponseHeaders().add("Access-Control-Allow-Origin", "http://localhost:3000");
```

Webbläsaren skickar dessutom en så kallad *preflight*-förfrågan (`OPTIONS`) innan den gör ett anrop som kan ändra något, till exempel `POST` med JSON. Servern måste svara på den och tala om vilka metoder och headers som är tillåtna:

```java
if (method.equals("OPTIONS")) {                       // preflight
    ex.getResponseHeaders().add("Access-Control-Allow-Methods", "GET, POST, DELETE");
    ex.getResponseHeaders().add("Access-Control-Allow-Headers", "Content-Type");
    ex.sendResponseHeaders(204, -1);
    return;
}
```

Svaret på en preflight med `curl -i -X OPTIONS -H Origin:http://localhost:3000 http://localhost:8080/api/students`:

```
HTTP/1.1 204 No Content
Access-control-allow-headers: Content-Type
Access-control-allow-methods: GET, POST, DELETE
Access-control-allow-origin: http://localhost:3000
```

Att tillåta alla ursprung skrivs `Access-Control-Allow-Origin: *`. Ramverk som Spring Boot har egna inställningar för Cors (`@CrossOrigin`, `CorsRegistry`), men de sätter bara de här headers åt dig.

> **OBS:** Att tillåta alla ursprung, metoder och headers kan vara osäkert i en produktionsmiljö. Det rekommenderas att vara mer restriktiv och specificera tillåtna ursprung baserat på säkerhetskraven.

## Obligatorisk Dad-joke

Varför var webbutvecklare så oroliga över myrorna vid ängen?

För att de fruktade att myrorna skulle försöka "CORS"-a deras picknick! 😄
