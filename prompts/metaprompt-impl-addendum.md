ADDITIONAL REQUIREMENTS — this task is IMPLEMENTATION + DEBUG + TEST/TESTBENCH. The Astra prompt you write must turn Astra into an executor of a closed specification, with zero room for creative latitude. It must contain all of the following as explicit, numbered sections:

A. Write scope: an exhaustive allow-list of files Astra may create or modify. Every other file is read-only. Creating files outside the list is forbidden.
B. Frozen interfaces: exact function signatures / module ports / CLI flags / data formats / register maps that must not change (names, types, widths, ordering, timing semantics).
C. Behavioral spec: required behavior stated as checkable rules (inputs → outputs, state transitions, timing/latency, error behavior, boundary values). No adjectives without a measurable criterion.
D. Forbidden actions: no new dependencies; no refactoring, renaming, reformatting, or "improvements" outside the required change; no extra features, options, abstractions, or fallback paths not in the spec; no weakening, skipping, or deleting existing tests/assertions; no editing tests to make them pass.
E. Mandatory order of work: (1) write the tests / testbench first, derived only from section C, covering every rule plus listed edge cases; (2) run them and confirm they fail for the expected reason; (3) implement the minimal change; (4) debug loop — for each failure, state the root cause with file:line before changing code; one hypothesis per change; (5) rerun the full acceptance commands.
F. Test / testbench requirements: list required cases (nominal, boundary, error, reset/initial state, and for hardware: clocking, reset polarity, back-pressure, randomized + directed stimulus with self-checking assertions and a pass/fail summary line). Tests must be deterministic (fixed seeds).
G. Acceptance commands: exact commands and the exact success signal (exit code / output line) that defines done.
H. Stopping and escalation: maximum debug iterations; when the spec is ambiguous, contradicts existing code, or cannot be met within scope, Astra must STOP and report SPEC_CONFLICT with evidence and the candidate resolutions — it must never pick one silently or work around it.
I. Output schema: (1) verdict DONE / SPEC_CONFLICT / BLOCKED; (2) files changed with one-line purpose each; (3) raw acceptance command output; (4) test case → spec rule traceability table; (5) deviations from spec (must be "none" or justified); (6) root causes found during debugging.

Do not soften any of these into recommendations; write them as binding requirements.
