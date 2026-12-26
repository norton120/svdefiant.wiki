## Running Lights (Navigation Lights)

### Mount Specifications

Both bow and stern running light mounts are identical:

- **Plate shape**: Rounded rectangle
- **Plate dimensions**: 4½" × 3½" (width × height)
- **Mounting holes**: 2 holes, 2½" on center spacing

*Measurements taken April 2026 for replacement fabrication.*

### Status

Current mounts need replacement. See issue #73 for tracking.

---

## AIS

**MAIANA** open-source AIS transponder integrated with OpenPlotter.

- **MMSI**: `338554042`
- Class B transponder
- Antenna in transom tube, sealed with silicone (2026-04)

## Autopilot

- **Raymarine p70R** display + **SmartPilot X-10 course computer** (SeaTalk NG / NMEA 2000). Not an Evolution system: there is no EV-1/EV-2 sensor core.
- **Heading sensor:** Raymarine **fluxgate compass** (black dome on square bracket), bulkhead-mounted low in the head, opposite the mast, with a Raymarine "COMPASS AREA" warning label above it. Raymarine designs this unit for below-deck bulkhead mounting, as close as possible to the boat's pitch/roll centre, with the Raymarine logo facing the bow. Keep magnetic items and current-carrying wiring away from it.
- Autopilot remote: pending (open issue)

## Compass

- **Ritchie SP5** binnacle compass

## OpenPlotter setup

- **Hardware**: Raspberry Pi 5, MacArthur HAT
- **Storage**: 128 GB Raspberry Pi USB Flash Drive (power-loss resilient — replaces SD card after corruption)

### MAIANA AIS (NMEA 0183 over UART)

