---
layout: page
title: "Tags"
permalink: /tags/
---

<ul>
{% assign sorted_tags = site.tags | sort %}
{% for tag in sorted_tags %}
{% assign value_escaped = tag[0] | replace: ' ', '-' | replace: '.', '-' %}
{% assign value_escaped = value_escaped | replace: '#', 'sharp' %}
{% assign value_escaped = value_escaped | downcase %}
{% assign value_escaped = value_escaped | replace_regex: '[^a-z0-9_-]', '-' %}
    <li>
        <a href="/tag/{{ value_escaped }}">{{ tag[0] }}</a> ({{ tag[1].size }} posts)
    </li>
{% endfor %}
</ul>
