# SOLUTION — mod-505 exercise-02: Long-Term Bet Strategy Memo

> Read this *after* you have attempted the memo. This is a
> template, a worked skeleton, and a rubric — not a drop-in
> answer. A real long-term bet memo is specific to the company
> writing it and is the output of conversations with the CTO,
> CFO, affected engineering orgs, and (for the largest bets)
> the board.

## 1. Solution overview

### What the exercise is asking for

A principal-engineer-authored memo that proposes **one**
specific long-term technical bet and makes it **decidable** by
a named executive signer. The audience is the CTO (primary)
plus CFO and VP of Engineering (secondary). The memo must put
the proposal in a form where the signer can approve, decline,
or amend each of its numbered decisions, with resources,
horizons, and kill criteria attached.

The module-level solution in [`../SOLUTION.md`](../SOLUTION.md)
specifies seven sections the memo must cover:

1. **The trend** — what is changing in the world that makes
   this bet possible or necessary; cite evidence.
2. **The bet** — the specific commitment being proposed at
   implementation level.
3. **The horizon** — when payoff is expected (2 years? 5?).
4. **The investment** — headcount, capital, opportunity cost.
5. **The kill criteria** — what observable data, by when,
   would make us stop.
6. **The alternative paths** — if the bet fails, where we
   pivot.
7. **The portfolio context** — what other bets the company is
   making and whether this one complements or conflicts with
   them.

### What "passing" looks like

A reviewer should be able to answer "yes" to all of:

- Can the memo's recommendations be approved, declined, or
  amended by a specific executive sign-off step? (If
  "approved" means nothing concrete happens, the memo failed.)
- Is the **trend** evidence-backed, not just asserted? ("AI is
  big" is not evidence. A cited capability curve or a named
  regulatory shift is evidence.)
- Is the **bet** specific enough to be *falsifiable* — a
  reviewer in year 3 should be able to say "we are / are not
  on the plan."
- Are the **kill criteria** stated as observable facts with
  dates and thresholds, not as vibes?
- Is the **portfolio context** honest about whether this bet
  compounds risk with other bets the company is already making?
- Does the memo state what the company **will not do** to
  preserve this commitment?

## 2. Worked answer or implementation

Below is a worked skeleton for a mid-sized AI-infrastructure
company (~150 engineers) proposing a 3-year bet on **sovereign
and regional inference infrastructure for regulated
industries**. The specific bet is illustrative — the structure
is what the exercise is grading.

### 2.1 Memo header

```
Memo: Proposal — Long-term bet on regional / sovereign
      inference infrastructure, FY26–FY28
From:  [Principal Engineer, Platform]
To:    CTO
CC:    CFO, VP Engineering, Head of Product, OSPO Lead
Date:  [YYYY-MM-DD]
Status: Decision requested — approve, decline, or amend each of
        the six numbered decisions in §8.
```

The memo lives or dies on §8. Everything before §8 exists to
make §8 decidable.

### 2.2 §1 — The trend

Three sub-trends, each with cited evidence, that together
make this bet plausible:

1. **Regulatory fragmentation of AI governance.** Multiple
   jurisdictions have enacted or are finalizing AI-specific
   regulatory regimes (the EU AI Act, Regulation (EU)
   2024/1689, is the canonical reference; other jurisdictions
   are iterating). The AI Act itself does not impose
   inference-infrastructure placement rules; data-residency
   constraints on inference workloads come primarily from
   general data-protection law (notably GDPR, Regulation (EU)
   2016/679, on cross-border transfers of personal data),
   while the AI Act contributes auditing, logging, and data-
   governance obligations for high-risk systems (e.g.,
   Articles 10 and 12). The combination of the two is what
   affects where inference workloads can run.
   https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
2. **Risk-framework adoption in regulated industries.** The
   NIST AI Risk Management Framework (AI RMF 1.0) is used as
   a reference by procurement and risk teams in regulated
   industries. Enterprises increasingly ask vendors to map
   their controls to AI RMF categories.
   https://www.nist.gov/itl/ai-risk-management-framework
