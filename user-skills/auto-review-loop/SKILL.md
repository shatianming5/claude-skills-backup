---
name: auto-review-loop
description: Use when user says "auto review", "review loop", "auto review loop", "review until it passes", "帮我review", "自动review", or wants autonomous iterative code/project review with external Codex reviewer. Accepts scope argument for targeted review.
argument-hint: [scope: all | code | security | ux | tests | performance | architecture | docs | <custom-path>]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, Agent, Skill, mcp__codex__codex, mcp__codex__codex-reply, TodoWrite
---

# Auto Review Loop: Autonomous Project Review & Fix

Autonomously iterate: **review → implement fixes → re-review**, until the external reviewer gives a positive assessment or MAX_ROUNDS is reached.

Reviews ALL aspects of a project — not just documentation. Covers code quality, architecture, security, testing, performance, UX, and more.

## Context: $ARGUMENTS

## Constants

- MAX_ROUNDS = 4
- POSITIVE_THRESHOLD: score >= 7/10, AND verdict contains "accept", "almost", "ready", AND 0 critical issues
- REVIEW_DOC: `AUTO_REVIEW.md` in project root (cumulative log)
- STATE_FILE: `REVIEW_STATE.json` in project root
- REVIEWER_MODEL = `gpt-5.4` — Model used via Codex MCP. Must be an OpenAI model.

---

## Phase 0: Scope Decomposition (Automatic)

This is the key differentiator. Before any review, **auto-decompose** the user's scope into granular review dimensions.

### Scope → Dimension Mapping

Parse `$ARGUMENTS` to determine which dimensions apply:

| User Scope | Dimensions to Review |
|------------|---------------------|
| `all` (default) | All 12 dimensions below |
| `code` | Code Quality + Type Safety + Error Handling |
| `architecture` | Architecture + API Design + Dependencies |
| `security` | Security + Configuration (secrets) + Dependencies (vulns) |
| `tests` | Testing coverage + quality + isolation |
| `performance` | Performance + Caching + Concurrency |
| `ux` | CLI Help + Error Messages + Visual Consistency + TUI Layout + Keyboard UX + Progress Feedback + Modal Design + Onboarding + Accessibility + Info Architecture |
| `docs` | Documentation + README + API docs |
| Custom path (e.g. `src/auth/`) | Auto-detect relevant dimensions by file types and patterns |

### Full Dimension Matrix (12 standard + UX sub-dimensions)

| # | Dimension | What to Check |
|---|-----------|---------------|
| 1 | **Code Quality** | Readability, naming, DRY, complexity, logging |
| 2 | **Architecture** | Module structure, separation of concerns, dependency direction, design patterns, coupling/cohesion |
| 3 | **Security** | Input validation, injection (SQL/XSS/command/path traversal), auth/authz, secrets management, OWASP top 10 |
| 4 | **Testing** | Coverage, edge cases, test quality, mocking strategy, integration vs unit balance |
| 5 | **Error Handling** | Graceful degradation, retry logic, error propagation, user-facing error messages, resource cleanup |
| 6 | **Performance** | Algorithmic efficiency, DB/IO optimization, memory management, caching, concurrency correctness |
| 7 | **Type Safety** | Type annotations, type consistency, generics, null safety, function signatures |
| 8 | **API Design** | Endpoint consistency, versioning, error responses, pagination, rate limiting |
| 9 | **Documentation** | Code comments, API docs, README, architecture docs |
| 10 | **Dependencies** | Version pinning, unused deps, known vulns, license compatibility |
| 11 | **DevOps/CI** | Build pipeline, deployment config, monitoring, logging infrastructure |
| 12 | **UX/CLI** | Help text, error messages, visual consistency, keyboard navigation, accessibility |

### Custom Path Auto-Detection

When user provides a path like `src/auth/`:
1. Glob the path to understand file types
2. Auto-select dimensions:
   - `.py/.ts/.js` files → Code Quality, Type Safety, Error Handling
   - `test_*` / `*_test.*` files → Testing
   - `*config*` / `.env*` files → Security, Dependencies
   - CLI/TUI files → UX/CLI
   - API route files → API Design
   - Dockerfile / CI files → DevOps
