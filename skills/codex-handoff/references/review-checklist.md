# Commander review checklist

Do this after every `run` / `resume`, before committing. While you review, don't edit Codex's block. The only exception is a one- or two-line obvious typo.

1. **Read the report, then do targeted local verification (NO full-repo test suite locally).**
   - **Do NOT run the entire repository's full test suite locally** (e.g. full `pytest tests` across untouched modules) unless the user explicitly asks; full-repo regression belongs to CI after pushing / opening the PR/MR.
   - Rerun only the targeted tests directly tied to this block (changed-module tests, boundary checks, lint / typecheck, `git diff --check`) with timeouts.
   - Run what the sandbox could not: HTTP / port-binding API tests, browser tests, network-dependent checks.
   - For UI blocks, check the project's viewports in the browser (e.g. desktop / mobile, light & dark) and make sure no core field is truncated.
2. **Isolation.** When runtime / data / config files are involved, verify they stay unchanged before and after targeted tests and no stray files appear.
3. **Read the diff & audit new risk surfaces.**
   - `git status --short` and `git diff --stat` first, then read critical hunks line by line.
   - Verify pre-existing dirty/untracked files recorded in the handoff baseline were preserved untouched, and separate them from Codex's changes.
   - Verify security/safety red lines, auth / permissions / money / trading / write / delete paths, and confirm Codex did **not** silently weaken, skip, or delete existing test assertions.
   - Inventory every **newly added or modified state field, lock/gate, queue, backoff, cache, clock comparison, or schema column**, and check:
     - **Failure branches**: timeout, 429 / rate limit, 5xx, partial success, invalid response. State must stay conservative (no double spend, nothing left untracked, no silent zero).
     - **Blast radius**: does a new lock/backoff block healthy sibling operations or starve other members/entities via shared queues?
     - **Clock & cache purity**: are remote timestamps kept separate from local lifecycle/grace clocks? Can transient lag samples poison a durable fallback cache?
4. **Check scope and deviations.**
   - Were the stop conditions and file-length caps respected?
   - Did any change land outside Scope, or in files marked "do not touch"?
   - Is each deviation and unverified item acceptable? Watch especially for tests weakened to get around the sandbox.
5. **Grade findings & apply the closure cutoff.**
   - **P0**: blocks merge. Wrong behaviour, data/auth/money risk, mis-closing live state, unprotected exposure, a broken safety check, a test weakened to pass.
   - **P1**: must fix before commit. A real bug on a less critical path, cross-entity starvation, a missing test for a changed failure branch, a scope violation.
   - **P2**: suggestion. Style, naming, minor simplification, or low-impact telemetry edge case. Record it, don't loop on it.
   - **Known-limit cutoff**: only P0 / P1 go into the fix file. Multi-fault edge combinations with bounded, recoverable degradation should be escalated as "fix vs. log as known limit" instead of looping automatically.
6. **Second opinion (read-only cross-review).** Mandatory for risky changes (auth, data writes, deletion, money/trading, and read-only views driving critical/risk decisions) and useful as a default cross-check.
   - Run `codex-task.sh review --uncommitted --focus "..."` (enforced read-only), then triage its findings with the same grades. Safe to run before `resume` (resume follows the handoff's bound thread).
   - Build `--focus` from the risk surfaces inventoried in Step 3 using **neutral engineering phrasing** (e.g. "state transitions, lock scoping, fallback caching, retry weight limits" — avoid exploit/security-attack phrasing that can trip automated content filters).
7. **Fix loop, patch-stacking guard & closure.**
   - Run `codex-task.sh resume --brief fix.md --append-to handoff.md`, then return to step 1.
   - **Hard cap of 2 fix rounds**: if it still fails after 2 rounds, or Codex hits a stop condition, stop and bring it to the user.
   - **Patch-stacking reset**: if a fix round shows that a mechanism introduced in an earlier round needs structural rework (e.g. relocating a lock twice or patching around drifted assumptions), stop and consider redesigning or starting a fresh `run` thread with consolidated invariants instead of stacking patches on a long `resume` thread.
   - **Small final convergence**: after a user-approved, surgical final fix (e.g. <15 lines with direct regression tests), verify locally and close out rather than starting another open-ended review cycle.
8. **Close out.**
   - Follow the project's `AGENTS.md` commit policy: if the repo requires explicit user approval before committing (or when unsure), present the review summary and wait for user confirmation instead of auto-committing.
   - When committing: one block per commit, with a conventional prefix. Refactors go in a separate `refactor:` commit. Update the changelog if the project keeps one.
   - For public repos, scan the outgoing diff for secrets, hostnames, emails and wallet addresses before pushing.
   - Update the plan of record: a one-line outcome plus the commit hash (when committed). Add issue-log entries from Codex's "Issue candidates", and log tech debt from its "Out-of-scope findings".
   - Append to the handoff file: `Review outcome: P0 n / P1 n / P2 n · fix rounds n · cause commander-context | codex-execution | sandbox | spec-change` (one cause per finding). After about ten handoffs these lines show which side the rework comes from.
9. **Deploy.** Only committed versions, and only on the user's word. Record the commit hash in the deploy log.
