---
title: "Publications"
permalink: /publications/
author_profile: true
toc: true
toc_label: "Contents"
---

This page will archive future submitted manuscripts, preprints, and published papers with links to code, slides, and BibTeX citations.

## Preprints & Manuscripts

*No submitted papers yet — coming soon.*

## Example Format (Template)

{% capture bib_example %}
@misc{shim2026example,
  author = {Dongsu Shim},
  title  = {Paper Title Placeholder},
  year   = {2026},
  note   = {Preprint (template entry)}
}
{% endcapture %}

<div class="pub-entry" style="opacity: 0.78;">
  <div class="pub-title">Paper Title Placeholder (Template Entry)</div>
  <div class="pub-meta"><strong>Dongsu Shim</strong>, Co-authors · <em>Venue / arXiv, Year</em></div>
  <p style="font-size:0.9em; margin:0.25rem 0;">Short 1–2 sentence abstract summarizing the problem, approach, and key contribution.</p>
  <div class="pub-badges">
    <a class="pub-badge" href="#">Paper</a>
    <a class="pub-badge" href="#">arXiv</a>
    <a class="pub-badge" href="#">Code</a>
    <button type="button" class="pub-badge" onclick="toggleBib('bib-template-example')">BibTeX</button>
  </div>
  {% include bib-toggle.html id="bib-template-example" bibtex=bib_example %}
</div>
