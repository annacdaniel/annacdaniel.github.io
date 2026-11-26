---
# PUBLICATIONS PAGE: switched off until you have publications.
# To turn it back on: delete "published: false", set "nav: true",
# remove the {% comment %} / {% endcomment %} lines below, add your papers to
# _bibliography/papers.bib, and set "selected_papers: true" in _pages/about.md.
published: false
layout: page
permalink: /publications/
title: publications
description: Publications in reverse chronological order.
nav: false
nav_order: 3
---

{% comment %}

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
{% endcomment %}
