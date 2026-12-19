# Day 2: CMOS Circuit Design and SPICE Simulation using Sky130

## Overview

Day 2 focuses on short-channel MOSFET characteristics, velocity saturation and CMOS inverter Voltage Transfer Characteristics (VTC).

Theoretical concepts are studied and verified through NMOS simulations using the Sky130 PDK and Ngspice.

## 1. Long-Channel and Short-Channel MOSFETs

MOSFET characteristics depend on channel dimensions. Long-channel devices follow the conventional square-law model more closely, whereas short-channel devices experience effects such as velocity saturation.

### Device Comparison

| Parameter | Long Channel | Short Channel |
|---|---:|---:|
| Width (W) | 1.8 µm | 0.375 µm |
| Length (L) | 1.2 µm | 0.25 µm |
| W/L | 1.5 | 1.5 |

Both devices have the same W/L ratio but different physical dimensions.

---

## 2. Velocity Saturation

Velocity saturation occurs when the carrier velocity approaches a maximum value despite further increases in electric field.

### Electron Drift Velocity

```text
vn = μn · E
```

### Electric Field

```text
E ≈ V / L
```

At high electric fields:

```text
vn → vsat
```

Where:
- vn = Electron drift velocity
- μn = Electron mobility
- E = Electric field
- vsat = Saturation velocity

The lecture discusses the following illustrative values:

```text
vsat = 10^5 m/s
Ec   = 1.5 V/µm
```

A shorter channel produces a higher electric field for the same applied voltage. Therefore, carriers reach saturation velocity earlier in short-channel MOSFETs.

### Long-Channel vs Short-Channel Behaviour

| Long-Channel | Short-Channel |
|---|---|
| Follows square-law behaviour more closely | Experiences velocity saturation |
| Drain current has quadratic gate-overdrive dependence | Drain current can show approximately linear gate-overdrive dependence |
| Carrier velocity increases with electric field at low fields | Carrier velocity reaches saturation at high fields |

---

## 3. MOSFET Drain Current Models

### Gate Overdrive Voltage

```text
Vgt = VGS - VT
```

### Long-Channel Saturation Current

```text
ID = (kn / 2) · (VGS - VT)^2
```

The drain current is proportional to the square of gate overdrive voltage.

### Short-Channel Velocity-Saturated Current

```text
ID ≈ W · Cox · vsat · (VGS - VT)
```

The simplified model shows approximately linear dependence on gate overdrive voltage.

### Unified Drain Current Model

```text
Vmin = min(Vgt, VDS, VDSAT)
```

```text
ID = kn · [Vgt · Vmin - (Vmin^2 / 2)] · (1 + λ · VDS)
```

This model represents different MOSFET operating conditions using the minimum voltage term.

---

## 4. NMOS ID–VDS and ID–VGS Characteristics

### ID–VDS Characteristics

ID–VDS represents the relationship between drain current and drain-to-source voltage.

- X-axis: VDS
- Y-axis: ID
- Different curves represent different VGS values.
- Drain current increases with VDS.
- Higher VGS produces higher drain current.

### ID–VGS Characteristics

ID–VGS represents the relationship between drain current and gate-to-source voltage.

- X-axis: VGS
- Y-axis: ID
- VDS remains constant.
- Drain current increases as VGS increases beyond threshold voltage.

### Short-Channel Device Used

```text
W = 0.39 µm
L = 0.15 µm
W/L = 0.39 / 0.15 = 2.6
```

### ID–VGS Simulation Conditions

```text
VDS       = 1.8 V
VGS Start = 0 V
VGS Stop  = 1.8 V
VGS Step  = 0.1 V
```

### Difference Between ID–VDS and ID–VGS

| ID–VDS | ID–VGS |
|---|---|
| Drain voltage is swept | Gate voltage is swept |
| Shows output characteristics | Shows transfer characteristics |
| VGS is varied in steps | VDS is kept constant |

---

## 5. Threshold Voltage Extraction

Threshold voltage is the gate-to-source voltage at which strong inversion begins to form.

The lecture demonstrates the tangent method using the ID–VGS graph.

### Tangent Method

1. Identify the approximately linear portion of the ID–VGS curve.
2. Draw a tangent along this portion.
3. Extend the tangent towards the X-axis.
4. The X-axis intercept gives an estimate of threshold voltage.

The approximate value observed in the lecture is:

```text
VT ≈ 0.77 V
```

This is a graphical estimate from the demonstrated simulation.

---

## 6. CMOS Inverter Operation

A CMOS inverter consists of one PMOS and one NMOS transistor.

- PMOS is connected to VDD.
- NMOS is connected to VSS.
- Both gates are connected to the input.
- Both drains are connected to the output.
- CL represents the output load capacitance.

### Transistor Switching Conditions

NMOS:

```text
VGSN > VTN  → ON
VGSN < VTN  → OFF
```

PMOS:

```text
VSGP > |VTP|  → ON
VSGP < |VTP|  → OFF
```

### CMOS Inverter Operation

| Input | PMOS | NMOS | Output |
|---|---|---|---|
| LOW (0) | ON | OFF | HIGH (VDD) |
| HIGH (VDD) | OFF | ON | LOW (0) |

### Load Capacitance

When the input is LOW:
- PMOS turns ON.
- NMOS turns OFF.
- Output capacitance charges through PMOS.

When the input is HIGH:
- PMOS turns OFF.
- NMOS turns ON.
- Output capacitance discharges through NMOS.

