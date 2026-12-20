# MIK Hub Robotics — BFMC 2027

**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Team:** MIK Hub Robotics

This repository contains the team's BFMC project documentation, progress reports, and software. It distinguishes the supplied Bosch Brain baseline from modules and changes developed by MIK Hub Robotics.

## Current project stage

**Project Status 1 — Initial platform setup and operational validation**

The supplied Bosch Brain environment is running on the Raspberry Pi using the original SD card. The dashboard and camera live view are operational, and the vehicle has been physically demonstrated under dashboard-based manual speed and steering control. Autonomous driving has not yet been demonstrated.

The next development stage is sensor-to-control integration, beginning with a review of the existing interfaces and a basic connection between environmental input and vehicle-control output.

## Repository structure

- `monitoring/` — project plan and system architecture.
- `Project status/` — periodic technical reports and video-link notes.
- `src/main.py` — reserved entry point for team-developed code.
- `src/Brain/` — supplied Bosch Brain software baseline; see its README and SOURCE-ORIGIN.md.

## Key documents

- [Project plan](monitoring/project-plan.md)
- [System architecture](monitoring/Architecture.md)
- [Project Status 1 folder](Project%20status/project%20status%201/)

## Development and security notes

- Update the project plan and architecture when actual hardware or software interfaces change.
- Record test results and evidence; do not describe planned functionality as completed.
- Keep Bosch-provided baseline software distinguishable from team-developed or modified code.
- Preserve upstream copyright and license notices.
- Never commit passwords, tokens, private keys, or local configuration secrets. Use example values in tracked configuration files and keep real deployment settings local.
