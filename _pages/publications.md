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

<script>
document.addEventListener("DOMContentLoaded", function () {
  document.querySelectorAll(".publications ol.bibliography").forEach(function (ol) {
    var items = ol.querySelectorAll(":scope > li");
    var n = items.length;
    items.forEach(function (li, i) {
      var num = document.createElement("span");
      num.className = "pub-number";
      num.textContent = "[" + (n - i) + "] ";
      var title = li.querySelector(".title");
      (title || li).prepend(num);
    });
  });
});
</script>

<style>
.pub-number {
  font-weight: bold;
  margin-right: 0.3em;
}
</style>
