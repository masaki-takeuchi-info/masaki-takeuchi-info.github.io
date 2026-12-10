---
layout: page
permalink: /publications/
title: publications
description: 
nav: true
nav_order: 3
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Journal Papers</h2>
{% bibliography --group_by none --query @*[category=journal]* %}

<h2 class="bibliography">International Conferences</h2>
{% bibliography --group_by none --query @*[category=international]* %}

<h2 class="bibliography">Domestic Conferences</h2>
{% bibliography --group_by none --query @*[category=domestic]* %}

</div>
