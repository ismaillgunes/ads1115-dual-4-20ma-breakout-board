# ADS1115 Dual 4-20 mA Breakout Board

This is a low-cost board for reading passive (2-wire, loop-powered) 4-20 mA sensors with a microcontroller. Pressure, level and temperature transmitters often come with this kind of output.

You connect 24 V and up to two sensors. The board powers the sensors, turns their current into a voltage, and measures it with a 16-bit ADS1115. Your microcontroller reads the result over I2C. The parts for one board cost **under 5 USD**.

![Board, top side](images/board-top.png)

> **An earlier version of this board was built and tested.** The files here include later changes, such as a larger C11 and a few different part numbers, and this exact revision has not been built yet. It passes KiCad's electrical and design rule checks without errors. The numbers on this page are calculated. If you build one, please open an issue and share how it went.

## What you get

- Two inputs for passive 4-20 mA sensors, each with a 100 Ω 0.1 % shunt resistor
- An ADS1115 at I2C address 0x48, or 0x49 if you move one resistor
- 24 V for the sensors, which your code can switch on and off with the `EN` pin
- A way to check from software that the sensor supply is really there
- A power LED
- A board of about 42 x 25 mm, with two layers and all parts on one side

## Read this before you connect anything

To keep the board cheap and small, it has very little protection. Please keep these points in mind:

- **Switch the 24 V supply off before you plug it in.** Connecting a live cable can cause a voltage spike on the input.
- **Check + and - twice.** There is no fuse, and no reverse polarity or surge protection. Use a regulated 24 V supply with a current limit.
- **Don't short a sensor's + and - terminals.** That puts the full 24 V across the 100 Ω shunt and can burn it.
- **The board is not isolated.** The 24 V ground and your microcontroller's ground are the same.
- **You need to bring your own 3.3 V.** The board has no regulator, so the ADC runs from your microcontroller board.

It is made for passive sensors only. Don't connect active transmitters, the kind that supply the loop current themselves.

## Connections

### J5: 24 V input

| Pin | Label | Function |
|---|---|---|
| 1 | +24V | 24 V DC input |
| 2 | GND | Ground |

### J4 and J9: sensors

| Channel | Connector | + terminal | - terminal | ADC input |
|---|---|---|---|---|
| CH1 | J4 | pin 2 | pin 1 | AIN0 |
| CH2 | J9 | pin 1 | pin 2 | AIN1 |

The sensor's + wire goes to `+` and its other wire goes to `-`. The `+` terminals carry the switched 24 V.

### J6: microcontroller

Pin 1 is the square pad, next to the `SDA` label.

| Pin | Label | Function |
|---|---|---|
| 1 | SDA | I2C data, 4.7 kΩ pull-up to 3.3 V on board |
| 2 | SCL | I2C clock, 4.7 kΩ pull-up to 3.3 V on board |
| 3 | EN | Sensor supply enable, active high |
| 4 | GND | Ground |
| 5 | 3V3 | 3.3 V supply **input** for the ADC |

The board pulls `EN` low, so the sensors stay off until your code sets it high. If your readings are stuck at zero, check this first.

## How it works

```text
24 V (J5) -> ferrite filter -> Q1 switch (EN) -> sensor + ... sensor - -> 100 Ω shunt -> GND
                                                                   |
                                                                   +-> RC filter -> ADS1115 -> I2C (J6)
```

The sensor current flows through a 100 Ω resistor, so 4-20 mA becomes 0.4-2.0 V. A simple 4.7 kΩ / 100 nF filter (about 340 Hz) removes noise before the signal reaches the ADC.

## Reading the values

| ADC input | Signal | Conversion |
|---|---|---|
| AIN0 | CH1 current | I (mA) = V × 10 |
| AIN1 | CH2 current | I (mA) = V × 10 |
| AIN2 | Loop supply voltage | V_loop = V × 13.2 |
| AIN3 | Connected to GND | not used |

Use single-ended mode. For the ADC range you have two sensible choices:

| ADC range | Resolution | Highest current |
|---|---|---|
| ±2.048 V | 0.625 µA | 20.48 mA |
| ±4.096 V | 1.25 µA | see below |

±2.048 V gives the finest resolution, but it stops just above 20 mA. Many transmitters report a fault by going to 21 mA or more, so pick ±4.096 V if you want to catch that. The input still has to stay below the 3.3 V supply, which works out to 33 mA.

