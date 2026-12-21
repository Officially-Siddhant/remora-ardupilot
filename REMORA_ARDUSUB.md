# REMORA: ArduSub custom frame, altitude hold and teleop

Handover brief for Claude Code. Written 2026-12-18. Amended 2026-12-18 after re-verifying every section 6 claim against the tree at tag `ArduSub-4.5.7` (all held up; new facts and task amendments are integrated in place, with file and line references).

Read this whole file before changing anything. Then do Task 0.

---

## 1. Objective

**The primary objective is that ArduSub understands the REMORA vehicle configuration.**

ArduSub ships with frames for vehicles like the BlueROV2. REMORA is not one of them. Until ArduSub is told which thrusters exist, where they sit and which way they push, it cannot turn "go up", "level the nose" or "turn right" into the right thruster commands. Everything else depends on this.

In order of dependency:

1. **Configuration (the bare necessity).** ArduSub knows the three thrusters and what each one does to the vehicle. Section 4A explains the configuration in full.
2. **Teleoperation.** A pilot commands heave and yaw by gamepad or keyboard, and the configuration turns that into thruster commands.
3. **Hold modes.** `ALT_HOLD` and `SURFTRAK` are built on the same configuration. They are a later result, not the starting goal.

If a task below seems to conflict with item 1, item 1 wins. Do not move on to sensors or hold modes until the configuration is proven in Task 2.

## 2. Goal (what "finished" means)

- **First and most important:** ArduSub on the Navigator has the REMORA configuration, and each pilot axis has been shown to drive the right thrusters in the right direction (Tasks 1 and 2).
- ArduSub 4.5.7 with a REMORA frame and a REMORA depth driver runs on the Navigator.
- A pilot moves heave and yaw from a gamepad through the GCS, and the three thrusters respond with the right sign and scale.
- `ALT_HOLD` and `SURFTRAK` can be entered and hold in a pool test, with pitch held level.
- Every loss of link in the chain ends with the thrusters stopped or the vehicle holding, as chosen in Task 10.
- The firmware patch, the parameter file and the ROS 2 nodes are in version control, with tests.

## 3. Rules for Claude Code

- **You cannot touch hardware.** Uploading firmware, arming, powering thrusters and pool tests are done by the human. For those steps, write the exact commands and the expected result, then stop and wait for the human to paste the output.
- **One task at a time.** Do not start a task until the one before it has its verification ticked, unless this file marks it as parallel.
- **Inspect before you write.** Repository layout, package names and existing nodes are not fully known to the author of this file. Task 0 exists to find out. Do not invent package names; use what is there.
- **Do not guess facts about ArduSub.** Section 6 lists what was checked in the source. Anything else, read in `~/ardupilot` first.
- **Say what you did not verify.** Mark assumptions clearly in commit messages and notes.
- **Never weaken a safety behaviour to make a test pass.**
- **Keep `NOTES.md` updated** in the repo you are working in: what was done, what was measured, what is still open.
- The human prefers short, plain-English answers, one step at a time, with outputs checked before moving on.

## 4. The vehicle

REMORA is a two-body deep-sea towed system rated to 6000 m. A clump weight tows the ROTV a few metres behind it. This brief covers the ROTV only.

**Thrusters (Haoye W100, commanded by RPM over CAN, both directions confirmed on the bench):**

| Name | Position | Thrust direction | Use |
|---|---|---|---|
| T1 | Fore | Vertical | Heave, and pitch together with T2 |
| T2 | Rear | Vertical | Heave, and pitch together with T1 |
| T3 | Rear | Sideways | Yaw |

There is no forward or lateral thruster. Roll is not controlled.

**Decisions already made by the human:**

- ArduSub does heave plus automatic pitch levelling using T1 and T2. The pilot does not command pitch.
- ArduSub stays in the thrust path. Chain: GCS → ROS 2 teleop node → mavros → ArduSub → motor outputs → bridge node → CAN-to-Ethernet → thrusters.
- The GCS UI never speaks MAVLink itself. It drives a ROS 2 node that publishes to mavros.
- Range to seabed goes to ArduSub as MAVLink `DISTANCE_SENSOR`.

## 4A. The vehicle configuration, explained

This section is the core of the brief. "Configuration" here means everything ArduSub needs in order to understand the REMORA ROTV as a vehicle.

### What a configuration is in ArduSub

ArduSub thinks in six motions: roll, pitch, yaw, throttle (heave), forward and lateral. A pilot or a hold mode asks for an amount of each, between −1 and 1. A **frame** is a table that says how much each thruster contributes to each motion. ArduSub multiplies the demands by the table to get one number per thruster. That table is the heart of the configuration.

The full configuration has five parts:

| Part | What it says | Where it lives |
|---|---|---|
| 1. Frame table (motor matrix) | Which thruster contributes to which motion, and with what sign | Firmware: `AP_Motors6DOF.cpp`, case `SUB_FRAME_CUSTOM` |
| 2. Frame selection | "Use the custom table" | Parameter `FRAME_CONFIG = 7` |
| 3. Output mapping | Which output channel is which thruster | Parameters `SERVO1_FUNCTION` to `SERVO3_FUNCTION` (motor 1 to 3) |
| 4. Direction convention | What a positive output physically does | Parameters `MOT_1_DIRECTION` to `MOT_3_DIRECTION`, plus the bridge node |
| 5. Output scaling | How an output number becomes an RPM on the CAN bus | The bridge node (Task 8) |

Parts 1 and 2 need the custom firmware. Parts 3 and 4 are parameters. Part 5 is our own code, because ArduSub only produces PWM-style numbers and the W100 thrusters want RPM over CAN.

### Axes and signs

ArduSub uses the standard body axes: x forward, y to starboard, z down.

| Motion | Positive means |
|---|---|
| Pitch | Nose up |
| Yaw | Nose turns to starboard (clockwise seen from above) |
| Throttle | Vehicle moves up |
| Roll | Starboard side down |

### What each REMORA thruster physically does

| Thruster | Where | Pushes | Effect on the vehicle |
|---|---|---|---|
| T1 | Fore, on or near the centreline | Vertically | Lifts or sinks the bow. Alone, it heaves **and** pitches. |
| T2 | Rear, on or near the centreline | Vertically | Lifts or sinks the stern. Alone, it heaves **and** pitches the other way. |
| T3 | Rear | Sideways | Swings the stern to port or starboard. This yaws the vehicle, and also pushes it slightly sideways. |

Combining them:

- **T1 and T2 the same way** → heave (pure heave only if their moments about the centre of gravity cancel).
- **T1 and T2 opposite ways** → pitch, with little net heave.
- **T3** → yaw, with some sideways drift that nothing on the vehicle can cancel.

