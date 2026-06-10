# Low-Power 2D Adiabatic Vernier Time-to-Digital Converter (TDC)

## Overview

This project presents the design and simulation of a **Low-Power 2D Adiabatic Vernier Time-to-Digital Converter (TDC)** implemented in LTspice. The architecture combines a geometrical 2D Vernier delay-line structure with adiabatic logic techniques to achieve high timing resolution while significantly reducing power consumption.

The design utilizes adiabatic CMOS buffer chains and an adiabatic SR latch architecture powered by a sinusoidal power clock to enable energy recovery during switching operations.

---

## Key Features

* **2D Vernier TDC Architecture**

  * Geometrical triangular delay-line structure.
  * Parallel START and STOP signal propagation.
  * High-resolution time interval measurement.

* **Adiabatic Logic Design**

  * Energy recovery through sinusoidal power clocking.
  * Reduced dynamic power dissipation.
  * Improved energy efficiency compared to conventional CMOS implementations.

* **Adiabatic SR Latch**

  * Used for time-code generation and signal capture.
  * Optimized for low-power operation.

* **LTspice-Based Verification**

  * Complete transistor-level simulation.
  * Timing and power analysis performed.

---

## Specifications

| Parameter                 | Value                |
| ------------------------- | -------------------- |
| Technology                | CMOS                 |
| Simulation Tool           | LTspice              |
| TDC Architecture          | 2D Vernier           |
| Delay Stage A             | 50 ps                |
| Delay Stage B             | 45 ps                |
| Time Resolution           | 5 ps                 |
| Power Clock Type          | Sinusoidal Adiabatic |
| Power Clock Frequency     | 100 MHz              |
| Average Power Consumption | 203.47 μW            |

---

## Working Principle

The proposed TDC employs two delay paths:

* START signal propagates through delay stages of 50 ps.
* STOP signal propagates through delay stages of 45 ps.

The delay difference between the two paths creates the Vernier effect, allowing precise time interval measurement with an effective resolution of:

Resolution = 50 ps − 45 ps = 5 ps

A triangular 2D delay-line arrangement enables multiple timing comparisons, improving measurement accuracy and reducing conversion latency.

The generated timing information is captured using an adiabatic SR latch network and converted into digital output codes.

---

## Power Optimization

To minimize switching losses, the design uses:

* Sinusoidal adiabatic power clocking.
* Charge recovery mechanisms.
* Energy-efficient adiabatic CMOS buffer chains.
* Low-power adiabatic SR latch structures.

Simulation results show an average power consumption of approximately **203.47 μW**, demonstrating significant power savings compared to conventional TDC implementations.

---

## Results

### Achievements

✅ 5 ps timing resolution

✅ Functional 2D Vernier architecture

✅ Adiabatic SR latch integration

✅ Successful START/STOP pulse measurement

✅ Average power consumption of 203.47 μW

✅ LTspice transistor-level verification

---

## Applications

* Time Interval Measurement
* Digital Phase-Locked Loops (DPLLs)
* Time-of-Flight Systems
* LiDAR Signal Processing
* High-Speed Data Converters
* Low-Power VLSI Systems
* Precision Timing Circuits

---

## Future Work

* Layout-level implementation
* Process-voltage-temperature (PVT) analysis
* Monte Carlo variability studies
* FPGA-assisted verification
* Advanced adiabatic logic family comparison
* Sub-picosecond resolution optimization

--
