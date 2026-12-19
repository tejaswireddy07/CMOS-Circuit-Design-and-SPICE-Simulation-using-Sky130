# Day 1: CMOS Circuit Design and SPICE Simulation using Sky130

## Overview

Day 1 focuses on understanding MOSFET fundamentals and analysing NMOS transistor characteristics through theoretical concepts and practical SPICE simulations.

The study begins with the importance of circuit-level simulation in VLSI design, followed by NMOS transistor structure, threshold voltage, body effect, resistive-region operation, saturation-region operation and drain-current equations.

The theoretical concepts are then verified using the **Sky130 PDK and Ngspice simulator**, where an NMOS transistor is simulated to obtain its drain current versus drain-to-source voltage (ID–VDS) characteristics.

## 1. Introduction to Circuit Design and SPICE

Modern digital circuits are designed using CMOS technology, which combines NMOS and PMOS transistors to implement logic gates and other integrated circuit components.

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate electronic circuits and study their electrical behaviour before physical fabrication.

### Why are SPICE simulations important?

- Analyse transistor voltage and current characteristics.
- Study circuit behaviour under different operating conditions.
- Understand propagation delay and transistor performance.
- Evaluate the effect of transistor dimensions (W/L).
- Generate accurate device-level characteristics.
- Support standard-cell characterization and timing analysis.

SPICE simulations are particularly important because transistor behaviour changes with input voltage, output load, process conditions and temperature.

---

## 2. NMOS Transistor Fundamentals

An NMOS transistor is a four-terminal semiconductor device.

Its four terminals are:

- Drain (D)
- Gate (G)
- Source (S)
- Bulk (B)

The gate voltage controls the formation of an inversion channel between the source and drain.

### NMOS Channel Formation

When a positive voltage is applied to the gate, holes near the semiconductor surface are repelled. As the gate voltage increases, electrons accumulate near the surface and form an inversion channel.

When the gate-to-source voltage reaches the threshold voltage, a conducting channel is formed.

### Important Parameters

| Parameter | Description |
| --------- | ----------------------- |
| VGS | Gate-to-source voltage |
| VDS | Drain-to-source voltage |
| VSB | Source-to-body voltage |
| VT | Threshold voltage |
| W | Channel width |
| L | Channel length |
| ID | Drain current |

---

## 3. Threshold Voltage and Body Effect

Threshold voltage is the minimum gate-to-source voltage required to form a strong inversion channel in an NMOS transistor.

The threshold voltage changes with the source-to-body voltage due to the body effect.

### Body Effect Equation

```text
VT = VT0 + γ · ( √(2φF + VSB) − √(2φF) )
```

Where:

- VT0 = Threshold voltage at zero body bias.
- γ = Body-effect coefficient.
- ϕF = Fermi potential.
- VSB = Source-to-body voltage.

### Key Observation

As VSB increases, the reverse bias between the source and body increases. This increases the depletion-region width and raises the threshold voltage.

---

## 4. NMOS Resistive Region of Operation

When the NMOS transistor is ON and the drain-to-source voltage is sufficiently small, it operates in the linear or resistive region.

### Operating Condition

```text
VGS > VT
```

```text
VDS < VGS - VT
```

In this region, the transistor behaves approximately like a voltage-controlled resistor.

### Channel Voltage

The channel voltage varies from source to drain.

- At the source: V(x) = 0
- At the drain: V(x) = VDS

The effective gate-to-channel voltage is:

```text
VGC(x) = VGS - V(x)
```

The channel charge decreases from source to drain because the local gate-to-channel voltage decreases.

---

## 5. NMOS Saturation Region of Operation

As VDS increases, the channel becomes narrower near the drain.

When the drain-end gate-to-channel voltage reaches the threshold voltage, pinch-off occurs.

### Saturation Boundary

```text
VDS(sat) = VGS - VT
```

### Saturation Condition

```text
VDS ≥ VGS - VT
```

In the ideal long-channel model, the drain current becomes approximately independent of VDS after the transistor enters saturation.

---

## 6. Drain Current Derivation

The drain current is related to the inversion charge, carrier mobility and electric field along the channel.

### Channel Charge

```text
Qi(x) = -Cox · [VGS - V(x) - VT]
```

where:

```text
Cox = εox / tox
```

### Linear Region Drain Current

```text
ID = μn · Cox · (W/L) · [(VGS - VT) · VDS - VDS²/2]
```

Valid for:

```text
VDS ≤ VGS - VT
```

Defining:

```text
kn = μn · Cox · (W/L)
```

The equation becomes:

```text
ID = kn · [(VGS - VT) · VDS - VDS²/2]
```

### Saturation Region Drain Current

For an ideal long-channel NMOS:

```text
ID,sat = (kn / 2) · (VGS - VT)²
```

