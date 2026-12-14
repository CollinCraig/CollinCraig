# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)** · [LinkedIn](https://www.linkedin.com/in/collin-c/)

I study Uncrewed and Autonomous Systems at Embry-Riddle (junior standing, graduating Aug 2028) and hold an FAA Part 107 Remote Pilot Certificate. I started writing Lua for game servers in 2013, which made jumping into ArduPilot Lua scripting feel natural. Open to applied AI, evals, and forward-deployed roles alongside simulation and flight-test internships (Florida, US remote, or relocation).

I wrote the ArduPilot Lua landing controller (`prec_land_fsm.lua`) by hand. Across my other tooling, eval benchmarks, apps, and upstream PRs, I use Claude Code, Codex, and Gemini, verify changes locally with deterministic tests and evals, and ship upstream fixes through maintainer review. Flight testing so far is SITL simulation (no hardware flights yet; X500 V2 carrier hardware is on the bench).

## Robotics and simulation

- **[landing-pilot](https://github.com/CollinCraig/landing-pilot)**: ArduPilot Copter Lua landing and abort state machine ([`prec_land_fsm.lua`](https://github.com/CollinCraig/landing-pilot/blob/63808af/lua/prec_land_fsm.lua)) steered from known pad coordinates rather than vision. Across [100 seeded dev-sweep runs](https://github.com/CollinCraig/landing-pilot/tree/main/results/day5-dev-sweep-v1) with wind and sensor faults, it hit the 0.25 m pad radius 85/100 times vs. stock `AUTO` + `LAND`'s 86/100 and cut median touchdown error from 0.124 m to 0.033 m across all 100 runs (including 13 aborted `LAND`/`RTL` recoveries), with 2 un-aborted misses (0.59 m and 2.32 m).
- **[binlog-rs](https://github.com/CollinCraig/binlog-rs)**: Zero-copy Rust parser (`#![forbid(unsafe_code)]`, zero dependencies) and flight-health CLI for ArduPilot `.bin` logs. Cross-checked against `pymavlink` on a 15.18 MB SITL log with exact counts across all 72 message types and zero mismatches across 3,806,181 field values.
- **[sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)**: Fail-closed Python safety gate and MCP server that checks geofence, flight limits, battery, and EKF/GPS health before sending MAVLink commands to ArduPilot SITL. Its first end-to-end SITL run exposed an adapter ordering bug where Copter resets guided speed on the first position target (5.54 m/s actual vs. 3.0 m/s commanded), so the adapter now sends speed after the target.
- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)**: ArduPilot SITL fault-triage benchmark. On the [v2.0.0](https://github.com/CollinCraig/sitl-log-triage/releases/tag/v2.0.0) 40-flight unseen holdout (28 single-fault runs across 7 classes, 12 clean), three LLMs scored 0.857 to 0.914 event macro F1 with 0/12 clean flights flagged (a one-event spread), vs. 0.376 for a frozen rules baseline that flagged 10/12 clean runs and did not read 12 of the 28 fault channels.
- **X500 V2 hardware bring-up** ([x500-v2-bringup](https://github.com/CollinCraig/x500-v2-bringup) · [mavguard-rs](https://github.com/CollinCraig/mavguard-rs) · [x500-autonomy-stack](https://github.com/CollinCraig/x500-autonomy-stack)): Moving this work onto a Holybro X500 V2 (Pixhawk 6C + Raspberry Pi 5): parameter profiles, Lua watchdogs, and a props-off preflight CLI (`x500-v2-bringup`), a Rust MAVLink safety supervisor (`mavguard-rs`), and an early companion stack (`x500-autonomy-stack`). Rev 1.1 carrier PCBs are on the bench (Dec 2026); power-on checks and first flight come next.

## Upstream fixes

**16 merged upstream PRs across 10 repositories** (15 across `PX4-Autopilot`, `pyulog`, `MAVSDK`, `ros2/rosbag2`, `ros2/ros2cli`, `foxglove/mcap`, `pymavlink`, `MissionPlanner`, and `rmackay9/AP_MCP`, plus a desktop-app fix in `pingdotgg/t3code`; [full list](https://collincraig.dev/work-with-me/#upstream)). Five highlights:

- **[mavlink/MAVSDK#3261](https://github.com/mavlink/MAVSDK/pull/3261)** (C++): Waits for the final ack after `IN_PROGRESS` across 12 blocking calls and avoids holding the mutex during `Calibration::cancel()`.
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Keeps full 50-char `STATUSTEXT` payloads intact and prevents missing-chunk corruption in `MavlinkStatustextHandler`.
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): Finishes zstd frames cleanly at exact 128 KiB file boundaries in `ZstdCompressor::compress_uri`.
- **[ArduPilot/pymavlink#1351](https://github.com/ArduPilot/pymavlink/pull/1351)** (Python): Switches `mavtogpx.py` from `time.localtime()` to `time.gmtime()` so `Z`-suffixed GPX timestamps emit UTC outside UTC time zones.
- **[pingdotgg/t3code#55475](https://github.com/pingdotgg/t3code/pull/55475)** (TypeScript/Electron): Fixes typing failing inside same-site cross-origin preview iframes via Electron 44 / Chromium CDP focus traversal.

## Earlier work and other software

Earlier on, I worked on server updates and security fixes for a nonprofit game-server community (2013-2015) and did part-time IT support at The Goddard School maintaining workstations, networking, and cameras (2016-2025). From 2020 to 2023, I built and ran a custom FiveM server in Lua and SQL, including a cash-anomaly check that caught money-duplication exploits.

Outside robotics: **[Flight Day](https://github.com/CollinCraig/flightday)** (rocket-launch countdown alarm and morning briefing app) and **[MartyGraphics](https://github.com/morrowdock/martygraphics)** (Swift library for interactive 2D/3D engineering visuals from my learning app [Morrowdock](https://morrowdock.app)).