### What the vehicle can and cannot control

| Motion | Controlled? | By |
|---|---|---|
| Heave (up/down) | Yes | T1 + T2 together |
| Pitch | Yes | T1 − T2 (difference) |
| Yaw | Yes | T3 |
| Roll | **No** | Nothing. Left to the vehicle's own stability. |
| Forward | **No** | The tow from the clump provides it. |
| Lateral | **No** | Nothing. T3 causes a little as a side effect. |

So REMORA is a 3-degree-of-freedom vehicle as far as ArduSub is concerned. ArduSub will still compute roll, forward and lateral demands. They must have nowhere to go, which is why those columns are all zero in the table.

### The frame table

```cpp
//                 Motor            Roll  Pitch   Yaw    Throttle  Forward  Lateral  Order
add_motor_raw_6dof(AP_MOTORS_MOT_1, 0,    -1.0f,  0,     -1.0f,    0,       0,       1); // T1
add_motor_raw_6dof(AP_MOTORS_MOT_2, 0,     1.0f,  0,     -1.0f,    0,       0,       2); // T2
add_motor_raw_6dof(AP_MOTORS_MOT_3, 0,     0,     1.0f,   0,       0,       0,       3); // T3
```

Reading it by column:

- **Roll, Forward, Lateral:** all zero. No thruster can do these.
- **Throttle:** T1 and T2 both −1. They act together for heave. T3 is 0.
- **Pitch:** T1 is −1, T2 is +1. Opposite signs, because they sit at opposite ends.
- **Yaw:** only T3.
- **Order:** only the sequence used by ArduSub's motor test.

Reading it by row, the output ArduSub computes for each thruster is:

```
T1 output = MOT_1_DIRECTION × ( −pitch − throttle )
T2 output = MOT_2_DIRECTION × ( +pitch − throttle )
T3 output = MOT_3_DIRECTION × ( +yaw )
```

Each result is clipped to −1..1 and sent out as PWM between `MOT_PWM_MIN` and `MOT_PWM_MAX` (defaults 1100..1900), with 1500 meaning stop. Note that pilot gain scaling sits upstream of these formulas: at the default gain of 0.5 a full heave stick produces roughly 1700, not 1900. Do not read "only reaches 1700" as a fault.

### What a positive output means (the convention)

The signs above are copied from the vertical thrusters of ArduSub's stock `VECTORED_6DOF` frame. Working through that stock frame gives this meaning:

- **T1 or T2 output above 1500 = that end of the vehicle is pushed DOWN.** Check: "go up" is throttle +1, which gives −1 on both, which is below 1500, which must therefore push up.
- **T3 output above 1500 = the stern is pushed to PORT**, which turns the nose to starboard (positive yaw).

This convention was derived by reading the stock frame, not measured on REMORA. Task 2 confirms it.

The bridge node (Task 8) must implement this convention: for each thruster, it decides which RPM sign corresponds to "above 1500". If a thruster turns out reversed, fix it in one place only: either `MOT_n_DIRECTION = −1` or the bridge's sign for that thruster. Record which.

**Warning about the motor test:** the QGC/Cockpit motor test writes raw PWM through `output_test_num` (`ArduSub/motors.cpp:123-131`) and **does not apply `MOT_n_DIRECTION`**, which is only applied in the armed mixer path (`AP_Motors6DOF.cpp:357`). Never use the motor-test UI to establish or confirm thruster directions; its result will contradict the Task 2 record whenever a direction parameter is −1. Task 2 uses stick input through the mixer, which is the path that counts.

### Known weak points of this configuration

1. **Unequal lever arms.** If T1 and T2 are at different distances from the centre of gravity, equal heave commands also pitch the vehicle. The fix is to scale the two throttle factors so that `factor_T1 × distance_T1 = factor_T2 × distance_T2`. The distances are not yet known (section 10). This formula assumes T1 and T2 produce **identical thrust per unit of mixer output** — same max RPM in the bridge, same square-root curve, same propeller thrust curve. Thrust asymmetry must be corrected in exactly one place: the firmware factors (preferred, because the pitch integrator mops up residual error in `STABILIZE` and the hold modes, but nothing corrects it in `MANUAL`), never also in per-thruster bridge scaling, or the two corrections will silently double- or counter-compensate.
2. **Heave and pitch share the same two thrusters.** The outputs are simply added and clipped. A large heave demand leaves no room for pitch correction, and the reverse. Limit pitch authority if this shows up in testing.
3. **Yaw causes sideways drift.** A single lateral thruster at the stern cannot produce pure yaw. The table cannot fix this.
4. **Roll is open.** ArduSub's attitude controller will see roll error and can do nothing about it. This is expected and harmless, as long as the roll column stays zero. Expect the roll rate integrator (`ATC_RAT_RLL_I`) to sit saturated in the logs with nowhere to go; do not chase it. Consider zeroing the `ATC_RAT_RLL_*` gains in Task 11 to keep logs clean.
5. **Thrust is not linear in RPM.** ArduSub assumes its output is proportional to thrust. The bridge compensates with a square-root curve.

### How the pilot's sticks reach the table

| Pilot input | `MANUAL_CONTROL` field | ArduSub demand | Thrusters |
|---|---|---|---|
| Heave stick | `z` (0..1000, 500 neutral) | Throttle | T1 and T2 together |
| Yaw stick | `r` (−1000..1000) | Yaw | T3 |
| (none) | `x`, `y` held at 0 | Forward, lateral | Nothing |
| (none, automatic) | — | Pitch, from the attitude controller | T1 and T2 opposite |

In `MANUAL` mode there is no automatic pitch: only the sticks drive the table. In `STABILIZE`, `ALT_HOLD` and `SURFTRAK`, ArduSub adds its own pitch demand to keep the nose level, and in the hold modes it also generates the throttle demand itself. All of them use the same table. That is why the configuration comes first.

### What "ArduSub understands the configuration" means in practice

It is proven when all of these are true (Tasks 1 and 2):

- With `FRAME_CONFIG = 7`, exactly three motor outputs are active. "Active" means channels 1 to 3 respond to input while every other channel stays fixed; `SERVO_OUTPUT_RAW` may still show values on channels 4+ if old servo functions are saved (see Task 1).
- Heave input moves outputs 1 and 2 together and leaves 3 alone.
- Yaw input moves output 3 and leaves 1 and 2 alone.
- In `STABILIZE`, tilting the nose up makes outputs 1 and 2 move in opposite directions, in the sense that pushes the nose back down.
- Each thruster's physical direction matches the convention above.

## 5. Machines, addresses, repos

