# Limitations

- One camera (one UVCDevice) per device; no camera controls (brightness
  etc.) or still image capture are exposed to the host.
- Bulk transfer only (no isochronous endpoint).
- When the host stops a stream in the middle of a frame, the transfer that
  was already queued is delivered when the stream is restarted: the first
  frame after such a restart can be corrupt.
- Full speed USB (all supported MCUs except the ESP32-P4) limits
  uncompressed YUY2 to small pictures, see
  [Bandwidth](Platforms#bandwidth).
