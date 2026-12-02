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

#### Specifications

The specifications below are carried forward from the Conceptual Design [6] and were approved by the team. Each one lists its origin (the reason for the limit) and how it will be verified. The team will update this list if bench or flight tests show that a value must change. 

<div align="center">

| # | Specification | Requirement (SHALL) | Origin/Reason | Verification |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Flight Battery Fail-Safe | The ArduPilot battery fail-safe SHALL trigger return-to-home at 3.5V/cell under load or 30% capacity remaining, and the drone SHALL land with at least 20% capacity remaining | Public safety (Ethics): S6; ArduPilot fail-safe [7] | Flight test with the threshold rased to trigger early |
| 2 | Mission Duration | The fully equipped system SHALL complete a test flight of at least 15 minutes and land with at least 20% flight battery remaining (S6) | S6 (customer requirement) | Flight test | 
| 3 | Payload Limit | The total payload mass SHALL not exceed the X4's 1500 g (3.3 lb) rating | C4; X4 rating [8] | Weight the full payload before first flight |
| 4 | Interference | With the motors at hover throttle, radar heart-rate error SHALL increase by no more than 5 bpm and microphone SNR SHALL drop by no more than 6 dB compared with motors off (C6) | C6; MIL-STD-461G [9] beyond project scope | Tethered motors-on vs. motors-off test |
| 5 | Battery Safety & LiPo Handling | Flight lithium batteries SHALL comply with IEC 62133-2 or UL 2054, meet UN 38.3 if shipped, be stored at about 3.8 V/cell, charged with a balance charger inside a LiPo-safe bag under supervision, and recycled at end of life (swollen, damaged, or below 80% capacity) | Industry standards; Safety and environment (Ethics) | Manufacturer certifications, inspection, and battery log |
| 6 | FCC Covered List | The drone and its UAS-critical components SHALL not be equipment on the FCC Covered List unless previously FCC-authorized or exempted through the Blue UAS Cleared List or an FCC Condition Approval | Federal regulation [5] | Inspection of the parts list |
| 7 | Semi-Autonomous Flight & Override | The system SHALL operate semi-autonomously using ArduPilot "Auto" and "Guided" modes for waypoint navigation, and the remote pilot SHALL be able to take manual control ("Loiter" or "Stabilize") or command Return-to-Launch (RTL) at any time. | C7 (semi-autonomous flight goal and human-in-the-loop ethics) | Bench and flight test verifying mode switching and RTL override |
| 8 | Environmental Flight Operation | The drone SHALL maintain stable flight and required obstacle-avoidance/navigation functions within its rated wind speed, low-visibility, and moisture-exposure limits. | S5 (project goal; disaster area weather conditions) | Controlled environmental/flight test within documented X4 limits [8] |

*Table 1: Drone subsystem specifications*

</div>

#### Constraints

The following constraints come from standards, physics, ethics, the platform, the other subsystems, and the Conceptual Design [6]: 
1. **Maximum Altitude (14 CFR §107.51 / C1):** The drone SHALL remain under 400 ft above ground level to maintain separation from manned aircraft [1][2]. 
   * **Implementation:** Enforced by a calibrated ArduPilot altitude limit. 
2. **Maximum Ground Speed (14 CFR §107.51 / C2):** The drone SHALL not exceed a ground speed of 87 knots (100 mph) [1][2].
   * **Implementation:** Naturally bounded by the Aurelia X4's physical top speed (~35 mph) [8]. 
3. **Maximum Takeoff Weight (14 CFR §107.3 / C4):** Total aircraft weight at takeoff, including payload and batteries, SHALL remain under 55 lbs [1][2]. 
   * **Implementation:** This is practically bounded by Specification 3's 1500 g payload limit. 
4. **Anti-Collision Lighting (14 CFR §107.29 / C3):** The drone SHALL be equipped with anti-collision lighting visible for at least 3 statute miles for night and civil twilight operations [1][2]. 
   * **Implementation:** Built into the X4's standard platform. 
5. **Visual Line of Sight (14 CFR §107.31):** The drone SHALL remain within visual line of sight of the remote pilot in command [1]. 
   * **Implementation:** Enforced by pilot judgement. 
6. **Airspace (14 CFR §107.41):** Flight testing in controlled airspace SHALL obtain prior FAA airspace authorization [1]. 
   * **Implementation:** Testing and demonstrations will be done in uncontrolled airspace. 
7. **Remote ID Compliance (14 CFR Part 89):** The drone SHALL comply with FAA Remote Identification requirements [3]. 
   * **Implementation:** Remote ID is built into the X4 and its serial number must be entered into Mission Planner software. 
8. **Operations Over People (14 CFR Part 107 Subpart D):** Operations over human beings SHALL meet Subpart D requirements, utilizing propeller guards or ducted fans with no exposed rotating parts that could lacerate human skin [4]. 
   * **Implementation:** Built into the X4's standard platform. 
9. **Power Bus Isolation (Configuration B):** The drone's flight battery SHALL power only flight-critical systems (propulsion motors, Pixhawk flight controller, GPS, LiDAR, and anti-collision lighting) and SHALL not supply power to payload electronics, sharing only a common ground and serial MAVLink telemetry link with the Jetson Nano. 
   * **Implementation:** Preliminary design and physical inspection. 
