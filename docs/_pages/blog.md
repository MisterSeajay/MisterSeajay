---
layout: home
title: Blog
permalink: /blog/
---

This blog will be updated sporadically, at best. I'm not a habitual blogger and
part of the exercise of setting up this site is simply to learn how it is done!

<h1>Categories</h1>
<ul>
  {% for category in site.categories %}
    <li>
      <a href="#{{ category[0] }}">{{ category[0] }}</a> ({{ category[1].size }} posts)
    </li>
  {% endfor %}
</ul>

{% for category in site.categories %}
  <h2 id="{{ category[0] }}">{{ category[0] }}</h2>
  <ul>
    {% for post in category[1] %}
      <li>
        <a href="{{ post.url }}">{{ post.title }}</a>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
