# Human Detection Subsystem
**Capstone I – Team 8**  
**Triage Drone**  

Sidney Delgado

---

## Table of Contents
* [I. Introduction](#i-introduction)
* [II. Function of the Subsystem](#ii-function-of-the-subsystem)
* [III. Specifications and Constraints](#iii-specifications-and-constraints)
* [IV. Proposed Solution](#iv-proposed-solution)
* [V. Interface with Other Subsystems](#v-interface-with-other-subsystems)
* [VI. Flowchart](#vi-flowchart)
* [VII. Schematics/Pinouts/3D Models](#vii-schematics-pinouts-3D-models)
* [VIII. Analysis](#ix-analysis)
* [X. References](#x-references)

---

## I. Introduction
The Human Detection subsystem identifies disaster victims using image-processing techniques. Its primary purpose is to support first responders in assessing hazardous situations while maintaining situational awareness. The system uses an ELP 1080 USB camera featuring a high-speed USB connection, an AR0330 sensor, and a resolution of 1920 × 1080 pixels. Paired with the Jetson Nano, the camera enables operators to analyze footage and detect human movement and facial expressions.

---

## II. Function of the Subsystem
The human-detection subsystem will use the ELP 1080 USB camera to capture video and transmit it to the Jetson Nano for image processing. The specific image-processing code will be determined during testing. After processing, the system will wirelessly transmit the images to the control center for assessment. The system will remain operational while the drone operator reviews the live feed and scans the scene for people. Once an individual is spotted, the camera will continue providing a live feed while the communication subsystem operates, helping the operator assess the individual’s facial expressions and physical well-being. 

---

## III. Specifications and Constraints
Specifications  

1) The system shall detect and locate potential victims within a 6-foot vertical radius of the point directly below the drone while hovering at 6-8 ft above the ground level.  

2) The system shall attempt to identify predefined facial expressions when at least 75% of the victim's face is visible.  

3) The system shall maintain its required functions under specified environmental conditions such as winds, light rain, and low visibility.  

4) The system shall restrict access to victims’ information and health data to unauthorized users as live reporting will be displayed by the control center where authorized personnel will diagnose and assess the data given on hand. 

5) The system shall not store health information onboard or associate such data with any identified individual. Vital sign and image data SHALL only be transmitted, encrypted, to the command center and tagged with an anonymous victim ID rather than a name. 

6) Testing involving human subjects for vital sign and facial expression measurements shall be reviewed by the university Institutional Review Board (IRB) or receive a documented exemption before testing begins [3].  

Constraints 

1) The system’s moisture protection SHALL be rated and tested per IEC 60529 [1]  

2) SHALL not be equipment on the FCC Covered List, unless they were previously FCC-authorized or have been exempted through the Department of War Blue UAS Cleared List or an FCC Conditional Approval [5]. All components shall be checked against the Covered List before purchase, and any modification to the drone’s radio or communication hardware shall be reviewed to confirm it does not require a new FCC equipment authorization.  

3) The system SHALL operate at an autonomy level functionally equivalent to SAE J3016 Level 3, where the drone can perform mission tasks under limited conditions while maintaining continuous human oversight [4].  

4) HIPAA Privacy and Security Rules, 45 CFR Parts 160 and 164 [2], apply when the drone is operated by a covered entity such as an EMS agency. 

---

## IV. Proposed Solution
The selected sensor for human detection is the ELP 1080 USB camera. Although it lacks depth perception, it offers a USB connection and requires less processing power than the other options. Because reducing lag is a priority, this camera is worth testing with the Jetson Nano. It is also the lightest option, helping to ensure that the payload constraint is not exceeded. The camera will work with the Jetson to provide a live feed for locating victims and distinguishing individuals’ faces. 

---

## V. Interface with Other Subsystems

<div align="center">

*Table 1: Human Communication Interface Table*

| **Interface** | **Connected Subsystems** | **Type** | **Dir.** | **Protocol/Standard** | **Description** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Microphone | Human Communication | Serial | Input | I2S/USB | Collects audio signals and sends them to the SBC. |
| Speaker | Human Communication | Analog | Output | I2S/USB | SBC sends audio data to the speaker module for audible output. |
| Single Board Computer | Signal Processing | Serial | Output | MIPI CSI-2 | Receives data from the cameras and processes all the data to be transmitted to the control center. |
| Power | Power & Circuitry Design | DC Power | Input | Battery Bus | Payload battery provides power to the cameras. |

</div>




---

