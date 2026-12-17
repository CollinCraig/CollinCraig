# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)**

I'm a UAS student at Embry-Riddle Aeronautical University (B.S. in Uncrewed and Autonomous Systems, expected August 2028) with an FAA Part 107 Remote Pilot Certificate. Most of what I build sits around ArduPilot and PX4: simulation, flight-log analysis, safety checks between a companion computer and the flight controller, and bench bring-up of my own X500 V2. I started writing Lua for game servers in 2013, so ArduPilot Lua scripting felt familiar from the start.

I'm open to work trials, internships and full-time roles in simulation, verification, hardware bench and flight test work (Florida, US remote, or relocation).

## A few bugs worth telling

- **A speed limit that didn't stick ([sitl-mcp-guard](https://github.com/CollinCraig/sitl-mcp-guard)).** My safety gate approved a 3 m/s leg, and Copter SITL flew it at 5.54 m/s. The speed command went out before the first position target after takeoff, and `GUIDED` dropped it. The offline fake vehicle could never have shown this. Sending the position target first fixed it, and a test now pins that order.
- **A benchmark that leaked its own answers ([sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)).** I built a fault-triage benchmark from blinded ArduPilot SITL logs. After release I found the logs still carried the MAVLink link counters, and since faults were injected with ground-station `PARAM_SET` packets, those counters alone gave away when every fault started. No scored system had read them, but I re-released the logs with both record types removed and wrote up what happened.
- **Proving a denied command stayed denied ([mavguard-rs](https://github.com/CollinCraig/mavguard-rs)).** mavguard is a Rust MAVLink proxy that sits between companion software and the flight controller and forwards, clamps or refuses each frame against a fixed policy. On a physical Pixhawk 6C I sent `PARAM_SET FENCE_ENABLE=0` through it, then read the parameter back from the autopilot to confirm the fence was still on, instead of trusting the proxy's own log.
- **Catching a GPS dropout in CI ([flight-time-machine](https://github.com/CollinCraig/flight-time-machine)).** `ftm` grades ArduPilot and PX4 logs and compares a candidate flight against a baseline. Fly the same SITL hover with the GPS switched off for 8 seconds and the diff fails on EKF failsafe events and time airborne without an absolute position, then exits nonzero so a pipeline stops.

## Hardware bench

My X500 V2 is being brought up one subsystem at a time with no props, motors or flight battery: a Pixhawk 6C on ArduCopter with my Lua safety scripts loaded, a SiK telemetry radio, GPS and compasses, LiDAR and optical flow, DroneCAN Remote ID, and a Raspberry Pi 5 with a Hailo-8 running the camera pipeline. The most useful result so far was a power warning on the Pi during the vision run, which I traced to an undersized bench supply. The GPS has only been checked indoors, so it has no position fix yet. The Rev 1.1 carrier board is fabricated but not powered on. The airframe is unflown. Bench logs are in [x500-v2-bringup](https://github.com/CollinCraig/x500-v2-bringup).

## Upstream fixes

- **[mavlink/MAVSDK#3263](https://github.com/mavlink/MAVSDK/pull/3263)** (C++): Fixed a heap-use-after-free after `ArmAuthorizerServer` was destroyed, verified under AddressSanitizer with a new system test.
- **[ros2/rosbag2#2575](https://github.com/ros2/rosbag2/pull/2575)** (C++): zstd frames now finish cleanly when the data lands exactly on the 128 KiB buffer boundary.
- **[PX4/PX4-Autopilot#30226](https://github.com/PX4/PX4-Autopilot/pull/30226)** (C++): Full 50-character `STATUSTEXT` messages now arrive intact, and a missing chunk no longer corrupts the text.

More are listed on [my site](https://collincraig.dev/work-with-me/#upstream).

## Other repos

- **[landing-pilot](https://github.com/CollinCraig/landing-pilot):** ArduPilot Lua landing and abort state machine for known pad coordinates. In 100 seeded SITL runs with wind and sensor faults, 85 landed within 0.25 m, 13 triggered the configured abort and 2 missed.
- **[arduino-hil-bench](https://github.com/CollinCraig/arduino-hil-bench):** MAVLink bench on an Arduino UNO R4 WiFi with an IMU, where I chased down an I2C bus hang, a serial FIFO overrun and a DFU reset quirk.
- **[binlog-rs](https://github.com/CollinCraig/binlog-rs):** ArduPilot `.bin` parser in safe Rust, checked field by field against `pymavlink`.
- **[cleanroom-review](https://github.com/CollinCraig/cleanroom-review):** CLI for blind code review by a model from a different vendor than the one that wrote the change, with redaction and leak checks.
- **[x500-autonomy-stack](https://github.com/CollinCraig/x500-autonomy-stack):** Companion-computer autonomy and an offline iPad field console for the X500, so far run against ArduCopter SITL and a software vehicle model only.

## How I work

I use Claude Code, Codex and Gemini for implementation and review. I write the failure case first, reproduce the result locally before anything merges, and ship upstream fixes through maintainer review.

## Earlier work

I did Lua server updates and security fixes for a nonprofit game-server community (2013 to 2015) and part-time IT support at The Goddard School (workstations, printers, networking and cameras). From 2020 to 2023 I built and ran a custom FiveM server in Lua and SQL, including a balance check that caught duplicated in-game funds from an exploit.

Outside robotics: **[Flight Day](https://github.com/CollinCraig/flightday)** (a launch-countdown wake-up system, in development) and **[MartyGraphics](https://github.com/morrowdock/martygraphics)** (a Swift library of 3D mechanism explainers, in early preview, from my learning app [Morrowdock](https://morrowdock.app)).
