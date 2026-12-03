---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 1
---

**Note:** Authors are listed in alphabetical order, as is common in theoretical computer science, except where noted.
{: .pub-order-note}

<div class="publications">

<h2 class="bibliography">working papers</h2>
{% bibliography --group_by none --query @unpublished %}

<h2 class="bibliography">publications</h2>
{% bibliography --group_by none --query @article, @inproceedings[keywords!=other] %}

<h2 class="bibliography">theses</h2>
{% bibliography --group_by none --query @phdthesis, @mastersthesis %}

<h2 class="bibliography">other</h2>
{% bibliography --group_by none --query @*[keywords=other] %}

</div>
