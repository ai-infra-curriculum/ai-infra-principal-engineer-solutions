# Exercise 05 — Presentation: Leading by Influence

> Companion reference for
> `lessons/mod-502-mentorship-leadership/exercises/exercise-05-presentation.md`.
> Read the module-level [SOLUTION](../SOLUTION.md) first — the
> presentation is **the mentee giving the talk, with the
> mentor supporting from behind**. If the mentor is on stage,
> the exercise has failed.

## 1. Solution overview

The deliverable is a **presentation preparation plan and
support rubric**, not a solo talk by the principal engineer.
The presentation subject is the mentee's own work (e.g.,
milestone M3 or M4 from
[exercise-04](../exercise-04/SOLUTION.md)); the mentor's
deliverable is the surrounding scaffold.

The module-level
[SOLUTION](../SOLUTION.md#presentation-exercise-05-leading-by-influence)
names the three principal-engineer disciplines the exercise
practices:

1. **Prepare** the mentee so they succeed visibly.
2. **Bracket** the performance — present in the room, silent
   unless the audience derails.
3. **Handle the questions you'd answer faster** — let the
   mentee answer first, even when it's slower.

A correct submission:

- Produces a prep plan the mentee owns.
- Specifies the mentor's rules of engagement in the room —
  including when to speak and (more importantly) when not to.
- Specifies a debrief plan whose output is the mentee's
  learning, not the mentor's notes.
- Puts the mentee's name on the talk, not the mentor's.

This exercise is graded against a rubric and produces a
document (prep plan + in-room rules + debrief plan + a draft
of the mentee's talk outline), not code.

## 2. Implementation — worked exemplar sketch

Continuing E1 from [exercise-04](../exercise-04/SOLUTION.md).
The chosen talk: E1 presenting the first launch of the
training-to-serving data contract (milestone M3) to the AI
platform engineering forum, ~45 min including Q&A, audience
of ~40 engineers and 4-6 principals.

### 2.1 Preparation plan (owned by the mentee)

| Week | Mentee deliverable | Mentor action |
|------|-------------------|---------------|
| T-6 | Draft one-paragraph abstract: what was the problem, what did we bet, what happened. | Written feedback. Reject if it reads as a list of features. |
| T-5 | Pick the 3 diagrams (architecture, data flow, failure mode). | Review which 3 diagrams. Veto only on altitude ("that diagram is a design-doc artifact, not a talk artifact"), not on content. |
| T-4 | Full outline (10-12 slides). | One pass: mark where the hard problem gets buried or where the alternatives are missing. Do not rewrite. |
| T-3 | First dry run with mentor only. | Time it. Ask one hard question at the end. Do not give feedback during the run. |
| T-2 | Second dry run with mentor + one peer from a different team. | Mentor is silent; the peer gives feedback first. Mentor adds at most one additional note. |
| T-1 | Rehearse the opening and the three toughest Q&A answers. | Play adversary once; concede when E1 answers well. |
| T-0 | Deliver the talk. | See §2.2 — in-room rules. |

The whole pattern is the module SOLUTION's key move:
**mentor creates the conditions, mentee fills them**.

### 2.2 In-room rules of engagement

Written and shared *with the mentee* before the day. The point
is that both parties know the rules; this avoids the mentor
either silently seething or impulsively rescuing.

- **Default state**: mentor is in the back row, visibly
  relaxed. Audience should not be aware the mentor is
  present. See module
  [SOLUTION](../SOLUTION.md#presentation-exercise-05-leading-by-influence).
- **Speak-up trigger 1 — the room is derailing.** If a
  question pulls the Q&A into a political area the mentee
  can't defuse (e.g., organizational ownership of the
  contract), mentor may redirect with one sentence.
- **Speak-up trigger 2 — the room is factually attacking
  the mentee with bad faith.** Very rare. Mentor may step
  in to name the dynamic. Mentee's content is still the
  content.
- **Speak-up trigger 3 — mentee explicitly throws it over.**
  If the mentee says "the principal who worked with me on
  this might have a different angle," mentor accepts the
  hand-off and keeps the answer short.
- **Non-triggers**: mentee hesitates; mentee gives a slower
  but correct answer; mentee doesn't reach the answer the
  mentor would have given. In all three cases, the mentor
  **stays silent**. This is the discipline the module is
  practicing.

### 2.3 Handling questions the mentor would answer faster

The hardest row. During the talk's Q&A, 1-3 questions will
land in the mentor's native specialty, and the mentor will
think of the right answer before the mentee has finished the
question. The rule is:

- **Count to four** before deciding whether to speak. Most
  of the time the mentee will arrive at an adequate answer
  by then.
- **Let the answer be imperfect** if the imperfection is in
  depth, not in correctness. The audience hears the
  *mentee's* voice; that is the entire point.
- **If the mentor must correct, correct factual errors
  only.** Questions of framing, judgment, or depth belong
  to the mentee's answer.
- **Never say "well, actually, the real answer is …"**. This
  phrase is the single most common way principal engineers
  undermine their mentees in public.

### 2.4 Mentee's talk outline (draft they will refine)

The mentor's role on the outline is minimal; this sketch is
what the *mentee* produces, with the mentor's framing checks
noted in brackets.

- **Slide 1 — Title**. Mentee's name only. Mentor's name
  appears only in the "collaborators" line if at all.
- **Slide 2 — The hard problem**. One-paragraph statement of
  the training-to-serving contract failure mode. [Mentor
  check: is this the hard problem, or the system diagram
  disguised as a problem?]
- **Slide 3 — Why this is hard for us specifically**. One
  example from the first botched launch. [Mentor check:
  does the mentee own the "we were wrong" framing? If the
  framing is "the previous team was wrong," the altitude
  isn't there yet.]
- **Slide 4 — Architecture diagram**. The contract boundary
  and where it sits in the pipeline. [Mentor check: one
  diagram only.]
- **Slide 5 — Data-flow diagram**. Request path at launch
  time. [Mentor check: one diagram only.]
- **Slide 6 — Failure modes**. The three classes of failure
  the contract prevents and the one it doesn't. [Mentor
  check: honest about what is unresolved.]
- **Slide 7 — Alternatives considered**. Two credible
  alternatives, trade-offs, why this one. [Mentor check:
  real alternatives, not strawmen.]
- **Slide 8 — Open questions**. The things the mentee does
  not yet have answers for. [Mentor check: at least three
  bullets.]
- **Slide 9 — Ask**. Something the audience can actually
  do (a review commitment, a design-doc comment, a cross-
  team collaborator). [Mentor check: not "any questions?"]
- **Slide 10 — Backup** (links, design doc, launch post-
  mortem).

### 2.5 Debrief plan

Within 24 hours of the talk, one 45-minute debrief whose
structure is set in advance:

- **Mentee goes first.** What they thought went well, what
  they would change, what they would redo. Mentor listens
  until mentee is finished.
- **Mentor's three observations.** Not more. One about
  framing, one about Q&A handling, one about something
  mentor saw that the mentee didn't.
- **One thing mentor did not say.** Mentor names one moment
  they chose to stay silent and *why*. This is important —
  it makes the discipline visible and gives the mentee a
  calibration point for their own future mentoring.
- **One thing the mentee would like mentor to do
  differently next time.** Explicit invitation; usually
  skipped by mentees unless scheduled.

Debrief notes are owned by the mentee, not the mentor.

### 2.6 Where this fails

Named explicitly so the author has to think about it:

- **Mentor starts answering**. See §2.3. The signal is that
  by the third question, the mentee has stopped making eye
  contact with the audience and is looking at the mentor.
- **Mentor is invisible to the point of absence**. The
  mentee needed one bracketing sentence on question 4 (room
  was derailing) and didn't get it. Silence is a tool, not
  a default.
- **Mentor rewrites the deck**. The mentee presents a deck
  that reads as the mentor's voice. Audience senses it;
  mentee learns they cannot ship without the mentor's
  rewrite.
- **Mentor extracts credit**. Mentor is quoted in the
  room ("as I was telling E1 last week…"). Even
  well-intentioned, it recenters the mentor and halves the
  mentee's visible ownership.

## 3. Validation steps

1. **Ownership test.** The talk's slides, outline, and
   dry-run notes name the mentee as author. Mentor's name
   appears only in a collaborators line, if at all.
2. **In-room-rules test.** Section 2.2 (or equivalent)
   specifies the mentor's speak-up triggers *and* at least
   three non-triggers. If the document only lists when to
   speak, the author has not practiced the harder
   discipline.
3. **Count-to-four test.** The handling of Q&A in §2.3
   names an explicit pause discipline. "Let the mentee
   answer first" without a mechanism tends to collapse
   under live pressure.
4. **Non-action test.** Section 2.6 (or equivalent) names
   at least one failure mode where the mentor *took an
   action they shouldn't have*. If every failure mode is
   about the mentee under-performing, the author hasn't
   internalized the discipline.
5. **Debrief test.** Section 2.5 specifies the order
   (mentee first), the mentor's maximum contributions, and
   that notes are owned by the mentee. Debrief shapes
   that collapse into mentor-led feedback revert the whole
   exercise.
6. **Visibility test.** The talk's artifacts (title, intro,
   closing ask) do not depend on the mentor's presence in
   the room. If removing the mentor's name and seat changes
   the talk, the mentee is not the author.

## 4. Rubric

Score each dimension 0-3; passing is ≥ 11 total with no
dimension at 0.

| # | Dimension | 0 | 1 | 2 | 3 |
|---|-----------|---|---|---|---|
| 1 | Ownership | Mentor is co-presenter. | Mentor's name attached to slides. | Mentee as sole author; mentor in collaborators line. | Mentee as sole author + explicit "this was E1's work, with support from X" line in the intro. |
| 2 | Preparation plan | Mentor does the prep. | Shared prep, mentor-heavy. | Mentee owns prep; mentor reviews. | Mentee owns prep; mentor has at least one deliberate "rejected the artifact, did not rewrite it" row. |
| 3 | In-room rules | Not specified. | Speak-up triggers only. | Triggers + non-triggers. | Triggers + non-triggers + the rules are shared with the mentee in writing in advance. |
| 4 | Q&A discipline | No mechanism. | "Let them answer" without mechanism. | Pause discipline + factual-only intervention rule. | Pause discipline + factual-only rule + named anti-pattern ("well, actually …"). |
| 5 | Debrief | Mentor-led. | Mentee acknowledged but mentor-led. | Mentee-first; mentor bounded. | Mentee-first; mentor bounded; includes a "something I didn't say" from the mentor. |
| 6 | Failure modes | None named. | Mentee failures only. | Mentee + mentor failures. | Mentor failures named *and* named as the harder discipline. |

Pass thresholds:

- **< 10** — return for rewrite; most common weakness is
  dimension 4 (no pause discipline) or dimension 6 (mentor
  failures not named).
- **10-13** — accept with revisions.
- **14-16** — accept.
- **17-18** — curriculum exemplar.

## 5. Common mistakes

Drawn from the module-level
[SOLUTION](../SOLUTION.md#presentation-exercise-05-leading-by-influence):

1. **Co-presenting.** Mentor and mentee share the podium.
   Audience focuses on the mentor; the mentee's visibility
   collapses. The failure is invisible to the mentor and
   obvious to the room.
2. **The rescue.** Mentor steps in on question 2 to "clarify."
   The mentee gets smaller for the rest of the Q&A.
3. **The "well, actually".** Classic module failure mode.
   Even an accurate correction reframes the talk as the
   mentor's work.
4. **Mentor rewrites the deck.** The mentee's slides read as
   the mentor's voice. Audience senses it; mentee learns
   they cannot ship without the rewrite.
5. **Silence instead of discipline.** Mentor stays silent
   even when the room is derailing on a question the mentee
   cannot defuse. Silence is a tool, not the default.
6. **Credit extraction.** Mentor quotes themself ("as I was
   telling E1 last week…"). Well-intentioned, undermines
   the visible ownership.
7. **Debrief as critique.** Mentor goes first, delivers 20
   minutes of feedback. The mentee is now auditing their
   own performance through the mentor's eyes, not building
   their own calibration.
8. **No "something I didn't say" debrief row.** The mentee
   never learns what the mentor chose not to do.
   Non-action is the actual skill being practiced.

## 6. References

Framework references:

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  The "Govern" function emphasizes transparent
  communication of residual uncertainty — the "open
  questions" slide and the mentor's "something I didn't
  say" debrief row are specific instances of that
  discipline inside a mentorship.
- MITRE ATLAS — <https://atlas.mitre.org/>. For
  AI-system talks, the failure-mode slide should ground
  the mentee's framing in a shared adversary-technique
  vocabulary; this avoids the trap of the mentee giving
  a "systems" talk that misses how the system fails
  under contested conditions.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  Analogue for ML-specific failure modes on the
  failure-mode diagram.

Local context:

- Module-level framing on "leading by influence":
  [SOLUTION](../SOLUTION.md#presentation-exercise-05-leading-by-influence).
- The milestone this talk supports:
  [exercise-04 mentee roadmap](../exercise-04/SOLUTION.md),
  milestones M3 and M5.
- The mentorship plan this exercise executes against:
  [exercise-02 strategy memo](../exercise-02/SOLUTION.md).
- The ecosystem that frames the audience:
  [exercise-03 stakeholder map](../exercise-03/SOLUTION.md).
- The pattern this exercise generalizes:
  [exercise-01 case study](../exercise-01/SOLUTION.md) —
  specifically, moments 2 and 4 (modeling uncertainty, and
  the deliberate silence).
