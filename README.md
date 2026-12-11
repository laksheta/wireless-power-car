# Wireless Power Car

A lightweight track car that picks up power over one inductive charging zone. The first milestone is stationary charging and a short run from the stored energy. A later test measures whether a moving pass can fund a full lap.

![Project overview](visuals/overview.svg)

**Parts budget** Rp260.000–352.000 for the one-zone prototype, before shipping and tools. See the BOM for price sources.

## Project files

- [LTspice simulation](schematic/ltspice/README.md) with an editable schematic, screenshot, and reference measurements
- [Bill of materials](bom/README.md) with quantities, prices and purchase links
- [Wiring schematic](schematic/README.md) with pin connections and checks
- [Visual overview](visuals/README.md) with its full-size drawing

## First build

Use a matched transmitter/receiver pair and a single low-ESR 2.7 V supercapacitor. The design regulates receiver power before charging and boosts stored voltage for a small motor.

1. With the motor disconnected, verify receiver output under a resistor load at multiple gaps and offsets. Start with the coils centered and about 5 mm apart for the PWR0024 pair.
2. With the capacitor disconnected, set the charge buck to 2.50 V and verify it stays below 2.55 V through alignment and power cycles. Connect the capacitor through the diode and 22 Ω resistor and confirm voltage rises in the correct polarity.
3. Set the boost output to 3.0 V before wiring the motor. Check free-running current and startup using a current-limited bench supply and a light chassis. Start with the car stationary on the pad and motor off. Then switch the motor on and see how far it runs away from the pad.
4. Record capacitor voltage immediately before and after a charge-only pass and across an unpowered run. Estimate the change as `½ × C × (V_after² − V_before²)` in joules. Compare recovered energy per pass to net energy used per lap. Adjust coil alignment, track geometry and motor load based on those measurements.

Fuse the supercapacitor motor branch close to the positive terminal. Switch the motor off around 2.1 V during early tests if the boost struggles to start or regulate. Discharge through a resistor before rewiring.
