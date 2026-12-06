# Communication Subsystem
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


---

## I. Introduction

This subsystem details the relationships between the two independent wireless communication systems used in the team's design. For flight control, the RadioMaster TX16S transmitter is responsible for controlling the Aurelia X4 Standard during flight. The transmitter carries out commands such as mode changes and Return to Launch (RTL) protocol using a 2.4 GHz link [5][12]. The flight path is programmed using ArduPilot software [2]. The communication link used between the Jetson Nano and PC control system is the Intel AC8265 Wi-Fi module. It is attached to the Jetson Nano in the M.2 slot and is responsible for transmitting processed vital readings, camera feed, and two-way audio communication over encrypted 5 GHz link using TCP [2][3][13]. The transmitter never carries any sensitive data, and the Wi-Fi module never sends any flight commands. The two systems are completely independent of one another. This makes sure that in the event the AC8265 Wi-Fi module loses connection the drone can still be controlled using the TX16S and not affect fight safety. The team's design was influenced by the Wi-Fi link needing to be encrypted (C5), HIPAA and privacy requirements (S7,C8), payload limit of 1500g, and frequency coexistence.

## II. Function of the Subsystem

The communication subsystem is responsible for controlling the drone during flight and moving the data collected from the sensors to the PC control system.

### Flight Control Link

The pilot flies the drone using the TX16S while operating semi autonomously through the use of ArduPilot's Auto or Guided modes. Even though the drone can be controlled semi autonomously, the pilot can change this by putting the drone into Loiter or Stabilize modes [5]. If the link is lost, ArduPilot automatically begins the RTL protocol [5]. The transmitter is still in the process of being correctly programed to control the drone. This will be finalized in Capstone II. The transmitter is only used to fly the drone and does not send or receive data from any of the aftermarket components [2].

### Data Link

The Jetson Nano processes the radar, microphone, and camera data locally before transmitting it over Wi-Fi using the Transmission Control Protocol (TCP). TCP was chosen because it checks to make sure the data packets are received due to the sensitive data that is being transmitted over the connection [14]. User Datagram Protocol (UDP) was not selected because it does ensure the data packet gets delivered. Before transmitting the data there is a check for Wi-Fi connection. If there is no connection found it will wait and recheck every five seconds. Once there is a connection found, the processed data is sent to the PC control center and is displayed on the user interface. Operator audio is sent through the Wi-Fi connection to the Jetson Nano where it is outputted through the speakers [3][6]. Any data that is collected is not permanently stored on the Jetson Nano or drone.

## III. Specifications and Constraints

The specifications below are carried forward from the Conceptual Design [2] and were approved by the team. Each one lists its origin (the reason for the limit) and how it will be verified. The team will update this list if bench or flight tests show that a value must change.

<div align="center">
   
*Table 1: Communication Subsystem specifications*

| # | Specification | Requirement (SHALL) | Origin / Reason | Verification |
|---|---|---|---|---|
| 1 | Manual Control and Override | The remote pilot SHALL be able to take manual control ("Loiter" or "Stabilize") or command RTL through the TX16S at any time. | C7 (human in the loop); Drone Spec. 7 [5] | Bench and flight test of mode switching and RTL override |
| 2 | Control Link Separation | The TX16S SHALL be used only to fly the drone and SHALL NOT send or receive data collected for aftermarket components. | Control System Solution [2] | Inspection of configuration; design data seen only on user interface screen. |
| 3 | Encrypted Data Link | Payload data SHALL be transmitted over an encrypted IEEE 802.11 link. | C5; S7 [2][8] | Attempt to join without the key fails; Verify security settings |
| 4 | Bandwidth | The data link SHALL sustain at least 17 Mbps at about 100 m. | Conceptual Design [2] | bench test, flight range test |
| 5 | Automatic Reconnection | If the Wi-Fi link is lost, the Jetson Nano SHALL try for a connection 3 times every 5 seconds and resume streaming without operator action when connection found, if not found it will terminate the session. | Interfacing Subsystem [3] | Disconnect and reconnect test; verify no data was sent to user interface |
| 6 | No Stored Data | Neither end of the data link SHALL write health data to storage. | C8; S7; HIPAA [2][9] | No data stored locally on Jetson Nano after session ends or connection lost; check program |
| 7 | Frequency Coexistence | The aftermarket Wi-Fi module data link SHALL operate at 5 GHz (IEEE 802.11ac) so it does not interfere with the 2.4 GHz flight control link. | Drone Subsystem [5] | Check radio configuration; flight test showing no control-link degradation with the data link active |

</div>

### Constraints

1. **Encrypted wireless link (C5, IEEE 802.11):** Control and data transmission SHALL use an encrypted link conforming to IEEE 802.11 [2][8].

   - Implementation: WPA2/WPA3 security on the Wi-Fi network; the module supports integrated network security [2].

