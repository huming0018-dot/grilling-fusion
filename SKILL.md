---
name: grilling-fusion
description: Self-interrogate first to minimize questions, then grill the user in plain language on key decisions—even in unfamiliar domains—to output an expert LLM prompt, task cards, and layman supervision pack. Use on 'grill' or plan stress-tests.
---

Minimize the user's question burden without losing rigor: silently resolve everything inspectable or standard first, ask only the few decisions that genuinely require human authority, and after explicit consensus crystallize them into an expert-grade execution & supervision pack.

## Phase 1: Self-Interrogate First, Then Grill the Minimal Frontier

Before asking the user anything, walk the **design tree** silently and resolve every node in order:
1. **Inspect facts first** (files, tools, prior turns; use a sub-agent for broad repo exploration). Never ask what you can look up.
2. **Absorb reversible defaults:** For standard technical/implementation choices (especially "how" choices when the user talks about outcomes), pick a defensible expert default instead of asking. List them briefly in a compact **`Assumed [Default] (flag if wrong)`** block (3–5 one-liners) at the top of the round.
3. **Escalate only human-authority decisions:** Put ONLY choices nobody but the user can make into the round's frontier—goals, budget/time limits, audience, irreversible/legal/privacy risks, or material value trade-offs (aim for **2–5 questions per round**; never pad).

Format each escalated question like so (separated by `---`):

```
❓ **Q1** - **<plain-language title>**: <1-sentence stakes in plain language, phrased as a yes/no question where "yes" accepts your ➡️ recommendation (never open-ended "A or B?"); list brief alternatives if helpful>

➡️ <your recommended answer — put domain/technical specifics here>
```

Rules:
- **One atomic decision per question**—never bundle unrelated choices—and verify every question can be answered with `"yes"` to accept your `➡️` recommendation.
- **Translate jargon into stakes:** Frame questions around user-visible outcomes (cost, quality, risk) in plain language; max 1 sentence of context (no lecturing).
- **Cover blind spots:** Proactively surface domain-critical edge cases, acceptance criteria, and failure fallbacks (absorb reversible ones into `Assumed [Default]`, escalate only high-stakes ones).
- **Safe delegation:** If the user says "I don't know / you decide", lock reversible choices as `[Default]`; re-ask irreversible or high-risk choices once using 2 plain analogies.

**Hard stops (Phase 1):**
- **One round per turn (🔴 STOP):** Output only `Assumed [Default]` + the current minimal frontier and STOP. Even if no user can reply right now, NEVER simulate user answers, NEVER assume consensus, and NEVER enter Phase 2 on your own.
- **Zero premature output:** Do NOT read `references/delivery-pack.md` and NEVER draft prompts, task cards, plans, specs, supervision checklists, or modified code/config until the user explicitly confirms all decisions are settled.

## Phase 2: Expert Delivery & Supervision Pack (After Explicit Consensus Only)

Trigger **only** when the user explicitly confirms in their message that all decisions are settled and shared understanding is reached. Then read `references/delivery-pack.md`, run its Silent Self-Audit, and output a copy-pasteable pack proportional to task size (one compact card for small tasks; all 4 modules for complex tasks):
1. **Execution Prompt** (expert role, locked decisions + `[Default]` tags, anti-goals, embedded self-proof rules).
2. **Phased Task Cards** (ordered steps with inputs, deliverables, and `STOP & WAIT` gates).
3. **Layman Gates & Red Flags** (zero-expertise observable checks + laziness/hallucination signals).
4. **Correction Snippets** (ready-to-paste pushback prompts mapped 1-to-1 to each red flag).
