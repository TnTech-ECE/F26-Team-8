# Interfacing Subsystem
**Capstone I – Team 8**  
**Triage Drone**  

Allison Wolden

---

## Table of Contents
* [I. Introduction](#i-introduction)
* [II. Function of the Subsystem](#ii-function-of-the-subsystem)
* [III. Specifications and Constraints](#iii-specifications-and-constraints)
* [IV. Proposed Solution](#iv-proposed-solution)
* [V. Interface with Other Subsystems](#v-interface-with-other-subsystems)
* [VI. Flowchart](#vi-flowchart)
* [VII. Schematics and Pinouts](#vii-schematics-and-pinouts)
* [VIII. BOM](#viii-BOM)
* [IX. Analysis](#ix-analysis)
* [X. References](#x-references) 



## I. Introduction

The interfacing subsystem defines how all electronic components within our design are connected, powered, and linked to the control center. The system contains the Jetson Nano, an Infineon BGT60UTR11AIP 60 GHz radar, a ReSpeaker USB 4-Mic Array, an ELP- USBFHD04H-L21 USB camera, two PUI Audio AS05008MO-WP-HT speakers [1] driven by a TPA3110 amplifier board, an Intel AC8265 Wi-Fi module, a 4S 1300 mAh external payload battery with a 12 V regulator, and the laptop-based PC control system. The radar, microphone, camera, and speakers are carried on the telescoping arm designed by the Mechanical Engineering (ME) team; this subsystem supplies the cabling and control connection to that arm. This is subject to change based on the ME teams final design.

This subsystem makes sure every component is electrically and logically compatible with the Jetson Nano, and that the processed results reach the operator wirelessly. The design was shaped by the payload mass limit, HIPAA privacy requirements, and the IEEE 802.11 standard [2][5].



## II. Function of the Subsystem

The interfacing subsystem details the relationship between every component used in the team's design. The radar, microphone, and camera transmit data to the Jetson nano, where it is processes locally [6]. The Jetson nano may also drive a servo which will raise the mechanical arm depending on the ME team's design. The arm design will be finalized next semester in Capstone II.

The processed data is then sent from the Jettson nano to the PC control system through Wi-fi over a TCP connection [3]. Before transmitting the collected data, the Jetson nano checks for a Wi-fi connection. If there is no connection found, it will wait and recheck every 5 seconds. Once there is a connection found, the processed data is transmitted to the remote PC control system and displayed on screen. The audio to the microphone travel the opposite direction to the speakers [8]. The PC control system runs the triage user interface displaying heart and respiratory rate and camera feed as well as using Ardupilot to preprogram the drone flight path. Manual operation of the drone through the RadioMaster TX16s transmitter falls outside of this subsystem. All components are powered by the external 1300 mAh battery through the buckboost converter.

The user interface currently shows the heart and respiratory rate output on the PC control system. The camera feed and potentially telemetry data will be added in during Capstone II.

**Operational Functions**

- **Data Collection:** The radar collects both heart and respiratory rate data. The microphone will collect the victim's statements if they are able to communicate. The camera allows us to see where the drone is going, as well as the specific location of the victim and their facial expressions. This is then processed locally on the Jetson Nano and transmitted via TCP to the PC control system.
- **Data Transmission:** The data collected by the radar, microphone, and camera is sent through a Wi-Fi connection to the PC control system. The data received by the speakers outputs the message from the PC control system. This allows for communication between the victim and the control center.
- **Component compatibility:** Every component within the interfacing subsystem must be compatible with the Jetson Nano. If the components are not compatible with the Jetson Nano then the design will not be executable.




## III. Specifications and Constraints

### Specifications

The following specifications originate from the Conceptual Design [2] and were approved by the team. Each specification lists the reason and the plan for verification. This will be updated in the event of a change in design during Capstone II. 

<div align="center">

*Table 1: Interfacing Subsystem specifications*

| # | Specification | Requirement (SHALL) | Origin / Reason | Verification |
|---|---|---|---|---|
| 1 | Data Display | This subsystem SHALL display data from the signal processing subsystem on a laptop screen. | S2, S3 (vitals and facial-expression results must reach the operator); C7 (operator verifies readings) | Values shown on laptop match Jetson Nano output |
| 2 | Wireless Hardware | This subsystem SHALL use the wireless communication of an aftermarket Wi-Fi adapter. | C5 (encrypted IEEE 802.11 link); S4 | Test link |
| 3 | Flight Control | This subsystem SHALL use the handheld TX16s transmitter and ArduPilot on a personal laptop to connect, control, and program the drone. | S7 (restricted access); C7 | Check bind link before flight and wireless connection of drone and teams system. |
| 4 | System Results | This system SHALL collect and display triage results through wireless connection. | S2, S4; C5 | Flight test where live vitals and other sensors are operable and correctly displayed on laptop. |

</div>

### Constraints

1. **Encrypted wireless link (C5, IEEE 802.11):** Control and data transmission SHALL use an encrypted IEEE 802.11 link [9].
   - Implementation: WPA2/WPA3 security on the Wi-Fi network; the AC8265 supports integrated network security [2].
 
2. **No stored health data (C8, HIPAA):** The drone SHALL NOT store health information or associate it with an individual [10].
   - Implementation: All processing is live. Data is held in volatile memory only and cleared when the session ends.
 
3. **Payload mass:** All interfacing hardware SHALL be within the payload limit of 1500g [5][12].
   - Implementation: lightweight M.2 module, short USB cables, and zip-tie routing (Table 3).
 
4. **Power Bus Isolation (Configuration B):** The drone's flight battery SHALL power only flight-critical systems (propulsion motors, Pixhawk flight controller, GPS, LiDAR, and anti-collision lighting) and SHALL NOT supply power to payload electronics, sharing only a common ground and serial MAVLink telemetry link with the Jetson Nano [5].
   - Implementation: Preliminary design and physical inspection.
 
5. **Frequency coexistence:** The TX16S control link operates at 2.4 GHz [5], so the payload Wi-Fi link SHALL be configured for 5 GHz (IEEE 802.11ac) to avoid interfering with flight control.
   - Implementation: Properly configure external Wi-Fi module to not interfere with the flight controller.
 
6. **Control Center (C7):** Readings SHALL be displayed with confidence/quality indicators. The operator, not the drone, SHALL make the triage decision [2].
   - Implementation: User interface displaying heart/respiratory rate and camera feed. Allowing the operator to perform the triage.
 
7. **Ethics:** The NSPE and IEEE codes require public safety to be held paramount and test results, including failures, to be reported honestly [11][12].
   - Implementation: Ethics are a primary consideration in the design, testing, and operation of the triage system. For a full list of the team ethical considerations refer to the conceptual design [2].
 
## IV. Proposed Solution
 
### Architecture

The proposed solution includes all sensors, Wi-Fi modules, power system components, etc. needed to successfully execute our design. The Jetson nano is connected to all sensors through USB-A cables. The Wi-Fi module is mounted onto the nano itself and sits in the M.2 slot. A 12V regulator connected to the external 1300 mAh battery is responsible for powering the whole system as the team decided to not tap into the drones power supply. Below are the following components for the interfacing subsystem.

- **Radar (Infineon BGT60UTR11AIP + baseboard):** micro-USB to USB-A. Chosen for low power, small size, and low cost [2].
- **Microphone (ReSpeaker USB 4-Mic Array, UAC 1.0):** USB audio class device, compatible with the Jetson Nano without extra drivers [2].
- **Camera (ELP-USBFHD04H-L21):** USB camera, used for victim detection, facial expression analysis, and the operator video view.
- **Speakers (2× PUI AS05008MO-WP-HT) and TPA3110 amplifier:** The amplifier boosts the Jetson's audio so the voice can be heard over rotor noise [1]. It accepts 8–26 V and is powered directly from the 12 V rail.
- **Wi-Fi (Intel AC8265 Wireless NIC):** M.2 (NGFF) module with two external antennas, supporting 2.4 GHz and 5 GHz. Chosen over the Edimax N150 for greater range and speed [2].
- **Mechanical Arm:** The Jetson Nano can command a servo to raise the telescoping arm if the telescoping arm is used. The arm interface will be finalized when the ME team finalizes their design.
 
### Wireless Link and Software

The Jetson Nano runs a program that checks for Wi-Fi connection, waits 5 seconds and rechecks if no connection is found, and transmits live readings of a person's vitals and live camera feed using TCP. The laptop program receives the streams, displays heart rate, respiratory rate, waveforms, signal quality, and camera video, and sends operator audio back. The laptop hosts the secured network that the Jetson Nano joins [3]. When disconnected, nothing is saved or stored locally. All data is discarded upon startup and after each session. Table 2: Wireless Link and Software Communication Speeds

<div align="center">

*Table 2: Wireless Link and Software Communication Speeds*
 
| Stream | Basis | Estimated Rate |
|---|---|---|
| Camera, 1080p30 | H.264 encoded (typically 4–8 Mbps) | 8.0 Mbps (upper bound) |
| Audio, victim to operator | 16 kHz, 16-bit, mono | 0.256 Mbps |
| Audio, operator to speaker | 16 kHz, 16-bit, mono | 0.256 Mbps |
| Vitals, waveforms, arm position | 4 channels at 10–20 Hz | about 0.1 Mbps |
| **Total** | | **about 8.6 Mbps** |

</div>

After including TCP/IP and en cryption overhead gives about 9.5 Mbps. Against the 17 Mbps requirement [2] this is a margin of about 1.8×. Uncompressed or MJPEG 1080p video would be several times larger, so the video must be compressed or reduced in resolution or frame rate. These rates are estimates and will be measured on the bench.

### Free-Space Path Loss
 
FSPL (dB) = 20·log10(d) + 20·log10(f) − 147.55, with d in meters and f in hertz.
 
- At 100 m and 5.5 GHz: 40 + 194.8 − 147.55 ≈ **87.3 dB**
- At 100 m and 2.4 GHz: 40 + 187.6 − 147.55 ≈ **80.1 dB**
 
Using 5 GHz costs about 7 dB compared with 2.4 GHz, which is accepted in exchange for keeping the data link off the 2.4 GHz flight-control band. The link margin will be confirmed by range testing.
 
### Payload Battery Energy

Energy = 14.8 V × 1.3 Ah ≈ 19.2 Wh. If the payload were to draw a conservative 20 W, a 15-minute mission would use 5 Wh, about 26% of the pack. The Power and Circuitry Subsystem [4] holds the measured power budget and the 14.0 V warning / 13.2 V shutdown thresholds.

## V. Interface with Other Subsystems

<div align="center">
   
*Table 3: Interfacing with Other Subsystems*
 
| Interface | Connected Subsystems | Type | Dir. | Protocol/Standard | Description |
|---|---|---|---|---|---|
| Jetson Nano (SBC) | Signal Processing | Serial | Input | USB | Maintains a processed data stream between the SBC and wireless transmitter. |
| Radar | Vital Sensing | Serial | Input | USB (micro-USB to USB-A) | Heart-rate and respiratory data to the SBC. |
| Microphone | Human Communication | Serial (audio) | Input | USB Audio Class 1.0 | Victim voice to the SBC. |
| Speakers + amplifier | Human Communication | Analog audio | Output | Line-level audio into TPA3110 | Operator voice to the victim (audio source connection to be confirmed). |
| Camera | Human Detection | Serial | Input | USB (UVC) | Video to the SBC for detection, expression analysis, and operator view. |
| Mechanical Arm | ME Team | Control | Output | GPIO/PWM (depending on design choosen) | Raises and lowers the telescoping arm. |
| Flight Controller | Drone | Serial | Bidirectional | UART (MAVLink), common ground | Payload low-battery alerts only, wiring is documented in [4][5]. |
| Power | Power & Circuitry Design | DC Power | Input | Battery Bus | Payload battery provides power to the telemetry system. |
| Wireless Communication | Data Transfer | DC Power | Bidirectional | NGFF (M.2) | Maintains data stream between SBC and PC. |
| PC Control System | Control System | AC Power | Bidirectional | IEEE 802.11ac | Used to program flight controls and view live telemetry. |
  
</div>

## VI. Flowchart

The flowchart below demonstrates the decision-making process of the system. It was revised from the flowchart in the Conceptual Design to include the current finalized components [2].

<div align="center">
  
![Figure 1: Interfacing Subsystems Flowchart](DetailedDesignPictures/InterfacingSubsystemPics/figure1.png)
  
*Figure 1: Interfacing Subsystems Flowchart*

</div>
  

## VII. Schematics and Pinouts

### Schematic and User Interface
<div align="center">
  
![Figure 2: Interfacing Schematic](DetailedDesignPictures/InterfacingSubsystemPics/figure2.png)
  
*Figure 2: Interfacing Schematic*

</div>


When modeling the Jetson nano it was easier to show all ports that will be used rather than modeling the whole board. The Wi-Fi module is mounted to the Jetson Nano in the M2 slot.

<div align="center">
  
![Figure 3: Example User Interface](DetailedDesignPictures/InterfacingSubsystemPics/figure3.png)
  
*Figure 3: Example User Interface*

</div>

The above user interface is an example of the output from the radar. In Capstone II, the camera output will be added and potentially telemetry data.

### Pinouts

<div align="center">
   
*Table 4: Pinouts*

| From | To | Connector / Cable | Signal |
|---|---|---|---|
| 4S 1300 mAh LiPo | 12 V regulator (Pololu S18V20F12) input | XT60 with 5 A inline ATC fuse | 14.8 V nominal (16.8 V full) |
| 12 V regulator output | Jetson Nano DC jack (J5) | 5.5×2.5 mm barrel pigtail | 12 V DC (verify plug size and polarity before first power-up) |
| 12 V regulator output | TPA3110 amplifier power input | 18 AWG wire | 12 V DC (amplifier range 8–26 V) |
| Jetson USB-A port | Radar baseboard | micro-USB to USB-A | USB data and power |
| Jetson USB-A port | ReSpeaker 4-Mic Array | micro-USB to USB-A | USB audio and power |
| Jetson USB-A port | ELP camera | USB-A (attached cable) | USB video and power |
| Jetson M.2 slot | Intel AC8265 | M.2 (NGFF) with two u.FL antenna leads | PCIe/USB data to Wi-Fi |
| Audio source | TPA3110 input, then left/right outputs to the two PUI speakers | 2-wire speaker leads | Audio line level in, amplified out |
| Jetson UART | Pixhawk telemetry port | TX, RX, GND | MAVLink (see [4][5]) |
 
</div>

# BOM

All components that are related to a specific subsystem can be found within that subsystem. 

<div align="center">
   
*Table 5: BOM*

| Manufacturer | Part # | Distributor | Distributor Part # | Quantity | Cost | URL |
|---|---|---|---|---|---|---|
| LOCKLOCK | N/A | Amazon | Black Zip Ties Assorted 12+8+6+4 inch, 200 Pack, Cable Ties, UV Resistant Wire Ties for Outdoor Use,Tie Straps | 1 | $4.49 | Link |
 
</div>

## VIII. Analysis

Deliver a full and relevant analysis of the design demonstrating that it should meet the constraints and accomplish the intended function. This analysis should be comprehensive and well-articulated for persuasiveness.

### Mass

<div align="center">
   
*Table 6: Mass of Each Component within the Subsystem*

| Subsystem | Item | Total Weight (g) |
|---|---|---|
| Signal Processing | Jetson Nano | 280 |
| Radar & Communication | Intel AC8265 Wireless NIC | 30 |
| Radar & Communication | Zip Tie Pack | 0.5 |
| Radar & Communication | Infineon Demo BGT60UTR11AIR + ADC | 80 |
| Human Communication | PUI Audio, Inc. AS05008MO-WP-HT | 112 |
| Human Communication | TPA3110 Digital Audio Amplifier Board DC 8-26V 12V 15W+15W Stereo DIY Speaker Amplifier Electronics Design for 4-10 Ohm Speaker | 8 |
| Human Communication | Camera | 30 |
| Human Communication | Microphone | 70 |
| Power | Ovonic 4S 1300mAh 100C LiPo, XT60 (2-pack, 1 flown) | 156 |
| Power | Pololu S18V20F12 12V regulator (Pololu #2577) | 7.5 |
| Power | Adafruit INA228 power monitor (#5832) | 3.3 |
| Power | 18 AWG inline ATC fuse holder 5-pack, incl. 5A fuses | 9 |
| Power | Amass XT60H connectors, 5 pairs | 7 |
| Power | uxcell 5.5x2.5mm 18AWG barrel plug pigtail | 8 |
| Power | BNTECHGO 18 AWG silicone wire, red/black 5 ft each | 6 |
| Power | Micro USB Cable, 5Pack 6ft | 60 |
| ME Team | Telescoping Arm/Housings | 632.7 |
| | **Total** | **1500 g** |
 
</div>

The total mass for the team's design is 867.3g, leaving the ME team 632.7 grams for the mechanical arm and various housings.

### Bandwidth, Range, and Reliability

For our design an estimated 9.5 Mbps load is 56% of the 17 Mbps giving plenty room if the video bitrate increases. Because the AC8265 is rated for above this rate it will not be a limiting factor in the design. The conceptual design states the AC8265 has about 100 m of range, while the AC8265 is typically rated for 30–50 m [2]. In a line of sight situation the drone is expected to perform better than if not. This will be tested in Capstone II to verify the range of the Wi-Fi module during flight. If the range does fall short the following steps will be taken:

1. Mount the antennas outside the PETG enclosure on the arm or frame
2. Re-orient them for the ground station and reduce video bitrate

The 5-second reconnect loop means a short dropout delays data by at most about 5 seconds and requires no operator action. The drone’s flight control is independent of this link, so a Wi-Fi loss never affects flight safety.

### Frequency Coexistence

The Wi-Fi module will operate at 5 GHz and the drone will operate on 2.4 GHz to prevent the Wi-fi traffic from degrading the transmitters signal. Covered in the Power & Circuity and Drone subsystems is an in depth explanation of the interfacing between these systems.

### Privacy and Security

The Wi-fi link is encrypted (C5) and no sensitive health data is stored on the drone or Jetson Nano. In the case of a lost Wi-Fi connection the data is only stored in the RAM and it deleted. This meets HIPAA’s policy that medical data can not be stored or tied to an individual [10]. The PC will also avoid saving data and clear it when the session ends.

### Compliance with Specifications

<div align="center">
   
*Table 7: Analysis and verification of specifications*

| Number | Specification | Analysis | Status |
|---|---|---|---|
| 1 | Display data on laptop | The UI already displays heart rate, respiratory rate, waveforms, signal quality, and range to the person; camera output is being added. | Verify by bench test |
| 2 | Drone wireless and aftermarket Wi-Fi adapter | Intel AC8265 selected and mounted in the M.2 slot. | Verify by inspection and link test |
| 3 | Laptop program connects to drone | Connection program with authentication defined; credentials handling to be finished. | Verify by connection test |
| 4 | Display triage results wirelessly | Throughput budget supports live video, audio, and vitals; range unproven. | Verify by flight test |
 
</div>

## IX. References

[1]J. De Leon, “AS05008MO-WP-HT Data Sheet.” PUI Audio Inc., 2025. Accessed: Dec. 02, 2026. [Online]. Available: https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7578/AS05008MO-WP- HT.pdf [2] R. Lee, A. Wolden, W. LaRue, B. Price, and S. Delgado, “Conceptual Design: Triage Drone,” Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[3] A. Wolden, "Communications Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[4] B. Price, R. Lee, "Power and Circuitry Design Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[5] R. Lee, “Drone Subsystem,” Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[6] W. LaRue, “Signal Processing Subsystem,” Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[7] W. LaRue, “Vital Sensing Subsystem,” Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[8] S. Delgado, “Human Communication Subsystem,” Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[9] IEEE, IEEE Std 802.11 – Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications (including 802.11ac and 802.11ax-2021).

[10] Health Insurance Portability and Accountability Act of 1996, Pub. L. 104-191, Aug. 21, 1996.

[11] National Society of Professional Engineers, NSPE Code of Ethics for Engineers.

[12] IEEE, IEEE Code of Ethics, IEEE Policies, Section 7.8.

[13] Aurelia Aerospace, Aurelia X4 User Manual, Rev. 5, 2026.
