# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |MEENAKSHI R| **Reg. No.:** | 26018251|
|---|---|---|---|
| **Date:** |1/12/2026 | **Batch / Section:** |26ODDJ121 |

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

<img width="1588" height="747" alt="WhatsApp Image 2026-12-03 at 7 47 51 AM" src="https://github.com/user-attachments/assets/80ff7001-9e0b-433b-95c6-98de83f403a3" />



**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1600" height="637" alt="WhatsApp Image 2026-12-03 at 7 47 09 AM" src="https://github.com/user-attachments/assets/a881f819-71f7-453b-8b23-9ff3fc829bd5" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1496" height="1080" alt="WhatsApp Image 2026-12-03 at 7 48 22 AM" src="https://github.com/user-attachments/assets/cf3f71c6-1716-4605-9285-7dbdde939b84" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1600" height="552" alt="WhatsApp Image 2026-12-03 at 7 48 54 AM" src="https://github.com/user-attachments/assets/34cfe292-7268-417c-8622-75d40010db23" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="832" height="417" alt="Screenshot 2026-12-03 074909" src="https://github.com/user-attachments/assets/6874c185-ce56-48c2-b95c-0a2bfb609510" />


<img width="832" height="407" alt="Screenshot 2026-12-03 074918" src="https://github.com/user-attachments/assets/9bd253b1-5ff2-4042-8dc7-1a9719b3aa0f" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="455" height="256" alt="Screenshot 2026-12-03 074926" src="https://github.com/user-attachments/assets/8ea50598-d2cd-4ad9-a656-2f6f4d264039" />

<img width="456" height="222" alt="Screenshot 2026-12-03 074933" src="https://github.com/user-attachments/assets/1797acd0-f231-4982-ab53-76ad4a018a60" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="512" height="292" alt="Screenshot 2026-12-03 074941" src="https://github.com/user-attachments/assets/a95e06d1-247f-46d9-90b8-696becac81ea" />

<img width="527" height="266" alt="Screenshot 2026-12-03 074948" src="https://github.com/user-attachments/assets/28d18bde-6ee0-42a0-b9ff-aaa7fe5d45b1" />



**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="898" height="533" alt="Screenshot 2026-12-03 075003" src="https://github.com/user-attachments/assets/48497fb9-e42c-44e7-aeff-d4a61ee0c35c" />


<img width="917" height="500" alt="Screenshot 2026-12-03 075017" src="https://github.com/user-attachments/assets/f85d161e-e7a7-4eff-bbf2-1e349b0d68ac" />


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
