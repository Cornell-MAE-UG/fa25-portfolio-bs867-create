---
layout: project
title: 
description: Breaking down a fluid machine and explaining all of its components and rebuilding it
image: /assets/images/kirby-cone.jpg
---

Partner: Nayana Zachariah (netID: ngz3)

# Table of Contents
- [Baseline Design Results & Questions](#baseline-design)
- [Functional Prototype](#functional-prototype)
- [Client Report](#client-report)

# Baseline Design

## Results:
1. Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.

<img src="{{ '/assets/images/torque_wrench_base_calc.jpeg' | relative_url }}" alt="Torque wrench baseline calculations" width="500">

2. Results from FEM calculation of base design. From the FEM find the maximum normal
stress (anywhere) and deflection of the load point.

The maximum normal stress is 71.9 ksi at the bottom right if viewed from above. The deflection at the load point is 0.4653 inches. 

<img src="{{ '/assets/images/base_deflection.png' | relative_url }}" alt="Base FEM deflection" width="500">
Figure 1: Baseline design deflection across troque wrench from FEM analysis
<img src="{{ '/assets/images/base_normal_stress.png' | relative_url }}" alt="Base FEM deflection" width="500">
Figure 2: Baseline design normal stress contour plot from FEM analysis
<img src="{{ '/assets/images/base_normal_zoom.png' | relative_url }}" alt="Base FEM deflection" width="500">
Figure 3: Baseline design normal stress contour plot from FEM analysis zoomed in on the drive-handle connection

## Questions:

1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM maximum normal stress was much higher than the hand calculated stress, being over twice as large in the FEM. This is because the hand calculated model is calculating stress along the midline of the handle, and we model the wrench as a cantilever beam. The FEM on the other hand, takes the concentrated stresses around the bottom edge of the drive into consideration, which is where the max normal stress occurs. This concentrated stress can be seen in Figure 3, where the FEM analysis of the normal stress is zoomed in on the drive.  

2. How do the FEM and hand calculated displacements compare? If they differ, why?
The FEM had a larger displacement, but unlike the max normal stress the values didn’t differ as much, giving us a percent error of 9.5%. This difference is due to how we simplify our model to a cantilever beam whereas the FEM takes the entire 3D wrench geometry into consideration as it deforms. Also, in the FEM, the bottom 0.1 inch of the drive is allowed to deform, whereas in our hand calculations, we had zero displacement for the entire drive.

