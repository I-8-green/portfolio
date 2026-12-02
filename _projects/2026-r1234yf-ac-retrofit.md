---
layout: project
title: R-1234yf Refrigerant Retrofit for an Automotive A/C System
description: Replacing R-134a with R-1234yf at the same evaporator capacity and pressures
technologies:
  - Thermodynamics
  - Refrigeration cycle analysis
  - Engineering Equations Solver
featured: false
image: /assets/images/r1234yf-parts-c-d-performance.jpg
imagealt: Handwritten worksheet comparing R-1234yf and R-134a performance, with highlighted values for heat absorbed, mass flow, compressor power, and COP
---

A manufacturer asked for R-1234yf to replace R-134a in an automobile's air-conditioning system. To keep the same evaporator cooling capacity and the same evaporator and condenser saturation pressures, I ran a set of thermodynamic calculations for both refrigerants.

![Handwritten note on how refrigerant changes affect compressor and expansion valve design](/assets/images/r1234yf-refrigerant-note.jpg)

## Operating pressures

I started from the R-134a baseline: the evaporator operates at 5 °C, and the condenser at 50 °C. Those temperatures fix the saturation pressures for R-1234yf.

- Evaporator pressure: 3.73 bar (absolute)
- Condenser pressure: 13.02 bar (absolute)
- Compressor pressure ratio: 3.49

![Worksheet for determining R-1234yf operating pressures from saturation tables](/assets/images/r1234yf-part-a-operating-pressures.jpg)

## Four thermodynamic states

Using the saturation tables and an isentropic compression assumption, I found the enthalpy at each state. The compressor's isentropic efficiency is 0.75.

- State 1 (compressor inlet, 5 °C, saturated vapor): h = 366.52 kJ/kg, s = 1.5987 kJ/kg·K, v = 0.0482 m³/kg
- State 2s (isentropic discharge): h = 388.58 kJ/kg
- State 2 (actual discharge, from the 0.75 efficiency): h = 395.93 kJ/kg
- State 3 (condenser outlet, 50 °C saturated liquid): h = 269.85 kJ/kg
- State 4 (expansion valve outlet): h = 269.85 kJ/kg

![Worksheet listing the four thermodynamic states and the state table](/assets/images/r1234yf-part-b-thermo-states.jpg)

## Performance

With the four states in hand, I calculated the R-1234yf performance:

- Refrigerating effect: 96.67 kJ/kg
- Mass flow rate for 6.50 kW of cooling: 0.067 kg/s
- Compressor power: 1.978 kW
- Coefficient of performance (COP): 3.287
- Condenser heat rejection: 8.478 kW
- Compressor inlet volumetric flow: 0.0032 m³/s

![Worksheet with R-1234yf performance results and the R-134a comparison](/assets/images/r1234yf-parts-c-d-performance.jpg)

## Comparison with R-134a

Compared with R-134a at the same cooling capacity and pressures:

- Mass flow rate rises by about 33%.
- Compressor inlet volumetric flow rises by about 14.5%, so the compressor needs about 14.5% more displacement.
- Compressor power rises by about 10.5%.
- COP falls by about 9.5%.
- Condenser heat rejection rises by about 2.3%.

Changing the refrigerant alone does not change the cooling capacity or the evaporator temperature. What changes are the refrigerant's own properties (pressure, enthalpy, specific volume), and those changes require a larger compressor displacement and a re-sized expansion valve.
