---
layout: project
title: Blade Design & Wind Tunnel Testing
description: MAE4272 FLuids & Heat Transfer Lab Final Project
image: /assets/images/blade_design.png
---

### Project Overview
The objective of this project was to design, manufacture, and experimentally validate a small-scale three blade wind turbine, optimized for power extraction at a fixed rotational speed of 1500 RPM. Working within constraints on blade dimensions, material strength, and max operating torque, my team developed a 6 in. radius rotor using aerodynamic optimization techniques suited for low Reynolds number wind conditions. The primary design goal was the maximize aerodynamic efficiency while ensuring the blades could withstand the structural loads experienced during operation. 

### Design Process
My team selected the SG6043 airfoil for its high lift to drag ratio at low Reynolds numbers and developed spanwise chord and pitch distributions using Blade Element Theory (BET) and Blade Momentum Theory (BMT). The blade geometry was designed to maintain an eight degree angle of attack along the span, assuming an axial induction factor 1/3. We then translated the calculated distributions into a 3D CAD model in Fusion 360 using lofted airfoil sections. To evaluate structural integrity and operating constraints, we simulated aerodynamic loading across a range of wind speeds and rotational velocities, calculating blade bending stresses, tensile stresses, and turbine torque. The resulting geometry was 3D printed out of Acura 25 and assembled into the wind tunnel turbine test setup.

### Testing Summary
The completed turbine was tested in a wind tunnel at freestream velocities of 4.0, 4.6, 5.0, and 5.5 m/s. Using a magnetic torque brake controlled through LabVIEW, we varied the applied torque and recorded steady-state rotational speed, torque, and shaft power. Experimental data was used to generate power, power coefficient, and tip-to-speed ratio curves to compare physical performance against theoretical predictions. The blades survived all wind tunnel tests without structural failure, and measured free spin speeds were within 7-12% of theoretical predictions. However, max measured power reached only approximately 0.65 W, compared to the theoretical prediction of 6.4 W. This discrepancy highlighted the limitations of our aerodynamic assumptions, particularly the effects of low Reynolds numbers, surface roughness, and mechanical losses. A second design iteration would incorporate Reynolds number specific airfoil data, a variable axial induction factor, and an increased chord near the blade tip to improve starting torque and overall power extraction.

### My Individual Contribution
I contributed to the aerodynamic design and structural analysis of the turbine, including proposing airfoil candidates and providing MATLAB tools to calculate blade structural loading using Blade Element Theory. I also aided in the development of the airfoil cross-sectional FBD used to resolve aerodynamic forces into their respective components for structural analysis. During experimental testing, I helped manage the LabVIEW data acquisition system to ensure reliable operation and sufficient data collection throughout the wind tunnel tests. Additionally, I led the team's design review presentation, communicating our design decisions, analytical approach, and predicted performance against experimental results.

### Figures

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/blade_CAD.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 1: Final Blade Design Rendered CAD Model</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/airfoil_fbd.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 2: Airfoil Free Body Diagram</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/pitch_chord_distr.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 3: Blade Pitch and Chord Distribution</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/stress_curves.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 4: Structural Stress Curves</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/torque_curve.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 5: Turbine Torque Curves</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/power_curves.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 6: Experimental Power Curves</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/power_curves_comparison.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 7: Theoretical and Experimental Power Curves</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/tsr_rpm.png' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 8: Tip Speed Ratio vs. Rotational Speed</figcaption>
</figure>

<figure style="width: 100%; margin: 40px auto; text-align: center;">
    <img src="{{ 'assets/images/blade_testing.jpg' | relative_url }}"
         style="display: block; width: 100%; max-width: 1100px; height: auto; margin: 0 auto;">
    <figcaption>Figure 9: Wind Tunnel Testing of Blade</figcaption>
</figure>