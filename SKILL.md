---
name: codex-astra-orchestrator
description: >-
  Orchestrate OpenAI Codex (gpt-6.3-astra) as an isolated background worker pool
  from Claude Code or Antigravity (Gemini 4 Carbon/Neon). Includes verified
  codex-cli templates, metaprompt closed-spec compilation, dual-mode review
  (native + adversarial JSON), mutation checks, and an autonomous
  implement-verify-review-fix loop.
---

# Codex Astra Orchestrator

Use the host agent (Claude Code or Antigravity / Gemini 4) as a thin control plane and human-facing communicator, and delegate heavy execution to OpenAI Codex pinned to `gpt-6.3-astra`.

## 1. Division of Labor & GPT-6.3 Astra Principles

- **Control Plane (Claude Code / Antigravity)**: Clarify intent, decompose work into non-overlapping slices, select reasoning tier and concurrency, run deterministic acceptance checks, merge worktree diffs, and report concisely to the user. Avoid burning control-plane context on long file scans or multi-round edit loops.
- **Execution Plane (Codex `gpt-6.3-astra`)**: Deep codebase audits, cross-file refactoring, test-fix loops, independent/adversarial review, browser/CDP verification, plus native **audio understanding** (no pre-transcription required) and **video understanding** (autonomous frame-rate inspection).

