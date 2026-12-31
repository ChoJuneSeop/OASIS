# OASIS Architecture

### Relation-Process-Driven Participation and Possibility Reconstruction — a Domain-Independent Adaptive Decision Architecture

> **Patent pending.** A patent application covering this architecture was filed in the Republic of Korea on **2026-09-04**. No patent license is granted. See [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md).
>
> **Scope of this document.** This is a conceptual description of the architecture disclosed in the filed application, plus material already published in this repository. It deliberately omits implementation-level specifics (see §13). It is written for professors, researchers and reviewers who want to understand OASIS in one sitting.

**Contents**
1. The problem OASIS addresses
2. The six-axis architecture
3. Three states that must not be conflated
4. The judgment cycle (a)–(g)
5. Conceptual pseudocode
6. Within-cycle re-evaluation (non-limiting embodiment)
7. Failure, weakening, re-opening and re-participation
8. Meta-check: contradiction between a possibility and current reality
9. Open-ended candidates and structural scalability
10. The domain-independent adapter interface
11. Data representation embodiments
12. Worked conceptual example: a vehicle scenario
13. Boundaries of this document
14. 한국어 핵심 요약

---

## 1. The problem OASIS addresses

Experience-based decision systems usually store knowledge and then decide **whether and how strongly to use it** through retrieval, attention, importance scores or gating. OASIS separates these two questions and links them through a state transition.

At a judgment cycle, the system:

1. **Separates** the existence of a stored experience from whether that experience actually takes part in the current judgment.
2. **Uses the history of how relations were formed** — not merely whether a relation exists — as an input to the transition of current participation.
3. Lets a change in the participation configuration **reconstruct the set of follow-up possibilities itself** (creating, removing and combining candidates), rather than only re-scoring a fixed candidate list.
4. Feeds the **actual outcome and the process that led to it** back into the *formation conditions* of the next cycle's relations, participation and possibilities.
5. Achieves all of this **without permanently deleting** experiences or fixing their future importance at storage time.
6. Keeps the same common state-transition core across technical environments through a thin **domain adapter**.

The claimed contribution is therefore not memory, relations, gating, prediction or feedback individually. It is the **linked causal chain**:

> changed reality → relation process → participation transition → possibility-set reconstruction → action / actual outcome → change of the next cycle's formation conditions → possible structural expansion

---

## 2. The six-axis architecture

OASIS is fully specified by six axes, in this order:

```
Flow → Relation Process → Participation State → Possibility Reconstruction → Spiral → Structural Scalability
```

| # | Axis | Core question | Mechanism (conceptual) | What is *not* claimed as novel by itself |
|---|------|---------------|------------------------|-------------------------------------------|
| 1 | **Flow** | What is the reference for re-evaluation? | Each judgment cycle acquires the **current reality state** and uses it as the reference input. After an action and its outcome, the changed reality re-anchors the next cycle; the previous participation state is not carried over automatically. | Observing a stream of inputs |
| 2 | **Relation Process** | Through what path was this experience connected to now? | Relations are stored together with their **process**: temporal order, state transitions, action–outcome links, mediator experiences, and how the relation was created, weakened or re-formed. This process information is an input to the participation transition. | Relations or graphs as such |
| 3 | **Participation State** | Is this experience or relation actually allowed into the current judgment? | **Experience existence**, **relation existence** and **current judgment participation** are managed as distinct states; current participation is transitioned among non-participating / candidate / participating. | Gating, attention or working memory as such |
| 4 | **Possibility Reconstruction** | What follows from the current participation configuration? | The set of follow-up possibility candidates is **reconstructed** — candidates are created, removed, or combined into composite candidates — as participation changes. | Prediction or candidate scoring as such |
| 5 | **Spiral** | What does the outcome change? | The actual outcome *and the process that led to it* update the **formation, participation and possibility-construction conditions** of the next cycle. Returning to the previous state is not required. | Parameter updates or feedback as such |
| 6 | **Structural Scalability** | What can become possible after new elements enter? | A newly admitted experience or relation may later form new paths and **composite possibilities that did not exist before**. The effect is a change in the range of relations and possibilities that can be formed — not a monotone accuracy gain. | Growing storage size |

