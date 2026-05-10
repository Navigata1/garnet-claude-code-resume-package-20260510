# Garnet Claude Code Resume Package — Post-Codex Goal Run

**Created:** 2026-05-10 00:23–00:40 CDT  
**Purpose:** give Claude Code a single, durable, local-project resume package that reconciles Codex `/goal` output, Pulse handoffs, implementation plans, dogfood evidence, and the next verified implementation lane.  
**Primary audience:** Claude Code CLI/Desktop, but also works for Codex Desktop/CLI or any long-running coding agent.

---

## 0. Use this first

Paste this whole package into Claude Code **or** start Claude Code from the active repo and tell it:

```text
Read F_Project_Management/GARNET_CLAUDE_CODE_RESUME_PACKAGE_2026_05_10.md first, then follow its boot sequence exactly. Start in read-only plan mode. Do not edit until you have confirmed the current branch, verified the dogfood manifests, and summarized the next Memory Core slice plan.
```

Recommended Claude Code local start:

```sh
cd /private/tmp/garnet-phase2-block-yield-runtime
claude --permission-mode plan
```

For persistent Codex `/goal`-like continuation inside Claude Code CLI after the plan is approved:

```text
/loop 20m
```

This repo now also contains `.claude/loop.md` and focused project subagents to make that loop safer.

---

## 1. Current verified repository truth

The earlier Pulse handoff (`GARNET_CODEX_TO_CLAUDE_HANDOFF_2026-05-09.md`) was accurate for the first Codex pass, but it is now historical. Codex subsequently ran much farther.

**Current active worktree:**

```sh
/private/tmp/garnet-phase2-block-yield-runtime
```

**Fallback/original Desktop project family:**

```sh
/Users/idc2.0/Desktop/GARNET Opus 4.7 Final
```

**Primary repo:**

```text
Island-Dev-Crew/garnet
origin = https://github.com/Island-Dev-Crew/garnet.git
fork   = https://github.com/Navigata1/garnet.git
```

**Current verified main:**

```text
origin/main = 5b940d8 Integrate verified Garnet readiness train through Phase 4BC
```

**Merged cumulative PR:**

```text
PR #67 — Phase 4BC: Fold static boolean relational guards
State: MERGED
Merge commit: 5b940d8029a3c8cf5cab23f20bfd9fb0dad0c02e
Remote checks: all green, release skipped in PR context as expected
```

**Current next branch:**

```text
codex/phase4bd-next-readiness-slice
```

At this resume package creation point, no Memory Core code has been changed on the next branch. The intended immediate next work is still planning/red-test-first around Memory Core Step 9.

---

## 2. What Codex accomplished in the 27h38m goal run

Codex’s goal objective was:

> Advance Garnet from prototype toward MIT-presentable language readiness by reading the existing handoff/research/PR artifacts, auditing current implementation and PR state, running dogfood/security/readiness verification, then executing incremental high-confidence improvements with evidence and PR-ready deliverables.

The long run produced and merged a cumulative 57-commit readiness train through Phase 4BC. The train included:

- typed Mnemos episodic cache hardening through Phase 6P,
- trait/generic coherence through Phase 5C,
- safe-mode borrow-checker slices through Phase 4L,
- finite-domain and guard-aware match coverage through Phase 4BC,
- static boolean relational guard folding aligned with runtime boolean ordering,
- repeated local proof ladders,
- mutation/dogfood bundles,
- remote CI/security/package evidence,
- final merge to `origin/main` via browser/Desktop GitHub authorization.

Remote checks that passed on PR #67:

- agent documentation contracts,
- rustfmt,
- clippy with `-D warnings`,
- cargo test on Ubuntu,
- cargo test on macOS,
- cargo test on Windows,
- cargo doc,
- canonical MVP examples,
- cargo audit,
- cargo-deny,
- CycloneDX SBOM,
- CodeQL,
- Linux package builds,
- deb/rpm smoke tests,
- shellcheck installer.

Release job skipped because PR context is not a release context.

---

## 3. Local evidence and package locations

### Active repo/worktree

```sh
/private/tmp/garnet-phase2-block-yield-runtime
```

### Desktop dogfood root

