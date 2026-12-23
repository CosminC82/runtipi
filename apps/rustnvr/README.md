# RustNVR for Runtipi

Runtipi app definition for [Guiyomee/RustNVR](https://github.com/Guiyomee/RustNVR), using the official prebuilt multi-architecture Docker image. No local Rust compilation is required.

## Installation

1. Refresh this custom app store in Runtipi and install **RustNVR**.
2. Enter a strong admin password (at least 12 characters). The initial username is `admin`.
3. Open **https://YOUR-RUNTIPI-SERVER:8188/** directly. Accept the image's *self-signed certificate* only after verifying its fingerprint against the RustNVR container's startup logs. Do **not** enter credentials over an unexpected site.
4. Configure cameras, storage and integrations through RustNVR's web interface.

The application has **exposable: false**, because the upstream Docker configuration serves HTTPS with a self-signed certificate on port 8080. Runtipi normally expects HTTP between Traefik and the container. Thus Runtipi's public-domain proxy integration is intentionally disabled; the Runtipi “Open” link might default to HTTP and fail. Use the explicit `https://` URL above.

## Storage

Persistent directories, managed by Runtipi:

- `${APP_DATA_DIR}/data/config` → `/config`: configuration, keys and certificates.
- `${APP_DATA_DIR}/data/recordings` → `/data`: recordings, databases, event thumbnails and exports.

The official image runs as **UID 1000**. Runtipi may create host folders as root. If RustNVR fails with permission errors, run `sudo chown -R 1000:1000 <RUNTIPI_APP_DATA_PATH>/data/config <RUNTIPI_APP_DATA_PATH>/data/recordings` on your server, substituting the real app-data path shown in Runtipi. Do not mount recordings over an existing directory without planning migration and backups.

## Network and cameras

This default uses **Docker bridge networking**, compatible with Runtipi's normal port routing. Manually entered camera RTSP URLs work if the host/container can access the camera network.

- ONVIF multicast autodiscovery and direct WebRTC UDP live view may **not** work with bridge networking. Manually add cameras by IP/RTSP URL; the normal live view still works.
- For autodiscovery or WebRTC, use Runtipi's *user-config* Compose override to select `network_mode: host`. Host networking cannot use Docker port publishing or the standard Runtipi Traefik network. You must make RustNVR listen on an available host port, access its HTTPS URL directly, and verify any Runtipi override interaction.
- Optional RTSP restream on port 8554, GPU acceleration (`/dev/dri` or NVIDIA), USB cameras and Coral TPU devices require additional user-config overrides and appropriate Linux permissions. Nothing grants device access by default.

## Security and licensing

The default configuration follows upstream's restricted container settings: read-only root filesystem, in-memory `/tmp`, dropped Linux capabilities and no privilege escalation. RustNVR's self-signed HTTPS must be validated on first connection. Keep its credentials private and avoid directly exposing camera management ports to the Internet.

RustNVR uses the **PolyForm Noncommercial License 1.0.0** for recent releases; commercial use requires the author's written permission. See the [upstream license](https://github.com/Guiyomee/RustNVR/blob/main/LICENSE) and [Docker documentation](https://github.com/Guiyomee/RustNVR/wiki/EN-Docker).

**Note:** This app definition has not been installed or runtime-tested on a Runtipi server. Verify port availability, permissions, image pull, and browser access after installing.