> **Note on terminology.** The repository also calls the relation-centred core the **Inyeon Field**. In this document we use the neutral terms *relation-process store*, *participation state* and *possibility set* used by the filed architecture description.

---

## 3. Three states that must not be conflated

This separation is the hinge of the whole architecture.

| State | What it records | What changes it | Vehicle example |
|-------|-----------------|-----------------|-----------------|
| **Experience Existence State** | That an experience record is stored (its state features, order/time, action, outcome, source, relation references). | Admission of a new experience; never removed for having failed. | E1: "a large vehicle occluded the side view" is in the store. |
| **Relation Existence State** | That a relation (and its process) between experiences, or between an experience and reality, exists in the store. | Formation, weakening or re-formation of the relation process. | Relation E1 → E2: "occlusion → object emerges from the occluded area". |
| **Current Judgment Participation State** | Whether the experience or relation is included in this cycle's prediction, candidate construction and action-decision path. | Re-evaluated every cycle from current reality and relation process. | At cycle *t*, E1 = **participating** (a bus currently occludes the view); E2 = **candidate** (reachable through E1, pending current validity); E3 = **non-participating** (rear vehicle not close). |

### 3.1 Participation is a three-valued functional state

- **Non-participating** — stored and preserved, but excluded from the current processing path.
- **Candidate** — reachable through the relation process, waiting for the current validity condition to be confirmed.
- **Participating** — actually included in the current judgment.

Implementation is not fixed to one mechanism: a state machine over the three states, inclusion/exclusion from an input set, pass/block on a processing path, gating, or an equivalent. None of these implementation choices is the claimed invention by itself.

### 3.2 How the transition is decided

Participation is transitioned from the current reality state and the relation process. The current validity check may use, for example:

- validity / invalidity flags carried in the relation-process record;
- whether a relation required by the current reality actually holds now;
- whether an exclusion or contradiction relation is observed;
- whether the expected preceding state transition matches;
- whether a mediator experience is currently applicable;
- any combination of the above.

These checks are not tied to particular field names, comparison expressions or a single algorithm.

### 3.3 Re-participation of a previously non-participating experience

A non-participating experience is not discarded. If reality and a **second experience** establish a relation, and that second experience has a relation process leading to the first, the first experience becomes a **candidate**. It moves to *participating* only when the current validity condition is confirmed; if the condition is not yet confirmed it stays a candidate; if it fails or contradicts current reality it remains or returns to *non-participating*.

**The discovery of a relation path alone does not grant participation.** That is exactly the difference between "a relation exists" and "a relation participates now".

---

## 4. The judgment cycle (a)–(g)

| Step | Name | What happens | Primary functional component* |
|------|------|--------------|-------------------------------|
| **(a)** | Acquire reality | Obtain the current reality state (sensor, external system, user input, network, internal state). It is the reference input for this cycle, not a value fixed by past experience or forecast. | Reality-state acquisition (110) |
| **(b)** | Manage experience and relation process | Preserve experience records and relation-process records; manage experience existence, relation existence and current participation **separately**. | Experience management (120), relation-process processing (130), participation-state management (140) |
| **(c)** | Transition participation | Using current reality and relation process, transition the current participation state of at least one experience or relation. | Relation-process processing (130), participation-state management (140) |
| **(d)** | Reconstruct possibilities | From the participating experiences and relations, construct the follow-up possibility candidates — **creating, removing or combining** candidates as participation changes. | Possibility-combination construction (150) |
| **(e)** | Decide action | Determine the technical system's action, control output or admissible action range from current reality and the possibility set. (Rule, optimisation, probabilistic model, learned policy, MPC or a combination.) | Action decision (160) |
| **(f)** | Obtain actual outcome | Observe the actual result of the decided action. Future possibilities are kept distinct from the actual outcome. | Outcome acquisition (170) |
| **(g)** | Update next-cycle formation conditions | Reflect the actual outcome **and the process leading to it** into the relation/experience store, changing at least one of: relation-formation conditions, participation conditions, possibility-construction conditions for the next cycle. | Follow-up condition update (180) |

\*Reference numerals follow the functional decomposition in the filed application: system (100); optional meta-check unit (190); optional domain interface (200).

**Spiral, not loop.** The next cycle starts from the *changed* reality under the *changed* conditions. It is not required to return to the previous judgment state; failure and unexpected outcomes are also reflected as experience that changes the next judgment space.

