# REMORA work notes

## Observed: transient GCS-heartbeat dropouts (2026-12-19)

- mavros 2.16.0 sends HEARTBEAT at 1 Hz by default (verified in source), and the
  Navigator's router receives it at a steady 1.0003 Hz (mavlink2rest counter).
- Nevertheless ArduSub logged "MYGCS: 255, heartbeat lost" at ~14:46 and 15:48 EST,
  each preceded by mavros re-requesting VER/home position (its reconnect ritual):
  a multi-second stall, both directions, roughly hourly. Cause unknown; the steady
  router counter points at the router↔ArduSub hop or a Pi-side stall.
- Sign test is immune in practice (MANUAL_CONTROL at 20 Hz refreshes the GCS timer,
  ArduSub/GCS_Mavlink.cpp:615); worst case is a safe bench disarm (FS_GCS_ENABLE
  default 2 = disarm, timeout 2500 ms).
- [ ] Task 10: count these events (`journalctl -u rotv-mavros | grep "heartbeat lost"`),
      find the cause before water ops. An armed 2.5 s stall at depth = unexpected disarm.

## Task 3: SITL model and hold-mode tests — core DONE (2026-12-19)

- REMORA SITL model committed `1d520f7868` (SIM_Submarine thruster set incl. physical
  yaw-drift on T3; SITL_cmdline entry; vehicleinfo `remora` frame whose sub-remora.parm
  pins FRAME_CONFIG 7 — physics and mixer cannot be selected inconsistently).
- Runner: remora-v1-firmware test/sitl/sitl_runner.py (pymavlink, venv, CSV+PNG per run).
- RESULTS (generic hydrodynamics caveat applies; ratios transferable, absolutes not):
  - ALT_HOLD: depth band 0.17-0.19 m, |pitch| <= 0.4 deg, steps recover. PASS.
  - ALT_HOLD + SIM_BARO_DELAY 500 at 10 m: band 0.55-0.88 m, stable (~4x softer).
  - REALISTIC 1.5 m PROFILE (human spec: surface start, accept 1.25-1.75 m, 60 s hold,
    profile-view PNGs with band shading in test/sitl/results/):
    full-rate 1.35-1.56 PASS | delay 250 (2 Hz avg-equiv) 1.35-1.66 PASS |
    delay 500 (2 Hz worst-case) DIVERGED into the surface zone and departed.
    Real 2 Hz sits between the last two. Consequences: pool ALT_HOLD engage >= 2-3 m;
    open q.8 (RBR faster than 2 Hz) PROMOTED for shallow work; consider softer
    PSC_VELZ/POSZ for pool configs. Depth itself is stability margin (10 m case only
    wobbled). Task 6 still proceeds as designed for at-depth ops.
  - SURFTRAK: locked 11.95 m, tracked 5 m ramp + 2 m step, max error 0.24 m. PASS.
- Runner lesson: rangefinder staleness is judged in SIM time; wall-clock DISTANCE_SENSOR
  injection must scale with --speedup (fixed).
- Optional follow-ups when relevant: range dropout/delay sweeps (ardusub_surftrak-style),
  2 Hz range injection, lever-arm asymmetry once distances known.

## Task 2: MANUAL-mode sign test PASSED (2026-12-19, run_20261219_162637.csv)

- Heave: ch1=ch2, below 1500 for up, ±100 counts at half stick (gain 0.5 stock, formula
  exact). Yaw: ch3 only, above 1500 for nose-starboard. Neutrals exact, ch4-8 silent.
- Convention for the bridge CONFIRMED on the mixer side: ch1/ch2 below 1500 = thrust up;
  ch3 above 1500 = stern to port. Physical direction check happens with the bridge (Task 8).
- Human's working assumption "W100 negative RPM = positive thrust" is NOT in the bench
  log (which records only that negative VC reverses rotation, not thrust direction).
  Recorded as UNVERIFIED in test/ardusub/README.md convention table; Task 8 in-air check
  must confirm the sign per mounted thruster (T1/T2 handedness may differ, open q. 3).
