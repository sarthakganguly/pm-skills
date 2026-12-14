# Product Discovery, Outcomes & Risk Guide

Reference guide for **Problem & Opportunity**, **Outcomes & Success Metrics**, and **Product Risks & Solution Approach**. Product thinking comes first; engineering rigour follows.

---

## 1. Writing a Problem Statement

Frame the problem from the **customer's point of view** (who struggles, in what context, what fails, and what it costs), never as a missing feature or pre-chosen solution.

* **Bad (solution-first):** *"We need to add a UPI AutoPay setup screen during loan onboarding."*
* **Bad (generic):** *"Repayment experience is clunky and engagement is low."*
* **Good (customer-first):** *"First-time borrowers on 3–12 month EMI plans forget manual repayment due dates when juggling multiple apps, causing 18% of due EMIs to slip past T+3 days, triggering late fees and avoidable support calls."*

### The PR/FAQ Headline Test
Before writing requirements, test clarity with two sentences (per Amazon's Working Backwards):
1. **Launch headline:** One plain sentence announcing the outcome for the customer (e.g., *"Borrowers can now set a one-tap UPI AutoPay mandate during loan acceptance and never miss an EMI due date"*).
2. **First customer FAQ:** Answer the single sharpest objection a skeptical customer or stakeholder will ask (e.g., *"What if I want to pause or pay early?"*). If you cannot write both without jargon, the problem or value proposition is still fuzzy.

---

## 2. Evidence Strength Levels

Every claim in **Problem & Opportunity** belongs in the Evidence table with an `EID-xxx` ID and an honest strength rating:

| Strength | What Qualifies | Example |
| :--- | :--- | :--- |
| **Strong** | Quantified production analytics, cohort funnel data, controlled experiments, or audited support/ops logs (`n` stated) | *"18.4% of Q2 EMI instalments (`n = 42,100`) missed due date; 61% paid within 5 days after reminder"* |
| **Medium** | Structured user interviews (`n >= 5`), usability tests, recurring sales loss reasons, or directional survey data | *"9 of 12 interviewed borrowers cited forgetting due dates across apps as primary reason for late EMI"* |
| **Anecdotal** | Single customer quote, internal stakeholder opinion, or isolated support ticket | *"Support lead recalled two borrowers asking for auto-debit last month"* |

> [!IMPORTANT]
> If all evidence is **Anecdotal** or missing, flag that gap in **Open Questions & Assumptions Log** (`Impact = High`) and run a discovery check before committing build capacity. Never fabricate data or baselines.

---

## 3. Metric Types & Choosing Guardrails

Every metric needs a **Baseline**, **Target**, **By when** date, and **Data source / owner**. Never write *"increase engagement"* without specifying which behaviour, by how much, and by when.

| Type | Role | Example |
| :--- | :--- | :--- |
| **North-star** | Long-term customer value delivered by the product | *On-time EMI collection rate across active loan book* |
| **Primary** | Direct outcome this initiative is expected to move | *Share of newly disbursed loans with active AutoPay mandate at T+7 (`Baseline: 0%` → `Target: 45% by Q3 end`)* |
| **Guardrail** | Metric that must **not** degrade while chasing the primary target | *Mandate revocation rate within 30 days `<= 5%`; failed-debit support tickets per 1,000 borrowers `<= 4`; p95 setup latency `< 800ms`* |
| **Leading indicator** | Early signal observed days/weeks before the lagging primary metric | *Mandate consent screen completion rate (`Baseline: unknown; measure in week 1`)* |

**How to pick guardrails:** Ask *"If a team gamed the primary metric, what would break?"* Aggressive auto-opt-in could boost mandate activation while spiking revocations, complaints, or overdraft failures—so pair activation metrics with revocation, complaint, and error-rate guardrails.

---

## 4. Marty Cagan's Four Big Risks

Evaluate all four risks before writing detailed specifications (Standard and Comprehensive tiers):

| Risk | Core Question | Example Discovery Test |
| :--- | :--- | :--- |
| **Value** | Will customers choose and keep using this? | Fake-door or opt-in concierge pilot measuring mandate opt-in rate before building full automation |
| **Usability** | Can users understand and complete the flow without help? | Unmoderated 5-user clickable prototype test on mandate approval and 24-hour pre-debit copy |
| **Feasibility** | Can engineering build this reliably within constraints? | 2-day technical spike against PSP/NPCI sandbox testing webhook latency and mandate status callbacks |
| **Business viability** | Does this work for legal, compliance, unit economics, and ops? | Compliance sign-off on Digital Lending / NPCI pre-debit rules and cost-per-mandate vs recovery savings check |

---

## 5. Appetite, No-Gos & Rabbit Holes (Shape Up)

* **Appetite:** Fixed time budget the business is willing to bet on this problem (e.g., *"6-week cycle, 1 squad"*), rather than an open-ended estimate. If the solution doesn't fit the appetite, trim scope or pick a simpler option.
* **No-gos:** Explicit boundaries we will not cross in this cycle (e.g., *"No eNACH fallback in v1; UPI AutoPay only"*).
* **Rabbit holes:** Technical or product traps identified upfront that could blow the appetite (e.g., *"Building custom bank-wise retry calendars instead of deterministic T-1 / T+1 schedule"*).

---

## Further Reading

* Marty Cagan, [The Four Big Risks](https://www.svpg.com/four-big-risks/)
* [Working Backwards PR/FAQ Template](https://www.workingbackwards.com/resources/working-backwards-pr-faq)
* Teresa Torres, [Opportunity Solution Trees](https://www.producttalk.org/opportunity-solution-trees/)
* Shape Up, [Write the Pitch](https://basecamp.com/shapeup/1.5-chapter-06)
* Atlassian, [What is a PRD?](https://www.atlassian.com/agile/product-management/requirements)
* [Easy Approach to Requirements Syntax (EARS)](https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax)
* [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html) *(Systems and software engineering — Requirements engineering)*
* [WCAG 2.2 (W3C Recommendation, 12 Dec 2024)](https://www.w3.org/TR/WCAG22/)
