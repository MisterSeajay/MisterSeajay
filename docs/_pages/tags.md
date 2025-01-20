---
layout: page
title: "Tags"
permalink: /tags/
---

<ul>
  {% for tag in site.tags %}
    <li>
      <a href="/tag/{{ tag[0] }}">{{ tag[0] }}</a> ({{ tag[1].size }} posts)
    </li>
  {% endfor %}
</ul>
