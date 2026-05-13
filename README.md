# Smart Alert System - PCB Design

## 📌 Project Overview
A hardware design project of a smart alert system integrating PIR motion detection and temperature threshold monitoring. The system triggers visual and auditory alerts upon detecting unauthorized movement or crossing a predefined temperature threshold. Developed from initial schematic capture to a fully routable PCB layout.

## ⚙️ Core Components & Architecture
* **Motion Detection:** PIR Sensor
* **Temperature/Voltage Comparator:** LM358 Operational Amplifier
* **Logic Control:** CD4011 (NAND Gates) for multi-sensor trigger logic
* **Timing Control:** NE555 Timer configured in Monostable mode
* **Alerts:** Buzzer and LED indicator

## 💻 EDA Tools & Manufacturing Specifications
* **Design Software:** Altium Designer
* **PCB Specifications:** * 2-Layer Board (Top + Bottom routing)
    * Min Trace Clearance/Width: 0.15mm
    * Min Hole Size: 0.3mm
    * Material: FR-4, 1.6mm thickness, 1oz Copper
* **Manufacturing Readiness:** Fully verified via Design Rule Check (DRC) with 0 errors. Successfully generated and validated Gerber and NC Drill files for JLCPCB fabrication.

## 📸 Schematics & PCB Layout
<img width="690" height="538" alt="image" src="https://github.com/user-attachments/assets/a85186b9-ee9a-481d-9e22-36f3e7af24c3" />
<img width="787" height="562" alt="image" src="https://github.com/user-attachments/assets/e07da6f7-064b-4774-9e49-3841a12ddf1b" />

