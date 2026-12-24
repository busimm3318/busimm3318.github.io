---
title: "Markov-K-means: Early Stopping via Boundary Label History"
excerpt: "A short technical note on stopping K-means when only boundary points keep switching clusters, and settling them using their empirical label history."
categories:
  - Project Notes
tags:
  - clustering
  - k-means
  - early-stopping
  - python
date: 2026-12-24
last_modified_at: 2026-12-24
math: true
toc: true
toc_sticky: true
---

> Sample **Project Note** demonstrating MathJax equation numbering, academic callout boxes (`definition`, `remark`, `proof`), code blocks, references, and an automatic BibTeX citation box.

## 1. Motivation

Standard Lloyd K-means iterates until every sample's cluster assignment stabilizes[^lloyd]. In practice, however, most **interior points** settle early, while a small fraction of **boundary points** continue oscillating between nearby clusters and delay termination.

<div class="academic-box definition">
  <span class="academic-box-title">Definition 1 (Boundary Oscillation)</span>
  Let $W \ge 1$ be a history window. A sample $x_i$ belongs to the oscillating boundary set $B_t$ at iteration $t$ if it has been assigned to at least two distinct clusters over the window $\{t-W+1, \dots, t\}$.
</div>

## 2. Settling Assignments from Label History

Given the recent label sequence $\{z_i^{(s)}\}_{s=t-W+1}^t$ for each point $x_i$, we can form an empirical soft membership distribution:

$$
\begin{equation}
  p_i(k) = \frac{1}{W} \sum_{s=t-W+1}^{t} \mathbf{1}\!\left[z_i^{(s)} = k\right].
  \label{eq:soft-membership}
\end{equation}
$$

Equation $\eqref{eq:soft-membership}$ provides both an uncertainty flag and soft cluster memberships without requiring full convergence of oscillating boundary points.

<div class="academic-box remark">
  <span class="academic-box-title">Remark</span>
  Display equations support standard AMS numbering via <code>\begin{equation}...\label{...}\end{equation}</code> and cross-references with <code>\eqref{...}</code>.
</div>

<div class="academic-box proof">
  <span class="academic-box-title">Proof (Sketch)</span>
  For any interior point $x_i \notin B_t$, the label sequence is constant over the window, so $p_i$ collapses to a one-hot vector with zero entropy. Positive entropy $H(p_i) > 0$ therefore isolates boundary points.
</div>

## 3. Minimal Usage

[Markov-K-means](https://github.com/busimm3318/Markov-K-means) follows the `scikit-learn` estimator API and supports exact Lloyd, mini-batch, and EMA (constant-step) training.

```python
# pip install markov-kmeans
from markov_kmeans import MarkovKMeans

model = MarkovKMeans(n_clusters=8, random_state=42)
labels = model.fit_predict(X)
```

## References

<div class="references-list">
  <ol>
    <li>Lloyd, S. (1982). Least squares quantization in PCM. <em>IEEE Transactions on Information Theory</em>, 28(2), 129–137.</li>
    <li>Shim, D. (2026). Markov-K-means: Early stopping for K-means. <a href="https://github.com/busimm3318/Markov-K-means">GitHub Repository</a> · <a href="https://pypi.org/project/markov-kmeans/">PyPI</a>.</li>
  </ol>
</div>

[^lloyd]: Standard Markdown footnotes render cleanly at the bottom of the article.

{% include cite-this-post.html %}
