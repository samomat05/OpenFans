# OpenFans

A 4-channel 4-pin PWM PC fan controller powered by a single USB-C Power Delivery (PD) port. Designed in KiCad and running ESPHome on an ESP32, OpenFans supports automated thermal control via a 2-pin thermistor header, manual speed override via an onboard potentiometer, and full integration with Home Assistant.

![docs/images/render.png](docs/images/render.png)

## Key Specifications

### Hardware
- **Fan Outputs:** 4× 4-pin PC fan channels (25 kHz PWM)
- **Power Input:** Single USB-C PD port (12V rail for fans + regulated logic rails via K7805 buck stage)
- **Inputs:** 2-pin header for an external thermistor + onboard potentiometer for manual override
- **EDA Tool:** KiCad (`hardware/`)

### Software & Firmware
- **Microcontroller:** ESP32 *(update to exact module, e.g., ESP32-C6-WROOM-1)*
- **Language:** ESPHome YAML compiled to **C++**
- **OS / Runtime:** **FreeRTOS** (via **ESP-IDF**)
- **Control & Integration:** Native Home Assistant API over Wi-Fi (also compatible with custom C/C++ ESP-IDF or Arduino firmware)

## Software Architecture

The board runs firmware built with **ESPHome**, which compiles the configuration in `firmware/openfans.yaml` into native **C++** running on **FreeRTOS** (ESP-IDF framework).

- **PWM Control:** Drives all 4 fan channels at 25 kHz using the ESP32 LEDC hardware PWM peripheral to meet the Intel 4-pin PWM fan specification without audible whine.
- **Sensor & Override Handling:** Samples the external thermistor and manual override potentiometer via the ESP32 ADC, allowing local manual control to override automated or remote fan speeds.
- **Home Assistant Integration:** Exposes fan speed controls and temperature telemetry over Wi-Fi using the native ESPHome API with OTA firmware update support.

## Repository Structure

```text
OpenFans/
├── hardware/           # KiCad schematic, PCB layout, and manufacturing outputs
│   └── production/     # Gerbers, BOM, and pick-and-place files
├── firmware/           # ESPHome YAML config and secrets template
└── docs/
    └── images/         # Schematic, trace layout, and 3D render previews
```

## Hardware Design

### Schematic
![docs/images/schematic.png](docs/images/schematic.png)

### PCB Layout & Routing
![docs/images/traces.png](docs/images/traces.png)

## Build & Flash

1. Copy the credentials template and fill in your Wi-Fi and API details:
   ```bash
   cp firmware/secrets.yaml.example firmware/secrets.yaml
   ```
2. Install [ESPHome](https://esphome.io/) (or open the config in your Home Assistant ESPHome dashboard).
3. Compile and flash over USB:
   ```bash
   esphome run firmware/openfans.yaml
   ```

## Known Issues (Rev 1.0)

- **K7805 Footprint:** Verify the `K7805` regulator footprint before ordering—the library footprint originally used in this revision was incorrect.
- **Production BOM (`DNP` Headers):** The fan headers are marked `DNP` in the existing `hardware/production/bom.csv` due to a label change. Regenerate the production files from `hardware/OpenFans.kicad_pcb` before fabrication/assembly.
