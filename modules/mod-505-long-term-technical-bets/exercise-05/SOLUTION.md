# SOLUTION — mod-505 exercise-05: Board / Executive Presentation for a Long-Term Bet

> Read this *after* you have attempted the presentation. The
> learning target is **board-level honesty**: whether you can
> present a 3–5 year technical bet in terms a board cares
> about, be honest about uncertainty without undermining the
> bet, and leave the room with a decision instead of a
> conversation.

## 1. Solution overview

### What the exercise is asking for

A presentation (slide deck outline + speaker notes) that
summarizes the long-term bet proposed in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) for
a board or executive-committee audience. The deliverable has
five jobs, from the module-level solution in
[`../SOLUTION.md`](../SOLUTION.md):

1. **Justify the bet** in terms the board cares about
   (revenue growth, defensibility, strategic positioning).
2. **Quantify the investment** with CFO-signed-off numbers.
3. **Specify the kill criteria** — boards respect
   intellectual honesty about uncertainty.
4. **Frame the alternative** — what happens if we *don't*
   make this bet.
5. **Set expectations on timing** — explicitly tell the board
   that they should not expect interim metrics to move for N
   quarters.

### What "passing" looks like

A reviewer should be able to answer "yes" to all of:

- Does the deck open with **the ask**, not with background?
  Boards have 20 minutes and lose attention if the ask comes
  on slide 11.
- Can the board **decide** from the deck alone — approve,
  decline, amend — without a side conversation?
- Does the deck frame the bet in **the board's vocabulary**
  (revenue growth, defensibility, risk-adjusted return,
  strategic optionality), not in internal engineering
  vocabulary?
- Are the **kill criteria** on the deck, and stated as
  dated, observable gates?
- Is the **alternative** (what happens if we don't make this
  bet) addressed, not just the proposed path?
- Is the presenter's **own conviction** stated honestly?
  The principal engineer who pitches this is usually the
  one carrying the can; the board can tell when conviction
  is faked.
- Are **CFO-signed-off numbers** used for capital figures,
  not author-invented numbers?

A deck that reads as "here is a technical plan the board
should trust us on" fails. The point is a decidable ask.

## 2. Worked answer or implementation

