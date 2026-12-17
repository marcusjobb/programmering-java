---
title: ICS-filer (kalender)
description: "Skapa och läsa kalenderfiler (ICS) i Java med enbart standardbiblioteket."
parent: Filhantering
nav_order: 130
---
# ICS-filer (kalender)

## TL;DR

En ICS-fil (iCalendar) är en vanlig textfil som lagrar kalenderhändelser. Den kan importeras i nästan alla kalenderprogram. Formatet är enkelt nog att skriva och läsa själv med `StringBuilder`, `Files` och `java.time`. Vi bygger en kalender för jul.

## När du läst detta ska du kunna

- Förklara hur en ICS-fil är uppbyggd.
- Skapa en ICS-fil med händelser från Java.
- Läsa tillbaka händelserna från filen.
- Förklara varför tider i ICS ofta skrivs i UTC.

## Introduktion

ICS är textrader av typen `NAMN:värde`. Händelser ligger mellan `BEGIN:VEVENT` och `END:VEVENT`, och hela filen mellan `BEGIN:VCALENDAR` och `END:VCALENDAR`. Radbrytningen ska enligt standarden vara `\r\n`. Tecknen `,` `;` `\` och radbrytningar i texten måste "escapas" med ett snedstreck.

## Skriva en ICS-fil

Vi modellerar en händelse som en `record` och bygger filen rad för rad:

```java
import java.nio.file.*;
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;

record Event(String summary, String description, String location,
             LocalDateTime start, LocalDateTime end) {}

static final DateTimeFormatter UTC = DateTimeFormatter.ofPattern("yyyyMMdd'T'HHmmss'Z'");
static final ZoneId STOCKHOLM = ZoneId.of("Europe/Stockholm");

static String escape(String s) {
    return s.replace("\\", "\\\\").replace(";", "\\;").replace(",", "\\,").replace("\n", "\\n");
}

static String toUtc(LocalDateTime t) {
    return t.atZone(STOCKHOLM).withZoneSameInstant(ZoneOffset.UTC).format(UTC);
}

static String toIcs(List<Event> events) {
    var sb = new StringBuilder();
    sb.append("BEGIN:VCALENDAR\r\nVERSION:2.0\r\nPRODID:-//Min kalender//SV\r\n");
    for (Event e : events) {
        sb.append("BEGIN:VEVENT\r\n");
        sb.append("UID:").append(UUID.randomUUID()).append("@exempel.se\r\n");
        sb.append("DTSTAMP:").append(toUtc(LocalDateTime.now())).append("\r\n");
        sb.append("DTSTART:").append(toUtc(e.start())).append("\r\n");
        sb.append("DTEND:").append(toUtc(e.end())).append("\r\n");
        sb.append("SUMMARY:").append(escape(e.summary())).append("\r\n");
        sb.append("DESCRIPTION:").append(escape(e.description())).append("\r\n");
        sb.append("LOCATION:").append(escape(e.location())).append("\r\n");
        sb.append("END:VEVENT\r\n");
    }
    sb.append("END:VCALENDAR\r\n");
    return sb.toString();
}
```

`UID` måste vara unikt per händelse, och kalenderprogram kräver `DTSTAMP`. Utan dem vägrar en del program importera filen.

Nu skapar vi julen:

```java
int year = 2026;
var events = List.of(
    new Event("Julafton", "Fira julafton med familj och vänner!", "Ditt hem",
        LocalDateTime.of(year, 12, 24, 15, 0), LocalDateTime.of(year, 12, 24, 23, 59)),
    new Event("Juldagen", "Sov länge, sedan rester, och sen mer rester", "Soffan",
        LocalDateTime.of(year, 12, 25, 10, 0), LocalDateTime.of(year, 12, 25, 20, 0)));

Files.writeString(Path.of("jul.ics"), toIcs(events));
System.out.println("En ICS-fil för jul har skapats!");
```

Början av filen ser ut så här (`UID` och `DTSTAMP` blir olika varje gång):

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Min kalender//SV
BEGIN:VEVENT
UID:<unikt id>@exempel.se
DTSTAMP:<tidpunkt>
DTSTART:20261224T140000Z
DTEND:20261224T225900Z
SUMMARY:Julafton
DESCRIPTION:Fira julafton med familj och vänner!
LOCATION:Ditt hem
END:VEVENT
```

Julafton klockan 15:00 svensk tid blir `14:00Z` i UTC. Kalenderprogrammet räknar tillbaka till din tidszon när du importerar filen.

## Läsa en ICS-fil

Att läsa är att gå igenom raderna och samla ihop nyckel och värde för varje `VEVENT`:

```java
static List<Event> parse(List<String> lines) {
    var events = new ArrayList<Event>();
    Map<String, String> cur = null;
    for (String line : lines) {
        if (line.equals("BEGIN:VEVENT")) {
            cur = new HashMap<>();
        } else if (line.equals("END:VEVENT") && cur != null) {
            events.add(new Event(
                cur.get("SUMMARY"),
                cur.getOrDefault("DESCRIPTION", ""),
                cur.getOrDefault("LOCATION", ""),
                fromUtc(cur.get("DTSTART")),
                fromUtc(cur.get("DTEND"))));
            cur = null;
        } else if (cur != null) {
            int i = line.indexOf(':');
            if (i > 0) cur.put(line.substring(0, i), unescape(line.substring(i + 1)));
        }
    }
    return events;
}

static LocalDateTime fromUtc(String s) {
    return LocalDateTime.parse(s, UTC.withZone(ZoneOffset.UTC))
        .atZone(ZoneOffset.UTC).withZoneSameInstant(STOCKHOLM).toLocalDateTime();
}

static String unescape(String s) {
    return s.replace("\\n", "\n").replace("\\,", ",").replace("\\;", ";").replace("\\\\", "\\");
}
```

```java
for (Event e : parse(Files.readAllLines(Path.of("jul.ics"))))
    System.out.println(e.summary() + " " + e.start() + " -> " + e.end());
```

Utskrift:

```text
Julafton 2026-12-24T15:00 -> 2026-12-24T23:59
Juldagen 2026-12-25T10:00 -> 2026-12-25T20:00
```

## Begränsningar

- Vår läsare är förenklad. Riktiga ICS-filer kan ha långa rader som är "vikta" (en fortsättningsrad börjar med mellanslag), parametrar som `DTSTART;TZID=...` och återkommande händelser (`RRULE`). Möter du sådana filer behöver du ett färdigt bibliotek. Vi har inte kontrollerat något sådant här.
- ICS lagrar kalenderhändelser, inget mer.

## Användningsområden

- Anpassade kalendrar för fester, möten och semesterplanering.
- Import och export mellan kalenderprogram.

## Termtabell

- **ICS (iCalendar):** filformat för att lagra och dela kalenderhändelser mellan program.
- **UTC:** världstid utan tidszon och sommartid, bra att lagra tider i.

Skapa en händelse och öppna filen i din egen kalender. Dyker den upp? Hur coolt som helst!

## Obligatorisk Dad-joke

Varför var julkalendern orolig?

För att den bara hade 24 öppningar!
