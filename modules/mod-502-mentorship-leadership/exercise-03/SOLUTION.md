# Exercise 03 — Stakeholder Mapping: The Development Ecosystem

> Companion reference for
> `lessons/mod-502-mentorship-leadership/exercises/exercise-03-stakeholder-mapping.md`.
> Read the module-level [SOLUTION](../SOLUTION.md) first — the
> mentorship ecosystem has a **manager relationship** at its
> center, and ignoring that is the top failure mode.

## 1. Solution overview

The deliverable is a stakeholder map for the mentorship strategy
from [exercise-02](../exercise-02/SOLUTION.md). It is a
**development ecosystem map**, not a technical-coalition map:
the goal is to name the humans who shape whether the
mentorship actually produces growth, and what the author will
do to keep that ecosystem healthy.

The module-level
[SOLUTION](../SOLUTION.md#stakeholder-mapping-exercise-03-the-development-ecosystem)
names the four classes of stakeholder that shape the
engineering culture:

- Other principals and staff engineers (your peers).
- Engineering managers (of the mentees).
- The engineers being mentored (they have agency).
- Promotion committees (they read the support signal).

A correct map:

- Names at least one specific person (or clearly-labeled role)
  per class.
- Surfaces the **manager relationship** for every mentee
  explicitly.
- Distinguishes **agreement** (intellectual: "I think this is
  a good development plan") from **buy-in** (emotional: "I
  will stand behind you with my political capital").
- Notes who the mentee is *not* connected to and plans a
  bridge.

This exercise is graded against a rubric and does not produce
runnable code.

## 2. Implementation — worked exemplar sketch

Continuing the mentorship strategy from
[exercise-02](../exercise-02/SOLUTION.md). Names are
illustrative role labels; a real submission uses real people.

### 2.1 The stakeholder map

For brevity, the exemplar focuses on one mentee from
exercise-02 (E1 — training-infra tech lead, targeting staff
engineering) and lists the ecosystem around that single
relationship. A real submission would cover all active
mentees at this level of detail.

| Class | Who (role) | What they care about | Current state | Needed state | If not bought in, failure mode |
|-------|------------|----------------------|---------------|--------------|-------------------------------|
| Peer principal | Serving-infra principal engineer | Consistency of the staff-engineer bar across AI-platform teams. | Neutral; hasn't worked with E1. | Co-reviewer on one of E1's upcoming cross-team designs. | Staff promo committee sees only one principal's perspective on E1; packet reads as advocacy, not consensus. |
| Peer staff eng | Data-platform staff engineer | Whether E1's projects respect data-platform ownership boundaries. | Mildly skeptical after a scoping disagreement last quarter. | Active collaborator on at least one joint design. | E1's cross-team work gets quietly resisted; promo-time visibility drops. |
| E1's engineering manager | Training-infra EM | E1's team load; headcount risk if E1 moves to staff scope. | Supportive; wants clarity on time I'm spending with E1 vs team's priorities. | Co-signer on E1's growth plan; weekly async update (2 lines) from me on what I covered. | EM feels sidelined; passes that feeling to E1; creates loyalty conflict. |
| Mentee (E1) | Training-infra tech lead | Honest feedback; promotion to staff; not getting pigeonholed. | Engaged; sometimes confuses mentorship for performance review. | Explicit understanding that the relationship is advisory, exits at promo decision. | Tries to use me as a pre-promo rehearsal space instead of a judgment-transfer relationship. |
| Mentee's team | Training-infra senior ICs | Whether E1 still shows up for team design reviews when the mentorship pulls focus. | Noticing E1's extra meetings. | No perceived drop in E1's local engagement. | Team reads E1 as "leaving," which becomes self-fulfilling. |
| Promo committee | Staff-eng committee chair (AI platform) | Breadth, cross-team impact, principled technical judgment. | No current data point on E1. | Two dated artifacts (design doc, post-mortem) in the committee's packet template before cycle open. | Packet lands at committee cold; committee has no prior context. |
| Promo committee reader | Rotating staff-eng-committee reader | The usual signals: judgment, scope, influence. | N/A — rotates. | The packet should be pre-readable without context. | Reader scores E1 low on influence because the artifacts aren't contextualized. |
| Org principal community | Monthly principal-engineer reading group | Whether E1 is visible outside own team. | E1 has attended twice, not presented. | E1 presents one 15-min at the next meeting. | E1 remains invisible outside the team; "staff-engineer altitude" claim is undocumented. |
| External network | Industry peers (NIST / MLOps community, OSS communities) | N/A — bridges E1 to perspective outside the firm. | E1 has no external talk / OSS footprint. | At least one external touch over the mentorship window (talk, OSS PR, review). | Mentorship stays parochial; E1 learns the org's taste, not the industry's. |

### 2.2 The manager relationship (specifically)

The module-level SOLUTION flags the **manager relationship**
as the most-neglected link in principal-engineer mentorship.
What I am committing to, concretely:

- Introductory meeting with E1's EM before week 4 of the
  mentorship. Co-authored one-page "what we're doing and why"
  document, signed by both of us.
- **No private channel** for performance-adjacent material
  with E1 that cuts the EM out. If E1 brings up a
  career-trajectory decision that overlaps the EM's role, the
  response is "that one goes to your EM; I'll back you if you
  want prep for the conversation."
- A 2-line **monthly async update** from me to the EM: what
  topics we covered, whether the time budget is stable.
  Specifically **not** a status report on E1's progress —
  that would be undermining the EM.
- Pre-brief the EM, not blindside, on any cross-team
  conversation I set up for E1.

The point is not bureaucracy; it is that an EM who feels
sidelined will protect their relationship by pulling E1 back,
and the mentorship will quietly erode.

### 2.3 Agreement vs. buy-in

Per the module SOLUTION, agreement is intellectual, buy-in is
emotional. Applied per row:

- The peer principal and peer staff engineer are candidates
  for **agreement without buy-in** — they will support the
  framing but won't spend political capital.
- The EM and the mentee are the two critical **agreement +
  buy-in** relationships. If either is missing the emotional
  support, the mentorship runs on fumes.
- The promo committee chair is a case where **agreement is
  sufficient** — the chair should not be emotionally invested
  in any one candidate's trajectory.

### 2.4 Engagement sequence

1. **Confirm the mentee's own commitment** — have a scoping
   conversation with E1 that names the exit criterion and the
   non-management framing. See
   [exercise-02](../exercise-02/SOLUTION.md) §4.
2. **Pre-brief the manager** (same week). The manager must
   hear the arrangement from me and E1 together, not from E1
   alone.
3. **Pre-brief one peer principal** (next two weeks). Co-review
   is lighter-weight than co-sign and gets the ecosystem moving.
4. **Register the relationship with the promo committee chair**
   once (not a sales pitch — a data point).
5. **Introduce the mentee to one external touchpoint** within
   the first quarter (reading-group talk, OSS review, industry
   meetup).

The ordering is **mentee → manager → peers → formal
committees → external**. Any inversion (e.g., committee before
manager) signals a sponsorship move, not a mentorship move,
and will damage the ecosystem.

### 2.5 Counter-ecosystem (who would quietly push back?)

A useful discipline: name the one or two people who might
work *against* the relationship, even unintentionally.

- A peer staff engineer who sees the mentorship as a
  statement that E1 will out-rank them.
- A tech-lead-adjacent manager who assumed E1 would become
  an EM report and views staff-track promotion as losing a
  future EM candidate.

Both get specific handling: a conversation that names the
dynamic, not a hope that they'll come around.

### 2.6 Ecosystem health indicators

Signals the ecosystem is healthy:

- E1's EM proactively flags growth opportunities they think
  the mentorship should cover.
- Peer principals are the ones initiating co-review on E1's
  designs.
- E1 is answering E1's team's questions in E1's own voice,
  not quoting me.

Signals the ecosystem is failing:

- E1's teammates are asking why E1 is in so many meetings.
- E1's EM stops copying me on growth-plan updates.
- E1 forwards me performance-adjacent messages their EM
  should be seeing.

## 3. Validation steps

1. **Class-coverage test.** The map has at least one entry in
   each of the four classes from the module SOLUTION: peer
   principals/staff, engineering managers, the mentees
   themselves, promotion committees. Plus the environment
   layer (team, external).
2. **Manager-relationship test.** Section 2.2 (or equivalent)
   exists. If the map does not name what the author will do
   to keep each mentee's EM on side, it is missing the most
   important link.
3. **Named-person test.** Every row names a real person or a
   clearly-identifiable role. Generic "engineering
   leadership" fails.
4. **Agreement/buy-in test.** The distinction is applied per
   row, and at least one row is tagged "agreement without
   buy-in" or "buy-in without agreement" with an explicit
   plan for the fragility.
5. **Sequence test.** The engagement order is mentee-first,
   manager-second, peers-third, committees-fourth. Any
   inversion needs an explicit justification — otherwise it
   reads like sponsorship, not mentorship.
6. **Counter-ecosystem test.** Section 2.5 (or equivalent)
   names at least one person who could work against the
   mentorship, even unintentionally. If no such person is
   named, the author has not thought about how ecosystems
   actually fail.
7. **Health-indicator test.** Section 2.6 names at least two
   leading indicators that the ecosystem is failing, so the
   author can revise the plan before damage compounds.

## 4. Rubric

Score each dimension 0-3; passing is ≥ 11 total with no
dimension at 0.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|-----------|---|---|---|---|
| 1 | Coverage | Misses a required class. | All classes present but one is a single generic row. | All classes present with specific entries per mentee. | All classes present + at least one "non-obvious" stakeholder (external community, promo reader, counter-coalition member) with a plan. |
| 2 | Manager relationship | Not addressed. | Mentioned but no mechanism. | Mechanism present (intro meeting + cadence). | Mechanism + explicit rules on what information *doesn't* cross from mentor to EM (and vice versa). |
| 3 | Agreement vs. buy-in | Not distinguished. | Mentioned once. | Applied per row. | Applied per row + at least one row flagged as fragile + mitigation. |
| 4 | Engagement sequence | Not present or alphabetical. | Present, no justification. | Mentee-first with justification. | Mentee-first + each step's purpose + at least one inversion is explicitly rejected ("I will not brief X before Y, because …"). |
| 5 | Failure modes | Generic ("misaligned"). | Concrete for some rows. | Concrete for all rows. | Concrete + leading indicator that the failure is starting (not only lagging). |
| 6 | Counter-ecosystem | None. | Named without plan. | Named + handling. | Named + handling + explicit acknowledgment that the counter-ecosystem is legitimate (not a villain). |

Pass thresholds:

- **< 9** — return for rewrite; most common weakness is
  dimension 2 (manager relationship missing).
- **9-11** — accept with revisions.
- **12-15** — accept.
- **16-18** — curriculum exemplar.

## 5. Common mistakes

1. **Skipping the manager.** The mentee's EM is missing from
   the map. The mentorship may do fine for a quarter, then
   collapses the first time the EM feels sidelined. See
   module
   [SOLUTION](../SOLUTION.md#stakeholder-mapping-exercise-03-the-development-ecosystem).
2. **Treating the mentee as a stakeholder-in-name-only.** The
   mentee is listed, but there is no plan for their own
   buy-in. Mentorship is a partnership; if the mentee's
   agency is not on the map, it will reassert itself in some
   other way.
3. **Sponsorship-shaped sequencing.** Briefing the promo
   committee chair before the mentee's EM. The chair reads
   this as campaigning; the EM reads it as going over their
   head.
4. **No external touch.** The ecosystem is entirely internal.
   The mentee learns only this org's taste and never
   develops industry calibration — see module
   [SOLUTION](../SOLUTION.md#when-to-go-beyond-this-module).
5. **No counter-ecosystem.** Every stakeholder is listed as
   broadly supportive. If no one on the map is an obstacle,
   the author has underspecified the ecosystem.
6. **Static map.** No cadence for revisiting. The ecosystem
   moves as the mentee grows; the map is stale by week 10 if
   never updated.
7. **Mentor-as-conduit.** The map treats the mentor as the
   person who routes every piece of information between
   mentee, EM, peers, committee. This is extractive for the
   mentor and infantilizing for the mentee.

## 6. References

Framework references:

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  The "Govern" function names cross-functional engagement
  and clear role assignment as prerequisites for operating
  AI responsibly; the development ecosystem is a
  concrete instance of Govern at the mentee-growth altitude.
- MITRE ATLAS — <https://atlas.mitre.org/>. For AI-system
  mentorship, the shared vocabulary ATLAS provides lets the
  mentor, EM, and peers reason about the same failure
  modes — a mentorship map that connects stakeholders only
  through informal chat misses the artifact layer that
  prevents drift.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Analogue for ML-specific failure modes the mentee should
  be building shared vocabulary around with peers.

Local context:

- Module-level framing on the four stakeholder classes and
  the manager failure mode:
  [SOLUTION](../SOLUTION.md#stakeholder-mapping-exercise-03-the-development-ecosystem).
- Upstream artifact this map operates on:
  [exercise-02 mentorship plan](../exercise-02/SOLUTION.md).
- Downstream artifact the ecosystem backstops:
  [exercise-04 mentee roadmap](../exercise-04/SOLUTION.md).
- Communication artifact that reports progress through the
  ecosystem:
  [exercise-05 engineering review](../exercise-05/SOLUTION.md).
