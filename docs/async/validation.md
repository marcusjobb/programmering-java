---
title: Asynkron validering
description: "Validera mot en databas eller ett API utan att blockera, med CompletableFuture."
parent: Asynkron
nav_order: 40
---
# Asynkron validering

Vanliga kontroller som längd och format går direkt. Behöver du validera mot en databas eller ett API, till exempel kontrollera att ett användarnamn inte redan är taget, tar svaret tid. Då vill du inte stå och blockera tråden medan du väntar.

Javas Bean Validation (`@NotNull`, `@Size`) är synkron. Det finns ingen färdig asynkron variant, så i Java bygger vi det själva med `CompletableFuture`. Vi använder bara standardbiblioteket här.

## När du läst detta ska du kunna

- Skriva synkrona valideringsregler som returnerar fel i en lista.
- Skriva en asynkron regel som returnerar `CompletableFuture<Optional<ValidationError>>`.
- Köra flera asynkrona regler samtidigt och samla felen med `thenCombine`.
- Förstå när asynkron validering passar och när den inte gör det.

## Modellen och tjänsten

Valideringen går mot en tjänst som svarar asynkront. Vi låtsas att databasen tar 200 ms:

```java
interface UserService {
    CompletableFuture<Boolean> usernameExists(String username);
    CompletableFuture<Boolean> emailExists(String email);
}

record RegistrationForm(String username, String email, String password) {}
record ValidationError(String field, String message) {}

static class FakeUserService implements UserService {
    private final Set<String> names  = Set.of("marcus", "spock");
    private final Set<String> emails = Set.of("marcus@exempel.se");

    public CompletableFuture<Boolean> usernameExists(String u) {
        return CompletableFuture.supplyAsync(() -> { sleep(200); return names.contains(u.toLowerCase()); });
    }
    public CompletableFuture<Boolean> emailExists(String e) {
        return CompletableFuture.supplyAsync(() -> { sleep(200); return emails.contains(e.toLowerCase()); });
    }
    static void sleep(int ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

## Synkrona regler först

Format, längd och null-kontroll går fort och kräver inga anrop. Kör dem först:

```java
static List<ValidationError> validateSync(RegistrationForm f) {
    var errors = new ArrayList<ValidationError>();
    if (f.username() == null || f.username().length() < 3 || f.username().length() > 30)
        errors.add(new ValidationError("username", "Användarnamn måste vara 3–30 tecken"));
    if (f.email() == null || !f.email().matches("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$"))
        errors.add(new ValidationError("email", "Ogiltig e-postadress"));
    if (f.password() == null || f.password().length() < 8)
        errors.add(new ValidationError("password", "Lösenordet måste vara minst 8 tecken"));
    return errors;
}
```

## Asynkrona regler

En asynkron regel returnerar ett löfte om ett eventuellt fel. `Optional.empty()` betyder att allt var bra:

```java
static CompletableFuture<Optional<ValidationError>> uniqueUsername(String username, UserService svc) {
    return svc.usernameExists(username).thenApply(exists -> exists
        ? Optional.of(new ValidationError("username", "'" + username + "' är redan taget"))
        : Optional.empty());
}

static CompletableFuture<Optional<ValidationError>> uniqueEmail(String email, UserService svc) {
    return svc.emailExists(email).thenApply(exists -> exists
        ? Optional.of(new ValidationError("email", "E-postadressen är redan registrerad"))
        : Optional.empty());
}
```

## Allt tillsammans

Om de synkrona reglerna redan fallerar behöver vi inte fråga databasen. Annars startar vi båda asynkrona kontrollerna samtidigt och slår ihop svaren:

```java
static CompletableFuture<List<ValidationError>> validate(RegistrationForm f, UserService svc) {
    List<ValidationError> errors = validateSync(f);
    if (!errors.isEmpty()) return CompletableFuture.completedFuture(errors);   // inget anrop i onödan

    var u = uniqueUsername(f.username(), svc);
    var e = uniqueEmail(f.email(), svc);
    return u.thenCombine(e, (a, b) -> {
        var all = new ArrayList<ValidationError>();
        a.ifPresent(all::add);
        b.ifPresent(all::add);
        return all;
    });
}
```

Vi provkörde tre formulär:

```java
var forms = List.of(
    new RegistrationForm("a", "inte-epost", "kort"),
    new RegistrationForm("marcus", "marcus@exempel.se", "hemligt123"),
    new RegistrationForm("kirk", "kirk@enterprise.se", "hemligt123"));

for (var f : forms) {
    var errors = validate(f, new FakeUserService()).join();
    if (errors.isEmpty()) System.out.println("Registrering lyckades");
    errors.forEach(er -> System.out.println(er.field() + ": " + er.message()));
}
```

Utskrift:

```text
--- a (0 ms)
username: Användarnamn måste vara 3–30 tecken
email: Ogiltig e-postadress
password: Lösenordet måste vara minst 8 tecken
--- marcus (200 ms)
username: 'marcus' är redan taget
email: E-postadressen är redan registrerad
--- kirk (200 ms)
Registrering lyckades
```

(Raderna med `---` och tidsangivelsen kom från en tidtagning i vår testkod, som inte visas här.) Lägg märke till 200 ms för de två kontrollerna tillsammans. Eftersom de startades samtidigt tar det inte 400 ms. Första formuläret tog 0 ms: vi stoppade före anropet.

I ett riktigt program anropar du `validate(...)` från en kontroller och väntar med `thenAccept` eller `join()` beroende på ramverk. Ramverken hör till andra kapitel.

## Var passar asynkron validering?

| Situation | Rätt val |
|-----------|----------|
| Kontrollera format, längd, null | Synkron regel |
| Kontrollera unikhet i databas | Asynkron regel |
| Validera mot externt API | Asynkron regel |
| Komplex affärslogik som kräver flera tjänster | Eget valideringslager |

Kom ihåg att en unikhetskontroll inte är en garanti: två användare kan registrera samma namn mellan kontrollen och sparandet. Databasen måste också ha en unik constraint, se [Constraints](../sql/constraints.md).

Att fråga databasen om e-posten är ledig tar en stund. Det är helt okej, bara vi inte står och blockerar kön medan vi väntar.

## TL;DR

```java
// Asynkron regel: löfte om ett eventuellt fel
CompletableFuture<Optional<ValidationError>> regel = svc.usernameExists(namn)
    .thenApply(finns -> finns ? Optional.of(fel) : Optional.empty());

// Kör flera samtidigt och slå ihop
a.thenCombine(b, (x, y) -> samlaFel(x, y));
```
