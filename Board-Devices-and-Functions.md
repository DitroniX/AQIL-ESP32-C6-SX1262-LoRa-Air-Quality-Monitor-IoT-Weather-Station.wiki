# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.pdf?v=8dfe1964cfdb2697" target="_blank" rel="noopener noreferrer">Printable PDF — AQIL — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=25996e1b2b3864da" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=25996e1b2b3864da" alt="AQIL board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **AQIL**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **AQIL ESP32C6 LoRa SCD41 SDK v1.2603.102 Schematic.pdf** (1 sheet).

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| BME280 | Measures relative humidity, barometric pressure, and local sensor temperature. | I2C; BME280 driver |
| SCD40/SCD41 sensor option | Provides CO2 measurements, with temperature and humidity data available through the sensor interface. The fitted sensor determines the model. | I2C; SCD4x-compatible driver and the configuration for the fitted model |
| SFH2440 light sensor | Converts incident light into the analogue light-sensing signal. | MCU ADC input; application scaling and calibration rather than an I2C library |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| SX1262 radio module | Provides the LoRa radio interface. LoRaWAN requires the corresponding firmware stack and network settings. | SPI plus reset, busy, and interrupt signals; module-specific radio configuration |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |

## Interface and component references

- [AQIL Pin Matrix](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Pin-Matrix)
- [AQIL Schematic](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Schematic)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
