# DIY Guitar Practice Amp

A compact, one-knob electric guitar practice amp designed for passive pickups and a single speaker. The circuit runs from a 5 V USB supply.

[![First-build layout showing the guitar input, both amp boards, USB switch, and speaker](visuals/overview.svg)](visuals/README.md)

## Status

The first hardware build is proposed. The preamp and power stage have an LTspice model with reference measurements for several volume settings.

## Signal flow

```text
Guitar → DIY high-impedance preamp → volume knob → PAM8403 power amp → one speaker
```

The MCP6002 preamp targets a 1 MΩ input impedance for passive pickups. The knob on the PAM8403 module is the only volume control.

## Project files

- [Visual overview](visuals/README.md)
- [Circuit schematic and wiring](schematic/README.md)
- [LTspice audio circuit model](schematic/ltspice/README.md)
- [Bill of materials](bom/README.md)
- [Validation plan and results](tests/README.md)

---

**Created by** kl · [krishnalaksheta@gmail.com](mailto:krishnalaksheta@gmail.com)  
**Generated with** AI: Codex (OpenAI), Gemini (Google)
