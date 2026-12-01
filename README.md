# ESP32-S3 Bad Apple OLED

[**English**](README.md) | [Español](README.es.md)

> Play Bad Apple on a 128x64 OLED display with an ESP32-S3.

[![ESP32-S3](https://img.shields.io/badge/ESP32--S3-PlatformIO-E7352C?logo=espressif&logoColor=white)](https://platformio.org/)
[![MicroPython](https://img.shields.io/badge/MicroPython-1.2x-2B2728?logo=python&logoColor=white)](https://micropython.org/)
[![OLED](https://img.shields.io/badge/OLED-SSD1306%20128x64-111827)](https://www.olimex.com/)

## Overview

An embedded systems project that reproduces **Bad Apple** or any video on a 0.96" SSD1306 OLED display (128x64) using an ESP32-S3. The full video is stored as a binary file in the LittleFS data partition, so it fits at full resolution without embedding frames in the firmware.

## Features

- Complete video stored in the LittleFS partition.
- Adjustable binarization threshold for black-and-white output.
- Aspect ratio preserved and centered on the 128x64 display.
- Two resolution modes and clock-based frame skipping.
- Python script to convert any video into the required binary format.
- PlatformIO configuration for building and uploading.

## Tech Stack

- ESP32-S3
- MicroPython
- LittleFS
- SSD1306 OLED
- PlatformIO
- Python and ffmpeg for video conversion

## Getting Started

### Requirements

- ESP32-S3 board
- SSD1306 128x64 OLED display
- PlatformIO
- Python 3 and ffmpeg for converting videos

### Build and upload

```bash
pio run -t upload
pio device monitor
```

### Convert a video

```bash
python convert_oled.py
```

Wiring, conversion options and the full workflow are documented in [`README.es.md`](README.es.md).

## Project Structure

```text
src/                    # Firmware source
data/                   # LittleFS video binary
convert_oled.py         # Video conversion script
platformio.ini          # PlatformIO configuration
partitions_custom.csv   # Custom partition table
```

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
