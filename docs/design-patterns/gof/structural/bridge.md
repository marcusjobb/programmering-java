---
title: Bridge
description: "Har du två hierarkier som beror på varandra växer antalet klasser explosivt om varje kombination blir en egen klass. Bridge separerar hierarkierna."
parent: "Strukturmönster (Structural)"
nav_order: 20
---

# Bridge

## Problemet

Har du två hierarkier som är beroende av varandra (till exempel olika fjärrkontroller × olika apparater) växer antalet klasser explosivt om du försöker representera varje kombination som en egen klass: `TvRemote`, `RadioRemote`, `TvAdvancedRemote`, `RadioAdvancedRemote`... Bridge separerar de två hierarkierna så de kan variera var för sig.

## Lösningen

```java
interface Device {
    boolean isOn();
    void turnOn();
    void turnOff();
}

class Tv implements Device {
    private boolean on;

    public boolean isOn() { return on; }
    public void turnOn() { on = true; System.out.println("TV: På"); }
    public void turnOff() { on = false; System.out.println("TV: Av"); }
}

class Radio implements Device {
    private boolean on;

    public boolean isOn() { return on; }
    public void turnOn() { on = true; System.out.println("Radio: På"); }
    public void turnOff() { on = false; System.out.println("Radio: Av"); }
}

// Abstraktionen: bryggan till Device, inte till en specifik apparat
abstract class RemoteControl {
    protected final Device device;

    protected RemoteControl(Device device) {
        this.device = device;
    }

    public abstract void togglePower();
}

class BasicRemote extends RemoteControl {
    BasicRemote(Device device) {
        super(device);
    }

    @Override
    public void togglePower() {
        if (device.isOn()) {
            device.turnOff();
        } else {
            device.turnOn();
        }
    }
}
```

```java
RemoteControl remote = new BasicRemote(new Tv());
remote.togglePower();   // TV: På
remote.togglePower();   // TV: Av

RemoteControl radioRemote = new BasicRemote(new Radio());
radioRemote.togglePower();   // Radio: På
```

`RemoteControl` (abstraktionen) och `Device` (implementationen) kan nu utökas var för sig. En ny `SmartRemote` eller en ny `SmartLamp` kräver ingen ändring i den andra hierarkin.

## TL;DR

Bridge håller "vad du gör" (abstraktionen) och "hur det faktiskt utförs" (implementationen) i två separata, oberoende hierarkier i stället för en enda som växer exponentiellt.
