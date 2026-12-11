# SOLUTION — mod-505 exercise-01: Long-Term Bet Case Study

> Read this *after* you have attempted the case study. This is a
> worked skeleton, a rubric, and a set of failure-mode callouts,
> not a drop-in answer. The learning target is **judgment**:
> whether you can look at a real multi-year technical bet, name
> the trend and the implementation separately, surface the
> disconfirming evidence that was available at the time, and
> argue a defensible interpretation of the outcome.

## 1. Solution overview

### What the exercise is asking for

The case study asks you to pick one real, publicly documented
long-term technical bet and analyze it along five axes:

1. **The trend** — what was shifting in the technical or
   market landscape that made this bet possible or necessary.
2. **The implementation choice** — the specific commitment the
   company made to ride that trend (product, platform, hardware,
   organizational investment).
3. **The decision criteria at the time** — what would have made
   this bet look wrong in year 0, not with hindsight.
4. **The outcome** — whether the bet paid off, and whether the
   payoff came for the reasons the bet was originally justified
   on.
5. **The transfer** — what the analogous bet is at your own
   organization.

The module-level solution in [`../SOLUTION.md`](../SOLUTION.md)
lists four worked candidates: Amazon's bet on AWS (2002 →
2006), Google's bet on TPUs (2013 → present), the Hadoop
adoption cluster (2008 → 2018), and the
Hadoop→Spark→Ray sequence as it played out at successive
employers. A passing submission picks one bet and goes deep
enough that a reader who knows the technology would recognize
the dynamics.

### What "passing" looks like

A reviewer should be able to answer "yes" to all of:

- Did the author pick a **real, named** bet (not a composite)
  and ground it in publicly documented events?
- Did the author **separate the trend from the implementation
  choice** cleanly enough that one could have been right and
  the other wrong?
- Did the author state the **kill criteria that existed in year
  0** — not what later turned out to be the kill criteria?
- Did the author surface at least one **close-call moment**
  where the bet nearly failed?
- Did the author extract a **principle that transfers** to
  their own context?

A submission that recites the Wikipedia chronology of the
project without analysis fails. The point is the analytical
move, not the history.

## 2. Worked answer or implementation

Below is a worked skeleton for the **Amazon → AWS** bet. Two
condensed skeletons for the other archetypes follow — a passing
submission needs **one** complete case study, not three.

### 2.1 Worked case: Amazon's bet on AWS internal services as a public cloud (2002 → 2006)

#### Facts the analysis rests on

- Amazon reorganized its internal engineering platform around
  service-oriented architecture starting in the early 2000s,
  with the oft-cited "every team must expose its data and
  functionality through service interfaces" mandate attributed
  to Jeff Bezos. This mandate is widely referenced in Amazon's
  own retrospectives and in Bezos's later shareholder letters.
- Amazon Web Services launched Simple Queue Service (SQS) in
  2004, Simple Storage Service (S3) in 2006, and Elastic
  Compute Cloud (EC2) in 2006. Source: AWS's own product
  launch announcements and the archived press releases on
  Amazon's investor-relations site.
- The multi-year investment preceded any public evidence that
  external customers would adopt the services in significant
  volume; the AWS business segment was not separately reported
  in Amazon's financials until 2015.

Amazon did not publicly disclose specific internal-cost or
utilization metrics during the 2002–2006 investment window;
contemporaneous justification is available only at the level
of the services mandate and the public launch announcements
themselves. Metric-level claims from later retrospectives
should be labeled as such.

#### The trend (what the bet was *on*)

The trend bet was that **computation would move from on-prem
capital-expenditure purchase to utility-style consumption by
developers**. Three sub-trends supported it:

- Virtualization (Xen, VMware) had made multi-tenant isolation
  of general-purpose compute practical.
- Broadband and inter-data-center networking had reached the
  point where remote resources were latency-tolerable for many
  workloads.
- A generation of developers building web-native companies
  wanted to provision capacity by API call, not by purchase
  order.

The analytical move: these are three *independent* trends. A
case-study author who collapses them into "the cloud was
coming" has lost the sharpness that makes the case worth
studying. Any one of them could have failed to materialize.

