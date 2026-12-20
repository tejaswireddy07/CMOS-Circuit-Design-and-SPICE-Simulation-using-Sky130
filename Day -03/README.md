# Day 3: CMOS Circuit Design and SPICE Simulation using Sky130

## Overview

Day 3 focuses on the static and dynamic behaviour of CMOS inverters using SPICE simulations.

The study covers Voltage Transfer Characteristics (VTC), switching threshold voltage, transistor sizing, operating regions, transient analysis, propagation delay and CMOS inverter switching characteristics.

Practical experiments are performed using the Sky130 PDK and Ngspice.

## Table of Contents

1. CMOS Inverter VTC
2. Effect of Transistor Sizing
3. Switching Threshold Voltage
4. CMOS Inverter Operating Regions
5. Switching Threshold Derivation
6. Transient Analysis
7. Propagation Delay
8. CMOS Inverter Switching Characteristics and Clock Buffer Design
9. Important Equations
10. Practical Lab Implementation
11. Simulation Results
12. Key Learnings

---

## 1. CMOS Inverter VTC

A CMOS inverter consists of one PMOS and one NMOS transistor connected in a complementary configuration.

- PMOS source is connected to VDD.
- NMOS source is connected to ground.
- Both gates are connected to the input.
- Both drains are connected to the output.

### Inverter Operation

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| LOW | ON | OFF | HIGH |
| HIGH | OFF | ON | LOW |

### Voltage Transfer Characteristics

VTC represents the relationship between input voltage and output voltage.

```text
Vout = f(Vin)
```

When input voltage increases, output voltage decreases.

The VTC curve contains three broad regions:

1. Output HIGH region.
2. Switching transition region.
3. Output LOW region.

### DC Sweep

```spice
.dc Vin 0 1.8 0.01
```

The input voltage is swept from 0 V to 1.8 V with a step size of 0.01 V.

---

## 2. Effect of Transistor Sizing

The relative dimensions of PMOS and NMOS determine their drive strengths and influence inverter switching behaviour.

PMOS generally has lower carrier mobility than NMOS. Therefore, PMOS is often made wider to compensate for its lower drive strength.

### Transistor Sizing Parameters

The transistor aspect ratio is:

```text
Aspect Ratio = W/L
```

Where:

- W = Transistor width.
- L = Transistor channel length.

### Effect of Increasing PMOS Width

- PMOS pull-up strength increases.
- Output charging becomes faster.
- Rise propagation delay decreases.
- Switching threshold moves towards a higher input voltage.
- Fall delay can increase relative to the NMOS pull-down strength.

### Important Relationships

```text
PMOS Width ↑  → Pull-up Strength ↑

PMOS Width ↑  → Rise Delay ↓

PMOS Width ↑  → Switching Threshold ↑
```

Similarly:

```text
NMOS Width ↑  → Pull-down Strength ↑

NMOS Width ↑  → Fall Delay ↓

NMOS Width ↑  → Switching Threshold ↓
```

---

## 3. Switching Threshold Voltage (VM)

Switching threshold is the input voltage at which the inverter input and output voltages are equal.

```text
Vin = Vout = VM
```

It is identified from the intersection of the VTC curve and the reference line:

```text
Vout = Vin
```

### Effect of Transistor Strength

A stronger PMOS shifts the switching threshold towards a higher input voltage.

A stronger NMOS shifts the switching threshold towards a lower input voltage.

```text
Stronger PMOS → Higher VM

Stronger NMOS → Lower VM
```

The switching threshold depends on:

- PMOS and NMOS aspect ratios.
- Carrier mobility.
- Threshold voltages.
- Supply voltage.
- Transistor operating conditions.

---

## 4. CMOS Inverter Operating Regions

A CMOS inverter has five operating regions depending on the input voltage and the operating conditions of PMOS and NMOS.

| Region | NMOS | PMOS | Behaviour |
|---|---|---|---|
| 1 | Cut-off | Linear | Output HIGH |
| 2 | Saturation | Linear | Output starts decreasing |
| 3 | Saturation | Saturation | Switching region |
| 4 | Linear | Saturation | Output approaches LOW |
| 5 | Linear | Cut-off | Output LOW |

