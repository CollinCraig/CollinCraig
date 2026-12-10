# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)** · [LinkedIn](https://www.linkedin.com/in/collin-c/)

Embry-Riddle UAS student (junior) & FAA Part 107 pilot. Autonomous flight software, custom carrier PCBs, and verification across ArduPilot, PX4, and MAVLink.

## Featured projects

- **[landing-pilot](https://github.com/CollinCraig/landing-pilot)**: Hand-written ArduPilot Copter Lua landing and abort state machine ([`prec_land_fsm.lua`](https://github.com/CollinCraig/landing-pilot/blob/63808af/lua/prec_land_fsm.lua)) using known pad coordinates, not vision. Across [100 seeded SITL runs](https://github.com/CollinCraig/landing-pilot/tree/main/results/day5-dev-sweep-v1) with wind and sensor faults (run and scored with my earlier sweep harness, [precision-landing-lab](https://github.com/CollinCraig/precision-landing-lab)), all-runs median touchdown error fell to 0.033 m vs. 0.124 m for stock `AUTO` + `LAND`. Pad hits (0.25 m radius) were 85/100 vs. stock's 86/100, with 13 aborts and 2 misses past the guards (0.59 m, 2.32 m).
- **[binlog-rs](https://github.com/CollinCraig/binlog-rs)**: Zero-copy, `#![forbid(unsafe_code)]`, zero-dependency Rust parser and flight-health CLI for ArduPilot DataFlash (`.bin`) logs (vibration levels, accelerometer FFT, EKF innovation checks, battery internal resistance). Cross-checked against `pymavlink` on a 15.18 MB SITL log: identical record counts across all 72 message types and all 3,806,181 field values matched.
- **[sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)** (Command safety gate): Fail-closed Python safety gate and MCP server (`pymavlink`) for ArduPilot Copter SITL that checks geofence, altitude, speed, battery, EKF, GPS, and `GUIDED` mode limits before transmitting MAVLink commands, with an offline fake adapter and hash-chained JSONL audit log. Passed 585 tests, 80/80 mutation checks, and 14/14 live ArduPilot 4.7.2 SITL checks that caught an adapter ordering bug: Copter resets guided speed on the first position target (5.54 m/s actual vs. 3.0 m/s commanded).
- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)** (Flight-log fault benchmark): ArduPilot Copter SITL fault-triage benchmark. [v2.0.0](https://github.com/CollinCraig/sitl-log-triage/releases/tag/v2.0.0) evaluates 3 LLMs against frozen rules on a 40-flight unseen holdout (28 single faults across 7 classes, 12 clean, 0/28 fault parameter maps shared with archived splits). On identical 1-second telemetry packets, event macro F1 was 0.914 for GPT-6.2 Astra (25/28 hits), 0.857 for Claude Opus 5.5 (24/28), and 0.857 for Gemini 4 Neon Medium (24/28), with 0/12 clean flights flagged (one-event gap too small to rank models). Frozen v1 rules scored 0.376 (12/28 hits, 74 false reports, 10/12 clean flights flagged; 12/28 faults targeted channels the rules do not read).
- **[mavguard-rs](https://github.com/CollinCraig/mavguard-rs)**: Rust MAVLink safety supervisor targeting a Raspberry Pi 5 wired to a Pixhawk 6C on TELEM2. Enforces altitude, geofence, velocity, and pilot-override authority state machine across a pure policy boundary with a bounded JSONL audit ring (verified in ArduCopter SITL; physical bench and flight tests pending).
- **[x500-v2-bringup](https://github.com/CollinCraig/x500-v2-bringup)** (In progress: X500 V2 bring-up, not flown): ArduCopter parameter profiles, Lua watchdog and battery scripts, and a props-off MAVLink preflight CLI for a Holybro X500 V2 with a Pixhawk 6C and Raspberry Pi 5 (SITL-verified; carrier PCBs in transit and physical bench/first flight pending). Companion stack in progress at [x500-autonomy-stack](https://github.com/CollinCraig/x500-autonomy-stack) (SITL with synthetic vision; airframe unflown).

## Upstream pull requests

**13 merged upstream PRs** across PX4, MAVSDK, ROS 2, Foxglove, and ArduPilot as of 2026-12-10 (latest: [rmackay9/AP_MCP#3](https://github.com/rmackay9/AP_MCP/pull/3), measuring `move_relative` and `move_velocity` altitude above home via `global.alt_rel_m` instead of EKF-origin `-local.down_m` in ArduPilot's Rust MCP server). Full ledger and test limits: [collincraig.dev/work-with-me](https://collincraig.dev/work-with-me/).

**Spotlight (4 of 13 merged):**
- **[mavlink/MAVSDK#3261](https://github.com/mavlink/MAVSDK/pull/3261)** (C++): Fixed `IN_PROGRESS` command-ack handling across 12 blocking calls (stopping stack-use-after-return and double promise sets) and fixed `Calibration::cancel()` holding its mutex while waiting (19/20 new tests fail on main).
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Kept `STATUSTEXT` intact across full 50-char wire boundaries and missing chunks in `MavlinkStatustextHandler` (3 failing tests on main, 10/10 passing after fix).
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): Finished the zstd frame at the 128 KiB boundary in `ZstdCompressor::compress_uri`.
- **[foxglove/mcap#1968](https://github.com/foxglove/mcap/pull/1968)** (Python): Decoded ULog `char[]` arrays as UTF-8 up to the first NUL byte in `ulog2mcap` (4,280 fixture messages verified, 1 changed).

**Open (as of 2026-12-10):** [ArduPilot/ardupilot#35437](https://github.com/ArduPilot/ardupilot/pull/35437) (C++, stops empty `LOG_REQUEST_LIST` ranges from looping), [ros2/rclcpp#3471](https://github.com/ros2/rclcpp/pull/3471) (C++, lets `EventsCBGExecutor` block again after `cancel()` during spin), and [ros2/ros2cli#1393](https://github.com/ros2/ros2cli/pull/1393) (Python, escapes user-provided text in `ros2 pkg create`).

## Background & Timeline

- **Jan 2013 - Oct 2015 | Volunteer Developer, The Cube Server Charity:** Lua server updates and website/server security fixes for a 501(c)(3) nonprofit game-server community (Minecraft & Garry's Mod), alongside early freelance Lua scripting.
- **May 2016 - Aug 2025 | IT Support Technician (Part-Time), The Goddard School:** Deployed and maintained computers, printers, local network hardware, and security cameras; diagnosed device and connectivity faults for staff.
- **Jan 2020 - Dec 2023 | Software Developer (Multiplayer Game Server, Lua/SQL), Self-Employed:** Sole developer for a custom FiveM multiplayer server (grown out of ongoing freelance Lua development), owning live Lua gameplay systems, SQL economy schemas, and an automated SQL cash-anomaly check that caught money-duplication exploits.
- **2026 - Expected Aug 2028 | Embry-Riddle Aeronautical University (Daytona Beach, FL):** Full-time B.S. in Uncrewed & Autonomous Systems (Junior Standing), FAA Part 107 Remote Pilot Certificate, building ArduPilot SITL/Rust/Lua tooling, 13 merged upstream robotics PRs, and Holybro X500 V2 hardware/PCBs.

## Other projects

- **[Flight Day](https://github.com/CollinCraig/flightday)**: Rocket-launch countdown alarm and morning briefing app (Apache-2.0).
- **[MartyGraphics](https://github.com/morrowdock/martygraphics)**: Swift library for interactive 2D/3D engineering visuals, from my learning studio [Morrowdock](https://morrowdock.app).

## Notes and availability

All robotics work is SITL-only so far (no hardware flights yet). I wrote `prec_land_fsm.lua` by hand; for the harness, upstream PRs, and side projects, I use AI coding agents, review every diff, and run local tests myself.

Open to simulation, flight-test, and tooling internships, or forward-deployed and applied-AI roles in autonomy and robotics. Willing to relocate.
