<h1 align="center">Codex Astra Orchestrator</h1>

<p align="center"><b>让 Claude Code / Antigravity 当薄控制面，把重型编码、审计与对抗式审查交给隔离的 Codex (gpt-6.2-astra) 后台 Worker。</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT"></a>
  <a href="https://github.com/vercel-labs/skills"><img src="https://img.shields.io/badge/Agent%20Skills-compatible-blue.svg" alt="Agent Skills"></a>
  <img src="https://img.shields.io/badge/codex--cli-%3E%3D0.172.0-orange.svg" alt="codex-cli >= 0.172.0">
  <img src="https://img.shields.io/badge/model-gpt--6.2--astra-black.svg" alt="gpt-6.2-astra">
</p>

<p align="center"><a href="#中文">中文</a> | <a href="#english">English</a></p>

---

## 中文

对 Claude Code、Antigravity 或 Gemini CLI 说一句「用 `codex-astra-orchestrator` 帮我重构这部分并做对抗式审查」，主 Agent 会先通过 Metaprompt 把需求编译成封闭工程规格，再在后台按档位派发隔离的 `gpt-6.2-astra` Worker，最后亲自跑验收并做双模式 Review。整个过程主 Agent 不浪费上下文读长文件，也不轻信 Worker 自述。

### 为什么选 Codex Astra Orchestrator

| | Codex Astra Orchestrator | 直接让主 Agent 硬写 / 裸调 Codex |
|---|---|---|
| 任务规格 | **Metaprompt 封闭规格**：写入白名单、冻结接口、`SPEC_CONFLICT` 即停 | 口头描述，Astra 过度字面理解导致自由发挥或缩范围 |
| 并行隔离 | 强制 `--worktree` 隔离 + 独立 `mktemp -d` 日志目录，禁同文件并发 | 多 Worker 改同一文件冲突，stdout/stderr 混在一起 |
| CLI 稳定性 | 规避 `--approve-for-me` 与 `-s` 互斥（exit 2）、`< /dev/null` 防卡死 | 频繁踩 `codex-cli >= 0.172.0` 参数坑或 stdin 永久挂起 |
| 质量兜底 | **原生 Review + 对抗式 JSON Review** + 变异测试防「凑绿」 | 只跑一遍测试，或轻信 Worker 自己的汇报 |
| 返修闭环 | 同一 worktree 下 `codex exec resume` 精准返修（上限 2 轮） | 每次重开会话丢上下文，在主目录测出假绿 |
| 安全边界 | 合并、commit、push、删文件前**必须用户确认** | 容易越权改主分支、改依赖或改测试凑通过 |

### 一句话安装

对你的 Agent 说：

```text
帮我安装这个 Skill：https://github.com/IoriAkatsuki/codex-astra-orchestrator
```

### 手动安装

