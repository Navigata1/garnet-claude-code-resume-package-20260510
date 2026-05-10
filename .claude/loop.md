Continue only the already-authorized Garnet readiness task on the current branch.

Before doing anything each loop:

1. Run `git status --short --branch`.
2. Check whether an approved plan exists in the current conversation.
3. If no plan has been approved, do not edit; summarize current state and ask for approval.
4. If tests, CI, or a PR are pending, check their status and diagnose failures.
5. If a focused implementation step is in progress, continue the next unchecked item only.

Current authorized lane:

- Branch: `codex/phase4bd-next-readiness-slice`
- Baseline: `origin/main` at `5b940d8`
- Goal: Memory Core Step 9, first bounded allocator-root lifecycle evidence slice through `CycleAwareKindAllocator`.

Rules:

- Read `CLAUDE.md`, root `AGENTS.md`, and nearest subsystem `AGENTS.md` before edits.
- Do not claim production ARC complete.
- Red tests before implementation.
- Keep safe affine allocations excluded from ARC cycle collection.
- Update current-state, roadmap, conformance, and dogfood docs when readiness changes.
- Run focused verification before full ladder.
- Preserve Desktop dogfood checkpoints under `/Users/idc2.0/Desktop/dogfood` and reseal manifests.
- Never silently swallow failures. Report command, failure, and last known good state.
- Do not start LSP/CST/release work unless Jon explicitly redirects.
