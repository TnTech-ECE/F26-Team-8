# Subsystem Name
**Capstone I – Team 8**  
**Triage Drone**  

Author Name

---

## Table of Contents
* [I. Introduction](#i-introduction)
* [II. Function of the Subsystem](#ii-function-of-the-subsystem)
* [III. Specifications and Constraints](#iii-specifications-and-constraints)
* [IV. Proposed Solution](#iv-proposed-solution)
* [V. Interface with Other Subsystems](#v-interface-with-other-subsystems)
* [VI. Flowchart](#vi-flowchart)
* [VII. Schematics/Pinouts/3D Models](#vii-schematics-pinouts-3D-models)
  * [A. Electrical Schematics and Pinouts](#a-electrical-schematics-and-pinouts)
  * [B. Mechanical Integration and 3D CAD Models](#b-mechanical-integration-and-3d-cad-models)
* [VIII. BOM](#viii-bom)
* [IX. Analysis](#ix-analysis)
* [X. References](#x-references)

---

## I. Introduction
The Drone Subsystem is responsible for transporting, stabilizing, and providing flight control for the Triage Drone system and its onboard sensing, computing, and payload components. The system is comprised of an open-source multi-rotor aerial platform, the Aurelia X4 Standard, equipped with a Pixhawk flight controller running Ardupilot to manage flight maneuvers, telemetry, semi-autonomous navigation, and return-to-home safety functions while keeping flight power isolated from the triage payload. This document outlines the subsystem's operational role, specifications and constraints, proposed integration solution, subsystem interfaces, operational flow, mass budget, bill of materials, and engineering analysis.

---

## II. Function of the Subsystem
The Drone Subsystem serves as the aerial transport for the triage system, providing flight-stabilization and structural integrity for the design. Built on the Aurelia X4 Standard multi-rotor airframe with a Pixhawk flight controller running ArduPilot, it carries the triage payload into hazardous or hard-to-reach areas while keeping flight control and triage processing logically separated. 

#### Core Operational Functions

* **Pre-Flight Checks and Launch:** The drone remains grounded during mission setup, GPS lock verification, battery/RC link checks, and airframe/rotor inspection until commanded to launch. 
* **Semi-Autonomous Transit & Hover:** Executes semi-autonomous navigation through GPS waypoints with LiDAR obstacle avoidance and holds a stable hover near or over a target area for triaging operation while allowing immediate pilot override via the RadioMaster TX16S. 
* **Payload Carraige & Return-to-Home:** Transports the Electrical Engineering sensing/computing payload and Mechanical Engineering telescoping arm and enclosures within weight and flight-time limits, executing Return-to-Home functions and landing with battery reserve when mission tasks are complete or low flight battery / lost RC link triggers occur. 

#### System-Wide Integration

Although the Drone Subsystem does not command the triage system directly, it physically and operationally links the subsystems and their components together: the Aurelia X4 airframe hosts the Mechanical Engineering team's mounts and telescoping arm, carries an isolated triaging payload assembly that shares no power with the drone (only sharing a common ground and serial MAVLink telemetry link), and exchanges flight telemetry and control commands with the Ground Command Station. A full conceptual picture of this assembly is shown below; for an atomic view of the diagram, refer to the Conceptual Design document [6].

<div align="center">
 
![Drone Hardware Diagram](DetailedDesignPictures/DroneSubsystemPics/Drone1.png)\
*Figure 1: Full triage system hardware block diagram [6]*

</div>

---

## III. Specifications and Constraints


---

## IV. Proposed Solution


---

## V. Interface with Other Subsystems


---

## VI. Flowchart


---

## VII. Schematics/Pinouts/3D Models

### A. Electrical Schematics and Pinouts


### B. Mechanical Integration and 3D CAD Models


---

## VIII. BOM


---

## IX. Analysis


---

## X. References
