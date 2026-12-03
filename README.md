# PipeCrawler: Pipe & Sewer 3D Mapping System

[![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-blue.svg)](https://docs.ros.org/en/jazzy/)
[![Platform](https://img.shields.io/badge/Platform-Raspberry_Pi_5_%7C_Arduino-green.svg)]()


**PipeCrawler** is a robotic platform designed to traverse, inspect, and generate 3D spatial maps of municipal pipeline networks and underground sewer infrastructure. By combining multi-sensor odometry with RGB-D depth sensing, the system reconstructs internal pipe geometry to aid in structural inspection, blockage detection, and preventative maintenance.

---

## 🎯 Project Roadmap & Phases

- [x] **Phase 1: Benchtop Sensor Fusion & Odometry** — Integrating IMU and wheel encoders for drift-compensated pose estimation.
- [x] **Phase 2: Depth Sensing & Point Cloud Generation** — Real-time 3D spatial reconstruction in dry, controlled pipe environments.
- [ ] **Phase 3: City Water & Storm Drain Deployment** — Ruggedizing chassis traction for wet, low-friction municipal pipes.
- [ ] **Phase 4: Sewer Infrastructure Adaptation** — Environmental sealing (IP67+), corrosion resistance, and tether/wireless telemetry optimization for subterranean sewer networks.

---

## 🛠️ Hardware Architecture

The platform separates high-level spatial processing from real-time motor control:

* **Compute:** Raspberry Pi 5 (running Ubuntu 24.04 & ROS 2 Jazzy)
* **Microcontroller:** Arduino (real-time PWM motor control and quadrature encoder polling)
* **3D Vision / Depth:** Orbbec Astra Mini Pro RGB-D Camera
* **Inertial Measurement:** Bosch BNO055 9-DOF Absolute Orientation IMU
* **Odometry:** Hall-effect / optical rotary wheel encoders
* **Chassis & Drivetrain:** Modified frame with 5000 series Builda motors
---

## 💻 Software Stack

* **Middleware:** ROS 2 Jazzy Jalisco
* **Visualization & Debugging:** RViz2 and Foxglove Studio
* **Languages:** C++, Python, Arduino C

## Images 
<img width="530" height="509" alt="image" src="https://github.com/user-attachments/assets/e0e2c1f2-0f10-46f2-84f8-eae1930cf63f" />

<img width="1279" height="395" alt="image" src="https://github.com/user-attachments/assets/c8f001ad-a785-4796-81ee-6c71a9d7cdd7" />

<img width="1466" height="854" alt="image" src="https://github.com/user-attachments/assets/c6e8644b-7b6a-4993-b0d8-873b285150f5" />

<img width="676" height="628" alt="image" src="https://github.com/user-attachments/assets/e7ca3813-c6f0-4da8-a335-e5847615fbdf" />

### [Download Process](/Docs/README.md)

<div align="center">

# PipeCrawler: Pipe & Sewer 3D Mapping System

[![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white)](https://docs.ros.org/en/jazzy/)
[![Platform](https://img.shields.io/badge/Platform-Raspberry_Pi_5_%7C_Arduino-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)]()
[![Languages](https://img.shields.io/badge/Code-C++_%7C_Python-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)]()
[![Visualization](https://img.shields.io/badge/Viz-RViz2_%7C_Foxglove-6F42C1?style=for-the-badge)]()

**Autonomous robotic platform for traversing, inspecting, and generating real-time 3D spatial reconstructions of municipal pipeline networks and underground sewer infrastructure.**

[Documentation & Setup](/Docs/README.md) • [Hardware Architecture](#%EF%B8%8F-hardware-architecture) • [System Gallery](#-system--mapping-gallery)

</div>

---

## 📖 Overview

**PipeCrawler** combines multi-sensor dead reckoning with RGB-D depth sensing to reconstruct internal pipe geometry in GPS-denied subterranean environments. By fusing high-frequency inertial and wheel odometry with 3D point cloud generation, the system enables structural inspection, blockage detection, and preventative municipal maintenance.

---

## 🎯 Project Roadmap

- [x] **Phase 1: Benchtop Sensor Fusion & Odometry** — Integrated 9-DOF IMU and quadrature wheel encoders for drift-compensated 3D pose estimation.
- [x] **Phase 2: Depth Sensing & Point Cloud Generation** — Achieved real-time 3D spatial reconstruction and visualization in dry, controlled pipe environments.
- [ ] **Phase 3: City Water & Storm Drain Deployment** — Ruggedizing chassis traction and wheel geometry for wet, low-friction municipal pipes.
- [ ] **Phase 4: Sewer Infrastructure Adaptation** — Environmental sealing (IP67+), corrosion resistance, and tether/wireless telemetry optimization for subterranean sewer networks.

---

## 🛠️ Hardware Architecture

The platform decouples high-level spatial mapping and ROS 2 node execution from deterministic, real-time motor control:

| Subsystem | Component | Role |
| :--- | :--- | :--- |
| **Compute** | Raspberry Pi 5 (Ubuntu 24.04) | Runs ROS 2 Jazzy, RGB-D point cloud processing, and sensor fusion |
| **Microcontroller** | Arduino | Real-time PWM motor control and hardware quadrature encoder polling |
| **3D Vision / Depth** | Orbbec Astra Mini Pro | Captures aligned RGB and depth streams for 3D pipe reconstruction |
| **Inertial Measurement** | Bosch BNO055 (9-DOF) | Provides absolute orientation and angular velocity for drift compensation |
| **Odometry** | Hall-Effect / Optical Encoders | Tracks wheel rotation for linear displacement estimation |
| **Drivetrain** | Modified Chassis + 5000 Series goBILDA Motors | High-torque drive system engineered for confined pipe traversal |

---

## 💻 Software Stack

* **Middleware:** ROS 2 Jazzy Jalisco
* **Visualization & Telemetry:** RViz2, Foxglove Studio
* **Languages:** C++, Python, Arduino C/C++

---

## 📸 System & Mapping Gallery

<div align="center">

<table>
  <tr>
    <th align="center" width="50%">3D Spatial Plot</th>
    <th align="center" width="50%">Ramp Trajectory Map</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/c6e8644b-7b6a-4993-b0d8-873b285150f5" alt="3D Spatial Plot" width="100%"/>
      <br />
      <sub><b>3D Odometry & Trajectory Plot</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="<img width="1279" height="686" alt="image" src="https://github.com/user-attachments/assets/7484a8ae-64b2-4956-a56c-81fdc052c2c6" />
![Uploading image.png…]()
" alt="Ramp Trajectory Overlay" width="100%"/>
      <br />
      <sub><b>Outdoor Ramp Calibration & Odometry Overlay</b></sub>
    </td>
  </tr>
  <tr>
    <th align="center" width="50%">3D Pipe Reconstruction</th>
    <th align="center" width="50%">Physical Pipe Exterior</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/e7ca3813-c6f0-4da8-a335-e5847615fbdf" alt="3D Pipe Reconstruction" width="100%"/>
      <br />
      <sub><b>Internal Pipe 3D Point Cloud Reconstruction</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/e0e2c1f2-0f10-46f2-84f8-eae1930cf63f" alt="Outside of the Pipe" width="100%"/>
      <br />
      <sub><b>Exterior View of Pipe Testbed</b></sub>
    </td>
  </tr>
</table>

</div>

---

## 📂 Documentation

For wiring schematics, ROS 2 launch instructions, and calibration steps, see the **[Full Setup & Process Guide](/Docs/README.md)**.
