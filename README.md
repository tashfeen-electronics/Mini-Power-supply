# Small Power Supply Board
<img width="1068" height="602" alt="image" src="https://github.com/user-attachments/assets/fae7f17e-e0c9-41eb-8618-111bd490336a" />


A compact, dual-output DC power supply PCB designed in KiCad. Takes a 12V input and provides **selectable 5V or 3.3V output** via jumper-configurable headers — ideal for powering microcontrollers, sensors, and other low-voltage electronics from a single wall adapter.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![KiCad](https://img.shields.io/badge/KiCad-10.0-blue)

---

## ✨ Features

- **12V DC input** via barrel jack with integrated power switch (J5 + SW1)
- **Dual regulated rails**: 5V (LM7805) and 3.3V (LM317, resistor-set)
- **Jumper-selectable output voltage** — choose 5V or 3.3V without soldering
- **Two independent output points**, each individually selectable
- **Onboard LED indicator** for the 3.3V rail (power-good indication)
- **Screw terminal outputs** for easy field wiring
- Designed for low-noise, stable operation with proper input/output decoupling

---

## 🔌 How It Works

```
12V adapter → J6 (barrel jack + switch) → SW1 → PWR_input
                                                      │
                          ┌───────────────────────────┴───────────────────────────┐
                          ▼                                                       ▼
                  U2: LM7805 → 5V                                     U3: LM317 → 3.3V (+ LED indicator)
                          │                                                       │
                          └───────────────────────┬───────────────────────────────┘
                                                    ▼
                                J3 / J4 — jumper selects 5V or 3.3V
                                                    ▼
                                       J1 / J2 — PWR_output + GND
                                                    ▼
                                  J5 / J7 — screw terminal (final output)
```

12V is regulated independently into a 5V rail (LM7805) and a 3.3V rail (LM317). A 3-pin jumper header lets you choose which of the two regulated rails is routed to each output point — giving two independently configurable power outputs from a single board.

---

## ⚙️ Voltage Selection

Each output point (J3 or J4) is a 3-pin header:

| Pin 1 | Pin 2 (middle) | Pin 3 |
|:---:|:---:|:---:|
| 5V | PWR_output | 3.3V |

Use a 2-pin jumper cap to bridge:

- **Pins 1–2** → selects **5V** output
- **Pins 2–3** → selects **3.3V** output

> ⚠️ **Never bridge Pins 1 and 3 directly.** This shorts the 5V and 3.3V rails together and can damage the regulators. Always jumper an adjacent pair.

---

## 🧩 Connector Reference

| Ref | Function |
|-----|----------|
| J6  | 12V DC input (barrel jack w/ switch) |
| SW1 | Manual power switch |
| J3  | Voltage selector — output point 1 |
| J4  | Voltage selector — output point 2 |
| J1  | Selected output + GND (point 1) |
| J2  | Selected output + GND (point 2) |
| J5  | Screw terminal output (point 1) |
| J7  | Screw terminal output (point 2) |

---

## 🛠️ Key Components

| Ref | Part | Function |
|-----|------|----------|
| U2 | LM7805 | 5V linear regulator |
| U3 | LM317 | Adjustable regulator, set to 3.3V |
| R2, R3 | 330Ω / 560Ω | Feedback divider setting LM317 output |
| D1 | LED | 3.3V rail power indicator |
| C1, C2 | 10µF / 0.1µF | LM7805 input/output decoupling |
| C3 | 1µF | LM317 output stability |

---

## 📐 Specifications

| Parameter | Value |
|---|---|
| Input voltage | 12V DC |
| Output voltage | 5V or 3.3V (jumper-selectable) |
| Regulator ICs | LM7805, LM317 |
| Board size | A4 schematic sheet / see PCB outline |
| Design tool | KiCad 6.0.5 |

---

## 📂 Repository Structure

```
├── schematic/       # KiCad schematic files (.kicad_sch)
├── pcb/              # KiCad PCB layout (.kicad_pcb)
├── gerbers/           # Fabrication output (Gerbers, drill files)
├── docs/               # Datasheets, reference images
└── README.md
```

*(Adjust this section to match your actual folder layout.)*

---

## 📋 Datasheets

- LM7805: [Vishay HCF7805-D datasheet](https://www.vishay.com/PowerSolutions/document/HCF7805-D.PDF)
- LM317: [TI LM317 datasheet](https://www.ti.com/lit/ds/symlink/lm317.pdf)

---

## 🚀 Getting Started

1. Clone this repository.
2. Open the `.kicad_sch` / `.kicad_pcb` files in **KiCad 6.0.5** or later.
3. Review the schematic and BOM before ordering parts.
4. Generate Gerbers via **File → Fabrication Outputs** for PCB manufacturing.

---

## 📝 Revision

| Rev | Date | Notes |
|-----|------|-------|
| First | 13/07/2026 | Initial release |

---

## 📄 License

This project is open-source. Add your preferred license here (e.g., MIT, CERN-OHL).

---

## 👤 Author

**Tashfeen Electronics**
