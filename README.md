# DIY Guitar Practice Amp

A proposed first build for a small, clean, one-knob electric guitar practice amp for bedroom use. It takes a signal from passive pickups and drives one speaker from a 5 V USB supply.

Estimated parts budget is Rp80,000–165,000 before shipping with an existing 5 V USB charger.

## Project files

- [Bill of materials](bom/README.md) with IDR estimates and Shopee Indonesia links
- [Visual overview](visuals/README.md) with the first-build layout

## Signal flow

```text
Guitar → DIY high-impedance preamp → volume knob → PAM8403 power amp → one speaker
```

The MCP6002 preamp targets a 1 MΩ input impedance for passive pickups. The knob on the PAM8403 module is the only volume control.

## First build

1. Assemble the preamp on perfboard and connect the input jack, PAM8403 module, and speaker.
2. Mount the boards on scrap wood or plastic for the first test. Leave the speaker in open air.
3. Power the amp from a 5 V USB charger. Start with the volume low and listen for a clean sound at bedroom levels.
