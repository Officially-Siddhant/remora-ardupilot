# Task 4: ISA500 rangefinder → ArduSub (DISTANCE_SENSOR feed)

Handover brief for a Claude agent. Written 2026-12-21. Parent document:
`REMORA_ARDUSUB.md` in this directory (read its sections 1–3 for the vehicle, and its
Task 4 entry for how this task fits the plan). Work log: `NOTES.md` — append your
findings and results there as you go, dated.

## Objective

ArduSub on the REMORA ROTV must receive bottom range from the Impact Subsea ISA500
altimeter as MAVLink `DISTANCE_SENSOR` messages, show a healthy rangefinder, and be
ready for SURFTRAK. **No ArduPilot firmware changes are in scope** — ArduSub 4.5.7's
MAVLink rangefinder backend (`RNGFND1_TYPE = 10`) is stock and already proven: the
SITL SURFTRAK test injects `DISTANCE_SENSOR` through exactly this path and passes
(see `remora-v1-firmware/test/sitl/REPORT.md`, experiment 2). This task is
companion-side plumbing plus parameters plus verification.

## System facts (verified, do not re-derive)

- Vehicle: 3-thruster towed vehicle; BlueRobotics Navigator on a Pi 4 running BlueOS +
  ArduSub 4.5.7 custom frame, at `10.0.5.52`. mavlink2rest for poking the FCU:
  `http://10.0.5.52/mavlink2rest/v1/mavlink/vehicles/1/components/1/messages/<MSG>`.
- Companion: Pi 5 running ROS 2 Jazzy and **mavros 2.16.0** (service `rotv-mavros`).
  Repo: `~/remora-v1-firmware`, branch `feature/rotv-ros2-bringup`. The human pushes
  this repo; you edit, they commit unless they say otherwise.
- mavros 2.16.0 sets `msg.target` from the FCU tgt_system and passes values raw
  (verified from source for MANUAL_CONTROL during Task 2; re-verify the equivalent
  for the distance_sensor plugin rather than assuming).
- ArduSub judges rangefinder staleness itself; data must arrive at the sensor's **true
  native rate** — never upsample or republish stale readings (project rule, same
  reasoning as Task 6 design rule 7 in the parent brief).
- SITL already has REMORA rangefinder parameters drafted:
  `ardupilot/Tools/autotest/default_params/sub-remora.parm` (RNGFND1_* block). Use it
  as the starting point for the vehicle values, but sanity-check MIN/MAX against the
  real ISA500 spec (it is a 500 m-class altimeter; the parm file was written for SITL).
- Commit rule: **no Co-Authored-By or any attribution trailers, ever.**

## Step 1 — Read the existing ISA500 code (do this before writing anything)

All paths relative to `~/remora-v1-firmware`:

| File | What it is |
|---|---|
| `rotv-companion/src/remora_rotv_bringup/src/isa500_altimeter_node.cpp` | The existing C++ driver node (~1100 lines, ISLSDK-based) |
| `rotv-companion/src/remora_rotv_bringup/launch/isa500.launch.py` | Its launch file |
| `rotv-companion/src/remora_rotv_bringup/config/isa500.yaml` | Its parameters |
| `rotv-companion/src/remora_rotv_bringup/config/rotv_sensor_config.yaml` | Broader sensor config |
| `rotv-companion/src/remora_rotv_bringup/README_isa500.md` | The node's own documentation |
| `rotv-companion/src/remora_msgs/msg/Isa500*.msg` | Custom messages (Attitude, Echo, Echoes, Info) |
| `rotv-companion/isa500_node_todo.md` | Author's own TODO list — read for known unfinished work |
| `rotv-companion/islsdk_tcp_client_bug.md` | Known SDK bug write-up (TCP client mode) |
| `rotv-companion/serial_server_troubleshooting.md` | Known transport issues |
| `rotv-companion/src/remora_rotv_bringup/launch/remora_rotv_bringup.launch.py` | How nodes are composed at bringup |

Known already (confirmed 2026-12-21 by grep, so you can anchor on it): the node
publishes `altimeter/range` (`sensor_msgs/Range`) plus echoes, echogram, IMU, mag,
attitude, temperature, voltage and info topics. **Nothing in the repo references
mavros or `DISTANCE_SENSOR`** — the sensor-to-autopilot link does not exist yet.
That link is the deliverable.

## Step 2 — Determine what is already written

Answer each of these from the code, with file:line citations in your write-up:

1. Transport: how does the node reach the sensor — direct serial on the Pi 5, or
   serial-over-TCP (the two troubleshooting docs suggest TCP has history)? What
   device/host/port does the config name, and does it match `docs/connections.md`?
2. Rate: what ping/update rate is configured, and what rate does `altimeter/range`
   actually publish at? Is it configurable?
3. The `Range` message: units, frame_id, min/max range fields, and what the node
   publishes when the sensor has no valid return (NaN? 0? max?). This matters —
   ArduSub must see out-of-range as out-of-range, not as a hard 0 m reading.
4. QoS on `altimeter/range` (the code calls it `data_qos`) — best-effort or reliable,
   depth. mavros subscribers must be QoS-compatible or the bridge silently drops.
