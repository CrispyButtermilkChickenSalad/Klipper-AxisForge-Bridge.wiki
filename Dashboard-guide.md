# Dashboard configuration and safety

> **Note:** this page was written before synchronized jobs existed. Statements that synchronization is unsupported are outdated; see [Workflow](Workflow), [Architecture](Architecture) and [Setup](Setup) for the current flow.


The project aims to synchronize G-code jobs between an AxisForge-controlled
robot and a Klipper toolhead. That synchronization is not implemented: the
dashboard stages the same file for both systems but cannot run them together.
See the [G-code job workflow](G-code-job-workflow) for the available steps.

## Host layout

Run Klipper and Moonraker on a compatible Linux host, and run ROS 2, AxisForge
and the dashboard on a system with the required ROS and robot-driver
dependencies. These may be separate computers. Set `MOONRAKER_URL` to the
reachable Moonraker address.

A separate 64-bit ROS computer is generally the safer starting point when a
printer host has limited memory or a printer-specific OS. ROS distribution and
architecture support vary; see the [ROS platform matrix](https://www.ros.org/reps/rep-2000.html)
and AxisForge's prerequisites. A conventional x86-64 Ubuntu 22.04 computer
with at least 8 GB RAM is a practical starting recommendation for ROS 2
Humble, not an AxisForge minimum.

## Run the dashboard

Install `rosbridge_server` for the ROS distribution used by AxisForge. In one
terminal, source ROS, the AxisForge virtual environment if needed, and its
workspace, then launch rosbridge:

```bash
source /opt/ros/humble/setup.bash
source /path/to/AxisForge/.venv/bin/activate
source /path/to/AxisForge/install/setup.bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

In another terminal, clone this repository and install its requirements in a
virtual environment:

```bash
git clone https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge.git
cd Klipper-AxisForge-Bridge
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
source /opt/ros/humble/setup.bash
source /path/to/AxisForge/install/setup.bash
export MOONRAKER_URL='http://<klipper-host>:7125'
export AXISFORGE_GCODE_ROOT=/path/to/AxisForge/src/print_control/gcode
uvicorn bridge_dashboard.app:app --host 127.0.0.1 --port 8080
```

Use your actual paths and ROS distribution. The AxisForge launch command must
also have its own runtime dependencies available. The dashboard starts
`axisforge_bringup/ur_master.launch.py` with the selected file, optional
config and dry-run flag. Open `http://127.0.0.1:8080`.
See [AxisForge connection](AxisForge-connection) for the ROS connection,
launch environment and experimental follower limitations.

The service binds to loopback by default. Do not expose it to a network without
authentication, TLS and appropriate access controls.

## Environment settings

| Variable | Purpose |
| --- | --- |
| `MOONRAKER_URL` | Moonraker address; default `http://127.0.0.1:7125`. |
| `MOONRAKER_API_KEY` | API key if Moonraker requires one. |
| `ROSBRIDGE_URL` | rosbridge WebSocket URL; default `ws://127.0.0.1:9090`. |
| `AXISFORGE_GCODE_ROOT` | Existing writable AxisForge G-code directory. |
| `AXISFORGE_CONFIG` | Optional AxisForge calibration YAML. |
| `AXISFORGE_LAUNCH_PACKAGE`, `AXISFORGE_LAUNCH_FILE`, `ROS2_COMMAND` | Override the AxisForge launch target or executable. |
| `FLUIDD_URL`, `MAINSAIL_URL` | Add tabs for the respective printer UIs. |
| `PRINTER_UI_URL` | Configure one generic printer UI tab. With Moonraker on port 7125, the dashboard otherwise guesses the same host's root URL. Override it for custom ports or proxies. |
| `ALPS_LOGGER_URL` | Override the default ALPS Logger URL. |

Printer tools and ALPS open inside the local dashboard when their sites and the
browser allow framing. Each has an **Open in new tab** fallback. An HTTPS
dashboard cannot embed an HTTP printer UI. ALPS Web Serial may require a
secure context and may be restricted in an embedded frame; use the separate
tab if connection permissions fail. Do not weaken the sites' security
policies to force embedding.

The native dashboard displays read-only Klipper temperatures and heater
targets, up to three minutes of Moonraker temperature history, fan speeds,
and print statistics including speed, flow, filament used, layers, elapsed
time and available estimates. Colored markers beside the temperature readings
match the graph. The dashboard does not list or run macros.

Speed is Klipper's reported toolhead velocity, which may be zero for
extrusion-only motion. Flow is calculated from reported extruder velocity and
the configured active filament diameter; retraction is shown as zero flow.
The remaining-time estimate uses file progress and is approximate; the slicer
time is the file's estimated total, and ETA is omitted while paused. Layers and
slicer estimates are shown only when supplied by Klipper or file metadata.
These are Klipper job statistics, not proof of robot synchronization. Missing
Moonraker history or metadata is reported separately from current telemetry.
These readings do not provide controls for changing printer parameters or
running macros; job staging, the planning check, and stop requests remain
separate.

Fluidd and Mainsail can still issue commands directly to Klipper, including
from their own browser tabs. **Reserve non-emergency changes there for when no
print is running.** The warning in the embedded printer tab is advisory and
does not block those controls; use emergency stops whenever needed. The bridge
does not synchronize live parameter changes:
`M220` changes Klipper's feed rate but does not update AxisForge's robot path
or timing. `M221` changes extrusion, not robot motion. Commands in uploaded
G-code and macros can also change settings without passing through this
dashboard.

The GitHub Pages site is currently a static launcher. It stores printer URLs in
the browser and opens the tools separately. It cannot itself run Python, ROS 2,
rosbridge, or a motion coordinator. A future static frontend could reach a
separately running local service, subject to HTTPS/mixed-content, browser
private-network, CORS, WebSocket, authentication and authorization constraints.
The current Pages launcher is not configured to use the dashboard API.

## Workflow and safety

Uploading a `.gcode` file stages it in `AXISFORGE_GCODE_ROOT` and uploads it
to Moonraker. Upload is not preflight and does not start either system. The
AxisForge planning check is dry-run only. Live starts and synchronized
calibration are disabled.

AxisForge currently calculates an extrusion profile and publishes
`/stepper/speed` and `/stepper/move`, expecting a ROS subscriber such as its
Portenta firmware. The dashboard does not stream those messages to Klipper.
Klipper should own extrusion in the intended architecture, but the
Klipper-timed robot follower and shared timeline are not implemented. HTTP
G-code streaming is not a deterministic substitute.

The read-only exporter reports retained queued and historical trap-queue
segments in Klipper print time. It does not provide guaranteed completeness,
future lead time, clock mapping, synchronized start or safe robot control.
The AxisForge fork's experimental adapter is offline-only. Integrating a
real follower needs a validated clock transform, coordinated start/stop,
calibrated robot frame and continuous timestamped controller, among other
requirements. Do not use the exporter to command a robot or run synchronized
prints.

The dashboard's stop request publishes AxisForge's `/kb/shutdown` and waits for
its process to exit. Its emergency-stop control requests Klipper shutdown and
AxisForge cancellation independently; either may still require a hardware
stop. These controls are not substitutes for the UR pendant, physical E-stop,
workspace checks or an operator present at the machine.

## Tests

```bash
python -m unittest discover -s tests
```

## Validation notes

The Klippy exporter startup and subscription header were checked on a Mellow
FLY-MINI-Pad; see the [Klipper setup validation notes](Pages-and-Klipper-host-setup#validation-notes).
That host has an Allwinner H3 and 512 MB RAM, so it is not a practical
starting point for this AxisForge/ROS workload. ROS 2, AxisForge planning and
robot execution were not validated on the target hardware.
