# Smart power reel - DC relay demo in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](dc-relay-demo.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

A 3.3 V pulse drives a logic MOSFET that energizes a 12 V relay coil. The normally-open contact closes at roughly 15 mA of coil current. The load is a 60 Ω equivalent for a small 12 V lamp.

Probe V(GPIO23), I(Lcoil), V(DRAIN), and V(LAMP). Check the current decay through the flyback diode when the GPIO goes low. Coil resistance, inductance and operating threshold are illustrative. V12 represents the fused DC feed. The commercial smart socket stays outside the simulation.

## LTspice 26.2.1 reference run

At 25 ms, the simulation measured 29.98 mA through the coil and 11.994 V at the lamp. The lamp dropped below 1 µV by 70 ms.
