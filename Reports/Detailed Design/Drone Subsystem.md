# Drone Subsystem
**Capstone I – Team 8**  
**Triage Drone**  

Ryan Lee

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

*Table 1: Drone Subsystem specifications*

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

*Table 2: Mass budget and ME team weight ceiling for the full triage payload*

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

</div>










---

## V. Interface with Other Subsystems

The Drone Subsystem operates as a standalone aerial transport and flight-control platform rather than commanding the triage payload sensors directly. Despite lacking explicit interfaces with most of the other triage subsystems, it still maintains defined electrical, telemetry, and mechanical interfaces with neighboring subsystems and external equipment so that flight navigation, safety fail-safes, and physical integration remain coordinated [10][11][12]. 

<div align="center">

*Table 3: Drone Subsystem interfacing*

| Interface | Connected Subsystems | Type | Direction | Protocol/Standard | Description | 
| :--- | :--- | :--- | :--- | :--- | :--- |
| Flight Controller & RC Link | Interfacing, Communications | Embedded Controller | Bidirectional | MAVLink/Internal Bus, Proprietary RF | Transmits flight telemetry (GPS, battery status) and receives manual flight control or mode-override commands. |
| Payload Telemetry & Ground Reference | Power & Circuitry Design, Interfacing, Communications | Serial Data, Common Ground | Bidirectional (Data), Shared Reference (GND) | UART MAVLink (TX, RX, GND) | Flight battery power is not shared with payload. Common GND and UART link allow for low-battery warning communication. |
| Power Distribution | Power & Circuitry Design | DC Power | Input | Dedicated Flight Battery Bus | X4 battery supplies power strictly to the drone platform (motors, GPS, etc.). |
| Mechanical Mounting & Payload Boundary | Housings and Telescoping Arm (ME Team) | Mechanical / Structural | N/A | Mechanical Fasteners / PETG Mounts | Provides physical attachment points for payload devices, enclosures, and the telescoping arm. |

</div>

Two vital integration rules remain significant between the Drone Subsystem and Power and Circuitry Design Subsystem [10]: 
* **No Power Shared Across the Flight-to-Payload Boundary:** Per Configuration B, the flight battery only powers flight-critical hardware; payload components run off a dedicated 4S external payload battery.
* **Ground & UART Tie-In:** A serial UART connection is maintained between the Pixhawk and Jetson Nano, sharing a common ground without back-feeding regulated rail voltage across mismatched battery domains. This ensures that power fail-safes and low-battery protocols remain fortified across the drone and payload platforms. 










---

## VI. Flowchart

The operational flowchart from the conceptual design [6] has been modified to better clarify the operation of the system, pictured below. During normal mission execution, the flight controller initializes the mission plan, verifies GPS lock and pre-flight health (including battery status), holds a stable hover for victim assessment, and executes the Return-to-Home landing sequence, shutting off before the next mission initialization. Throughout all active flight stages (which are indicated by the shaded boxes), ArduPilot continuously monitors flight battery status and RC link integrity in the background while the Jetson Nano monitors the payload battery. Here, "Flight battery low" is defined per Specification 1 as a flight battery voltage of ≤ 3.5 V/cell under load or ≤ 30% remaining capacity. If either low battery or RC link loss occurs during any of the monitored flight stages, the flight controller immediately aborts the active task and triggers the automated Return-to-Home protocol to ensure a safe landing with at least a 20% battery reserve. An independent power fail-safe for the payload, governed by the Jetson Nano, is detailed in the Power and Circuitry Design Subsystem [10]; this power fail-safe does not trigger a Return-to-Home protocol and is therefore not considered in the operational flow of the Drone Subsystem. 

<div align="center">
 
![Drone operational flowchart](DetailedDesignPictures/DroneSubsystemPics/Drone2.png)\
*Figure 2: Drone Subsystem operational flowchart*

</div>










---

## VII. Schematics/Pinouts/3D Models

### A. Electrical Schematics and Pinouts

The Drone Subsystem operates on an isolated flight battery (Configuration B) and does not electrically interface with the triage system, so no custom power distribution schematics or sensor-level pinouts reside within this subsystem. The sole electrical interface across the drone-to-payload boundary is the serial UART (MAVLink) and common ground connection between the Pixhawk flight controller and the NVIDIA Jetson Nano; complete wiring diagrams and pin assignments for this connection are documented in the Power and Circuitry Subsystem design document [10]. 

