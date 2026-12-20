# Project Plan — BFMC 2027

**Team:** MIK Hub Robotics  
**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Last updated:** 20 December 2026

## Our objective

We aim to develop the supplied BFMC vehicle platform into a system capable of performing the autonomous-driving tasks required by the competition. We will build on the Bosch-provided Brain software, keep the supplied baseline distinguishable from our own changes, and document the results of our development and testing.

## Project Status 1 — our current baseline

At this stage, we have prepared the vehicle platform, started the supplied Brain software environment on the Raspberry Pi, accessed the dashboard, checked the main hardware connections, and demonstrated manual vehicle operation. The camera live view is available through the dashboard. Our current demonstration is manual; we have not yet demonstrated autonomous driving.

## Milestones

| Milestone | Target date | Our target and evidence | Status |
|---|---:|---|---|
| Project Status 1 | 21 Dec 2026 | Initial platform setup, dashboard and camera operation, manual vehicle-control demonstration, report and video | Prepared for submission |
| Project Status 2 | 1 Feb 2027 | Connect sensor input to a basic control output, such as steering; document and demonstrate the integration | Planned |
| Qualification | 8 Mar 2027 | Demonstrate the autonomous-driving functions required by the qualification rules, including lane keeping and basic reactions to signs or obstacles | Planned |
| Project Status 3 | 12 Apr 2027 | Report the progress of our further autonomous-driving development and provide the required evidence | Planned |

We will verify all dates, formats, and submission instructions against the latest official BFMC announcements.

## Next development phase

Our immediate goal is to connect information from the vehicle's sensors to its control logic. We will first review the current architecture and interfaces, then select a small and testable sensor-to-control function. For example, camera-derived information could be used to influence steering. We will validate each interface and test the result on the physical vehicle before describing it as completed.

| Work area | Responsible team members | Planned work |
|---|---|---|
| Hardware and embedded systems | Jaafar Dirani | Review the existing wiring, sensors, embedded controller, and communication interfaces; document any integration requirements. |
| Software and vehicle control | Yousef Asha and Jad Alouta | Review the Brain-to-controller path and develop the software needed to use sensor-derived information in steering or speed control. |
| Computer vision | Hammam | Develop and test camera-based image-processing functions that can provide useful information to the vehicle-control software. |
| Integration and coordination | Yousef Asha, with the full team | Coordinate the work, maintain the architecture and project plan, combine the modules, and prepare test evidence and progress submissions. |

## Hardware and design review

We will assess whether the supplied hardware is sufficient for the functions we plan to implement. If we identify a need for additional sensors, components, mounting changes, or vehicle adaptations, we will document the technical reason and check compatibility with the existing platform. We will request organizer approval before making any changes that require it under the BFMC rules.

## Qualification development

After establishing a basic sensor-to-control connection, we plan to develop autonomous functions incrementally:

1. Process camera and other available sensor data.
2. Use perception results to influence steering or vehicle movement.
3. Implement and test the required responses to traffic signs and obstacles.
4. Develop intersection and manoeuvre logic according to the official challenge requirements.
5. Repeat physical tests and record results so that each reported capability is supported by evidence.

We will mark a function as completed only after we have implemented and tested it. Planned work will remain marked as planned until then.

## How we will track progress

For each sprint, we will record the task, responsible team member, target date, status, dependencies, implementation notes, test result, and supporting evidence. We will update this plan and our system architecture when our actual implementation changes.

We will keep each progress report and its video-link note in the corresponding folder under `Project status/`. We will follow the official BFMC submission instructions for report length, video duration and file size, file formats, and submission deadlines.
