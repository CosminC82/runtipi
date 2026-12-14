# LightNVR

Open-source (GPLv3) network video recorder for RTSP and ONVIF cameras.

- Web interface: `http://<server-ip>:8187`
- First login: `admin` / `admin`. LightNVR makes you change the password immediately.
- Recordings, database and models: `data/storage` in the app's data folder.
- Configuration: `data/config`.

Only the web port is published. RTSP (8554) and WebRTC (8555) are not; use HLS or MSE live view.
