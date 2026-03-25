<div align="center">
  
# Low-Power Conditional-Capture Flip-Flop (32nm CMOS)
**VLSI Design & Power Optimization in Electric**

[![Technology](https://img.shields.io/badge/Node-32nm_CMOS-00599C.svg?style=flat-square)](#)
[![Voltage](https://img.shields.io/badge/Supply-1.0V-E7352C.svg?style=flat-square)](#)
[![Tool](https://img.shields.io/badge/EDA-Electric_VLSI-blue.svg?style=flat-square)](#)

*A custom VLSI architecture achieving ultra-low clock power via conditional-capture mechanisms and XOR-based mismatch control.*

</div>

---

## 📌 Abstract
This repository contains the Electric VLSI workspace (`.jelib`) and research documentation for two proposed design improvements for low-power Conditional-Capture Flip-Flops (CCFFs) implemented in 32-nm CMOS at 1.0 V. 

Conventional Master-Slave flip-flops consume dynamic power on every clock edge even when the input data (D) does not change. This project mitigates redundant switching by disabling internal evaluation when the input data matches the stored output state. 

**Developed at Birzeit University, Department of Electrical and Computer Engineering.**
**Authors:** Mohammad Shamasneh, Ruba Aldaghamin, Haytham Shehadeh

## ⚙️ Proposed Architectures

### 1. The Min-Size CCFF
The first design minimizes transistor sizing in a reference CCFF topology. This strategy targets lower internal switching energy by reducing parasitic capacitance and layout area, while preserving the original conditional-capture behavior. 

### 2. The Improved CCFF (XOR-Based)
Designed from scratch, this topology replaces standard static CMOS logic with a compact transmission-gate XOR comparator to generate a mismatch control signal. 
* **Operation:** It disables internal evaluation when `D = Q` and enables capture only when `D != Q`.
* **Efficiency:** This reduces the total transistor count to 19 (compared to 26 in the baseline).
* **Result:** Achieves an ultra-low clock power of 0.05 nW, representing an approximate 99% reduction versus the 5.1 nW Master-Slave baseline.

---

## 📊 Performance & Simulation Results
All designs were implemented and simulated using the Electric VLSI Design System. Transient simulations were executed over a 0.2 µs interval with a 0.5 fF output load capacity.

### Architecture Comparison (32 nm, 1.0 V)
| Parameter | Improved CCFF | Min-Size CCFF | Master-Slave (Baseline) |
| :--- | :--- | :--- | :--- |
| **Transistor Count** | 19 | 26 | 26 |
| **Clock Power** | 0.05 nW | 0.68 nW | 5.1 nW |
| **Total Dynamic Power** | 2.2 µW | 0.11 µW | 10.04 µW |
| **Clk-to-Q Delay** | 1.32 ns | 0.1 ns | 0.08 ns |
| **Setup Time** | -90 ps | -50 ps | 50 ps |
| **Area** | 151.5 nm x 96 nm | 174.5 nm x 177.5 nm | 433 nm x 125.5 nm |

*Summary: The Min-Size CCFF offers a balanced option with a small clk-to-Q delay, while the Improved CCFF targets ultra-low clock power and physical footprint at the cost of increased clk-to-Q delay.*

---

## 📐 Physical Layouts
*(Note: Replace the placeholder links below with the actual screenshots of your Electric VLSI layouts)*

<div align="center">
  <img src="path/to/your/Improved_CCFF_Layout.png" width="45%" alt="Improved CCFF Layout">
  <img src="path/to/your/RegisterBank_Layout.png" width="45%" alt="16-Bit Register Bank">
  <p><i>Left: Improved CCFF (151.5nm x 96nm). Right: Scaled 16-bit register bank implementation.</i></p>
</div>

## 📂 Repository Contents
* `/cad/` - Contains the Electric VLSI `.jelib` workspace file.
* `/docs/` - Contains the full IEEE-format research paper detailing the schematic design, simulation waveforms, and power analysis.
