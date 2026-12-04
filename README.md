# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Lavanya S | **Reg. No.:** |26012000 |
|---|---|---|---|
| **Date:** |04/12/2026 | **Batch / Section:** | 26ODJ153|

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 32 59 PM" src="https://github.com/user-attachments/assets/1b989ac8-d066-431f-aa50-852184edaf78" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 32 59 PM (1)" src="https://github.com/user-attachments/assets/11a5aca6-13b1-400d-b9f1-62b3eb2b1dcc" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 00 PM" src="https://github.com/user-attachments/assets/012e4888-888e-457a-9dd2-4fa38c41cfd3" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 00 PM (1)" src="https://github.com/user-attachments/assets/ce5e8bf7-5780-4d4d-8c35-5ba0a55f4960" />

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1070" height="618" alt="image" src="https://github.com/user-attachments/assets/055d9ceb-d684-4298-ac98-2c554e7026c1" />

<img width="1072" height="620" alt="image" src="https://github.com/user-attachments/assets/174a7b8e-949b-40f0-9822-14437e7a32f0" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="1056" height="612" alt="image" src="https://github.com/user-attachments/assets/a8347604-6827-4357-990e-d9317de76bf5" />

<img width="1056" height="626" alt="image" src="https://github.com/user-attachments/assets/54449265-1d72-4051-86d0-d617fab2ef86" />

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="1057" height="620" alt="image" src="https://github.com/user-attachments/assets/0b3976eb-ff81-4bab-bca9-0e1b39acd497" />

<img width="1053" height="615" alt="image" src="https://github.com/user-attachments/assets/bfe84f8c-1702-43c1-8ac3-8833a99cb460" />

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 00 PM (3)" src="https://github.com/user-attachments/assets/229b6b29-2ba0-4f38-bd1c-9cd2ccda5288" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="1060" height="558" alt="image" src="https://github.com/user-attachments/assets/8b470a4d-6d8a-4f60-85af-636806f1e15b" />

<img width="1041" height="606" alt="image" src="https://github.com/user-attachments/assets/0878d244-3db2-4754-a0c9-836cdee8456e" />

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 00 PM (2)" src="https://github.com/user-attachments/assets/c5500e35-b1e1-43d5-9507-98c1f2c79e54" />

**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.
### TABULATION 

<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 01 PM" src="https://github.com/user-attachments/assets/a62d8e6e-9f0a-4402-8b1f-abe2ad192df7" />


<img width="1600" height="900" alt="WhatsApp Image 2026-12-04 at 10 33 01 PM (1)" src="https://github.com/user-attachments/assets/b32a90af-7ac6-47b7-b8ec-dab8f28d051e" />


## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
