# RATGDO ESP32-C3 Garage Door Opener

ESPHome configuration and schematics for a ratgdo-style garage door opener
built on an ESP32-C3-DevKitM-1. It talks Security+ to the opener through the
`secplus_gdo` component and shows up in Home Assistant as a garage door cover,
light, lock and sensors.

This is the configuration running on the device `Garage2` in Home Assistant
(ESPHome 2026.3.2, flashed 2026-12-12).

## Features
- Garage door cover with position control and a calibration button
- Light, remote lock, motion, obstruction, motor and wall button entities
- Opening/closing duration, client ID and protocol settings
- Learn, toggle-only and obstruction override switches
- Automatic re-sync: after a firmware update, if the opener has not synced
  within 45 s, the device presses Re-sync itself (once per build)
- Extra sensors on the same board: BMP280 and AHT20 on I2C (GPIO0/GPIO1),
  three PIR motion sensors on GPIO2-4

## Pins
| Function | GPIO |
|---|---|
| Security+ TX | 21 |
| Security+ RX | 20 |
| Obstruction input | 23 |
| Status LED | 8 |
| I2C SDA / SCL | 0 / 1 |
| PIR 1-3 | 2, 3, 4 |

## Repository structure
- `gelidus-c3-20260314.yaml`: the ESPHome configuration.
- `gdo_components/`: local copy of the `secplus_gdo` external component
  (esphome-secplus-gdo at commit `52c0a36`, GDOLIB pinned to the v1.2.8
  merge commit `7ca244f`, by full hash), kept
  local so builds stay reproducible.
- `GDO_GELIDUS_ESP32-c3_20260326.fzz`: Fritzing schematic.
- `Screenshot_*.png`: wiring and UI previews.

## Usage
1. Copy `secrets.yaml.example` to `secrets.yaml` and fill it in.
2. Connect the ESP32-C3.
3. Run `esphome run gelidus-c3-20260314.yaml`.

![Wiring Diagram](Screenshot_20260324_141035.png)
![UI Preview](Screenshot_20260324_141130.png)

## License
The `secplus_gdo` component in `gdo_components/` comes from
esphome-secplus-gdo and keeps its upstream license.
