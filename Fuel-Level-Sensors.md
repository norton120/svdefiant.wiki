## Diesel Fuel

The aft tank has a single float sensor, one _25" KUS Americas SSS/SSL Series Fuel/Water Tank Sensor_. The sensor was replaced new on 06/02/2026.

<img width="1238" height="1238" alt="https://www.fisheriessupply.com/kus-americas-sss-ssl-flanged-fuel-water-tank-sensor/jks02216" src="https://github.com/user-attachments/assets/9b35a086-0f05-47e0-8a19-eba2c689c5cd" />

This sensor's 2 dedicated contacts are run back to the nav desk cabinet and wired directly into an ESP32 microcontroller - a 150Ω resistor forces the line to a readable range. The ESP32 (`defiant-analogs`) pushes the level straight to Signal K as `tanks.fuel.0.currentLevel` (0–1). If the sender reads out of range for 60 s (open circuit, short, or chafed wire), it raises a `notifications.tanks.fuel.0.senderFault` warning instead of reporting a bogus level. The level also shows on the AvNav Power page. See [[Vessel-Management-System]].

| empty     | full    | usable span |
|-----------|---------|-------------|
| 2.031 V   | 0.590 V | 1.44 V      |

## Propane
The aft propane locker has a 10/11 lb (they are frustratingly sold under both names) Flame King tall tank, with a Mopeka Pro Check Universal Sensor attached. This sensor fed HA via BLE; since HA was retired (2026-10-14) it is not currently monitored onboard. 

<img width="679" height="580" alt="https://www.amazon.com/dp/B0C7HJ9J14?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1&th=1" src="https://github.com/user-attachments/assets/a27e5dc8-1439-4ca7-962f-4a85dbdbe0f7" />
