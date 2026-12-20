# Day 4: Static Behaviour and Noise Margin Analysis of CMOS Inverter using Sky130

## Overview

Day 4 focuses on the static behaviour of CMOS inverters and their ability to tolerate unwanted noise disturbances.

The study covers ideal and practical Voltage Transfer Characteristics (VTC), logic voltage levels, switching threshold, noise margin HIGH, noise margin LOW and the effect of transistor sizing on inverter characteristics.

Practical DC analysis is performed using Ngspice and the Sky130 PDK.

## 1. Ideal and Practical CMOS Inverter VTC

An ideal CMOS inverter has a sharp transition between logic HIGH and logic LOW.

In an ideal inverter:

- Input LOW produces output HIGH.
- Input HIGH produces output LOW.
- Switching occurs instantaneously at the switching threshold.

The ideal switching threshold for a symmetric inverter is:

```text
VM = VDD/2
```

In a practical CMOS inverter, the transition occurs over a finite input voltage range because real MOS transistors have non-ideal electrical characteristics.

The Voltage Transfer Characteristic represents the relationship between input and output voltage.

```text
Vout = f(Vin)
```

### Ideal vs Practical VTC

| Ideal Inverter | Practical Inverter |
|---|---|
| Infinite slope magnitude | Finite slope |
| Instantaneous transition | Gradual transition |
| Ideal voltage levels | Defined voltage limits |
| Theoretical behaviour | Practical circuit behaviour |

## 2. Logic Voltage Parameters

Four important voltage parameters define the valid logic levels of a CMOS inverter.

### VOH – Output HIGH Voltage

VOH is the minimum guaranteed output voltage recognised as logic HIGH.

```text
Vout ≥ VOH → Logic 1
```

### VOL – Output LOW Voltage

VOL is the maximum guaranteed output voltage recognised as logic LOW.

```text
Vout ≤ VOL → Logic 0
```

### VIH – Input HIGH Voltage

VIH is the minimum input voltage guaranteed to be recognised as logic HIGH.

```text
Vin ≥ VIH → Logic 1
```

### VIL – Input LOW Voltage

VIL is the maximum input voltage guaranteed to be recognised as logic LOW.

```text
Vin ≤ VIL → Logic 0
```

### Voltage Parameter Summary

| Parameter | Description |
|---|---|
| VOH | Minimum output HIGH voltage |
| VOL | Maximum output LOW voltage |
| VIH | Minimum input HIGH voltage |
| VIL | Maximum input LOW voltage |

## 3. Input and Output Voltage Ranges

### Input Voltage Regions

```text
0 to VIL       → Logic LOW

VIL to VIH     → Undefined Region

VIH to VDD     → Logic HIGH
```

The region between VIL and VIH is called the undefined region because the receiving gate is not guaranteed to recognise the input as either logic LOW or logic HIGH.

### Output Voltage Regions

```text
0 to VOL       → Guaranteed Logic LOW

VOL to VOH     → Not Guaranteed

VOH to VDD     → Guaranteed Logic HIGH
```

These voltage limits help maintain reliable communication between digital logic gates.

## 4. VTC Slope and Unity-Gain Points

The slope of the Voltage Transfer Characteristic is:

```text
Slope = dVout/dVin
```

For a CMOS inverter, the slope is negative because output voltage decreases as input voltage increases.

Two important points on the practical VTC are identified where the slope is approximately -1.

```text
dVout/dVin = -1
```

These are called unity-gain points.

- First unity-gain point identifies VIL and VOH.
- Second unity-gain point identifies VIH and VOL.

These points define the boundaries of the guaranteed input logic regions.

## 5. Noise Margin Analysis

Noise margin represents the maximum unwanted voltage disturbance a digital signal can tolerate without causing an incorrect logic interpretation.

There are two types of noise margin.

### Noise Margin HIGH (NMH)

