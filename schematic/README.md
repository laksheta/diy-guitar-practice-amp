# First-build wiring

[Back to the project](../README.md) · [Layout drawing](../visuals/README.md) · [LTspice simulation](ltspice/README.md)

## Power and preamp

- Run USB +5 V through the switch to MCP6002 pin 8 and the module's 5 V input. Join USB ground, MCP6002 pin 4, the jack sleeve, and module ground. Place a 100 nF bypass capacitor close to pins 8 and 4.
- Use two 47 kΩ resistors in series between +5 V and ground to make a 2.5 V reference. Bypass their midpoint to ground with 47 µF, positive lead to the midpoint.
- Run the jack tip through 47 nF to pin 3. Connect 1 MΩ from pin 3 to the 2.5 V reference.
- Connect 100 kΩ from pin 1 to pin 2 and another 100 kΩ from pin 2 to the 2.5 V reference for a gain of about 2. Wire the spare op amp as a follower with pin 5 at the reference and pins 6 and 7 tied together.

## Volume and speaker

- Couple pin 1 to the module's left audio input through 1 µF. If using a polarized capacitor, orient its positive lead toward pin 1 for the usual module input with a ground-referenced pot. Use the module's built-in knob.
- Connect the speaker across that channel's L+ and L− terminals. Keep both speaker leads isolated from ground and leave the right output pair open.
- Mount the boards on scrap wood or plastic, leave the speaker in open air, and start the first listening test with the volume low.

[MCP6002 pinout and electrical characteristics](https://www.microchip.com/en-us/product/mcp6002) · [PAM8403 application circuit](https://www.diodes.com/datasheet/download/PAM8403.pdf)
