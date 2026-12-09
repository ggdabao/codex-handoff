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

Keep fix rounds short (the bound Codex thread already has context). Before dispatching a fix round, confirm each item is a real root-cause fix rather than stacking patches on a broken mechanism.

If any fix **introduces or alters a lock, queue, backoff, cache, state transition, or schema column**, include the 3-line **Coupling check**:

```markdown
Fix round <n> — findings to fix (stay within Scope; prefer clean structural root-cause fixes over conditional patch-stacking):
1. [P0] <file:line> — <what is wrong> → <expected behaviour + regression assertion>
2. [P1] …

Coupling check (include whenever adding/changing a lock, backoff, queue, cache, state field, or schema):
- Scope & release: gate only the failing I/O, release as soon as it settles, never block healthy sibling reads.
- Cross-entity & scheduler: ensure cooldown/backoff does not starve other entities or leave stale global queue tickets.
- Cache safety: never persist unconfirmed/lagging samples that could poison fallback paths during a later outage.

Re-run the targeted acceptance commands and report in the same format. Do not end with a question.
```
