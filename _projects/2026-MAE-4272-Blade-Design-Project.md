---
layout: project
title: MAE 4272 Blade Design Project
description: MAE 4272 - Fluids and Heat Transfer Laboratory blade design project
technologies: [Autodesk Fusion 360, Excel (BEM Modeling), LabVIEW, ANSYS Fluent, Wind Tunnel Testing, Prototyping, Circuits]
image: /assets/images/blade.png
---


Here is the final report PDF for viewing: [MAE 4272 Final Report]({{ "/assets/MAE-4272-Final-Report.pdf" | relative_url }})

Here is the presentation PDF for viewing: [MAE 4272 Presentation]({{ "/assets/MAE-4272-Presentation.pdf" | relative_url }})

Press this [link](https://cornellprod-my.sharepoint.com/:x:/g/personal/qc95_cornell_edu/cQqPdm6xl05PR6LTTzPo3oqAEgUDUEDEfjiPU_UP5JznLQCTgg) for the Excel blade geometry and BEM computations

#### MAE 4272 Blade Design Project: 

#### Project Overview
As part of a four-person mechanical engineering team, I designed, fabricated, and tested a custom three-bladed horizontal-axis wind turbine rotor to maximize aerodynamic power extraction (C<sub>p</sub>) in a low-Reynolds-number wind tunnel environment. The project required outperforming a benchmark tapered, twisted NACA 4412 rotor (Blade #7, which peaked at 0.417 W and 7% C<sub>p</sub> at 4.64 m/s) while satisfying strict physical and test-rig constraints: a 6-inch maximum blade span, an axial extent under 2 inches, a 0.025-inch minimum print resolution, a 2000 RPM target ceiling, and compatibility with a magnetic-particle brake rated to 3.5 Ncm and 2 W of thermal dissipation.

![Final CAD geometry and printed Accura 25 blades]({{ "/assets/images/blade-cad-and-print.png" | relative_url }})
*Figure 1: CAD model in Autodesk Fusion 360 (6 inch span, 1.92 inch axial extent) and the final printed Accura 25 blades.*

#### Design Process & Modeling

We selected the cambered HAM-STD HS1-708 airfoil after XFOIL polar comparisons at Re = 50,000 showed a 28.1% higher maximum lift-to-drag ratio than the baseline NACA 4412 (C<sub>L</sub>/C<sub>D</sub> = 42.8 at α = 7.25° versus 33.4 at α = 9.75°), while maintaining a healthy stall margin. Using Blade Element Momentum (BEM) theory in Excel, we separated the 6-inch span into 20 radial stations for a design tip speed ratio of 8 (1880 RPM at 6.57 m/s freestream velocity). To keep the outer span near Re = 50,000 without violating the 2-inch axial limit near the hub, we coupled a Reynolds-targeted chord taper (59.7 mm at the root down to 21.5 mm at the tip) with a continuous pitch twist (33.9° to -0.1°) and linked the spreadsheet directly to a Fusion 360 parameter CSV for rapid CAD iteration. When initial uncoupled BEM predictions exceeded the physical wind power available in the air, we cross-checked against the 59.3% Betz limit to establish a realistic 2.97 W ceiling and 1.51 Ncm operating torque, and verified a root cantilever bending stress of 2.94 MPa (safety factor of 18.7 in Accura 25 resin).

![Airfoil polar comparison for HAM-STD HS1-708 vs. NACA 4412]({{ "/assets/images/airfoil-polar-comparison.png" | relative_url }})
*Figure 2: Aerodynamic polar comparison at Re = 50,000 showing the superior lift-to-drag ratio of the HAM-STD HS1-708 airfoil.*

#### Wind Tunnel Testing & Results

The SLA-printed blades were mounted in Upson Hall 256's suction wind tunnel and evaluated across multiple tunnel speeds (3.06 m/s to 5.47 m/s) by stepping up B5Z magnetic-particle brake voltage in LabVIEW while logging Pitot wind speed, RPM, and brake torque until stall or thermal limits were reached. During an initial high-speed test at 5.61 m/s, an unbraked runaway spin above 2500 RPM caused fracture at the sharp, unfilleted hub attachment neck, highlighting a stress concentration omitted from our root-beam model. After reprinting the blades and adopting a pre-loaded startup procedure (4 to 5 V initial brake load), our rotor delivered 0.860 W at 4.44 m/s (more than double Blade #7's 0.417 W at 4.64 m/s), achieved a peak efficiency of 22.4% C<sub>p</sub> at 4.08 m/s (over 3x Blade #7's 7% C<sub>p</sub>), and reached a maximum output of 1.99 W at 5.47 m/s before prematurely halting at the brake's 2 W thermal limit. If the B5Z magnetic-particle brake had a higher thermal dissipation limit than 2 W, our experiment would have continued with higher brake voltage loads and expectedly returned a peak power output higher than 1.99 W.

![Experimental Power vs. RPM curves comparing our Group 171 blade and Blade #7]({{ "/assets/images/power-curves.png" | relative_url }})
*Figure 3: Experimental shaft power (P in Watts) versus rotational speed (ω in RPM) across tested wind speeds, demonstrating more than a 2x power increase over Blade #7 at comparable airflow.*

#### My Contribution

I built the Excel BEM model that generated the 20-station chord, twist, and Fusion 360 CSV geometry parameters, performed the Betz-limit and root bending stress calculations, and modeled the blade geometry in Fusion 360 to meet the 1.92-inch axial extent and 0.025-inch trailing-edge print tolerances. During testing, I assisted with wind tunnel data acquisition and led the post-processing of all power curves, tip speed ratios (TSRs), and power coefficient comparisons against the baseline Blade #7 rotor.

