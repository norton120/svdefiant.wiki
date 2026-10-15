The Vessel Management System (VMS) is the umbrella term for the Pi-based hardware/software stack that monitors Defiant's systems. **Signal K on the OpenPlotter Pi is the single source of truth for boat data.** Victron gear reports in through a Venus OS Pi, and ESP32 sensor nodes report in directly.

> [!NOTE]
> **Home Assistant was retired on 2026-10-14**, after its Pi4 died. It was not restored and is not being run in parallel: everything it did is moving to OpenPlotter / Signal K. See [[Home-Assistant]] for what it used to do and what has or hasn't been replaced yet.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/843ccdfa-a1ed-45bf-952e-8fe42877e1d8" />

**The stack assembled in the nav desk** (photo predates the HA retirement)

## Hosts

### OpenPlotter Pi (Pi 5 + MacArthur HAT)

The data plane and the navigation plane. See [[Nav]] for AIS / N2K / autopilot wiring.

- **Signal K** server. All boat data lands here.
- **AvNav** chartplotter. It also has a custom **Power** dashboard page (see [Displays](#displays)).
- **KIP** and **Node-RED** (via `signalk-node-red`) are installed for future dashboards and logic.
- Mirrors the chartplotter view to the helm tablet.

A **warm standby** is planned as a replica of this Pi. Data feeds are designed so that both Pis can receive them at once (see below).

### Venus OS Pi (Pi 5)

The solar / charging plane. A Raspberry Pi 5 running Victron Venus OS, with the charging sources **wired directly** to it. Victron Bluetooth (Instant Readout) proved too unreliable.

- 4 × Victron SmartSolar MPPTs: Port Bimini and Starboard Bimini (100/30 each), Port Davits (100/50), Starboard Davits (75/15)
- Victron SmartShunt on the wind generator
- Victron Orion XS 12/12-50A DC-DC charger (engine charging → house bank)

It is powered straight off the battery/solar production bus through a buck converter, and it runs from a read-only disk, so it needs no power management or clean shutdown.

Signal K pulls everything from it over MQTT (TLS), using `signalk-venus-plugin`.

### Victron Cerbo GX

The inverter/charger plane. It holds the MultiPlus and a SmartShunt on the house bank.

- The house-bank SmartShunt is **not** used for state of charge, because it drifts badly over time. Battery state comes from the batteries' own BMSes instead (see below).
- It is **not yet connected to Signal K**. The Venus plugin talks to only one Venus device, and that is the Pi 5. Shore-power and MultiPlus alarm data are therefore currently visible only on the Cerbo itself.

### ESP32 sensor nodes

Four ESP32s running [ESPHome](https://esphome.io). Firmware and config are in [`norton120/defiant-analogs`](https://github.com/norton120/defiant-analogs).

| Node | Reads |
|---|---|
| `defiant-analogs` | Diesel fuel sender (see [[Fuel-Level-Sensors]]) |
| `defiant-bms-bank1` | Battery cluster I: 3 WattCycle BMSes over BLE |
| `defiant-bms-bank2` | Battery cluster II: 3 WattCycle BMSes over BLE |
| `defiant-bms-bank3` | Battery cluster III: 3 WattCycle BMSes over BLE |

Each BMS node talks to exactly its 3 batteries. Three simultaneous BLE connections is the reliable ceiling for one ESP32 radio, and it lines up with the 3 × 3 cluster layout (see [[Interior]]).

The nodes push readings straight to Signal K as **UDP broadcast** deltas, using a small custom ESPHome component (`components/signalk`). Because it is a broadcast, every Signal K server on the LAN gets the same feed with no per-server config, including the future standby.

### Agent Pi

Hosts the onboard AI agent. Its Home Assistant access went away with HA, and Signal K access is not wired up yet.

## Data flow

```
NMEA 2000 / NMEA 0183 / GPS / AIS ─────────────────────┐
                                                       │
MPPTs ×4, wind SmartShunt, DC-DC ─→ Venus OS Pi ─ MQTT ─┤
                                                       ▼
ESP32 nodes (9 BMSes, fuel) ── UDP broadcast ──→  Signal K (OpenPlotter)
                                                       │
                                                       ▼
                                          AvNav (helm tablet, nav desk)
```

## Signal K paths

Battery keys: `bank1a` `bank1b` `bank1c` `bank2a` `bank2b` `bank2c` `bank3-1` `bank3-2` `bank3-3`. Cluster III's physical A/B/C order isn't mapped yet, so its batteries are numbered.

| Path | What |
|---|---|
| `electrical.batteries.<key>.capacity.stateOfCharge` | Battery SoC (ratio 0–1) |
| `electrical.batteries.<key>.current` / `.power` / `.voltage` | A / W / V. Positive = charging |
| `electrical.batteries.<key>.bmsProblemCode` | Raw BMS status/problem code (0 = nothing set) |
| `electrical.solar.<name>.*` | Per-MPPT panel power, yield, charge state. `<name>` is `portBimini`, `portDavits`, `starboardBimini` or `starboardDavits` |
| `electrical.venus.totalPanelPower` | Total solar watts |
| `electrical.dcsource.<id>.*` | Wind generator (via its SmartShunt) |
| `electrical.alternator.<id>.*` | DC-DC charger (engine → house bank): power, current, input, charging mode |
| `tanks.fuel.0.currentLevel` | Diesel level (ratio 0–1) |

Readings go to `null` when a device stops reporting, so stale values never linger on screen.

### Alarms

Faults are raised as standard Signal K notifications. Each fault must persist for 60 s before it is raised, so brief glitches don't trigger it. Notifications clear automatically when the fault clears.

| Notification | Raised when |
|---|---|
| `notifications.electrical.batteries.<key>.bmsFault` | The BMS reports a problem code with a fault bit set. The code is included in the message. |
| `notifications.electrical.batteries.<key>.notReporting` | No reading from that battery |
| `notifications.tanks.fuel.0.senderFault` | The fuel sender reads out of range (open circuit, short, or chafed wire) |

The BMS problem-code bits aren't documented by the manufacturer. Two of them (`0x0400`, `0x0100`) show up on healthy batteries sitting at 100%, so they are treated as "full" status flags and don't raise an alarm. Any other bit does. The raw code is always visible at `bmsProblemCode`.

### Battery wall

The whole-bank ("battery wall") figure is the **mean SoC and summed power of the 9 BMSes**. It is computed by the AvNav Power widget and is not yet published back into Signal K as its own path.

## Displays

AvNav has a **Power** page on dashboard page 4, in layout `user.defiant`. It shows:

- **Battery wall**: SoC %, total charge (▲) / discharge (▼) watts, and a warning if fewer than 9 batteries are reporting.
- **Each battery**: SoC % and charge/discharge watts.
- **Solar**: total watts, port vs. starboard watts and which side is ahead (to know when to move the boom), plus each MPPT by name.
- **DC/DC (engine)**: charging watts and mode (`off` when the engine isn't running).
- **Fuel**: %.

To use it on a device, open AvNav, go to **Settings → Layout → `user.defiant`** and tap dashboard page **4**. The layout is chosen per browser. The widget source is in `defiant-analogs/openplotter/avnav/`.

## Not yet replaced (was in Home Assistant)

- **Operational state**: location name, mode (underway / anchored / docked …), destination and ETA. The `defiant state` CLI falls back to its local cache.
- **Auto mode detection**: shore power → docked, sustained SoG → underway.
- **Cerbo data**: MultiPlus and shore power, as above.
- **Per-Pi health metrics**: see [[Pi-Monitoring]].
- **Propane level**: the Mopeka sensor was read by HA over BLE.
- **Engine monitoring** (running, temp, oil pressure, RPM) is planned as a separate ESP32 project. Until then, DC-DC belt health is checked by eye.

## Cross-refs

- What HA used to do: [[Home-Assistant]]
- Navigation hardware (AIS, N2K, autopilot, OpenPlotter): [[Nav]]
- Network architecture: [[Connectivity]]
- Batteries, charging, Victron details: [[Electrical]]
