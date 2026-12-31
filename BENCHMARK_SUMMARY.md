# OASIS Benchmark Summary

### Validation of the Inyeon Field architecture on public datasets and synthetic environments — including the failures and the results that do not favour OASIS

> **Scope.** All results below were obtained on **public tabular datasets and controlled synthetic environments**. No field causal validation has been performed. Nothing here is a claim of universal superiority, and none of these numbers is offered as proof of patentability.
>
> **Patent pending.** See [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md). No patent license is granted.
>
> **Reproduction materials:** [repro-package/](repro-package/) — public-scope README, manifest, domain-level result table and ablation / re-split results. Detailed procedures and per-domain tables are also in the paper appendix.

**Contents**
1. Summary of headline numbers
2. Static domain validation (112 public dataset domains)
3. Five-seed re-split
4. Baseline comparison
5. Direct ablation on static domains
6. Synthetic structure-change environments
7. Real drift streams vs. `river 0.27.0` adaptive models
8. What the results do and do not support
9. 한국어 요약

---

## 1. Headline numbers

| Experiment | Result | Honest reading |
|------------|--------|----------------|
| 112 public dataset domains, original split | **104 / 112** successes (92.9%, 95% Wilson CI 86.5–96.3%) | Upper estimate; 8 failures kept and categorised |
| Five-seed re-split of all 112 domains | **496 / 560** (88.6%) | More realistic generalisation estimate; split sensitivity remains |
| Baseline: exhaustive association-rule search | 100 / 112; paired McNemar exact **p = 0.388** | **Not statistically distinguishable** — no superiority claimed on success count |
| Baseline: logistic regression / random forest (top-3 AND) | 91 / 112 each (p = 0.00024) | OASIS wins on support acquisition, but its mean lift is *smaller* |
| Direct ablation, static domains | 101 (no accumulation, p = 0.25), 100 (enumeration without the field, p = 0.388) | Not statistically distinguishable on static data |
| Synthetic structure change | Full core late accuracy **0.94–1.0** vs. no-accumulation **0.44–0.92** | The field's contribution appears as stability after structure change |
| Real drift streams (Elec2 / Airlines / Olist) vs. `river 0.27.0` | OASIS accuracy **below ARF and ADWIN/HAT**; best Olist balanced accuracy **0.526** and F1 **0.141**; structural lift **1.28–1.54×** | **No drift-adaptation advantage is claimed** |

---

## 2. Static domain validation (112 public dataset domains)

**Protocol.** The core is not changed across domains; only the basic-knowledge condition definitions are changed per domain. Each domain uses a real public dataset with its source recorded, split into a training period and a held-out test period. A domain counts as a **success** when the selected structure's rate on the held-out period exceeds the base rate with **support ≥ 10**. Tuning uses only training-period diagnostics; the test period is used for confirmation only.

**Result (original split, seed 42):**

| Stage | Success | Insufficient support | Below base rate |
|-------|--------:|---------------------:|----------------:|
| Initial validation | 99 | 7 | 6 |
| After basic-knowledge direction/coding fixes and decision-boundary adjustment | 104 | 6 | 2 |
| Latest core (public README) | 104 | 6 | 2 |

- Success rate **92.9%** (95% Wilson CI 86.5–96.3%).
- Median dataset size 744 (min 88, max 48,204); median base rate 0.3118; median number of condition definitions 4.
- Mean lift over base rate (support ≥ 10): **0.3319** in the latest core reported in the public README/PAPER.md; the paper's baseline table reports **0.3182**.
- **Failures are preserved, not hidden** — 6 insufficient support: education-TA evaluation, genetics-promoter, medical-post-op, medical-primary tumour, medical-heart (Hungary), medical-heart failure; 2 below base rate: medical-echocardiogram survival, physics-airfoil noise. *(Airfoil noise was below base rate on the original split but succeeded in 4/5 new-seed re-splits.)*
- **Caveat:** the 112 domains include variants of similar datasets, so they are not 112 independent samples; the domain-family breakdown (medical 29/34, food/biology 6/6, social 5/5, finance/text/security 4/4 each, education 3/4, genetics 1/2, physics 0/1) shows this limit.

