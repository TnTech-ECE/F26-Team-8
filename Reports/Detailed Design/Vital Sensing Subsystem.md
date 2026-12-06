# Vital Sensing Subsystem
**Capstone I – Team 8**
**Triage Drone**

Weston LaRue

---

## Table of Contents
* [I. Introduction](#i-introduction)
* [II. Function of the Subsystem](#ii-function-of-the-subsystem)
* [III.	Specifications and Constraints](#iii-specifications-and-constraints)
* [IV. Proposed Solution](#iv-proposed-solution)
* [V. Interface with Other Subsystems](#v-interface-with-other-subsystems)
* [VI. Flowchart](#vi-flowchart)
* [VII. Schematics/Pinouts/3D Models](#vii-schematics-pinouts-3D-models)
* [VIII. BOM](#viii-bom)
* [IX. Analysis](#ix-analysis)
* [X. References](#x-references)



## I. Introduction
Detection of vital readings and the assessment of a victim's condition is very important to the purpose of preliminary triage. This subsystem is tasked with the collection of heart rates and respiratory rates of designated individuals through non-contact means. Using radar to detect displacements within the chest, a pseudo-ECG (or Radar ECG) and respiratory signal can be gathered at safe distances and observed to find any immediate health anomalies for urgent care. 

## II. Function of the Subsystem
The function of this subsystem is to read the heart rate and respiratory rate of designated individuals to gather health reading for emergency units. This subsystem will remain off until the drone has come to a standstill and the user has activated the system. Once the vital system is turned on, the heart and respiratory data is gathered based on the propagation delays of the continuous radar wave and the quasi-periodic vibrations, resulting from respiration and heartbeat, modulate such waves. The doppler radar sends continuous millimeter-waves (mm-waves), that being waves whose central frequency falls between 30 GHz and 300 GHz, to the desired target where displacements in the human body, due to heartbeats and respiration, are measured and recorded [2]. The subsystem will plot the propagation delays of the across time to create the Radar-ECG and respiratory readings. The subsystem will connect the data to the Single Board Computer to be processed and transmitted to the control center. Once the desired data is obtained, the user will deactivate this subsystem.  

## III. Specifications and Constraints
This subsystem is required to follow certain constraints and meet specifications. These constraints and specifications are implemented not only for the safety of the user, but also for the safety of any individual whose vital signs are being measured.

The constraints for the subsystem are as follows:

1. The subsystem SHALL not exceed an Effective Isotropic Radiated Power (EIRP) of 40 dBm as per the standard the Federal Communications Commission (FCC) has dictated for devices operating in the 57-71 GHz band [3].

2. The subsystem SHALL not pose any threat to its subject

3. The subsystem SHALL operate in the 60 GHz band range [3]

4. The subsystem SHALL not store health information connected to individuals [4]

The specifications for the subsystem are as follows:

1. The subsystem SHALL be operational from a distance of at least one meter.

2. The subsystem SHALL obtain the presence of a heartbeat and its frequency (range 0.45 to 3.33 Hz)

3. The subsystem SHALL obtain the breathing rate and its frequency (range 0.1 to 1 HZ)

4. The subsystem SHALL communicate with the single board computer for signal processing and data transmission.

## IV. Proposed Solution
To obtain the proper data to achieve the goal of this subsystem, the appropriate choice of radar had to be made. For vital readings, there are four applicable types of radar systems: 1) CW Doppler radar; 2) FMCW radar; 3) SFCW radar; and 4) IR-UWB radar. The radar system chosen for the subsystem is the FMCW radar because of its continuous wave form and the ability to measure distance by sweeping its frequency over time linearly.

 The radar specifically being used is the Infineon Demo BGT60UTR11AIP radar sensor. The RF-Frontend at 60 GHz covering frequencies from 57.4 to 63.0 GHz with 1 TX and 1 RX channels allows us to read the very minimal displacements of the chest while staying within the wavelength constraints [1]. 

## V. Interface with Other Subsystems
The vitals sensor subsystem will interface with the signal processing subsystem. This will be done by connecting the micro-usb port of the Infineon board to one of the multiple Jetson Nano USB ports. The data this system provides will be used by other systems, but only after being processed by the Jetson.

## VI. Flowchart

<div align="center">
 
![Operational Flowchart](DetailedDesignPictures/VitalSensingPics/Flowchart.png)\
*Figure 1: Operational Flowchart*

</div>

## VII. Schematics/Pinouts/3D Models

<div align="center">
 
![Block Diagram](DetailedDesignPictures/VitalSensingPics/BlockDiagram.png)\
*Figure 2: BGT60UTR11AIP block diagram [1]*

![Block Diagram](DetailedDesignPictures/VitalSensingPics/EvaluationBoard.png)\
*Figure 3: BGT60UTR11AIP Evaluation Board [1]*

![Block Diagram](DetailedDesignPictures/VitalSensingPics/Pinlayout.png)\
*Figure 4: Pin layout of the BGT60UTR11AIP Radar [1]*

</div>

## VIII. BOM
Table 1. Bill of Materials

| *Manufacturer*  | *Part #* | *Distributor* | *Distributor**Part #* | *Quantity* | *Cost* | *URL* |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Infineon | BGT60UTR11AIP | Infineon | BGT60UTR11AIP | 1 | Already Purchased | [https://www.infineon.com/evaluation-board/DEMO-BGT60UTR11AIP#specification](https://www.infineon.com/evaluation-board/DEMO-BGT60UTR11AIP#specification) |

## IX. Analysis
Using radar to detect respiratory and hear rates allows for safe and non-contact means of gathering measurements. This greatly assists in the triage drone's purpose of reconnaissance for urgent care personnel during emergency situations. 

Frequency-Modulated Continuous-Wave (FMCW) radar is an architecture of radar that measures velocity and distance by transmitting a continuous wave that sweeps across a range of frequencies linearly, see figure 5. This linear sweep is called a chirp and is modeled by the slope equation

```math
\mu \triangleq \frac{B}{T}
```

where B is the width of the swept frequencies and T represents the time duration of each frame [2]. The range of a target from radar can be estimated by the normalized frequency

```math
F_n \triangleq f_n \cdot T_s \qquad (2)
```

from the proportional relationship between the amplitude of the useful components  and the returning signal delay 

```math
f_n \triangleq \mu \cdot \tau \qquad (3)
```

where

```math
\tau \triangleq \left(\frac{2R_n}{c}\right) \qquad (4)
```

 represents the distance of the radar from the chest to the Nth chirp interval [2]. The slight change in the measured distance over time is what will allow the radar to measure the heart rate and respiratory rate. The processing of this data is explained in the signal processing section. The help with retrieving a clear signal, the radar will collect multiple chirps per frame. This extra data will assist in helping filter out the aliasing from the frequency of the drone propellers. 

The Infineon Demo BGT60UTR11AIP radar sensor operates within the 60 GHz bandwidth, between the frequencies of 57.4 to 63.0 GHz. This falls within the mmWave ranges and allows the radar to detect the slight changes in chest movements caused by heart rate. The radar's effective isotropic radiated power (EIRP) is calculated by the equation

```math
EIRP = P_{TX} + G_{TX} - L
```

 using the relationship in [3], numbers from the sensor datasheet [1], and assuming negligible losses, is found to be 8.0 dBm. This is under the EIRP peak of 14 dBm regulated by the FCC. 

<div align="center">
 
![FMCW Graph](DetailedDesignPictures/VitalSensingPics/FMCWGraph.png)\
*Figure 5. Representation of the instantaneous frequency of the RF signal transmitted in an FMCW radar system [2].*

</div>

## X. References
[1] Infineon Technologies AG, "BGT60UTR11AIP: 60 GHz radar sensor with antennas in package," Datasheet, Rev. 1.4, Nov. 2026. [Online]. Available: https://www.infineon.com/assets/row/public/documents/30/49/infineon-bgt60utr11aip-datasheet-en.pdf

[2] G. Paterniani, D. Sgreccia, A. Davoli, G. Guerzoni, P. Di Viesti, A. C. Valenti, M. Vitolo, G. M. Vitetta, and G. Boriani, “Radar-based monitoring of vital signs: A tutorial overview,” *Proc. IEEE*, vol. 111, no. 3, pp. 277–317, Mar. 2023, doi: 10.1109/JPROC.2023.3244362.

[3] *Operation Within the Band 57–71 GHz*, 47 C.F.R. § 15.255 (2023). [Online]. Available: [https://www.law.cornell.edu/cfr/text/47/15.255](https://www.law.cornell.edu/cfr/text/47/15.255).

[4] Health Insurance Portability and Accountability Act of 1996, Pub. L. 104-191, Aug. 21, 1996.


