# OASIS — Patent and License Notice

> **Short version:** OASIS is **patent pending** (Republic of Korea, filed **2026-09-04**). Concepts and validation results are shared for research, reading and evaluation. **No patent license is granted.** Commercial use requires prior written permission.

**Contents**
1. Patent status
2. License boundary — No Patent License Granted
3. Disclosure scope: public vs. not public
4. What you may do without asking
5. Collaboration and licensing contact
6. Disclaimer
7. 한국어 요약

---

## 1. Patent status

- **Title (as filed):**
  - Korean: 관계과정 기반 판단참여 및 가능성 재구성을 수행하는 도메인 비종속형 적응 의사결정 시스템 및 방법
  - English: *Domain-Independent Adaptive Decision-Making System and Method for Relation-Process-Based Participation and Possibility Reconfiguration*
- **Filing:** a national patent application was filed directly in the **Republic of Korea on 2026-09-04** (priority date 2026-09-04). The application is **pending** — “Patent Pending”.
- **Not published here:** the application number, the applicant and inventor personal details and addresses, the filing particulars, and the claim-by-claim text of the application. Those are intentionally omitted from this repository.
- Any foreign filing (e.g., PCT) strategy is not disclosed and is subject to separate decisions.
- This document is a public notice, not a legal opinion. Whether and how any particular use falls within the pending or granted claims is a legal question for the user's own counsel.

---

## 2. License boundary — No Patent License Granted

- The documents in this repository — architecture description, benchmark summary, paper summary, README content and the reproduction package — are made available **for research, reading, teaching, and evaluation / review purposes only**.
- **NO PATENT LICENSE IS GRANTED**, expressly, by implication, by estoppel or otherwise, to make, use, offer for sale, sell, import or otherwise commercially practise the OASIS technology described in the pending application.
- **Commercial use — including product development, commercial pilots or deployments, and commercial licensing — requires prior written permission** from the rights holder.
- This repository is **not released under an open-source licence that would automatically grant patent rights** (such as a permissive licence containing an express patent grant). All patent rights are reserved.
- Publishing the architecture description and the validation results is **not** a waiver, abandonment, dedication to the public or exhaustion of any patent right.
- If a licence is later granted, it will be stated in a separate written agreement; nothing in an Issue reply, README or document shall be read as such a grant.

---

## 3. Disclosure scope: public vs. not public

| Area | Public in this release? | Note |
|------|:-----------------------:|------|
| Six-axis architecture, three-state separation model, judgment cycle (a)–(g) | ✅ Yes | Conceptual description of the filed application |
| Conceptual-level pseudocode and domain-independent adapter interface | ✅ Yes | Domain-independent, no specific algorithm or numeric value |
| Conceptual application domains (vehicle, robot, manufacturing equipment, logistics, network/information system) | ✅ Yes | Generic examples |
| Experience / relation-process record representations | ✅ Yes | Illustrative field structures; equivalents allowed |
| Validation results, preserved failures, domain-level result table, per-run tables in the reproduction package | ✅ Yes | Synthetic and public-data scope only |
| Patent-pending status and filing date (2026-09-04) | ✅ Yes | No application number or personal details |
| Claim-by-claim text of the pending application | ❌ No | Only a conceptual summary is public |
| Core implementation source code | ❌ No | Held pending confirmation of patent protection |
| Implementation-level specifics: exact scoring functions and their parameters, numeric thresholds, update rates, scheduling rules | ❌ No | Withheld pending confirmation of patent protection |
| Internal mechanisms of improvements made after the filing date (post-filing development versions) | ❌ No | Outside the scope of the filed description |
| Applicant / inventor personal details, addresses and filing identifiers | ❌ No | Never published in this repository |

**비공개 범위 안내 (한 줄).** 구현 수준의 세부 — 구체적인 산식과 그 모수, 수치 임계값, 갱신·스케줄 규칙, 출원일 이후 개량된 내부 메커니즘 — 는 특허 보호 확인 전까지 비공개로 유지합니다.

---

## 4. What you may do without asking

- Read the documents and cite or briefly quote them with attribution to **Junseop Cho / OASIS** and a link to this repository.
- Discuss the architecture and the results in academic work, reviews, seminars or issue threads.
- Run the materials in `repro-package/` for evaluation and review.
- Open a GitHub Issue for questions, domain proposals or collaboration.
- Contact the author for research or academic collaboration, or to ask about a licence.

---

## 5. Collaboration and licensing contact

- **Email:** khai0330@gmail.com (Junseop Cho) — research / academic collaboration, evaluation, and licensing inquiries.
- **GitHub Issues:** please use the issue templates in this repository (collaboration, domain proposal, question).

---

## 6. Disclaimer

- This notice is **not legal advice**.
- The validation results are within synthetic and public-data scope and are **not** field validation; no warranty of fitness, accuracy or safety is given.
- Nothing in this document grants any licence or right other than reading and evaluating the materials as described above.

---

## 7. 한국어 요약

- **특허 상태:** OASIS는 대한민국에 **2026-09-04** 직접 특허출원한 **출원 중(Patent Pending)** 기술입니다. 출원번호·출원인·발명자 개인정보·청구범위 원문은 공개하지 않습니다.
- **라이선스 경계 — 특허 실시권 미부여(No Patent License Granted):** 이 저장소의 문서(아키텍처 설명, 벤치마크 요약, 논문 요약, 재현 패키지)는 **연구·열람·교육·평가/리뷰 목적**으로만 공개됩니다. 특허 실시권은 명시적·묵시적으로 부여되지 않으며, 특허 실시권을 자동으로 부여하는 오픈소스 라이선스를 적용하지 않습니다. 모든 특허권은 유보됩니다.
- **상업적 이용**(제품 개발, 상용 파일럿·배포, 상용 라이선스)은 **사전 서면 허가**가 필요합니다.
- **공개 범위:** 6축 구조, 3상태 분리 모델, 판단 사이클 (a)~(g), 개념 수준 의사코드, 도메인 비종속 어댑터, 개념적 적용 도메인 예시, 경험·관계과정 레코드 표현, 검증 수치와 보존된 실패, 출원일(2026-09-04) 고지 → 공개. 청구항 원문, 코어 구현 코드, 구현 수준의 구체 산식·모수·수치 임계값·갱신·스케줄 규칙, 출원 후 개량의 내부 메커니즘, 출원인 개인정보 → 비공개.
- **문의:** 연구·학술 협업 및 라이선스 문의는 **khai0330@gmail.com** 또는 GitHub Issues.
- **면책:** 본 문서는 법률 자문이 아니며, 검증 결과는 합성·공개 자료 범위로 현장 검증이 아닙니다.
