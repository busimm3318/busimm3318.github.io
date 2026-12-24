---
layout: single
author_profile: true
permalink: /
title: "About"
---

## News

<ul class="news-list">
  <li>
    <span class="news-date">2026-12-24</span>
    <span class="text">test</span>
  </li>
</ul>

---

## Recent Notes

<ul>
{% for post in site.posts limit:5 %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <span style="color:#64748b; font-size:0.88em;"> — {{ post.date | date: "%Y-%m-%d" }}</span>
  </li>
{% endfor %}
</ul>

[View all notes →]({{ '/notes/' | relative_url }})
