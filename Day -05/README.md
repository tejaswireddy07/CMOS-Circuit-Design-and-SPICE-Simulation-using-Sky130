# Day 5 – Power Supply Scaling and Device Variation

## Overview

Day 5 focuses on Power Supply Scaling and Device Variation in CMOS circuits. The session explains how changing the supply voltage affects inverter gain, energy consumption and performance. It also covers fabrication-related variations such as etching and oxide thickness variation, and their effects on MOS transistor characteristics.

The practical work uses Ngspice to analyse CMOS inverter Voltage Transfer Characteristics (VTC) and compare inverter behaviour under different supply voltages.

### Topics Covered

- Power Supply Scaling
- CMOS inverter operation at different supply voltages
- SPICE simulation and netlist
- Voltage Transfer Characteristics (VTC)
- Voltage gain comparison
- Energy consumption
- Performance impact
- Sources of process variation
- Etching process variation
- Oxide thickness variation
- Device variation
- Strong PMOS and weak NMOS
- Weak PMOS and strong NMOS
- Effect of variation on VTC and noise margins
- Ngspice practical experiments

---

## 1. Power Supply Scaling

Power Supply Scaling involves reducing the supply voltage (VDD) while observing its effect on CMOS inverter characteristics.

The session demonstrates CMOS inverter operation at different supply voltages, including 2.5 V and 1 V.

The PMOS and NMOS transistor dimensions are kept constant while the supply voltage is changed.

### CMOS Inverter at Different Supply Voltages

The CMOS inverter consists of:

- PMOS transistor
- NMOS transistor
- Input voltage (Vin)
- Output voltage (Vout)
- Supply voltage (VDD)

The supply voltage affects the output voltage range and the inverter's Voltage Transfer Characteristics.

### VTC Curves for Different Supply Voltages

The Voltage Transfer Characteristic represents the relationship between input voltage and output voltage.

```text
VTC = Vout versus Vin
```

By performing simulations at different supply voltages, multiple VTC curves can be compared.

The comparison helps understand how supply voltage affects the inverter's switching behaviour and voltage gain.

---

## 2. SPICE Simulation and Netlist

SPICE simulation is used to analyse the electrical behaviour of CMOS circuits.

A SPICE netlist describes the circuit components, their connections, transistor models and simulation commands.

### CMOS Inverter Netlist Components

The CMOS inverter netlist contains:

- PMOS transistor
- NMOS transistor
- Supply voltage source
- Input voltage source
- Output node
- Ground connection
- Transistor model definitions
- Simulation commands

### CMOS Inverter Connectivity

| Component | Connection |
|---|---|
| PMOS source | Connected to VDD |
| NMOS source | Connected to ground |
| PMOS and NMOS drains | Connected to the output |
| PMOS and NMOS gates | Connected to the input |
| Output | Connected to the load |

### Netlist Files

The following SPICE files are used for the Day 5 simulations:

| Netlist File | Purpose |
|---|---|
| `day5_inv_vtc_wp084_wn036.spice` | CMOS inverter VTC simulation and slope measurement |
| `day5_inv_supplyvariation_wp1_wn036.spice` | CMOS inverter supply voltage variation |

### Running a SPICE Netlist

```bash
cd ~/sky130CircuitDesignWorkshop/design

ngspice day5_inv_vtc_wp084_wn036.spice
```

For supply voltage variation:

```bash
ngspice day5_inv_supplyvariation_wp1_wn036.spice
```

The netlist is loaded into Ngspice, and the simulation commands are executed to obtain the required circuit characteristics.

---

## 3. Gain, Energy Consumption and Performance

Power supply scaling affects the gain, energy consumption and performance of a CMOS inverter.

### 3.1 Voltage Gain

Voltage gain represents the change in output voltage relative to the change in input voltage.

```text
Gain = Change in Output Voltage / Change in Input Voltage
```

```text
Av = ΔVout / ΔVin
```

The gain can be compared at different input-voltage operating points.

### Gain Comparison

The values recorded during the session are:

