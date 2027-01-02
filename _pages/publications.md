---
layout: page
permalink: /publications/
title: PUBLICATIONS
description: 
nav: true
nav_order: 3
scholar:
  group_by: none
  sort_by: year
  order: descending
---

[Google Scholar](https://scholar.google.com/citations?user=7zB9HloAAAAJ)
<!-- · -->
<!-- [Download BibTeX]({{ '/assets/papers.bib' | relative_url }}) -->

<div class="publications publications-page" lang="en">

{% include bib_search.liquid %}

<h2 id="journal-papers" class="bibliography">Journal Papers</h2>
{% bibliography -q @article %}

<h2 id="conference-papers" class="bibliography">Conference Papers</h2>
{% capture conference_papers %}
  {% bibliography -q @inproceedings %}
{% endcapture %}
{{ conference_papers | replace: '<em>In ', '<em>' }}

<h2 id="patents" class="bibliography">Patents</h2>
{% bibliography -q @patent %}

<h2 id="theses" class="bibliography">Theses</h2>
{% bibliography -q @thesis %}

</div>

<!-- Change the color of note field -->
<style>
  /* Light mode */
  .publications .periodical > em:first-child {
    color: #245B96;
  }

  .publications .periodical + .periodical {
    color: #B83232;
  }

  /* Dark mode */
  html[data-theme="dark"] .publications .periodical > em:first-child {
    color: #82B4E6;
  }

  html[data-theme="dark"] .publications .periodical + .periodical {
    color: #FF8080;
  }
</style>