- STABILIZE tilt test PASSED 2026-12-19 (run_20261219_170752.csv): nose up -> ch1 1612 /
  ch2 1387, correct nose-down split. Task 2 bench portion COMPLETE. Residual +-5-9% output
  at level = integrator vs uncalibrated level + open-loop bench; redo level cal. Ctrl-C
  disarm bug in --hold fixed (rclpy SIGINT handler); pilot-input failsafe covered the gap
  and disarmed the vehicle itself. Physical thrust-direction check moves to Task 8.
- NAVIGATOR MOUNTING (permanent, confirmed by human 2026-12-19): board rolled 90°
  starboard-side-down relative to the vehicle; no yaw, no pitch rotation. AHRS read
  roll +88.4 / pitch +0.55 with the vehicle level. Fix: AHRS_ORIENTATION = 16 (Roll90),
  reboot, verify ~0/0 (if roll reads −90/180 instead, use 20 = Roll270). Then redo the
  accel LEVEL calibration in the new frame; compass cal still pending (Task 5).
  AHRS_ORIENTATION = 16 added to the Task 11 must-pin list.
- ROOT CAUSE of the day's failures: a ZOMBIE ArduSub process (second instance surviving
  firmware uploads). Symptoms: 2.83 Hz vehicle heartbeat, interleaved armed/disarmed
  SERVO_OUTPUT_RAW, doubled 30 s GCS-failsafe warnings (799/day), arm-then-instant-disarm,
  /mavros/state flapping. Fixed by full Navigator reboot. The 2 Hz "heartbeat lost" saga
  is gone post-reboot. CHECKLIST ITEM: after any firmware upload, verify heartbeat 1/1 is
  1 Hz (mavlink2rest) before trusting MAVLink data or running tests.
- "System 2" on the MAVLink network = BlueOS log-streaming service (REMOTE_LOG_BLOCK_STATUS
  at 1 Hz). Harmless.

## Task 2 state (2026-12-19)

- Sign test written: `test/ardusub/task2_sign_test.py` in `remora-v1-firmware`
  (+ README with preconditions and expected table). Pushed by the human as `3e4abcd`
  on `feature/rotv-ros2-bringup`. Awaiting live run on the Pi 5.
- Task 0 inventory additions seen while syncing that repo:
  - `rotv-companion/src/remora_rotv_bringup/.../w100_thruster_node.py` EXISTS, with
    failure-path tests (`test_w100_thruster_failures.py`, 257 lines) and a spec
    (`w100_thruster_ros2_spec.md`). Task 8 is partly built already: the remaining work
    is wiring it to `/mavros/rc/out` + arming state, not writing a node from scratch.
  - `depth.py` in the same package (RBR/TEOS-10 work, relevant to Task 6 companion side).
  - W100 bench README confirms the driver HAS a command timeout: `ST` (set to 500 ms on
    the bench) stops the motor when speed commands stop; keepalive re-send every 200 ms.
    Brief open question 4: answered YES (one live kill-test still listed in their
    next-steps). Max-rpm data: no ceiling to 1200 rpm at 48 V; 2000 rpm software clamp.

## Task 1: Custom frame — DONE, verified on hardware (2026-12-19)

- Frame committed as `5a90d87d73`, pushed to fork. Binary 2.3 MB (dynamically linked,
  normal for this pipeline), md5 `e745db029e`, saved as `~/ardusub-remora-5a90d87d73`.
- Human verified on the Navigator: heartbeat returns, version 4.5.7, `FRAME_CONFIG = 7`
  survives restart, servos 1-3 at 1500 while disarmed.
- BlueOS vehicle setup page shows no 3D model: expected for a custom frame, cosmetic only.
- Still to check: `SERVO4_FUNCTION`+ for leftover Motor4..6 from the stock frame (cleanup,
  not a blocker).
- Throttle factors assume equal T1/T2 lever arms; refine when distances arrive (open q. 2).

Next: Task 2 (sign test) — needs the Pi 5 up, since stick input goes through mavros.

## Task 0: What exists (2026-12-18)

### Firmware repo (this machine, Nemo-base)

- Branch `remora-4.5.7`, exactly at tag `ArduSub-4.5.7`, commit `30257f0118`.
- Fork wired up: remote `fork` = `git@github.com:Officially-Siddhant/remora-ardupilot.git`,
  branch `remora-4.5.7` pushed and tracking (`origin` stays upstream `ArduPilot/ardupilot`, never push there).
