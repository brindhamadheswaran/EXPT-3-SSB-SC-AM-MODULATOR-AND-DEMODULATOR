# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 
<img width="4080" height="2752" alt="WhatsApp Image 2026-12-28 at 5 40 57 PM" src="https://github.com/user-attachments/assets/372792dc-48c5-408d-95ce-3751bc963389" />


# CALCULATION 
<img width="2160" height="3840" alt="WhatsApp Image 2026-12-28 at 5 41 47 PM" src="https://github.com/user-attachments/assets/62562a73-7abb-4b68-89c8-d8983f550b10" />
<img width="720" height="1280" alt="WhatsApp Image 2026-12-28 at 5 41 56 PM" src="https://github.com/user-attachments/assets/29268d9f-458d-4e55-9784-757c337cbd98" />


# MODEL GRAPH 
<img width="1459" height="1600" alt="WhatsApp Image 2026-12-28 at 5 42 41 PM" src="https://github.com/user-attachments/assets/5f64b1a1-2c00-4f7d-a883-35b9013bfe66" />


# RESULT
<img width="1600" height="1369" alt="WhatsApp Image 2026-12-28 at 5 42 50 PM" src="https://github.com/user-attachments/assets/ef7ca55f-d6b5-4b56-a57f-03cf6df9f72f" />
MARKS SPLITUP
<img width="1600" height="561" alt="WhatsApp Image 2026-12-30 at 2 22 57 PM" src="https://github.com/user-attachments/assets/355d55ba-7ae0-4900-9dd6-416526bb16ad" />

