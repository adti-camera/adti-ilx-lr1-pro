# ADTi Camera Assistant — ILX-LR1 PRO

[Documentation home](../README.md) ·
[Specifications](../specifications/adti-ilx-lr1-pro-specifications.md)

Camera Assistant is the Windows desktop software for ADTi mapping
cameras, used for device detection, network configuration and camera
parameter adjustment without a flight controller in between. This
introduction is generic for ADTi camera models.

Applicability to the ILX-LR1 PRO is **not confirmed**: the official product page does not mention Camera Assistant, and the 1.0.1 supported-model list in ADTi documentation does not list this model. Confirm with ADTi before use.

Current known version: **1.0.1** (Windows 64-bit), supporting 26S V3,
26S V1, 45MAX V2 and 61MAX V2 per ADTi documentation.

## What it does (generic)

- Detect ADTi cameras and view/change network configuration.
- Adjust camera capture parameters from the desktop.
- View SD-card status, download images and format the card.
- Check MAVLink/RTSP communication and update firmware, where
  supported by the model.

## Install and connect (generic)

1. Download the Camera Assistant package from ADTi / Releases and
   verify any published checksum.
2. Extract to a dedicated folder, keeping the executable and its
   configuration files together. Do not mix in SDK configuration files
   with the same name (e.g. `sg_customization.ini`).
3. Connect the camera as directed for your model and power it from
   10–18 V DC (LiPo or Li-ion). Confirm the intended camera is detected before
   changing settings; back up existing configuration first.
