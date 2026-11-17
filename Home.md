# Klipper–AxisForge Bridge wiki

A local dashboard that coordinates a **Klipper/Moonraker** host (extrusion,
heaters, master timeline) with an **AxisForge** ROS 2 worker driving a UR16e.
Klipper owns the XYZ/ABC/E timeline; the robot follows timestamped joint
trajectories. A/B/C are absolute degree offsets from AxisForge's saved Base-frame
nozzle RPY orientation; Klipper has no such axes and ignores them, while the
robot executes them.

## Start here

1. [Architecture](Architecture) – components, ownership, clock model, interlocks
2. [Setup](Setup) – network, Klipper host, ROS host, environment variables
3. [Bed probing and calibration](Bed-probing-and-calibration) – robot connection, TCP, ALPS scale, bed mesh
4. [Workflow](Workflow) – upload → preflight → synchronized start

## Reference

- [Operations and recovery](Operations-and-recovery) – aborts, heaters, clock checks, leases
- [Dashboard reference](Dashboard-reference) – tabs, telemetry, APIs, Pages launcher
- [Troubleshooting](Troubleshooting)
- [Testing](Testing)
- [Optional Klippy exporter](Klipper-exporter) – read-only, not used by synchronized jobs
- Protocol details: [docs/synchronized-jobs.md](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/blob/main/docs/synchronized-jobs.md)

Companion project: [AxisForge wiki](https://github.com/CrispyButtermilkChickenSalad/AxisForge/wiki).

**Safety:** this software is not a safety system. Keep the UR pendant and physical
E-stop reachable and an operator present. Independent speed override and mid-job
resume are unsupported; live tracking, pressure advance and print quality need
physical validation.
