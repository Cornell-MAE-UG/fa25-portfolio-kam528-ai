---
layout: project
title: Torque Wrench Redesign
description: Material selection, beam calculations, and finite element analysis of a torque wrench.
image: /assets/images/torque-wrench-007.png
imagealt: ANSYS deformation contour of the redesigned torque wrench
thumbnail: /assets/images/torque-wrench-007.png
technologies:
  - Fusion 360
  - ANSYS Mechanical
  - MATLAB
---

<style>
.project-image,
.torque-figure img {
  display: block;
  width: auto;
  max-width: 100%;
  height: auto;
  margin-inline: auto;
}
.torque-figure {
  width: 100%;
  max-width: 52rem;
  margin: 1.5rem auto 2rem;
}
.torque-figure figcaption {
  text-align: center;
  margin-top: 0.5rem;
}
.torque-table {
  max-width: 100%;
  overflow-x: auto;
}
</style>

We redesigned a torque wrench handle by changing its material and cross section, then compared beam calculations with static finite element analysis. The baseline used M42 steel. The redesigned handle used 7075-T6 aluminum and included a 0.125 in fillet at the drive transition.

[Download the full project report]({{ '/assets/images/torque-wrench-report.pdf' | relative_url }})

## Hand calculations

<div class="torque-table" markdown="1">

| Input or result | Baseline wrench | Redesigned wrench |
| --- | ---: | ---: |
| Material | M42 steel | 7075-T6 aluminum |
| Length (in) | 16 | 21 |
| Width (in) | 0.45 | 0.40 |
| Thickness (in) | 0.50 | 1.15 |
| Load-point deflection (in) | 0.421 | 1.438 |
| Maximum normal stress (ksi) | 35.56 | 19.57 |
| Strength safety factor | 10.4 | 3.4 |
| Crack-growth safety factor | 1.06 | 3.12 |
| Fatigue safety factor | 4.22 | 1.53 |

</div>

## Baseline design

### FEM results

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-000.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-000.png' | relative_url }}" alt="Baseline wrench normal stress in the Z direction." loading="lazy">
  </a>
  <figcaption><strong>Figure 1.</strong> Baseline wrench normal stress in the Z direction.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-001.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-001.png' | relative_url }}" alt="Baseline wrench total deformation." loading="lazy">
  </a>
  <figcaption><strong>Figure 2.</strong> Baseline wrench total deformation.</figcaption>
</figure>

### How do the FEM and hand-calculated maximum normal stresses compare?

The FEM gave a maximum tensile stress of 54.75 ksi and a maximum compressive stress of -56.70 ksi in the z direction. This maximum tensile stress was 54% higher than the hand calculated bending stress of 35.56 ksi. Both of these peaks for the tensile and compressive stress are localized at the drive attachment, where the handle connects to the head. The hand calculation models the wrench as a uniform rectangular beam so it captures the nominal bending stress. The geometry and the way the drive is constrained to the handle could have produced the larger stress in the attachment areas. The max stress found in the handle with the probe tool was around 25 ksi which is 29.7% lower than the hand-calculated value.

### How do the FEM and hand-calculated displacements compare?

The FEM gives a maximum displacement of 0.15579 in at the end of the handle, while the hand calculations gave a deflection of 0.421 in. With the same load applied the FEM was lower than the hand calculations by 63%. This means the FEM model is stiffer than the hand calculations. This could be because the hand calculations assume a 16 in span from the fixed support to the applied load, while the FEM results could have some discrepancies between the location of the fixed support and the load application point due to the attachment of the drive onto the handle length. The FEM model also includes the drive geometry, which changes the cross section near the support and may increase the stiffness of the assembly.

## Redesigned wrench

### CAD dimensions

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-002.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-002.png' | relative_url }}" alt="Dimensioned CAD model of the drive." loading="lazy">
  </a>
  <figcaption><strong>Figure 3.</strong> Dimensioned CAD model of the drive.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-003.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-003.png' | relative_url }}" alt="Dimensioned CAD model of the redesigned handle." loading="lazy">
  </a>
  <figcaption><strong>Figure 4.</strong> Dimensioned CAD model of the redesigned handle.</figcaption>
</figure>

### Mechanical properties of 7075-T6 aluminum

- Young’s modulus (E) = 10 × 10⁶ psi
- Poisson’s ratio (ν) = 0.33
- Yield strength (Sᵧ) = 66.7 × 10³ psi
- Fracture toughness (K<sub>IC</sub>) = 24.2 × 10³ psi·√in
- Fatigue strength at 10⁵ cycles = 30 × 10³ psi

### FEM loads and boundary conditions

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-004.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-004.png' | relative_url }}" alt="Load applied at the end of the handle." loading="lazy">
  </a>
  <figcaption><strong>Figure 5.</strong> Load applied at the end of the handle.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-005.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-005.png' | relative_url }}" alt="Zero-displacement boundary condition at the drive." loading="lazy">
  </a>
  <figcaption><strong>Figure 6.</strong> Zero-displacement boundary condition at the drive.</figcaption>
