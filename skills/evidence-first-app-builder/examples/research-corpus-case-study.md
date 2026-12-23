# Case study: a 21,000-line research corpus in one overnight production

This is a real production record, not a fictional illustration. In December 2026
a single agent session produced the complete research and execution-planning
corpus for a cross-platform screen-time and app-control product: competitor
teardowns, platform capability analysis, behavioral evidence, monetization and
distribution research, product strategy, six stage plans, ten feature
specifications, architecture diagrams, infographics, UI mockups, and a copy
deck. Roughly 21,400 lines of markdown, 541 registered sources, 15 logged
critique and repair loops, produced in under 24 hours of wall time across one
overnight session and one following day.

The corpus lives in a private product repository. This document records the
**method** — what was done, in what order, what was browsed, what broke, and
what the method lessons are. Strategic content is deliberately abstracted;
the process is the reusable asset.

## Why this case study exists

The core method (research before code, evidence tiers, checklists ticked with
proof) was already documented. What this production tested was **scale and
depth**: not one competitor study but 25 full dossiers, not one evidence
marker discipline but a centralized source registry sustained across a dozen
parallel writers, not one review pass but an adversarial critique-and-repair
system. Several techniques were invented under pressure that the base method
did not describe. They are recorded in section 6 as candidate canonizations.

---

## 1. What was produced, honestly measured

| Artifact class | Count | Notes |
|---|---|---|
| Competitor dossiers | 25 | 10 iOS + 12 Android + 3 regional, each exactly 17 sections, 260-500 lines |
| Research documents | 15 | platform teardowns (951 and 773 lines), behavior/UX evidence, UI pattern inventory, safety/legal scan, monetization, distribution |
| Strategy documents | 5 | product strategy, owner-decision register (11 decisions), feature prioritization, naming brief, failure-mode map |
| Stage plans | 6 + build layer | validation spikes through expansion, plus a per-release build checklist layer translating plans into repo/module/screen tasks |
| Feature specifications | 10 | 3,500+ lines in a fixed 9-section format |
| Visual artifacts | 8 rendered PNG sets | architecture diagrams, infographics, 6-screen mockups |
| Evidence system | 541 sources | one centralized register, zero duplicate IDs, every dossier claim resolvable |
| Critique loops | 15 | numbered, logged, with corrections applied and verified |

## 2. The production sequence, step by step

The actual order of operations, with what each step consumed and produced.

### Step 0 — workspace and operating system first (30 minutes)

Before any research: one directory, a README describing the commission, an
evidence system (empty source register, empty review log), and a written
research operating system document defining the evidence tiers
(✅ sourced fact · ◐ supported · 💭 inference · ⚠️ unresolved), the citation
discipline, and the anti-invention rules. **Nothing was researched before the
accountability structure existed.** This ordering is the single most important
decision in the production: everything later was cheap to verify because the
ledger existed before the first claim.

### Step 1 — reference-format study before production

The commission referenced prior research artifacts the owner admired. Two of
them were read in full before any writing, and their structural conventions
(numbered sections, evidence markers, per-competitor depth) were extracted
into a dossier template first. Producing the template before the content meant
every parallel writer later produced comparable artifacts — the corpus's
uniform 17-section structure across 25 dossiers comes from this step, not
from discipline after the fact.

### Step 2 — breadth scan, then deep dives

1. Candidate scan first: a wide net (store searches, category listings,
   "best X" articles, community mentions) produced a candidate universe of
   roughly 40 apps per platform.
2. Selection with diversity constraints: minimum counts per platform were a
   commission requirement, but the scan also enforced coverage of the three
   target markets and of archetype diversity (blockers, timers, launchers,
   hardware, parental control, regional players). The final 25 were chosen
   deliberately, not by rating rank.
3. Deep dossiers one at a time, parallelized across subagents, each against
   the fixed template. Per-competitor source material: both store listings in
   multiple regional storefronts, review mining (recent-100 reviews versus
   lifetime ratings — the delta is where the truth lives), vendor marketing
   claims, help-center documentation, privacy labels versus marketing copy
   contradictions, founder interviews and press, academic studies where they
   existed, and open-source code for the technical teardowns.

