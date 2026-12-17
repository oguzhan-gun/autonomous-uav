# Autonomous Combat UAV
![ROS2](https://img.shields.io/badge/ROS2-Jazzy-22314E?style=for-the-badge\&logo=ros)
![Gazebo](https://img.shields.io/badge/Gazebo-Simulator-orange?style=for-the-badge)
![PX4](https://img.shields.io/badge/PX4-Autopilot-0055FF?style=for-the-badge)
![MAVLink](https://img.shields.io/badge/MAVLink-Protocol-blue?style=for-the-badge)
![YOLOv11](https://img.shields.io/badge/YOLO-v11-red?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge\&logo=opencv)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge\&logo=cplusplus)
![License](https://img.shields.io/badge/License-Research%20Only-success?style=for-the-badge)


An autonomous air-to-air combat system developed for the **Teknofest Autonomous Combat UAV Competition**. The project focuses on real-time perception, target tracking, predictive guidance, and autonomous interception using ROS 2, Gazebo, PX4, and computer vision.

---

# Demo 

### Autonomous Target Tracking
Real-time target detection and predictive tracking
in a two-UAV Gazebo simulation.
<p align="center">
<img src="assets/iha.gif" width="900">
</p>

### Autonomous Kamikaze Mission
Autonomous terminal mission simulation featuring
QR code detection and geometry-based approach
angle estimation.
<p align="center">
<img src="assets/QR_DETECT.gif" width="900">
</p>


---

# Overview

This project simulates a two-UAV autonomous combat scenario in which one aircraft detects, tracks, predicts, and intercepts another without human intervention.

The complete autonomy stack includes:

* Real-time object detection
* State estimation
* Multi-sensor fusion
* Predictive target tracking
* Adaptive PID flight control
* MAVLink flight communication
* Autonomous interception logic

The system was successfully developed through the **Critical Design Review (CDR)** phase of the Teknofest Autonomous Combat UAV Competition.

---

# Features

## Real-Time Vision

* YOLOv11-based target detection
* TensorRT-optimized YOLO inference
* High-frequency perception pipeline
* High-frequency camera input support
* OpenCV-based image processing

A 240 Hz camera was used to increase the imaging frequency, and data flow between image processing and flight control processes was optimized to establish a low-latency target tracking architecture.

---

## Real-Time Tracking & Performance Optimization

The YOLOv11n model was optimized using TensorRT FP16 on an NVIDIA Jetson Orin NX, achieving approximately 263 FPS inference throughput with an average latency of 4.26 ms. In the tracking architecture synchronized with a 240 Hz camera stream, Kalman filter-based state estimation was employed to maintain tracking continuity in frames where YOLO failed to detect the target. Target scale variation and its rate of change were estimated using a Kalman filter applied to the logarithmic transformation of the target's bounding box area. An adaptive state model adjusted to variable time intervals was implemented to support estimation continuity during measurement interruptions.

---

### Vision-Based Tracking & Control Pipeline

<details>
<summary>Show diagram</summary>

```mermaid
flowchart TD
    D{"Target detected?"}
    D -- Yes --> Y["Get YOLO bbox"]
    Y --> C["Compute area and angles<br/>first_seen = true<br/>frame_counter = 0"]

    D -- No --> R["PID reset<br/>(reset with angle + Kalman estimate)"]
    R --> FS{"first_seen?"}
    FS -- No --> D
    FS -- Yes --> FC["frame_counter += 1"]
    FC --> FOV{"Opponent within<br/>camera FOV?"}
    FOV -- No --> G["Track using processed GNSS<br/>first_seen = false<br/>PID reset, Kalman reset"]
    FOV -- Yes --> N{"N frames elapsed?"}
    N -- Yes --> G
    N -- No --> P["Kalman prediction only<br/>(no update)"]

    subgraph KF["Kalman Filter"]
        subgraph KA["Angle Filter"]
            AP["Predict<br/>(yaw, pitch)"] --> AU["Update if detected<br/>(yaw, pitch)"]
        end
        subgraph KY["YOLO Area Filter"]
            LP["Predict<br/>(log_area)"] --> LU["Update if detected<br/>(log_area)"]
        end
    end

    C --> KF
    P --> AP
    P --> LP

    AU --> LT["Lead-time prediction"]
    LT --> PN["Image-based<br/>proportional navigation"]
    LT --> PID1["PID controller<br/>(roll, pitch)"]
    LU --> PID2["PID controller<br/>(thrust)"]
    LU --> FF["Throttle feed-forward"]

    PN --> S1(("+"))
    PID1 --> S1
    PID2 --> S2(("+"))
    FF --> S2

    S1 --> FCTL["Flight controller"]
    S2 --> FCTL
    FCTL --> OUT[/"Control output"/]
```

</details>

---

## System Execution Flow

<details>
<summary>Show diagram</summary>

```mermaid
flowchart TD
    D{"Target detected?"}
    D -- Yes --> Y["Get YOLO bbox"]
    Y --> C["Compute area and angles<br/>first_seen = true<br/>frame_counter = 0"]

    D -- No --> R["PID reset<br/>(reset with angle + Kalman estimate)"]
    R --> FS{"first_seen?"}
    FS -- No --> D
    FS -- Yes --> FC["frame_counter += 1"]
    FC --> FOV{"Opponent within<br/>camera FOV?"}
    FOV -- No --> G["Track using processed GNSS<br/>first_seen = false<br/>PID reset, Kalman reset"]
    FOV -- Yes --> N{"N frames elapsed?"}
    N -- Yes --> G
    N -- No --> P["Kalman prediction only<br/>(no update)"]

    subgraph KF["Kalman Filter"]
        subgraph KA["Angle Filter"]
            AP["Predict<br/>(yaw, pitch)"] --> AU["Update if detected<br/>(yaw, pitch)"]
        end
        subgraph KY["YOLO Area Filter"]
            LP["Predict<br/>(log_area)"] --> LU["Update if detected<br/>(log_area)"]
        end
    end

    C --> KF
    P --> AP
    P --> LP

    AU --> LT["Lead-time prediction"]
    LT --> PN["Image-based<br/>proportional navigation"]
    LT --> PID1["PID controller<br/>(roll, pitch)"]
    LU --> PID2["PID controller<br/>(thrust)"]
    LU --> FF["Throttle feed-forward"]

    PN --> S1(("+"))
    PID1 --> S1
    PID2 --> S2(("+"))
    FF --> S2

    S1 --> FCTL["Flight controller"]
    S2 --> FCTL
    FCTL --> OUT[/"Control output"/]
```

</details>

---

## Software Architecture & Concurrency

Initially developed in Python, the system was fully migrated to C++ to meet real-time processing and low-latency requirements. Image processing and flight control processes were executed concurrently using a C++ multithreaded architecture. Atomic operations-based synchronization mechanisms were implemented to ensure data consistency and low-latency access between threads.

---

## Robotics & Simulation Architecture

A multi-UAV simulation architecture was developed using ROS 2, with custom ROS 2 nodes implementing topic-, service-, and action-based communication mechanisms. A simulation environment was created using Gazebo plugins and sensor simulations, aiming to represent approximately 90% of the real UAV platform.

---

## Simulation & Validation

Control and guidance algorithms, along with Kalman filter-based estimation models, were tested across different flight scenarios. Target tracking performance, control response, and system stability were analyzed to evaluate the behavior of the algorithms under dynamic flight conditions.

---

## State Estimation

* Kalman filters with 2D, 4D, 6D, and 9D state spaces were developed to address different sensing and localization requirements. Image-based target tracking, angular motion estimation, and GNSS-based position estimation were implemented using Constant Velocity and Constant Acceleration motion models. This estimation framework was integrated with adaptive PID control to develop an autonomous target tracking system capable of adapting to dynamic flight conditions.
* Velocity estimation
* Angular velocity estimation
* Noise reduction for stable tracking

Coordinate transformations were implemented between Camera, Body, and World coordinate frames. NED/ENU coordinate conversions, along with Euler angle and quaternion representations, were integrated into the flight control and state estimation architecture.

---

## Predictive Guidance

An adaptive guidance algorithm was developed to predict the target's future position using motion estimation during aggressive target maneuvers and dynamically update guidance decisions based on these predictions.

Image-based proportional navigation (IBPN) is combined with PID control, using lead-time prediction from the Kalman estimates. When visual tracking is lost, the system falls back to GNSS-based tracking.

---

## Feed-Forward Control

A control mechanism was developed to integrate estimated target motion into the flight control loop as a feed-forward component. This enabled control commands to be adjusted in advance based on the predicted target motion, reducing tracking latency and improving responsiveness to dynamic maneuvers.

---

## Flight Control

The system was fully integrated with PX4 through the MAVLink communication protocol, and real-time flight control algorithms were developed in C++.

Adaptive PID controllers are used for:

* Roll
* Pitch
* Yaw
* Throttle

Advanced flight stabilization techniques improve tracking robustness during aggressive maneuvers.

Cross-axis compensation was incorporated into the PID control architecture to address dynamic coupling between the yaw, pitch, and throttle axes, improving closed-loop stability during highly dynamic maneuvers.

---

## Sensor Fusion

A multi-sensor fusion and sensor redundancy architecture was developed by integrating camera, GNSS, and gyroscope data to improve localization robustness and positioning accuracy. Estimation and update processes were dynamically managed based on sensor measurement validity, ensuring target tracking continuity and position estimation stability in the presence of data interruptions.

---

## Autonomous Interception

The project includes a complete interception framework capable of:

* Relative positioning
* Target interception
* Autonomous target tracking
* Autonomous target locking

A relative positioning algorithm was developed to improve target tracking and locking stability, based on an approach strategy that provides a vertical positioning advantage relative to the target and approaches from a lower altitude.

<details>
<summary>Show diagram</summary>

```mermaid
flowchart TD
    A{GNSS data updating?} -- Yes --> B["Geofence-based target filtering<br/>(targets in restricted zones are discarded)"]
    A -- No --> KP
    B --> C{Marked ID present?}
    C -- Yes --> D[Exclude marked ID from selection]
    C -- No --> E[Get GNSS data]
    D --> E
    E --> F{"First run or distance<br/>threshold exceeded?"}
    F -- Yes --> G["K-means clustering<br/>(advance to densest cluster)"]
    F -- No --> H[Compute nearest single target]
    G --> H
    H --> I["Relative position<br/>(dx, dy, dz)"]
    I --> J{Target changed?}
    J -- Yes --> RST["Kalman reset<br/>PID reset"]
    RST --> A
    J -- No --> KP

    subgraph KCV [Kalman CV]
        KP["Predict<br/>(dx, dy, dz)"] --> KU["Update (dx, dy, dz)<br/>(if detect)"]
    end

    KU --> INIT{After-reset init phase?}
    INIT -- Yes --> EST["Estimate and error computation"]
    INIT -- No --> REL{Kalman reliable?}
    REL -- Yes --> EST
    REL -- No --> NR{Reset needed?}
    NR -- Yes --> RST
    NR -- No --> EST
    EST --> MAN["Error manipulation<br/>for approach from below"]
    MAN --> OUT["Compute relative position<br/>components w.r.t. target"]
```

</details>

---

## Reinforcement Learning

An RL-based evasion mechanism is integrated into the autonomy stack. The agent was trained on GPS-based opponent position data and selects maneuver actions according to the relative position of the opponent.

**Reward design**
The UAV is rewarded when it maintains a diagonal (cross) separation from the opponent above a defined threshold, and penalized in all other cases. This keeps a consistent diagonal offset between the two aircraft, making it difficult for the opponent to achieve a lock-on.

**Training**
The policy was pre-trained entirely in the Gazebo simulation environment, where it was tested across a variety of scenarios against opponent UAV movements.

**Activation**
The mechanism is triggered when the opponent crosses defined threshold values while the UAV's own lock-on algorithm is not active. This prevents the opponent from closing in and locking on, without interfering with the UAV's own tracking and interception.

---

## Autonomous Geofence Avoidance

Avoidance is fully autonomous and requires no operator intervention. Air-defense geofence data is used to build an environment model in which restricted zones are represented as circles defined by a center coordinate and a radius. The UAV's position is monitored continuously and its distance to each restricted zone is computed in real time.

**Lock-aware activation**
The avoidance algorithm is engaged dynamically depending on the lock-on state. When the UAV violates the defined safety distance, lock stability is evaluated: a lock held continuously for at least 3 seconds is considered stable, and target tracking continues to preserve mission priority. If the lock is unstable or lost, an avoidance maneuver is executed.

**Orientation-aware escape direction**
If the UAV enters a restricted zone, the escape direction is not chosen from the shortest exit path alone; the current heading is also taken into account. The angular difference between the outward direction from the zone center and the current heading is evaluated. For small differences the two directions are blended with weights, while for large differences the UAV is steered directly along the escape direction.

**Smooth tangential avoidance**
Before entering a restricted zone, the UAV moves away from the safety boundary using smooth tangential maneuvers. The tangent direction is chosen to be consistent with the current heading, which avoids abrupt direction changes and keeps flight stable. Once an extended safety margin is reached, the heading is realigned toward the most suitable target direction and the mission continues without interruption.

**Mission area boundary**
The operation area is defined by a polygon built from coordinate points. If the UAV leaves this area, an avoidance maneuver is applied immediately.

<details>
<summary>Show diagram</summary>

```mermaid
flowchart TD
    A[Get GNSS data] --> B[Compute safety distance]
    B --> C{"Safety distance at risk?<br/>(below critical threshold)"}
    C -- Yes --> D{"Lock present and<br/>lock stability high?"}
    D -- Yes --> E[Continue and complete locking]
    E --> F{Inside restricted zone?}
    F -- Yes --> AG[Apply aggressive evasion]
    F -- No --> SM["Apply tangent-corrected<br/>smooth evasion"]
    D -- No --> SM
    A --> M[Map boundary check]
    M --> N{Approaching map boundary?}
    M --> O{Outside map boundary?}
    N -- Yes --> SM
    O -- Yes --> AG
    AG --> Z["Move away until expanded<br/>safety distance is reached"]
    SM --> Z
```

</details>

---

# Autonomous Kamikaze Mission

The system includes a dedicated autonomous kamikaze
mission developed for the Teknofest Autonomous Combat
UAV Competition.

The vision pipeline utilizes OpenCV-based image
processing and WeChat QR Code detection to extract
visual information relevant to the mission scenario.

The approach angle is estimated using relative
horizontal distance and altitude difference based
on the tangent function:

tan(α) = h / d

Where:

* h: Relative altitude difference
* d: Horizontal distance
* α: Relative approach angle

The dive distance was determined using tan(α)-based geometric calculations, and the kamikaze and QR code detection missions were successfully executed.

<details>
<summary>Show diagram</summary>

```mermaid
flowchart TD
    subgraph VT [Vision Thread]
        V1[Get camera data] --> V2{Camera data available?}
        V2 -- Yes --> V3[YOLO]
        V2 -- No --> V4{Timeout?}
        V4 -- No --> V2
        V3 --> V5{Detection?}
        V5 -- Yes --> V6[BBOX results]
        V6 --> V7[Median filter]
        V7 --> V8[QR detect]
    end
    subgraph CT [Control Thread]
        S([Start]) --> K{"Critical sensor check<br/>(IMU, gyro, etc.)"}
        K -- OK --> L[Loiter flight]
        L --> Q[Get QR code GNSS data]
        Q --> G2{GNSS data available?}
        G2 -- Yes --> R{Restricted zone check}
        G2 -- No --> G4{Timeout?}
        G4 -- No --> G2
        R -- Restricted --> EV[Evasion algorithm]
        R -- Safe --> AP["Initial approach<br/>(alignment and altitude)"]
        AP --> AL{"Aligned with target?<br/>Dive distance reached?"}
        AL -- Yes --> DV["Dive<br/>(GNSS to vision handover)"]
        KF["Kalman (cx, cy)<br/>Kalman (yaw, pitch)"] --> DV
        DV --> RP[Report to server]
        DV --> SF["Safety<br/>(h_future check)"]
        SF --> TH{Safe altitude threshold exceeded?}
        TH -- Yes --> PU[Pull-up]
        PU --> K
        K -- Not OK --> FS
        G4 -- Yes --> FS["FAILSAFE<br/>SOFT: GNSS, camera<br/>HARD: IMU, etc."]
        FS -- Hard --> LAND[Controlled landing]
    end
    V6 --> KF
    V8 --> KF
    V4 -- Yes --> FS
```
</details>

---

# Technologies

### Robotics & Simulation
* ROS 2
* Gazebo
* PX4
* MAVLink

### Computer Vision
* YOLOv11
* TensorRT-Optimized YOLO Inference
* OpenCV
* WeChat QR Code Detection

### Control & Estimation
* C++
* Python
* Kalman Filtering
* PID Control
* Sensor Fusion
* Predictive Guidance
* Feed-Forward Control
* Reinforcement Learning
---

# Results

* Fully autonomous target detection
* Robust predictive tracking
* Real-time interception guidance
* Multi-sensor localization
* PX4 integration
* Successfully passed the Critical Design Review (CDR) stage of the Teknofest Autonomous Combat UAV Competition.

---

## Competition Constraints

The simulation environment and autonomous flight system were developed in accordance with the **Teknofest Autonomous Combat UAV Competition** regulations.

The implementation follows the competition constraints, including:

* GNSS data limited to **1 Hz** update frequency
* Real-time autonomous operation under competition-defined sensor limitations
* Flight control and communication compatible with the official competition framework

These constraints were incorporated to ensure that the developed algorithms remain applicable to realistic competition scenarios.

---

# License

This repository is intended for research and educational purposes.

# Research Affiliation

This project is actively maintained and further developed as part of the KARAN UAV Team. Ongoing research focuses on autonomous aerial combat, predictive guidance, sensor fusion, and intelligent UAV systems.

## Support 

If you find this project interesting, consider giving it a ⭐ on GitHub.
