---
layout: project
title: Shock Absorber Testing and Suspension Modeling
description: Dissection, dynamometer testing, and quarter-car and half-car modeling of Cornell Baja shock absorbers.
image: /assets/images/shock-absorber-01.png
imagealt: Genesis G series shock absorber and cross section
thumbnail: /assets/images/shock-absorber-02.png
technologies:
  - Shock dynamometer
  - MATLAB
---

<style>
.project-image, .shock-figure img, .shock-equation { display: block; max-width: 100%; height: auto; margin-inline: auto; }
.shock-figure { max-width: 52rem; margin: 1.5rem auto 2rem; }
.shock-figure figcaption, .shock-table caption { text-align: center; padding: 0.5rem; }
.shock-equation { margin: 1rem 0; }
.shock-table { max-width: 100%; overflow-x: auto; margin: 1rem 0; }
.shock-table table { width: 100%; border-collapse: collapse; }
.shock-table th, .shock-table td { border: 1px solid #859582; padding: 0.45rem 0.7rem; text-align: left; }
.shock-table thead th { background: #d8e5cf; color: #17281c; }
.shock-landscape {
  display: block;
  position: relative;
  container-type: inline-size;
  aspect-ratio: 643 / 444;
}
.shock-landscape img {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 69.051322cqw;
  transform: translate(-50%, -50%) rotate(-90deg);
}
</style>

*MAE 3260 Final Group Project*

## Abstract

In this report, we dissect and analyze a Genesis G series shock absorber. The Genesis G series are small body monotube coilover shocks designed for use on quarter- midget sized race cars. They consist of a nitrogen precharge reservoir and a fluid reservoir separated by a piston. The shock shaft and piston move through the fluid reservoir and compression and rebound damping are controlled via the tunable piston, shims stacks and bleed spacers.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-01.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-01.png' | relative_url }}" alt="Genesis G series shock and cross section." loading="lazy"></a>

<figcaption><strong>Figure 1.</strong> Genesis G series shock and cross section.</figcaption>
</figure>

We first dissect a shock and describe the function of all its components. Then, we put the shock (without springs) on a shock dynamometer to obtain plots of damping force as a function of shaft velocity in both compression and rebound for two different shocks (front and rear). Finally, we create two systems dynamics models of the shock and compare them: Bode plots of a quarter-Baja-car suspension model with our experimentally determined values going over whoops and a more comprehensive animated half-car model with the same values also going over whoops.

## Dissection

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-02.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-02.png' | relative_url }}" alt="Shock position on car." loading="lazy"></a>

<figcaption><strong>Figure 2.</strong> Shock position on car.</figcaption>
</figure>

We began by removing a G series shock from the Cornell Baja vehicle. Once the shock was off the car, we removed both coil springs from the shock body. The two springs serve the purpose of a progressive spring rate. Initially, the two springs react loads in series, with an effective spring constant weaker than either of the springs on their own. Then, at a certain displacement, the slider between them hits a rate nut on the outside of the shock body and the lower spring becomes the only one engaged. This much stiffer spring rate prevents bottoming out the shock.

Removing the coils left the damping part of the shock isolated for the rest of the teardown. Before opening the shock body, we released the nitrogen precharge to depressurize the fluid.

<figure class="shock-figure">
<a class="shock-landscape" href="{{ '/assets/images/shock-absorber-03.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-03.png' | relative_url }}" alt="Complete shock directly after removal from vehicle and shock with coilover springs removed." loading="lazy"></a>

<figcaption><strong>Figure 3.</strong> Complete shock directly after removal from vehicle and shock with coilover springs removed.</figcaption>
</figure>

Once the damper was depressurized, we withdrew the piston and shaft together as a single assembly. We noted the separate compression and rebound oil ports through the piston and the shims on either side that determine damping for most shaft velocities. We also noted the bleed spacer inside the shaft that allowed a small amount of fluid to bypass the piston, which lightens damping at low shaft velocities. We then removed the compression and rebound shim stacks from the piston. Each stack consisted of decreasing diameter thin metal shims that covered the compress and rebound ports.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-04.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-04.png' | relative_url }}" alt="Disassembly of the fluid damper to expose the piston and rebound and compression shim stacks." loading="lazy"></a>

<figcaption><strong>Figure 4.</strong> Disassembly of the fluid damper to expose the piston and rebound and compression shim stacks.</figcaption>
</figure>

As the shaft moves (in either compression or rebound), the piston creates a pressure difference across the fluid ports. This pressure difference flexes the corresponding shim stack, allowing oil to flow through the piston. A stiffer stack (more shims, thicker shims, smaller diameter shims) deflects less at a given pressure difference, increasing resistance to fluid flow and therefore damping. A lighter stack has the opposite effects.

Because compression and rebound use separate shim stacks, the damping response can be tuned independently in each direction. Moreover, the decreasing diameter of the shims on either stack allows for velocity-specific tuning. The small diameter shims at the top of each stack only deflect once the larger shims below them have deflected, meaning they only engage at high shaft velocities.

The end result of all this tunability is that these shocks can be built to exhibit a wide range of shaft velocity vs. damping force curves, so our next step was to determine the exact response of our shock.

## Dynamometer data collection

After dissecting our shock (which was an 8” stroke front shock), we reassembled it. We then also removed a 9” rear shock from the car and ran both separately on a shock dynamometer.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-05.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-05.png' | relative_url }}" alt="Genesis G series shock on the shock dynamometer in the Upson basement." loading="lazy"></a>

<figcaption><strong>Figure 5.</strong> Genesis G series shock on the shock dynamometer in the Upson basement.</figcaption>
</figure>

A shock dyno applies a sinusoidal velocity input to the shock shaft, covering a range of compression and rebound velocities, and measures the corresponding damping force. We ran our shocks up to 120 in/sec––representative of a heavy landing coming out of a jump. The plots generated by the dyno are shown below.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-06.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-06.png' | relative_url }}" alt="CTW shock dyno data of two G series shocks (8″ front in red and 9″ rear in blue)." loading="lazy"></a>

<figcaption><strong>Figure 6.</strong> CTW shock dyno data of two G series shocks (8″ front in red and 9″ rear in blue).</figcaption>
</figure>

The dyno data reveals quite linear relationships for damping as a function of shaft velocity in both compression and rebound for both shocks. For linear curve fits, the damping rates are shown below:

<div class="shock-table"><table>
<caption>Figure 7. Damping rates (assuming linear damping) for front and rear shocks.</caption>
<thead><tr><th scope="col">Damping rate</th><th scope="col">Front</th><th scope="col">Rear</th></tr></thead>
<tbody>
<tr><th scope="row">B compression</th><td>5 lbf·s/in</td><td>5 lbf·s/in</td></tr>
<tr><th scope="row">B rebound</th><td>4 lbf·s/in</td><td>10 lbf·s/in</td></tr>
</tbody>
</table></div>

In order to create any sort of model of a single shock’s performance, we also needed to know the shock’s coilover spring rates and the value of the sprung car mass reacted by each shock.

Spring rates were determined by simply reading the values off of the coils.

<div class="shock-table"><table>
<caption>Figure 8. Upper and lower spring rates for front and rear shocks.</caption>
<thead><tr><th scope="col">Spring rate</th><th scope="col">Front</th><th scope="col">Rear</th></tr></thead>
<tbody>
<tr><th scope="row">K upper</th><td>75</td><td>75</td></tr>
<tr><th scope="row">K lower</th><td>120</td><td>120</td></tr>
</tbody>
</table></div>

Sprung car mass per shock was determined by weighing the car with a person sitting in it on corner scales and then subtracting 4x the weight of a single corner and dividing by 4.

M = 0.25 × (553.80 lbf − 4 × 35.06 lbf) / (386.1 in/s²)  
M = 0.268 lbf·s²/in

## Modeling

With our shock dissected and experimental values collected, our final step was to model the passive response of the shocks going over whoops –– a standard offroad obstacle. We took two different approaches to modeling and then compared results and efficacy for understanding the car’s suspension system.

One model is a quarter-car suspension model where the transfer function can be explicitly calculated and Bode plots created to display chassis position, acceleration, and shock stroke amplitude as a function of the whoops and car velocity. This model assumes single constant spring rates and damping values.

The other model is a more comprehensive Matlab half-car model that operates as a timestep physics animation and takes additional inputs such as rate nut position, compression and rebound damping (front and rear), wheelbase, linkage motion ratio, and front/rear weight distribution. It also outputs plots for chassis position and acceleration and shock position.

This latter model was heavily enabled by Claude. It is more complicated and relies on numerical solution techniques. We assess whether the results of this model rationalize its more complicated implementation.

## Model 1: Quarter-car model

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-09.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-09.png' | relative_url }}" alt="Schematic of the quarter-car model system." loading="lazy"></a>

<figcaption><strong>Figure 9.</strong> Schematic of the quarter-car model system.</figcaption>
</figure>

For the quarter-car model, we were limited to modeling a single spring rate and damping rate (no rate nut engagement and no difference between compression and rebound). Therefore, when creating our frequency response Bode plots for chassis position, chassis acceleration, and shock position, we created two sets of plots: one for the stiffest spring rate (rate nut already engaged) and lightest damping between F/R and compression/rebound and one for the lightest spring rate (springs in series) and heaviest damping. Our numerical inputs were (b=4 lbf*s/in , k=120 lbs/in) and (b=10 lbf*s/in , k = 46.15) respectively, as determined by Figures 7 and 8.

This modeling choice provided the two extremes for resonant input frequencies and resonant response amplitudes, with the light spring rate and heavy damping having a lower amplitude peak at a lower resonant frequency. Theoretically, the actual shock response should fall somewhere between the two extremes.

### 1. Chassis displacement / whoop displacement

<img class="shock-equation" src="{{ '/assets/images/shock-absorber-chassis-equations.png' | relative_url }}" alt="Equation of motion, road input, and quarter-car parameters, as written in the report." loading="lazy">

<img class="shock-equation" src="{{ '/assets/images/shock-absorber-chassis-transfer.png' | relative_url }}" alt="Chassis displacement transfer function X(s)/R(s) = (bs + k)/(ms² + bs + k)." loading="lazy">

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-10.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-10.png' | relative_url }}" alt="Bode plot of chassis displacement vs. whoop displacement." loading="lazy"></a>
<div class="shock-table"><table>
<thead><tr><th scope="col">Quantity</th><th scope="col">Low b, high k</th></tr></thead>
<tbody>
<tr><th scope="row">ωₙ</th><td>19.6 rad/s</td></tr>
<tr><th scope="row">A</th><td>1.79</td></tr>
</tbody>
</table></div>
<figcaption><strong>Figure 10.</strong> Bode plot of chassis displacement vs. whoop displacement.</figcaption>
</figure>

In the displacement Bode plots we can see that the amplitude ratio is 0dB at very low frequencies, indicating that the chassis displacement is equal magnitude to the whoop displacement, as expected. The amplitude ratio is amplified the most at 19.6 rad/s and the amplitude ratio of the vibrations at higher frequencies is lower, indicating the displacement of the chassis will be less than the displacement of the whoops.

### 2. Car acceleration / whoop displacement

<img class="shock-equation" src="{{ '/assets/images/shock-absorber-acceleration-equations.png' | relative_url }}" alt="Road input r(t), output a(t) = x double dot, and Laplace-domain acceleration relations." loading="lazy">

<img class="shock-equation" src="{{ '/assets/images/shock-absorber-acceleration-transfer.png' | relative_url }}" alt="Acceleration transfer function A(s)/R(s) = s²(bs + k)/(ms² + bs + k)." loading="lazy">

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-11.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-11.png' | relative_url }}" alt="Bode plot of chassis acceleration vs. whoop displacement." loading="lazy"></a>

<figcaption><strong>Figure 11.</strong> Bode plot of chassis acceleration vs. whoop displacement.</figcaption>
</figure>

In this plot, we can see a difference in response behavior between our damping extremes, with lower damping having a higher amplitude peak, but the magnitude getting eclipsed by the high damping shock as the frequency increases.

### 3. Shock displacement / whoop displacement

<img class="shock-equation" src="{{ '/assets/images/shock-absorber-shock-transfer.png' | relative_url }}" alt="Shock displacement transfer function D(s)/R(s) = X(s)/R(s) − 1 = −ms²/(ms² + bs + k)." loading="lazy">

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-12.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-12.png' | relative_url }}" alt="Bode plot of shock displacement vs. whoop displacement." loading="lazy"></a>
<div class="shock-table"><table>
<thead><tr><th scope="col">Quantity</th><th scope="col">Low b, high k</th></tr></thead>
<tbody>
<tr><th scope="row">ωₙ</th><td>23.1 rad/s</td></tr>
<tr><th scope="row">A</th><td>1.5</td></tr>
</tbody>
</table></div>
<figcaption><strong>Figure 12.</strong> Bode plot of shock displacement vs. whoop displacement.</figcaption>
</figure>

Around resonance frequency, the shock displacement is amplified, which would bottom out the shock. In reality, bottoming out cannot occur, so this is a shortcoming of the Bode plot model.

## Model 2: Half-car model

As described above, our half-car model serves as a more comprehensive, numerically evaluated model of the car enabled by Claude (comprehensive assuming we trust the physics). Most importantly, it accounts for the fact that the shocks we dyno’d do in fact have different damping rates in compression / rebound and front / rear and also that the spring rates on the shocks are nonlinear. It also adds the constraint of the wheels being linked by a fixed length chassis, and removes the requirement that the wheels stay on the ground at all the time –– both important assumptions for an offroad car actually driving through whoops at speed.

The Matlab script generates an animation of the car going over whoops of a size and spacing of choice at a speed of choice and then also creates plots of the same outputs as Model 1, just as a function of time for a given setup instead of as a function of input frequency. See sample outputs below.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-13.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-13.png' | relative_url }}" alt="Half-car model output for a given whoop size and attack speed. The top panel is a still from the animation." loading="lazy"></a>

<figcaption><strong>Figure 13.</strong> Half-car model output for a given whoop size and attack speed. The top panel is a still from the animation.</figcaption>
</figure>

Although the removal of the constraint that wheels must stay on the ground means there is no longer a fixed relationship between car velocity and “frequency,” a rough one can still be extrapolated via the equation ω = 2πv/λ or v = ωλ/(2π). This relationship still holds true for small bumps where the wheels don’t leave the ground. Thus, we can run the simulation for small bumps within the resonant frequency ranges of the Bode plots and compare them to the Bode model results, and then also do the same for large bumps where the Bode model breaks down.

Given Figures 10, 11, and 12, a reasonable ωₙ to target is 19.8 rad/s. For bumps spaced 10 ft apart, this corresponds to v = (19.8 × 3.04)/(2π) = 9.58 m/s = 21.4 mph.

<figure class="shock-figure">
<a href="{{ '/assets/images/shock-absorber-14.png' | relative_url }}"><img src="{{ '/assets/images/shock-absorber-14.png' | relative_url }}" alt="Quarter-car vs. half-car model outputs at ωₙ = 19.8 rad/s. Half-car plots show 1″ whoops on the left and 10″ whoops on the right." loading="lazy"></a>
<div class="shock-table"><table>
<thead><tr><th scope="col">Model</th><th scope="col">Chassis displacement amplitude ratio</th><th scope="col">Chassis acceleration amplitude ratio</th><th scope="col">Shock displacement amplitude ratio</th></tr></thead>
<tbody>
<tr><th scope="row">Quarter-car Bode model</th><td>1.79</td><td>692</td><td>1.5</td></tr>
<tr><th scope="row">Half-car time-step model (1″ whoops)</th><td>0.25</td><td>98</td><td>0.8</td></tr>
<tr><th scope="row">Half-car time-step model (10″ whoops)</th><td>0.28</td><td>89</td><td>0.6</td></tr>
</tbody>
</table></div>
<figcaption><strong>Figure 14.</strong> Quarter-car vs. half-car model outputs at ωₙ = 19.8 rad/s. Half-car plots show 1″ whoops on the left and 10″ whoops on the right.</figcaption>
</figure>

As shown by Figure 14, the half-car model has lower amplitude ratios for all 3 input/output combinations when compared to the quarter-car model. However, they are all still within the same order of magnitude. These lower amplitude values are likely the result of the chassis constraint between the wheels limiting how much they can move on their own, the nonlinear spring rates and damping, and the fact that the chassis is allowed to rotate instead of just moving up and down. Additionally, when the whoop size increases from 1” to 10”, the chassis acceleration and shock displacement ratios decrease further, likely as a result of the fact that the half-car model allows the wheels of the car to leave the ground.

## Reflection on results and conclusion

Ultimately, this dissection was a very interesting way to gain a more granular understanding of how a shock absorber works and how it integrates with a full car. By dissecting it, we were able to understand the mechanisms underlying the damper and how it can be tuned to achieve different dyno plots and therefore different vehicle dynamics.

In comparing our quarter-car and half-car suspension models, we discovered the limitations of a quarter-car model when dealing with a lightweight vehicle with a short wheelbase going over large-amplitude bumps. The value of the quarter-car model is its simplicity that can give general insight into harmful resonances. However, it has a difficult time predicting how a vehicle will respond in a dynamic offroad scenario with large obstacles. To understand these scenarios, more complicated models and empirical testing are required to optimize vehicle performance.
