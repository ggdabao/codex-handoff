# Handoff file template

A handoff file is the **work order for one block** of an already-approved plan. It is not a second plan.
- Reference the plan of record (e.g. `docs/plan.md` M3, or an Issue / PR) instead of restating goals.
- Add only what the plan lacks: block scope, touched contracts, invariants, files not to touch, stop conditions, hard limits, runnable acceptance commands and the report format.

Create one with `codex-task.sh new --cwd <repo> --slug <name> --plan-ref <M3-2>` (extracts the first fenced `markdown` block below and stores it outside the repo). Write in the user's language.

```markdown
# Handoff: <block title>

Plan ref: <PLAN_REF>   ·   Repo: <REPO>

## Scope (this block only)
- Do: … (state outcomes and constraints; avoid over-prescribing internal concurrency/wiring unless required)
- Key files / functions: …
- Existing contracts touched: … (each reused constant / enum / aggregator / payload field → writers & consumers, reuse or new, compatibility requirement if any)

## Invariants & Contracts (keep applicable sections, delete the rest)
State / auth / data writes / concurrency / quota / clock:
- Global invariants: … (e.g. monotonic ordering, clock-domain separation, cross-member/cross-entity isolation)
- Failure & retry matrix: … (expected behavior on 4xx/5xx/timeout/quota-exhaustion, fail-fast order, retry headroom)
Read-only aggregation:
- Definitions & honesty: … (which states count; unknown → null or "partial", never silent 0; existing reducers must match)
UI:
- Point to project viewport / copy / no-truncation conventions; commander verifies in browser.

## Non-goals / do not touch
- Out of scope: … (other modules, unrelated refactors)
- Do not edit: AGENTS.md, docs/plan*.md, docs/issues*.md (commander maintains them)
- Pre-existing working-tree changes (preserve untouched; never revert or mix): <DIRTY_FILES>
  (Fresh-thread reset: keep only the user's original baseline here; move Codex's own earlier edits to Scope as rewritable)

## Stop conditions
Stop and report instead of expanding scope if:
- a clean root-cause fix needs files or architecture outside Scope;
- the plan is ambiguous or contradicts real code;
- acceptance cannot pass without weakening a test or safety check;
- correctness or state honesty conflicts with speed/request-count/brevity (correctness wins; never degrade silently);
- a boundary-case expectation contradicts what real code/data produce.

## Hard limits
- Root-cause first: fix structural causes cleanly within Scope instead of layering conditional workarounds or special-case patches to force green tests; if a clean root-cause fix exceeds Scope, hit Stop conditions.
- No unnecessary legacy shims: do not invent backward-compatibility branches or keep dead/retired paths unless Scope explicitly requires them.
- No deploy / ssh / real orders or payments / private or production API calls; do not read or modify .env, secrets/, keys/, real configs; do not run git write commands.
- Hermetic tests only: temp dirs for DB/logs/caches/state, stubbed HTTP; keep touched files within repo line limits (create a focused test file if near cap).
- Sandbox-blocked checks (ports, network, .git) → list under "Unverified"; never rewrite or weaken tests to bypass the sandbox.

## Acceptance
Codex runs (repo root; targeted to this block only — do NOT run the full repo test suite):
    <lint / typecheck>                              # expect: clean
    <targeted offline unit tests for this block>    # expect: no FAIL

Must-prove boundary cases (encode as offline assertions; mark guessed values as *assumed*):
- <adversarial scenario 1 — e.g. clock skew, partial failure, permission boundary, retry under quota>
- <adversarial scenario 2>

Commander runs locally (do NOT attempt in sandbox; list under "Unverified"; full-repo regression belongs to CI):
    <targeted block re-verification + git diff --check>
    <sandbox-blocked checks: HTTP / port-listening API tests, browser tests, builds>

## Report format
1. Changed files (with line counts if the repo enforces caps)
2. Deviations from this handoff, with reasons
3. Unverified items
4. Issue candidates (non-trivial bugs found or fixed; commander records them)
5. Out-of-scope findings / tech debt (not fixed; commander decides)
6. Full output of the acceptance commands
Do not end the report with a question.
```

## Fix round (for `resume`)

Keep fix rounds short (the bound Codex thread already has context). Before dispatching a fix round, verify every P0/P1 against live source (never auto-loop on low-ROI or extreme-edge P2s) and confirm each item is a real root-cause fix rather than stacking patches on a broken mechanism.

If any fix **introduces or alters a lock, queue, backoff, cache, state transition, or schema column**, include the 3-line **Coupling check**:

```markdown
Fix round <n> — verified P0/P1 findings to fix (stay within Scope; fix root causes & invariants cleanly, do NOT stack conditional special-case patches; hit Stop conditions if a clean root-cause fix would escalate lock/state complexity or exceed Scope):
1. [P0] <file:line> — <what is wrong> → <expected behaviour + regression assertion>
2. [P1] …

Coupling check (include whenever adding/changing a lock, backoff, queue, cache, state field, or schema):
- Scope & release: gate only the failing I/O, release as soon as it settles, never block healthy sibling reads.
- Cross-entity & scheduler: ensure cooldown/backoff does not starve other entities or leave stale global queue tickets.
- Cache safety: never persist unconfirmed/lagging samples that could poison fallback paths during a later outage.

Re-run the targeted acceptance commands and report in the same format. Do not end with a question.
```

## Fresh-thread reset (new `run`, user-confirmed)

Use only after a circuit breaker in `review-checklist.md` Step 7 fired and the user confirmed the reset (at most once per block; the round counter carries over).

1. Create a new handoff with `codex-task.sh new` (new slug, e.g. `<slug>-reset`) so the new thread binding does not overwrite the old one.
2. Fix the baseline that `new` captured: `<DIRTY_FILES>` now also lists Codex's edits from the failed rounds. Keep only the user's original baseline (copy it from the old handoff) under *Pre-existing working-tree changes*; list Codex's earlier edits under **Scope** as "may rewrite or revert within this block".
3. Add a short **Lessons from failed rounds** section to Scope: the invariants that kept breaking, the patch approaches that failed, and the root-cause direction to take instead.
4. Dispatch with `codex-task.sh run`; never `resume` the drifted thread.
