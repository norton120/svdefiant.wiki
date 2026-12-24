*Design plans for V2 of the [[Jimmy-Shower]] water heater: a single-tank, in-tank-element unit used for both the shower and the sinks.*

> [!NOTE]
> Status: **requirements captured, design not started** (2026-12-24). CAD files will live in the svdefiant.com repo under `cad/jimmy-shower-v2/`.

## Goals

### Tank unit (core hardware)

- **Fewer parts and no moving parts.** Use one tank with the heating element inside it, like an electric water heater or homebrew kettle element. This replaces V1's recirculating pump and the harvested Eemax tankless unit.
  - It removes the transfer lines, the pump (which can foul), the leak-prone fittings, the inline check valve and the whole recirculation scheme.
- **Serviceable.** Build the tank from **316 stainless tri-clamp** components so it can be taken apart for cleaning and descaling. This replaces V1's sealed aluminum coolant tank.
- **Smaller footprint.** Without the pump, the transformers and the check valves, the unit should be much more compact than V1.
- **Pressure relief valve** for safety. V1 doesn't have one.
- **Controls decoupled from the tank.** The tank unit has **two automotive or Deutsch connectors**:
  1. Control connector: heat on/off, temperature setting, temperature sense.
  2. Trigger connector: solenoid trigger.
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

- **The tank unit is dumb.** It has a temperature sensor, the element relay and power, and nothing else. **All logic lives in the control box**, so there is only one microcontroller.
- **Relief valve:** a dumb, thread-in **temperature-and-pressure (T&P)** valve.
- **Power:** 120V AC from the inverter (3 kW max burst).
  - **Element is a swappable part.** The tank uses a standard element port.
  - The port, relay, wiring and connector are sized for **2.4 kW (20 A)**, which is V1's Eemax SPEX2412 rating.
  - **Starting element:** about 1200–1500 W, ultra-low watt density.
  - Why: the energy per shower is the same at any wattage. Wattage only sets warm-up time and how fast the tank recovers after a burst.
    - Recovery from a 2 s burst takes about 9 s at 2400 W and about 17 s at 1200 W.
    - 2.4 kW needs a 25 A circuit (125% continuous rating for water heaters) and draws about 210 A from the 12 V bank through the inverter. 1200 W runs on a standard 15 A circuit.
  - If shower recovery is too slow, swap in a larger element. Nothing else changes.
- **Tank:** 2 L, **vertical, stratified**.
  - **Cold inlet in the bottom cap** with a simple baffle, so incoming water spreads out instead of jetting up into the hot layer. There is no dip tube.
  - **Hot outlet at the top of the tank, threaded straight into the solenoid.** The solenoid has an extremely short run to the faucet or shower head in every installation, so no hot line leaves the tank.
  - The top outlet also purges any trapped air on the first bursts.
  - **T&P valve probe in the top 6"** of the tank. It goes in the side wall if the top cap doesn't have room next to the outlet.
  - **Temp sensor:** a single sensor in the **lower third, just above the element**.
    - It sees cold makeup water right away, so reheating starts as soon as a burst ends.
    - After a burst the display reads a little below the outlet temperature, which is the safe direction to be wrong.
- **Component rating philosophy:** parts are rated for **normal operation** (water up to 125 °F, 45 psi).
  - A T&P discharge counts as a destroyed unit that gets replaced, so parts are not sized to survive it.
  - The one exception is the tank's pressure boundary, which has to hold up to the T&P set point.
- **No check valve on the supply.** The open supply line is the tank's expansion path, back to the house accumulator. A check valve would trap that expansion and make the T&P valve weep on every heat-up.
  - Because the supply enters from below, heat can't rise out into the supply line, so no heat trap is needed.
  - Shower backflow is handled by the hand-shower hose's built-in check valve, not by a part on the tank.
- **Low-voltage power:** the tank unit has one 120V → 12V supply that powers the solenoid and the control box.
- **Connectors:**
  - Control: +12V, GND, relay drive, temp sense.
  - Trigger: foot switch contacts.
- **No separate hardware high-limit cutoff.** Over-temperature protection is the control box logic plus the T&P valve.
- **Setpoint range:** 70 °F to 125 °F.
- **Pressure:**
  - Fresh-water pump cut-off is about **45 psi** (assumed).
  - The T&P valve is set to **75 psi / 210 °F**. Candidate: Watts 1XL 75-210, a 1/2" thread-in valve, one of Watts' standard 75/100/125/150 psi settings.
  - **Tank design point: 75 psi at 210 °F.** Every clamp, gasket and fitting must be rated above that.
  - Why not 150 psi: heating to 125 °F doesn't raise pressure in normal use. The 2 L tank's expansion (about 1.2%, roughly 24 mL from 60 to 125 °F) goes into the house accumulator, a SEAFLO rated 125 psi max (see [[Plumbing]]). A 150 psi relief would sit above the accumulator's rating and force a needlessly heavy tank build.
- **On/off:**
  - The whole system is switched at the **breaker**.
  - The control box's **heat on/off** button turns only the element on and off.
  - The foot trigger still releases water with the heat off.
- **Scope:** tank unit and control box design. The number of installed units doesn't affect that design.