Equivalent expression:

```text
ID,sat = (1/2) · μn · Cox · (W/L) · (VGS - VT)²
```

These equations provide the theoretical foundation for analysing the ID–VDS characteristics.

---

## 7. Introduction to SPICE Netlists

A SPICE netlist is a text-based description of an electronic circuit.

It specifies:

- Circuit components.
- Node connections.
- Component values.
- Transistor models.
- Simulation commands.

### MOSFET Netlist Syntax

```spice
Mname Drain Gate Source Bulk Model W=value L=value
```

The MOSFET terminal order is:

**D – G – S – B**

### Other Component Syntax

Resistor:

```spice
Rname Node1 Node2 Resistance
```

Voltage source:

```spice
Vname PositiveNode NegativeNode Voltage
```

In SPICE, node `0` represents ground.

---

## 8. Sky130 PDK and Ngspice

### Sky130 PDK

PDK stands for Process Design Kit.

The Sky130 PDK provides technology-specific information and transistor models required for circuit design and simulation.

The NMOS model used in this lab is:

```text
sky130_fd_pr__nfet_01v8
```

### Process Corners

| Corner | Description |
| ------ | --------------- |
| TT | Typical-Typical |
| SS | Slow-Slow |
| FF | Fast-Fast |

These corners represent different transistor performance conditions caused by manufacturing variations.

### Ngspice

Ngspice is an open-source circuit simulator used to perform SPICE-based circuit analysis.

It supports different types of analyses, including:

- Operating point analysis.
- DC sweep analysis.
- Transient analysis.
- AC analysis.

---

## 9. Practical Lab Implementation

### Objective

To simulate an NMOS transistor using the Sky130 technology model and generate its ID–VDS output characteristics using Ngspice.

### Step 1: Clone the Workshop Repository

```bash
git clone https://github.com/kunal123/sky130CircuitDesignWorkshop.git
```

### Step 2: Navigate to the Design Directory

```bash
cd sky130CircuitDesignWorkshop/design
```

### Step 3: Explore the Available Files

```bash
ls
```

The directory contains different SPICE files used for NMOS and CMOS inverter simulations.

### Step 4: Open the Day 1 SPICE Netlist

```bash
vim day1_nfet_idvds_L2_W5.spice
```

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc
.end
```

The netlist contains the NMOS transistor declaration, model library, voltage sources and DC simulation commands.

### Step 5: Execute the Simulation

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

Ngspice reads the netlist and performs the specified circuit simulation.

### Step 6: Display Available Vectors

```spice
display
```

This command displays the available voltage and current vectors.

### Step 7: Plot Drain Current

To display the current in the positive direction:

```spice
plot -vdd#branch
```

This changes only the displayed sign, not the actual circuit behaviour.

---

## 10. Simulation Results and Observations

### NMOS ID–VDS Characteristics

The DC sweep simulation generates multiple output-characteristic curves for different gate-voltage conditions.

**Graph interpretation:**

- X-axis represents drain-to-source voltage (VDS).
- Y-axis represents drain current (ID).
- Drain current increases as VDS increases in the linear region.
- The current gradually approaches saturation.
- Higher gate-to-source voltage produces higher drain current.

### Experimental Observations

1. Successfully executed the NMOS SPICE netlist using Ngspice.
2. Loaded the Sky130 NMOS transistor model.
3. Performed DC sweep analysis.
4. Generated multiple ID–VDS characteristic curves.
5. Observed the transition from linear to saturation operation.
6. Identified the negative current sign convention of the VDD branch.
7. Used `plot -vdd#branch` to display the current with a positive sign.

### Output Waveform

The following waveform represents the final simulation result obtained during the lab.

<img width="1897" height="1010" alt="day1" src="https://github.com/user-attachments/assets/2624e1fb-5ec3-47c4-8a08-5034ae193f13" />

**Result:** The NMOS output characteristics are successfully generated using the Sky130 transistor model and Ngspice.

---

## 11. Key Learnings

- Understood the fundamentals of CMOS circuit design and SPICE simulation.
- Studied NMOS transistor structure and channel formation.
- Understood threshold voltage and body effect.
- Analysed resistive and saturation operating regions.
- Derived the NMOS drain-current equation.
- Learned SPICE netlist syntax and component declarations.
- Explored the Sky130 PDK and transistor model files.
- Performed DC sweep simulation using Ngspice.
- Generated and interpreted NMOS ID–VDS characteristics.

---

## 12. Conclusion

Day 1 successfully establishes the fundamentals of CMOS circuit design and transistor-level simulation.

The theoretical study of NMOS operation, threshold voltage, body effect and drain-current equations is verified through practical simulation using the Sky130 PDK and Ngspice.

The generated ID–VDS characteristics provide a practical understanding of NMOS behaviour across its operating regions.