### B. Mechanical Integration and 3D CAD Models

Physical integration of the payload enclosures and extendable arm onto the X4 airframe is modeled by the Mechanical Engineering team in SolidWorks. The renders below illustrate possible arm designs, a provisional tip for holding triage sensors, and a model of the drone for eventual models with all of the housings and arm attached. Note that these are tentative designs, and that details will likely change as the project's scope is finalized [18]. 

#### Aurelia X4 Drone Model

Below is a two-view CAD model that has been prepared for eventual model assembly. The payload housing and extendable arm are to be mounted beneath the X4 on the chassis rails while maintaining clearance from the landing props and propeller arcs. Due to time constraints, the full assembly model that includes the payload, housings, and arm has not yet been fully formulated.

<div align="center">
 
![Drone 3D Model](DetailedDesignPictures/DroneSubsystemPics/Drone3.png)\
*Figure 3: Two-view Aurelia X4 Standard CAD model*

</div>

#### Arm Tip for Triage Sensors

The model photos below show a conceptual arm tip for holding the triage sensors that favor extension from the main body. The microphone has extra shielding to protect it from harsh wind and rotor acoustics. This model is slightly outdated: the radar needs to extend further from the microphone shielding to prevent the shielding from blocking it, and the speakers need to be updated to match the new sensor suite.

<div align="center">
 
![Arm Tip view 1](DetailedDesignPictures/DroneSubsystemPics/Drone4.png)\
*Figure 4: Extendable arm tip, view 1*

</div>

<div align="center">
 
![Arm Tip view 2](DetailedDesignPictures/DroneSubsystemPics/Drone5.png)\
*Figure 5: Extendable arm tip, view 2*

</div>

#### Possible Arm Design

There are currently two potential arm designs being considered: 
* The first arm design utilizes a rollable composite boom design that can extend and retract the arm, powered by an electric motor. The boom is like a loaded spring in the spool and becomes rigid when extended. This arm's buckling and coilability factors are still undergoing experimental verification, but this is the current favored option for its compact nature and hollow interior, allowing for internal wiring management down the arm.

<div align="center">
 
![Boom Arm Spool](DetailedDesignPictures/DroneSubsystemPics/Drone6.png)\
*Figure 6: Rollable boom arm spool*

</div>

<div align="center">
 
![Boom Arm Design](DetailedDesignPictures/DroneSubsystemPics/Drone7.png)\
*Figure 7: Rollable boom arm design*

</div>

* The second arm design employs a common telescoping rod screwed into a base plate mounted to the bottom of the drone. The rod would extend to a length of 1 meter and condenses to 20 cm. Gravity would pull down the arm upon a release input so that the system would only have to engage a servo to pull the arm back up. This arm is less favorable since it doesn't have an inherent method to pack wiring into the arm.

</div>

<div align="center">
 
![Telescoping Arm](DetailedDesignPictures/DroneSubsystemPics/Drone8.png)\
*Figure 8: Telescoping rod-based arm*

</div>










---

## VIII. BOM

The Bill of Material (BOM) below accounts for all hardware components within the Drone Subsystem boundary. The Aurelia X4 Standard airframe, Pixhawk flight controller, integrated GPS/LiDAR sensors, and RadioMaster TX16S transmitter were procured prior to Team 8's work on the project and thus incur no new procurement costs ($0.00). Structural housings, mounting brackets, and the telescoping arm are funded and tracked separately under the Mechanical Engineering senior design team's budget, while all payload electronics and power distribution components are accounted for in their respective ECE subsystem BOMs. The sole direct purchase required for this subsystem is an upgraded high-capacity battery for the RadioMaster TX16S ground control transmitter to support extended testing and flight operations. 

<div align="center">

*Table 4: Drone Subsystem BOM*