- Connection: **UART0 → ttyAMA0** (NOT ttyAMA10 — that's the Pi 5 debug UART)
- Baud: **38400**
- Cable: RJ45 to MAIANA antenna unit, ~25 ft Cat6, T568B
  - Pin 1 (Orange/White) = 12V
  - Pin 2 = TX
  - Pin 3 = RX
  - Pin 4 = GND
  - Pin 8 = GND
- Power: HAT supplies 12V to MAIANA via RJ45
- Signal K: Serial app → enable UART0 → reboot → ttyAMA0 alias `maiana`, NMEA 0183, 38400 baud → Connections tab → Add to Signal K → AUTO

### Signal K as the boat's data hub

Since Home Assistant was retired (2026-10-14), Signal K on this Pi is the single source of truth for all boat data, not just navigation. Victron charging data arrives from the Venus OS Pi via `signalk-venus-plugin`. Battery BMS and fuel data arrive as UDP broadcast deltas from the ESP32 nodes. AvNav has a **Power** dashboard page. See [[Vessel-Management-System]].

The old `signalk-mqtt-home-assistant` plugin (which published position/SoG/COG to HA's MQTT broker) is disabled.

### NMEA 2000 (CAN bus via MacArthur HAT)

- Driver: **MCP251xfd** (NOT MCP2515)
- Interface: **SPI0 CE1**
- Oscillator: **20 MHz** (20000000)
- Interrupt: **GPIO 25**
- Backbone wiring: CAN H, CAN L, GND only (skip 12V if backbone is separately powered); 3A fuse on backbone power
- Verify: `ip link show can0` should show UP

## MFD / Plotter

- **B&G Vulcan 7** chartplotter / MFD (2019)
- 2 × **B&G Triton** instrument displays (2019)
- B&G wind transducer with NMEA 2000 cable (installed during 2019 mast unstep)
- B&G screens / radar wiring pending (open issue)
- B&G dedicated fuse block pending (open issue)

## Helm tablet

Daylight-readable Android tablet at the helm, mirroring OpenPlotter over the local network. ~1300 nits sustained, IP68. _Specific tablet model and remote-viewer details redacted._

## Radar

- **Furuno 1715**, 36 nm range

## Depth

- Depthfinder working (Airmar through-hull transducer, replaced since original listing)
- Specific model ❓

## VHF

- **Uniden 525** fixed-mount at the nav station
- West Marine handheld VHF (backup — see [[Safety]])

## Power requirements

| Device | Continuous draw | Fuse | Wire |
|---|---|---|---|
| Furuno 1715 | ~3A (~35W) | 10A | 14 AWG |
| B&G Vulcan 7 | ~3A | 10A | 14 AWG |
| B&G Triton (×2) | ~1.5–2A each | 5–7A | 16 AWG |

Total ~10–11A continuous. **Previous owner had 30A fuses on 12/2 — fire hazard.** Replace per spec.

## Charts

### AvNav: offline NOAA ENC charts (since 2026-12-26)

AvNav draws **offline NOAA ENC vector charts** itself, using the **ochartsng** plugin. It needs no internet, and it's faster and clearer than the old online source.

- **Chart sets:** `NOAA_ENC_07CGD`, `NOAA_ENC_05CGD` and `NOAA_ENC_01CGD`, one per Coast Guard district:
  - **District 7:** SC to the Keys, Florida's Gulf coast to about 84°W, and Puerto Rico
  - **District 5:** NJ to NC
  - **District 1:** NY and New England to the Canadian border
- **Source:** `https://charts.noaa.gov/ENCs/<NN>CGD_ENCs.zip`. NOAA rebuilds these daily.
- **Loading:** `/home/pi/enc-load.sh` downloads the districts south first and drops each zip into AvNav's import folder, `/home/pi/avnav/data/import/`. The importer converts them with the ochartsng S57 converter at nice 19, about 8 minutes per district on the Pi 5.
  - Converted charts are written to `/home/pi/avnav/data/ochartsng/charts/`.
  - The loader logs to `/home/pi/enc-load.log`.
  - The original zips are kept in `~/Documents/Charts/ENC/noaa-cgd-2026-12-26/`.
- **Updating:** re-run the loader before a big leg (agent skill `update-charts`). The importer sees the changed zip and reconverts it.
- **Overlays:** the waypoints and all five Bob423 tracks are in the default overlay config, `/home/pi/avnav/data/charts/int@default.cfg`, so they appear on every chart. Gotcha: each overlay entry needs `"server": true`, or the AvNav client greys it out. The waypoints entry also needs `"icons": "/overlays/waypoints-icons.zip"`, or it doesn't draw. Fixed 2026-12-26.

### Online chart sources: disabled on purpose

- The **MapProxy plugin** is disabled (`<system-mapproxy enabled="False"/>` in `avnav_server.xml`). It used to stream NOAA ENC tiles from `gis.charttools.noaa.gov` and saved tiles only for areas seeded in advance.
  - On 2026-12-26 a 4-minute internet drop just west of Charleston, outside the seeded Santee–Charleston area, blanked the charts on every client.
  - The policy now: offline charts only. If they break, the screen goes blank while there's still internet to fix it.
- The **OpenStreetMap online chart** is disabled. Its file was renamed to `charts/osm-online.xml.disabled-20261226-114057`.
- **Backups:** `avnav_server.xml.bak-20261226-114057-offline-charts` and `charts/int@default.cfg.bak-20261226-114057`. The old MapProxy tile cache (about 741 MB) is still in `/home/pi/avnav/data/mapproxy/cache_data/`.
- **To undo:** turn the `system-mapproxy` plugin back on from AvNav's server/status page, or with the live config API (`request=api&type=config&command=setConfig&handlerId=<PluginHandler id>&child=system-mapproxy&_json={"enabled":true}`).

### Older notes

- NOAA ENC vector charts via the OpenCPN Chart Downloader plugin. Priority regions: US4MD (Chesapeake MD), US4VA (Chesapeake VA), then US4DE / US4NJ / US4NY northbound. Older NOAA Region 03/04/06 ENC downloads (Apr 2026) are in `~/Documents/Charts/ENC/`.

## Networking / nav-desk Pis

- 3 × Cat6 runs from cabin to transom (Starlink, AIS, spare)
- Network switch installed at nav desk
- Pis at nav desk: NAS, manager, Jellyfin clients (see [[Entertainment]] for media stack details)
- 5V rail at nav desk for Pis
- Anchor alarm running on Pi cluster
- OpenPlotter Pi 5 mirrors to the helm tablet over the local network

## Internet stack

Summary — full detail on [[Connectivity]]:

- Starlink Gen 3 Standard (flat dish, Starlink Plug connector, no SPX adapter)
- 12V→56V PoE injector for the dish (specific model redacted)
- Cellular-capable router (specific model redacted — see [[Connectivity]])
- **Victron Orion-Tr 12/12-18 isolated DC-DC** upstream of both — replaced an unstable DROK converter

## Open Items

- Wire B&G screens + radar
- ~~Connect MPPTs to Cerbo via VE.Direct~~. Done differently: the MPPTs are wired to a dedicated Venus OS Pi, because BLE Instant Readout was unreliable (see [[Vessel-Management-System]])
- Autopilot remote
- B&G fuse block
- Replace running light mounts (see above)

## Parts list

_To populate._
