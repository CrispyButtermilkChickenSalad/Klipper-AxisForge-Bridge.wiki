# Dashboard reference

Open **http://127.0.0.1:8080**. It binds to loopback and has no built-in
authentication; do not expose it (or Moonraker, or rosbridge) to untrusted
networks without authentication, TLS and access controls.

## Tabs

- **Setup & calibration** – robot connection, ALPS scale calibration, bed probe,
  nozzle TCP, heater/motion/clock options. See
  [Bed probing and calibration](Bed-probing-and-calibration).
- **G-code dashboard** – upload, preflight, synchronized start, abort.
- **Printer UI** tabs (Fluidd/Mainsail via `FLUIDD_URL`/`MAINSAIL_URL`, or one
  generic `PRINTER_UI_URL`) and **ALPS Logger** (`ALPS_LOGGER_URL`). Each has an
  **Open in new tab** fallback. An HTTPS dashboard cannot embed an HTTP printer
  UI; ALPS Web Serial may need a secure context or a separate tab. Don't weaken
  site security to force embedding.

## Read-only Klipper telemetry

Temperatures, heater targets, up to 3 minutes of Moonraker temperature history,
fan speeds, and print statistics (speed, flow, filament used, layers, elapsed
time, estimates). Speed is Klipper's toolhead velocity (can be zero for
extrusion-only moves). Flow comes from extruder velocity and the configured
filament diameter (retraction shows zero). Remaining time is approximate and
hidden while paused. These are Klipper statistics, not proof of robot
synchronization. The dashboard does not list or run macros.

## Live nozzle TCP (local WSL installation)

The current PC's dashboard also shows measured-joint nozzle coordinates in
**Robot Base** and **Print / bed** frames. Setup places these between homing and
ALPS calibration; the G-code dashboard places them immediately above Klipper
telemetry. Print XYZ requires a compatible completed physical bed map. A/B/C
remain available before homing when robot feedback is fresh.

Base R/P/Y are Euler angles, not the pendant's rotation-vector RX/RY/RZ.
Readings are monitoring data, not safety measurements. See
[frame semantics, staleness and calibration](Bed-probing-and-calibration#live-tcp-telemetry).
This addition is deployed locally; its application source has not yet been
pushed, so other installations may not have `GET /api/robot/tcp`.

## Staging behaviour

**Upload to both** stages the file in `AXISFORGE_GCODE_ROOT` (an existing
same-name file is rejected, not overwritten) and uploads it to Moonraker. A network
failure can leave the Moonraker outcome uncertain; check both before retrying.
Upload never starts or marks a job ready.

## GitHub Pages launcher

https://crispybuttermilkchickensalad.github.io/Klipper-AxisForge-Bridge/ is a
static launcher (source: `main` branch, `/docs`). It stores printer URLs in the
browser's local storage and opens tools separately; it does not run the dashboard,
ROS 2 or job control.

## Other APIs

`/api/sync/*` (status, preflight, start, abort), `/api/setup/tcp`,
`/api/robot/*`, `/api/load-calibration/*`. `/api/sync/status` exposes
`clock_profiles`, `clock_defaults`, `clock_options`, `clock_measurement` and
`clock_speed_guidance`.
