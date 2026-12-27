# Offer Selection Architecture

Offer Selection is a postgraduate offer comparison and decision **Agent Skill**
(`offer-selection-skill`). Codex CLI is the formally supported host. The
[Skill entrypoint](../skills/offer-selection-skill/SKILL.md) checks scope
before loading the decision engine on each turn. An explicit field lookup
returns the requested facts with sources. A calculation on supplied terms
uses only the Cash arithmetic subsection and cannot approve an offer. An ambiguous request ends with
one question. Advice and mixed requests use the full decision workflow.
The host handles research and model execution. The decision module validates structured
recommendations. The optional local Harness adds resumable research state.
See [compatibility](COMPATIBILITY.md) for verified environments.

## v1 execution boundary

The host agent gathers the profile, plans research and reads public sources.
It converts observations into scoped evidence and interprets graduation
profiles and career value using the existing path references. The shipped
standard-library Python module checks the case and decision exchange, cash
ranges, deadlines, gate declarations and permitted score precision. It has
no network access and does not infer hiring, prestige, academic success or
source truth. The two report modes project the same validated decision.
Counterfactuals keep the original case fixed and explicitly reopen changed
scopes. The [runtime workflow](../skills/offer-selection-skill/references/structured-workflow.md)
defines the exchange and CLI.

The source inspection record separates retrieval (`opened/blocked/unopened`),
authority and whether the located passage supports a particular dated
claim. The local validator can reject structurally unsupported confirmations.
Its `audit` command marks unsupported claims unresolved in a separate copy,
reopens dependent gates and removes unverified finite cost bounds. The agent
still opens and interprets the source. Quick and Full both show material gate
statuses and sources used for confirmed findings. Both can show researched
costs without a numeric ceiling. An incomplete ledger remains a subtotal.

Local execution runs against agent-managed temporary files. User messages
are the normal interface for intake, follow-ups and scenarios. The Python
module reads those files and writes to stdout. Search uses public programme,
employer or policy terms, while personal inputs remain in the agent's local
case state. The model must distinguish a scoped source observation from
confirmation of a particular student's outcome.

## v2 execution harness

v2 keeps the same Skill package and decision engine. It adds one optional
standard-library module, `scripts/harness.py`, which owns *execution state*
around the engine rather than another decision model:

| State | Owner | Purpose |
|---|---|---|
| Case State | harness, validated by `decision.py` | The one case document; no parallel copy of profile or offers |
| Research Task State | harness | Task class (`hard_gate`/`decisive`/`optional`), dependency, status, attempts, verification route, stop condition |
| Evidence State | harness + `decision.py` | Claim/source mapping, scope/period/freshness/authority checks, conflicts, downgrade propagation through `decision.audit` |
| Coverage State | harness | Required research checked per offer and active path, with human `not_applicable` reasons |
| Review State | harness | Append-only semantic-review records per claim; a review can lower certainty, never promote a claim |
| Gate State | `decision.py` | Gate semantics, `Unknown ≠ Pass`, and recommendation feasibility |
| Decision State | `decision.py` + digest | Validated decision, case digest, stale marker if evidence/gates change |
| Scenario State | harness | Named counterfactual isolated from the base case |

Boundaries:

- The host still owns model calls, browsing and judgment. The harness never
  fetches, never calls a model and never decides.
- Programmatic checks cover structure, scope, period, freshness, authority,
  dependency and arithmetic. Whether a source entails a claim remains a
  model/human review and is labelled that way in every verification summary.
- An open hard-gate task blocks an unconditional recommendation for the
  affected offer. A parity conclusion checks every comparator. An evidence
  downgrade marks a stored decision stale so it cannot be rendered as current.
- State is one local JSON file with atomic replacement, checkpoints and a
  default seven-day profile retention. Expiry performs an actual profile
  deletion on the next CLI access, not only a warning. Checkpoints are audit
  markers; `resume` always re-verifies the live state instead of rolling back.
- Coverage is a lightweight required-research contract grounded in the four
  path files. Each active path declares `hard` slots (a decisive
  qualification/eligibility check), `decisive` slots (decision-critical
  context) and everything else optional. A missing or unresolved hard slot
  blocks an unconditional recommendation while still allowing a conditional
  conclusion with explicit flip conditions; a decisive gap is reported without
  blocking and never forces more rounds; optional research is never required.
  A slot may be `not_applicable` only with a human reason and reviewer, and a
  missing slot is never a pass. This adds no gate, score or ranking rule.