通过 [`skills`](https://github.com/vercel-labs/skills) CLI 全局安装（自动软链接到 Claude Code、Antigravity 等）：

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g
```

或指定目标 Agent：

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g -a claude-code -a antigravity -y
```

### 推理档位策略

固定使用 `gpt-6.2-astra`，禁用 `low` / `medium`（推理不足）和 `ultra`（内部乱 fan-out 与控制面冲突）：

| 档位 | 显式 CLI 参数 | 适用场景 | 并发上限 |
|---|---|---|---|
| `high` | `-p astra-high -m gpt-6.2-astra -c model_reasoning_effort="high"` | 常规重活、聚焦重构、独立 Review、Playwright/CDP 检查 | 2–4 |
| `xhigh` | `-p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh"` | 默认甜点：跨文件重构、复杂业务逻辑、棘手 Debug | 1–2 |
| `max` | `-p astra-max -m gpt-6.2-astra -c model_reasoning_effort="max"` | 架构审计、竞态/死锁、`xhigh` 卡住的瓶颈 | 1–2 |

### 自主编排闭环（6 步）

1. **拆分**：仅在无同文件写冲突时拆成 2–4 个并行子任务，否则单 Worker。
2. **规格化派发**：非平凡任务先经 `prompts/metaprompt-preface.md`（实现类必加 `metaprompt-impl-addendum.md`）生成封闭规格，后台 `--worktree` 启动。
3. **确定性验收**：Worker 结束后，控制面直接在对应 worktree 内跑构建与测试（测试/tb 需做变异测试）。
4. **双模式 Review**：独立只读会话执行原生 `codex review`（实现缺陷）与对抗式审查 `prompts/adversarial-review.md`（设计/契约/并发/权限漏洞，JSON 输出）。
5. **返修回路**：只对核实为 `CONFIRMED` 的问题用 `codex exec resume <ID>` 在同 worktree 返修，最多 2 轮。
6. **汇报交付**：汇总 diff、原始验收输出与剩余风险，用户确认后再合并。

### 目录结构

```text
codex-astra-orchestrator/
├── SKILL.md                              # 控制面编排规范与已验证 CLI 模板
├── prompts/
│   ├── adversarial-review.md             # 对抗式审查提示词（结构化 JSON 输出）
│   ├── metaprompt-preface.md             # Astra 封闭规格编译器（7 条工程原则）
│   ├── metaprompt-impl-addendum.md       # 实现 / Debug / Testbench 强制约束附加项
│   └── metaprompt-ambiguity-check.md     # 派发前歧义扫描模板
├── README.md
└── LICENSE
```

### 环境要求

- **`codex-cli >= 0.172.0`**：在 `~/.codex/config.toml` 配好 `astra-high`、`astra-xhigh`、`astra-max` profile（浏览器任务需预配 `playwright` / `chrome-devtools` MCP）
- **`git`**：写入任务依赖 `--worktree` 隔离
- **`python3`**：用于安全拼接 Metaprompt 模板

---

## English

Tell Claude Code, Antigravity, or Gemini CLI: *"Use `codex-astra-orchestrator` to refactor this module and run an adversarial review."* The host agent acts as a thin control plane—compiling requirements into a closed engineering spec via a metaprompter, dispatching isolated `gpt-6.2-astra` background workers in `--worktree` sandboxes, running deterministic verification, and conducting dual-mode independent reviews.

### Why Codex Astra Orchestrator

| | Codex Astra Orchestrator | Ad-hoc Agent Coding / Raw Codex Calls |
|---|---|---|
| Spec Discipline | **Metaprompt closed specs**: write allow-list, frozen interfaces, `SPEC_CONFLICT` halt | Loose prompts; hyper-literal Astra improvises or narrows scope |
| Parallel Isolation | Mandatory `--worktree` + per-worker `mktemp -d` logs; no shared-file races | Concurrent edits collide; stdout/stderr mixed |
| CLI Reliability | Avoids `--approve-for-me` + `-s` exit-2 conflict and stdin hangs (`< /dev/null`) | Trips over `codex-cli >= 0.172.0` flag traps |
| Verification | **Native `codex review` + Adversarial JSON Review** + mutation checks | Trusts implementer self-reports |
| Repair Loop | Resumes exact session in the same worktree (`codex exec resume`, max 2 rounds) | Loses context or tests against main repo by mistake |
| Guardrails | Never merges, commits, pushes, or deletes files without user confirmation | Risky unapproved mutations to main branch or dependencies |

### Quick Install

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g
```

Target specific agents:

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g -a claude-code -a antigravity -y
```

### Reasoning Depth Policy

Always pins `gpt-6.2-astra` (`low`, `medium`, `sol`, and `ultra` are banned):

| Tier | Explicit CLI Flags | Best For | Concurrency |
|---|---|---|---|
| `high` | `-p astra-high -m gpt-6.2-astra -c model_reasoning_effort="high"` | Focused refactors, independent review, Playwright/CDP checks | 2–4 |
| `xhigh` | `-p astra-xhigh -m gpt-6.2-astra -c model_reasoning_effort="xhigh"` | Cross-file refactors, complex logic, tricky debugging | 1–2 |
| `max` | `-p astra-max -m gpt-6.2-astra -c model_reasoning_effort="max"` | Architecture audits, race conditions/deadlocks, `xhigh` bottlenecks | 1–2 |

### Requirements

- `codex-cli >= 0.172.0` with `astra-high`, `astra-xhigh`, and `astra-max` profiles in `~/.codex/config.toml`
- `git` (for `--worktree` isolation)
- `python3` (for safe prompt template assembly)

## License

[MIT](LICENSE)