NMH is the difference between the guaranteed output HIGH voltage and the minimum input HIGH voltage.

```text
NMH = VOH - VIH
```

A higher NMH indicates better tolerance against noise in the HIGH logic state.

### Noise Margin LOW (NML)

NML is the difference between the maximum input LOW voltage and the guaranteed output LOW voltage.

```text
NML = VIL - VOL
```

A higher NML indicates better tolerance against noise in the LOW logic state.

### Noise Margin Summary

| Parameter | Formula | Description |
|---|---|---|
| NMH | VOH - VIH | HIGH-level noise tolerance |
| NML | VIL - VOL | LOW-level noise tolerance |

### Noise Disturbance Behaviour

- Noise within the LOW noise margin can be tolerated without changing the LOW logic interpretation.
- Noise within the HIGH noise margin can be tolerated without changing the HIGH logic interpretation.
- A signal entering the undefined region may not be reliably interpreted.
- If noise exceeds the available noise margin, incorrect logic interpretation may occur.

## 6. Effect of Transistor Sizing on VM and Noise Margins

The PMOS-to-NMOS sizing ratio influences the switching threshold voltage (VM) and noise margins of a CMOS inverter.

The sizing ratio is:

```text
Sizing Ratio = (Wp/Lp)/(Wn/Ln)
```

Where:

- Wp and Lp are PMOS width and length.
- Wn and Ln are NMOS width and length.

Increasing PMOS width relative to NMOS width strengthens the pull-up network.

This generally shifts the switching threshold towards a higher input voltage.

### Important Relationships

```text
PMOS Width ↑ → Pull-up Strength ↑

PMOS Width ↑ → VM ↑
```

Transistor sizing affects the VTC curve and changes the available HIGH and LOW noise margins.

### Theoretical Sizing Comparison

The following values are from the lecturer's theoretical comparison using TSMC 0.25 µm technology.

| PMOS/NMOS Sizing Ratio | NMH (V) | NML (V) | VM (V) |
|---|---:|---:|---:|
| 1× | 0.30 | 0.30 | 0.99 |
| 2× | 0.35 | 0.30 | 1.20 |
| 3× | 0.40 | 0.30 | 1.25 |
| 4× | 0.42 | 0.27 | 1.30 |
| 5× | 0.42 | 0.27 | 1.44 |

### Observations

1. Increasing PMOS sizing shifts the switching threshold towards a higher voltage.
2. NMH generally increases in the shown comparison.
3. NML changes with the PMOS-to-NMOS sizing ratio.
4. Equal sizing gives balanced noise margins in this theoretical example.
5. Transistor sizing is important for achieving the required inverter switching characteristics.

**Note:** These are theoretical comparison values from the TSMC 0.25 µm example, not measurements from the Sky130 practical simulation.

## 7. Practical Experiment – CMOS Inverter DC Analysis using Sky130

### Objective

To perform DC sweep analysis of a CMOS inverter, obtain its Voltage Transfer Characteristic and study its noise margin characteristics.

### Simulation Environment

| Parameter | Configuration |
|---|---|
| Technology | Sky130 |
| Simulation Tool | Ngspice |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| PMOS Model | pfet_01v8 |
| NMOS Model | nfet_01v8 |
| PMOS Width | 1 µm |
| NMOS Width | 0.36 µm |
| Channel Length | 0.15 µm |
| Load Capacitance | 50 fF |
| Analysis | DC Sweep |
| Input Sweep | 0 V to 1.8 V |
| Sweep Step | 0.01 V |

### DC Sweep Command

```spice
.dc Vin 0 1.8 0.01
```

This command sweeps the input voltage from 0 V to 1.8 V in steps of 0.01 V.

### Running the Simulation

Navigate to the design directory:

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

Run the simulation:

```bash
ngspice day4_inv_noise_margin_wp1_wn036.spice
```

Plot the Voltage Transfer Characteristic:

