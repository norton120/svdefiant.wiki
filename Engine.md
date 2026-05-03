## Specs

- **Yanmar 4JH2E**, 50 hp inboard, freshwater-cooled diesel
- Repowered 1998 (current engine)
- Serpentine belt conversion driving the Balmar 120A alternator
- Spare parts aboard: filters, belts, seals, wiring, etc.

### Oil

- **Capacity (with filter): 4.8 L (5.1 qt)**
- **Grade: Chevron Delo 400 XLE 15W-40 CK-4** (or any 15W-40 CD or higher)

### Raw water pump — separately lubricated (gotcha)

The 4JH2E has **two oil fill plugs**, both labeled "oil" and physically interchangeable. Don't conflate them:

- **Valve cover** = main crankcase (the 4.8 L fill above)
- **Pump assembly fill** = raw water pump gear oil (~100–200 mL). Use vacuum extraction to drain — no drain plug.

The pump fill is a real maintenance item, not optional.

## Fuel

- **2 × 45 gal** tanks (90 gal total)
- Tanks were pulled, cleaned, and POR-15 protected in 2019
- **Fuel sender**: resistive 2-wire, monitored via ESP32 + ADS1115 + ...

## Impeller Service

This fucking thing is a nightmare to get to, if ever there was one. 

<img width="50%" alt="front" src="https://github.com/user-attachments/assets/43f71ea7-3a44-448a-8e49-15c0fc9b5f2f" />

**This should have been easy.**

But no such luck. The impeller is _behind_ the alternator, wedged between the water pump and the starter. 

<img width="50%" alt="topview" src="https://github.com/user-attachments/assets/d1c45de9-75a7-4204-a398-c6115de101b6" />

<img width="50%" alt="mid" src="https://github.com/user-attachments/assets/4bfbd8a5-7550-4ef6-b5f1-2b8f45b93bd4" />

I tried pulling out the old impeller with needle nose pliers, channel locks, vice grips.. no dice. Not enough leverage, not enough space 😿 .
Luckily, Tony gave me an impeller puller he's never had fit anything (fit mine like a glove). The space is too tight for the handle, but with that unscrewed I was able to get the arms in behind the impeller and then pry it out. 

<img width="50%" alt="puller" src="https://github.com/user-attachments/assets/8988c292-b047-435b-b602-43fe7803552c" />

(**Tools make the impossible possible**)

<img width="50%" alt="impeller_housing" src="https://github.com/user-attachments/assets/dd4ff2bf-51b1-4ffe-9e07-2e1cb00108dd" />

(**replace the outer seal too**)

<img width="50%" alt="new_impeller" src="https://github.com/user-attachments/assets/9a767fff-ecfa-40c1-afdf-fde60940b6d2" />

To put the new one in, add some water-based lube (KY or similar works) and zip-tie the fins down; wedge it in there and slide it through the zip tie so it pops out just as it's in the housing, and we're done ✅.



### Service History

| Date | Action | Parts | Next Due |
|------|--------|-------|----------|
| 2026-05-02 | Replace impeller | Johnson 4JH2E kit | 2027-05 |