To turn the current into a real value, use your sensor's range:

```text
value = min + (I - 4) / 16 * (max - min)        I in mA
```

For example, a 0-10 bar sensor at 12 mA reads 5 bar.

If you see much less than 4 mA, look for a broken wire, an unpowered sensor, or `EN` left low. Sensors also need some time to start after `EN` goes high; the datasheet will tell you how long. AIN2 is good enough to tell whether the supply is there, but don't use it as a precise voltmeter.

## Resistor options

| Resistor | Default | Purpose |
|---|---|---|
| R42 | fitted | I2C address 0x48 |
| R43 | not fitted | I2C address 0x49 |
| R41 | not fitted | Bypasses Q1, so the sensors are always powered |

**Never fit R42 and R43 together: that shorts 3.3 V to ground.** To change the address, move the 0 Ω resistor from R42 to R43.

## Bill of materials

| Reference | Qty | Value | Package | Part number |
|---|---|---|---|---|
| U4 | 1 | ADS1115 | VSSOP-10 | ADS1115IDGSR |
| Q1 | 1 | P-MOSFET, -60 V | SOT-23 | SI2309CDS-T1-GE3 |
| Q9 | 1 | NPN, 40 V | SOT-23 | MMBT3904LT1G |
| D8 | 1 | Green LED | 0603 | HL-PST-1608U51GC |
| FB1 | 1 | Ferrite, 150 Ω at 100 MHz, 3 A | 0805 | LCB2012-151Y-N |
| C11 | 1 | 1 µF, 50 V, X7R | 0805 | CL21B105KBFNNNE |
| C17, C18, C19, C20, C21 | 5 | 100 nF, 50 V, X7R | 0603 | CC0603KRX7R9BB104 |
| R20, R22 | 2 | 100 Ω, 0.1 %, 25 ppm/°C | 0805 | TC0525B1000T5G |
| R21, R23, R30, R31 | 4 | 4.7 kΩ, 5 % | 0603 | RC0603JR-074K7L |
| R24 | 1 | 1 MΩ, 1 % | 0603 | RC0603FR-071ML |
| R25 | 1 | 82 kΩ, 1 % | 0603 | TC0325F8202T5C |
| R36, R45 | 2 | 22 kΩ, 5 % | 0603 | RC0603JR-0722KL |
| R38, R39 | 2 | 10 kΩ, 1 % | 0603 | RC0603FR-0710KL |
| R40 | 1 | 100 kΩ, 1 % | 0603 | RC0603FR-07100KL |
| R42 | 1 | 0 Ω | 0603 | 0603SAF0000T5E |
| R41, R43 | - | 0 Ω, not fitted | 0603 | 0603SAF0000T5E |
| J4, J5, J9 | 3 | Screw terminal, 2-pole, 5.0 mm | THT | DG128-5.0-02P-14-00AH |
| J6 | 1 | Pin header, 1x5, 2.54 mm | THT | L-KLS1-207-1-05-S |

All parts were in stock at Özdisan when the list was made. The resistors, capacitors, LED and header are ordinary parts, so equivalents with the same ratings and package will do. Keep the 0.1 % tolerance for R20 and R22, because they set the accuracy of the measurement.

## Opening the project

Open `ads1115-dual-4-20ma-breakout-board.kicad_pro` with KiCad 10. The terminal block footprint, its 3D model and the custom symbols come with the project, so there is nothing else to install. The notes on the schematic are in Turkish.

| Path | Contents |
|---|---|
| `*.kicad_sch`, `*.kicad_pcb` | Schematic and board layout |
| `*.kicad_dru` | Custom design rules |
| `breakout.kicad_sym`, `breakout.pretty`, `breakout.3dshapes` | Project symbols, footprint and 3D model |
| `images` | Board renders |
| `LICENSE` | CERN-OHL-P v2 licence text |

![Board, bottom side](images/board-bottom.png)

## License

This source describes Open Hardware and is licensed under the CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P-2.0). See [LICENSE](LICENSE) for the full text.

In short: use it, change it, build it, even sell it, as long as you keep the notices. It comes as is, without any warranty.

The 3D model of the terminal block in `breakout.3dshapes` was downloaded from [SnapEDA (now SnapMagic)](https://www.snapeda.com). It is not covered by the CERN licence. SnapMagic licenses it under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) with its [Design Exception 1.0](https://support.snapmagic.com/en/articles/2957815-what-is-the-design-exception-1-0).