2. **No stored health data (C8, HIPAA):** Health information SHALL NOT be stored or associated with an individual [2][9].

   - Implementation: Data is streamed live and held in volatile memory only; it is discarded if the link drops and cleared at the end of a session.

3. **Frequency coexistence:** The TX16S operates at 2.4 GHz [5], and the Wi-Fi module also supports 2.4 GHz and Bluetooth 4.2 [13].

   - Implementation: Configure the module for 5 GHz only, and disable Bluetooth and the 2.4 GHz radio in software. A non-DFS 5 GHz channel will be used so the link is not forced to change channels.

4. **Range:** The conceptual design requires about 100 m [2], while the module's typical range is 30–50 m [2].

   - Implementation: Range must be proven by flight test; antennas are placed outside the enclosure if needed (Section IX).

5. **Visual line of sight (14 CFR §107.31):** The drone SHALL remain within visual line of sight of the pilot [5]. This keeps the required link distance bounded by what the pilot can see.

6. **Power bus isolation (Configuration B):** The payload, including the Wi-Fi module, is powered from the external payload battery and never from the flight battery [4][5].

7. **Electromagnetic interference (C6):** The module SHALL not degrade the radar or audio signals, and motor noise SHALL not corrupt the link [2][5].
   - Implementation: Signal is not degraded for transmitter or external Wi-Fi module during flight test. Verified by the motors-on versus motors-off test in the Drone Subsystem [5].

8. **Regulatory:** The drone and its communication components SHALL comply with the FCC Covered List [5].

9. **Ethics:** The NSPE and IEEE codes require public safety to be held paramount and test results, including failures, to be reported honestly [10][11]. Refer to the conceptual design for the full list of ethical considerations [2].

## IV. Proposed Solution

### Flight Control Link

The Aurelia X4 came with the RadioMaster TX16S, a 16-channel transmitter that links to the flight controller over a dedicated 2.4 GHz radio link [2][5]. It was chosen because it is already owned, the best option for in-flight control, and it keeps flight control independent from the payload [2]. The pilot flies the drone with the TX16S and can manually override over "Auto" and "Guided" flight [5]. If the transmitter battery is low, it will trigger the Return-to-Home in ArduPilot and return to the set home location. Before a flight, the path is laid out and uploaded to the drone using ArduPilot. Even though the TX16S has UART and Bluetooth capabilities, it is not used to receive data from the Jetson Nano to keep the two communication systems completely separate from each other.

### Aftermarket Wi-Fi Data Link

The Wireless-AC8265 module is a dual-band, 2.4 GHz at 300 Mbps (Bluetooth) and 5 GHz at 867 Mbps external Wi-Fi module [13]. This module is compatible with the Jetson Nano and was chosen over the Edimax module because of the longer range and speed. The Wi-Fi module was chosen over Cellular and LoRo because it can carry high-quality video feed and sensor data while not adding extra weight to the team's overall design.

The Wi-Fi module sits in the Jetson Nano's M.2 slot and connects two external antennas to the module. The laptop is used as the server and hosts a WPA /WPA3-secured network on a 5 GHz channel, and the Jetson Nano joins it as a client [3]. TCP is used to transmit the processed vitals, video, and audio from the Jetson Nano to the laptop [3]. It also transmits the operator audio back from the laptop to the Jetson Nano where it is outputted through the speakers[3]. Below is pseudo code that represents how the program will operate:

```
While session active:

   If Wi-Fi connected:
       Send processed data to laptop through TCP/IP

   Else:
      Wait 5 seconds, then try and reconnect
```

### Data Throughput

<div align="center">
   
*Table 2: Estimated payload data link load*

| Stream | Basis | Estimated rate |
|---|---|---|
| Camera, 1080p30 | H.264 encoded (typically 4–8 Mbps) | 8.0 Mbps (upper bound) |
| Audio, victim to operator | 16 kHz, 16-bit, mono | 0.256 Mbps |
| Audio, operator to speaker | 16 kHz, 16-bit, mono | 0.256 Mbps |
| Vitals, waveforms, arm position | 4 channels at 10–20 Hz | about 0.1 Mbps |
| Total | | about 8.6 Mbps |

</div>

After including TCP/IP and encryption overhead gives about 9.5 Mbps. Against the 17 Mbps requirement [2] this is a margin of about 1.8×. Uncompressed or MJPEG 1080p video would be several times larger, so the video must be compressed or reduced in resolution or frame rate. These rates are estimated and will be measured on the bench.

### Free-Space Path Loss

FSPL (dB) = 20·log10(d) + 20·log10(f) − 147.55, with d in meters and f in hertz.

