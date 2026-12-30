# Practice amp in LTspice

[Back to first-build wiring](../README.md) · [Open the editable schematic](practice-amp.asc)

Open `practice-amp.asc` in LTspice and click **Run**. Plot `V(PREAMP)` and the differential speaker voltage `V(SPK_P,SPK_N)`. The SPICE error log lists the measurements for each knob setting. The schematic uses LTspice's built-in UniversalOpAmp2 model and requires no additional downloads.

## Model

- A 100 mV peak, 440 Hz source drives a nominal passive pickup with 6 kΩ series resistance, 2.5 H inductance, and 470 pF of cable capacitance.
- The 5 V USB rail includes a 470 µF bulk decoupling capacitor for the power amp and a 100 Ω / 100 µF RC filter feeding the preamp rail (`VCC_PRE`) alongside a 100 nF bypass capacitor.
- The 2.5 V reference divider (two 47 kΩ resistors and a 47 µF bypass capacitor) is buffered by the second MCP6002 half (`U2`) as a unity-gain voltage follower (`VREF_BUF`).
- The preamp (`U1`) uses a 1 MΩ input bias resistor, a 10 kΩ series input protection resistor, and a gain of about 2. Both op amp halves use the MCP6002's typical 1 MHz gain-bandwidth and 0.6 V/µs slew rate. [Microchip datasheet](https://www.microchip.com/en-us/product/mcp6002)
- A nominal 50 kΩ pot drives an averaged, rail-limited model of one 24 dB PAM8403 channel into a 4 Ω resistor. This checks audio-band signal levels and estimated load power. PWM, actual distortion, supply current, and speaker acoustics are outside the model's scope. [Diodes datasheet](https://www.diodes.com/datasheet/download/PAM8403.pdf)

## Reference run

LTspice 26.2.1 measured about 2.47 V DC (slightly below 2.50 V because of the small drop across the 100 Ω preamp supply filter resistor) and 0.401 V peak-to-peak at the preamp output at each setting. The following readings are from 50–75 ms of the transient run.

| Modeled pot travel | Speaker voltage, RMS | Load power |
| ---: | ---: | ---: |
| 5% | 0.099 V | 2.46 mW |
| 25% | 0.369 V | 34.1 mW |
| 100% | 2.247 V | 1.26 W |
