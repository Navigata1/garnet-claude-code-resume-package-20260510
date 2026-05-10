# Garnet Next-Agent Prompt — Continue After Codex 27h38m Goal Run

Use this in Codex Desktop, Codex CLI, Claude Code CLI, or Claude Code Desktop.

## Current truth

You are continuing Garnet after a long Codex `/goal` run whose objective was:

> Advance Garnet from prototype toward MIT-presentable language readiness by reading the existing handoff/research/PR artifacts, auditing current implementation and PR state, running dogfood/security/readiness verification, then executing incremental high-confidence improvements with evidence and PR-ready deliverables.

The run lasted ~27h38m and produced a verified cumulative integration train through Phase 4BC.

Repository/worktree used by Codex:

```sh
/private/tmp/garnet-phase2-block-yield-runtime
```

Stable Desktop evidence archive:

```sh
/Users/idc2.0/Desktop/dogfood
/Users/idc2.0/Desktop/dogfood/garnet-agent-handoff-20260509-vertical-slice
```

Primary repo:

```text
Island-Dev-Crew/garnet
origin = https://github.com/Island-Dev-Crew/garnet.git
fork   = https://github.com/Navigata1/garnet.git
```

Current verified `origin/main`:

```text
5b940d8 Integrate verified Garnet readiness train through Phase 4BC
```

PR #67 was merged via browser/Desktop GitHub session because CLI merge lacked org permission. It preserved the 57-commit Lore history. Open PRs after merge: none.

Current local branch created for the next slice:

```text
codex/phase4bd-next-readiness-slice
```

At handoff time, no Memory Core code changes had been made on this branch. The only new repo files were handoff/docs:

```text
F_Project_Management/GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md
F_Project_Management/GARNET_AGENT_HANDOFF_2026_05_09.md
```

Those two files are untracked in the active worktree and also copied into the Desktop dogfood bundle.

## First commands

```sh
cd /private/tmp/garnet-phase2-block-yield-runtime || cd "/Users/idc2.0/Desktop/GARNET Opus 4.7 Final"
git fetch --prune origin
git fetch --prune fork
git status --short --branch
git remote -v
git log --oneline --decorate --max-count=12 origin/main
gh pr list --repo Island-Dev-Crew/garnet --state open --json number,title,headRefName,isDraft,mergeStateStatus,url --limit 50
```

Verify the Desktop handoff bundle:

```sh
cd /Users/idc2.0/Desktop/dogfood/garnet-agent-handoff-20260509-vertical-slice
shasum -a 256 -c MANIFEST.sha256
```

Optional root archive verification:

```sh
cd /Users/idc2.0/Desktop/dogfood
shasum -a 256 -c MANIFEST.sha256
```

## Read these files first

Read in this order:

1. `F_Project_Management/GARNET_AGENT_HANDOFF_2026_05_09.md`
2. `F_Project_Management/GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md`
3. `F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md`
4. `CURRENT_STATE.md`
5. `F_Project_Management/GARNET_CURRENT_VS_HISTORICAL_LEDGER.md`
6. `F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md`
7. `F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md`
8. `C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md`
9. `garnet-memory-v0.3/AGENTS.md` before touching Memory Core.

Treat older handoffs as history. Current git state + the above files are source of truth.

## Verified baseline through Phase 4BC

PR #67 remote checks passed:

- agent documentation contracts
- rustfmt
- clippy with `-D warnings`
- cargo test on Ubuntu, macOS, Windows
- cargo doc
- canonical MVP examples
- cargo audit
- cargo-deny
- CycloneDX SBOM
- CodeQL
- Linux package builds
- deb/rpm smoke tests
- shellcheck installer

Release job skipped in PR context as expected.

Integrated readiness work includes:

- typed Mnemos episodic cache hardening through Phase 6P
- trait/generic coherence through Phase 5C
- safe-mode borrow-checker slices through Phase 4L
- finite-domain and guard-aware match coverage through Phase 4BC
- static boolean relational guard folding aligned with runtime boolean ordering

