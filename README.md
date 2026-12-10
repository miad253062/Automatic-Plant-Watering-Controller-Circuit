<div align="center">
  <h1>🌱 Automatic Plant Watering Timer Controller Circuit</h1>
  <p><strong>A low-cost, microcontroller-free analog irrigation controller built entirely from discrete electronic components.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Electronics-Analog_%26_Discrete-0284C7?style=for-the-badge" alt="Analog Electronics" />
    <img src="https://img.shields.io/badge/Microcontroller-None_(100%25_Hardware)-10B981?style=for-the-badge" alt="No MCU" />
    <img src="https://img.shields.io/badge/Course-EEE--2302_(IIUC)-6366F1?style=for-the-badge" alt="Course" />
    <img src="https://img.shields.io/badge/Est._Cost-~284_BDT-F59E0B?style=for-the-badge" alt="Cost" />
  </p>

  <p>
    <a href="https://drive.google.com/drive/folders/1BUmRmPv3PRTp7Xo7g35_TJr-5Gi39zOt?usp=sharing" target="_blank">
      <img src="https://img.shields.io/badge/🎥_Watch_Hardware_Demo-EA4335?style=for-the-badge" alt="Demo Video" />
    </a>
    <a href="./project-report.pdf">
      <img src="https://img.shields.io/badge/📄_Full_Project_Report_(PDF)-1E293B?style=for-the-badge" alt="Project Report" />
    </a>
  </p>
</div>

---

## 📌 Overview

Plants in homes, student hostels, and small gardens frequently suffer from over-watering, under-watering, or neglect. Commercial irrigation controllers rely on expensive programmable microcontrollers and firmware. 

This project implements a **purely hardware-based, single-shot automatic watering controller** using common discrete components. When daylight falls on a Light Dependent Resistor (LDR), the circuit triggers a **5 V SPDT relay** to run a water pump for an adjustable duration set by an **RC timing network**, then automatically shuts off and stays latched until the next dark-to-light cycle.

---

## 🔌 Circuit Schematic & Hardware Prototype

### Circuit Diagram
<div align="center">
  <img src="./schematic.png" alt="Automatic Plant Watering Timer Controller Circuit Diagram" width="85%" />
</div>

### Breadboard Implementation
<div align="center">
  <img src="./breadboard-prototype.jpg" alt="Breadboard Prototype Setup" width="85%" />
</div>

---

## ⚙️ Circuit Architecture & Working Principle

The system is divided into three isolated stages: **Light Sensing & RC Timing**, **Darlington Relay Driver & Cutoff Logic**, and **Relay-Switched Load Output**.

### 1. Light Sensing & Triggering (Daylight Detection)
* The **LDR** and resistor **$R_2$ ($1\text{ k}\Omega$)** form a voltage divider across the $+5\text{ V}$ supply.
* **In Darkness:** The LDR exhibits very high resistance ($\text{hundreds of k}\Omega\text{ to M}\Omega$), keeping node $A$ near $0\text{ V}$ so the driver transistor remains OFF.
* **In Daylight:** The LDR resistance drops sharply ($100\text{ }\Omega - \text{few k}\Omega$), raising the voltage at node $A$ to roughly $V_s \approx 2.5\text{ V} - 3.5\text{ V}$ and supplying base current through $R_1$ ($1\text{ k}\Omega$) to turn ON the Darlington relay driver **$Q_1$ ($\text{BC517}$)**.

### 2. Pump Activation & RC Timing Phase
* Energizing the **$5\text{ V}$ relay coil ($K_1$)** switches the common terminal ($\text{COM}$) from **Normally Closed ($\text{NC}$)** to **Normally Open ($\text{NO}$)**.
* The **Red Standby LED ($\text{LED}_1$)** turns OFF, while the **Water Pump ($M$)** and **Blue Active LED ($\text{LED}_2$)** turn ON.
* Simultaneously, the **$1000\text{ }\mu\text{F}$ electrolytic capacitor ($C_1$)** begins charging slowly from node $A$ through the **$500\text{ k}\Omega$ potentiometer ($RV_1$)**.

### 3. Automatic Switch-Off & Flyback Protection
* Transistors **$Q_2$ and $Q_3$ ($\text{BC547}$)** are configured as a high-gain **Darlington pair** sensing the voltage across $C_1$.
* Once the capacitor voltage reaches the threshold $V_{th} \approx 1.4\text{ V}$ ($2 \times V_{BE}$), the $Q_2\text{--}Q_3$ pair saturates and pulls the base of $Q_1$ directly to ground.
* $Q_1$ turns OFF, de-energizing the relay and stopping the water pump. **Diode $D_1$ ($\text{1N4007}$)** across the relay coil absorbs the inductive back-EMF spike to protect $Q_1$.

