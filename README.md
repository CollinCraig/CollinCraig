# Hi, I'm Collin

**[collincraig.dev](https://collincraig.dev)** · X [@CollinCraigAI](https://x.com/CollinCraigAI) · YouTube [@collincraigai](https://youtube.com/@collincraigai)

Embry-Riddle UAS student · ArduPilot simulation and flight-log tooling

I work on ArduPilot in simulation: a landing controller that I wrote by hand, the simulator harness that tests it, and a benchmark for flight-log triage. All of it is simulation so far. Nothing here has flown on hardware.

My path is non-traditional: college coursework in computer science and information security, IT work, and years of building software. The degree is in progress: a B.S. in Uncrewed and Autonomous Systems at Embry-Riddle. Target graduation: Summer 2028.

## ArduPilot simulation work

- **[landing-pilot](https://github.com/CollinCraig/landing-pilot)**: my own code. I wrote the Lua landing state machine [`lua/prec_land_fsm.lua`](https://github.com/CollinCraig/landing-pilot/blob/main/lua/prec_land_fsm.lua) by hand. It runs inside ArduPilot Copter, descends onto a pad position that it is given (simulator truth, no camera or marker detection) and declares an abort when one of its checks fails. AI coding agents wrote the README and packaged the results under my direction.
  - One sweep of 100 seeded SITL runs with wind and sensor faults: 85 landings on the pad, against 86 for ArduPilot's own AUTO mission with a LAND item. That is about the same rate.
  - The gain is precision: CEP50 is 0.033 m against 0.124 m.
  - 13 runs ended in an abort: 7 from the script's drift and tilt guards, and 6 reported as `PILOT_OVERRIDE` after ArduPilot's EKF failsafe switched the mode to LAND.
  - 2 runs landed off the pad without an abort: seed 5247 (2.32 m) and seed 5283 (0.59 m).
  - No hardware yet.
- **[precision-landing-lab](https://github.com/CollinCraig/precision-landing-lab)**: the simulator harness. It flies seeded ArduPilot SITL sweeps with wind and sensor faults, scores each run from the vehicle's own log, and makes the plots. It also has a replay viewer and a run validator. AI coding agents built it; I direct and review the work.
- **[sitl-log-triage](https://github.com/CollinCraig/sitl-log-triage)**: a blinded benchmark for flight-log triage on ArduPilot SITL logs. On 54 held-out simulator logs, an LLM agent scored 0.971 macro F1 against 0.606 for a fixed rule set. AI coding agents built it under my direction, and it was audited by a separate AI model (Codex), with the verdict "sound with caveats". One of the caveats: 31 of 42 test faults reuse development combinations.

## Upstream pull requests

AI-assisted, each checked with local SITL runs or unit tests. States as of 2026-11-30.

- **Mission Planner (C#)**
  - [PR #3900](https://github.com/ArduPilot/MissionPlanner/pull/3900): invariant-culture numbers in log exports. Merged.
  - [PR #3901](https://github.com/ArduPilot/MissionPlanner/pull/3901): KML declarations use the writer's encoding. Open.
  - [PR #3899](https://github.com/ArduPilot/MissionPlanner/pull/3899): schema-valid GPX 1.1 export. Closed by me: it changed the export element layout and added a namespace without maintainer sign-off, and it covered only one of Mission Planner's GPX writers.
- **ArduPilot (C++)**
  - [PR #35437](https://github.com/ArduPilot/ardupilot/pull/35437): end `LOG_REQUEST_LIST` cleanly when the requested range is empty. Open.
- **pymavlink (Python)**
  - [PR #1321](https://github.com/ArduPilot/pymavlink/pull/1321): `NaN` waypoint spelling compatible with Mission Planner. Open.
  - [PR #1350](https://github.com/ArduPilot/pymavlink/pull/1350): `mavlogdump` honors the CSV tab separator alias. Open.
  - [PR #1351](https://github.com/ArduPilot/pymavlink/pull/1351): `mavtogpx` writes track timestamps in UTC. Open.
- **ros2/rosbag2 (C++)**
  - [PR #2575](https://github.com/ros2/rosbag2/pull/2575): always end the zstd frame in `ZstdCompressor::compress_uri`. Merged.
- **Home Assistant docs**
  - [PR #50588](https://github.com/home-assistant/home-assistant.io/pull/50588): Matter troubleshooting for hosts with several network interfaces. Open.

## Other software

- **[Flight Day](https://flightday.app)** *(in development)*: an alarm clock that makes your morning a rocket launch. It counts down on your screens, lifts off, then briefs you on your day. Free and open source (Apache-2.0): [code](https://github.com/CollinCraig/flightday). The first release is planned for 8 December 2026, on the web, Android, iPhone and iPad. Apple TV, Mac and Watch follow later. It runs in my own home today. AI agents build it under my direction, behind privacy and release checks.
- **[Morrowdock](https://morrowdock.app)** *(private beta)*: a learning studio. AI agents build it under my direction. Its open-source library is [MartyGraphics](https://github.com/morrowdock/martygraphics) *(early preview)*, a Swift library for interactive 2D and 3D teaching visuals.

## How I work

I use AI coding agents for most platform, packaging and documentation work, and I say so in each repository. With them, my job is direction, review and saying no. The landing controller is the exception: I wrote that code by hand, and the Git history of [landing-pilot](https://github.com/CollinCraig/landing-pilot) keeps my commits apart from the agents' commits. [Flight Day](https://collincraig.dev/work/flight-day/), [Precision Landing Lab](https://collincraig.dev/work/precision-landing-lab/), [Morrowdock](https://collincraig.dev/work/morrowdock/) and [MartyGraphics](https://collincraig.dev/work/martygraphics/) each have a short "How it works" page. Before AI tools, I built and ran servers for gaming communities (Lua, SQL, Linux, virtual machines).

FAA Part 107 remote pilot certificate: in progress.

Open to simulation, flight-test and tooling internships, and to applied AI roles. Also open to forward deployed and applied-AI engineering roles, especially in autonomy, robotics and infrastructure, and to fixed-scope projects. Open to relocation.

[LinkedIn](https://www.linkedin.com/in/collin-c/) · [X](https://x.com/CollinCraigAI)

### Earlier experiments

These are earlier AI-assisted experiments and are not actively maintained.

- [Agent Voice Bar](https://github.com/CollinCraig/agent-voice-bar): a beta macOS app for local agent messages, voice updates and a replayable inbox.
- [DTRP T3 fork](https://github.com/CollinCraig/t3code-dtrp): a customized fork of [T3 Code](https://github.com/pingdotgg/t3code). [Fork-specific changes](https://github.com/CollinCraig/t3code-dtrp/blob/main/DTRP_FORK.md).
