![Collin Craig: flight software, simulation and bench bring-up](assets/banner.png)

# Hi, I'm Collin

Building reliable software across Applied AI and Autonomous Systems — agents, guardrails, simulation, and UAV autonomy.

I'm a UAS student at Embry-Riddle Aeronautical University (B.S. in Uncrewed and Autonomous Systems, Expected Aug 2028) with an FAA Part 107 Remote Pilot Certificate. I started scripting Lua for game servers in 2013, so ArduPilot's Lua scripting felt familiar from the start.

University of Colorado Boulder — Graduate Coursework in Computer Science (Starting Jan 2027)

**[collincraig.dev](https://collincraig.dev)** · Open to internships, co-ops, work trials, and full-time roles in software engineering, applied AI, and robotics/autonomy (FL, US remote, or relocation).

## What I build

- **Precision Landing Controller ([landing-pilot](https://github.com/CollinCraig/landing-pilot)):** A Lua state machine inside ArduPilot Copter that lands on a target pad point and aborts when drift or tilt checks fail. Across 100 seeded SITL runs with wind and sensor faults, 85 landed on the pad, 13 aborted and 2 missed.
- **Onboard MAVLink Safety Proxy ([mavguard-rs](https://github.com/CollinCraig/mavguard-rs)):** A Rust MAVLink proxy that forwards, clamps or refuses every frame between companion software and the flight controller. On a real Pixhawk 6C I sent a fence-off command through it, then read the parameter back from the autopilot. Still on.
- **Command Safety Gate ([sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)):** An MCP server for ArduPilot Copter SITL where an agent proposes a move and a safety gate decides whether it flies. Live SITL caught a dropped speed limit that the offline fake vehicle couldn't show.
- **Flight-Health Scorecards ([flight-time-machine](https://github.com/CollinCraig/flight-time-machine)):** `ftm` grades ArduPilot and PX4 logs and compares a flight against a baseline. Cut the GPS for 8 seconds in a SITL hover and it exits nonzero, so CI stops.
- **Flight Log Fault Benchmark ([sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)):** A fault-triage benchmark built from blinded ArduPilot SITL logs. I caught a data leak in my own release, fixed it and documented what happened.
- **Rust Flight Log Parser ([binlog-rs](https://github.com/CollinCraig/binlog-rs)):** An ArduPilot `.bin` log parser in safe Rust, checked field by field against `pymavlink`.

Also: [arduino-hil-bench](https://github.com/CollinCraig/arduino-hil-bench) (MAVLink v1 telemetry and safety gate on an Arduino UNO R4 WiFi), [x500-autonomy-stack](https://github.com/CollinCraig/x500-autonomy-stack) (autonomy stack and offline iPad field console in SITL) and [cleanroom-review](https://github.com/CollinCraig/cleanroom-review) (blind cross-vendor code review).

## On the bench

My Holybro X500 V2 is on the bench ahead of its first flight: a Pixhawk 6C running ArduCopter with Lua safety scripts, a SiK radio, GPS, LiDAR and optical flow, DroneCAN Remote ID, and a Raspberry Pi 5 with a Hailo-8 on the camera pipeline. Bench logs are in [x500-v2-bringup](https://github.com/CollinCraig/x500-v2-bringup).

## Upstream fixes

- **[mavlink/MAVSDK#3263](https://github.com/mavlink/MAVSDK/pull/3263)** (C++): Fixed a heap-use-after-free after `ArmAuthorizerServer` teardown, reproduced under AddressSanitizer.
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): zstd frames now finish cleanly when data lands on the exact 128 KiB buffer boundary.
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Full 50-character `STATUSTEXT` messages now arrive intact.
- **[ArduPilot/pymavlink#1351](https://github.com/ArduPilot/pymavlink/pull/1351)** (Python): `mavtogpx` now stamps track timestamps in true UTC.
- **[ArduPilot/MissionPlanner#3959](https://github.com/ArduPilot/MissionPlanner/pull/3959)** (C#): Fixed ADS-B SBS-1 message parsing so callsigns stay isolated from empty fields.
- **[PX4/PX4-Autopilot#30409](https://github.com/PX4/PX4-Autopilot/pull/30409)** (C++): Rover return-to-launch distance now evaluates each rally point against the active destination.

More on [my site](https://collincraig.dev/work-with-me/#upstream).

## How I work

I use Claude Code, Codex and Gemini for implementation and review. I write the failure case first, reproduce the result locally before anything merges, and ship upstream fixes through maintainer review.

Outside robotics: [Flight Day](https://github.com/CollinCraig/flightday) (a launch-countdown wake-up system, in development) and [MartyGraphics](https://github.com/morrowdock/martygraphics) (3D mechanism explainers in Swift, early preview).
