# Pages and Klipper host setup

## GitHub Pages

The static launcher is published at
https://crispybuttermilkchickensalad.github.io/Klipper-ROS2-Bridge/.
The repository's Pages source is the `main` branch, `/docs` directory,
configured under **Settings > Pages > Build and deployment**.

Enter the Fluidd or Mainsail HTTP(S) address in the launcher; it is saved in
that browser's local storage. The ALPS Logger link is preconfigured.

The Pages site is a static launcher. It does not host the local dashboard, ROS 2,
the motion bridge, or synchronized job control.
Fluidd and Mainsail remain capable of controlling Klipper directly; reserve
non-emergency changes for when no print is running, and use emergency stops
whenever needed. The bridge does not coordinate live parameter changes with
AxisForge.

## Local dashboard connection

Run the dashboard on the ROS 2/AxisForge computer. Set `MOONRAKER_URL` to
`http://<klipper-host>:7125` and `AXISFORGE_GCODE_ROOT` to an existing,
writable AxisForge G-code directory before starting the service. See the
[dashboard guide](Dashboard-guide) for installation and optional settings.
The dashboard binds to `127.0.0.1` by default; do not expose it to a network
without authentication, TLS, and appropriate access controls.

Uploading a `.gcode` file stages it for AxisForge and uploads it to Moonraker;
it does not start a print or establish a synchronized job.

## Experimental Klippy exporter

The host was accessed as `fly` over SSH after independently verifying its
ED25519 host-key fingerprint and authorizing a dedicated public key. The
reported Klipper version was `v0.13.0-820-g0cee841e3-dirty` and Moonraker
reported `v0.9.3-0-g71f9e67`. After installation, the dedicated key was
removed from the host's `authorized_keys` and from the computer.

The following changes were made while the printer reported idle and all
available heater targets were zero:

1. Copied `klipper_extras/robot_motion_bridge.py` from this repository to
   `/home/fly/klipper/klippy/extras/robot_motion_bridge.py`. Its SHA-256 was
   `1ec4da5a3bce3c2d60adbd70d14599bf2c02bdc278dc0363efd367ea5929a0aa`.
2. Backed up the original configuration to
   `/home/fly/printer_data/config/printer.cfg.robot_motion_bridge.20261111T133323Z.bak`.
3. Added the following section to `/home/fly/printer_data/config/printer.cfg`,
   **before** the `SAVE_CONFIG` block:

   ```ini
   [robot_motion_bridge]
   ```

4. Restarted Klipper through Moonraker's `POST /printer/restart` endpoint.
   The printer returned to `ready`, and the `robot_motion_bridge` object
   reported protocol 1, clock `klipper_print_time`, `toolhead` and `extruder`
   queues, and `control_ready: false`.

The first installation attempt placed the section after `SAVE_CONFIG`. Klipper
then reported a missing extruder `control` setting because its saved settings
were not loaded. The original configuration was restored from the backup and
Klipper was restarted successfully before the corrected placement was tried.

To check the installed status from a machine that can reach Moonraker:

```sh
curl 'http://<klipper-host>:7125/printer/objects/query?robot_motion_bridge'
```

The extra exposes `robot_motion/stream` through Klipper's API-server bulk
subscription mechanism. Its records describe retained queued and historical
trap-queue moves in Klipper print time. Delivery, retention, future lead time,
clock mapping and synchronized start are not guaranteed. A read-only
subscription returned the expected header; no motion records or robot
execution were tested during installation.

**Do not use this exporter to command a robot or run synchronized prints.**
It is a read-only prototype; live following, coordinated stopping, clock
mapping, calibration and hardware validation remain unimplemented.

## Removing the exporter

With the printer idle and heater targets off, remove the
`[robot_motion_bridge]` section from `printer.cfg` and remove
`klippy/extras/robot_motion_bridge.py`, then restart Klipper. Keep the
`SAVE_CONFIG` block intact. The dated backup is available for comparison, but
do not blindly restore it over later configuration changes.
