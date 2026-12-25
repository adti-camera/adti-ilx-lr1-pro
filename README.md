# ADTi ILX-LR1 PRO Mapping Camera

The ADTi ILX-LR1 PRO is an upgraded version based on the Sony ILX-LR1, developed in in-depth collaboration with Sony. It integrates aviation-grade wiring and connectors, an onboard computer, a video interface module and an intelligent cooling system, addressing photo geotagging, video streaming via network port and real-time image transmission for professional industrial applications.

The ILX-LR1 PRO has an integrated onboard computer providing geotagging and MAVLink, plus network-port video streaming, per the official product page. Confirm the exact wiring, serial settings and EXIF behaviour with ADTi before flight.

## Highlights

- **Imaging** — 61 MP full-frame Sony CMOS, JPEG / RAW (14-bit ARW 2.3) / RAW+JPEG; Bionz X processor.
- **Lens** — Compatible with any Sony E-mount full-frame lens; autofocus and manual focus.
- **Geotagging / control** — Integrated built-in computer (geotagging, MAVLink), video interface module and intelligent cooling system; network-port video streaming.
- **Reliability** — Professional-grade aviation connectors and internal cable routing to prevent vibration disconnections and overheating unresponsiveness.
- **Integration** — 100 × 74 × 64 mm, 303 g body, 10–18 V DC input.

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-ilx-lr1-pro-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Specifications in this repository are sourced from the official ADTi
product page: [ADTi ILX-LR1 PRO Mapping Camera](https://www.adti.camera/products/adti-ilx-lr1-pro-camera)

## Power warning

Power the camera from a clean 10–18 V DC (LiPo or Li-ion) supply. Never exceed the
rated voltage range, and avoid noisy, unregulated wall AC-DC adapters.

## Notes / to confirm

- Video resolutions, trigger pin definition, QGroundControl camera-settings support and Camera Assistant applicability are not stated on the page.
- Note the narrower 10–18 V power range and 0–40 °C operating temperature versus other ADTi models.

[Documentation history](CHANGELOG.md)
