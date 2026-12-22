# Project Context

Source of truth: Notion page "🤖 Prosjekt-kontekst (for AI)" (under "Drone-prosjekt"). When that page
changes materially, update this file to match and commit with message
`docs: sync CLAUDE.md with Notion project context`.

## Project identity

Autonomous 4" quadrotor, a personal learning project outside the curriculum at NTNU. Spans ~1 year,
~450 hours total.

**End goal:** Working autonomous drone with a self-implemented control system and EKF-based sensor
fusion.

**Non-goals:** Building something novel/revolutionary. Building everything from scratch. Becoming a
drone hobbyist.

## Learning philosophy

**Implement myself:**
- Control architecture (cascaded PID: rate, attitude, velocity, position)
- Sensor fusion (EKF with IMU, GPS, baro, mag, ToF)
- System identification and tuning
- Mode-based state machine
- Companion integration (MAVLink)
- Vision layer for phase 4 (OpenCV color tracking)

**Use libraries for:**
- Sensor drivers (PX4 provides)
- RTOS tasking (NuttX under PX4 provides)
- Motor PWM/DShot timing (PX4 provides)
- Low-level MAVLink implementation (already exists)
- USB/UART stacks (PX4 provides)

**Why this split:** I'm a cybernetics student, not an embedded student. Time spent on sensor drivers
is time lost from control and estimation. Sensor fusion reinforces the project; RTOS theory doesn't.

## Technical framework