The equivalent ON resistances are represented by RP for PMOS and RN for NMOS.

---

## 7. NMOS and PMOS Characteristics

The individual transistor characteristics are analysed before deriving the CMOS inverter VTC.

### NMOS Voltage Relationships

```text
VGSN = Vin - VSS
VDSN = Vout - VSS
```

For VSS = 0:

```text
VGSN = Vin
VDSN = Vout
```

### PMOS Voltage Relationships

```text
VGSP = Vin - VDD
VDSP = Vout - VDD
```

Using source-referenced voltages:

```text
VSGP = VDD - Vin
VSDP = VDD - Vout
```

### Current Relationship

The lecturer defines:

- IDSN = NMOS drain-to-source current.
- IDSP = PMOS drain-to-source current.

Using these reference directions, the inverter DC current relationship is:

```text
IDSP = -IDSN
```

The current magnitudes are equal at the DC operating point when there is no DC load current.

### PMOS Input Voltage Conversion

```text
Vin = VGSP + VDD
```

For the example VDD = 2 V:

| VGSP | Vin |
|---:|---:|
| 0 V | 2 V |
| -0.5 V | 1.5 V |
| -1 V | 1 V |
| -1.5 V | 0.5 V |
| -2 V | 0 V |

---

## 8. CMOS Voltage Transfer Characteristics (VTC)

VTC represents the relationship between input voltage and output voltage of a CMOS inverter.

```text
Vout = f(Vin)
```

### Converting NMOS Characteristics

```text
VGSN = Vin
VDSN = Vout
```

### Converting PMOS Characteristics

```text
VGSP = Vin - VDD
VDSP = Vout - VDD
```

Therefore:

```text
Vout = VDSP + VDD
```

### Load Curve Analysis

The lecturer derives the VTC using the following procedure:

1. Obtain the NMOS load curves.
2. Convert the PMOS curves into common inverter voltage coordinates.
3. Superimpose both sets of curves.
4. Identify their intersection points.
5. Determine the corresponding Vout for each Vin.
6. Plot Vin against Vout to obtain the CMOS VTC.

The intersection represents the DC operating point where the NMOS and PMOS current magnitudes balance.

### CMOS VTC Operating Behaviour

| Input Condition | Output Condition |
|---|---|
| Vin = 0 | Vout ≈ VDD |
| Switching region | Output changes rapidly |
| Vin = VDD | Vout ≈ 0 |

In the middle switching region, both transistors operate in saturation in the lecture's illustrative analysis.

### Voltage Gain

```text
Av = dVout / dVin
```

The switching region has a steep negative slope, resulting in high voltage gain.

---

## 9. Practical Lab Implementation

### Objective

To simulate short-channel NMOS ID–VDS and ID–VGS characteristics using the Sky130 transistor model and Ngspice.

### Step 1: Navigate to the Design Directory

```bash
cd ~/sky130CircuitDesignWorkshop/design
```

### Step 2: Run ID–VDS Simulation

```bash
vim day2_nfet_idvds_L015_W039.spice
```

```bash
ngspice day2_nfet_idvds_L015_W039.spice
```

Plot positive drain current:

```spice
plot -vdd#branch
```

### Step 3: Run ID–VGS Simulation

```bash
vim day2_nfet_idvgs_L015_W039.spice
```

```bash
ngspice day2_nfet_idvgs_L015_W039.spice
```

Plot positive drain current:

```spice
plot -vdd#branch
```

---

## 10. Simulation Results

### Experiment 1: NMOS ID–VDS Characteristics

**Simulation file:** `day2_nfet_idvds_L015_W039.spice`

**Observations:**
- Successfully executed the short-channel NMOS simulation.
- Generated multiple output-characteristic curves.
- Observed increasing drain current with increasing VDS.
- Higher gate voltage produced higher drain current.
- Observed the transition towards saturation.

**Simulation Output:**

<img width="1536" height="880" alt="day2 -1" src="https://github.com/user-attachments/assets/a6d13189-b7af-444b-b253-d593b91113e4" />

### Experiment 2: NMOS ID–VGS Characteristics

**Simulation file:** `day2_nfet_idvgs_L015_W039.spice`

**Observations:**
- Successfully executed the ID–VGS simulation.
- Observed very low drain current below the threshold region.
- Drain current increased as VGS increased.
- Obtained the transfer characteristic of the short-channel NMOS.

**Simulation Output:**

<img width="1520" height="901" alt="day2 id vs vgs" src="https://github.com/user-attachments/assets/d275c726-1129-4fec-ab59-f7eaee700e0c" />

---

## 11. Key Learnings

- Compared long-channel and short-channel MOSFETs.
- Understood velocity saturation and its effect on carrier velocity.
- Studied quadratic and approximately linear drain-current behaviour.
- Learned the unified MOSFET drain-current model.
- Performed NMOS ID–VDS and ID–VGS simulations.
- Understood threshold-voltage extraction using the tangent method.
- Studied CMOS inverter switching operation.
- Analysed NMOS and PMOS voltage and current relationships.
- Combined transistor load curves to derive CMOS VTC.
- Understood CMOS inverter voltage gain and switching behaviour.

---

## Conclusion

Day 2 covers short-channel MOSFET characteristics, velocity saturation and CMOS inverter operation.

The practical ID–VDS and ID–VGS simulations are successfully performed using the Sky130 PDK and Ngspice.

The theoretical study progresses from individual transistor characteristics to CMOS inverter load-curve analysis and Voltage Transfer Characteristics.
