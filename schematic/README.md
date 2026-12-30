# First-build wiring

[Back to the project](../README.md) · [Layout drawing](../visuals/README.md) · [LTspice simulation](ltspice/README.md)

[![MCP6002 DIP-8 pinout and preamp wiring guide](preamp-pinout.svg)](preamp-pinout.svg)

## Power and virtual ground

- Run USB +5 V through the switch to the PAM8403 module's 5 V input. Join USB ground, MCP6002 pin 4, the jack sleeve, and module ground at a common ground point.
- Place a **470 µF** (10 V or 16 V) electrolytic bulk capacitor across +5 V and ground near the PAM8403 power pins (positive lead to +5 V) to absorb Class-D switching current spikes.
- Feed MCP6002 pin 8 from the switched +5 V rail through a **100 Ω** series resistor, and bypass pin 8 to ground with a **100 µF** electrolytic capacitor in parallel with a **100 nF** ceramic capacitor close to pins 8 and 4. This RC filter keeps USB charger whine and PAM8403 switching noise out of the preamp.
- Use two **47 kΩ** resistors in series between the filtered preamp rail (pin 8) and ground to make a ~2.5 V reference (`VREF`). Bypass their midpoint to ground with **47 µF** (positive lead to the midpoint).
- Wire the second MCP6002 half as a unity-gain voltage follower to buffer `VREF`: connect the divider midpoint to **pin 5**, and tie **pins 6 and 7** together. Use **pin 7** as the low-impedance buffered 2.5 V reference (`VREF_BUF`) for the preamp below (keep the 47 µF capacitor on pin 5, not pin 7).

## Preamp

- Run the jack tip through **47 nF** to the input bias junction. Connect **1 MΩ** from that junction to `VREF_BUF` (pin 7), then run a **10 kΩ** series protection resistor from the junction to **pin 3** (limits static-shock current and helps block RF interference).
- Connect **100 kΩ** from **pin 1** to **pin 2**, and another **100 kΩ** from **pin 2** to `VREF_BUF` (pin 7) for a gain of about 2.

## Volume and speaker

- Couple **pin 1** to the PAM8403 module's left audio input (`L`) through **1 µF**. If using a polarized capacitor, orient its positive lead toward pin 1 for the usual module input with a ground-referenced pot. Use the module's built-in knob.
- Tie the unused right audio input (`R`) to the module's audio ground so the unused channel cannot pick up hum or oscillate.
- Connect the speaker across the left channel's `L+` and `L−` terminals. Keep both speaker leads isolated from ground and leave the right output pair (`R+` and `R−`) unconnected.
- Mount the boards on scrap wood or plastic, leave the speaker in open air, and start the first listening test with the volume low.

[MCP6002 pinout and electrical characteristics](https://www.microchip.com/en-us/product/mcp6002) · [PAM8403 application circuit](https://www.diodes.com/datasheet/download/PAM8403.pdf)
