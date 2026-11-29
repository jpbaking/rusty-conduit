# GOAL — Adopt rusty-conduit-engine v0.8.0

## Goal
- Goal ID: 20261129-adopt-engine-v0-8-0
- Outcome: rusty-conduit builds on rusty-conduit-engine `v0.8.0` (tag), adopting the shared CLI flags (`shared_cli_flags!`), default-then-assign construction of the now `#[non_exhaustive]` engine option structs, and the one-argument `EngineHandlers::with_mitm`, with no user-visible change.
- Done when: the Full verification command exits 0; `Cargo.toml` pins `tag = "v0.8.0"` and no file names `v0.7.0` as the engine tag; the three CLIs' `--help` outputs stay byte-identical to the saved `main` outputs; every phase `## Verify` passes.
- Goal status: completed
- Goal status meaning: drafting | approved | executing | blocked-on-human | in-review | awaiting-acceptance | completed | abandoned
- Last completed phase: phase-0002

## Execution
- Execution mode: delegated
- Planner tier: Claude Code (Fable 5)
- Executor tier: opencode Ornith apex (`remote-lm/ornith-1.5-35b-a3b-apex-mtp`) via the herdr-subagent skill
- Full verification: cargo fmt --check && cargo clippy --all-targets --locked -- -D warnings && cargo test --locked && python3 scripts/check-pure-rust-crypto.py

## Git
- Repository: yes
- Strategy: isolated-branch
- Starting branch: main
- Work branch: goal/20261129-adopt-engine-v0-8-0
- Baseline commit: 7a3b6dbc6c12f8903489b1ca9eda429b6358c550
- Starting upstream at start: origin/main@7a3b6dbc6c12f8903489b1ca9eda429b6358c550
- Work upstream at start: none

## Phases
- [done] phase-0001 — Adopt engine v0.8.0
- [done] phase-0002 — Help-output and workspace consistency check

## Handoff
- Current position: completed
- Next role: planner
- Next action: none
- Last verified evidence: Gate D Full verification exit 0 (98 tests passed); workspace check OK
- Blockers: none

## Review
- Reviewed by: planner, Claude Code (Fable 5), 2026-11-29
- Verification result: pass — Full verification exit 0 (98 tests passed, 0 failed); help outputs byte-identical to main (CLIs) / About view names v0.8.0 (GUI); scripts/check-workspace.py OK
- Diff reviewed: baseline..HEAD read in full: the saved consumer patch exactly (git apply -R --check), engine pin(s), engine-only Cargo.lock entry, the doc edits named in phase-0001 (GUI: plus the rebuilt src-tauri/ui/dist); all within phase-0001 Scope: In
- Findings: none open (plan defects found and fixed during execution: the Verify grep matched the ledger itself; a lock-edge re-resolution in rusty-conduit-switch was restored)

## Log
- created ledger with 2 phases from the engine goal's consumer patch (/tmp/rce-v080-consumer-patches/rusty-conduit.patch); plan approved by the user 2026-11-29 ("start the consumer goals: yes please" after the engine v0.8.0 release)
- execution started; phase-0001 delegated to opencode Ornith (herdr sub-adopt)
- phase-0001 executor completed all migration work: applied /tmp/rce-v080-consumer-patches/rusty-conduit.patch (src/config.rs, src/lib.rs); Cargo.toml tag v0.7.0->v0.8.0 (2 lines); Cargo.lock refreshed (engine only); DOX.md tag + clap-flags docs updated. Verify: cargo fmt --check, clippy --all-targets --locked -- -D warnings, cargo test --locked (98 passed), crypto script all pass. Blocked on `! git grep -n 'tag = "v0.7.0"'` self-matching the tracked ledger (no source/config/doc file references v0.7.0)
- planner answered the phase-0001 escalation (Verify grep matched the ledger itself; scoped to exclude .goal-ledger in all four consumer ledgers), re-ran Verify, and closed phase-0001
- phase-0002 begun by planner; help outputs identical
- Gate D passed (planner); goal awaiting user acceptance
- 2026-11-29 user accepted the result and chose a squash merge into main and a push; ledger completed