---

## 3. Five-seed re-split

After the basic-knowledge fixes, the same corrected condition definitions were re-split on five new seeds (101, 202, 303, 404, 505) for all 112 domains. Time-ordered domains used split ratios varied between 0.4 and 0.6.

| Seed | 101 | 202 | 303 | 404 | 505 | Total |
|------|----:|----:|----:|----:|----:|------:|
| Successes | 99 | 101 | 95 | 99 | 102 | **496 / 560 (88.6%)** |

- The six corrected domains succeeded in **29 / 30** re-splits (airfoil noise 4/5, the other five 5/5), so the fixes were not overfit to one split.
- Because the overall rate moves between 95 and 102 per split, the original 104/112 must be read as an **upper estimate**, and the re-split range (88.6%) should be reported alongside it.
- Generalisation to genuinely **new** domains remains unverified.

---

## 4. Baseline comparison (same splits, same condition definitions)

| Model | Success | Insufficient support | Below base rate | Mean lift (support ≥ 10) |
|-------|--------:|---------------------:|----------------:|-------------------------:|
| **OASIS** | **104** | 6 | 2 | 0.3182 |
| Exhaustive association-rule search | 100 | 10 | 2 | 0.3483 |
| Logistic regression (top-3 AND) | 91 | 18 | 3 | 0.3491 |
| Random forest (top-3 AND) | 91 | 18 | 3 | 0.3606 |

**Paired McNemar exact test** (only domains where the two methods disagree):

| Comparison | OASIS only | Other only | Both succeed | Both fail | Exact p |
|------------|-----------:|-----------:|-------------:|----------:|--------:|
| Association rules (100) | 8 | 4 | 96 | 4 | **0.388** |
| Logistic top-3 AND (91) | 13 | 0 | 91 | 8 | 0.00024 |
| Random forest top-3 AND (91) | 13 | 0 | 91 | 8 | 0.00024 |

**Reading.**
- The success-count difference against association rules is **not statistically distinguishable** (p = 0.388). We report "OASIS had the most successes" as a factual description only and do **not** claim superiority on this metric.
- Against logistic regression and random forest, success counts separate clearly on this sample, but the mean lift of OASIS is **smaller** (0.3182 vs. 0.3491 / 0.3606). The claimed difference is therefore limited to **support acquisition and selection stability**, not "larger lift".
- Fairness caveat: the condition definitions are OASIS basic knowledge, which favours OASIS on that axis. A comparison with raw features on 101 aligned domains again gave OASIS more successes (94 vs. 90 / 92) but a smaller mean lift (0.3055 vs. 0.4435 / 0.4880).
- Statistical values are reference indicators only because related dataset variants are included.

---

## 5. Direct ablation on static domains

Same 112 domains, same split.

| Variant | Successes | Mean lift | McNemar p vs. full core |
|---------|----------:|----------:|------------------------:|
| Full core | 104 | 0.3320 | — |
| Completed-experience accumulation removed (reset every cycle) | 101 | 0.3071 | 0.25 |
| Exhaustive enumeration without the field | 100 | 0.3483 | 0.388 |

**Reading.** On **static** domains the field's contribution does **not** separate statistically from simpler alternatives in success count. The contribution is claimed only for stability after structure change (next section).

---

## 6. Synthetic structure-change environments

**Design.** Six conditions; 10 cycles before the structure change and 15 cycles after it; 300 events per cycle; 20 seeds. True conditional structure is replaced at the change point.

| Effect size | Full core, late accuracy | No-accumulation | Note |
|------------:|-------------------------:|----------------:|------|
| 0.15 | **0.94** | 0.47 | enumeration with accumulation 0.70; recent-chunk-only enumeration 0.44 |
| 0.20 | **1.0** | 0.60 | — |
| across settings | **0.94–1.0** | **0.44–0.92** | as reported in the public README |

**Recovery after the change** (new structure selected in two consecutive cycles = recovered):

