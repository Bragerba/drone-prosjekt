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

### Config A stack
- Frame: 4" quadrotor (community design for V1, custom Fusion design for V2)
- FC: Pixhawk-class H7 (Matek H743-Slim candidate)
- Autopilot: PX4 (not ArduPilot)
- Companion: Raspberry Pi Zero 2 W
- Comms: MAVLink over UART between FC and Pi
- Camera (phase 4): Pi Camera Module 3
- AUW target: ~330-360g, under 400g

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
- **Community frame V1, custom V2:** Fly first, let measurements inform the redesign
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

- **Phase:** Concept phase (pre-phase 1)
- **Next concrete milestone:** Order components by 2026-08-01
- **Open questions:** Final FC choice (Matek H743-Slim vs Holybro Kakute H7), RC transmitter choice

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
