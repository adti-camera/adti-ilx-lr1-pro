# Connecting the ADTi ILX-LR1 PRO to ArduPilot and PX4

[Documentation home](../README.md) ·
[Specifications](../specifications/adti-ilx-lr1-pro-specifications.md) ·
[QGroundControl guide](qgroundcontrol.md) ·
[Mission Planner guide](mission-planner.md)

This is a generic ADTi guide adapted for the ILX-LR1 PRO. The official
product page does not fully specify the trigger interface for this
model, so confirm the pin definition and supported trigger method
(PWM, GPIO/relay, or MAVLink serial) with ADTi / the model manual
before wiring. Parameter values below are generic starting points
used on ADTi cameras with those inputs; bench-test before flight.

The ILX-LR1 PRO has an integrated onboard computer providing geotagging and MAVLink, plus network-port video streaming, per the official product page. Confirm the exact wiring, serial settings and EXIF behaviour with ADTi before flight.

Power the camera from a clean 10–18 V DC (LiPo or Li-ion) supply; never exceed the
rated range and avoid noisy, unregulated wall AC-DC adapters. Do not
power it from the flight controller's servo rail unless your power
system is rated for it.

Recommended capture interval: Not specified on the official product page.

## ArduPilot (generic starting points, if supported)

### PWM trigger

| Parameter | Value | Meaning |
| --- | --- | --- |
| `CAM1_TYPE` | 1 | Servo (PWM) trigger |
| `CAM1_DURATION` | 0.4 | Trigger pulse duration, seconds |
| `CAM1_SERVO_OFF` | 1200 | PWM value when not triggering |
| `CAM1_SERVO_ON` | 1850 | PWM value when triggering |
| `SERVO13_FUNCTION` | 10 | CameraTrigger on output 13 (example channel) |

### GPIO (relay) trigger

| Parameter | Value | Meaning |
| --- | --- | --- |
| `CAM1_TYPE` | 2 | Relay trigger |
| `CAM1_DURATION` | 0.4 | Trigger pulse duration, seconds |
| `CAM1_RELAY_ON` | 0 | Relay state when triggering (low) |
| `SERVO13_FUNCTION` | -1 | Output 13 as GPIO (example) |
| `RELAY5_FUNCTION` | 4 | Camera relay |
| `RELAY5_PIN` | 54 | AUXOUT 5 pin (example) |

### MAVLink serial (only if supported on this model / via POS&CTRL)

| Parameter | Value | Meaning |
| --- | --- | --- |
| `SERIAL2_BAUD` | 115 | 115200 baud (example port) |
| `SERIAL2_PROTOCOL` | 2 | MAVLink 2 |
| `SR2_EXT_STAT` | 10 | Extended status stream, Hz |
| `SR2_EXTRA3` | 10 | Extra3 stream, Hz |

## PX4 (generic starting points, if supported)

Configure in QGroundControl Vehicle Setup → Camera, or set parameters
directly. PWM: `TRIG_MODE` 1 or 4, `TRIG_INTERFACE` 4,
`TRIG_PWM_NEUTRAL` 1200, `TRIG_PWM_SHOOT` 1850, `TRIG_ACT_TIME` 400.
GPIO: `TRIG_INTERFACE` 1, polarity matched to camera. MAVLink:
`TRIG_INTERFACE` 3 with a MAVLink serial port at 115200 baud, only if
supported. Confirm against the PX4 user guide for your firmware
version; triggering works on FMU outputs, not I/O-board outputs.

## Bench test

1. Power camera and flight controller; confirm trigger mode/wiring.
2. Trigger one photo from the ground station or transmitter switch.
3. Confirm the photo is saved and check geotagging/EXIF behaviour for
   your setup (see geotagging note above).
4. Run an interval sequence at the planned survey interval
   (Not specified on the official product page) and check no frames are dropped.
