# OASIS

**English** | [한국어](README.md)

A self-developing AI research project that discovers relational structures from completed experiences, conditionally transfers them to unseen similar situations, and reuses discovered structures as units for further discovery.

## Documents
- [ARCHITECTURE.md](ARCHITECTURE.md) — six-axis architecture, three-state separation model, judgment cycle (a)–(g), domain-independent adapter, and conceptual pseudocode (English body + Korean summary)
- [BENCHMARK_SUMMARY.md](BENCHMARK_SUMMARY.md) — 112-domain validation, 5-seed re-split, baseline comparison, synthetic structure change, real-drift comparison on three streams, and honest limitations (English body + Korean summary)
- [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md) — patent-pending notice, disclosure scope, and license boundary (no patent license granted)
- [repro-package/](repro-package/) — reproduction package (public-scope README, manifest, domain-level results table, ablation and re-split results)
- [PAPER.md](PAPER.md) — paper summary

## Concept
- Deploys with basic knowledge (`condition tokens`) and develops through field experience.
- Its core, the **Inyeon Field**, generates relation candidates from completed experiences, separates **relation existence** from **judgment participation**, and reconstructs the candidate space whenever participation states change.
- Observation spans the whole reality flow; meaning arises from change within the flow.
- Adapts to new domains by changing only basic-knowledge condition definitions, not the core.

## Validation (Latest Core v0.7 · Synthetic and Public Data Scope; Field-Unverified)
- **Domain-independent validation (original split):** **104 of 112** real public dataset domains succeeded (92.9%, 95% Wilson CI 86.5–96.3%; held-out structure rate > base rate, support >= 10), with 6 insufficient-support and 2 below-base-rate failures. Mean lift (support >= 10, latest core v0.7): **0.3319** *(pre-cumulative-window baseline 0.3182 · v0.3 0.3311 · v0.4 0.3320)*.
- **5-seed re-split generalization:** After basic-knowledge corrections, re-splitting all 112 domains across five new seeds (101–505) yielded **496/560 successes (88.6%)**. The 6 corrected domains succeeded in 29/30 splits (airfoil noise 4/5, others 5/5). The original split (104/112) should be read as an upper estimate.
- **Baseline comparison (same condition definitions):** Exhaustive association-rule search **100**, logistic regression (top-3 AND) **91**, random forest (top-3 AND) **91**. The difference against association rules is not statistically distinguishable (McNemar exact **p=0.388**), so we do not claim superiority on success count; differentiation is limited to support acquisition and selection stability. *(Because similar dataset variants are included, statistical values are reported as reference indicators.)*
- **Direct ablation & continual adaptation (concept drift recovery):** On static domains, removing completed-experience accumulation (101, p=0.25) or exhaustive enumeration without the field (100, p=0.388) was not statistically distinguishable in success count. In synthetic structure-change environments, however, the full core preserved late accuracy (**0.94–1.0**) while no-accumulation dropped to **0.44–0.92**, with median recovery in **2–3 cycles**.
- **Spiral abstraction (synthetic rising-order 3→5→7):** Late order-5 accuracy **1.0**, order-7 discovery **0.82** (baseline 0.0; flat order-5 control 0.036 / 0.0).

## Discovered Structure Examples
- Logistics: year-end × high-delay region × order -> delay
- Healthcare: elderly × high cholesterol × stenosis -> disease
- Transport: spring/summer × clear × low humidity -> high demand

## Failures Preserved
On the original split, **8 failures** are preserved and categorized: 6 insufficient-support (education-TA evaluation, genetics-promoter, medical-post-op, medical-primary tumor, medical-heart Hungary, medical-heart failure) and 2 below-base-rate (medical-echocardiogram survival, physics-airfoil noise). *(Physics-airfoil noise remained below base rate on the original split, but succeeded in 4/5 new-seed re-splits.)*

## Collaboration
Domain proposals, shadow-mode field collaboration, and licensing inquiries are welcome via Issues. Private discussions are handled through separate channels.

## Disclosure Scope & Patent Notice
Concept and validation results are public. Detailed core code and specific hyperparameters will be disclosed after patent protection (patent application pending) is confirmed.

For the full public/private scope table and the license boundary (no patent license granted; commercial use requires prior written permission), see [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md).
