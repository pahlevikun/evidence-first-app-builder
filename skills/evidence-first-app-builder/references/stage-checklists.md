# Stage micro-checklists

The fine-grained completion contract per phase. SKILL.md section 4 says what each
phase is for; this file says what "done" means line by line. Tick items only with
evidence — a number, a file path, a command output, a commit SHA. An item without
evidence is open, whatever anyone remembers.

Copy the relevant block into the project checklist and work it in order.

## Phase 0 — ideation and research

- [ ] `docs/idea.md` written the day the idea appears: job in one sentence, who hurts, what they use instead, why now
- [ ] Divergence record lists every shape the product could take across the category — breadth first, no early commitment
- [ ] Shortlist of at most three shapes, each with a differentiator named in one phrase
- [ ] Kill criteria walked explicitly per shortlisted shape; the kill or pivot decision (if any) is recorded with reason
- [ ] Platform constraints doc dated: store-review position of the category checked first — a rejected category is fatal here, not later
- [ ] Competitor table complete: free tier, paid, paywalled, complaints from reviews, take, skip
- [ ] Dead competitors marked with death date and cause where knowable
- [ ] "Our position" written — if it cannot be written, the research is not done
- [ ] Evidence tiers inline (sourced / inference / needs-checking); one post is one voice, never a statistic
- [ ] Unreadable sources listed as owner tasks — no silent gaps, no invented content
- [ ] Research limits section present in every study
- [ ] Existing-asset audit written before any architecture decision: what the team already owns (code, design system, brand, data)
- [ ] Markets and launch languages decided — they fix the locale list before design starts
- [ ] Product-class shape noted where relevant: game loop hypothesis or extension permission surface (see SKILL.md section 3)

## Phase 0b — feature planning and design

- [ ] Feature studies: what/why, module, signatures, algorithm, licences, one test recipe per feature
- [ ] Priority matrix phases the work; the owner signed the scope with a date
- [ ] Design direction doc: the metaphor in one sentence, keep/leave table against references, banned list
- [ ] Tokens exist as variables with light and dark modes — zero raw hex in frames
- [ ] Colour composition written as principles: tinted neutrals, surfaces-majority/accents-minority rhythm, one deep anchor per screen, dark mode re-keyed not inverted
- [ ] Components built once with properties; instances everywhere else
- [ ] Every journey is a connected flow with tap counts
- [ ] Every screen drawn in light and dark; longest-string language copy drawn for overflow-prone screens
- [ ] Essential states drawn per screen: empty, loading, error, offline — empty states teach and offer the first action
- [ ] Motion storyboards carry real millisecond numbers and a reduce-motion column
- [ ] Splash/launch ceremony frames in both themes with their timing storyboard
- [ ] Paywall surfaces drawn with the honest-paywall rules applied
- [ ] Notification types drawn as rendered examples incl. the privacy-masked variant
- [ ] Widgets and platform surfaces drawn or explicitly deferred with reason
- [ ] Store listing art and icon breakdown drawn
- [ ] Critique pass scored and fixes recorded; accessibility pass has computed contrast numbers and measured touch targets
- [ ] Handoff doc complete: another agent could build from file + handoff without asking questions
- [ ] Journey manifest validates: keys stable, routes reachable, async transitions recorded

## Phase 1 — spikes

- [ ] Draft ADR written before the spike: best hypothesis + exact decision points the spike must settle
- [ ] The riskiest unknown is proven end to end on every target platform
- [ ] Numbers measured, not impressions — timings, sizes, error rates in the spike doc
- [ ] Spike doc follows the template: question, method, numbers, verdict
- [ ] Spike review written where the spike touched existing decisions: per-point confirmed/amended verdicts, revisit triggers stated
- [ ] Every licence choice has a research note or ADR — no unexamined dependencies in the core path

## Phase 2 — fundamentals

- [ ] First commits in order: gitignore, pinned asset fetch (sha256), first core modules, dev runner, eval scorer, device proof
- [ ] Toolchain pinned: latest stable of language, build plugins, store SDKs in one version catalog — zero inline versions in build files
- [ ] OS floors recorded in the build plan as a reach decision
- [ ] Master checklist exists with gate rules; scope cuts owner-signed
- [ ] Fixtures deterministic: generator script + truth.json, same hash twice

## Phase 3 — measurement

- [ ] Baseline report written before any optimization
- [ ] Candidate vs baseline with explicit gates, not vibes
- [ ] Chosen thresholds pinned in config with a test that pins them
- [ ] Surprises recorded as Found, limits as Gap — nothing silently dropped

## Phase 4 — capability slices

- [ ] Per feature: module, fixtures, metric gate, dev runner, public interface, platform tests, guide entry, architecture entry, checklist tick with evidence
- [ ] Public interfaces use records with named fields, typed error enums, decimal strings for money
- [ ] Deferred steps move to the next checklist with their numbers — never silently dropped

## Phase 5 — packaging

- [ ] Each package tested through every public entry point on simulator, emulator or browser
- [ ] Optional add-ons ship as separate packages with typed unavailable states
- [ ] README storefront in place: generated banner and icon up top, one-sentence direction, docs map; asset family in one canonical folder (light/dark variants, mono, animated variants with static fallbacks)

## Phase 6 — product and monetisation

- [ ] Free/paid boundary lives in the contract, not in scattered ifs
- [ ] Honest paywall verified on device: store localized price string, restore visible without scrolling, zero fake urgency
- [ ] Grandfathering rule written; regional tiers validated per store console
- [ ] First-run path walked on device: core value before any wall — no account wall, no paywall, no tracking prompt on first run
- [ ] Permission asks fire in context at the moment of need — no batch dialog at launch
- [ ] User data exports in open formats without payment
- [ ] Core loop works with zero connectivity where the product is offline-capable
- [ ] Notifications: every type one-tap actionable; sensitive content masked on lock-screen surfaces by default; no marketing notifications unless the owner explicitly asked

## Phase 7 — app spec

- [ ] v1 allowlist written: ships in v1 vs later — nothing ambiguous
- [ ] Telemetry consent-based, off by default where required; privacy labels accurate not flattering
- [ ] Remote config cannot grant or revoke entitlement; contract keys validated by tests
- [ ] Error reporting uses stable synthetic codes — no user content, paths or free-text device data
- [ ] Security section of the spec names the threat model and the hardening plan (see security section of SKILL.md)
- [ ] Architecture per platform documented: UI / domain / data / core, errors mapped once at the boundary

## Phase 8 — apps and release hardening

- [ ] Every screen built from its handoff frame, in every launch language, light and dark, screen-reader labels
- [ ] Golden screenshots pin every journey screen in both themes, named by journey key
- [ ] Copy tests pin paywall, destructive, permission and empty-state strings
- [ ] Dependency CVE scan clean — or exceptions written with reason and expiry date
- [ ] Secrets scan clean across full history, not just the working tree
- [ ] Android release artifact minified and shrunk with reviewed keep-rules; no debuggable release build
- [ ] Entitlement verified against store receipts, never client logic or remote config
- [ ] Deep links and external payloads parse defensively — junk input ignored, never a loud crash
- [ ] Visual QA closed by a human with name and date — agent-prepared evidence, human sign-off
- [ ] QA matrix walked: light, dark, RTL where shipped, reduced motion, smallest device, offline
- [ ] Candidate commit tagged after publish; merged branches deleted; store metadata matches the tagged build
