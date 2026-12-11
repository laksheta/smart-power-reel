# 12 V bench schematic

[Back to Smart Power Reel](../README.md) · [Bill of materials](../bom/README.md)

The plug-in arrangement is shown in the overview. This wiring diagram covers the independent 12 V relay bench circuit only.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| PS1 +12 V | F1 → +12_F | 0.5 A fuse before both branches |
| +12_F | K1 coil + and K1 COM | Fused supply branch |
| K1 coil − | Q1 drain and D1 anode | D1 cathode to +12_F (stripe) |
| K1 NO | L1 + | Normally-open contact. Leave NC unused. |
| ESP32 GPIO23 | R2 100 Ω → Q1 gate | R3 100 kΩ gate to ground keeps relay off at boot |
| PS1 − | L1 −, Q1 source and ESP32 GND | ESP32 power comes from USB |

## Wiring checks

- Run the ESP32 from USB and the relay/lamp from the 12 V supply. Tie the DC grounds together at the bench circuit. Use a logic-level AO3400A breakout, and check the relay pin diagram before wiring.
- Command GPIO23 low during initialization, then apply the manual or scheduled state. Test with the DC lamp before experimenting with the timing logic.
