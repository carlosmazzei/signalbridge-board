<!-- markdownlint-disable MD033 MD041 -->
<div align="center">
<img src="https://github.com/carlosmazzei/signalbridge-controller/blob/main/assets/logo-pimatrix-dark.png#gh-dark-mode-only" alt="Signalbridge" width="150">
<img src="https://github.com/carlosmazzei/signalbridge-controller/blob/main/assets/logo-pimatrix-light.png#gh-light-mode-only" alt="Signalbridge" width="150">
</div>
<!-- markdownlint-enable MD033 MD041 -->

# Signalbridge - Board

![kicad](https://img.shields.io/badge/KiCAD-v9-ff69b4)
[![License](https://img.shields.io/badge/License-CERN-blue)](LICENSE)

**A comprehensive, industrial-grade breakout board for the Raspberry Pi Pico with advanced I/O expansion and control capabilities.**

![Board Render Top](assets/signalbridge-top.png)
![Board Render Bottom](assets/signalbridge-bottom.png)

## Fabricated Board

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img src="assets/photo1.jpeg" alt="Fabricated Board - Photo 1" height="180">
  <img src="assets/photo2.jpeg" alt="Fabricated Board - Photo 2" height="180">
  <img src="assets/photo3.jpeg" alt="Fabricated Board - Photo 3" height="180">
</p>
<!-- markdownlint-enable MD033 -->

## Overview

Signalbridge is a feature-rich breakout board designed to unlock the full potential of the Raspberry Pi Pico microcontroller. This board transforms the Pico into a powerful controller suitable for industrial automation, IoT projects, robotics, and educational applications.

> [!TIP]
> This board is designed for the Raspberry Pi Pico.

Related repos:

- [Signalbridge breakout board](https://github.com/carlosmazzei/signalbridge-board) (This repo)
- [Signalbridge test suite](https://github.com/carlosmazzei/signalbridge-test-suite)
- [Signalbridge firmware](https://github.com/carlosmazzei/signalbridge-controller)

### Key Highlights

- **DC Input**: 4.2V to 18V (9V to 12V recommended), regulated to 3.3V/3A for the board and its connectors
- **16-Channel Analog Inputs**: One Pico ADC input expanded through a 16:1 multiplexer, with a 3.0V reference
- **8×8 Key / Encoder Matrix**: Multiplexed rows and columns, with one diode per key position
- **Communication Interfaces**: I2C, UART, and 7 SPI connectors with individual chip selects
- **LED Matrix Controller**: TM1639 driving up to 8 segments × 8 grids
- **PWM Output**: Low-side MOSFET output with 3-pin connector
- **Power LED**: Lights when the 3.3V rail is on
- **Mounting**: 4× M2 mounting holes, connected to GND
- **Input Protection**: Resettable fuse, TVS diode, and P-channel MOSFET for reverse polarity (see [Known Limitations](#known-limitations) for the PWM output)

## Project Structure

```text
signalbridge-board/
├── pi_controller.kicad_{pro,sch,pcb,dru,prl}  # Main KiCad 9 project
├── fp-lib-table, sym-lib-table                # KiCad library tables
├── fabrication-toolkit-options.json           # Fabrication-Toolkit settings
├── library/                                   # Custom symbols & footprints
├── assets/                                    # Board renders & logos
├── datasheets/                                # Component datasheets (PDF)
├── jlcpcb/                                    # Fabrication outputs (gerbers, BOM, CPL)
└── docs/
    └── PRODUCTION_CHECKLIST.md                # PCBA production & test-point checklist
```

The `jlcpcb/` folder name is referenced by `.github/workflows/release_jlcpcb.yml`; the `library/` folder and the root `pi_controller.*` files are referenced by `fp-lib-table` / `sym-lib-table`. Renaming any of these will break the project.

## Features
### Power Management

- **Input Voltage**: 4.2V to 18V DC via barrel jack J2 (9V to 12V recommended)
- **Regulation**: AP62300TWU buck converter providing 3.3V at up to 3A
- **Protection**: Resettable fuse (F1), TVS diode (D66), and reverse-polarity P-channel MOSFET (Q3)
- **Bypass**: Solder jumper JP1 bypasses Q3, removing the reverse-polarity protection
- **Pico Supply**: The Pico is powered only through its own USB connector. The DC input does not feed it, and USB does not feed the board's 3.3V rail, so **both supplies are needed**

### Analog Inputs (16-Channel)

- **Multiplexer**: CD74HC4067 16:1 analog multiplexer, read on GPIO26 (ADC0)
- **Resolution**: 12-bit ADC (0-4095 digital values)
- **Voltage Range**: 0V to 3.0V, set by the reference
- **Reference**: LM4040 3.0V shunt reference (VDDA), which also supplies the analog connectors
- **Channel Selection**: 4 GPIO lines
- **Connectors**: 16× 3-pin JST ZH (1.5mm pitch)

### Keypad Matrix Interface (8×8)

- **Matrix Size**: 8 rows × 8 columns (64 positions)
- **Connectors**: 8× 2×8 pin headers (2.54mm), one per row (JR1-JR8)
- **Columns**: 74HC138 decoder, active low
- **Rows**: CD74HC4051 multiplexer, read on GPIO9, with 3.3kΩ pull-ups
- **Diodes**: One BAT54J Schottky per position, to prevent ghosting

### Communication Interfaces

#### I2C Interface

- **Pins**: SDA (GPIO4), SCL (GPIO5)
- **Pull-ups**: 2.2kΩ to 3.3V
- **Connector**: J30, 4-pin JST ZH (3V3, SDA, SCL, GND)
- **Voltage**: 3.3V logic levels

#### UART Interface

- **Pins**: TX (GPIO12), RX (GPIO13)
- **Connector**: J31, 4-pin JST ZH (3V3, TX, RX, GND)
- **Voltage**: 3.3V logic levels

#### SPI Interfaces (7 Connectors)

- **Connectors**: JSPI1-JSPI7, 6-pin JST ZH (3V3, MOSI, MISO, SCLK, CS, GND)
- **Shared Bus**: Common MOSI, MISO, SCLK with individual chip selects (CS2-CS8)
- **Chip Selects**: Generated by a 74HC138 decoder; CS1 is used by the onboard TM1639

### Display Controller

- **IC**: TM1639 LED display controller, on the SPI bus (DIO on MOSI, CLK on SCLK, STB on CS1)
- **Capability**: 8 segments × 8 grids, with adjustable brightness
- **Connectors**: 8× 2×8 pin headers (2.54mm), one per segment (see [LED Matrix Connectors](#led-matrix-connectors))
- **Key Scanning**: Not connected; keys use the separate matrix

### Additional I/O

- **PWM Output**: J1, low-side switch (AOD4184A) driven by GPIO28 through an inverting stage
- **Test Points**: GND, VDDA, LED, 3.3V (marked VDD), PWM signal, and protected input (marked P-FET)

## Technical Specifications

### Electrical Characteristics

| Parameter             | Min | Typ | Max  | Unit |
| --------------------- | --- | --- | ---- | ---- |
| Input Voltage         | 4.2 | 9.0 | 18.0 | V    |
| Analog Input Range    | 0   | -   | 3.0  | V    |
| Current per ZH Pin    | -   | -   | 1.0  | A    |
| Output Voltage        | -   | 3.3 | -    | V    |
| Output Current        | -   | -   | 3.0  | A    |
| ADC Resolution        | -   | 12  | -    | bits |
| ADC Reference         | -   | 3.0 | -    | V    |
| Operating Temperature | -20 | 25  | 85   | °C   |

### Physical Dimensions

- **PCB Size**: 99.7 × 91.3 mm
- **Mounting Holes**: 4× M2 holes (2.2 mm)
- **Connector Types**: JST ZH (1.5 mm), 2×8 pin headers (2.54 mm), DC barrel jack
- **Layer Count**: 4-layer PCB design

## Hardware Setup

Connector pinouts are printed on the back of the board.

### 1. Power Connection

- DC Input: Connect 4.2V to 18V DC, center positive, to J2 (9V to 12V recommended)
- USB: Connect a USB cable to the Raspberry Pi Pico

Both are required: the DC input powers the board, and USB powers the Pico.

### 2. Analog Inputs (AN1-AN16)

- Signal Range: 0V to 3.0V
- Connector: 3-pin JST ZH
- Pinout: 1 VDDA (3.0V), 2 Signal, 3 GND

VDDA is a low-current reference. Use it for potentiometers, not to power other circuits.

### 3. Key / Encoder Matrix (JR1-JR8)

- One header per row (R1-R8 on the board)
- Odd pins 1 to 15: columns C1 to C8
- Even pins 2 to 16: the row line
- Connect each key between a column pin and the row pin next to it

### 4. Communication Interfaces

- I2C (J30): 1 3V3, 2 SDA, 3 SCL, 4 GND
- UART (J31): 1 3V3, 2 TX, 3 RX, 4 GND
- SPI (JSPI1-JSPI7): 1 3V3, 2 MOSI, 3 MISO, 4 SCLK, 5 CS, 6 GND

### 5. PWM Output (J1)

- Pinout: 1 supply (marked 9V), 2 switched output, 3 GND
- Connect the load between pins 1 and 2. Pin 1 carries the DC input voltage, whatever it is
- Maximum 1A, limited by the connector
- Add an external flyback diode for inductive loads such as motors, relays, and solenoids

### LED Matrix Connectors

Each header carries one segment on its odd pins. The even pins 16 to 2 carry grids G1 to G8.

| Label | Connector | TM1639 output |
| ----- | --------- | ------------- |
| S1    | J33       | SEG1          |
| S2    | J34       | SEG2          |
| S3    | J32       | SEG3          |
| S4    | J35       | SEG4          |
| S5    | J27       | SEG9          |
| S6    | J26       | SEG10         |
| S7    | J28       | SEG11         |
| S8    | J29       | SEG12         |

Boards made before the silkscreen fix ([#13](https://github.com/carlosmazzei/signalbridge-board/issues/13)) show S1 on all eight headers. Use the connector positions above: S1 is the header nearest the key matrix, and S8 is the one at the corner mounting hole.

## Assembly Instructions

### Required Components

- 1× Raspberry Pi Pico (with headers soldered)
- 1× Assembled Signalbridge board
- JST ZH cables (1.5mm pitch) and 2.54mm sockets for your application
- DC power supply (9V to 12V recommended) and a USB cable

### Assembly Steps

1. **Inspect PCB**: Check for any manufacturing defects
2. **Test Power**: With the Pico removed, connect the DC supply to J2, then check for 3.3V at TP4 and that the LED is on
3. **Install Raspberry Pi Pico**: Disconnect power and insert the Pico into sockets J3 and J4, with its USB connector at the board edge
4. **Connect Power**: Connect the DC supply and the Pico USB cable
5. **Test Interfaces**: Verify I2C, SPI, and ADC functionality

### Troubleshooting

- **No Power LED**: Check the DC supply. USB alone does not light this LED
- **Pico Not Running**: Check its USB cable. The DC input does not power the Pico
- **ADC Readings Incorrect**: Check for 3.0V at TP2 (VDDA); inputs above 3.0V read full scale
- **I2C Not Working**: Check the wiring and that the DC supply is on, since it feeds the pull-ups
- **PWM Load Always On**: Expected until the firmware drives GPIO28 high

## Pin Assignments

### Raspberry Pi Pico Pin Usage

| GPIO | Function   | Description                             |
| ---- | ---------- | --------------------------------------- |
| 0    | COL_MUX_A  | Matrix column select A                  |
| 1    | COL_MUX_B  | Matrix column select B                  |
| 2    | COL_MUX_C  | Matrix column select C                  |
| 3    | ROW_MUX_C  | Matrix row select C                     |
| 4    | SDA        | I2C data                                |
| 5    | SCL        | I2C clock                               |
| 6    | ROW_MUX_A  | Matrix row select A                     |
| 7    | ROW_MUX_B  | Matrix row select B                     |
| 8    | CS_ROW     | Row multiplexer enable (active low)     |
| 9    | ROW_INPUT  | Selected row input                      |
| 10   | SPI_MUX_A  | SPI chip select A                       |
| 11   | ADC_MUX_D  | ADC channel select D                    |
| 12   | UART0_TX   | UART transmit                           |
| 13   | UART0_RX   | UART receive                            |
| 14   | SPI_MUX_B  | SPI chip select B                       |
| 15   | SPI_MUX_C  | SPI chip select C                       |
| 16   | MISO       | SPI master in, slave out                |
| 17   | CS_COL     | Column decoder enable (active high)     |
| 18   | SCLK       | SPI clock                               |
| 19   | MOSI       | SPI master out, slave in                |
| 20   | ADC_MUX_A  | ADC channel select A                    |
| 21   | ADC_MUX_B  | ADC channel select B                    |
| 22   | ADC_MUX_C  | ADC channel select C                    |
| 26   | ADC0       | Multiplexed analog input                |
| 27   | SPI_MUX_CS | Chip select enable (active high)        |
| 28   | PWM_OUT    | PWM output (inverted: high = load off)  |

In every select group, A is the least significant bit. For example, ADC select 0 is AN1 and 15 is AN16.

### SPI Chip Select Assignments

The selected output goes low while SPI_MUX_CS is high. All outputs are high while it is low.

| Signal | Select (C B A) | Device          |
| ------ | -------------- | --------------- |
| CS1    | 0 0 0          | Onboard TM1639  |
| CS2    | 0 0 1          | JSPI1           |
| CS3    | 0 1 0          | JSPI2           |
| CS4    | 0 1 1          | JSPI5           |
| CS5    | 1 0 0          | JSPI3           |
| CS6    | 1 0 1          | JSPI4           |
| CS7    | 1 1 0          | JSPI6           |
| CS8    | 1 1 1          | JSPI7           |

## Known Limitations

These apply to Revision 1. Proposed fixes are in [Next Revision Review Items](#next-revision-review-items).

- **TM1639 supply**: It runs from 3.3V, below the 4.5V to 5.5V its datasheet characterizes. Operation is not guaranteed by the manufacturer, and high forward voltage LEDs (blue, white) may be dim.
- **PWM output at startup**: The load is on whenever GPIO28 is not driven, including during boot or with the Pico unpowered.
- **PWM output protection**: J1 is connected before the fuse and the reverse-polarity MOSFET, and has no flyback diode.
- **Input voltage margin**: The regulator's absolute maximum is 20V, while the TVS diode clamps at about 29V. At 18V there is little margin for surges.

## Safety and Compliance

### Electrical Safety

- Input voltage: 4.2V to 18V DC only (9V to 12V recommended)
- Maximum current: 3A total on the 3.3V rail, 1A per JST ZH pin
- ESD: The signal connectors have no dedicated ESD protection
- Reverse polarity: The 3.3V supply is protected by a P-channel MOSFET; the PWM output is not

### Usage Guidelines

- Do not exceed maximum input voltage (18V)
- Ensure proper grounding for all analog measurements
- Use appropriate wire gauge for current requirements
- Follow proper ESD handling procedures

## License

This project is released under the [**CERN Open Hardware Licence**](LICENSE).

## Contributing

We welcome contributions to improve Signalbridge! Here's how you can help:

### Hardware Improvements

- PCB layout optimizations
- Additional connector options
- Component substitutions for better availability
- Cost reduction improvements

### Software Development

- Additional driver libraries
- Example projects
- Documentation improvements
- Bug fixes and optimizations

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Issue Reporting

Please use GitHub Issues to report:

- Hardware design problems
- Software bugs
- Documentation errors
- Feature requests

## Support

### Community Support

- **GitHub Issues**: Report bugs and request features
- **Discussions**: General questions and project sharing
- **Wiki**: Community-maintained documentation

### Documentation

- **Schematic**: Detailed circuit diagrams
- **PCB Layout**: Layer stackup and routing
- **Assembly Guide**: Step-by-step assembly instructions
- **User Manual**: Comprehensive usage guide

## Acknowledgments

- **Raspberry Pi Foundation** for the excellent Pico microcontroller
- **KiCad Development Team** for the outstanding PCB design tools
- **Open Source Community** for inspiration and shared knowledge
- **Component Manufacturers** for detailed datasheets and application notes

## Roadmap

### Next Revision Review Items

Suggestions from the Revision 1 review. None are implemented yet, and each needs design validation. Items marked *High* address the [Known Limitations](#known-limitations).

#### Power

- [ ] **High**: Power the Pico from the DC input by feeding VSYS through a Schottky diode, so USB becomes optional
- [ ] **High**: Add surge margin at the input. Either limit the input to 12V and use a lower-voltage TVS (an SMBJ12A clamps at about 20V, right at the regulator's limit), or choose a regulator rated above the present TVS clamp of about 29V
- [ ] **Medium**: Connect the remaining Pico GND pins (3, 8, 18, 23, 28, 38). Only pins 13 and 33 are connected today
- [ ] **Medium**: Protect VDDA against short circuits. A short at an analog connector dissipates about 0.23W in R6, which is rated 0.1W

#### LED Controller

- [ ] **High**: Supply the TM1639 from a new 5V rail, and buffer DIO, CLK, and STB with 5V logic that accepts 3.3V inputs (such as 74AHCT). The same rail could feed the Pico VSYS diode

#### PWM Output

- [ ] **High**: Keep the load off by default, during boot and with the Pico unpowered
- [ ] **High**: Move the output behind the fuse and reverse-polarity protection, sizing both for the load current
- [ ] **High**: Add a flyback diode for inductive loads
- [ ] **Medium**: Use a connector rated for the intended load. The JST ZH allows 1A, but the schematic note says 5A
- [ ] **Medium**: Clamp the Q1 gate voltage. It follows the DC input, up to 18V against a ±20V maximum

#### Inputs and Interfaces

- [ ] **Medium**: Add ESD protection to the external connectors
- [ ] **Medium**: Add series resistors and overvoltage clamping to the analog inputs
- [ ] **Low**: Add series resistors to SCLK and MOSI to reduce ringing on long cables

#### Mechanical, Test, and Manufacturing

- [ ] **Medium**: Add fiducials for assembly; the board has none
- [ ] **Medium**: Record the F1 part number and its voltage and current ratings in the schematic
- [ ] **Low**: Consider M3 mounting holes in place of M2
- [ ] **Low**: Add a reset button on the Pico RUN pin
- [ ] **Low**: Rename the J1 "9V" label to "VIN", since it carries the input voltage
- [ ] **Low**: Use one part number for the 2×8 headers in the schematic and BOM
- [ ] **Low**: Apply JLCPCB rotation offsets when generating the CPL
- [ ] Update the revision on the silkscreen, schematic, and PCB title block

#### Test Points

Revision 1 has six: TP1 (GND), TP2 (VDDA), TP3 (LED), TP4 (3.3V), TP5 (PWM signal), and TP6 (protected input). Suggested additions:

| Priority | Signal | Pick up at | Purpose |
| -------- | ------ | ---------- | ------- |
| High | DC input | J2 pin 1 | With TP6, isolates faults in the fuse and Q3 |
| High | Input after the fuse | F1 pin 2 | Tells an open fuse from a Q3 fault |
| High | GND (2 or more) | Near the power supply and near U5/U6 | Short ground return for the probe; TP1 is the only one today |
| High | ADC0 | U2 pin 1 | Checks the analog multiplexer output against the ADC reading |
| High | PWM gate | Q1 pin 1 | Checks the gate drive level and edges |
| High | PWM output | J1 pin 2 | Checks switching and inductive spikes at the load |
| Medium | SCLK, MOSI, MISO | U6 pins 7 and 6, J4 pin 1 | Bus debugging with cables connected |
| Medium | CS1 | U6 pin 8 | TM1639 select, not available on any connector |
| Medium | SPI_MUX_CS | U5 pin 6 | Chip select decoder enable |
| Medium | ROW_INPUT | U8 pin 3 | Matrix reading at the Pico input |
| Medium | CS_COL, CS_ROW | U7 pin 6, U8 pin 6 | Matrix scan timing |
| Medium | Pico 3V3, VSYS | J4 pins 16 and 19 | Checks the Pico supply separately from the board 3.3V |
| Medium | RUN | J4 pin 10 | Lets a test fixture reset the Pico |
| Low | SDA, SCL, TX, RX | J30, J31 | Already reachable on the connector pins; useful for a test fixture |
| Low | Regulator EN | U1 pin 5 | Lets a test fixture turn the 3.3V supply off by pulling it to GND |

Layout guidelines:

- Keep all test points on the back, as today, so one fixture reaches them with the Pico installed
- Use pads of at least 1.0mm (1.5mm to 2.0mm for power), at least 2.54mm apart, labelled with the signal name
- Place a GND point next to the power, SPI, and PWM groups
- Place pads directly on the trace, without stubs, on SCLK, MOSI, and ADC0
- Do not add pads to the regulator SW and FB nodes: the extra copper increases noise. Measure ripple at the output capacitors instead

### Version 2.0 Features (Planned)

- [ ] USB-C connector option
- [ ] CAN bus interface

### Long-term Goals

- [ ] Industrial enclosure design
- [ ] DIN rail mounting option
- [ ] Higher current power supply (5A)
- [ ] Isolated I/O options
- [ ] Professional certification (CE, FCC)

---

Made with care for the maker community

Signalbridge - Expanding the possibilities of Raspberry Pi Pico
