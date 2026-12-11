# SOLUTION — mod-505 exercise-03: Stakeholder Mapping for a Long-Term Bet

> Read this *after* you have attempted the stakeholder map. The
> learning target is **coalition design**: whether you can look
> at a proposed multi-year bet and name the specific people (by
> role), identify what each cares about, predict how they will
> behave under budget stress, and specify what documented
> commitments and feedback loops keep the bet alive across
> organizational cycles that would otherwise kill it.

## 1. Solution overview

### What the exercise is asking for

A stakeholder map for the long-term bet proposed in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) (or
an equivalent bet of your own) that:

1. **Identifies each stakeholder role** that can make or break
   the bet over its full horizon.
2. **Classifies each role** by interest (what they want) and
   influence (what they can do about it).
3. **States the explicit commitment** needed from each role,
   *in writing*, with revisit cadence.
4. **Predicts the pressure points** — the moments in the
   organizational calendar (budget cycle, re-org, board
   meeting) where each stakeholder is most likely to
   deprioritize the bet.
5. **Names the counter-moves** — what communication, forum, or
   escalation keeps the commitment intact at those pressure
   points.

The module-level solution in [`../SOLUTION.md`](../SOLUTION.md)
names five stakeholder groups: CEO / CTO, CFO, board,
executing engineering team, and adjacent teams. A passing
stakeholder map covers all five groups and adds any
bet-specific additions (e.g., General Counsel for regulated-
industry bets, OSPO for OSS-heavy bets, head of a specific BU
whose roadmap depends on the bet).

### What "passing" looks like

A reviewer should be able to answer "yes" to all of:

- Is every stakeholder role named with enough specificity that
  a successor could pick up the map and know who to talk to?
- Is the **commitment required** from each stakeholder written
  as a document, forum, or ritual — not as "they support
  this"?
- Are the **pressure points** in the organizational calendar
  named with real dates (quarter boundaries, budget cycle,
  planning cycle)?
- Does the map distinguish between stakeholders whose
  **absence of support** kills the bet and stakeholders whose
  **presence of opposition** kills it?
- Is there an **engineering-team communication plan** that
  acknowledges the long-bet feedback-loop problem?

A map that reads as "we need buy-in from these people" with
no specifics of how buy-in is instrumented fails.

## 2. Worked answer or implementation

Below is a worked stakeholder map for the sovereign /
regional inference-infrastructure bet proposed in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).
The structure transfers to other bets; names and specifics
change.

### 2.1 Stakeholder matrix

| Stakeholder role | Interest | Influence | Default disposition | Required commitment |
|---|---|---|---|---|
| CEO | Strategic positioning; board narrative | Can veto; must sustain narrative over years | Favorable at commit, drift-prone | Signed-off memo; a named spot in the quarterly executive agenda |
| CTO | Technical direction; author of the bet's technical thesis | Owns the roadmap for the bet | Favorable if originator; divided if inherited | Written OKRs that reference the bet; co-signer on memo decisions |
| CFO | Capital allocation; unit economics; downside protection | Controls budget; can pull funding mid-cycle | Skeptical by default | Dated kill criteria; agreed exit plan; capex envelope approved |
| Board (for the largest bets) | Enterprise value; narrative externally; downside risk | Can require wind-down | Variable; typically risk-averse during downturns | Briefed at commit; quarterly update line item; no surprises |
| VP Eng / executing team lead | Delivery; team morale; career risk for themselves | Operates the team; can resign and take key people | Favorable if seen as career-forming; resentful if seen as burden | Explicit staffing commitment; promo criteria calibrated to long-bet work |
| Executing engineering team | Doing interesting work; career progression; stable context | Collective ability to quit or silently disengage | Favorable at start; attrition risk by month 18 | Explicit narrative that this is a multi-year bet; career-visible contributions |
| Adjacent team leads whose roadmap depends on the bet | Their own deliverables; predictability | Can route around the bet if it slips, invalidating its leverage | Hopeful but hedging | Documented interface contract; defined contingency path if the bet slips |
| General Counsel / Legal | Risk; defensibility; regulatory posture | Can block go-to-market; required for regulated-industry bets | Supportive but slow | Scoped engagement hours booked in year 1; sign-off on regulated-market approach |
| Head of Product / sales leaders | Revenue in their quarter; pipeline | Cross-functional support for GTM when the bet is ready | Skeptical if revenue is distant | Honest timeline on when the bet is sellable; no inflation of early milestones |
| Customer design partner(s) | Their own problem solved | External validation (or invalidation) at year 1 | Interested; patience-limited | Written design-partner agreement; dated milestones they signed |

### 2.2 Interest / influence quadrant

A simpler 2×2 for communication purposes. Mapping the roles
above:

