---
layout: page
title: Optical Beam Steering
description: Continuous beam steering for solid-state LiDAR using an on-chip metalens and thermo-optic prisms.
importance: 1
permalink: /research/optical-beam-steering/
img: /assets/img/research/optical-beam-steering/thumbnail.png
---

<div style="text-align: justify;" markdown="1">

A narrow target can fall between two scan angles and escape detection. In my doctoral research, I study how to steer a laser beam continuously across those gaps using a silicon photonic chip.

## Steering Light on a Chip

In a conventional focal plane array (FPA), switching from one emitter to the next moves the beam in discrete steps. The spacing between emitters sets the angular step, and an external lens must be aligned precisely with the array.

We integrated a metalens directly into the silicon waveguide layer. An optical switch routes light to one of 16 waveguide channels. The metalens collimates the light, and the position of the selected channel sets the beam’s initial direction.

To reach angles between channels, we use two triangular regions of silicon as **thermo-optic prisms**. Heating either region changes its refractive index and bends the beam to one side or the other. Adjusting the heater power sweeps the beam smoothly in azimuth. A grating then directs the light out of the chip, and tuning the laser wavelength controls the elevation angle.

{% include figure.liquid
   path="assets/img/research/optical-beam-steering/structure.png"
   class="img-fluid rounded z-depth-1"
%}

<div class="caption">
  Schematic of the silicon photonic beam steerer.
</div>

## From Discrete Spots to a Continuous Scan

In our *Nanophotonics* study, we measured the far-field pattern with and without prism tuning. With the prisms off, each channel produced a distinct spot. With fine steering, the spots joined into a continuous arc spanning **62° in azimuth**.

Using 15 measured channels, we resolved **31 angular positions** while maintaining an average sidelobe suppression ratio of **19 dB**. Fine steering more than doubled the number of distinguishable directions available from the same set of channels.

## Measuring Distance with FMCW LiDAR

In a separate experiment presented at CLEO 2026, we used all 16 channels to resolve **48 angular positions over 66°**. We then incorporated the beam steerer into a frequency-modulated continuous-wave (FMCW) LiDAR system.

We directed the beam at three stainless-steel posts placed **45, 62, and 90.5 cm** from the system. Mixing the reflected light with a reference beam produced a beat frequency that increased with target distance. Across the three targets, the beat frequency varied linearly with the independently measured distance (R² = 0.998).

## Related Publications

- [Silicon Photonic Beam Steerer Based on Metalens Focal Plane Array](https://doi.org/10.1002/nap2.70274) · *Nanophotonics* **15**, e70274 (2026). Chung-Yu Hsu and Ping-Yen Hsieh contributed equally.
- [Silicon Photonic Beam Steering for LiDAR Based on Metalens Focal Plane Array](https://doi.org/10.1364/CLEO_AT.2026.JTU.54) · *CLEO* (2026), JTU.54.

</div>

[← All Research]({{ '/research/' | relative_url }})