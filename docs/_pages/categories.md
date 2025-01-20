---
layout: page
title: "Categories"
permalink: /categories/
---

<ul>
  {% for category in site.categories %}
    <li>
      <a href="./categories/{{ category[0] }}">{{ category[0] }}</a> ({{ category[1].size }} posts)
    </li>
  {% endfor %}
</ul>
