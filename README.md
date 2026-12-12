# Wireless Power Car

A lightweight track car that picks up power over one inductive charging zone. The first milestone is stationary charging and a short run from the stored energy. A later test measures whether a moving pass can fund a full lap. Parts for the one-zone prototype cost about **Rp260.000–352.000** before shipping and tools.

[![Build overview for the track car and its inductive charging zone](visuals/overview.svg)](visuals/README.md)

## Project files

- [Visual overview](visuals/README.md) of the car and its inductive charging zone
- [Bill of materials](bom/README.md) with quantities, prices, and purchase links
- [Wiring schematic](schematic/README.md) for the receiver, supercapacitor, and motor
- [LTspice simulation](schematic/ltspice/README.md) with an editable charge-and-run model, screenshot, and reference measurements

## First build

Use a matched transmitter/receiver pair and a single low-ESR 2.7 V supercapacitor. The design regulates receiver power before charging and boosts stored voltage for a small motor.

1. With the motor disconnected, verify receiver output under a resistor load at multiple gaps and offsets. Start with the coils centered and about 5 mm apart for the PWR0024 pair.
2. With the capacitor disconnected, set the charge buck to 2.50 V and verify it stays below 2.55 V through alignment and power cycles. Connect the capacitor through the diode and 22 Ω resistor and confirm voltage rises in the correct polarity.
3. Set the boost output to 3.0 V before wiring the motor. Check free-running current and startup using a current-limited bench supply and a light chassis. Start with the car stationary on the pad and motor off. Then switch the motor on and see how far it runs away from the pad.
4. Record capacitor voltage immediately before and after a charge-only pass and across an unpowered run. Estimate the change as `½ × C × (V_after² − V_before²)` in joules. Compare recovered energy per pass to net energy used per lap. Adjust coil alignment, track geometry and motor load based on those measurements.

Fuse the supercapacitor motor branch close to the positive terminal. Switch the motor off around 2.1 V during early tests if the boost struggles to start or regulate. Discharge through a resistor before rewiring.