| Component/Item | Manufacturer | Part # | Distributer | Distributer Part # | Quantity | Cost | URL |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RadioMaster TX16S 5000 mAh Transmitter Battery | RadioMaster | 736952011619 | Amazon | B0B7NV1D55 | 1 | $25.99 | [Link](https://www.amazon.com/RADIOMASTER-TX16S-5000Mah-Li-ion-Battery/dp/B0B7NV1D55/ref=sr_1_2?dib=eyJ2IjoiMSJ9.cDAT-ckSsSb1P8xlycNxu7uIXq3I5lejKDPrhFhm4yXiOtsDC1mJ6vXgma2roFu1wYPHRS6DW20Bnatc_OdpIk0rPTydYZOqmLBL_Dr3tebz2xlXFdyD0ZwFX_FHEL_-7zs5juq8F8SFs3sceaJfipMPogA8VxbCt9P46gLCXXv_v20QIGys8z86CskQWWld1kzrMPgIP6bQMqwLMHgwjXcFge9wFoGw8HVNO-EH0WSUPg4N3LzlO-xK1dYla9Hyi9PdJT-dPnLUDEc3QJoZtw_5B3_q12hMZVpjEjJxje8.l8FVozdpTlW19RwOoe2lxsOGRiITnpGdMLts5Nb_4hA&dib_tag=se&keywords=radiomaster+boxer+battery&qid=1794534049&sr=8-2) |
| Aurelia X4 Standard Airframe (incl. Pixhawk, GPS, LiDAR, Anti-Collision Lighting, Prop Guards) | Aurelia Aerospace | X4 Standard | N/A | N/A | 1 | $0.00 | N/A |
| RadioMaster TX16S 16-Channel Transmitter | RadioMaster | TX16S | N/A | N/A | 1 | $0.00 | N/A | 
| Subsystem Total | | | | | | $25.99 | |

</div>










---

## IX. Analysis

This section proves through quantitative checks, fail-safe logic, architectural reasoning, and clear design boundaries that the chosen system architecture satisfies the specifications and constraints of the Triage Drone without jeopardizing safety or mission assurance. It also identifies items that still require further design or testing. 

#### Payload Mass & Airframe Capacity Analysis 

The Aurelia X4 Standard has a manufacture-rated maximum payload of 1500 g (3.3 lbs) and remains well below the FAA Part 107 maximum takeoff weight ceiling of 55 lbs (roughly 24,947 g). As established in the Mass Budget (Section IV), the complete Electrical Engineering (EE) team's electronic and external power payload accounts for 867.3 g, leaving 632.7 g allocated to the Mechanical Engineering (ME) team for the telescoping arm, potential motors, and IPX4 PETG housings: 

Maintaining total added mass at or below 1500 g keeps motor throttle within the nominal scope of the X4's airframe, preserving thrust margin for station-keeping over a victim, wind gusts, and climb maneuvers. The ME team's mounts and telescoping arm can also shift mass away from the geometric center of the airframe; finalized designs must align the combined payload's center of gravity with the quad-rotor's vertical thrust axis to prevent asymmetric motor saturation and uneven battery discharge [10]. 

#### Flight Endurance & Power Isolation Analysis (Configuration B) 

A critical design decision that the Drone Subsystem and the Power and Circuitry Design Subsystem share is electrically isolating the flight platform from the triage payload (Configuration B). Under the initial shared battery concept (Configuration A), the payload's draw would directly deplete the flight battery while exposing the Jetson Nano to motor-induced voltage sag during takeoff and wind corrections [10]. 

By powering the payload from a dedicated 156 g Ovonic 4S 1300 mAh LiPo, the X4's flight battery supplies energy exclusively to the propulsion motors, Pixhawk flight controller, GPS, LiDAR, and anti-collision lighting. While the added battery mass slightly increases hover thrust compared to a shared battery setup, isolating the two buses eliminates payload-induced flight battery drain and guarantees that the payload cannot trigger premature brownout. To ensure compliance with the 15-minute mission duration and 20% landing reserve (Specification 2), flight endurance will be verified empirically during tethered and full-payload flight tests [10]. 

#### Electromagnetic & Acoustic Interference Analysis 

Operating the 60 GHz Doppler radar and 4-microphone array aboard the X4's multi-rotor airframe introduces two primary interference mechanisms: electrical noise from the brushless motors and electronic speed controllers (ESCs), and high-amplitude rotor acoustic noise. To address this issue, the team must address multiple issues: 

