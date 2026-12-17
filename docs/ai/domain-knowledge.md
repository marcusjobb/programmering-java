---
title: Domänkunskap och AI
description: "Varför du fortfarande måste förstå kod: AI, vibe-coding och de fel som slinker igenom"
author: Marcus Ackre Medina
parent: AI
nav_order: 10
---
# Domänkunskap och AI

AI kan generera kod snabbare än du någonsin kan skriva den. Det gör inte din kodkunskap värdelös, det gör den mer värdefull.

## När du läst detta ska du kunna

- Förklara vad "domänkunskap" innebär i programmeringssammanhang
- Identifiera kod som AI genererat men som innehåller fel
- Sätta rätt förväntningar på vad AI-assisterad kodning kan och inte kan

## Tre sorters fel som AI gör

AI-genererad kod har tre typiska källor till problem, och ingen av dem är AI:ns fel.

### 1. Bristande domänkunskap

AI svarar på frågan du ställde, inte på frågan du *borde* ha ställt. Den känner inte ditt systems affärslogik, säkerhetsmodell eller varför just den regeln finns.

```java
// Du: "Optimera den här användarfrågan"
List<User> users = userRepository.findAll().stream()   // ← Laddar ALLA användare i minnet
        .filter(User::isActive)
        .filter(u -> u.getLastLogin().isAfter(LocalDateTime.now().minusDays(30)))
        .toList();
```

Koden kompilerar. Den ser rimlig ut. Men `findAll()` hämtar varje rad ur databasen först, och strömmen filtrerar sedan i minnet. Har du 50 000 användare laddar du alla 50 000 för att behålla några hundra.

Rätt version låter databasen göra jobbet:

```java
// Hela filtret körs i databasen: ett anrop, bara relevanta rader
List<User> users = userRepository.findActiveSince(LocalDateTime.now().minusDays(30));
```

Utan kännedom om var filtreringen faktiskt sker ser du inte felet, ens när du läser koden.

### 2. Systematisk okunskap

Det du inte vet kan du inte efterfråga. Om du ber AI om ett autentiseringssystem men inte känner till OWASP:s regler för sessionshantering vet du inte vilka frågor du ska ställa, och AI:n svarar på de du ställde.

```java
// AI genererade en "enkel inloggning": ser rimlig ut
public boolean login(String username, String password) {
    User user = userRepository.findByUsername(username);
    return user != null && user.getPassword().equals(password);   // ← Lösenord i klartext jämfört
}
```

Den systematiska okunskapen är inte att du ställde fel fråga. Det är att du inte visste att lösenord aldrig ska lagras i klartext.

### 3. Otydliga instruktioner

"Förbättra namngivningen" är en otydlig instruktion. AI:n vet inte vad som är "heligt" i din kodbas.

```java
// Instruktion: "förbättra namngivningen"
// Innan:
public class UserManager { }
public void processUser(User u) { }

// Efter (AI döpte om allt):
public class PersonHandler { }
public void handlePerson(Person p) { }

// Resultat: kompilerar inte, resten av kodbasen refererar till det gamla namnet
```

## Vad du faktiskt lär dig

Att studera programmering idag handlar om att se felen som AI inte ser.

```python
# Vad som saknas i ren vibe-coding
def vibe_code(prompt):
    result = ai.generate(prompt)
    # - Domänkunskap: matchar detta affärsreglerna?
    # - Systematisk kunskap: finns dolda prestanda- eller säkerhetsproblem?
    # - Tydliga instruktioner: vad är "heligt" i kodbasen?
    return result
```

AI ersätter inte en programmerare som förstår koden. Den ger dig en produktiv **junior kollega** som du måste granska.

## Praktiskt: läs AI-kod kritiskt

Nästa gång du tar emot AI-genererad kod, fråga:

```
Checklista för AI-kod

☐ Kompilerar det?
☐ Gör det vad jag bad om?
☐ Gör det mer än vad jag bad om? (sidoeffekter)
☐ Är det säkert? (SQL-injektion, autentisering, lösenord)
☐ Presterar det rimligt? (onödiga anrop, saknade index, hela tabeller i minnet)
☐ Passar det kodbasens konventioner och struktur?
```

Tre nej på listan: kasta det och försök igen med bättre instruktioner.

Glöm inte: kan du inte förklara raden så är den inte din ännu. Fråga, testa, ta reda på.

## TL;DR

- AI svarar på frågan du ställde, och du ansvarar för att ställa rätt fråga
- Domänkunskap låter dig se felen i annars rimlig kod
- Behandla AI som en produktiv junior: granska alltid, lita aldrig blint
- Du blir inte ersatt av AI. Du blir den som håller koll på felen AI-kod innehåller
