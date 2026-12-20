# MIK Hub Robotics — BFMC 2027

**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Team:** MIK Hub Robotics

This repository is where we keep our BFMC project documentation, progress reports, and software. We distinguish the Bosch-provided Brain software from the code and changes developed by our team.

## Our current project stage

For Project Status 1, we have prepared the supplied vehicle platform, started the Bosch Brain environment on the Raspberry Pi, accessed the dashboard, checked the main hardware connections, and demonstrated manual vehicle operation. The dashboard provides a live camera view and vehicle/system information.

Our current driving demonstration is manual. We have not yet demonstrated autonomous driving. Our next development goal is to connect sensor information to a basic vehicle-control function.

## Repository structure

- `monitoring/` — our project plan and system architecture.
- `Project status/` — our periodic reports and progress-video information.
- `src/main.py` — reserved entry point for code developed by our team.
- `src/Brain/` — Bosch-provided Brain software baseline; see its README and SOURCE-ORIGIN.md.

## Main documents

- [Our project plan](monitoring/project-plan.md)
- [System architecture](monitoring/Architecture.md)
- [Project Status 1 folder](Project%20status/project%20status%201/)

## Development and security

- We update the project plan and architecture when our actual hardware or software interfaces change.
- We record test results and evidence, and do not describe planned functions as completed.
- We keep Bosch-provided software distinguishable from our own code and preserve upstream license notices.
- We do not commit passwords, tokens, private keys, or other credentials.
