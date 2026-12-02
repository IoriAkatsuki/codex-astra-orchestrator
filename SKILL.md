---
name: codex-astra-orchestrator
description: >-
  Orchestrate OpenAI Codex (gpt-6.2-astra) as a delegated background worker pool
  from Gemini/Antigravity or Claude Code. Includes verified CLI templates,
  dual-mode review (native + adversarial), a metaprompter step that turns
  non-trivial tasks into closed engineering specs, and an autonomous
  implement-verify-review-fix loop. Use when offloading deep codebase audits,
  multi-file refactoring, debugging, testbench authoring, independent code
  review, or browser/Playwright verification to Codex while the control plane
  manages reasoning depth (high, xhigh, max), concurrency, and final
  verification.
---

# Codex Astra Orchestrator

Use the host agent (Gemini / Antigravity or Claude Code) as a thin control plane and human-facing communicator, and delegate heavy execution to OpenAI Codex pinned to `gpt-6.2-astra`.

## 1. Division of Labor

- **Control Plane (Gemini / Claude)**: Clarify intent, decompose work into bounded tasks, choose reasoning tier and concurrency, merge worktree diffs, run deterministic acceptance checks, and translate Codex outputs into concise human language. Avoid burning control-plane context on long file-reading or multi-round coding loops.
- **Execution Plane (Codex `gpt-6.2-astra`)**: Perform deep codebase analysis, multi-file edits, test-fix loops, independent review, and browser verification via Playwright or Chrome DevTools MCP.

> **Astra Operating Principle**: Astra is hyper-literal and excels at long-horizon reasoning under tight constraints, but should not be given open-ended creative latitude. For non-trivial tasks, have a metaprompter (another LLM or the control plane) compile requirements into a closed specification first (Section 5.5: write allow-list, frozen interfaces, forbidden actions, acceptance commands, `SPEC_CONFLICT` stop), then dispatch Astra. Every Astra delivery must still pass independent verification and review (Section 6).

## 2. Model and Reasoning Depth Policy

Always pin `gpt-6.2-astra`. Never use `low`, `medium`, `sol`, or `ultra`:
- `low` and `medium` under-reason on hard tasks.
- `ultra` triggers uncontrolled internal subagent fan-out and shallower child reasoning, conflicting with control-plane orchestration.

| Tier | Profile & Explicit Flags | Use When | Concurrency Cap |
| :--- | :--- | :--- | :--- |
| `high` | `-p astra-high -m gpt-6.2-astra -c model_reasoning_effort="high"` | Standard heavy coding, focused refactoring, independent review, browser/Playwright checks | 2 to 4 workers |
| `xhigh` | `-p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh"` | Default sweet spot for cross-file refactors, complex logic, tricky debugging | 1 to 2 workers |
| `max` | `-p astra-max -m gpt-6.2-astra -c model_reasoning_effort="max"` | Architecture audits, race conditions/deadlocks, hard bottlenecks where `xhigh` stalls | 1 to 2 workers |

Always pass both `-m gpt-6.2-astra` and `-c model_reasoning_effort="<tier>"` even when passing `-p`, to prevent config inheritance fallbacks.

## 3. Verified Command Templates (`codex-cli >= 0.172.0`)

Do not use deprecated flags (`--effort`, `--full-auto`, `codex mcp-server`).
Always allocate an isolated temp directory per worker (`D=$(mktemp -d /tmp/codex-XXXX)`), redirect `< /dev/null` so Codex never hangs waiting on stdin, and separate stderr (`2> "$D/stderr.log"`) from JSONL stdout (`> "$D/events.jsonl"`). Check the exit code before reading results.

### Read-Only Audit, Research, or Independent Review
Safe to fan out concurrently in the shared workspace (works in non-git directories via `--skip-git-repo-check`):
```bash
D=$(mktemp -d /tmp/codex-XXXX)
codex exec -p astra-high -m gpt-6.2-astra -c model_reasoning_effort="high" \
  -s read-only --ephemeral --json --skip-git-repo-check \
  -C <REPO_DIR> -o "$D/out.md" \
  "<COMPACT_TASK_BRIEF>" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"
```

### Parallel Code Implementation (Isolated Worktree)
Writers must use `--worktree` (requires a git repo) to avoid file collisions.
**Do NOT pass `-s` / `--sandbox` with `--approve-for-me`**: they are mutually exclusive and `codex-cli` exits immediately with code 2.
```bash
D=$(mktemp -d /tmp/codex-XXXX)
codex exec -p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh" \
  --approve-for-me --worktree --json \
  -C <REPO_DIR> -o "$D/out.md" \
  "$(cat "$D/brief.md")" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"
```

