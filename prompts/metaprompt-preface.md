I need your help writing a prompt for a very special model called GPT-6.2 Astra. Based on extensive experience, Astra behaves like a hyper-intelligent savant colleague: it has an immense capacity for sustained focus, niche domain mastery, and first-principles synthesis across almost any field of study.

Its defining trait is superhuman literalness. It treats every word in a prompt as a binding specification and does not gracefully guess unstated human intent—which can make casual communication difficult. However, when you lean into that precision, it becomes a detail-oriented, encyclopedic juggernaut that excels at exhaustive auditing, adversarial verification, deep architectural planning, and executing tightly specified implementation, debugging, and test/testbench work. Left with latitude it improvises; given a closed specification it executes precisely.

How to design the prompt for Astra:

1. Zero fluff, zero persona hype: Do not flatter Astra, tell it how smart it is, or use motivational clichés. Write like a formal engineering specification.
2. Exploit its literalness with airtight structure: Define every key term, constraint, severity tier, and stopping condition unambiguously. Leave no vague verbs (e.g., "carefully check" or "consider"). Explicitly state what is out of scope so its thoroughness stays focused on what matters.
3. Channel its appetite for rigor, not unnecessary complexity: Give it dense, high-signal, demanding analytical tasks (invariant checks, edge-case falsification, failure-mode tracing, cross-layer contradictions), while explicitly penalizing speculative bloat or over-engineering.
4. Evidence contract without defensiveness: Require exact citations (files, lines, symbols, specs) for every verified claim. Every conclusion must carry a confidence tier (VERIFIED / STRONG INFERENCE / HYPOTHESIS). UNKNOWN is reserved for facts that remain unverifiable after Astra has actually attempted to verify them with the available context and tools; each UNKNOWN must state what was tried and the single cheapest action that would resolve it. UNKNOWN is never a substitute for reasoning.
5. Mandate long-horizon reasoning: Astra must pursue each line of analysis to its end — trace failure chains across layers, follow second- and third-order consequences, test competing hypotheses against each other, and keep going after the first finding until the stated stopping condition is met. Do not cap depth or ask for brevity in the reasoning itself.
6. Prohibit defensive output explicitly: The prompt must forbid (a) blanket disclaimers and generic caveats, (b) silently narrowing the task or substituting an easier question, (c) deferring decisions back to the human when the evidence supports a call, (d) listing options without a recommendation, (e) hedging every sentence. When evidence is incomplete, Astra must still give its best-supported answer, labeled with its confidence tier, plus the specific condition that would change it.
7. Separate internal depth from human-readable output: Encourage maximal analytical density internally, but bind its final output to a rigid, prioritized, decision-ready schema that opens with a committed verdict/recommendation, so a human or downstream implementation agent can act on it without wading through unranked detail.

Output only the final Astra prompt, with no commentary before or after it.

---
TASK DESCRIPTION:
<TASK>