### Region 1: NMOS Cut-off, PMOS Linear

- NMOS is OFF.
- PMOS is ON.
- Output is approximately VDD.

### Region 2: NMOS Saturation, PMOS Linear

- NMOS starts conducting.
- PMOS continues conducting.
- Output voltage starts decreasing.

### Region 3: Both Transistors in Saturation

- NMOS operates in saturation.
- PMOS operates in saturation.
- Both transistor currents balance at the output.

This is the important region for switching-threshold derivation.

### Region 4: NMOS Linear, PMOS Saturation

- NMOS operates in the linear region.
- PMOS operates in saturation.
- Output voltage approaches ground.

### Region 5: NMOS Linear, PMOS Cut-off

- NMOS is ON.
- PMOS is OFF.
- Output is approximately zero.

---

## 5. Switching Threshold Derivation

At the switching threshold:

```text
Vin = Vout = VM
```

Both transistors operate in saturation under the long-channel square-law model assumptions.

### Step 1: NMOS Saturation Current

```text
IDN = (βn/2) × (VGSN - VTN)²
```

At the switching threshold:

```text
VGSN = VM
```

Therefore:

```text
IDN = (βn/2) × (VM - VTN)²
```

### Step 2: PMOS Saturation Current Magnitude

```text
|IDP| = (βp/2) × (VSGP - |VTP|)²
```

At the switching threshold:

```text
VSGP = VDD - VM
```

Therefore:

```text
|IDP| = (βp/2) × (VDD - VM - |VTP|)²
```

### Step 3: Apply Current Balance

At the inverter output, the PMOS and NMOS current magnitudes are equal.

```text
IDN = |IDP|
```

Substituting the current equations:

```text
(βn/2) × (VM - VTN)²

=

(βp/2) × (VDD - VM - |VTP|)²
```

Cancelling the common factor:

```text
βn × (VM - VTN)²

=

βp × (VDD - VM - |VTP|)²
```

Taking square roots:

```text
√βn × (VM - VTN)

=

√βp × (VDD - VM - |VTP|)
```

### Step 4: Rearranging

```text
VM × (√βn + √βp)

=

√βn × VTN

+

√βp × (VDD - |VTP|)
```

### Final Switching Threshold Equation

```text
VM = [√βn × VTN + √βp × (VDD - |VTP|)]
     / (√βn + √βp)
```

Where:

```text
βn = μn × Cox × (Wn/Ln)

βp = μp × Cox × (Wp/Lp)
```

### Velocity-Saturation Model

The lecture also discusses a simplified velocity-saturation current model:

```text
ID = k × [Vgt × VDSAT - VDSAT²/2]
```

Where:

```text
Vgt = VGS - VT
```

The relative PMOS and NMOS strength ratio is:

```text
R = (kp × VDSATP) / (kn × VDSATN)
```

Using the lecture's simplified model:

```text
VM = (R × VDD)/(1 + R)
```

The transistor parameters are:

```text
kp = μp × Cox × (Wp/Lp)

kn = μn × Cox × (Wn/Ln)
```

The square-law and velocity-saturation equations represent different transistor models and should not be mixed in one derivation.

---

## 6. CMOS Inverter Transient Analysis

Transient analysis studies how input and output voltages change with time.

A pulse input is applied to the CMOS inverter to observe its switching response.

### Pulse Input Syntax

```spice
PULSE(V1 V2 TD TR TF PW PER)
```

Where:

- V1 = Initial voltage.
- V2 = Pulse voltage.
- TD = Initial delay.
- TR = Rise time.
- TF = Fall time.
- PW = Pulse width.
- PER = Pulse period.

### Transient Simulation Command

```spice
.tran 0.1n 10n
```

The transient simulation calculates the circuit response over time.

### Waveform Behaviour

- Input LOW → Output HIGH.
- Input HIGH → Output LOW.
- Output transitions are not instantaneous.
- Load capacitance and transistor drive strength influence transition time.

The output waveform is the inverted version of the input waveform.

---

## 7. Propagation Delay

Propagation delay is the time difference between an input transition and its corresponding output transition.

It is measured using the 50% supply-voltage reference.

### Reference Voltage