| Thing | Detail |
|---|---|
| Flight controller | Blue Robotics Navigator on a Raspberry Pi 4 (2 GB), BlueOS. 32-bit `armhf`. Addresses `10.0.5.52`, also `192.168.2.2`. BlueOS page at `http://10.0.5.52`. |
| Companion | Raspberry Pi 5, host `rotv-companion`, user `remora`, Ubuntu 24.04 Server, `10.0.5.51`. ROS 2 Jazzy from apt in `/opt/ros/jazzy` (pixi also present). mavros and mavros-extras from apt. |
| mavros | systemd unit `rotv-mavros.service`, system ID 255, `fcu_url:=udp://:14600@`. BlueOS has a UDP Client endpoint to `10.0.5.51:14600`. ArduSub `SYSID_MYGCS` is 255. |
| Build machine | `Nemo-base`, user `baroth-siddhant` (uid 1002), x86_64 Ubuntu 26.04, `10.0.5.50` via USB Ethernet. Source in `~/ardupilot`. Docker image `ardupilot:latest` (Ubuntu 22.04, GCC 11.4). |
| GCS dev machine | MacBook Pro (M3 Pro). Cannot build the Navigator binary natively. Can build SITL. |
| GCS repo | `remora-v1-gcs` (PyQt6). Talks to `remora_gcs_bridge`, an rclpy node on the companion, over a WebSocket. |
| Vehicle-side repo | `rotv-companion`. Bringup launch is `remora_rotv_bringup`. |

**Sensors:**

| Sensor | Interface | State |
|---|---|---|
| RBRcoda³ D pressure (depth) | RS-232 via ZLAN serial-to-Ethernet, TCP. **2 Hz.** | ROS 2 node being written. Topic `remora/rotv/pressure_rbr`. Depth by TEOS-10. |
| Impact Subsea ISA500 (altimeter + AHRS), facing down | RS-232, binary protocol through `islSdk` | rclcpp node planned or in progress. |
| Navigator onboard IMU and compass | Onboard | Calibration status unknown. The team does not fully trust it. See Task 5. |

**Thruster link:**

- Waveshare CAN FD TO ETH transceivers, one per thruster, tagged T1 to T3 (T4 is a spare). Classic CAN, 500 kbps, 11-bit IDs.
- W100 protocol: send on `0x300 + node`, reply on `0x280 + node`, ASCII command words. Frames are wrapped in 13 bytes over TCP.
- Protocol notes exist as `w100_can_protocol.md` and Python scripts (`can_cmd.py`, `can_spin.py`, and others). Find them in Task 0.
- **Unknown:** whether the W100 driver stops by itself when CAN frames stop.

## 6. Facts checked in the ArduSub source (`Sub-4.5` branch)

Treat these as true for 4.5.x. Re-check if the version changes.

**Frame and mixer** (`libraries/AP_Motors/AP_Motors6DOF.cpp`)

- `FRAME_CONFIG = 7` selects `SUB_FRAME_CUSTOM`.
- Stock code has `//break;` commented out under `SUB_FRAME_CUSTOM`, so it falls through into `SIMPLEROV_3`.
- There is no Lua or parameter way to define a Sub frame. A firmware build is required.
- For custom frames the mixer adds `roll*rf + pitch*pf + yaw*yf` to `throttle*tf + forward*ff + lateral*lf`, multiplies by `MOT_n_DIRECTION`, and clips to ±1 (`output_armed_stabilizing`, lines 294-359). Pitch and heave share T1 and T2, so they compete when saturated. There is no saturation management in this path.
- Output is PWM, linear in thrust demand: −1..1 maps to `MOT_PWM_MIN`..`MOT_PWM_MAX` (defaults 1100..1900), 1500 neutral (`calc_thrust_to_pwm`, lines 233-238). Pin `MOT_PWM_MIN/MAX` in Task 11; the bridge mapping hardcodes the endpoints.
- `FRAME_CONFIG` is read **once at boot** in `init_rc_out()` (`ArduSub/radio.cpp:43`). Changing it requires an autopilot restart.
- If `MOT_BAT_CURR_MAX` is nonzero, a battery current limiter silently scales all mixer outputs (lines 362-394). Pin it to 0 in Task 11 so the bridge's thrust-curve assumptions hold.
- `MOT_n_DIRECTION` is **not** applied by the motor test: `handle_do_motor_test` writes raw PWM via `output_test_num` (`ArduSub/motors.cpp:123-131`). Only the armed mixer path applies it.
- The three motor channels also drive the Navigator's physical PWM pins while the bridge drives CAN. Harmless, but never wire an ESC or light into channels 1 to 3.

**Arming** (`ArduSub/AP_Arming_Sub.cpp`, `ArduSub/joystick.cpp`)

- Pre-arm **refuses to arm unless some `BTNn_FUNCTION` is set to `disarm` (4) or `arm_toggle` (2)** — "Must assign a disarm or arm_toggle button" (`AP_Arming_Sub.cpp:28-32`). The defaults satisfy it (BTN4 = disarm, BTN6 = arm, `joystick.cpp:788-815`), but a parameter wipe or an over-zealous Task 11 file that clears button functions will make arming fail. Pin at least one disarm button in the parameter file.

**Depth sensor** (`ArduSub/system.cpp`, `ArduSub/ArduSub.cpp`, `libraries/AP_Baro/`)

- A depth sensor is detected **once, at boot**, by looking for a baro with type `BARO_TYPE_WATER`.
- Only the MS5837 driver (in `AP_Baro_MS5611.cpp`), `AP_Baro_KellerLD.cpp` and the SITL baro set that type.
- `control_check_barometer()` blocks `ALT_HOLD` and `SURFTRAK` when no depth sensor is present.
- Sending `SCALED_PRESSURE` to ArduSub does not create a depth sensor.
- At boot ArduSub calls `barometer.calibrate()` and treats the current pressure as the surface (`system.cpp:124`). `read_barometer()` also recalibrates whenever the reading is above the surface (`sensors.cpp:9-11`).
- **The surface pressure (`ground_pressure`) is frontend state, not backend state.** It is set by `calibrate()` at boot, by `update_calibration()` on positive altitude, and silently reset to the current reading whenever it is invalid (`AP_Baro.cpp:923-926`). A backend only delivers pressure samples. See Task 6: the "fixed surface pressure" requirement cannot be met inside a backend alone.
- Depth-sensor detection runs during `init_ardupilot()`, **before mavros has connected**. A backend fed from the companion must register and claim `BARO_TYPE_WATER` with zero data ever received.
- `control_check_barometer()` checks `ap.depth_sensor_present` and `failsafe.sensor_health` (`ArduSub.cpp:334-345`), not the baro driver directly. `sensor_health.depth` is initialised from `healthy()` at boot (`system.cpp:132`) and refreshed in `read_barometer()`. The health plumbing needs its own test.
- Water depth is computed as `(ground_pressure − pressure) / 9800 / BARO_SPEC_GRAV` (`AP_Baro.cpp:938`). This is linear and differs from TEOS-10 by roughly 2% at 6000 m. Use the ROS node's depth for display.

