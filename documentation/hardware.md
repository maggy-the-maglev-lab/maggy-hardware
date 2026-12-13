# Maggy v4.4

Beware that this document might fall out of sync with the current design. When in doubt, cross-reference with the latest design schematic. 

- [Overview](#overview)
- [Teensy 4.1](#teensy-41)
- [Sensors](#sensors)
- [Motor drivers and solenoids](#motor-drivers-and-solenoids)
- [Current measurement](#current-measurement)
- [Power supply](#power-supply)
- [Indicators and test points](#indicators-and-test-points)
- [Known issues](#known-issues)

## Overview

Maggy levitates a disk magnet above a ring of four permanent magnets. Four solenoids inside the ring keep the disk centred, based on measurements from five magnetic sensors underneath it. A Teensy 4.1 reads the sensors and runs the controller.

## Teensy 4.1

The Teensy 4.1 is seated on two rows of female headers. It is powered from the board's 5 V rail through its VIN pin, and communicates with a computer through its own micro-USB port (the USB-C port on the board only supplies power). The Teensy's own 3.3 V output is not used, instead the board has a separate 3.3 V regulator.

| Teensy pin | Net          | Connected to                          |
| ---------- | ------------ | ------------------------------------- |
| 2, 3       | +X1, +X2     | IN1, IN2 of U4 (+X driver)            |
| 4, 5       | -Y1, -Y2     | IN1, IN2 of U2 (−Y driver)            |
| 6, 7       | -X1, -X2     | IN1, IN2 of U3 (−X driver)            |
| 8, 9       | +Y1, +Y2     | IN1, IN2 of U5 (+Y driver)            |
| 11         | SPI_MOSI     | All sensors                           |
| 12         | SPI_MISO     | All sensors                           |
| 13         | SPI_SCLK     | All sensors                           |
| 20 (A6)    | CUR_+Y       | Output of U13                         |
| 21 (A7)    | CUR_-X       | Output of U10                         |
| 22 (A8)    | CUR_+X       | Output of U12                         |
| 23 (A9)    | CUR_-Y       | Output of U9                          |
| 24–28      | SPI_CS_1–5   | Chip select of U14–U18                |
| 29         | TMAG_ALERT   | ALERT of all sensors                  |
| VIN        | +5V          | Output of U8                          |

Pin 13 is also connected to the orange LED on the Teensy, so that LED flickers with the SPI clock and cannot be used as a status LED.

## Sensors

The board has five [TMAG5170](https://www.ti.com/product/TMAG5170) 3-axis Hall effect sensors, of the A2 variant with measurement ranges of ±75, ±150 and ±300 mT. Their arrangement is described below.

| Sensor | Chip select | Teensy pin | Position         |
| ------ | ----------- | ---------- | ---------------- |
| U14    | SPI_CS_1    | 24         | 8 mm from centre |
| U15    | SPI_CS_2    | 25         | Centre           |
| U16    | SPI_CS_3    | 26         | 8 mm from centre |
| U17    | SPI_CS_4    | 27         | 8 mm from centre |
| U18    | SPI_CS_5    | 28         | 8 mm from centre |

All sensors share one SPI bus and have their own chip select line, each pulled up to 3.3 V. Their ALERT outputs are tied together on TMAG_ALERT, which is also pulled up.

The sensor footprint has its origin moved from the centre of the package to the centre of the sensing element, which is not in the middle of the package. Sensor positions on the PCB, including the 8 mm spacing above, therefore refer to where the field is measured. 

## Motor drivers and solenoids

Each solenoid is driven by an [A4950](https://www.allegromicro.com/en/products/motor-drivers/brush-dc-motor-drivers/a4950) full-bridge driver. The Teensy controls each driver with two PWM inputs, which set both the direction and the average voltage across the solenoid.

| Solenoid | Driver | Terminal | Sense resistor | Current sense | Teensy pins (IN1, IN2) |
| -------- | ------ | -------- | -------------- | ------------- | ---------------------- |
| +X       | U4     | J2       | R10            | U12           | 2, 3                   |
| −X       | U3     | J3       | R6             | U10           | 6, 7                   |
| +Y       | U5     | J4       | R11            | U13           | 8, 9                   |
| −Y       | U2     | J1       | R5             | U9            | 4, 5                   |

The current limit on the drivers is set by the 0.3 Ω resistor on the LSS pin and the voltage on VREF, which is tied to 3.3 V:

$$I_{\text{trip}} = \frac{V_\text{REF}}{10 \cdot R_\text{S}} = \frac{3.3\ \text{V}}{10 \cdot 0.3\ \Omega} = 1.1\ \text{A}$$

The solenoids have a resistance of about 4 Ω (see [sourcing.md](./sourcing.md)), so without the limit they would each draw about 3 A at 12 V.

## Current measurement

The current through each solenoid is measured by an [INA214](https://www.ti.com/product/INA214) current sense amplifier with a gain of 100 V/V across a 15 mΩ shunt. The amplifier is bidirectional around a 1.65 V reference, so

$$V_\text{OUT} = 1.65\ \text{V} + 100 \cdot 15\ \text{m}\Omega \cdot I = 1.65\ \text{V} + 1.5\ \tfrac{\text{V}}{\text{A}} \cdot I$$

The 1.65 V reference (+1V65) is generated using a voltage divider from 3.3 V. 

## Power supply

The board is powered through USB-C by a USB Power Delivery charger. The CH224A on the board negotiates requests 12 V from the charger, and if the charger cannot supply 12 V, the CH224A falls back to a lower voltage. In many cases, this will be 9V, which is a common voltage for smartphone charging. The USB data lines only connect to the CH224A, which uses them to detect the charger type.

VBUS powers the motor drivers directly, with electrolytic capacitors and several ceramic capacitors for bulk and local decoupling. 

The +5V and +3V3 voltage levels on the board are generated by two LM1117 linear regulators in series. 

The different voltage levels present on the board are presented using four LEDs.
