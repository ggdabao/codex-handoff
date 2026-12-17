# Commander review checklist

Run after every `run` / `resume` before committing. Never edit Codex's block during review (except a 1–2 line obvious typo).

1. **Targeted local verification only (full-repo regression belongs to CI).**
   - Rerun only lint / typecheck, `git diff --check`, tests directly tied to this block (including conflict/CI fixes), and sandbox-blocked checks (HTTP / port-binding API tests, browser checks, builds) with timeouts. Never run the entire repo's full test suite locally unless the user explicitly asks.
   - For UI blocks, verify target viewports (desktop/mobile, light/dark) and confirm no core label/field is truncated.
2. **Isolation.** Verify runtime/data/config files remain untouched before and after targeted tests and no stray files appear.
3. **Diff audit & risk-surface inventory.**
   - Check `git status --short` and `git diff --stat` first, then read critical hunks line by line.
   - Verify pre-existing dirty/untracked baseline files stayed untouched and separate from Codex's changes.
   - Check security/auth/permission/money/write/delete red lines, and confirm Codex did **not** silently weaken, skip, or delete existing assertions.
   - Inventory every **new or modified state field, lock/gate, queue, backoff, cache, clock comparison, or schema column**, checking:
     - **Failure branches**: timeout, 429, 5xx, partial success, invalid response → conservative state (no double spend, no leaked tracking, no silent zero).
     - **Blast radius**: new lock/backoff must not block healthy sibling ops or starve other entities via shared queues.
     - **Clock & cache purity**: separate remote timestamps from local monotonic lifecycle clocks; transient lag samples must not poison durable fallback caches.
   - Check for **unwanted legacy compatibility bloat** or **patch-stacking** on a flawed mechanism.
4. **Scope & deviations.** Confirm stop conditions and file-length caps were respected, no out-of-scope / forbidden files changed, and no test was weakened to bypass the sandbox.
5. **Verify & grade findings, prevent severity inflation, filter low-ROI P2s.**
   - **Always verify against live source first** (both external CR lists and read-only `$S review` outputs): drop false positives, already-fixed items, and multi-fault hypothetical edges inflated into "P1".
   - **P0**: blocks merge (wrong core behaviour, data/auth/money risk, unprotected exposure, broken safety check, weakened test).
   - **P1**: must fix before commit (real bug on secondary path, cross-entity starvation, missing test on changed failure branch, scope violation).
   - **P2**: suggestion / minor edge case. **Never auto-loop on P2**; explicitly weigh benefit vs. risk of introducing new bugs/complexity, and leave high-coupling or rare extreme-edge P2s unfixed (only piggyback a 1–2 line zero-coupling high-ROI P2 when already dispatching a P0/P1 fix). **User override**: a P2 the user explicitly asks to fix is treated as a normal fix item.
   - **External CR lists**: separate structural root causes from single-point fixes, and present a triage table before dispatching Codex unless the user already authorized immediate fixes.
6. **Second opinion (enforced read-only cross-review).** Mandatory for risky changes (auth, writes/deletes, money/trading, critical read-only summaries) and recommended by default.
   - Run `codex-task.sh review --uncommitted --focus "..."` (or `--base <base-sha>` for clean-room branch audits). Build `--focus` from Step 3 risk surfaces using **neutral engineering phrasing**.
   - **Once per block by default.** Verified new P0/P1 from cross-review feed into Step 7 (same round budget and breakers). After they are fixed, the commander closes them with targeted re-verification; do **not** re-run `review` unless the fix touched a new high-risk surface. Never re-open the loop for P2s or extreme hypothetical edges.
7. **Fix loop, convergence gate & closure.**
   - Dispatch `codex-task.sh resume --brief fix.md --append-to handoff.md` (explicitly requiring root-cause fixes over conditional patches), then return to Step 1.
   - **Round definition**: one round = one `resume` (or one reset `run`) + the commander's re-review. Rounds are counted cumulatively per block; a Fresh-thread reset does **not** reset the counter. Hard cap: **4 rounds**.
   - **Classify every verified P0/P1 in each re-review** as one of:
     - *carried* — a fix-list item from the previous round that is still open;
     - *regression* — newly broken by the previous round's fix;
     - *discovered* — pre-existing, newly surfaced by deeper review (e.g. cross-review). Not a sign of divergence, but it still consumes the round budget.
   - **Continue automatically** only when every item on the previous fix list is closed and there is no *regression*.
   - **Circuit breakers** (stop resuming the current thread and escalate to the user with options; recommended option is usually a Fresh-thread reset):
     - the same item stays *carried* for 2 consecutive rounds;
     - any P0/P1 *regression*;
     - the same module produces the same class of bug in 2 consecutive rounds (patch-stacking / assumption drift).
   - **Clean convergence**: verified P0=0 and P1=0 (only P2 / extreme multi-fault edges remain) → move on immediately (Step 6 if not yet run, else Step 8); never add a speculative `review` just to confirm zero.
   - **Cap reached** (4 rounds without zero P0/P1) or any stop condition → halt and escalate to the user with options.
   - **Fresh-thread reset** (user-confirmed only; at most once per block): consolidate invariants and the lessons from failed rounds into a new handoff and start a clean `$S run`. Follow the reset rules in `brief-template.md` so Codex's earlier edits are rewritable scope rather than protected baseline.
   - **Small final convergence**: a user-approved surgical final fix (<15 lines, with direct regression tests) may be applied by the commander directly; verify locally and close out.
8. **Close out.**
   - Follow `AGENTS.md` commit policy (wait for explicit user confirmation before committing/pushing/creating MR unless already authorized). One block per commit; refactors in a separate commit.
   - **Plain-language delivery summary**: always include a concise plain-language summary (before → after user/system impact + any required UI/config/ops follow-up) suitable for pasting into the MR description.
   - For public repos, scan outgoing diff for secrets, hostnames, emails, or wallet addresses.
   - Update plan of record (outcome + commit SHA), record issue candidates & tech debt, and append to the handoff file:
     `Review outcome: P0 n / P1 n / P2 n · fix rounds n · resets n · P0/P1 trajectory a→b→0 · cause commander-context | codex-execution | sandbox | spec-change`
   - After creating/updating an MR, return the link and stop — **do not start background CI polling/monitoring** unless the user explicitly asks.
9. **Deploy.** Committed versions only, on explicit user word; record commit hash in deploy log.
