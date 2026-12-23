---
name: evidence-first-app-builder
description: Plan, design and build a new mobile or desktop app with an evidence-first method - research before code, a stack chosen from requirements, contract-tested core logic, numbered checklists ticked only with proof, design done before app screens, and atomic semantic commits.
---

# Evidence-first app builder

A step-by-step method for taking an app from idea to release-ready. It covers research, planning, architecture, design, implementation, testing, documentation and commits. It was distilled from a real multi-platform project built this way and is written to be reused for any app.

The method is fixed. The stack is not. Choose the stack from the requirements (section 3).

## Bundle files

- [Folder structure](references/folder-structure.md): destinations, naming and stack variants (sections 2-3).
- [Outputs and acceptance](references/outputs.md): artifact contracts for every phase and gate (section 4).
- Planning templates: [build plan](templates/build-plan.md), [feature study](templates/feature-study.md), [ADR](templates/adr.md), [competitor study](templates/competitor-study.md) (section 5).
- Design templates: [direction](templates/design-direction.md), [handoff](templates/handoff.md), [journey JSON](templates/app-journey.json) (section 9).
- Proof templates: [checklist](templates/checklist.md), [testing guide](templates/testing-guide.md), [release checklist](templates/release-checklist.md), [visual QA runbook](templates/visual-qa.md) (sections 6-7 and phases 7-8).
- Ideation templates: [ideation record](templates/ideation.md), [spike review](templates/spike-review.md) (phase 0 and phase 1).
- [Reference architectures](references/reference-architectures.md): proven module shapes per common stack, as starting points not mandates.
- [Stage micro-checklists](references/stage-checklists.md): the fine-grained per-phase completion contract — copy each block into the project checklist and tick with evidence.
- [Worked feature gate](examples/offline-ledger.md) and [journey example](examples/offline-ledger-journey.json): compact fictional records, with runtime gaps left explicit.
- [Research corpus case study](examples/research-corpus-case-study.md): a real overnight production of a 21,000-line evidence corpus - the method at scale, with parallel-agent lessons, integrity failures, and ten candidate method extensions.

**The heart of the method is docs and design before execution.** Most of the value comes from three things done before code: planning the features (section 5), building the design file in FigCraft (section 9), and writing the handoff that ties every screen to real logic. Code is the last step of a feature, not the first.

## The docs-and-design gate (hard rule)

No feature code is written until, for that feature:

1. It has an F-id in a feature study with what, why, how, options with licences, the module it lands in, its interface, and its test recipe (5.7).
2. It is in the priority matrix and the checklist with a step number (5.8, 7).
3. It has a row in the feature -> screen -> calls map, its journeys, and its states (9.2).
4. Its screens exist in the design file, in both themes, with components from the library, and are in the handoff and the journey manifest (9.3-9.6).
5. The owner has accepted the scope (5.6).

The only code allowed before the gate is a spike that answers a question the docs cannot (phase 1), and the spike's result goes back into the docs.

---

## 0. When to use

Use when starting a new app, or continuing one built with this method.
Do not use for one-off scripts, or for a repo with its own established conventions (follow those).

A house, team or family standard (design system laws, platform rules, ecosystem contracts) layers on top of this method. Where the two disagree on style or mechanism, the house standard wins; where they disagree on evidence or process, this method wins. Record the layering in the build plan.

## 1. Principles

1. **Research before code.** Competitor study, feature study and a sharpened brief come before the first module. Every claim cites a source and a date. Your own reading is marked "inference". Mark evidence inline by tier: a sourced fact, an inference to validate, or a gap that needs checking. One post is one voice: never turn a single anecdote into a count, a percentage or a trend. A source you cannot open becomes a task for the owner, never a silent gap and never invented content. Every study ends with a limits section: what was not covered and what could not be verified.
2. **Requirements pick the stack.** Write the requirements first, then choose the stack in an ADR. A shared native core is a choice for specific needs, not a default.
3. **Logic apart from UI.** Domain logic lives in a module with no UI, no platform APIs and no user-facing strings. It returns data and typed codes. The UI layer owns screens, permissions, storage, billing and sharing.
4. **Ports for anything swappable.** A platform service, an ML model, a third-party SDK or a file format sits behind an interface. The core owns the flow. The port only does the swappable part.
5. **Contracts are versioned files.** Every persisted or exchanged format gets a schema and a test that fails when code and schema drift. Optional additions keep the version. Renames, removals and meaning changes bump it, and readers migrate old files.
6. **Numbers, not opinions.** Quality bars (accuracy, size, latency, memory, tap count, network calls) are written up front and measured by a scorer. A default changes only when it beats the old one on agreed gates. Desktop numbers are not phone numbers.
7. **One numbered checklist is the completion contract.** A step is ticked only with evidence written next to it. Gaps and limits are written down, never hidden.
8. **Decisions are ADRs.** Every non-obvious choice gets an ADR. It stays Proposed until the owner accepts it.
9. **Design before app screens.** Direction, then a design source of truth, then a handoff table, then journeys. Screens are built from frames, not redrawn.
10. **Atomic semantic commits.** One concern per commit, conventional prefix with a scope, plain subject, a body that says why. Every code commit passes format, lint and tests.

## 2. Repository layout

Use the folder-structure reference in Bundle files for naming rules and stack-specific trees.

Adapt names to the stack. Keep the roles.

| Path | Role |
|---|---|
| `README.md` | One paragraph on the product, layout table, the 3 commands to test it, "Read next" links |
| `core/` | Domain logic and its tests (shared core, or per-platform domain modules) |
| `sdk/` or `packages/` | Packaging of the core for each app (only when the core is shared) |
| `contract/` | Schemas and shared data both apps read: formats, feature/tier table, locales, remote config keys. README states the versioning rule |
| `tools/` | Dev-only scripts: model or asset fetch, fixture generators, evaluation scorers, device proof scripts |
| `fixtures/` | Deterministic test inputs with a `truth.json`. Downloaded sets are gitignored |
| `design/` | Direction doc, handoff, journeys, coverage audit, tokens, brand generator, design source file and previews, research notes |
| `docs/` | Numbered studies and plans, `CHECKLIST*.md`, `adr/`, `plans/`, `spikes/`, `research/`, `guides/`, `architecture/` |
| `apps/<platform>/` | Created only after design and app spec are done |

Gitignore from day 1: build output, generated bindings or code, downloaded models and datasets, evaluation runs (`out/`), virtual envs, caches, reports.

Large binaries are never committed. A script fetches them, pinned by version and sha256.

## 3. Choosing the stack (ADR 0001)

Write the requirements, then pick. Typical outcomes:

