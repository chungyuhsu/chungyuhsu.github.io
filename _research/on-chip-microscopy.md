---
layout: page
title: On-Chip Microscopy
description: Mapping surface height and scanning a focused laser beam in three dimensions with optical phased arrays.
importance: 2
permalink: /research/on-chip-microscopy/
img: /assets/img/research/on-chip-microscopy/thumbnail.gif
---

How can a microscope measure the height of a surface without moving its objective? In our work, we use an **optical phased array (OPA)** as a programmable lens. By adjusting the relative phases of light from an array of emitters, we control where the waves arrive in phase and form a bright spot.

## Measuring Surface Height with Confocal Microscopy

We built a reflection confocal microscope around a **30-element indium phosphide (InP) array**. The same array focused light onto the sample and collected the reflected light. The input waveguide of the on-chip star coupler served as the confocal pinhole, preferentially collecting light from the focal plane.

As we swept the focus through a range of depths, the return signal peaked when the focus coincided with the sample surface. The position of that peak gave us the local surface height.

We tested this approach on a silicon sample patterned with parallel ridges. Motorized stages moved the sample laterally while the array scanned the focus in depth. Combining these measurements, we reconstructed a three-dimensional surface map that resolved the **8.05 μm step** between the ridges and the surrounding surface.

## Scanning the Focus in Three Dimensions

Our next goal was to move the focus laterally as well as in depth. We developed an **8 × 8 silicon photonic array** with 64 grating emitters, each controlled by a thermo-optic phase shifter.

Small variations in the fabricated waveguides introduce phase errors that can blur the focus. We characterized all 64 channels at a **single on-axis point**, then used those measurements to calculate the voltages needed to focus elsewhere. This allowed us to program a scan without repeating the optimization at every position.

At a distance of 350 μm from the chip, we scanned a **40 × 40 μm** field while maintaining a spot width of approximately 4.3 μm at half maximum. We also shifted the focus along the optical axis from **250 to 450 μm**. To demonstrate programmable scanning, we traced the letter “S” with the focused spot, updating its position 20,000 times per second.

## Related Publications

- [Three-Dimensional Focused Beam Scanner Based on Silicon Photonic Optical Phased Array](https://doi.org/10.1364/CLEO_SI.2026.STH2D.6) · *CLEO* (2026), STH2D.6.
- [Chip-Scale Confocal Laser-Scanning Microscope Based on Optical Phased Array](https://doi.org/10.1109/CLEO-PR60912.2024.10676482) · *CLEO-PR* (2024), Th1D-2.

[← All Research]({{ '/research/' | relative_url }})