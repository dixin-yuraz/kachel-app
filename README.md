# Kachel Bediening

Een eigen app om de VEVOR-dieselkachel (2 kW, Bluetooth-naam `BYD-…`) te bedienen vanaf de telefoon.

## Functies
- Kachel aan/uit
- Temperatuurmodus (8–36 °C) of standmodus (1–10)
- Status: binnentemperatuur, accuspanning, temperatuur van de kachel, hoogte, foutcode
- Twee wekkers op het hoofdscherm, met per wekker een temperatuur en een "uit na"-tijd

## Gebruik op de iPhone
1. Installeer **Bluefy** uit de App Store (Safari ondersteunt geen Bluetooth voor websites).
2. Open het webadres van deze app in Bluefy.
3. Tik op **Verbinden** en kies je kachel.

De wekkers werken alleen zolang de app open staat. Leg de telefoon aan de lader met de app open.

## Techniek
Bluetooth: service `FFE0`, kenmerk `FFE1`, 8-byte commando's `AA 55 <wachtwoord> <cmd> <arg> <checksum>`.
Gebaseerd op het openbare werk van [diesel-heater-ble](https://github.com/Spettacolo83/diesel-heater-ble) en [vevor-ble-bridge](https://github.com/bderleta/vevor-ble-bridge).