| Supply Condition | Gain |
|---|---:|
| Higher supply condition (2.5 V) | 7.38 |
| Lower supply condition (0.5 V) | 11.53 |

The comparison shows an increase in gain in the lower-supply example.

Percentage improvement:

```text
Gain Improvement = ((11.53 - 7.38) / 7.38) × 100
```

```text
Gain Improvement ≈ 56.2%
```

### 3.2 Energy Consumption

The energy stored in a capacitor is:

```text
E = 1/2 × C × V²
```

Where:

- E = Energy
- C = Capacitance
- V = Voltage

Energy is proportional to the square of the supply voltage for a fixed capacitance.

```text
E ∝ V²
```

Therefore, reducing the supply voltage significantly reduces the energy required to charge a capacitor.

### Energy Comparison

For a comparison between 2.5 V and 0.5 V:

```text
E1 = 1/2 × C × (2.5)²

E2 = 1/2 × C × (0.5)²
```

```text
Energy Ratio = E2 / E1

Energy Ratio = (0.5 / 2.5)²

Energy Ratio = 0.04
```

```text
Energy Reduction = 96%
```

This demonstrates the energy-saving advantage of reducing the supply voltage for a fixed capacitance.

### 3.3 Performance Impact

Reducing the supply voltage also affects circuit performance.

The session discusses the delay associated with inverter operation.

Important parameters include:

- Rise delay
- Fall delay
- Output transition time
- Switching performance

The recorded delay values in the notes are approximately:

| Parameter | Value |
|---|---:|
| Rise delay | 200 ps |
| Fall delay | 160 ps |

### Advantages of Lower Supply Voltage

1. Increased gain in the discussed operating example.
2. Significant reduction in energy consumption.
3. Lower energy requirement for capacitor charging and discharging.

### Disadvantage

- Performance impact due to changes in switching behaviour and delay.

---

## 4. Sources of Process Variation

Process variation refers to changes in the physical dimensions and characteristics of semiconductor devices during manufacturing.

These variations can affect transistor dimensions, electrical characteristics and the overall behaviour of CMOS circuits.

The session discusses the following sources:

1. Etching process variation
2. Oxide thickness variation

---

## 5. Etching Process Variation

Etching is a semiconductor fabrication process used to remove selected material from the wafer surface.

During fabrication, the actual etched dimensions may differ from the ideal mask dimensions.

### Single Inverter

A CMOS inverter contains one PMOS and one NMOS transistor connected to perform the NOT operation.

### Inverter Chain

An inverter chain consists of multiple CMOS inverters connected in series.

```text
Input
  |
  v
+-------+    +-------+    +-------+    +-------+
| INV 1 |--->| INV 2 |--->| INV 3 |--->| INV 4 |
+-------+    +-------+    +-------+    +-------+
                                          |
                                          v
                                        Output
```

### Ideal Mask and Actual Mask

During the etching process, the ideal mask dimensions and actual fabricated dimensions may differ.

- Ideal mask represents the intended dimensions.
- Actual mask represents the dimensions obtained after fabrication.
- Etching distortion can change the final transistor dimensions.

### Effect on W/L Ratio

The transistor aspect ratio is:

```text
W/L
```

Where:

- W = Channel width
- L = Channel length

Etching-related dimensional variation can change the W/L ratio.

This affects the drain current and therefore the electrical behaviour of the transistor.

### Drain Current Equation

The drain current relationship discussed in the notes is:

```text
Id = μCox(W/L)[(Vgs - Vt)Vds - Vds²/2]
```

Where:

- Id = Drain current
- μ = Carrier mobility
- Cox = Oxide capacitance per unit area
- W = Channel width
- L = Channel length
- Vgs = Gate-to-source voltage
- Vt = Threshold voltage
- Vds = Drain-to-source voltage

A change in transistor dimensions affects the W/L ratio and can therefore change the drain current.

---

## 6. Oxide Thickness Variation

Oxide thickness variation is another source of process variation in CMOS fabrication.

The oxide layer plays an important role in MOS transistor operation.

### Ideal Oxidation and Real Oxidation

