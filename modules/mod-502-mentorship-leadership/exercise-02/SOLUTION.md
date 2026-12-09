# Exercise 02 — Strategy Memo: The Mentorship Plan

> Companion reference for
> `lessons/mod-502-mentorship-leadership/exercises/exercise-02-strategy-memo.md`.
> Read the module-level [SOLUTION](../SOLUTION.md) first — this
> memo is a **personal plan**, not an HR program document.

## 1. Solution overview

The deliverable is a **2-3 page personal mentorship strategy
memo**. The audience is the author themself, plus the
author's management chain and principal-engineer peers, so
everyone can see what the author is committing to over the
next 6-12 months and where the ceilings are.

The module-level
[SOLUTION](../SOLUTION.md#strategy-memo-exercise-02-the-mentorship-plan)
defines the five required elements:

1. Who the author is currently mentoring (named).
2. What each mentee needs that they're unlikely to get elsewhere.
3. The author's time budget per mentee, per week.
4. The ceiling on active mentees — and why.
5. Who the author is deliberately **not** mentoring.

Plus a cross-cutting layer the module calls out:

6. **The org-wide view** — what rituals exist to develop the
   next cohort, which need to be created, and what the author
   is contributing to the shared layer (reading groups,
   office hours, principal-engineer community, etc.).

"Correct" memos:

- Name actual people (or clearly-labeled roles) in every row,
  not generic buckets.
- Treat the "deliberately not mentoring" list as a real
  commitment, not a hedge.
- Have an exit criterion or re-evaluation date for each active
  mentorship.

This exercise is graded against a rubric and produces a
document, not code.

## 2. Implementation — worked exemplar sketch

The exemplar below is deliberately compact and uses role
labels in place of names. A real submission uses real names
and real schedules; names are omitted here because the memo
is a personal artifact and the exemplar is for shape only.

---

### Memo: Personal mentorship strategy — [author], H1 planning cycle

**Author:** [principal engineer, AI platform]
**Date range:** H1 2026
**Review cadence:** quarterly (self) + annually with eng director
**Related artifacts:** case study
([exercise-01](../exercise-01/SOLUTION.md)); stakeholder map
([exercise-03](../exercise-03/SOLUTION.md)); mentee roadmap
template ([exercise-04](../exercise-04/SOLUTION.md)).

#### 1. Who I am mentoring (and why these four)

| Mentee (role) | Current level | Target over window | Primary intent |
|----------|---------------|--------------------|----------------|
| E1 — training-infra tech lead | senior | staff engineering | Shift from *best on the team* to *best for the team* judgment calls. |
| E2 — inference platform senior engineer | senior | senior staff | Grow cross-service architectural authority without becoming a de-facto manager. |
| E3 — data-platform tech lead | mid-senior | senior | Learn to disagree with peer tech leads in writing, not only in person. |
| E4 — new hire from academic ML research | mid | senior | Translate research instinct into principal-engineer-shaped altitude trade-offs. |

Four active mentees is at the upper end of what I can
sustain at depth (see §4). E1 and E2 are inside my
specialty; E3 and E4 are deliberately outside it — the
cross-specialty mentorship forces me to articulate judgment
in transferable terms, per module
[SOLUTION](../SOLUTION.md#when-to-go-beyond-this-module).

#### 2. What each needs from me that they won't get elsewhere

The honest version of this list — 2-3 items per mentee that
the mentee's manager, team, and peer group are structurally
unable to provide. This is the test for "is this really a
mentorship relationship."

- **E1**: (a) outside-the-team pattern recognition on
  training-infra reliability; (b) pre-criticism of senior
  staff promo packet drafts before management sees them;
  (c) permission to walk away from one visible-but-wrong
  project per quarter.
- **E2**: (a) reading-partner on cross-service design
  reviews; (b) explicit conversations about *not* taking
  the EM track; (c) connection to the serving-infra
  principal community outside the company.
- **E3**: (a) a venue to practice written disagreement
  (I review their design-doc objection drafts); (b) one
  honest "that read like a complaint, not a position"
  reflection per month.
- **E4**: (a) translation help between academic-vs-industry
  risk framing; (b) a monthly 30-minute walk through the
  three things that would have ended the career of a
  less-careful ML researcher in production.

Items that are **not** on this list (and shouldn't be): work
unblocking (that's the manager), specific code review
(that's the team), on-call coaching (that's the on-call
chair).

#### 3. Time budget

- **E1**: 60 min weekly (fixed slot) + ad-hoc on promo cycles.
  ≈ 90 min/week in the two months before promo committee.
- **E2**: 45 min biweekly (fixed slot) + async design-doc
  reviews. ≈ 30 min/week averaged.
- **E3**: 30 min weekly + one written-feedback pass per
  design-doc objection draft. ≈ 45 min/week averaged.
- **E4**: 60 min biweekly + one walk per month. ≈ 45 min/week
  averaged.

Total active mentorship time: ≈ **4-5 hours/week**, plus the
org-wide layer (§6, ≈ 2 hours/week). This is roughly 15% of
the week, which is deliberately bounded — see §4.

#### 4. Ceiling and exit criteria

The module
[SOLUTION](../SOLUTION.md#strategy-memo-exercise-02-the-mentorship-plan)
puts the ceiling on *active, deep* mentorship around **3-5
people** for most principals. My ceiling is **4 at a time**,
because beyond 4 the fixed time slots start to collide with
my own technical commitments and the quality of attention
drops noticeably by the third fortnight.

**Exit criteria** per mentee:

- **E1**: exits the relationship on staff promo decision
  (expected end of H2 2026), independent of outcome.
- **E2**: time-boxed to 12 months; renegotiate in Q1 2027.
- **E3**: exits when they have landed two written
  disagreements that the opposing tech lead publicly agreed
  with.
- **E4**: exits at 12 months regardless of progress; they
  will have a different mentor by then.

Exit is not a verdict on the mentee or the mentor; it
preserves honest energy. See module SOLUTION on indefinite
mentorships.

#### 5. Who I am **not** mentoring (deliberately)

This is the hardest section to write. Three categories:

- **People who look like me.** I have declined two inbound
  mentorship requests from ML-infra senior engineers whose
  background closely matches mine, and redirected them to
  two other principals with different backgrounds. Dilution
  risk is real; so is the pattern-matching bias flagged in
  the module
  [SOLUTION](../SOLUTION.md#common-mistakes-graders-see).
- **People whose primary need is management, not
  mentorship.** Two active redirects in-flight to their EMs
  this quarter.
- **Entire specialties.** I am not currently taking
  frontend / product-engineering mentees. I don't have the
  altitude there, and pretending otherwise would waste the
  mentee's cycle.

#### 6. Org-wide layer

What I am contributing to the shared development culture
alongside the four individual relationships:

- **Monthly principal-engineer reading group**: I convene,
  rotating 3-paper agenda, 10-15 attendees. Target:
  create a venue for cross-specialty judgment transfer.
- **Design-doc office hours**: 1 hour/week, open to any
  engineer at or above senior. Target: shorten the
  feedback loop on decision-memo drafts without becoming a
  per-person mentor.
- **Sponsor (separately from mentor)** 2 engineers whose
  work I will actively advocate for in promo committee,
  speaker nomination, and cross-team visibility
  opportunities. Sponsorship overlaps with mentorship but
  is a distinct commitment (see module SOLUTION
  §"Trade-offs we deliberately accepted" on sponsorship).

#### 7. Review

- **Quarterly self-review** against this memo: who left, who
  joined, where the time budget drifted.
- **Annual conversation** with eng director to resync on
  whether the author's time-at-mentorship is what the org
  needs, and where the ceiling should move.

---

## 3. Validation steps

A memo should pass all of these before it's shared:

1. **Named test.** Every mentee row names a specific person
   (or an identifiable role like "current training-infra
   tech lead"). "Several engineers" fails.
2. **Non-redundant-need test.** For each mentee, the needs
   listed are things the manager, the team, and the peer
   group *structurally cannot* provide. If a stranger read
   the list and said "sounds like what their manager should
   do," rewrite section 2.
3. **Time-budget test.** Section 3 has a numeric
   time-per-week per mentee, and the total is bounded
   (≤ 20-25% of the author's week is a reasonable
   principal-engineer ceiling). "As needed" fails.
4. **Ceiling test.** Section 4 names a specific number of
   active mentees the author will cap at, with a reason that
   is not aspirational. Stating a ceiling of 10 without the
   schedule to support it is dishonest.
5. **Deliberate-non-mentoring test.** Section 5 names at
   least one specific inbound request that was declined (or
   redirected) and why. A memo that says "I say no sometimes"
   without evidence has not done the discipline.
6. **Exit-criterion test.** Every active mentorship in
   section 1 has a review or exit criterion. Open-ended
   relationships should be flagged as such *intentionally*,
   not by accident.
7. **Org-layer test.** Section 6 (or equivalent) names
   something the author contributes to the shared layer. A
   memo that is only about individual relationships misses
   the principal-engineer multiplier.

## 4. Rubric

Score each dimension 0-3; passing is ≥ 11 total with no
dimension at 0.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|-----------|---|---|---|---|
| 1 | Specificity | Generic ("I mentor engineers"). | Named mentees, no specifics about them. | Named mentees + current level + target. | Named mentees + current level + target + specific needs tied to their trajectory. |
| 2 | Non-redundant need | Manager-style unblocking listed. | Mix of mentorship and management needs. | All needs are structurally mentorship-only. | All needs are structurally mentorship-only *and* include at least one need the mentee has not yet articulated out loud. |
| 3 | Time budget | Unquantified. | Quantified but with no total. | Per-person + total, bounded. | Per-person + total + a dated ceiling check (how the author will know if they drift over). |
| 4 | Ceiling + exits | No ceiling; no exits. | Ceiling but no exits (or vice versa). | Ceiling + per-mentee exit criteria. | Ceiling + exits + at least one case where the author names a mentee they will *not* continue past the window. |
| 5 | Deliberate non-mentoring | "I say no" without substance. | Declined mentees named in a general category. | At least one real declined request, with reason. | Declined requests + explicit attention to pattern-matching bias (e.g., not only mentoring people who look like the author). |
| 6 | Org-wide layer | Absent. | Mentioned but not an active commitment. | Active commitment with cadence. | Active commitment with cadence *and* a theory of what rituals the community is missing. |

Pass thresholds:

- **< 9** — return for rewrite; most common weakness is
  dimension 2 (needs that are really management needs) or
  dimension 5 (no deliberate non-mentoring).
- **9-11** — accept with revisions; note the weakest
  dimension.
- **12-15** — accept.
- **16-18** — curriculum exemplar.

## 5. Common mistakes

Drawn from the module-level SOLUTION and sharpened for this
exercise:

1. **Yes-to-everyone memo.** Lists 8 mentees and 30 min/week
   on each. The time budget doesn't add up, or if it does,
   the depth isn't there. See module SOLUTION on dilution
   failure mode.
2. **Mentoring your clones.** Every mentee is a younger
   version of the author. The mentor is comfortable; the org
   is not served. Module SOLUTION flags this as a serious
   industry failure pattern.
3. **Conflating with management.** The needs list is a
   staffing plan: "unblock the serving project," "write
   their Q3 plan." That's management.
4. **Open-ended-everything.** No exit criteria, no
   review. By year 3 the relationships drift; nobody can
   tell when "done" is.
5. **Secret memo.** The plan is never shared with the
   manager (of the mentor or of the mentees), so no one
   knows the mentor is spending 15% of the week on this.
   The time is then invisible and under-rewarded, which
   erodes it.
6. **No org-wide layer.** Mentorship is only done one-to-one;
   the author does not invest in the mechanisms that
   develop the next cohort at scale. This is a principal
   altitude miss.
7. **No sponsorship distinction.** The memo treats
   sponsorship and mentorship as identical. They overlap but
   differ; see module SOLUTION §"Trade-offs we deliberately
   accepted."

## 6. References

Framework references:

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  The "Govern" function specifies organizational practices
  that develop AI-risk judgment across roles; a mentorship
  plan can be read as a Govern-level artifact at the
  principal-engineer altitude.
- MITRE ATLAS — <https://atlas.mitre.org/>. For
  AI-infrastructure mentorship, the author's time budget on
  ATLAS-aware thinking (what techniques they expose mentees
  to) is a useful quality check.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Analogue for ML-specific failure modes the mentee should
  be developing judgment on.

Local context:

- Module-level framing on the five required elements:
  [SOLUTION](../SOLUTION.md#strategy-memo-exercise-02-the-mentorship-plan).
- Upstream pattern-finding exercise:
  [exercise-01 case study](../exercise-01/SOLUTION.md).
- Downstream artifacts this memo informs:
  [exercise-03 stakeholder map](../exercise-03/SOLUTION.md),
  [exercise-04 mentee roadmap](../exercise-04/SOLUTION.md),
  [exercise-05 engineering review](../exercise-05/SOLUTION.md).