**Rangefinder and SURFTRAK** (`ArduSub/sensors.cpp`, `mode_surftrak.cpp`, `AP_RangeFinder_MAVLink.cpp`)

- MAVLink rangefinder: `RNGFND1_TYPE = 10`. Only messages whose orientation matches are used; down is 25 (`ROTATION_PITCH_270`).
- A reading older than 500 ms is stale. Healthy needs 3 good readings in a row. These are **two stacked timeouts**: 500 ms in the driver (`AP_RangeFinder_MAVLink.h:11`) plus a 1000 ms window in `rangefinder_alt_ok()` (`sensors.cpp:90`, `config.h:57-58`). Recovery after a dropout needs 3 consecutive good readings, so at 10 Hz expect at least 0.3 s of reacquisition lag; dropout tests should expect it.
- If `signal_quality` is sent as 0 it means "unknown" and is accepted. If a real quality is sent, it must be at least `RNGFND_SQ_MIN` (default 90).
- Range is tilt-corrected using ArduSub's own attitude.
- `SURFTRAK` only starts tracking below `SURFTRAK_DEPTH` (default −50 cm). `SURFACE_DEPTH` default is −10 cm.
- `RNGFND1_MAX_CM` default is 700. Raise it to suit the ISA500.

**Pilot input** (`ArduSub/joystick.cpp`, `GCS_Mavlink.cpp`, `failsafe.cpp`)

- `MANUAL_CONTROL`: `x` forward, `y` lateral, `r` yaw, all −1000..1000. **`z` is heave, 0..1000, neutral 500.**
- **An all-zeros `MANUAL_CONTROL` message is not neutral: `z = 0` is full down.** A default-constructed `ManualControl` ROS message commands maximum descent. The modern MAVLink "`INT16_MAX` means ignore this axis" convention is **not** handled by Sub 4.5 (`joystick.cpp` uses the values raw); 32767 would clamp to full up. Never send either.
- ArduSub drops any `MANUAL_CONTROL` whose `target` field does not equal `SYSID_THISMAV` (default 1), in addition to requiring the source sysid to equal `SYSID_MYGCS` (`GCS_Mavlink.cpp:583-592`). If mavros fills `target` with 0, every message is silently discarded.
- Every accepted `MANUAL_CONTROL` also refreshes the GCS-heartbeat failsafe (`GCS_Mavlink.cpp:612-615`). A second GCS at sysid 255 masks both failsafes.
- Stick values are scaled by the pilot gain (`JS_GAIN_DEFAULT` 0.5, range `JS_GAIN_MIN` 0.25 to `JS_GAIN_MAX` 1.0).
- Buttons are mapped by `BTNn_FUNCTION` parameters. SURFTRAK mode is function 13.
- In `ALT_HOLD` and `SURFTRAK`: heave stick sets a climb rate, centred stick holds. Yaw stick sets a yaw rate, centred stick holds heading. In `SURFTRAK`, releasing the heave stick moves the range target to match.
- `FS_PILOT_INPUT`: 0 disabled, 1 warn only, 2 disarm (default). `FS_PILOT_TIMEOUT` default 3.0 s, range 0.1 to 3.0. On timeout the sticks are set to neutral first.
- `FS_GCS_ENABLE` default is disarm on lost GCS heartbeat.
- **The pilot-input failsafe is compiled out of SITL.** Test it on the real Navigator.

**mavros** (`ros2` branch, `mavros/src/plugins/manual_control.cpp`)

- Topic `/mavros/manual_control/send`, type `mavros_msgs/msg/ManualControl`.
- Values are passed through **unscaled**. Publish raw units: `r` −1000..1000, `z` 0..1000.
- Check that the apt Jazzy version on the Pi behaves the same (Task 0).

**External AHRS** (`libraries/AP_ExternalAHRS/`)

- 4.5 supports VectorNav, MicroStrain 5 and 7, and InertialLabs only. Not the ISA500.

**Simulator** (`libraries/SITL/SIM_Submarine.cpp`)

- Only the `vectored` and `vectored_6dof` thruster sets are modelled (lines 57-63, selected by `strstr` on the frame string).
- The SITL physics model (frame string, via `sim_vehicle.py -f`) and the mixer (`FRAME_CONFIG`) are **two independent selections**. Nothing cross-checks them; a mismatch runs silently and produces garbage. Task 3 must pin both.
- Adding a model also needs an entry in `Tools/autotest/pysim/vehicleinfo.py` for `sim_vehicle.py` to pass the string through.

**Parameters and servo functions** (new in 4.5.7)

- 4.5.7 added boot-time auto-fixers that rewrite `SERVOn_FUNCTION` for leak-detector and relay pins (`ArduSub/Parameters.cpp:990-1029`, commits `2adb370b90`, `48c76c2b92`). Harmless for motors 1 to 3, but `SERVOn_FUNCTION` values can change between boots; the Task 11 "diff shows no differences" check may trip on this.
- The vehicle has been running the stock `VECTORED` frame (6 motors), so `SERVO4..6_FUNCTION` may remain saved as Motor4..6 after switching to the 3-motor frame. Those motors are disabled and nothing drives them, but check and clear the leftovers in Task 1.

**Build**

- The 4.5 setup script does not support Ubuntu 26.04. Build in the repo's Docker image.
- The Navigator board uses the `arm-linux-gnueabihf` compiler. Official builds are not statically linked, and neither is ours.

## 7. Current state (2026-12-18, 12:45 local)

Done and verified by the human:

- [x] Docker image `ardupilot:latest` built on Nemo-base.
- [x] Stock `ArduSub-4.5.7` built for `navigator`. `'sub' finished successfully`.
- [x] Official 4.5.7 installed on the Navigator. Heartbeat, `SYSID_MYGCS` 255.
- [x] Self-built stock 4.5.7 installed. Heartbeat returns, version shows 4.5.7, `SYSID_MYGCS` 255. A BlueOS notification `AUTOPILOT_VEHICLE_TYPE_FETCH_FAIL` appeared once and cleared on reload.
- [x] Parameters saved: `Submarine-4.5.2-STABLE-20261218-121532.params`.
- [x] Official `navigator` binaries for 4.5.2 and 4.5.7 downloaded for recovery (confirm with the human where they are).

