> [!IMPORTANT]
> **Retired 2026-10-14.** The Home Assistant Pi died and was not restored. Defiant now runs on **Signal K / OpenPlotter** alone, and the planned warm standby is an OpenPlotter replica, not an HA one. For the current setup, see [[Vessel-Management-System]].

This page records what HA used to do, and where each job went.

## What HA did → where it went

| HA job | Now |
|---|---|
| Central data store for sensors | **Signal K** on the OpenPlotter Pi |
| Mosquitto MQTT broker for ESPHome / Victron / Signal K | Gone. ESP32s push straight to Signal K over UDP, and Victron data comes from the Venus OS Pi over MQTT |
| ESPHome API client for the fuel sender | ESP32 → Signal K directly (see [[Fuel-Level-Sensors]]) |
| Battery BMS data via the `bms_ble` integration and BLE proxies | 3 dedicated ESP32 BMS readers → Signal K |
| Victron MPPT data (BLE Instant Readout, never reliable) | MPPTs wired to the Venus OS Pi → Signal K |
| Victron Cerbo (MultiPlus, house-bank SmartShunt) via MQTT | ⏳ Not yet connected to Signal K. The house-bank shunt is no longer used for SoC anyway (it drifts); battery state comes from the BMSes |
| LCARS dashboards (cb-lcars) | AvNav **Power** page (see [[Vessel-Management-System]] § Displays) |
| Operational state: `defiant_*` helpers (location, mode, destination, ETA) | ⏳ Not replaced. The `defiant state` CLI uses its local cache only |
| Automations: shore power → docked, SoG → underway, position sync | ⏳ Not replaced |
| Per-Pi health metrics (`rpi-mqtt-monitor`) | ⏳ Broken. Its broker was on the HA Pi (see [[Pi-Monitoring]]) |
| Propane level (Mopeka BLE) | ⏳ Not currently monitored |
| BLE sensors (Lithium Core, etc.) | Dropped |

The old HA setup scripts are kept for reference, not use, in [`scripts/ha_setup/`](https://github.com/norton120/svdefiant/tree/main/scripts/ha_setup) in the refit repo.

## Ideas carried over

These were HA-era plans that still apply under Signal K:

- **Per-circuit current monitoring**: ACS758 / ACS770 hall-effect sensors, with ADS1115 ADCs feeding an ESP32. These would now push to Signal K the same way the BMS nodes do. See [[Electrical]].
- **Wired ESP32 (W5500 Ethernet)** for spots where WiFi is unreliable.
- **Water flow** sensing for rainwater catchment and tank fills (see [[Plumbing]]).
- **Engine ESP32**: running, temp, oil pressure, RPM.

## Cross-refs

- Current architecture: [[Vessel-Management-System]]
- Network: [[Connectivity]]
