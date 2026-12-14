# PRD: UPI AutoPay for Lending App EMI Repayment

> **PRD Tier:** Comprehensive — justified by money movement (recurring EMI debits), PII handling, regulated Indian digital lending & NPCI UPI AutoPay compliance, and multi-system integration (LOS/LMS, PSP, NPCI).

---

## Document Control

| Field | Value |
| :--- | :--- |
| **Version** | `1.0.0` |
| **Status** | In Review |
| **Target Release** | Q3 2026 |
| **Author / Product Owner** | Priya Nair (Lead PM, Lending) |
| **Design Lead** | Arjun Mehta |
| **Tech Lead** | Rohan Kulkarni |
| **QA Lead** | Sneha Iyer |
| **Compliance Sign-off** | Legal & Compliance Counsel (Pending) |
| **PRD Tier** | Comprehensive |

### Stakeholders & Approvers (RACI)

| Role / Stakeholder | Responsibility | Sign-off Status |
| :--- | :--- | :--- |
| Product Owner (`Priya Nair`) | **A**ccountable / **R**esponsible | Approved |
| Tech Lead (`Rohan Kulkarni`) | **R**esponsible (Feasibility & SLAs) | Approved |
| Design Lead (`Arjun Mehta`) | **R**esponsible (UX & WCAG 2.2 AA) | In Review |
| Compliance Counsel | **A**pprover (RBI / NPCI / DPDP) | Pending |
| Head of Collections & Support | **C**onsulted / **I**nformed | Pending |

* **Links:** Discovery synthesis, Figma flows, and Looker collections dashboard are tracked internally (see `OQ-002` for external design link attachment before build kickoff).

---

## Problem & Opportunity

### Problem Statement
First-time retail borrowers on 3–12 month personal loans forget manual UPI payment due dates across apps, causing avoidable late fees, credit-bureau dings, and repeated collection reminders even when they have sufficient bank balances.

### Target Customer & Job-to-be-Done
* **Segment:** Salaried and self-employed retail borrowers (`₹10,000–₹2,00,000` ticket size) repaying monthly EMIs via UPI.
* **Job-to-be-Done:** *"When my EMI is due each month, pay it automatically from my primary bank account after a clear advance heads-up so I never pay a late penalty by accident."*

### Evidence Table

| ID | Evidence | Source / Link | Date | Strength |
| :--- | :--- | :--- | :--- | :--- |
| `EID-001` | Illustrative: 18% of EMIs missed due date in Q2 cohort (`n = 42,000` instalments); 62% of late payers settled within 4 days after reminder | Internal Collections Cohort Report (Q2) | 2026-07-05 | Strong |
| `EID-002` | Illustrative: 11 of 15 interviewed borrowers said they forgot due dates while juggling 3+ payment apps, not due to cash shortfall | User Research Interviews (`n = 15`) | 2026-06-22 | Medium |
| `EID-003` | Illustrative: 1,420 support tickets/month asking how to enable auto-debit without submitting paper NACH forms | Zendesk Tag `autopay-request` | 2026-07-01 | Strong |
| `EID-004` | Illustrative: 38% drop-off at legacy eNACH netbanking/debit-card redirect step | Onboarding Funnel Analytics | 2026-07-03 | Strong |

### Why Now & Current Workarounds
* **Why now:** Manual reminders drive rising SMS/IVR/agent collection cost (`₹18/missed EMI`) and eNACH onboarding friction (`EID-004`). Delaying one quarter leaves ~7,500 preventable late EMIs/month unaddressed.
* **Current workarounds:** Borrowers set phone calendar alarms, wait for WhatsApp/SMS links, or drop out of eNACH bank-redirect flows.

---

## Outcomes & Success Metrics

| Metric | Type | Baseline | Target | By When | Data Source / Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| On-time EMI collection rate (T+0) | North-star | 82.0% (Q2 cohort) | `>= 90.0%` | 90 days post-GA | LMS Repayment Ledger / PM |
| Eligible new loans with active AutoPay at T+7 | Primary | 0% (no UPI AutoPay) | `>= 45%` | 60 days post-GA | Mandate Service / PM |
| Mandate revocation within 30 days | Guardrail | Baseline unknown; measure before launch (`OQ-001`) | `<= 5.0%` | 30 days post-GA | Mandate Service / PM |
| Failed-debit support tickets per 1,000 active mandates | Guardrail | 14.2 (eNACH proxy) | `<= 6.0` | 60 days post-GA | Zendesk / Support Lead |
| Mandate setup completion rate (screen open → `ACTIVE`) | Leading indicator | Baseline unknown; measure in 1% canary (`OQ-001`) | `>= 70%` | 14 days post-GA | App Analytics / Design Lead |