### Critical Bottleneck (`max` Depth)
Use the writer template above with `astra-max` and `model_reasoning_effort="max"`. Include hard scope boundaries and explicit acceptance criteria so `max` does not over-engineer or narrow scope.

### Browser / Playwright / Chrome DevTools Tasks
`playwright` and `chrome-devtools` (`--autoConnect`) MCP servers are preconfigured in `~/.codex/config.toml` and load automatically in `codex exec`. If the sandbox blocks network or local CDP sockets, disable sandboxing only for that `codex exec` call (`BypassSandbox: true` in Antigravity, `dangerouslyDisableSandbox: true` in Claude Code).

## 4. Control-Plane Orchestration Rules

1. **Run asynchronously without polling**: `xhigh` and `max` runs commonly take 3 to 15 minutes. Always pass `< /dev/null`.
   - **Antigravity / Gemini**: Background `codex exec` with `WaitMsBeforeAsync: 500` and set `NotificationTimeoutSeconds` (or use `schedule` / monitoring timers).
   - **Claude Code**: Launch with Bash `run_in_background: true`. Wait for completion notifications rather than polling. Launch independent workers concurrently in a single turn.
2. **Write compact, self-contained briefs**: Pass only target files, goal, hard constraints, verification command, and stop conditions. Never dump parent conversation history. Store long briefs in `"$D/brief.md"` and pass `"$(cat "$D/brief.md")"`.
3. **Prevent internal subagent bloat**: When the control plane is already fanning out parallel workers, include `"Do not spawn subagents unless strictly necessary; stay within the assigned files"` in the brief.
4. **Decouple implementation from verification**: Never trust an implementer worker's self-report alone. Have the control plane run deterministic tests/builds or spawn a separate `read-only` review worker before merging a worktree diff.
5. **Translate results accurately**: Read `"$D/out.md"` and inspect the worktree (`git -C <worktree> status --short` and `git -C <worktree> diff HEAD`, covering staged and untracked files). On failure, inspect `"$D/stderr.log"` and the tail of `"$D/events.jsonl"`.
6. **Protect shared state**: Never assign the same file or shared types to two concurrent writers. Always get user confirmation before merging into the main branch, committing, or pushing.

## 5. Dual-Mode Review (Internalized from `openai-codex`)

Both review modes are read-only, backgrounded, and pinned to `gpt-6.2-astra`.

### A. Native Review (Implementation Defects)
`codex review` does not accept `-p`; pass `-c` flags directly in the repo directory (`--uncommitted` can be swapped for `--base <BRANCH>` or `--commit <SHA>`):
```bash
D=$(mktemp -d /tmp/codex-rev-XXXX)
codex review -c model="gpt-6.2-astra" -c model_reasoning_effort="high" \
  -c 'sandbox_mode="read-only"' --uncommitted \
  < /dev/null > "$D/review.txt" 2> "$D/stderr.log"; echo "exit=$?"
```
> Native review writes its final conclusion to stdout (`review.txt`) and progress logs to stderr. Seeing `"No usable temporary directory"` under `read-only` sandbox is normal.

### B. Adversarial Review (Design, Contracts, Assumptions; JSON Output)
Uses `~/.agents/skills/codex-astra-orchestrator/prompts/adversarial-review.md`:
```bash
D=$(mktemp -d /tmp/codex-adv-XXXX)
P=~/.agents/skills/codex-astra-orchestrator/prompts/adversarial-review.md
python3 -c "import sys; s=open(sys.argv[1]).read(); print(s.replace('<TARGET>',sys.argv[2]).replace('<FOCUS>',sys.argv[3]))" \
  "$P" "working tree vs HEAD" "none" > "$D/adv-brief.md"
codex exec -p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh" \
  -s read-only --ephemeral --json --skip-git-repo-check \
  -C <REPO_DIR> -o "$D/adv.md" \
  "$(cat "$D/adv-brief.md")" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"
```

- **When to use which**: Small changes / routine fixes -> A. Changes touching shared contracts, persistence, concurrency, auth/permissions, migrations, or plans authored by the control plane -> B (or A+B concurrently).
- **Handling findings**: Review is strictly read-only. Preserve Codex's original findings (file:line, confidence) when reporting to the user, and verify each finding independently before acting (`CONFIRMED` / `UNCERTAIN` / `FALSE_POSITIVE`).

## 5.5 Metaprompt: Compiling Closed Specs for Astra

Because Astra is hyper-literal, the hardest planning, audit, implementation, debug, and testbench tasks should first go through a **metaprompter** to eliminate ambiguity and lock down every degree of freedom.

