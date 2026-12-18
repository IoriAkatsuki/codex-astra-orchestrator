<p align="center">
  <img src="assets/hero-banner.png" alt="Codex Astra Orchestrator — Thin Control Plane + Isolated GPT-6.3 Astra Worker Pool" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e.svg?style=flat-square" alt="MIT License"></a>
  <a href="https://github.com/vercel-labs/skills"><img src="https://img.shields.io/badge/Agent%20Skills-compatible-3b82f6.svg?style=flat-square" alt="Agent Skills Compatible"></a>
  <img src="https://img.shields.io/badge/model-gpt--6.3--astra-0f172a.svg?style=flat-square" alt="gpt-6.3-astra">
  <img src="https://img.shields.io/badge/codex--cli-%3E%3D0.172.0%20(0.177.4%20verified)-f97316.svg?style=flat-square" alt="codex-cli >= 0.172.0">
  <img src="https://img.shields.io/badge/hosts-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-8b5cf6.svg?style=flat-square" alt="Claude Code | Antigravity | Gemini CLI">
</p>

<p align="center">
  <b>零守护进程 · 纯 Agent Skill · 规划与执行解耦</b><br>
  让 <b>Claude Code</b> 或 <b>Antigravity（Gemini 4 Carbon / Neon）</b> 专职需求澄清、拆解与验收，<br>
  把重型编码、测试闭环与对抗式审查交给隔离的 <b>GPT-6.3 Astra</b> 后台 Worker 池。
</p>

<p align="center">
  <a href="#中文">简体中文</a> ·
  <a href="#快速安装">快速安装</a> ·
  <a href="#复制即用场景">复制即用场景</a> ·
  <a href="#架构与-6-步闭环">架构设计</a> ·
  <a href="#english">English</a>
</p>

<p align="center">
  <img src="assets/demo-workflow.gif" alt="Live 6-step GPT-6.3 Astra orchestration workflow demo" width="90%">
</p>

---

## 中文

### 为什么把「规划领队」和「代码执行」拆开？

2026 年底社区与多模型评测（如 Agent Arena Coding Task Completion 与 WorkflowArena 分工对照实验）形成了一个清晰的工程共识：

- **控制面（Claude Code / Antigravity Gemini 4 Carbon & Neon）** 更擅长处理模糊需求、产品与架构权衡、阅读交互反馈以及把结果讲给人类听。
- **执行面（Codex `gpt-6.3-astra`）** 在边界清晰、验收确定的长程编程、跨文件重构、棘手 Debug 与任务收尾上极稳，但直接口头驱动容易出现**泛泛风格束缚导致提前暂停**、**过度字面理解**或**隐式范围漂移**。

`codex-astra-orchestrator` 不是又一个需要常驻进程的重型框架，而是一套**零依赖、跨宿主（Claude Code / Antigravity / Gemini CLI 通用）的纯 Agent Skill + 4 份实战 Prompt 编译器**，专门解决「双端协作」里的脏活与暗坑。

### 对比同类方案与裸调 Codex

