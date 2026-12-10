---
layout: project
title: Torque Wrench Design
description: MAE 3270 Final Design Project
technology: MATLAB, ANSYS, Granta EduPack
featured: true
image: /assets/images/Improved_Deformation.png
imagealt: Improved torque wrench deformation analysis
---

## MAE 3270 - Final Design Project
## 5.1 Baseline Design
### 5.1.1 Results
The baseline torque wrench was made of M42 Steel and was analyzed at a rated torque of 600 in-lbf. The analytical calculations were performed using MATLAB, assuming the wrench behaves like a cantilever beam.

| Parameter | Value |
|---|---:|
| Lever Arm | 16 in |
| Width | 0.45 in |
| Thickness | 0.50 in |
| Applied force | 37.50 lbf |
| Young's modulus | 32,000,000 psi |

### Analytical Results

| Parameter | Result |
|---|---:|
| Maximum normal stress | 35.56 ksi |
| Maximum deflection | 0.421 in |
| Strength safety factor | 10.41 |
| Fracture safety factor | 1.06 |
| Fatigue safety factor | 4.22 |
| Estimated weight | 1.04 lb |
| Estimated material cost | $6.26 |

The baseline design did not satisfy the minimum deflection of 1 inch or the minimum fracture safety factor of 2.

#### Finite Element Analysis Results

The baseline design was analyzed in ANSYS Mechanical using a fixed support on the drive and a lateral force of 37.5 lbf at the end of the handle.

| Parameter | Original Mesh | Refined Mesh |
|---|---:|---:|
| Maximum deformation (in) | 0.46303 | 0.46647 |
| Maximum principal stress (ksi) | 166.07 | 126.76 |

![Baseline Deformation]({{ site.baseurl }}/assets/images/Baseline_Deformation.png)

![Baseline Stress]({{ site.baseurl }}/assets/images/Baseline_Stress.png)

![Baseline Refined Deformation]({{ site.baseurl }}/assets/images/Baseline_Refined_Deformation.png)

![Baseline Refined Stress]({{ site.baseurl }}/assets/images/Baseline_Refined_Stress.png)

### 5.1.2 Questions

1. The max normal stress calculated using MATLAB was 35.56 ksi, while the refined FEM analysis was 126.76 ksi. The FEM result was higher because the analytical calculations assumed a cantilever beam and didn't account for stress concentrations near the square drive. The max stress was sensitive to the mesh size.

2. The analytical displacement was 0.421 in, while the refined FEM displacement was 0.46647 in. The FEM result was about 10.8% higher. This can be attributed to the simplified geometry and conditions assumed in the analytical calculations. 

## 5.2 Improved Design
### 5.2.1 Results

#### CAD Model

The baseline geometry was modified using ANSYS Discovery. The lever arm was increased from 16 inches to 26 inches to increase deflection and improve the sensitivity of the torque wrench.

| Parameter | Value |
|---|---:|
| Lever arm | 26 in |
| Overall length | 28 in |
| Width | 0.45 in |
| Thickness | 0.50 in |
| Square drive | 3/8 in |

![Improved CAD Model]({{ site.baseurl }}/assets/images/Torque_Wrench_Improved.png)

#### Material Selection

AISI 4340 steel, oil quenched and tempered at 540 degrees Celsius, was selected using Granta EduPack because of its strength, fracture toughness, and lower material cost compared to M42 steel.

| Property | Value |
|---|---:|
| Young's modulus | 30,900,000 psi |
| Poisson's ratio | 0.29 |
| Yield strength | 140 ksi |
| Fracture toughness | 33.7 ksi√in |
| Fatigue strength (100,000 cycles) | 75 ksi |
| Density | 0.285 lb/in³ |
| Material price | $0.889/lb |

#### Loading and Boundary Conditions

A fixed support was applied to the upper 0.4 inches of the square drive. A lateral force of 23.077 lbf was applied at the end of the handle in the X-direction to produce a torque of 600 in-lbf.

![Loading and Boundary Conditions]({{ site.baseurl }}/assets/images/Improved_Loading.png)

#### Analytical Results

| Parameter | Result |
|---|---:|
| Maximum normal stress | 35.56 ksi |
| Deflection | 1.152 in |
| Strength safety factor | 3.94 |
| Fracture safety factor | 2.39 |
| Fatigue safety factor | 2.11 |

The improved design satisfies all four analytical design requirements.

#### Finite Element Analysis Results

| Parameter | Analytical | FEM |
|---|---:|---:|
| Maximum normal stress (ksi) | 35.56 | 143.02 |
| Maximum deformation (in) | 1.152 | 1.2282 |

![Improved Deformation]({{ site.baseurl }}/assets/images/Improved_Deformation.png)

![Improved Stress]({{ site.baseurl }}/assets/images/Improved_Stress.png)

The improved design satisfies the minimum deflection requirement of 1 inch. The high localized stress near the square drive indicates that further design improvements and stress analysis should be done to verify the safety factors.

#### Economic and Environmental Considerations

| Parameter | Baseline | Improved |
|---|---:|---:|
| Estimated weight (lb) | 1.04 | 1.67 |
| Estimated material cost ($) | 6.26 | 1.48 |

Although the improved design is heavier, the estimated material cost is about 76% lower than the baseline design.

- Recyclability: Yes
- Recycled fraction in current supply: 40%
- Machining speed: 42 sfm
- Fresh water resistance: Acceptable
- Salt water resistance: Limited use

A protective coating could be applied to improve corrosion resistance.

### 5.2.2 Reflection

1. I would consider ergonomics, manufacturing costs, corrosion protection, accuracy, and user safety. I would also consider the appearance of the wrench and how comfortable it is to use.

2. I would need more knowledge about manufacturing processes, heat treatment, material costs, fatigue testing, and torque wrench calibration. Additional experience with CAD and FEM would also be beneficial.

3. I would consult experienced engineers, manufacturers, engineering textbooks, technical standards, and material databases. I would also conduct physical testing to validate the analytical and FEM results.

4. Engineering technologies, materials, and manufacturing methods are constantly evolving. Throughout my career, I plan to continue learning through professional experience, additional training, and collaboration with other engineers.