### Step 3 — the evidence register as shared infrastructure

Every source anywhere in the corpus got one row in one central register with a
sequence ID, URL or artifact path, access date, and reliability notes. Rules
that made it work at scale:

- **Register-tail discipline for parallel writers:** every agent re-reads the
  tail of the register before appending, and appends contiguously. Twelve
  parallel writers produced zero duplicate IDs across 541 rows.
- **Claims in documents cite the register ID; the register owns the URL.**
  Documents never carry raw URLs inline, which made correction propagation
  possible (fix once, everywhere correct).
- **Access dates are mandatory** because store facts rot — a price or rating
  count is a dated capture, not a fact about the world.

Failure that still happened: two agents independently invented citation
schemes (one register-resolving, one self-contained per-dossier) for two
dossiers written concurrently. Both schemes were internally consistent and
validated, so the resolution was documentation, not conversion. Lesson: the
citation scheme must be fixed in the template itself, not left to writer
discretion.

### Step 4 — platform truth teardowns in parallel with competitor work

While dossiers ran, two deep technical documents were written: what each
platform actually permits and reliably sustains (not what marketing claims).
Sources: official API documentation, OS-level behavior documentation,
developer-forum failure reports, open-source implementations of the hard
parts. Three OSS repositories implementing the riskiest feature class were
cloned and read — their detection architectures, scoring functions, and
maintenance realities extracted as concepts, with license constraints
recorded and a clean-room rule enforced (concepts yes, code never).

### Step 5 — synthesis only after evidence existed

Strategy was written strictly after the evidence base: positioning analysis,
an owner-decision register (11 decisions, each with evidence constraints and
a recommended default — the owner decides, the record shows both), feature
prioritization with evidence anchors per row, a failure-mode map enumerating
every documented way products in this category die. Then execution planning:
six stage plans with falsifiable gates, ten feature specifications in a fixed
format, a build layer translating plans into repository/module/screen/component
tasks with competitor provenance per UI element.

### Step 6 — visual artifacts as evidence communication

Architecture diagrams (mermaid), editorial infographics (generated SVG via
script), UI mockups (generated SVG wireframes). Technical lessons recorded:
render mermaid PNGs directly through mermaid-cli — conversion through other
tools silently drops text; generated SVG needs explicit viewport overflow
checking; every render must be visually inspected, not just produced.

### Step 7 — critique loops, including one hostile pass

Fifteen numbered loops total, logged in one review log. The load-bearing one
was a dedicated adversarial review of the strategy and plans: instructed to
try to kill the thesis, not to polish it. Verdict structure: severity-graded
findings (kill / serious / minor), each with file:line evidence, specific
repairs, and exact repair locations. The result: 2 kill findings, 12 serious,
4 minor — including one genuinely fatal gap (no distribution thesis anywhere)
that the mainline work had completely missed. All findings were repaired in
the documents themselves, not in side notes, and repairs were logged as their
own loop.

**The loop discipline that makes this work:** critique agents never edit the
documents they review, and repair is a separate logged pass. Mixing the two
produces unaccountable drift.

### Step 8 — verification passes independent of production

Separate from critique: load-bearing causal claims were re-verified against
primary sources after writing. Two pivotal academic findings the entire
mechanical thesis rests on were re-read at source and confirmed exactly —
including one nuance the corpus had correct but easy to oversell (the
effectiveness intervention also increases attrition; the strategy must hold
the tradeoff, not just the benefit). Structural validation ran repeatedly:
every internal document link resolves, every citation ID resolves, table
integrity, no duplicate register rows, template section completeness across
all dossiers and specs.

---

## 3. What was browsed, by source class

Honest inventory of the evidence diet, in descending order of value density:

