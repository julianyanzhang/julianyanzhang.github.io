---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 1
---

<div class="research-cards">
{% for item in site.data.research %}
  <section class="research-card">
    <div class="research-text">
      <p class="research-topic">{{ item.topic }}</p>
      <h2>{% if item.url %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}</h2>
      <p class="research-summary">{{ item.summary }}</p>
      <p class="research-source">{{ item.source }}</p>
    </div>
    <div class="research-image">
      <img src="{{ '/assets/img/research/' | append: item.image | relative_url }}" alt="{{ item.alt }}" width="400" height="400">
    </div>
  </section>
{% endfor %}
</div>
