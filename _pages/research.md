---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 1
---

{% for section in site.data.research %}
{% if section.papers.size > 0 %}
<section class="research-column">
<h2>{{ section.column }}</h2>
<div class="research-cards">
{% for item in section.papers %}
  <div class="research-card">
    <div class="research-text">
      <p class="research-topic">{{ item.topic }}</p>
      <h3>{% if item.article %}<a href="{{ item.article | relative_url }}">{{ item.title }}</a>{% elsif item.url %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</h3>
      <p class="research-summary">{{ item.summary }}</p>
      <p class="research-source">{{ item.source }}</p>
    </div>
    <div class="research-image">
      <img src="{{ '/assets/img/research/' | append: item.image | relative_url }}" alt="{{ item.alt }}" width="400" height="400">
    </div>
  </div>
{% endfor %}
</div>
</section>
{% endif %}
{% endfor %}
