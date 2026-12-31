---
layout: page
title: Optical Wireless Communication
description: Steering narrow beams with an on-chip metalens for high-speed optical links between chips.
importance: 3
permalink: /research/optical-wireless-communication/
img: /assets/img/research/optical-wireless-communication/thumbnail.png
---

A narrow laser beam can deliver more light to a small receiver, but it leaves little room for misalignment. For chip-to-chip optical wireless communication, we wanted to know how far we could steer the beam while maintaining a high data rate, especially at the edges of the steering range.

## Steering a Narrow Beam in Two Dimensions

We integrated a metalens with 13 waveguides on a silicon photonic chip. The waveguide ends sit along the focal plane of the metalens, forming a **focal plane array (FPA)**. Each waveguide launches light from a different position, and the metalens converts that position into a horizontal beam direction.

Selecting a waveguide sets the coarse direction. Microheaters then fine-tune the angle by changing the refractive index of the silicon. A grating couples the beam into free space and lets us steer it vertically by tuning the laser wavelength.

We measured a **51.4° × 6.12° field of view**. Across the 13 horizontal directions, the average beam divergence was **1.4°** at full width at half maximum.

## Testing the Link at the Edges of the Scan

We tested the array as a transmitter and a receiver in separate free-space experiments. With the array transmitting, a mirror redirected the beam toward a fiber collimator. We sent data using optical orthogonal frequency-division multiplexing (OFDM), adjusting the number of bits carried by each subcarrier to match its measured signal quality.

The center channel delivered **75.83 Gbit/s**. Although steering toward the edges reduced the received optical power, both outermost channels still exceeded 70 Gbit/s. We measured **72.23 Gbit/s** on channel 1 and **70.34 Gbit/s** on channel 13.

With the array operating as the receiver, we achieved **71.69 Gbit/s over 1 m**. These experiments show that the same silicon photonic design can serve either end of a wireless optical link.

## Related Publications

- [2D Silicon Photonic Metalens-Based Focal Plane Array (FPA) Optical Beam Steering With Wide Field-of-View (FOV) for Chip-to-Chip Optical Wireless Communication (OWC)](https://doi.org/10.1109/JSTQE.2025.3615889) · *IEEE Journal of Selected Topics in Quantum Electronics* **32**(2), 6100509 (2026).
- [2D Wide Field-of-View (FOV) Metalens Focal Plane Array (FPA) Based Silicon Photonic Beam Steering for Optical Wireless Communication (OWC)](https://doi.org/10.1364/OFC.2025.Th2A.41) · *OFC* (2025), Th2A.41.

[← All Research]({{ '/research/' | relative_url }})