# OASIS Paper Summary

**Title:** OASIS: A Self-Developing AI that Discovers Relational Structures from Completed Experiences and Reconstructs Them Spirally

**Author:** Junseop Cho (Independent researcher, South Korea) — `khai0330@gmail.com`

**Latest Core Baseline:** v0.7 (domain mean lift 0.3319 for support >= 10; pre-cumulative-window baseline 0.3182 · v0.3 cumulative-window integration 0.3311 · v0.4 hierarchical abstraction 0.3320)

## Abstract Summary

OASIS proposes the **Inyeon Field**, a core that generates relation candidates from completed experiences, separates relation existence from judgment participation, and reconstructs the candidate space as participation states change. Discovered structures are compressed into condition tokens and reused as units of higher combinations (spiral reconstruction).

## Results (Synthetic / Public-Data Scope; Not Field Validation)

- **112 real public dataset domains (core unchanged, original split):** **104/112** successes (92.9%, 95% Wilson CI 86.5–96.3%) under a held-out criterion (structure rate > base rate, support >= 10), mean lift **0.3319** (v0.7). Remaining 8 failures preserved (6 insufficient support, 2 below base rate).
- **5-seed re-split generalization:** **496/560** successes (**88.6%**); 6 corrected domains succeeded in 29/30 splits (airfoil noise 4/5, others 5/5). Original-split 104/112 should be read as an upper estimate.
- **Baseline comparison (same condition definitions):** Exhaustive association-rule search **100** (McNemar exact **p=0.388**, not statistically distinguishable — no superiority claimed on this metric); logistic regression top-3 AND **91** (p=0.00024); random forest top-3 AND **91** (p=0.00024). Statistical values should be read as reference indicators due to related dataset variants.
- **Direct ablation of Inyeon Field:** On static domains, removing accumulation (101, p=0.25) or exhaustive enumeration without the field (100, p=0.388) was not statistically distinguishable in success count. In synthetic structure-change environments, full core preserved late accuracy (**0.94–1.0**) vs. no-accumulation (**0.44–0.92**), with median recovery **2–3 cycles**.
- **Synthetic spiral abstraction (order 3→5→7):** Order-5 late accuracy **1.0**, order-7 discovery **0.82** (baseline 0.0; flat order-5 control 0.036 / 0.0).
- **Scope:** Field causal validation is not claimed.

## Disclosure & Patent Status

Concept, pseudocode-level architecture, and validation results (including preserved failures) are public. Core implementation details and exact internal parameters remain private pending patent protection confirmation (domestic patent application filed 2026-09-06).

## Status

Manuscript prepared for arXiv submission (`cs.AI`, cross-list `cs.LG`), pending endorsement.