The session compares the ideal oxidation process with the actual oxidation process.

In an ideal process, the oxide layer has the intended uniform thickness.

In a real fabrication process, variations in oxide thickness may occur.

### Effect of Oxide Thickness

The oxide thickness influences the oxide capacitance.

```text
Cox = εox / tox
```

Where:

- Cox = Oxide capacitance per unit area
- εox = Oxide permittivity
- tox = Oxide thickness

A change in oxide thickness changes Cox and can influence the drain current.

### Drain Current Relationship

```text
Id = μ(εox/tox)(W/L)
     [(Vgs - Vt)Vds - Vds²/2]
```

This relationship shows the dependence of drain current on oxide thickness.

### Effect on CMOS Behaviour

- Oxide thickness variation changes oxide capacitance.
- It influences transistor electrical characteristics.
- It can change drain current.
- Changes in transistor characteristics affect CMOS inverter behaviour.

---

## 7. Device Variation

Device variation refers to differences in transistor characteristics that affect CMOS inverter operation.

The session explains how the relative strengths of PMOS and NMOS transistors influence inverter behaviour.

### 7.1 Strong PMOS and Weak NMOS

In this condition:

- PMOS has lower resistance.
- NMOS has higher resistance.
- Pull-up strength is higher.
- Pull-down strength is lower.

This changes the inverter switching characteristics and shifts the VTC transition towards a higher input voltage.

### 7.2 Weak PMOS and Strong NMOS

In this condition:

- PMOS has higher resistance.
- NMOS has lower resistance.
- Pull-up strength is lower.
- Pull-down strength is higher.

This changes the inverter switching characteristics and shifts the VTC transition towards a lower input voltage.

### Transistor Width Variation

The session demonstrates changing the PMOS and NMOS widths to study the effect of transistor strength.

The important parameters are:

```text
Wp = PMOS Width

Wn = NMOS Width
```

Changing these dimensions affects the relative transistor strengths.

### Effect on VTC

Different PMOS and NMOS strength conditions produce different VTC curves.

The switching transition shifts depending on the relative pull-up and pull-down strengths.

### Effect on Noise Margins

Device variation can also affect the noise margins.

```text
NMH = VOH - VIH

NML = VIL - VOL
```

Where:

- NMH = Noise Margin HIGH
- NML = Noise Margin LOW
- VOH = Output HIGH voltage
- VOL = Output LOW voltage
- VIH = Minimum input voltage recognised as HIGH
- VIL = Maximum input voltage recognised as LOW

Changes in transistor strength can change the VTC and consequently affect NMH and NML.

---

## 8. Lab 1 – CMOS Inverter VTC Slope Measurement

### Objective

To perform a DC simulation of a CMOS inverter, plot its Voltage Transfer Characteristic and calculate the slope between two selected points.

### Simulation Environment

- Tool: Ngspice
- Circuit: CMOS Inverter
- Analysis: DC Transfer Analysis

### Simulation Command

```bash
cd ~/sky130CircuitDesignWorkshop/design

ngspice day5_inv_vtc_wp084_wn036.spice
```

### Plot Command

```spice
plot out vs in
```

### Measured Terminal Values

The following values are obtained from the Ngspice cursor readings.

| Parameter | Value |
|---|---:|
| X0 | 0.984685 V |
| Y0 | 0.961 V |
| X1 | 1.00856 V |
| Y1 | 0.9395 V |
| ΔX | 0.0238739 V |
| ΔY | -0.0215 V |

### Slope Calculation

```text
Slope = ΔY / ΔX
```

Substituting the measured values:

```text
Slope = -0.0215 / 0.0238739
```

```text
Slope ≈ -0.900566
```

The magnitude of the slope is:

```text
|Slope| ≈ 0.900566
```

Ngspice also reports:

```text
dx/dy ≈ -1.11041
```

### Observation

The slope is calculated using the two selected cursor points on the VTC curve.

The result represents the local slope between those points.

### Simulation Result

<img width="1462" height="1016" alt="day 5" src="https://github.com/user-attachments/assets/4282d385-a54a-47e5-afbc-6a4856005195" />

