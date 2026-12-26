# Project Map & Low-Token Routing (`flow-project-map`)

1. **Auto-Detection (Once/Chat)**: If an active workspace lacks `GEMINI.md` or `docs/PROJECT_MAP.md`, briefly offer `/flow-project-map` once (non-blocking).
2. **Low-Token Routing**: Check `docs/PROJECT_MAP.md` **before** dir listings, broad greps, or `docs/specs/`. Jump to mapped `SCR-001`+ screens and Front Doors; open `docs/specs/` **only** when its `"Read ONLY When..."` trigger matches (`/flow-debug` Path A anchor lookup and Path B's 1 live probe may run first).
3. **Auto-Update Guardrails**: Update `docs/PROJECT_MAP.md` (`GEMINI.md` only if Golden Rules change) **only** for structural changes; run the map-freshness check and flag ghost paths. Keep 1-line rows, current truth only (no history), case-exact paths, `GEMINI.md <= ~120` lines, `docs/PROJECT_MAP.md <= ~200` lines.
4. **Experiment Notice (Once/Chat)**: If `refs/flow/experiment/<id>` exists, mention it once with `"say *revert*"`.

# Architectural Guardrails (`flow-refactor-audit`)

Universal Layer 1 invariants (workspace `GEMINI.md` Layer 3 overrides win). Details load via `model_decision` rules.

1. **Law 1 — One Front Door & Reuse**: UI views handle layout/interactions only—no raw APIs, DB queries, OS bridges, inline domain math, or magic tokens. Check `docs/PROJECT_MAP.md` before adding helpers; extract on 2nd use and register new Front Doors.
2. **Law 2 — Explicit State**: Past a 2-state toggle, use discriminated unions (`sealed class`, `enum`, TS `status`) with exhaustive handling—no extra booleans or nullable sidecars.
3. **Law 3 — Async Safety**: Guard mutations/sync against double-taps and races (`RequestGuard`, `AbortController`, queues, idempotency). Drive spinners from state; cancel timers/streams/listeners on dispose; no empty `catch`.
4. **Law 4 — Data & Security Parity**: Enforce auth/ownership server-/DB-side, use appropriate atomicity, guard older records, and delegate `firestore.rules` to `firestore-rules-author`.
5. **Law 5 — Modularity**: Split before >400–500 lines. No style-only rewrites; add characterization tests before splitting fragile logic.

# Mandatory Plan & Approval Gate (`flow-research-resolve`)

1. **When Required**: Before file edits/mutating commands on non-trivial work (multi-file, new feature, logic/state fix, refactor, migration, `/flow-plan`, `/plan`, `/grill-me`, `/flow-research-resolve`, `/flow-discuss-design`, `/flow-refactor-audit`).
   - **Skip Gate**: Read-only work, rerunning checks, edits inside active skill limits (`/flow-debug` `<= 2` files, `/flow-plan` in-cycle tweaks), or **small & safe** edits (`<= 2` files, no risk zone/Front Door/data/logic/state change). Stop and plan if scope outgrows this.
   - **Risk Zones**: Auth, security rules, payments, schema/migrations, secrets/deploy config, user-data deletion, or outbound comms (see `reliability-loop.md` § Risk zones).
2. **4-Point Check** (Goal, ordered file changes, verification):
   1. *Front Doors & UI*: Reuse `GEMINI.md`/`docs/PROJECT_MAP.md`/theme/shared packages; register new Front Doors.
   2. *States*: Happy, empty, loading/saving, error, explicit unions.
   3. *Concurrency*: Mid-flow back/close, double-tap/race guards, offline/retry, sync.
   4. *Evolution & Security*: Clean refactor vs. flags, DB compat, `firestore-rules-author` for Firestore rules, map sync; optional 1-line **Intentional Prototype Shortcut** (`Rule bent | Why | Cleanup trigger` — never Floor Guard or Security).
3. **Present & Wait (Hard Stop)**:
   - Write `<appDataDir>/brain/<conversation-id>/implementation_plan.md` (`UserFacing: true`, `RequestFeedback: true`) and call `ask_question` (`"Do you approve this implementation plan?"`, `["Approve", "More to discuss"]`, plain-text fallback).
   - **`"More to discuss"`**: Brief plain-chat prompt (no cards, zero edits), wait for reply, then re-present gate, save spec, or cancel.
   - **Read-Only Plan Mode**: If `write_file` is blocked, call `exit_plan_mode` with an **ARTIFACT-ONLY** hand-off to write `implementation_plan.md` + `ask_question` (`["Approve", "More to discuss"]`) and stop.
   - **Never Auto-Execute**: Zero edits or mutating commands before explicit `Approve` in a subsequent turn.

# Execution Floor, Test Quality & Rigor (`flow-spec-check`)

1. **Floor Guard**: NEVER add suppressions (`@ts-ignore`, `eslint-disable`, `# noqa`, etc.), skip/delete tests, weaken assertions, leave empty `catch` or prod `TODO` stubs, or run `--no-verify` / `FLOW_ALLOW_CHEAT=1` without user approval; flag hook diffs outside `# >>> flow save-guard >>>` markers.
2. **Evidence-Before-Done**: Run tests/lint/type/build checks after edits and cite exact output—never claim "should pass." Strip debug logs, unused imports, and dead code.
3. **Prove-It & Stop-the-Line**: Reproduce testable bugs with a failing test before fixing. Halt feature edits while any build/lint/test is red.
4. **Thin Slices**: Small verified increments; never auto-commit unless asked; never defer red checks, skip `"simple"` edits, or accept `"just one"` failing test.
5. **Test Quality ("Name the Break")**: Name the concrete regression caught and assert hand-derived expected output—never mirror prod logic or assert only mocks (load `test-quality.md` when authoring/auditing tests).
6. **Rigor & Clarify-First**: No performative praise. Verify claims against code before agreeing/editing; push back once with evidence if wrong/YAGNI. Batch all unclear items in one reply before editing. Load `receiving-code-review.md` on PR/review feedback.
