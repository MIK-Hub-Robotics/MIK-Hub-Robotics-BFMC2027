# Project Plan — BFMC 2027

**Team:** MIK Hub Robotics  
**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027  
**Last updated:** 20 December 2026

## Project objective

Build on the supplied BFMC vehicle platform and progressively develop, integrate, and validate autonomous-driving functions. The team will keep the supplied Bosch software baseline identifiable and document all team-developed modules, interfaces, and test evidence.

## Current baseline — Project Status 1

**Status: Completed / demonstrated**

The initial platform setup and operational validation are complete. The team has:

- Started the supplied Bosch Brain environment on the Raspberry Pi using the original SD card.
- Confirmed that the Brain software and dashboard are operational.
- Verified the camera live view through the dashboard.
- Checked the vehicle's main electrical/electronic connections and component integration.
- Tested dashboard-based vehicle operation in manual mode, including speed and steering commands.
- Demonstrated physical vehicle movement and manoeuvring on the team's test area.
- Observed dashboard information including battery level, speed, steering angle, driving mode, camera feed, and Raspberry Pi/Nucleo resource indicators.

**Evidence:** Project Status 1 technical report, dashboard screenshot, and the physical-vehicle progress video. The demonstration is manual; autonomous driving is not claimed at this stage.

## Milestones and work packages

| Milestone | Target date | Planned outcome and evidence | Status |
|---|---:|---|---|
| Project Status 1 | 21 Dec 2026 | Initial setup; supplied Brain and dashboard operational; physical vehicle control demonstrated; report and video submitted | Completed |
| Project Status 2 | 1 Feb 2027 | Connect environmental sensor input to a basic vehicle-control output (for example, camera information influencing steering); report and video | Planned |
| Qualification | 8 Mar 2027 | Demonstrate autonomous lane keeping and basic reactions to standard obstacles/signs, including stopping at a stop sign; qualification video | Planned |
| Project Status 3 | 12 Apr 2027 | Show further-developed autonomous functions, including complex intersection paths and appropriate obstacle responses; report and video | Planned |

Dates and submission instructions must be checked against the latest official BFMC announcements.

## Next sprint — sensor-to-control integration

**Target: Project Status 2, 1 February 2027**

| Work package | Responsible | Planned activities | Expected evidence |
|---|---|---|---|
| Hardware and interfaces | Jaafar Dirani | Review the existing camera, IMU, wiring, embedded controller, and documented interfaces; identify integration needs and any proposed component changes | Updated hardware/interface notes and test observations |
| Vehicle-control software | Yousef Asha and Jad Alouta | Review the Brain-to-Nucleo control path; prepare a safe, testable interface for using sensor-derived values in steering or speed commands | Code changes, interface notes, controlled test recording |
| Perception development | Hammam | Investigate camera-based image processing and prepare an initial perception output suitable for later vehicle-control integration | Processing demonstration and sample output |
| Integration and project coordination | Yousef Asha | Coordinate dependencies, maintain the plan and architecture, consolidate test evidence, and prepare the next report/video | Updated documentation and milestone review |

### Design review and possible vehicle adaptation

The team will review whether the current hardware and software arrangement is sufficient for the planned autonomous functions. If additional sensors, components, mounting changes, or a vehicle redesign are considered necessary, the team will first document the technical reason, compatibility, power/interface implications, and impact on the existing platform. Any changes requiring organizer approval will be submitted for approval before implementation. No unapproved hardware modification is assumed in this plan.

## Qualification preparation

After the sensor-to-control baseline is established, the team will develop and validate autonomous functions incrementally:

1. Lane and road-boundary perception.
2. Closed-loop steering response based on perception.
3. Basic recognition and response to required traffic signs and obstacles.
4. Intersection and manoeuvre logic.
5. Repeatable testing with recorded inputs, outputs, and video evidence.

The qualification target is to demonstrate the functions specified by the official BFMC requirements; planned functions must not be reported as completed until physically tested.

## Project monitoring and evidence

For every sprint, record the task, owner, target date, status, dependencies, implementation notes, test result, and evidence. Keep the architecture and plan synchronized with actual software/hardware changes. Store each report and its video-link note in the corresponding `Project status/project status N/` folder. Submit the report (maximum two pages) and media file (maximum three minutes and 50 MB) through the BFMC website by the published deadline. The video is uploaded to the website; if a YouTube link is used in this repository, record it in the relevant `progress-video-N.txt` file.

## Team responsibilities

- **Yousef Asha — Team Leader:** coordination, software and vehicle-control work, system integration, planning, and reporting.
- **Jaafar Dirani — Electronics and Embedded Systems:** hardware inspection, wiring, sensors, embedded interfaces, and component communication.
- **Jad Alouta — Software and Vehicle Control:** Python/C++ development, steering and speed-control logic, and software integration.
- **Hammam — AI and Computer Vision:** image processing and development of perception-related functions.
