*Design plans for V2 of the [[Jimmy-Shower]] water heater: a single-tank, in-tank-element unit used for both the shower and the sinks.*

> [!NOTE]
> Status: **rev E, stock parts + simple welds** (2026-12-24), on branch `jimmy-shower-v2-cad` (PR #143). Each tank is one stock spool between bought caps, with ordinary ½" couplings welded on (3 on the shower, 2 on the sink). Rev D's no-weld port spools were dropped because delivery was about Feb 21–23. The weld sheets are W1–W4 in `cad/jimmy-shower-v2/weld/`. `cad/jimmy-shower-v2/` holds the models, schematics and BOM. CAD files will live in the svdefiant.com repo under `cad/jimmy-shower-v2/`.

## Goals

### Tank unit (core hardware)

- **Fewer parts and no moving parts.** Use one tank with the heating element inside it, like an electric water heater or homebrew kettle element. This replaces V1's recirculating pump and the harvested Eemax tankless unit.
  - It removes the transfer lines, the pump (which can foul), the leak-prone fittings, the inline check valve and the whole recirculation scheme.
- **Serviceable.** Build the tank from **stainless tri-clamp** components so it can be taken apart for cleaning and descaling. This replaces V1's sealed aluminum coolant tank.
- **Minimal, easy welding.** Every tank part is bought ready-made and clamped together. The only welds are ordinary ½" couplings on a stock tube, at ±1/32" positions (rev E, 2026-12-24). Two tapped holes per unit for the cutoff.
- **Smaller footprint.** Without the pump, the transformers and the check valves, the unit should be much more compact than V1.
- **Overheat safety.** V1 has no hardware protection. V2 has a hardware over-temperature cutoff (see Design decisions).
- **Controls decoupled from the tank.** The tank unit has a single Deutsch connector to the control box (pinout under Design decisions). Triggers wire to the control box, not the tank.
  - Different control boxes and triggers can then use the same core hardware, installed in different ways.

### Control box #1: sinks

- Fits in a **single-gang outlet box**.
- LCD or LED display, plus buttons for heat on/off and max temp up/down.
- Display behavior:
  - It always shows the **current water temperature**, except for a few seconds after an up or down press.
  - The **first** press of either button switches the display to the **max temp setting, flashing**.
  - After that, each press raises (up) or lowers (down) the max temp by **1° per press**, stopping at the system min or max.
  - After a few seconds with no presses, the display goes back to current water temperature.
- **Water resistance:** the same as a normal household switch. The box is mounted above and away from the sink.

### Triggers

- **All triggers are signal-level inputs to the control box** (3.3 V GPIO, a few mA). No trigger carries solenoid current.
- **Sinks:** a large momentary foot button made to be stepped on, mounted in the kick plate below the sink, wired to the control box.
- **Shower:** reuse the existing **non-latching air button** (see [[Jimmy-Shower]]). The button, air line and air switch are a **stand-alone unit installed under the tub floor**, and only the signal wires run to the shower's control box. That keeps all wiring away from the tub and shower.

## Deliverables

1. Requirements (this page)
2. Sizing calculations: element wattage against the electrical budget, tank volume against burst temperature drop and reheat time, and pressure and temperature ratings
3. Plumbing and wiring schematics, including the connector pinouts
4. 3D layout of the tank unit and control box (build123d → STEP), checked against datasheet dimensions
5. Bill of materials with verified part numbers and ratings

## Design decisions

### Architecture and controls

- **The tank unit is dumb.** It holds the temp sensor, the element relay, the over-temperature cutoff, the 12 V supply and the solenoid. **All logic lives in the control box**, so there is only one microcontroller.
- **Low-voltage power:** the tank unit has one 120V → 12V supply that powers the solenoid and the control box.
- **Connector:** one **Deutsch DT 6-pin** connector between the tank and the control box. DT has no 5-pin size, so pin 6 is spare.

  | Pin | Function |
  |---|---|
  | 1 | +12 V |
  | 2 | GND |
  | 3 | Element relay drive |
  | 4 | Temp sense |
  | 5 | Solenoid drive |
  | 6 | Spare |

  - **The control box opens the solenoid** with a low-side MOSFET driver (a second Adafruit 5648), using the trigger input.
  - The control cable is **18 AWG** because it carries the solenoid's 1.67 A. At 22 AWG over about 3 m, the drop would be about 0.5 V.
- **On/off:**
  - The whole system is switched at the **breaker**.
  - The control box's **heat on/off** button turns only the element on and off.
  - The foot trigger still releases water with the heat off.
- **Setpoint range:** 70 °F to 125 °F.
- **Temp sensor:** a 2-wire 10 kΩ NTC thermistor.
  - It needs only the one sense pin plus GND.
  - An open sensor reads at the ADC rail and a shorted one reads at ground, so faults are easy to detect.
- **Firmware fault handling:** the heat turns off if the temp sensor reads open, shorted or out of range.
- **Idle shutoff:** once the tank has reached the setpoint, the heat turns off if the trigger hasn't been pressed for **10 minutes**. Every press restarts the timer, and the heat button turns the heat back on.
  - It counts real trigger presses, not temperature drops. The sensor sits about 6.5" above the cold inlet, so a single 3 s burst barely changes its reading.
- **Valve open-time cap:** the firmware closes the solenoid after about 15 s of continuous open. If the microcontroller resets (watchdog), its outputs drop, so the valve closes rather than sticking open.
- **Control box build:** off-the-shelf modules (ESP32 microcontroller board, small LED display, 3 buttons, relay-coil driver, 12 V → low-voltage regulator) on perfboard or a simple carrier behind a single-gang plate. Firmware is **ESPHome**.
  - It runs fully standalone.
  - It can also report to the boat network alongside the other ESP32 sensors.

### Power and element

- 120V AC from the inverter (3 kW max burst).
- **Element: BrewHardware ELEMENT1650_TC.** This is fixed; there is no upgrade path.
  - 1650 W at 120 V (13.75 A), ultra-low watt density. Lower watt density also means less scale.
  - About 9" long, welded to a **1.5" tri-clamp flange**, with integrated NEMA L6-30P blades.
  - **304 stainless**, like several of the tank parts.
  - About $65.
- The relay, wiring, cutoff and connectors are sized for the 13.75 A element.
- Why this wattage:
  - The energy per shower is the same at any wattage. Wattage only sets warm-up time and how fast the tank recovers after a burst.
  - 1650 W (13.75 A) needs a 20 A circuit under the 125% continuous-load rule for water heaters.
  - The V1 Eemax was 2.4 kW: 20 A, needing a 25 A circuit and drawing about 210 A from the 12 V bank through the inverter.

### Tank and plumbing

- **Tank:** vertical, stratified.
  - **Built from stock parts (rev E).** Each tank is:
    - **Spool:** one stock 3" tri-clamp tube (Glacier SP-R300, 316), with radial 1/2" FNPT half couplings welded on. A half coupling is a short threaded socket welded to the tube wall; "radial" means it points at the tube centre.
    - **Cap reducer:** a 3" cap with a built-in 1.5" tri-clamp port for the element. It is concentric on the shower, and eccentric (port off-centre) on the sink.
    - A 3" clamp and gasket at each end (2 joints).
  - **Shower, bottom to top:** cap reducer + element | 18" spool with 3 couplings (cold inlet 1.69", sensor 8.19", hot outlet 16.75" from the bottom face) | plain cap with the cutoff. About 1.9 L (2.87" ID). The unit is **27.2" tall** including the element plug.
  - **Sink: 12" spool, mounted HORIZONTALLY** (about 1.27 L), 2 couplings. Under-sink height is the constraint, so the tank lies along the wall and the element's end stack (ferrule, element base, twist-lock plug, about 6.4") adds length instead of height. Target overall height is about 4–5", and length about 20".
    - **The tank is mixed, not stratified.** A flat 3" tube has only 2.87" of height to layer in, and the element mixes it. Each burst pulls the outlet temperature down gradually. A 3 s burst drops it about 10 °F at 1 GPM and about 20 °F at 2 GPM (60 °F supply, 125 °F setpoint), then the tank recovers. That is similar to V1's ~10 °F per burst.
    - **Stack, element end first:**
      - eccentric cap reducer, port DOWN, holding the element (offset about 0.6" low, so the element heats the cold makeup water along the bottom);
      - 12" spool: cold inlet coupling 1.69" in, 30° below horizontal, toward the room; sensor coupling 5.50" in, horizontal, toward the room;
      - the same eccentric cap, port UP: this is the **hot outlet**.
    - **Outlet train:** 1.5" TC × 1/2" FNPT adapter → street elbow down → street elbow toward the room → close nipple → solenoid, with its coil up.
    - **Why the outlet is in the far cap:** a radial coupling points at the tube centre. Facing the room it would sit at mid-height, with about a third of the tank above it filling with air. Facing up, it would add about 2" of height. The high eccentric port traps only about 25 mL of air.
    - **As drawn (rev E): 24.4" L × 4.56" H** (27.5" L including the element cord loop), with 2 clamp joints on the tank. The owner accepted this length (2026-12-24). The outlet train adds about 4" of length over rev C. The element end is on the right as seen from the room.
    - **Cutoff:** on the element-end cap, 0.75" above centre (above the low element port), below the air layer so it stays wetted.
    - **Electronics box:** the same Hammond 1554J2GY, hung lid-down in front of the element end.
  - **The shower unit stays vertical.** There is plenty of height there.
  - Why 3" and not 4": the ~9" element stands up from the bottom cap and fills the lower half of a 3" tank, leaving water above it for the hot layer. In a 4" tank, 2 L is only about 10.6" tall, so the element would run nearly the full height and stir the whole tank.
- **Element:** clamped to the 1.5" port of the stock cap reducer (concentric on the shower).
- **Cold inlet:** a coupling on the spool, 1.69" above the bottom face. A 1/2" port doesn't fit in the 3" bottom cap beside the 1.5" element port. There is no dip tube.
- **Height rule: nothing sticks out of the top except what has to.** Every component except the element mounts on the side of the tube, because these units go into spaces with limited height.
- **Hot outlet (shower):** a coupling **1.25" below the top face**. The solenoid threads on horizontally, beside the tank.
  - Its coil stands up: U.S. Solid says to install it with the coil facing vertically upward.
  - The solenoid has an extremely short run to the faucet or shower head in every installation, so no hot line leaves the tank.
  - The outlet draws from the top of the tank, so it still pulls the hottest water. A small air pocket (tens of mL at most) can collect above the port. It is harmless, and any extra air simply comes out with the first burst.
- **Top cap (shower):** a plain 3" cap. The only thing on it is the cutoff.
- **Temp sensor:** a single sensor **just above the element tip**, in a thermowell in the middle coupling, 8.19" up from the bottom face (0.69" above the element tip).
  - Cold makeup water stays at the bottom and pushes the column up, so the sensor usually sees it about one burst later. Reheating starts around the second burst.
  - Shower: about 1 L of hot water sits above the sensor, so the outlet stays hot.
  - Sink: about 0.3 L of hot water is still left when reheating starts. That's tight, but enough for 3 s bursts.
  - This assumes the water moves up as one column. Real mixing makes the sensor react somewhat sooner.
- **Material: 304 or 316.** 304 is accepted for the tank parts, the same as the element (2026-12-24). Several stock parts (cap reducers) are only made in 304. The spools are 316 and the couplings CF8M (cast 316).
- **Shop work:** welding the couplings (3 on the shower spool, 2 on the sink spool, sheets W1 and W3) and two #6-32 blind-tapped holes per unit for the cutoff bracket (sheets W2 and W4).
- **No check valve on the supply.** The open supply line is the tank's expansion path, back to the house accumulator. Expansion is about 1.2% from 60 to 125 °F, roughly 24 mL for 2 L. The accumulator is a SEAFLO rated 125 psi max (see [[Plumbing]]).
  - Because the supply enters from below, heat can't rise out into the supply line, so no heat trap is needed.
- **Outlets:** fixed spigots and a fixed rain shower head, with no hoses.
- **Solenoid:** U.S. Solid 316 stainless, 12 VDC, normally closed, with FKM seals. No NSF certification is required; the stainless body avoids leaded brass.

### Safety: over-temperature cutoff (no relief valve)

- **A manual-reset 160 °F snap-disc cutoff replaces the T&P valve.** There is no relief valve. The house supply backfeed takes care of expansion pressure, so the hazard to prevent is overheating, and the cutoff stops that well before steam or high pressure can form.
- **Part:** Senasys **432-301A15-617**, a 1/2" disc, manual reset, opens at 160 °F ±8 °F (152–168 °F). It is **rated 15 A** at 120 VAC, which covers the 13.75 A element. In stock, $16.79.
- **160 °F, not 150 °F:** a 150 °F part would trip too close to the 125 °F setpoint and the hotter top layer.
- **Wired in series with the element's 120 V feed**, independent of the relay. It opens even if the relay welds shut (the most likely runaway failure) or the control box fails with the heat commanded on.
- **Manual reset**, so a tripped unit stays off until someone looks at it. An auto-reset cutoff with a welded relay would hold the tank at the trip temperature, which scalds, with no sign of the failure.
- **Mounted on a cap's flat outer face:** the centre of the top cap on the shower, and 0.75" above centre on the sink's element-end cap.
  - The snap disc needs a flat surface for good thermal contact, and the caps are the only flat faces.
  - It is low-profile, under 1" including the terminals.
  - With the outlet moved to the side, it no longer has to share the cap or have its bracket trimmed.

### Packaging, mounting and power feed

- **Electronics enclosure clamped to the tank.** It holds the relay, the 12 V supply, the element cord connector, the power cord entry and the 6-pin Deutsch connector. It is identical on the shower and sink units.
  - It stands off from the tube so the electronics don't sit against the 125 °F wall.
  - It is out of the drip path below the bottom cap.
- **Mounting:** two clamps around the 3" tube, screwed to a bulkhead or cabinet wall.
- **Power feed:** a 3-prong cord to a **dedicated wall outlet**.
  - The outlet should be on a **20 A circuit**. The element draws 13.75 A, and a water heater counts as a continuous load (125% rule), so it needs about 17.5 A of circuit capacity. A 15 A circuit is not enough.
  - The cord should be 14 AWG minimum.
  - The outlet should be GFCI-protected, as BrewHardware requires for this element.
- **Insulation:** the whole tank gets wrapped in closed-cell foam once the prototype is proven.
  - The model reserves about 1/2" around the tube.
  - The cutoff's manual-reset button and the sensor port must stay reachable through the foam.

### Bill of materials

Draft, 2026-12-24: [`cad/jimmy-shower-v2/bom.md`](https://github.com/norton120/svdefiant/blob/jimmy-shower-v2-cad/cad/jimmy-shower-v2/bom.md). Rev E: about **$532 per shower unit** (including the shower trigger) and **$549 per sink unit**, including the control box, plus a welding quote. The spools are in stock (7 and 3). Wire, fasteners, the sink outlet adapter, the sink foot switch and the welding are not priced yet.

### Component ratings

- **Parts are rated for normal operation:** water up to 125 °F, house pressure (pump cut-off about 45 psi, assumed), with ordinary margin.
- **Tank shell (clamps, gaskets, caps):** rated for house pressure, 45 psi max, at normal operating temperature, with ordinary margin. This is the same standard as every other fitting in the fresh-water system.
- Parts are not sized to survive the failure of other parts. A tripped cutoff means a failed component that gets replaced.

### Scope

- Tank unit and control box design. The number of installed units doesn't affect that design.