3. **Adversarial threat modeling for ML systems is
   mainstream.** MITRE ATLAS is referenced in red-team and
   procurement conversations in sectors that would be the
   buyers for sovereign inference. OWASP Machine Learning
   Security Top 10 similarly anchors application-level
   requirements.
   https://atlas.mitre.org/
   https://owasp.org/www-project-machine-learning-security-top-10/

The analytical move: *note the trends that are independent*.
If AI regulatory fragmentation reverses (one global regime
replaces many), the bet weakens on leg 1. If risk frameworks
converge to a single reference (improbable but possible), the
bet changes shape on leg 2. The memo should name those risks
explicitly.

### 2.3 §2 — The bet

The specific proposed commitment:

> We invest to deliver a **regional inference-control-plane
> product** that lets regulated-industry customers run and
> audit model inference inside their chosen jurisdiction, with
> a verifiable-control-mapping export to NIST AI RMF and MITRE
> ATLAS categories.

The bet at implementation level is on three things:

- **A control plane**, not a model: we are not betting on any
  specific model being the market leader in 2029.
- **Jurisdictional affinity** as a first-class product
  concept: customers choose a region, the control plane
  enforces it.
- **Framework-aligned export** (AI RMF, ATLAS, OWASP ML Top
  10) as the auditing interface, not a proprietary one.

The memo should be explicit about what we are *not* betting
on: we are not betting that any one model will dominate, that
on-prem will displace cloud, or that regulation will land in
any specific form. We are betting that *jurisdictional
variation* in requirements will persist and that enterprises
will pay a premium to deal with it once rather than many
times.

### 2.4 §3 — The horizon