| Effect size | OASIS median recovery (cycles) | Recovered within 3 cycles | Association-rule accumulation median |
|------------:|-------------------------------:|--------------------------:|-------------------------------------:|
| 0.45 | 2.0 (20/20) | 20/20 | 11.0 (20/20) |
| 0.20 | 3.0 (20/20) | 12/20 | 11.0 (15/20) |
| 0.15 | 3.0 (20/20) | 11/20 | 11.0 (15/20) |

**Limits.** Weak structure (effect below about 0.1) is hard to discover, and in some settings experience accumulation can even hurt discovery. Recovery is synthetic and has not been verified on field structure changes. Synthetic rising-order results (orders 3 → 5 → 7) are summarised in the public README/PAPER.md; they hold only under environments where registered structure is a subset of the next structure.

---

## 7. Real drift streams vs. `river 0.27.0` adaptive models

**Setup.** Three public streams, **no synthetic data**, **prequential** evaluation, compared against the standard adaptive models shipped in **`river 0.27.0`**: ARF, ADWIN + logistic regression, and HAT (ADWIN-based).

| Dataset | Size | Model | Accuracy | Balanced accuracy | F1 |
|---------|-----:|-------|---------:|------------------:|---:|
| **Elec2** (electricity) | 45,312 | ARF | **0.875** | — | — |
| | | ADWIN + LogReg | 0.834 | — | — |
| | | HAT (ADWIN) | 0.814 | — | — |
| | | **OASIS** | 0.622 | — | — |
| **Airlines** | ~200,000 | ARF | **0.694** | — | — |
| | | ADWIN + LogReg | 0.692 | — | — |
| | | HAT (ADWIN) | 0.682 | — | — |
| | | **OASIS** | 0.664 | — | — |
| **Olist** (e-commerce) | 96,470 | ARF | **0.918** | 0.516 | 0.066 |
| | | ADWIN + LogReg | 0.912 | 0.521 | 0.089 |
| | | HAT (ADWIN) | 0.916 | 0.510 | 0.047 |
| | | **OASIS** | 0.783 | **0.526** | **0.141** |

**Verdict (stated plainly).**
- On overall classification accuracy, **OASIS loses to the river adaptive models** on all three streams — clearly on Elec2 (0.622 vs. 0.875) and Olist (0.783 vs. 0.912–0.918) and narrowly on Airlines (0.664 vs. 0.682–0.694).
- On Olist, which is strongly class-imbalanced, OASIS has the **highest balanced accuracy (0.526) and F1 (0.141)** among the compared models; the margins are small for balanced accuracy and larger for F1.
- Across the three streams, OASIS maintained a **structural lift of 1.28–1.54×** and its selected structure was **exchanged over time**, which shows the participation structure was being reconstructed as the stream evolved.
- **No drift-adaptation advantage over river is claimed.** The evidence for drift recovery remains the synthetic structure-change experiments (§6), not this real-stream comparison.
- **Asymmetric conditions (unfavourable to OASIS)** were in force in this comparison: a discrete condition representation, block-wise updates, a single active structure per decision, and auxiliary exploration disabled. These conditions should be taken into account when reading the table; even so, they do not turn the result into a win.

*Structural lift, as recorded in the 2026-12-31 drift evaluation report, is the held-out structural metric relative to its reference level; the underlying per-run logs are kept in the evaluation record.*

---

## 8. What the results do and do not support

**Supported (public-data and synthetic scope only)**
- The same core works across many public domains when only the basic-knowledge condition definitions change (104/112 original, 496/560 re-split).
- On static domains the approach is competitive in success count with exhaustive association-rule search and better than top-3 AND logistic regression / random forest on that count; it is not superior in lift magnitude.
- After a synthetic structure change, keeping completed experience (rather than resetting it) preserves late accuracy and recovers in a median of 2–3 cycles.
- On real drifting streams, the active structure changes over time while maintaining structural lift.

