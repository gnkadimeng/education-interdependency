# Interdependency in the global education system

An interactive dashboard for a study of how parts of an education system
depend on one another. Two layers are joined on a shared vocabulary and
compared edge by edge:

- an **evidence layer** estimated from a panel of 163 countries × 35 years ×
  24 indicators, using two-way demeaning, partial correlation and panel
  Granger tests;
- a **claims layer** of directed assertions extracted from a research corpus.

Every edge is classified by the **concordance** between the two — concordant,
discordant, hypothesis only, estimate only, or not estimable.

All operator quantities (adjacency, Laplacian, spectrum, Katz influence,
PageRank, communities, the per-node chain of dependence) are recomputed in the
browser from whatever subnetwork the filters admit, rather than read from a
precomputed result.

## Status

The claims layer is provisional: its controlled vocabulary was revised after an
audit, and the corpus is being re-extracted against it. The concordant edges
currently shown predate that revision.

## Attribution

Indicator data: [World Bank Open Data](https://data.worldbank.org/) (CC BY 4.0).
Corpus: 23 World Bank publications, including the *World Development Report
2018: Learning to Realize Education's Promise* (CC BY 3.0 IGO).
Claims extracted with `qwen2.5:14b-instruct`.

This repository holds only the published page. The analysis code lives in a
separate private repository.
