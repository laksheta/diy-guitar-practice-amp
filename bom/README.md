# Bill of materials

[Back to the project](../README.md)

Starter budget for a single amp. Prices are estimated in IDR before shipping. Shopee listings and availability can change.

| Part | Qty | Estimated price | Shopee Indonesia |
| --- | ---: | ---: | --- |
| 6.35 mm mono panel jack | 1 | Rp10,000–20,000 | [Mono jack](https://shopee.co.id/Female-Jack-Output-Gitar--Bass-6.35mm-%281-4%E2%80%9D%29-Mono-Socket-Metal-Premium-Jack-Input-Output-Guitar-Bass-Kualitas-Tinggi-i.22874459.54114905524) |
| MCP6002 preamp & filter parts (see exact list below) | 1 set | Rp15,000–35,000 | [MCP6002-I/SN](https://shopee.co.id/Microchip-MCP6002-Dual-Op-Amp-Rail-to-Rail-Low-Power-SOP-8-SMD-i.85470353.52821390161), [resistors](https://shopee.co.id/search?keyword=resistor%20metal%20film%201%2F4w), [capacitors](https://shopee.co.id/search?keyword=kapasitor%20film%20keramik%20elco) |
| PAM8403 module with built-in volume knob | 1 | Rp10,000–20,000 | [Module with potentiometer](https://shopee.co.id/PAM8403-mini-5V-papan-amplifier-digital-dengan-saklar-potensiometer-US-i.32553907.9665834646) |
| 3–4 inch, 4 Ω, 5 W speaker | 1 | Rp25,000–50,000 | [3-inch 4 Ω speaker listing](https://shopee.co.id/Speaker-3-Inch-4-Ohm-3Watt-5-Watt-Miniatur-DIY-midbass-Warna-Hitam-Putih-i.243366202.48517328026). Confirm the 5 W rating before ordering. |
| Perfboard, hookup wire, and solder | 1 set | Rp10,000–25,000 | [Perfboard](https://shopee.co.id/PCB-universal-BOLONG-FIBER-FR4-1LAYER-i.130726418.22113054499), [hookup wire](https://shopee.co.id/search?keyword=24awg), [solder](https://shopee.co.id/list/Timah/Solder) |
| USB power cable and on/off switch | 1 each | Rp10,000–20,000 | [Switched 5 V USB cable](https://shopee.co.id/Kabel-USB-Saklar-Isi-2-Pin-Panjang-1-Meter-Tegangan-5V-i.9633482.26062276802) |
| **Estimated base total** | | **Rp80,000–170,000** | |

## Exact preamp & power-filter components

Matches the refined circuit in [schematic/README.md](../schematic/README.md) and [practice-amp.asc](../schematic/ltspice/practice-amp.asc). Use 1/4 W, 1% metal film resistors and capacitors rated for at least 10 V or 16 V.

| Component | Qty | Value / Spec | Ref | Role |
| --- | ---: | --- | --- | --- |
| Dual op-amp IC | 1 | MCP6002-I/P (DIP-8 through-hole) | `U1`/`U2` | Preamp + `VREF` buffer |
| IC socket | 1 | 8-pin DIP socket | — | Protects the IC when soldering to perfboard |
| Resistor | 1 | 100 Ω | `Rfilt` | Preamp 5 V RC noise filter |
| Resistor | 1 | 10 kΩ | `Rprot` | Input static (ESD) & RF protection |
| Resistor | 2 | 47 kΩ | `RrefTop`, `RrefBottom` | ~2.5 V virtual ground divider |
| Resistor | 2 | 100 kΩ | `Rg`, `Rf` | Preamp gain (~2×) |
| Resistor | 1 | 1 MΩ | `Rbias` | High-impedance guitar input bias |
| Capacitor | 1 | 47 nF (film or NP0 ceramic) | `Cin` | Input AC coupling |
| Capacitor | 1 | 100 nF (ceramic) | `Cdec` | MCP6002 high-frequency power bypass |
| Capacitor | 1 | 1 µF (film preferred, or electrolytic) | `Cout` | Preamp-to-PAM8403 AC coupling |
| Capacitor | 1 | 47 µF (electrolytic) | `Cref` | Virtual ground divider filter |
| Capacitor | 1 | 100 µF (electrolytic) | `Cfilt` | Preamp 5 V RC noise filter |
| Capacitor | 1 | 470 µF (electrolytic) | `Cbulk` | Main 5 V bulk decoupling for PAM8403 |

## Optional items

| Optional item | Estimated extra cost | Shopee Indonesia |
| --- | ---: | --- |
| 5 V USB charger | Rp25,000–50,000 | [5 V, 2 A USB charger](https://shopee.co.id/Adaptor-USB-EVINIX-5V-2A-Kepala-Charger-USB-i.165046378.29003769795) |
| Enclosure | Rp20,000–45,000 | [Plastic project enclosures](https://shopee.co.id/search?keyword=box%20project%20plastik%20elektronik) |

## Prototyping & test gear needed

These are not included in the base budget above, but are needed to assemble and run the checks in [tests/README.md](../tests/README.md):

- **Solderless breadboard and jumper wires** — Recommended for testing the preamp before soldering to perfboard.
- **Digital multimeter** — Needed to verify the ~5.0 V supply rail, filtered preamp rail (`VCC_PRE`), and ~2.5 V bias (`VREF_BUF`) before plugging in a guitar.
- **Soldering iron, wire cutters/strippers, and a 6.35 mm guitar cable** (plus a passive electric guitar for listening tests).

## Practical build notes

- **SMD vs. through-hole MCP6002:** Prefer the through-hole **MCP6002-I/P (DIP-8)** with an 8-pin DIP socket if you can find it. The Shopee link above is for the **MCP6002-I/SN (SOP-8 SMD)**, which requires soldering onto an [SOIC-8 to DIP-8 adapter](https://shopee.co.id/search?keyword=adapter%20SOIC8%20DIP8) with pin headers to use on a breadboard or perfboard.
- **Two power switches:** Both the switched USB cable and the PAM8403 volume knob have built-in power switches. Keeping the switched USB cable is cleaner because it cuts 5 V to both boards at once—just make sure the PAM8403 knob is clicked ON when testing.
- **Power supply noise tip:** Cheap USB wall chargers can introduce hum or high-pitched whine. Test first with a **5 V USB power bank** (battery) for dead-quiet power; this makes it easy to tell whether any noise comes from a wall charger or your wiring.
- **Speaker enclosure:** Running the speaker in open air is fine for the first bench test, but it will sound thin with very little bass because front and back sound waves cancel out. Mounting it in a simple plastic, wood, or cardboard box will noticeably improve the sound.