### 4. One-Shot Re-Arming Cycle
* As long as daylight persists, $C_1$ remains charged above $1.4\text{ V}$, holding $Q_1$ OFF so the plant is watered only **once per day**.
* At night, the voltage at node $A$ drops near $0\text{ V}$, allowing $C_1$ to discharge through the divider network and re-arm the circuit for the next morning.

---

## 📐 Mathematical Timing Analysis

The pump run duration ($t$) is governed by the RC charging equation toward the divider node voltage $V_s$:

$$t \approx R \cdot C \cdot \ln\left(\frac{V_s}{V_s - V_{th}}\right)$$

Where:
* **$R$** = Resistance setting of potentiometer $RV_1$ (up to $500\text{ k}\Omega$)
* **$C$** = Timing capacitance $C_1$ ($1000\text{ }\mu\text{F}$)
* **$V_s$** = Trigger node voltage under illumination ($\approx 3.0\text{ V}$)
* **$V_{th}$** = Darlington pair turn-on threshold ($\approx 1.4\text{ V}$)

At the maximum setting ($R = 500\text{ k}\Omega$), the circuit yields a theoretical watering duration of **$\approx 5\text{ minutes}$**, which can be linearly scaled down by adjusting $RV_1$.

---

## 🛠️ Bill of Materials (BOM) & Cost Breakdown

| Sl. | Component & Specification | Quantity | Unit Price (BDT) | Total (BDT) |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Breadboard (Solderless, 830 tie-points) | 1 pc | 90.00 | 90.00 |
| 2 | Electrolytic Capacitor ($1000\text{ }\mu\text{F}, 16\text{ V}$) | 1 pc | 10.00 | 10.00 |
| 3 | Relay ($5\text{ V DC}$, SPDT Changeover) | 1 pc | 25.00 | 25.00 |
| 4 | NPN Darlington Transistor ($\text{BC517}$) | 1 pc | 2.00 | 2.00 |
| 5 | NPN General-Purpose Transistor ($\text{BC547}$) | 2 pcs | 2.00 | 4.00 |
| 6 | Rectifier / Flyback Diode ($\text{1N4007}$) | 1 pc | 2.00 | 2.00 |
| 7 | Light Dependent Resistor (LDR, $5\text{ mm}$) | 1 pc | 10.00 | 10.00 |
| 8 | Potentiometer / Preset ($500\text{ k}\Omega$) | 1 pc | 25.00 | 25.00 |
| 9 | Carbon Film Resistor ($1\text{ k}\Omega, 1/4\text{ W}$) | 2 pcs | 0.50 | 1.00 |
| 10 | Carbon Film Resistor ($180\text{ }\Omega, 1/4\text{ W}$) | 2 pcs | 0.50 | 1.00 |
| 11 | Status LEDs ($5\text{ mm}$ — 1 Red, 1 Blue) | 2 pcs | 2.00 | 4.00 |
| 12 | Jumper Wires (Male-to-Male) | 1 set | 10.00 | 10.00 |
| 13 | DC Power Supply ($5\text{ V}$ Adapter / Battery Pack) | 1 pc | 100.00 | 100.00 |
| | **Estimated Total Prototype Cost** | | | **284.00 BDT** |

---

## ✨ Key Engineering Features

* **Galvanic Load Isolation:** The SPDT relay physically isolates the $5\text{ V}$ control logic from the pump's power supply, preventing electrical noise and shock hazards.
* **Inductive Kickback Suppression:** Freewheeling diode $D_1$ clamps reverse voltage transients when the relay coil switches off.
* **Visual State Diagnostics:** Dual indicator LEDs provide immediate feedback—**Red** on $\text{NC}$ for Standby and **Blue** on $\text{NO}$ for Active Pumping.
* **Zero Firmware Overhead:** Immune to microcontroller brownouts, clock drift, or code hangs.

---

## 🎓 Academic Context & Team

Developed as a sessional project for **Course EEE-2302 (Electronics I Sessional)** at the **Department of Electrical and Electronic Engineering, International Islamic University Chittagong (IIUC)**.

* **Team Members:**
  * **Ashraful Islam Chowdhury Miad** (ID: `ET253062`)
  * **Mahmudul Hasan Shahol** (ID: `ET253061`)
  * **Muntasim Fuad** (ID: `ET253081`)
* **Supervised By:** Fazle Rabbi, Lecturer, Dept. of EEE, IIUC
