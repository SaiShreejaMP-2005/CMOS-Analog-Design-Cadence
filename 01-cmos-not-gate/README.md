# 01. CMOS NOT Gate Design Using Cadence Virtuoso

### ⚡ CMOS Inverter | Transistor-Level Design | Schematic | Layout

## 🔬 Overview

This experiment focuses on the design and implementation of a CMOS NOT Gate (Inverter) using Cadence Virtuoso.

A CMOS inverter is a fundamental digital circuit consisting of one PMOS and one NMOS transistor. It performs logical inversion by producing an output complementary to its input.

## 🎯 Aim

To design, simulate, and study the operation of a CMOS NOT Gate using Cadence Virtuoso and understand its transistor-level implementation and layout.

## ⚙️ Circuit Description

The CMOS inverter consists of two MOSFETs:

- **PMOS Transistor:** Connected between VDD and the output.
- **NMOS Transistor:** Connected between the output and GND.

Both transistor gates are connected to the input signal. The output is taken from their common connection.

## 🧮 Boolean Expression

\[
Y = \overline{A}
\]

## 📊 Truth Table

| Input (A) | Output (Y) |
|---|---|
| 0 | 1 |
| 1 | 0 |

## 🔌 Working Principle

**Case 1: Input LOW (A = 0)**
- PMOS transistor turns ON.
- NMOS transistor turns OFF.
- Output becomes HIGH (1).

**Case 2: Input HIGH (A = 1)**
- PMOS transistor turns OFF.
- NMOS transistor turns ON.
- Output becomes LOW (0).

## 🖥️ Design Using Cadence Virtuoso

1. Create a new library and cell.
2. Select the required PMOS and NMOS transistor models.
3. Create the transistor-level schematic.
4. Connect VDD, GND, input, and output terminals.
5. Check and save the schematic.
6. Configure the simulation and observe the output response.
7. Create the physical layout.
8. Perform applicable layout verification steps.

## 📂 Repository Structure

```text
01-cmos-not-gate/
│
├── README.md
├── schematic/
├── simulation/
└── layout/
```

## 🛠️ Tools and Technologies

- Cadence Virtuoso
- CMOS Technology
- PMOS and NMOS MOSFETs
- Cadence simulation environment

## 🧪 Simulation and Verification

The CMOS inverter is studied by applying LOW and HIGH input signals and observing the corresponding output response.

Available schematic, simulation, and layout screenshots are maintained in their respective folders.

## 📐 Layout Design

The physical layout of the CMOS inverter is created using PMOS and NMOS transistor structures.

**Concepts Covered:**
- Transistor placement
- Physical connections
- Metal interconnections
- Layout design rules
- Layout verification, where performed

## 🚀 Applications

- Digital logic circuits
- Signal inversion
- Buffer circuits
- CMOS logic design
- Digital integrated circuits

## 📚 Learning Outcomes

- Understanding CMOS inverter operation.
- Learning PMOS and NMOS transistor behaviour.
- Implementing transistor-level CMOS circuits.
- Performing schematic design using Cadence Virtuoso.
- Observing inverter input and output characteristics.
- Understanding CMOS physical layout concepts.

## ✅ Conclusion

The CMOS NOT Gate experiment provides practical understanding of transistor-level CMOS logic design using Cadence Virtuoso. It demonstrates the operation of PMOS and NMOS transistors and introduces schematic design, circuit simulation, and physical layout implementation.

---

⭐ **Part of my CMOS Analog Design and VLSI Learning Portfolio.** ⚡
