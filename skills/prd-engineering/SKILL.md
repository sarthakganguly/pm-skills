---
name: prd-engineering
description: >-
  Produces product-first PRDs that start from customer problem, evidence and measurable
  outcomes, then make them engineering- and QA-ready (deterministic rules, state machines,
  compliance mapping, test matrix, INVEST stories). Use when writing or reviewing a PRD,
  product spec, feature brief, one-pager, or PRD/functional spec; turning an idea or epic
  into requirements, user stories and acceptance criteria; or auditing a PRD for missing
  evidence, metrics, edge cases, compliance or test coverage.
---

# PRD Engineering

## Overview

Product thinking comes first and engineering rigour follows. This skill produces Product Requirement Documents grounded in customer problems, verifiable evidence, and measurable outcomes — then turns them into deterministic, testable specifications with explicit state machines, scoped compliance mapping, and vertical user stories.

The quality bar: a stakeholder can say why we are building this and how we will know it worked; engineering and QA reach the same interpretation of every requirement without follow-up clarification meetings.

See a complete worked example: [UPI AutoPay EMI Repayment PRD](../../examples/example-prd-upi-autopay.md).

## When to Use

- Creating a new PRD, feature brief, one-pager, or functional specification document
- Translating a product idea, customer problem, or epic into a product- and engineering-ready spec
- Auditing an existing PRD for missing evidence, unmeasured metrics, edge cases, state gaps, compliance holes, or QA coverage
- Upgrading a lightweight spec into a full PRD for a regulated or complex feature

**When NOT to use:**

- Single-line bug fixes, config changes, or typo corrections
- The feature already has a complete spec and only needs engineering task breakdown → use `planning-and-task-breakdown`
- The user's intent is still ambiguous and needs extraction before any spec work → use `interview-me` first
- The task is a lightweight spike or throwaway prototype where a full PRD is overhead
- A Technical Design Document (TDD) or Architecture Decision Record (ADR) is what's actually needed → use `documentation-and-adrs`

## The Process

### Phase 0: Scope & Complexity Assessment

Before writing anything, determine the PRD tier. Not every feature needs every section.

| Tier | Signal | Sections |
| :--- | :--- | :--- |
| **Lightweight** | ≤ 3 requirements, single system, no multi-state lifecycle, no regulatory overlay | **Document Control**, **Problem & Opportunity** (short), **Outcomes & Success Metrics**, **Functional Requirements & Deterministic Rules**, **Non-Functional Requirements & SLAs**, **QA Test Matrix** (minimum), **Open Questions & Assumptions Log** |
| **Standard** | 4–24 requirements, or a state lifecycle, or ≤ 3 systems | All sections except **Compliance & Regulatory Requirements** and **Appendix: Engineering Detail**, unless requested |
| **Comprehensive** | ≥ 25 requirements, *or any* of: money movement, PII, regulated domain, multi-system integration | All sections (**Appendix: Engineering Detail** optional / when requested) |

State the tier explicitly at the start of the PRD and justify it. If the user disagrees, adjust.

### Phase 1: Discovery & Scoping

Evaluate the user's input for completeness. Two modes:

**Interactive Mode (default when input is high-level):**

Before batching questions, form a hypothesis about what the user needs (borrow the `interview-me` discipline). Ask focused clarifying questions one or two at a time, starting with product discovery before technical detail:

