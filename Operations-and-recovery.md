# Operations and recovery

## Stopping and recovery

**Abort both** works during preflight, heating, approach and execution. A fault
during committed extrusion shuts Klipper down to stop queued MCU steps; after
fixing the cause, restart Klipper and re-run preflight. Pause/resume and speed
changes during execution are unsupported; an external PAUSE/CANCEL aborts.

The dashboard's stop publishes AxisForge `/kb/shutdown`; its emergency-stop control
requests a Klipper shutdown and AxisForge cancellation independently, and either
may still need a hardware stop. **None of this replaces the UR pendant, physical
E-stop, workspace checks or an operator present.**

## Heater selection

Configured Klipper heaters default to checked, unconfigured to unchecked
(remembered per browser). A 0 °C/off command, or none, is skipped.

- Configured heater, unchecked: skips only its preflight heat test; **Start still
  follows its G-code temperature commands**.
- Unconfigured heater, unchecked: its commands are ignored for this job with a
  warning (e.g. bed commands on an unheated bed).
- Checked but unconfigured with a positive target: fails.

Temperature limits and cold-extrusion protection always apply. Changing a choice
requires a new preflight. Update dashboard and Klipper extra together.

## Robot timing failures

Reduce `max_velocity`/`max_accel` or the angular limits in `[axisforge_sync]`,
restart idle Klipper and re-run preflight. AxisForge never stretches the master
schedule to hide an infeasible path.

## Clock checks

Authenticated persistent Moonraker WebSocket; at least five samples, retrying
jitter for up to 20 samples / 1.5 s. Defaults: scheduling uncertainty and running
alignment both **10 ms**. **Clock timing** offers 5/10/15/20 ms alignment profiles
(15/20 keep 10 ms scheduling) plus bounded custom limits; every measurement
includes a 1 ms MCU allowance. Checks run before heating/approach, at run
boundaries and every 2 s during motion. Changing limits needs a fresh preflight.
Raising a limit does not repair a bad connection; prefer wired networking. See
[clock profiles](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/blob/main/docs/synchronized-jobs.md#clock-timing-profiles).

## Leases and heartbeats

Klipper and robot leases renew independently. Klipper heartbeats use a dedicated
persistent WebSocket with minimal acknowledgements; heating/motion keep a 0.5 s
reply deadline and the strict watchdog (normally 1 s). During non-actuating robot
preflight with heaters off, a guarded 3 s planning lease allows transport retries
up to 2 s; strict control must be re-acknowledged before preflight passes or
execution starts. A failed host check aborts Klipper without sending an
unknown-session abort to a robot that never received this preflight. Details:
[heartbeat phases](https://github.com/CrispyButtermilkChickenSalad/Klipper-AxisForge-Bridge/blob/main/docs/synchronized-jobs.md#heartbeats-during-preflight-and-printing).

Heartbeat exchange diagnostics include last/max latency, retries/recovery and
bridge event-loop delay. Worker diagnostics include lock wait and renewal gap.
These timings include software scheduling and processing, not just network RTT.
The dedicated heartbeat socket and continuously drained receive loop address
notification backlogs; expensive status, configuration and clock work stay off
the heartbeat path.

**Clock alignment is a separate guard.** The 17 November stationary validation
with concurrent status traffic exceeded the unchanged 10 ms limit after about
246 seconds: 10.13 ms reported alignment including 4.18 ms measurement uncertainty.
This is not evidence that a heartbeat reply timed out, or that a real print
succeeded. Rate diagnostics exist; a complete fix and long print remain
unvalidated. See the current
[synchronization validation notes](https://github.com/CrispyButtermilkChickenSalad/AxisForge/blob/main/docs/synchronized-jobs.md).

## Live parameter changes

Fluidd/Mainsail can still command Klipper directly. Reserve non-emergency changes
for when no job runs. `M220` changes Klipper feed rate but not the robot's path or
timing; the bridge does not synchronize live changes, and G-code/macros can change
settings without passing through the dashboard.