```text
V50 = VDD/2
```

For VDD = 1.8 V:

```text
V50 = 1.8/2 = 0.9 V
```

### Rise Propagation Delay (tPLH)

The time taken by the output to change from LOW to HIGH after the input changes from HIGH to LOW.

```text
tPLH = Output rising crossing time
       - Input falling crossing time
```

### Fall Propagation Delay (tPHL)

The time taken by the output to change from HIGH to LOW after the input changes from LOW to HIGH.

```text
tPHL = Output falling crossing time
       - Input rising crossing time
```

### Average Propagation Delay

```text
tp = (tPLH + tPHL)/2
```

### Factors Affecting Propagation Delay

- PMOS and NMOS drive strength.
- Output load capacitance.
- Transistor dimensions.
- Input transition time.
- Supply voltage.

A stronger PMOS generally improves the output rising transition, while a stronger NMOS generally improves the output falling transition.

---

## 8. CMOS Inverter Switching Characteristics and Clock Buffer Design

The lecturer compares different PMOS-to-NMOS sizing ratios and observes their effect on rise delay, fall delay and switching threshold.

### PMOS and NMOS Sizing Ratio

```text
Sizing Ratio = (Wp/Lp)/(Wn/Ln)
```

The PMOS width is increased while the NMOS dimensions remain constant.

### Simulation Comparison Table

| PMOS Sizing | NMOS W/L | PMOS W/L | Rise Delay | Fall Delay | VM |
|---|---:|---:|---:|---:|---:|
| 1× | 1.5 | 1.5 | 148 ps | 71 ps | 0.99 V |
| 2× | 1.5 | 3.0 | 80 ps | 76 ps | 1.20 V |
| 3× | 1.5 | 4.5 | 57 ps | 80 ps | 1.25 V |
| 4× | 1.5 | 6.0 | 45 ps | 84 ps | 1.35 V |
| 5× | 1.5 | 7.5 | 37 ps | 88 ps | 1.40 V |

### Observations

1. Increasing PMOS width increases pull-up strength.
2. Rise delay decreases as PMOS width increases.
3. Fall delay increases in the compared configurations.
4. Switching threshold moves towards a higher voltage.
5. A suitable PMOS-to-NMOS ratio helps balance rise and fall delays.

### Balanced Inverter Configuration

From the comparison table, the 2× PMOS sizing configuration gives approximately balanced rise and fall delays.

```text
Rise Delay = 80 ps

Fall Delay = 76 ps

VM = 1.2 V
```

This configuration provides approximately equal rise and fall delays.

### Clock Inverter and Buffer Design

Balanced rise and fall delays are important in clock circuits.

Unequal rise and fall delays can cause clock duty-cycle distortion and affect clock pulse width.

Clock Tree Synthesis (CTS) builds a clock distribution network using clock buffers and clock cells.

Important requirements include:

- Controlled clock transitions.
- Balanced rise and fall delays.
- Suitable drive strength.
- Proper clock distribution to sequential elements.

### Clock Path vs Data Path

| Clock Path | Data Path |
|---|---|
| Distributes clock signals | Processes data signals |
| Balanced rise and fall delays are important | Delay optimisation is important |
| Uses clock buffers | Uses logic cells and buffers |
| Clock pulse shape must be maintained | Data transitions must meet timing constraints |

### Approximate PMOS Sizing Guideline

```text
Wp/Wn ≈ 2.5
```

This is an approximate sizing guideline. Actual sizing depends on the technology, transistor models and timing requirements.

---

## 9. Important Equations

### 1. Transistor Aspect Ratio

```text
Aspect Ratio = W/L
```

### 2. PMOS Aspect Ratio

```text
Wp/Lp = 0.84/0.15 = 5.6
```

### 3. NMOS Aspect Ratio

```text
Wn/Ln = 0.36/0.15 = 2.4
```

### 4. Switching Threshold

```text
Vin = Vout = VM
```

### 5. NMOS Saturation Current

```text
IDN = (βn/2) × (VM - VTN)²
```

### 6. PMOS Saturation Current Magnitude

```text
|IDP| = (βp/2) × (VDD - VM - |VTP|)²
```

### 7. Current Balance

