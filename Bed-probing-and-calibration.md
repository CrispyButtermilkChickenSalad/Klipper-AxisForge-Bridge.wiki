# Bed probing and calibration

Everything here lives under **Setup & calibration** in the dashboard. Arm power,
brakes, Remote Control selection and program Load/Play have no dashboard
controls; do them on the pendant.

## Connect the robot

The passive `robot-connection` service (port 8082, loopback only, started by
`docker compose --profile klipper up -d`) launches the configured UR driver when
you press **Connect robot**. No Docker socket is exposed. APIs:
`GET /api/robot/connection`, `POST /api/robot/connect`.

`python3 scripts/open_dashboard.py --install` (in AxisForge) adds a desktop menu
entry and dashboard autostart after login.

## Nozzle TCP offset

**Nozzle TCP offset** loads and saves AxisForge's X/Y/Z nozzle offset (mm). It
changes only `tcp_offset_mm` in the shared AxisForge config; the UR controller's
tool settings stay manual. Changes apply on the next planner/probe/calibration
run with no restart. Save is blocked during active operations and clears any
saved preflight. Re-probe if the bed mesh was measured with a different TCP. The
previous config is kept as the adjacent `.tcp-backup`; stale browser edits need
an explicit reload.

- `GET /api/setup/tcp` returns `tcp_offset_mm`, a config `revision` and bed-mesh
  TCP compatibility.
- `POST /api/setup/tcp` takes finite `x_mm`, `y_mm`, `z_mm` (±1000 mm) and the
  exact `revision`. It does not move the robot or set the UR TCP; hardware may
  be offline.

## ALPS scale calibration

**Start scale routine**: move home manually and confirm scale placement. It finds
contact with a slow Z-only descent, lifts 5 mm and waits for scale taring. Use
single-click Z baby steps to establish two measured loads and record both in
**ALPS Logger → Calibration**. Press Up to unload before Finish. The routine uses
uncalibrated raw counts and never writes the logger/Klipper calibration or bed
mesh. Simulations need no hardware; physical validation is still required.

API: `/api/load-calibration/{status,start,confirm,action,abort}` (status is GET,
the rest POST). Confirmation needs the current stage/token; a step needs
`{"command":"step","token":"<current token>","delta_mm":-0.01}`. Actions are
single-use and expire.

## Home & probe the bed (ALPS load cell)

The dashboard supervises a native AxisForge ROS process. The ALPS load cell under
the hotend detects nozzle contact; the measured robot nozzle TCP supplies height.
Klipper does not command robot Z, so Klipper `PROBE`/`BED_MESH_CALIBRATE` are not
used.

**Before starting:** UR driver and External Control running, Remote Control
selected, speed 100%. Nozzle upright in the probing orientation, clean, below
50 °C, clear of the surface and unloaded; both heater targets zero. A tilted
start pose is rejected (no automatic rotation or joint-space approach). Clear the
lift and travel area.

| Stage | What happens |
| --- | --- |
| 1. Confirm surface | Flat surface under an unloaded nozzle; records baseline, descends Z only at 0.5 mm/s in 0.05 mm steps; stops on sustained contact or after 20 mm |
| 2. Repeat slowly | Retract 3 mm, verify load clears, approach at 0.1 mm/s in 0.01 mm steps; contacts must agree within tolerance |
| 3. Confirm front-left point | Lift to 10 mm above the original start Z, travel to the first grid point (default X30 Y30); confirm it is the front-leftmost mesh point |
| 4. Measure and return | Nine-point serpentine grid, 3 contacts per point, max Z spread 0.05 mm; lift, return in XY, then Z to the saved start pose |

Only a complete grid plus a successful return replaces the active bed map.
Readings stay in `bed_probe.pending.yaml` until then; the old map is backed up.
Starting homing clears the saved preflight (re-run it afterwards).
**Simulate routine** uses synthetic data, writes a separate result and does not
count as physical homing.

**Stop probing** cancels motion. The routine also stops on missing heartbeats,
closed control input, expired confirmation, stale sensor/joint feedback, noise,
ADC saturation/errors, excess load, heater activation, another job taking
control, no contact found, or contact not clearing. After a cancel/failure it does
not auto-return through an unverified scene; resolve the cause and restart.

### Thresholds

Default profile: AxisForge `src/axisforge_bringup/config/bridge_bed_probe.yaml`.
Raw ADC counts: contact delta **20,000**, max excursion **60,000** relative to the
unloaded session baseline; either polarity triggers. No gram conversion needed;
Klipper's scale, tare, calibration flag and config are untouched.

These are commissioning values, not verified force limits. Mellow's `set 20000`
is only an example, and the vendor's filtered signal is not established to match
the Klipper ADS131M02 raw stream. `contact_offset_mm` corrects nozzle/load-cell
deflection (zero = no correction). A host/network loop gives no hardware force
guarantee.

### Requirements

- ALPS bulk stream on the Moonraker host, port **7126** (override `ALPS_BRIDGE_URL`)
  and a `load_cell_probe` Klipper object.
- Entry point `ros2 run print_control bridge_bed_probe --config ... [--profile ...]`
  (supervised JSON on stdin with heartbeats and single-use token confirmations; use
  the dashboard normally).
- All motion processes share `AXISFORGE_ROBOT_LOCK` (Docker setup provides it).

The terminal load-cell script and calibrated-grams mode remain available; see
AxisForge's README.
