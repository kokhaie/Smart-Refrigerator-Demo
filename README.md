# Smart Refrigerator Demo (`ESP32-S3` Hardware & Firmware)

End-to-end connected appliance prototype combining a custom **KiCad PCB (`SmartCube`)**, **laser-cut/CAD enclosure DXFs**, **ESP-IDF firmware** for `ESP32-S3-WROOM-1`, and component datasheets/BOM documentation.

- **Live Documentation & BOM:** [kokhaie.github.io/Smart-Refrigerator-Demo](https://kokhaie.github.io/Smart-Refrigerator-Demo/)

## Architecture & Capabilities

The firmware (`Firmware/main/main.c`) is built on **ESP-IDF / FreeRTOS** with clean, decoupled components:

| Component | Responsibility |
| :--- | :--- |
| `sensor_manager` | Interfaces with onboard sensors (`SHTC3` temperature/humidity, `MPU-6050` IMU, `INA226` current/power monitor) |
| `business_logic` | Core appliance control loop and operating state decisions |
| `motor_manager` | Fan and vibration actuator speed control with safe deep-sleep shutdown |
| `lcd_manager` | `ST7789` 1.69" TFT display driver, UI assets, fonts, animations, and connectivity indicators |
| `led_manager` | Addressable RGB status and rainbow animations with global brightness control |
| `touch_slider` | Capacitive/touch slider user input handling |
| `ui_controller` | Coordinates touch input with LCD/LED feedback |
| `network_manager` & `data_publisher` | Wi-Fi connection management, AP fallback (`192.168.4.1`), local broker/MQTT telemetry publishing |

## Hardware Overview

Key ICs and hardware assets documented in `DataSheets/` and `PCB/`:

- **MCU:** `ESP32-S3-WROOM-1`
- **Display:** `ST7789` 1.69" TFT LCD (`ER-CON18HT-1` FPC connector)
- **Sensors:** `SHTC3` (temp/humidity), `MPU-6050` (6-axis IMU), `INA226` (power monitor)
- **Power & USB:** `IP5310` power management, `CP2102` USB-UART bridge, `TYPE-C-16P` USB-C port
- **PCB & Mechanical:** KiCad schematic/layout (`PCB/SmartCube.kicad_*`), manufacturing `gerber.zip`, interactive `bom.html`, and enclosure DXFs (`Enclosure/front.dxf`, `back.dxf`, `bottom.dxf`)

## Repository Structure

```text
Smart-Refrigerator-Demo/
├── Firmware/           # ESP-IDF CMake project (main + 8 modular components)
├── PCB/                # KiCad project, Gerbers, and interactive BOM
├── Enclosure/          # Mechanical DXF files (front, back, bottom)
├── DataSheets/         # Reference datasheets for MCU, display, sensors, and power ICs
└── docs/               # GitHub Pages documentation & BOM hub
```

## Build & Flash (Firmware)

Requires [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/) configured for `esp32s3`:

```bash
cd Firmware
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```