## Next recommended slice

The next concrete unchecked implementation item is:

```text
Memory Core Step 9: Promote root-buffer/finalizer/safe-mode interaction into production allocator tests
```

Do **not** start by claiming “production ARC complete.” Make one bounded, falsifiable slice that moves one production-facing allocator behavior out of pure fixture status.

Best first Phase 4BD/6Q-style slice candidates:

1. `CycleAwareKindAllocator` finalization reporting after root release collection.
2. root-buffer/decrement collection evidence through the allocator surface.
3. safe-mode allocation exclusion proven through allocator-facing path.
4. store root lifecycle + finalization-order evidence in one production-facing Memory Core test.

Recommended smallest slice:

> Prove that `CycleAwareKindAllocator` exposes allocator-owned root lifecycle evidence: retain root, release root, buffered decrement/collection behavior, finalization order, and safe affine exclusion remain observable through the allocator-facing API without claiming full production ARC.

Likely files:

```text
garnet-memory-v0.3/src/alloc.rs
garnet-memory-v0.3/src/cycle.rs
garnet-memory-v0.3/src/lib.rs
garnet-memory-v0.3/tests/cycle.rs
garnet-memory-v0.3/tests/properties.rs
garnet-cli/tests/conformance_skeleton.rs
garnet-cli/tests/conformance_phase_gates.rs
CURRENT_STATE.md
F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md
F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md
F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md
C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md
```

## Required workflow

1. Inspect current Memory Core allocator code before editing.
2. Write red tests first.
3. Implement the smallest allocator-facing behavior needed.
4. Keep safe-mode affine allocations excluded from ARC cycle collection.
5. Update docs honestly: active partial pass, production ARC still not complete unless actually proven.
6. Run focused verification first, then full ladder.
7. Publish draft PR to fork.
8. Wait for remote checks.
9. Create/update Desktop dogfood bundle and root manifest.

## Verification ladder

Focused first:

```sh
cargo fmt --all -- --check
git diff --check
cargo test -p garnet-memory --test cycle -- --nocapture
cargo test -p garnet-memory --test properties cycle_aware -- --nocapture
cargo test -p garnet-cli --test conformance_skeleton deferred_arc_cycle_detection -- --nocapture
cargo test -p garnet-cli --test conformance_phase_gates -- --nocapture
```

Full before PR completion:

```sh
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --no-fail-fast
RUSTDOCFLAGS='-D warnings' cargo doc --workspace --no-deps
cargo audit
cargo deny --all-features check
```

Known acceptable cargo-deny condition: duplicate-version warnings for `cpufeatures` and `unicode-width` only if exit code is zero and advisories, bans, licenses, and sources are OK.

## GitHub flow

```sh
git push -u fork codex/phase4bd-next-readiness-slice
gh pr create --repo Island-Dev-Crew/garnet --base main --head Navigata1:codex/phase4bd-next-readiness-slice --draft --title "Phase 4BD: Promote allocator-root lifecycle evidence" --body-file /tmp/garnet-phase4bd-pr-body.md
gh pr checks <PR_NUMBER> --repo Island-Dev-Crew/garnet --watch --interval 10
```

If `gh pr merge` fails with:

```text
GraphQL: Navigata1 does not have the correct permissions to execute MergePullRequest
```

use the org-authorized browser/Desktop GitHub path. That path successfully merged PR #67.

## Non-negotiables

- Verify before claiming completion.
- Keep PRs narrow and evidence-backed.
- Red tests before behavior changes.
- Do not widen runtime semantics beyond interpreter/spec proof.
- Do not mark unknown behavior as false or safe.
- Update conformance/current-state/roadmap/dogfood docs when readiness changes.
- Preserve Desktop dogfood checkpoints; do not leave evidence only in `/tmp`.
- Do not merge or release unless authority and side effects are intentional.