| Source class | What it yielded | Access notes |
|---|---|---|
| Store listings in multiple regional storefronts | pricing per market, rating counts, screenshot copy, category rankings | API-accessible, scriptable, dated captures |
| Store reviews, recent-N versus lifetime | reliability collapse patterns, betrayal events, complaint clusters by theme | the single highest-value source class in the production |
| Academic papers (primary sources) | the causal evidence the whole thesis rests on | two papers carried the mechanical core; both verified exactly as cited |
| Official platform documentation | API truth, entitlement gates, OS-level behavior | necessary but insufficient — documentation describes intent, not reliability |
| Developer forums and issue trackers | production failure modes documentation never mentions | noisy but irreplaceable for reliability truth |
| Open-source repositories | working detector architectures, maintenance costs, license constraints | read for concepts; license hygiene enforced |
| Founder interviews, podcasts, press | acquisition histories, growth engines, pricing journeys | self-reported — marked ◐ even when the speaker is primary |
| Keyword/search captures | shelf occupation, regional localization gaps, emerging-vocabulary openings | dated snapshots, volatile by nature |
| Regulatory texts | child-protection law exposure, consent mechanics | one regulation remained unverifiable through official channels and is honestly flagged as mirror-derived |
| Vendor pricing/benchmark reports | category economics, cancellation drivers, payment rails | third-party transcriptions flagged for verification; never treated as exact |
| Community rules and archives | demand concentration and anti-marketing norms | direct access partially blocked; aggregator-mediated with reliability caveats |
| Competitor help centers | what vendors admit breaks | the admission papers of the category |

What was NOT browsed: paywalled analytics platforms (their numbers are modeled
estimates, and the corpus rules forbid presenting them as exact), and
competitor apps themselves — no live device teardowns were performed, which
remains an honestly documented gap with a validation path.

## 4. Parallel-agent orchestration lessons

The production ran up to a dozen concurrent subagents at peak. What was learned:

1. **Disjoint file ownership is non-negotiable.** The one overwrite incident
   of the production: two writers on the same dossier file, completed work
   destroyed mid-validation. Recovery happened because a backup discipline
   existed. Never again: one file, one writer, no exceptions.
2. **Rate limits are a scheduling fact, not an error.** Mid-production, the
   agent fleet hit model rate limits for roughly 90 minutes. The correct
   response was sequencing, not abandonment: main-thread synthesis work
   (which needs the most context anyway) while limits reset, then resumption
   of the research agents. Several dossiers were finished by resumed agents
   or in the main thread. The corpus completeness was validated after the
   fact, not assumed.
3. **Subagents write artifacts; the main thread owns synthesis and
   corrections.** Every integration decision, every contradiction resolution,
   every repair was main-thread work. Delegating integration produces
   incoherence that costs more than it saves.
4. **Completion notifications are not completion.** Agents report done when
   their validation passes; the corpus-level check (does this artifact
   contradict five others?) is still owed by the coordinator.

## 5. Integrity failures and what they cost

Recorded because they are the real tuition:

- **Batch-edit anchor failure.** A scripted multi-file repair pass used
  string replacement without per-edit verification. Several edits silently
  never landed, and one inserted content into the wrong section (a count-1
  replace hit the first matching anchor in the file, not the intended one).
  Discovered only because a later pass audited the actual files against the
  review log's claims. Lesson now canonized in the corpus: batch string-replace
  edits require per-edit assertion, and repair claims must be verified against
  file truth, never against the log. **Trust the files, not the log.**
- **Concurrent-write overwrite.** Described above. Cost: one dossier written
  twice, citation-scheme split persisting in the final corpus (documented,
  validated, not converted — conversion would have orphaned register rows for
  zero reader benefit).
- **Template drift under delegation.** One spec family initially shipped with
  shallow sections; caught in structural validation (every template section
  present, minimum content depth). Fixed by re-specification, not by lowering
  the bar.
- **Stale summary fragments.** The final report briefly contradicted the
  corpus state (counts and gaps written before the last completions landed).
  Lesson: the report is written last, and its inventory claims are
  machine-verified against the filesystem, not remembered.

## 6. Method extensions this production validates

Candidates for canonization into the base method, in priority order:

1. **Distribution research is a first-class research track, and its absence
   is a kill-level finding.** The base method covers competitor, market, and
   pricing research. It does not cover how the product reaches users: store
   search economics, shelf occupation, acquisition engine analysis per
   competitor, seasonality of demand, channel reality per market. The hostile
   critique's most important catch was exactly this — a superior product that
   cannot reach its users at the moment of need is not a business. Any product
   research phase that ends without a distribution thesis is incomplete.