1. **Customer problem & segment:** Who is the target customer, what job are they trying to do, and what workaround do they use today?
2. **Evidence:** What data, user research, support tickets, or funnel drop-off shows this problem is real and worth solving?
3. **Outcome metric & baseline:** Which metric moves if this succeeds, what is its current baseline, target, and target date (`By when`)?
4. **Why now:** What business driver, market shift, or regulatory trigger creates urgency, and what is the cost of delay?
5. **Core flow & failure modes:** What happens during partial failures, timeouts, concurrent requests, or retries? What are terminal vs. non-terminal states?
6. **Regulatory domain:** What compliance regime applies? (e.g., Indian Fintech, US Healthcare/HIPAA, EU/GDPR, none). Don't assume — ask.
7. **Scale & SLA targets:** Are there specific throughput (TPS/RPM), latency (p95/p99), availability, or disaster recovery constraints?
8. **Technical depth:** Should this PRD include **Appendix: Engineering Detail** (API schemas / data models), or will those live in a separate TDD?
9. **Story Decomposition & Tool Gate (Optional):** Ask which output mode is preferred:
   - **Mode A (PRD Only):** Pure requirement specification without story decomposition.
   - **Mode B (Standard Stories):** Include the **Agile User Story Decomposition** section with clean, tool-agnostic INVEST user stories in Markdown.
   - **Mode C (With Tool Gate):** Include **Agile User Story Decomposition** AND generate a companion backlog file (`docs/backlog-[tool].md`):
     - **Jira:** Ask **Jira Cloud** (Markdown) vs. **Jira Data Center** (Wiki Markup), Parent Epic, Components, Labels, and optional CSV (`docs/backlog-jira.csv`).
     - **GitLab:** Ask Region label (`region::`), confirm Workflow Status (`workflow::grooming`, `triage::pending`), Work Item Type (`type::enhancement` / `type::customisation`), and Parent Group Epic. Embed GitLab Quick Actions (`/label`, `/epic`, `/weight`).
     - **Other Tool (Linear, GitHub, etc.):** Ask for specific tags, labels, or milestone metadata.
10. **Definition of Done (DoD) Checklist (Optional):** Ask if the user wants a DoD checklist. If yes, **show the proposed baseline DoD checklist first for review/customization** before embedding:
   - Standard quality gates: unit test coverage threshold, integration test pass, telemetry/trace IDs emitted, zero PII in logs, feature flag verified off/on.
   - Explicitly ask: *"Here is the proposed Definition of Done checklist. Would you like to keep these, customize them, or omit DoD?"*

Stop when you can predict the user's answer to the next question you would ask. If after 6 questions you still can't, step back and ask whether something foundational is missing.

**Fast-Track Mode (when the user says "use best-practice assumptions" or provides detailed input):**

Proceed directly to generating the PRD. Any missing problem context, evidence, or metric baseline becomes an entry in **Open Questions & Assumptions Log** with `Impact if wrong = High`. Never fabricate evidence or baselines.

### Phase 2: PRD Generation

Use requirement IDs (`EID-xxx`, `REQ-xxx`, `NFR-xxx`, `SEC-xxx`, `QA-xxx`, `US-xxx`) for bidirectional traceability. Every requirement must be atomic, unambiguous, verifiable, and free of vague adjectives ("fast", "seamless", "robust", "user-friendly"). Include the sections required for the chosen tier in this exact order:

#### Document Control

- **Metadata:** Version, Status (Draft / In Review / Approved), Target Release, Author, Product Owner, Design Lead, Tech Lead, QA Lead, Compliance Sign-off (if applicable), PRD Tier (Lightweight / Standard / Comprehensive)
- **Stakeholders & Approvers:** Simple RACI table (`Role / Name | R / A / C / I | Sign-off Status`)
- **Links:** Discovery research, designs/wireframes, analytics dashboard

#### Problem & Opportunity *(Required in every tier; keep short in Lightweight)*

See [Product Discovery Guide](./references/product-discovery-guide.md) for examples, evidence ratings, and the PR/FAQ headline test.

- **Problem Statement:** Written from the customer's point of view, not as a missing feature
- **Target Customer & Job-to-be-Done:** Who experiences the problem and what outcome they are trying to achieve
- **Evidence Table:**

| ID | Evidence (quote, data point, support tickets, funnel drop-off) | Source / Link | Date | Strength |
| :--- | :--- | :--- | :--- | :--- |

