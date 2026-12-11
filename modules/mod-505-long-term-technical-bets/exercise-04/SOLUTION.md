# SOLUTION — mod-505 exercise-04: Multi-Year Roadmap for a Long-Term Bet

> Read this *after* you have attempted the roadmap. The
> learning target is **durable planning under uncertainty**:
> whether you can lay out a 3–5 year roadmap whose milestones
> are observable, whose decision points are pre-committed, and
> whose indicators tell you whether the bet is still on-thesis
> *before* the budget cycle forces the question.

## 1. Solution overview

### What the exercise is asking for

A year-by-year roadmap for the long-term bet proposed in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) (or
an equivalent bet of your own) that:

1. **States a specific milestone per year** — not an activity,
   not a theme, but a shippable or measurable outcome.
2. **Attaches an indicator** to each milestone — the
   observable signal that tells you whether the underlying
   bet is still on thesis.
3. **Pre-commits a decision point** per year: at this year's
   checkpoint, what does "keep going," "amend," or "stop"
   look like?
4. **Separates leading indicators from lagging ones**.
   Leading indicators tell you where you're heading before the
   lagging metric confirms it.
5. **Shows the shape of the wind-down** if the bet is killed
   at any particular year.

The module-level solution in [`../SOLUTION.md`](../SOLUTION.md)
specifies the canonical shape:

| Year | Milestone | Indicator |
|---|---|---|
| 0 (now) | Bet committed; first investment | Team staffed; first deliverable |
| 1 | Proof of concept in production for one workload | Leading indicator metric moving |
| 2 | Production scale; first internal/external customers | Second indicator confirming trend |
| 3 | Expansion / external impact | Original bet validated or refuted |
| 4–5 | Scale or wind down | Outcome clear |

A passing roadmap uses this shape as scaffolding, instantiates
every milestone with specifics, and names at least one
decision point per year where the roadmap pre-commits to a
re-evaluation.

### What "passing" looks like

A reviewer should be able to answer "yes" to all of:

- Can a reviewer look at year N's milestone and say
  "achieved" or "not achieved" without interpretation?
- Is each indicator **observable** (metric, external audit,
  signed contract) rather than vibes-based?
- Is there a **year-N decision point** that commits what
  will happen if the indicator is red?
- Are **leading indicators separated from lagging
  indicators**?
- Is the **wind-down plan** present at the year-2 and year-3
  decision points, so that "stop" is not a surprise?
- Does the roadmap specify who **owns** each milestone?

A roadmap that reads as "we will work on this and over time
it will grow" fails. The point is the pre-commitment to
observability and decisions.

## 2. Worked answer or implementation

Below is a worked roadmap for the sovereign / regional
inference-infrastructure bet proposed in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).
The structure transfers to other bets; names and specifics
change.

### 2.1 Year 0 — commit and staff

**Outcome by end of year 0 (commit quarter):**

- Co-signed memo on file (CEO, CTO, CFO).
- Named team lead; initial 8 engineers in seats or offered.
- Named design-partner customer, with written design-partner
  agreement in draft (signature by early year 1).
- Legal engagement scoped and booked (hours, scope).

**Indicators:**

- *Leading*: offer-accept rate for the initial eight hires.
  Below 50% within 6 weeks of the roles being opened is a
  signal the bet does not have the recruiting credibility to
  execute; escalate before expanding the roles.
- *Lagging*: team at full headcount by end of year 0.

**Decision point:**

- Formal kickoff review at end of year 0 quarter. If the
  design-partner agreement is not signed and no replacement
  design partner is credibly in motion, defer public
  commitment beyond the executive team until that is
  resolved.

**Owner:** VP Engineering + Principal Engineer author.

### 2.2 Year 1 — first production use

**Outcome by end of year 1:**

- Control-plane product usable by the named design-partner
  customer in production for at least one real inference
  workload (not a demo).
