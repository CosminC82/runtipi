# LightNVR for Runtipi

LightNVR 0.51.0, web interface on host port **8187** (container port 8080).

**Status:** passes Runtipi's schema parsers and the official store's test suite. The 0.51.0 startup script was tested against root-owned folders. The image itself has not been pulled or run, and nothing has been installed on a Runtipi server.

## Install

Needs Runtipi 4.7.0 or later.

1. In Runtipi: Settings > App Stores. Add `https://github.com/CosminC82/runtipi` if it is not there yet.
2. Click "Update App Stores", open the App Store, and install **LightNVR**.

## Verify

1. The app shows as running in Runtipi.
2. `docker ps --filter name=lightnvr` shows `0.0.0.0:8187->8080/tcp` and, after about a minute, `healthy`.
3. `docker logs <container>` shows `Volume permissions OK` and `Starting LightNVR...`.
4. Open `http://<server-ip>:8187`, sign in as `admin` / `admin`, and set a new password.
5. Add a camera, restart the app, and check that the camera is still listed.

The container log prints "Web UI: http://localhost:8080". That is the internal port; use 8187.

## Choices made

| Topic | Choice | Reason |
| --- | --- | --- |
| Host port | 8187 | Not used by any app in the official Runtipi store. Your server was not checked. |
| Image tag | `0.51.0` | The documentation says to pin a tag in production. |
| Volumes | `/etc/lightnvr`, `/var/lib/lightnvr/data` | **Differs from lightnvr.com**, which mounts `./data:/data`. The 0.51.0 source stores nothing in `/data`, so that mount would not keep your data. These paths come from the project's `docs/DOCKER.md`. |
| `LIGHTNVR_LISTEN` | kept as documented | Nothing in the 0.51.0 source reads it. The default is already `0.0.0.0:8080`. |
| `user: "0:0"` | added | The image runs as 10001:10001 and cannot write root-owned folders. The entrypoint changes ownership and then drops to 10001:10001. The project suggests this as a one-time migration; it stays on here so no manual `chown` is needed. |
| RTSP 8554, WebRTC 8555 | not published | Not in the lightnvr.com snippet, and may already be in use. |

### Optional: WebRTC live view

Add this to the `lightnvr` service in `docker-compose.yml`, if 8555 is free:

```yaml
    ports:
      - "8555:8555"
      - "8555:8555/udp"
```

## Sources

- https://lightnvr.com/self-hosted
- https://github.com/opensensor/lightnvr (tag v0.51.0)
- https://runtipi.io/docs/guides/create-your-own-app-store
