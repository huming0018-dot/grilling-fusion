# Delivery & Supervision Pack Template (Phase 2)

Load this template **only** after the frontier is empty and the user has explicitly confirmed shared understanding. Scale to task size: for a small, single-step task, merge into one compact card; for a multi-step or unfamiliar-domain project, output all 4 modules below.

**Silent Self-Audit (before outputting):** Verify (1) every user-confirmed decision AND `[Default]` assumption appears in Module 1, (2) zero vague slogans or unmapped placeholders, and (3) every Red Flag in Module 3 maps 1-to-1 to a copy-paste snippet in Module 4.

---

## Module 1: Execution Prompt (Copy-Paste Ready)
Provide a single fenced block the user can paste directly into an LLM/agent:
- **Expert Role & Goal**: Exact specialist persona and concrete end-state.
- **Locked Decisions**: Bullet list of every settled decision (marking agent-proposed defaults as `[Default]`).
- **Anti-Goals (Do Not Do)**: Explicit boundaries, forbidden shortcuts, and out-of-scope traps.
- **Mandatory Self-Proof Rules** (embed verbatim or adapted):
  1. *Phase gate*: Complete only one phase at a time, then STOP and wait for user approval.
  2. *Decision-trace table*: End every phase with a table mapping `Settled Decision -> Where/How Implemented -> Any Gap`.
  3. *Black-box proof*: Include at least 1 normal example + 1 edge-case example showing concrete input/output a non-expert can sanity-check.
  4. *Honesty check*: List any remaining assumptions, the #1 place this output could fail, and a 1-minute manual check.

## Module 2: Phased Task Cards & Execution Plan
Break execution into **2–5 ordered phases** (1 card for small tasks). Each phase card specifies:
- **Phase N — `<Title>`**
  - **Input**: What the user supplies or carries over from Phase N-1.
  - **Deliverable**: Exact concrete artifact(s) the LLM must produce.
  - **Gate (`STOP & WAIT`)**: The 1–3 observable checks the user verifies before saying "proceed to Phase N+1".

## Module 3: Layman Acceptance Gates & Red Flags
Write checks that require **zero domain expertise** to verify:
- **Pass Criteria**: Observable facts (e.g., "Decision-trace table has zero missing rows", "Edge-case example matches your rule X", "Output opens/runs without placeholder text").
- **Red Flags (Laziness / Hallucination Signals)**: 3–5 concrete warning signs specific to this task (e.g., `TODO`/`...` placeholders, silently dropping a locked constraint, skipping the black-box sample, over-engineering outside Anti-Goals).

## Module 4: One-Click Correction Snippets
Map **1-to-1** to the Red Flags above—short, ready-to-paste pushback prompts the user can send whenever the LLM slips:
- **If `<Red Flag>`** → Copy & send: `> "<direct correction instruction referencing the violated rule>"`
