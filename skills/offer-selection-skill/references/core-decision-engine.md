# Core decision engine — canonical execution semantics

> Single owner of *how to execute* an offer decision. Loaded for every decision.
> Provenance and the derivation history of these rules live in
> `internal/source-of-truth.md` (never loaded at runtime). Conditional priors and
> calibration anchors live in `references/priors-and-calibration.md`. Path-specific
> rules live in the `references/path-*.md` files. Do not restate this file's
> rules anywhere else; other files reference it.

## Contents

- [Execution order](#0-the-one-execution-order)
- [Iterative clarification](#iterative-clarification)
- [Rule priority](#rule-priority)
- [Budget and pre-output consistency](#budget)
- [Gates](#gates)
- [Gap and transformation](#gap-and-transformation)
- [Academic fit](#academic-fit)
- [Recognition and opportunity access](#recognition-and-opportunity-access)
- [Evidence state and decision sufficiency](#evidence-state-and-decision-sufficiency)
- [Research priority and stop](#research-priority)
- [Risk](#risk)
- [Score, equivalence, and priors](#score-and-equivalence)
- [Output](#output)

## 0. The one execution order

Run exactly one sequence:

**Stage 0 — Early hard-feasibility screening** → **Stage 1 — User and goal** →
**Stage 2 — Gap and transformation** → **Stage 3 — Exact-path eligibility** →
**Stage 4 — Target-market competitiveness** → **Stage 5 — Cost / ROI / risk** →
**Stage 6 — Subjective utility** → **Stage 7 — Recommendation and score mapping**.

A lower stage cannot repair a failed higher-layer gate, and no stage may be
skipped or reordered. Scores never generate or override the decision:
`Evidence → Recommendation → Score State → Score`. `Score → Recommendation` is
forbidden. Ranking, country, brand, and geography priors never enter before
their owning stage; eligibility precedes competitiveness.

- **Stage 0** handles only **already-confirmed** fatal constraints (above the
  Absolute Ceiling on confirmed figures, confirmed prerequisite failure,
  confirmed legal/registration/enrolment constraint). For anything unresolved:
  `Unknown ≠ Pass` and `Unknown ≠ Fail` — do not guess at Stage 0.
  In a multi-offer comparison, run this screen across every offer before making
  a shortlist. Do not first remove offers using a soft fit, brand, ranking,
  country, or curriculum judgment and thereby avoid evaluating their gates.
- **Stage 1** fixes the primary and secondary goal, the path, and the
  geographic intent: strong local stay / local-China dual track / return
  fallback / clear China return; employment / PhD / mixed. Intake groups are
  defined in `SKILL.md` (Minimal intake); this stage applies them, it does not
  restate them. Apply Iterative clarification when these inputs are insufficient.
- **Stage 2** diagnoses the Primary Gap and any decision-relevant Secondary
  Gap (credential, internship, technical, research, recruiting-readiness,
  language/local-market, work-authorization, budget), checks Academic fit, models each offer's
  transformation, and forms the Graduation Profile. Core question, employment:
  “After accepting this offer, what candidate does this user become, and how
  competitive is that candidate in the target market?” Core question, PhD:
  “What research candidate does this offer create, and does it materially
  improve research capital and access to the target PhD/academic path?”
- **Stage 3** applies every applicable gate for the exact path (see Gates),
  including whether a gate is in scope at all for that path and role. A user
  who cannot enter the applicant pool does not become competitive because the
  school is prestigious.
- **Stage 4** compares only eligible / conditionally eligible paths on
  target-market competitiveness (credential signal, internship capital,
  technical/research capital, recruiting readiness, accessible opportunity,
  target-market recognition, convertible network value; see Recognition and
  opportunity access).
- **Stage 5** analyzes total cost, Target Budget vs Absolute Ceiling,
  incremental cost/value, ROI, and Critical/Important/Notice risk. Budget Gate
  and ROI are separate analyses; do not double count. The mandatory
  operative-year calibration read in Budget precedes any cost conclusion here.
- **Stage 6** separates supported career/academic value, plausible long-term
  prestige or social capital, and subjective utility. When material, compare
  the explicit premium or sacrifice for brand, alumni identity, campus,
  learning style, city, lifestyle or risk preference. An explicitly valued
  preference can change the overall choice among feasible paths within the
  user's constraints; preserve any different career/academic conclusion.
  Surface relevant anchors or already-spent, irrecoverable costs in concrete
  terms. Do not infer motives or dismiss a deliberate preference.
- **Stage 7** checks one decision-changing counterfactual when meaningful:
  hold other facts fixed, change a plausible condition, and identify what
  would change (eligibility, direction, tier or nothing). Then apply Evidence
  state and decision sufficiency and Score and equivalence. Show the check
  only when it helps the user act.

## Iterative clarification

Ask about private facts only when ambiguity, missing details or a conflict
could change a gate, path, winner, equivalence, tier or decisive trade-off.
Do this before settling the affected judgment, including if a new ambiguity
arises later. Research public facts yourself (SKILL.md: Minimal intake).

State what is clear, explain the relevant distinction and ask one or two
neutral questions at a time. Adapt to the answers. Ask about actual outputs
or a concrete trade-off (e.g. a less aligned local job versus returning
home), never invented weights. Check conflicting goals or constraints with
the user. Do not choose priorities for them, steer, rank or score prematurely.

Stop when the decision is supported. Reuse settled answers unless contradicted.
If the user cannot or will not answer, or wants a best effort now, give
conditional branches, limits and reversal conditions. Apply Evidence state
and decision sufficiency. Only assume non-material details, explicitly.

## Rule priority

Physical/financial feasibility → exact-path eligibility → graduation-profile
transformation → target-market competitiveness → binding-gap resolution →
material opportunity and execution constraints → ROI/risk → subjective
utility → score mapping.

## Budget

### Cash arithmetic

For supplied figures, separate **eventual net cost** from **cash due at
each deadline**. Start with the stated original or remaining balance.
An applied deposit is part of tuition. When switching, subtract payments
already made from original cash and add back only refunds received by that
deadline. Include forfeited amounts in net cost. If refundability or timing
is missing, give the no-refund bound and the conditional bound (or formula).
Track the lowest available balance after each event. Credits on the same
day or in the same month cannot cover earlier payments. If order is unclear,
show the peak gap both ways. A hold restricts cash until release. Do not
charge the same living expenses twice. Never
treat a partial calculation as an all-in affordability decision.

### Affordability decisions

`Net Cash Cost = tuition + living cost + mandatory fees + other necessary cash expenses − scholarship/grant`.

Include insurance, visa, necessary travel/recruiting, and relocation under the
relevant cash term. Compare actual months, entry date and recruiting windows
as time costs. Add material opportunity cost to economic ROI only against a
feasible alternative (for example, forgone earnings or another offer); do not
double charge time already expressed in cash or monetized forgone earnings.
Compare cash cost to the cash ceiling. Exceeding the Target Budget requires a
premium-value explanation. Materially exceeding the Absolute Ceiling normally
fails the Budget Gate (fatal in Stage 0 only when the figures are confirmed).
When both are affordable, ask what incremental cost buys: credential
threshold, recruiting pool, internship access, location, research resources,
work rights, network, or experience. Cheapest is not automatically best.

**Financial resilience.** If material, compare payment dates with available
funds, timing of scholarships/financing, and pressure on study or recruiting.
A confirmed unavoidable shortfall at a required milestone can fail budget
feasibility even if the full-programme total fits. Test a realistic adverse
cash scenario (e.g. exchange rates, housing, funding, or a requested 20%
increase); identify headroom, actionable mitigation and residual risk.
A hypothetical stress overrun signals fragility, not confirmed infeasibility.
Never impose a universal buffer or count hypothetical costs as base spending.

Use the user's current all-in programme or destination range as primary
unless inconsistent or materially incomplete. Decompose and date it.
Never silently substitute a generic estimate or claim a confirmed total
from tuition plus speculative living costs.

**Mandatory read.** Before a cost conclusion for a covered operative year,
read “Operative-year all-in cost calibration” in
`references/priors-and-calibration.md`. It is a planning prior, never a
confirmed price or required starting total. Compare with an independently
built estimate for each offer: exact tuition, actual months, realistic local
housing (including an accessible fallback), other living costs, mandatory
fees, insurance, visa, travel, recruiting/relocation, FX uncertainty and
applicable awards. Do not scale fixed tuition by duration, substitute a
university minimum for realistic costs, or let a destination range erase
programme differences. Use the same standard without a calibration row.
Never borrow another country's total.

First test the lower bound: confirmed tuition and unavoidable fees less
the largest defensible applicable award. If it exceeds the Absolute Ceiling,
fail the gate even without a living-cost estimate. Never assume an uncertain
award to prove affordability. Tuition alone cannot establish all-in cost.
When tuition consumes most of the ceiling, include realistic city-specific
non-tuition ranges. If the whole plausible range materially exceeds the
ceiling, say so regardless of a convenient low midpoint.

### Mandatory pre-output consistency check

For each offer reconcile any total outside the applicable calibration and
any material disagreement with the user's range, component by component.
Better evidence may override calibration in either direction. Skipped
mandatory checks or unreconciled calibration departures cannot support a
Budget Gate verdict. Show disagreements, retain uncertainty ranges and
keep affected gates conditional.

Unknown items stay unknown. They block affordability only if they could
change it. Defensible bounds can settle the gate without exact figures.
A range crossing the Absolute Ceiling is unresolved, one wholly above
fails, and only a defensible range wholly within may pass. Check required
payment dates separately.

## Gates

Research applicable budget, credential, major, ranking/school-list,
graduation/fresh-graduate, age/degree/licensing/nationality/security, work
authorization, career feasibility, prerequisite, supervisor, funding, and
progression gates. Output `pass / conditional / fail / unresolved` with
evidence. Passing allows competition; it does not establish competitiveness,
incremental value or a reason to accept. If only one offer can enter the
target pool, distinguish “only feasible option” from an acceptance
recommendation. Justify the latter and its tier with that offer's own
transformation and cost, or leave the offer's value judgment conditional.
A confirmed failed gate closes the affected path regardless of preference.
Reopen it only on evidence that changes the gate, or assess a different
path when the user is considering it.

Named hard gates: Budget Gate; Credential Gate (degree, 留服 recognition,
awarding institution); Major Eligibility Gate (employer accepted-major
directory / 学科大类 / 专业名称); Recruiting Eligibility Gate (graduation date,
fresh-graduate identity, campus cycle); Career Feasibility Gate; Local-work
Gate (only in the relevant scenario). Unknown ≠ Pass; unresolved gates stay
`unresolved` with the reversal branches stated (see Evidence state and
decision sufficiency).

A gate can also be **not applicable** under the active path's own rules — for
example, a path rule stating that the Major Eligibility Gate does not bind a
defined role scope. Report that as "not applicable by the active path rule"
(or "pass by path rule") and keep the Evidence State honest: it is a rule
consequence, not an externally verified fact, and it must never be written as
if research had confirmed that employers accept any major. A gate may not be
declared not applicable merely because its outcome is inconvenient, and a path
may not import another path's gate.

**No-major role mode.** An engine state in which a defined role scope carries
no Major Eligibility Gate and degree-title fit is not a selection criterion. Which paths and role scopes activate it is declared by the path
files (`references/path-private-sector.md`); a user-supplied no-major hiring
constraint activates it independently. Core does not define the role taxonomy or preferences; apply the path's
selection rule and pre-output check.

Three-name separation is a hard analytical rule: programme English name ≠
Chinese credential-recognition name (留服 认证名称) ≠ employer accepted-major
category. Treat them as separate facts and state which are verified vs
unverified.

A published continuation / continuing-student / expected-graduation-date
mechanism proves only an administrative mechanism; it does not prove free
delay for recruiting or employer acceptance of a later campus cycle. Verify
permission, cost, and employer recognition separately.

Joint ventures are not one category: never apply a blanket discount. Verify
degree-awarding institution, diploma wording, parent-degree equivalence,
campus identity, 留服 treatment, ranking treatment, and target-market
recognition case by case. Examples and heuristics: `references/priors-and-calibration.md`.

## Gap and transformation

Transformation is baseline-dependent. Ordinary undergraduate → strong master's
can be material; the same master's on a strong undergraduate adds less; a
top-bachelor user may get no material upgrade from another taught master's for
pure China-return employment. Avoid downgrade for strong undergraduates, but
do not demand an upgrade with no career value. Judge only what the offer can
incrementally change; the undergraduate baseline is fixed.

Model each offer's real additions, never the label: institution/degree signal,
verified credential and major, internships/projects/research, recruiting
windows, language/local experience, work authorization, cost, fallback, and
option value. Accessible opportunity is not city opportunity and never
guarantees an internship or a job. Internship, network, city, and time count
only by accessible/convertible value; do not reward capital the user already
has. After sufficient strong relevant internships, the fourth/fifth ordinary
placement has low marginal value.

When timing matters, distinguish the graduation profile from what the
student can actually show at the relevant application or interview. Check
when individual work becomes usable. Compare feasible schedules on both
sides before adding hypothetical extensions, placements or later cycles.

## Academic fit

At transformation, check any decision-relevant gap between the user's
preparation and actual prerequisites, course rigor, teaching and assessment
format, or progression requirements. Ask whether a realistic bridge (timing,
support, workload and verification) makes the intended training and completion
achievable. Estimate how academic pressure affects internship, research and
recruiting windows. Evaluate GPA/assessment exposure only where it changes a
specific downstream path; avoid predicting grades from anecdotes or prestige.
Separate verified admission or progression requirements from predicted
academic execution risk and ordinary challenge. A confirmed failure of a
binding requirement invokes Gates; an admitted student with a difficult
course load instead gets a likelihood-sensitive transformation and risk
assessment, with a mitigation or a reversal condition where useful.

## Recognition and opportunity access

Distinguish published eligibility thresholds, verified recruiting
relationships/shortlists, target-market recognition, and longer-term prestige.
Use a relevant and dated overall or subject ranking (QS, U.S. News, THE,
ARWU, or another used by the market) as supporting evidence for the specific
claim. Near ranks alone do not separate outcomes. A material tier gap can
matter when target-market recognition corroborates it and it changes the
user's profile. Separate lived experience and brand preference at Stage 6.

For geography, trace **city opportunity → accessible opportunity → possible
outcome**. Check sector and employer concentration, recruiting connections,
industry activity, interview/recruiting and network access, then test actual
use against work rules, schedule, commute, language and preparation. Consider
local housing, commute costs and material safety constraints where relevant.
A supported, accessible programme–market mechanism can be decisive even
without past placement proof for this student. Geography alone supplies a
hypothesis (see Priors), and career/network access counts once through its
actual effect.

## Evidence state and decision sufficiency

Classify every decision-relevant volatile fact as:

- **Confirmed** — verified from an authority-grade source for the user's
  operative dates.
- **Unresolved** — cannot yet be verified. It stays unresolved; never paper
  over it and never guess.
- **Heuristic / Prior** — search hypothesis or experience prior; guides what
  to investigate or supports a bounded directional judgment, never a fact.

**`Confirmed` is claim-scoped, not source-scoped.** Verify the exact claim,
population, channel, programme/degree, jurisdiction and operative period.
A homepage, top-level domain, search result, source name or missing URL
cannot confirm a claim. Narrow partial support to what it proves and mark
the remainder unresolved.

- Internal recruitment does not prove campus eligibility. Programme pages
  do not establish the exact recognized Chinese credential. Work rights do
  not prove employability or long-term stay. A lab or faculty listing does
  not prove student access or supervisor recruiting.
- Third-party summaries (even quotations), forums, anecdotes, marketing
  and common knowledge are priors at most. Open and check the primary source.
- Date dynamic facts including fees, awards, structure, duration, recruiting
  eligibility, fresh-graduate status, accepted majors, credentials, visas,
  work rights, occupation lists, deadlines and graduation. Historical pages
  need current-cycle applicability. Access date is not operative date.

Then grade the decision impact of what is unresolved:

- **Critical uncertainty** — a different value could change eligibility, a
  hard gate, recommended vs not recommended, absolute budget feasibility,
  local feasibility, or PhD feasibility
  → **No Responsible Score Yet**. If a recommendation is still needed, give a
  **conditional recommendation** with explicit branches and state precisely
  how each unresolved fact could reverse it. Do not emit a false-precision
  integer.
- **Material uncertainty** — cannot change eligibility but could change
  relative winner vs equivalence, recommendation strength, or ROI while the
  offer remains on the same side of worth choosing vs not worth choosing
  → **Provisional Tier** (report the tier as provisional until resolved).
- **Non-material uncertainty** — a reasonable change cannot alter eligibility,
  winner/equivalence, tier, or critical risk
  → **Confirmed Score allowed**.

**Path Closure Test (eligibility branch).** Assess impact per offer and
path. An unresolved fact that could close the target applicant pool (e.g.
a named employer's major directory or a required graduation window) is
Critical, even when shared by both offers. An offer-wide constraint
such as budget applies to every path using that offer. Preserve the score
restriction on each affected path, show reversal branches and continue
judging unaffected options.

Loss of a replaceable cycle or channel within a viable broader path (e.g.
one autumn window in private-sector recruiting) is usually Material
execution risk if it affects the comparison, Non-material if it cannot.
It is Critical if the user depends on that window or losing it could
change whether to accept at all. Timing alone never determines the grade.

Use converging market observations and labelled priors where warranted.
Explain mechanism, confidence and reversal evidence. State directions
robust to plausible variation, qualify ones dependent on material
assumptions. Absence of exact data proves neither parity nor disparity.
**Confirmed Score requires decision-sufficient evidence, not complete
fact certainty.** A supported direction need not support an exact score.

## Research priority

Research only facts that may change a gate, the graduation profile, a
recommendation direction or tier, a material risk, or an equivalence result.
Order research by **highest decision value first**, not easiest-to-search
first. When an SOE/credential gate is involved, resolve the employer
accepted-major directory, credential requirement, ranking threshold, and
fresh-graduate rule before spending effort on QS number comparison, generic
city or curriculum pages, or brand anecdotes.

Evidence hierarchy (authority grade, highest first):

1. **Official / direct authority** — government, immigration, credential
   authority (留服), regulator, and target-employer official rules;
   university graduate school, programme, faculty, fee and calendar pages.
2. **Official outcome evidence** — official employment/placement reports,
   public placement, PhD placement, internal-transition rules.
3. **Reliable market / career data** — credible labor-market and career data.
4. **Alumni / professional-profile evidence** — dated, labeled as individual
   evidence.
5. **Reputable third-party analysis** — dated, labeled.
6. **Community evidence** (LinkedIn, forums, Reddit, 小红书) — operational
   reality checks only, labeled, never overriding contrary official rules,
   never generalized from one person to a fact.

A third-party or community source never substitutes for first-hand hard-gate
evidence that exists and is reachable. When official sources conflict, prefer
the more specific, newer, directly applicable source. When practical
experience and official rules disagree, label both “formal eligibility” and
“practical execution”.

Never hard-code tuition, duration, scholarship, deadline, graduation date,
continuation rules, credential recognition, ranking, employer eligibility,
target-school requirements, visa/work rights, occupation lists, curriculum, or
employment outcomes. Historical country and school heuristics are search
hypotheses, not facts. Attach research dates to volatile claims.

## Research stop

Stop when additional information no longer has sufficient value of
information — i.e., when:

- critical gates are confirmed or explicitly unresolved with branches stated;
- the primary gap is stable;
- the graduation profile is sufficiently clear;
- competitiveness is sufficient to judge;
- decision sufficiency is reached;
- new evidence is unlikely to change the recommendation or tier.

Stop encyclopedia-style search: irrelevant course detail, irrelevant ranking,
city encyclopedia, school history, and networking anecdotes that cannot
convert into candidate value. Research stop does not manufacture equivalence:
if evidence supports a material difference, stop and recommend directly; if
evidence supports outcome equivalence, enter Decision Equivalence.

## Risk

- **Critical**: affordability, credential/major/recruiting failure, unusable
  work rights, implausible path, or essential academic failure.
- **Important**: internship/readiness gap, immediate recruiting, weak
  technical/research preparation, local hiring/language/sponsorship
  difficulty, or high execution burden.
- **Notice**: course preference, lifestyle, networking style, or minor
  administration.

State mechanism, evidence status, control, and realistic mitigation for risks
that matter to this user.

## Score and equivalence

Score meaning: `score = how worth choosing this offer is FOR THIS USER and
goal`, not school quality and not a rank normalized against the available set.
The same offer can score very differently for different users; having only two
ordinary offers does not make the better one a 90.

Score bands (decision-result mapping only):

| Score | Tier |
|---:|---|
| 90–100 | 强推荐 (strongly recommended) |
| 80–89 | 推荐 (recommended) |
| 70–79 | 可以考虑 (consider) |
| 60–69 | 谨慎 (cautious) |
| <60 | 不推荐 (not recommended) |

Reserve 90+ for rare, strongly aligned offers with passed gates, material
transformation, attractive ROI, and no unresolved critical risk. A failed
decisive gate caps the path recommendation. A small 1–3 point difference—and
even a 4-point difference—without substantive evidence is no clear difference.
Evidence difference > numerical difference.

**Decision Equivalence**: when gates, target-market tier, graduation profile
and expected outcomes are materially similar, report that outcome comparison.
A material cost difference or supported user preference may still produce an
overall acceptance recommendation; explain the mechanism and distinguish
career/academic parity from overall equivalence. When no material overall
difference is supported, show the trade-offs and leave the choice open. If two
offers fail different decisive gates, or every offer is weak
(low ROI, no upgrade, over budget, cannot repair the binding gap), say so:
“none recommended” is a valid answer, as are work-first, gap, reapply,
continue-applying, and change-target.

### Recommendation–Score Consistency

Map the recommendation to scores only after deciding. Never express
more separation than the evidence supports. For Decision Equivalence
on a path, keep scores close and within the same tier. A weak preference
can be stated directly. Never define equivalence by numerical distance.
If evidence supports a material tier difference, revisit the equivalence
judgment rather than compressing scores.

## Priors as conditional evidence

Geography, country, school, and ecosystem priors act only through an evidenced
mechanism, never as fixed points (`USA +N` and country bonus designs are
forbidden):

> Programme evidence > geography prior  
> Eligibility > brand prior  
> User-specific transformation > country prestige  
> Target-market recognition > generic global ranking  
> Evidence difference > country stereotype

Bare country/geography priors may break close ties only when their mechanism
is realistically accessible. Case-specific evidence of a material accessible
opportunity belongs in the affected transformation or competitive factor.
Market-specific recognition priors have the separate evidence
ladder in `path-private-sector.md`: they may support a labelled, provisional
recognition judgment without an employer list, but never become a verified
employer rule. Apply the uncertainty mapping to their decision impact. Do not count the same lab density, industry access, brand, ranking, or
country evidence twice under different labels (anti-double-counting). The
labelled prior definitions, boundaries, and calibration examples live in
`references/priors-and-calibration.md`; route to them only when the trigger fires.

## Output

Follow the output contract in `SKILL.md`; this section does not duplicate it.