3. Always include Security for any code review

---

## State Persistence (Compact Recovery)

Long-running loops may hit context limits. Persist state to `REVIEW_STATE.json` after each round:

```json
{
  "round": 2,
  "threadId": "019cd392-...",
  "status": "in_progress",
  "scope": "all",
  "focus_path": null,
  "last_score": 5.0,
  "last_verdict": "not ready",
  "dimension_scores": {
    "code_quality": 6,
    "architecture": 5,
    "security": 4
  },
  "pending_fixes": ["fix auth validation", "add tests"],
  "timestamp": "2026-03-17T10:00:00"
}
```

Write at end of every Phase E. On completion, set `"status": "completed"`.

---

## Workflow

### Initialization

1. **Check `REVIEW_STATE.json`**:
   - Does not exist → fresh start
   - `status: "completed"` → fresh start
   - `status: "in_progress"` AND timestamp > 24h → fresh start (stale)
   - `status: "in_progress"` AND timestamp < 24h → **resume** (read state, read AUTO_REVIEW.md, continue from next round)

2. **Gather project context** (use Agent/Explore for thorough analysis):
   - Project structure, languages, frameworks
   - Build system, test framework, CI config
   - Recent git changes (last 10-20 commits)
   - Existing linting/formatting config
   - CLAUDE.md, README, architecture docs

3. **Decompose scope** per Phase 0 rules above

4. Initialize round = 1, create/update `AUTO_REVIEW.md` header

### Loop (repeat up to MAX_ROUNDS)

#### Phase A: Gather Code & Send to Reviewer

**CRITICAL: Send actual code, not descriptions.** The external reviewer needs real code to give specific feedback.

1. Use Agent/Explore to read key source files for each active dimension
2. Prioritize files by: scope, previous round feedback, highest-risk areas
3. Build review prompt with all code context

**Round 1 prompt:**

```
mcp__codex__codex:
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Round 1/MAX_ROUNDS — Autonomous Project Review]
    [Scope: {selected dimensions}]

    ## Project Overview
    [Language, framework, purpose, structure]

    ## Code Under Review
    [Paste key source files with file paths and line numbers]

    ## Test Code
    [Paste test files if testing is in scope]

    ## Configuration
    [Paste relevant config files]

    ---

    Please act as a senior software engineer conducting a comprehensive project review.

    Review each of these dimensions (score each 1-10):
    [List only the dimensions selected by scope decomposition]

    For EACH dimension, provide:
    - Score (1-10)
    - Specific issues found (with file:line references)
    - Suggested fix for each issue
    - Severity: critical / important / minor

    Also provide:
    - Overall score (1-10, weighted average)
    - Verdict: "ready" / "almost" / "not ready"
    - Positive aspects (what the project does well)

    Be specific — reference actual code, file names, line numbers.
    Do NOT give vague feedback. Say WHERE and HOW to fix.
```

**Round 2+ prompt** uses `mcp__codex__codex-reply` with saved threadId:

```
mcp__codex__codex-reply:
  threadId: [saved]
  prompt: |
    [Round N update]

    Since your last review, we implemented these fixes:
    1. [Critical] [file:line] — [what was fixed]: [result]
    2. [Important] [file:line] — [what was fixed]: [result]
    ...

    Verification: Tests [pass/fail], Lint [pass/fail], Build [pass/fail]

    Deferred issues: [list with reasons]

    [Paste updated code sections]

    Please re-review. Same dimensions and format.
    Focus on: (1) fixes correct? (2) new problems? (3) missed issues? (4) updated scores
```

#### Phase B: Parse & Verify Assessment (receiving-code-review principles)

**Save the FULL raw response verbatim** for documentation.

Extract structured fields:
- Overall Score (1-10)
- Dimension Scores (dict)
- Verdict
- Critical / Important / Minor issues