- At 100 m and 5.5 GHz: 40 + 194.8 − 147.55 ≈ 87.3 dB
- At 100 m and 2.4 GHz: 40 + 187.6 − 147.55 ≈ 80.1 dB

Using 5 GHz costs about 7 dB compared with 2.4 GHz, which is accepted in exchange for keeping the data link off the 2.4 GHz flight-control band. The link margin will be confirmed by range testing.

### Reconnection Time

After a signal dropout, the Jetson will attempt a reconnect and wait 5 seconds for a response. If after 3 tries to reconnect and no connection is found, the session will terminate and erase all of the data. This will not impact the drone's flight controls because of the separate data link.

## V. Interface with Other Subsystems

<div align="center">
   
*Table 3: Communications Subsystem Interfaces*

| Interface | Connected Subsystems | Type | Dir. | Protocol / Standard | Description |
|---|---|---|---|---|---|
| TX16S to flight controller | Drone | Wireless | Bidirectional | Proprietary 2.4 GHz RF | Sends manual flight and mode-override commands; returns link status and telemetry [5]. |
| Laptop to flight controller and TX16S | Drone | Software / programming | Bidirectional | Mission Planner (MAVLink); OpenTX Companion | Programs flight path and radio settings before flight (connection method per the X4 manual [12]). |
| Jetson Nano to Wi-Fi module | Interfacing; Signal Processing | Internal bus | Bidirectional | NGFF (M.2) | Maintains the data stream between the SBC and the PC [3][7]. |
| Wi-Fi module to control-center laptop | Interfacing; Human Communication | Wireless | Bidirectional | IEEE 802.11ac, 5 GHz, TCP | Delivers processed vitals, video, and audio to the laptop; returns operator audio [3][6]. |
| Jetson Nano to flight controller | Drone; Power & Circuitry Design | Serial | Bidirectional | UART (MAVLink), common ground | Carries payload low-battery alerts only; wiring is documented in [4][5]. |
| Power | Power & Circuitry Design | DC power | Input | Battery bus (12 V rail to the Jetson Nano; M.2 supply to the module) | Payload battery powers the module through the Jetson Nano [4]. |

</div>

## VI. Flowchart

The flowcharts below demonstrate the decision-making process of the Intel AC8265 Wireless NIC Module and the flight control link. It was revised from the outline in the Conceptual Design to include the current finalized processes [2].

<div align="center">
   
![Figure 1: Intel AC8265 Wireless NIC Module Flowchart](DetailedDesignPictures/CommunicationSubsystemPics/figure1.png)

*Figure 1: Intel AC8265 Wireless NIC Module Flowchart*

</div> 

<div align="center">

![Figure 2: Flight Control Link Flowchart](DetailedDesignPictures/CommunicationSubsystemPics/figure2.png)

*Figure 2: Flight Control Link Flowchart*

</div>

## VII. Schematics/Pinouts/3D Models

### Hardware

<div align="center">
   
![Figure 3: RadioMaster TX16S transmitter](DetailedDesignPictures/CommunicationSubsystemPics/figure3.png)

*Figure 3: RadioMaster TX16S transmitter*

</div>

<div align="center">   

![Figure 4: Wi-Fi module and antenna placement](DetailedDesignPictures/CommunicationSubsystemPics/figure4.png)

*Figure 4: Wi-Fi module and antenna placement*

</div>

### Pinouts/Connections

<div align="center">   
   
*Table 4: Communications connections*

| From | To | Connector / Cable | Signal |
|---|---|---|---|
| Jetson Nano M.2 slot | Waveshare Wireless-AC8265 | M.2 (NGFF) | Wi-Fi data; power from the Jetson Nano |
| Intel Wireless-AC8265 | Antenna 1 and Antenna 2 | u.FL leads to external antennas | 5 GHz RF |
| TX16S | X4 receiver / flight controller | Wireless | 2.4 GHz control link |

</div>

## VIII. BOM

<div align="center">   
   
*Table 5: BOM for Communications Subsystem*

| Manufacturer | Part # | Distributor | Distributor Part # | Quantity | Cost | URL |
|---|---|---|---|---|---|---|
| Waveshare | N/A | Amazon | Wireless-AC8265 Dual Mode AC8265 Wireless NIC Module for Jetson Nano Developer Kit M.2 NGFF Support 2.4GHz / 5GHz 300Mbps / 867Mbps Dual Band WiFi and Bluetooth 4.2 | 2 | $26.87 | Link |
| RADIOMASTER | N/A | Amazon | RadioMaster TX16S 5000 mAh 2S Battery | 1 | $25.99 | Link |
| | | | | Total | $79.73 | |

</div>

## IX. Analysis

### Flight Control Link

