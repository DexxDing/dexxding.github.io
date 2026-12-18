---
layout: profile
title: Sitemap
permalink: /sitemap/
---

<ul class="directory">
  {% for item in site.data.navigation.main %}
  <li><a href="{{ item.url }}">{{ item.title }}</a></li>
  {% endfor %}
  <li><a href="/sitemap.xml">XML sitemap</a></li>
</ul>

<details class="archive">
  <summary>Other pages and archives</summary>
  <ul>
    {% for entry in site.pages %}
      {% if entry.title and entry.layout != 'profile' and entry.layout != 'redirect' %}
      <li><a href="{{ entry.url }}">{{ entry.title | escape }}</a></li>
      {% endif %}
    {% endfor %}
    {% for collection in site.collections %}
      {% if collection.output %}
        {% for entry in collection.docs %}
          {% if entry.title %}<li><a href="{{ entry.url }}">{{ entry.title | escape }}</a></li>{% endif %}
        {% endfor %}
      {% endif %}
    {% endfor %}
  </ul>
</details>
