# Validation plan and results

[Project overview](../README.md) · [Wiring & pinout](../schematic/README.md)

## Next step / Blockers

- Assemble the first 5 V USB prototype on breadboard/perfboard using the staged bring-up below and record the physical bench checks.

## Staged bring-up (build and verify one block at a time)

Wire and test in four short stages—preferably powered by a **5 V USB power bank** first so you don't chase wall-charger hum:

1. **Power rail & filter:** Wire the switched 5 V USB supply, the `470 µF` bulk cap (`Cbulk`), and the `100 Ω` / `100 µF` / `100 nF` preamp filter (`Rfilt`, `Cfilt`, `Cdec`).
   - *Multimeter check:* Main rail reads ~5.0 V; filtered preamp rail (`VCC_PRE`, pin 8) reads ~4.95–5.0 V.
2. **Buffered virtual ground (`VREF_BUF`):** Wire the two `47 kΩ` divider resistors + `47 µF` cap (`Cref`) into pin 5, tie pins 6 and 7 together, and insert the MCP6002.
   - *Multimeter check:* Pin 5 and pin 7 both read ~2.47–2.50 V DC, and the IC stays cool.
3. **Preamp stage:** Wire the jack, `47 nF` (`Cin`), `1 MΩ` (`Rbias`), `10 kΩ` (`Rprot`), and both `100 kΩ` gain resistors (`Rg`, `Rf`) on pins 1–3.
   - *Multimeter check:* With no guitar connected, pin 1 (`OUT A`) sits at ~2.47–2.50 V DC (same as pin 7).
4. **PAM8403 & speaker:** Couple pin 1 to PAM8403 `L` through `1 µF` (`Cout`, `+` toward pin 1), tie `R` input to audio `GND`, connect the 4 Ω speaker across `L+` and `L−`, set the volume knob near minimum, and test with a guitar.

## First milestone · Preamp and speaker output

Verify the 5 V USB supply rail, the filtered preamp rail, the buffered ~2.5 V virtual ground/preamp bias, and clean audio output through the PAM8403 volume knob into a single speaker.

| Type | Check | Expected result | Actual result |
| --- | --- | --- | --- |
| Simulation | Run [practice-amp.asc](../schematic/ltspice/practice-amp.asc) in LTspice across 5%, 25%, and 100% pot settings. | Preamp sits near 2.47–2.50 V DC with clean signal swing; speaker load power scales smoothly with pot travel. | Passed in LTspice 26.2.1 (preamp ~2.47 V DC, 0.401 Vpp; load power 2.46 mW / 34.1 mW / 1.26 W at 5% / 25% / 100%). |
| Physical hardware | Power the assembled board from 5 V USB (ideally a USB power bank first) with no guitar connected and measure supply and preamp bias voltages. | Main 5 V rail reads ~5.0 V, filtered preamp rail (`VCC_PRE`, pin 8) reads ~4.95–5.0 V, buffered reference (`VREF_BUF`, pin 7) and preamp output (pin 1) read ~2.47–2.50 V DC, and no components run hot. | Pending |
| Physical hardware | Plug in a passive electric guitar and sweep the PAM8403 volume knob from minimum to audible practice level. | Speaker produces clean guitar sound with smooth volume control and no oscillation or severe hum. | Pending |

## First-build troubleshooting

| Symptom | First multimeter / visual check | Likely cause & fix |
| --- | --- | --- |
| **No sound at all** | Measure +5 V at the PAM8403 pad and pin 8. | One of the two power switches (USB cable switch or PAM8403 volume knob click) is OFF, or `1 µF` (`Cout`) / speaker wires are open. |
| **Loud 50/60 Hz hum or high-pitched whine** | Swap the USB wall charger for a 5 V USB power bank. | Switching-charger noise, missing `470 µF` / `100 Ω + 100 µF` filter, or the unused PAM8403 `R` input wasn't tied to `GND`. |
| **Pin 1 reads ~0 V or ~5 V (railed)** | Measure pin 5, pin 7, and pin 3 DC voltages. | Missing jumper between pins 6 and 7, reversed `Cref` polarity, or `Rg`/`Rbias` wired to `GND` instead of pin 7 (`VREF_BUF`). |
| **Harsh distortion even at low volume** | Check guitar volume knob and pin 1 DC bias. | Pin 1 is off-center (not near ~2.5 V) or a hot pickup is overdriving the PAM8403—lower the PAM8403 knob or guitar volume. |
| **Very thin, tinny sound (no bass)** | Check speaker mounting and `Cin` / `Cout` values. | Open-air speaker acoustic cancellation (put speaker in a simple box/baffle), or accidentally used a tiny picofarad cap instead of `47 nF` / `1 µF`. |
| **IC or PAM8403 gets warm immediately** | Unplug power immediately! Check continuity between `L+`/`L−` and `GND`, and check MCP6002 notch orientation. | MCP6002 inserted backwards (pin 1 dot goes top-left by the notch), or one of the PAM8403 speaker leads (`L+` / `L−`) is shorted to ground. |

When you run a check, record the date, setup, check type, and observed result. Keep simulation and physical bench results separate.
