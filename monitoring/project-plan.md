# Project Plan — BFMC 2027

**Team:** MIK Hub Robotics  
**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Last updated:** 21 December 2026

## Our objective

We want to develop the supplied BFMC vehicle into a system that can perform the competition's autonomous-driving tasks. We will build on the Bosch Brain software, keep that supplied baseline separate from our own code, and record tests before we describe a function as complete.

## Project Status 1 — where we are now

We prepared the supplied vehicle, started the Bosch Brain environment on the Raspberry Pi, opened the dashboard, checked the main hardware connections, and demonstrated manual vehicle operation. The dashboard shows the live camera view and vehicle status. We have not demonstrated autonomous driving yet.

For this stage, we used the supplied vehicle platform, Raspberry Pi, Nucleo controller, Bosch Brain software, dashboard, and camera. Our report describes the manual-control checks and current limits.

## Milestones

| Milestone | Target date | Our target and evidence | Status |
|---|---:|---|---|
| Project Status 1 | 21 Dec 2026 | Platform setup, dashboard and camera operation, manual vehicle-control demonstration, report and video | Report and local video prepared; website submission pending |
| Project Status 2 | 1 Feb 2027 | Connect sensor input to a basic control output, such as steering; document and demonstrate the integration | Planned |
| Qualification | 8 Mar 2027 | Demonstrate lane keeping and basic reactions to standard signs or obstacles | Planned |
| Project Status 3 | 12 Apr 2027 | Report our further autonomous-driving progress and provide supporting evidence | Planned |

## Our next development phase

Our next step is to trace the existing Brain-to-Nucleo command path and choose one small sensor-to-control function. We will test the input, output, and vehicle response on the physical car before calling the function complete. If camera-derived information is suitable, we may use it to influence steering.

| Work area | Responsible team members | Planned work |
|---|---|---|
| Hardware and embedded systems | Jaafar Dirani | Review the wiring, sensors, embedded controller, and communication interfaces; record the integration requirements. |
| Software and vehicle control | Yousef Asha and Jad Alouta | Trace the Brain-to-controller path and develop the software for a first sensor-to-control function. |
| Computer vision | Hammam | Test camera-based image processing that can provide useful information to vehicle control. |
| Integration and coordination | Yousef Asha, with the full team | Coordinate modules, update this plan and the architecture, and record test evidence. |

## Hardware and design review

We will first check whether the supplied hardware supports the functions we plan to build. If we identify a need for extra sensors, components, or vehicle changes, we will record the reason and check compatibility with the platform. We will request organizer approval before making changes that require it under the BFMC rules.

## Qualification development

After we establish a basic sensor-to-control connection, we plan to develop the required autonomous features step by step:

1. Process camera and other available sensor data.
2. Use perception results to influence steering or vehicle movement.
3. Implement and test responses to traffic signs and obstacles.
4. Develop intersection and manoeuvre logic against the official requirements.
5. Repeat physical tests and record evidence for each reported capability.

## How we will track progress

For each sprint, we will record the task, owner, target date, status, dependencies, implementation notes, test result, and supporting evidence. We will update the plan and architecture when our actual implementation changes.

We will save each progress report and video note in its matching folder under `Project status/`. We will submit the report and video through the BFMC website and follow its current file and deadline requirements.
