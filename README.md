# 8-bit-breadboard-computer
Fully functional 8-bit TTL breadboard computer (SAP-1 architecture) with custom logic-level protection and power decoupling. Educational exhibit at the AUTH Physics Electronics Lab.

# 8-Bit Breadboard Computer (SAP-1 Architecture)

A fully functional 8-bit programmable TTL computer built from scratch on breadboards, based on the SAP-1 architecture and inspired by [Ben Eater](https://eater.net). 

Built and donated as an educational exhibit to the **Electronics Laboratory, Department of Physics, Aristotle University of Thessaloniki (AUTH)** (November 2026).

## Video Demonstration
* **Test Run (14 + 28 Calculation):** [Watch the live hardware execution on LinkedIn](https://lnkd.in/p/dHryxF6i)

## Hardware Modifications & Engineering Improvements
* **Logic-Level Protection (`1kΩ` LED Resistors):** Added `1kΩ` current-limiting resistors in series with indicator LEDs to prevent output voltage clamping (~2V) and preserve clean TTL `HIGH` logic levels (`>3.5V`) across the 8-bit W-Bus.
* **Power Distribution & Decoupling:** Reinforced 5V power rails across all breadboard modules with `0.1µF` decoupling capacitors placed directly next to ICs to eliminate switching glitches.

## Architecture & Specifications
* **Data Bus & Control:** Shared 8-bit W-Bus with 16-bit microcode control logic (`2x AT28C16` EEPROMs, 5 T-states per instruction).
* **Clock Module:** Adjustable `NE555` astable clock (`1 Hz` to `~300 Hz`) with monostable single-step debugging and `HLT` control.
* **Registers & ALU:** 8-bit A, B, and Instruction Registers (`74LS173`, `74LS245`), 8-bit Adder/Subtractor ALU (`74LS283`, `74LS86`) supporting two's complement arithmetic, and Carry (`CF`) / Zero (`ZF`) flags.
* **Memory & Output:** 16-byte Static RAM (`2x 74LS189`), 4-bit Program Counter (`74LS161`), and a multiplexed 4-digit 7-segment display (`AT28C16` decoder + `555` mux) supporting signed/unsigned modes.
* **Instruction Set (16 Opcodes):** Supports `NOP`, `LDA`, `ADD`, `SUB`, `STA`, `LDI`, `JMP`, `JC`, `JZ`, `OUT`, and `HLT`.

## Documentation & Schematics
* [Complete Hierarchical Circuit Schematics (PDF)](./schematics/8bit-computerCOLOR.pdf) – Full 12-page module schematics (Clock, ALU, Registers, RAM, MAR, PC, Control Logic, Output Display).
* [Quick-Start & Technical Specifications Guide – Greek (PDF)](./docs/8bit_breadboard_computer_guide.pdf) – Operating instructions and subsystem overview prepared for the AUTH Physics Electronics Lab.

## Author
**Alexandros-Nikolaos Bondarenko-Sidiropoulos**  
Undergraduate Physics Student, Aristotle University of Thessaloniki (AUTH)  
[LinkedIn](https://lnkd.in/p/dHryxF6i) | `ampontar@physics.auth.gr`
