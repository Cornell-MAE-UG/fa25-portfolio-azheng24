---
layout: default
title: 'MAE 3270 Torque Wrench Design'
description: Design and finite element analysis of a horizontally indicating torque wrench rated for 600 in-lbf.
image: /assets/images/torque-wrench-cad-dimensions.png
---

<style>
  img[src*="/torque-wrench-"] {
    display: block;
    width: 100%;
    max-width: 480px;
    height: auto;
    margin-inline: auto;
  }

  .torque-wrench-figure-label {
    text-align: center;
  }
</style>

# MAE 3270 Torque Wrench Design

I worked with Gary Chau on this project.

## Hand Calcs:

[![Baseline M42 steel hand calculations showing 35.56 ksi maximum stress and 0.4214 in load-point deflection.]({{ '/assets/images/torque-wrench-baseline-hand-calcs.jpg' | relative_url }})]({{ '/assets/images/torque-wrench-baseline-hand-calcs.jpg' | relative_url }})

## FEM model pictures

![Baseline ANSYS model showing the drive support and 37.5 lbf applied at the load point.]({{ '/assets/images/torque-wrench-baseline-fea-setup.png' | relative_url }})

*Figure 1. Baseline ANSYS setup.*
{: .torque-wrench-figure-label}

![Baseline normal stress contour showing the peak at the drive–handle junction.]({{ '/assets/images/torque-wrench-baseline-stress.png' | relative_url }})

*Figure 2. Baseline normal stress.*
{: .torque-wrench-figure-label}

![Baseline total deformation contour showing the largest displacement at the load point.]({{ '/assets/images/torque-wrench-baseline-deformation.png' | relative_url }})

*Figure 3. Baseline total deformation.*
{: .torque-wrench-figure-label}

FEM results: FEM Max normal stress =111.05 ksi at the drive handle junction; load point deflection 0.47 in

## Baseline model Reflection questions:

### 1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEA maximum normal stress is 111.05 ksi while a 35.56 ksi max stress as found from the hand calculations. The peak was found to be where the handle and the drive meet. The torque is transferred into the bar from the ⅜ inch drive so the stress at that location is very concentrated. This also means that it does not follow the simple beam theory equation that was used in the hand calculations which represents the handle as a rigid fixed joint at the drive. However moving further away from the drive, the bending stress along the handle does match the hand calculations.

### 2. How do the FEM and hand calculated displacements compare? If they differ, why?

The displacement is about 0.47 in the FEM model while it is about 0.421 from the hand calculations. The hand calcs are assumed that the handle is perfectly fixed (and cannot rotate) at the drive end but in the FEM model, the drive below the clamp is able to twist and the joint can flex a little bit which makes the handle rotate near the base and thus increases the deflection at the end.

## Your Design:

### Design Summary:

The baseline design was M42 steel that failed the requirements of a load-point deflection only being 0.421 in (below the minimum 1 in) and having a crack-growth safety factor of 1.06 (below the required 2). M42 is strong but has a low fracture toughness of about 15 ksi√in. That means its allowable stress was limited by the crack growth instead of the strength factor. A fix to this was to switch the materials to 17-4PH H1025 stainless steel which is 7x tougher than M42. The deflection is given by the equation δ = 2σ<sub>allow</sub>L<sup>2</sup>/(3Eh) so I kept the width at 0.45 in so the drive can remain the ⅜ size constraint but simply increased the L to 21 in to get that targeted deflection. The b value was then changed to 0.37 in so that the fatigue requirement was met. The final design was then calculated using the conservative values from Granta’s property range and it was found that the δ = 1.05 in, X<sub>o</sub> = 3.02, X<sub>K</sub> = 5.56, X<sub>S</sub> = 1.53.

### Material:

17-4PH H1025 has both a high strength with a high fracture toughness, allowing the handle to get a high enough stress to meet that deflection greater than 1 in without having the risk of crack growth. This material also has good resistance to fresh water and is recyclable all while being half the cost per pound of M42.

| Property | Granta range | Value used |
| --- | --- | --- |
| Young’s modulus E | 28.6–30 ×10⁶ psi | 30 ×10⁶ psi |
| Poisson’s ratio ν | 0.27–0.281 | 0.275 |
| Yield strength S<sub>y</sub> | 145–160 ksi | 145 ksi |
| Tensile strength S<sub>u</sub> | 155–171 ksi | — |
| Fracture toughness K<sub>IC</sub> | 106–129 ksi√in | 106 ksi√in |
| Fatigue strength (10⁵ cycles, R = −1) | ≈ 73–103 ksi (from S–N model) | 73.4 ksi |
| Density ρ | 0.282–0.284 lb/in³ | 0.283 lb/in³ |
| Price | $2.99–3.36/lb | $3.18/lb |

### CAD Image caption:

Figures 4–5. The CAD model of the new torque Wrench. Handle cross section: width h=0.45 in (bending direction) x thickness b=0.37 in. Load point L=21 from the center of the drive. The ⅜ in square drive stayed the same with it being 0.5 in tall, centered on the bar’s width, and 0.25 in from the back end.
{: .torque-wrench-figure-label}