- Semantic reviews are append-only, auditable records per claim (source URL,
  locator, reviewer type, supported/partial/unsupported/unresolved, time,
  rationale, programme and intake). Partial, unsupported or unresolved reviews
  downgrade the claim through `decision.audit`; no review ever promotes a claim
  to confirmed, and a model review is explicitly not official confirmation.
- The trace is append-only and records research starts/finishes, source
  checks, evidence and gate changes, calculations, validation failures,
  retries, resume, checkpoint drift, coverage gaps, scenario creation and the
  final recommendation.

The exchange and commands are documented in
[structured-workflow.md](../skills/offer-selection-skill/references/structured-workflow.md).
The harness imports `decision.py`; it does not copy its constants, gates,
cost or score logic.

## The decision pipeline

```
Current Profile → Goal → Gap → Offer Transformation → Graduation Profile
  → Eligibility → Competitiveness → Cost/ROI/Risk → Recommendation
  → Score (as representation)
```

Each offer is judged by the candidate it produces, not by its label. The
canonical stage order, exceptions and scoring semantics live only in
[`core-decision-engine.md`](../skills/offer-selection-skill/references/core-decision-engine.md). This diagram
is an orientation aid, not an alternative execution specification.

## Loading structure

The entrypoint chooses scope on each turn. A field lookup or a scope
question needs no decision files. Supplied arithmetic uses only Cash
arithmetic. A personal affordability judgment still requires core checks.
For a clarification-only turn, defer the case schema and local execution.
Load the structured contract for Python-backed decisions. The optional
Harness instructions are at the end of that file. Without Python, use
the manual fallback, with its limitations disclosed.

- `core` owns *how to execute* — stages, gates, evidence states, research
  priority/stop, decision sufficiency, score and equivalence.
- Each `path-*.md` owns the rules for one goal; dual goals run both paths
  separately.
- `priors-and-calibration.md` is normally conditional: read it when a prior
  trigger fires (U.S. offer on a research/STEM or China-return comparison,
  joint venture, local-stay country claims, equivalence/tie-break, or a
  strong-baseline check). The dated cost-calibration section is the exception:
  when it covers the decision's operative year, `skills/offer-selection-skill/SKILL.md` and core require it
  to be read and cross-checked before a cost conclusion. The calculation and
  reconciliation semantics are owned by core Budget, not by the table.

## Never loaded at runtime

| Path | Role | Read by |
|---|---|---|
| `internal/source-of-truth.md` | Provenance and rule evolution | maintainers |
| `internal/audits/` | Historical audits (non-normative) | maintainers |
| `evals/` | Behavioral evidence (cases, oracles, rollouts, reviews) | reviewers |
| `internal/archive/` | Superseded materials | nobody |

## One rule, one owner

A rule is defined in exactly one file. Other files reference it; they never
restate it. This prevents the "two copies that drift apart" failure that makes
rule changes dangerous.

## Repository layout

```text
skills/offer-selection-skill/   Skill package: SKILL.md, references, decision.py, harness.py
docs/                          Usage, privacy and maintenance documentation
docs/examples/                 Synthetic decision examples
maintenance/                   Installers, checks and release tools
evals/                         Frozen behavioral evidence (private)
internal/                      Audits, history and provenance (private)
```

The paths below are relative to the repository root.

| Area | Contents |
|---|---|
| `skills/offer-selection-skill/SKILL.md` | Runtime entrypoint: trigger, load order, intake, output contract |
| `skills/offer-selection-skill/references/core-decision-engine.md` | Canonical execution semantics |
| `skills/offer-selection-skill/references/path-*.md` | One rule file per decision path |
| `skills/offer-selection-skill/references/priors-and-calibration.md` | Conditional, labelled heuristics/anchors |
| `skills/offer-selection-skill/scripts/decision.py` | Case/decision validation, gate and cost arithmetic, Quick/Full rendering |
| `skills/offer-selection-skill/scripts/harness.py` | Research state, evidence checks, checkpoints, scenario isolation, trace, privacy lifetime |
| `maintenance/install.sh` / `maintenance/install.ps1` | Cross-platform installer (strict runtime allowlist + ownership marker) |
| `.claude-plugin/` | Version source of truth (`plugin.json`) + marketplace metadata |
| `docs/examples/` | Anonymized, synthetic behavior illustrations (not oracles) |
| `docs/` | Installation, decision philosophy and architecture |
| `maintenance/` | Mechanical checks: frontmatter, installer test battery |

Internal development material — `evals/`, `internal/audits/`, `internal/archive/`,
`internal/source-of-truth.md`, and the eval runner tooling — lives only in the
development repository. The public distribution and runtime install exclude
these materials. See [the release checklist](RELEASE_CHECKLIST.md) for verification.