*(Strength: `Strong` / `Medium` / `Anecdotal`. If evidence is missing, log a High-impact entry in **Open Questions & Assumptions Log** — never invent data.)*

- **Why Now:** Business driver, market or regulatory trigger, and cost of delay
- **Current Alternatives & Workarounds:** How customers solve this today

#### Outcomes & Success Metrics *(Required in every tier)*

| Metric | Type | Baseline | Target | By When | Data Source / Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |

- **Type:** `North-star` / `Primary` / `Guardrail` / `Leading indicator`
- A metric with no baseline must state `"Baseline unknown; measure before launch"` and get a High-impact entry in **Open Questions & Assumptions Log**.
- **Instrumentation Plan:** Analytics events and properties needed to measure every metric (`event_name`, trigger, key properties). A PRD whose metrics cannot be measured fails self-audit.
- **Experiment Design *(Optional)*:** Hypothesis, control vs. variant, sample size or duration, and decision rule.

#### Product Risks & Solution Approach *(Standard + Comprehensive tiers)*

- **Four-Risks Table (Marty Cagan):**

| Risk | Key Assumption | Evidence So Far | Confidence (H/M/L) | Discovery Test to Reduce It | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Value | | | | | |
| Usability | | | | | |
| Feasibility | | | | | |
| Business viability | | | | | |

- **Solution Options Considered:** At least 2 options (including "do nothing"), with a one-line reason why the chosen option won
- **Appetite, No-Gos & Rabbit Holes (Shape Up):** Fixed time budget, explicit no-gos, and known traps to avoid
- **Scope Boundaries:** Explicit **In-Scope (P0 / P1)** vs. **Out-of-Scope (Non-Goals)**

#### User Experience *(Standard + Comprehensive tiers)*

- **Key User Journeys:** Happy path and main failure paths from the user's point of view
- **Designs & Wireframes:** Links to Figma/prototypes (or open question if pending)
- **Content & Microcopy Rules:** Required disclosures, error copy tone, consent wording
- **Accessibility Target:** **WCAG 2.2 AA** across web and mobile flows
- **Localisation Needs:** Supported languages, scripts, currency/date formats

#### Personas, System Actors & Permissions *(Standard + Comprehensive tiers)*

- Define human actors (End User, Admin, Support Agent, Compliance Officer) and system actors (Upstream APIs, Webhook Listeners, Schedulers)
- **Permission Matrix:** Create / View / Edit / Approve / Delete / Export per entity, with PII visibility levels
- For regulated products: Maker-Checker workflows where required

#### Functional Requirements & Deterministic Rules

Group by module or epic. For each requirement:

- **Requirement ID & Priority:** `REQ-101 [P0 — Must Have]`
- **Rationale:** Why this requirement exists (ISO/IEC/IEEE 29148)
- **Traces to:** The `EID-xxx` and/or outcome metric it serves (an untraced requirement flags scope creep)
- **Deterministic Business Logic:** Exact validation rules, formulas, rounding rules (mode and precision for monetary values), idempotency requirements, retry policies, and rate limits
- **Error & Exception Handling:** Exact error codes/types, user-facing messages, system log actions, and fallback behavior. Never write "handle gracefully" — specify what happens.

#### State Machine & Flow *(Standard + Comprehensive tiers)*

- **Mermaid Diagram:** `stateDiagram-v2` or `sequenceDiagram` showing end-to-end flow, async callbacks, timeout transitions, and compensation paths
- **State Transition Table:**

| Current State | Trigger / Event | Guard Condition | Next State | Side Effects | Rollback / Failure Action |
| :--- | :--- | :--- | :--- | :--- | :--- |

- Separate **non-terminal** states (`INITIATED`, `PROCESSING`, `PENDING_CALLBACK`) from **terminal** states (`SUCCESS`, `FAILED`, `REVERSED`, `EXPIRED`).
- Every non-terminal state must have a defined timeout, retry/backoff policy, and reconciliation path to a terminal state.