- NIST AI RMF control-mapping export operational for one
  regulatory regime.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS mapping draft published to internal security
  partners.
  https://atlas.mitre.org/

**Indicators:**

- *Leading*: design-partner engineer-hours spent integrating
  per month. A monotone-upward trend indicates the product
  is becoming usable; a stall indicates the integration
  effort is larger than expected and year-2 customers will
  be slower than planned.
- *Lagging*: production-workload latency SLO in design-partner
  environment (specific target TBD in year 0 planning).

**Decision point:**

- End-of-year-1 kill-criteria checkpoint K1 from
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).
  Design-partner-in-production is the gate. "Nearly in
  production" is treated as "not in production" for this
  gate; the memo pre-commits to that.

**Wind-down posture if the gate is missed:**

- Pause expansion of headcount in Q1 of year 2; run an
  explicit 60-day re-plan; decide at day 60 whether to
  continue with a scoped-down bet (control plane for internal
  use only, for example) or to wind down.

**Owner:** Team lead + design-partner customer success lead.

### 2.3 Year 2 — multi-customer and external validation

**Outcome by end of year 2:**

- At least two additional paying customers signed and in
  production, across at least two distinct regions.
- Control-mapping export validated by at least one external
  auditor (signed off; author is not the auditor).
- Adversarial-resilience review completed with MITRE ATLAS
  as the reference catalogue, with any gaps logged as
  roadmap items for year 3.
- OWASP ML Top 10 application-level review complete for the
  control-plane product.
  https://owasp.org/www-project-machine-learning-security-top-10/

**Indicators:**

- *Leading*: pipeline of qualified prospects per quarter; a
  pipeline that is flat or shrinking by mid-year 2 indicates
  the market fit is weaker than year-1 success suggested.
- *Leading*: engineer-attrition rate inside the bet-team vs.
  the rest of the org. A spike indicates feedback-loop
  fatigue (see
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  for the counter-moves).
- *Lagging*: net revenue retention of the year-1
  design-partner customer (≥100% is the threshold; renewal
  and expansion rather than churn).

**Decision point:**

- End-of-year-2 kill-criteria review. The memo's five
  criteria are evaluated. If three of the five are missed,
  the pre-committed default is wind-down, not continuation.
  This is the most important date in the roadmap.

**Wind-down posture if the gate is missed:**

- Named redeployment paths from
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  §6: fold into internal governance layer; spin out advisory
  work; repurpose compute footprint. Which path depends on
  which criteria failed and which succeeded.

**Owner:** Team lead + CRO (for the paying-customer gate).

### 2.4 Year 3 — expansion or scale decision

**Outcome by end of year 3:**

- Revenue segment material enough to appear as a distinct
  line in the board financials (threshold pre-agreed with
  the CFO at commit; the memo should specify the number,
  the roadmap just refers to it).
- Operational burden characterized: cost-to-serve per
  customer, support-load per customer, incident rate per
  customer stable or improving.
- Clear statement of whether the original trend thesis
  (regulatory fragmentation of AI governance) is still
  holding; if not, what is actually happening.

**Indicators:**

- *Leading*: gross margin on the segment moving toward (or
  away from) the company's average gross margin. Convergence
  is the signal the bet is becoming a normal business.
- *Leading*: customer-reference willingness (customers
  publicly referenceable in marketing). A customer base that
  doesn't want to be referenced in year 3 is often buying out
  of necessity, not love; this complicates the year-4
  scale-up.
- *Lagging*: contribution to company-level revenue growth.

**Decision point:**

- Scale-up vs. wind-down call. Scale-up means the bet
  graduates from "a bet" to "a business line"; the roadmap
  exits here, replaced by normal BU planning.

**Wind-down posture if the gate is missed:**

- "Harvest" mode: maintain year-1/year-2 customers at a cost
  structure the segment can sustain, do not add customers,
  reassign expansion capacity to the next bet. Wind-down is
  not synonymous with shutdown.

**Owner:** VP Engineering + CFO + GM for the segment if the
scale-up decision is approved.

