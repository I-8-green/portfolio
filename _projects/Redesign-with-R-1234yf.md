---
layout: project
title: Redesign with R-1234yf
description: Redesigning an automobile air-conoditoning system from R-134a to R-1234yf while maintaining the same evaporator cooling capacity.  
technologies:
  -R-1234yf property tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/spaceship-design.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

A manufacturer requested the use of R-1234yf instead of R-134a in the airpconditioning system of an automobile. In order to replace the system with the same evaporator cooling capacity and evaporator and condenser saturation pressures, I had to conduct a number of calculations. 

I began with calculating the R-1234yf operating pressures: 

- Evaporator pressure: 3.73 bar (absolute)
- Condenser pressure: 13.02 bar (absolute)
- Compressor pressure ratio: 3.49
![Worksheet for determining R-1234yf operating pressures from saturation tables](/assets/images/r1234yf-part-a-operating-pressures.jpg)

I then determined the four thermodynamic states finding their respective enthalpies and other requested properties: 

![Worksheet listing the four thermodynamic states and the state table](/assets/images/r1234yf-part-b-thermo-states.jpg)

After determining the four states, I then calculated the performance of R-1234yf. 

![Worksheet with R-1234yf performance results and the R-134a comparison](/assets/images/r1234yf-parts-c-d-performance.jpg)

I learned that changing the refrigerant may require changes to the compressor and expansion valve, even if the cooling capacity and evaporator temperature are unchanged. 
![Handwritten note on how refrigerant changes affect compressor and expansion valve design](/assets/images/r1234yf-refrigerant-note.jpg)

The changes required to convert the system came from teh R-1234yf property table at 5 and 50 degrees celsius. The given pressures, enthalpies, and specific volumes led to changess in mass flow rate, compressor inlet volumetric flow rate, compressor power, cooling COP, and condensor heat rejection. 

Below is a R-134a vs R-1234yf performance comparison table, summing up my findings: 

![R-134a vs R-1234yf performance comparison table](/assets/images/r134a_vs_r1234yf_performance_v2.jpg)