10. **Ethics:** The NSPE and IEEE codes require the team to hold public safety paramount and report test results honestly, including failures of the fail-safe and runtime tests [16][17]. 
    * **Implementation:** Ethics will always be a primary consideration in the design, testing, and operation of the triage system. A full list of the team's ethical considerations can be found in the conceptual design [6]. 

---

## IV. Proposed Solution

#### Airframe Architecture

The proposed solution utilizes the procured Aurelia X4 Standard open-source quad-rotor platform equipped with a Pixhawk flight controller running ArduPilot firmware. The airframe serves exclusively as a stabilized aerial transport platform operating independently of the triage sensing system. All components critical to flight, such as the four brushless propulsion motors with electronic speed controllers (ESCs), GPS navigation module, downward/forward LiDAR obstacle sensor, FAA-compliant anti-collision strobe lighting, and propeller guards, are powered directly by the X4's dedicated flight battery. 

#### Flight Control & Autonomy Integration 

Semi-autonomous mission execution is managed through ArduPilot Mission Planner on the Ground Command Station PC, which uploads predefined GPS search waypoints prior to takeoff. During operation, the Pixhawk executes waypoint navigation in ArduPilot “Auto” or “Guided” modes while utilizing integrated LiDAR distance measurements for obstacle avoidance and terrain-aware landing. To maintain continuous human-in-the-loop oversight (Specification 7), the remote pilot in command monitors telemetry and retains instantaneous manual override capabilities such as “Loiter,” “Stabilize,” or “Return-to-Launch (RTL)” via the RadioMaster TX16S 16-channel transmitter over a dedicated 2.4 GHz RF control link [8]. 

#### Structural Mounting

Because the mechanical design of the enclosures and telescoping sensor arm falls under the Mechanical Engineering (ME) senior design team, the Drone Subsystem establishes strict physical and electrical boundary conditions for airframe integration:
* **Payload Mounting Zones:** The NVIDIA Jetson Nano, 4S 1300 mAh payload battery, power regulation board, Intel AC8265 Wi-Fi module are housed inside weather-resistant (IPX4) 3D-printed PETG enclosures mounted centrally to the X4's underside payload rails [10]. The telescoping arm mounts to the forward underside of the payload frame to extend the Infineon 60 GHz radar, ReSpeaker 4-Mic Array, ELP 1080 USB Camera, and PUI speakers way from rotor and acoustic noise.
* **Center of Gravity & Vibration Isolation:** All ME-fabricated brackets must align the combined payload's center of gravity with the X4's vertical thrust axis to prevent asymmetric motor loading during wind gusts and hover while also incorporating vibration damping to protect sensor integrity.
* **Electrical Isolation (Configuration B):** No power is drawn from the X4's flight battery for payload operation. The only physical electrical connection across the drone-to-payload boundary is a serial UART (MAVLink) and common ground wire between the Pixhawk and Jetson Nano to relay payload low-battery alerts [10].

#### Payload Mass Budget & Margin Allocation 

To comply with the Aurelia X4 Standard's 1500 g (3.3 lb) maximum payload rating (Specification 3) and ensure a minimum 15-minute mission duration (Specification 2), total onboard mass is tracked across all EE and ME components. The mechanical team is allocated a weight ceiling to work within since they are still finalizing their housing and arm designs. 

<div align="center">

| Subsystem | Component Description | Budgeted Mass (g) |
| :--- | :--- | :--- |
| Signal Processing | NVIDIA Jetson Nano w/ heatsink | 280 | 
| Vital Sensing | Infineon Demo BGT60UTR11AIR + ADC | 80 |
| Human Detection | ELP-USBFHD04H-L21 | 30 | 
| Human Communication | ReSpeaker USB 4-Mic Array (UAC 1.0) | 70 |
| Human Communication | PUI AS05008MO-WP-HT, amplifier | 120 |
| Interfacing/Communications | Intel AC8265 Wireless NIC | 30 |
| Power | Ovonic 4S 1300mAh 100C LiPo, XT60 (2-pack, 1 flown) | 156 |
| Power | Pololu S18V20F12 12V regulator (Pololu #2577) | 7.5 |
| Power | Adafruit INA228 power monitor (#5832) | 3.3 |
| Power | 18 AWG inline ATC fuse holder 5-pack, incl. 5A fuses | 9 |
| Power | Amass XT60H connectors, 5 pairs | 7 |
| Power | uxcell 5.5x2.5mm 18AWG barrel plug pigtail | 8 |
| Power | BNTECHGO 18 AWG silicone wire, red/black 5 ft each | 6 |
| Power | Micro USB Cable, 5Pack 6ft | 60 |
| General Use | Zip Tie Pack | 0.5 |
| **Estimated EE Payload Subtotal** | | **867.3** |
| ME Components (Weight Ceiling) | Component Housings, Arm | **632.7** |
| **Payload Total** | | **1500** |

*Table 2: Mass budget and ME team weight ceiling for the full triage payload*

</div>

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
