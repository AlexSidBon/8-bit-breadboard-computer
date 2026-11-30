# 8-Bit Breadboard Computer (SAP-1 Architecture)
**Educational Exhibit of Digital Systems & Electronics | Electronics Laboratory — Department of Physics, AUTH**

---

## 1. Architecture Block Diagram & 8-Bit Data Bus
8-bit TTL architecture (SAP-1) featuring a shared 8-bit data bus (W-Bus), 16-bit microcode control logic (EEPROMs), and a multiplexed 4-digit output display.

* **Clock Module:** NE555 (Astable / Single-Step) + `HLT`
* **Program Counter:** 4-Bit (`74LS161`) | `CO`, `J`, `CE`
* **Memory Address Register (MAR):** 4-Bit (`74LS173`) + DIP Programmer
* **16x8 Static RAM:** `2x 74LS189` + `74LS245` | `RI`, `RO`
* **Instruction Register:** 8-Bit (`2x 74LS173`) | `II`, `IO`
* **Control Logic:** `2x AT28C16` EEPROM (16-Bit)
* **Register A (Accumulator):** `2x 74LS173` + `74LS245` | `AI`, `AO`
* **8-Bit ALU (ADD/SUB):** `2x 74LS283` + `74LS86` | `EO`, `SU`
* **Register B:** `2x 74LS173` + `74LS245` | `BI`
* **Flags Register:** Carry (`CF`) & Zero (`ZF`) | `FI`
* **Output Display:** 4x 7-Segment Displays (`AT28C16` Decoder + `555` Mux) | Signed / Unsigned | `OI`

---

## 2. Quick-Start Guide

> **POWER SUPPLY WARNING:** Power **EXCLUSIVELY** with **5.0V DC** (maximum 5.25V for 74LS-series TTL). Set the bench power supply current limit to **1.0A – 1.2A** (typical draw ~650–850 mA) and verify polarity (+5V / GND) before powering on.

### Demonstration Execution Steps
1. **Switch Check:** Ensure the RAM module switch is set to the **RUN** position (not `PROG`).
2. **Initialization (Reset):** Press the **RESET** button to zero out the Program Counter (PC), Instruction Register (IR), and T-state counter.
3. **Single-Step Mode:** Flip the Clock selector to the manual position and press the pulse button repeatedly to observe the *Fetch – Decode – Execute* cycles on the LEDs.
4. **Automatic Execution (Astable):** Move the selector to the automatic clock position and adjust the frequency via the potentiometer (`1 Hz` to `~300 Hz`).

### Hardware Engineering Improvements
* **Logic-Level Protection (`1kΩ` LED Resistors):** Unlike the original reference design, `1kΩ` current-limiting resistors were added in series with every LED. This prevents output voltage clamping at ~2V and maintains clean TTL `HIGH` logic levels (`>3.5V`) across the data bus.
* **Power Distribution & Decoupling:** Reinforced power rails across all breadboards with `0.1µF` decoupling capacitors placed near ICs to eliminate switching glitches.
* **Instruction Set (16 Opcodes):** Supports `NOP`, `LDA`, `ADD`, `SUB`, `STA`, `LDI`, `JMP`, `JC`, `JZ`, `OUT`, and `HLT`.

---

## 3. Core Technical Specifications & Subsystems

| Subsystem | Integrated Circuits (ICs) | Function / Control Signals |
| :--- | :--- | :--- |
| **Clock & Control Logic** | `3x NE555`, `74LS04`, `74LS08`, `74LS32`, `74LS161`, `2x AT28C16` | Astable/Monostable pulses, 5 T-states/instruction, 16 control lines |
| **Registers (A, B, IR) & ALU** | `6x 74LS173`, `2x 74LS245`, `2x 74LS283`, `2x 74LS86`, `74LS00` | 8-bit registers, two's complement addition/subtraction, Flags (`CF`, `ZF`) |
| **RAM, MAR, PC & Output** | `2x 74LS189`, `74LS157`, `74LS161`, `74LS273`, `AT28C16` | 16 Bytes RAM, 4-bit addressing, 4x 7-Segment (Signed/Unsigned) |

---

**Build, Modifications & Donation:** Alexandros-Nikolaos Bondarenko-Sidiropoulos (AEM: 15478) | Undergraduate Physics Student, AUTH (`ampontar@physics.auth.gr`) | November 2026  
**Video Demo:** [Watch on LinkedIn]((https://lnkd.in/p/dHryxF6i)) | **Reference:** Based on the SAP-1 architecture (Ben Eater — `eater.net/8bit`)