#### The implementation choice (what Amazon actually built)

Amazon's implementation choice was to generalize the internal
service platform it already had — one built to support
Amazon's retail business — and expose it to external
developers. This is a different decision than "we will build a
cloud." The specific implementation choices included:

- Starting with **primitives** (storage, queueing, compute)
  rather than higher-level managed services.
- Pay-as-you-go pricing with no commitment, which was
  commercially radical in 2006 enterprise software.
- Leaving the on-ramp to developers (self-serve credit card
  signup, API documentation) rather than enterprise sales.

A well-regarded strategic analysis of the AWS launch is Steve
Yegge's 2011 "Platforms rant," which is widely cited as a
practitioner description of the Bezos services mandate. It is
secondary, not primary, and should be labeled as such.

#### Decision criteria in year 0

This is the hardest section to do well, because the strong
temptation is to backfill year-0 criteria with year-15 knowledge.
Honest attempts at what would have made the bet look wrong in
2004–2006:

- **Adoption curve**: if external developer signups after 12
  months of S3 were an order of magnitude below internal
  projection, the bet was wrong on the *demand* leg.
- **Unit economics**: if the gross margin of hosting external
  workloads did not improve with scale, the bet was wrong on
  the *supply* leg.
- **Retail cannibalization**: if external customers used AWS
  to compete with Amazon retail in ways that cost more than
  AWS revenue earned, the bet had hidden cost that could
  invalidate it.
- **Legal / regulatory**: if data-residency or carrier
  regulations limited where Amazon could host workloads, the
  addressable market was smaller than planned.

A credible analysis **cites at least one source** suggesting
those were actually the criteria being tracked internally, and
hedges where no primary source exists. Where only later
retrospectives are available, label the claim accordingly.

#### The outcome, and whether it paid off for the right reasons

AWS is now a large and profitable segment of Amazon; the
first-order "did the bet pay off" answer is yes. The
analytical move is the second-order question: did the bet pay
off **for the reasons it was originally justified on**?

A defensible interpretation: partially. The *developer-primitive*
thesis held, but a substantial fraction of AWS revenue by the
late 2010s came from large enterprise commitments the 2006
launch did not anticipate and did not optimize for. Amazon
evolved the business as the market evolved; the original bet
survived, but the shape of the win is not the shape the
original bet predicted.

#### A close-call moment

The Amazon board and external analysts repeatedly questioned
the capex associated with AWS during 2006–2010. The bet
existed in a regime where reversal was discussed; it was not
obvious at the time that AWS would dominate. A good case study
cites a specific contemporaneous critique (industry analyst
report, competing-product launch, internal retrospective) and
shows what evidence resolved it.

A concrete example is Oracle CEO Larry Ellison's remarks to
financial analysts on 25 September 2008, in which he dismissed
cloud computing as "complete gibberish" and asked "when is
this idiocy going to stop" — a contemporaneous public
rejection of the category AWS had bet on, reported at the
time by the business and trade press (see e.g. InformationWeek,
"Global CIO: Oracle's Larry Ellison Embraces Cloud Computing's
'Idiocy'," and the Wikiquote entry collecting the dated
quotations).

#### Generalizable principle, and transfer to a reader's org

The principle: **trend bets and implementation bets can be
graded separately**. A company that got the trend right and
the implementation wrong (e.g., bet on cloud computing but
built an inflexible proprietary platform) would have failed.
A company that got the implementation right and the trend
wrong (e.g., built excellent on-prem virtualization just as
workloads moved to cloud) would also have failed.

For transfer, a reader at an AI-infrastructure company should
ask: what is our analogue? A plausible 2026 analogue is
**inference-serving infrastructure for open-weights models at
scale**. The trend bet (open-weights models will be production
workloads) and the implementation bet (which runtime, which
hardware, which abstraction) can and should be separated. A
good case study ends with the reader's analogue made explicit.

### 2.2 Condensed skeleton: Google's TPU bet (2013 → present)

Facts the analysis rests on:

