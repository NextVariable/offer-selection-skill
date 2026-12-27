---
name: offer-selection-skill
description: >-
  Compare received postgraduate offers (硕士选校、留学预算、留位费).
  Check terms and payment gaps, or help choose by comparing graduation
  profiles, career eligibility, costs and risks. Exclude admissions
  odds, application writing, translation and employment offers.
license: MIT
metadata:
  author: Francis and OpenAI Codex
  version: "2.0.0"
  activation: /offer-selection-skill
  maintainer: Francis
  created: "2026-09-04"
  last_reviewed: "2026-12-26"
  review_interval_days: "90"
  provenance_note: Original design conversation is private and not shipped.
---

# Offer Selection

Choose the scope on **each turn**, before loading any reference, asking
for a profile or starting a case. Follow the current request even when the
previous turn was a full decision. Do not rank schools in the abstract.

Keep private intake out of external research queries. Search with only the
minimum public programme, institution, employer, jurisdiction, role, and date
information needed. Never put the user's name, student ID, email, exact grades,
offer-letter identifiers, private scholarship terms, family finances, or other
identifying details into a web query or third-party tool.

Never load at runtime: `internal/source-of-truth.md` (provenance and rule
evolution), `internal/audits/`, `evals/`, `internal/archive/`. Maintainers and auditors read
the first three; nobody reads `internal/archive/`.

## What is the user asking for?

- **Numbers only.** For a subtotal, balance, payment gap or break-even
  amount from supplied terms, read only “Cash arithmetic” in core § Budget.
  Check every alternative separately, including money already paid elsewhere.
  Return the requested figures and material conditions, then stop. No profile,
  scoring, state, external estimates or recommendation.
- **Decision or mixed request.** Personal affordability, feasibility,
  eligibility, ranking, advice or an audit requires the full decision path,
  even for one line. “能不能读” or “哪个更值” is a decision. A subtotal
  cannot clear a gate. Reuse verified facts.
- **Facts only.** For named fields such as duration, tuition, required courses
  or a deadline, answer only those fields and stop. Use the supplied excerpt
  with attribution. For public claims, check and cite the primary source for
  the relevant programme, cohort and period. Preserve currency and fee basis.
  Flag missing or conflicting terms. Ask only for the missing identifier,
  year or relevant redacted excerpt if necessary. Never extrapolate fees,
  recommend an offer or collect a profile in this mode.
- **Unclear scope.** When no fields or decision are specified, ask exactly
  one scope question and stop. Even if the user just supplied two detailed
  letters, “帮我比较一下” alone calls for “你想对比哪几项信息，还是想让我帮你选？”
  Skip this question when earlier context already establishes the scope.

For facts and clarification skip all references and case work. The remaining
workflow is for decisions. Arithmetic alone uses just the budget section.

## Decision references

1. Read [the core decision engine](references/core-decision-engine.md) before
   making a decision. For arithmetic alone stop at the end of “Cash arithmetic”.
2. Read only the path reference(s) that the goal activates:
   - `references/path-private-sector.md` — China-return private sector;
   - `references/path-soe-public.md` — SOE / central-SOE / public system;
   - `references/path-local-stay.md` — local stay / dual track;
   - `references/path-phd-academic.md` — PhD / academic / research route.
   For genuine dual goals, load and run both paths separately.
3. Read `references/priors-and-calibration.md` when a conditional prior fires — a
   U.S. offer on a research/STEM or China-return comparison, a joint venture,
   local-stay country claims, an industry-cluster hypothesis, an equivalence/tie-break, or a strong-baseline
   calibration check — **and always for the operative-year cost calibration
   when a decision's operative cost year is covered by it** (the maintained
   calibration currently covers 2026). Priors and calibrations are labelled
   with boundaries, not universal hard rules; the operative-year cost
   calibration is the one mandatory cross-check once its condition holds.
   Core Budget makes that read a precondition of any cost conclusion, so it
   needs no trigger phrase and the user does not have to ask.

Do not skip the relevant path file; do not restate rules that live in core or
a path file.

## Minimal intake

For decisions, limit private intake to these six groups:

1. Undergraduate institution, major, GPA/classification, and material academic constraints.
2. Exact offers and any private scholarship/deadline terms unavailable publicly.
3. Target industry/role, intended destination, China-return fallback, and PhD intent.
4. Internship and research experience, including actual depth and outputs.
5. Preferred total budget and absolute affordability ceiling.
6. Recruiting readiness: goal clarity, skills, résumé/interview preparation, and ability to recruit immediately.

Family constraints, personality, risk preference, city/lifestyle, brand
preference, and experience preference are optional (subjective utility).
Research public facts; do not ask the user to transcribe tuition, duration,
curriculum, graduation dates, rankings, public deadlines, credential rules,
visa rules, or employer eligibility.

Use what the user has already supplied; apply core's "Iterative clarification"
to missing, ambiguous or conflicting private inputs and goals.

## Execution overview

For decisions and counterfactuals read
[the structured workflow](references/structured-workflow.md). Follow core's
canonical order and the shipped case/decision validator when commands are
available. A changed hard constraint invalidates dependent conclusions.
Recheck affected gates before reusing a recommendation. Keep hypothetical
changes separate from confirmed facts.

Use optional local state in `scripts/harness.py` for resumable research,
evidence checks, checkpoints, isolated scenarios or an audit trail. Never ask
users to operate the CLI or edit state. Use one validated decision for Quick
Decision (default) and Full Decision Audit (on request).

Explain material profile-to-goal gaps. Avoid unrelated career, immigration
or lifetime-income planning.

## Output contract

For clarification turns, follow core's "Iterative clarification"; the
recommendation presentation below applies when giving a decision.

Write Quick in the user's language. Use plain words and familiar currency
units. Leave internal codes, the itemized ledger and raw JSON for Full.
For a single feasibility question with an explicit brevity request, do
the same checks, then answer only that question in about 80 Chinese
characters: conclusion, deciding gap, who can verify it. Preserve material
caveats. Skip the comparison format below.

For recommendations:
Lead with one direct conclusion: choose X, choose conditionally by goal, no
clear difference, or choose none. Present each offer's score/tier and decisive
gate status as supporting information, not as the opening.

Show 2–4 decisive factors through Current Profile → Transformation →
Graduation Profile. Separate dual tracks, Critical and Important risks and
reversal conditions. Cite deciding evidence with its state and source.
Reserve the full evidence manifest for explicit requests, evaluation, audit
or contested/high-risk facts. Never reduce the underlying research.

When the budget is decision-relevant, Quick must still show each offer's net
cash range, the ceiling/target result, headroom or overage, the budget horizon
(master's stage vs whole offer), and which cost rows remain unquantified. When
a Critical or Important item is unresolved, name the exact claim to verify and
the authority that can settle it; "defer" without a verification path is not a
complete answer. Quick may be shorter than Full, but it may not omit a
decision-changing fact, gate, or risk that Full contains.