| Requirement | Suggested shape |
|---|---|
| One app, one platform, normal CRUD | Native app with a pure domain module inside it |
| iOS + Android, logic is ordinary business rules | Kotlin Multiplatform shared domain, or two native apps sharing `contract/` |
| iOS + Android, heavy compute (image, ML, crypto, parsing) that must behave identically and run offline | Shared native core (Rust or C++) with generated bindings (e.g. UniFFI), Android NDK, iOS static library |
| Web + mobile | Shared TypeScript domain package (use pnpm), native or web UI per surface |
| Desktop tool | Single binary preferred, zero install |

Rules for the decision:

- List candidates with licence, binary size, speed, accuracy, team skill, build complexity.
- Spike the riskiest candidate on every target before accepting (section 4, phase 1).
- If a shared native core is chosen: generated bindings only (no hand-written glue), one runtime per process for heavy engines, and package tests on each platform.
- Python or other dev tools never link the app. They talk to it through files and a CLI.

Toolchain discipline, whatever the stack:

- Pin the latest stable of every element at birth — language, build plugins, store billing SDKs, crash/analytics kits. Latest stable means not beta, not RC, not a milestone; nightly never ships.
- One version catalog per repo (a version catalog file, one package manifest, one Xcode project setting) — version numbers never appear inline in build files.
- The minimum OS floor is a reach decision recorded in the build plan with a reason; compile and target SDK levels track the current stable release.
- An upgrade is its own commit, never smuggled into a feature commit. A major-version bump of the language or build system gets the spike treatment: build, run the suite, walk the QA matrix.
- Exact pinned versions, lockfiles committed. A dependency published less than a week ago is not adopted without a written reason — most supply-chain attacks are caught inside that window.

Product-class shapes that change the spike:

- **A game** spikes fun, not technology: the core loop playable in primitive form within days, refined through repeated playtests. A loop that is not fun in primitive form dies — graphics will not save it. Audio and art assets are properly licensed or made in-house, never fabricated without rights. Engine choice weighs licence fit (royalties, accounts, telemetry), export targets and binary size against the team's skill.
- **A browser extension** ships on the current manifest generation, justifies every permission in one line in the spec, decides single- or multi-browser explicitly at birth (retrofitting a second browser costs far more), and treats its permissions list as the product's privacy contract.

## 4. Phases, step by step

Use the outputs reference in Bundle files as the acceptance contract for each phase, and the stage micro-checklists reference as the per-phase line-by-line completion contract — copy each block into the project checklist.

Each phase ends with its docs and checklist ticks committed.

### Phase 0. Ideation, brief and research (docs only)

1. `docs/idea.md`: the raw idea, written the day it appears — the job in one sentence, who hurts today, what they use instead, why now. This anchor lets later research be checked against the original intent instead of drifting silently.
2. Ideation record (template in 5.12): diverge first — list every shape the product could take across the whole category before picking one — then converge to a shortlist of at most three, each with a differentiator named in one phrase. A differentiator that cannot be named in one phrase is not a differentiator. Test the idea against the kill criteria (5.13); killing or pivoting here costs research, not months.
3. `docs/00-platform-approach.md`: options per platform, dated constraints found. Include the store-review position of the product category — a category the stores reject is fatal, and the time to learn that is now.
4. `docs/01-competitor-study.md`: table *App | Free tier | Paid | Paywalled*. Per competitor: Features, Complaints (from reviews), **Take**, **Skip**. Mark dead competitors with their death date and cause where knowable — they are the cheapest research you will ever read. End with "Our position".
5. `docs/02-core-approach.md`: candidates for the hard part, compared on licence, size, speed, accuracy. Open with the existing-asset audit (5.14): what the team already owns that this product needs.
6. `docs/02b-distribution-study.md`: how the product reaches users — store-search shelf occupation for the category's keywords, each scaled competitor's actual acquisition engine, demand seasonality, channel reality per launch market, and community rules that forbid direct marketing. A superior product that cannot reach its users at the moment of need is not a business, and in a real hostile review of a large corpus this absence was graded kill-level (case study, section 6.1). If the study cannot name a plausible engine matched to the product's nature, that is a kill-criteria input, not a marketing problem to solve later.
7. `docs/03-build-plan.md`, opening with **0. Sharpened brief** (section 5.3), then **Definition of done** as *# | Criterion | Bar | Checked by* (mark unmeasured bars "tune"), milestones that each end in a check a third party can run, spikes, and open items for the owner (name, minimum OS, pricing). The markets decision belongs here, before design: it fixes the launch language list.
8. Feature studies (`04-`, `06-`, ...): F-numbered features with what/why, module, function signatures, algorithm, interface shape, licence of any model, and **one test recipe per feature** (section 6).

### Phase 0b. Feature planning and design (before any feature code)

- Feature studies, priority matrix and checklist (sections 5.7, 5.8, 7).
- Design study, direction, feature -> screen map, journeys, states, IX, then the FigCraft file, critique, accessibility pass and handoff (section 9).
- Product plan and free/paid boundary early, because it changes screens (phase 6 notes).
- A design stage is done when another agent could build the apps from the file and the handoff without asking questions.

### Phase 1. Spike the unknowns

- Write the decision as a draft ADR first — the best hypothesis, with the exact decision points the spike must settle. This forces the question into words.
- Prove the riskiest thing end to end on every target (desktop, iOS simulator, Android emulator, browser) before building more. Measure numbers, not impressions.
- Write `docs/spikes/s0-<topic>.md` (template in 5.4).
- Write ADR 0001 from what the spike proved.
- When the spike contradicts an earlier decision, write a spike review (template in 5.4a): walk every decision point of the original ADR with a verdict — confirmed or amended — each with the measured evidence. State what would reopen each decision. A spike that ends without confirming or amending anything was not a spike; it was procrastination.

### Phase 2. Fundamentals as vertical slices

- Write the plan file (template in 5.2) and the master checklist (section 7).
- First commits: `chore(repo)` gitignore, `chore(tools)` pinned asset fetch, `feat(core)` first modules, `feat(cli)` desktop runner, `feat(bindings)` if any, `chore(eval)` scorer, `chore(mobile)` device proof, then docs.

### Phase 3. Improve with measurement

- Baseline report first. Then candidate vs baseline with explicit gates (e.g. "golden exact, errors no worse, device time at most 2x").
- Sweep thresholds, pin the chosen value in config, add a test that pins it. Record surprises as **Found** and limits as **Gap**.

### Phase 4. Capabilities, one slice per feature

- Repeat the slice recipe (section 6) in checklist order.
- Cut scope on purpose. The owner sets scope. Deferred steps move to the next checklist with their number, never silently dropped.

### Phase 5. Packaging

