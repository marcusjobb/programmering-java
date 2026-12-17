---
title: Union-typer
description: "Java har inget union-nyckelord, men sealed interfaces och records ger samma sak: en typ som alltid är exakt ett av ett känt antal alternativ."
parent: Objektorienterad programmering (OOP)
nav_order: 260
---
# Union-typer

En union-typ är en typ som alltid är exakt ett av ett känt antal alternativ. Kompilatorn vet alla möjliga alternativ och kan kontrollera att du hanterat dem alla i en `switch`.

Ärligt besked direkt: Java har **inget** `union`-nyckelord. I C# finns det (ett nytt förslag i C# 15, preview). I Java bygger du samma sak av två delar som du redan känner: ett `sealed interface` och `record`-typer. Det är precis så Java-folk gör, och det är ett bra mönster.

## När du läst detta ska du kunna

- Modellera "ett av flera alternativ" med `sealed interface` och records
- Använda mönstermatchning i en `switch` mot hierarkin
- Förklara varför det är bättre än vanliga ärvda klasser för den här typen av modellering
- Läsa kompilatorfelet när ett alternativ saknas

## Syntax

```java
sealed interface Result {
    record Success(String data) implements Result { }
    record Error(int code, String message) implements Result { }
}
```

Varje record är ett alternativ. En `Result` är antingen `Success` eller `Error`, aldrig något annat. (Ett värde kan fortfarande vara `null`, det stoppar Java inte.)

## Skapa och använda

```java
Result ok   = new Result.Success("Sparad!");
Result fail = new Result.Error(404, "Hittades inte");
```

### Mönstermatchning

```java
static void printResult(Result result) {
    switch (result) {
        case Result.Success(var data) ->
            System.out.println("OK: " + data);
        case Result.Error(var code, var message) ->
            System.out.println("Fel " + code + ": " + message);
    }
}
```

```
OK: Sparad!
Fel 404: Hittades inte
```

Kompilatorn kontrollerar att alla alternativ är täckta. Lägger du till ett nytt alternativ och glömmer det i en `switch` får du ett kompileringsfel.

## Praktiskt exempel: HTTP-svar

```java
sealed interface HttpResult {
    record Ok(String body) implements HttpResult { }
    record NotFound(String url) implements HttpResult { }
    record ServerError(int statusCode, String detail) implements HttpResult { }
    record Unauthorized() implements HttpResult { }
}
```

```java
static HttpResult fetch(String url) {
    if (url.startsWith("https://"))
        return new HttpResult.Ok("<html>...</html>");

    return new HttpResult.NotFound(url);
}

var result = fetch("http://exempel.se");

String message = switch (result) {
    case HttpResult.Ok(var body)                    -> "Svar: " + body.substring(0, 6);
    case HttpResult.NotFound(var url)               -> "Sidan saknas: " + url;
    case HttpResult.ServerError(var code, var msg)  -> "Serverfel " + code + ": " + msg;
    case HttpResult.Unauthorized()                  -> "Logga in först";
};

System.out.println(message);
```

### Output

```
Sidan saknas: http://exempel.se
```

## Jämförelse med vanligt arv

Med en vanlig, öppen basklass kan kompilatorn inte veta att alla subklasser är kända:

```java
// Öppen hierarki: vem som helst kan lägga till fler
interface OpenResult { }
record OpenSuccess(String data) implements OpenResult { }
record OpenError(int code, String message) implements OpenResult { }

OpenResult r = new OpenError(500, "Hoppsan");
String msg = switch (r) {
    case OpenSuccess s -> s.data();
    case OpenError e   -> e.message();
    default            -> throw new IllegalStateException("Okänd typ"); // nödvändigt men meningslöst
};
```

Med `sealed` är `default` onödigt, och det är bättre att utelämna det: då stoppar kompilatorn dig när hierarkin växer.

## Alternativ utan data

Ett alternativ kan vara en tom record, ett rent tillstånd utan data:

```java
sealed interface LoginState {
    record LoggedOut() implements LoginState { }
    record LoggingIn() implements LoginState { }
    record LoggedIn(String username, String token) implements LoginState { }
    record SessionExpired(String username) implements LoginState { }
}

LoginState state = new LoginState.SessionExpired("kalle");

String text = switch (state) {
    case LoginState.LoggedOut()               -> "Ej inloggad";
    case LoginState.LoggingIn()               -> "Loggar in...";
    case LoginState.LoggedIn(var u, var t)    -> "Inloggad som " + u;
    case LoginState.SessionExpired(var u)     -> "Sessionen för " + u + " gick ut";
};
System.out.println(text);   // Sessionen för kalle gick ut
```

## Vad Java inte har

Java-varianten är lite mer ordrik än ett eget `union`-nyckelord: du skriver `implements Result` på varje alternativ, och alternativen är riktiga typer med egna namn. Vill du ha en union av typer som redan finns, till exempel "antingen `String` eller `Integer`", får du skriva en omslagsrecord för varje. Det går, men det är mer text.

## TL;DR

```java
sealed interface Shape {
    record Circle(double radius) implements Shape { }
    record Rectangle(double width, double height) implements Shape { }
    record Triangle(double base, double height) implements Shape { }
}

static double area(Shape shape) {
    return switch (shape) {
        case Shape.Circle(var r)           -> Math.PI * r * r;
        case Shape.Rectangle(var w, var h) -> w * h;
        case Shape.Triangle(var b, var h)  -> b * h / 2;
    };
}

System.out.printf("%.2f%n", area(new Shape.Circle(2)));   // 12.57
System.out.println(area(new Shape.Rectangle(3, 4)));      // 12.0
```

Sealed interface plus records passar när ett värde alltid är ett av ett känt antal alternativ och du vill ha kompilatorgarantier att alla hanteras. Se även [Slutna hierarkier](closed-hierarchies.md) och [Records](../data-structures/records.md).