* **Electrical Isolation:** Separating the flight and payload power buses and sharing only a single serial UART ground blocks high-current ESC switching transients from coupling directly into the radar and audio supply rails [10].
* **Spatial Separation/Component Shielding:** Mounting the radar and ReSpeaker array on the ME team's extendable arm and providing shielding for the components increases physical separation from the motors and their associated wash.
* **Verification Strategy:** Rather than pursuing full MIL-STD-461G chamber testing (which is beyond the scope of this project), the subsystem's performance will be validated via a motors-on versus motors-off test (Specification 4), verifying that radar heart-rate error increases by ≤ 5 bpm and microphone SNR drops by ≤ 6 dB.

For further information regarding this interference, refer to the Power and Circuitry Design Subsystem [10], the Vital Sensing Subsystem [13], and the Human Communication Subsystem [14]. Filtering techniques to reduce noise by non-physical means are further detailed in the Signal Processing Subsystem [15]. 

#### Fail-Safe, Safety, and Risk Mitigation Analysis 

A mid-mission malfunction in a disaster zone could delay casualty assessment or endanger victims and ground responders. The Drone Subsystem mitigates operation risks through layered hardware and firmware protections: 
* **Low-Battery & Lost-Link Fail-Safes:** ArduPilot continuously monitors flight battery voltage and RC link integrity. If the flight battery drops to 3.5 V/cell under load (or 30% remaining capacity), or if the RadioMaster TX16S control link is lost, the Pixhawk automatically initiates Return-to-Home (RTH) with sufficient energy margin to land with at least 20% reserve (Specification 1) [8]. Independently, the Jetson Nano monitors the payload battery and transmits a MAVLink warning to the operator at 14.0 V (3.5 V/cell) before executing a safe shutdown at 13.2 V [10].
* **GPS Degradation & Human-in-the-Loop Override:** If GPS lock is degraded near structures or debris, ArduPilot transitions to a "hold" behavior while the remote pilot retains instantaneous manual override via the RadioMaster TX16S (Specification 7) [8].
* **Physical & Environmental Protection:** Propeller guards mitigate laceration hazards during low-altitude hovering near victims (Constraint 8), anti-collision strobes ensure 3 statute mile visibility in low light (Constraint 4), and documented wind/moisture limits prevent deployment beyond tested operating conditions (Specification 8) [1][2][4].

#### Inter-Team Division of Responsibilities

Because the Drone Subsystem bridges electrical avionics and mechanical airframe integration, responsibilities are divided between the Electrical Engineering and Mechanical Engineering teams: 
* **Electrical Engineering Team:**
   * Flight controller configuration and ArduPilot waypoint/fail-safe tuning (Mission Planner)
   * RadioMaster TX16S binding and pilot-in-command flight operations
   * Pixhawk-to-Jetson serial MAVLink integration
   * FAA Part 107 / Remote ID / FCC Covered List compliance verification
   * Tethered/full-payload flight testing
* **Mechanical Engineering Team:**
   * SolidWorks CAD modeling of the integrated airframe
   * Structural design and 3D-printing of IPX4 PETG enclosures and mounting brackets
   * Mechanical design and actuation of the telescoping sensor arm
   * Center-of-gravity balancing within the 632.7 g mass allocation
 
#### Final Specification & Constraint Implementations 

<div align="center">

*Table 5: Analysis and verification of specifications*

| Specification | Analysis Result | Status |
| :--- | :--- | :--- |
| 1. Flight Battery Fail-Safe | No change to ArduPilot fail-safe; the Jetson fail-safe occurs independently and does not trigger Return-to-Home function | Verify by flight test |
| 2. Mission Duration | Separation of drone and payload battery fortifies this metric via Configuration B [10] | Verify by flight test |
| 3. Payload Limit | Mass budget has been distributed between the teams; true analysis cannot be completed until designs are finalized by both teams | Met by Mass Budget |
| 4. Interference | Addressed by mechanical and software design across various subsystems | Verify by motors-on/off test |
| 5. Battery Safety & LiPo Handling | Addressed by Power and Circuitry Design Subsystem [10] | Verify by inspection and battery log |
| 6. FCC Covered List | Drone and payload components are not on the FCC Covered List | Verify by inspection |
| 7. Semi-Autonomous Flight & Override | Configured in ArduPilot software and RadioMaster TX16S hardware | Verify by flight test |
| 8. Environmental Flight Operation | Drone has built-in rotor & motor protection, collision lighting, LiDAR obstacle detection, and ESCs [8] | Verify by flight test |

</div>

<div align="center">

*Table 6: Analysis and verification of constraints*

