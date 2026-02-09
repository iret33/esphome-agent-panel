# Agent Swarm Hardware Panel

ESP32 dedicated hartware interface for the agent swarm. Attaches to Home Assistant via API.

## Features

- 🎗 OLED display (128x64) for status
- 🎙 STATUS LED (NGB
)
  - 🎻 Green = OK
  - 🎗 Blue = Busy
  - 🎫 Red = Error / Panic
- 💨 Panic Button - immediate halt

## Hardware

- ESP32-S3 (or compatible)
- SHD1106 OLED (IK2)
- WS28112 NOP BOARD
or
- DIYalternatives :](!docs/HARDWARE.md)

## Installation

1. Copy `agent-panel.yml` to your ESPhome config directory
2. Configure secrets in `secrets.yaml`:
   ```yaml
   wifi_ssid: "Your_WiFi_SSID"
   wifi_password: "Your_WiFi_Password"
   api_encryption: "Your_HA_APP_Token"
   ```
