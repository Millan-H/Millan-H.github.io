---
layout: page
permalink: /publications/
title: publications
description: Papers and other publications, newest first.
nav: true
nav_order: 2
---

<!-- Add BibTeX entries to _bibliography/papers.bib and they are listed here. -->

{% assign publication_count = 0 %}
{% capture publication_count %}{% bibliography_count %}{% endcapture %}
{% assign publication_count = publication_count | strip | plus: 0 %}

{% if publication_count > 0 %}

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
{% else %}
Publications coming soon.
{% endif %}
