---
layout: page
title: research
permalink: /research/
description: how histone modifications and DNA lesions change chromatin
nav: true
nav_order: 1
---

The group studies chromatin with molecular simulation. The common question is simple to state and hard to answer: how does a chemical change at one position in the nucleosome alter the behaviour of the whole particle? Below are the four themes, with the main results so far.

## Chromatin, nucleosomes and histone modifications

The nucleosome is the first level of DNA compaction. Its dynamics control access to the genome, and that access is regulated by histone post-translational modifications (PTMs), histone variants and chromatin remodellers. Hundreds of PTMs are known, but structural data remain scarce and the mechanisms are complex: writing, reading, erasing and the structural consequence of a mark are different steps.

We use molecular dynamics to ask what a mark does to the structure. Recent work includes the effect of lysine acetylation on SIRT6 substrates, the effect of cysteine oxidation on histone–DNA contacts, and the structural signature of lesions inside nucleosomal DNA.

## Sirtuins: how SIRT6 reaches its substrate

SIRT6 is an NAD+-dependent deacetylase of histone H3 and H4, and a drug target in cancer, diabetes and inflammatory disease. Unlike other sirtuins it has no stabilising helix bundle between the Rossmann fold and the zinc finger. It is a weak enzyme on free histones, yet binding to the nucleosome strongly activates it against acetylated H3. The structural reason was unclear.

Cryo-electron microscopy and MD simulations showed how the enzyme binds the H2A/H2B acidic patch and the DNA, and how binding opens the DNA. The opening favours H3 tail conformations in which K27 enters the SIRT6 active site. Work on the SIRT6 C-terminal domain then showed that this domain contacts the DNA end near the binding site, stabilises unwrapped conformations, and favours processing of H3K27ac. Simulations with acetylated K27 also produced pre-reactive states for the acyl-enzyme step.

- Smirnova et al., *eLife* 2024: [Binding to nucleosome poises human SIRT6 for histone H3 deacetylation](https://doi.org/10.7554/eLife.87989)
- Qiu et al., *J. Phys. Chem. B* 2025: specific binding modes of the SIRT6 C-terminal domain

## Oxidative modifications of histones

Histone H3 carries two redox-sensitive cysteines. C96 sulfenylation favours exchange of H3.1 for H3.3, with consequences for the cell cycle, cancer onset and chemoresistance. C110 glutathionylation favours chromatin opening, and C110 is also a copper reductase site. How oxidants reach these cysteines, and what the modifications do to the nucleosome, were open questions.

We addressed them in three steps:

1. **Access.** Simulations of a nucleosome surrounded by hydrogen peroxide, combined with umbrella sampling, showed that H2O2 does not bind spontaneously to either cysteine. Access requires crossing a barrier of 8 to 12 kcal/mol, through gated pathways. H4F61 gates access to C96, and H3H113/H3D123' gate access to C110.
2. **Chemistry.** QM/MM simulations tested possible mechanisms. At C96, H3E97 can act as the base. At C110, H3H113 and H3D123' can do the same.
3. **Consequence.** C110 oxidation increases DNA unwrapping and dyad dynamics, but C96 oxidation does not. C96 sulfenylation instead weakens histone–histone contacts, consistent with the H3.1 to H3.3 exchange seen experimentally.

We also studied S-sulfonylation and S-nitrosylation. Sulfonylation destabilises the H3–H3' helix bundle, increases DNA flexibility at the dyad and rewires the communication network of the particle. Sulfenylation perturbs the dyad in a similar way, whereas nitrosylation does not. This suggests that the sulfur oxidation state carries a specific structural signal.

- Karami & Bignon, *Comput. Struct. Biotechnol. J.* 2024
- Palma et al., *Cell Reports* 2026

## DNA damage and repair inside the nucleosome

DNA is damaged by radiation and reactive oxygen species. Lesions can be toxic or mutagenic, and their repair depends on how they are recognised. Inside a nucleosome the problem is harder: the histone core blocks access, and the lesion is embedded in a curved DNA structure.

We study lesion formation, lesion structure and lesion processing:

- **8-oxoG formation.** QM/MM simulations supported a mechanism through an endoperoxide intermediate.
- **Clustered lesions.** The steric signature of bistranded lesions drives their processing by Nfo and APE1.
- **Photoproducts.** The 6-4PP lesion and its structural consequences in nucleosomal DNA.
- **Abasic sites.** How histone tails interact with clustered abasic sites in the nucleosome.
- **Strand breaks.** The molecular basis of nick ligation by DNA ligase IIIα in the nucleosome.

A recurring result is that the histone core does not simply block repair. It reshapes the DNA, changes the lesion structure, and changes which enzyme can act.

## Tools for molecular ensembles

Simulations produce large ensembles, and the biological question is often about networks rather than single structures. We develop tools to make that analysis possible:

- **ComPASS**: communication pathway analysis in protein–nucleic acid complexes. It identifies the residues that propagate a signal, and how a modification rewires the network.
- **InterMap**: fast detection of interaction fingerprints across large molecular ensembles.
- **DynaRepo**: a repository of macromolecular conformational dynamics.

## Methods

Classical molecular dynamics with the AMBER family of force fields, enhanced sampling (umbrella sampling, steered MD), free-energy calculations (MM/GBSA), hybrid QM/MM molecular dynamics (Amber/Terachem), coarse-grained models and Markov state models.

Simulations run on local and national high-performance computing resources.
