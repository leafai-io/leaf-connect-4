# Leaf Connect 4

![alt text](docs/images/Leaf-Connect-4-Closed.jpeg)

Solar-powered autonomous data logger and LoRa gateway, built around the [Leaf Edge Compute S3](https://github.com/leafai-io/leaf-edge-compute-s3).

Leaf Connect 4 is an open-hardware platform for distributed environmental data acquisition. Based on the Leaf Edge Compute S3, it combines flexible sensor interfaces, autonomous power management, and wireless communication in a modular hardware design.

It can operate as an autonomous, solar-powered data logger using LoRaWAN or as a centrally powered LoRa gateway connecting multiple autonomous devices through the custom Leaf AI LoRa protocol.

## Operating Modes

### Autonomous Data Logger

![alt text](docs/images/LC-Autonomous.jpeg)

Powered by a solar panel and battery, Leaf Connect 4 can operate independently in remote environments without permanent access to external power.

It collects data from connected sensors and transmits it wirelessly using LoRaWAN or, in a distributed Leaf AI network, the custom Leaf AI LoRa protocol.

Typical applications include:

- Environmental and climate monitoring
- Agricultural and soil monitoring
- Water quality measurement
- Remote research stations
- Distributed sensor installations

### LoRa Gateway

![alt text](docs/images/Leaf-Connect-4-Gateway.jpeg)

When powered by a 5 V supply, Leaf Connect 4 can operate as a centrally powered LoRa gateway.

In this mode, it receives data from multiple autonomous Leaf Connect 4 nodes using the custom Leaf AI LoRa protocol and forwards the received data to connected infrastructure.

This enables distributed sensor networks in which individual devices operate independently on solar power while a central gateway handles data collection and onward transmission.

## Wireless Communication

Leaf Connect 4 supports two different approaches to LoRa communication, depending on the deployment architecture.

### LoRaWAN

Leaf Connect 4 can communicate through LoRaWAN networks, allowing it to integrate with existing LoRaWAN infrastructure and network servers.

This enables deployments where devices communicate through an established LoRaWAN network rather than a dedicated Leaf AI gateway.

### Custom Leaf AI LoRa Protocol

For direct communication between Leaf Connect 4 devices, Leaf AI provides its own LoRa communication protocol.

Autonomous Leaf Connect 4 nodes transmit their data directly to a centrally powered Leaf Connect 4 gateway. The gateway receives the transmissions and forwards the collected data to the connected infrastructure.

This approach enables distributed sensor networks without requiring a conventional LoRaWAN network infrastructure.

## Features

- **Based on Leaf Edge Compute S3** – Modular computing platform built around the ESP32-S3.
- **Autonomous Operation** – Solar and battery-powered data acquisition for remote installations.
- **Dual LoRa Communication** – Supports LoRaWAN and the custom Leaf AI LoRa protocol.
- **Gateway Operation** – Receives data from multiple autonomous Leaf Connect 4 nodes.
- **Flexible Sensor Interfaces** – GPIO, RS485, analog inputs, 1-Wire, UART, and SDI-12.
- **Analog Measurement** – Three 16-bit analog input channels.
- **Power Management** – Integrated battery and solar power management.
- **Local Display** – OLED interface for local status and information.
- **Open Hardware** – Complete hardware design files for inspection, modification, and independent manufacturing.

## Applications

Leaf Connect 4 is designed for applications that require reliable data acquisition across distributed locations, including environments without permanent access to external power or network infrastructure.

- Environmental and climate monitoring
- Agricultural and soil monitoring
- Water and weather stations
- Remote research installations
- Distributed sensor networks
- Long-term field experiments

## Hardware Specifications
![alt text](docs/images/LC-GRAWIUS-PCB.jpeg)

| | |
|---|---|
| Computing Platform | Leaf Edge Compute S3 |
| MCU | ESP32-S3 |
| Power Supply | Solar / Battery / 5 V |
| Analog Inputs | 3 × 16-bit |
| Digital Interfaces | GPIO |
| Serial Interfaces | RS485, UART |
| Sensor Interfaces | 1-Wire, SDI-12 |
| Wireless Communication | LoRa / LoRaWAN |
| Communication Protocols | LoRaWAN / Custom Leaf AI LoRa Protocol |
| Network Capabilities | Direct Node-to-Gateway Communication |
| Display | OLED |
| Battery Management | Integrated |
| Solar Power Management | Integrated |

## Power Configuration

Leaf Connect 4 provides two hardware configuration options for controlling the power supply of the board and connected sensors.

### External Power Switch

The External Power switch controls whether the PCB is powered by an external power source.

- **ON** – The board is powered through the external power input.
- **OFF** – The external power input is disconnected, allowing the board to operate without that external supply.

This is particularly useful during development and debugging. With external power disabled, the Leaf Edge Compute S3 can be connected via USB for programming, flashing, and debugging without the external power supply interfering with the setup.

### Sensor Power Bridge

The Sensor Power bridge determines the power source used for connected sensors when an external power supply is available.

It allows the sensor supply to be configured independently:

- **Battery** – Connected sensors are powered from the battery supply.
- **External Power** – Connected sensors are powered from the external supply.

This provides flexibility when operating sensors with different power requirements or when using an external power source for the overall installation.

## Hardware Design

The complete hardware design is available in this repository.

- [Schematic (PDF)](hardware/schematic/LC-GRAWIUS-Schematic.pdf)
- [KiCad Project](hardware/pcb/)
- [Bill of Materials](production/bom/)
- [Manufacturing Files](production/gerbers/)
- [Pick-and-Place Files](production/pick-and-place/)
- [3D Models](3d-models/)

The hardware design files are provided for inspection, modification, and independent manufacturing.

## Enclosure Design
![alt text](docs/images/Leaf-Connect-4-Open.jpeg)

The Leaf Connect 4 enclosure consists of two main parts:

- **Body** – Main enclosure structure housing the electronics.
- **Case** – Enclosure cover.

3D models in STEP format are provided in this repository for viewing, mechanical integration, and further development.

> **Work in Progress:** The enclosure design is not yet finalized. The following details are still pending:
> - Mounting holes for waterproof cable glands
> - Mounting provision for the SMA antenna connector
> - Sealing gasket design and integration
> - Battery mounting
> - PCB mounting points and fixation

The mechanical design and specifications may change as development progresses.

## 3D Models

The available STEP files can be found in [`3d-models/`](3d-models/).

## Software

### Leaf Edge Compute S3

[Leaf Edge Compute S3](https://github.com/leafai-io/leaf-edge-compute-s3) is the ESP32-S3-based computing platform used by Leaf Connect 4.

It provides the processing hardware for sensor acquisition, communication, and local program execution.

### Leaf Edge Firmware

[leaf-edge](https://github.com/leafai-io/leaf-edge) is the open-source firmware runtime for ESP32-S3 devices.

It provides generic hardware operations, communication, and local program execution without requiring sensor-specific logic in the firmware.

### Mycel Studio

[Mycel Studio](https://mycel.studio) provides the environment for configuring and managing Leaf Edge devices, sensor and actuator profiles, runtime programs, and automation workflows.

It connects hardware deployments with data analysis, visualization, and automation.

The hardware and firmware can also be used independently with custom software.

## Get a Board

To request a quote for Leaf Connect 4, visit the [Leaf AI website](https://leafai.io).

Navigate to **Open Technology – Built to Be Open** and select **Explore Leaf Connect 4** to find more information and submit a quote request.

## Repository Layout

```text
hardware/     KiCad project (schematic, PCB layout)
production/   Gerbers, BOM, pick-and-place
docs/         Schematic, images, hardware documentation
3d-models/    STEP files
```

## License

CERN-OHL-S-2.0 (strongly reciprocal).

See [`LICENSE`](LICENSE) for the complete license terms.