In progress:

- [ ] Task 1, custom frame. The edit was handed to the human. Not yet confirmed as made, built or uploaded.

Waiting on others:

- A question on the Blue Robotics forum about external depth and AHRS input (drafted; confirm with the human whether it was posted and whether there are replies). The answers may change Task 6.

## 8. Build and recovery recipe

**Build, on Nemo-base:**

```bash
cd ~/ardupilot
docker run --rm -it -v "$(pwd)":/ardupilot ardupilot:latest bash
# inside the container:
./waf configure --board navigator     # only needed once, or after a clean
./waf sub
exit
file build/navigator/bin/ardusub      # expect: ELF 32-bit LSB ... ARM
```

**Install (human):** BlueOS → Autopilot Firmware → upload firmware file → pick `build/navigator/bin/ardusub`.

**Recovery (human):** upload the saved official `navigator` binary for 4.5.7. BlueOS keeps running whatever ArduSub does, so a bad build cannot lock you out.

**Fallback if a build gives no heartbeat:** `./waf configure --board navigator --static`, then `./waf sub`.

**Source control:** work on branch `remora-4.5.7`, made from tag `ArduSub-4.5.7`. Keep changes small and separate (frame, depth driver, simulator). Copy each built binary out with a name that includes the git hash.

---

## 9. Tasks

Order: 0 → 1 → 2. After that, track A (4, 5, 6, 7) and track B (3, 8, 9) can run in parallel. Then 10, 11, 12.

### Task 0: Orientation (no changes)

**Objective:** know what already exists before writing anything.

**Do:**

Task 0 is split in two (amended 2026-12-18): a **code inventory** that can run anywhere the repos can be cloned, and **runtime checks** that must run on the machine that will run mavros in the deployed vehicle. The ROS 2 code is developed on the Mac with pixi; that is fine for the inventory, but the runtime checks are about the deployed environment, not the source.

Code inventory (from a clone of the GitHub repos):

1. In `~/ardupilot`: confirm branch, tag and a clean tree. Report `git status` and `git log -1`.
2. In `rotv-companion` and `remora-v1-gcs`: list packages, nodes, launch files, message types and tests. Find the RBR node, the ISA500 node, `remora_gcs_bridge`, the W100 protocol notes and scripts.
3. Find how the GCS sends commands today (the WebSocket contract, `contract/record_schema.md`).

Runtime checks (on the deployed companion, before Task 2 at the latest):

4. `ros2 pkg xml mavros | grep version`, and confirm the plugins `manual_control`, `rc_io`, `distance_sensor`, `sys_status` and `command` are loaded. The pixi-resolved mavros on the Mac may differ from the deployed one; check the deployed one.
5. Confirm the deployed `manual_control` plugin fills the `target` field of `MANUAL_CONTROL` with the FCU system id (1). ArduSub silently drops messages whose `target` does not match (section 6). Inspect the plugin source or the wire traffic; do not assume.
6. List every MAVLink endpoint BlueOS has configured, and note which ones are GCS-like (Cockpit, QGC). Record what system id each uses. This matters for Tasks 2 and 10 (section 6: a second GCS at sysid 255 masks the failsafes).

Open point: the brief says mavros runs on the Pi 5 from apt. Confirm with the human that the Pi 5 is still the deployed companion. If the Mac takes that role, section 5 and the Task 10 failsafe chain must be rewritten.

**Verification:** a short `NOTES.md` section "What exists" with file paths. List anything in this brief that turned out to be wrong.

### Task 1: Custom frame in firmware

**Objective:** ArduSub mixes heave, pitch and yaw into three motor outputs.

**Do:** in `libraries/AP_Motors/AP_Motors6DOF.cpp`, replace the `SUB_FRAME_CUSTOM` case with:

```cpp
    case SUB_FRAME_CUSTOM:
        _frame_class_string = "REMORA";
        //                 Motor            Roll  Pitch   Yaw    Throttle  Forward  Lateral  Order
        add_motor_raw_6dof(AP_MOTORS_MOT_1, 0,    -1.0f,  0,     -1.0f,    0,       0,       1); // T1 fore, vertical
        add_motor_raw_6dof(AP_MOTORS_MOT_2, 0,     1.0f,  0,     -1.0f,    0,       0,       2); // T2 rear, vertical
        add_motor_raw_6dof(AP_MOTORS_MOT_3, 0,     0,     1.0f,   0,       0,       0,       3); // T3 rear, lateral
        break;
```

The signs are copied from the front and rear vertical thrusters of the stock `VECTORED_6DOF` frame. **They are a starting point, not confirmed.** Task 2 confirms them.

**Tests:** `git diff` shows only this block. Build succeeds.

**Verification (human):**

- [ ] Upload, set `FRAME_CONFIG = 7`, restart the autopilot.
- [ ] Heartbeat returns, version 4.5.7, `FRAME_CONFIG` still 7.
- [ ] Disarmed, `SERVO_OUTPUT_RAW` shows `servo1_raw`, `servo2_raw`, `servo3_raw` at 1500.
- [ ] Check `SERVO4_FUNCTION` and above for leftover Motor4..6 assignments saved while the stock `VECTORED` frame was running. Clear any found (set to 0) and record it. Those motors are disabled under the new frame, but leftovers make `SERVO_OUTPUT_RAW` confusing and the "exactly three outputs" check ambiguous.

**Open point:** if T1 and T2 are not the same distance from the centre of gravity, the two throttle factors must be scaled so equal heave gives no pitch moment. Ask the human for the two distances. Note the assumption and the one-place rule in section 4A, weak point 1: the formula presumes identical thrust per unit output on both thrusters, and the correction lives in the firmware factors only, never also in the bridge.

### Task 2: Output sign test (thrusters not connected)

**Objective:** prove each stick axis moves the right outputs in the right direction.

**Preconditions:**

- **No other GCS connected** (or its joystick disabled and its heartbeats accounted for). Cockpit and QGC typically connect as sysid 255 — the same as mavros and `SYSID_MYGCS`. A second source at 255 fights the published `ManualControl` and refreshes both failsafes, corrupting the results. Use the endpoint list from Task 0.
- The script must set `z=500` explicitly in every message, including the first and last. An all-zeros `ManualControl` commands full down (section 6). Never send `INT16_MAX` in any axis.

**Do:** write a small script or documented `ros2` commands that, in `MANUAL` mode and armed, publish `ManualControl` at 20 Hz and record `/mavros/rc/out`.

**Tests and expected results:**