#### Compliance & Regulatory Requirements *(Comprehensive tier, or when a regulatory domain applies)*

Do not hardcode a regulatory baseline:

1. Identify applicable regulatory domain(s) during discovery
2. Load the relevant compliance module from `references/` (e.g., [Indian Fintech Compliance Baseline](./references/compliance-indian-fintech.md))
3. Map each regulatory requirement to a concrete system behavior (`SEC-xxx` / `REQ-xxx`) in the PRD
4. Include a Compliance Sign-off row in **Document Control**

If no regulatory domain applies, omit this section and note `"No regulatory overlay identified"` in **Document Control**.

> [!IMPORTANT]
> Agent-generated compliance content is a starting point for discussion with qualified legal and compliance counsel, not legal advice. Flag uncertain compliance items in **Open Questions & Assumptions Log**.

#### Non-Functional Requirements & SLAs

Define concrete, testable numerical thresholds:

| Category | Metric | Target | Measurement Method |
| :--- | :--- | :--- | :--- |
| **Performance** | p95 response time | `< 200ms` (reads), `< 800ms` (writes) | Load test at peak TPS |
| **Availability** | Uptime | `99.95%` monthly | Monitoring dashboard |
| **Recovery** | RPO / RTO | Specify per data tier | DR drill |
| **Idempotency** | Window | e.g., 24h on idempotency key | Integration test |
| **Concurrency** | Locking strategy | Optimistic / pessimistic per resource | Race condition test |
| **Observability** | Required fields | `trace_id`, `transaction_id`, error codes | Log audit |
| **Alerting** | Threshold | e.g., "alert if 5xx rate > 0.5% over 3 min" | Alert rule config |

If targets are unconfirmed, propose defaults and log them in **Open Questions & Assumptions Log**.

#### QA Test Matrix

| Test ID | Req ID | Category | Scenario | Preconditions & Test Data | Steps | Expected Result & State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

**Categories:** Positive (happy path), Negative (validation/auth failures), Boundary/Edge Cases, Concurrency/Idempotency/Network Failures, Security/Compliance.

- **Lightweight:** ≥ 1 test per requirement (at minimum Positive + Negative)
- **Standard:** ≥ 2 tests per requirement across ≥ 3 categories
- **Comprehensive:** Full coverage across all 5 categories with domain-specific edge cases

See [QA Matrix Guide](./references/qa-matrix-guide.md) for domain-specific edge case catalogs.

#### Launch & Rollout *(Standard + Comprehensive tiers)*

- **Phased Rollout:** Feature flag strategy, canary percentages (e.g., `1% → 10% → 50% → 100%`), rollback triggers, and kill-switch criteria
- **Go-to-Market Readiness Checklist:** Support enablement & runbooks, help-centre docs, customer & internal comms, sales or partner enablement, legal/compliance sign-off, and pricing/commercial changes. Every item has an **owner** and a **target date**.

#### Agile User Story Decomposition *(Standard + Comprehensive tiers, when Mode B or C is selected)*

Decompose requirements into sprint-ready, vertical Agile User Stories (`US-xxx`) adhering to **INVEST** (see [Story Decomposition Guide](./references/story-decomposition-guide.md)).

1. **Story Traceability Table:**

| Story ID | Epic / Module | User Story Title | Traced REQ | Traced QA | Sizing | Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `US-101` | Checkout | As a shopper, I want dynamic UPI QR... | `REQ-101` | `QA-101` | 3 pts (M) | None |

2. **Detailed Story Specifications:**

````markdown
#### US-101: [Imperative Title]
- **As a** <Persona / Role>
- **I want to** <Action / Capability>
- **So that** <Business / User Value>

**Metadata & Traceability:**
- **Module / Epic:** <Module Name>
- **Traced Requirements:** `REQ-xxx`
- **Traced NFRs / Security:** `NFR-xxx`, `SEC-xxx`
- **Traced QA Tests:** `QA-xxx`
- **Complexity Sizing:** <Story Points / T-Shirt Size>
- **Preconditions / Blockers:** <Prerequisite states or stories>

