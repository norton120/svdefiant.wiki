*Design plans for V2 of the [[Jimmy-Shower]] water heater: a single-tank, in-tank-element unit used for both the shower and the sinks.*

> [!NOTE]
> Status: **requirements and core design decisions captured; parts research in progress** (2026-12-24). CAD files will live in the svdefiant.com repo under `cad/jimmy-shower-v2/`.

## Goals

### Tank unit (core hardware)

- **Fewer parts and no moving parts.** Use one tank with the heating element inside it, like an electric water heater or homebrew kettle element. This replaces V1's recirculating pump and the harvested Eemax tankless unit.
  - It removes the transfer lines, the pump (which can foul), the leak-prone fittings, the inline check valve and the whole recirculation scheme.
- **Serviceable.** Build the tank from **316 stainless tri-clamp** components so it can be taken apart for cleaning and descaling. This replaces V1's sealed aluminum coolant tank.
- **Smaller footprint.** Without the pump, the transformers and the check valves, the unit should be much more compact than V1.
- **Overheat safety.** V1 has no hardware protection. V2 has a hardware over-temperature cutoff (see Design decisions).
- **Controls decoupled from the tank.** The tank unit has two automotive or Deutsch connectors, one for the control box and one for the trigger (pinouts under Design decisions).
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

- **Sinks:** a large momentary foot button made to be stepped on, mounted in the kick plate below the sink.
- **Shower:** reuse the existing **non-latching air switch** (see [[Jimmy-Shower]]), with the air line run back to the new tank unit. This keeps all wiring away from the tub and shower.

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
- **Connectors:**
  - Control: +12V, GND, relay drive, temp sense.
  - Trigger: foot switch contacts.
- **On/off:**
  - The whole system is switched at the **breaker**.
  - The control box's **heat on/off** button turns only the element on and off.
  - The foot trigger still releases water with the heat off.
- **Setpoint range:** 70 °F to 125 °F.
- **Firmware fault handling:** the heat turns off if the temp sensor reads open, shorted or out of range.

### Power and element

- 120V AC from the inverter (3 kW max burst).
- **The element is a swappable part.** The tank uses a standard element port.
- The port, relay, wiring, cutoff and connector are sized for **2.4 kW (20 A)**, which is V1's Eemax SPEX2412 rating.
- **Starting element:** BrewHardware **ELEMENT1650_TC**. Specs:
  - 1650 W at 120 V (13.75 A), ultra-low watt density. Lower watt density also means less scale.
  - About 9" long, welded to a **1.5" tri-clamp flange**, with integrated NEMA L6-30P blades.
  - **304 stainless.** That's acceptable for the element; the rest of the tank is 316.
  - About $65.
  - Upgrade path: a 2100 W / 120 V version on the same 1.5" tri-clamp port (ELEMENT2100_TC).
- Why: the energy per shower is the same at any wattage. Wattage only sets warm-up time and how fast the tank recovers after a burst.
  - Recovery from a 2 s burst takes about 9 s at 2400 W and about 17 s at 1200 W.
  - 2.4 kW needs a 25 A circuit (125% continuous rating for water heaters) and draws about 210 A from the 12 V bank through the inverter. 1200 W runs on a standard 15 A circuit.
- If shower recovery is too slow, swap in a larger element. Nothing else changes.

### Tank and plumbing

- **Tank:** about 2 L, **vertical, stratified**.
  - **Body: 3" 316 tri-clamp spool, 18" long** (2.87" ID, about 1.9 L, in stock). The 3" tube was chosen over 4" because of the element shape.
  - The ~9" element stands up from the bottom and fills the lower half of the 3" tank, leaving about 9" of water above it for the hot layer.
  - In a 4" tank, 2 L is only about 10.6" tall, so the element would run nearly the full height and stir the whole tank.
  - The tank needs about 22–24" of vertical space, including the solenoid and the element wiring.
  - **Sink variant: 3" × 12" spool** (about 1.27 L, unit about 16–18" tall). Everything else is the same hardware; only the spool length changes.
    - It holds about 0.3 L of top-temperature water above the element, which is about 5 s at 1 GPM.
    - Typical bursts are 3 s max and the tank recovers between them, so this is plenty.
  - **Cold inlet in the bottom cap** with a simple baffle, so incoming water spreads out instead of jetting up into the hot layer. There is no dip tube.
  - **Hot outlet at the top of the tank, threaded straight into the solenoid.** The solenoid has an extremely short run to the faucet or shower head in every installation, so no hot line leaves the tank.
  - The top outlet also purges any trapped air on the first bursts.
  - **Temp sensor:** a single sensor **just above the element tip**, in a side-port thermowell about 8.5" up from the bottom cap.
  - **All tri-clamp hardware is 316**, including the 1.5" element clamp.
    - It sees cold makeup water right away, so reheating starts as soon as a burst ends.
    - After a burst the display reads a little below the outlet temperature, which is the safe direction to be wrong.
- **No check valve on the supply.** The open supply line is the tank's expansion path, back to the house accumulator. Expansion is about 1.2% from 60 to 125 °F, roughly 24 mL for 2 L. The accumulator is a SEAFLO rated 125 psi max (see [[Plumbing]]).
  - Because the supply enters from below, heat can't rise out into the supply line, so no heat trap is needed.
- **Outlets:** fixed spigots and a fixed rain shower head, with no hoses.

### Safety: over-temperature cutoff (no relief valve)

- **A manual-reset 150 °F snap-disc cutoff replaces the T&P valve.** There is no relief valve. The house supply backfeed takes care of expansion pressure, so the hazard to prevent is overheating, and the cutoff stops that well before steam or high pressure can form.
- **Wired in series with the element's 120 V feed**, independent of the relay. It opens even if the relay welds shut (the most likely runaway failure) or the control box fails with the heat commanded on.
- **Rated for the full 2.4 kW / 20 A element current.** Candidate: the Senasys 404 series, 3/4" manual reset, rated up to 25 A at 120 VAC. A 150 °F calibration still needs to be confirmed.
- **Manual reset**, so a tripped unit stays off until someone looks at it. An auto-reset cutoff with a welded relay would hold the tank at about 150 °F, which scalds, with no sign of the failure.
- **150 °F, mounted near the top of the tank.** A 150 °F trip leaves margin over the 125 °F max setpoint for the hotter stratified top layer, so it doesn't trip in normal use.

### Component ratings

- **Parts are rated for normal operation:** water up to 125 °F, house pressure (pump cut-off about 45 psi, assumed), with ordinary margin.
- **Tank shell (clamps, gaskets, caps):** rated for house pressure, 45 psi max, at normal operating temperature, with ordinary margin. This is the same standard as every other fitting in the fresh-water system.
- Parts are not sized to survive the failure of other parts. A tripped cutoff means a failed component that gets replaced.

### Scope

- Tank unit and control box design. The number of installed units doesn't affect that design.
