# DIY Guitar Practice Amp

A proposed first build for a small, clean, one-knob electric guitar practice amp for bedroom use. It takes a signal from passive pickups and drives one speaker from a 5 V USB supply.

## Project files

- [Visual overview](visuals/README.md) with the first-build layout

## Signal flow

```text
Guitar → DIY high-impedance preamp → volume knob → PAM8403 power amp → one speaker
```

The MCP6002 preamp targets a 1 MΩ input impedance for passive pickups. The knob on the PAM8403 module is the only volume control.

## Bill of materials

| Part | Quantity | Estimated price (IDR) |
| --- | ---: | ---: |
| 6.35 mm mono input jack | 1 | Rp10,000–20,000 |
| MCP6002 preamp parts, including resistors and capacitors for a 1 MΩ input | 1 set | Rp15,000–30,000 |
| PAM8403 module with a built-in volume knob | 1 | Rp10,000–20,000 |
| 3–4 inch, 4 Ω, 5 W speaker | 1 | Rp25,000–50,000 |
| Perfboard, hookup wire, and solder | 1 set | Rp10,000–25,000 |
| USB power cable and on/off switch | 1 each | Rp10,000–20,000 |
| **Estimated base total** | | **Rp80,000–165,000** |

The base total is before shipping and assumes you already have a 5 V USB charger. A charger adds Rp25,000–50,000 if needed. An optional enclosure adds Rp20,000–45,000.

## First build

1. Assemble the preamp on perfboard and connect the input jack, PAM8403 module, and speaker.
2. Mount the boards on scrap wood or plastic for the first test. Leave the speaker in open air.
3. Power the amp from a 5 V USB charger. Start with the volume low and listen for a clean sound at bedroom levels.
