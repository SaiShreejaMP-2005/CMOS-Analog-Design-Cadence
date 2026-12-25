# 02. CMOS NOR Gate Design Using Cadence Virtuoso

### ⚡ CMOS NOR Gate | Transistor-Level Design | Schematic | Simulation | Layout

## 🔬 Overview

This experiment focuses on the design and implementation of a 2-input CMOS NOR Gate using Cadence Virtuoso.

A NOR Gate is a universal logic gate that produces a HIGH output only when both inputs are LOW. The CMOS implementation uses PMOS and NMOS transistors arranged in complementary pull-up and pull-down networks.

## 🎯 Aim

To design, simulate, and study a 2-input CMOS NOR Gate using Cadence Virtuoso and understand its transistor-level implementation, test circuit, and physical layout.

## ⚙️ Circuit Description

The CMOS NOR Gate consists of four MOSFETs:

- **Two PMOS transistors:** Connected in series to form the pull-up network.
- **Two NMOS transistors:** Connected in parallel to form the pull-down network.

The inputs A and B control the corresponding PMOS and NMOS transistors. The output is taken from the common connection between the pull-up and pull-down networks.

## 🧮 Boolean Expression

\[
Y = \overline{A+B}
\]

## 📊 Truth Table

| Input A | Input B | Output Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

## 🔌 Working Principle

**Case 1: A = 0, B = 0**
- Both PMOS transistors turn ON.
- Both NMOS transistors turn OFF.
- Output becomes HIGH (1).

**Case 2: A = 0, B = 1**
- One PMOS transistor turns OFF.
- One NMOS transistor turns ON.
- Output becomes LOW (0).

**Case 3: A = 1, B = 0**
- One PMOS transistor turns OFF.
- One NMOS transistor turns ON.
- Output becomes LOW (0).

**Case 4: A = 1, B = 1**
- Both PMOS transistors turn OFF.
- Both NMOS transistors turn ON.
- Output becomes LOW (0).

## 🖥️ Design Using Cadence Virtuoso

1. Create a new library and cell.
2. Select the required PMOS and NMOS transistor models.
3. Design the CMOS NOR Gate schematic.
4. Connect the PMOS transistors in series.
5. Connect the NMOS transistors in parallel.
6. Add input, output, VDD, and GND connections.
7. Check and save the schematic.
8. Create a separate test circuit to apply input combinations.
9. Configure the simulation and observe the output response.
10. Create the physical layout.
11. Perform applicable layout verification steps.

## 📂 Repository Structure

```text
02-cmos-nor-gate/
│
├── README.md
│
├── schematic/
│
├── test-circuit/
│
├── simulation/
│
└── layout/
```

## 🛠️ Tools and Technologies

- Cadence Virtuoso
- CMOS Technology
- PMOS and NMOS MOSFETs
- Cadence simulation environment

## 🧪 Simulation and Verification

The NOR Gate is studied by applying all four possible input combinations and observing the corresponding output response.

The test circuit is used to provide input signals to the NOR Gate during simulation.

Schematic, test-circuit, simulation, and layout evidence are maintained in their respective folders.

## 📐 Layout Design

The physical layout of the CMOS NOR Gate is created using PMOS and NMOS transistor structures.

**Concepts Covered:**
- PMOS and NMOS placement
- Series and parallel transistor connections
- Metal interconnections
- Layout design rules
- Layout verification, where performed

## 🚀 Applications

- Digital logic circuits
- Control logic
- CMOS integrated circuits
- Logic implementation
- Digital system design

## 📚 Learning Outcomes

- Understanding CMOS NOR Gate operation.
- Learning PMOS and NMOS transistor configurations.
- Understanding pull-up and pull-down networks.
- Implementing CMOS logic at transistor level.
- Creating test circuits for simulation.
- Performing schematic design using Cadence Virtuoso.
- Understanding physical layout concepts.
- Observing logic behaviour through simulation.

## ✅ Conclusion

The CMOS NOR Gate experiment provides practical understanding of transistor-level CMOS logic design using Cadence Virtuoso. It demonstrates the use of complementary PMOS and NMOS networks to implement a universal logic gate and provides hands-on experience with schematic design, test-circuit development, simulation, and physical layout.

---

⭐ **Part of my CMOS Analog Design and VLSI Learning Portfolio.** ⚡
