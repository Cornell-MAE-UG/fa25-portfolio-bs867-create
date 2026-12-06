---
layout: project
title: Design & Analysis of a Torque Wrench
description: Breaking down a fluid machine and explaining all of its components and rebuilding it
image: /assets/images/torque_wrench.png
---

Partner: Nayana Zachariah (netID: ngz3)

# Table of Contents
- [Baseline Design Results & Questions](#baseline-design)
- [Final Design Results & Reflection](#my-final-design)


# Baseline Design

## Results:
1. Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.

    <img src="{{ '/assets/images/torque_wrench_base_calc.jpeg' | relative_url }}" alt="Torque wrench baseline calculations" width="500">
    Figure 1: Calculations of baseline design's max normal stress and deflection of load point

2. Results from FEM calculation of base design. From the FEM find the maximum normal
stress (anywhere) and deflection of the load point.

    The maximum normal stress is 71.9 ksi at the bottom right if viewed from above. The deflection at the load point is 0.4653 inches. 

   <img src="{{ '/assets/images/base_deflection.png' | relative_url }}" alt="Base FEM deflection" width="500">

   Figure 2: Baseline design deflection across troque wrench from FEM analysis
   
   <img src="{{ '/assets/images/base_normal_stress.png' | relative_url }}" alt="Base FEM normal stress" width="500">
   
   Figure 3: Baseline design normal stress contour plot from FEM analysis
   
   <img src="{{ '/assets/images/base_normal_zoom.png' | relative_url }}" alt="Base FEM normal stress zoomed" width="500">
   
   Figure 4: Baseline design normal stress contour plot from FEM analysis zoomed in on the drive-handle connection

## Questions:

1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

    The FEM maximum normal stress was much higher than the hand calculated stress, being over twice as large in the FEM. This is because the hand calculated model is calculating stress along the midline of the handle, and we model the wrench as a cantilever beam. The FEM on the other hand, takes the concentrated stresses around the bottom edge of the drive into consideration, which is where the max normal stress occurs. This concentrated stress can be seen in Figure 3, where the FEM analysis of the normal stress is zoomed in on the drive.  

2. How do the FEM and hand calculated displacements compare? If they differ, why?

    The FEM had a larger displacement, but unlike the max normal stress the values didn’t differ as much, giving us a percent error of 9.5%. This difference is due to how we simplify our model to a cantilever beam whereas the FEM takes the entire 3D wrench geometry into consideration as it deforms. Also, in the FEM, the bottom 0.1 inch of the drive is allowed to deform, whereas in our hand calculations, we had zero displacement for the entire drive.


# My Final Design

## Results: 

1. Image(s) of CAD model. Must show all key dimensions.
    <img src="{{ '/assets/images/final_CAD_model.jpeg' | relative_url }}" alt="Final CAD model" width="500">
    Figure 5: Final CAD model with labeled dimensions

2. Describe material used and its relevant mechanical properties.
    
    Material: Titanium, Ti-6Al-4V
    
    Young’s Modulus = 16.7e6 psi 
    
    Poisson's Ratio = .36  
    
    Tensile Strength = 152.5e3 psi
    
    Fracture Toughness  = 82.8e3 psi sqrt(in)
    
    Fatigue Strength = 97e3 psi 
    
    Density = .16 lbs/in^3

3. Diagram communicating how loads and boundary conditions were applied to your FEM model.
    
    The applied load was caluclated by dividing the the required moment 600 lbf⋅in by the length of our handle to the center of the drive, 18 in. We applied this load to the face highlighted below in the x direction. 
    <img src="{{ '/assets/images/applied_force.jpeg' | relative_url }}" alt="Final FEM applied force" width="500">
    Figure 6: Final design diagram of where and how the load was applied in the FEM model

    I applied boundary conditions to the top 0.4 in of the drive, where it could not displace at all in the x, y, and x directions. The bottom 0.1 in of the drive was still allowed to move, unlike our assumptions for the hand calculation where the entire 0.5 in of the drive was fixed and not allowed to displace at all. 
    <img src="{{ '/assets/images/boundary_cond.jpeg' | relative_url }}" alt="Final FEM boundary conditions" width="500">
    Figure 7: Final design diagram of where and how boundary contions were applied on drive in the FEM model

4. Contour plot of maximum normal stress from FEM
    <img src="{{ '/assets/images/final_normal_stress.png' | relative_url }}" alt="Final FEM normal stress" width="500">
    Figure 8: Final design normal stress contour plot from FEM analysis

5. Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection.

    The maximum normal stress in the FEM is 69.0 ksi and is concentrated on the bottom right corner of the drive if viewed from above. This corner is in tension while the other is in compression (this other corner is where the minimum normal stress is felt). The load point deflection is 1.2123 inches felt on the end of the handle, while the drive head has a minimum deflection of 0 inches, which is what we set as our boundary condition. 

    <img src="{{ '/assets/images/final_normal_zoom.png' | relative_url }}" alt="Final FEM normal stress zoomed" width="500">
    Figure 9: Final design normal stress contour plot from FEM analysis zoomed in on the drive-handle connection

    <img src="{{ '/assets/images/final_deflection.png' | relative_url }}" alt="Final FEM deflection" width="500">
    Figure 10: Final design deflection across troque wrench from FEM analysis

6. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.

    Weight: .396 lbs 
    
    Cost: $4.59 (11.6 USD/lb)
    
    Recyclability: It is recyclable and disposable
    
    Machinability: Moderately machinable
    
    Corrosion: Excellent resistance to fresh water corrosion


## Reflection:

1. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

    I would consider the pollution during the manufacturing process (i.e. melting the raw materials). It should have an ergonomic handle, so that may include more fillets on the handle or a rubber casing on the handle for additional comfort. This would increase manufacturing costs as well so the manufacturing process should be as streamlined as possible. 

2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

    I would need to know where to source the material (Titanium 6Al-4V) as well as machinery for manufacturing. I would also need an estimate of demand to know how much I need to produce since I wouldn’t want a surplus or shortage of the product. When I know how much I want to produce, this would help me then figure out how many people I need to hire. I would also need to know all of the different steps in the manufacturing process so I know who I need to hire to handle specific tasks. 

3. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?

    I would reach out to experts in my field or seniors at work who have more experience and knowledge about those specific topics and skills. I would also try and find textbooks at libraries. 

4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

    I think that lifelong learning is essential for engineers because we are always changing and adapting- creating new technologies, the rise of AI, new rules and regulations, etc. I envision myself pursuing higher education while starting my career to continue learning new things. In the future, I envision myself always trying and learning new technologies that come out to see their uses and benefits and keeping up with academic reports to see how engineering academia changes.   
