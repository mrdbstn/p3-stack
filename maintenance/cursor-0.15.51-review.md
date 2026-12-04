# pstack 0.15.51 source and T3 review

Reviewed December 4, 2026.

## Immutable inputs

- Previous mirror: `a9eca6cadf8a4f78eae1e8979bee5570e3ed89fd`, version 0.15.50.
- Imported mirror: [backnotprop/pstack `c3fd8951cf011a176f0885005688110bc66e4f8d`](https://github.com/backnotprop/pstack/commit/c3fd8951cf011a176f0885005688110bc66e4f8d), version 0.15.51, including actual import `9b5eeef585f29b34481320f858a28d4496cb623c` and its UTF-8 policy-generator follow-up.
- Author: [cursor/plugins `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb`](https://github.com/cursor/plugins/commit/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb), versus `eb55343ae3a4756eb49fee9367d1e870992414b4`. The mirror broadens no-prose's folder inventory, supplies its Codex policy and retains harness-neutral transcript guidance in Eval.
- Stable T3 remains v0.1.13 `bc0f04da94f64b5e487c598761a43b4cf06b2ac9`. All seven recorded source hashes were fetched and checked unchanged; no nightly API is required.

## Semantic review

The imported delta is five files: the new no-prose skill and policy, help, recipes and Eval. The automatic proposal stops on help/Eval conflicts with existing T3 adaptations; resolve these explicitly without dropping source controls. Compiler, extractor, fixtures, toolchain pins and the existing Windows download repair remain unchanged.

| Source behavior | Port preservation |
|---|---|
| Inventory individual claims; encode mechanically enforceable lessons before removing prose; retain operational, runtime and security safeguards until actual enforcing code is verified. | Keep every gate. Inventory the active T3 provider's rules and installed skill folders, including .agents/skills, instead of unrelated harness-specific paths. |
| Stop concisely when no prose survives or a short file only retains unencodable guardrails; an audit-only request gets a brief pointer rather than an invented eval plan. | Keep these simplifications. Importing the skill does not execute it against this repository or delete maintenance guidance. |
| Surviving prose gets a preregistered prune rule, three fresh isolated replicates for each full/domain-only/minimal condition, raw-open/leak audits, blinded artifacts, cross-vendor grading and counterbalanced order. Report medians, spread, probes and byte sizes; prune by the rule and encode recurring failures. | Preserve all three arms and three replicates, the proof boundary between actual file opens and supplied text, and the final prune/report requirements. Resolve the bundled Eval link to p3-mode. |
| Eval scales to the change, preregisters matched cells and thresholds, uses negative controls and ablations when relevant, pilots the baseline and repeats noisy cells. Deterministic checks can remove the need for a judge. | Preserve the source's stronger controls and its reduction of unnecessary full evals. Catalog-resolve model/effort choices; each trial is a fresh async delegate with a complete worker-pointer brief and an isolated committed checkout for writers. Consume only completed results. |
| Judges use another vendor, pair order is counterbalanced, verbosity bias is checked, transcripts establish adherence/contamination and dropouts remain in intention-to-treat totals. Human-readable outputs get blinded pairs for the operator. | Preserve every requirement. Read only the candidates' own T3 threads, from the beginning with complete item pagination, and report missing activity evidence. Never claim an unopened file was read or mine unrelated chats. |
| Help adds no-prose versus correct and recipes for no-prose/reframe; explicit-only metadata is generated. | Retain routes, recipes and exact policy. The mirror's UTF-8 generator fix does not change policy bytes; the generator itself is outside the skills-port scope. |

Coverage is 665 files, 60 skills and 22 playbooks. All 24 principle leaves plus their policy metadata remain exact, as do all 59 imported explicit-only policy files. Setup-p3 retains its separate local policy. Existing T3 parent-owned watches, catalog budgets, worker ownership and permission/proof boundaries remain unchanged.

## Verification boundaries

The PR records root/installer/helper checks, Linux/WSL recorded statechart suite and repository typecheck, Windows parsing, explicit real TLC/SANY tests and current-head CI. No Lean compiler/extractor change requires a new local live Lean run; CI continues verifying the pinned archive and compiling the live Lean fixtures. All skipped live-tool cases remain explicit.

Live T3/provider discovery, installed skill-loading behavior and the new model-based ablation workflow remain unavailable and unrun. Source/schema review, metadata checks and compiler tests do not establish live model behavior. The running T3 installation and user provider/model settings remain untouched.
