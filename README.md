# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)**

I'm a UAS student at Embry-Riddle (B.S. in Uncrewed and Autonomous Systems, junior standing, target graduation Summer 2028) with an FAA Part 107 Remote Pilot Certificate. I started writing Lua for game servers in 2013, so ArduPilot Lua scripting felt familiar from day one. Open to simulation, verification, hardware-bench, and flight-test roles, plus applied AI and eval tooling (Florida, US remote, or relocation).

I wrote the ArduPilot Lua landing controller (`prec_land_fsm.lua`) by hand. For my other tooling and upstream PRs, I draft with Claude Code, Codex, and Gemini, verify locally with tests, and ship through maintainer review. My X500 V2 build is bench-verified subsystem by subsystem and hasn't flown yet; the Rev 1.1 carrier PCBs are fabricated and not yet powered on.

## Hardware bench (X500 V2, unflown)

All bench checks below ran on real hardware with no props, motors, or flight battery attached. Logs live in [x500-v2-bringup/verification](https://github.com/CollinCraig/x500-v2-bringup/tree/main/verification).

- **Pixhawk 6C:** Flashed ArduCopter 4.7.3. 165/165 profile parameters matched, two MAVFTP Lua safety scripts booted with 0 errors, dual-IMU EKF3 aligned.
- **Telemetry and nav sensors:** 915 MHz SiK radio streaming attitude and Lua telemetry over RF, M10 GPS with dual compasses (indoors), and a MicoAir MTF-01P LiDAR plus optical flow on `SERIAL4` (0.32 to 1.97 m hand-pass, flow quality 72).
- **Remote ID:** Holybro module on DroneCAN `CAN1` reporting `health=0 OK` (provisioning deferred to flight prep).
- **Companion compute:** Raspberry Pi 5 + Hailo-8 on PCIe Gen 3 running YOLOv8s at 304 FPS (6.66 ms latency). An OV9281 global-shutter camera feeds the Hailo pipeline with 0 dropped frames. The Pi throttled on a 5V/3A brick during the benchmark, which backs the 5V/5A rail on the carrier PCB.
- **[mavguard-rs](https://github.com/CollinCraig/mavguard-rs)** (Rust): MAVLink safety proxy between companion and flight controller. Native ARM64 build on the Pi 5 passed 350 frames from the physical Pixhawk with 0 CRC errors and denied 6/6 unsafe commands in under 1 ms (`FENCE_ENABLE` unchanged on readback). 194 CI tests, 32/32 SITL checks.
- **[arduino-hil-bench](https://github.com/CollinCraig/arduino-hil-bench):** Open-loop MAVLink bench on an Arduino UNO R4 WiFi + LSM6DSOX IMU. Fixed an I2C bus hang, a TX FIFO overrun, and a DFU reset quirk; hash-chained audit log rejects scripted unsafe commands. 15 CI tests.

## Simulation and verification tools

- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage):** ArduPilot SITL fault-triage benchmark on a 40-flight unseen holdout (28 single-fault runs across 7 classes, 12 clean, 0/28 fault parameter-map overlap). Three models scored 0.857 to 0.914 macro F1 with 0/12 clean flights flagged, vs. 0.376 for frozen rules that flagged 10/12 clean runs and didn't read 12 of the 28 fault channels. [v2.0.1](https://github.com/CollinCraig/sitl-log-triage/releases/tag/v2.0.1) re-blinded all 40 logs so a link-counter shortcut drops from 28/28 to 0/28; scores unchanged.
- **[landing-pilot](https://github.com/CollinCraig/landing-pilot):** Hand-written ArduPilot Lua landing and abort state machine. Across [100 seeded SITL runs](https://github.com/CollinCraig/landing-pilot/tree/main/results/day5-dev-sweep-v1) with wind and sensor faults: 85 landed within 0.25 m (0.033 m median vs. 0.124 m for stock AUTO+LAND), 13 aborted safely, 2 missed.
- **[sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard):** Fail-closed safety gate and MCP server that checks geofence, limits, battery, and EKF/GPS health before commands reach ArduPilot SITL. 585 tests, 80/80 mutants killed, 14/14 live SITL checks.
- **[flight-time-machine](https://github.com/CollinCraig/flight-time-machine):** ArduPilot `.bin` and PX4 `.ulg` log analyzer plus a CRC-16 serial bridge, with a differential fuzz harness checking the C99 core against a Python reference. 202 CI tests.
- **[binlog-rs](https://github.com/CollinCraig/binlog-rs):** Safe Rust `.bin` parser (`#![forbid(unsafe_code)]`), 0 mismatches across 3.8M fields vs. `pymavlink`.
- **[cleanroom-review](https://github.com/CollinCraig/cleanroom-review):** Python CLI for blind cross-vendor code review with redaction, leak detection, and schema-checked pass/fail gates. 243 CI tests.

## Upstream fixes

**25 merged upstream PRs:** 18 in robotics and UAS projects (`PX4-Autopilot`, `MAVSDK`, `pymavlink`, `MissionPlanner`, `ros2/rosbag2`, `ros2/ros2cli`, `pyulog`, `foxglove/mcap`, `rmackay9/AP_MCP`) and 7 in dev tooling (`pingdotgg/t3code`, `swk-tools/threebot`). [Full list](https://collincraig.dev/work-with-me/#upstream). A few highlights:

- **[mavlink/MAVSDK#3263](https://github.com/mavlink/MAVSDK/pull/3263)** (C++): Fixed an `ArmAuthorizer` teardown heap-use-after-free, verified under AddressSanitizer with a new system test.
- **[mavlink/MAVSDK#3261](https://github.com/mavlink/MAVSDK/pull/3261)** (C++): Waits for the final ack after `IN_PROGRESS` across 12 blocking calls and fixed a `Calibration::cancel()` deadlock, with 20 system tests.
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Keeps full 50-char `STATUSTEXT` messages intact and stops missing-chunk corruption.
- **[PX4/PX4-Autopilot#30409](https://github.com/PX4/PX4-Autopilot/pull/30409)** (C++): Fixed the rover return estimate so it measures the destination being evaluated.
- **[ArduPilot/MissionPlanner#3959](https://github.com/ArduPilot/MissionPlanner/pull/3959)** (C#): Keeps ADS-B callsigns when later SBS-1 messages leave the field empty.
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): Finishes zstd frames cleanly at exact 128 KiB buffer boundaries.
- **[ArduPilot/pymavlink#1351](https://github.com/ArduPilot/pymavlink/pull/1351)** (Python): GPX timestamps now emit true UTC to match their `Z` suffix.

## Earlier work and other software

I did Lua server updates and security fixes for a nonprofit game-server community (2013 to 2015) and part-time IT support at The Goddard School (workstations, printers, networking, cameras). From 2020 to 2023 I built and ran a custom FiveM server in Lua and SQL, including a cash-anomaly check that caught money-duplication exploits.

Outside robotics: **[Flight Day](https://github.com/CollinCraig/flightday)** (rocket-launch countdown and morning briefing app) and **[MartyGraphics](https://github.com/morrowdock/martygraphics)** (Swift library for interactive engineering visuals from my learning app [Morrowdock](https://morrowdock.app)).
