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
5. **Grade findings & filter low-ROI P2s.**
   - **P0**: blocks merge (wrong core behaviour, data/auth/money risk, unprotected exposure, broken safety check, weakened test).
   - **P1**: must fix before commit (real bug on secondary path, cross-entity starvation, missing test on changed failure branch, scope violation).
   - **P2**: suggestion / minor edge case. **Never auto-loop on P2**; explicitly weigh benefit vs. risk of introducing new bugs/complexity, and recommend leaving high-coupling rare-edge P2s unfixed.
   - **External CR lists**: always verify every pasted P0/P1/P2 against live source first (drop false positives / retired paths), separate structural root causes from single-point fixes, and present a triage table before dispatching Codex unless the user already authorized immediate fixes.
6. **Second opinion (enforced read-only cross-review).** Mandatory for risky changes (auth, writes/deletes, money/trading, critical read-only summaries) and recommended by default.
   - Run `codex-task.sh review --uncommitted --focus "..."` (or `--base <base-sha>` for clean-room branch audits). Build `--focus` from Step 3 risk surfaces using **neutral engineering phrasing**.
7. **Fix loop, root-cause gate & closure.**
   - Dispatch `codex-task.sh resume --brief fix.md --append-to handoff.md`, then return to Step 1.
   - **Hard cap of 2 fix rounds**: escalate to user if still failing or on any stop condition.
   - **Root-cause vs. patch-stacking reset**: before round 2 (or whenever similar small bugs keep resurfacing), judge whether the underlying mechanism is flawed. If so, stop patching on a drifted `resume` thread — escalate for redesign or start a fresh `run` thread with consolidated invariants.
   - **Small final convergence**: after a user-approved surgical final fix (<15 lines with direct regression tests), verify locally and close out.
8. **Close out.**
   - Follow `AGENTS.md` commit policy (wait for explicit user confirmation before committing/pushing/creating MR unless already authorized). One block per commit; refactors in a separate commit.
   - **Plain-language delivery summary**: always include a concise plain-language summary (before → after user/system impact + any required UI/config/ops follow-up) suitable for pasting into the MR description.
   - For public repos, scan outgoing diff for secrets, hostnames, emails, or wallet addresses.
   - Update plan of record (outcome + commit SHA), record issue candidates & tech debt, and append to the handoff file:
     `Review outcome: P0 n / P1 n / P2 n · fix rounds n · cause commander-context | codex-execution | sandbox | spec-change`
   - After creating/updating an MR, return the link and stop — **do not start background CI polling/monitoring** unless the user explicitly asks.
9. **Deploy.** Committed versions only, on explicit user word; record commit hash in deploy log.