### Config A stack (updated 2026-12-22)
- Frame: Own 3D-printed 4" frame in PETG for V1 (ADR-006): four identical replaceable arms, low
  canopy, rear GPS mast, battery rails, no prop guards. Model:
  [Droneramme 4 tommer V1](https://claude.ai/artifact/TTk3dNYQcVvsGVm6e76kBf)
- FC: **Holybro Kakute H7 Mini** (20x20mm, PX4 manufacturer-supported; NOT Matek H743-Slim, which
  turned out to be community-supported only)
- ESC: Sequre Blueson 4in1 A1 (20x20mm, 65A, AM32)
- Motors: T-Motor F1404 KV2900 (4x)
- Propellers: Gemfan Hurricane 4024 2-blade (the frame is sized for 4"). Gemfan 3520 3-blade also
  bought, and fits.
- Battery: CNHL FPV Black Series V2 4S 1300mAh 130C XT60
- UBEC: SparkFun BabyBuck Regulator 5V (fixed 5V, 3.5A)
- GPS/mag: Holybro Micro M10 GPS with case (u-blox M10 + IST8310 compass)
- RC: Radiomaster Pocket (transmitter) + SpeedyBee Nano 2.4G ELRS (receiver)
- Autopilot: PX4 (not ArduPilot)
- Companion: Raspberry Pi Zero 2 W
- ToF: Pololu VL53L1X Distance Sensor (carrier 3415)
- Comms: MAVLink over UART between FC and Pi (TELEM1, R1/T1)
- Camera (phase 4): Pi Camera Module 3, deferred, not part of the first build
- AUW estimate: ~430g, over the under-400g target (the earlier estimate was ~325g)

#### FC UART assignment (confirmed against PX4 defaults for Kakute H7 Mini)
- R1/T1 → TELEM1 → Pi companion (MAVLink)
- R4/T4 → GPS1 → GPS module (crossed: GPS TX→FC R4, GPS RX→FC T4)
- Scl/Sda → I2C → GPS compass
- R6/T6 → RC port → ELRS receiver (crossed: receiver TX→FC R6, receiver RX→FC T6)
- JST-SH-8P → 4-in-1 ESC (motor signals, telemetry, current sense). **WARNING:** the wiring diagram
  shows different pin orders on the FC and the ESC. Measure every wire and move them before
  connecting power.

#### PX4 Quad X motor numbering (confirmed from the Airframe Reference)
- M1 = front right, CCW
- M2 = rear left, CCW
- M3 = front left, CW
- M4 = rear right, CW
- The ESC sits with its battery pads toward the nose in the V1 frame, so M1 and M3 must be swapped in
  QGroundControl

### Software architecture
- Custom PX4 modules for attitude/position controller and estimator (C++)
- Companion code in Python for mode management, vision, telemetry logging
- SITL (Gazebo) for testing before hardware

## Key decisions (see ADR log for details)

- **Not Pi-as-FC:** Linux isn't real-time, jitter becomes a problem
- **Not Teensy from scratch:** Steals time from cybernetics learning
- **PX4, not ArduPilot:** More modular, stronger academic tradition, easier to swap modules
- **OpenCV color tracking, not MediaPipe/IMX500:** Simplest for the demo, frees up time for core
  learning
- **Own printed frame for V1 (ADR-006, replaces ADR-005):** Flat arms designed for carbon are too
  flexible in PETG. V2 is optional and keeps the same motor geometry
- **4" (not 3" or 5"):** Sweet spot between safety, flight time, and portability
- **Pi Zero 2 W (not Pi 4):** Weight savings for a smaller drone, sufficient for the chosen vision
  stack

## Way of working

- Iterative, not V-model (a rigid V-model fits a solo project poorly)
- Phased, with a definition of done per phase
- Short iterations (2-4 weeks) within each phase
- Backlog in GitHub Projects
- ADR for significant decisions
- Learning journal for context
- Norwegian internally, English in code and docs

## Communication language

- Discussions, notes, ADRs, Notion content: **Norwegian**
- Code, code comments, commit messages, README, technical documentation: **English**

Rationale: Norwegian for thinking (faster flow), English for code (industry standard, showcase value).

## Current status

- **Phase:** Concept phase → entering phase 1 (hardware up)
- **Bought (2026-12-22):** FC, ESC, motors, propellers, battery, GPS, RC transmitter and receiver, two
  smoke stoppers
- **Not on the receipt:** Pi Zero 2 W, ToF and UBEC; confirm whether they are ordered
- **Frame:** V1 is modelled but not printed. Dimensions come from datasheets and must be checked
  against the parts. Vibration, crashes and heat are untested.
- **Wiring diagram:** Drawn for all parts, but the 8-pin cable between FC and ESC must be checked (see
  UART assignment)
- **Suppliers:** Elefun (FC/motors/ESC/battery/GPS/RC, bought), Electrokit (ToF/UBEC), Komplett
  (Pi Zero 2 W)
- **Next concrete milestone:** Measure the parts and test-print one arm. PX4 SITL setup in parallel,
  then soldering from the wiring diagram
- **Open questions:** Weight target (raise 400g or recover the weight in V2), EKF/controller
  architecture (on the FC, the Pi or split; decided in phase 2-3 after MAVLink prototyping)

## Instructions for Claude Code

When helping with this project:

**Don't write core algorithms for me.** The EKF, controllers, and system identification are where
the learning happens. Help me understand, debug, and validate — don't hand me finished code for
these.

**Do write plumbing.** Boilerplate, configuration, test rigs, documentation, CI setup, build scripts.
Anything that isn't cybernetics learning.

**Be critical.** Challenge decisions I make along the way. Point out assumptions that don't hold,
alternatives I should consider. Don't just praise something that's mediocre.

**Help keep documentation current.** Suggest ADR updates when we make new decisions. Update this
file when the Notion source page changes.

**Prefer tests.** For any algorithm I implement, propose test cases (unit + integration) before we
move to hardware.

**Be explicit about trade-offs.** When you propose something, explain what it costs (time,
complexity, learning lost) in addition to what it gives.

**Project-specific conventions:**
- Languages: C++ for PX4 modules, Python for companion
- Style: PX4 conventions for firmware, PEP 8 for Python
- Git: conventional commit messages, never commit directly to main
- Testing: pytest for Python, PX4 SITL for firmware
