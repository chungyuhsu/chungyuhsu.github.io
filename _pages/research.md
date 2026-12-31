---
layout: page
title: RESEARCH
permalink: /research/
description: 
nav: true
nav_order: 2
horizontal: false
---

<div style="text-align: justify;" markdown="1">

My research focuses on silicon photonics for free-space optical applications. I develop integrated photonic devices and systems for controlling the emission, propagation, and focusing of light, with applications in LiDAR, microscopy, and optical wireless communication. My research interests also extend to metasurfaces and photonic hardware security.

</div>

<div class="projects">
  {% assign sorted_projects = site.research | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
