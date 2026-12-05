# Automatic Rechargeable LED Beacon Light

![Prototype build](https://raw.githubusercontent.com/dilshan/auto-led-beacon/refs/heads/main/resources/prototype.png)

A compact, battery-powered flashing LED beacon that switches itself on in the dark and off in daylight. It is designed for:

- Roadside and vehicle emergencies
- Animal repelling (for example, around farms and gardens)
- General warning and hazard indication

The circuit uses no microcontroller and needs no firmware. A light-dependent resistor (LDR) and a single HEF4093B Schmitt-trigger NAND IC handle dusk detection and flashing, and the board includes Li-ion charging and battery protection.

## Features

- Automatic dusk-to-dawn operation
- Adjustable light threshold
- Constant-current LED driver (about 0.6A – 0.7A, set by R108)
- On-board Li-ion charger with a 1A charge current
- Charge status indicators: red (charging) and green (charge complete)
- Battery protection against over-charge, over-discharge and over-current
- Input protection with a 2A resettable fuse and a reverse-polarity clamp diode
- On-board 18650 battery holder

## Components

The full bill of materials (BoM) is available in [BOM.md](BOM.md).

These items are needed in addition to the PCB and its on-board components.

| Item | Specification | Notes |
|---|---|---|
| DC power supply | 5V, 1.5A or 2A | For charging the battery |
| LED | 3 × 1W red LEDs **or** 1 × 3W red LED | Connect three 1W LEDs **in parallel** (see below) |
| Battery | 3.7V 18650 Li-ion cell, 3200mAh | |
| LED heatsink | Aluminium heatsink or aluminium-core (star) LED board | Required; use thermal paste or thermal adhesive |
| Wires | For the LED and DC input connections | Use wire rated for at least 1A |
| Enclosure | Weather-resistant, with a clear window or lens | Recommended for outdoor use |
| Hardware | M3 screws and spacers | For mounting the PCB |

**LED selection**

- A single cell supplies only 3.0V – 4.2V, so three red LEDs **cannot** be connected in series.
- Use LEDs of the same type and batch, so that they share current evenly when in parallel.
- A 3W LED must be a low-voltage red type (forward voltage of about 2.8V or less). Modules with LED dies in series will not work.
- The driver limits the **total** current to about 0.6A – 0.7A. The LEDs therefore run below their full 1W or 3W rating, which reduces heat and extends battery life.

## Assembly

The Gerber and drill files for PCB fabrication are in the [gerber](gerber) directory. The KiCad project is in the [design](design) directory.

1. **Solder the surface-mount parts.** Most of them are on the bottom side of the PCB. Check the orientation of the ICs, diodes, transistors and C101.
2. **Heat-sink the TP4056 (U102).** HS101 is a through-hole pad located under U102. If your TP4056 has an exposed thermal pad, solder it to the board through this hole.
3. **Solder the through-hole parts.** Fit the LDR (R102) and the status LEDs (D103 - green, D104 - red) on the bottom side. Fit the trimmer (RV101), R108 (1Ω, 2W) and the battery holder (BT101) on the top side.
4. **Mount the LED(s) on the heatsink**, then wire them to the board.
5. **Connect the external wiring:**

   | Terminal | Silkscreen | Connect to |
   |---|---|---|
   | J102 | LED+ | LED anode(s) |
   | J101 | LED- | LED cathode(s) |
   | J104 | +5V | DC supply positive |
   | J103 | GND | DC supply negative |

6. **Inspect the board** for solder bridges and cold joints.
7. **Insert the battery**, observing the polarity marked on the PCB. If there is no output, connect the 5V supply briefly to reset the protection circuit.
8. **Adjust the threshold.** Turn RV101 until the beacon starts flashing at the desired darkness level.

## Charging

Connect a 5V supply to J104 and J103. The red LED lights while charging, and the green LED lights when charging is complete. A full charge of a 3200mAh – 3600mAh cell takes roughly 4 – 5 hours.

For reliable charge termination, charge the unit while the beacon is not flashing (in a lit place, so that the LDR keeps it off).

**Warning**: The board does **not** monitor battery temperature. Do not charge it unattended, in direct sunlight, or below 0°C.