```sh
/Users/idc2.0/Desktop/dogfood
```

### Current handoff bundle

```sh
/Users/idc2.0/Desktop/dogfood/garnet-agent-handoff-20260509-vertical-slice
```

Bundle contains:

```text
GARNET_AGENT_HANDOFF_2026_05_09.md
GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md
GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md
artifact-files.txt
MANIFEST.sha256
manifest-verify.log
```

Verify it:

```sh
cd /Users/idc2.0/Desktop/dogfood/garnet-agent-handoff-20260509-vertical-slice
shasum -a 256 -c MANIFEST.sha256
```

Verify the full Desktop archive when needed:

```sh
cd /Users/idc2.0/Desktop/dogfood
shasum -a 256 -c MANIFEST.sha256
```

### Pulse-created Claude prompt

```sh
/Users/idc2.0/Desktop/GARNET_NEXT_AGENT_PROMPT_2026_05_09.md
```

This package supersedes that prompt by reconciling it with the implementation plan, dogfood package, and Claude Code helper files.

### Earlier Pulse handoff, now historical but useful

```sh
/Users/idc2.0/clawd/repos/garnet-agent-contracts/F_Project_Management/GARNET_CODEX_TO_CLAUDE_HANDOFF_2026-05-09.md
```

Use it only for background on the earlier `AGENTS.md` procedural-memory pass. Do **not** treat its branch/head values as current.

---

## 4. Claude Code boot sequence

Claude should execute this sequence before any edit.

```sh
cd /private/tmp/garnet-phase2-block-yield-runtime || cd "/Users/idc2.0/Desktop/GARNET Opus 4.7 Final"
git fetch --prune origin
git fetch --prune fork
git status --short --branch
git remote -v
git log --oneline --decorate --max-count=12 origin/main
gh pr list --repo Island-Dev-Crew/garnet --state open --json number,title,headRefName,isDraft,mergeStateStatus,url --limit 50
```

Expected as of this package:

- `origin/main` at `5b940d8`,
- current branch `codex/phase4bd-next-readiness-slice`,
- no open PRs,
- no Memory Core code changes yet.

Then verify the handoff bundle:

```sh
cd /Users/idc2.0/Desktop/dogfood/garnet-agent-handoff-20260509-vertical-slice
shasum -a 256 -c MANIFEST.sha256
```

Then read the files below in order.

---

## 5. Canonical reading order

Read these first. Older handoffs are history unless a current file points to them.

1. `F_Project_Management/GARNET_CLAUDE_CODE_RESUME_PACKAGE_2026_05_10.md` — this file.
2. `CLAUDE.md` — Claude Code project-local operating instructions.
3. `.claude/loop.md` — persistent loop behavior for goal-like continuation.
4. `.claude/agents/garnet-readiness-reviewer.md` — read-only reviewer agent.
5. `.claude/agents/garnet-memory-core-implementer.md` — focused Memory Core implementer agent.
6. `F_Project_Management/GARNET_AGENT_HANDOFF_2026_05_09.md` — Codex handoff after PR #67 merge.
7. `F_Project_Management/GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md` — how to continue readiness slices.
8. `F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md` — authoritative checkbox ledger.
9. `CURRENT_STATE.md` — current project truth.
10. `F_Project_Management/GARNET_CURRENT_VS_HISTORICAL_LEDGER.md` — current-vs-old-truth reconciliation.
11. `F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md` — v0.5 roadmap.
12. `F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md` — dogfood progress ledger.
13. `C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md` — conformance handles and deferred boundaries.
14. `garnet-memory-v0.3/AGENTS.md` — required before touching Memory Core.
15. `garnet-memory-v0.3/src/alloc.rs`
16. `garnet-memory-v0.3/src/cycle.rs`
17. `garnet-memory-v0.3/tests/cycle.rs`
18. `garnet-memory-v0.3/tests/properties.rs`

---

## 6. Reconciled recommendation

The earlier Pulse recommendation was:

> Have Claude do a read-only review of Codex’s branch, merge it if it agrees with the green gates, then start v0.5.x with Memory Core Tier 1 / Mnemos allocator integration before LSP.

After reconciling with the later Codex state:

