# Evals for `prd-engineering`

This directory contains benchmark evaluation prompts and expectations for verifying `skills/prd-engineering/SKILL.md`.

## Files

* `evals.json` — 3 evaluation cases covering:
  1. **Comprehensive, regulated (`id: 1`):** Fast-track UPI AutoPay EMI repayment PRD.
  2. **Lightweight (`id: 2`):** Proportionate spec for email vs. SMS login alert preference.
  3. **Audit mode (`id: 3`):** Gap audit against `evals/files/flawed-prd.md` (9 seeded defects).
* `files/flawed-prd.md` — Deliberately flawed PRD fixture used by eval `id: 3`.

## How to Run

1. **Using the `skill-creator` eval loop:** Point `skill-creator` at `skills/prd-engineering/` and `evals/evals.json` to run prompts with and without the skill and grade outputs against `expectations`.
2. **Manual A/B evaluation:**
   * Run each `prompt` in `evals.json` once without loading `skills/prd-engineering/SKILL.md` (baseline) and once with `skills/prd-engineering/SKILL.md` loaded (and `files` attached for eval `3`).
   * Check each output against every assertion in `expectations`, noting pass/fail and specific evidence in the generated PRD or audit.
