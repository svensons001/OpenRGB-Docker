# OpenRGB Docker GUI

A Docker Compose template for running the OpenRGB graphical interface in a browser via the image's noVNC web client. The container can expose OpenRGB's SDK server and pass through one explicitly selected host HID device.

This is a hardware-control interface: OpenRGB can change lighting effects and colors. This repository does not include any saved profiles or automatically change device settings at startup.

## Requirements

- Docker Engine and Docker Compose.
- A Linux host with the intended OpenRGB-compatible USB HID device.
- Identify the host device by USB vendor/product/interface before configuring its `/dev/hidrawX` path. Do not rely on a node number from an earlier boot; hidraw numbering can change.
- Access to Docker images from the registry.

## Setup

1. Clone the repository and create local configuration:

   ```sh
   cp .env.example .env
   ```

2. Identify the correct HID device. Inspect `lsusb` and map each `/dev/hidraw*` node to its VID:PID and interface with udev/sysfs tools. Do not guess from the node number. Edit `OPENRGB_HIDRAW_DEVICE` in `.env` to the verified host path.

3. Keep the web and SDK binds on loopback unless you have deliberately configured trusted-network access. The GUI has no repository-provided authentication layer.

4. Validate and start:

   ```sh
   docker compose config -q
   docker compose up -d
   docker compose ps
   ```

5. Open `http://127.0.0.1:15800` and use the OpenRGB GUI. Confirm the detected device and zones before applying any lighting changes.

The OpenRGB SDK server is published on loopback port 6742 by default. Change its bind address only when another trusted client needs access. Do not expose the noVNC or SDK ports to the public internet.

Stop the service with `docker compose down`. The named `openrgb-config` volume preserves OpenRGB profiles and settings. Removing it requires `docker compose down -v`.

## Device access and safety

- The Compose file passes through only the single HID device configured in `.env`; add extra devices only after identifying each one and understanding its scope.
- Do not use `privileged: true`, broad `/dev` mounts, or a guessed `/dev/i2c-*` bus. This template does not expose SMBus/I2C.
- Device access grants OpenRGB control over that USB device. Check host and container device mappings before starting.
- The GUI and SDK server can change hardware settings. Inspect the selected device and zone before sending commands.
- If the mapped device is missing after reboot, re-identify HID nodes by VID:PID/interface and update local configuration; do not blindly remap the old node number.
- The noVNC web interface is plain HTTP and has no authentication configured here. Keep the default loopback bind or protect LAN access with a trusted VPN/reverse proxy and authentication.
- `.env`, local config/profile data, backups, logs, and generated profile files are excluded from Git. Never commit credentials or personal hardware state.

## Image and licensing

The Compose/startup/documentation files in this repository are licensed under the PolyForm Noncommercial License 1.0.0; see [LICENSE](LICENSE). OpenRGB and the third-party container image remain under their respective licenses. This repository does not include or relicense the OpenRGB binary or image.

## Project

Part of [Clowy's ToolBox](https://github.com/svensons001/Clowys_ToolBox).
