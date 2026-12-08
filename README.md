# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)** · [LinkedIn](https://www.linkedin.com/in/collin-c/)

Embry-Riddle Uncrewed and Autonomous Systems student (Junior standing, Summer 2028; FAA Part 107 Remote Pilot). I started writing Lua for game servers in 2013 and now work on ArduPilot simulation, flight logs, and verification tooling.

## ArduPilot simulation and flight logs

- **[landing-pilot](https://github.com/CollinCraig/landing-pilot)**: ArduPilot Copter Lua landing and abort state machine ([`prec_land_fsm.lua`](https://github.com/CollinCraig/landing-pilot/blob/main/lua/prec_land_fsm.lua)) using known pad coordinates, not vision.
  - Across [100 seeded SITL runs](https://github.com/CollinCraig/landing-pilot/tree/main/results/day5-dev-sweep-v1) with wind and sensor faults, all-runs median touchdown error (including aborts) fell to 0.033 m vs. 0.124 m for stock `AUTO` + `LAND`. Pad hits (0.25 m radius) were 85/100 vs. stock's 86/100, with 13 aborts and 2 misses past the guards (0.59 m, 2.32 m).
- **[precision-landing-lab](https://github.com/CollinCraig/precision-landing-lab)**: SITL harness that runs those seeded sweeps, scores touchdowns from vehicle logs, and builds dispersion plots with a replay viewer.
- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)**: Fault-triage benchmark for ArduPilot SITL. [v2.0.0](https://github.com/CollinCraig/sitl-log-triage/releases/tag/v2.0.0) uses a 40-flight unseen holdout (28 single faults across 7 classes, 12 clean, 0/28 fault parameter maps shared with archived dev/test splits). In a blind eval on identical 1-second telemetry packets, event macro F1 was 0.914 for GPT-6.2 Astra (25/28 hits), 0.857 for Claude Opus 5.5 (24/28), and 0.857 for Gemini 4 Neon Medium (24/28). Each model flagged 0/12 clean flights. Frozen v1 rules scored 0.376 (12/28 hits, 74 false reports, 10/12 clean flights flagged) and did not read the channels targeted by 12/28 faults.
- **[sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)**: ArduPilot Copter SITL MCP server (`pymavlink`) that checks geofence, altitude, speed, battery, EKF, and `GUIDED` mode limits before transmitting MAVLink commands, with an offline fake adapter and hash-chained JSONL audit log (simulator only). Passed 585 tests, 80/80 mutation checks, and 14/14 live ArduPilot 4.7.2 SITL checks that caught a Copter `GUIDED` speed-limit reset bug (5.54 m/s actual vs. 3.0 m/s commanded).

## Upstream pull requests

- **Merged (11):** [PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226) (C++, keep STATUSTEXT intact across full 50-char and missing chunks in MavlinkStatustextHandler), [mavlink/MAVSDK#3261](https://github.com/mavlink/MAVSDK/pull/3261) (C++, make 12 plugins wait for the final command ack after `IN_PROGRESS` and stop `Calibration::cancel()` deadlocking), [mavlink/MAVSDK#3258](https://github.com/mavlink/MAVSDK/pull/3258) (C++, cancel param subscriptions across all clients to fix Camera teardown UAF and dispatch all 10 numeric param types), [foxglove/mcap#1968](https://github.com/foxglove/mcap/pull/1968) (Python, ULog UTF-8 char decoding), [PX4/pyulog#136](https://github.com/PX4/pyulog/pull/136) (Python, `ulog2csv` out-of-range time slice), [ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575) (C++, finish zstd frame in `ZstdCompressor::compress_uri`), [ArduPilot/MissionPlanner#3900](https://github.com/ArduPilot/MissionPlanner/pull/3900) & [#3901](https://github.com/ArduPilot/MissionPlanner/pull/3901) (C#, invariant-culture log exports & KML writer encoding), [ArduPilot/pymavlink#1350](https://github.com/ArduPilot/pymavlink/pull/1350) & [#1321](https://github.com/ArduPilot/pymavlink/pull/1321) (Python, `mavlogdump` tab alias & `NaN` waypoint spelling), [ArduPilot/pymavlink#1358](https://github.com/ArduPilot/pymavlink/pull/1358) (Python, read the next `mavmerge` message from the second log).
- **Open:** [ArduPilot/ardupilot#35437](https://github.com/ArduPilot/ardupilot/pull/35437) (C++, empty log-list termination).

## Other projects

- **[Flight Day](https://github.com/CollinCraig/flightday)**: Rocket-launch countdown alarm and morning briefing app (Apache-2.0).
- **[MartyGraphics](https://github.com/morrowdock/martygraphics)**: Swift library for interactive 2D/3D engineering visuals, from my learning studio [Morrowdock](https://morrowdock.app).

## Notes and availability

All robotics work is SITL-only so far (no hardware flights yet). I wrote `prec_land_fsm.lua` by hand; for the harness, upstream PRs, and side projects, I use AI coding agents, review every diff, and run local tests myself.

Open to simulation, flight-test, and tooling internships, or forward-deployed and applied-AI roles in autonomy and robotics. Willing to relocate.