```
High influence
┌─────────────────────────┬─────────────────────────┐
│ Manage closely          │ Keep satisfied          │
│ (high interest)         │ (lower interest)        │
│                         │                         │
│ CEO, CTO, CFO           │ Board, General Counsel  │
│ VP Eng,                 │                         │
│ executing team lead     │                         │
├─────────────────────────┼─────────────────────────┤
│ Keep informed           │ Monitor                 │
│ (high interest)         │ (lower interest)        │
│                         │                         │
│ Executing team,         │ Head of Sales (early),  │
│ adjacent teams,         │ non-adjacent BU leads   │
│ design partners         │                         │
└─────────────────────────┴─────────────────────────┘
                                         Low influence
```

Quadrant placement should be re-done at least yearly. A
stakeholder's position moves (e.g., the Head of Sales moves
from "monitor" to "keep satisfied" when the bet enters a
GTM window). Static maps lie by year 2.

### 2.3 Commitment artifacts

For each high-influence stakeholder, name the **document or
forum** that carries the commitment. Verbal support decays.

- **CEO, CTO, CFO**: a co-signed one-pager at commit time
  that states the bet, the horizon, the kill criteria, and
  the opportunity-cost list. Stored where executive
  decisions are archived. Revisited at each kill-criteria
  checkpoint.
- **Board**: a dedicated agenda line item at the first board
  meeting after commit; a standing status line in the
  quarterly update thereafter. Surprises at the board level
  are what kill long bets, so the status line must exist
  even in uneventful quarters.
- **VP Eng / team lead**: OKRs that reference the bet by
  name; promo criteria for people on the team that credit
  long-bet-shaped work (e.g., infrastructure that doesn't
  ship customer-facing features in a given quarter).
- **General Counsel**: scoped engagement memo signed at the
  start of year 1 that books legal hours for regulatory
  review work; without this, legal becomes an
  availability-blocked dependency.
- **Design partner**: written design-partner agreement with
  dated milestones that both sides have signed. The
  design-partner relationship is the external kill-criteria
  checkpoint K1 from
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).

### 2.4 Pressure-point calendar

The long-bet killers are rarely surprises. They land at
predictable moments:

| Quarter / event | Risk to the bet | Counter-move |
|---|---|---|
| Annual budget planning (typically Q4) | CFO revisits capex and may propose cut if company-wide cost pressure is rising | Have kill criteria review scheduled *before* budget planning so the bet enters planning with a signed-off status |
| Year-end exec reorg (common) | CTO or VP Eng changes; bet's sponsor leaves | Memo at commit time explicitly notes the bet's sponsorship chain and the artifact (co-signed one-pager) that transfers across sponsors |
| Mid-year sales push | Head of Sales / CRO lobbies for near-term engineering capacity | Documented OKR commitment that the bet-team's capacity is not reassignable except via kill-criteria review |
| Board meeting after a bad quarter | Board asks why capex is still flowing into a long-horizon project with no revenue | Standing status line + dated kill criteria + "here's why we're still on plan"; without this, the ask lands as a surprise |
| Platform/vendor shift (unpredictable timing) | The underlying trend accelerates or reverses | Quarterly trend-review on the bet; kill-criteria K5 in exercise-02 is this check made explicit |
| 18-month mark for the executing team | Team attrition from long-feedback-loop fatigue | Explicit long-bet narrative; promo cases built on long-bet contributions; mid-bet rotation into adjacent work where appropriate |

A stakeholder map without a pressure-point calendar is
decorative. The calendar is where the map earns its keep.

### 2.5 Engineering-team communication plan

The executing engineering team is the stakeholder most often
mishandled. They need:

1. **Explicit long-horizon framing at kickoff.** Say out loud
   that this is a 3-year bet; you will not know for 12 months
   whether it is working; the company has pre-committed to
   re-evaluation at year 2.
2. **Interim milestones that are themselves worth being
   proud of.** Long bets with no interim wins create
   demoralized teams. The design-partner milestone, the
   control-mapping export, the first production deployment
   are all shippable artifacts the team can be recognized for.
3. **Promo-case calibration.** Work with HR / people
   leadership so that engineers on the bet are not
   disadvantaged in promotion cycles for lacking the kind of
   short-cycle customer-facing metrics their peers have. If
   this isn't done, the senior engineers on the team quietly
   transfer.
4. **An explicit kill plan the team hears about first.**
   Engineers discover a project is being killed through the
   grapevine more often than they should. A long bet that the
   team hears about being killed from Slack rumors poisons
   the relationship for every future long bet.
5. **Rotation and succession.** Three years is long enough
   that an engineer might want out, or might outgrow the
   role. Plan rotations in advance so the bet survives
   individual team changes.

## 3. Validation steps

1. **Every stakeholder role is specific.** "The CTO" is
   specific; "leadership" is not.
2. **Each high-influence stakeholder has a written
   commitment artifact** named (a one-pager, OKR, signed
   agreement, agenda line item). If the only artifact is "a
   conversation they had," the commitment is fragile.
3. **The pressure-point calendar has dates**, not just event
   types. Replace "budget season" with the specific quarter
   it hits in your org.
4. **The map distinguishes active support vs. absence of
   opposition.** Some stakeholders need to actively champion;
   others only need to not veto.
5. **The engineering-team plan addresses promo, feedback-loop
   fatigue, and succession explicitly.** If any of the three
   is missing, the plan isn't done.
