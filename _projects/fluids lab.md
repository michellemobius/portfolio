---
layout: project
title: "MAE 4272 - Wind Turbine Blade Design"
description: MAE 4272
technologies: [Git, MATLAB, Python]
image: /assets/images/blade.png
order: 2
---

## Project Overview

My four-person team designed, manufactured, and wind-tunnel tested a three-blade horizontal-axis wind turbine rotor. Our objective was to maximize shaft power extraction at a fixed operating point of 2000 RPM and 5 m/s (a tip speed ratio of 7.45), targeting a power coefficient ($C_p$) of 0.30. The blades had to fit within a 6-inch radius and 2-inch axial envelope, attach cleanly to an existing hub, survive testing when SLA 3D-printed in Accura 25 resin, and stay within the 0.035 N·m torque and 3500 RPM limits of the test rig's magnetic particle brake.

![Final Wind Turbine Blade]({{ '/assets/images/blade.png' | relative_url }})
*Figure 1: Final SLA-printed SG6043 wind turbine rotor.*

## Design Process

Using Blade Element Momentum (BEM) theory and low-Reynolds-number airfoil data, we selected the SG6043 airfoil over the baseline NACA 4412. The SG6043 offered an 18% higher peak lift-to-drag ratio and a higher design lift coefficient (1.37 vs. 1.14), allowing us to generate the required lift with less blade area and lower skin-friction drag. We then optimized the spanwise twist (30.1 degrees total) and chord taper (0.333 ratio) to maintain an efficient local angle of attack while reducing root bending moments. At the worst-case 7 m/s wind speed, our structural analysis predicted a peak root bending stress of 4.12 MPa, providing a material factor of safety of 13.8 and a brake torque factor of safety of 1.22.

![BEM Rotor Power Curve]({{ '/assets/images/bem-power-curve.png' | relative_url }})
*Figure 2: BEM predicted power curves comparing the baseline NACA 4412 against our SG6043 iterations at 5.0 m/s.*

## Testing Summary

We tested the printed rotor in Cornell's Upson 256 wind tunnel at 4.49, 5.09, and 6.22 m/s, incrementally increasing brake torque until stall. The blades met all geometric, structural, and safety constraints, running up to 3290 RPM with no damage and reaching a peak power of 1.592 W at 2171 RPM and 6.22 m/s. Stall occurred consistently at a tip speed ratio of 6.40 to 6.46 across all three wind speeds, confirming that our spanwise twist held the local angle of attack steady. Although peak $C_p$ reached 0.111 rather than the 0.30 target, post-test analysis traced the gap to operating at a 25k to 35k Reynolds number instead of the 50k to 100k design assumption, which increased viscous drag and laminar separation.

![Power Coefficient vs. Tip Speed Ratio]({{ '/assets/images/cp-vs-tsr.png' | relative_url }})
*Figure 3: Experimental power coefficient ($C_p$) vs. tip speed ratio ($\lambda$) across all three tested wind speeds.*

## My Contribution

I owned the structural validation and experimental data analysis for the rotor. Before printing, I ran the root bending stress analysis using actuator disc theory and our CAD cross-section properties, verifying a 4.12 MPa peak stress and a 13.8 factor of safety for the Accura 25 resin. During testing, I operated the wind tunnel sweeps, built the MATLAB pipeline to convert raw torque, RPM, and Pitot tube measurements into power, torque, and Cp curves, and did root cause analysis on our experimental results, tracing the performance gaps to low-Reynolds-number viscous drag and tunnel blockage velocity drift.