---

## 9. Lab 2 – CMOS Inverter Supply Voltage Variation

### Objective

To analyse how different supply voltages affect the CMOS inverter Voltage Transfer Characteristics using Ngspice DC analysis.

### Simulation Environment

- Tool: Ngspice
- Circuit: CMOS Inverter
- Analysis: Multiple DC Transfer Analyses
- Supply variation: 1.8 V to 0.8 V

### Simulation Command

```bash
cd ~/sky130CircuitDesignWorkshop/design

ngspice day5_inv_supplyvariation_wp1_wn036.spice
```

### Supply Voltage Comparison

Six DC transfer characteristics are generated.

| Simulation | Supply Voltage |
|---|---:|
| DC1 | 1.8 V |
| DC2 | 1.6 V |
| DC3 | 1.4 V |
| DC4 | 1.2 V |
| DC5 | 1.0 V |
| DC6 | 0.8 V |

### Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial Supply Voltage | 1.8 V |
| Supply Voltage Step | 0.2 V |
| Input Sweep Start | 0 V |
| Input Sweep Stop | 1.8 V |
| Input Sweep Step | 0.01 V |
| Data Points per Analysis | 181 |

### Terminal Observations

Ngspice reports 181 data points for each DC analysis.

The selected cursor readings displayed in the terminal are:

| Reading | X0 (V) | Y0 (V) |
|---|---:|---:|
| 1 | 0.957527 | 0.883582 |
| 2 | 0.986559 | 0.992537 |

These values are the cursor coordinates displayed in the simulation screenshot.

### Simulation Observations

- Six VTC curves are generated for different supply voltages.
- The output voltage range changes with the supply voltage.
- The transition position changes across the different curves.
- The inverter characteristics are affected by supply voltage variation.

### Simulation Result
<img width="1372" height="1011" alt="day 5 2" src="https://github.com/user-attachments/assets/acf066cc-b7df-4f48-b7dd-78dbcaeea1df" />


---

## 10. Important Equations – Quick Reference

| Parameter | Equation |
|---|---|
| Voltage Gain | `Av = ΔVout / ΔVin` |
| Capacitor Energy | `E = 1/2 × C × V²` |
| Oxide Capacitance | `Cox = εox / tox` |
| Aspect Ratio | `W/L` |
| Drain Current | `Id = μCox(W/L)[(Vgs - Vt)Vds - Vds²/2]` |
| HIGH Noise Margin | `NMH = VOH - VIH` |
| LOW Noise Margin | `NML = VIL - VOL` |

---

## 11. Key Learnings

- Understood the concept of Power Supply Scaling.
- Studied CMOS inverter operation at different supply voltages.
- Analysed VTC curves for different supply voltages.
- Learned how to calculate voltage gain.
- Understood the relationship between supply voltage and capacitor energy.
- Studied the performance impact of reducing supply voltage.
- Learned how to create and run a SPICE netlist.
- Understood sources of process variation.
- Studied etching-related dimensional variation.
- Learned how changes in W/L ratio affect drain current.
- Studied oxide thickness variation and its effect on oxide capacitance.
- Understood strong PMOS and weak NMOS conditions.
- Understood weak PMOS and strong NMOS conditions.
- Analysed the effect of device variation on VTC and noise margins.
- Performed CMOS inverter simulations using Ngspice.

---

## Conclusion

Day 5 explains the effects of Power Supply Scaling and Device Variation on CMOS inverter characteristics.

The session begins with supply voltage variation and studies its impact on gain, energy consumption and performance. It then explores SPICE simulation, fabrication-related variations such as etching and oxide thickness variation, and the effect of PMOS and NMOS strength on inverter behaviour.

The practical experiments demonstrate CMOS inverter VTC slope measurement and supply voltage variation using Ngspice.

These concepts help build an understanding of power consumption, transistor characteristics, process variation and CMOS circuit performance.
s:** Ngspice | Sky130 PDK | CMOS Inverter | SPICE Netlist | DC Analysis | VTC | Power Supply Scaling | Process Variation
