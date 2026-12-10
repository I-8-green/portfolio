---
layout: project
title: Pedestrian Bridge 
description: The Ithaca community is planning to construct a lightweight, 12m long pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. I have been hired to develop a suitable truss design! 
technologies:
  - Googlesheets 

featured: false   # change to true to always show this project on your home page
image: /assets/images/17_final_design_drawing_truss_elevation_hss_section.jpg
imagealt: 
---
Designing a pedestrian bridge was a challenge that brought together a number of topics from my Statics and Mechanics of Materials class. I went through the engineering design process, beginning with brainstorming truss geometries and materials before entering stages of testing and design iteration. It was a learning experience: I improved my coding skills in Googlesheets in order to aid with my many calculations. Coding is very helpful when having to complete similar calculations over and over, such as a method of joints and unit load analysis. I am proud to have designed a structual steel pedestrian bridge that not only meets the design requirements, but takes into account user experience.  Ithaca is "gorges" and with that in mind I planned a bridge that grants pedestrians unobstructed views of the surrounding upstate NY nature!

Design Steps: 
1. Brainstorming and inital sketches
2. Finalized original geometry 
3. Method of joints to solve for member forces
4. Max allowable vertical deflection equation (including unit load calculation, chosen cross sectional area & modulus of elasticity, and self-weight calculation)
5. Stress calculation 
6. Iterations & Changes
7. Final Solution 

1.
I began with brainstorming a truss design. Before getting into dimmensions, I did a deep dive of common industry truss geometries. I narrowed down my top contenders to a Warren, Pratt, Howe, and K-Truss, depicted below. I decided to pursue a Warren truss design as it utilizes less members (ideally lowering the self-weight of the bridge and cost of fabrication.) 
![Truss types: Warren, Pratt, Howe, K-Truss]({{ '/assets/images/01_truss_types_warren_pratt_howe_k_truss.jpg' | relative_url }})

I was inspired by figure 6.25 in my Statics and Mechanics of Solids textbook, where the truss is inverted. With an inverted truss, pedestrians have unobstructed views of their surroundings, a very appealing factor given Ithaca's beautiful nature. Safety barriers could of course be installed, but they wouldn't have to carry any structural load, something that appealed to me as a designer and engineer.

I then began to think about my truss geometry based off of the design requirements: My bridge had to have a span of 12m, a height between 2.0-3.0m, a width of 2.0m, a uniformly distributed load equal to a maximum vertical load of 30kN, a maximum factor of safety of 2, and a maximum vertical deflection of 25mm. My supports had to be pin and roller. 

I decided to analyze 1 truss as a representative model, as the 30kN load would be distributed symmetrically between both sides of the bridge.  I made the following initial sketch: 
![Free body diagram with distributed load panels]({{ '/assets/images/02_free_body_diagram_distributed_load_panels.jpg' | relative_url }})



2.
Truss Distributed load & Dimmensions: 
I decided to start with a height of 2m, with the goal to minimize total weight of the structure to satisfy design requirements. The number of panels I began with was 4, as a tester value that could later be adjusted as needed. Adding panels spreads a given load over more members, which may be necessary depending on my results. The 4 panel decision led me to start with a lower span of 9m (the upper span being set at  12m). Because I was analyzing the bridge in 2D, accounting for the 2.0m width was not a necessary design requirement to consider. In order to account for the distributed load in my analysis, I broke the laod up between the joints making up my top span. My math and design free-body diagram with tentative dimmensions is below: 
![Support reactions Ay and By]({{ '/assets/images/03_support_reactions_Ay_By.jpg' | relative_url }})


3.
I then utilized the method of joints to solve for member applied-load forces: 
![Method of joints member forces]({{ '/assets/images/04_method_of_joints_member_forces.jpg' | relative_url }})

Due to design symmetry, I was able to complete the table with all member applied-load forces: 
![Member forces table P]({{ '/assets/images/05_member_forces_table_P.jpg' | relative_url }})

4.
I then went on to calculate the maximum allowable vertical deflection, as the bridge could not deflect more than 25mm. The formula requires, unit loads of each target joint, member cross sectional area, and modulus of elasticity. 
![Max allowable vertical deflection formula]({{ '/assets/images/06_max_allowable_vertical_deflection_formula.jpg' | relative_url }})

