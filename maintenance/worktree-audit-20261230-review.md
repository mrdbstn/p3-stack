# Task-list and worktree-audit review — December 30, 2026

Reviewed mirror `dc8edf6e5e0dcff3bfd5ab6e4390916df0ad0c44` (0.15.51) against `b5041504c48fc9b357237d79e1fb6ebcbfe277ce`. Author pstack remains `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb`. Mirror PR #36 adds an inline task-list mapping; `0ddd358` fixes recent-chat discovery. Only the root skill and bundled worktree-audit.sh change upstream.

Preserve the task-list fallback: use the actual exposed harness tool, otherwise maintain the checklist in replies at each phase. Do not copy other harnesses' tool names or status calls into T3, or invent an unavailable tool. Planning/ownership/proof behavior remains intact.

Import worktree-audit.sh exactly after LF normalization. rg -lF and grep -rlF both match literal worktree paths, with grep fallback when rg is missing. Trailing directory slashes make grep follow a symlinked transcript folder. This prevents a false no-recent-chat result for regex-bearing paths and missing rg. Keep the existing read-only report, merge/dirty/PR checks and advisory buckets; this change does not authorize removal. T3 cleanup still uses scoped native thread/worktree evidence, not this foreign-session audit or a Windows shell cleanup command. Do not inspect actual user transcript stores during verification.

Stable T3 remains v0.1.18 at `54edf6af83e72fefa86c2977afdd762b9075101c`. Recheck seven pinned hashes; no new API or nightly dependency is needed. Keep actual catalog models, async isolated delegates, parent forge/watch ownership and explicit user/runtime authority. No running installation or settings change. Inventory stays 665 imported files/60 skills/22 playbooks/24 exact principles with exact policy metadata. No statechart/compiler/fixture/toolchain change.

Verify the actual shell audit in Linux with isolated synthetic repositories/transcripts, rg present/absent, literal regex-character paths, symlink folders and a lookalike path that must not match. Required repository/WSL tests and exact-head CI evidence are recorded in the PR and maintenance issue. Native live T3/provider tools remain unavailable; source/schema review is not live model evaluation.