**STOP CONDITION**: score >= 7 AND (verdict contains "ready" or "almost") AND 0 critical issues → stop loop.

**SKEPTICAL VERIFICATION** (from receiving-code-review):

```
FOR EACH issue the reviewer raised:
  1. READ the actual code at the referenced file:line
  2. CHECK: Is the reviewer's understanding correct?
  3. CHECK: Does the suggested fix make sense for THIS codebase?
  4. CHECK: Would the fix break existing functionality?

  IF reviewer is wrong:
    - Note as "reviewer error — skipped" in documentation
    - Do NOT implement incorrect fixes

  IF reviewer is right but fix is too risky:
    - Flag as "deferred — high risk" with explanation

  IF can't verify:
    - Note limitation, ask in next round
```

**Do NOT blindly implement everything.** Technical correctness over compliance score.

#### Phase C: Implement Fixes

Fix in strict priority order:

**Priority 1 — Critical** (MUST fix): bugs, security vulns, data loss risks
**Priority 2 — Important** (SHOULD fix): architecture, performance, missing error handling
**Priority 3 — Minor** (if time permits): style, docs, naming

For each fix:
1. Read the relevant code (understand context)
2. Implement the fix
3. Run tests after each batch of related fixes
4. If tests fail, fix the regression before proceeding

**Guidelines:**
- Do NOT make changes the reviewer didn't ask for
- If a fix is too large (multi-day refactor), defer and document
- Prefer incremental improvements over risky rewrites
- Run tests after every batch of related fixes

#### Phase D: Verify

1. Run test suite
2. Run linters/type checkers (if configured)
3. Verify project builds/runs
4. Fix any regressions before proceeding

#### Phase E: Document Round

Append to `AUTO_REVIEW.md`:

```markdown
## Round N (timestamp)

### Assessment Summary
- **Overall Score**: X/10
- **Verdict**: [ready/almost/not ready]
- **Dimension Scores**:
  | Dimension | Score |
  |-----------|-------|
  [one row per active dimension]

### Key Issues Identified
- **Critical**: [list]
- **Important**: [list]
- **Minor**: [list]

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

[COMPLETE raw response — verbatim, unedited]

</details>

### Actions Taken
- [file:line] — [what was changed and why]

### Verification
- Tests: [pass/fail with details]
- Linting: [pass/fail]
- Build: [pass/fail]

### Status
- [continuing to round N+1 / stopping]
- Deferred: [list if any]
```

**Write `REVIEW_STATE.json`** with current state. Increment round → back to Phase A.

### Termination

When loop ends:
1. Set `REVIEW_STATE.json` status to `"completed"`
2. Write final summary to `AUTO_REVIEW.md`:
   - Score progression table across rounds
   - Total issues found vs fixed
   - Remaining issues with effort estimates

---

## Feishu Notification (optional)

After Phase B, check if `~/.claude/feishu.json` exists and mode is not `"off"`:
- Send `review_scored`: "Round N: X/10 — [verdict]" with dimension breakdown
- On completion: send `pipeline_done` with final score progression

---

## Key Rules

- ALWAYS use `config: {"model_reasoning_effort": "xhigh"}` for maximum depth
- Save threadId from first codex call; use `codex-reply` for subsequent rounds
- **Send actual code** — the reviewer cannot read your files
- **Verify before implementing** — do not blindly trust external reviewer
- Be honest — include negative results and failed fixes
- Implement fixes BEFORE re-reviewing
- Run tests after implementing — never skip verification
- Document EVERYTHING — the review log must be self-contained
- If a fix is too risky, flag it rather than implementing blindly

## Anti-Patterns

| Don't | Do Instead |
|-------|-----------|
| Blindly implement all suggestions | Verify each against codebase first |
| Send file descriptions instead of code | Paste actual code with line numbers |
| Hide weaknesses to game score | Be honest — better feedback comes from honesty |
| Skip test verification | Always run tests after fixes |
| Make unrequested changes | Stay focused on reviewer's findings |
| Implement multi-day refactors in one round | Defer with clear documentation |
