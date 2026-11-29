# pstack 0.15.49 candidate review

Reviewed November 29, 2026. This branch prepares an author-only candidate while the standalone mirror lags. It must remain draft until the actual mirror delta is reconciled, its full inventory is recorded, and checks pass again.

## Immutable inputs and scope

- Author: [cursor/plugins `4d5593ed7f5d978ab643800443aad3d8c131d289`](https://github.com/cursor/plugins/commit/4d5593ed7f5d978ab643800443aad3d8c131d289), version 0.15.49, versus `9e278fe4d4ecd8bfe98b1b79bf4be662efb338cc` (0.15.48).
- Recorded mirror remains [backnotprop/pstack `9dd340887a043aa1da07a0d5c4e6918bbb3a02a0`](https://github.com/backnotprop/pstack/commit/9dd340887a043aa1da07a0d5c4e6918bbb3a02a0), 0.15.48. Latest mirror `942df8d2113ac7fb8197b0a648956b9e4165943a` has identical skills and only bookkeeping changes.
- Stable T3 remains v0.1.13 `bc0f04da94f64b5e487c598761a43b4cf06b2ac9`; all seven pinned source hashes were checked again. No new stable/nightly API, model choice or orchestration change is required.
- The author skills delta contains 94 paths: six existing files and 88 additions. [Candidate inventory](cursor-0.15.49-candidate.json) records their source/port hashes separately. The unchanged 575-file mirror inventory retains its source SHA/version/upstream hashes, recording only six reviewed local adaptations. The 88 additions are not claimed as mirror-imported files. All 59 skills, 22 playbooks, 24 principles and invocation policies remain.
- Guide/README marketing and plugin registration changes stay outside the skills-port scope.

## Semantic review

| Source behavior | Candidate preservation |
|---|---|
| CLI dispatches `.lean` plus theorem separately from TLA+. Cross-mode flags are errors; output must be new/empty, staged atomically and removed on interruption. | Keep existing TLA+ behavior and hidden Windows process cleanup. Lean source process launches already use windowsHide. Preserve strict exit types, void callbacks and CRLF/chunk regressions. No unrequested change to user installations. |
| Lean v4.34.1 only; toolchain lookup uses LEAN_SYSROOT, PATH lean/lake, then pinned checksum mise assets. Other pins/versions, ambiguous/missing/unsafe/non-theorem targets and module headers fail. Package setup can write .lake/manifest files. | Keep all version and target gates. Run test packages in temporary copies, use a Linux-home toolchain/cache in WSL, and retain source disclosure that extraction elaborates package code rather than replacing a separate build/axiom gate. No Lean toolchain is installed into the running T3 app. |
| Extract.lean elaborates once, uses Lean.collectAxioms, scoped diagnostics and tactic/metavariable evidence, and writes versioned facts separately from noisy stdout. | Preserve source extraction and parser validation. Recorded/replayed facts are fixture evidence, not a live proof run. Keep the distinction explicit in verification. |
| Pure passes contract auxiliaries, propagate trust, find shortest doubt paths, attribute/check proof trees, fold/inline and enforce chart budgets. Axiom/tree invariants fail closed. | Preserve the compiler pipeline and invariant checks; no custom simplification, relaxed assertion or trust downgrade. The 60-node lemma and 40-block proof views remain summaries with full report evidence. |
| `sorry`, failing steps, open goals, native computation and custom axioms produce audit findings (exit 1). Only supported standard axioms can underpin exit 0. | Keep red/amber trust marks, axiom lists, shortest paths, full hypotheses/tactic scripts and the clean/finding/error exit distinction. A pretty chart is not a standalone proof gate. |
| Plain-English views can hide only clean supporting lemmas; target/gaps/errors/native/custom-axiom/dependent nodes cannot be hidden or recolored into trusted proof. | Preserve unhideable checks, bridged dependencies, repeated axiom checks, hidden counts, optional tactics and operator handoff. Keep Lean proof charts separate from TLA+ state charts. |
| Help and Pele rendering instructions add Lean charts, marks and dark-theme overrides. | Preserve the source skill and render instructions; adapt only the existing help catalog's T3 context. All 88 added files are exact after LF normalization. |

Reviewed the changed CLI/worker and documentation, toolchain/process/extraction paths, facts validation, compiler pass ordering, axiom/tree checks, trust propagation and view-hiding rules, together with the source regressions/corpus. The candidate hashes identify the imported author files; this is not a claim of an exhaustive audit of every new line.

## Verification boundaries and merge blocker

Root/helper, Linux/WSL expanded statechart/typecheck, explicit real TLC and live Lean checks are recorded in the PR after execution, including skips and any failure. A Linux Lean archive is checked against both the source pin and the official release's SHA-256 before use in the maintenance cache. Tests must not alter source fixtures to bless differences.

The candidate adds a Linux CI job that verifies that same archive checksum and runs the real Lean live suite. The existing Linux recorded-corpus and Windows TLC jobs remain. Repository instructions require live compilation for Lean compiler/extractor changes, keeping future maintenance distinct from fixture replay.

Live T3/provider skill discovery, model execution and policy enforcement remain unavailable and unrun. Source/schema review and compiler tests are not live model evaluation. The running T3 installation, provider settings and user model files remain untouched.

The concrete merge blocker is the standalone mirror's missing 0.15.49 import. Do not advance its lock to an author SHA under the mirror repository name, claim the candidate is shipped on main, or merge merely because candidate CI is green.