- **Planning / Audit**: `prompts/metaprompt-preface.md` (+ optional `metaprompt-ambiguity-check.md`).
- **Implementation / Debug / Testbench**: `metaprompt-preface.md` + `prompts/metaprompt-impl-addendum.md` (mandatory) + `prompts/metaprompt-ambiguity-check.md` (recommended). The addendum enforces: write allow-list, frozen interfaces, checkable behavioral rules, forbidden actions (no extra deps, no unrequested refactoring, no test-gaming), test-first workflow, root-cause `file:line` before every debug edit, deterministic acceptance commands, and immediate `SPEC_CONFLICT` stop.

**Metaprompter selection** (by availability):
1. An external strong model CLI (e.g., `gemini -p` if authenticated) for an independent non-control-plane perspective.
2. A separate Codex session (distinct from the executor session).
3. The control plane itself (Gemini or Claude) authoring the brief strictly following the 7 principles in `metaprompt-preface.md`.

```bash
D=$(mktemp -d /tmp/codex-meta-XXXX)
S=~/.agents/skills/codex-astra-orchestrator/prompts
# 1) Write $D/task.md (goal, in/out-of-scope files, excluded hypotheses, severity tiers, stop conditions, output schema)
# 2) Assemble metaprompt safely with Python (avoids sed escaping issues):
python3 -c "import sys; p=open(sys.argv[1]).read(); t=open(sys.argv[2]).read(); print(p.replace('<TASK>', t))" \
  "$S/metaprompt-preface.md" "$D/task.md" > "$D/meta.md"
cat "$S/metaprompt-impl-addendum.md" >> "$D/meta.md"   # mandatory for impl/debug/tb
cat "$S/metaprompt-ambiguity-check.md" >> "$D/meta.md" # recommended for impl
```

**Mandatory Control-Plane Review of the Brief**:
1. Strip any persona flattery or scope drift added by the metaprompter.
2. If `ambiguity-check` was used, resolve `AMBIGUITIES` from codebase facts (or ask the user at most 1 critical question if genuinely under-specified), then keep only the `ASTRA PROMPT` section.
3. Verify the brief enforces: exact definitions, in/out-of-scope, `VERIFIED` / `STRONG INFERENCE` / `HYPOTHESIS` / `UNKNOWN` evidence contract, long-horizon tracing, anti-hedging rules, stop conditions, and a verdict-first output schema.
4. **Worktree path pitfall**: When using `--worktree`, never hardcode the main repo's absolute path in acceptance commands or briefs (otherwise Astra inspects/tests the main repo instead of its worktree). Use relative paths.
5. **Testbench / Test Mutation Check**: For testbench or test-suite tasks, inject 4 to 6 representative bugs into a temporary copy and verify the new tests catch all of them so tests are not tautological.
6. **Pushing back on defensive output**: If Astra hedges excessively (`UNKNOWN` spam, missing recommendations, narrowed scope), resume the session (`codex exec resume <SESSION_ID>`) and instruct: `"For each UNKNOWN/hedge, either verify it now or commit to a best-supported answer with confidence tier; restore full scope."`

## 6. Autonomous Orchestration Loop

Two entry points:
- **Review-only** (control plane already completed non-trivial edits): Skip steps 1-2, run steps 3-4, report findings without spawning writers.
- **Full implementation** (user delegates implementation/fix to Codex): Run steps 1-6.

Record each writer's **worktree path** and **session ID** (from `thread.started` in `events.jsonl`). Target all verification, review, and repair passes at that exact worktree, using `codex exec resume <ID>` for follow-ups.

1. **Decompose**: Split into 2 to 4 non-overlapping subtasks only if there are zero shared-file conflicts; otherwise use a single worker.
2. **Spec & Dispatch**: For non-trivial work, generate a closed spec via Section 5.5, then launch the writer in the background with `--worktree`. If Astra halts with `SPEC_CONFLICT`, resolve it from codebase facts (or ask the user), update the brief, and re-dispatch.
3. **Verify**: Once the writer finishes, the control plane runs deterministic build/test commands directly in the worktree.
4. **Review**: Dispatch an independent read-only review worker (Section 5) against the worktree.
5. **Fix Loop**: For `CONFIRMED` findings, format them with the same strict constraints (`file:line` root cause + allowed files + acceptance command) and resume the writer in the same worktree. Cap at 2 repair rounds; if still failing, stop and report to the user.
6. **Deliver**: Summarize diff, raw verification results, review verdict, and remaining risks. Obtain explicit user confirmation before merging worktree diffs, committing, or pushing.

**Autonomy Boundaries**: The control plane may autonomously choose reasoning tiers, concurrency, review mode, and up to 2 fix rounds. It must NOT autonomously merge to the main branch, modify dependencies/CI/schemas, delete files, or run more than 2 concurrent `max`-tier workers.
