# sap1-8bit-cpu-simulator
# SAP-1 8-Bit Computer (Digital Logic Simulator)  A bus-organized 8-bit CPU built and simulated in **Digital**, implementing Albert Paul Malvino's Simple (SAP-1) architecture.  
<img width="1268" height="767" alt="image" src="https://github.com/user-attachments/assets/98d8a1c3-3a33-4ffd-865f-31100016e23b" />

## Architecture & Features
- **Control Unit:** 7-bit addressed `128×12` Control ROM paired with a Modulo-6 T-state counter (`T1–T6`) driving the fetch-decode-execute cycle.
- **Datapath:** 4-bit Program Counter (`PC`), 4-bit Memory Address Register (`MAR`), `16×8` RAM, 8-bit Instruction Register (`IR`), Accumulator (`ACC_A`), `B` Register, and an 8-bit Adder/Subtractor ALU.
- **Instruction Set:** Supports `LDA`, `ADD`, `SUB`, `OUT`, and `HLT`.

## Verification Program
The pre-loaded RAM executes a 4-instruction test routine (`14 + 28 = 42`):

| Address | Hex | Assembly | Operation |
| :--- | :--- | :--- | :--- |
| `0x0` | `06` | `LDA 6` | Load value at address `0x6` (`14`) into Accumulator A |
| `0x1` | `17` | `ADD 7` | Add value at address `0x7` (`28`) to Accumulator A |
| `0x2` | `E0` | `OUT` | Latch result (`42`) into Output Register |
| `0x3` | `F0` | `HLT` | Halt the system clock |

## Files Included
- `sap1_full_cpu.dig` — Complete circuit schematic for [Digital](https://github.com).
- `SAP1_Project_Documentation_and_Study_Guide.pdf` — Full architecture breakdown, step-by-step build guide, and microcode reference.
- `sap1_simulation.png` — Screenshot of the completed CPU execution showing `RESULT = 42`.
