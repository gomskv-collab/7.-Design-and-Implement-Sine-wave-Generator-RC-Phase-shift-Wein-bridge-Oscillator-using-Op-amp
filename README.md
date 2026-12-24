# 7.-Design-and-Implement-Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillator-using-Op-amp
**Aim:**
To design and implement Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillato-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,3.3K,1.5K,33K,15K,1MΩ	2
7.	Capacitor	0.1 µF	3
8.	Connecting wires and probes	As required	


**THEORY:**

**RC PHASE SHIFT OSCILLATOR**

RC phase shift oscillator produces 360° of phase shift in two parts. Firstly,each and every RC pair in the feedback network produces 60° phase shift and totally there were three pairs, thus producing 180° Phase shift and secondly, the feedback input is given to the inverting terminal of op-amp to produce another 180° phase shift and a total phase shift of 360°.
The frequency of oscillation is given by fo = 1 /  6 (2RC ).If an inverting amplifier is used, the gain must be atleast equal to 29 to ensure the oscillations with constant .

**WIEN BRIDGE**

A bridge circuit with two components connected in series and parallel combination is used to archived the required of phase shift of 0o. When the bridge is balanced the phase shift of 0o is achieved and the feedback signal is connected to the positive terminal; of Op-amp. So the Op-amp is acting as a non-inverting amplifier and the feedback network do not provide any phase shift.
The frequency of oscillation is given by fo = 1/2πRC
 

**DESIGN:**

**RC PHASE SHIFT OSCILLATOR**

fo = 1 /  6 (2RC) Rf  29 R1
C = 0.01F, fo = 200 Hz.
R = 1 /  6 (2  f C ) = 3.3 k
Therefore, Choose R = 3.3k
To prevent loading,
R1  > 10 R
R1 =10 R = 33 k.
Rf = 29R1=1MΩ


**WIEN BRIDGE OSCILLATOR**

Select frequency f0 = 1KHz
fo = 1/2πRC
A = 1+(Rf / R1) = 3.
To find R & Rf.
Therefore Rf = 2R1 & assume C = 0.1μf & find R from
R=1/2πfC
=1/2*3.14*1*103*0.1*10-6
= 1.59KΩ.
Assume R1 = 10R & find Rf from Rf = 2R1
Therefore R1 = 1.5K *10=15KΩ
Rf = 15K *2=30KΩ


**PROCEDURE:**

1.	Connect the circuit as shown in fig. With the design values.
2.	Observe the output waveforms using a DSO.For obtaining sine wave adjust Rf.
3.	Measure the output wave frequency and amplitude.


  **CIRCUIT DIAGRAM** &   **TABULATION:**
<img width="953" height="1600" alt="image" src="https://github.com/user-attachments/assets/9d84b29f-55d5-459d-80ba-092016327fe0" />
<img width="1024" height="1600" alt="image" src="https://github.com/user-attachments/assets/f65e884a-4bd7-43d7-8649-0984378151b5" />


  **MODEL GRAPH:**

<img width="1225" height="1600" alt="image" src="https://github.com/user-attachments/assets/ceb59142-2c83-4b9b-9b5f-23a281de22d7" />
**Simulation**
<img width="447" height="552" alt="735053195-318d4978-e094-4843-a162-1e5b418c08cd" src="https://github.com/user-attachments/assets/e4518a60-33b6-45af-a5a5-f8ff59ca57a5" />


<img width="567" height="746" alt="735053470-8efc5ff3-36c1-41fe-a8e6-4af407199113" src="https://github.com/user-attachments/assets/3686d2b7-5d1f-4a51-ab5f-4852585266d8" />


<img width="590" height="637" alt="735053627-dc2cdda2-f0e0-4037-a351-83c824ba50c3" src="https://github.com/user-attachments/assets/7426b1f0-58a8-4570-a142-e0135cf6d4c0" />

<img width="491" height="635" alt="735053788-615e0938-8a95-4a6d-9b9f-0b7a291d0f45" src="https://github.com/user-attachments/assets/9fb48d6e-1533-40b9-bbb3-8ea482bc8197" />

**RESULT:**
Thus a RC Phase Shift and Wien Bridge oscillators designed and tested using op-amp IC 741.
 