5. Health/validity: does the node expose signal quality or a validity flag (the
   Isa500Echoes message likely carries echo confidence)? Can it gate publishing?
6. Build/run status: does the package currently build on the Pi 5 (it was developed
   on a macBook with pixi — check for mac-specific code like
   `islsdk_macos_serial_port.cpp` in the build) and is it part of the bringup launch?
7. The author's TODO files: list what they consider unfinished, and whether any of it
   blocks this task.

## Step 3 — Produce the gap list

Write a section in your report with exactly two lists:

**Exists:** everything from step 2 that works for this task as-is.

**Missing:** what must be built. Expected shape (verify, don't assume):

- The mavros link. Preferred design, in order:
  1. **Configuration only:** mavros's `distance_sensor` plugin in subscriber mode —
     it subscribes to a `sensor_msgs/Range` topic and emits `DISTANCE_SENSOR` to the
     FCU. Check mavros 2.16.0 source for: plugin present and not denylisted in the
     rotv mavros launch; subscriber-mode config keys (`id`, `orientation`,
     `subscriber`, topic name); what it does with Range.min_range/max_range and NaN;
     whether it fills `signal_quality`. If this works, the whole task is a config
     change plus a topic remap.
  2. **Thin relay node only if (1) is impossible** (QoS mismatch that config can't
     fix, NaN handling wrong, rate wrong): a ~50-line Python node
     `altimeter/range` → whatever the plugin needs. No logic beyond unit/validity
     mapping. Justify in the report why (1) failed before writing it.
- ArduSub parameters on the vehicle (document, don't set — the human sets them):
  `RNGFND1_TYPE 10`, `RNGFND1_ORIENT 25` (downward), `RNGFND1_MIN_CM` / `MAX_CM` /
  scaling from the ISA500 datasheet and the existing node config. Cross-check each
  against `sub-remora.parm` and flag any difference.
- Orientation sanity: confirm the ISA500 is mounted looking down in the vehicle and
  that `DISTANCE_SENSOR.orientation` says `MAV_SENSOR_ROTATION_PITCH_270`.

## Testing procedure

Stage T1 — bench, no sensor (any machine):
1. Build the package; run the node against nothing; confirm clean startup failure
   modes (no crash loops).
2. Publish synthetic `sensor_msgs/Range` on `altimeter/range` at the native rate
   (e.g. `ros2 topic pub` or a 10-line script) and confirm the mavros plugin (or
   relay) emits `DISTANCE_SENSOR` — watch with
   `ros2 topic echo /mavros/...` where applicable, and on the FCU side via
   mavlink2rest `.../messages/DISTANCE_SENSOR`.

Stage T2 — bench, real sensor in air:
1. ISA500 in air gives garbage or no-return ranges — the point is transport, rate
   and health, not values. Confirm `ros2 topic hz /altimeter/range` matches the
   configured ping rate.
2. Confirm ArduSub sees the feed: mavlink2rest `RANGEFINDER` and `DISTANCE_SENSOR`
   messages updating; `RNGFND1` health in QGC (no "Bad Rangefinder" prearm, or an
   explainable one given in-air garbage).
3. Kill the node mid-stream: confirm ArduSub marks the rangefinder unhealthy within
   its timeout rather than holding the last value. Record how long it takes.

Stage T3 — SITL cross-check (optional, only if plugin behaviour is in doubt):
`remora-v1-firmware/test/sitl/sitl_runner.py --test surftrak` already exercises the
ArduSub side; you can also point mavros at the SITL TCP port and run the real plugin
chain against it. Document the command if you do this.

## Verification (did we build it right)

- [ ] `ros2 topic hz /altimeter/range` ≈ configured sensor rate, steady.
- [ ] `DISTANCE_SENSOR` arrives at the FCU at the same rate (mavlink2rest), with
      correct `orientation` (25), `min/max_distance` (cm), and plausible
      `current_distance`.
- [ ] No-return / out-of-range readings do NOT appear as valid short ranges.
- [ ] Feed dropout → rangefinder unhealthy on the FCU within the ArduSub timeout.
- [ ] No duplicated/republished samples (compare sequence of values at source and
      FCU over ~60 s).
- [ ] Package builds clean on the Pi 5 (not just macOS); node in bringup launch.

## Validation (did we build the right thing) — human-led, document only

- In water, over a known flat bottom: reported range agrees with tape/known depth
  within the ISA500 spec.
- SURFTRAK engage test is **Task 12** (pool card); this task only has to leave the
  rangefinder healthy and the parameters documented. Do not attempt SURFTRAK on the
  bench.

## Report back

Append to `NOTES.md` (this directory, dated section): the step-2 answers with
citations, the exists/missing lists, what you changed, T1/T2 results, and the exact
parameter values the human must set on the vehicle. Update the parent brief's Task 4
entry status. If you hit an open question only the human can answer (physical
mounting, serial wiring, datasheet values), list it under a "Blocked on" heading
rather than guessing.

## Out of scope

- Any ArduPilot firmware change (that is Task 6's territory, and even there it is a
  separate brief).
- The RBR depth sensor entirely.
- Touching `w100_thruster_node.py`, teleop, or failsafe settings.
- SURFTRAK tuning (Task 12).