![CAD close-up showing the handle cross-section and square-drive dimensions.]({{ '/assets/images/torque-wrench-cad-dimensions.png' | relative_url }})

*Figure 4. Handle cross-section and square-drive dimensions.*
{: .torque-wrench-figure-label}

![CAD side view showing the 21-inch distance from the drive center to the load point.]({{ '/assets/images/torque-wrench-cad-drawing.png' | relative_url }})

*Figure 5. Distance from the drive center to the load point.*
{: .torque-wrench-figure-label}

### Loads and boundary conditions caption:

Figure 6. The FEM loads and boundary conditions. There is a fixed support applied to the top of the 0.4 in of the ⅜ in drive. That represents the socket clamping the drive. A force of 28.57 lbf derived from the T of 600 lb in, is applied to the end of the 21 in handle from the drive’s center.
{: .torque-wrench-figure-label}

![Final ANSYS setup showing the fixed support at the square drive and the 28.57 lbf force at the load point.]({{ '/assets/images/torque-wrench-final-fea-setup.png' | relative_url }})

### Hand Calc results:

[![Final 17-4PH H1025 torque wrench hand calculations for stress, deflection, safety factors, and weight.]({{ '/assets/images/torque-wrench-final-hand-calcs.png' | relative_url }})]({{ '/assets/images/torque-wrench-final-hand-calcs.png' | relative_url }})

### FEM Results:

The FEM gives a load-point deflection of 1.10 in which is about 5% greater than what the hand calcs gave of around 1.046 in due to the drive twisting a little bit where the hand calculations ignore this. The max normal stress is 76.06 ksi at the drive handle while the hand calculations were 48.05 ksi but it is greater in the model due to the stress concentration there. Along the handle, the FEM model does match the calculated values.

![Final ANSYS normal stress contour showing the 76.06 ksi peak at the drive–handle junction.]({{ '/assets/images/torque-wrench-final-stress.png' | relative_url }})

*Figure 7. Final design normal stress.*
{: .torque-wrench-figure-label}

![Final ANSYS total deformation contour showing approximately 1.10 inches of displacement at the load point.]({{ '/assets/images/torque-wrench-final-deformation.png' | relative_url }})

*Figure 8. Final design total deformation.*
{: .torque-wrench-figure-label}

### Weight, cost, environmental factors:

The new design is lighter and around half of the cost in terms of materials. It is also recyclable and has very good corrosion resistance in fresh water. The only issue would be the machinability because it machines very slowly. Machining is below average in the hard condition but this metal can be machined before it is heat treated.

#### 10. Weight, cost and environmental factors

| Factor | Baseline (M42) | My design (17-4PH H1025) |
| --- | --- | --- |
| Weight | 1.04 lb | 0.99 lb (1.10 lb for the full 23.25 in bar) |
| Material cost | $6.26 | ≈ $3.14 (0.99 lb × $3.18/lb) |
| Recyclable | Yes | Yes (34% recycled content in current supply) |
| Fresh-water resistance | Acceptable | Excellent |
| Machinability | Average | Below average (machining speed 44 sfm) |

## Reflection

### 1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

Ergonomics is something that I would heavily consider when designing and manufacturing this part. 600 in-lbs is a considerable amount of torque for a person to counteract without a comfortable grip. I would add a comfortable grip, round the sharp edges and improve the surface finish to make the wrench safer and more appealing to customers. From a safety standpoint, I would also consider the potential for failure at the stress concentration between the drive and handle. This is a potentially dangerous point if anything gets overtorqued.

### 2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

To fully design, cost and manufacture this torque wrench, more information on the manufacturing processes and cost need to be evaluated. Furthermore, more knowledge about heat treatment of this sort of metal is also needed in order to machine it fully because the process would take too long with machining a hard metal like this so you would first need to make it soft and then heat treat it to harden it. Other skills needed include tolerancing, GD&T, the standards for torque tools, DFMA, and some physical testing to validate the FEA model.

### 3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

To find knowledge on manufacturing this tool, engineering handbooks are very useful especially the Machinery’s Handbook but also look into what other companies are using for industry standard torque toolings and suppliers/manufacturers. Talking to some more experienced engineers and people who have been machining their whole life can also teach a lot about the process of heat treatment in industry. Finally, simply just do it mentally where you just manufacture it and get hands on testing, prototyping, and validation and serve very well in learning these skills and acquiring the knowledge.

### 4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career

I think lifelong learning is essential for engineers because the knowledge acquired in school only provides a foundation for solving real-world engineering problems. Even in a simple torque wrench, there are many considerations which include material choice, economics, and safety. As technology like AI evolves, we must be quick to recognize the limitations of our own knowledge and willing to adapt. Throughout my career, I envision myself approaching continuously learning by taking on projects and responsibilities outside my comfort zone.
