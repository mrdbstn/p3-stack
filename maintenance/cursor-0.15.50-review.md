# pstack 0.15.50 source and T3 review

Reviewed December 1, 2026.

## Immutable inputs

- Previous mirror: `3d02484fd5f14d624160d7b07cefbffd5e667550`, version 0.15.49.
- Imported mirror: [backnotprop/pstack `a9eca6cadf8a4f78eae1e8979bee5570e3ed89fd`](https://github.com/backnotprop/pstack/commit/a9eca6cadf8a4f78eae1e8979bee5570e3ed89fd), version 0.15.50, including actual import `a42c53ddc72aad44c5703dd61f7488027cb1e477`.
- Author: [cursor/plugins `eb55343ae3a4756eb49fee9367d1e870992414b4`](https://github.com/cursor/plugins/commit/eb55343ae3a4756eb49fee9367d1e870992414b4), versus `4d5593ed7f5d978ab643800443aad3d8c131d289`. Both changed documents match the immutable mirror and author after LF normalization.
- Stable T3 remains v0.1.13 `bc0f04da94f64b5e487c598761a43b4cf06b2ac9`. All seven recorded source hashes were fetched and checked unchanged; no new nightly or stable API is required.

## Semantic review

The complete delta affects only `skills/statechart/SKILL.md` and `skills/statechart/references/render.md`. The skill becomes more direct without removing the TLA+/Lean workflows or their safeguards. The compiler, extractor, toolchain pins, tests, fixtures, CSS rules and invocation policy are unchanged. Import both documents exactly; do not restore redundant prose or add orchestration ceremony.

| Source guidance | Port preservation |
|---|---|
| CLI/runtime/version and cross-mode flag requirements remain; output is new/empty and outside the checkout. Lake setup can write .lake/manifest files, so the operator now explicitly copies the package to a temporary folder first. | Keep these instructions as written, including pinned Lean v4.34.1 and Windows invocation. No user package, installation or running app is modified by this maintenance check. |
| TLA+ rules cannot be weakened, full/partial failure marks cannot be collapsed, hidden steps must preserve reachability/outgoing transitions/conditions, and the handoff reports hidden steps. | Preserve operator wording, all chart forms and conditions, TLC bounds/unchecked-rule reporting, VIEW/SYMMETRY caveats, deadlock handling and real-code replay of each bug path. |
| Lean charts keep 60-node/40-block budgets, plain-English claims, optional tactics, axiom/tree checks, non-hideable doubtful nodes, trust classes, all exit codes and a separate build/axiom verification gate. | Keep the entire sequence and evidence boundary. The explicit Open goal outcome clarifies existing behavior; it does not change the compiler. |
| Pele keeps the same package version, limits, trust classes, shapes and error handoff; the style block is now explicitly first inside the root svg element. | Preserve the valid-XML placement and unchanged CSS/dark-theme overrides. No new renderer dependency or executable code is added. |

Coverage stays at 663 files, 59 skills and 22 playbooks. All 24 principle leaves plus their policy metadata and all 58 imported explicit-invocation policy files remain exact. T3 model/catalog, delegation, worktree isolation, parent-owned watches, history, scheduling and proof/approval rules are unchanged.

## Verification boundaries

The PR records root/installer/helper checks, Linux/WSL recorded statechart suite/typecheck, explicit real TLC, Windows parsing and current-head CI. This prose-only update does not change the Lean compiler/extractor, so the local recorded suite may skip live Lean; the existing Linux CI job still verifies the pinned archive and compiles the live Lean fixtures. All skips must stay explicit. Do not equate fixture replay with real proof compilation.

Live T3/provider discovery, skill-loading behavior and model evaluation remain unavailable and unrun. Source/schema review and compiler tests do not establish them. The running T3 installation, provider settings and user model files remain untouched.
