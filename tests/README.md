# Setup and test plan

[Project overview](../README.md) · [12 V relay schematic](../schematic/README.md) · [Bill of materials](../bom/README.md)

## First build

Use a country-compatible, grounded Tapo P110 or equivalent for the reel. The 12 V relay demonstrator is independently powered and optional.

1. Check the smart socket and reel labels, including the applicable load type, total load and wound/unwound limits. Use compatible plug and earthing arrangements and fully unwind the reel before use.
2. Pair the socket using the Tapo app. Verify manual control and an on/off schedule with a small lamp. Check what the outlet does after a power loss before trusting the schedule.
3. For the optional DC bench circuit, wire the flyback diode, gate pulldown and fused supply. First drive the gate logic low and confirm the lamp is off, then command it on and verify that it returns to off at reset.

Keep the mains wiring inside the factory-enclosed devices. Use the lower applicable limit from the load, smart socket and reel labels. [Tapo P110 specifications](https://www.tp-link.com/id/home-networking/smart-plug/tapo-p110/) · [Tapo load guidance](https://www.tapo.com/id/faqs/load-types-supported-by-tapo-plug) · [Cable reel guidance](https://www.electricalsafetyfirst.org.uk/safety-advice/home-and-people/house-maintenance/extension-leads-cable-reels-and-block-adaptors/)