- Repo-local git identity: `Officially-Siddhant <Officially-Siddhant@users.noreply.github.com>`.
- SSH key `~/.ssh/id_ed25519` generated on Nemo-base 2026-12-18 and registered with GitHub.
- The Task 1 frame edit is NOT in this tree. Section 7 of the brief says it was handed to the human; it was never committed here.

### Network (from Nemo-base, via USB Ethernet `enxb8208e3c5750`, 10.0.5.50/24)

- Navigator `10.0.5.52`: reachable, BlueOS API answering.
- Pi 5 companion `10.0.5.51`: **unreachable, no route to host.** Likely powered off or unplugged.
  Blocks Task 0 items 2, 3, 4, 5 (companion repos, GCS contract, mavros version and plugins, mavros `target` field check).

### BlueOS MAVLink endpoints (Task 0 item 6) — queried live from `/ardupilot-manager/v1.0/endpoints`

| State | Name | Type | Destination |
|---|---|---|---|
| ON | Internal Link | tcpin | 127.0.0.1:5777 |
| ON | GCS Client Link | udpout | 192.168.2.1:14550 |
| ON | Ping360 Heading | udpin | 0.0.0.0:14660 |
| ON | MAVLink2Rest | udpout | 127.0.0.1:14000 |
| off | GCS Server Link | udpin | 0.0.0.0:14550 |
| ON | rotv-companion mavros | udpout | 10.0.5.51:14600 |
| ON | MAVLink2RestServer | udpin | 127.0.0.1:14001 |

Findings for the second-GCS risk (brief section 6, Tasks 2 and 10):

- `rotv-companion mavros` endpoint matches the brief exactly (udpout 10.0.5.51:14600).
- **`GCS Client Link` to 192.168.2.1:14550 is enabled.** Any laptop at the standard
  BlueROV topside address 192.168.2.1 running QGC becomes a second sysid-255 GCS.
  Disable this endpoint, or guarantee nothing sits at 192.168.2.1, during Tasks 2 and 10.
- The MAVLink2Rest pair serves BlueOS's own web UI (and Cockpit if opened). Opening the
  BlueOS page during failsafe tests can inject heartbeats/commands. Keep browser tabs
  closed during Task 2 and Task 10 measurements.

### Live vehicle state (queried via MAVLink2Rest)

- HEARTBEAT: `MAV_TYPE_SUBMARINE`, system status `MAV_STATE_CRITICAL`.
  Critical is expected right now: mavros (the configured GCS, sysid 255) is down with the
  Pi 5, so the GCS-heartbeat failsafe is active. Disarmed on the bench, this is harmless,
  and it incidentally confirms the GCS failsafe fires with nothing at sysid 255.
- AUTOPILOT_VERSION: flight_sw_version decodes to **4.5.7** — matches the self-built
  stock install recorded in brief section 7.

### Corrections to the brief

- None found yet in the parts that could be checked. The companion repos
  (`rotv-companion`, `remora-v1-gcs`) do not exist on Nemo-base at all; they live only
  on the Pi 5 and the Mac, so Task 0 items 2 and 3 can only run on those machines.

### Task 0 modification (2026-12-18)

The ROS 2 code is developed on the MacBook with pixi (actuators and sensors were tested
from there); the repo is on GitHub. Task 0 is therefore split: items 2-3 (code inventory)
run from a GitHub clone on any machine; items 4-5 (mavros version, plugins, `target`
field) are runtime checks on the deployed companion and are deferred to a Task 2
precondition. Item 6 (BlueOS endpoints) is already done, live against the Navigator.

Open question to the human: is the Pi 5 still the deployed companion, or is the Mac
taking that role? The brief's section 5 and the Task 10 failsafe chain assume the Pi 5.

### Answers from the human (2026-12-18)

- **The Pi 5 is the deployed companion** and runs mavros. Naming settled: Pi 4 + Navigator
  = "the autopilot" (ArduSub runs on the Pi 4; the Navigator is a HAT, not a separate FC);
  Pi 5 = "the companion". The brief's terms stand.
- **mavros on the Pi 5 is 2.16.0.** Task 0 item 4 (version) answered.
- **Task 0 item 5 answered from source**, pinned to 2.16.0: `send_cb` in
  `mavros/src/plugins/manual_control.cpp` sets `msg.target = uas->get_tgt_system()`
  (default 1; `fcu_url:=udp://:14600@` does not override it) and passes x, y, z, r
  through raw. Both brief claims hold. Re-confirm on the wire during Task 2 as a formality.
