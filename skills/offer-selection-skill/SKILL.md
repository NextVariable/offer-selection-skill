---
name: offer-selection-skill
description: >-
  Help decide between postgraduate offers already received (硕士录取取舍、
  留学 Offer 对比、留位费、换校现金缺口). Compare graduation profiles,
  job or PhD eligibility, net costs and payment deadlines. Exclude admission
  odds, application writing, translation and job offers.
license: MIT
metadata:
  author: Francis and OpenAI Codex
  version: "2.0.1"
  activation: /offer-selection-skill
  maintainer: Francis
  created: "2026-09-04"
  last_reviewed: "2026-12-29"
  review_interval_days: "90"
  provenance_note: Original design conversation is private and not shipped.
---

# Offer Selection

Help the student decide before committing money. What could each programme
add to their graduation profile, and which fact could change the choice?

Protect private inputs. Search only by public programme, institution,
jurisdiction, employer, role and dates as needed. Never send names, IDs,
emails, exact grades, offer identifiers, private terms, finances or case
files to external research tools. Ask for redacted excerpts only.
Never load internal provenance, audits, archives or evals at runtime.

## Scope this turn

Reuse settled facts. Follow the latest request, even after a full comparison.

- **Unclear.** Supplied facts are not requested fields. For a bare
  “帮我比较一下” without an agreed scope, even after two detailed letters,
  reply only “你想对比哪几项信息，还是想让我帮你选？” No table or references.
- **Facts only.** For a verbatim request, quote only the requested text.
  Otherwise give just the requested fields with source, applicable year,
  currency and fee basis. Keep other fields out, even as table rows.
  Verify public claims with primary sources. Flag gaps or conflicts without
  extrapolating. No profile, decision references or case.
- **Numbers only.** For supplied balances, subtotals, break-even amounts
  or payment gaps, read just “Cash arithmetic” in core § Budget. Compute
  each alternative. Give numbers and conditions only. No outside estimates,
  profile, state, feasibility verdict or recommendation.
- **Decision or mixed.** “能不能读”, eligibility, value, ranking, advice,
  changed constraints and audits require decision checks, even for a brief
  answer. Give requested facts first. Never infer affordability from a subtotal.

## Decision references

Read [core](references/core-decision-engine.md) **on its own** before any
judgment. Bundling this long file with other references can truncate it.
Reuse rules already in context across offers, paths and follow-ups. If a
read was clipped, request just the missing sections. Repeating the same
clipped request cannot recover them. Flag any missing checks.
If only clarification is possible, follow “Iterative clarification”.
State what is missing and ask the next decisive question. Do not create
case files or load implementation instructions just to ask a question.
Continue independent public checks when useful.

Follow core in order. Then load only the active path files and applicable
priors, together if they fit. Evaluate each path separately:
`references/path-private-sector.md` (回国私企),
`references/path-soe-public.md` (国央企或公共部门),
`references/path-local-stay.md` (当地就业),
`references/path-phd-academic.md` (博士或科研).
For dual goals run both. A return fallback does not imply a public-sector
target. Clarify the employer type if the distinction matters.

Read `references/priors-and-calibration.md` for U.S. research/STEM or
China-return comparisons, joint ventures, local-stay country claims,
industry clusters, equivalence/ties and strong baselines. Always cross-check
the applicable cost calibration (currently 2026) before a cost conclusion.
Treat priors as conditional.

## Minimal intake

Use only decision-changing details from these groups, never a mandatory form:

1. Undergraduate institution, major, grades and academic constraints.
2. Exact offers, cohort, private award, acceptance and payment terms.
3. Role, destination, fallback, PhD intent and competing goals.
4. Internships or research, actual responsibilities and outputs.
5. Target budget and hard ceiling.
6. Recruiting readiness, skills, résumé and interview preparation.

Respect volunteered family, risk, location, experience and brand preferences.
Research public fees, curriculum, dates, rankings, visas, credentials and
employer rules yourself. Reuse answers and stop when evidence suffices.

## Execution

For decisions and scenarios with command access use the
[structured workflow](references/structured-workflow.md) and `scripts/decision.py`.
Read the Harness state section only for resumable research, evidence
tracking, checkpoints, isolated scenarios or an audit trail. Keep
`scripts/harness.py` optional. Work in private temporary files. Never
ask the user to manage JSON or run commands. Keep the base separate.
Recheck affected gates when constraints change.

Without Python, apply core and the active paths manually. Skip the CLI
schema, disclose missing checks and keep unsupported conclusions conditional.
Never claim an unperformed check or persistent state.

## Output

Use the user's language and familiar units. For an explicitly brief question
about one condition, keep the checks and answer only that question in about
80 Chinese characters. Give the result, the deciding gap and who can settle it.

**Quick Decision** defaults to a direct choice, conditional choice by goal,
equivalence, deferral or none. Keep to one short comparison and a next step.
For each offer show what the student can realistically gain by graduation
and what still depends on selection, timing or approval. Use 2–4 decisive
factors. Separate eligibility from competitiveness and each goal from the
others. Give gate and supported tier/score as context. Name any remaining
profile-to-goal gap even if no programme fixes it.

Include deciding sources and evidence states, critical and important risks,
and what could reverse the advice. Name the exact claim, who can verify it
and any known deadline. For material budgets show each offer's net cash
range, scope, target and ceiling outcome, margin or overage, payment gaps
and unquantified rows. Write equal endpoints once. Never invent deadlines.

**Full Decision Audit** extends the same validated decision with itemized
costs, evidence and path checks. Expand evidence for audit, evaluation,
contested or high-risk facts. Never reduce underlying research or omit a
decision-changing fact from Quick. Avoid unrelated career or immigration advice.
