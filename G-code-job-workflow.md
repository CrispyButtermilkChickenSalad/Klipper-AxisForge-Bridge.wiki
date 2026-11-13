# G-code job workflow

> **Note:** this page was written before synchronized jobs existed. Statements that synchronization is unsupported are outdated; see [Workflow](Workflow), [Architecture](Architecture) and [Setup](Setup) for the current flow.


This guide covers preparing a G-code job for the AxisForge robot and the
Klipper toolhead using the local bridge dashboard.

> **Stop before printing:** synchronized robot-and-toolhead execution is not
> implemented. The dashboard can upload and stage a file and attempt an
> AxisForge planning-only check, but it cannot prepare a synchronized job or
> start a coordinated print. Do not start the two systems separately as a
> workaround.

The ROS/AxisForge integration and planning check have not been validated on
the target robot. Keep the operator present and the UR pendant and physical
emergency stops accessible. The dashboard is not a safety system.

## 1. Prepare the file and setup

1. Prepare a non-empty `.gcode` file intended for your robot/toolhead setup.
   The same original file is sent to Klipper and staged for AxisForge; you do
   not need to create a separate pre-interpreted file.
2. Confirm that the file's commands, coordinates, extrusion, limits and
   configuration are appropriate for **both** systems. Uploading does not
   establish compatibility, and the two systems may interpret commands
   differently.
3. Set up Klipper and Moonraker on the toolhead host, and ROS 2, AxisForge,
   rosbridge and this dashboard on the ROS computer. Configure a writable
   `AXISFORGE_GCODE_ROOT` and the correct `MOONRAKER_URL`. Follow the
   [dashboard setup guide](Dashboard-guide) for commands, environment
   variables and host recommendations.

The experimental Klipper exporter is read-only and optional for the upload
and planning steps below. Installing it does not enable synchronized printing.
The [GitHub Pages launcher](https://crispybuttermilkchickensalad.github.io/Klipper-AxisForge-Bridge/)
only opens tools; use the **local dashboard** for this workflow.

## 2. Open the dashboard and check connections

1. Start rosbridge and the dashboard as described in the
   [setup guide](Dashboard-guide), then open `http://127.0.0.1:8080` on the
   dashboard host. Use the actual port if configured differently.
2. Check that Klipper reports `ready`. Check the ROS 2 connection before
   running the planning check; a rosbridge connection alone does not prove
   that the robot, calibration or AxisForge are ready.
3. If the file selector reports `AXISFORGE_GCODE_ROOT is not set` or a missing
   directory, configure it to an existing writable directory and restart the
   dashboard. The preview without ROS or that directory configured cannot
   complete this workflow.

Dashboard layouts and telemetry vary by installed version. A read-only
toolhead panel, when available, shows Klipper data; it is not evidence that the
robot and toolhead are synchronized.

## 3. Upload the G-code

1. Under **Upload G-code**, choose the `.gcode` file and select **Upload to
   both**.
2. On success, the dashboard stages the file in `AXISFORGE_GCODE_ROOT` and
   uploads it to Moonraker's G-code files. It does **not** start either system
   or mark the job ready.
3. If the upload reports an error, inspect the message and both destinations
   before retrying. In particular, a network failure can leave the Moonraker
   upload outcome uncertain. An existing file with the same name in the
   AxisForge staging directory is rejected rather than overwritten.

## 4. Run the AxisForge planning check

1. Under **AxisForge planning check**, select the staged file and choose
   **Run planning check**. The dashboard requires an active rosbridge
   connection and launches AxisForge with `dry_run:=true`.
2. In the referenced AxisForge fork, the interpreter parses the file and
   plans robot actions using a configured dry-run joint seed. It is designed
   not to publish robot or extruder commands in this mode. Check the terminal
   running the dashboard for the AxisForge planning logs and errors.
3. **Started planning check** means the launch process started, not that
   planning succeeded. The dashboard does not present a validated,
   synchronized preflight result. Even a successful AxisForge dry run uses a
   configured seed rather than the actual robot starting state and does not
   prove calibration, collision safety or compatibility with Klipper timing.

## 5. Ready jobs and starting a print

**This step is unavailable.** The **Ready jobs** section does not currently
contain runnable synchronized jobs, and live AxisForge starts through the
bridge are disabled. The timing-calibration dry run is also unavailable.
Uploading to Moonraker or passing the AxisForge planning check does not change
that.

A future coordinated workflow needs, at minimum, validated robot and Klipper
preflight, a shared motion timeline and clock mapping, a suitable robot
controller, coordinated start/stop and hardware safety validation. Do not
manually start the Klipper job and the robot independently to imitate a
synchronized print.

## Monitoring and stops

Fluidd and Mainsail can control Klipper directly. Reserve non-emergency changes
there for when no print is running. Their embedded warning is advisory and
does not block controls. The bridge does not synchronize live parameter
changes: for example, `M220` changes Klipper's feed rate but does not update
AxisForge motion.

The dashboard stop and emergency-stop buttons request actions from software
independently; either system may fail to respond. Use the physical emergency
stops whenever needed.
