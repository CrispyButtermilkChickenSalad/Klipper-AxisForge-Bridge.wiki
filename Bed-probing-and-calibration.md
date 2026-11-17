# Bed probing and calibration

This reference covers the local WSL dashboard's **Setup & calibration** page.
The live TCP panels and condensed Setup copy described here are installed on the
current PC, but their application-source changes have not yet been pushed.
Other checkouts may not expose these panels or `GET /api/robot/tcp` yet.
Power, brakes, Remote Control selection, installation TCP/payload and program
Load/Play remain manual pendant actions. Keep an operator and physical E-stop
available. Software checks are not a safety system or continuous collision check.

## What each feature establishes

| Feature | Calibrates or configures | Does not do |
| --- | --- | --- |
| Connect robot | Starts the PC UR driver and checks feedback | Power the arm, release brakes or play a program |
| Nozzle TCP offset | AxisForge tool0-to-nozzle translation, mm | Change UR installation TCP/payload or robot Base coordinates |
| Home & probe bed | Physical bed XY placement and surface heights | Calibrate load-cell grams |
| Live nozzle TCP | Reports measured-joint FK in Base and print coordinates | Command motion or replace pendant safety information |
| ALPS load calibration | Klipper load-cell counts per gram and tare reference, using an external scale | Read scale grams automatically or home the bed |
| Job configuration | Heater tests, corner policy and clock acceptance limits | Improve the underlying network or bypass preflight |

## Robot connection and TCP

The passive connection service listens on loopback port 8082. **Connect robot**
starts the configured driver; it never powers the robot or starts its program.
Select Remote Control, run External Control and set speed to 100% before motion.
Check the installation, tool and payload against the actual assembly.

The TCP editor changes only `tcp_offset_mm`. Changes apply on the next
planner/probe/calibration run, clear job preflight, and require re-probing when
the bed map used a different offset. Saving is blocked during active operations.
The prior config is retained as `.tcp-backup`; stale browser edits require Reload.
Values are finite X/Y/Z millimetres, each within +/-1000 mm.

API: `GET /api/setup/tcp` returns offset, revision and bed-map compatibility.
`POST /api/setup/tcp` requires `x_mm`, `y_mm`, `z_mm` and that exact revision.
It does not move the robot. Robot APIs: `GET /api/robot/connection`,
`POST /api/robot/connect`.

## Home and mesh sequence

Start above the bed centre with an unloaded, clean nozzle and clear travel.
Confirm the surface before any alignment or downward motion.

1. If needed, align upright by at most 0.5 degrees around the nozzle tip over
   at least 3 seconds. This does not rewrite a pendant Home waypoint.
2. Position Z with single-click controls, then Continue. Initial homing searches
   continuously for contact, backs off 3 mm to release, then uses a slower contact.
3. Confirm that the proposed front-left point is correct before scanning.
4. Scan the selected grid. Travel clears the highest measured surface by 3 mm;
   contacts use a 0.1 mm near-contact search followed by 0.01 mm precision passes.
5. Return to the corrected starting pose. Only a completed valid result replaces
   the active map; failed scans preserve the previous map.

Starting a routine clears saved preflight. Re-home whenever the surface moves.
Simulation uses synthetic data and a separate output; it never establishes a
physical bed frame.

### Bed placement and bounds

The starting nozzle XY becomes the mesh centre. At bed direction 0 degrees,
bed +X/+Y follow Base +X/+Y. Front-left is negative X/Y from centre. Bed direction
rotates the grid, not the nozzle. First-point offsets before rotation are
`margin - width/2`, `margin - depth/2`. The saved placement is used for printing.
G-code XY, including purge lines and parking, must remain within 0..width/depth.
Changed bed dimensions require a new mesh and preflight.

### Adjustable probing settings