Three years to meaningful commercial signal; five years to
either significant revenue contribution or wind-down. Year-by-
year expectations are the subject of
[`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md);
this section commits to the shape, not the detail.

- **Year 1**: platform usable by one design-partner customer
  in production; AI RMF control-mapping export working for one
  regulatory regime.
- **Year 2**: three paying customers across two regions;
  control-mapping expanded; ATLAS coverage measurable.
- **Year 3**: material enough revenue segment to be line-item
  in the board financials; decision point for scale-up or
  wind-down.

Numbers are intentionally shaped-not-specified here; the memo
should carry CFO-signed-off exact numbers before it reaches
the board. The principal engineer author is not the right
person to invent those numbers alone.

### 2.5 §4 — The investment

The resource ask stated in units an executive signer can
evaluate:

- **Engineering**: 8 engineers in year 1, growing to 14 by
  end of year 2 (a specific org-chart diff, not a vague
  "more").
- **Product / design**: 1 PM, 1 designer, dedicated.
- **Legal / compliance**: ~20% of General Counsel's capacity
  for the first six months (contract language, regulatory
  mapping validation).
- **Capital**: regional compute presence per target region —
  the CFO's input determines whether we lease, partner, or
  build.
- **Opportunity cost**: three initiatives on the current
  roadmap that would be deferred to year 2 to free capacity
  (named explicitly; the memo lists them).

The memo should be explicit that **saying yes to this bet
means saying no to these three specific items on the current
roadmap**. Without that honesty the resource ask is incomplete.

### 2.6 §5 — Kill criteria

This is the section that most memos botch. Kill criteria must
be **observable**, **dated**, and **pre-committed**.

| # | Criterion | Observable by | Threshold |
|---|---|---|---|
| K1 | Design-partner customer in production on the control plane | End of Q4, Year 1 | Milestone met or not met; "nearly met" is "not met" |
| K2 | At least two additional paying customers in two distinct regions | End of Q2, Year 2 | Signed contracts, not LOIs |
| K3 | Control-mapping export validated by at least one external auditor | End of Q4, Year 2 | External auditor's written sign-off; author is not the auditor |
| K4 | Net revenue retention of year-1 customer | End of Q4, Year 2 | ≥ 100%; renewal and expansion not churn |
| K5 | Regulatory landscape still shows jurisdictional divergence | Quarterly review | No single global regime in effect or imminent |

If any three of the five criteria are **not** met at their
dated checkpoint, the memo pre-commits to an explicit review
at which the default is to wind down, not continue. The
burden of proof shifts to the keep-going side.

### 2.7 §6 — Alternative paths

If the bet is killed at year 2, the team and the engineering
assets have to redeploy. The memo names the three most-likely
redeployments:

- **Fold the control-plane abstractions into the core
  platform** as an internal governance layer, usable but not
  marketed as a sovereign-inference product.
- **Spin out the regulatory-mapping work** as an
  advisory-and-tooling business with lower headcount.
- **Repurpose the compute footprint** for whichever adjacent
  workload has the strongest unit economics at the time.

Naming these up front is a hedge against the sunk-cost framing
that will otherwise show up when the bet is in trouble.

### 2.8 §7 — Portfolio context

The memo must name every other bet the company is currently
making, and classify each as **complementary**, **neutral**,
or **conflicting** with this one.

- **Complementary**: a company-wide investment in
  observability tooling for ML systems; the control plane
  consumes that observability surface.
- **Neutral**: a research bet on a particular training
  technique; neither accelerates nor blocks this one.
- **Conflicting**: an aggressive cost-cutting initiative in
  the current fiscal year; this bet asks for growth capital
  during a cost-cutting cycle, which is a real conflict the
  executive signer needs to resolve.

A memo that claims "no conflict with anything else we're
doing" is almost always wrong. The honest form flags the
conflict and asks the signer to adjudicate it.

### 2.9 §8 — Decisions requested

Six concrete sign-off items, each able to be ticked, crossed,
or amended:

1. Approve the overall bet with a 3-year horizon and a dated
   kill-criteria review at end of year 2.
2. Approve the specific engineering headcount (+8 in year 1,
   growing to +14 by end of year 2).
3. Approve the deferral of the three named roadmap items
   listed in §4.
4. Approve the control-mapping-export approach anchored on
   NIST AI RMF and MITRE ATLAS (rather than a proprietary
   framework).
5. Approve the pre-committed wind-down default if three of
   five kill criteria are missed.
6. Approve the portfolio adjudication of the conflict with
   the cost-cutting initiative.

Each of these can be approved, declined, or amended
independently. The memo is explicit that approval of (1) and
(2) without (3) is not a coherent decision — the three
deferred items are how the engineering capacity materializes.

## 3. Validation steps

A strategy memo is validated against **decidability** and
**evidence quality**, not against a test suite.

1. **The memo ends in named decisions.** A reader should be
   able to point at numbered items and tick them.
2. **Every trend claim is sourced.** NIST AI RMF, MITRE
   ATLAS, OWASP ML Top 10, EU AI Act / jurisdiction-specific
   regulatory references, and any cited capability or market
   data should have official-source links.
3. **Numbers that originate from the author** are labeled as
   author estimates. Numbers that come from the CFO's office
   are labeled as such. The memo does not blur the line.
4. **Any unverifiable claim is marked** with a
   `<!-- needs-research: ... -->` HTML comment that names the
   specific source that would resolve it. This blocks
   auto-merge.
5. **The "will not do" list is present.** A memo that only
   adds work has not thought through the opportunity cost.
6. **Kill criteria pass the observability test.** Replace
   each criterion with "X did or did not happen by date D";
   if it doesn't fit that shape, rewrite it.
7. **Length discipline**: 1500–2500 words. Shorter means the
   decisions are not underpinned; longer means the memo has
   bled into a plan document.

## 4. Rubric or review checklist

Grade on a 5-point scale per row. Pass threshold is 24 / 40
with no critical row below 3.

| # | Criterion | Scale 1–5 |
|---|---|---|
| 1 | Specific, falsifiable bet statement *critical* | 1 = vague ("invest in AI") ; 3 = named but ambiguous ; 5 = implementation-level and observable |
| 2 | Trend evidence-backed with official sources *critical* | 1 = asserted ; 3 = mixed primary/secondary ; 5 = every non-obvious trend claim traces to an official source |
| 3 | Kill criteria observable, dated, pre-committed *critical* | 1 = none or vibes ; 3 = present but soft ; 5 = observable, dated, with pre-committed default action |
| 4 | Investment stated in units an executive can evaluate | 1 = hand-waved ; 3 = headcount only ; 5 = headcount + capital + opportunity cost + legal time |
| 5 | "Will not do" list explicit | 1 = absent ; 3 = mentioned vaguely ; 5 = three named deferrals tied to the resource ask |
| 6 | Portfolio context honest about conflict *critical* | 1 = "no conflicts" ; 3 = acknowledges but doesn't adjudicate ; 5 = flags the conflict and asks the signer to adjudicate |
| 7 | Alternative paths named for the "bet is killed" case | 1 = none ; 3 = one generic option ; 5 = three concrete redeployments |
| 8 | Memo ends in numbered decisions a signer can tick | 1 = narrative only ; 3 = asks approval but ambiguous ; 5 = numbered, independent, decidable items |
| 9 | Any uncertain claim marked `needs-research` | 1 = overclaims ; 3 = hedges verbally but doesn't flag ; 5 = explicit markers that block auto-merge |

A perfect score is 45. A pass is 27 with no critical row below 3.

## 5. Common mistakes

- **Vague kill criteria**: "if it's not working" is not a kill
  criterion. The valid form is "if by Q4 of year 2, fewer
  than three paying customers in two regions, we re-plan."
- **Trend bet without evidence**: "AI is going to be big" is
  true and useless. The memo must reach specificity that a
  skeptical reader could disagree with.
- **No "will not do" list**: a memo that only adds work is
  incomplete. Every long-term bet costs something else; name
  it.
- **Portfolio section that reads as "no conflicts"**: almost
  always false. An honest memo surfaces at least one real
  conflict for the signer to adjudicate.
- **Sign-off ambiguity**: "approve the direction" is not a
  decision. The memo must contain numbered items that can be
  approved independently.
- **Kill criteria pinned too far out**: if the earliest kill
  review is 36 months out, the memo is really proposing a
  three-year commitment with no exit. Kill checkpoints at
  year 1 and year 2 are much more credible than year 3 only.
- **Author smuggling CFO numbers**: a principal engineer
  should not invent capital numbers. The memo should either
  carry CFO-signed-off numbers or explicitly flag that those
  numbers are pending CFO review.
- **Conflating trend bet with implementation bet**: see
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md).
  The memo should separately defend "the trend is real" and
  "this implementation rides the trend."
- **Missing the people side**: the memo is silent about who
  on the engineering team will lead this and whether they
  know it is a long bet. That is a stakeholder-mapping
  problem the memo should at least point at; the full plan is
  in [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md).

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level solution
  rubric; lays out the seven required sections and the
  structural failure modes.
- [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) —
  case-study framework that supplies the trend-vs.-implementation
  distinction used in §1 and §2 of the memo.
- [`../exercise-03/SOLUTION.md`](../exercise-03/SOLUTION.md) —
  stakeholder-mapping exercise that this memo's §8 decisions
  point into.
- [`../exercise-04/SOLUTION.md`](../exercise-04/SOLUTION.md) —
  year-by-year roadmap that this memo's §3 and §5 commit to
  at summary level.
- [`../../mod-501-technical-strategy/SOLUTION.md`](../../mod-501-technical-strategy/SOLUTION.md) —
  the shorter-horizon strategy framework this memo plugs
  into.

### Official sources

- NIST AI Risk Management Framework (AI RMF 1.0) — the
  control-mapping export referenced in §1 and §2 is anchored
  here.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — the adversarial tactics and techniques
  reference the control plane maps to for red-team and
  procurement audiences.
  https://atlas.mitre.org/
- OWASP Machine Learning Security Top 10 — the
  application-level reference for ML-system risks that
  procurement teams cite.
  https://owasp.org/www-project-machine-learning-security-top-10/

### Practitioner implementation examples (not primary sources)

VeriSwarm's strategy-memo templates, if available, may be
useful as practitioner examples of how long-bet proposals are
shaped inside an operating organization. They are not
substitutes for primary sources on trends, regulations, or
risk frameworks cited in the memo.
