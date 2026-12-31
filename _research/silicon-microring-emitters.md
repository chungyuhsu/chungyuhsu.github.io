---
layout: page
title: Silicon Microring Emitters
description: Generating point-like light sources in free space with a 5 μm silicon microring.
importance: 6
permalink: /research/silicon-microring-emitters/
img: /assets/img/research/silicon-microring-emitters/thumbnail.png
---

## A light source smaller than the ring

Can a microring produce a spot of light smaller than the ring itself? In my master’s research, I explored this question with a silicon microring **5 μm in diameter**. Compact emitters like these could be packed into dense arrays for beam steering in LiDAR systems.

Light enters the ring from a nearby waveguide. At resonance, a grating patterned along the ring’s outer sidewall scatters the circulating light into free space. I designed the grating to control how the scattered waves interfere at the center of the ring.

I modeled each grating element as a radiating dipole and compared the combined field with full-wave finite-difference time-domain (FDTD) simulations. We fabricated the devices on silicon-on-insulator wafers using a single electron-beam lithography step followed by plasma etching.

## From a ring to a spot

Tuning the laser by just **0.9 nm** changed the emission pattern. At 1521.4 nm, we observed a radially polarized ring. At 1522.3 nm, the azimuthally polarized emission appeared as a bright spot. The model predicted a tiny dark core that our infrared microscope could not resolve.

At 1566.3 nm, the microring emitted light with an orbital angular momentum order of *L* = −1 and a mix of radial and azimuthal polarization. At this resonance, the phase shift between neighboring grating elements allowed the fields to add at the center. FDTD simulations predicted a spot with a **full width at half maximum of 0.76 μm**. Our measurements established an upper bound of **2 μm** on the spot size, limited by the microscope’s resolution.

## Related Papers

Chung-Yu Hsu, *Silicon Microring Emitters for Generating Point-like Sources in the Free Space*. Department of Photonics, National Chiao Tung University, January 2021.


[← All Research]({{ '/research/' | relative_url }})