| Input | Expect |
|---|---|
| Neutral (`z=500`, `r=0`) | Channels 1, 2, 3 at 1500 |
| Heave up (`z>500`) | Channels 1 and 2 move the same way by the same amount; 3 stays |
| Heave down (`z<500`) | Channels 1 and 2 move the other way; 3 stays |
| Yaw right (`r>0`) | Channel 3 moves; 1 and 2 stay |
| `STABILIZE`, nose tilted up by hand | Channels 1 and 2 move in **opposite** directions, in the sense that pushes the nose down |

At the default pilot gain (0.5) and `JS_THR_GAIN` (1.0), a full stick reaches roughly 1700, not 1900. That is correct behaviour, not a fault.

**Verification (human):** arming must pass its pre-arm checks. If it does not, report which check fails; do not disable checks without asking. One known gate: a `BTNn_FUNCTION` must be set to disarm or arm_toggle (section 6, Arming); the defaults provide it unless parameters were wiped. Record which PWM direction means "thrust up" for T1 and T2 and "bow to starboard" for T3 — from stick tests through the mixer only, **never from the motor-test UI**, which bypasses `MOT_n_DIRECTION` (section 4A). Fix wrong signs with `MOT_n_DIRECTION` or the matrix, and note which.

### Task 3: Simulator model (track B, parallel)

**Objective:** test the frame and the hold modes without hardware.

**Do:** add a REMORA thruster set to `libraries/SITL/SIM_Submarine.cpp` and select it by frame string, plus an entry in `Tools/autotest/pysim/vehicleinfo.py` so `sim_vehicle.py -f remora` passes the string through. Build SITL (`./waf configure --board sitl`, `./waf sub`). This can be done on the Mac.

**Caution — two independent selections:** the SITL physics model (frame string) and the mixer (`FRAME_CONFIG=7`) are chosen separately and nothing cross-checks them. REMORA physics with the `VECTORED` mixer, or vice versa, runs silently and produces garbage conclusions. Every SITL run must pin both; write the check into the runner script.

**Partial dependency:** the SITL thruster set needs T1/T2 positions — the same unknown lever arms as open question 2. With guessed positions, "does `ALT_HOLD` hold" results are still useful; any conclusion about pitch coupling is not. Say which is which in the write-up.

**Tests:**

- In SITL with `FRAME_CONFIG=7`: `ALT_HOLD` holds depth within a stated band after a step.
- `SURFTRAK` follows a synthetic seabed. Reuse the method from `github.com/clydemcqueen/ardusub_surftrak` (`sitl_runner.py` injects rangefinder data with terrain files, delay and dropouts).
- Repeat with depth data limited to 2 Hz to see how the real sensor rate behaves.

**Verification:** plots of depth and range against target, saved in the repo. State clearly that SITL hydrodynamics are generic and do not represent REMORA.

**Why this task also de-risks Task 6:** the SITL baro already sets `BARO_TYPE_WATER`, so the hold-mode logic, mode entry and 2 Hz depth behaviour can all be proven here **before** the depth driver exists. Task 6 sits on the least certain path (forum answers pending); this task is the mitigation. Do not let Task 6 block it.

### Task 4: Range feed to ArduSub (track A)

**Status (2026-12-21):** companion side done and bench-verified against SITL with the
real mavros 2.16.0 plugin chain (NOTES.md, Task 4 section). Configuration only — the
mavros `distance_sensor` plugin in subscriber mode, no relay node, no firmware change:
`remora-v1-firmware/rotv-companion/src/remora_rotv_bringup/config/mavros_distance_sensor.yaml`
plus `publish_inf_on_no_return: false` in `isa500.yaml` (the plugin has no +inf guard;
a no-return ping must publish nothing). Deployment steps, vehicle parameters and the
T2 procedure: `remora-v1-firmware/docs/ardusub_rangefinder.md`. Remaining: deploy on
the Pi (service change + first aarch64 build), T2 with the real sensor, mount check.
Amendments to the text below: rate is the sensor's native 5 Hz (proven; ≥ 5 Hz holds —
10 Hz would need the sensor's max_range cut, see the doc); `RNGFND1_MAX_CM` is 12000
(ISA500 is a 0.1–120 m, 500 kHz altimeter — not 500 m); signal_quality stays 0 by the
plugin's design.

**Objective:** ArduSub has a healthy rangefinder from the ISA500.

**Do:** from the ISA500 node's range topic, send `DISTANCE_SENSOR` through mavros (the `distance_sensor` plugin in mavros-extras, or the existing forward in `remora_gcs_bridge`; pick one and remove the other). Orientation 25, units centimetres, rate 10 Hz, never slower than 5 Hz. Send `signal_quality = 0` unless a real quality on a 1..100 scale is available.

**Parameters:** `RNGFND1_TYPE=10`, `RNGFND1_ORIENT=25`, `RNGFND1_MIN_CM` and `RNGFND1_MAX_CM` from the ISA500 specification.

**Tests:** unit test for the conversion (metres to centimetres, clamping, invalid readings dropped and not sent as zero).

**Verification (human):**

- [ ] `RANGEFINDER` in the MAVLink inspector follows the sensor.
- [ ] Rangefinder shows healthy in ArduSub.
- [ ] Stop the node: it goes unhealthy within about a second (two stacked timeouts, section 6).
- [ ] Restart the node: healthy again only after 3 consecutive good readings — at 10 Hz expect at least 0.3 s of reacquisition lag. Record the measured recovery time; SURFTRAK dropout behaviour in Task 3 should assume it.

### Task 5: Attitude source decision (track A, gate)

**Objective:** decide whether the Navigator IMU is good enough for pitch levelling and heading hold.

**Do:** write a logging script that records ArduSub attitude (`/mavros/imu/data` or `ATTITUDE`) and ISA500 AHRS attitude together, and reports the difference in roll, pitch and heading while the vehicle is tilted and turned by hand.

**Verification (human):** accelerometer and compass calibrated first. Then run the comparison.

**Decision for the human, not for Claude Code:**

- Roll and pitch agree, heading agrees → use the Navigator IMU.
- Roll and pitch agree, heading does not → investigate supplying heading only. Not verified possible; research before promising.
- Roll and pitch do not agree → stop and discuss. Fallback is heave-only with pitch factors set to 0.

Do not write an ISA500 `AP_ExternalAHRS` driver unless the human asks. It is a large job.

### Task 6: Depth driver in firmware (track A)

**Objective:** ArduSub has a depth sensor fed by the RBR.

**Before starting:** ask the human for the forum replies. If Blue Robotics suggests a supported route, use it.