- Package the core for each app with tests that call every new public entry on the simulator, emulator or browser.
- Optional add-ons (third-party SDKs, extra models) ship as separate packages.
- The repository README is the product's storefront: generated banner and icon up top (never hand-made one-offs), the one-sentence direction, then the docs map. The asset family — icon and banner in light and dark variants, a mono variant, animated variants where the brand system produces them — lives in one canonical folder under one naming convention, with a static fallback committed beside every animated asset.

### Phase 6. Product, monetisation, design

- Product plan: "Recommendation in one page" first, then tiers, prices, trial, and what is never paywalled. The free/paid boundary lives in `contract/features.json`.
- Sensible defaults: generous free core, no ads, no watermark, no forced account, yearly + lifetime plans, a trial reminder before charging, no dark patterns.
- Honest paywall mechanics: the price shown is the store's own localized price string, never a hardcoded one; restore purchase is visible without scrolling; no fake urgency (countdowns, "only today", invented discounts).
- Price changes grandfather early buyers — existing paying users keep their terms. This is a trust decision, not a revenue decision.
- Regional tiers are validated per store console before submission: a price that is trivial in one market can be a day's wage in another, and store tier mappings are not automatic.
- For markets where cards and subscriptions are rare, consider prepaid non-renewing passes (a day, a week) bought through local payment rails instead of or alongside subscriptions. The pass expires; nothing renews silently.
- First-run doctrine: the first session reaches the product's core value before any wall — no account wall, no paywall, no tracking prompt on first run. Permission asks fire in context at the moment the feature needs them, never as a batch of launch dialogs. Onboarding teaches by doing or gets out of the way; a tutorial carousel nobody reads is not onboarding.
- Data ownership: the user's data exports in open formats (PDF, CSV, plain text, PNG) without paying — charging a user to export their own data is a doctrine violation whatever the monetisation shape. Where the product is offline-capable, the core loop works with zero connectivity and the main job never requires an account.
- Notifications: every notification is actionable in one tap or it is not sent. Sensitive content is masked on lock-screen surfaces by default — message previews, health data, document titles. Marketing notifications are out of scope unless the owner explicitly asks. Every type the product sends is drawn in the design file, including the privacy-masked variant.
- Extend the design file with new pages for new feature groups (section 9.7), never by redrawing old pages.

### Phase 7. App spec and platform checklists

- `docs/app-spec.md`: v1 allowlist *Ships in v1 | Later*, feature IDs, screens and routes, content model, purchase recovery, telemetry (consent-based, error taxonomy), security, architecture, build environments (staging, production), accessibility and localisation, test gates, platform parity rules, open items.
- Telemetry discipline: analytics and crash reporting are opt-in and off by default where the law or store rules require it, consent is one switch the user can find, and no identity-for-ads framework is ever linked. Store privacy labels state exactly what is collected — a label written to look good rather than to be true is a finding.
- Remote config and analytics keys live in versioned contract files, validated by tests — never stringly-typed in app code. Remote config tunes behaviour; it never grants or revokes a paid entitlement. Entitlement comes from the store receipt alone.
- Error reporting uses stable synthetic codes, never user content, file paths, or free-text device data.
- Per platform: README, architecture diagram (UI, domain, data, core), build variants, telemetry setup, running-and-testing.
- `CHECKLIST-<PLATFORM>.md` per platform with the same meaning per step. Never copy a tick across platforms. `CHECKLIST-RELEASE.md` is the go/no-go with evidence for every platform.
- App architecture default: UI, then domain use cases, then repositories, then data adapters and the core. Presentation calls use cases only. Domain imports no platform or vendor SDK. Errors are mapped once at the data boundary. About 80% coverage on domain, data and presentation logic.

### Phase 8. Apps

- Build each screen from its handoff frame, in checklist order, against the real core.
- A step is done when it works on simulator or emulator, in every launch language, light and dark, with screen-reader labels, and its states match the design.
- Golden screenshot tests pin every journey screen in light and dark — name them by journey key so a diff points at the exact journey it broke. Review goldens like code: a golden nobody looks at is a rubber stamp.
- Copy tests pin the strings that cost money or trust: paywall claims, destructive confirmations, permission rationales, empty-state promises. A paraphrase that slips past review in these strings is a defect, not a preference.
- Visual QA closes with a human. An agent can prepare the runbook evidence, but pixel sign-off is the owner's — write the name and date in the release checklist.

## 5. Planning in depth

### 5.1 Planning documents in order

Start from the planning templates in Bundle files, then fill them with dated evidence.

| Doc | Purpose | Must contain |
|---|---|---|
| Platform approach | Options | options x constraints, dated facts, recommendation |
| Competitor study | Market | pricing table, Features / Complaints / Take / Skip, our position |
| Core approach | Hard part | candidates compared, why one wins |
| Build plan | Brief and done | sharpened brief, rewritten prompt, DoD table, milestones, spikes, open items |
| Feature studies | What to build | F-ids, signatures, algorithms, test recipe per feature |
| Architecture | Map | diagram, ownership table, dependency direction |
| Product plan | Business | one-page recommendation, tiers, prices |
| App spec | Ship scope | allowlist, routes, content model, recovery, telemetry, security, parity, gates |

### 5.2 Plan file template (`docs/plans/YYYY-MM-DD-<topic>.md`)

```text
# <Topic> Implementation Plan
> Implement task by task with TDD (failing test first, then the smallest pass),
> prove each task with a fresh verification run, and commit atomically.

**Goal:** one sentence a user would understand.
**Architecture:** 3-5 lines: which module, which port, which contract.
**Tech stack:** pinned versions.

## Try it yourself (after Task N)
<3-line command block and what it prints or writes>

## Global constraints
- offline or online rules, licences, fallbacks, contract versioning,
  no sensitive data in logs, no UI in the core, device timing evidence

## Prerequisites (run once)
## File map   (path -> responsibility, Create or Modify)
## Slices     (slice -> tasks -> acceptance)

### Task 1: <name>
**Blocked by:** None | Task k
**Files:** Create: ... Modify: ... Test: ...
**Interfaces:** Produces: <exact types and signatures>. Consumes: ...
- [ ] Step 1: write the failing test (full code)
- [ ] Step 2: run it, expect FAIL with <message>
- [ ] Step 3: smallest implementation (full code)
- [ ] Step 4: run, expect PASS, then format and lint
- [ ] Step 5: commit `feat(scope): ...`
```

Rules: one commit per task. Each task names exact types so later tasks can consume them. Code in the plan is complete, never "...". Acceptance is a command with expected output.

### 5.3 Sharpened brief (section 0 of the build plan)