- **Brief correction (section 5):** the ROS 2 vehicle repo is not named `rotv-companion`.
  It is `MOBY-Robotics/remora-v1-firmware`, branch `feature/rotv-ros2-bringup`, developed
  on the Mac with pixi. Actuators and sensors were tested from the Mac.

### Open / blocked

- [ ] Clone `remora-v1-firmware` on Nemo-base (human runs the commands), then Task 0
      items 2-3: full code inventory.
- [ ] Remaining Pi 5 runtime checks before Task 2: confirm the mavros plugin set actually
      loaded (denylist in the launch config can exclude `manual_control`), via
      `systemctl cat rotv-mavros.service` and `ros2 topic list` while it runs.
- [x] git identity — set 2026-12-18 (GitHub noreply address).
- [x] Fork — pushed 2026-12-18, commit `2d30889fc5` confirmed on `fork/remora-4.5.7`.

## 2026-12-21 — Depth-rate decision: republishing rejected, EK3_HGT_DELAY adopted

Question raised: since the RBR feeds the RPi5 first, could the companion republish the
latest 2 Hz depth sample at 10 Hz so the controller "sees" a full-rate feed?

**Rejected, with source evidence.** The depth consumer is not a 10 Hz sample-and-hold on
the barometer: baro goes into EKF3, which fuses it with the IMU at the measurement's
timestamp, and AC_PosControl reads the EKF's continuous height/velocity estimate
(AC_PosControl.cpp:965-975). Between real samples the EKF already propagates on the IMU,
so duplicates add no information; worse, each duplicate is fused as a fresh independent
measurement, overweighting stale data exactly when it is most wrong, and the duplicate
stream hides real sensor dropouts from the health/failsafe layer.

**Adopted instead:** `EK3_HGT_DELAY` (AP_NavEKF3.cpp:233, default 60 ms) — tell the EKF
the height measurement's true latency so it fuses each sample at the right point in its
state history. This is the principled fix for a slow, laggy depth source. Written into
the brief: Task 6 design rule 7 (push each sample once, honest timing, never republish),
Task 11 must-pin row for EK3_HGT_DELAY, Task 12 pool card (engage ALT_HOLD at ≥2-3 m),
open question 8 promoted (faster RBR rate + measured sensor latency).

SITL A/B study of EK3_HGT_DELAY compensation: runner grew `--ekf-hgt-delay-ms`; results
to be recorded in remora-v1-firmware/test/sitl/REPORT.md.

## 2026-12-21 — EK3_HGT_DELAY A/B study results (SITL, 2→3 m step profile)

Six runs, 5x speedup, acceptance target ±0.25 m over the final 60 s hold. Full
write-up for reviewers: remora-v1-firmware/test/sitl/REPORT.md.

| Lag | EK3_HGT_DELAY | Held depth | Verdict |
|---|---|---|---|
| none | 60 (default) | 2.79-2.99 m | PASS |
| 250 ms | 60 | 2.79-3.02 m | PASS |
| 250 ms | 250 | 2.73-2.96 m | marginal FAIL (5/2753 samples 2 cm under the floor; amplitude = baseline, centred 5 cm low) |
| 500 ms | 60 | 2.35-3.41 m | FAIL (±0.5 m lag oscillation) |
| 500 ms | 500 | 2.92-3.14 m | PASS — tightest hold of the set |
| 500 ms @ 1.5 m target | 500 | 1.45-1.71 m | PASS — the exact scenario that diverged to the surface on 12-19 |

