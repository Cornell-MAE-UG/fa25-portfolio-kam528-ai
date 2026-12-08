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

We redesigned a torque wrench handle by changing its material and cross section, then compared beam calculations with static finite element analysis. The baseline used M42 steel. The redesigned handle used 7075-T6 aluminum and included a 0.125 in fillet at the drive transition.

## Results

| Load-point deflection | Beam calculation | FEM |
| --- | ---: | ---: |
| M42 steel baseline | 0.421 in | 0.15579 in |
| 7075-T6 aluminum redesign | 1.438 in | 1.3466 in |

Both predictions for the redesigned handle exceed the 1.00 in minimum deflection requirement. The FEM predicted approximately 12 ksi in compression at the probed handle location, compared with a hand-calculated bending stress magnitude of 19.57 ksi. The largest stress magnitude in the full model was 80.95 ksi in compression near the drive attachment.

| Safety factor | Lowest handle probe reading | Full-model minimum | Target |
| --- | ---: | ---: | ---: |
| Crack growth | 4.00 | 0.815 | 2.00 |
| Strength | 4.77 | 0.915 | 2.00 |
| Fatigue | 1.86 | 0.378 | 1.50 |

The sampled handle locations met all three safety-factor targets. The full-model minima fell below the targets. Figure 12 shows the local strength safety-factor minimum at the base of the square drive. The redesigned wrench weighed 0.99 lb, with an estimated material cost of $2.83.

[Download the full project report]({{ '/assets/images/torque-wrench-report.pdf' | relative_url }})

## Baseline analysis

![Baseline wrench normal stress in the Z direction.]({{ '/assets/images/torque-wrench-000.png' | relative_url }})

*Figure 1. Baseline wrench normal stress in the Z direction.*

![Baseline wrench total deformation.]({{ '/assets/images/torque-wrench-001.png' | relative_url }})

*Figure 2. Baseline wrench total deformation.*

## CAD and model setup

![Dimensioned CAD model of the drive.]({{ '/assets/images/torque-wrench-002.png' | relative_url }})

*Figure 3. Dimensioned CAD model of the drive.*

![Dimensioned CAD model of the redesigned handle.]({{ '/assets/images/torque-wrench-003.png' | relative_url }})

*Figure 4. Dimensioned CAD model of the redesigned handle.*

![Load applied at the end of the handle.]({{ '/assets/images/torque-wrench-004.png' | relative_url }})

*Figure 5. Load applied at the end of the handle.*

![Zero-displacement boundary condition at the drive.]({{ '/assets/images/torque-wrench-005.png' | relative_url }})

*Figure 6. Zero-displacement boundary condition at the drive.*

## Redesign results

![Redesigned wrench normal stress in the Z direction.]({{ '/assets/images/torque-wrench-006.png' | relative_url }})

*Figure 7. Redesigned wrench normal stress in the Z direction.*

![Redesigned wrench total deformation.]({{ '/assets/images/torque-wrench-007.png' | relative_url }})

*Figure 8. Redesigned wrench total deformation.*

![Crack-growth safety factor.]({{ '/assets/images/torque-wrench-008.png' | relative_url }})

*Figure 9. Crack-growth safety factor.*

![Strength safety factor.]({{ '/assets/images/torque-wrench-009.png' | relative_url }})

*Figure 10. Strength safety factor.*

![Fatigue safety factor.]({{ '/assets/images/torque-wrench-010.png' | relative_url }})

*Figure 11. Fatigue safety factor.*

![Close-up of the strength safety factor at the square drive. The minimum is 0.915.]({{ '/assets/images/torque-wrench-011.png' | relative_url }})

*Figure 12. Close-up of the strength safety factor at the square drive. The minimum is 0.915.*
