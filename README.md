# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** KIRAN KUMAR V | | **Reg. No.:** 26018171 | |
|---|---|---|---|
| **Date:** 3-12-2026 | | **Batch / Section:**  26ODJ121| |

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


<img width="1600" height="1082" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM" src="https://github.com/user-attachments/assets/1dd71897-2792-4000-8ba7-d0a7251bf369" />

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter


<img width="1600" height="602" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM (2)" src="https://github.com/user-attachments/assets/f357521f-0a93-4794-ab8b-8e32eea81c35" />

### TABULATION:

<img width="1600" height="666" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM (1)" src="https://github.com/user-attachments/assets/3861ff09-333e-4e61-abc3-52466314ba54" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1280" height="652" alt="WhatsApp Image 2026-12-03 at 7 20 04 PM" src="https://github.com/user-attachments/assets/6a7f72fb-e346-4387-b286-32fc1bfd15b8" />

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1280" height="546" alt="WhatsApp Image 2026-12-03 at 7 20 04 PM (1)" src="https://github.com/user-attachments/assets/6642e5d6-5afe-424d-8bdb-604077e4bddc" />

### TABULATION:

<img width="1296" height="474" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM (6)" src="https://github.com/user-attachments/assets/b08a10e8-fa04-4343-a65d-0d9c3742f304" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1057" height="512" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM" src="https://github.com/user-attachments/assets/c8aa7899-5054-4247-91c4-9f96f7cd2d64" />

<img width="1600" height="781" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (1)" src="https://github.com/user-attachments/assets/6d657b82-a755-406a-b71e-24ec08b3ca63" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform


<img width="868" height="488" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (2)" src="https://github.com/user-attachments/assets/5be7f7e6-e3ac-4d5d-93a9-f330a81c2954" />

<img width="1592" height="760" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (3)" src="https://github.com/user-attachments/assets/5a450431-cc65-454f-bfd4-90e62c5415d8" />


<img width="1600" height="680" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM (3)" src="https://github.com/user-attachments/assets/2b861b76-dfdb-4e3a-a72e-1b0a2d5f5b14" />

**Figure 6:** Proteus waveform – half wave rectifier with filter



### Full wave bridge rectifier without filter – waveform


<img width="906" height="498" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (4)" src="https://github.com/user-attachments/assets/5c37bc72-4db8-44d3-b1bc-349505e51fe7" />


<img width="750" height="396" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (5)" src="https://github.com/user-attachments/assets/0d04751d-e5dc-40e5-b1e1-4d7b90db1b36" />

**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform


<img width="905" height="530" alt="WhatsApp Image 2026-12-03 at 8 48 54 PM (6)" src="https://github.com/user-attachments/assets/45843ea7-c362-4617-9f15-93e1a3f6087a" />

<img width="757" height="406" alt="WhatsApp Image 2026-12-03 at 8 56 38 PM" src="https://github.com/user-attachments/assets/100deebd-c240-4650-b239-103b44fe343c" />

<img width="1600" height="618" alt="WhatsApp Image 2026-12-03 at 6 08 05 PM (7)" src="https://github.com/user-attachments/assets/2a465d34-fdc5-483a-ac1a-8ec03de74eaa" />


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


## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