### Instrumentation Plan

| `event_name` | Trigger | Key Properties |
| :--- | :--- | :--- |
| `autopay_offer_viewed` | User sees AutoPay setup card | `loan_id`, `emi_amount_paise`, `entry_point`, `trace_id` |
| `autopay_mandate_created` | `CREATED` record persisted & PSP intent invoked | `mandate_id`, `psp_app`, `max_amount_paise`, `frequency` |
| `autopay_mandate_activated` | Mandate transitions to `ACTIVE` | `mandate_id`, `time_to_activate_ms`, `umn_hash` |
| `autopay_predebit_dispatched` | Pre-debit notification sent >= 24h before debit | `mandate_id`, `instalment_id`, `scheduled_debit_at` |
| `autopay_debit_settled` | Debit reaches `DEBIT_SUCCESS` or `DEBIT_FAILED` | `instalment_id`, `status`, `npci_resp_code`, `attempt_no` |
| `autopay_mandate_state_changed` | User/system pauses, revokes, or expires mandate | `mandate_id`, `from_state`, `to_state`, `reason_code` |

* **Optional Experiment Design:** Hold out 10% of eligible new borrowers during the first 21 days at 100% exposure (control: existing manual + eNACH prompt; variant: UPI AutoPay primary CTA); promote to 100% if `>= +5 pp` T+0 repayment lift with revocation `<= 5%`.

---

## Product Risks & Solution Approach

### Four-Risks Assessment

| Risk | Key Assumption | Evidence So Far | Confidence | Discovery Test to Reduce It | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Value** | Borrowers prefer UPI AutoPay over manual UPI links | `EID-002`, `EID-003` | Medium | 1% canary opt-in measurement during Week 1 | PM |
| **Usability** | Borrowers understand max-mandate cap vs exact EMI and 24h pre-debit notice | None on final copy | Low | Unmoderated 6-user prototype test (`OQ-002`) | Design Lead |
| **Feasibility** | PSP sandbox callbacks arrive reliably and reconcile within 15m SLA | Vendor docs only | Medium | 3-day PSP sandbox spike testing timeout/replay | Tech Lead |
| **Business viability** | PSP mandate fee + debit fee < saved collection cost | Unit model draft | Medium | Finance + Legal sign-off on PSP commercial schedule | PM / Legal |

### Solution Options Considered
1. **Do nothing (status quo + SMS links):** Zero build cost, fails to cut 18% late EMIs (`EID-001`) or eNACH drop-off (`EID-004`).
2. **Improve eNACH netbanking flow only:** Minor lift, still blocked by bank-portal redirects and debit-card friction.
3. **UPI AutoPay native mandate setup + deterministic pre-debit & pause/revoke controls *(Chosen)*:** Eliminates netbanking redirect via UPI PIN approval and delivers 24h transparency required by NPCI.

### Appetite, No-Gos, Rabbit Holes & Scope Boundaries
* **Appetite:** 1 squad, 6 weeks (4 weeks build + 2 weeks PSP UAT/canary).
* **No-Gos:** No credit-card recurring mandates; no variable/unbounded max amount above 1x EMI + documented penal ceiling; no auto-enrolment without explicit UPI PIN consent.
* **Rabbit Holes:** Custom per-bank retry schedules; keep one deterministic retry rule across all issuer banks.
* **In-Scope (P0):** Mandate registration (`CREATED -> ACTIVE`), 24h pre-debit notification trigger, scheduled EMI debit execution, pause/resume/revoke, manual one-tap UPI fallback on debit failure.
* **In-Scope (P1):** In-app mandate history and pre-debit reminder push notification mirror.
* **Out-of-Scope (Non-Goals):** Switching bank accounts mid-loan via mandate modification; eNACH migration for existing active mandates.

---

## User Experience

