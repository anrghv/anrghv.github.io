---
layout: page
title: "CMS Tutorials"
eyebrow: "CMS"
lead: "Practical guides for working with CMS computing, software, and data — written from the command line up."
description: "CMS tutorials and practical guides by Anuj Raghav — grid certificates, lxplus, and HEP computing."
permalink: /cms/
---

{%- assign tutorials = site.tutorials | sort: "date" | reverse -%}

{% if tutorials.size > 0 %}
<section class="section section--tight">
  <div class="section__head">
    <h2 class="section__title">Tutorials</h2>
    <span class="section__count">{{ tutorials.size }}</span>
  </div>
  <ol class="pub-list">
    {% for tutorial in tutorials %}
    <li class="pub-item" data-reveal>
      <div class="pub-item__year">{{ tutorial.date | date: "%b %Y" }}</div>
      <div class="pub-item__body">
        <p class="pub-item__title"><a href="{{ tutorial.url | relative_url }}">{{ tutorial.title }}</a></p>
        <p class="pub-item__meta">{{ tutorial.summary | default: tutorial.lead }}</p>
        <ul class="tags">
          {% for tag in tutorial.tags %}<li class="tag">{{ tag }}</li>{% endfor %}
        </ul>
      </div>
    </li>
    {% endfor %}
  </ol>
</section>
{% endif %}

<p class="note">More tutorials on analysis software, grid jobs, and CMS workflows are on the way.</p>
