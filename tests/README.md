# Validation plan and results

[Project overview](../README.md)

## Next step / Blockers

- Assemble the first 5 V USB prototype on breadboard/perfboard and run the physical bench checks below.

## First milestone · Preamp and speaker output

Verify the 5 V USB supply rail, the MCP6002 2.5 V virtual ground/preamp bias, and clean audio output through the PAM8403 volume knob into a single speaker.

| Type | Check | Expected result | Actual result |
| --- | --- | --- | --- |
| Simulation | Run [practice-amp.asc](../schematic/ltspice/practice-amp.asc) in LTspice across 5%, 25%, and 100% pot settings. | Preamp sits near 2.50 V DC with clean signal swing; speaker load power scales smoothly with pot travel. | Passed in LTspice 26.2.1 (preamp ~2.50 V DC, 0.401 Vpp; load power 2.46 mW / 34.1 mW / 1.26 W at 5% / 25% / 100%). |
| Physical hardware | Power the assembled board from 5 V USB with no guitar connected and measure supply and preamp bias voltage. | Supply rail reads ~5.0 V, preamp bias reads ~2.5 V DC, and no components run hot. | Pending |
| Physical hardware | Plug in a passive electric guitar and sweep the PAM8403 volume knob from minimum to audible practice level. | Speaker produces clean guitar sound with smooth volume control and no oscillation or severe hum. | Pending |

When you run a check, record the date, setup, check type, and observed result. Keep simulation and physical bench results separate.