* **Happy Path:** On loan acceptance (or "Repayment Settings"), borrower sees pre-filled EMI amount, frequency, end date, and plain-language explanation -> taps **Set up UPI AutoPay** -> redirected to UPI PSP app to verify details and enter UPI PIN -> returns to confirmation screen (`ACTIVE`).
* **Failure Paths:** (a) PSP approval declined/expired -> clear error with **Retry UPI AutoPay** or **Pay manually on due date**; (b) Pre-debit balance warning -> user taps **Pause** or pays manually before cut-off; (c) Debit fails -> instant push/SMS with manual UPI pay link, zero silent retries beyond policy.
* **Designs & Wireframes:** Figma prototype pending final copy sign-off (`OQ-002`).
* **Content & Microcopy Rules:** Disclose exact EMI amount, debit date, UMN, and 1-tap revocation path before UPI PIN handoff; never pre-check consent boxes.
* **Accessibility Target:** **WCAG 2.2 AA** across web/mobile WebViews and native screens (4.5:1 text contrast, screen-reader labels for mandate status badges, 44x44px touch targets).
* **Localisation:** English + Hindi at launch; 22 Eighth Schedule languages supported for DPDP consent notices per policy (`SEC-003`).

---

## Personas, System Actors & Permissions

* **Human Actors:** Borrower (End User), Support Agent, Collections Ops, Compliance Officer.
* **System Actors:** Mandate Service, Lending Management System (LMS), Partner PSP Gateway, Notification Dispatcher, Reconciliation Cron.

| Entity / Action | Borrower | Support Agent | Collections Ops | Compliance Officer |
| :--- | :--- | :--- | :--- | :--- |
| Mandate (`CREATED`..`ACTIVE`) | Create, View (masked VPA), Pause, Revoke | View (masked VPA) | View status only | View + Export audit |
| Pre-debit & Debit Execution | View history | View status & NPCI code | View failure reason | View + Export audit |
| Manual Kill-Switch / Hold | None | None | Request hold (Maker) | Approve hold (Checker) |

---

## Functional Requirements & Deterministic Rules

* **`REQ-001 [P0 — Must Have]` — Mandate Creation & Deterministic Parameters**
  * **Rationale:** Standardises mandate limits so borrowers never face unexpected debits.
  * **Traces to:** `EID-001`, `EID-004`, Primary activation metric.
  * **Logic:** Mandate `amount_paise` = exact scheduled EMI in integer paise (`amount_rule = EXACT`); `start_date = first_emi_due_date`, `end_date = final_emi_due_date + 30 days`. Reject duplicate `ACTIVE` or `PENDING_APPROVAL` mandate per `loan_id` with HTTP `409 Conflict` (`ERR_MANDATE_ALREADY_EXISTS`). Approval link expires in `900s` (15 min).
  * **Error Handling:** On PSP `4xx/5xx` or timeout `> 5s`, mark intent `FAILED` (`ERR_PSP_UNAVAILABLE`), log `trace_id` + PSP code, show *"Could not reach your UPI app. Try again or pay manually on your due date."*
* **`REQ-002 [P0 — Must Have]` — 24-Hour Pre-Debit Notification Gate**
  * **Rationale:** Enforces NPCI AutoPay transparency and prevents surprise overdrafts.
  * **Traces to:** `EID-002`, Guardrail revocation metric.
  * **Logic:** Scheduler enqueues pre-debit request between `T-30h` and `T-26h` before scheduled debit timestamp so PSP dispatches notification `>= 24h` prior to execution. Payload must include merchant name, EMI amount (paise), scheduled debit date/time, UMN, and reason (`"Loan EMI Repayment"`). **Hard gate:** If `pre_debit_confirmed_at` is missing or `< 24h` before scheduled debit, abort automatic debit (`DEBIT_SKIPPED_NO_PREDEBIT`) and trigger manual UPI payment link.
  * **Error Handling:** If PSP rejects pre-debit request (`ERR_PREDEBIT_REJECTED`), retry 3 times with exponential backoff (`5m`, `15m`, `45m`); if still unconfirmed before `T-24h`, abort auto-debit and notify borrower to pay manually.
* **`REQ-003 [P0 — Must Have]` — Idempotent Debit Execution & Bounded Retries**
  * **Rationale:** Prevents double-debiting a borrower under webhook retries or scheduler replays.
  * **Traces to:** `EID-001`, North-star T+0 repayment metric.
  * **Logic:** Every debit uses deterministic `idempotency_key = sha256(loan_id + ":" + instalment_no + ":" + attempt_no)`. Maximum `1` auto-debit attempt on `T+0`; if failed with soft-fail code (e.g., `INSUFFICIENT_FUNDS`), allow `1` re-presentment on `T+2` only after a fresh `>= 24h` pre-debit notification. Hard failures (`MANDATE_REVOKED`, `ACCOUNT_CLOSED`) halt retries immediately.
  * **Error Handling:** On HTTP `504` / unknown PSP status, keep `DEBIT_PENDING`, never initiate a second debit with a new key; transition only via verified webhook or T+15m status-check poller.
