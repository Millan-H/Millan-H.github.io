---
layout: page
title: projects
permalink: /projects/
description: Things I've built and worked on.
nav: true
nav_order: 1
---

<!-- Each file in _projects/ becomes a card here. Lower `importance` numbers come first. -->

{% assign sorted_projects = site.projects | sort: "importance" %}

{% if sorted_projects.size > 0 %}

<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
{% else %}
Projects coming soon.
{% endif %}