---

## 5. Conceptual pseudocode

The following is a domain-independent, conceptual-level sketch. It fixes no scoring function, threshold, iteration count or data structure.

```text
procedure JUDGMENT_CYCLE(reality C_t, experiences E, relation_processes R, conditions K):

    # (a) Current reality is the reference input of this cycle
    C_t <- acquire_reality(domain_input)

    # (b) Keep three states separate
    #     experience existence, relation existence, current participation
    participation(e) in {NON_PARTICIPATING, CANDIDATE, PARTICIPATING} for e in E
    participation(r) in {NON_PARTICIPATING, CANDIDATE, PARTICIPATING} for r in R

    # (c) Transition current participation from reality + relation process
    repeat:                                    # optional within-cycle re-evaluation
        active_paths <- find_relation_paths(C_t, R, K, mediators allowed)
        evaluate active_paths against C_t      # per-cycle relation evaluation
        for each e in E, r in R:
            if current_validity(e or r, C_t, R) is confirmed:
                participation <- PARTICIPATING
            elif current_validity is not yet confirmed:
                participation <- CANDIDATE
            else:                              # invalid, excluded or contradicted by C_t
                participation <- NON_PARTICIPATING
        stop when active paths / participation / possibility set no longer change
                  (or a stopping condition is reached)

    # (d) Reconstruct the possibility set from the participating configuration
    P <- reconstruct_possibilities(PARTICIPATING(E, R), C_t)
         # create new candidates, remove unsupported ones, combine compatible ones

    # meta-check (optional): does a candidate contradict current reality?
    if candidate q in P is contradicted by C_t:
        re-evaluate participation of the experiences/relations that formed q

    # (e) Decide a technical action
    a <- decide_action(C_t, P, domain_constraints)

    # (f) Observe the actual outcome
    O_t <- observe_outcome(a)

    # (g) Feed outcome AND the process that led to it into next-cycle conditions
    update_conditions(K, E, R,
        outcome = O_t,
        process = ordered_record[C_t, active_paths, participation_trace, P, a, O_t])
        # change relation-formation / participation / possibility-construction conditions
        # do NOT delete experiences; participation may weaken and re-open later

    return a, O_t
```

---

## 6. Within-cycle re-evaluation (non-limiting embodiment)

The filed description also gives a non-limiting embodiment in which the above is evaluated more than once inside a single cycle while the current reality state is held fixed:

1. discover (or re-discover) currently valid relation paths;
2. re-evaluate the **current relation importance** — a per-cycle relational evaluation that is *not* a permanently fixed importance value. It may be expressed as a score, grade, rank, state, logical condition or path-priority state, and may depend on the current reality, the number/structure of active relation paths, mediators, convergence/divergence/support/conflict among paths, and the current participation configuration;
3. re-evaluate participation states from that evaluation.

Because a change in participation can activate paths that were not active in the previous pass (and deactivate others), the pass is repeated until the active-path set, the participation configuration and/or the possibility candidate set no longer change — or a stopping condition is met. The resulting **current convergence** is a provisional processing state sufficient to decide an action under the present reality. It is **not** a claim of absolute correctness or permanent judgment authority, and the next cycle's convergence need not equal this one (that is the link to the Spiral axis).

Path discovery and relation evaluation are mutually coupled inside the cycle; the description does not fix a graph-search method, a scoring formula, a numeric threshold, an iteration count or a stability-signature implementation.

---

## 7. Failure, weakening, re-opening and re-participation

Suppose relation candidate R1 is valid in the current reality, participates, and leads to possibility P1 and action A1. The actual outcome then contradicts the premise of P1 or the current validity of R1.

OASIS does **not** delete R1 as permanently wrong, nor keep it permanently active. Instead, the follow-up condition update changes the next cycle's relation-formation or participation conditions so that:

- R1's participation is **weakened or suspended**;
- other relation candidates R2 or possibilities P2 that were previously excluded can **re-open** and participate;
- if later reality C(t+n) satisfies R1's conditions again, or a new mediator experience or verification outcome arrives, R1 is **re-evaluated** and may become a candidate or participate again.

Consequences:

- Failure, error, contradiction or downturn is part of the relation process — not only success drives the spiral.
- No experience, relation or possibility candidate is ever fixed as permanent judgment authority.
- This is not monotone performance improvement; it is a mechanism for preserving the possibility of re-opening without permanent deletion.