* **`REQ-004 [P0 — Must Have]` — Instant Pause, Resume & Revocation**
  * **Rationale:** Gives borrowers full control so they do not uninstall or complain to RBI Ombudsman.
  * **Traces to:** `EID-002`, Guardrail revocation & ticket metrics.
  * **Logic:** Borrower can pause (skips next due debit; notifies collections) or revoke mandate in <= 2 taps. System calls PSP revoke API synchronously (`timeout 5s`); if PSP times out, queue async revocation job (`max 5 retries`, 1m/5m/15m) and immediately suppress any queued internal debits (`revocation_intent = true`).

---

## State Machine & Flow

### Mandate Lifecycle & Debit Execution States

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PENDING_APPROVAL: PSP intent sent
    PENDING_APPROVAL --> ACTIVE: Verified callback (UMN issued)
    PENDING_APPROVAL --> EXPIRED: 15m TTL elapsed / reconciler
    PENDING_APPROVAL --> FAILED: User declined / PSP reject
    ACTIVE --> PAUSED: User pause
    PAUSED --> ACTIVE: User resume
    ACTIVE --> REVOKED: User/PSP revoke
    PAUSED --> REVOKED: User/PSP revoke
    ACTIVE --> EXPIRED: end_date passed / loan closed

    state Debit_Cycle {
        [*] --> PREDEBIT_PENDING
        PREDEBIT_PENDING --> PREDEBIT_SENT: >=24h confirmed
        PREDEBIT_PENDING --> DEBIT_SKIPPED: <24h gate missed
        PREDEBIT_SENT --> DEBIT_INITIATED: Due time reached
        DEBIT_INITIATED --> DEBIT_SUCCESS: PSP settlement callback
        DEBIT_INITIATED --> DEBIT_FAILED: Soft/hard reject
    }
```

* **Non-terminal states:** `CREATED`, `PENDING_APPROVAL`, `ACTIVE`, `PAUSED`, `PREDEBIT_PENDING`, `PREDEBIT_SENT`, `DEBIT_INITIATED`.
* **Terminal states:** `FAILED`, `REVOKED`, `EXPIRED`, `DEBIT_SUCCESS`, `DEBIT_FAILED`, `DEBIT_SKIPPED`.

| Current State | Trigger / Event | Guard Condition | Next State | Side Effects | Rollback / Failure Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CREATED` | PSP intent accepted | Unique `loan_id` has no active mandate | `PENDING_APPROVAL` | Persist `mandate_id`, start 15m TTL | On PSP 5xx -> `FAILED`; unlock `loan_id` |
| `PENDING_APPROVAL` | Webhook `MANDATE_ACTIVE` | Valid HMAC + timestamp <= 300s | `ACTIVE` | Store encrypted UMN, emit event | Ignore duplicate webhook (idempotent) |
| `PENDING_APPROVAL` | 15m timeout / poller | Status still pending at PSP | `EXPIRED` | Log `ERR_APPROVAL_TIMEOUT` | Trigger status-check once before expiring |
| `ACTIVE` | User revokes mandate | Authenticated session | `REVOKED` | Call PSP revoke, cancel pending debits | If PSP times out, block local debits + async retry |
| `PREDEBIT_PENDING` | T-24h gate check | `< 24h` to due time & unconfirmed | `DEBIT_SKIPPED` | Send manual UPI payment link | Never fire auto-debit |
| `DEBIT_INITIATED` | Poller after 15m | No terminal callback received | `DEBIT_SUCCESS` / `DEBIT_FAILED` | Update LMS ledger or dispatch fallback link | Escalate unresolved > 2h to reconciliation queue |

---

## Compliance & Regulatory Requirements

