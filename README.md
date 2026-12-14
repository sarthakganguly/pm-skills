# PM Skills: Product-First PRD Engineering

> **Product-first PRD skill: from customer problem and outcomes to engineering- and QA-ready specs.**  
> Built for [Claude Code](https://claude.ai/code), [Cursor](https://cursor.com), [Codex](https://github.com/openai/codex), [OpenCode](https://github.com/opencode-ai), [Google Antigravity](https://deepmind.google), and all coding assistants supporting the open [Agent Skills standard](https://skills.sh).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Skills: Agent-Skills](https://img.shields.io/badge/Skills-Open%20Standard-success.svg)](https://skills.sh)

---

## Why PM Skills?

Most AI-generated Product Requirement Documents (PRDs) fail both product and engineering reviews because they:
1. **Jump straight to solutions** without customer problem framing, evidence, or measurable outcomes with baselines.
2. **Rely on vague adjectives** (*"fast"*, *"seamless"*, *"graceful"*, *"robust"*) instead of deterministic rules and quantified SLAs.
3. **Omit edge cases and lifecycle states**, causing race conditions and webhook callback mismatches in production.
4. **Generate unverified regulatory boilerplate** instead of mapping primary statutory mandates to concrete system behaviors.
5. **Leave requirements at document level**, requiring hours of manual translation into QA matrices and Jira or GitLab sprint backlogs.

**`pm-skills` eliminates this gap.** Product thinking comes first and engineering rigour follows: PRDs start from customer problem, `EID-xxx` evidence, measurable metrics with instrumentation, Marty Cagan's four big risks, and Shape Up appetite—then enforce deterministic business rules, explicit state machines, verified compliance mapping, a 5-category QA matrix, and vertical INVEST user stories.

---

## Core Capabilities

```text
  DISCOVER            PRODUCT FRAME        SPECIFY & VERIFY       DECOMPOSE            TOOL GATE
 ┌──────────┐       ┌───────────────┐     ┌────────────────┐     ┌──────────────┐     ┌───────────┐
 │ Problem, │ ────▶ │ Evidence,     │ ──▶ │ Rules, States, │ ──▶ │   INVEST     │ ──▶ │Jira/GitLab│
 │ Tiers &  │       │ Metrics,      │     │ Compliance &   │     │User Stories  │     │Companion  │
 │ Outcomes │       │ 4 Big Risks   │     │ 5-Axis QA      │     │(Gherkin ACs) │     │Backlogs   │
 └──────────┘       └───────────────┘     └────────────────┘     └──────────────┘     └───────────┘
```

### 1. Product-First PRD Structure (15 Named Sections)
Sections are referenced by name (never brittle section numbers) and scaled by tier:
* **Document Control** (owners, RACI stakeholders/approvers, research/design links)
* **Problem & Opportunity** (customer-first problem statement, segment & JTBD, `EID-xxx` evidence table, why now, current workarounds)
* **Outcomes & Success Metrics** (North-star/Primary/Guardrail/Leading metrics with Baseline, Target, By when, plus analytics instrumentation plan and optional experiment design)
* **Product Risks & Solution Approach** (Four-Risks table, ≥ 2 solution options including "do nothing", Shape Up appetite/no-gos/rabbit holes, scope boundaries)
* **User Experience** (happy & failure journeys, wireframe links, microcopy, WCAG 2.2 AA accessibility, localisation)
* **Personas, System Actors & Permissions** (RBAC matrix, PII visibility, Maker-Checker)
* **Functional Requirements & Deterministic Rules** (`REQ-xxx` with priority, ISO/IEC/IEEE 29148 `Rationale`, `Traces to`, validation, error handling)
* **State Machine & Flow** (Mermaid diagram + transition table, timeouts, retries, reconciliation)
* **Compliance & Regulatory Requirements** (pluggable domain baseline mapped to system behaviors)
* **Non-Functional Requirements & SLAs** (concrete numerical thresholds)
* **QA Test Matrix** (5-category coverage)
* **Launch & Rollout** (feature flags, canary, kill-switch, and go-to-market readiness checklist with owners & dates)
* **Agile User Story Decomposition** (`Story Traceability Table`, vertical INVEST stories, optional Tool Gate)
* **Open Questions & Assumptions Log** (single consolidated tracker with category, impact, owner, due date, status)
* **Appendix: Engineering Detail** *(optional, Tech Lead-owned)* (API contracts, data models, integer/decimal monetary precision)

### 2. Tiered Complexity Sizing
Not every feature needs every section. The skill assesses complexity up front:

| Tier | Signal | Sections Included |
| :--- | :--- | :--- |
| **Lightweight** | ≤ 3 requirements, single system, no multi-state lifecycle, no regulatory overlay | **Document Control**, **Problem & Opportunity** (short), **Outcomes & Success Metrics**, **Functional Requirements & Deterministic Rules**, **Non-Functional Requirements & SLAs**, **QA Test Matrix** (minimum), **Open Questions & Assumptions Log** |
| **Standard** | 4–24 requirements, or a state lifecycle, or ≤ 3 systems | All sections except **Compliance & Regulatory Requirements** and **Appendix: Engineering Detail**, unless requested |
| **Comprehensive** | ≥ 25 requirements, *or any* of: money movement, PII, regulated domain, multi-system integration | All sections (**Appendix: Engineering Detail** optional / when requested) |

### 3. Bidirectional Traceability (ISO/IEC/IEEE 29148)
Every requirement traces backward to customer evidence and forward to tests and stories:
* **`EID-xxx`**: Customer research, funnel analytics, support tickets, or cohort evidence with strength rating.
* **`REQ-xxx`**: Atomic functional requirements with `Rationale` and `Traces to` (`EID-xxx` / metric).
* **`NFR-xxx` & `SEC-xxx`**: Concrete numerical SLAs and mapped statutory controls.
* **`QA-xxx`**: Explicit test cases across Positive, Negative, Boundary, Concurrency/Idempotency, and Security/Compliance.
* **`US-xxx`**: Sprint-ready vertical Agile User Stories with Gherkin acceptance criteria.

### 4. Pluggable Compliance Baselines (Primary-Source Verified)
Includes a primary-source-linked Indian Fintech compliance baseline (`references/compliance-indian-fintech.md`) covering:
* **RBI Digital Lending Directions (2025):** Direct disbursal/repayment (para 9), KFS (para 8), minimum 1-day cooling-off (para 10), LSP data restrictions.
* **RBI Payment Aggregator Directions (2025):** PA-O, PA-P, PA-CB categorisation (para 4), escrow discipline, merchant CDD.
* **Payment Data Localisation & CoFT:** RBI 2018 storage directive & FAQ 5 (24-hour / 1-business-day foreign processing deletion & India return), Card-on-File Tokenisation circulars.
* **RBI Account Aggregator (2025), IT Governance (2023), & FREE-AI Committee Report (2025):** Structured discovery prompts for consent, governance, and AI/ML features.
* **NPCI UPI AutoPay (UPI Consolidated Circular):** Clause 14.8 mandatory 24-hour pre-debit notification & clause 14.10 exemptions (FASTag, UPI LITE auto top-up, NCMC).
* **DPDP Act (2023) & DPDP Rules (2025):** Phased 18-month commencement, itemised notice, Consent Manager, breach notification.
* **CERT-In (2022) & UIDAI ADV (Circular 14 of 2025):** 6-hour incident reporting, NIC/NPL NTP sync, **180-day** log retention in India; FIPS 140-2 Level 3+ HSM and GCC/ADV-as-a-service SOC 2 Type II rules.
* **SEBI CSCRF (2024) & RBI Commercial Banks KYC Directions (2025):** 5-year record retention (para 50).

### 5. Worked Example & Evaluation Suite
* **Worked Example:** See [examples/example-prd-upi-autopay.md](./examples/example-prd-upi-autopay.md) for a complete Comprehensive-tier PRD demonstrating all sections, Mermaid state diagrams, compliance citations, 5-category QA matrix, and vertical stories.
* **Evals:** See [evals/README.md](./evals/README.md) and [evals/evals.json](./evals/evals.json) for Comprehensive, Lightweight, and Audit-mode test prompts and expectations.

---

## Installation via CLI

Install using the open `skills` CLI directly into your AI coding assistant:

```bash
# Install all skills in this package
npx skills add sarthakganguly/pm-skills

# Install only prd-engineering
npx skills add sarthakganguly/pm-skills --skill prd-engineering

# Install globally across all projects
npx skills add sarthakganguly/pm-skills -g

# Update to the latest version
npx skills update prd-engineering
```

---

## Directory Structure & Architecture

```text
pm-skills/
├── CHANGELOG.md                                   # Version history (v2.0.0 product-first upgrade)
├── LICENSE                                        # MIT Open Source License
├── package.json                                   # npm & Agent Skills metadata
├── plugin.json                                    # Plugin manifest
├── README.md                                      # Documentation & capability reference
├── evals/
│   ├── README.md                                  # How to run skill evaluations
│   ├── evals.json                                 # Comprehensive, Lightweight & Audit-mode evals
│   └── files/
│       └── flawed-prd.md                          # Seeded-defect fixture for audit eval
├── examples/
│   └── example-prd-upi-autopay.md                 # Worked Comprehensive-tier PRD example
└── skills/
    └── prd-engineering/
        ├── SKILL.md                               # Main skill instructions & execution workflow
        └── references/                            # Portable reference modules (loaded on demand)
            ├── compliance-indian-fintech.md       # Statutory baseline with primary sources
            ├── product-discovery-guide.md         # Problem statements, evidence, metrics, 4 risks
            ├── qa-matrix-guide.md                 # 5-category test matrix & edge case catalog
            └── story-decomposition-guide.md       # INVEST vertical slicing, Tool Gate, DoD
```

---

## Example Invocations

* *"Draft a comprehensive PRD for UPI AutoPay EMI repayment in our lending app. Use best-practice assumptions."*
* *"Write a lightweight spec for letting users choose email vs SMS for login alerts."*
* *"Audit this draft PRD for missing evidence, unmeasured metrics, state gaps, and Indian fintech compliance holes."*
* *"Create a Standard PRD for checkout dynamic UPI QR with Jira Cloud story decomposition."*

---

## Contributing

Contributions, domain extensions (e.g., US Healthcare/HIPAA compliance modules, EU MiCA modules), and improvements are welcome! Please open an issue or pull request.

---

## License

MIT © [Sarthak Ganguly](https://github.com/sarthakganguly)
