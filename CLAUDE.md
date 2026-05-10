# CLAUDE.md — Garnet Claude Code Operating Brief

Claude Code must treat this file as a bridge into Garnet's tool-agnostic project truth, not as the primary source of truth.

## First Read

Before editing, read:

1. `F_Project_Management/GARNET_CLAUDE_CODE_RESUME_PACKAGE_2026_05_10.md`
2. `F_Project_Management/GARNET_AGENT_HANDOFF_2026_05_09.md`
3. `F_Project_Management/GARNET_VERTICAL_SLICE_TOOLING_GUIDE.md`
4. `F_Project_Management/GARNET_LANGUAGE_COMPLETION_IMPLEMENTATION_PLAN.md`
5. `CURRENT_STATE.md`
6. `F_Project_Management/ROADMAPS/GARNET_v0_5_LANGUAGE_COMPLETION_ROADMAP.md`
7. `F_Project_Management/DOGFOOD/GARNET_v0_5_DOGFOOD_READINESS_PHASE_LOG.md`
8. `C_Language_Specification/GARNET_v0_4_2_Conformance_Suite.md`
9. Root `AGENTS.md` and the closest subsystem `AGENTS.md` before edits.

## Current Branch

Expected continuation branch:

```text
codex/phase4bd-next-readiness-slice
```

Expected verified main baseline:

```text
5b940d8 Integrate verified Garnet readiness train through Phase 4BC
```

## Current Objective

Continue from the merged Phase 4BC train into the next narrow readiness slice:

```text
Memory Core Step 9: Promote root-buffer/finalizer/safe-mode interaction into production allocator tests.
```

Do not claim production ARC is complete. The correct first slice is allocator-root lifecycle evidence through `CycleAwareKindAllocator`.

## Mandatory Discipline

- Start in plan/read-only mode.
- Verify git state and dogfood manifests before edits.
- Red tests before behavior changes.
- Keep each PR narrow and evidence-backed.
- Preserve safe affine exclusion from ARC cycle collection.
- Update docs/conformance/dogfood ledgers when readiness changes.
- Run focused tests before full verification.
- Do not leave evidence only in `/tmp`; copy to `/Users/idc2.0/Desktop/dogfood` and reseal manifests.
- If anything fails, report it loudly with command, failure, and last known good state.

## Verification Ladder

Focused:

```sh
cargo fmt --all -- --check
git diff --check
cargo test -p garnet-memory --test cycle -- --nocapture
cargo test -p garnet-memory --test properties cycle_aware -- --nocapture
cargo test -p garnet-cli --test conformance_skeleton deferred_arc_cycle_detection -- --nocapture
cargo test -p garnet-cli --test conformance_phase_gates -- --nocapture
```

Full:

```sh
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --no-fail-fast
RUSTDOCFLAGS='-D warnings' cargo doc --workspace --no-deps
cargo audit
cargo deny --all-features check
```
