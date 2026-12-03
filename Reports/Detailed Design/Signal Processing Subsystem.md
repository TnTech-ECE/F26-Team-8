# Signal Processing Subsystem

**Capstone I – Team 8**
**Triage Drone**

Weston LaRue

---

## Table of Contents
* [I. Introduction](#i-introduction)
* [II. Function of the Subsystem](#ii-function-of-the-subsystem)
* [III.	Specifications and Constraints](#iii-specifications-and-constraints)
* [IV.	Proposed Solution](#iv-proposed-solution)
* [V.	Interface with Other Subsystems](#v-interface-with-other-systems)
* [VI.	Flowchart](#vi-flowchart)
* [VII.	Analysis](#vii-analysis)
* [VIII. References](#viii-references)





---
## I. Introduction
The signal processing subsystem is the main pipeline for obtaining readable and reliable data from the vitals subsystem and the human detection subsystem. This subsystem is internal to the single board computer, which will receive all sensor data from the sensors and process into usable data, prepared for being transmitted to the control center. The signal processing will be completed by means of digital processing techniques [4].  

---
## II. Function of the Subsystem
The signal processing subsystem is to take in the data from each sensor subsystem and process each signal into a usable and clear signal. Each signal will contain noise from external disturbances, such as the drone. The processing pipeline will remove this noise and output clear and readable signals. The main signals that need processing are the radar readings and the audio from the microphone. 


---
## III. Specifications and Constraints
This subsystem is required to follow certain constraints and meet specifications. These constraints and specifications are implemented to give a clear quality of success and to keep the system to an efficient standard.

The specifications and constraints are as follows:

1. The signal processing subsystem SHALL use digital signal processing techniques [1]

   1. to determine respiratory rate (range 0.13 to 1.0 Hz)

   2. heart rate (range 0.8 to 3.0 Hz).

2. The signal processing pipeline SHALL complete within 500ms per update cycle [3].

3. The subsystem SHALL let the user know when no valid heart rate is detected

4. The subsystem SHALL perform all DSP steps locally aboard the Aurelia X4 drone [2].


---
## IV. Proposed Solution
All of the signal processing will be completed within the Jeston Nano.

For the filtering of the radar, there are multiple filtering steps that need to be implemented to retrieve the useful Radar-ECG. The first process will be to convert each chirp into range bins. These bins will allow us to get individual ranges for each chirp to detect what distance the person is at. Each of these bins account for rough 3 cm intervals; bin 0 measures 0 to 3 cm away from the radar, bin 1 measures 3 to 6 cm away, etc. [1]. This will be done by taking the Fast Fourier Transform (FFT) of the signal using the Discrete Fourier Transform equation

```math
X[k] = \sum_{n=0}^{7} x[n] \, e^{-\frac{j2\pi kn}{8}}
```

 Once all the bins have been defined, the 5 second history will be used to average each bin and subtract it against the current readings. Any bin with no movement will cancel out to zero. The bin with the most movement will be selected because of the motions from breathing. If a bin is already selected, a new bin will only be selected if the new bin has motion that is 1.5 times greater than the current one. This will allow the subsystem to measure the targets distance and continually track the target even with slight movement of the drone [1]. 

Once the target bin is selected, the phase angle will be used to measure the slight changes in displacements that come from breathing and heart rate. This angle will be converted to millimeters to find physical displacements. Two Butterworth band-pass filters will be applied to retrieve the heart rate and breath rate. The respiratory filter is modeled by the equation

```math
H(z) = \frac{0.002958\left(1+z^{-1}\right)^2}{1 - 1.854z^{-1} + 0.8667z^{-2}}
\cdot \frac{\left(1-z^{-1}\right)^2}{1 - 1.983z^{-1} + 0.983z^{-2}}
```

with N=2.  The heart rate filter is modeled by the equation

```math
\begin{aligned}
H(z) = {} & \frac{0.000696(1+z^{-1})^2}{(1 - 1.488039z^{-1} + 0.572540z^{-2})}
\cdot \frac{(1+z^{-1})^2}{(1 - 1.640982z^{-1} + 0.788123z^{-2})} \\
& \cdot \frac{(1+z^{-1})^2}{(1 - 1.880666z^{-1} + 0.885585z^{-2})}
\cdot \frac{(1+z^{-1})^2}{(1 - 1.962725z^{-1} + 0.966027z^{-2})}
\end{aligned}
```

with N=4. The reason for the difference in N is because the heart rate signal needs a greater cutoff from unwanted signals due to its quiet nature [3]. With both respiratory and heart rate filtered, the FFT of the last 15 seconds of both rates will be taken to find the peak beats per minute. 

To handle the noise that comes from the propeller frequencies and their aliases, each frame will contain 3 chirps per frame. This extra data will help in the extraction of the respiratory and heart rate signals.

For the microphone signal, the main interference will be from the drone propellers. These frequencies are detectable by taking the FFT of the audio signal. These peaks will be used to determine the parameters for the notch filter to filter out the propeller frequencies.


---
## V. Interface with Other Subsystems


| **Interface** | **Connected****Subsystems** | **Type** | **Dir.** | **Protocol/****Standard** | **Description** |
| :---: | :---: | :---: | :---: | :---: | :---: |
| CW Doppler Radar | Vital Sensing | Serial | Input | USB | Collects heart rate and respiratory data and sends it to the SBC. |
| Microphone | Human Communication | Serial | Input | I2S/USB | Collects audio signals and sends them to the SBC. |
| Speaker | Human Communication | Analog | Output | I2S/USB | SBC sends audio data to the speaker module for audible output. |
| Camera | Human Detection | Serial | Input | MIPI CSI-2 | Collects video and sends it to the SBC.  |
| Power | Power & Circuitry Design | DC Power | Input | Battery Bus | Payload battery provides power to the SBC. |
## VI. Flowchart

<div align="center">
 
![Operational FlowChart](DetailedDesignPictures/SignalProcessingPics/Signal_Processing_Flowchart.png)\
*Figure 1: Operational Flowchart]*

</div>

---
## VII. Analysis
Figure 2 shows a simulated heart rate, at 75 beats per minute, and a respiratory signal with simulated drift and noise, and the respective filtered outputs of the heart rate and respiratory filtering. The simulated signal starts with a breathing rate of 15 breaths per minute and increases to 24 breaths per minute. At 15 breaths per minute, the heart rate is measured at around 72 beats per minute, giving an error of 3 beats per minute. The middle and bottom graphs of figure 2 show the post filter signals for the heart rate and respiratory rate. 

<div align="center">
 
![Pre and Post Filtered Signals](DetailedDesignPictures/SignalProcessingPics/ProcessPic1.png)\
*Figure 2: Pre and Post Filtered Signals*

![Band pass filters](DetailedDesignPictures/SignalProcessingPics/ProcessPic2.png)\
*Figure 3: Modeled Band-Pass Filters*

![FFT graphs](DetailedDesignPictures/SignalProcessingPics/ProcessPic3.png)\
*Figure 4: FFT of Pre and Post Filtered Signals*

</div>

One disturbance that can affect the signal accuracy of the heart rate signal is the harmonics that come from the breathing rate. In the simulation, the breathing rate of 24 breaths per minute contains such a harmonic that disturbs the signal of the heart rate (shown in bottom graph of figure 5). The filtering of these harmonics will be handled in capstone 2. 

<div align="center">
 
![Harmonic Sims](DetailedDesignPictures/SignalProcessingPics/ProcessPic4.png)\
*Figure 5: Heart Rate Signal for Both Breathing Frequencies*

</div>

## VIII. References
[1] M. Alizadeh, G. Shaker, J. C. M. D. Almeida, P. P. Morita, and S. Safavi-Naeini, "Remote Monitoring of Human Vital Signs Using mm-Wave FMCW Radar," *IEEE Access*, vol. 7, pp. 54958–54968, 2019, doi: 10.1109/ACCESS.2019.2912956.

[2] “W. Dale Blair | IEEE AESS,” Ieee-aess.org, Sept. 10, 2026. [https://ieee-aess.org/contact/w-dale-blair](https://ieee-aess.org/contact/w-dale-blair) (accessed Oct. 02, 2026).

[3] G. Vinci et al., "Six-Port Radar Sensor for Remote Respiration Rate and Heartbeat Vital-Sign Monitoring," *IEEE Transactions on Microwave Theory and Techniques*, vol. 61, no. 5, pp. 2093–2100, May 2013, doi: 10.1109/TMTT.2013.2247055.

[4] G. Paterniani, D. Sgreccia, A. Davoli, G. Guerzoni, P. Di Viesti, A. C. Valenti, M. Vitolo, G. M. Vitetta, and G. Boriani, “Radar-based monitoring of vital signs: A tutorial overview,” *Proc. IEEE*, vol. 111, no. 3, pp. 277–317, Mar. 2023, doi: 10.1109/JPROC.2023.3244362.


