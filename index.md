---
layout: single
author_profile: true
permalink: /
title: "About"
---

I am **Dongsu Shim**, studying **Aerospace Engineering** and **Mathematics** at **Inha University**. I am also active in Prof. Jonghan Kim's research lab.

This site serves three purposes:

1. **[Projects]({{ '/projects/' | relative_url }})** — Showcasing lightweight tools, algorithms, and open-source repositories I build and release (such as [Markov-K-means](https://github.com/busimm3318/Markov-K-means) and [BLURD-ToMATo](https://github.com/busimm3318/BLURD-ToMATo)).
2. **[Reading & Study Notes]({{ '/notes/' | relative_url }})** — Summarizing papers read in Prof. Jonghan Kim's lab along with mathematics and engineering textbooks, written in English to practice academic writing for research papers.
3. **[Publications]({{ '/publications/' | relative_url }})** — Archiving future manuscripts, preprints, and submitted papers with code links and BibTeX entries.

---

## News

<ul class="news-list">
  <li>
    <span class="news-date">2026-12-24</span>
    <span>Launched this academic blog using Jekyll and Minimal Mistakes.</span>
  </li>
  <li>
    <span class="news-date">2026-12-20</span>
    <span>Released <a href="https://pypi.org/project/markov-kmeans/"><strong>markov-kmeans</strong></a> on PyPI (scikit-learn compatible).</span>
  </li>
  <li>
    <span class="news-date">2026-12-19</span>
    <span>Published <a href="https://github.com/busimm3318/BLURD-ToMATo"><strong>BLURD-ToMATo</strong></a> on GitHub.</span>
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