> **GPT-6.3 Astra Prompting Discipline** (aligned with OpenAI's [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra) guide):
> 1. **Strip broad boilerplate**: Remove generic coding-style, formatting, and frontend lectures from briefs; keep only real architectural invariants, contracts, and the output schema.
> 2. **Closed specs for non-trivial work**: Compile requirements via Section 5.5 first (write allow-list, frozen interfaces, forbidden actions, acceptance commands, `SPEC_CONFLICT` halt).
> 3. **Independent judgment**: When challenged on a finding or design, evaluate feedback on its merits—defend with evidence if reasoning holds, investigate if unsure, or acknowledge and fix the specific mistake.
> 4. **Obstacle recovery & honest completion**: If an approach hits an obstacle, pivot to another valid approach within the assigned scope unless user instructions, policy, or a hard dependency requires stopping. Never silently substitute a different deliverable; if partially blocked, complete the unblocked parts and report the exact blocker.
> 5. **Audience separation & progress cadence**: Keep internal deliberation out of final deliverables. On long runs, send brief progress commentary roughly every 60 seconds at natural step boundaries (skip if nothing changed).
> 6. **Code-driven animation**: Treat WebGL/Blender as examples unless fixed by spec; when rendered frames are available, verify motion physics and frame-to-frame continuity directly.

## 2. Model, Reasoning Depth, and GPT-6.3 Compatibility

Always pin `gpt-6.3-astra`. Per OpenAI's GPT-6.3 migration rules:
- **Unsupported**: `reasoning.mode = "pro"` (must remove), `service_tier = "ultrafast"` (use `"fast"` or default), and `reasoning.effort = "none"`.
- **Banned in this orchestrator**: `low`/`medium` (under-reason on complex slices) and `ultra` (triggers uncontrolled internal fan-out that conflicts with control-plane scheduling).

| Tier | Profile & Explicit Flags | Use When | Concurrency Cap |
| :--- | :--- | :--- | :--- |
| `high` | `-p astra-high -m gpt-6.3-astra -c model_reasoning_effort="high"` | Standard heavy coding, focused refactors, independent review, browser/audio/video checks | 2–4 workers |
| `xhigh` | `-p astra-xhigh -m gpt-6.3-astra -c model_reasoning_effort="xhigh"` | Default sweet spot: cross-file refactors, complex logic, tricky debugging | 1–2 workers |
| `max` | `-p astra-max -m gpt-6.3-astra -c model_reasoning_effort="max"` | Architecture audits, race conditions/deadlocks, hard bottlenecks where `xhigh` stalls | 1–2 workers |
| `persistent` *(Responses API)* | `background=true` + `tools=[{"type":"clock"}]` + `reasoning.experimental.persistent.deadline="24h"` *(omit `effort`)* | Multi-hour migrations or self-verifiable 24h frontier problems | 1 worker |

Always pass both `-m gpt-6.3-astra` and `-c model_reasoning_effort="<tier>"` even when passing `-p`, to prevent config inheritance fallbacks.

## 3. Verified Command Templates (`codex-cli >= 0.172.0`, verified on `0.177.4`)

Do not use deprecated flags (`--effort`, `--full-auto`, `codex mcp-server`).
Always allocate an isolated temp directory per worker (`D=$(mktemp -d /tmp/codex-XXXX)`), redirect `< /dev/null` so Codex never hangs waiting on stdin, and separate stderr (`2> "$D/stderr.log"`) from JSONL stdout (`> "$D/events.jsonl"`). Check the exit code before reading results.

### Read-Only Audit, Research, or Independent Review
Safe to fan out concurrently in the shared workspace (works in non-git directories via `--skip-git-repo-check`):
```bash
D=$(mktemp -d /tmp/codex-review-XXXX)
codex exec -p astra-high -m gpt-6.3-astra -c model_reasoning_effort="high" \
  -s read-only --ephemeral --json --skip-git-repo-check \
  -C <REPO_DIR> -o "$D/out.md" \
  "$(cat "$D/brief.md")" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"; echo "exit=$?"
```

### Parallel Code Implementation (Isolated Worktree)
Writers must use `--worktree` (requires a git repo) to prevent file collisions.
**Do NOT pass `-s` / `--sandbox` with `--approve-for-me`**: they are mutually exclusive and `codex-cli` exits immediately with code 2.
```bash
D=$(mktemp -d /tmp/codex-impl-XXXX)
codex exec -p astra-xhigh -m gpt-6.3-astra -c model_reasoning_effort="xhigh" \
  --approve-for-me --worktree --json \
  -C <REPO_DIR> -o "$D/out.md" \
  "$(cat "$D/brief.md")" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"; echo "exit=$?"
```

### Critical Bottleneck (`max` Depth)
Use the writer template above with `astra-max` and `model_reasoning_effort="max"`. State hard scope boundaries and exact acceptance criteria so `max` neither over-engineers nor silently narrows scope.

### Browser / Playwright / Chrome DevTools Tasks
`chrome-devtools` (`--autoConnect`) and built-in `browser` tools load automatically in `codex exec` when configured in `~/.codex/config.toml`. If sandboxing blocks network or local CDP sockets, relax sandboxing only for that single `codex exec` invocation.

## 4. Control-Plane Orchestration Rules

1. **Run asynchronously without polling**: `xhigh` and `max` runs commonly take 3 to 15 minutes. Always pass `< /dev/null`. Launch independent workers concurrently in one turn and wait for completion notifications rather than polling.
2. **Write lean, self-contained briefs**: Pass only target files, goal, hard constraints, verification commands, and stop conditions—never dump parent chat history or generic style boilerplate.
3. **Prevent internal subagent bloat**: When the control plane is already fanning out parallel workers, include `"Do not spawn subagents unless strictly necessary; stay within the assigned files"` in the brief.
4. **Decouple implementation from verification**: Never trust an implementer worker's self-report alone. Have the control plane run deterministic tests/builds or spawn a separate `read-only` review worker before merging a worktree diff.
5. **Inspect raw worktree state**: Read `"$D/out.md"` and verify `git -C <worktree> status --short` + `git -C <worktree> diff HEAD` (covering staged and untracked files). On failure, inspect `"$D/stderr.log"` and the tail of `"$D/events.jsonl"`.
6. **Protect shared state**: Never assign the same file or shared schema to two concurrent writers. Always obtain explicit user confirmation before merging to the main branch, committing, or pushing.

## 5. Dual-Mode Review (Read-Only, Pinned to `gpt-6.3-astra`)

### A. Native Review (Implementation Defects)
`codex review` does not accept `-p`; pass `-c` flags directly in the repo directory (`--uncommitted` can be swapped for `--base <BRANCH>` or `--commit <SHA>`):
```bash
D=$(mktemp -d /tmp/codex-rev-XXXX)
codex review -c model="gpt-6.3-astra" -c model_reasoning_effort="high" \
  -c 'sandbox_mode="read-only"' --uncommitted \
  < /dev/null > "$D/review.txt" 2> "$D/stderr.log"; echo "exit=$?"
```
> Final verdict goes to stdout (`review.txt`), progress logs to stderr. `"No usable temporary directory"` under `read-only` sandbox is expected.

### B. Adversarial Review (Design, Contracts, Assumptions; JSON Output)
Uses `prompts/adversarial-review.md`:
```bash
D=$(mktemp -d /tmp/codex-adv-XXXX)
P=~/.agents/skills/codex-astra-orchestrator/prompts/adversarial-review.md
python3 -c "import sys; s=open(sys.argv[1]).read(); print(s.replace('<TARGET>',sys.argv[2]).replace('<FOCUS>',sys.argv[3]))" \
  "$P" "working tree vs HEAD" "none" > "$D/adv-brief.md"
codex exec -p astra-xhigh -m gpt-6.3-astra -c model_reasoning_effort="xhigh" \
  -s read-only --ephemeral --json --skip-git-repo-check \
  -C <REPO_DIR> -o "$D/adv.md" \
  "$(cat "$D/adv-brief.md")" < /dev/null > "$D/events.jsonl" 2> "$D/stderr.log"; echo "exit=$?"
```

- **Mode selection**: Routine fixes → A. Shared contracts, persistence, concurrency, auth/permissions, migrations, or control-plane-authored designs → B (or A+B concurrently).
- **Finding triage**: Review is strictly read-only. Preserve Codex's original findings (`file:line`, confidence), verify each independently (`CONFIRMED` / `UNCERTAIN` / `FALSE_POSITIVE`), and never apply unverified edits blindly.

## 5.5 Metaprompt: Compiling Closed Specs for GPT-6.3 Astra

For non-trivial planning, auditing, implementation, debugging, or testbench work, run a **metaprompter** first to lock down every degree of freedom and strip generic boilerplate.

- **Planning / Audit**: `prompts/metaprompt-preface.md` (+ optional `prompts/metaprompt-ambiguity-check.md`).
- **Implementation / Debug / Testbench**: `metaprompt-preface.md` + `prompts/metaprompt-impl-addendum.md` (mandatory) + `prompts/metaprompt-ambiguity-check.md` (recommended). Enforces write allow-list, frozen interfaces, checkable behavioral rules, forbidden actions, test-first order, root-cause `file:line` before debug edits, obstacle-pivoting within scope, deterministic acceptance commands, and immediate `SPEC_CONFLICT` halt.

**Metaprompter selection** (by availability):
1. Antigravity CLI (`agy -p`) or another authenticated external model CLI for an independent perspective; fall back to option 2 if unavailable.
2. A separate Codex session (distinct from the executor).
3. The control plane itself authoring the brief strictly following `metaprompt-preface.md`.

```bash
D=$(mktemp -d /tmp/codex-meta-XXXX)
S=~/.agents/skills/codex-astra-orchestrator/prompts
python3 -c "import sys; p=open(sys.argv[1]).read(); t=open(sys.argv[2]).read(); print(p.replace('<TASK>', t))" \
  "$S/metaprompt-preface.md" "$D/task.md" > "$D/meta.md"
cat "$S/metaprompt-impl-addendum.md" >> "$D/meta.md"   # mandatory for impl/debug/tb
cat "$S/metaprompt-ambiguity-check.md" >> "$D/meta.md" # recommended for impl
agy -p "$(cat "$D/meta.md")" < /dev/null > "$D/astra-brief.md" 2> "$D/meta-stderr.log"; echo "exit=$?"
```

**Mandatory Control-Plane Review of the Brief**:
1. Strip persona flattery, scope drift, and generic style/formatting lectures.
2. If `ambiguity-check` ran, resolve `AMBIGUITIES` from codebase facts (or ask the user at most 1 critical question), then keep only the `ASTRA PROMPT` body.
3. **Worktree path pitfall**: Use relative paths inside briefs and acceptance commands so `--worktree` workers never inspect or test the main checkout by mistake.
4. **Testbench / Test Mutation Check**: Inject 4 to 6 representative bugs into a temporary copy and confirm the new tests catch all of them to prevent tautological tests.
5. **Challenge & Pushback Loop**: If Astra hedges excessively (`UNKNOWN` spam or narrowed scope), resume via `codex exec resume <SESSION_ID>` and require verified answers or explicit confidence-tiered commitments—while allowing Astra to defend its reasoning when evidence holds.

## 6. Autonomous Orchestration Loop

- **Review-only** (control plane already completed non-trivial edits): Skip steps 1–2, run steps 3–4, report without spawning writers.
- **Full implementation** (user delegates implementation/fix to Codex): Run steps 1–6. Record each writer's **worktree path** and **session ID** (`thread.started` in `events.jsonl`) and target all verification, review, and `codex exec resume <ID>` passes at that worktree.

1. **Decompose**: Split into 2–4 non-overlapping subtasks only when zero shared-file conflicts exist; otherwise run a single worker.
2. **Spec & Dispatch**: Compile a closed spec via Section 5.5, then launch `--worktree` writers asynchronously. On `SPEC_CONFLICT`, resolve from codebase facts (or ask the user), update the brief, and re-dispatch.
3. **Verify**: Control plane runs deterministic builds/tests (plus mutation checks for testbenches) inside the worktree.
4. **Review**: Dispatch an independent read-only review worker (Section 5) against the worktree.
5. **Fix Loop**: Send `CONFIRMED` findings back to the same worktree (`codex exec resume <ID>`) with `file:line` root causes, allowed files, and acceptance commands. Cap at 2 repair rounds; stop and report if still failing.
6. **Deliver**: Summarize diff, raw verification output, review verdict, and remaining risks. Obtain explicit user confirmation before merging, committing, or pushing.

**Autonomy Boundaries**: Control plane may autonomously select tiers, concurrency, review mode, and up to 2 fix rounds. It must NOT autonomously merge to the main branch, modify root dependencies/CI/schemas, delete non-temp files, or run more than 2 concurrent `max`-tier workers.