---

## 8. Meta-check: contradiction between a possibility and current reality

An optional meta-check compares the state or relation premises assumed by a follow-up possibility candidate with the current reality state. A candidate is judged **contradicted** when, for example:

- a relation it requires is negated in current reality;
- a relation or state that excludes the possibility is observed;
- the candidate's premise is incompatible with the current state transition.

When a contradiction is judged, the current judgment participation of the experiences or relations that took part in forming that candidate is re-evaluated. The check itself may be implemented through domain rules, logical conditions, models, constraint checks or a combination.

The design principle: when the actual outcome contradicts a prediction, the system does not bend reality to the prediction — it re-evaluates the possibility and the relation/participation configuration that produced it.

---

## 9. Open-ended candidates and structural scalability

### 9.1 New experiences are not discarded for lacking relations

A new reality state or experience E(new) that cannot yet be related to existing experiences need not be thrown away as impossible. The system acts under the current observation and the applicable technical boundary, and records the actual outcome into E(new)'s relation process. In a later cycle, if E(new) forms a state-transition relation with E1 and an action–outcome relation with E2, then combinations such as E1+E(new), E2+E(new) or E1+E2+E(new) can produce composite possibilities Q(new) that did not exist in earlier cycles. That is **structural scalability**: a change in the range of relations and possibilities that can be formed — not a claim that more experience always means higher accuracy.

### 9.2 Open-ended creation, removal and combination of candidates

When current reality is not adequately explained by existing experience and participation, when expected and actual outcomes disagree, when conflicting relations are observed simultaneously, or when new internal/external information enters, the system can **create new relation candidates** instead of only re-scoring stored ones. Grounds may include: unexplained outcomes, residuals of a state transition, relation conflicts, new inputs, external information, or the results of exploration.

A newly created candidate does **not** automatically participate or become true. Its participation is re-evaluated against current reality, source, time, validity, conflict with other relations, follow-up verification and actual outcomes. OASIS does not claim to discover hidden relations that leave no observable clue at all; auxiliary exploration (random, uncertainty-guided, external queries) may be used, but no specific exploration policy is a required part of the architecture.

### 9.3 External network information (non-limiting embodiment)

Information acquired from the internet or an external network is treated as **candidate** experience / relation / reality information, not as an automatically confirmed fact. Its participation is re-evaluated by relation to current reality, time of the information, source, validity and verification status, and later outcomes. If external information complements an existing experience and forms a new event–outcome relation with another, composite possibilities may be formed that internal experience alone could not produce; if it is outdated, contradicts other sources, or is negated by later reality, its participation may be lowered or moved to non-participating. Success, failure, delay and conflicting information about the external retrieval are also reflected in the relation process.

### 9.4 Same experience set, different relation process

Suppose two processing histories H1 and H2 preserve the *same* experiences E1, E2, E3 and the same individual outcomes, but differ in participation order, mediators, action–outcome links, or how relations were created, weakened and re-formed. When the same new reality F is then given to both, the relation-process layer can activate different paths, the participation layer can admit different experiences or relations, and the resulting possibility sets can differ. If the relation-process information is cloned identically, the difference disappears. Relation process is therefore state information used for transitions — not explanatory metadata.

---

## 10. The domain-independent adapter interface

OASIS keeps one **common state-transition core** and connects it to technical environments through a **domain interface**:

```
Domain reality input  →  [ Domain Interface (200) ]  →  Common State-Transition Core (100–190)  →  [ Domain Interface (200) ]  →  Domain technical output
```

The interface does three things:

1. **Map** domain-specific reality information into the state / event / action / outcome representation the common core processes.
2. **Connect** the core's decision (an action or an admissible action range) to the domain's technical control output.
3. Optionally bridge network communication, search interfaces, remote data or external information sources, converting external documents, messages, state information, events or results into reality states, events, candidate experiences or candidate relations.

