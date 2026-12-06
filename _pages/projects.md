---
layout: page
title: research
permalink: /projects/
nav: true
nav_order: 2
---

<p class="research-intro">“I use computational methods to design and optimize robotic actuators and legged robots, then build and test them.”</p>

<nav class="research-areas" aria-label="Research areas">
  {% assign research_areas = site.projects | where: 'layout', 'research-area' | sort: 'importance' %}
  {% for area in research_areas %}
    <a class="research-area-link" href="{{ area.url | relative_url }}">
      {% include figure.liquid path=area.img alt=area.img_alt loading="lazy" sizes="(min-width: 640px) 320px, 90vw" %}
      <div class="research-area-copy">
        <h2>{{ area.title }} <span aria-hidden="true">&rarr;</span></h2>
        <p>{{ area.research_summary }}</p>
      </div>
    </a>
  {% endfor %}
</nav>
