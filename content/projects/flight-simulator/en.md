## Goal

Test autonomous flight, locking and evasion algorithms without risking the aircraft, against the same software stack as the real aircraft: the autopilot is real PX4 (or ArduPilot) code, the physics is a Simulink model, and the camera streams over RTSP like a real one. The simulator is the team's main test tool.

## From the first version to the second

In the first version, physics, the ArduPilot link and process management lived inside Unity. Only a few people could set it up and run it, a second aircraft had to be added by hand, and when Unity crashed the aircraft fell too. In the second version I moved everything that does not need Unity into a separate core (ksim) on .NET 10. Unity is now only the viewer and the UI.

![Simulator architecture](architecture-en.svg "The core runs on its own. Physics engines are plugins behind a C ABI, and Unity is a client that connects to it.")

## How it works

- **The scenario file is the single source of truth.** Aircraft count, aircraft type, physics engine, autopilot, start position, camera and environment are defined in YAML. The UI edits this file, and the same file runs from the command line (`ksim run`).
- **One-click start.** Pressing Start makes the core launch the physics plugin and autopilot for every aircraft and drive them in lockstep on a single 400 Hz clock. Each aircraft shows up in QGroundControl as a separate vehicle with its own sysid.
- **Autopilot.** PX4 v1.17 SITL by default; the core feeds it sensor data through `HIL_SENSOR` and `HIL_GPS`, with the baro, compass and magnetic field model in the core. ArduPilot Plane 4.7 stays as a fallback path that still runs in CI. Full missions are flown from hand launch to landing.
- **Physics plugins.** The Simulink flight-dynamics model goes through Simulink Coder into C++ and then into a plugin with a C ABI; the difference between MATLAB and the plugin is ~1e-14. JSBSim is a fallback engine behind the same ABI. Struct sizes are pinned with `static_assert` on the C side and a test on the C# side.
- **Unity is a client.** It connects to the core over TCP + protobuf and draws the 60 Hz state with extrapolation (about 1 cm between the screen and the true position on average). The aircraft keep flying if Unity closes.
- **Platforms.** Ready-made packages for Ubuntu and macOS. Self-hosted CI runs 687 core tests and a SITL smoke flight on every change.

![World scene in Unity](talon.jpg "World scene: a Talon in flight, the selected aircraft's state and camera preview on the right, a proximity warning below")

## Camera and real hardware

Every aircraft with a camera is rendered in Unity, encoded to H.264 with ffmpeg and published through MediaMTX as `rtsp://<sim>:8554/<aircraft>/cam0`. Vision code listens to the same RTSP pipeline in simulation and on the real aircraft, with no separate "am I in the sim" code path. With `onboard: external` in the scenario, a real Jetson Orin joins the loop: MAVLink and the camera reach it over the network.

## Environment and collisions

- **Atmosphere:** an ISA model with the site's temperature and QNH. The baro, differential pressure and airspeed sensors all draw on it. On a 40 °C day density drops by 10% and cruise throttle rises by 4%.
- **Wind and turbulence:** mean wind plus Dryden turbulence at the MIL-HDBK-1797 intensities. Changes made in flight blend in smoothly.
- **Sun:** sun position from the scenario's time using the NOAA algorithm. The scene light and the vision camera follow the sun, and night is dark.
- **Collisions:** each aircraft's fuselage is made of capsules, its wings and tail of polygons and its propellers of discs. The core checks every pair every tick, with sub-steps between the previous and current position so fast aircraft cannot pass through each other. Both aircraft in a collision lose control, and wreckage stays where they hit the ground.

## System identification

A pipeline that analyses 3-2-1-1 manoeuvres from PX4 ULogs. Because the truth is known in simulation, the method is tested here first: in a windless flight all seven primary derivatives are within ±8% of the truth. In gusty air the roll derivatives drift, because the EKF cannot see the gust angles, so a calm-air condition was set for real flights.

![3-2-1-1 manoeuvre](sysid.png "Pitch and yaw manoeuvre: control surface (command, servo model, actual), α/β (truth and EKF), angular rates (truth and IMU)")

## Scheduler

Physics runs in lockstep at 400 Hz. Because `Thread.Sleep(1)` sleeps with millisecond resolution, the loop burned the remaining time spinning. With microsecond sleeps (`nanosleep`) and the macOS time-constraint thread policy, CPU use dropped and no tick was missed.

```bars max=100 CPU use of the ksim core at 400 Hz on a MacBook Pro M3 Pro. Zero dropped ticks in every run.
1 aircraft · before | 51.2 | 51.2%
1 aircraft · after | 7 | 7.0% | *
10 aircraft · before | 57.6 | 57.6%
10 aircraft · after | 28.9 | 28.9% | *
30 aircraft · before | 81.8 | 81.8%
30 aircraft · after | 40.1 | 40.1% | *
```

On Linux with PX4 + Simulink, 30 aircraft take 1.13 ms per tick on average (budget 2.5 ms) at 72% core CPU, again with no dropped ticks.

## Opening and loading

The app starts with a 13.7-second opening animation: two line-drawn aircraft, a lock-on and the team logo. While a scenario loads, the steps of the core, PX4 and EKF alignment appear live.

![Opening animation](opening.png "A frame from the opening animation: the lock-on box over the opposing aircraft")

## HITL

In the first version I designed the HITL extension's architecture and wrote its technical documentation: simulation outputs go to an STM32, which turns them into sensor signals for a real Pixhawk. A teammate implemented it from that document. The new core's autopilot interface is designed so that HITL plugs in where SITL does; PX4 HITL is among the next steps.

```pipeline HITL (design and documentation: me · implementation: a teammate)
Simulator | physics + sensor model
STM32 | sensor emulation
Pixhawk | real flight controller
```