6. **Any inferred stakeholder disposition is flagged.** You
   do not always know what someone will do; where you are
   guessing, say so with a
   `<!-- needs-research: confirm with X -->` marker.
7. **The map is dated and has an owner.** Stakeholder maps
   decay fast; a 12-month-old map is probably wrong.

## 4. Rubric or review checklist

Grade on a 5-point scale per row. Pass threshold is 24 / 40
with no critical row below 3.

| # | Criterion | Scale 1–5 |
|---|---|---|
| 1 | All five module-named stakeholder groups covered *critical* | 1 = fewer than three ; 3 = all five mentioned ; 5 = all five plus bet-specific additions |
| 2 | Each high-influence stakeholder has a named commitment artifact *critical* | 1 = none ; 3 = some artifacts, some verbal ; 5 = every high-influence role has a document/forum |
| 3 | Pressure-point calendar present, with dated events *critical* | 1 = none ; 3 = event types but no dates ; 5 = dated events tied to the org's actual calendar |
| 4 | Interest vs. influence distinguished | 1 = collapsed ; 3 = acknowledged ; 5 = separate columns, each role placed on both axes |
| 5 | Active-support vs. absence-of-opposition distinction made | 1 = absent ; 3 = implicit ; 5 = explicit per stakeholder |
| 6 | Engineering-team plan addresses promo, feedback-loop fatigue, succession *critical* | 1 = treats team as a single unit that supports ; 3 = addresses one of the three ; 5 = addresses all three with concrete steps |
| 7 | Adjacent-team contingency documented | 1 = ignored ; 3 = named but vague ; 5 = documented interface contract plus contingency path |
| 8 | Map dated, owned, and scheduled for re-review | 1 = static ; 3 = dated but no re-review cadence ; 5 = dated, owned, with quarterly re-review commitment |
| 9 | Inferred dispositions flagged with `needs-research` | 1 = overclaims silently ; 3 = hedges verbally ; 5 = explicit markers that block auto-merge |

A perfect score is 45. A pass is 27 with no critical row below 3.

## 5. Common mistakes

- **No CEO/CTO artifact**: the most common failure. Verbal
  support from the CEO evaporates in the first budget cycle
  that gets tight. Without a signed memo or one-pager, the
  bet dies with the first sponsor change.
- **Treating the engineering team as a monolith of
  supporters**: the team will have different dispositions
  per engineer, and the kill signal often comes from senior
  engineers quietly transferring out. The plan must address
  individuals, not just "the team."
- **Verbal commitments only**: "they are supportive" is not a
  commitment. The map must name what artifact carries the
  commitment.
- **No pressure-point calendar**: without this, the map is a
  snapshot. The map earns its keep by anticipating the
  predictable moments where the bet is at risk.
- **Missing the legal / compliance stakeholder** on bets that
  touch regulated markets: legal becomes the critical-path
  dependency in year 2, and if their engagement is not
  booked in year 1 it will be unavailable in year 2.
- **Flat stakeholder list**: a list without an interest /
  influence quadrant does not help with where to spend
  communication energy.
- **No succession plan on the engineering side**: three years
  is long enough that a given engineer may leave or grow out
  of the role. If the plan doesn't pre-stage rotation,
  departures look like crises.
- **Not revisiting the map**: stakeholder dispositions change.
  A six-month-old map that hasn't been re-reviewed is often
  wrong in exactly the places it needed to be right.
- **Missing the "no surprises at the board" discipline**:
  boards tolerate long-horizon spending when they're kept in
  the loop. They end long-horizon spending when they first
  hear about the problem in a bad quarter.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level solution
  rubric; names the five stakeholder groups and the
  coalition-work expectations.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) —
  strategy memo whose §8 decisions depend on the stakeholder
  commitments mapped here.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) —
  roadmap whose yearly decision points are instrumented by
  the commitment artifacts in this stakeholder map.
- [`../exercise-05/SOLUTION.md`](../exercise-05/SOLUTION.md) —
  presentation deck that uses the stakeholder analysis to
  shape the board-level narrative.
- [`../../mod-503-cross-org-initiative/SOLUTION.md`](../../mod-503-cross-org-initiative/SOLUTION.md) —
  the cross-org coalition framing that this module's
  long-bet coalition work inherits from.

### Official sources listed in the work packet

- NIST AI Risk Management Framework (AI RMF 1.0) — relevant
  when the bet concerns AI systems and the stakeholder map
  must include a governance / risk function.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — relevant when the bet concerns ML
  infrastructure whose adversarial-resilience posture maps
  into the risk function's concerns.
  https://atlas.mitre.org/
- OWASP Machine Learning Security Top 10 — relevant for the
  security-office stakeholder's concerns on ML-system bets.
  https://owasp.org/www-project-machine-learning-security-top-10/

### Practitioner implementation examples (not primary sources)

VeriSwarm's long-horizon stakeholder-engagement playbook
materials, where available, may be useful as practitioner
examples of the forums and rituals described here. They are
not substitutes for primary sources on governance or
risk-framework requirements.
