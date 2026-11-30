# pstack 0.15.49 source and T3 review

Reviewed the author delta November 29, 2026, and reconciled the actual mirror November 30. The complete 663-file inventory now records the mirror import. No compiler, skill or test changes were needed after the candidate review.

## Immutable inputs and scope

- Author: [cursor/plugins `4d5593ed7f5d978ab643800443aad3d8c131d289`](https://github.com/cursor/plugins/commit/4d5593ed7f5d978ab643800443aad3d8c131d289), version 0.15.49, versus `9e278fe4d4ecd8bfe98b1b79bf4be662efb338cc` (0.15.48).
- Previous mirror: [backnotprop/pstack `9dd340887a043aa1da07a0d5c4e6918bbb3a02a0`](https://github.com/backnotprop/pstack/commit/9dd340887a043aa1da07a0d5c4e6918bbb3a02a0), 0.15.48. Imported mirror: [`3d02484fd5f14d624160d7b07cefbffd5e667550`](https://github.com/backnotprop/pstack/commit/3d02484fd5f14d624160d7b07cefbffd5e667550), 0.15.49, including merge `dc7813de61d070037c08218f744cf87d7c28ea70` from author snapshot `d2e37b16bd26107edcdf9299fb2dd649c6920195`.
- Stable T3 remains v0.1.13 `bc0f04da94f64b5e487c598761a43b4cf06b2ac9`; all seven pinned source hashes were checked again. No new stable/nightly API, model choice or orchestration change is required.
- The skills delta contains 94 paths: six existing files and 88 additions. The [author-delta record](cursor-0.15.49-candidate.json) preserves its source/port hashes and now records reconciliation. All 88 additions and the other five changed whole files match the author after LF/name normalization. Help differs only in its pre-existing mirror harness wording; the exact changed row is identical. The proposal against the prepared port is empty. All 663 files are recorded in upstream.lock.json; 59 skills, 22 playbooks, 24 principles and invocation policies remain.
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

## Verification boundaries

Root/helper, Linux/WSL expanded statechart/typecheck, explicit real TLC and live Lean checks are recorded in the PR after execution, including skips and any failure. A Linux Lean archive is checked against both the source pin and the official release's SHA-256 before use in the maintenance cache. Tests must not alter source fixtures to bless differences.

Linux CI verifies that same archive checksum and runs the real Lean live suite. The existing Linux recorded-corpus and Windows TLC jobs remain. Repository instructions require live compilation for Lean compiler/extractor changes, keeping future maintenance distinct from fixture replay.

Live T3/provider skill discovery, model execution and policy enforcement remain unavailable and unrun. Source/schema review and compiler tests are not live model evaluation. The running T3 installation, provider settings and user model files remain untouched.

Mirror 3d02484 clears the former mirror-lag blocker. Its immutable delta, prior mirror bug fixes and full inventory were reconciled before recording the new baseline; author hashes were never passed off as mirror commits. Current-head verification and final review are recorded in the PR before merging.
