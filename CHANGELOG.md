# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-12-14

### Changed
- **Product-First PRD Structure:** Repositioned `prd-engineering` so product thinking comes first and engineering rigour follows, replacing the single-bullet Problem Statement and KPI note with **Document Control**, **Problem & Opportunity** (with `EID-xxx` evidence table and why-now), **Outcomes & Success Metrics** (with baselines, targets, dates, and analytics instrumentation plan), **Product Risks & Solution Approach** (Marty Cagan's four big risks, options considered, Shape Up appetite/no-gos/rabbit holes, scope boundaries), **User Experience** (WCAG 2.2 AA and localisation), **Launch & Rollout** (with GTM readiness checklist), **Open Questions & Assumptions Log**, and **Appendix: Engineering Detail**.
- **Requirement Traceability:** Added required `Rationale` (ISO/IEC/IEEE 29148) and `Traces to` fields on every `REQ-xxx`, and renamed the story summary table to **Story Traceability Table**.
- **Tier Thresholds:** Updated tiers to Lightweight (`≤ 3` requirements, single system, no lifecycle, no regulatory overlay), Standard (`4–24` requirements, or a state lifecycle, or `≤ 3` systems), and Comprehensive (`≥ 25` requirements, or any of money movement, PII, regulated domain, multi-system integration) across `SKILL.md`, `references/qa-matrix-guide.md`, and `README.md`.
- **Section Referencing:** Switched all PRD section references from hardcoded numbers to section names across `SKILL.md`, `references/`, and `README.md`.
- **Discovery & Self-Audit:** Reordered Interactive Mode questions to start with customer problem, evidence, metric/baseline, and why now; scoped `US-xxx` traceability checks to Modes B and C.

### Added
- `skills/prd-engineering/references/product-discovery-guide.md`: Guidance on problem statements, evidence strength levels, metric guardrails, four big risks, Shape Up appetite/no-gos, PR/FAQ headline test, and further reading.
- `examples/example-prd-upi-autopay.md`: Complete Comprehensive-tier worked example PRD for UPI AutoPay EMI repayment.
- `evals/`: Evaluation suite (`evals/evals.json`, `evals/files/flawed-prd.md`, `evals/README.md`) covering Comprehensive, Lightweight, and Audit modes.
- New Indian fintech regulatory coverage in `references/compliance-indian-fintech.md` for RBI Account Aggregator Directions (2025), RBI IT Governance Master Direction (2023), and RBI FREE-AI Committee Report (2025).

### Fixed
- **Compliance Accuracy (`references/compliance-indian-fintech.md`):** CERT-In log retention corrected from 185 to 180 days (both heading and retention table); updated RBI Digital Lending Directions (2025), RBI Payment Aggregators Directions (2025), RBI Commercial Banks KYC Directions (2025), RBI Payment Data Localisation FAQ 5 wording, NPCI UPI AutoPay pre-debit details & exemptions (clauses 14.8 & 14.10), DPDP Act/Rules (2025) phased commencement note, UIDAI Circular No. 14 of 2025, SEBI CSCRF circular reference, and primary source links throughout.
- **Markdown Rendering:** Fixed nested code fences in `SKILL.md` and `references/story-decomposition-guide.md` using four-backtick outer fences, and replaced the misaligned QA matrix box diagram in `references/qa-matrix-guide.md`.
- **Repo Hygiene:** Removed local consumer file `skills-lock.json` and added it to `.gitignore`.