**Not supported / explicitly not claimed**
- Universal or statistical superiority over association-rule search on static domains (p = 0.388).
- Larger lift than the baselines.
- A drift-adaptation advantage over `river`'s ARF / ADWIN / HAT on real streams.
- Monotone improvement with more experience.
- Any field, safety or industrial performance claim — field causal validation has not been done.
- Independent third-party replication: the core implementation is not public, so `repro-package/` supports auditing of the procedure, splits and numbers rather than bit-exact reproduction.

---

## 9. 한국어 요약

**범위.** 모든 수치는 **공개 데이터셋과 합성 환경**에서 얻은 것이며, 현장 인과 검증은 수행되지 않았습니다. 특허 출원 중이며 실시권은 부여되지 않습니다([PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md)).

- **정적 112개 도메인(원 분할, seed 42):** 104/112 성공(92.9%, 95% Wilson CI 86.5–96.3%). 성공 기준은 held-out 시험 구간에서 선택 구조의 비율이 기준율을 넘고 지지 ≥ 10. 실패 8개(지지부족 6, 기준율미달 2)는 그대로 보존·분류합니다. 원 분할 수치는 상한 추정으로 읽어야 합니다.
- **5-씨앗 재분할(101·202·303·404·505):** 496/560 성공(88.6%). 수정된 도메인 6개는 29/30 분할에서 성공했으나, 전체는 분할에 따라 95–102개로 흔들립니다. 신규 도메인 일반화는 미확인입니다.
- **베이스라인 비교(같은 분할·같은 조건 정의):** OASIS 104, 연관규칙 전수 탐색 100, 로지스틱 회귀 상위3 AND 91, 랜덤포레스트 상위3 AND 91. 연관규칙과의 차이는 짝지은 **McNemar 정확검정 p = 0.388**로 **통계적으로 구분되지 않아 우위를 주장하지 않습니다.** 로지스틱·랜덤포레스트와는 성공 수가 갈리지만(p = 0.00024), 평균 향상 폭은 OASIS가 더 작으므로(0.3182 대 0.3491·0.3606) 차별점은 **지지 확보와 선택 안정성**으로 한정합니다.
- **정적 직접 절제:** 완료경험 축적을 제거하면 101개(p = 0.25), 인연필드 없이 전수 열거하면 100개(p = 0.388)로 정적 도메인에서는 성공 수 차이가 통계적으로 구분되지 않습니다.
- **합성 구조 변화 환경:** 전체 코어의 후반 정확도 **0.94–1.0**, 축적 제거 시 **0.44–0.92**로 하락. 구조 변화 후 회복 중앙값은 2–3순환. 약한 구조(효과 0.1 미만)에서는 발견이 어렵고, 축적이 오히려 해가 되는 설정도 확인됐습니다.
- **실제 드리프트 3종(Elec2 45,312 / Airlines 약 200,000 / Olist 96,470, `river 0.27.0`, prequential):**
  - 정확도: Elec2 ARF **0.875** vs OASIS 0.622, Airlines ARF **0.694** vs OASIS 0.664, Olist ARF **0.918** / ADWIN+LogReg 0.912 / HAT 0.916 vs OASIS 0.783 → **정확도에서는 river 적응 모델이 OASIS보다 우수합니다.**
  - Olist의 불균형 지표: OASIS **균형정확도 0.526**, **F1 0.141**로 비교 모델 중 최고(차순위 ADWIN+LogReg 0.521 / 0.089).
  - 구조 리프트 **1.28–1.54×** 유지, 시간에 따른 구조 교체 확인. 단, **드리프트 적응 우위 근거는 없습니다.**
  - 이 비교는 OASIS에 불리한 비대칭 조건(이산 조건 표현, 블록 단위 갱신, 결정당 단일 활성 구조, 보조 탐색 비활성)에서 수행됐습니다.
- **재현 자료:** [repro-package/](repro-package/) — 공개 범위 README, 매니페스트, 도메인별 결과표, 절제·재분할 결과. 코어 구현이 비공개이므로 재현 패키지는 절차·분할·수치의 감사 가능성을 지원하는 범위입니다(비트 단위 재현 아님).