- The read-only review + merge step for the earlier branch is no longer the next action; the major train through Phase 4BC is already merged as PR #67.
- The correct next action is still Memory Core / Mnemos allocator work before LSP.
- The right framing is **not** “Memory Core Tier 1 complete” and not “production ARC complete.”
- The right framing is **Memory Core Step 9, first bounded allocator-root lifecycle slice**.

Recommended next slice title:

```text
Phase 4BD / Memory Core 6Q: Promote allocator-root lifecycle evidence
```

Recommended first implementation sentence:

```text
Prove that CycleAwareKindAllocator exposes allocator-owned root lifecycle evidence: retain root, release root, buffered decrement/collection behavior, finalization order, and safe-affine exclusion through allocator-facing tests, without claiming full production ARC.
```

---

## 7. Next slice scope

### In scope

- Red tests for allocator-facing root lifecycle evidence.
- `CycleAwareKindAllocator` observable behavior.
- Root retain/release accounting.
- Buffered decrement/collection behavior through allocator-owned surface.
- Finalization-order evidence exposed in reports/tests.
- Safe affine allocations remain excluded from ARC cycle collection.
- Current-state, roadmap, conformance, and dogfood docs updated honestly.
- Draft PR and Desktop dogfood bundle.

### Out of scope

- Full production ARC collector.
- Native backend ARC lowering.
- Broad finalizer runtime semantics.
- Cross-file/package const imports.
- LSP/CST/trivia work.
- Proof mechanization.
- Release publication.
- Any claim that Garnet is production-complete.

### Likely code files

```text
garnet-memory-v0.3/src/alloc.rs
garnet-memory-v0.3/src/cycle.rs
garnet-memory-v0.3/src/lib.rs
garnet-memory-v0.3/tests/cycle.rs
garnet-memory-v0.3/tests/properties.rs
```

### Likely conformance/doc files

```text
garnet-cli/tests/conformance_skeleton.rs
garnet-cli/tests/conformance_phase_gates.rs
CURRENT_STATE.md
F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md
F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md
F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md
F_Project_Management/DOGFOOD/GARNET_DOGFOOD_PHASE_OWNERSHIP_REGISTER.md
C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md
C_Language_Specification/GARNET_v0_4_2_Conformance_Matrix.csv
```

---

## 8. Required implementation workflow

1. Start in read-only plan mode.
2. Verify repo, branch, remotes, open PR state, and dogfood manifests.
3. Read canonical files in the listed order.
4. Inspect Memory Core allocator/cycle code.
5. Write red tests first.
6. Run focused tests and confirm failure is the intended missing behavior.
7. Implement the smallest behavior necessary.
8. Keep safe affine allocations excluded from ARC cycle collection.
9. Update docs/roadmaps/conformance/dogfood ledgers.
10. Run focused verification.
11. Run full verification ladder.
12. Commit with narrow Lore-style message and explicit evidence trailers if the repo convention supports it.
13. Push to fork.
14. Open draft PR.
15. Watch remote checks.
16. Produce Desktop dogfood bundle.
17. Reseal Desktop root manifest.
18. Only after all checks pass, mark PR ready or merge via authorized browser path if explicitly approved.

---

## 9. Verification ladder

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

Known acceptable `cargo deny` condition:

- duplicate-version warnings for `cpufeatures` and `unicode-width` are acceptable **only** if exit code is zero and advisories, bans, licenses, and sources are OK.

---

## 10. GitHub and merge protocol

Create draft PR:

```sh
git push -u fork codex/phase4bd-next-readiness-slice
gh pr create   --repo Island-Dev-Crew/garnet   --base main   --head Navigata1:codex/phase4bd-next-readiness-slice   --draft   --title "Phase 4BD: Promote allocator-root lifecycle evidence"   --body-file /tmp/garnet-phase4bd-pr-body.md
```

Watch checks:

```sh
gh pr checks <PR_NUMBER> --repo Island-Dev-Crew/garnet --watch --interval 10
```

Known merge permission issue:

```text
GraphQL: Navigata1 does not have the correct permissions to execute MergePullRequest
```

If that appears, do not force anything. Use the org-authorized browser/Desktop GitHub path. That path successfully merged PR #67.

---

## 11. Desktop dogfood bundle requirements