```spice
plot out vs in
```

The resulting graph shows the relationship between input voltage and output voltage.

## 8. Practical VTC Measurements

The Ngspice graph cursor is used to examine two points in the transition region.

### First Reading

```text
X = 0.729508 V

Y = 1.74545 V
```

### Second Reading

```text
X = 0.97541 V

Y = 0.122727 V
```

### Recorded Coordinates

| Measurement | Input Voltage (V) | Output Voltage (V) |
|---|---:|---:|
| Point 1 | 0.729508 | 1.74545 |
| Point 2 | 0.97541 | 0.122727 |

These are the actual coordinates captured from the practical simulation.

**Important:** Cursor coordinates alone do not confirm VIL, VIH, VOH or VOL. The slope around each point must be checked to establish whether it is a unity-gain point.

The theoretical sizing table above and these practical cursor readings represent two different experiments and should not be mixed.

## 9. Important Equations

### 1. Ideal Switching Threshold

```text
VM = VDD/2
```

### 2. VTC Relationship

```text
Vout = f(Vin)
```

### 3. VTC Slope

```text
Slope = dVout/dVin
```

### 4. Unity-Gain Condition

```text
dVout/dVin = -1
```

### 5. Input LOW Condition

```text
Vin ≤ VIL → Logic 0
```

### 6. Input HIGH Condition

```text
Vin ≥ VIH → Logic 1
```

### 7. Output LOW Condition

```text
Vout ≤ VOL → Logic 0
```

### 8. Output HIGH Condition

```text
Vout ≥ VOH → Logic 1
```

### 9. Noise Margin HIGH

```text
NMH = VOH - VIH
```

### 10. Noise Margin LOW

```text
NML = VIL - VOL
```

### 11. PMOS-to-NMOS Sizing Ratio

```text
Sizing Ratio = (Wp/Lp)/(Wn/Ln)
```

## 10. Simulation Results

### CMOS Inverter Voltage Transfer Characteristic

**Simulation File:**

`day4_inv_noise_margin_wp1_wn036.spice`

**Simulation Tool:** Ngspice 45.2

**Technology:** Sky130

**Supply Voltage:** 1.8 V

**Simulation Output:**

<img width="1397" height="998" alt="day4 out vs in" src="https://github.com/user-attachments/assets/c0100cd5-324e-4f01-9382-9c22795ec15b" />

### Observations

1. Successfully performed DC sweep analysis using Ngspice.
2. Generated the CMOS inverter VTC.
3. Observed the output voltage decreasing as input voltage increases.
4. Identified the transition region of the inverter.
5. Captured two cursor coordinates from the VTC.
6. Studied the relationship between VTC characteristics and noise margins.

## 11. Key Learnings

- Understood ideal and practical CMOS inverter characteristics.
- Analysed Voltage Transfer Characteristics.
- Learned VOH, VOL, VIH and VIL.
- Understood input and output voltage ranges.
- Studied the undefined input region.
- Understood unity-gain points and the -1 slope condition.
- Learned Noise Margin HIGH and Noise Margin LOW.
- Studied noise disturbance behaviour.
- Analysed the effect of PMOS-to-NMOS sizing on switching threshold and noise margins.
- Performed practical DC sweep simulation using Ngspice and Sky130.
- Captured and analysed VTC cursor measurements.

## Conclusion

Day 4 provided an understanding of the static behaviour and noise tolerance of CMOS inverters.

The theoretical study covered voltage transfer characteristics, logic voltage limits, noise margin calculations and transistor sizing effects.

The practical experiment using Ngspice and the Sky130 PDK demonstrated how to obtain the inverter VTC and examine its switching characteristics.

These concepts are important for designing reliable digital circuits with sufficient noise tolerance.

**Tools and Technologies:** Ngspice | Sky130 PDK | CMOS Inverter | SPICE Simulation | DC Analysis | VTC | Noise Margin Analysis
