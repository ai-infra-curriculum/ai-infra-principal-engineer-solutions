# Exercise 01 — Case Study: A Mentor Relationship That Mattered

> Companion reference for
> `lessons/mod-502-mentorship-leadership/exercises/exercise-01-case-study.md`.
> Read the module-level [SOLUTION](../SOLUTION.md) first for the
> principal-engineer stance on *why* mentorship is "the deliberate
> transfer of judgment," not encouragement or tutoring.

## 1. Solution overview

The deliverable is a **case study of one mentor relationship**,
chosen so that the engineering substance of the mentorship is
researchable. Two shapes are acceptable:

- **Personal**: a mentorship you were part of (as mentor or
  mentee). Written first-person.
- **Historical**: a documented mentor relationship from the
  industry or academia, reconstructed from public engineering
  material (books, talks, mailing-list archives, interviews).

The learner's job is not to narrate the relationship chronologically.
It is to **excavate the specific interventions that changed the
trajectory** — a code review that redirected a career, a push-back on
a design that forced a redesign, a moment where the mentor chose not
to answer and let the mentee struggle. "Encouraged me" is not a
finding. "Rejected my first draft of the memo in 90 seconds and told
me the scope was wrong" is.

"Correct" case studies:

- Center on **2-4 specific moments**, not a general arc.
- Distinguish mentorship from management and from code review.
- End with a **transferable pattern** the reader can apply to a
  different relationship.

This exercise is graded against a rubric (section 4) and does not
produce runnable code.

## 2. Implementation — worked exemplar sketch

The exemplar below is deliberately short to show *shape* rather
than fill the full submission length. Where a specific claim
about an individual would be required, this sketch marks the
citation slot rather than inventing one — submissions must fill
those slots with real primary sources (books, talks, archived
threads, interviews) or substitute a relationship the author
can speak to first-hand.

### 2.1 Subject and framing

**Relationship**: a senior ML infrastructure engineer ("M") who
mentored a mid-career engineer ("E") through the transition from
team-lead-track to principal-engineer-track over roughly two
years, inside an AI platform team.

**Why this relationship is worth studying**: at the time, E was
a strong team lead who *could* have been promoted into
management. M's intervention — and the specific form it took —
was the hinge that produced a principal-track engineer instead.
The relationship is not famous; what it illustrates is a
pattern that generalizes.

> **Submission note**: a real case study would either (a) name
> the two people with their consent and point to artifacts
> (commits, design docs, presentation decks) the reader can
> inspect, or (b) use a documented historical pair with primary
> sources. Pattern-illustration without a real referent is a
> rubric failure.

### 2.2 The four specific moments

**Moment 1 — The rejected design doc (month 2).**
E circulated a 14-page design doc for a model-serving
rework. M returned it with three margin notes and the sentence
"this reads like you're defending it, not deciding anything."
What mattered was not the correction; it was the framing:
**design docs are decisions, not defenses**. E rewrote the doc
as a decision memo. The rewrite forced three alternatives that
weren't in the original and surfaced the real trade-off (it
wasn't the one the first draft argued for).

- *What the mentor did*: rejected the artifact, named the
  category error ("defense" vs "decision"), and didn't rewrite
  it for E.
- *What the mentor didn't do*: didn't explain the three
  alternatives. Left E to find them.
