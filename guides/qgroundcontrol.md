# Using the ADTi ILX-LR1 PRO with QGroundControl

[Documentation home](../README.md) ·
[Flight controller connection guide](flight-controller-connection.md) ·
[Mission Planner guide](mission-planner.md)

> Applicability note: QGroundControl camera-settings support over
> MAVLink is **not confirmed for the ILX-LR1 PRO on the official
> product page**. The ILX-LR1 PRO has an integrated onboard computer providing geotagging and MAVLink, plus network-port video streaming, per the official product page. Confirm the exact wiring, serial settings and EXIF behaviour with ADTi before flight. Confirm with ADTi whether this model
> (or its POS&CTRL unit, if applicable) exposes MAVLink camera control
> before relying on the steps below. This guide is generic for ADTi
> cameras with MAVLink support.

## Before you start

- Wire the camera (or POS&CTRL unit) serial port to a flight-controller
  serial port as described in the
  [connection guide](flight-controller-connection.md), if supported.
- The first time QGC sees a MAVLink camera it may download the camera
  settings definition from the internet; connect the ground-station
  computer to the internet for the first connection.
- For video, connect the camera Ethernet/network port to the same
  network as the ground station if your model provides a network video
  stream. The factory default IP for this model is not specified on
  the product page — confirm with ADTi (do not assume another model's
  default).

## Connect and open camera settings (if supported)

1. Power the flight controller and camera.
2. Start QGroundControl and connect to the vehicle.
3. If the camera is detected, QGC shows camera status / remaining
   storage in the Fly view; click the camera settings button.
4. Adjust shutter/ISO/photo settings if exposed, take a test photo,
   and check exposure and storage before flight.

## Video stream

If the model provides an RTSP/network stream, set it in Application
Settings → General → Video (RTSP source) using the stream address and
IP confirmed for this model.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Camera not shown in QGC | MAVLink camera support confirmed for this model/POS&CTRL; serial wiring (TX/RX crossed, common ground), baud and protocol |
| Settings menu does not load | Internet for first definition download; restart QGC |
| No video | Ethernet link, camera IP reachable, RTSP address, same subnet |
| Photos missing position | Geotagging workflow for this model (see note above); GPS lock |
