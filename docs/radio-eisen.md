# Eisen Android-radio voor de camper

## Doel
Een Android-radio (autoradio met scherm, van AliExpress) voor in de bus/camper. Hij moet:

1. **De dieselkachel bedienen** (VEVOR 2 kW, Bluetooth-naam `BYD-546C500001C3`) via een eigen app.
2. **Bij elke start van de bus automatisch de volgende wekker in de kachel zetten.** De kachel kan zelf maar één timer onthouden, dus de radio wisselt tussen een ochtend- en een middagwekker.
3. **Een eigen, nieuwe interface krijgen** (eigen startscherm/launcher), gebouwd met Claude Code.

## Harde eisen (moet)

| Eis | Waarom | Hoe te controleren |
|---|---|---|
| **Bluetooth Low Energy (BLE) beschikbaar voor apps** | De kachel praat via BLE. Veel goedkope radio's hebben een eigen Bluetooth-module die alleen bellen/muziek doet en níet bruikbaar is voor apps. | Vraag de verkoper: *"Can third-party apps use Bluetooth Low Energy (BLE) through the standard Android Bluetooth API?"* Zoek naar "Android native Bluetooth" of "BLE supported". Na ontvangst testen met de app **nRF Connect**: de kachel `BYD-…` moet in de scanlijst verschijnen. |
| **Android 10 of nieuwer** | Nodig voor moderne Bluetooth-rechten en apps. | Specificaties / Instellingen → Over. |
| **Zelf APK's kunnen installeren** | De kachel-app en de nieuwe interface installeer ik zelf. | "Onbekende bronnen" toestaan moet kunnen. |
| **Ontwikkelaarsopties en USB-debugging (ADB)** | Nodig om apps te testen en te installeren vanaf de laptop. | Instellingen → Over → 7× tikken op buildnummer. |
| **Eigen launcher als standaard instellen** | Voor de nieuwe interface (eigen startscherm). | Bij sommige radio's zit de fabrieks-launcher vast. Vraag: *"Can I set a third-party launcher as default home app?"* |
| **Apps automatisch starten bij opstarten** | De kachel-app moet bij het starten van de bus vanzelf de wekker zetten. | Het `BOOT_COMPLETED`-signaal moet werken, of de radio heeft een instelling "app starten na opstarten". |
| **Werkt op ACC (contactslot)** | De radio gaat aan en uit met het contact; daarop baseert de app het wisselen van de wekker. | Standaard bij autoradio's. |

## Sterk gewenst

| Eis | Waarom |
|---|---|
| Minimaal **4 GB RAM / 64 GB opslag** | Vlot met een eigen interface, navigatie en muziek tegelijk. |
| **Wifi + 4G (simkaart)** | Updates en online radio, en later misschien de kachel op afstand bedienen. |
| **Snel opstarten / slaapstand** in plaats van volledig uitzetten | Sneller klaar na het starten. Let op: dan komt er geen `BOOT_COMPLETED`, en moet de app op "scherm aan" of "ACC aan" reageren. |
| **Google Play Store** aanwezig | Handig voor gewone apps (Spotify, navigatie). |
| **Fysieke knoppen of stuurwielbediening** | Bedienen tijdens het rijden. |
| Schermmaat passend bij de bus (1-DIN, 2-DIN of model-specifiek frame) | Inbouw. |

## Niet nodig / vermijden
- Radio's met **alleen een eigen Bluetooth-module** (bijv. "FSC-BT", "BT-module for calls only") zonder BLE voor apps.
- Zeer oude Android-versies (8 of 9), vaak met misleidende specificaties ("Android 13" die eigenlijk Android 10 is).
- Root is **niet nodig**: een eigen launcher en de kachel-app werken zonder root.

## Vragen voor de verkoper (in het Engels, kopiëren en plakken)
1. Does this unit support Bluetooth Low Energy (BLE) for third-party apps via the standard Android Bluetooth API, or only a separate module for calls and music?
2. What is the real Android version, RAM and storage?
3. Can I set a third-party launcher as the default home screen?
4. Can apps start automatically after power on (ACC on)? Does it fully boot or resume from sleep?
5. Are Developer options and USB debugging (ADB) available?

## Eerste test na ontvangst
1. Installeer **nRF Connect** (Play Store of APK) en scan: verschijnt `BYD-546C500001C3`? Zo niet, dan is de radio ongeschikt.
2. Verbind in nRF Connect met de kachel: dienst `FFE0` met kenmerk `FFE1` moet zichtbaar zijn.
3. Zet de radio uit en aan via het contact en kijk of een testapp vanzelf start.

## Technische gegevens kachel (voor de app)
- Bluetooth: dienst `0000ffe0-0000-1000-8000-00805f9b34fb`, kenmerk `0000ffe1-…` (schrijven + meldingen).
- Commando: 8 bytes `AA 55 <pin/100> <pin%100> <cmd> <arg lo> <arg hi> <som van bytes 2-6 mod 256>`, pin standaard `1234`.
- Antwoord: 48 bytes, XOR met de sleutel `"password"` (8 bytes, herhalend), daarna header `AA 66` (AA66 versleuteld).

| cmd | Functie | Argument |
|---|---|---|
| 1 | Status opvragen | 0 |
| 2 | Modus | 1 = stand, 2 = temperatuur |
| 3 | Aan/uit | 1 / 0 |
| 4 | Stand of temperatuur | 1–10 / 8–36 |
| 10 | Klok kachel zetten | minuten sinds middernacht |
| 11 | Timer starttijd | minuten sinds middernacht |
| 12 | Timer duur | minuten |
| 13 | Timer aan/uit | 1 / 0 |

Ontcijferde statusbytes: 3 = aan, 5 = stap (0 stand-by, 1 zelftest, 2 ontsteken, 3 brandt, 4 afkoelen), 6–7 = hoogte ×10 (big-endian), 8 = modus, 9 = ingestelde temp, 10 = stand, 11–12 = spanning ×10, 13–14 = kacheltemp, 19–20 = klok kachel, 21–25 = timer (start, duur, aan), 31 = auto start/stop, 32–33 = binnentemp ×10, 35 = foutcode.

> **Nog te testen:** de commando's 10–13 (klok en timer) komen uit de code van de officiële app, maar zijn nog niet bevestigd op deze kachel. De starttijd die we uitlazen (06:35) kwam niet overeen met wat de oude app liet zien (15:50). Eerst testen met de proef: timer zetten in de oude app en vergelijken wat de kachel terugstuurt.

## Wekker-logica (wisselen bij start)
- Twee wekkers: **ochtend** en **middag**, elk met starttijd, duur en temperatuur.
- Bij het opstarten van de radio: verbinden, klok gelijkzetten (cmd 10), de **eerstvolgende** wekker in de kachel zetten (cmd 11, 12, 13), en daarna de verbinding weer verbreken zodat de telefoon ook kan verbinden.

## Bestaande code
- Webapp (werkt al: verbinden, aan/uit, temperatuur, stand, status): `https://github.com/dixin-yuraz/kachel-app`
- Bronnen protocol: [zenfortv/diesel-heater-ble](https://github.com/zenfortv/diesel-heater-ble), [Spettacolo83/homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater), [bderleta/vevor-ble-bridge](https://github.com/bderleta/vevor-ble-bridge)