2. **The adversarial critique loop as a required gate.** Not review-for-polish
   but review-for-killing, with severity grades, file:line evidence, and
   mandatory repair tracking. The behavioral core of the strategy survived;
   the business execution layer did not, and would have shipped broken.
3. **The owner-decision register as the bridge artifact.** Research ends in
   neither documents nor code but in decisions. Eleven decisions, each with
   evidence on each side, a recommended default, confidence tier, and explicit
   flip conditions. Agents recommend; the owner decides; the record shows both.
4. **Evidence-inflation discipline.** Three claims must never merge: the pain
   exists (complaint clusters), competitors fail at it (teardown evidence),
   and users will pay for the solution (requires demand validation). The first
   two are researchable; the third is not — it is a test. The critique caught
   the corpus presenting complaint evidence as commercial validation twice.
5. **A centralized evidence register when corpus scale exceeds a handful of
   documents.** The per-document citation style of the base method does not
   survive 40+ documents and parallel writers. One register, sequence IDs,
   tail-append discipline, access dates mandatory.
6. **Failure-mode mapping before strategy finalization.** Enumerating how the
   product dies — structural churn, ornamental differentiation, policy
   collapse, maintenance economics — forces the strategy to answer real
   deaths rather than imaginary ones. Half the critique's findings were
   already named in the failure-mode map but had not propagated into the
   plans; the map is only worth what propagates out of it.
7. **Component-level competitor provenance in design and build artifacts.**
   Every UI component in the build layer carries its best-in-class reference
   and evidence tier. Features and interfaces derive from proven mechanics —
   "copy all mechanics, no copy" — with invention reserved for the documented
   whitespace positions. This is the direct implementation of the commission's
   rule that features and UI must be based on the good things competitors
   proved.
8. **Pre-registered numeric thresholds for stage gates.** Gates like
   "retention green" are unfalsifiable. The repair: owner sets numbers before
   seeing data, because the corpus cannot supply universal defensible values.
   A gate defined after measurement is not a gate.
9. **Negative-evidence spike interpretation.** A store-review probe passing
   does not authorize the roadmap; it rules out immediate rejection only.
   Spikes answer the question asked, not the question wished.
10. **Architecture-decision propagation sweeps.** When an owner-level
    constraint lands mid-process (in this production: "there is no server"),
    the correct response is a corpus-wide sweep with a logged loop, a residual
    scan proving zero silent violations remain, and honest treatment of the
    consequences (including the features the constraint kills).

## 7. What remains unproven

Honest limits of this production itself:

- No live device teardowns of competitor apps — store and review evidence is
  strong, first-party screen captures would be stronger.
- No demand validation has run — the distribution thesis is evidence-informed
  but untested; the validation spikes are designed, not executed.
- Several pricing benchmarks rest on third-party transcriptions flagged for
  verification before use in decisions.
- The critique-and-repair system validated internal consistency, not external
  truth. A corpus can be perfectly consistent and perfectly wrong about the
  market. The spikes exist for exactly this reason.
- One regulatory question (a specific regional child-protection instrument)
  remains canonically unverified — mirror-derived, flagged, and gated on
  professional counsel rather than further desk research.

## 8. Replication checklist

For the next corpus of this class, in order:

1. Write the accountability structure first: evidence tiers, register,
   review log, operating rules — before any research.
2. Study reference formats before producing; fix templates before delegating.
3. Breadth scan with diversity constraints, then parallel deep dives with
   strict file ownership.
4. Fix the citation scheme in the template itself.
5. Platform truth teardowns in parallel with competitor work.
6. Synthesis strictly after evidence; owner-decision register as the bridge.
7. Distribution research as a first-class track, not an afterthought.
8. Hostile critique before plan finalization; repairs in the documents;
   verification passes independent of production.
9. Visual artifacts as evidence communication, visually verified.
10. The report is written last, machine-verified against the filesystem.