1. What a top team would add that was not asked for (a scorer, a fallback, a privacy gate).
2. Raw material to start from (datasets, models, open-source code, with licences).
3. Methods and tools (named algorithms, libraries, pinned versions).
4. What shows it is right, other than the builders (third-party validators, metrics, real devices).
5. The request rewritten as a precise spec.

### 5.4 Spike template (`docs/spikes/sN-<topic>.md`)

Question. Setup (versions, devices). Table *Check | Result | Evidence*. Timings labelled desktop, simulator, device. Sizes. Findings that shape the code. Decision, with the ADR link.

### 5.4a Spike review template (`docs/spikes/sN-review.md`)

One row per decision point from the original ADR: *Decision point | Verdict | Evidence | Revisit when*. Verdicts are CONFIRMED or AMENDED, nothing softer. Evidence is a measurement, not an impression. "Revisit when" names a concrete trigger (a surface size, a count, a platform change); a decision nothing could reopen is a religion, not a decision. The review recommends; the owner accepts.

### 5.5 ADR template (`docs/adr/NNNN-<slug>.md`)

```text
# NNNN. <Decision as a sentence>
Status: Proposed | Accepted by <owner> on YYYY-MM-DD | Superseded by NNNN
## Context       forces, constraints, numbers
## Options       option | pros | cons | licence | cost
## Decision      one paragraph
## Evidence      spike, benchmark, links
## Consequences  what gets easier, harder, what we must now do
```

Typical ADRs: stack and architecture, storage, telemetry, monetisation, each model or library with a licence question. A rejected option gets a note in `docs/research/<step>-<topic>.md` (gap, options, decision, revisit when).

### 5.6 Scoping with the owner

- Propose, do not ask open questions. Give a recommendation and 2-3 options.
- Record the owner's call with the date in the checklist gate rules.
- Record the recommendation and the owner's decision even when they diverge — both, with the date. The divergence is the record: it shows what was considered and who decided. Agents recommend, the owner decides.
- Mark steps that need the owner (a decision, a device, an account) as `(owner)`.

### 5.7 Feature study format (one section per feature)

```text
### F<n>. <Feature name>: <sub-features>
- **What:** what the user sees and does (observed in competitors, or specified).
- **How:** how others do it, with sources (papers, engineering blogs, docs).
- **Options:** each with size, speed, accuracy and LICENCE (unknown = must check before use);
  always include the classic or platform option behind a port.
- **Build in the core:**
  1. module and its pure, testable logic
  2. port and its first implementation, and the upgrade path
  3. public interface shape (types, copy cost, threading)
  4. what the app does instead of the core
- **Accuracy and tests:** metric, new fixture group, sequence tests.
- **Phase:** where it lands in the checklist, and what it waits on.
```

Before the feature list, the study states the boundaries that shape every feature:

- **Offline and size budget**: what runs on device, the bundled budget, the optional pack budget, measured sizes of candidate models.
- **Platform limits**: store size limits, background limits, packaging rules.
- **Core boundary**: the core returns data and codes; every interaction, string and permission is the app's.
- **Ports list**: each swappable piece, its trait or interface, and who implements it.
- **Data model**: e.g. one original plus reversible edits, so every edit can be undone and re-rendered.

### 5.8 Priority matrix and phases

| Feature | User value | Effort | Risk | Model/licence | Depends on | Phase |

- Rank by value over effort, with risk and licence as blockers.
- Group into phases (C1, C2, ...) that each ship something testable.
- The matrix decides the checklist order. Record the owner's scope call next to it.

### 5.9 Build guide (after the matrix)

- Module map: path -> responsibility for every new module.
- Port contracts written out as real signatures.
- Per phase: data flow, algorithm steps, edge cases, test fixtures, and the exact public calls the design will name.
- The design's "core calls" column must use these exact names.

### 5.10 Market, behaviour and form-factor study

- Competitors **per region**, not one global list. Many categories are regional (local leaders, clones, OS built-ins). Table *Region | App | Maker country | Positioning | Take | Leave*.
- Consumer behaviour per market in scope: what people actually do (batch size, share vs store, the chat app they share to, local payment rails, paper sizes, legal document formats). Each rule cites a source and a date.
- Form factors: phone, tablet (split view / supporting pane, no stretched phone UI), foldables (cover screen = quick actions only, half-open mode, state survives fold and unfold), desktop (pointer hover, keyboard, resizable windows). Decide per form factor: ship, adapt or out of scope.
- Findings go into the direction doc as decisions (*country variants*, *form-factor rules*), then into new feature, screen and journey rows. Research that changes nothing is cut.

### 5.11 Naming and store listing (owner decides)

1. **Shortlist 3-5 names**: easy to hear on a call, easy to spell, two syllables is ideal, meaning in the home market and neutral elsewhere. Check each against the app stores, domains and trademarks, and record what you collided with, dated — even when the answer is "nothing". Drop any that collide or that borrow a competitor's mark.
2. **Competitor naming patterns**: table *App | Store name | Pattern* (literal, brand + keyword, keyword-first). Note what the top results actually use.
3. **Keyword research**: table *Keyword | Searches/mo | Difficulty | Note*, with the source tool and date. Find the head keyword and the open, low-difficulty niches.
4. **Fit the fields**: name and subtitle are capped (30 characters on both main stores). The name carries brand + head keyword (`Brand: Head Keyword`). The subtitle is for conversion and names the top use cases. The hidden keyword field (100 characters) takes the long tail. Count characters and never repeat a word across fields.
5. Present one recommendation with rejected alternatives and why. Once the owner locks it, apply the name everywhere in one pass and commit it on its own.

### 5.12 Ideation record (`docs/ideation.md`, template in Bundle files)

The ideation phase is where cheap mistakes are made; every step has a written deliverable. "Decided in chat" is not a deliverable.

1. **Idea note**: the raw paragraph from the day the idea appeared.
2. **Divergence table**: every shape the product could take, across the whole category. Breadth first, verdict later — a teardown that only covers the shape you already wanted is not research.
3. **Shortlist**: at most three shapes, each with a one-phrase differentiator and one sentence of positioning.
4. **Kill test** (5.13) applied to the pick, with the outcome written down.
5. **Owner decision** with the date — build, pivot or kill.

### 5.13 Kill criteria and the graveyard note

Kill or pivot when any of these is true:

- The store or platform constraint is fatal for the category, and no compliant path exists.
- The differentiator cannot be named in one phrase after the teardown.
- The monetization shape requires paywalling the core loop, or carries a marginal cost per user with no plan.
- A dead competitor died of the same wound this product would have.

A killed or pivoted idea gets a dated note in `docs/` — what it was, why it stopped, what the research cost and what it taught. The note is kept forever, and the research is never deleted. A pivot without preserved research forces the next person to re-pay the cost.