| Technical environment | Reality input (examples) | Technical output (examples) |
|-----------------------|--------------------------|-----------------------------|
| Vehicle / mobile body | vehicle, road, objects, road surface, sensor state | braking, steering, acceleration, admissible action range |
| Robot | workspace, target objects, sensors, task progress | move, grasp, stop, re-plan |
| Manufacturing / industrial equipment | process, equipment, failure signs, quality state | change operating condition, stop, isolate, inspect |
| Logistics | inventory, route, facilities, orders, transport state | reroute, allocate, hold, relocate |
| Network / information system | events, traffic, resources, failure state | routing, resource allocation, access control, recovery |

Application scalability across environments is distinct from the six internal axes: as long as the common state-transition principle is preserved, only the domain's input representation and technical output need to be mapped.

---

## 11. Data representation embodiments

The architecture does not fix one data structure. Common embodiments:

- **Experience record** — identifier, state features, time/order, action, outcome, source, and references to relation processes.
- **Relation-process record** — relation identifier, source and target experience, relation kind, direction, validity interval, mediator experience, prior state, next state, action reference, outcome reference, current validity state, required current relation, excluded current relation (and equivalents).
- **Event log** — raw events kept in order, from which relation processes can be reconstructed.
- **Graph** — experiences, states, actions and outcomes as nodes; relation processes as edges or paths.
- **Vector + structural metadata** — similarity is used only for candidate search; structural conditions (role, order, relation kind, outcome) verify the current relation and participation.
- **Hybrid** — raw log as the origin, with graph/vector/index structures derived from it.

These field names are illustrative; equivalent structural representations may replace them.

---

## 12. Worked conceptual example: a vehicle scenario

**Stored experiences**
- **E1**: a large vehicle occluded the side view.
- **E2**: a pedestrian emerged from the occluded area.
- Relation process E1 → E2 with, e.g., kind = occlusion-to-emergence, prior state = occluded, next state = emergence, action = deceleration, outcome = object emerged, required current relation = current occlusion.
- **E3**: after hard braking, the risk from a following vehicle increased.

**Current reality C(t)**: a bus occludes the side view and a following vehicle is close.

1. E1 directly relates to the current reality → E1 participates.
2. Through the stored E1–E2 relation process, E2 becomes a **candidate**; the current validity condition is checked (is the occlusion present? is the emergence relation applicable?).
3. The current rear-vehicle state is checked against E3's relation process → E3 may participate.
4. From the participation configuration {E1, E2, E3}, possibilities are reconstructed, e.g.: "no pedestrian emerges", "a pedestrian emerges from the occluded area", "hard braking raises rear-vehicle risk", and a composite situation "deceleration can secure both front and rear margin".
5. The system decides braking or speed control from these possibilities and the current state.
6. If the actual outcome is "no pedestrian emerged" and "the rear vehicle changed lanes", that outcome **and the process that led to it** are admitted as new experience.
7. In a later similar reality, E1, E2 and E3 may still all be stored — but their participation conditions and the resulting possibility set need not be the same.

---

## 13. Boundaries of this document

This document intentionally does **not** describe:

- core implementation source code;
- implementation-level specifics — exact scoring functions and their parameters, numeric thresholds, update rates, scheduling rules, or the internal mechanisms of improvements made after the filing date;
- the claim-by-claim text of the pending application;
- any filing identifiers or personal details of the applicant.

See [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md) for the patent notice, the public/private scope table and the license boundary (**no patent license is granted**).

Validation numbers and their honest limits are summarised in [BENCHMARK_SUMMARY.md](BENCHMARK_SUMMARY.md).

---

## 14. 한국어 핵심 요약

**한 문장 정의.** OASIS는 매 판단주기마다 지금 변화한 현실을 기준으로 삼아, 경험이 어떤 **관계과정**을 거쳐 형성되었는지에 따라 현재 판단에 참여할 경험과 관계를 전이시키고, 그 **참여구성**에서 후속 **가능성 후보들의 조합**을 다시 구성해 기술적 행동을 정하며, 실제로 나타난 결과와 거기에 이른 과정을 다음 주기의 형성조건에 반영함으로써 판단공간 자체를 계속 바꾸고 넓혀 가는 도메인 비종속형 적응 의사결정 구조입니다.

**6축 구조.** `흐름(Flow) → 관계과정(Relation Process) → 참여상태(Participation State) → 가능성 재구성(Possibility Reconstruction) → 나선(Spiral) → 구조적 확장성(Structural Scalability)`.

