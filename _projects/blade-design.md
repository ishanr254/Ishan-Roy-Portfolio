---
layout: project
title: "Wind Turbine Blade Design"
subtitle: "MAE 4272 Fluids and Heat Transfer Laboratory · Four-person team · Fall 2026"
date: 2026-12-09
image: assets/images/blade-design/rotor_cad.png
tags: [aerodynamics, optimization, MATLAB, CAD, wind tunnel testing]
---

<p style="text-align:center; font-size:0.85em; color:#666; margin-top:-1.2rem;">CAD model of the three-blade rotor, shown on a simplified hub</p>

### Project Overview

In MAE 4272, my team of four designed, 3D printed, and wind-tunnel tested the blades for a small three-blade wind turbine with a 14 in rotor diameter. The goal was to get the most average power out of the rotor in a realistic, varying wind, modeled as a Weibull distribution with a mean speed of about 4.6 m/s. The blades had to fit the course hub, run at 2000 rpm or less at the design point, stay within the torque and power limits of the magnetic particle brake that loads the rotor, and keep a structural factor of safety of at least 2.

---

### Design Process

I modeled the rotor in MATLAB with blade element momentum (BEM) theory, which splits each blade into short spanwise sections and balances the aerodynamic force on each one against the momentum the air loses as it passes through the rotor. On top of that model, MATLAB's fmincon optimizer chose the operating speed, the chord at four points, and the pitch at five points to maximize the wind-weighted average power, while checking brake torque, bending and centrifugal stress, clearance, and minimum thickness. Of the ten airfoils we compared, the SD7037 came out ahead at 2.05 W of predicted average power. We also gave up some predicted power on purpose to keep the blade testable: about 4% so the brake could still hold the rotor if rotation delayed stall, and a 2.78 W design altogether, because the brake could not have loaded it enough to measure that power. The final blade runs at 1494 rpm, tapers from a 31 mm chord at the root to 11 mm at the tip, and twists 27° over its 6 in length.

---

### Testing and Results

We printed the blades in Accura 25 resin and tested them in Cornell's Big Blue wind tunnel, where the rotor drives a magnetic particle brake. At each wind speed we stepped up the brake current while logging the wind speed from a Pitot-static tube, the rotation rate from a tachometer, and the brake current, then turned those readings into torque, power, and power coefficient. Between 3.0 and 4.6 m/s, the blade delivered 73% of the power the original model predicted, with a best point of 1.2 W, and its efficiency peaked close to the tip speed ratio it was designed for.

The surprise came with no load on the rotor. It spun 44 to 62% faster than predicted, and near 3000 rpm all three blades vibrated visibly and audibly. A natural-frequency analysis after the test points to the blade's second bending mode lining up with the three-per-revolution excitation. We used the data to recalibrate the model, which puts the full-range average power at 1.35 to 2.13 W against the 2.05 W target, and to lay out a second iteration that also limits the unloaded speed and the blade's natural frequencies. I came away convinced that off-design conditions deserve the same attention as the design point: free-wheeling, which we never constrained, is what ended up limiting our test.

<div style="margin:1.5rem 0 2rem; clear:both;">
  <img src="{{ site.baseurl }}/assets/images/blade-design/power_curves.png"
       alt="Measured brake power versus rotation rate at 3.6, 4.1, and 4.5 m/s, compared with the original and recalibrated BEM models"
       style="width:75%; display:block; margin:0 auto;">
  <p style="text-align:center; font-size:0.85em; color:#666; margin-top:0.4rem;">Measured power at three wind speeds (points), compared with the original model (dashed) and the model recalibrated on the test data (solid). The dotted line marks the 1494 rpm design speed.</p>
</div>

<div style="display:flex; flex-wrap:wrap; gap:1rem; justify-content:center; align-items:center; margin:1.5rem 0 0.4rem; clear:both;">
  <img src="{{ site.baseurl }}/assets/images/blade-design/big_blue_tunnel.jpg"
       alt="Cornell's Big Blue wind tunnel with its clear test section and motor speed controller"
       style="flex:1 1 360px; max-width:540px; width:100%; height:auto;">
  <video src="{{ site.baseurl }}/assets/images/blade-design/rotor_test.mp4"
         poster="{{ site.baseurl }}/assets/images/blade-design/rotor_test_poster.jpg"
         controls muted loop playsinline preload="metadata"
         style="flex:0 1 230px; max-width:230px; width:100%; height:auto;">
    <a href="{{ site.baseurl }}/assets/images/blade-design/rotor_test.mp4">Watch the test video</a>
  </video>
</div>
<p style="text-align:center; font-size:0.85em; color:#666; margin:0 0 2rem;">Left: Cornell's Big Blue wind tunnel, where the blades were tested. Right: the rotor running in the test section, with the blades blurred by their rotation.</p>

---

### My Contribution

- I wrote the MATLAB BEM model and optimizer, including the airfoil comparison, the brake torque and stress constraints, and the trade studies that set the final operating speed and blade geometry.
- I built the blade in Autodesk Fusion from the optimizer output, lofting 20 airfoil sections onto the course's dovetail attachment, and checked the length (6.00 in), the axial clearance (0.635 in against a 2 in limit), and the root joint before we sent it to print.
- I took part in testing and co-wrote the design presentation and final report with my team.
