# MIK Hub Robotics — BFMC 2027

**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Team:** MIK Hub Robotics

This is where we keep our BFMC project notes, status reports, and software. We separate the Bosch-provided Brain software from the code we develop ourselves.

## Our current stage

For Project Status 1, we prepared the supplied vehicle, started the Bosch Brain software on the Raspberry Pi, opened the dashboard, checked the main hardware connections, and drove the car with manual speed and steering control. The dashboard also shows a live camera view and vehicle status information.

Our current demonstration is manual. We have not demonstrated autonomous driving yet. Our next goal is to connect sensor information to a basic vehicle-control function.

## Repository contents

- `monitoring/project-plan.md` — our milestones, responsibilities, and next work.
- `monitoring/Architecture.md` — the current Bosch Brain and vehicle data flow.
- `Project status/project status 1/report-1.pdf` — our first progress report.
- `Project status/project status 1/progress-video-1.txt` — details for the local video file submitted through the BFMC website.
- `src/Brain/` — a copy of the Bosch-provided Brain software; see `SOURCE-ORIGIN.md`.
- `src/main.py` — our reserved entry point; we have not added team-developed autonomy code there yet.

## How we will develop

We will trace and verify the sensor-to-control interfaces before implementing a small function. We will test each change on the vehicle and update the plan and architecture when our actual software or hardware changes.

## Security

This is a public repository. We do not put real API keys or passwords in tracked files. The supplied dashboard currently has a client-side password check; this is not server-side authentication, so we will not rely on it to protect a dashboard exposed to an untrusted network.