**Scope warning — this is not a backend-only patch.** The "fixed surface pressure" requirement cannot be met inside an `AP_Baro` backend: `ground_pressure` is frontend per-instance state, set by `calibrate()` at boot (`system.cpp:124`), by `update_calibration()` whenever `Sub::read_barometer()` sees positive altitude (`sensors.cpp:9-11`), and silently reset to the current reading when invalid (`AP_Baro.cpp:923-926`). A backend only delivers pressure samples. Expect to touch three places: the new backend, a water-type guard in `AP_Baro::calibrate()`/`update_calibration()` (or equivalent), and/or `Sub::read_barometer()`. Keep the three changes in separate commits so each can be reviewed and reverted alone.

**Design requirements:**

1. Registers at boot whether or not data has arrived, and sets `BARO_TYPE_WATER`. Detection runs in `init_ardupilot()` **before mavros connects**, so registration must not wait for data.
2. Takes absolute pressure and temperature from the companion. Choose the transport after reading how other backends receive MAVLink data; write the choice and the reason in `NOTES.md`.
3. Reports unhealthy when data is older than a set time, so the depth failsafe works. Note the plumbing: `control_check_barometer()` reads `ap.depth_sensor_present` and `failsafe.sensor_health`, not the driver (`ArduSub.cpp:334-345`); `sensor_health.depth` is initialised at boot (`system.cpp:132`) and refreshed in `read_barometer()`. Test the whole chain, not just the backend's `healthy()`.
4. Uses a **fixed surface pressure**, so an ArduSub restart at depth does not zero the depth. See the scope warning above for where this actually lives.
5. Enabled by a parameter or a build define, so the stock behaviour is unchanged when it is off.
6. No change to precision-critical maths without checking float resolution at 6×10⁷ Pa.
7. **Push each RBR sample once, when it arrives, with honest timing — never republish or
   upsample stale samples** (duplicates make the EKF overweight stale data and mask real
   dropouts; decided 2026-12-21). Latency is handled where it belongs: set `EK3_HGT_DELAY`
   to the sensor's true latency (~250 ms mean for 2 Hz; value confirmed by the SITL
   compensation study in `remora-v1-firmware/test/sitl/`).

**Companion side:** a node that forwards the RBR pressure at the sensor's rate.

**Tests:**

- SITL or a unit test: feed a pressure ramp, check depth.
- Restart ArduSub with a deep pressure applied: depth stays deep.
- Stop the feed: sensor goes unhealthy, `ALT_HOLD` reacts as the failsafe parameters say.

**Verification (human):**

- [ ] ArduSub reports a depth sensor present after boot.
- [ ] Depth follows the RBR, with the right sign.
- [ ] Still present after an autopilot restart.

**Known risk:** the RBR is 2 Hz. Expect a soft depth tune. Report what SITL shows in Task 3.

### Task 7: Mode entry and loop sign (track A)

**Objective:** the hold modes start with our sources, and push the right way.

**Do:** give the RBR and ISA500 forwarders a fake-data mode (replay or synthetic).

**Tests:**

- **7a, no thrusters needed:** with fake depth below 0.5 m and a fake range, switch to `ALT_HOLD`, then `SURFTRAK`. Expect the status text `rangefinder target is X meters`.
- **7b, needs Tasks 1 and 2:** armed, in `ALT_HOLD`, make the fake depth drift deeper. Channels 1 and 2 must move in the "thrust up" direction recorded in Task 2. Then the reverse.
- In `SURFTRAK`, make the fake range shrink. Outputs must move to climb.

**Verification:** table of input, expected direction, observed direction.

### Task 8: Thruster bridge node (track B)

**Objective:** ArduSub's three outputs drive the three W100 thrusters.

**Do:** a ROS 2 node in `rotv-companion` that reads `/mavros/rc/out` and `/mavros/state` and sends W100 RPM commands through the Waveshare transceivers.

**Requirements:**

0. Implement the direction convention from section 4A: output above 1500 on T1 or T2 pushes that end down; above 1500 on T3 pushes the stern to port. The RPM sign per thruster lives in config.
1. Map PWM to signed RPM with a square-root curve, because ArduSub assumes output is proportional to thrust and thrust goes with RPM squared. Include a small deadband around 1500. Maximum RPM per thruster from config.
2. Send zero RPM when ArduSub is disarmed.
3. Send zero RPM when `rc/out` is older than a configured timeout.
4. Send zero RPM on shutdown and on any transport error.
5. Keep the transceiver addresses, node IDs and limits in config, not in code.
6. Publish what was commanded and what the drivers report, for the GCS and for logging.
7. Request a `SERVO_OUTPUT_RAW` rate of at least 20 Hz and report the measured rate.

**Find out first:** whether the W100 has its own timeout that stops it when frames stop. If it does not, say so loudly in `NOTES.md`; the bridge is then the only stop.

**Tests:** unit tests for the mapping (1500 → 0, 1100 → −max, 1900 → +max, monotonic, deadband) and for each stop condition, using a fake transport.

**Verification (human), in this order:**

- [ ] Transceivers unpowered: logged commands look right.
- [ ] One thruster in air, low maximum RPM: spins both ways, stops on disarm.
- [ ] Kill the bridge process: thruster stops.
- [ ] All three.

### Task 9: Teleop node and GCS hook (track B)

**Objective:** gamepad and keyboard control through the GCS.

**Do:**

1. A ROS 2 teleop node on the companion that takes normalised heave and yaw (−1..1), button events and a heartbeat from the GCS path, and publishes `ManualControl` at 20 Hz: `x=0`, `y=0`, `z = 500 + 500*heave`, `r = 1000*yaw`.
2. Publish at 20 Hz also when the sticks are centred.
2a. **Never publish a default-constructed message.** All-zeros means full down (`z=0`), not neutral; neutral is `z=500`. Never send `INT16_MAX` in any axis — Sub 4.5 does not implement the "ignore axis" convention and would clamp it to full up. Both rules get unit tests: no code path, including startup and shutdown, may emit `z` outside the intended command.
3. **Stop publishing** when GCS input is older than a configured time (start with 0.5 s), so ArduSub's own pilot-input failsafe sees the loss. Do not keep sending the last value.
4. Arm, disarm and mode changes go through the existing confirmed command path (`mavlink/arm`, `mavlink/disarm`, `mavlink/set_mode`), using mavros services underneath.
5. In the GCS: read the gamepad, add keyboard control with ramped values, show mode, armed state, gain and input age.
6. Follow the existing WebSocket contract. Extend the contract document if a new message is needed.

**Tests:** unit tests for scaling, clamping, the stale-input stop, the keyboard ramp, and the no-default-message rule (2a). An integration test against SITL: heave and yaw inputs produce the expected `rc/out`.

