# Codex Astra Orchestrator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-brightgreen.svg)](https://github.com/vercel-labs/skills)
[![Codex CLI](https://img.shields.io/badge/codex--cli-%3E%3D%200.172.0-orange.svg)](https://github.com/openai/codex)

**Orchestrate OpenAI Codex (`gpt-6.2-astra`) as a disciplined background worker pool from Gemini / Antigravity or Claude Code.**

Keep your primary agent as a thin, fast control plane for intent clarification, task decomposition, deterministic verification, and user communication—while offloading deep codebase audits, multi-file refactoring, debugging, testbench authoring, adversarial code review, and Playwright/Chrome DevTools verification to isolated Codex workers.

---

## Why This Skill?

`gpt-6.2-astra` is hyper-literal: given vague instructions it improvises or hedges, but given a closed engineering specification it executes with encyclopedic rigor. `codex-astra-orchestrator` encodes battle-tested CLI flags, prompt templates, and a 6-step autonomous loop so your control-plane agent never wastes context on multi-round coding loops or trips over `codex-cli` edge cases.

### Key Capabilities

- **Thin Control Plane, Heavy Execution Plane**: Works seamlessly with both **Claude Code** and **Gemini / Antigravity** (documented async/sandbox flags for each).
- **Strict Reasoning Tier Policy**: Pins `gpt-6.2-astra` at `high` (2–4 workers), `xhigh` (1–2 workers, default sweet spot), or `max` (1–2 workers for race conditions/architecture), explicitly banning `low`, `medium`, and `ultra` (which causes uncontrolled internal subagent fan-out).
- **Metaprompt Closed-Spec Compiler (`prompts/`)**: Turns non-trivial tasks into airtight engineering specs before dispatching Astra—enforcing write allow-lists, frozen interfaces, test-first order, `SPEC_CONFLICT` stops, anti-hedging contracts, and mutation testing for testbenches.
- **Dual-Mode Independent Review**:
  - **Native Review**: `codex review` for fast implementation-defect hunting.
  - **Adversarial Review**: Structured JSON review (`prompts/adversarial-review.md`) targeting auth boundaries, data loss, race conditions, rollback safety, and schema drift.
- **Isolated Worktrees & Verified CLI Flags**: Enforces `--worktree` for writers, avoids the `--approve-for-me` + `-s` mutual-exclusion exit-2 trap, prevents stdin hangs with `< /dev/null`, separates stderr from JSONL event logs, and resumes sessions with `codex exec resume <ID>`.
- **Autonomous 6-Step Loop**: Decompose → Metaprompt & Dispatch → Deterministic Verify → Independent Review → Capped Repair Loop (max 2 rounds) → Deliver (never merges/commits/pushes without user confirmation).

---

## Workflow

```mermaid
flowchart LR
    A[1. Decompose] --> B[2. Metaprompt Closed Spec]
    B --> C[3. Codex Worktree Exec]
    C --> D[4. Control-Plane Verify]
    D --> E[5. Dual-Mode Review]
    E -->|CONFIRMED issues| F[Resume & Fix <=2 rounds]
    F --> D
    E -->|Clean| G[6. Report & Confirm Merge]
```

---

## Installation

Install globally for Claude Code, Antigravity, Codex, and other compatible agents using the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add <YOUR_GITHUB_USERNAME>/codex-astra-orchestrator -g
```

Or target specific agents:

```bash
npx skills add <YOUR_GITHUB_USERNAME>/codex-astra-orchestrator -g -a claude-code -a antigravity
```

### Prerequisites

- `codex-cli >= 0.172.0` configured with `gpt-6.2-astra` profiles (`astra-high`, `astra-xhigh`, `astra-max`) in `~/.codex/config.toml`
- `git` (required for `--worktree` isolation on write tasks)
- `python3` (used for safe prompt template assembly)

---

## Reasoning Depth Tiers

| Tier | Explicit CLI Flags | Best For | Concurrency |
| :--- | :--- | :--- | :--- |
| `high` | `-p astra-high -m gpt-6.2-astra -c model_reasoning_effort="high"` | Focused refactors, independent review, Playwright/CDP checks | 2–4 workers |
| `xhigh` | `-p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh"` | Cross-file refactors, complex logic, tricky debugging | 1–2 workers |
| `max` | `-p astra-max -m gpt-6.2-astra -c model_reasoning_effort="max"` | Architecture audits, deadlocks/races, `xhigh` bottlenecks | 1–2 workers |

---

## Repository Structure

```text
codex-astra-orchestrator/
├── SKILL.md                              # Core orchestration instructions & CLI templates
├── prompts/
│   ├── adversarial-review.md             # Skeptical JSON-output adversarial reviewer prompt
│   ├── metaprompt-preface.md             # 7-principle Astra spec-compiler preface
│   ├── metaprompt-impl-addendum.md       # Closed-spec rules for impl/debug/testbench tasks
│   └── metaprompt-ambiguity-check.md     # Pre-dispatch ambiguity detector
├── README.md
└── LICENSE
```

---

## Usage Examples

Once installed, simply ask your agent to delegate heavy work:

- *"Use `codex-astra-orchestrator` to run an adversarial review on my uncommitted changes."*
- *"Compile a closed spec and dispatch an `xhigh` Codex worker to refactor the auth middleware in an isolated worktree."*
- *"Run a `max`-tier Codex audit on the concurrency model in `src/engine/`."*

---

## License

[MIT](LICENSE)