| Setting | Range / default | Meaning |
| --- | --- | --- |
| Initial search | 0.5..10 mm/s; default 5 | First homing descent |
| Maximum Z search | 5..350 mm; default 350 | Downward range from the current adjusted start, not a pendant Home |
| Fine rehoming | 0.02..1 mm/s, slower than initial | Second homing contact |
| Upward lifts | 1..20 mm/s; default 10 | Retractions and lifts |
| Grid | 2..9 points per axis; default 3 x 3 | 4..81 points inside the edge margin |
| Bed direction | -180..180 degrees | Grid yaw in Base XY |
| Mesh contact | 0.02..0.5 mm/s | Precision-contact speed |
| Contacts per point | 1..5 | At least two needed to measure repeatability |
| Maximum Z spread | 0.005..0.05 mm | Reject inconsistent repeated heights |

Slower contacts and repeated samples can improve repeatability. A tighter spread
rejects inconsistent results rather than correcting them. XY travel uses the
configured AxisForge travel speed. Saving settings works offline, clears
preflight and affects the next routine.

Review the entire possible Z descent before every attempt. Estimate the current
nozzle-to-bed gap; the previous on-screen guidance suggested 50 mm extra only
where the whole path is permitted. If an earlier attempt already lowered the
arm, reduce the range accordingly. Full requested paths are sampled against the
UR controller's active safety limits before setup moves; a rejected sample or
unavailable query blocks movement. Safety planes may shorten permitted travel.

### Cold and heated probing

Cold probing requires heater targets off and nozzle below 50 C. Heated probing
requires matching targets set manually in Fluidd/Mainsail. The routine waits
within +/-2 C for the chosen soak and takes a fresh unloaded ALPS baseline.
Use a clean nozzle and heat-compatible surface. **Completion or Stop does not
turn off these manually controlled heater targets.**

With the default trigger, heated probing allows an unloaded noise range of
8,000 counts versus 5,000 cold. Drift, contact and overload guards still apply;
more soak time may be needed. Raw-count thresholds are sensor-signal limits,
not verified mechanical force ratings. Use the actual installed profile;
older 20,000/60,000-count examples are not authoritative for this installation.

### Failure, release and retry

- After both homing contacts establish Home, a recoverable mesh failure may
  release upward, lift clear and return Home. An incomplete scan is not saved.
- **Stop probing** cancels movement. Lost feedback, unsafe load or an unconfirmed
  stop blocks automatic return; do not assume a return will occur.
- Z positioning keeps XY and orientation fixed. Downward positioning stops on
  contact. While loaded, use Up 0.1 mm or finer; larger steps require fresh
  unloaded readings.
- Recoverable contact failures retain the original unloaded baseline. If load
  rises during an upward step, movement stops; further steps wait for fresh
  readings below the original release ceiling. No step repeats automatically.
- Finish recovery ends the attempt without resuming. Retry starts fresh checks
  and confirmations; it does not first lift the arm or resume an interrupted path.
- Missing heartbeats, closed control input, expired confirmations, stale
  sensor/joint data, noise, saturation, sensor errors, excess load, unexpected
  heater conditions, no contact, or contact failing to clear stop the routine.
  Sensor faults, lost control and unconfirmed stops need manual recovery.

## Live TCP telemetry

Setup shows telemetry between homing and ALPS calibration; the G-code dashboard
shows it directly above Klipper telemetry. Both share read-only
`GET /api/robot/tcp`, refreshed twice per second.

Base XYZ is the nozzle position from measured joints, AxisForge's kinematic model
and saved tool offset. Base R/P/Y are Euler angles, **not** the pendant's
rotation-vector RX/RY/RZ, and the pendant may have a different tool TCP selected.

Print XYZ remains unknown until a valid completed physical map with a calibrated
bed frame is available. Homing/probing in progress, incompatible/simulated maps,
or a location outside map coverage suppress print XYZ. Print Z subtracts the
surface height and `bed_z_adjust_mm`, inverting the planner transform. A valid
saved map survives restarts; re-home if anything moved.