Conclusions: unmodelled depth latency was the only real threat found, and
EK3_HGT_DELAY set to the true sensor latency recovers near-baseline performance at
both 3 m and 1.5 m. Confirms Task 6 design rule 7 and the Task 11 must-pin row.
Residual observation: every run centres 0-13 cm shallow of target — absolute-band
verdicts clip when a stable trace sits low; look at steady-state offset separately.
Action for the vehicle: measure the RBR end-to-end latency (don't guess) and pin
EK3_HGT_DELAY to it.

## 2026-12-21 — Experiment 1b: inside the EKF (truth vs sensor vs belief)

New tool: remora-v1-firmware/test/sitl/ekf_panel.py parses a run's dataflash log
and overlays SIM.Alt (truth), BARO.Alt (delayed sensor) and XKF1.PD (EKF belief).
Run on both 500 ms runs (results/ekf_panel_500ms.png):

- Uncompensated: belief RMS vs truth 0.59 m — WORSE than the raw sensor (0.32 m).
  The EKF fuses each 500 ms-old sample as current, drags the estimate away from the
  IMU, and the belief trace is a smoothed/lagged/offset shadow in which the vehicle's
  own limit cycle is barely visible. The controller cannot damp an oscillation it
  cannot see — that is the divergence mechanism.
- Compensated (EK3_HGT_DELAY 500): belief RMS 0.15 m ≈ sensor noise floor (0.14 m),
  belief sits on truth despite the sensor being equally delayed.
- Caveat recorded in REPORT.md: part of the RMS gap is the compensated vehicle
  moving less; the mechanism evidence is the shape of the uncompensated belief trace.
- The ~0.1 m steady-state shallow offset from experiment 1 is real (visible in
  truth), not an estimation artifact. Separate look later.

## 2026-12-21 — Task 4: ISA500 rangefinder → ArduSub (steps 1-3 + T1 bench, companion side done)

Brief: TASK4_RANGEFINDER.md. Repo edits in remora-v1-firmware (left uncommitted —
the human commits that repo). Bench artifacts in the session scratchpad only;
results recorded here.

### Step 2 answers (file:line citations, remora-v1-firmware unless noted)

1. **Transport:** serial-over-TCP through the ISA500's own Waveshare/ZLAN serial
   server at 192.168.1.204:4196, raw TCP, serial side 115200 8N1
   (`rotv-companion/src/remora_rotv_bringup/config/rotv_sensor_config.yaml:25-31`);
   an FTDI USB-serial path exists for the bench (`:27`). Matches `docs/network.md:66`
   ("verified"). `docs/connections.md:137` said `10.0.5.514` — not a valid IPv4
   address; a typo for 192.168.1.204. **Fixed in connections.md** (2 places).
   The node resolves the transport in `isa500_altimeter_node.cpp:187-213`; TCP
   needs the islSdk EINPROGRESS fix the package already compiles in
   (`islsdk_tcp_client_bug.md`, `CMakeLists.txt:40-50`).
2. **Rate:** `rates_ms.ping: 200` → 5 Hz (`config/isa500.yaml:9`), measured 5.00 Hz
   on the 2026-11-09 bench over both FTDI and ZLAN (`README_isa500.md:227,236`,
   gaps 183-207 ms). Configurable (parameter + `~/set_sensor_rates` service,
   `isa500_altimeter_node.cpp:1050-1071`).
3. **Range message:** metres; `frame_id` `isa500_link`; `min_range`/`max_range`
   from the sensor's own settings (0.1 / 120 m) (`isa500_altimeter_node.cpp:718-727`).
   No return → `range = +inf` (`:724-726`), gated by `publish_inf_on_no_return`
   (`:717`). **ISA500 is a 0.1-120 m, 500 kHz altimeter** (datasheet Rev 3.3 facts
   recorded in `rotv-companion/isa500_node_todo.md:24`); the Task 4 brief's
   "500 m-class" misreads the model number — 500 is kHz, not metres.
4. **QoS:** reliable, depth 10, volatile (`isa500_altimeter_node.cpp:222-224`,
   `qos_reliable: true` in `isa500.yaml:7`). mavros's subscriber uses
   best-effort SensorDataQoS — compatible (reliable pub ≥ best-effort sub);
   confirmed live on the bench (subscription matched, data flowed).
5. **Health/validity:** per-echo `correlation` and `signal_energy` ride on
   `altimeter/echoes` (`Isa500Echo.msg`); diagnostics WARN below thresholds
   (`isa500_altimeter_node.cpp:899-915`) but **nothing gates publishing** —
   the only gate is has-return (`:687,717`). No mapping to MAVLink
   `signal_quality` exists; the mavros plugin hardcodes 0 ("unknown"), which
   ArduSub accepts, so nothing is needed.
6. **Build/run status:** macOS-only until today (`README_isa500.md:187-188`).
   `pixi.toml` platforms are osx-arm64 + linux-aarch64 only — the x86 build
   machine isn't covered, so built via a scratch pixi env (linux-64, robostack
   Jazzy) against the repo sources: **first Linux build, clean on the first
   attempt** (remora_msgs 28 s, remora_rotv_bringup 38 s, no warnings). The
   `if(APPLE)` guards isolate the mac-only serial code correctly
   (`CMakeLists.txt:31-34`). Pi 5 (aarch64) build still pending — needs the Pi.
   The node IS in the bringup launch (`remora_rotv_bringup.launch.py:40-43`,
   unconditional include of `isa500.launch.py`).
