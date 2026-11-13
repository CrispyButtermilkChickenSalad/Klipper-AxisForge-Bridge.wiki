# AxisForge connection

> **Note:** this page was written before synchronized jobs existed. Statements that synchronization is unsupported are outdated; see [Workflow](Workflow), [Architecture](Architecture) and [Setup](Setup) for the current flow.


The dashboard uses **rosbridge** for ROS 2 connection and joint-state status.
It launches AxisForge's existing G-code interpreter locally for a planning-only
check. This is not a live Klipper-to-robot motion bridge: the two systems
cannot yet execute a synchronized print or coordinate live speed changes.

## What needs to run where

- Klipper and Moonraker run on a reachable Klipper host.
- ROS 2, the dashboard, and a built AxisForge workspace must be available in
  the dashboard process's execution environment. The dashboard starts
  `ros2 launch` **locally**, not on the rosbridge computer through WebSocket.
  Its G-code staging directory must also be locally writable and readable by
  that launch process.
- `rosbridge_server` must be reachable from the dashboard. It can run on the
  same computer or another appropriately secured ROS 2 host in the correct
  ROS domain.

A rosbridge connection alone does not establish an AxisForge, Klipper or
robot-control connection, and it does not prove that the correct robot,
calibration or controller is ready.

## 1. Prepare AxisForge and ROS 2

Install a ROS 2 distribution and prepare the AxisForge workspace and robot
driver appropriate for your system. Follow the
[AxisForge fork's setup instructions](https://github.com/CrispyButtermilkChickenSalad/AxisForge/tree/crispybuttermilkchickensalad-axisforge-klipper-follower)
for dependencies, models and building. If you already have AxisForge, verify
that your installed version provides the compatible launch arguments below
before using it with this dashboard. Do not overwrite an existing workspace
without reviewing the changes.

The experimental follower work is on a **fork branch**, not necessarily the
fork's default branch. For a separate new checkout, if desired:

```bash
git clone --branch crispybuttermilkchickensalad-axisforge-klipper-follower \
  https://github.com/CrispyButtermilkChickenSalad/AxisForge.git
```

In the sourced AxisForge environment, these read-only commands help verify the
workspace and launch interface:

```bash
source /opt/ros/humble/setup.bash
source /path/to/AxisForge/install/setup.bash
ros2 pkg prefix axisforge_bringup
ros2 pkg executables print_control
ros2 launch axisforge_bringup ur_master.launch.py --show-args
```

Humble is an example; use your installed ROS distribution and paths. The
referenced fork's launch file accepts `config`, `file` and `dry_run`. The
dashboard uses those arguments and expects the `gcode_interpreter` executable.
Make AxisForge's Python dependencies and models available to that launch
process as described in the fork's setup. If your installation uses a virtual
environment, ensure the launched node can access the correct environment; a
separate dashboard virtual environment does not automatically supply
AxisForge's dependencies.

## 2. Start rosbridge

Install `rosbridge_server` for your ROS distribution. For example, on a
supported Ubuntu/ROS 2 Humble installation:

```bash
sudo apt install ros-humble-rosbridge-server
source /opt/ros/humble/setup.bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

Leave that terminal running. Use the same `ROS_DOMAIN_ID` and appropriate DDS
network configuration as the robot's ROS graph. A separate ROS terminal can
check `ros2 topic list` and `ros2 topic echo --once /joint_states`; the latter
waits until a joint-state message arrives. These checks do not command motion.

The dashboard defaults to `ws://127.0.0.1:9090`. Set `ROSBRIDGE_URL` to your
actual WebSocket URL if rosbridge is elsewhere. rosbridge can expose powerful
ROS operations; keep it on a trusted network and use appropriate
authentication, encryption and access controls before allowing remote access.
The dashboard likewise defaults to loopback and has no built-in authentication.

## 3. Start the dashboard in the AxisForge environment

Install the dashboard using the [dashboard guide](Dashboard-guide). In the
terminal that starts it, source the ROS distribution and AxisForge workspace,
and ensure the dashboard's dependencies and AxisForge node dependencies are
available. For example, after preparing the relevant environments:

```bash
source /opt/ros/humble/setup.bash
source /path/to/AxisForge/install/setup.bash
export MOONRAKER_URL='http://<klipper-host>:7125'
export ROSBRIDGE_URL='ws://127.0.0.1:9090'
export AXISFORGE_GCODE_ROOT='/path/to/writable/gcode-directory'
# Optional: export AXISFORGE_CONFIG='/path/to/your/ur_master.yaml'
uvicorn bridge_dashboard.app:app --host 127.0.0.1 --port 8080
```

Replace the example paths and addresses. Run `uvicorn` from the bridge
checkout or an environment where `bridge_dashboard` is importable. The
staging directory must already exist and be writable. For an alternative
AxisForge launch target or executable, see the environment variables in the
[dashboard guide](Dashboard-guide).

Open the dashboard and check **ROS 2 / UR16e**. `Connected` means the
WebSocket is connected; fresh `/joint_states` indicates recent messages, not
validated robot identity or readiness. If the card is offline, check the
WebSocket URL, rosbridge process, network and ROS domain. If joint feedback
is missing or stale, check the driver and topic separately. Keep the operator,
UR pendant and physical emergency stops available.

## 4. Stage and check a file

Follow the [G-code job workflow](G-code-job-workflow): upload a file to
Moonraker and the local staging directory, then select it under **AxisForge
planning check**. The dashboard sends `dry_run:=true` to the launch file and
requires rosbridge to be connected. In the referenced fork, this is designed
to parse and plan using a configured dry-run joint seed without publishing
robot or extrusion commands. It has not been validated on the target robot.
The dashboard terminal contains the planning logs; a start message is not
proof that planning succeeded.

Do not run the standalone AxisForge interpreter and Klipper simultaneously to
simulate synchronization. The interpreter independently plans and retimes its
motion and expects its own extrusion path. A successful dry run is not a
Klipper preflight, collision or synchronization check.

## Optional: offline Klipper capture adapter

The fork's `print_control.klipper_follower` is an experimental **offline**
capture/replay validator. It does not connect to Moonraker or rosbridge, send
robot trajectories, or run a print. Setup, input format and bounds are
documented in the
[fork's follower guide](https://github.com/CrispyButtermilkChickenSalad/AxisForge/blob/crispybuttermilkchickensalad-axisforge-klipper-follower/docs/klipper-follower.md).
The Klippy exporter is optional for the dashboard's upload and planning
check. See [Klipper setup](Pages-and-Klipper-host-setup).

A live follower still requires reliable future motion coverage, clock mapping,
calibrated frames and robot model, continuous timestamped execution,
coordinated start/stop, and hardware safety validation. No such connection is
available in this bridge today.

## Validation notes

The fork's offline adapter at commit
[`3681069`](https://github.com/CrispyButtermilkChickenSalad/AxisForge/commit/3681069810a45c8fbfb6097b089b58a4754061a5)
was checked with offline unit tests and a CLI smoke test. ROS 2, rosbridge,
AxisForge planning, the UR driver and robot hardware were not available for
end-to-end validation. The separate Klippy startup and subscription-header
check is described in the [Klipper validation notes](Pages-and-Klipper-host-setup#validation-notes);
it did not validate robot following.
