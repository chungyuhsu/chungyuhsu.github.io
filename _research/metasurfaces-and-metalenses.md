---
layout: page
title: Metasurfaces and Metalenses
description: Shaping optical wavefronts with silicon nanostructures to tune the focus of a flat lens and steer light on a chip.
importance: 4
permalink: /research/metasurfaces-and-metalenses/
img: /assets/img/research/metasurfaces-and-metalenses/thumbnail.png
---

A metalens shapes a wavefront by controlling how much each part of a light wave is delayed as it passes through an array of nanostructures. We explored two ways to use this control. In one device, we adjusted the focal length by heating the lens. In another, we integrated a metalens into a silicon photonic chip to convert input position into beam direction.

## Tuning the Focus with Heat

We built a Huygens metalens from an array of amorphous silicon cylinders on fused silica. Each cylinder is just 250 nm tall. Its radius determines how its electric and magnetic dipole resonances affect the phase of transmitted light. Heating the silicon changes its refractive index, shifting these resonances and altering the phase delay.

The key design choice was **where to place the most temperature-sensitive cylinders**. Adding the same phase offset across an ideal lens leaves its focal length unchanged. In a fabricated metalens, however, that offset changes which cylinder radius we assign to each position. We used this freedom to design lenses with the same nominal focal length but different responses to heat.

We illuminated the lenses with 1550 nm light and mapped the intensity along the optical axis. For a lens with a 50 μm aperture and a design phase offset of 1.2π, heating the sample from 293 K to 473 K **shortened the measured focal length by 6.7%**.

## Collimating Light on a Silicon Chip

For beam steering, we designed a metalens that works inside a silicon slab waveguide. Light spreads as it leaves each input waveguide. The metalens turns that spreading wave into a collimated beam whose direction depends on which input we select.

We patterned the lens as a row of slots **140 nm wide on a 500 nm pitch**. Varying the slot length from 0.5 to 2.5 μm gave us a full 2π range of phase delays. We used those delays to implement an F-theta lens that keeps the beam collimated even when light enters from an off-axis channel.

Integrating the lens directly on the chip eliminated the need to align an external collimating lens with the waveguide array. In this design, the metalens sets the coarse beam direction, while separate thermo-optic prisms steer the beam between adjacent directions.

## Related Publications

- [Silicon Photonic Beam Steerer Based on Metalens Focal Plane Array](https://doi.org/10.1002/nap2.70274) · *Nanophotonics* **15**, e70274 (2026).
- [Thermo-optically Tunable Huygens Metasurfaces](https://optic2024.rcas.sinica.edu.tw/files/manual/SessionsIndex_S1.pdf#page=9) · *OPTIC* (2024), 2024-WED-P0101-P044.
- [Metasurface on Silicon Photonics for Beam Steering and Focusing](https://doi.org/10.1364/OECC.2021.S4D.2) · *OECC* (2021), S4D.2.

[← All Research]({{ '/research/' | relative_url }})