| 维度 | Codex Astra Orchestrator | 裸调 Codex / 主 Agent 硬写 | 重型编排框架（Daemon / MCP Bridge） |
| --- | --- | --- | --- |
| **部署成本** | **纯 Skill（零常驻进程 / 零运行时依赖）**，一条命令跨工具生效 | 无需安装，但靠每次手写长 Prompt | 需维护常驻 MCP/tmux 服务或独立配置 |
| **任务规格** | **Metaprompt 封闭规格**：写入白名单、冻结接口、去冗余套话、`SPEC_CONFLICT` 即停 | 口头描述，容易越界改动或防御性缩范围 | 通常直接透传原始需求 |
| **GPT-6.3 Astra 适配** | 原生对齐 [OpenAI GPT-6.3 指南](https://developers.openai.com/zh-Hans/api/docs/guides/latest-model)：独立判断、遇阻换路、禁 `pro`/`ultrafast`/`none`、支持音视频与 24h 持续推理 | 容易沿用旧代参数或过时的格式说教 | 更新滞后于最新 CLI 标志 |
| **并行隔离** | 强制 `--worktree` + 独立 `mktemp -d` 日志 + `< /dev/null` 防 stdin 卡死 | 多 Worker 改同文件冲突、stdout/stderr 混杂 | 依赖特定宿主或人工清理会话 |
| **质量兜底** | **控制面实测 + 变异测试防“凑绿” + 原生 & 对抗式 JSON 双 Review** | 轻信 Worker 自述或只跑一遍测试 | 缺少独立对抗审查与变异检验 |
| **返修与安全** | `codex exec resume <thread_id>` 同 worktree 精准返修（≤2 轮）；合并/提交前**必须人类确认** | 重开会话丢上下文，或在主目录测出假绿 | 权限边界粗放 |

---

### 架构与 6 步闭环

<p align="center">
  <img src="assets/architecture.png" alt="6-Step Autonomous Orchestration Architecture" width="100%">
</p>

1. **拆分（Decompose）**：仅在零同文件写冲突时拆成 2–4 个并行子任务，否则单 Worker；主 Agent 上下文保持干净。
2. **规格化编译（Metaprompt）**：通过 `prompts/metaprompt-preface.md`（实现类必加 `metaprompt-impl-addendum.md`，可选 `metaprompt-ambiguity-check.md`）生成封闭工程规格，去除笼统编码风格废话，锁定写入白名单与验收命令。
3. **隔离派发（Isolated Worktree）**：后台异步并发启动 `codex exec -m gpt-6.3-astra --approve-for-me --worktree`，规避 `--approve-for-me` 与 `-s` 互斥（exit 2）和 stdin 挂起。
4. **确定性验收 + 变异检测（Verify & Mutate）**：控制面不轻信 Worker 自述，直接在对应 worktree 内跑构建与测试；对测试/RTL Testbench 注入 4–6 个典型故障验证测试有效性。
5. **独立双模式 Review（Dual Review）**：另起只读 `gpt-6.3-astra` 会话执行原生 `codex review` 与对抗式审查 `prompts/adversarial-review.md`（输出结构化 JSON + 置信度），逐条核实 `CONFIRMED` / `UNCERTAIN` / `FALSE_POSITIVE`。
6. **精准返修与人类闸门（Resume & Gate）**：仅将 `CONFIRMED` 根因回传同一 worktree（`codex exec resume <thread_id>`，最多 2 轮）；汇总 diff、原始测试证据与剩余风险，**用户确认后再合并/提交/推送**。

---

### 快速安装

#### 方式 1：一句话让你的 Agent 自动安装

```text
帮我安装这个 Skill：https://github.com/IoriAkatsuki/codex-astra-orchestrator
```

#### 方式 2：使用 `skills` CLI 全局安装（推荐）

```bash
# 全局安装并自动链接到 Claude Code、Antigravity、Gemini CLI 等
npx skills add IoriAkatsuki/codex-astra-orchestrator -g

# 或仅安装到指定 Agent
npx skills add IoriAkatsuki/codex-astra-orchestrator -g -a claude-code -a antigravity -y
```

<details>
<summary><b>前置配置：在 <code>~/.codex/</code> 中添加 GPT-6.3 Astra Profile（点击展开）</b></summary>

确保已安装 `codex-cli >= 0.172.0`（已在 `0.177.4` 实测），并在 `~/.codex/` 中配置三个 profile（或直接复用你现有的 `config.toml`）：

```toml
# ~/.codex/astra-high.config.toml
model = "gpt-6.3-astra"
model_reasoning_effort = "high"
sandbox_mode = "workspace-write"
approval_policy = "never"
```

```toml
# ~/.codex/astra-xhigh.config.toml
model = "gpt-6.3-astra"
model_reasoning_effort = "xhigh"
sandbox_mode = "workspace-write"
approval_policy = "never"
```

```toml
# ~/.codex/astra-max.config.toml
model = "gpt-6.3-astra"
model_reasoning_effort = "max"
sandbox_mode = "workspace-write"
approval_policy = "never"
```

</details>

---

### 复制即用场景

直接把下面任意一句话发给你的 **Claude Code** 或 **Antigravity**：

| 场景 | 复制即用 Prompt | 背后触发的流程 |
| --- | --- | --- |
| **跨模块重构 + 对抗审查** | `用 codex-astra-orchestrator 重构 src/auth 和 src/limiter，拆成并行 worktree 实现并跑对抗式审查，合并前给我看 diff 和实测结果` | Metaprompt 锁白名单 → 2x `xhigh` 并行 worktree → 实测 + 对抗 JSON 审查 → 自动返修 |
| **硬件 RTL / 高可靠测试平台** | `用 codex-astra-orchestrator 为这个模块写确定性 Testbench，先写测试再修 bug，并用变异注入验证不会凑绿` | 强制 `impl-addendum` 测试先行 + 固定种子 + 4–6 个故障变异检验 |
| **独立架构审计 / 竞态排查** | `用 codex-astra-orchestrator 对当前未提交改动做只读对抗式审查，重点排查并发竞态、回滚安全与权限边界` | 跳过 writer，直接只读并发 `codex review` + `adversarial-review.md`（`xhigh`） |
| **音视频 / 前端视觉 QA** | `用 codex-astra-orchestrator 检查这段录屏/页面交互 bug，定位根因并用 Chrome DevTools 复现验证` | 利用 GPT-6.3 Astra 原生视频/音频理解 + CDP 浏览器核验 |

---

### GPT-6.3 Astra 推理档位与 API 兼容策略

固定使用 `gpt-6.3-astra`（**不支持** `reasoning.mode="pro"`、`service_tier="ultrafast"`、`effort="none"`；本编排禁用 `low`/`medium` 与易引发内部失控 fan-out 的 `ultra`）：

| 档位 | 显式 CLI 参数 / API 配置 | 适用场景 | 并发上限 |
| --- | --- | --- | --- |
| `high` | `-p astra-high -m gpt-6.3-astra -c model_reasoning_effort="high"` | 常规重活、聚焦重构、独立 Review、浏览器/音视频检查 | 2–4 |
| `xhigh` | `-p astra-xhigh -m gpt-6.3-astra -c model_reasoning_effort="xhigh"` | **默认甜点**：跨文件重构、复杂业务逻辑、棘手 Debug | 1–2 |
| `max` | `-p astra-max -m gpt-6.3-astra -c model_reasoning_effort="max"` | 架构审计、竞态/死锁、`xhigh` 卡住的硬瓶颈 | 1–2 |
| `persistent` *(API)* | Responses API `background=true` + `tools=[{"type":"clock"}]` + `deadline="24h"`（**不设 `effort`**） | 可自我验证的 24 小时级超长程迁移与前沿难题 | 1 |

---

### 目录结构

```text
codex-astra-orchestrator/
├── SKILL.md                              # 控制面编排规范、GPT-6.3 Astra 原则与已验证 CLI 模板
├── prompts/
│   ├── adversarial-review.md             # 对抗式审查提示词（结构化 JSON + 置信度评分）
│   ├── metaprompt-preface.md             # GPT-6.3 Astra 封闭规格编译器（独立判断 + 遇阻换路 + 去套话）
│   ├── metaprompt-impl-addendum.md       # 实现 / Debug / Testbench 强制约束附加项
│   └── metaprompt-ambiguity-check.md     # 派发前歧义扫描模板
├── assets/
│   ├── hero-banner.png                   # 仓库封面图
│   ├── architecture.png                  # 6 步闭环系统架构图
│   └── demo-workflow.gif                 # 终端全流程实战演示动图
├── README.md
└── LICENSE
```

---

## English

> **Zero-daemon pure Agent Skill** — Keep **Claude Code** or **Antigravity (Gemini 4 Carbon / Neon)** as a thin control plane for intent, decomposition, and acceptance, and delegate heavy coding, debugging, testbenches, and adversarial reviews to an isolated **GPT-6.3 Astra** worker pool.

### Why Separate Planning from Execution?

Real-world multi-agent practice and late-2026 benchmarks point to one clear division of labor:

- **Control Plane (Claude Code / Antigravity Gemini 4)** shines at ambiguous requirements, architectural tradeoffs, and concise human communication—without burning its context window on 50-file grep loops.
- **Execution Plane (Codex `gpt-6.3-astra`)** excels at sustained closed-spec implementation, debugging, native audio/video inspection, and task completion—once stripped of generic style boilerplate and bound by airtight specs.

### What Makes This Skill Useful

| Capability | Codex Astra Orchestrator | Raw Codex / Single-Agent Loops |
| --- | --- | --- |
| **Deployment** | **Pure Agent Skill (`SKILL.md` + 4 prompts)** — zero daemon, zero runtime, works in Claude Code & Antigravity | Manual copy-paste prompts every run |
| **Spec Compiler** | **Metaprompt closed specs**: write allow-list, frozen interfaces, `SPEC_CONFLICT` halt, zero style bloat | Loose prose invites drift or premature approval pauses |
| **GPT-6.3 Astra Tuned** | Aligned with [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra): independent judgment, obstacle pivoting, native audio/video, 24h persistent API note, bans `pro`/`ultrafast`/`none` | Legacy flags and outdated GPT-5 prompting habits |
| **Parallel Isolation** | Mandatory `--worktree` + isolated `mktemp -d` logs + `< /dev/null` stdin guard | Shared-file collisions, `--approve-for-me` + `-s` exit-2 crashes, stdin hangs |
| **Verification Gate** | Deterministic worktree tests + **4–6 fault mutation checks** + **Native & Adversarial JSON Dual Review** | Trusts worker self-reports or tautological tests |
| **Repair & Safety** | `codex exec resume <thread_id>` in the exact worktree (≤2 rounds); **human confirmation required** before merge/commit/push | Lost context or accidental main-branch edits |

### Quick Install

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g
```

Target specific hosts:

```bash
npx skills add IoriAkatsuki/codex-astra-orchestrator -g -a claude-code -a antigravity -y
```

### Reasoning Depth Policy (`gpt-6.3-astra`)

| Tier | Explicit CLI Flags / API Config | Best For | Concurrency |
| --- | --- | --- | --- |
| `high` | `-p astra-high -m gpt-6.3-astra -c model_reasoning_effort="high"` | Focused refactors, independent review, browser/audio/video QA | 2–4 |
| `xhigh` | `-p astra-xhigh -m gpt-6.3-astra -c model_reasoning_effort="xhigh"` | **Default sweet spot**: cross-file refactors, complex logic, tricky debugging | 1–2 |
| `max` | `-p astra-max -m gpt-6.3-astra -c model_reasoning_effort="max"` | Architecture audits, race conditions/deadlocks, `xhigh` bottlenecks | 1–2 |
| `persistent` *(API)* | Responses API `background=true` + `tools=[{"type":"clock"}]` + `deadline="24h"` *(omit `effort`)* | Multi-hour self-verifiable migrations & frontier problems | 1 |

### Requirements

- `codex-cli >= 0.172.0` (verified on `0.177.4`) with `astra-high`, `astra-xhigh`, and `astra-max` profiles configured for `gpt-6.3-astra`
- `git` (required for `--worktree` isolation)
- `python3` (safe metaprompt template assembly)

## License

[MIT](LICENSE)