### 5.14 Existing-asset audit (before any architecture decision)

Before choosing what to build, audit what the team already owns: modules, services, cores, design systems, fixture sets, licenses. Table *Capability needed | Existing asset | Reuse / extend / build new | Why*. Assets exist because earlier projects asked this question late; ask it first. The audit covers capabilities, not just code — a tested fixture corpus or an approved licence review is also an asset.

## 6. Vertical slice recipe (every core feature)

A feature is done only when all of these exist:

1. **Module** with table-driven unit tests.
2. **Fixtures**: a generator script writes deterministic inputs and `truth.json`. Two runs give the same hash. Real samples come from permissively licensed sets, pinned and gitignored.
3. **Metric and gate** in the evaluation tool, with a threshold flag. Outputs are read back by an independent tool where one exists (a separate parser, validator or renderer).
4. **CLI or dev runner** writing outputs to `out/` for eyeballing, with an integration test.
5. **Public interface**: records with named fields, typed error enums, money as decimal strings, no stringly-typed errors.
6. **Platform tests** calling the interface on simulator, emulator or browser.
7. **Guide entry** in `docs/guides/testing.md` (command, expected output) and an **architecture entry** (what and why, with a diagram).
8. **Checklist tick** with evidence: test counts, commands, numbers, commit SHAs, gaps.

Commit order for one slice:

```text
feat(core): parse receipts into items, charges and a checked total
feat(cli): parse receipts from images or json with the dev cli
feat(bindings): expose receipt parsing with amounts as decimal strings
test(eval): gate the receipt parser against every locale baseline
docs(guide): explain how to parse receipts and run the locale gate
docs(architecture): outline receipt parsing and its gate
test(sdk): parse a sample receipt through the ios and android packages
docs(checklist): tick the receipt step with the gate results
```

## 7. Checklist format

```text
# Master checklist: <from X to Y>

This file is the completion contract for the project.
**Gate rules:**
- Work the steps in number order. A step marked || runs alongside the one before it.
- A Deferred step is out of scope and does not block later steps. Scope set by <owner> on <date>: ...
- Tick a step only when it is done and its evidence is written next to it.
- A step marked (owner) needs the owner: a decision, a device or an account.
- Every code commit passes <format>, <lint with warnings as errors>, <tests>.

| Stage | Steps | What | Plan | Done when |

## Step by step
- [x] **7.** <what>. Evidence: <numbers, commands, files>. **Found:** <surprise>. **Gap:** <limit>.
- [ ] **13.** <what> (**Deferred**). Moved to `CHECKLIST-2.md` step 72.
```

- Continue in `CHECKLIST-2.md` when scope grows. Tag steps by layer (core, sdk, tools, adr, design, ios, android, web, owner).
- Country or legal rules cite an official source and a date. Say "compliant" only with validator evidence.
- Every market or locale in scope is covered by every feature that has locale rules.
- **Audit passes**: before a milestone, re-read every step 1..N against the repo. For each step, mark it done with evidence or reopen it, finish what is open, then commit semantically. Do not trust old ticks.

## 8. Commits

