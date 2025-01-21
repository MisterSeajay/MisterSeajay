---
layout: page
title: "Categories"
permalink: /categories/
---

<ul>
{% assign sorted_categories = site.categories | sort %}
{% for category in sorted_categories %}
{% assign value_escaped = category[0] | replace: ' ', '-' | replace: '.', '-' %}
{% assign value_escaped = value_escaped | replace: '#', 'sharp' %}
{% assign value_escaped = value_escaped | downcase %}
{% assign value_escaped = value_escaped | replace_regex: '[^a-z0-9_-]', '-' %}
    <li>
        <a href="/category/{{ value_escaped }}">{{ category[0] }}</a> ({{ category[1].size }} posts)
    </li>
{% endfor %}
</ul>
