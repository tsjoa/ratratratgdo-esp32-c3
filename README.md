# RATGDO ESP32-C3 Garage Door Opener

This repository contains the configuration and schematics for a custom Garage Door Opener (RATGDO) using an ESP32-C3-DevKitM-1.

## Features
- **ESPHome-based:** Integrated with Home Assistant.
- **SecPlus GDO support:** Supports Security+ garage door protocols via the `secplus_gdo` component.
- **Advanced Control:** Includes templates for a more responsive UI and calibration features.
- **Custom Hardware:** Tailored for a specific ESP32-C3 pinout.

## Repository Structure
- `garage-door-esp32c3.yaml`: The main ESPHome configuration file.
- `components/`: Local copy of the `secplus_gdo` component for stability.
- `GDO_GELIDUS_ESP32-c3_20260326.fzz`: Fritzing schematic file.
- `Screenshot_20260324_141035.png`: Hardware/software setup image.
- `Screenshot_20260324_141130.png`: UI Preview image.

## Usage
1. Clone this repository.
2. Create a `secrets.yaml` in the root directory (see `secrets.yaml.example` if available).
3. Connect your ESP32-C3 to your computer.
4. Run `esphome run garage-door-esp32c3.yaml`.

## Schematics
The Fritzing schematic is in the root folder.

![Wiring Diagram](Screenshot_20260324_141035.png)
![UI Preview](Screenshot_20260324_141130.png)

## License
[Insert License Here - usually MIT or GPL if based on Gelidus research]