7. **Author's TODOs:** `isa500_node_todo.md` is the original spec; its §7
   follow-ups: ZLAN/TCP transport (done since), SoS correction service, echogram
   GCS widget (neither blocks Task 4), and **retire the Pi's MQTT startup app**
   — that one matters: it holds the sensor's port; systemd unit name still
   unknown (`README_isa500.md:189-191`). README "to verify on the bench" items
   (echogram scale, heading offset, IMU timing) don't touch the range path.

### Exists / Missing

**Exists:** the driver node with `altimeter/range` at a proven steady 5 Hz over
the vehicle transport; a no-return policy switch (`publish_inf_on_no_return`);
mavros 2.16.0 ships the `distance_sensor` plugin with subscriber mode, not
denylisted by stock `apm_pluginlists.yaml` (robostack's mavros is exactly 2.16.0
— same as the Pi's apt version); ArduSub side proven by SITL experiment 2;
bringup already launches the node.

**Missing (now built/documented):** only the mavros link and parameters —
**route 1 (configuration only) works; no relay node needed.** Delivered:
- `rotv-companion/src/remora_rotv_bringup/config/mavros_distance_sensor.yaml`:
  one subscriber entry keyed by the absolute topic name
  `/remora/rotv/altimeter/range` (id 1, PITCH_270, covariance 1 to skip the
  plugin's unit-broken variance estimator). No remap, no new node.
- `isa500.yaml`: `publish_inf_on_no_return` → **false**. Justification: mavros's
  `range_cb` (`distance_sensor.cpp:463-499`, tag 2.16.0) has no finite-value
  guard; +inf goes through an undefined float→int cast. Observed on the bench
  (x86-64): +inf → `current_distance = 0` cm at the FCU — a hard zero that only
  `RNGFND1_MIN_CM` stops from reading as a 0 m bottom. Suppressing the message
  is the honest alternative: no return → nothing sent → ArduSub's 500 ms
  timeout → unhealthy.
- `docs/ardusub_rangefinder.md`: chain, deployment steps for the rotv-mavros
  service, vehicle parameters, T2 procedure.
- `docs/connections.md` IP typo fixed; `README_isa500.md` cross-reference added.

### T1 bench results (2026-12-21, build machine; SITL stands in for the FCU)

Chain under test: synthetic `sensor_msgs/Range` (reliable QoS, 5 Hz, 8.0 ± 0.5 m
sine) → real mavros 2.16.0 `distance_sensor` plugin (config above, loaded via
`node.launch` + stock apm pluginlists) → ArduSub SITL (`--model remora`,
sub-remora.parm + RNGFND1_TYPE 10 / ORIENT 25 / MIN_CM 10 / MAX_CM 12000);
observer on SITL's second MAVLink port.

- Node against nothing (TCP to a dead port): discovery retries every 2 s, clear
  error after `discovery_timeout_s`, configure fails, process stays alive in
  `unconfigured` for the launch file to retry — no crash loop. PASS.
- Plugin subscribed as `/mavros/distance_sensor` (BEST_EFFORT) to the absolute
  topic — the absolute-key trick works. `DISTANCE_SENSOR` at the FCU carried
  min 10 / max 12000 cm, orientation 25, signal_quality 0. PASS.
- ArduSub `RANGEFINDER` tracked 7.50-8.49 m against the 8.0 ± 0.5 m input for
  the whole 25 s window; params confirmed live (RNGFND1_* as above). PASS.
- Dropout: killed the publisher; FCU rangefinder read 0 (NoData) within ≤ 0.5 s
  (driver timeout), first zero observed 0.10 s after the last tracked report.
  Recovery after restart ≈ 0.5-0.6 s ≈ 3 readings at 5 Hz, as predicted. PASS.
- Abuse test: published +inf → FCU saw `current_distance = 0` cm (the UB cast),
  confirming the publish_inf_on_no_return decision. (On the Pi's aarch64 the
  cast saturates differently — either way it must never be sent.)

No duplicated samples by construction: the plugin emits exactly one
DISTANCE_SENSOR per Range message, and the driver publishes one Range per ping.

### Parameters for the human to set on the vehicle (document only)

RNGFND1_TYPE 10 (reboot required) · RNGFND1_ORIENT 25 · RNGFND1_MIN_CM 10 ·
RNGFND1_MAX_CM 12000 · RNGFND_SQ_MIN leave at default. Differences from
sub-remora.parm are deliberate (that block is the SITL analog draft: TYPE 1,
PIN 0, SCALING 12.12, MAX_CM 3000; the SITL SURFTRAK run already overrides it
to TYPE 10 via `sitl_runner.py:40-43`). Full table with reasons:
`remora-v1-firmware/docs/ardusub_rangefinder.md`.

### T2 (bench, real sensor) — pending hardware access

The FCU (10.0.5.52) and companion (10.0.5.51) answer ping from the build
machine, but SSH to the companion is refused for this machine's key, so the
deployed rotv-mavros service could not be inspected or restarted from here.
T2 steps are written out in docs/ardusub_rangefinder.md.

### Blocked on

- SSH access to the companion Pi for this machine (or the human runs the
  deployment steps): attach `mavros_distance_sensor.yaml` to the rotv-mavros
  service (`systemctl cat rotv-mavros` decides how — see the doc), rebuild the
  package on the Pi (first aarch64 build), run T2.
- Physical confirmation the ISA500 is mounted looking straight down.
- The Pi's old MQTT app's systemd unit name (must stay disabled; it holds the
  sensor's serial port).
- Optional sensor-settings decision: raise ping rate to 10 Hz
  (`rates_ms.ping: 100`) — halves dropout/reacquisition lag but needs
  `settings.max_range_m` cut (120 m needs ~160 ms two-way at 1500 m/s, which
  does not fit a 100 ms ping). 5 Hz is proven and meets the ≥ 5 Hz requirement.

## 2026-12-21 — Task 4 T2 complete: ISA500 → ArduSub live on hardware

Chain proven end-to-end on the bench: ISA500 (FTDI serial /dev/ttyUSB0, 115200) →
isa500_altimeter_node (pixi env) → /remora/rotv/altimeter/range 5.0 Hz →
mavros distance_sensor plugin (system ROS; discovery between the two ROS worlds
works — an early "publisher count 0" was only the stale ros2 CLI daemon) →
DISTANCE_SENSOR → ArduSub RNGFND1. FCU RANGEFINDER tracked 1.24-1.25 m (bench echo).

Facts and measurements:
- Params verified via mavlink2rest PARAM_REQUEST_READ: RNGFND1_TYPE 10,
  ORIENT 25, MIN_CM 10, MAX_CM 12000. (RNGFND1_* subparams only exist after
  TYPE is set + reboot.)
- Transport reality: the ZLAN/TCP path (192.168.1.204) is NOT wired; the sensor
  is on the FTDI USB adapter (BG03R6J6). rotv_sensor_config.yaml isa500 transport
  switched tcp→serial (RBR section untouched). remora needed dialout group.
- DISTANCE_SENSOR min_distance arrives as 69 cm (device EEPROM min range 0.69 m,
  apply_settings_on_start false) — stricter bound wins over RNGFND1_MIN_CM 10;
  fine for bottom tracking, recorded.
- True-outage dropout (whole chain killed, parents first): FCU rangefinder zeroed
  2.05 s after kill issued (ArduSub driver timeout 500 ms + transport/stream lag).
- Reacquisition: 10.0 s from launch command to valid range at FCU (pixi/launch
  startup dominates; sensor discovery+connect is ~0.2 s).
- Node self-heals via launch-file respawn in ~1 s if only the binary dies.
- Open: ISA500 reports "hardware faults: cpu load" at every connect (ranging
  unaffected); suspect requested output load. See
  remora-v1-firmware/observations/2026-12-21_duplicate-isa500-nodes.md — that file
  also records the duplicate-node incident (respawn + self-matching pkill + hung
  ssh) and the prevention rules. Recommend: run the node as a systemd service.

## 2026-12-22 — ISA500 hardened: rotv-isa500.service accepted (3 of 4 tests)

Unit: rotv-companion/systemd/rotv-isa500.service (commit b646b45 in
remora-v1-firmware). SIGINT stop, infinite retry @15 s (deliberate — no GCS
remote-restart path yet), launch-respawn kept as the fast node-level healer.
Acceptance on hardware:
- Lifecycle: active, 1 node, NRestarts 0, FCU tracking.
- Kill-under-service: FCU zeroed 1.05 s; recovered 9.0 s via launch respawn;
  systemd untouched (correct layer); no duplicates.
- Tidy stop: SIGINT → node released the sensor cleanly → Stopped in 1 s, zero
  orphans (the 12-21 orphan failure is structurally closed). Warm restart
  reconnected in ~1 s.
- Deferred: sensor-unplug test (deferred_work.md item 9) + eight GCS-facing
  items with triggers (docs/deferred_work.md, commit 7f8210f).
Task 4 fully closed including hardening. Next: Task 5.

## 2026-12-22 — Task 5: comparison node live, plumbing pass, misalignment measured

- Built the attitude gate as a topic (user request: GCS logs it for free via the
  generic flattener): remora_msgs/AttitudeCompare + attitude_compare_node in
  remora_rotv_bringup, /remora/rotv/attitude_compare at 5 Hz, raw + startup-
  zeroed deltas, per-source age fields (remora-v1-firmware 5b902b1).
- Accel + compass calibration done by the human. Plumbing check on the Pi PASSED
  (echo must run inside the pixi env — custom msg type invisible to apt ROS):
  nav_age 0.049 s / isa_age 0.053 s, offset locked, zeroed deltas at rest
  0.03/0.20/0.46 deg = comparison noise floor.
- Mounting misalignment quantified from the raw deltas: ~53 deg pure yaw
  (roll/pitch deltas ~1 deg, heading delta 53.1 deg; ISA pitch -1.4 deg so no
  gimbal-lock concern). Roll/pitch legs of the gate need alignment first
  (deferred_work.md item 10) — at 53 deg a pure pitch would alias ~0.8x into
  roll. Heading leg is scoreable before alignment: yaw offset is constant and
  already zeroed, so a slow level 360-deg turn is valid now.

## 2026-12-22 — Task 6 route evaluated: new AP_Baro backend (option 2) confirmed

- Verified on remora-4.5.7: no AP_Baro_MAVLink.cpp exists; HIL_SENSOR unhandled
  (AP_Baro_HIL.cpp is atmosphere maths only); SCALED_PRESSURE appears outbound
  only (GCS_Common.cpp:984). A new backend is the route.
- Mechanism proven in-tree: system.cpp:127-135 scans for BARO_TYPE_WATER at
  boot; KellerLD/MS5611-Bar30/SITL already set it. Best templates:
  AP_Baro_ExternalAHRS (push shape, 35 lines) + AP_Baro_MSP's frontend fan-out
  (AP_Baro.cpp:1094) for a new handle_scaled_pressure().
- Touch points = 3 commits as the brief's scope warning predicted: backend +
  inbound handler case in GCS_MAVLINK_Sub::handle_message (none exists for
  SCALED_PRESSURE), surface-pressure guards (AP_Baro.cpp:923-926 silent reset,
  sensors.cpp:8-11 recalibrate-on-positive-alt), registration/enable.
- FINDING: BARO_TIMEOUT_MS = 500 ms (AP_Baro_Backend.cpp:24) equals the RBR's
  2 Hz period — with one-push-per-sample (design rule 7) health will flap on
  any jitter. Open question 8 (RBR at 4-8 Hz) is now near-prerequisite for
  Task 6; alternative is a small timeout patch for the water instance.
- Float check (req 6): SCALED_PRESSURE press_abs float32 hPa resolves ~6 Pa at
  600 bar (~0.6 mm water) — adequate. Companion side: mavros cannot send
  SCALED_PRESSURE; forwarder speaks MAVLink directly (pymavlink or mavlink2rest).
