# DIY Guitar Practice Amp

A proposed first build for a small, clean, one-knob electric guitar practice amp for bedroom use. It takes a signal from passive pickups and drives one speaker from a 5 V USB supply. Estimated parts cost is **Rp80.000–165.000** before shipping if you reuse a 5 V USB charger.

[![First-build layout showing the guitar input, both amp boards, USB switch, and speaker](visuals/overview.svg)](visuals/README.md)

## Project files

- [Visual overview](visuals/README.md) of the amp layout from the guitar input to the speaker
- [Bill of materials](bom/README.md) with IDR estimates and Shopee Indonesia links
- [First-build wiring](schematic/README.md) with component values and pin connections
- [LTspice simulation](schematic/ltspice/README.md) with an editable schematic and reference measurements

## Signal flow

```text
Guitar → DIY high-impedance preamp → volume knob → PAM8403 power amp → one speaker
```

The MCP6002 preamp targets a 1 MΩ input impedance for passive pickups. The knob on the PAM8403 module is the only volume control.
