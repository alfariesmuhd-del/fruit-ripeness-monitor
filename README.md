# Fruit ripeness monitor

https://alfariesmuhd-del.github.io/fruit-ripeness-monitor/

3D model and simulation of a four-slot fruit ripeness monitor built into a shoe-box-size case (33 × 20 × 12 cm). A Raspberry Pi 4 is the master and an Arduino Uno is the slave. It sorts fruit into four stages: Unripe, Starting to ripen, Ripe and Overripe.

## Run it

Open `index.html` in a browser. It needs an internet connection the first time, to load three.js.

- **Simulation:** watch four bananas ripen, change the box temperature and speed, or replace a fruit.
- **Wiring:** step through all 29 connections.

## Hardware

| Part | Connects to |
|---|---|
| Raspberry Pi 4 | Uno by USB (power and serial data) |
| TCA9548A multiplexer | Uno A4 (SDA), A5 (SCL) |
| 4 × TCS34725 colour sensors | Multiplexer channels 0 to 3 |
| MQ-3 gas sensor | Uno A0 |
| DHT22 | Uno pin 2 |

## How the simulation decides

| Stage | Rule |
|---|---|
| Unripe | Hue above 82° |
| Starting to ripen | Hue above 56°, up to 82° |
| Ripe | Hue 56° or below, brightness 66% or more |
| Overripe | Hue 56° or below, brightness under 66% |

A gas reading above 300 raises the box alarm.

The readings are simulated, not measured. The model assumes a green banana turns overripe in about 8 days at 25 °C and that ripening doubles in speed for every 10 °C. Set real thresholds from your own tests.

This repository holds the model and simulation only. It does not include Arduino or Raspberry Pi code.
