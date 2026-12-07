---
layout: project
title: Redesign with R-1234yf
description: Redesigning an automobile air-conditoning system from R-134a to R-1234yf while maintaining the same evaporator cooling capacity.  
technologies:
  -R-1234yf property tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/r1234yf-cycle-diagram.jpg
imagealt: 
---

A manufacturer requested the use of R-1234yf instead of R-134a in the airconditioning system of an automobile. In order to replace the system with the same evaporator cooling capacity and evaporator and condenser saturation pressures, I had to conduct a number of calculations. 

I began with calculating the R-1234yf operating pressures: 

- Evaporator pressure: 3.73 bar (absolute)
- Condenser pressure: 13.02 bar (absolute)
- Compressor pressure ratio: 3.49
![Worksheet for determining R-1234yf operating pressures from saturation tables]({{ '/assets/images/Part_A_R1234yf_Operating_Pressures.jpg' | relative_url }})

I then determined the four thermodynamic states finding their respective enthalpies and other requested properties: 

![Worksheet listing the four thermodynamic states and the state table]({{ '/assets/images/Part_B_R1234yf_Thermodynamic_States.jpg' | relative_url }})

After determining the four states, I then calculated the performance of R-1234yf. 

![Worksheet with R-1234yf performance results and the R-134a comparison]({{ '/assets/images/Part_C_D_R1234yf_Performance_Conversion.jpg' | relative_url }})

I learned that changing the refrigerant may require changes to the compressor and expansion valve, even if the cooling capacity and evaporator temperature are unchanged. 
![Handwritten note on how refrigerant changes affect compressor and expansion valve design]({{ '/assets/images/r1234yf-refrigerant-note.jpg' | relative_url }})

The changes required to convert the system came from the R-1234yf property table at 5 and 50 degrees celsius. The given pressures, enthalpies, and specific volumes led to changes in mass flow rate, compressor inlet volumetric flow rate, compressor power, cooling COP, and condensor heat rejection. 

Below is a R-134a vs R-1234yf performance comparison table, summing up my findings: 

![R-134a vs R-1234yf performance comparison table]({{ '/assets/images/r134a_vs_r1234yf_performance_v2.jpg' | relative_url }})

Final Discussion: 
The refrigerant R-1234yf's refrigeration effect had a large percentage difference compared to R-134a: A decrease of about 25%. This led to the 33% increase in mass flow rate for R-1234yf calculated in part 2c. My model has some limitations that are important, especially as engineers, to be aware of. Pressure losses in the condenser, evaporator, and connecting lines were assumed negligible as were changes in kinetic and potential energy.  The model also assumes 75% compressor isentropic efficiency, steady-state operation, zero suction superheat, zero liquid subcooling, and assumes the expansion valve is completely isenthalpic (stray heat transfer may occur in the real world). R-1234yf's 33% higher mass flow rate will lead to higher fluid velocities (velocity = volumetric flow rate divided by cross-sectional area of tube), resulting in higher frictional pressure drops. This may lead to a resulting efficiency lower than the calculated theoretical efficiency. 