### 2.5 Years 4–5 — scale or finish winding down

If the year-3 decision is scale-up, the roadmap is replaced by
normal BU planning — the bet stops being a bet. If the year-3
decision was harvest or wind-down, years 4–5 are the orderly
completion of that, with a named date when the bet is formally
closed in the portfolio (see
[`../SOLUTION.md`](../SOLUTION.md) on bets that "become
indistinguishable from background activity" — avoid that
failure mode by closing explicitly).

### 2.6 The timeline table in one view

| Year | Milestone | Leading indicator | Lagging indicator | Decision | Owner |
|---|---|---|---|---|---|
| 0 | Team staffed; design partner signed; legal engagement scoped | Offer-accept rate ≥ 50% | Headcount at plan | Formal kickoff review | VP Eng + principal engineer |
| 1 | Design partner in production; AI RMF export for one regime | Design-partner integration hours trending up | Production SLO met | K1 kill-criteria checkpoint | Team lead + customer success |
| 2 | Two paying customers in two regions; external audit sign-off; ATLAS review; OWASP ML Top 10 review | Pipeline growing; low bet-team attrition | NRR ≥ 100% on year-1 customer | K1–K5 kill-criteria review; 3-of-5-missed → wind down | Team lead + CRO |
| 3 | Material revenue line item; cost-to-serve stable; trend thesis still holding | Gross-margin convergence; reference-willing customers | Contribution to revenue growth | Scale-up vs. wind-down | VP Eng + CFO + GM |
| 4–5 | Scale as a BU, or finish winding down | Segment-level BU metrics (if scaled) | Segment P&L (if scaled) | BU planning replaces roadmap | GM (if scaled); otherwise VP Eng |

## 3. Validation steps

A roadmap is validated against **observability** and
**pre-commitment**, not against a test suite.

1. **Each year has at least one observable milestone.** A
   milestone a reviewer can neither pass nor fail is not a
   milestone.
2. **Each year has at least one leading indicator** separate
   from lagging indicators. A roadmap that only names lagging
   indicators tells you where the bet is after it's too late
   to course-correct.
3. **Each year has a named decision point** with a
   pre-committed default action for the "indicator is red"
   case.
4. **Wind-down is specified at years 2 and 3**, not left
   vague. A roadmap that implicitly assumes the bet
   continues forever has not internalized the module's
   discipline that bets should end.
5. **Each milestone has an owner by role**. "The team" is
   not an owner.
6. **Dates are tied to the company's planning calendar**
   (fiscal year, quarter boundaries), not to abstract
   project months.
7. **Any projected number flagged as author-estimate**.
   Milestones involving customer counts, revenue, or margins
   should carry a provenance (CFO office, GTM plan, author
   estimate). Author-estimates for CFO-territory numbers get
   flagged with `<!-- needs-research: ... -->`.
8. **The roadmap is dated and owned.** Plan to re-review at
   every yearly decision point and once mid-year.

## 4. Rubric or review checklist

Grade on a 5-point scale per row. Pass threshold is 24 / 40
with no critical row below 3.

| # | Criterion | Scale 1–5 |
|---|---|---|
| 1 | Each year has an observable milestone *critical* | 1 = activity-list ; 3 = some milestones observable, some vague ; 5 = every year has a pass/fail milestone |
| 2 | Each year has at least one leading indicator *critical* | 1 = lagging only ; 3 = mixed but not separated ; 5 = leading and lagging separated and labeled |
| 3 | Each year has a pre-committed decision point *critical* | 1 = no decision points ; 3 = named but soft ; 5 = decision point with default action if indicator is red |
| 4 | Wind-down posture specified for years 2 and 3 | 1 = absent ; 3 = mentioned ; 5 = concrete redeployment plan tied to which criteria failed |
| 5 | Each milestone has a named owner by role | 1 = unowned ; 3 = ambiguous ownership ; 5 = specific role per milestone |
| 6 | Dates tied to planning calendar | 1 = abstract months ; 3 = quarters but detached from company cycle ; 5 = quarters aligned with company planning cycle |
| 7 | External-facing indicators present (auditor sign-off, signed contracts, external framework alignment) | 1 = internal metrics only ; 3 = one external ; 5 = multiple external anchors (AI RMF, ATLAS, audit, customer contracts) |
| 8 | Any uncertain number flagged with provenance | 1 = overclaims silently ; 3 = hedges verbally ; 5 = explicit provenance and `needs-research` markers where appropriate |
| 9 | Roadmap dated, owned, scheduled for re-review | 1 = static ; 3 = dated ; 5 = dated, owned, with a re-review cadence |

