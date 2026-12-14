# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)** · [LinkedIn](https://www.linkedin.com/in/collin-c/)

I study Uncrewed and Autonomous Systems at Embry-Riddle (junior standing, graduating Aug 2028) and hold an FAA Part 107 Remote Pilot Certificate. I started writing Lua for game servers in 2013, which made jumping into ArduPilot Lua scripting feel natural. Open to applied AI, evals, and forward-deployed roles alongside simulation, hardware-bench, and flight-test opportunities (Florida, US remote, or relocation).

I wrote the ArduPilot Lua landing controller (`prec_land_fsm.lua`) by hand. Across my other tooling, eval benchmarks, apps, and upstream PRs, I use Claude Code, Codex, and Gemini for drafting, verify changes locally with automated tests and evals, and ship upstream fixes through maintainer review. Flight testing so far is SITL simulation plus open-loop microcontroller/IMU bench validation (no aircraft flights yet; X500 V2 carrier hardware is on the bench).

## Verification, hardware bench, and simulation

- **[mavguard-rs](https://github.com/CollinCraig/mavguard-rs)**: Rust MAVLink safety proxy sitting between companion software and the flight controller over serial, TCP (up to 8 clients with per-peer parsers and reconnect/backoff), and UDP. Verified with 194 passing `cargo test` checks in CI (184 unit + 10 sleep-free TCP/UDP loopback daemon tests) and 32/32 live checks against ArduCopter SITL.
- **[arduino-hil-bench](https://github.com/CollinCraig/arduino-hil-bench)**: Open-loop physical USB-C MAVLink v1 telemetry and command-validation bench on an Arduino UNO R4 WiFi + LSM6DSOX 6-DoF IMU. Resolved three physical hardware faults (Renesas I2C repeated-start bus hang via STOP-safe 100 kHz reads, ESP32-S3 TX FIFO overrun via 6 ms non-blocking pacing, and `pymavlink` 1200-baud BOSSA DFU reset via direct 115200-baud serial transport), with 300 recorded physical IMU samples, SHA-256 hash-chained live hardware audit logs, and 15 passing offline CI tests.
- **[flight-time-machine](https://github.com/CollinCraig/flight-time-machine)**: ArduPilot (`.bin`) and PX4 (`.ulg`) flight-log analyzer and CRC-16/CCITT-FALSE serial bridge (202 passing tests in Ubuntu CI), including a host-compiled seeded 6,000-operation differential fuzz harness comparing the C99 firmware core byte-for-byte against a Python reference model.
- **[cleanroom-review](https://github.com/CollinCraig/cleanroom-review)**: Zero-dependency Python 3.10+ CLI (243 passing tests and `ruff` lint in Ubuntu CI) that redacts review bundles, excludes the authoring model's vendor across Claude, Codex, and Gemini inside empty scratch directories with leak detection, and emits schema-validated pass/fail gates (with an offline mock judge keeping CI deterministic).
- **[sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)**: Fail-closed Python safety gate and MCP server checking geofence, flight limits, battery, and EKF/GPS health before sending MAVLink commands to ArduPilot SITL (585 passing pytest checks, 80/80 killed in the tested mutant set, 14/14 live SITL checks after catching an adapter ordering bug where Copter resets guided speed on the first position target: 5.54 m/s actual vs. 3.0 m/s commanded).
- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)**: ArduPilot SITL fault-triage benchmark. On the [v2.0.0](https://github.com/CollinCraig/sitl-log-triage/releases/tag/v2.0.0) 40-flight unseen holdout (28 single-fault runs across 7 classes, 12 clean, 78 passing tests), three models scored 0.857 to 0.914 event macro F1 with 0/12 clean flights flagged (a one-flight spread), vs. 0.376 for a frozen rules baseline that flagged 10/12 clean runs and did not read 12 of the 28 fault channels.
- **[landing-pilot](https://github.com/CollinCraig/landing-pilot)** · **[binlog-rs](https://github.com/CollinCraig/binlog-rs)** · **[x500-v2-bringup](https://github.com/CollinCraig/x500-v2-bringup)**: Hand-written 10 Hz ArduPilot Lua landing/abort FSM ([100 seeded SITL runs](https://github.com/CollinCraig/landing-pilot/tree/main/results/day5-dev-sweep-v1): 0.033 m vs. 0.124 m CEP50, 85/100 within 0.25 m, 13 safe aborts, 2 misses); zero-copy safe Rust `.bin` parser (`#![forbid(unsafe_code)]`, 0 mismatches across 3.8M fields vs. `pymavlink`); and Holybro X500 V2 Rev 1.1 companion carrier PCBs on the bench awaiting power-on and Pixhawk 6C bring-up logs.

## Upstream fixes

**16 merged upstream PRs across 10 repositories** (15 across `PX4-Autopilot`, `pyulog`, `MAVSDK`, `ros2/rosbag2`, `ros2/ros2cli`, `foxglove/mcap`, `pymavlink`, `MissionPlanner`, and `rmackay9/AP_MCP`, plus a desktop-app fix in `pingdotgg/t3code`; [full list](https://collincraig.dev/work-with-me/#upstream)). Five highlights:

- **[mavlink/MAVSDK#3261](https://github.com/mavlink/MAVSDK/pull/3261)** (C++): Waits for the final ack after `IN_PROGRESS` across 12 plugins and avoids holding the mutex during `Calibration::cancel()`, with 20 system tests.
- **[mavlink/MAVSDK#3263](https://github.com/mavlink/MAVSDK/pull/3263)** (C++): Fixes `ArmAuthorizer` teardown heap-use-after-free in `deinit()` verified under AddressSanitizer.
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Keeps full 50-char `STATUSTEXT` payloads intact and prevents missing-chunk corruption in `MavlinkStatustextHandler`.
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): Finishes zstd frames cleanly at exact 128 KiB file boundaries in `ZstdCompressor::compress_uri`.
- **[ArduPilot/pymavlink#1351](https://github.com/ArduPilot/pymavlink/pull/1351)** (Python): Switches `mavtogpx.py` from `time.localtime()` to `time.gmtime()` so `Z`-suffixed GPX timestamps emit UTC outside UTC time zones.

## Earlier work and other software

Earlier on, I worked on server updates and security fixes for a nonprofit game-server community (2013-2015) and did part-time IT support at The Goddard School maintaining workstations, networking, and cameras (2016-2025). From 2020 to 2023, I built and ran a custom FiveM server in Lua and SQL, migrating production from Windows to Linux and writing a cash-anomaly check that caught money-duplication exploits.

Outside robotics: **[Flight Day](https://github.com/CollinCraig/flightday)** (rocket-launch countdown alarm and morning briefing app) and **[MartyGraphics](https://github.com/morrowdock/martygraphics)** (Swift library for interactive 2D/3D engineering visuals from my learning app [Morrowdock](https://morrowdock.app)).
