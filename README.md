# NonIdeal-Capacitor-Analysis

Analysis of non-ideal capacitor effects (ESR, tolerance, temperature) on RC oscillator circuits using theoretical, simulation and experimental methods
# 🔬 Non-Ideal Capacitor Analysis in RC Oscillator



\## 👤 Student Information



\* \*\*Name:\*\* Murat Emre Demirci

\* \*\*Student ID:\*\* 1316180150



\---



\## 📘 Course



Electronics Circuits Laboratory II – Design Experiment



\---



\## 📌 Project Overview



This project investigates the \*\*non-ideal behavior of a 680nF capacitor\*\* and its effects on a square wave oscillator circuit.



The study focuses on:



\* Equivalent Series Resistance (ESR)

\* Capacitance tolerance

\* Temperature effects



All results are analyzed using:



\* Theoretical calculations

\* LTSpice simulations

\* Experimental measurements



\---



\## ⚙️ Circuit Description



A square wave oscillator circuit is constructed using:



\* Op-Amp (741)

\* Resistors (100kΩ, 3.3kΩ, 6.8kΩ, 330Ω)

\* Capacitor (680nF)

\* Power supply (±5V)



The circuit setup is shown in the report (page 2). 



\---



\## 📊 Theoretical Analysis



Oscillation frequency is calculated as:



```math

f = 1 / (2RC ln(3))

```



\* Nominal frequency ≈ \*\*4.504 Hz\*\*

\* With tolerance → \*\*4.05 Hz – 4.95 Hz range\*\*



Capacitor tolerance (±10%) directly affects oscillation frequency.



\---



\## 🔬 Experimental Procedure



\* Output signal measured using oscilloscope

\* Frequency, amplitude and rise time recorded

\* ESR effect analyzed by varying resistance

\* Temperature influence observed



As described in the report (page 3), multiple measurements were taken under different conditions. 



\---



\## 📈 Results



\### 🔹 Theoretical vs Simulation vs Experimental



| Method       | Frequency (Hz) | Amplitude (V) |

| ------------ | -------------- | ------------- |

| Theoretical  | 4.504          | 10            |

| Simulation   | 4.547          | 9.62          |

| Experimental | 4.762          | 7.62          |



✔️ Results are highly consistent (error < 5%)



\---



\### 🔹 ESR Effect



| ESR (Ω) | Frequency (Hz) | Amplitude (V) |

| ------- | -------------- | ------------- |

| 0       | 4.762          | 4.00          |

| 100     | 4.431          | 3.58          |



✔️ Increasing ESR:



\* Decreases frequency

\* Reduces amplitude

\* Increases rise time



(Observed clearly in page 7 graphs) 



\---



\## 📊 Observations



\* Non-ideal capacitor behavior significantly affects circuit performance

\* ESR causes signal distortion and amplitude loss

\* Tolerance introduces frequency variation

\* Temperature affects capacitance stability



Oscilloscope output (page 9) shows waveform distortion due to non-ideal effects.



\---



\## 📂 Repository Structure



```bash

screenshots/

circuits/

report.pdf

README.md

```



\---



\## 📎 Report



Full report:

👉 



\---



\## 🛠️ Tools Used



\* LTSpice

\* Oscilloscope

\* Multimeter

\* ETS-7000 Lab Kit



\---



\## 🚀 Conclusion



This study demonstrates that:



\* Capacitors are not ideal components

\* ESR has a direct impact on circuit performance

\* Real-world components must be considered in design

\* Simulation and experimental results closely match theory



\---



\## 💡 Key Insight



Even small non-ideal parameters can significantly affect circuit behavior in practical applications.



\---



\## 👨‍💻 Author



Murat Emre Demirci



