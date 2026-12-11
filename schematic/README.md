# Wiring schematic

[Back to Wireless Power Car](../README.md) · [Bill of materials](../bom/README.md)

The track and car have separate electrical grounds. A buck, Schottky diode and resistor charge the onboard capacitor. A fused, switched boost powers the motor.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| PS1 9 V / return | TX1 + / − | Stationary transmitter rated for this input |
| RX1 +5 V / − | U1 buck IN+ / IN− | Wireless gap only between the coils |
| U1 OUT+ at 2.50 V | D1 anode → D1 cathode → R1 22 Ω → C1 + | D1 blocks reverse discharge into the charger |
| C1 + | F1 1 A → SW1 → U2 boost IN+ | Keep F1 close to C1 |
| U2 OUT+ at 3.0 V | Motor + and D2 cathode | D2 anode to motor − |
| RX1 −, U1 IN−/OUT−, C1 − | U2 IN−/OUT− and motor − | Common onboard return |

## Wiring checks

- PWR0024 lists a regulated 5 V receiver, up to 700 mA and a nominal 5 mm gap. Treat those as vendor figures and test the actual transfer under load. [Famosa Studio PWR0024](https://famosastudio.com/wireless-charging-pcb-module-5-12v)
- With the 2.50 V buck output, R1 limits initial charge current to under 114 mA even before allowing for diode drop. A 10 F capacitor and 22 Ω make charging a minutes-long bench test. Verify motor startup voltage, converter limits and temperature before running laps.
