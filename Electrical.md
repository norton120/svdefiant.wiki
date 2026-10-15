## House Bank
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a02955ac-7cd6-4481-84a6-ff8196ecc52a" />

LiFePO₄ across 10 × 12V WattCycle 100Ah bluetooth (internal BMS) batteries.
9 are in the main house bank, one is dedicated to the Electroscan macerator ("electropooster").

Three different capacity numbers are all valid for different things:

- **House bank nominal**: ~10.8 kWh (9 × 100Ah × 12V)
- **Total system nominal**: ~12 kWh (includes the 10th battery dedicated to the Electroscan)
- **Actual realized**: ~11.5 kWh per BMSes when fully charged — not all batteries reach a true 100Ah. This is the right figure for power-budget math (see [[Jimmy-Shower]]).

- Main house bank is in starboard salon (relocated from lazarette — see [[Interior]] for rationale & layout)
- Main house battery box is King StarBoard

### Monitoring

Each battery's own BMS is the source of truth. Three ESP32s (one per 3-battery cluster) read the BMSes over Bluetooth and push state of charge, current, power and voltage to Signal K. The whole-bank figure is the mean SoC and summed power of the 9. BMS faults and batteries that stop reporting raise Signal K alarms. The Cerbo's house-bank SmartShunt is **not** used for SoC, because it drifts badly over time. See [[Vessel-Management-System]].

## Engine Electrical

A single AGM starter battery in a battery box under the engine bed (Interstate 27M-XHD, 100Ah).

## Charging System

### Balmar Alternator Install (Failed)

**Installed 2026-05-13** — **Removed same day**

- **Balmar 120A** with **MC-618 regulator** (upgrade from MC-614)
- Serpentine belt conversion on the Yanmar 4JH2E
- **Issue**: MC-618 regulator was DOA (dead on arrival). Balmar tech support instructed RMA.
- **Action**: Removed alternator, shunt, and regulator. Returning to stock alternator.

### Stock Alternator Reinstall (In Progress)

**Reinstall planned 2026-05-14** — **Photo taken 2026-05-15**

Engine electrical bay, May 15 2026 — stock alternator reinstall underway.

- Return to OEM alternator (Yanmar 4JH2E stock unit)
- Required mods:
  - **Sleeve fabrication** — alternator mount needs to sit in a sleeve to align properly
  - **Wire harness connector replacement** — original connector damaged/unsuitable
- SG200 SmartShunt installation deferred pending alternator decision
- **May 15**: Stock alternator reinstall underway

### Battery Monitoring — SG200 SmartShunt (Deferred)

**Order placed 2026-05-13** — **Installation pending**

- **SG200 Battery Monitor Kit** (Balmar)
  - SmartShunt: 350A continuous, 12V-48V compatible
  - Color Display (2.0625" cutout, IP65 front-rated)
  - Bluetooth Gateway (SG2-0300) for mobile app access
  - SmartLink network supports up to 32 devices
- **Status**: Parts ordered, installation deferred until charging system finalized

## Solar, wind and DC-DC

- **4 × Victron SmartSolar MPPTs**, one per panel group. They stay in the lazarette near the panels.
  - Port Bimini: 100/30
  - Starboard Bimini: 100/30
  - Port Davits: 100/50
  - Starboard Davits: 75/15
- **Wind generator**, metered by a Victron SmartShunt.
- **Victron Orion XS 12/12-50A** DC-DC charger ("Engine to House Bank"), feeding the house bank from engine charging.

All of these are wired to a dedicated **Venus OS Pi**, because Bluetooth Instant Readout was unreliable. Their production data flows into Signal K, and the AvNav Power page shows port vs. starboard solar output side by side.

## Inverter/Charger