- *Transferable pattern*: a mentor's most-leveraged move is
  often a one-sentence category correction. See
  [SOLUTION](../SOLUTION.md#what-this-module-is-really-teaching).

**Moment 2 — The on-call war story (month 5).**
After a model-serving outage, M walked E through M's own
analogous incident from four years prior, including the wrong
call M had made first. The value was not the lesson about the
outage; it was that M **modeled being wrong in public** for a
mid-career engineer who still saw admitting uncertainty as
risky. Six months later E was running design reviews in which
E openly said "I don't know" — the behavior had transferred.

- *Transferable pattern*: mentors transfer tolerance for
  public uncertainty by exhibiting it on their own work.

**Moment 3 — The promotion-packet rewrite (month 15).**
E's first draft listed projects shipped. M's one-line feedback:
"this is a senior-engineer packet with longer projects on it."
The rewrite reframed the same work around **judgment calls E
had made** — when E had held a line on quality, when E had
backed off, when E had chosen a riskier path on purpose. The
work was the same; the packet was now a principal-track packet.

- *Transferable pattern*: at the principal boundary, the
  artifact to present is not output — it is judgment. See
  [SOLUTION](../SOLUTION.md#what-this-module-is-really-teaching)
  on the altitude shift.

**Moment 4 — The deliberate silence (month 20).**
A cross-org initiative E was leading hit a political snag. E
asked M how to handle it. M said "I'm not going to tell you
what to do here — this is the kind of call you'll be making
every month next year, and you need to make this one." M stayed
available for pattern recognition, declined to prescribe.

- *What the mentor didn't do*: didn't rescue E from the first
  cross-org collision. The non-intervention was the lesson.
- *Transferable pattern*: by month 20 the mentorship has
  shifted shape; the mentor earns the right to *not* answer
  by having answered well earlier.

### 2.3 Distinguishing mentor from manager (and from code review)

A key move for a passing case study is to show the reader where
mentorship *diverged from* what a manager or a code reviewer
would have done.

- **Manager's version of moment 1**: the manager might have
  rewritten the doc, or assigned a sprint to fix it.
  Mentorship rejects the artifact and leaves the fix to the
  mentee.
- **Code review's version of moment 1**: a code reviewer would
  have blocked specific sections. Mentorship blocks the
  *framing*.
- **Manager's version of moment 4**: a manager unblocks the
  cross-org collision because the quarter's deliverables depend
  on it. A mentor refuses to unblock because the next decade's
  judgment depends on *not* doing so.

If the case study cannot make these distinctions, it is
probably a story about good management or a story about
excellent code review, not mentorship. The module-level
SOLUTION flags conflation as the first graders' complaint.

### 2.4 The transferable pattern

A one-paragraph synthesis the reader can apply:

> Over 2 years, M made perhaps a dozen high-leverage
> interventions — rejections, war stories, reframings,
> silences. None of them "taught" E anything that E couldn't
> have read. What they did was repeatedly place E in
> situations that forced E to exercise judgment one level above
> E's current habits, and then let the exercise happen. The
> transferable pattern is: mentorship at this altitude is
> **instrumented exposure**, not instruction.

## 3. Validation steps

A case study should pass each of these before it's circulated:

1. **Specific-moment test.** The case study contains at least
   three dated, concrete moments ("in month 15 M said …", not
   "M was generally supportive"). If no reader could point to
   *when* the trajectory changed, the case study hasn't
   isolated the mechanism.
2. **Non-intervention test.** At least one moment in the case
   study is something the mentor **chose not to do**. A case
   study with no deliberate silences is almost certainly a
   case study about management, not mentorship.
3. **Distinction test.** The case study explicitly says where
   the mentor's behavior would have differed from a manager's
   and from a code reviewer's. See
   [SOLUTION](../SOLUTION.md#what-this-module-is-really-teaching).
4. **Hagiography test.** Count sentences that describe the
   mentor as "wonderful," "brilliant," or "inspiring." If the
   count is non-zero, the case study is missing its mechanism —
   positive adjectives are not findings. See
   [SOLUTION](../SOLUTION.md#common-mistakes-graders-see) on
   hagiography.
5. **Transferable-pattern test.** Section 2.4 (or its
   equivalent) names a pattern another reader could apply to a
   different mentor relationship. "Be like M" is not
   transferable; "look for category-error rejections instead
   of line-item fixes" is.
6. **Primary-source test** (for historical cases): every claim
   about what the mentor said, did, or decided is tied to a
   citable artifact — book, interview, mailing-list thread,
   talk, or primary-source blog. Otherwise flag with
   `<!-- needs-research: ... -->`.

## 4. Rubric

Score each dimension 0-3; passing is ≥ 10 total with no
dimension at 0.

| # | Dimension | 0 — missing | 1 — thin | 2 — solid | 3 — exceptional |
|---|-----------|-------------|----------|-----------|-----------------|
| 1 | Relationship selection | Not mentorship (manager / code-review / casual). | Real relationship but mechanism unknowable from available material. | Real relationship with researchable or first-hand substance. | Real relationship whose mechanism is visible *and* whose outcome is now visible (worked / didn't), enabling retrospect. |
| 2 | Specific moments | Generalities only. | One concrete moment. | 2-4 concrete, dated moments. | 2-4 concrete moments, each tied to an artifact the reader could inspect. |
| 3 | Non-intervention | No "didn't do" ever named. | Non-intervention mentioned but not analyzed. | At least one deliberate silence named and analyzed. | At least one deliberate silence named, analyzed, and tied to a transferable principle. |
| 4 | Mentor-vs-manager distinction | Conflated throughout. | Distinction mentioned once. | Distinction applied to at least two moments. | Distinction applied + at least one moment where mentor and manager explicitly disagreed, with the resolution. |
| 5 | Transferable pattern | No pattern. | Generic ("be present"). | Pattern specific to the class of relationship. | Pattern that updates how a reader would approach a *different* mentee in a *different* specialty. |

Pass thresholds:

- **< 8** — return for rewrite; most common weakness is
  dimension 2 (no specific moments) or dimension 4 (mentor and
  manager conflated).
- **8-9** — accept with revisions; note the weakest dimension.
- **10-12** — accept as-is.
- **13-15** — flag as curriculum exemplar.

## 5. Common mistakes

Drawn from the module-level
[SOLUTION](../SOLUTION.md#common-mistakes-graders-see) and
sharpened for this exercise:

1. **Hagiography.** "They were a wonderful mentor." No
   mechanism, no lesson, no transfer.
2. **"They believed in me."** Probably true; not useful for
   another reader. The question is what the *belief* produced
   — what the mentor did or didn't do because of it.
3. **Conflating mentor and manager.** The clearest symptom is
   a case study where the mentor assigns work, holds
   performance conversations, or owns the mentee's promotion
   outcome. Those are management duties. See the module
   SOLUTION.
4. **Conflating mentor and code reviewer.** Code review blocks
   artifacts; mentorship blocks framings. A case study where
   every intervention is "they left a comment on the PR" is a
   code-review retrospective.
5. **No specific moments.** A general arc ("over the year I
   grew a lot") is the biography of a feeling. The case study
   must localize the change.
6. **Treating outcome as proof.** "The relationship was good
   because I got promoted" conflates mentorship with its
   environment. The question is what the mentor contributed
   that the environment did not.
7. **Writing the mentor's biography.** The case study is about
   the *relationship*, not the mentor's life. Keep the lens on
   the mechanism.

## 6. References

Framework references for a principal-engineer case study:

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  "Govern" function's emphasis on cultivating an internal
  culture of risk awareness maps onto mentorship: the mentor
  is one of the mechanisms by which an organization transfers
  judgment about risk to the next cohort. A case study whose
  subject is AI-infra mentorship may usefully trace what
  NIST-style judgment the mentor transferred.
- MITRE ATLAS — <https://atlas.mitre.org/>. For AI-system
  mentor relationships, a case study may reference specific
  ATLAS techniques the mentee learned to reason about *because
  of* the mentor's interventions; this grounds "judgment
  transferred" in concrete adversary modeling.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Analogue of ATLAS for ML-specific failure modes; useful when
  the mentorship centered on secure ML engineering practice.

Local context:

- Module-level framing on what mentorship is (and is not):
  [SOLUTION](../SOLUTION.md#what-this-module-is-really-teaching).
- Companion exercises that build on this case study:
  [exercise-02 strategy memo](../exercise-02/SOLUTION.md) —
  the mentorship *plan* informed by the pattern isolated here;
  [exercise-03 stakeholder mapping](../exercise-03/SOLUTION.md) —
  the development ecosystem the mentorship operates within;
  [exercise-04 roadmap](../exercise-04/SOLUTION.md) — the
  mentee's own growth plan.