- Format `type(scope): subject`. Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`, `style`. Scopes are module or area names (`core`, `cli`, `bindings`, `sdk`, `eval`, `fixtures`, `design`, `adr`, `checklist`, `guide`, `architecture`, `ios`, `android`, `contract`).
- Subject: lowercase, imperative, describes the user-visible capability, about 60 characters, at most 72, no trailing period. Example: `feat(pdf): compress pdfs by preset or target size without growing them`.
- Body on most commits: 1-3 short paragraphs on why and the non-obvious facts. Example:
  > /Annots may be an indirect array. Reading it directly saw nothing and replaced the form widgets with the new stamps. It is now read through the reference.
- A follow-up fix names the commit it fixes, and the cause: "The type_complexity lint failed on the table in `<sha>`. A head pipe hid the failing exit code."
- Keep commits small (median about 2 files). Split a big working tree with a commit plan first: numbered *subject - files*, plus a "Not staged" list.
- Commits carry the human author. No bot co-author trailers unless the owner wants them.
- Never trust a piped or truncated gate. Check the real exit code.
- Commit at natural checkpoints ("commit first") before starting the next idea, so each round of feedback is easy to review and revert.
- Tag the commit that ships to a store, every time. A repository that cannot answer "which commit is in the store right now" has a hole in its memory.
- Delete branches on merge (make it the repo default). A stale-branch pile hides the one branch that actually matters.
- "Atomic, covering all" means every eligible change ends up in a focused commit: split shared files with partial staging (`git add -p`, or patch files when non-interactive), one commit per locale catalog, layout fix, copy change and feature. Each commit builds. Leave unrelated or pre-existing changes and nested repos untouched, and list them. Do not push unless asked.

## 9. Design in depth (FigCraft)

FigCraft is the design source of truth: an editable native design file driven through the FigCraft MCP or app, with variables, styles, components, frames and prototype links. The same structure works in Figma if FigCraft is not available.

### 9.1 Study first, draw last (written in `design/00-direction.md`)

Write findings under "What the references taught", one numbered subsection per step:

1. **Method**: the design method and how it will be applied. Take the method, not another project's style.
2. **Own product docs**: feature studies, architecture, the public interface, pack and unavailable states. List every capability the design must serve.
3. **Reference screenshots**: per screenshot, what works and what to leave. References teach craft. Never copy a competitor's logo, layout or look.
4. **Competitor design study**: for each app record capture/main flow, review and edit, export and share, onboarding and permission asks, paywall pressure, type, density, colour, motion, haptics. Take / Leave.
5. **Platform guidance**: HIG and Material 3 rules that bind the design (camera, sheets, Dynamic Type, back, safe areas). Note where the two apps should differ.

Then write **Direction** as decisions before any drawing:

- One-sentence direction and 4-6 visual principles.
- Anti-patterns rejected in review (e.g. a colour reserved for one signal used elsewhere, dense plain lists, overlapping cards).
- Tokens table for Light and Dark with **computed contrast** next to each text pair.
- Colour composition rules, decided as principles not hexes: neutrals are tinted (never dead gray or pure white/black on chrome), surfaces hold the large majority of the screen with accents a clear minority and the primary action the smallest share, one deep value anchor per screen, dark mode re-keyed per role (accents shift luminous, elevation direction inverts) rather than inverted. The hue family and saturation posture are per-product voice; the composition is the discipline.
- Type scale per platform, shape, space, radius, elevation, motion tokens.
- Market and form-factor rules from 5.10 (country variants, tablet, foldable, desktop) that change layouts.

### 9.2 Features, screens and journeys (written before drawing)

- **Feature -> screen -> calls map**:

| Feature | Screen ids | Core calls |
|---|---|---|
| Capture with live outline | S2 Camera, S2a no page, S2b low light | `detectPage` per frame, `measureSharpness` |

Every capability in scope has a screen or a state. Every screen names the exact calls it uses (from the build guide, 5.9). Screen ids are short and stable (S0, S1, S1e, S2a ...).

- **Journeys**: J-ids with path and taps to done:

| # | Journey | Path | Taps to done |
|---|---|---|---|
| J2 | Main job | S2 -> S4 Keep -> S5 -> Share | 3 |

Always include first launch with permissions, the main job, a fix-a-mistake path, every optional pack download, offline with everything working, and permission denied with a working alternative.

- **States for every screen**: empty, loading/progress, success, partial, error with retry, offline, permission denied, pack unavailable, locked (paid), cancelled, recovery, and domain states (low light, blurry, hard input).
- **Interaction spec (IX)** table: *Moment | Interaction | Motion | Reduce Motion | Haptic | VoiceOver / TalkBack*. Give real numbers (durations in ms, scale, spring) and the exact announcement text.

### 9.3 FigCraft file structure (one page per concern)

| Page | Content |
|---|---|
| 00 Cover | Name slot, one-sentence direction, principles, anti-patterns, any naming warning |
| A Tokens | Colour variables in a collection with Light and Dark modes, number variables (spacing, radius, sizes), text styles, effects. Boards rendered in both modes to prove Dark resolves through variables |
| B Components | Icon components and UI components with text, instance-swap and variant properties |
| C Journeys | Each J-id as a connected flow with screen ids and tap counts |
| D Screens · iPhone | Every screen at 393 x 852 in Light, plus Dark copies and localised copies of the key screens |
| D2 Screens · Android | Material 3 adaptations at 412 x 915 where the platform differs; others are shared |
| E Motion & IX | Storyboards for the key moments with timing, Reduce Motion, haptics and screen-reader lines |
| F Platform surfaces | Share targets, quick actions, widgets, tablet and foldable layouts |
| Splash | The launch ceremony frames in both themes with the animation storyboard and reduce-motion fallback |
| Paywalls | Upgrade and purchase surfaces with the honest-paywall rules applied — store price strings, visible restore, no fake urgency |
| Notifications | Every notification type as a rendered example, incl. the privacy-masked lock-screen variant and permission-denied fallback |
| Store | Listing art, screenshots and the icon breakdown per target store |
| A11y | Large-text scaling and screen-reader order for the densest screens, where the product's audience needs it |
| L10n | Longest-string language copies of overflow-prone screens |
| G, H, I ... | One page per later feature group (tools, sign, business, paid surfaces) |
| V App journey | The wired review copy (9.5) |
| Z Before refresh | Editable old versions of rebuilt screens, kept as reference |

### 9.4 Building the file, step by step (each step is a checklist step)

1. Cover and direction.
2. Tokens: create the variable collections and modes first. No raw hex in frames; every colour, text style, spacing and radius is a variable or style with a code name.
3. Components: build each control once with properties, then use instances everywhere.
4. Journeys board.
5. Screens: iPhone first, then Android adaptations. Light, then Dark copies, then localised copies (pick the longest-string language to catch overflow).
6. Essential states: empty, loading, error and offline states drawn for every screen. An empty state teaches what the screen is for and offers the first action — a bare "no items" label is unfinished design. Offline is a designed state, not an error page, wherever the product is offline-capable.
7. Motion and IX storyboards.
8. Platform surfaces.
9. Prototype: wire the taps for every journey and add flow starts. List the wired taps in the handoff.
10. Export one preview PNG per page to `design/figcraft/previews/`.
11. **Critique pass**: hostile review scored on quality, originality, type, spacing, colour, hierarchy, interaction, accessibility, responsiveness. Fix, re-screenshot, record the fixes.
12. **Accessibility pass**: computed contrast (text >= 4.5:1 in both modes, critical overlays higher), touch targets measured (44 pt / 48 dp), labels and Reduce Motion specified for every control.
13. **Handoff doc** (9.6). The stage is done here.

Evidence for each tick names the page, frame ids, counts (e.g. "19 iPhone frames, 2 Android frames, 23 icons, 24 components") and the preview file.

### 9.5 Wired journey page and manifest (for review and for AI edits)

- One page (V) holds a connected copy of every state, grouped (launch, home, capture, tools, settings, paid, recovery), with a review launcher that jumps to any state. Original boards stay as references.
- `design/APP-JOURNEY.json` is the machine-readable manifest:

The bundle template uses camelCase keys, multiple `pages`, and journey-key route
references. The compact legacy shape below uses snake_case and numeric node
references. Choose one shape per project, document it and validate references
consistently. Do not mix their route ID spaces.

```json
{
  "page_id": 0, "page_name": "V App journey",
  "product": {"display_name": "", "application_id": ""},
  "canonical_edit_surface": "Edit the journey copy. Preserve node IDs and update this manifest after edits.",
  "screens": [{"key": "J001", "node_id": 0, "name": "Splash", "group": "01 Launch", "source_node_id": 0}],
  "flows":   [{"name": "00 Full first run", "start": 0, "description": ""}],
  "routes":  [{"from": 0, "control": 0, "label": "", "to": 0}],
  "validation": ["all_states_reachable_from_launcher", "each_state_can_return_home",
                 "original_reference_nodes_preserved", "asynchronous_outcomes_are_not_click_successes"],
  "runtime_gaps": ["store purchase and OS permission outcomes are illustrative"],
  "async_transitions": [{"from": 0, "to": 0, "outcome": "", "prototype": "inspect from launcher"}],
  "native_handoffs":   [{"screen": "J116", "action": "", "behavior": "native picker, cancel returns"}]
}
```

- `design/APP-JOURNEY.md` explains main paths, rules for AI edits, scope counts and prototype limits.
- Rules for edits: edit the V copy, keep keys and node ids stable, add new states with new keys (never renumber), revalidate parent/child integrity, route destinations, reachability and preserved sources after every edit.
- Asynchronous results (progress -> result) are not tappable successes. Record them in `async_transitions`. OS pickers, permissions and store sheets go in `native_handoffs`.
- Large extensions (e.g. backup, trash, purchase recovery) get their own handoff file with a table *Screen | Node | Purpose* and the native outcome contract.
- Wire hotspots on the real control (button, row, tab), never a whole-screen tap. Publish a table *Journey | Wired hotspots* so reviewers can check it.
- After each pass, export the previews and open them for the owner. Do not just list file paths.

### 9.6 Handoff doc (`design/HANDOFF.md`)

- Header: display name, app id, date, "read with" links, the file path, previews path, and "build from these frames, do not redraw them".
- Pages table.
- Prototype: flow starts and a table of wired taps *Tap | Goes to*.
- Screens table *Frame | Screen | States drawn | Core calls | Notes* with exact sizes and token names in the notes.
- Components and tokens with code names, accessibility notes, and **open items / known gaps**.

### 9.7 Extending the design for new features

- Add a section to the direction doc: markets and country variants, free/paid boundary in the UI, new feature -> screen -> calls rows, new journeys continuing the J numbering, states for every new screen, IX additions, form factors.
- Add one FigCraft page per feature group with its own preview. Country variants are separate frames.
- Visual refreshes keep the old screens on a "before" page and record the decisions in an audit doc (`UI-UX-AUDIT.md`: verdict, competitor principles with sources, file organisation, visual decisions).
- Coverage audit (`UI-COVERAGE.md`): what the file covers, gaps filled per pass as *Area | New or rebuilt UI*, and what a prototype cannot prove.

### 9.8 Brand

**Strategy first.** Before any mark, write: category, audience, product action, emotional promise, trust level, the core metaphor, and what the brand must avoid. Every symbol traces back to this. Never pick symbols at random.

**Logo concept methods** (use one, or combine two at most):

| Method | Idea | Example |
|---|---|---|
| Monogram + meaning | Initial shaped by a metaphor through cuts, folds or negative space | a letter folded from one strip of paper |
| Product action | The main verb as an abstract mark | scan -> frame, protect -> boundary, convert -> switch |
| Metaphor fusion | Two ideas reduced into one readable mark | frame + paper fold |
| Negative space | Hidden arrow, protected centre, cut-out initial | |
| Construction geometry | Circles, grids, diagonal cuts, modular blocks; show the construction | |

Avoid: generic bolts and sparkles, random animals, fake crests, clipart, look-alikes of famous marks, inconsistent variants.

**Directions.** Build 3 directions, each on light and dark plates, with app icons for every target platform. Compare them in a table *# | Idea | Good at | Limit*. Test each at 16 px and say what it resembles (category conventions, existing logos). Mark the pick "recommendation, not a decision", and commit nothing until the owner chooses.

**Brand board** (one per direction, 3x3 by default): logo cover · construction · digital application (app icon, header, browser or terminal) · essence line · colour system · type specimen · physical application · image direction · system detail (chips, icons, pattern). Mix quiet and loud panels with sparse text, consistent gutters, and one idea per board. An overview sheet shows every icon and lockup together.

**Generation.** Assets come from a script: one geometry table plus `design/identity/tokens.json` generates the icon, wordmark, splash and platform kits (iOS, iPadOS, macOS, Android adaptive and monochrome). Never hand-edit generated assets. A brand README holds usage rules, a file map and install steps. Validate every SVG, XML and JSON, and look at the renders yourself.

Once chosen, apply the name and identity everywhere in the same pass (file, direction, handoff, product strings). Inspiration studies are tables *App | What it does | Take | Leave* with source and date.

### 9.9 Design guardrails

- The design file is the single source of truth. Edit the canonical file, reopen it after outside edits, regenerate previews.
- A prototype route or a polished frame is not runtime evidence. Label it "design artifact, not a working app".
- Previews rendered with fallback fonts do not verify platform fonts. Mark those checks unverified until rendered on the target.
- Design every state, both themes, every launch language, large font scale, and RTL if in scope.
- RTL ships whole or not at all: a right-to-left locale may only ship when the mirrored layout is implemented and tested. Shipping translated strings over a left-to-right layout is a failure mode, not a partial win.
- For apps with one-handed physical controls (capture, scan, shutter, primary action), write down the handedness decision: controls follow the user's dominant hand independently of reading direction — two separate axes — or a documented reason the app does not need it. An undocumented absence is not a decision.
- No dead ends: a deferred feature has no tile, route or paid benefit.
- The free/paid boundary in the UI matches `contract/features.json`. Locked items say what unlocks them and never nag.
- Avoid generic stock icon sets and template looks. Aim for a bespoke identity with character.
- Never use a competitor's name or trademark for the product, even as a long-lived codename in shipped strings.

### 9.10 Design to app bridge

- Each screen implements one handoff frame. Journey keys become route names and test tags.
- Tokens are exported to code, never retyped.
- App checklist steps cite the frame id and a screenshot per theme and language.
- Design commits use scopes like `docs(design)`, `feat(design)`, `fix(design)`, `feat(figcraft)`, `feat(brand)`, e.g. `docs(design): map each screen to its states and core calls in the handoff`, `fix(design): raise tertiary text contrast to 4.5 to 1 in both modes`.

### 9.11 Web surface: responsive, i18n and SEO

For a marketing site or a web app:

- **Responsive matrix**: test widths from 280 px (flip phone) through 320, 768 and 1024 px to 1440 px, plus short landscape and unfolded foldables. Look for clipping, overlapping two-column breakpoints, nested scrollbars, and touch targets. State survives resize and rotation. Browser emulation is not hardware: say that hinges, notches and GPU still need a device check.
- **i18n is more than a translated menu**: translated content, a localized crawlable URL per page (keep the existing default-language URLs), a real RTL document for RTL languages, a language chooser that keeps the page, query and anchor, and focus that returns to the trigger. No fixed heights, so longer languages can expand. Validate message keys and ICU format in CI. Machine-drafted translations are flagged for review by a native speaker.
- **SEO**: a short title, and a meta description whose main message comes before truncation. Per-page metadata, canonical URLs, `hreflang` alternates, structured data (organisation or site name, web page), a sitemap with stable last-modified dates, and checks for duplicate metadata and broken internal links. Translate the title and description per locale.
- **Local is not live**: say "applied locally, not deployed". Search results change only after deploy and recrawl (request indexing).

## 9b. Iterating with the owner

The loop that turns docs into a product the owner likes:

1. **Audit first, no edits**: hierarchy, mobile, accessibility, navigation, conversion path. Return findings ranked by impact.
2. **Options with trade-offs**: for an open idea, give 2-3 directions in a table *Direction | Interaction | Trade-off* and a recommendation. Ask which one before building.
3. **Branch, build the first slice, run a preview** the owner can open and try. Tell them exactly what to try and what feedback you want.
4. **Feedback is a spec**: apply the owner's own words for copy. When they say something got worse, restore what they liked first, then try again. Never trade away a liked element to make room for a new one.
5. **Report precisely**: say what is done and what is not. If an earlier "done" covered only part of the ask, correct it explicitly.
6. **Commit the round**, then suggest the next most valuable improvement (often removing or merging, not adding).

## 9c. Security and release hardening

Security work is part of the release checklist, not a separate audit season:

- **No known-vulnerable dependency ships.** Scan the dependency graph before every release (the platform's advisory tooling or an OSV scanner). An unpatched high or critical CVE in the tree blocks release; exceptions are written with reason and an expiry date, never silent.
- **Secrets never enter the repo** — keys live in keystores, CI secret stores or gitignored env files. Scan history, not just the working tree. A leaked secret is rotated; deleting it from history alone is not a fix.
- **Android release artifacts are hardened**: minification and resource shrinking on, keep-rules reviewed whenever reflection-heavy libraries enter (serialisation, DI, JNI bindings are the usual suspects). A debuggable or unminified release artifact is a defect.
- **Obfuscation is a cost-raiser, not a vault.** Assume the reader of a shipped binary is a tireless automated agent, not a bored human: reverse engineering is increasingly machine-driven and cheap. Consequences: anything that must stay secret never ships in the binary; embedded API keys are scoped, rotatable and treated as public from birth; paid entitlements verify against the store receipt, never against client logic a patcher can flip.
- **Deep links, share intents and external payloads are untrusted input**: parse defensively, ignore junk, surface nothing loudly at the user. Exported activities and universal links are minimal and intentional.
- **Error reporting never leaks**: stable synthetic codes only — no user content, file paths or free-text device data (restated here because it is security, not just telemetry).

## 10. Writing style for docs

- Short declarative sentences, plain words. Tables over prose. One fact per list line.
- Every doc opens with a status and date line and "Related" links.
- Record who decided what and when: "Scope (owner, YYYY-MM-DD): ...".
- Separate facts from inference. Mark proposals as proposals.
- State limits plainly: "desktop numbers are not phone numbers", "a successful build does not pass a runtime gate".
- Keep context notes for long-running work (what was done, evidence commands, open items).
- Record the methods, skills and tools used for the work — and the recommendations they produced that were rejected, with the reason. A rejected recommendation with a written reason teaches; a silent rejection is lost.

## 11. Guardrails

- Never claim done without evidence. Never tick a step from a prototype, a static review or a build alone.
- Visual sign-off is human-only. An agent may assemble screenshots, diffs and the runbook, but it never certifies its own pixels as approved. The human closure is recorded with a name and date.
- Never put UI strings, UI state or interaction in the core. Never fork core logic into an app.
- Never commit models, datasets, generated code, build output or secrets. Pin downloads by sha256.
- Never ship a model or library with an unclear or non-commercial licence. Record the decision and ship a classic fallback.
- Every learned or optional component has a fallback or a typed "unavailable" state. A missing optional pack never crashes. Set size budgets for bundled and optional assets.
- Never log sensitive data. Test data is synthetic.
- Never use a competitor's trademark as the product name.
- Never expose deferred features. A core capability does not mean the app feature ships.
- Unexpected errors surface as errors, never as "no result". A secondary engine's error is recorded and keeps the primary result.
- Ask the owner for: product name, scope cuts, pricing, devices and accounts, legal sign-off, brand direction, repo creation.
- Package managers: follow the owner's choice (for Node.js, pnpm).
- Never deploy or overwrite a working tree that has unrelated work in progress. Isolate the fix first.
- When asked to "study everything" (all competitors, all countries, all platforms), scope it to the markets and form factors in the brief and say so.

## 12. Kick-off checklist for a new repo

1. Get the one-line idea, a working codename, markets and languages, platforms, and anything off-limits. Record them in the build plan's section 0.
2. Commit the gitignore and a README skeleton.
3. Write docs 00-03 and ADR 0001 for the stack (Proposed).
4. Spike the riskiest unknown on every target and write the spike doc.
5. Write feature studies, the priority matrix, `docs/CHECKLIST.md` with gate rules, and the product plan.
6. Design study, direction, maps, journeys, states, IX, then the FigCraft file, critique, accessibility pass and handoff.
7. Plan files in `docs/plans/`, then build vertical slices in step order, tick with evidence, add an ADR per decision.
8. Package, then app spec, platform checklists, release checklist. Only then `apps/`.

## 13. Self-check before handing back

- [ ] Docs 00-03 exist, and the build plan has a sharpened brief and a DoD table.
- [ ] The stack choice and every licence choice has an ADR or research note.
- [ ] `CHECKLIST.md` exists with gate rules, and every tick has evidence.
- [ ] Each core feature has module, fixtures, metric gate, runner, interface, platform tests, guide and architecture entry.
- [ ] Every feature passed the docs-and-design gate before its code.
- [ ] The FigCraft file has tokens as variables, components, every screen and state, previews, a critique and an accessibility pass, a handoff and a validated journey manifest.
- [ ] Commits are atomic and semantic, and every gate is green.
- [ ] Limits, gaps and deferred items are written down.
- [ ] Competitors, behaviour and form factors were studied per market in scope, and the findings changed rows in the docs.
- [ ] Name and store fields (if any) fit the character limits, and the owner locked them.
- [ ] Brand directions were compared, the owner chose one, and the assets come from a script.
- [ ] Web surfaces pass the responsive matrix, i18n key checks, and SEO checks. Anything local-only is labelled as not deployed.
- [ ] `docs/idea.md` and the ideation record exist; divergence, shortlist and kill test are written, with the owner's decision and date.
- [ ] Spikes that touched existing decisions have a spike review with per-point verdicts and revisit triggers.
- [ ] Research shows evidence tiers inline, one-voice discipline, and a limits section per study.
- [ ] The existing-asset audit was written before the architecture ADR.
- [ ] Golden screenshots pin journey screens in light and dark; copy tests pin money and trust strings.
- [ ] Remote config cannot grant entitlement; telemetry is consent-based with honest store privacy labels.
- [ ] Any shipped RTL locale has mirrored, tested layouts — not strings alone. The handedness decision is documented.
- [ ] The shipped commit is tagged; merged branches are deleted.
- [ ] Visual QA closed with a human sign-off, name and date recorded.
- [ ] Toolchain pinned to latest stable at birth in one catalog; OS floors recorded with reasons; upgrades landed as their own commits.
- [ ] CVE and secret scans clean or exceptions written with expiry; Android release minified and shrunk; entitlements verify against store receipts only.
- [ ] First-run path verified free of walls: core value first, permissions in context, no paywall or tracking prompt on first run.
- [ ] User data exports in open formats without payment; notifications one-tap actionable with sensitive content masked.
- [ ] Essential states (empty, loading, error, offline) drawn per screen; splash, paywall, notification and store pages exist in the design file.
- [ ] README presents the product: generated banner and icon, direction sentence, canonical asset folder with light/dark/mono variants.