Create a new Desktop checkpoint under:

```sh
/Users/idc2.0/Desktop/dogfood
```

Suggested folder name:

```text
dogfood-readiness-garnet-phase4bd-allocator-root-lifecycle-YYYYMMDD-HHMMSS
```

Include:

```text
dogfood-readiness-report.md
dogfood-readiness-data.json
dogfood-readiness-matrix.md
dogfood-readiness-mutations.md
logs/
evidence/
pr-metadata.json
remote-checks.json
artifact-files.txt
MANIFEST.sha256
manifest-verify.log
```

If generating a visual deck, include:

```text
dogfood-readiness-slide-deck.html
dogfood-readiness-slide-deck-browser-smoke.png
```

After copying into Desktop archive, reseal both bundle and root archive:

```sh
bundle=/Users/idc2.0/Desktop/dogfood/dogfood-readiness-garnet-phase4bd-allocator-root-lifecycle-YYYYMMDD-HHMMSS
(cd "$bundle" && find . -type f ! -name 'MANIFEST.sha256' ! -name 'manifest-verify.log' | sed 's#^./##' | sort > artifact-files.txt)
(cd "$bundle" && shasum -a 256 $(cat artifact-files.txt) > MANIFEST.sha256)
(cd "$bundle" && shasum -a 256 -c MANIFEST.sha256 > manifest-verify.log)

root=/Users/idc2.0/Desktop/dogfood
(cd "$root" && find . -type f ! -name 'MANIFEST.sha256' ! -name 'manifest-verify.log' | sed 's#^./##' | sort > artifact-files.txt)
(cd "$root" && shasum -a 256 $(cat artifact-files.txt) > MANIFEST.sha256)
(cd "$root" && shasum -a 256 -c MANIFEST.sha256 > manifest-verify.log)
```

---

## 12. Claude Code persistent-mode setup

This package adds Claude-native helper files:

```text
CLAUDE.md
.claude/loop.md
.claude/agents/garnet-readiness-reviewer.md
.claude/agents/garnet-memory-core-implementer.md
```

Use:

```sh
cd /private/tmp/garnet-phase2-block-yield-runtime
claude --permission-mode plan
```

Then, after Claude presents a valid plan and Jon approves:

```text
/loop 20m
```

The loop must continue only authorized work, watch CI/test status, and refuse to invent new broad initiatives.

---

## 13. Non-negotiables

- Verify before claiming completion.
- Keep PRs narrow and evidence-backed.
- Red tests before behavior changes.
- Do not widen runtime semantics beyond interpreter/spec proof.
- Do not mark unknown behavior as false, safe, covered, or complete.
- Do not claim production ARC completion from fixture evidence.
- Update conformance/current-state/roadmap/dogfood docs when readiness changes.
- Preserve Desktop dogfood checkpoints; do not leave evidence only in `/tmp`.
- Do not merge or release unless authority and side effects are intentional.
- If a command fails, report the command, failure, and last known good state.
- If remote CI exposes platform-specific breakage, fix it in-place and regenerate dogfood evidence against the new head.

---

## 14. One-shot paste prompt for Claude Code

```text
You are Claude Code continuing Garnet after a 27h38m Codex /goal run. Start in read-only plan mode. Do not edit yet.

First read:
1. F_Project_Management/GARNET_CLAUDE_CODE_RESUME_PACKAGE_2026_05_10.md
2. CLAUDE.md
3. F_Project_Management/GARNET_AGENT_HANDOFF_2026_05_09.md
4. F_Project_Management/GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md
5. F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md
6. CURRENT_STATE.md
7. F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md
8. F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md
9. C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md
10. garnet-memory-v0.3/AGENTS.md

Then run the boot verification commands from the resume package: git fetch, git status, remote/log inspection, open PR list, and Desktop handoff manifest verification.

Summarize current truth in 10 bullets max. Then propose the narrow Phase 4BD / Memory Core Step 9 plan: allocator-root lifecycle evidence through CycleAwareKindAllocator, with red tests first, no production-ARC-complete claim, safe affine exclusion preserved, focused and full verification ladders, PR and Desktop dogfood bundle.

Do not implement until the plan is approved.
```
