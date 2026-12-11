---
layout: default
title: "Horizon Summary: 2026-12-11 (EN)"
date: 2026-12-11
lang: en
---

> From 196 items, 1 important content pieces were selected

---

**Technology News**
1. [DeepMind Extends AlphaFold to Map Cellular Kinase Signaling Networks](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [DeepMind Extends AlphaFold to Map Cellular Kinase Signaling Networks](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) ⭐️ 8.0/10



hackernews · acossta · Dec 10, 14:04 · [Discussion](https://news.ycombinator.com/item?id=50838361)

#### Summary

DeepMind has extended the AlphaFold platform to predict the kinome, the network of kinase-to-phosphorylation-site interactions that governs cellular signaling. The tool operates at a scale involving approximately 120,000 phosphorylation sites and over 500 kinases in the human genome, though the relevant subset varies by cell type and cellular state. The output is a static structural map and does not capture the dynamic, spatiotemporal nature of phosphorylation events in living cells. Practitioners note that experimental validation of predicted phosphorylation states is more tractable at scale than determining protein structures, which remain intractable at this breadth, making the kinome predictions more readily checkable. The work has direct implications for drug discovery and for understanding cellular signaling cascades at genome-wide resolution.

#### Background

Protein kinases are enzymes that add phosphate groups to specific sites on target proteins, a reversible modification that governs most cellular signaling cascades. Experimentally determining which of the hundreds of kinases in a genome phosphorylates which of the hundreds of thousands of protein sites is a major challenge, because the interactions are transient, cell-type dependent, and scale poorly with traditional biochemical assays. AlphaFold Kinome is built on AlphaFold 3, the protein-interaction prediction system developed by DeepMind and EMBL-EBI, and extends that architecture to predict kinase–substrate relationships with per-interaction confidence scores, producing more than 150 million predictions across humans and five model organisms.

#### Community Discussion

Commenters broadly welcome the scale of the effort but consistently flag the static-map caveat: a fixed structural snapshot cannot represent the continuously changing phosphorylation landscape across cell types and states. Several users point out that phosphorylation-site validation, while difficult, is feasible at scale in a way that raw protein-structure confirmation is not, lending practical credibility to the predictions. A constructive next step raised is building a large pathway model on top of the kinome map so that researchers can query which sequence of molecular signals drives a tissue toward a desired outcome.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/">AlphaFold Kinome: Mapping the internal wiring of the cell</a></li>
<li><a href="https://tldr.tech/story/4fb69cd2-a9d1-47b5-ae4a-b12252bfafd6">AlphaFold Kinome: Mapping the internal wiring of the cell</a></li>

</ul>
</details>

**Tags**: `#protein-structure-prediction`, `#computational-biology`, `#DeepMind`, `#kinase-networks`, `#AI-for-science`

---