A perfect score is 45. A pass is 27 with no critical row below 3.

## 5. Common mistakes

- **Activity lists instead of milestones**: "In year 2 we
  will expand to multiple regions." Not a milestone — not
  pass/fail-able. The milestone form is "Two paying customers
  in two distinct regions by end of year 2."
- **Only lagging indicators**: revenue, net revenue retention,
  gross margin are all lagging. Without a leading indicator,
  you discover the bet is failing one year after it starts
  failing.
- **Soft decision points**: "we will re-evaluate" is not a
  decision point. "If K1 is not met, we pause expansion in
  Q1 and run a 60-day re-plan with a default of wind-down" is.
- **No wind-down plan**: the roadmap implicitly assumes the
  bet continues indefinitely. The module's discipline is that
  every bet ends, either by graduating to a BU or by being
  killed. Specify both exits.
- **Year 5 fantasy**: year 4 and year 5 forecasts that project
  specific revenue numbers tell you the author didn't believe
  the kill criteria would ever fire. Year 4–5 should state
  shape (scale as a BU, or finish winding down), not fake
  precision.
- **Owners that don't scale**: naming the principal engineer
  as the owner of every milestone means there is really no
  owner. Different milestones have different natural owners
  (team lead for product shipping; CRO for customer counts;
  CFO for financial thresholds).
- **Milestones that need interpretation**: if a reviewer has
  to ask "what counts as production?" the milestone was not
  specific enough. Specify the artifact (SLO met for
  consecutive two quarters; auditor sign-off letter on file).
- **No external anchors**: a roadmap whose indicators are all
  internal is vulnerable to drift in year 2. Anchoring at
  least one indicator to an external artifact (an external
  auditor, a published framework mapping, a signed customer
  contract) pins the roadmap to reality.
- **Not re-dating the roadmap**: a roadmap from year 0 that
  hasn't been touched in 18 months is almost certainly wrong.
  The re-review cadence is part of the roadmap.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level solution
  rubric; names the canonical roadmap shape (year 0 to year
  4–5) and the failure modes this exercise tests.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) —
  strategy memo whose horizon and kill criteria this roadmap
  instantiates year by year.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) —
  stakeholder map whose commitment artifacts carry the
  milestones in this roadmap.
- [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md) —
  presentation deck that summarizes this roadmap for a
  board-level audience.
- [`../../mod-501-technical-strategy/SOLUTION.md`](../../mod-501-technical-strategy/SOLUTION.md) —
  the shorter-horizon strategy framework whose planning
  cadence this roadmap extends.

### Official sources

- NIST AI Risk Management Framework (AI RMF 1.0) — the
  year-1 control-mapping export milestone is anchored on
  this framework.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — the year-2 adversarial-resilience review
  milestone is anchored on this catalogue.
  https://atlas.mitre.org/
- OWASP Machine Learning Security Top 10 — the year-2
  application-level review milestone uses this list.
  https://owasp.org/www-project-machine-learning-security-top-10/

### Practitioner implementation examples (not primary sources)

VeriSwarm's multi-year roadmap templates, where available,
may be useful as practitioner examples of the leading /
lagging indicator split described here. They are not
substitutes for primary sources on the external frameworks
cited as milestone anchors.
