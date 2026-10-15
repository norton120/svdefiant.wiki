Internet uplink + onboard LAN.

## Internet stack

### Starlink

- **Starlink Gen 3 Standard** (flat dish)
- **Starlink Plug** connector — no SPX adapter

### PoE injection

- 12V→56V PoE injector for the dish (specific model redacted)

### Router
`redacted`

### Power conditioning (upstream of Starlink + router)

- **Victron Orion-Tr 12/12-18 isolated DC-DC converter** — replaced an unstable DROK converter that was previously in this slot.

### Wiring topology

```
Battery → 20A fuse → 12 AWG → Orion-Tr 12/12-18
                                  ├─→ 5A fuse → Router
                                  └─→ 10A fuse → PoE injector → Starlink dish
```

### Cable runs

- 3 × Cat6 from cabin to transom (Starlink, AIS, spare)
- Sealed with silicone at the transom gland

## LAN

- **Switch** at the nav desk
- Key services:
  - ✅ boatflix (Jellyfin server + samba NAS) 
  - ✅ salonviewscreen (MPD/myMPD, Jellyfin client)
  - ✅ openplotter (Signal K, the boat's data hub)
  - ✅ Venus OS Pi (Victron solar/wind/DC-DC)
  - ✅ 4 × ESP32 sensor nodes (battery BMSes, fuel) on WiFi
  - ~~homeassistant~~ (retired 2026-10-14)
  - [ ] NUT server (switches for other services)
  - [ ] Ironclaw isolated 

## Cross-refs

- Nav-desk hardware: [[Nav]] / [[Interior]]
- Media stack: [[Entertainment]]
- Boat data / sensors: [[Vessel-Management-System]]
