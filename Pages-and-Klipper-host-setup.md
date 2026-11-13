# Pages and Klipper setup

> **Note:** this page was written before synchronized jobs existed. Statements that synchronization is unsupported are outdated; see [Workflow](Workflow), [Architecture](Architecture) and [Setup](Setup) for the current flow.


The local dashboard connects to an existing Moonraker instance. The optional
Klippy exporter is a separate, read-only prototype. Neither installation
enables synchronized robot printing.

## GitHub Pages

The static launcher is published at
https://crispybuttermilkchickensalad.github.io/Klipper-AxisForge-Bridge/.
The Pages source is the repository's `main` branch, `/docs` directory,
configured under **Settings > Pages > Build and deployment**.

Enter a Fluidd or Mainsail HTTP(S) address in the launcher; it is saved in
that browser's local storage. ALPS Logger is preconfigured. This static page
does not host the dashboard, ROS 2, the exporter or synchronized job control.
Fluidd and Mainsail can control Klipper directly: reserve non-emergency changes
for when no print is running, and use emergency stops whenever needed. The
bridge does not coordinate live changes with AxisForge.

## Connect the dashboard to Moonraker

1. Install and start Klipper and Moonraker using the instructions for your
   host. Confirm that Moonraker is reachable from the dashboard computer and
   that Klipper reports `ready`. Network address, port and authentication
   depend on your installation.
2. On the dashboard computer, set `MOONRAKER_URL` to the Moonraker URL, for
   example `http://<klipper-host>:7125`. Set `MOONRAKER_API_KEY` if your
   Moonraker setup requires it. Do not publish API keys in documentation or
   source control.
3. Start the dashboard using the [dashboard guide](Dashboard-guide). Check the
   Klipper status and read-only toolhead readings. If needed, set `FLUIDD_URL`,
   `MAINSAIL_URL` or `PRINTER_UI_URL` to your actual printer web interface.

The dashboard defaults to loopback. Do not expose it or Moonraker to untrusted
networks without appropriate authentication, TLS and access controls.
Uploading a `.gcode` file stages it for AxisForge and uploads it to Moonraker;
it does not start a print or establish a synchronized job.

## Optional: install the experimental Klippy exporter

The exporter is not required for dashboard status or G-code upload. It is
read-only and must not be used to command a robot or run synchronized prints.
Paths vary by installation; use the actual Klipper source and printer
configuration paths on your host.

1. Ensure the printer is idle and heater targets are off. Back up `printer.cfg`
   and any existing exporter file before modifying them. If you connect over
   SSH, verify the host key independently and use authorized credentials.
2. On the Klipper host, copy `klipper_extras/robot_motion_bridge.py` from
   this repository into the Klipper installation's `klippy/extras/`
   directory. Transfer it securely first if the repository is on another
   computer. For example, with `BRIDGE_DIR` and `KLIPPER_DIR` set to your
   actual paths on the Klipper host:

   ```bash
   cp -i "$BRIDGE_DIR/klipper_extras/robot_motion_bridge.py" \
     "$KLIPPER_DIR/klippy/extras/robot_motion_bridge.py"
   ```

   If a file already exists, compare and back it up before deciding whether to
   replace it. The user running Klipper must be able to read the installed file.
3. Add this section to `printer.cfg` **before** the `SAVE_CONFIG` block:

   ```ini
   [robot_motion_bridge]
   ```

   Do not insert it into or after the auto-generated `SAVE_CONFIG` block;
   saved settings may otherwise fail to load.
4. With the printer still idle and heaters off, restart Klipper using your
   installation's normal procedure. Confirm it returns to `ready`. From a
   computer that can reach Moonraker, for example:

   ```bash
   curl --fail "$MOONRAKER_URL/printer/objects/query?webhooks&robot_motion_bridge"
   ```

   Supply the Moonraker API key using the authentication method for your
   installation if needed. Check `webhooks.state` and the exporter status;
   `control_ready: false` is expected.

If Klipper fails to start, inspect its error and restore only the relevant
configuration changes from your backup, preserving any later edits. Restart
and confirm `ready` before continuing.

The `robot_motion/stream` API describes retained queued and historical
trap-queue records in Klipper print time. It does not guarantee delivery,
retention, future lead time, clock mapping or synchronized start. The
[AxisForge connection guide](AxisForge-connection) explains the separate
offline capture adapter and its limits.

## Remove the exporter

With the printer idle and heater targets off, remove the
`[robot_motion_bridge]` section and the installed exporter file, then restart
Klipper and confirm `ready`. Keep the `SAVE_CONFIG` block intact; do not
blindly restore an old backup over newer configuration.

## Validation notes

The exporter was installed on a Mellow FLY-MINI-Pad running a custom Klipper
build (`v0.13.0-820-g0cee841e3-dirty`) and Moonraker
`v0.9.3-0-g71f9e67`. Klipper returned to `ready`, the object reported
`control_ready: false`, and a read-only subscription returned its header.
Motion records, robot execution and synchronization were **not** tested.

For that installation, the extra was copied to
`/home/fly/klipper/klippy/extras/robot_motion_bridge.py`; the original config
was backed up as
`/home/fly/printer_data/config/printer.cfg.robot_motion_bridge.20261111T133323Z.bak`.
The installed file's SHA-256 was
`1ec4da5a3bce3c2d60adbd70d14599bf2c02bdc278dc0363efd367ea5929a0aa`.
A dedicated SSH key was authorized after host-key verification and removed
afterward. The first attempt placed the section after `SAVE_CONFIG`, causing
saved extruder settings to be missed; the backup was restored and Klipper
returned to `ready` before retrying with the corrected placement.