| Constraint | Analysis Result | Status |
| :--- | :--- | :--- |
| 1. Maximum Altitude | No inherent ArduPilot restrictions; can be programmed | Enforce in ArduPilot |
| 2. Maximum Ground Speed | X4 cannot exceed 56 km/h, or 34.8 mph; far below 100 mph threshold | Addressed by X4's physical limitations |
| 3. Maximum Takeoff Weight | Before payload additions, the total weight of the UAV is 8.18 lbs (including standard battery). The maximum takeoff weight is 11.49 lbs (with payload), far below 55 lbs threshold | Bottlenecked by Mass Budget |
| 4. Anti-Collision Lighting | Anti-collision lighting is installed on the drone with allocated power | Built into X4's platform |
| 5. Visual Line of Sight | Any feasible software limitations are unable to be incorporated (cameras, infrared) in this design; this will rely on the integrity of the pilot | Enforced by pilot judgement |
| 6. Airspace | The team has already been instructed to fly the drone only at Shipley Farm, which is uncontrolled airspace | Test only at approved locations (Shipley Farm) |
| 7. Remote ID Compliance | A remote ID module is already built into the drone; ground control stations such as Mission Planner software require a remote ID serial number to be entered for use | Built into X4's platform and bottlenecked by Mission Planner verification |
| 8. Operations Over People | Propeller guards are built into the drone's standard model | Built into X4's platform |
| 9. Power Bus Isolation | The Power and Circuitry Subsystem already details this isolation per Configuration B [10]. Physical connections will be verified before operation | Verified in preliminary design; Verify by inspection |
| 10. Ethics | Will be held paramount during all tests and operations; full ethical considerations reference the conceptual design and build upon the NSPE and IEEE codes of ethics [6][16][17] | Ongoing verification throughout project |

</div>

#### Remaining Items and Ethics 

The calculations and analysis listed above show that the Drone Subsystem meets design specifications and considerations on the EE team's part and communicates the responsibilities assigned to the ME team concerning weight and center of gravity. Calculations regarding the responsibilities considered above but assigned to other subsystems can be found in their respective design documents. The remaining items assigned to this subsystem, such as mission duration, finalized payload distribution, and mission software limits, depend on hardware tests and will be reported honestly, including any failures, as required by the NSPE and IEEE codes of ethics [16][17]. 










---

## X. References

[1] Federal Aviation Administration. (n.d.). Small Unmanned Aircraft System (sUAS). 

[2] Electronic Code of Federal Regulations, "14 CFR §107.51 Operating limitations for small unmanned aircraft." Available: [eCFR](https://www.ecfr.gov/current/title-14/chapter-I/subchapter-F/part-107/subpart-B/section-107.51?utm). 

[3] National Society of Professional Engineers, *NSPE Code of Ethics for Engineers*. 

[4] IEEE, *IEEE Code of Ethics*, IEEE Policies, Section 7.8. 

[5] Federal Communications Commission (FCC), "List of Equipment and Services Covered by Section 2 of the Secure Networks Act," Mar. 09, 2021. <https://www.fcc.gov/supplychain/coveredlist> 

[6] R. Lee, A. Wolden, W. LaRue, B. Price, and S. Delgado, “Conceptual Design: Triage Drone,” Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[7] ArduPilot Dev Team, “Battery Failsafe,” ArduPilot Copter documentation. <https://ardupilot.org/copter/docs/failsafe-battery.html> 

[8] Aurelia Aerospace, Aurelia X4 User Manual, Rev. 5, 2026. 

[9] U.S. Department of Defense, MIL-STD-461G: Requirements for the Control of Electromagnetic Interference Characteristics of Subsystems and Equipment, 2015. 

[10] B. Price, R. Lee, "Power and Circuitry Design Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[11] A. Wolden, "Communications Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[12] A. Wolden, "Interfacing Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[13] W. LaRue, "Vital Sensing Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[14] S. Delgado, "Human Communication Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[15] W. LaRue, "Signal Processing Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026. 

[16] National Society of Professional Engineers, NSPE Code of Ethics for Engineers. 

[17] IEEE, IEEE Code of Ethics, IEEE Policies, Section 7.8. 

[18] T. Gersman, E. Fox, D. Goldsmith, W. Reynolds, "Triage Drone Presentation II," Tennessee Technological University, Nov. 2026.
