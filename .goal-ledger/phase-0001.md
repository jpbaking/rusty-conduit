# phase-0001 — Adopt engine v0.8.0

- Status: done
- Owner: executor
- Depends on: none
- Goal: build on rusty-conduit-engine `v0.8.0` by applying the already-verified port, pinning the tag, refreshing `Cargo.lock`, and updating the docs that name the engine tag.
- Done when: every sub-task check passes and `## Verify` exits 0.
- Pattern to follow: `/tmp/rce-v080-consumer-patches/rusty-conduit.patch` (the exact port; apply it, do not rewrite it).

## Context
The engine planner ported this repository in a scratch worktree against the `v0.8.0` engine and saved the diff as `/tmp/rce-v080-consumer-patches/rusty-conduit.patch`; with it this repository's gate passed (engine goal 20261129-engine-v0-8-0, phase-0006). `v0.8.0` is tagged and pushed on GitHub, so `cargo update` can fetch it. Do not change any code beyond the patch: if something does not compile or a test fails, escalate.

## Scope
- In: the files the patch touches, `Cargo.toml` (the engine `tag` values only), `Cargo.lock`, `DOX.md`
- Out: every other file; never edit tests to make them pass; never run `cargo fmt` in rusty-conduit-gui

## Sub-tasks
1. [done] Apply the port: `git apply /tmp/rce-v080-consumer-patches/rusty-conduit.patch`. — done when: the command exits 0 and `git status --short` lists the patch's files as modified.
2. [done] In `Cargo.toml`, change every `tag = "v0.7.0"` on a `rusty-conduit-engine` line to `tag = "v0.8.0"` (2 lines). — done when: `grep -c 'tag = "v0.8.0"' Cargo.toml` prints 2 and `grep -c 'v0.7.0' Cargo.toml` prints 0.
3. [done] Refresh the lock: `cargo update -p rusty-conduit-engine`. — done when: `grep -A2 'name = "rusty-conduit-engine"' Cargo.lock | grep -q 'version = "0.8.0"'` exits 0 and `git diff Cargo.lock` changes only the `rusty-conduit-engine` package entry (escalate if any other package changes).
4. [done] In `DOX.md`, replace the exact text «(tag `v0.7.0`» with «(tag `v0.8.0`» (the old text occurs exactly once; copy the new text between the «» marks exactly). — done when: `grep -cF 'v0.8.0' DOX.md` prints at least 1 and the old text no longer occurs.
5. [done] In `DOX.md`, replace the exact text «clap CLI/env flags, TOML file schema» with «clap CLI/env flags (the family-wide flags come from the engine's `shared_cli_flags!`, flattened into `CliArgs`), TOML file schema» (the old text occurs exactly once; copy the new text between the «» marks exactly). — done when: `grep -cF 'shared_cli_flags!' DOX.md` prints at least 1 and the old text no longer occurs.
6. [done] Run every command in `## Verify`. — done when: all exit 0.

## Verify
```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
python3 scripts/check-pure-rust-crypto.py
! git grep -n 'tag = "v0.7.0"' -- ':!.goal-ledger'
test "$(grep -c 'tag = "v0.8.0"' Cargo.toml)" -eq 2
```

## Escalate when
- `git apply` fails, or the build or a test fails after applying the patch → stop, set Status: needs-human — reason: the command and its full error output.
- `cargo update -p rusty-conduit-engine` changes packages other than the engine → stop, set Status: needs-human — reason: the `git diff Cargo.lock` summary.
- A doc text to replace is not found exactly once → stop, set Status: needs-human — reason: the file and text.

## Log
- sub-task 1 done: applied /tmp/rce-v080-consumer-patches/rusty-conduit.patch (git apply exit 0); git status --short lists src/config.rs and src/lib.rs as modified
- sub-task 2 done: Cargo.toml tags v0.7.0 → v0.8.0 on both rusty-conduit-engine lines; grep -c 'tag = "v0.8.0"' = 2, grep -c 'v0.7.0' = 0
- sub-task 3 done: cargo update -p rusty-conduit-engine removed v0.7.0, added v0.8.0; git diff Cargo.lock changes only the engine package entry (version + source)
- sub-task 4 done: DOX.md line 220 `(tag `v0.7.0`)` → `(tag `v0.8.0`)`; grep -cF 'v0.8.0' DOX.md = 1, old v0.7.0 = 0
- sub-task 5 done: DOX.md line 253 clap flags description replaced; grep -cF 'shared_cli_flags!' DOX.md = 1, old text = 0
- sub-task 6 (Verify) run: cargo fmt --check -> exit 0; cargo clippy --all-targets --locked -- -D warnings -> exit 0 (no warnings); cargo test --locked -> 98 passed, 0 failed (exit 0); python3 scripts/check-pure-rust-crypto.py -> PURE_RUST_CRYPTO_OK (exit 0); test "$(grep -c 'tag = "v0.8.0"' Cargo.toml)" -eq 2 -> V080_EQ2_OK (exit 0). The `! git grep -n 'tag = "v0.7.0"'` check does NOT exit 0: git grep matches only .goal-ledger/phase-0001.md (its line 19 sub-task text and line 31 Verify block contain the literal string); excluding .goal-ledger there are zero matches, so no source/config/doc file references v0.7.0. Escalated (see below) — this is a self-referential ledger artifact, not a migration defect.
- planner answer 2026-11-29: the escalation was correct — the Verify grep matched the ledger's own text (plan defect). Verify now excludes `.goal-ledger` (`-- ':!.goal-ledger'`); planner re-ran every Verify command and closed the phase

## Evidence
- `git apply /tmp/rce-v080-consumer-patches/rusty-conduit.patch` → exit 0
- `git status --short` → ` M src/config.rs` and ` M src/lib.rs` (patch files modified)
- `grep -c 'tag = "v0.8.0"' Cargo.toml` → 2 ; `grep -c 'v0.7.0' Cargo.toml` → 0
- `cargo update -p rusty-conduit-engine` → Removing rusty-conduit-engine v0.7.0 ... Adding rusty-conduit-engine v0.8.0 (exit 0)
- `grep -A2 'name = "rusty-conduit-engine"' Cargo.lock | grep -q 'version = "0.8.0"'` → VERSION_0.8.0_OK
- `git diff Cargo.lock` → only `rusty-conduit-engine` package entry changed (version 0.7.0→0.8.0, source tag v0.7.0→v0.8.0)
- `grep -cF 'v0.8.0' DOX.md` → 1 ; `grep -cF 'v0.7.0' DOX.md` → 0 (old text gone)
- `grep -cF 'shared_cli_flags!' DOX.md` → 1 ; old clap-flags text = 0
- planner: cargo fmt --check; cargo clippy --all-targets --locked -- -D warnings → clean; cargo test --locked → 98 passed, 0 failed; PURE_RUST_CRYPTO_OK; ! git grep 'tag = "v0.7.0"' -- ':!.goal-ledger' → no match; 2 v0.8.0 pins; Cargo.lock diff = engine entry only (v0.7.0#e7a3ad1 → v0.8.0#702643d)