## VI. Flowchart

<div align="center">


<img width="661" height="135" alt="Capstone_detection_flowchart" src="https://github.com/user-attachments/assets/f16dbf51-d395-4886-8049-a680d94d9372" />

*Figure 1: Human Detection Subsystem Flowchart*

</div>


---

## VII. Schematics/Pinouts/3D Models
<div align="center">
<img width="645" height="267" alt="Capstone_detection_schematic" src="https://github.com/user-attachments/assets/b1901a69-a7f6-40ad-9d02-e8db69f0cf51" />
</div>
The schematic above illustrates the camera’s USB connection to the Jetson Nano. 
<div align="center">
<img width="331" height="166" alt="detection_zoom" src="https://github.com/user-attachments/assets/d906f3a4-b430-45f8-aaef-28cfc519c731" />
</div>
This close-up shows the pinouts and the camera’s location on the Jetson Nano.

1) VBUS1 :  USB power supply 

2) D1- : USB 2.0 data negative  

3) D1+ : USB 2.0 data positive 

4) SSRX- : Superspeed receive negative 

5) SSRX+ : Superspeed receive positive  

6) SSTX- : Superspeed transmit negative 

7) SSTX+ : Superspeed transmit positive
---


---

## VIII. Analysis
The Human Detection subsystem must meet several safety and performance requirements to operate safely. One applicable standard is the HHS HIPAA standard, which requires that the drone not store the victim’s data. Accordingly, the subsystem will process all data in real time, ensuring that no personal data is stored. Data will be retained solely for testing purposes and only when collected from individuals who have provided consent. Another applicable standard is IEEE 802.11, which requires a secure wireless connection between the subsystem and the control center. Testing will be conducted to verify the security of the wireless connection between the Jetson and the command center. Under FAA 14 CFR Part 107, the drone’s integrity must remain uncompromised, and it must be maintained in a safe operating condition. Therefore, any equipment added to the drone must be properly integrated. Powering the Jetson Nano with an external battery will not compromise the drone’s integrity and will enable a longer flight time than the drone's own battery can provide. The camera will be connected directly to the Jetson Nano rather than through the drone interface. The camera and Jetson both meet the specified weight and power-consumption requirements. The NSPE and IEEE codes of ethics state that the subsystem should follow safe practices, including sound design, reliability, and responsible conduct. Each component should be tested objectively before and after integration into the subsystem. Testing will assess camera image quality, processing speed, wireless communication reliability, and human-detection performance under specified weather conditions. These regulations have been considered during the planning process, and the subsystem will continue to comply with them throughout testing.

---

## X. References
[1] International Electrotechnical Commission (IEC), IEC 60529: Degrees of Protection Provided by Enclosures (IP Code), Geneva, Switzerland.  

[2] Electronic Code of Federal Regulations (eCFR), 45 CFR Parts 160 and 164: HIPAA Privacy and Security Rules. Available: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C  

[3] Electronic Code of Federal Regulations (eCFR), 45 CFR Part 46: Protection of Human Subjects. Available: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-A/part-46 

[4] SAE International. (2021). J3016: Taxonomy and Definitions for Terms Related to Driving Automation Systems for On-Road Motor Vehicles. SAE International, Warrendale, PA.  

[5] Federal Communications Commission (FCC), "List of Equipment and Services Covered by Section 2 of the Secure Networks Act," Mar. 09, 2021. https://www.fcc.gov/supplychain/coveredlist (accessed Oct. 21, 2026)  

[6] Fall 2025 Capstone Team 8, project documents (Power and Safety, Sensors, Communication, Drone Operator, Drone to PC Link).  

[7] “W. Dale Blair | IEEE AESS,” Ieee-aess.org, Sept. 10, 2026. https://ieee-aess.org/contact/w-dale-blair (accessed Oct. 02, 2026). 

[8] IEEE, IEEE Standard for Information Technology—Telecommunications and Information Exchange Between Systems Local and Metropolitan Area Networks—Specific Requirements—Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications—Amendment 1: Enhancements for High-Efficiency WLAN, in IEEE Std 802.11ax-2021 (Amendment to IEEE Std 802.11-2020), vol., no., pp. 1–767, May 19, 2021, DOI. 

[9] U.S. Department of Defense, MIL-STD-461G: Requirements for the Control of Electromagnetic Interference Characteristics of Subsystems and Equipment, Washington, D.C., 2015. 

[10] IEEE, IEEE Code of Ethics, IEEE Policies, Section 7.8.
