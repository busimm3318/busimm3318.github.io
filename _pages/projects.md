---
title: "Projects"
permalink: /projects/
author_profile: true
toc: true
toc_label: "Projects"
---

Lightweight software projects, algorithmic experiments, and open-source packages built and released on GitHub.

## [Markov-K-means](https://github.com/busimm3318/Markov-K-means)

Early stopping for K-means: stop when only boundary points still switch clusters, and settle them from their own label history.

- **Key Features**: Shorter runs, uncertainty flags, and soft memberships derived from empirical label history.
- **Supported Modes**: Exact Lloyd, mini-batch, and EMA (constant-step) training (`scikit-learn` compatible).
- **Install**: `pip install markov-kmeans`

<div class="pub-badges">
  <a class="pub-badge" href="{{ '/notes/2026/12/markov-kmeans-early-stopping/' | relative_url }}">Write-up</a>
  <a class="pub-badge" href="https://github.com/busimm3318/Markov-K-means">GitHub</a>
  <a class="pub-badge" href="https://pypi.org/project/markov-kmeans/">PyPI</a>
</div>

---

## [BLURD-ToMATo](https://github.com/busimm3318/BLURD-ToMATo)

Density clustering by a short blurring mean shift, a rebuilt kNN graph, and a ToMATo persistence merge.

- **Pipeline**: Short blurring mean shift → rebuilt kNN graph → persistence-based ToMATo cluster merge.

<div class="pub-badges">
  <a class="pub-badge" href="https://github.com/busimm3318/BLURD-ToMATo">GitHub</a>
</div>