1. **흐름** — 매 판단주기는 변화한 현재 현실을 기준 입력으로 삼고, 이전 참여상태를 자동 승계하지 않습니다.
2. **관계과정** — 관계의 존재 여부가 아니라 시간적 선후, 상태전이, 행동-결과 연결, 매개경험, 생성·약화·재형성의 과정이 참여상태 전이의 입력이 됩니다.
3. **참여상태** — `경험 존재상태`, `관계 존재상태`, `현재 판단참여 상태(비참여 / 후보 / 참여)`를 논리적으로 구별합니다. 관계경로가 발견되었다는 사실만으로 참여하지 않으며, 현재 유효조건이 확인될 때만 참여로 전이합니다.
4. **가능성 재구성** — 참여구성이 바뀌면 기존 후보의 점수만 바꾸는 것이 아니라 후보의 생성·제거·결합으로 후보집합 자체가 재구성됩니다.
5. **나선** — 실제 결과와 그 결과에 이르는 관계과정이 다음 주기의 관계형성·참여·가능성 구성조건을 변경합니다. 이전 상태로의 복귀는 필수가 아니며, 실패와 예상 밖의 결과도 다음 판단공간을 바꿉니다.
6. **구조적 확장성** — 신규 경험·관계가 나중에 기존 경험과 관계를 형성하면 이전에 없던 관계조합과 복합 가능성이 형성될 수 있습니다. 이는 경험 증가에 따른 성능 단조 향상을 의미하지 않습니다.

**3상태 분리 모델.** 경험은 저장되어 있어도 현재 판단에 참여하지 않을 수 있습니다. 비참여 경험도 다른 경험을 매개로 관계가 성립하고 현재 유효조건이 확인되면 후보가 되고 재참여할 수 있습니다. 참여상태는 3상태 기계, 입력집합 포함/제외, 처리경로 전달/차단, 게이팅 등으로 구현할 수 있습니다.

**판단 사이클 (a)~(g).** (a) 현실상태 획득 → (b) 경험·관계과정 관리(3상태 분리) → (c) 관계과정 기반 참여상태 전이 → (d) 가능성 후보의 생성·제거·결합 → (e) 행동·제어출력 결정 → (f) 실제 결과 획득 → (g) 결과와 과정을 후속 경험·관계과정으로 반영해 다음 주기 형성조건 변경.

**실패·약화·재개방·재참여.** 결과가 관계나 가능성의 전제를 부정하면 경험을 영구 삭제하지 않고 다음 주기의 관계형성·참여조건을 바꾸어 해당 관계의 참여를 약화·중지시키며, 이전에 배제되었던 다른 관계·가능성을 다시 열 수 있습니다. 이후 현실이 다시 변하면 기존 관계를 재평가해 재참여시킬 수 있습니다.

**메타검사.** 후속 가능성 후보가 전제하는 관계·상태가 현재 현실과 모순된다고 판정되면(필수 관계의 부정, 배제 관계·상태의 관측, 전제와 현재 상태전이의 양립 불가), 그 가능성을 형성한 경험·관계의 현재 판단 참여상태를 재평가합니다.

**주기 내 재평가(비한정 실시형태).** 하나의 판단주기 안에서 현재 현실을 고정한 채 관계경로 발견 → 현재적 관계중요도(영구 중요도가 아닌 해당 주기 한정 관계평가) 재구성 → 참여상태 재평가를 활성 경로·참여구성·가능성 후보집합이 더 이상 변하지 않을 때까지 반복할 수 있습니다. 이 '현재적 수렴'은 절대적 정답이 아니라 행동결정을 위한 잠정적 처리상태입니다.

**도메인 비종속 어댑터.** `도메인 현실 입력 → 도메인 인터페이스 → OASIS 공통 상태전이부 → 도메인 인터페이스 → 도메인 기술 출력` 구조로, 차량·로봇·제조설비·물류·네트워크/정보시스템 등에 같은 공통 원리를 연결합니다.

**공개 경계.** 본 문서는 특허 출원 명세서에 개시된 개념 수준의 구조와 이미 공개된 실증 요약만 담고 있으며, 구현 세부(구체 산식·수치·출원 후 개량 내부 구조)는 공개하지 않습니다. 특허 실시권은 부여되지 않습니다. → [PATENT_AND_LICENSE.md](PATENT_AND_LICENSE.md)