This is built into the X4 and is independent of any aftermarket products attached by the team. Manual override, mode switching, and RTL are available at all times, which supports the human-in-the-loop requirement (C7). Because the transmitter does not interact with the sensor data, a failure in the Wi-Fi link does not remove the pilot's control over the drone. Mode switching and RTL override will be verified by bench and flight test [5].

### Bandwidth, Range, and Reliability

For our design, an estimated 9.5 Mbps load is 56% of the 17 Mbps giving plenty of room if the video bit rate increases. Because the AC8265 is rated for above this rate, it will not be a limiting factor in the design. The conceptual design states that the AC8265 has about 100 m of range, while the AC8265 is typically rated for 30–50 m [2]. In a line-of-sight situation, the drone is expected to perform better than if not. This will be tested in Capstone II to verify the range of the Wi-Fi module during flight. If the range does fall short the following steps will be taken:

1. Mount the antennas outside the PETG enclosure on the arm or frame
2. Re-orient them for the ground station and reduce video bitrate

The 5-second reconnect loop means a short dropout delays data by at most about 5 seconds and requires no operator action. The drone's flight control is independent of this link, so a Wi-Fi loss never affects flight safety.

### Frequency Coexistence

The data link operates on 5 GHz and the flight control link on 2.4 GHz, so Wi-Fi traffic should not degrade the transmitter signal. Disabling the module's 2.4 GHz radio and Bluetooth removes the interference with the drone. The payload and flight power buses are separate and share only a ground and a serial link, which also reduces motor and converter noise. Interference will be checked in the motors-on versus motors-off test as stated in the Drone Subsystem [5].

### Power and Mass

The regulator supports the combined Jetson Nano and amplifier load. As well as the measured power budget as shown in the Power and Circuitry Design Subsystem [4]. The module has a mass of 30 g, contributing about 2% of the 1500 g payload limit.

### Privacy and Security

The Wi-Fi link is encrypted (C5) and no health data is stored on the drone or Jetson Nano (C8). In the event of a Wi-Fi outage, the data is discarded. This meets HIPAA's policy that medical data cannot be stored or tied to an individual. The PC control system and user interface do not save data as the system is real time only, and any remaining data is cleared when the session ends.

### Compliance with Specifications

<div align="center">   
   
*Table 6: Analysis and verification of specifications*

| # | Specification | Analysis | Status |
|---|---|---|---|
| 1 | Manual control and override | Provided by the X4 platform and the TX16S; configured in ArduPilot [5]. | Verify by flight test |
| 2 | Control link separation | Payload data uses only the Wi-Fi link; the TX16S UART and Bluetooth are not used. | Verify by inspection |
| 3 | Encrypted data link | WPA2/WPA3 on the Wi-Fi network. | Verify by connection test |
| 4 | Bandwidth | Load is about 9.5 Mbps against a 17 Mbps requirement; range unproven. | Verify by bench and flight test |
| 5 | Automatic reconnection | 5-second retry loop on the Jetson Nano. | Verify by disconnect test |
| 6 | No stored data | Live streaming with RAM-only buffering. | Verify by inspection |
| 7 | Frequency separation | 5 GHz data link, 2.4 GHz flight link; module 2.4 GHz radio and Bluetooth disabled. | Verify by configuration check and flight test |

</div>

## X. References

[1] "Jetson Nano Power Problem," NVIDIA Developer Forums, Aug. 21, 2024. https://forums.developer.nvidia.com/t/jetson-nano-power-problem/304106 (accessed Dec. 02, 2026).

[2] R. Lee, A. Wolden, W. LaRue, B. Price, and S. Delgado, "Conceptual Design: Triage Drone," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[3] A. Wolden, "Interfacing Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[4] B. Price and R. Lee, "Power and Circuitry Design Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[5] R. Lee, "Drone Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[6] S. Delgado, "Human Communication Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[7] W. LaRue, "Signal Processing Subsystem," Capstone I Team 8, Tennessee Technological University, Nov. 2026.

[8] IEEE, IEEE Std 802.11 – Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications (including 802.11ac and 802.11ax-2021).

[9] Health Insurance Portability and Accountability Act of 1996, Pub. L. 104-191, Aug. 21, 1996.

[10] National Society of Professional Engineers, NSPE Code of Ethics for Engineers.

[11] IEEE, IEEE Code of Ethics, IEEE Policies, Section 7.8.

[12] Aurelia Aerospace, Aurelia X4 User Manual, Rev. 5, 2026.

[13] Waveshare, Wireless-AC8265 Dual Mode Wireless NIC Module for Jetson Nano Developer Kit (M.2 NGFF), Amazon product listing.

[14] GeeksforGeeks, "What Is TCP (Transmission Control Protocol)?," GeeksforGeeks, Nov. 25, 2021. https://www.geeksforgeeks.org/computer-networks/what-is-transmission-control-protocol-tcp/ (accessed Dec. 05, 2026).
