# Model portability review — December 18, 2026

Reviewed mirror `1f97edcf43e2d2543275c28e09700e85f2a3a941` (0.15.51) against `0ee0b4e6e8f38209605c4c01c94259304b45fd5d`. Author pstack remains `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb`; these are mirror harness fixes, including PRs #32/#33 and `177a8c0`.

Only two imported files change upstream: poteto-mode and setup-pstack. Preserve their meaning: model slugs describe a family/version/effort/speed preference; map to the closest available version of the same family and supported effort, omit unsupported speed, inherit and disclose when a family cannot run, validate native values, map legacy settings after existing migrations, and compare defaults only after translation. Pass configured models on each spawn. The mirror also removes its root poteto-agent's pinned model; our installed worker already has no model default. Root agent registration is outside the skills port.

T3 uses catalog `providerInstanceId`, complete model IDs and advertised `target.options`, not Claude Code's `opus high` string or its Agent tool. Keep project/global p3-models paths, aliases and missing-role inheritance, explicit Gemini migrations, idempotent budgets capped at xhigh, Fable's exception and fixed panel effort. Confirm conversions during setup rather than rewriting the user's current settings. Keep actual execution-model diversity and Arena's different-vendor gate; inheritance cannot stand in for an eligible judge. No runtime installation or user model file is changed.

Stable T3 remains v0.1.16 at `64fe9a63cd58b36bf61ef950796c1a2f7fcfcbff`. Re-fetched all seven pinned sources and verified their hashes; re-read the target/provider/model/options contract. No new API or nightly capability is required. Native live T3/provider tools are unavailable here, so schema and prose review do not establish live model execution.

Keep all 665 imported files, 60 skills, 22 playbooks, 24 exact principles and exact imported policy metadata. No compiler, extractor, fixture or toolchain changes; retain the reviewed PID fixture publication fix. Verification evidence is recorded in the PR and maintenance issue after checks.
