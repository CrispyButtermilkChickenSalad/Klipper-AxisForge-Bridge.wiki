# Optional: Klippy motion exporter

`klipper_extras/robot_motion_bridge.py` is an **optional, read-only** exporter of
retained queued/historical trap-queue segments in Klipper print time. The
synchronized workflow does **not** use it (that is `axisforge_sync`; see
[Setup](Setup)). It gives no guaranteed delivery, retention, lead time or clock
mapping, and must never be used to command a robot.

## Install

1. Printer idle, heaters off. Back up `printer.cfg` and any existing exporter file.
2. Copy `klipper_extras/robot_motion_bridge.py` to `<klipper>/klippy/extras/`
   (compare/back up an existing file; Klipper's user must be able to read it).
3. Add `[robot_motion_bridge]` to `printer.cfg` **before** the `SAVE_CONFIG`
   block, never inside or after it.
4. Restart Klipper, confirm `ready`, then:

   ```bash
   curl --fail "$MOONRAKER_URL/printer/objects/query?webhooks&robot_motion_bridge"
   ```

   Expect `control_ready: false`.

If Klipper fails to start, inspect the error and restore only the relevant
changes from backup.

## Remove

Idle printer, heaters off: delete the `[robot_motion_bridge]` section and the
installed file, restart Klipper, confirm `ready`. Keep `SAVE_CONFIG` intact.

## Validation history

Installed on a Mellow FLY-MINI-Pad (Klipper `v0.13.0-820-g0cee841e3-dirty`,
Moonraker `v0.9.3`): returned to `ready`, `control_ready: false`, read-only
subscription header received. Motion records and robot following were not tested.
The first attempt placed the section after `SAVE_CONFIG`, which made Klipper miss
saved extruder settings.
