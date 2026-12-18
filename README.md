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
  <b>零守护进程 · 纯 Agent Skill · 专治多 Agent 改爆仓库、测试凑绿与 Token 烧穿</b><br>
  让 <b>Claude Code</b> 或 <b>Antigravity（Gemini 4 Carbon / Neon）</b> 专职需求澄清、规格编译与验收，<br>
  把重型编码、变异测试闭环与对抗式 JSON 审查交给隔离的 <b>GPT-6.3 Astra</b> 后台 Worker 池。
</p>

<p align="center">
  <a href="#中文">简体中文</a> ·
  <a href="#核心爆点相比同类开源方案我们强在哪">核心爆点与对比</a> ·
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

### 核心爆点：相比同类开源方案，我们强在哪？

> 同样是「让 Claude / Gemini 指挥 Codex 干活」，为什么很多插件、MCP Bridge 和重型框架在 Demo 里看着很酷，一上真实仓库就开始**越界改代码、测试凑绿、并发冲突、Token 烧穿**？

<p align="center">
  <img src="assets/vs-others.png" alt="Head-to-Head Comparison: Codex Astra Orchestrator vs Official CC Plugins vs MCP Bridge/tmux vs Raw CLI" width="100%">
</p>

#### 1. 不是「传话筒」，而是「Metaprompt 封闭规格编译器」
- **别人的做法**：不管是单宿主插件还是 MCP 桥接，大多直接把用户口头需求转发给 Codex——Worker 靠猜补齐模糊边界、顺手重构无关文件、遇坑悄悄降级需求。
- **我们的打法**：派发前强制经过 4 份工程 Prompt 编译器（`metaprompt-preface` + `metaprompt-impl-addendum` + `metaprompt-ambiguity-check`），锁定**文件写入白名单**、冻结公有签名、提前扫清歧义，并规定撞到规格冲突必须立即回报 `SPEC_CONFLICT` 停机，绝不脑补。
- **专为 GPT-6.3 Astra 去毒**：直接对齐 [OpenAI GPT-6.3 官方指南](https://developers.openai.com/zh-Hans/api/docs/guides/latest-model)，彻底剔除 GPT-5 时代“保持代码整洁/避免冗余”等泛泛风格套话（官方实证会拖慢并过度束缚 GPT-6.3），把推理预算留给独立判断与遇阻换路。

#### 2. 「零信任验收 + 变异注入」，专治 AI 写测试「凑绿」
- **别人的做法**：几乎所有同类编排器看到 Worker 回报 `All tests passed` 就放行，结果 AI 偷偷把断言改成迎合 Bug 的“同义反复测试（Tautological Green）”。
- **我们的打法**：控制面**绝不轻信 Worker 自述**，亲自进入对应 worktree 重跑确定性构建与测试；针对测试套件 / 硬件 RTL Testbench，强制注入 **4–6 个真实故障变异（Mutation Check）**——故意把实现改坏，证明测试**抓得住错**才算真正验收通过。

#### 3. 独立异构「原生 + 对抗式 JSON 双 Review」+ 同上下文无损返修
- **别人的做法**：单一模型自查自审，或者只做一段口语化 Review；发现问题后再开新会话让 AI 修，上下文全丢、越改越歪，甚至陷入死循环。
- **我们的打法**：另起独立只读 `gpt-6.3-astra` 会话并发执行 **原生 `codex review`** 与 **对抗式结构化审查 `adversarial-review.md`**（输出严格 JSON + `0–1` 置信度评分 + 反证要求）。控制面逐条核实 `CONFIRMED / UNCERTAIN / FALSE_POSITIVE` 滤掉误报，只把实锤根因通过 `codex exec resume <thread_id>` **原地送回同一 worktree 无损返修（硬上限 ≤2 轮）**。

#### 4. 0 守护进程、0 MCP、跨三大主流宿主通吃
- **别人的做法**：`openai/codex-plugin-cc` 绑死 Claude Code 插件生态；MCP Bridge 方案要额外维护常驻 Node/Python 服务；`oh-my-codex` 等 tmux 框架依赖重型状态机与钩子，中断后残留僵尸会话。
- **我们的打法**：**0 常驻服务、0 运行时依赖、0 进程污染**——整个项目就是 1 份 `SKILL.md` + 4 份可审计的 `.md` 模板。一条 `npx skills add` 同时在 **Claude Code + Antigravity（Gemini 4 Carbon / Neon）+ Gemini CLI** 生效，卸载零残留。

#### 5. 把 Codex CLI + GPT-6.3 Astra 的真实线上暗坑焊死进硬规则
不是纸上谈兵的理想流程，而是把 `codex-cli 0.177.4` + `gpt-6.3-astra` 实测踩过的坑全部变成强约束：
- 避开 `--approve-for-me` 与 `-s workspace-write` 同时传直接 **exit 2 崩溃**的 CLI 互斥坑；
- 并行后台任务强制 `--worktree` + 独立 `mktemp -d` 日志目录 + `< /dev/null` 防止 **stdin 挂死**与多 Worker 互踩文件；
- 显式拦截 GPT-6.3 不兼容参数（`reasoning.mode="pro"`、`service_tier="ultrafast"`、`effort="none"`），并禁止默认开 `ultra` 防止内部失控 fan-out 烧干预算，同时标明 24h `persistent`（Responses API）安全边界；
- 合并 / 提交 / 推送前强制触发**人类确认闸门**，绝不静默污染 `main`。

---

### 为什么把「规划领队」和「代码执行」拆开？

2026 年底社区实测与多模型对比（如 Agent Arena 与多 Agent 分工实战）形成了一个清晰共识：

- **控制面（Claude Code / Antigravity Gemini 4 Carbon & Neon）**：擅长理解模糊意图、做产品与架构权衡、阅读交互反馈以及把变更讲清楚——保持上下文干净，不把 Token 浪费在 50 个文件的 grep 与多轮试错上。
- **执行面（Codex `gpt-6.3-astra`）**：一旦拿到边界清晰的封闭规格，在长程重构、复杂业务逻辑、棘手 Debug、原生音视频核验与任务收尾上极稳。

---

### 架构与 6 步闭环

<p align="center">
  <img src="assets/architecture.png" alt="6-Step Autonomous Orchestration Architecture" width="100%">
</p>

1. **拆分（Decompose）**：仅在零同文件写冲突时拆成 2–4 个并行子任务，否则单 Worker；主 Agent 上下文保持轻薄。
2. **规格化编译（Metaprompt）**：通过 `prompts/metaprompt-preface.md`（实现类必加 `metaprompt-impl-addendum.md`，可选 `metaprompt-ambiguity-check.md`）生成封闭工程规格，锁定写入白名单与验收命令。
3. **隔离派发（Isolated Worktree）**：后台异步并发启动 `codex exec -m gpt-6.3-astra --approve-for-me --worktree`，天然规避冲突与 stdin 卡死。
4. **确定性验收 + 变异检测（Verify & Mutate）**：控制面直接在对应 worktree 内跑构建与测试；对测试/RTL Testbench 注入 4–6 个典型故障验证测试有效性。
5. **独立双模式 Review（Dual Review）**：另起只读 `gpt-6.3-astra` 会话执行原生 `codex review` 与对抗式审查 `prompts/adversarial-review.md`（结构化 JSON + 置信度），逐条核实 `CONFIRMED` / `UNCERTAIN` / `FALSE_POSITIVE`。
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
│   ├── vs-others.png                     # 同类方案横向硬核对比图
│   ├── architecture.png                  # 6 步闭环系统架构图
│   └── demo-workflow.gif                 # 终端全流程实战演示动图
├── README.md
└── LICENSE
```

---

## English

> **Zero-daemon pure Agent Skill** — Keep **Claude Code** or **Antigravity (Gemini 4 Carbon / Neon)** as a thin control plane for intent, closed-spec compilation, and verification, and delegate heavy coding, debugging, testbenches, and adversarial reviews to an isolated **GPT-6.3 Astra** worker pool.

### Why This Repo Instead of Other Orchestrators?

Most multi-agent setups—whether single-host plugins (`openai/codex-plugin-cc`), custom MCP bridges, or heavy tmux frameworks (`oh-my-codex`)—fail on the same real-world failure modes: **loose prompt pass-through, tautological green tests, single-perspective reviews, runtime bloat, and brittle CLI flags.**

`codex-astra-orchestrator` solves all five without running a single daemon:

1. **Metaprompt Closed-Spec Compiler (Not a Prompt Relay)** — Every non-trivial task is compiled through 4 battle-tested prompt templates locking down a **write allow-list**, frozen public interfaces, an upfront ambiguity audit, and immediate `SPEC_CONFLICT` halt on contradictions—while stripping legacy GPT-5 style boilerplate that makes **GPT-6.3 Astra** over-cautious or stall.
2. **Zero-Trust Verification + Mutation Anti-Cheat** — The control plane never trusts a worker's `"all tests passed"` claim. It re-runs deterministic builds/tests directly in each `--worktree`, and for test suites / RTL testbenches injects **4–6 intentional fault mutations** to prove the tests actually catch bugs.
3. **Dual Review (Native + Adversarial JSON) + Lossless `exec resume`** — An independent read-only `gpt-6.3-astra` session runs native `codex review` alongside `prompts/adversarial-review.md` (structured JSON + confidence scores). Only verified `CONFIRMED` findings are sent back into the exact same worktree via `codex exec resume <thread_id>` (hard cap ≤2 rounds).
4. **Zero Daemon, Zero MCP, Cross-Host Native** — Pure `SKILL.md` + 4 `.md` prompt compilers. One `npx skills add` command works identically across **Claude Code, Antigravity (Gemini 4 Carbon/Neon), and Gemini CLI**—no background servers, no orphaned tmux panes, zero uninstall residue.
5. **Production `codex-cli` + GPT-6.3 Astra Footguns Hard-Coded Out** — Verified on `codex-cli 0.177.4`: avoids the `--approve-for-me` + `-s` exit-2 conflict, enforces `mktemp -d` logs + `< /dev/null` stdin guards + `--worktree` isolation, blocks incompatible GPT-6.3 options (`pro` / `ultrafast` / `none`) and runaway `ultra` fan-out, and documents the 24h `persistent` Responses API boundary.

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
