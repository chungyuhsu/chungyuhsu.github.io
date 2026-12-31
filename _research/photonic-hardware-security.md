---
layout: page
title: Photonic Hardware Security
description: Identifying individual silicon photonic chips by the way light interferes in their waveguides.
importance: 6
permalink: /research/photonic-hardware-security/
img: /assets/img/research/photonic-hardware-security/thumbnail.png
---

Two photonic chips made from the same design on the same wafer can produce different patterns of light. We explored whether these differences could serve as an **optical fingerprint** for authenticating individual chips.

## Turning Fabrication Variations into an Optical Fingerprint

In an array of closely spaced silicon waveguides, light couples between neighboring channels and interferes as it travels. Small variations in waveguide geometry change how the light spreads through the array. Even when two devices receive the same input, the distribution of optical power across their outputs can differ.

We used this effect to build a silicon photonic **physical unclonable function (PUF)**. In our eight-channel array, thermo-optic phase shifters let us change the interference pattern electrically. Each set of phase shifter settings acts as a challenge. We recorded the resulting pattern with an infrared camera and converted it into a digital response.

## Distinguishing Chips on the Same Wafer

How much does a chip’s response vary from one measurement to the next, and how does that variation compare with the differences between chips? We tested six devices fabricated on the same wafer, applying the same 32 challenges to each device and recording a 224-bit response to each challenge.

We compared the fraction of bits that differed between responses to the same challenge. Repeated measurements of **the same device** differed in **3.6%** of bit positions on average. For **different devices**, that figure rose to **45.1%**. This separation allowed us to distinguish the six devices under the conditions we tested.

## Exploring Optical Feedback

In a follow-up study, we added optical feedback loops to the waveguide array. Light could now travel through the phase shifters multiple times before reaching the outputs. In our experiments, feedback made the responses harder for the machine learning models we tested to predict.

## Related Publications

- [Silicon Photonic Physical Unclonable Functions with Resistance to Machine Learning Attacks](https://doi.org/10.1364/CLEO_SI.2026.STH3A.1) · *CLEO* (2026), STH3A.1.
- [Silicon Photonic Physical Unclonable Function Based on Waveguide Array Embedded with Phase Shifters](https://doi.org/10.1364/OE.559467) · *Optics Express* **33**(9), 19409–19417 (2025).
- [Silicon Photonic Physical Unclonable Functions Based on an Actively-Tuned Waveguide Array](https://doi.org/10.1364/CLEO_SI.2024.STh1K.5) · *CLEO* (2024), STh1K.5.

[← All Research]({{ '/research/' | relative_url }})