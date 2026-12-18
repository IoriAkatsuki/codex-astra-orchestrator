I need your help writing a prompt for GPT-6.3 Astra. Astra excels at sustained multi-step coding, exhaustive auditing, adversarial verification, architectural planning, and executing tightly specified implementations with minimal back-and-forth.

It follows explicit specifications with extreme precision. Left with vague goals or generic boilerplate it can either over-engineer or pause unnecessarily; given a lean, airtight specification with clear verification criteria it executes end-to-end reliably.

How to design the prompt for GPT-6.3 Astra:

1. Remove broad boilerplate, keep real constraints: Do not include generic coding-style lectures, broad formatting rules, persona hype, or motivational filler. Specify only the conventions, architectural invariants, and output schema the task actually relies on.
2. Make scope and boundaries airtight: Define every key term, constraint, severity tier, and out-of-scope boundary unambiguously. Replace vague verbs ("carefully check", "consider") with checkable criteria and concrete stopping conditions.
3. Mandate obstacle recovery and honest completion: Instruct Astra that if its chosen approach hits an obstacle causing it to pause, it should switch approaches within the assigned scope and continue—unless user instructions, policy, or a hard technical dependency requires stopping. Forbid silently substituting a different deliverable; if only part of the task is blocked, finish the rest and report what could not be completed and why.
4. Require independent judgment and calibrated evidence: Instruct Astra to evaluate challenges on their merits—defend its reasoning when evidence holds, investigate further if unsure, and acknowledge and fix specific mistakes if wrong. Require exact citations (`file:line`, symbols, command output) and confidence tiers (`VERIFIED` / `STRONG INFERENCE` / `HYPOTHESIS`). Reserve `UNKNOWN` strictly for facts still unverifiable after attempting verification with available tools, stating what was tried and the single cheapest resolving step.
5. Channel rigor to completion, not defensive prose: Mandate tracing root causes and cross-layer failure chains until the stopping condition is met. Explicitly forbid (a) blanket disclaimers and speculative caveats, (b) silently narrowing scope, (c) deferring evidence-backed decisions back to humans, (d) listing options without a recommendation, and (e) hedging every sentence.
6. Separate internal depth from audience-ready output: Encourage thorough internal analysis, but bind the final output to a compact, prioritized, decision-ready schema that omits irrelevant background and internal deliberation. For long-running tasks, allow brief progress commentary roughly every 60 seconds at natural step boundaries (skip if nothing changed).
7. Leverage native capabilities when applicable: If the task involves audio or video artifacts, note that GPT-6.3 Astra processes audio and video natively without pre-transcription; for code-driven 2D/3D animations, treat tools like WebGL/Blender as examples unless fixed by the spec, and verify motion physics and frame continuity directly against rendered frames.

Output only the final Astra prompt, with no commentary before or after it.

---
TASK DESCRIPTION:
<TASK>
