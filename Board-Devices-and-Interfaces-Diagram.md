# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Schematic) provide the component-level wiring.

## AQIL — 1.2603.102

<a href="https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — AQIL — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png" alt="AQIL board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- BME280 + SCD41 on I²C; SFH2440 light input.
- Battery route is separate from USB / DC LDO.
- USB / DC → AMS1117; battery → enabled 3.3 V.

Schematic source: **AQIL ESP32C6 LoRa SCD41 SDK v1.2603.102.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 101 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/main/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| C8 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R22 | 10K0 | 1 | Supporting circuitry and interconnect |
| C33 | 100n 10V | 1 | Supporting circuitry and interconnect |
| JP5 | 12A-TB | 1 | Supporting circuitry and interconnect |
| R11 | 1M | 1 | GPIO, analogue, and local control |
| B1 | CR123A | 1 | Supporting circuitry and interconnect |
| PD1 | SFH2440 | 1 | GPIO, analogue, and local control |
| U1 | BME280 | 1 | I²C devices |
| S1 | SW | 1 | Serial interfaces and programming |
| S2 | SW | 1 | Serial interfaces and programming |
| C23 | 100n 10V | 1 | Serial interfaces and programming |
| D4 | 1N5819WS | 1 | Supporting circuitry and interconnect |
| JP3 | DNP | 1 | I²C devices |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| SJ3 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| SJ4 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| J2 | TYPE C | 1 | Serial interfaces and programming |
| C25 | 100n 10V | 1 | Serial interfaces and programming |
| C24 | 100n 10V | 1 | Serial interfaces and programming |
| R1 | 10K0 | 1 | Controller and host |
| R2 | 10K0 | 1 | Controller and host |
| R3 | 10K0 | 1 | Controller and host |
| R4 | 10K0 | 1 | Supporting circuitry and interconnect |
| U9 | CH340K | 1 | Serial interfaces and programming |
| R25 | 10K0 | 1 | Supporting circuitry and interconnect |
| R26 | 10K0 | 1 | Supporting circuitry and interconnect |
| D1 | RGB-CC | 1 | Supporting circuitry and interconnect |
| C1 | 12pF | 1 | Supporting circuitry and interconnect |
| C7 | 12pF | 1 | Supporting circuitry and interconnect |
| X1 | 32.768kHz | 1 | Controller and host |
| U10 | UMH3N | 1 | Serial interfaces and programming |
| U8 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| JP2 | PINHD-1X3R | 1 | Controller and host |
| SJ1 | PAD-SJ1W-CLOSED | 1 | Controller and host |
| U5 | SCD41 | 1 | I²C devices |
| C26 | DNP | 1 | Supporting circuitry and interconnect |
| C28 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| SJ6 | PAD-SJ1W-CLOSED | 1 | Serial interfaces and programming |
| C14 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U7 | AMS1117 3V3 | 1 | Supply and power distribution |
| C27 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C20 | 100n 10V | 1 | GPIO, analogue, and local control |
| C15 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C29 | 100n 10V | 1 | Supporting circuitry and interconnect |
| JP1 | DNP | 1 | I²C devices |
| C6 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C16 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C17 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| 3V1 | TP | 1 | Supporting circuitry and interconnect |
| VBAT | TP | 1 | Supporting circuitry and interconnect |
| VIN | TP | 1 | Supporting circuitry and interconnect |
| D5 | 1N5819WS | 1 | Supporting circuitry and interconnect |
| U3 | E22-900MM22S | 1 | SPI, radio, and storage |
| J1 | IPEX U.FL MHF1 | 1 | SPI, radio, and storage |
| JP4 | 2P | 1 | Supporting circuitry and interconnect |
| C12 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C11 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| R20 | 10K0 | 1 | SPI, radio, and storage |
| C13 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R17 | 10K0 | 1 | SPI, radio, and storage |
| R19 | 10K0 | 1 | SPI, radio, and storage |
| C21 | 100n 10V | 1 | SPI, radio, and storage |
| R21 | 10K0 | 1 | SPI, radio, and storage |
| U2 | ESP32-C6 | 1 | Controller and host |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C3 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| R9 | 10K0 | 1 | SPI, radio, and storage |
| R8 | 10K0 | 1 | SPI, radio, and storage |
| R10 | 10K0 | 1 | SPI, radio, and storage |
| R15 | 10K0 | 1 | SPI, radio, and storage |
| R13 | 10K0 | 1 | I²C devices |
| R14 | 10K0 | 1 | I²C devices |
| R16 | 10K0 | 1 | Serial interfaces and programming |
| R18 | 10K0 | 1 | Serial interfaces and programming |
| U6 | P24C64C | 1 | I²C devices |
| C18 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C19 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| SJ7 | PAD-SJ1W-CLOSED | 1 | Supporting circuitry and interconnect |
| C30 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C31 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C32 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| U4 | 2N7002DW | 1 | GPIO, analogue, and local control |
| C10 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C2 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C22 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D2 | Red | 1 | Supporting circuitry and interconnect |
| SJ2 | PAD-SJ1W | 1 | SPI, radio, and storage |
| R6 | 10K0 | 1 | Supporting circuitry and interconnect |
| LIGHT | TP | 1 | GPIO, analogue, and local control |
| GP1 | TP | 1 | Controller and host |
| JP7 | DNP | 1 | Supporting circuitry and interconnect |
| R23 | 10K0 | 1 | Supporting circuitry and interconnect |
| R24 | 10K0 | 1 | Supporting circuitry and interconnect |
| R27 | 10K0 | 1 | Controller and host |
| D3 | Green | 1 | Supporting circuitry and interconnect |
| R5 | 10K0 | 1 | Supporting circuitry and interconnect |
| JP6 | 2P | 1 | Supporting circuitry and interconnect |
| SJ5 | PAD-SJ1W | 1 | GPIO, analogue, and local control |
| R12 | 1M | 1 | Supporting circuitry and interconnect |
| R7 | 10K0 | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Schematic)
