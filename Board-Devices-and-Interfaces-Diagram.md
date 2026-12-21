# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Schematic) provide the component-level wiring.

## AQIL — 1.2603.102

<a href="https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.pdf?v=8dfe1964cfdb2697" target="_blank" rel="noopener noreferrer">Printable PDF — AQIL — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.svg?v=2737acdfc32f9eac" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=25996e1b2b3864da" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/413118bffbfc35feb0bcb956b7e0ad89e8602281/Datasheets%20and%20Information/Diagrams/aqil-Board-Devices-and-Interfaces-1.2603.102-r2.png?v=25996e1b2b3864da" alt="AQIL board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- BME280 + SCD41 on I²C; SFH2440 light input.
- Battery route is separate from USB / DC LDO.
- USB / DC → AMS1117; battery → enabled 3.3 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/AQIL-Schematic)