**Acceptance Criteria (Gherkin):**
```gherkin
Scenario: [Happy path scenario]
  Given [precondition]
  When [action]
  Then [expected outcome]
  And [state transition]

Scenario: [Error or timeout scenario]
  Given [failure condition]
  When [action occurs]
  Then [expected error message and compensation action]
```

**Technical & Operational Notes:**
- **Feature Flag:** `<flag_name>`
- **State Transition:** `<FROM_STATE>` ➔ `<TO_STATE>`
- **Side Effects:** DB mutations, events published, webhooks fired

**Definition of Done (Optional — only when confirmed with user):**
- [ ] Unit & integration tests pass with stated coverage threshold
- [ ] Observability fields (`trace_id`, error codes) emitted
- [ ] Zero unmasked PII in application logs
- [ ] Feature flag tested enabled and disabled
````

3. **Tool Gate Output (When Mode C is Selected):** Generate `docs/backlog-jira.md` (and optional `docs/backlog-jira.csv`), `docs/backlog-gitlab.md`, or `docs/backlog-[tool].md`.

#### Open Questions & Assumptions Log

Single consolidated log for unresolved questions, missing baselines/evidence, and unconfirmed assumptions:

| ID | Question or Assumption | Category | Impact if Wrong | Owner | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-001` | Baseline activation rate unknown; measure in week 1 | Analytics | High — blocks target calibration | PM | Pre-launch | Open |

#### Appendix: Engineering Detail *(Optional — owned by the Tech Lead)*

The PRD body states outcomes and constraints; this appendix exists only when the team wants solution detail in the same document.

- **API Contracts:** Method, path, headers, request/response schemas, validation constraints, status codes
- **Data Models:** Entities, keys, indexing, immutability constraints, PII encryption/hashing
- **Monetary Precision:** Exact integer minor units (paise/cents) or `DECIMAL(19,4)` with explicit rounding mode

### Phase 3: Self-Audit

Verify every applicable item before delivering the PRD:

- **Problem & Evidence:** Customer-first problem statement and Evidence table present (or missing evidence logged as `Impact = High`)
- **Metrics & Instrumentation:** Every metric has a baseline (or logged open question), target, and `By when` date; the instrumentation plan covers every metric
- **Product Risks & Options:** Four-risks table assessed and ≥ 2 solution options considered *(Standard + Comprehensive)*
- **UX & GTM:** Mobile/web UX targets WCAG 2.2 AA and GTM checklist has owners and dates *(Standard + Comprehensive)*
- **Requirement Rationale:** Every `REQ-xxx` has a Rationale and `Traces to` (`EID-xxx` or metric)
- **QA & Story Traceability:** Every `REQ-xxx`, `NFR-xxx`, and `SEC-xxx` maps to ≥ 1 `QA-xxx`; when **Mode B or C** is selected, every requirement maps to ≥ 1 vertical `US-xxx` with Gherkin ACs *(Standard + Comprehensive)*
- **Interactive DoD Confirmation:** If DoD was included, it was confirmed by the user first
- **Zero Vagueness & Precision:** No unquantified adjectives; monetary fields specify storage format and rounding mode
- **State & Compliance Completeness:** Every non-terminal state has timeout, retry, and reconciliation *(Standard + Comprehensive)*; applicable regulatory items map to system behaviors
- **No Truncation:** Zero `TODO`, `TBD` (outside **Open Questions & Assumptions Log**), `...`, or `[insert here]`

## Common Rationalizations

| Rationalization | Reality |
| :--- | :--- |
| "We already know the problem; the customer asked for it." | A feature request is a proposed solution, not a problem. Capture the underlying job and evidence. |
| "We'll define metrics after launch." | Without a baseline you cannot attribute impact. Instrument before launch. |
| "This feature is simple — a high-level summary is enough." | Simple features need short PRDs, not hand-waves. Use Lightweight tier with deterministic rules and ≥ 1 negative test. |
| "I'll provide 3 sample test cases and QA can expand the rest." | Truncated matrices miss race conditions and boundary bugs. Cover all applicable categories; no `...` or "etc.". |
| "NFRs and SLAs will be decided by infra later." | Untestable NFRs cause architecture rework. Propose concrete numbers and log unconfirmed ones as assumptions. |
| "Standard security best practices apply." | Specify concrete encryption, masking, and verification — or defer explicitly to `security-and-hardening`. |
| "The diagram alone shows the flow." | Diagrams omit guard conditions and rollbacks. Pair Mermaid diagrams with the State Transition Table. |
| "Compliance doesn't apply to this feature." | Validate during discovery; if confirmed, omit **Compliance & Regulatory Requirements** and note it in **Document Control**. |

## Red Flags

- The solution is described before the problem
- Evidence is all anecdotal, or missing without a logged High-impact open question
- Metrics have no baseline or `By when` date, or use "Increase engagement" as a goal
- Only one solution option was considered, or there is no "how will we know it worked"
- A `REQ-xxx` has no `Rationale` or `Traces to` (scope creep)
- The PRD body prescribes implementation tools (specific databases, vendors, libraries) instead of outcomes and constraints
- QA matrix covers happy-path only, or stories are sliced horizontally by layer (e.g., "build DB", "build API")
- Non-terminal state has no timeout/reconciliation, or NFRs use adjectives ("fast") instead of numbers
- Monetary values stored as floating-point without precision and rounding mode
- Compliance section lacks named statute/regulator or copies boilerplate without system-behavior mapping
- `TODO` or `TBD` markers outside **Open Questions & Assumptions Log**

## Interaction with Other Skills

- **`interview-me`** — upstream when intent is ambiguous.
- **`idea-refine`** — upstream when divergent exploration is needed before converging.
- **`spec-driven-development`** — sibling for lightweight engineering implementation specs; PRD first (outcomes/constraints), engineering spec second (how to build).
- **`security-and-hardening`** — downstream threat modeling and hardening; reference, do not duplicate.
- **`constraint-driven-development`** — complementary; record NFR thresholds in `CONSTRAINTS.md`.
- **`documentation-and-adrs`** — downstream architectural decisions captured as ADRs.
- **`planning-and-task-breakdown`** — downstream sprint task breakdown once PRD and stories are approved.

## Verification

- [ ] PRD tier (Lightweight / Standard / Comprehensive) is stated and justified
- [ ] Problem statement is customer-first; Evidence table uses `EID-xxx` (or gaps logged as High-impact open questions)
- [ ] Every metric has baseline (or logged open question), target, and date; instrumentation plan covers every metric
- [ ] Four-risks table present and ≥ 2 options considered *(Standard + Comprehensive)*
- [ ] UX specifies WCAG 2.2 AA; GTM readiness checklist has owners and dates *(Standard + Comprehensive)*
- [ ] Every `REQ-xxx` has priority, `Rationale`, and `Traces to`, and maps to ≥ 1 `QA-xxx`
- [ ] When **Mode B or C** is selected *(Standard + Comprehensive)*, every requirement maps to ≥ 1 vertical INVEST `US-xxx` with Gherkin ACs (and companion backlog file if Mode C)
- [ ] If DoD was requested, proposed checklist was confirmed by the user before embedding
- [ ] Zero vague adjectives; monetary fields specify integer minor units or exact decimal + rounding mode
- [ ] Every non-terminal state has timeout, retry policy, and reconciliation path *(Standard + Comprehensive)*
- [ ] Applicable compliance requirements map to concrete system behaviors with verified primary sources
- [ ] Zero `TODO`, `TBD` (outside **Open Questions & Assumptions Log**), `...`, or placeholders
- [ ] Open questions have owners, categories, impact, and due dates; human has reviewed and approved