* **`SEC-001` — RBI Digital Lending Directions, 2025 (8 May 2025):**
  * Repayment flows must comply with **para 9** (direct servicing/repayment into RE's account, no third-party/LSP pass-through pooling); **para 8** KFS and **para 10** cooling-off (`"not being less than one day"`) must reflect AutoPay cancellation upon loan exit during cooling-off.
  * **Source:** [Reserve Bank of India (Digital Lending) Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=12848)
* **`SEC-002` — NPCI UPI Consolidated Circular (AutoPay Pre-Debit & Revocation):**
  * Enforce **clause 14.8**: mandatory pre-debit notification `>= 24 hours` prior to debit showing merchant name, amount, debit date/time, UMN, and reason; honour user-initiated mandate revocation immediately (`REQ-002`, `REQ-004`).
  * **Source:** [NPCI UPI Consolidated Circular](https://www.npci.org.in/uploads/UPI_Consolidated_Circular_f9c023a0ef.pdf)
* **`SEC-003` — DPDP Act, 2023 & DPDP Rules, 2025 (14 Nov 2025) & CERT-In (28 Apr 2022):**
  * Provide itemised English/Eighth Schedule consent notice and erase/retain mandate data strictly per statutory schedule (`OQ-003` confirms DPDP Rules phased over 18 months obligations active at Q3 launch); retain ICT/audit logs **180 days** in India with NIC/NPL NTP sync per CERT-In.
  * **Source:** [PIB Explainer on DPDP Rules, 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf), [MeitY DPDP Rules, 2025](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa?pageTitle=Digital-Personal-Data-Protection-Rules-2025.pdf), and [CERT-In Directions PDF](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf)

---

## Non-Functional Requirements & SLAs

| ID | Category | Metric | Target | Measurement Method |
| :--- | :--- | :--- | :--- | :--- |
| `NFR-001` | Performance | API p95 latency (mandate create/revoke) | `< 800ms` (excluding external PSP) | Load test at 100 TPS |
| `NFR-002` | Availability | Mandate & webhook ingestion uptime | `99.95%` monthly | Synthetic monitors |
| `NFR-003` | Recovery | Mandate/debit ledger RPO / RTO | `RPO = 0`, `RTO <= 15m` | Quarterly DR drill |
| `NFR-004` | Idempotency | Debit & webhook deduplication window | `>= 72 hours` | Replay integration test |
| `NFR-005` | Observability | Mandatory log fields | `trace_id`, `mandate_id`, `error_code` (zero raw VPA/UMN) | Automated log scrubber |
| `NFR-006` | Alerting | Webhook 5xx / pre-debit miss alert | Alert if 5xx > `0.5%` over 3m or any pre-debit gate miss | PagerDuty alert test |

---

## QA Test Matrix

| Test ID | Req ID | Category | Scenario | Preconditions & Test Data | Steps | Expected Result & State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `QA-001` | `REQ-001` | Positive | User creates & approves AutoPay mandate | Eligible active loan; no existing mandate | 1. Tap Set up UPI AutoPay. 2. Approve with UPI PIN in PSP | Mandate `CREATED` -> `PENDING_APPROVAL` -> `ACTIVE`; UMN stored encrypted |
| `QA-002` | `REQ-002` | Negative | Auto-debit blocked when 24h pre-debit unconfirmed | Mandate `ACTIVE`; `pre_debit_confirmed_at = null` at `T-23h` | 1. Trigger debit scheduler at due time | `DEBIT_SKIPPED`; zero PSP debit call; manual pay link sent |
| `QA-003` | `REQ-001` | Boundary | Exact EMI stored in paise (`₹1,234.50` = `123450`) | Loan EMI `123450` paise | 1. Create mandate. 2. Inspect PSP payload & DB row | Exact integer `123450` paise; zero float drift |
| `QA-004` | `REQ-003` | Concurrency / Idempotency | Duplicate webhook + 504 timeout retry | `DEBIT_INITIATED` with `idempotency_key_1`; two identical callbacks in 10ms | 1. Replay PSP webhook twice. 2. Run reconciler | Exactly 1 LMS ledger credit; second callback returns `200` no-op |
| `QA-005` | `SEC-002` | Security / Compliance | Unauthenticated webhook & PII log check | Invalid HMAC signature on webhook; live run | 1. POST forged callback. 2. Inspect logs | `401 Unauthorized`; zero state change; zero unmasked VPA/UMN in logs |

---

## Launch & Rollout

* **Phased Rollout:** Feature flag `upi_autopay_emi_v1` -> Internal dogfood (10 employees) -> `1%` canary (48h) -> `10%` (5d) -> `50%` -> `100%`.
* **Kill-Switch & Rollback:** Auto-pause new mandate signups if mandate activation failure rate > `15%` or 5xx > `1%` over 5m; existing `ACTIVE` mandates continue safely or pause scheduler cleanly.

### Go-to-Market Readiness Checklist

| Item | Owner | Target Date |
| :--- | :--- | :--- |
| Support runbooks & failed-debit escalation macros | Support Lead | T-14 days |
| Help-centre FAQ (pause, revoke, cooling-off cancellation) | Content / PM | T-10 days |
| Borrower in-app banner & push comms | Growth PM | T-7 days |
| Legal / Compliance sign-off on consent copy & KFS link | Compliance Counsel | T-10 days |
| Pricing / PSP fee reconciliation sign-off | Finance Lead | T-14 days |

---

## Agile User Story Decomposition

### Story Traceability Table

| Story ID | Epic / Module | User Story Title | Traced REQ | Traced QA | Sizing | Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `US-101` | Mandate Setup | Set up and activate UPI AutoPay EMI mandate | `REQ-001` | `QA-001`, `QA-003` | 5 pts (M) | PSP sandbox keys |
| `US-102` | Pre-Debit Gate | Send 24-hour pre-debit notice and gate execution | `REQ-002` | `QA-002` | 3 pts (M) | `US-101` |
| `US-103` | Debit & Recovery | Execute idempotent EMI debit with timeout reconciliation | `REQ-003` | `QA-004`, `QA-005` | 5 pts (M) | `US-102` |
| `US-104` | Borrower Control | Pause, resume, or revoke active AutoPay mandate | `REQ-004` | `QA-005` | 3 pts (M) | `US-101` |

#### US-101: Set up and activate UPI AutoPay EMI mandate
- **As a** Retail Borrower
- **I want to** authorise a UPI AutoPay mandate for my fixed EMI during loan acceptance
- **So that** my monthly EMIs are paid on time without manual reminders

```gherkin
Scenario: Borrower successfully activates UPI AutoPay mandate
  Given the borrower has an eligible loan with EMI 123450 paise and no active mandate
  When the borrower taps "Set up UPI AutoPay" and approves with UPI PIN in their PSP app
  Then the mandate transitions from CREATED to PENDING_APPROVAL to ACTIVE
  And the encrypted UMN is saved and autopay_mandate_activated is logged
```

#### US-102: Send 24-hour pre-debit notice and gate execution
- **As a** Retail Borrower
- **I want to** receive a pre-debit alert at least 24 hours before each EMI debit
- **So that** I can ensure funds are available or pause before being charged

```gherkin
Scenario: Auto-debit is skipped when 24h pre-debit confirmation is missing
  Given an ACTIVE mandate has pre_debit_confirmed_at unset at T-23h before due time
  When the debit scheduler evaluates the instalment
  Then the instalment transitions to DEBIT_SKIPPED without calling the PSP debit API
  And the borrower receives a manual UPI payment link
```

#### US-103: Execute idempotent EMI debit with timeout reconciliation
- **As a** Platform Lending System
- **I want to** execute scheduled debits idempotently and reconcile timeouts asynchronously
- **So that** borrowers are never double-debited during network retries

```gherkin
Scenario: Duplicate PSP settlement webhooks credit the loan ledger once
  Given a DEBIT_INITIATED instalment with idempotency_key_1
  When two identical DEBIT_SUCCESS webhooks arrive within 10ms
  Then the loan ledger records exactly one repayment credit of 123450 paise
  And the second webhook returns HTTP 200 without side effects
```

---

## Open Questions & Assumptions Log

| ID | Question or Assumption | Category | Impact if Wrong | Owner | Due Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-001` | 30-day revocation & setup completion baselines unknown; measure during 1% canary | Analytics | High — calibrates target & kill-switch | PM | Canary Day 7 | Open |
| `OQ-002` | Attach Figma prototype URL & run 6-user usability check on max-amount copy | Design / UX | Medium — copy clarity risk | Design Lead | Build Week 1 | Open |
| `OQ-003` | Confirm which DPDP Rules 2025 phased obligations (Rule 1) are in force on Q3 launch date | Compliance | High — consent & breach SLAs | Compliance | T-21 days | Open |

---

## Appendix: Engineering Detail *(Optional — Tech Lead)*

> The PRD body states outcomes and constraints; this appendix exists only because the team requested storage precision and webhook contract details in the same document.

* **Monetary Precision:** Store `emi_amount_paise` and `max_amount_paise` as `BIGINT` minor units (paise). Zero floating-point types permitted.
* **Key Contracts:** `POST /v1/mandates` (requires `Idempotency-Key` header, returns `201` with `mandate_id` & UPI intent URI); `POST /v1/webhooks/psp` (verifies `X-PSP-Signature` HMAC-SHA256 + `X-PSP-Timestamp <= 300s`).
