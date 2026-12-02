<div align="center">

# ESP32-S3 Relay 6CH

**Control six relays on the Waveshare ESP32-S3 board from a web interface or Home Assistant.**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue)
![Framework](https://img.shields.io/badge/Framework-Arduino-00979D)
![Build](https://img.shields.io/badge/Build-PlatformIO-orange)

</div>

Firmware for the **Waveshare ESP32-S3-Relay-6CH** board. It provides a web interface for relay control and device configuration, MQTT connectivity with Home Assistant auto-discovery, and OTA updates.

## Features

- Control all six relays from the web interface and view their current states.
- Set a device name and individual names for each relay.
- Connect to Wi-Fi in Access Point or Station mode, using DHCP or a static IP.
- Connect to an MQTT broker and automatically discover the device in Home Assistant.
- Publish IP address, MAC address, uptime, and Wi-Fi signal information to Home Assistant.
- Update firmware and LittleFS web files over the air.
- Serve the web interface and store device settings using LittleFS.

## Hardware and tools

- Waveshare ESP32-S3-Relay-6CH board (ESP32-S3, 8 MB flash)
- [Visual Studio Code](https://code.visualstudio.com/) with the [PlatformIO IDE](https://platformio.org/install/ide?install=vscode)
- A 2.4 GHz Wi-Fi network
- An MQTT broker for MQTT or Home Assistant integration
- A USB data cable

## Getting started

### 1. Open the project

Clone the repository and open the project folder in VS Code:

```bash
git clone https://github.com/Artputeye/ESP32-S3-Relay-6ch-Waveshare.git
```

Wait for PlatformIO to install the platform and libraries listed in `platformio.ini`.

### 2. Build and upload

Connect the board over USB and run these commands from the PlatformIO Terminal in the project directory. Replace `COM3` with the board's serial port:

```bash
# Build the firmware
pio run -e esp32-s3-relay-6ch

# Upload the firmware
pio run -e esp32-s3-relay-6ch -t upload --upload-port COM3

# Upload the web interface and files in data/ to LittleFS
pio run -e esp32-s3-relay-6ch -t uploadfs --upload-port COM3

# Open the serial monitor
pio device monitor -e esp32-s3-relay-6ch -b 115200 --port COM3
```

Upload both the **firmware** and **LittleFS** image to make the web interface available.

### 3. Configure the network

If no network settings are available, the device starts in Access Point mode:

1. Connect to the `ESP32-S3-Relay-6CH` Wi-Fi network.
2. Open `http://192.168.4.1` in a browser.
3. Open **Network** and enter your Wi-Fi and MQTT broker settings.
4. Choose Wi-Fi mode and DHCP or static IP, then select **SAVE**. The device restarts to apply the settings.
5. After it connects to Wi-Fi, open the web interface using the IP address shown in the Serial Monitor or Home Assistant.

> **Security:** The Access Point password is defined in the firmware. Change it in `src/network_manager.cpp` before deployment, and do not publish Wi-Fi or MQTT credentials in a public repository.

### 4. Control the relays

Use the **Relays** page to switch any of the six channels on or off. After connecting to an MQTT broker, the device is automatically discovered by Home Assistant and appears as six switches, along with sensors for IP address, MAC address, uptime, and Wi-Fi signal.

## Configuration

| Page | Available settings |
| --- | --- |
| **Network** | Wi-Fi, AP/Station mode, DHCP/static IP, host name, and MQTT broker |
| **Setting** | Device name and individual relay names |
| **OTA** | Upload firmware or LittleFS files |

Network and device-name settings are stored in the board's LittleFS, rather than in source files that need to be edited manually.

## Project structure

```text
src/           Firmware and device-management code
data/          Web pages, JavaScript, CSS, and images for LittleFS
Json/          JSON configuration files
partitions/    Partition table files
platformio.ini PlatformIO, board, and library configuration
```

## Technical details

- PlatformIO environment: `esp32-s3-relay-6ch`
- Board: `esp32-s3-devkitc-1` / MCU: `esp32s3`
- CPU: 240 MHz / Flash: 8 MB / Filesystem: LittleFS
- Relay GPIOs, channels 1-6: `1, 2, 41, 42, 45, 46`
- Serial monitor: 115200 baud
- Default MQTT port: 1883

## Before publishing

Do not commit Wi-Fi passwords, MQTT credentials, or other private information in configuration files. If credentials have already been exposed, rotate them and review the files tracked by Git before publishing the repository.