</figure>

### FEM stress, deflection, and safety factors

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-006.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-006.png' | relative_url }}" alt="Redesigned wrench normal stress in the Z direction." loading="lazy">
  </a>
  <figcaption><strong>Figure 7.</strong> Redesigned wrench normal stress in the Z direction.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-007.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-007.png' | relative_url }}" alt="Redesigned wrench total deformation." loading="lazy">
  </a>
  <figcaption><strong>Figure 8.</strong> Redesigned wrench total deformation.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-008.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-008.png' | relative_url }}" alt="Crack-growth safety factor." loading="lazy">
  </a>
  <figcaption><strong>Figure 9.</strong> Crack-growth safety factor.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-009.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-009.png' | relative_url }}" alt="Strength safety factor." loading="lazy">
  </a>
  <figcaption><strong>Figure 10.</strong> Strength safety factor.</figcaption>
</figure>

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-010.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-010.png' | relative_url }}" alt="Fatigue safety factor." loading="lazy">
  </a>
  <figcaption><strong>Figure 11.</strong> Fatigue safety factor.</figcaption>
</figure>

### Discussion and analysis

Figure 7 shows the maximum tensile normal stress in the z direction was 78.28 ksi and the maximum compressive normal stress was −80.95 ksi. Both peaks occurred near the drive attachment, which was outside the focus of our redesign and difficult to model in ANSYS. While assuming the high stress at the drive attachment was negligible for the comparison to the hand calculations, the maximum stress of the handle measured with the probe tool was approximately -12 ksi compressive stress around the bending on the handle. The hand calculation predicted a bending stress of 19.57 ksi. The magnitude of this handle probe reading is 39% lower than the 19.57 ksi hand calculated value.

The FEM showed a maximum total deformation of 1.3466 inches loaded at the end of the handle. This is 6.36% lower than the hand calculated value of 1.438 inches. The FEM and hand calculations both meet the requirement for minimum deflection of 1.00 inch.

In the full FEM model, the minimum safety factors between the attachment points fall below the minimum requirements of the torque wrench. Due to the design analysis focusing on optimization of the handle of our final design we completed the base comparison to safety factor requirements to minimum safety factor values on all sides of the handle design. In the final design we used a 0.125 in fillet to reduce the stress concentration at the transition of the drive where the full-model safety factors were lowest. The minimum safety factors measured at the probed handle locations were 4.00 for crack growth, 4.77 for strength, and 1.86 for fatigue. These values exceed the respective targets of 2.00, 2.00, and 1.50 at those locations. The full model minima shown in Figures 9 through 11 were 0.815, 0.915, and 0.378, respectively. These results show that the probed handle locations meet the targets and that the full model contains  locations below them due to the high stress concentration at transition points to the drive attachment.

<figure class="torque-figure">
  <a href="{{ '/assets/images/torque-wrench-011.png' | relative_url }}">
    <img src="{{ '/assets/images/torque-wrench-011.png' | relative_url }}" alt="Close-up of the FEM strength safety factor near the drive attachment. The minimum value of 0.915 occurs at the base of the square drive." loading="lazy">
  </a>
  <figcaption><strong>Figure 12.</strong> Close-up of the FEM strength safety factor near the drive attachment. The minimum value of 0.915 occurs at the base of the square drive.</figcaption>
</figure>

### Weight, material cost, and manufacturing considerations

- Weight: 0.99 lb
- Material cost: $2.83

Aluminum 7075-T6 is recyclable, has excellent corrosion resistance and good machinability.

## Reflection

This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.

### 1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

In a design that would be manufactured and sold, environmental considerations that would have to be taken into account are if the material is recyclable and if manufacturing the product causes a lot of harm to the environment. Economic considerations include that the design must be cheap to design while still remaining structurally sound in order to make a profit. Safety considerations include that the wrench should have rounded edges, as sharp edges could cause users to get cut. Aesthetic considerations include the dimensions of the wrench, ensuring that it is easy to grip and easy to use.


### 2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

To fully design, cost and manufacture the torque wrench I would need to have a full understanding of how I would manufacture the wrench, including how to machine the part and what tolerances are required for the material that I am using. I would also need to include labour and equipment costs in addition to the cost of the material. Finally I would also need to do a lot of testing on the wrench in order to determine that it is safe to use and achieves its purpose.

### 3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

I would acquire necessary knowledge and skills by working on projects together with other, more experienced engineers and learn from them how the manufacturing process works and how to discover flaws in my designs. I would also make sure to manufacture and test multiple prototypes of my design until I am sure that it meets the requirements.

### 4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Lifelong learning is important for engineers because the more projects you work on, the more successful and unsuccessful designs you are exposed to. Being exposed to different projects allows engineers to identify potential areas of failure and improvement more quickly because they may have seen something similar work or fail in the past. I envision myself approaching continuous learning by working on a variety of different projects together with other engineers, gaining hands-on experience while exchanging knowledge with the other engineers on my team.
