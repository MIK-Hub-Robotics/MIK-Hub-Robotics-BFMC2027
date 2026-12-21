# Project Plan — BFMC 2027

**Team:** MIK Hub Robotics  
**Institution:** University of Pécs  
**Competition:** Bosch Future Mobility Challenge 2027

## Project direction

We are developing the supplied BFMC vehicle toward autonomous driving. Our next stage combines a vehicle redesign with the development and integration of software, sensing, and control functions. We will document design decisions and update this plan as the work progresses.

## Current status

We prepared the supplied vehicle, started the Bosch Brain software on the Raspberry Pi, checked the main hardware connections, opened the dashboard and camera view, and drove the vehicle with manual speed and steering control. Autonomous functions have not yet been implemented. We have also submitted our team photo.

## Vehicle redesign

We are reviewing the current vehicle layout and hardware to determine how the platform should be redesigned to support our development goals. We will consider the vehicle structure, sensor and electronics arrangement, wiring, and the interfaces used by the software. Hardware, embedded, software, and computer-vision work will be coordinated so that the redesigned platform and its control system fit together.

As the design is agreed, we will record the selected changes and their purpose in the project documentation. We will check each change for compatibility with the supplied platform before integrating it.

## Development and integration approach

We will divide work across the team’s areas, agree on a responsible owner and expected result for each task, and share findings as the work develops. We will build and integrate the redesigned platform and vehicle functions in stages. Camera data and other available sensor inputs will be assessed together to determine how they can support perception and vehicle control.

For each integrated change, we will check the relevant inputs, outputs, and vehicle response. We will use the results to resolve issues, plan the next task, and update the architecture to reflect the system we have actually built and tested.

## Test plan and map dependency

We are waiting for the faculty to provide the test map. While we wait, we will review the current platform, identify the tests needed for the redesign and software integration, and prepare the equipment and test steps.

After receiving the map, we will use it to test the vehicle and its integrated functions. For each test, we will record the configuration, purpose, observations, result, and follow-up work. We will repeat tests after changes and use the evidence to track progress.

## Team members and responsibilities

| Member | Role or area | Responsibilities |
|---|---|---|
| Yousef Asha | Team Leader | Team coordination, software and vehicle-control work, system integration, planning, and reporting |
| Jaafar Aldirany | Electronics and embedded systems | Hardware inspection, wiring, sensors, and component communication |
| Jad Alouta | Software and vehicle control | Python/C++ development, steering, and speed-control logic |
| Hemam Almarashdi | AI and computer vision | Image processing and development of perception-related functions |

## Milestones

| Milestone | Target date | Our target | Status |
|---|---:|---|---|
| Project Status 1 | 21 Dec 2026 | Set up the vehicle and demonstrate manual control; prepare the report and video | Manual-control demonstration and submission files prepared; team photo submitted |
| Project Status 2 | 1 Feb 2027 | Connect input data to a basic control output, such as camera data to steering | Planned |
| Qualification | 8 Mar 2027 | Demonstrate lane keeping and basic reactions to signs or obstacles | Planned |
| Project Status 3 | 12 Apr 2027 | Show further progress on autonomous driving and provide test evidence | Planned |

## Progress review

We will track each task by its owner, status, design or software changes, dependencies, and test result. We will review progress together and update the project plan and architecture when the vehicle or software changes.