**Verification (human):** repeat the Task 2 table using the real gamepad.

### Task 10: Failsafes

**Objective:** every break in the chain ends safely.

**Ask the human first:** when pilot input goes stale in `ALT_HOLD` or `SURFTRAK`, should the vehicle keep holding (`FS_PILOT_INPUT=1`) or disarm (`=2`)? Near the seabed, holding may be safer. This is their decision. Note the consequence of `=2`: teleop stops publishing at 0.5 s stale, ArduSub disarms at `FS_PILOT_TIMEOUT` (3 s) — so a roughly 3.5 s GCS hiccup disarms the vehicle at depth.

**Precondition for every test:** no second GCS connected as sysid 255 (Cockpit, QGC). Each accepted `MANUAL_CONTROL` and each sysid-255 heartbeat from any source refreshes the failsafes (section 6), so a forgotten open Cockpit tab makes the "mavros stopped" and "teleop killed" rows pass or fail for the wrong reason. Use the endpoint list from Task 0 and record what was connected during each test.

**Tests, each on the real Navigator (not SITL):**

| Break | Expected |
|---|---|
| GCS closed | Teleop node stops publishing; ArduSub failsafe after `FS_PILOT_TIMEOUT` |
| Teleop node killed | Same |
| mavros stopped | ArduSub GCS-heartbeat failsafe; bridge sends zero on stale `rc/out` |
| Bridge killed | Thrusters stop (W100 timeout, if it exists) |
| Range feed stopped in `SURFTRAK` | Range tracking pauses; depth is still held |
| Depth feed stopped in `ALT_HOLD` | Depth sensor unhealthy; behaviour as configured; GCS alarm |
| Disarm | Bridge sends zero at once |

**Verification:** the table filled in with measured times.

### Task 11: Parameters under version control

**Objective:** the vehicle configuration is reproducible.

**Do:** a parameter file in the repo with only the values that differ from defaults (frame, rangefinder, depth driver, failsafes, gains, button functions), each with a one-line reason. A script or documented steps to load it and to diff it against the live vehicle.

**Must-pin list** (from the source checks in section 6):

| Parameter | Value | Why |
|---|---|---|
| `AHRS_ORIENTATION` | 16 (Roll90) | The Navigator is permanently mounted rolled 90° starboard-side-down in the vehicle (confirmed 2026-12-19) |
| At least one `BTNn_FUNCTION` | 4 (disarm) | Pre-arm refuses to arm without a disarm or arm_toggle button |
| `MOT_BAT_CURR_MAX` | 0 | Nonzero silently scales all mixer outputs, breaking the bridge's thrust-curve assumptions |
| `MOT_PWM_MIN`, `MOT_PWM_MAX` | 1100, 1900 | The bridge mapping hardcodes these endpoints |
| `SERVO4_FUNCTION` and above | 0 | Clear leftovers from the stock 6-motor frame (Task 1) |
| `ATC_RAT_RLL_P/I/D` | consider 0 | Roll is uncontrollable; zeroing keeps the saturated integrator out of the logs |
| `EK3_HGT_DELAY` | ≈ RBR latency (ms); value from the SITL study in `remora-v1-firmware/test/sitl/REPORT.md` | Tells the EKF the depth measurement's true age so it fuses it at the right point in the state history (Task 6 design rule 7) |

**Verification:** load onto a Navigator with default parameters, restart, diff shows no differences. Known wrinkle: 4.5.7's boot-time auto-fixers may rewrite `SERVOn_FUNCTION` for leak and relay pins between boots (section 6). If the diff trips only on those, record it as expected rather than chasing it.

### Task 12: Water tests (human-led)

**Objective:** confirm in a pool, then tune.

**Do:** write the test card. Claude Code prepares logging and analysis; the human runs it.

1. `MANUAL`: heave and yaw directions, low gain.
2. `STABILIZE`: pitch levels, heading holds. If the vehicle flips or oscillates here but behaved in `MANUAL`, suspect the matrix signs, not the thruster direction settings.
3. `ALT_HOLD`: hold, step up and down with the stick. **Engage at ≥ 2–3 m depth, not near the surface**: the SITL study (2026-12-19) showed that with ≥ 500 ms of uncompensated depth lag, a shallow hold can be captured by the surface zone and diverge; depth margin is the cheap mitigation.
4. `SURFTRAK`: hold over a flat floor, then over a step.
5. Tuning for SURFTRAK: the mode's author suggests keeping `KPv = 0.5 × (PSC_JERK_Z × 100) / PILOT_ACCEL_Z` below 1.0, about 0.8.

**Verification:** logs kept, plots of target against actual, final parameter file committed.

---

## 10. Open questions for the human

1. Was the Task 1 edit made, built and uploaded? What did the three checks show?
2. Distances of T1 and T2 from the centre of gravity.
3. Maximum RPM for each thruster, and whether T1 and T2 are the same handedness.
4. Does the W100 driver have a command timeout?
5. Was the forum question posted, and are there replies?
6. Stale-input policy in the hold modes (Task 10).
7. Should a heading hold fight the umbilical? With the yaw stick centred, `ALT_HOLD` holds a compass heading using T3.
8. Can the RBR output faster than 2 Hz? **Promoted 2026-12-21:** the SITL study showed 2 Hz with latency compensation is workable but ≥ 500 ms uncompensated lag diverges shallow; a faster native rate buys real margin, and republishing stale samples is not an acceptable substitute (Task 6 design rule 7). Also pin down the sensor's actual measurement latency — `EK3_HGT_DELAY` needs it.

## 11. References

- ArduPilot source, tag `ArduSub-4.5.7` / branch `Sub-4.5`: https://github.com/ArduPilot/ardupilot
- mavros, `ros2` branch: https://github.com/mavlink/mavros
- SURFTRAK design, tuning and SITL tools: https://github.com/clydemcqueen/ardusub_surftrak
- ArduSub pilot control (note on `z` range): https://ardupilot.org/sub/docs/pilot-control.html
- Open request for ALT_HOLD with external depth: https://github.com/ArduPilot/ardupilot/issues/32276
- Building for the Navigator and uploading through BlueOS: https://discuss.bluerobotics.com/t/process-to-load-custom-ardupilot-build-into-blue-os-on-navigator-setup/20366
- A custom frame that worked in manual but not in Stabilize: https://discuss.bluerobotics.com/t/custom-5-thruster-configuration-for-bluerov2-stability-issue-in-stabilize-depth-hold-modes/19052
- Adding a custom frame to SITL: https://discuss.bluerobotics.com/t/ardusub-sitl-custom-frame/7403