Below is a worked slide outline for the sovereign / regional
inference-infrastructure bet in
[`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md).
Twelve slides, each with content plus speaker notes. Real
decks should be shorter (10 slides) when the board has less
context, longer (15) when more backstory is required.

### 2.1 Slide outline

**Slide 1 — The ask**

*Content:*
- Approve a 3-year commitment to build a sovereign /
  regional inference-infrastructure control plane, with
  dated kill criteria at year 1 and year 2 and a scale /
  wind-down decision at year 3.
- Capital envelope: [CFO-signed-off figure].
- Headcount envelope: +8 engineers in year 1, growing to +14
  by end of year 2.
- Three current roadmap items deferred to free capacity
  (named).

*Speaker notes:*
> "I'm asking the board for approval on one commitment with
> dated reversals. The dates and criteria are pre-committed;
> this is not open-ended."

**Slide 2 — Why this trend, now**

*Content:*
- Three independent sub-trends supporting the bet:
  jurisdictional fragmentation of AI governance; adoption of
  the NIST AI Risk Management Framework as a procurement
  reference in regulated industries; mainstream adversarial
  threat modeling for ML systems (MITRE ATLAS; OWASP ML Top
  10).
- Each citation shown by name and link.

*Speaker notes:*
> "Each of these is independently verifiable. If any one
> reverses, the bet weakens. The kill criteria on slide 7
> include the trend-stability check."

**Slide 3 — Why us**

*Content:*
- Our existing platform already contains two of the four
  capabilities the product needs; we have an identified
  design-partner customer; we have the engineering talent
  to close the gap.
- Honest statement of where we are *not* currently strong
  (regulatory legal depth) and how we close that gap
  (General Counsel engagement pre-booked).

*Speaker notes:*
> "I've put the weakness on this slide rather than hiding
> it. Being honest about what we lack is why the kill
> criteria on slide 7 are credible."

**Slide 4 — The bet in one sentence**

*Content:*
- "A regional inference-control-plane product that lets
  regulated-industry customers run and audit model inference
  inside their chosen jurisdiction, with a verifiable
  control-mapping export aligned to NIST AI RMF and MITRE
  ATLAS."
- Distinction between the trend bet (jurisdictional
  divergence persists) and the implementation bet (we build
  a control plane, not a model).

*Speaker notes:*
> "The bet is on the control plane, not on any specific
> model. We are not betting on which model wins. We are
> betting that jurisdictional divergence will persist long
> enough to pay back a 3-year build."

**Slide 5 — Investment in units the board can act on**

*Content:*
- Capital envelope, headcount envelope, legal time,
  opportunity cost (the three deferred initiatives named).
- CFO sign-off indicated on the capital figure.

*Speaker notes:*
> "Each row of this slide can be approved, declined, or
> amended independently. If the board approves the capital
> but declines the deferral of initiative X, we will come
> back with a scoped-down version. These numbers are
> CFO-reviewed."

**Slide 6 — The roadmap, at the board level**

*Content:*
- A single-row condensed version of
  [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
  roadmap: year 0 team + design partner; year 1
  design-partner-in-production; year 2 multi-customer plus
  external audit; year 3 scale-or-wind-down.
- Explicit note: interim revenue in years 1 and 2 will be
  immaterial; the board should not expect meaningful
  top-line contribution until year 3.

*Speaker notes:*
> "The hardest part of long bets with boards is the
> interim-metrics problem. I want to be explicit that
> looking at this segment's revenue in year 1 or year 2 is
> the wrong measurement. The right measurement in those
> years is the indicators on slide 7."

**Slide 7 — Kill criteria**

*Content:*
- The five kill criteria from
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  §5, each with its observable, date, and threshold.
- The pre-committed default: three of five missed → the
  default is wind-down, not continuation.

*Speaker notes:*
> "If you remember one slide from this deck, remember this
> one. The company has pre-committed to the shape of the
> wind-down before we commit to the build. This is how we
> keep the bet from becoming a zombie."

**Slide 8 — If we don't make this bet**

*Content:*
- Three scenarios: (a) regulated-industry customers buy
  equivalent capability from a competitor; (b) they continue
  self-building with internal engineering, and we lose
  access to their modernization budgets; (c) the regulatory
  landscape consolidates and the market doesn't materialize
  (in which case the bet was correctly skipped).
- Honest about which scenarios are likely.

*Speaker notes:*
> "Boards appreciate being shown the counterfactual. Most
> presentations only sell the proposed path. This slide
> argues the proposed path is better than the alternatives
> while admitting one of the alternatives (regulatory
> consolidation) would have made skipping this bet correct."

**Slide 9 — Portfolio context**

*Content:*
- Summary of this bet in the context of the two to four
  other major investments the company is making.
- Which are complementary; which is in conflict; the
  specific conflict with the current cost-cutting
  initiative is named.

*Speaker notes:*
> "The real conflict is the current cost-cutting initiative.
> I am asking the board to adjudicate that; I'm not pretending
> there's no conflict."

**Slide 10 — Risks**

*Content:*
- Four risks with mitigation: regulatory consolidation
  (mitigation: year-2 trend review); design-partner churn
  (mitigation: diversify to year-2 customer); engineering
  attrition (mitigation: see
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  team-communication plan); competitive entry
  (mitigation: the 18-month lead from the design-partner
  relationship).

*Speaker notes:*
> "Each of these is a thing that could kill this bet. For
> each one I've named how we detect it and what we do about
> it. If any of them is unmitigated, it's the first one I'll
> flag in the quarterly update."

**Slide 11 — Governance and cadence**

*Content:*
- Quarterly status line in the standing board update.
- Dedicated board agenda item at year-1 and year-2 kill
  checkpoints.
- Named sponsor chain: CEO → CTO → principal engineer /
  team lead.

*Speaker notes:*
> "The commitment is instrumented. The board sees a line on
> this bet every quarter, and a dedicated slot at the
> kill-criteria dates. Surprises at the board level are what
> kill long bets; this cadence is the defense against
> surprises."

**Slide 12 — Decision requested**

*Content:*
- The six numbered decisions from
  [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md)
  §8, each with a tick / cross / amend space.
- Date of the next board update where the bet will be
  reported on.

*Speaker notes:*
> "I'm asking the board to approve, decline, or amend each
> item. The default if any one of these fails is named on
> the item itself. My conviction on this bet is strong, but
> my conviction on each individual decision is specific; I'd
> rather you push back on items than nod through the whole
> thing."

### 2.2 Presenter-conviction statement (unique to this exercise)

Long-bet decks differ from short-bet decks in one specific
way: the board is also evaluating whether the presenter
believes this. The module-level solution calls out: "If the
principal pitching isn't 80%+ convinced, the bet is at
significant risk."

A good deck therefore includes, somewhere in the opening or
closing, an honest statement from the presenter: "I am
pitching this as my own conviction call. I believe the trend
bet is right. I am less certain about the year-2 customer
pipeline; the kill criteria on slide 7 reflect that
uncertainty." Boards can tell when conviction is performed;
they respect specificity about where conviction weakens.

### 2.3 Appendix slides (shown only on question)

- Technical architecture one-pager (not in the main flow;
  only shown if asked).
- Comparable precedent analysis (case-study-grade summary of
  one or two public long-bet precedents from
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md);
  shown only on question).
- Stakeholder commitment map summary from
  [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md)
  (only on question).
- Detailed roadmap from
  [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md)
  (only on question).

Appendix slides are the honest form of "we have detail on
this" — detail is available if asked for but doesn't crowd
the ask slide out of the board's 20-minute window.

## 3. Validation steps

A presentation is validated against **decidability** and
**board-vocabulary fit**, not against a test suite.

1. **The ask is on slide 1 or 2.** If the board has to wait
   past slide 3 for the ask, the deck is doing slides for
   the author rather than the audience.
2. **Every number on a slide has a provenance.** CFO-signed
   or author-estimated; marked as such.
3. **Kill criteria appear on the deck**, not only in the
   appendix. Hiding them signals the author is trying to
   avoid talking about them.
4. **The counterfactual is on a slide.** "What if we don't
   do this" is addressed explicitly.
5. **The portfolio-conflict slide names a real conflict.** A
   portfolio slide that claims "no conflicts" is weaker, not
   stronger, than one that surfaces a conflict for
   adjudication.
6. **The presenter-conviction statement is explicit.** The
   deck does not fake conviction; it states where conviction
   is strong and where it is more conditional.
7. **The deck ends with numbered decisions**, not with a
   summary. A deck that ends in a summary slide ends without
   a decision.
8. **Any fact or number the author is uncertain about is
   flagged** with `<!-- needs-research: ... -->` in the
   speaker notes. This blocks auto-merge.
9. **Length discipline**: 10–12 slides for the main flow, up
   to a further 4 appendix slides. Beyond that, the board
   loses the thread.

## 4. Rubric or review checklist

Grade on a 5-point scale per row. Pass threshold is 24 / 40
with no critical row below 3.

| # | Criterion | Scale 1–5 |
|---|---|---|
| 1 | Ask delivered in slide 1 or 2 *critical* | 1 = buried ; 3 = slide 3–5 ; 5 = slide 1 or 2 |
| 2 | Framed in board vocabulary (revenue growth, defensibility, strategic positioning) *critical* | 1 = pure engineering vocabulary ; 3 = mixed ; 5 = board-vocabulary with technical backup available in appendix |
| 3 | Kill criteria on a main-flow slide *critical* | 1 = absent ; 3 = in appendix only ; 5 = main-flow slide with dated, observable criteria |
| 4 | CFO-signed-off numbers for capital figures | 1 = author-invented ; 3 = mixed ; 5 = all capital numbers CFO-sourced; others labeled as author estimates |
| 5 | Counterfactual slide ("if we don't make this bet") present | 1 = absent ; 3 = mentioned obliquely ; 5 = dedicated slide with honest likelihoods |
| 6 | Portfolio-conflict slide names a real conflict | 1 = "no conflicts" claim ; 3 = acknowledges but doesn't adjudicate ; 5 = names conflict and asks the board to adjudicate |
| 7 | Presenter-conviction statement explicit *critical* | 1 = absent or performative ; 3 = present but generic ; 5 = specific about where conviction is strong vs. conditional |
| 8 | Deck ends with numbered decisions a board can act on | 1 = ends in summary ; 3 = asks approval but ambiguous ; 5 = numbered independent decisions with tick/cross/amend space |
| 9 | Any uncertain claim flagged with `needs-research` in speaker notes | 1 = overclaims silently ; 3 = hedges verbally ; 5 = explicit markers that block auto-merge |

A perfect score is 45. A pass is 27 with no critical row below 3.

## 5. Common mistakes

- **Opening with background instead of the ask.** Boards
  have 20 minutes. Burying the ask on slide 11 is the single
  most common deck failure.
- **Engineering vocabulary.** Terms like "control plane,"
  "inference latency SLO," and "regulatory mapping export"
  are fine in the appendix but need board-vocabulary
  translation in the main flow.
- **Hiding kill criteria.** Boards respect honesty about
  uncertainty. A deck that hides kill criteria in an
  appendix signals the author is uncomfortable with them —
  which the board will then be uncomfortable with.
- **No counterfactual.** Only selling the proposed path
  gives the board a yes/no on your path, not an actual
  investment comparison.
- **"No portfolio conflict."** Almost always false, and
  weaker as a claim than an honest flagged conflict.
- **Fake conviction.** A principal engineer who performs
  certainty they don't have loses board trust. State where
  conviction is strong and where it is weaker.
- **Summary ending.** The deck ends with a summary slide
  instead of numbered decisions. A board left to summarize
  on its own will summarize into a conversation, not a
  decision.
- **Over-long deck.** More than 12 main-flow slides is
  usually the author dumping content. Trim to the ask and
  the decidable items.
- **Appendix that duplicates the main flow.** The appendix
  should contain detail that is *not* in the main flow and
  that is relevant only on question.
- **Overclaiming on precedents.** Citing AWS or TPU as a
  precedent without naming what's similar and what's
  different about your situation is weaker than skipping the
  comparison; see
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md)
  for how to handle precedents honestly.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level solution
  rubric; names the five jobs of the board presentation and
  the "80%+ convinced" conviction test.
- [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) —
  case-study framework whose precedents appear (honestly,
  with caveats) in the appendix slides.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) —
  strategy memo whose decisions this deck surfaces to a
  board audience.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) —
  stakeholder map whose board-engagement cadence is
  represented on slide 11.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) —
  roadmap that slide 6 condenses to a single-row board view.
- [`../../mod-503-cross-org-initiative/SOLUTION.md`](../../mod-503-cross-org-initiative/SOLUTION.md) —
  cross-org communication framing this presentation inherits
  from.

### Official sources

- NIST AI Risk Management Framework (AI RMF 1.0) — the
  control-mapping export anchored on this framework is a
  slide 2 and slide 4 citation.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — adversarial-tactics catalogue referenced on
  slide 2 and in the slide 10 risk discussion.
  https://atlas.mitre.org/
- OWASP Machine Learning Security Top 10 — application-level
  reference cited in slide 2 and used in the roadmap-year-2
  milestone represented on slide 6.
  https://owasp.org/www-project-machine-learning-security-top-10/

### Practitioner implementation examples (not primary sources)

VeriSwarm's board-communication templates, where available,
may be useful as practitioner examples of the ask-first
structure recommended here. They are not substitutes for
primary sources on the frameworks and standards cited.
