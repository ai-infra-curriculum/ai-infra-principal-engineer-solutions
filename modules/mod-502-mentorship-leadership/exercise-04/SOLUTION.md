# Exercise 04 — Roadmap: The Mentee's Growth Plan

> Companion reference for
> `lessons/mod-502-mentorship-leadership/exercises/exercise-04-roadmap.md`.
> Read the module-level [SOLUTION](../SOLUTION.md) first — this
> roadmap is **the mentee's roadmap**, with the mentor's role
> layered on top, and must be consistent with the EM's
> development plan.

## 1. Solution overview

The deliverable is a 12-24 month **mentee growth roadmap** for
one of the mentees named in
[exercise-02](../exercise-02/SOLUTION.md). The roadmap belongs
to the mentee, is co-authored with the mentee, and has a
layered mentor-role column that shows where the mentor's
judgment transfer is scheduled.

The module-level
[SOLUTION](../SOLUTION.md#roadmap-exercise-04-the-mentees-plan)
names the four required elements:

1. What the mentee is growing into (specific role / scope).
2. The timeline (realistic — 12-24 months for a level
   transition).
3. Concrete milestones (projects, scopes, artifacts).
4. Where the mentor adds value (specific moments).

Plus a fifth, cross-cutting item the module calls out: the
roadmap must be **consistent with the manager's development
plan**, not a shadow version of it.

A correct roadmap passes the "would the mentee's EM read this
and feel undermined?" test. If yes, the roadmap is wrong.

This exercise is graded against a rubric and produces a
markdown document, not code.

## 2. Implementation — worked exemplar sketch

Continues from [exercise-02](../exercise-02/SOLUTION.md) mentee
E1 (training-infra tech lead, senior → staff) and the
ecosystem in [exercise-03](../exercise-03/SOLUTION.md). Dates
are relative to a declared start (`T+0`). Everything below is
illustrative and must be grounded in the mentee's actual
context.

### 2.1 Target state

**Current level:** senior engineer, training-infra tech lead.
**Target level:** staff engineer, same AI-platform org, with
scope across training-infra and the model-training/serving
boundary.
**Target window:** `T+0` → `T+18` months. Promotion decision
expected `T+18 ±3`.

**What "staff" means for this mentee specifically** (co-written
with E1's EM to ensure alignment with the EM's own
development plan):

- Owns a problem no one owns at the moment: the
  *training-to-serving data contract* that surfaces whenever
  models cross from training to online inference.
- Has the authority — and the demonstrated judgment — to tell
  a peer tech lead "no" in writing on a design that
  compromises that contract.
- Has visible influence beyond their team: at least one
  design-review commitment outside training-infra, and one
  external artifact (conference talk, OSS review, standards
  working group contribution).

The target is deliberately **not** "senior projects, longer."
The altitude shift is to judgment and scope, per module
[SOLUTION](../SOLUTION.md#roadmap-exercise-04-the-mentees-plan).

### 2.2 Milestones

| ID | Window | Milestone (mentee's deliverable) | Artifact | Mentor's role |
|----|--------|----------------------------------|----------|---------------|
| M1 | T+0 → T+2 mo | Co-author the training-to-serving data contract draft. | Design doc, circulated to 3 teams. | Two rounds of written feedback. One rejected-draft conversation (category-correction style, see [exercise-01](../exercise-01/SOLUTION.md)). |
| M2 | T+2 → T+4 mo | Lead the review of the draft; land the first "no" on a peer team's proposed shortcut. | Review thread + decision memo. | Rehearse the "no" conversation once before the review; silent during the actual meeting. |
| M3 | T+4 → T+7 mo | Ship v1 of the contract through one real model-launch. | Launch report + post-mortem of surprises. | Co-write the post-mortem's "what we were wrong about" section. Do not write the "what we learned" section — that is E1's voice. |
| M4 | T+7 → T+10 mo | Represent training-infra in a cross-org design review outside own team (serving-infra, platform-wide). | Design-review notes + one blocker raised in writing. | Pre-brief on cross-org dynamics; post-brief on what went differently than planned. |
| M5 | T+10 → T+13 mo | Deliver an external artifact (conference talk, OSS review, or standards contribution). | Talk slides / merged PR / standards thread. | Review drafts. Decline to co-present. Introduce to one external peer. |
| M6 | T+13 → T+16 mo | Write and circulate a 3-page position memo on a technical direction for the AI platform. | Position memo + 2 responses from peer staff/principal engineers. | One written-feedback pass. Pre-warn one peer principal that the memo is coming so it lands into a conversation, not a void. |
| M7 | T+16 → T+18 mo | Promo packet, co-reviewed with the EM. | Packet + one dated artifact per milestone above. | Pre-read packet drafts. **Not** write any of it. Advocate inside the principal community if asked by the EM — otherwise silent. |

### 2.3 "Where the mentor explicitly does nothing"

The module
[SOLUTION](../SOLUTION.md#presentation-exercise-05-leading-by-influence)
calls out that at principal altitude the hardest discipline is
**not** answering the question you could answer faster. The
roadmap commits the mentor to the following non-actions:

- Mentor does **not** write any artifact in E1's name.
- Mentor does **not** attend the meetings in M2 and M4 — the
  mentee shows up alone.
- Mentor does **not** copy-edit the promo packet.
- Mentor does **not** have a private channel to E1's EM for
  performance-adjacent material.

These are not omissions — they are the roadmap's most important
rows. If the mentor-role column reads as "mentor is deeply
involved in every milestone," the mentorship has drifted into
co-execution.

### 2.4 Consistency with the EM's development plan

A one-page addendum co-signed by E1 and E1's EM confirms:

- The staff definition in §2.1 matches the EM's definition.
- The milestones in §2.2 do not conflict with team priorities.
  Where there is tension (e.g., M4 may pull E1 out of team
  design reviews for two weeks), the roadmap names the
  trade-off and the EM has agreed.
- The mentor has no veto or sign-off on any of E1's work; the
  mentor only reviews drafts and reflects.

If any of the above is unchecked, the roadmap goes back to
co-authoring. A unilateral mentorship roadmap is one of the
module SOLUTION's flagged failure modes.

### 2.5 Exit and re-evaluation

- **Interim review at T+6 and T+12**, co-attended by mentee,
  mentor, and EM. Each party answers: "is this working?" with
  one concrete piece of evidence.
- **Exit at T+18**, regardless of promo outcome. A positive
  outcome exits with a thank-you and a plan for post-mentorship
  sponsorship (distinct relationship).  A negative outcome
  exits with an honest conversation about what the mentorship
  did and didn't achieve, and a referral to a different
  mentor who might be a better fit next time.

Indefinite extension is specifically not allowed. See module
[SOLUTION](../SOLUTION.md#strategy-memo-exercise-02-the-mentorship-plan)
on exit criteria.

### 2.6 Signals the roadmap is on track

- The mentee is correcting the roadmap's details, not deferring
  to the mentor to update it.
- The EM is proactively flagging opportunities to add rows.
- The mentee has chosen *not* to do at least one thing the
  mentor suggested.

### 2.7 Signals the roadmap is drifting

- Milestones slip without a decision; they get re-timed with
  no written note.
- Mentor's artifacts (reviews, notes) outweigh mentee's by
  volume.
- The EM has stopped asking about progress.

## 3. Validation steps

1. **Ownership test.** Every milestone row has the mentee's
   deliverable in the lead column, not the mentor's input.
   If the lead column reads "mentor reviews X," ownership has
   inverted — rewrite.
2. **Artifact test.** Every milestone names at least one
   concrete artifact (design doc, launch report, talk, memo,
   PR). "Attend reviews" without an artifact fails.
3. **Non-action test.** Section 2.3 (or equivalent) names
   actions the mentor will *not* take. If the mentor-role
   column everywhere reads as "deeply involved," the roadmap
   is a co-execution plan.
4. **EM-consistency test.** Section 2.4 (or equivalent)
   confirms the roadmap has been signed by the EM, and names
   any trade-offs with team priorities that the EM accepted.
   Unsigned roadmap fails.
5. **Timeline test.** The window is 12-24 months for a level
   transition. Shorter windows almost always paper over the
   depth required for a real altitude shift.
6. **Exit test.** Section 2.5 (or equivalent) names a dated
   exit regardless of promo outcome. Indefinite mentorship
   fails.
7. **3am test for the mentee.** Walk down the milestones and
   ask "what does a bad month look like at this milestone?"
   If every answer is "we miss the date," the roadmap hasn't
   imagined the actual failure modes (e.g., mentee's first
   "no" lands badly; external talk gets rejected; cross-org
   design review surfaces a political obstacle).

## 4. Rubric

Score each dimension 0-3; passing is ≥ 11 with no dimension at
0.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|-----------|---|---|---|---|
| 1 | Target specificity | Generic ("get promoted"). | Named level, no scope. | Named level + specific scope. | Named level + scope + explicit "what this means for this mentee" vs the org's generic ladder definition. |
| 2 | Milestones | Not time-bounded. | Time-bounded, no artifact. | Time-bounded, artifact, mentor-role column. | Time-bounded, artifact, mentor-role column, plus named failure mode per milestone. |
| 3 | Mentor non-action | None named. | Vague ("stay out of the way"). | Specific non-actions listed. | Specific non-actions + at least one "mentor will decline to do X even if asked" row. |
| 4 | EM consistency | EM not involved. | EM informed. | EM co-signs; trade-offs named. | EM co-signs + explicit rule on what *doesn't* cross from mentor to EM, and vice versa. |
| 5 | Timeline realism | Unrealistically short (< 9 months) or indefinite. | Realistic window without milestones. | Realistic window with milestones spaced. | Realistic window + interim reviews + dated exit + explicit "what success and what failure look like at exit." |
| 6 | Mentee agency | Roadmap written for the mentee. | Mentee acknowledged. | Mentee co-authored. | Mentee co-authored + the roadmap includes at least one item the mentor disagrees with but the mentee chose to include. |

Pass thresholds:

- **< 10** — return for rewrite; most common weakness is
  dimension 3 (no mentor non-action) or dimension 4 (EM
  bypassed).
- **10-13** — accept with revisions.
- **14-16** — accept.
- **17-18** — curriculum exemplar.

## 5. Common mistakes

1. **Development plan that the manager would write.** A level-
   up plan with no principal-engineer altitude content — just
   bigger projects, longer windows. See module
   [SOLUTION](../SOLUTION.md#roadmap-exercise-04-the-mentees-plan).
2. **Written for the mentee, not with them.** The mentor has
   filled in every milestone unilaterally. The mentee's
   agency is absent; the roadmap will not survive first
   contact with the mentee's own opinions.
3. **No mentor non-action.** Every milestone has the mentor
   doing something. The mentorship will consume the
   mentor's time and still fail to transfer judgment.
4. **EM bypassed.** The roadmap is signed by the mentor and
   the mentee, not by the EM. Either the EM will find out
   and feel sidelined, or they won't — both are bad.
5. **Indefinite window.** "We'll see how it goes." Indefinite
   mentorship is one of the module SOLUTION's flagged
   failure modes.
6. **Generic ladder definition.** The target role is just
   "staff engineer," referenced to the org's HR ladder page.
   A principal-engineer roadmap needs the specific judgment
   calls *this* mentee needs to be able to make.
7. **No external artifact.** The mentee's growth plan has
   zero industry-facing moments. Mentee learns the org's
   taste, not the industry's. See module
   [SOLUTION](../SOLUTION.md#when-to-go-beyond-this-module).
8. **Over-crowded middle.** 12 milestones in 12 months.
   Each one blurs the next. Principal-altitude growth
   requires space between milestones for the mentee to
   reflect.

## 6. References

Framework references:

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  The "Manage" function's emphasis on documented
  responsibilities and dated review points maps directly
  onto the roadmap's EM-consistency and interim-review
  machinery; AI-infra roadmaps for a mentee can be read as
  Manage-layer artifacts at the individual-growth altitude.
- MITRE ATLAS — <https://atlas.mitre.org/>. For
  AI-infrastructure mentees, specific ATLAS techniques are
  a useful target for the judgment-transfer artifacts
  (e.g., milestone M1's design doc should articulate where
  the training-to-serving contract would be exposed to
  specific attack techniques).
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Analogue for ML-specific failure modes; useful as a
  target vocabulary for the mentee's design reviews.

Local context:

- Module-level framing on the four non-negotiables:
  [SOLUTION](../SOLUTION.md#roadmap-exercise-04-the-mentees-plan).
- Upstream artifacts:
  [exercise-01 case study](../exercise-01/SOLUTION.md) —
  the mentorship pattern this roadmap operationalizes;
  [exercise-02 mentorship plan](../exercise-02/SOLUTION.md) —
  the top-level commitment this roadmap is one row of;
  [exercise-03 stakeholder map](../exercise-03/SOLUTION.md) —
  the ecosystem that will backstop the roadmap.
- Downstream artifact:
  [exercise-05 engineering review](../exercise-05/SOLUTION.md) —
  the presentation-practice milestone that supports M4 and
  M5 of this roadmap.