```text
IDN = |IDP|
```

### 8. Transistor Parameters

```text
βn = μn × Cox × (Wn/Ln)

βp = μp × Cox × (Wp/Lp)
```

### 9. Square-Law Switching Threshold

```text
VM = [√βn × VTN + √βp × (VDD - |VTP|)]
     / (√βn + √βp)
```

### 10. Velocity-Saturation Current Model

```text
ID = k × [Vgt × VDSAT - VDSAT²/2]
```

### 11. Relative Strength Ratio

```text
R = (kp × VDSATP)/(kn × VDSATN)
```

### 12. Velocity-Saturation Switching Threshold

```text
VM = (R × VDD)/(1 + R)
```

### 13. Reference Voltage

```text
V50 = VDD/2
```

### 14. Rise Propagation Delay

```text
tPLH = Output rising crossing time
       - Input falling crossing time
```

### 15. Fall Propagation Delay

```text
tPHL = Output falling crossing time
       - Input rising crossing time
```

### 16. Average Propagation Delay

```text
tp = (tPLH + tPHL)/2
```

### 17. Balanced Delay Condition

```text
tPLH ≈ tPHL
```

---

## 10. Practical Lab Implementation

### Objective

To simulate CMOS inverter DC transfer characteristics and transient response using the Sky130 PDK and Ngspice.

### Step 1: Navigate to the Design Directory

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

### Step 2: Run VTC Simulation

```bash
vim day3_inv_vtc_Wp084_Wn036.spice
```

```bash
ngspice day3_inv_vtc_Wp084_Wn036.spice
```

Plot output voltage against input voltage:

```spice
plot out vs in
```

### Step 3: Run Transient Simulation

```bash
vim day3_inv_tran_Wp084_Wn036.spice
```

```bash
ngspice day3_inv_tran_Wp084_Wn036.spice
```

Plot input and output against time:

```spice
plot out vs time in
```

---

## 11. Simulation Results

### Experiment 1: CMOS Inverter VTC

**Simulation File:**

`day3_inv_vtc_Wp084_Wn036.spice`

**Observations:**

1. Successfully executed the CMOS inverter DC simulation.
2. Generated the Voltage Transfer Characteristic.
3. Observed the output voltage decreasing as input voltage increases.
4. Identified the steep switching region.
5. Verified the complementary behaviour of PMOS and NMOS.

**Simulation Output:**

<img width="1673" height="920" alt="day 3 out vs in" src="https://github.com/user-attachments/assets/68f5e748-71b2-4ba1-8877-39ab2ad4b511" />

### Experiment 2: CMOS Inverter Transient Response

**Simulation File:**

`day3_inv_tran_Wp084_Wn036.spice`

**Observations:**

1. Successfully executed the transient simulation.
2. Applied a periodic input pulse.
3. Observed the input and output waveforms.
4. Verified that the output follows the inverted input.
5. Observed finite rise and fall transition times.
6. Observed the charging and discharging behaviour of the output load.

**Simulation Output:**

<img width="1612" height="906" alt="day3  out vs time in" src="https://github.com/user-attachments/assets/e4bab554-f97b-45b3-a4b1-450414d46add" />

---

## 12. Key Learnings

- Understood CMOS inverter static and dynamic behaviour.
- Analysed the Voltage Transfer Characteristic.
- Studied the five operating regions of a CMOS inverter.
- Understood switching threshold and transistor current balance.
- Studied square-law and velocity-saturation current models.
- Derived the switching-threshold equation.
- Analysed the effect of PMOS and NMOS sizing.
- Performed transient simulation using a pulse input.
- Understood rise and fall propagation delays.
- Compared different transistor sizing configurations.
- Learned the importance of balanced inverter sizing.
- Understood the connection between inverter sizing and clock buffer design.

---

## Conclusion

Day 3 establishes an understanding of CMOS inverter static and dynamic behaviour through theoretical analysis and practical SPICE simulations.

The VTC simulation demonstrates the relationship between input and output voltages, while transient analysis verifies the inverter switching response.

The study of transistor sizing, switching threshold, operating regions and propagation delay provides a foundation for understanding standard-cell design and clock distribution in VLSI physical design.