- Google began internal TPU development in the early 2010s;
  the first TPU paper ("In-Datacenter Performance Analysis of
  a Tensor Processing Unit") appeared at ISCA 2017. Source:
  Google's own research publication and the Google Cloud
  product page.
- TPUs were initially justified by projected growth in ML
  inference load across Google services (search ranking,
  speech, ads), not by external customer demand.
- External availability (Cloud TPU) came several years after
  internal deployment.

Analytical moves the author should make:

- **Trend vs. implementation split**: the trend was "ML will
  become a dominant compute workload at Google." The
  implementation was "build custom silicon." A different
  company could have had the same trend bet and bought NVIDIA
  GPUs instead.
- **Decision criteria**: what internal-workload
  cost-per-inference signal justified continued investment, and
  what signal would have killed it?
- **Outcome ambiguity**: TPUs run a large share of Google's
  internal ML; the external-customer TPU business is smaller
  and is competing with a mature NVIDIA ecosystem. "Did the
  bet pay off" has different answers for the internal and
  external legs.

### 2.3 Condensed skeleton: the Hadoop adoption cluster (2008 → 2018)

Many companies bet on Hadoop as the long-term data platform
between 2008 and 2014. The *trend* bet — that data volumes
would exceed single-node RDBMS and require distributed
storage and compute — was substantially right. The
*implementation* bet — specifically on the Hadoop
MapReduce + HDFS + Hive stack — was invalidated by a
combination of Spark's displacement of MapReduce for most
analytical workloads and the cloud-native object stores (S3,
GCS) displacing HDFS. By roughly 2018, many companies that
had bet on Hadoop were migrating away.

Analytical moves:

- **Separate the right trend from the wrong implementation.**
  Companies that framed their bet as "we will have a
  distributed data platform" rather than "we will have a
  Hadoop platform" transitioned better.
- **Identify the *tell*** that implementations were drifting.
  Rising YARN operability pain and declining query performance
  relative to Spark are concrete indicators that appeared
  years before the formal "we're migrating off Hadoop"
  decisions.
- **Transfer**: ask what the author's team's analogous bet is
  today, and whether it is anchored on the trend or on a
  specific implementation.

## 3. Validation steps

A case study is validated against **evidence quality** and
**analytical sharpness**, not against a test suite.

1. **Every factual claim traces to an official source** — the
   company's own announcement, a published paper, a dated
   press release. Analyst recollections are secondary and
   should be labeled.
2. **Dates are specific** to the year, quarter, or month. The
   reviewer should be able to confirm the event with a web
   search.
3. **Trend and implementation are named separately** in the
   text. If the reader cannot answer "what is the trend bet,
   independent of the implementation bet," the analysis has
   not done the work.
4. **Year-0 decision criteria are stated** without hindsight
   smuggling. The honest form is: "Here are criteria that
   plausibly existed at the time; here is my evidence that
   they did; here is where I am inferring rather than
   citing."
5. **At least one close-call moment is cited**, with source.
6. **Any unverifiable metric is marked** with a
   `<!-- needs-research: ... -->` HTML comment naming the
   specific source that would resolve it. This blocks
   auto-merge.
7. **Length discipline**: 2000–3500 words. Shorter means the
   analysis did not land; longer usually means chronology
   crowded out judgment.

## 4. Rubric or review checklist

Grade on a 5-point scale per row. A passing submission is
≥3 on every row and ≥4 on rows marked *critical*. Pass
threshold is 24 / 40 with no critical row below 3.

| # | Criterion | Scale 1–5 |
|---|---|---|
| 1 | Specific, real, named bet (not composite) *critical* | 1 = fictional ; 3 = real but under-specified ; 5 = specific instance, named dates and sources |
| 2 | Facts traceable to official primary sources *critical* | 1 = no sources ; 3 = mix of primary and secondary ; 5 = every non-obvious claim cites a primary source |
| 3 | Trend bet and implementation bet named separately *critical* | 1 = conflated ; 3 = acknowledged but not analyzed separately ; 5 = each has its own graded evaluation |
| 4 | Year-0 decision criteria stated without hindsight | 1 = pure hindsight ; 3 = partial separation ; 5 = explicit about what would have falsified the bet at commitment time |
| 5 | At least one close-call moment cited with source | 1 = none ; 3 = asserted without source ; 5 = named critique with publication, date, and author |
| 6 | Outcome analyzed for whether payoff came for the originally-anticipated reasons | 1 = "it worked" ; 3 = acknowledges partial mismatch ; 5 = explicit second-order analysis |
| 7 | Generalizable principle that transfers *critical* | 1 = none ; 3 = restates the case ; 5 = principle that survives swapping company name and era |
| 8 | Any uncertain claim marked with `needs-research` | 1 = overclaims silently ; 3 = hedges verbally but doesn't flag ; 5 = explicit markers that would block auto-merge |

A perfect score is 40. A pass is 24 with no critical row below 3.

## 5. Common mistakes

- **Hindsight bias**: writing "AWS was obviously the right
  bet" in 2026 about a 2006 decision. In 2006 it was an
  unusual side project with real internal critics. If your
  case reads as if the outcome was predetermined, you have
  re-written the history.
- **Trend/implementation collapse**: treating the bet on
  "GPUs will matter" as the same bet as "we'll buy NVIDIA
  specifically." A well-structured case keeps these on
  separate ledgers.
- **Wikipedia-mode**: a chronological recitation with no
  analytical move. The question is what the case teaches,
  not what happened.
- **Missing the disconfirming moment**: most successful bets
  had moments where they nearly failed. A case study that
  presents a smooth trajectory has either chosen a boring
  case or glossed over the close calls.
- **Treating "the company made the bet" as a unit**: the CEO,
  the CFO, the engineering org, and the board often disagreed
  about the bet at the time. Flattening that erases the most
  instructive dynamics.
- **Transfer that is too generic**: "We should think about
  trends" is not transfer. Transfer is: "The analogous bet at
  our company right now is X; here is the trend it is on and
  here is the implementation choice; here is what would
  invalidate it."
- **Under-sourcing on motivation**: speculating about why the
  company made the bet without citing their own contemporaneous
  statements. The company's own announcement is the primary
  source for its own motivation, even when the author believes
  the stated motivation was incomplete.

## 6. References

### Local curriculum context

- [`../SOLUTION.md`](../SOLUTION.md) — module-level solution
  rubric; names the four candidate bets and the failure modes
  this exercise tests.
- [`../../mod-501-technical-strategy/SOLUTION.md`](../../mod-501-technical-strategy/SOLUTION.md) —
  the shorter-horizon strategy framing that the long-bet
  analysis plugs into.
- [`../exercise-02/SOLUTION.md`](../exercise-02/SOLUTION.md) —
  the strategy-memo exercise that proposes, rather than
  analyzes, a long-term bet; the case-study framework here
  should prefigure the memo structure there.

### Official sources listed in the work packet

- NIST AI Risk Management Framework (AI RMF 1.0) —
  risk-framing vocabulary applicable to long-horizon AI
  infrastructure bets.
  https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — adversarial ML tactics and techniques catalog;
  useful when the long-term bet concerns ML-infrastructure or
  supply-chain components.
  https://atlas.mitre.org/
- OWASP Machine Learning Security Top 10 — relevant when the
  bet concerns ML components whose adoption carries security
  risk the betting organization must own.
  https://owasp.org/www-project-machine-learning-security-top-10/

### Case-specific primary sources (per worked candidate)

For the AWS case:

- Amazon's archived press releases and investor-relations
  pages for SQS (2004), S3 (2006), and EC2 (2006).
- Jeff Bezos's shareholder letters covering the 2002–2010
  window.

For the TPU case:

- Jouppi et al., "In-Datacenter Performance Analysis of a
  Tensor Processing Unit," ISCA 2017 (Google's own publication).
- Google Cloud TPU product documentation and launch
  announcements.

For the Hadoop-cluster case:

- Apache Hadoop and Apache Spark project release notes and
  announcements.
- The CNCF / ASF project pages for the relevant data
  infrastructure projects.

### Practitioner implementation examples (not primary sources)

VeriSwarm's long-horizon bet retrospectives, where available,
may be useful as *practitioner examples* of the framework
being applied inside an operating organization. They are not
substitutes for primary sources on any specific company's bet.
