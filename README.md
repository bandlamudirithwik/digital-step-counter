# Digital Step Counter (00–99)

A hardware-based digital step counter designed and built for the **EC1092E Digital System Lab** at the **National Institute of Technology (NIT) Calicut**. The system detects human footsteps using a piezoelectric sensor and displays the cumulative count from `00` to `99` on dual 7-segment displays.

## 🎯 Objective
To design and implement a sensor-driven digital counting system that converts mechanical footstep pressure into clean digital clock pulses without requiring a microcontroller.

## 🛠️ Hardware & Components
* **IC CD4026B (x2):** CMOS decade counter with integrated 7-segment display driver
* **Common Cathode 7-Segment Display (x2):** Visual numeric output (`00`–`99`)
* **Piezoelectric Sensor:** Transducer for detecting footstep pressure
* **Resistors:** 10 kΩ and 100 kΩ (for signal conditioning)
* **IC Trainer Kit & Breadboard:** Power supply and circuit assembly

## ⚙️ How It Works
1. **Sensor & Signal Conditioning Stage:** Mechanical pressure from each footstep causes the piezoelectric sensor to generate an analog voltage pulse. A resistor network (10 kΩ and 100 kΩ) conditions this pulse into a clean digital clock signal.
2. **Cascaded Counter Stage:** 
   * The conditioned pulse drives the clock input (`Pin 1`) of the first **CD4026B (`U1`)**, which tracks the **units digit (0–9)**.
   * When `U1` reaches `9`, its **Carry Out (`CO`, Pin 5)** triggers the clock input of the second **CD4026B (`U2`)**, incrementing the **tens digit (0–9)**.
3. **Display Stage:** Both ICs directly drive their respective common-cathode 7-segment displays (`Segments A–G`), counting up to 100 footsteps.

## 📄 Project Documentation
* Full schematic, IC pinouts, breadboard test photos, and lab report: [Project Report](./Digital%20Step%20Counter%20project%20report.pdf.docx)

## done by
* Bandlamudi Rithwik
