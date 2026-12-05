---
layout: about
title: home
permalink: /
heading: "Bignon's group: modeling DNA compaction and repair"
subtitle: >
  <a href="https://lpct.cnrs.fr/">Laboratoire de Physique et Chimie Théoriques</a>,
  Université de Lorraine &amp; CNRS, Nancy, France

social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: false # adds a vertical scroll bar if there are more than 3 news items
  limit: 4 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

We study how DNA is packaged in the cell, and what happens to that packaging when the genome must be read, copied or repaired. In a human cell, two metres of DNA fold into a nucleus a few micrometres wide. The first step is the nucleosome: 147 base pairs of DNA wrapped around a core of eight histone proteins. How tightly the DNA is wrapped decides whether a gene is accessible.

Our group attacks this problem with molecular simulation. We combine classical molecular dynamics, coarse-grained models, enhanced sampling, free-energy calculations and hybrid quantum mechanics/molecular mechanics (QM/MM). These methods let us follow chromatin at atomistic resolution, and explain why a chemical modification changes the way the nucleosome moves and interacts.

## How histone modifications regulate DNA compaction

Histones carry many chemical marks: acetylation, methylation, oxidation, ADP-ribosylation. Each mark changes how DNA interacts with the histone octamer. We simulate nucleosomes with and without a given mark, and measure what changes: DNA unwrapping at the entry and exit sites, DNA breathing around the dyad, and the contacts that hold the particle together. The aim is to explain how a small chemical change can shift a nucleosome between a compact, silent state and an open, active one.

## How histone modifications are written and erased

Enzymes add and remove these marks. Inside the nucleosome the target residue is often buried, so the enzyme must first reach it. We model how an enzyme binds the nucleosome, which conformational changes expose the substrate, and how the reaction proceeds once the two meet. Lysine deacetylation by sirtuins is a current focus. The same questions apply to other writers and erasers.

## How DNA lesions are accommodated, and how repair reaches them

DNA is damaged by radiation and by reactive oxygen species. Inside a nucleosome, a lesion sits in sharply curved DNA and is partly hidden by the histone core. We ask how the lesion changes the structure and the dynamics of the particle, and how the repair machinery recognises it and gains access. We also study how lesions form in nucleosomal DNA, and how the histone core changes the repair outcome.

We also build the analysis tools that these studies need, such as ComPASS for communication pathways in protein–nucleic acid complexes and InterMap for interaction fingerprints in large molecular ensembles.

[Meet the group]({{ '/people/' | relative_url }}) or see [open positions]({{ '/open-positions/' | relative_url }}).

## Support

The group is funded by the [Agence Nationale de la Recherche (ANR)](https://anr.fr), [INSERM](https://www.inserm.fr) and the [Université de Lorraine](https://www.univ-lorraine.fr).

Calculations run on national resources from [GENCI](https://www.genci.fr) and on the regional [EXPLOR](https://explor.univ-lorraine.fr) cluster.
