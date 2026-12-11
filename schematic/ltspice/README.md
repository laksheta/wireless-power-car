# Wireless power car - charge and run in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](charge-and-run.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

The charging source represents the 2.50 V buck output available when the receiver has enough coupling. The pad is active from 0 to 12 s. The 22 Ω resistor and Schottky diode limit charge. The capacitor begins at 2.1 V to make a short charge-and-run example practical.

The run switch closes at 14 s. The boost model reaches 3 V above 2.1 V input and reduces its output below that point. It reflects the average resistive motor load back to the capacitor at 80% assumed efficiency. The motor is a coil resistance and inductance. Coil coupling, converter switching, speed and mechanical load need bench measurements.

Probe V(STORE), V(MOTOR), and I(Rcharge). The example measures stored voltage before and after the charge window and after the run.

## LTspice 26.2.1 reference run

The capacitor measured 2.100 V at the start, 2.108 V after the charge window, and 2.011 V near the end of the motor run.
