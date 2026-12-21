# System Architecture — BFMC 2027

**Team:** MIK Hub Robotics  
**Status:** Project Status 1 baseline. This describes the supplied Bosch Brain software and the manual-control setup reported by our team. We have not demonstrated autonomous control.

## Current data flow

```mermaid
flowchart LR
  Camera[Vehicle camera] --> CameraProcess[Brain camera process]
  CameraProcess --> Gateway[Brain gateway and message queues]
  Gateway --> Dashboard[Dashboard live camera and vehicle status]
  Dashboard -->|Manual speed and steering commands| Gateway
  Gateway --> SerialHandler[Brain serial handler]
  SerialHandler <-->|Serial connection| Nucleo[Nucleo / STM32 controller]
  Nucleo --> Actuators[Drive and steering hardware]
```

## Components

- **Raspberry Pi:** Runs the supplied Bosch Brain application.
- **Brain processes:** The supplied entry point starts the gateway, dashboard, camera, traffic-communication, and serial-handler processes, then initializes the state machine.
- **Dashboard:** Displays the camera feed and vehicle information and provides manual speed and steering controls.
- **Camera process:** Publishes camera frames for the Brain software and dashboard.
- **Serial handler:** Manages communication between the Raspberry Pi and Nucleo.
- **Nucleo / STM32:** Runs the embedded platform code that controls the vehicle hardware.
- **Team code:** `src/main.py` is currently a placeholder. We have not added an autonomous-driving module yet.

## Current validation

Our Project Status 1 report records that the Brain software starts, the dashboard and camera view are available, and the vehicle responds to manual controls. These checks describe the current baseline. We will add exact message details and test results to this document as we verify the sensor-to-control interfaces.
