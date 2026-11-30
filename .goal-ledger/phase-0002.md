# phase-0002 — Document the shared workflows in DOX.md

- Status: done
- Owner: executor
- Depends on: phase-0001
- Goal: Add the note that CI and release are shared and pinned to one engine SHA in all three CLIs to `DOX.md`, exactly as the planner pre-verified it.
- Done when: `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` exits 0.
- Pattern to follow: none (the patch is the whole change)

## Context
- Apply only the `DOX.md` part of `/tmp/f12-patches/rc-f12.patch` (phase-0001 applied the workflow part). It adds one paragraph starting `CI and release are shared:` just above `## User Preferences`.
- `087a466e00410d0ffd23a51a8bd2446825d4f6ea` is the planner's scratch commit; it is in this repository's object database (the scratch worktree shares it), so `git diff <that sha>` works here.
- Project root: `/Users/j.baking/Workspace/rusty-conduit-series/rusty-conduit`. Your shell may start in the parent folder `rusty-conduit-series`, which has its own completed ledger that you must ignore. Start EVERY shell command with `cd /Users/j.baking/Workspace/rusty-conduit-series/rusty-conduit && `.
- Never amend a commit. Append new lines at the END of each `## Log`.

## Scope
- In: `DOX.md`
- Out: `.github/` (done in phase-0001), `src/`, `tests/`, `docs/`, and every other file

## Sub-tasks
1. [done] Run `git apply --include=DOX.md /tmp/f12-patches/rc-f12.patch` — done when: it exits 0 and `git status --porcelain` lists exactly ` M DOX.md` (plus `.goal-ledger/` files).
2. [done] Run `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` — done when: it exits 0 with no output.

## Verify
```sh
git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github
grep -c "CI and release are shared:" DOX.md | grep -qx 1
```

## Escalate when
- `git apply` fails or reports a conflict → stop, set Status: needs-human — reason: the exact `git apply` output. Do not edit the files by hand.
- The diff against the scratch commit is not empty → stop, set Status: needs-human — reason: the diff output.

## Log
- (append-only, one line per event)
- 2026-11-30: applied the DOX.md part of /tmp/f12-patches/rc-f12.patch via `git apply --include=DOX.md`; exit 0; `git status --porcelain` lists exactly ` M DOX.md` (plus `.goal-ledger/` files).
- 2026-11-30: `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` → exit 0, no output (matches scratch commit exactly).
- 2026-11-30: Verify block: `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` → exit 0; `grep -c "CI and release are shared:" DOX.md | grep -qx 1` → exit 0 (count is 1). Phase-0002 complete.
- 2026-11-30: Verify block: `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` → exit 0; `grep -c "CI and release are shared:" DOX.md | grep -qx 1` → exit 0 (count is 1). Phase-0002 complete.

## Evidence
- (append-only: command → observed result)
- `git apply --include=DOX.md /tmp/f12-patches/rc-f12.patch` → exit 0; `git status --porcelain` → ` M DOX.md` (plus `.goal-ledger/` files).
- `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` → exit 0, no output.
- Verify block: `git diff --exit-code 087a466e00410d0ffd23a51a8bd2446825d4f6ea -- DOX.md .github` → exit 0; `grep -c "CI and release are shared:" DOX.md | grep -qx 1` → exit 0 (count is 1).
