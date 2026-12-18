# REMORA work notes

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

### Open / blocked

- [ ] GitHub URL(s) for the ROS 2 repo(s) — human to provide, then items 2-3 run here.
- [ ] Deployed-companion confirmation (Pi 5 vs Mac) — human to answer.
- [ ] Runtime checks (old items 4-5) — on the deployed companion, before Task 2.
- [x] git identity — set 2026-12-18 (GitHub noreply address).
- [x] Fork — pushed 2026-12-18, commit `2d30889fc5` confirmed on `fork/remora-4.5.7`.