Here is my unit load calculation for joint B, which I completed for the other top span joints A, E, G, and I as well. 
![Unit load calculation, full example at joint B]({{ '/assets/images/16_unit_load_calculation_joint_B_full_example.jpg' | relative_url }})

![Unit load table at joint B]({{ '/assets/images/07_unit_load_table_joint_B.jpg' | relative_url }})
Above is the organized table of my unit load findings. 

For my first calculation, when setting up my googlesheet, I chose an arbitrary cross sectional area of .09m^2. After conducting research on pedestrian bridge materals, I decided to chose structural steel. Structural steel is lighter than wood, durable, and easier to assemble compared to other construction materials. I later researched and implemented a more realistic cross section (which I will discuss later in my iterations section). Here is my first deflection calculation based off of the applied load: 
![Joint deflections, initial]({{ '/assets/images/08_joint_p_deflections_initial.jpg' | relative_url }})


At this point in my process I realized that I had to account for the self-weight of my members, which would impact joint deflection as well. To calculate the self weight, I multiplied (9.81m/s^2 x member length x area x density of structural steel), which I plugged into my spreadsheet.
Here is the ordered list of the self-weights of my members given the original .09m^2 cross section: 
![Self weight column values]({{ '/assets/images/15_self_weight_column_values.jpg' | relative_url }})
 
![Total deflections, recalculated]({{ '/assets/images/09_total_deflections_recalculated.jpg' | relative_url }})

5.
Stress Calculation: 
I calculated stress as Total Force (= self-weight force x applied force) divided by area. In order to calculate the self-weight force, I had to distribute member self-weights to each joint, then distribute these forces to each member. Here is an example self-weight force calcualtion for members AB and AC: 
![Joint A self-weight example]({{ '/assets/images/10_joint_A_self_weight_example.jpg' | relative_url }})

The results of my stress calcualtion utilizing the original .09m^2 cross section: 
![Member stress table in MPa]({{ '/assets/images/11_member_stress_table_MPa.jpg' | relative_url }})

My results fit the design requirements (all stresses were far below the required maximum of 125MPa for structural steel given the factor of safety of 2). Yet, I remembered that my cross-sectional area was unrealistic. 

6.
Joint Deflection Test Change: 
It was after conducting my first round of tests that I realized that I didn't check the deflection of any of the bottom span joints of my truss. I predicted that joint E would have the maximum limiting deflection, but wanted to varify my prediction with an analysis of bottom span joints D and F: 
![Iterations and deflection changes at D and F]({{ '/assets/images/12_iterations_deflection_changes_D_F.jpg' | relative_url }})

Here is the unit load table at joints D and F: 
![Unit load table at joints D and F]({{ '/assets/images/13_unit_load_table_joints_D_F.jpg' | relative_url }})


Cross-Sectional Area Design Iteration: 
Utilizing Contech Engineered Solutions "Pedestrian Truss & Rolled Girder Reference Guide" I learned that a realistic cross section for floor beams of structural steel bridges is .00217m^2 (based off of HSS 4x4x1/4, a cross section used in their 41' (about 12m) Arondale AZ structural steel bridge). 

Implementing this area change and recalculating the self-weight force of my members, I found the following max deflection and stress results: 
![Full analysis spreadsheet]({{ '/assets/images/14_full_analysis_spreadsheet.jpg' | relative_url }})
Above is my full spreadsheet, including self-weight and total truss weight details.  The maximum stress was measured in member DF at 7.64MPa, way below the maximum allowable 125MPa for a structural steel beam. This member accounts for the lowest factor of safety (without taking into account buckling) in the truss: the 250MPa yield stress limit divided by 7.64MPa is results in a factor of safety of about 33, way above the required 2. The maximum deflection was calculated in joint E at 0.76mm, way below the maxmimum allowable 25mm deflection. 

7.
Final Thoughts and Engineering Recommendations: 
In conclusion, my structural steel pedestrian bridge with a .00217m^2 cross section satisfies the city of Ithaca's design requirements. It is important to note that I did not take into account buckling in my analysis. While this was not required for this specific project, if I were to take this design further I would be sure to check for buckling as well. If the bridge is to be built, testing that the bridge members under compression don't fail in buckling (maxing out the material strength limit) would be a necessary step. 

Below is my final bridge drawing with chosen cross-section: 
![Final design drawing, truss elevation and HSS section]({{ '/assets/images/17_final_design_drawing_truss_elevation_hss_section.jpg' | relative_url }})










