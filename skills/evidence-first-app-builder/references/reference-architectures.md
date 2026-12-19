# Reference architectures

Concrete module shapes that have proven out for common stacks. These are
starting points, not mandates — the stack ADR owns the decision, and simpler
products collapse these shapes down. What does not collapse is the dependency
direction: inward only, features never import sibling features, the domain
never imports platform or vendor SDKs.

## Native Android (multi-module, Compose)

```text
:app                  thin — navigation host and dependency wiring only
:core:designsystem    theme, tokens, components, motion primitives
:core:domain          pure Kotlin — no Android imports, no framework annotations
:core:data            repositories, adapters, the native-core seam if one exists
:core:testing         shared fixtures and test harnesses
:feature:<name>       one module per vertical slice
build-logic           convention plugins so module setup is not copy-pasted
```

Rules that hold regardless of product size:

- Compose over XML layouts. Legacy XML in a codebase is migration debt, not a
  pattern — label it as such.
- A feature module's anatomy is fixed: screen, content, view model. Variation
  needs a written reason.
- Domain code is pure Kotlin. If it imports `android.*`, it is not domain.
- One navigation host. Transitions are motion-aware (easing curves), not the
  platform default.
- Dependency injection wires at the app boundary; feature modules receive,
  they do not reach out.
- A smaller product may collapse to fewer modules (app + core + features in
  one) — but the dependency direction is non-negotiable from day one.

## Native iOS (modular, SwiftUI)

```text
App target            composition root — wiring, tabs, the one factory
Core                  protocols, domain types — no SwiftUI, no persistence imports
DesignSystem          tokens and components
Kits                  persistence, media, purchases — one kit per external concern
Features/<name>       vertical slices: view → view model → use case → repository
```

Rules that hold regardless of product size:

- SwiftUI first; UIKit only where a system API requires it.
- Flow: view → view model → use case protocol → repository protocol. The
  protocols live in Core; implementations live in kits; one factory wires them.
- Persistence models never cross the boundary into view models or views —
  domain snapshots cross instead. Swap the store without touching a screen.
- Layering is earned, not decorative (YAGNI): a one-screen app does not need
  the full chain. But the dependency direction is required from the first
  screen — inward only.
- Coverage bars are set per project in the build plan; whatever bar is chosen,
  verify it with an actual measured run, never by assertion.

## Shared native core (when ADR 0001 chooses it)

```text
core/                 Rust or C++ domain logic — no UI, no platform code
Generated bindings    produced, never hand-edited
sdk/<platform>/       packaging per consumer, with smoke tests
apps/<platform>/      thin shells over the bindings
```

- The FFI surface has exactly one owner module per side. The C ABI is never
  smeared across features.
- The consumer pins the core revision — a submodule pin or a lockfile with a
  hash. "Whatever is in the folder today" is not a version.
- If the binding surface stays small, a hand-written thin ABI can beat
  generated bindings on toolchain simplicity. Record the decision and the
  surface size that would reopen it (the spike-review pattern, section 5.4a
  of the skill).

## What every shape shares

| Rule | Why |
|---|---|
| Dependencies point inward | UI and frameworks are details; the domain outlives them |
| Features never import siblings | Shared talk goes through a protocol in core |
| One composition root | Wiring in one place is auditable; wiring everywhere is folklore |
| Contracts are files, versioned | Drift is detected by tests, not by users |
| The seam to any native core is narrow and single-owned | FFI bugs concentrate where the boundary is thick |