A/B/C are Euler offsets from AxisForge's saved print orientation in Base,
available before homing with fresh measured joints. Bed yaw does not rotate
their reference because the existing G-code planner uses Base-frame RPY offsets.
Angles wrap at +/-180 degrees; at pitch +/-90 degrees roll/yaw are not unique.
Joint samples older than 250 ms are unavailable; stopped browser updates clear
displayed coordinates. These are not commanded positions or safety measurements.

## ALPS weighing-scale calibration

This routine **does save Klipper's load-cell calibration**, unlike the older
two-weight/manual-logger walkthrough. It does not create a bed map.

1. Place an upright nozzle over the scale using the existing arm controls.
   Confirm the actual starting pose and unloaded nozzle.
2. Use dashboard Z controls to leave at most a 20 mm gap, then Continue.
   Search descends in 0.01 mm steps at 0.1 mm/s up to 20 mm; contact stops
   descent, followed by a 5 mm lift at 0.5 mm/s.
3. Tare the unloaded weighing scale and confirm. Klipper records the unloaded
   reference.
4. Apply load using fine Z steps. Enter the actual stable scale reading
   (50..25,000 g input range) and Record. **The range is not a force rating.**
   Respect the load cell, nozzle mount and scale capacities.
5. Use Up to unload before Save. Save holds the robot stationary, turns heaters
   off and invokes Klipper `SAVE_CONFIG`, restarting Klipper. Await verified
   completion.

Record sends the measured grams to Klipper without moving the arm. Do not infer
grams from uncalibrated counts. An accepted measurement is used once; restart
calibration if the value needs correction. After a verified save, ALPS Logger
should read Klipper's saved `counts_per_gram` and `reference_tare_counts`; no
separate two-weight logger calibration is needed.

### Loading limits and temperature

Manual loading after tare defaults to 120,000 raw counts, adjustable
90,000..250,000. Initial scale search, homing and mesh probing have a separate
120,000-count overload limit in this setup. None is a mechanical force rating.

Travel is bounded to 25 mm above detected contact and 0.25 mm below it. Down
steps larger than 0.1 mm must end at least 0.5 mm above contact; use 0.1 mm or
finer to load. At the load limit, only fine upward release is available while
feedback remains valid. Sensor, temperature and motion faults still stop the run.

For chosen-temperature calibration, set the target manually in Klipper. The
page does not turn heaters on. The routine waits within +/-2 C for 30 seconds
before its baseline. Verify that the scale/contact surface tolerates the nozzle.

### Recovery and unfinished calibration

Z steps are single-use, with XY and orientation fixed. Downward positioning
stops on contact; only the loading stage permits fine contact-loading steps.
Recovery retains the original unloaded reference; use Up 0.1 mm or finer while
loaded. Finish recovery ends without saving. Sensor faults, lost control and
unconfirmed stops do not permit dashboard release.

**Clear unfinished Klipper calibration** discards only an unfinished session,
not previously saved values. Use it if an older console session remains open.
A failed save is not success: keep the robot stationary and inspect the reported
Klipper configuration/error before retrying.

Calibration routes under `/api/load-calibration/` use GET for status and POST
for actions. Confirmations and moves require the current single-use stage/token;
they expire and cannot be queued or replayed.

## Job options and fault diagnosis

Preflight heats only selected heaters to the file targets, switches all targets
off, then validates robot timing without motion. Unchecking a configured heater
skips its test, not its temperature commands at Start. Unconfigured heater
commands are ignored only when explicitly unchecked, with a warning.

Corner policies change junction planning; Klipper pressure advance stays active.
Changed choices require preflight again. Clock profiles accept more or less
uncertainty; they do not fix packet loss, change heartbeat deadlines or prove
physical synchronization.

For rejected motion, check the exact safety-limit/feedback error, not just
connection status. For calibration conflicts, finish the active operation and
reload the current revision. For timing faults, distinguish the heartbeat reply,
watchdog lease, clock alignment and robot tracking error. Never relax a guard as
a substitute for identifying the cause.
