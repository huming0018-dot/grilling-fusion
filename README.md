# grilling-fusion

An agent skill for stress-testing plans and ideas with minimal user burden: silently resolve inspectable facts and reversible defaults first, grill the user in plain language only on decisions that require human authority, and—after explicit consensus—crystallize everything into an expert-grade execution and layman supervision pack.

## How It Works

### Phase 1 — Self-Interrogate First, Then Grill the Minimal Frontier
1. **Inspect facts first**: Never ask what can be verified from files, tools, or prior context.
2. **Absorb reversible defaults**: Pick defensible defaults for standard implementation details and surface them briefly in an `Assumed [Default] (flag if wrong)` block.
3. **Escalate only human-authority decisions**: Ask 2–5 atomic, plain-language yes/no questions per round where `"yes"` accepts the recommended `➡️` option.
4. **Hard stops**: One round per turn; never simulate answers or emit plans/code before explicit consensus.

### Phase 2 — Expert Delivery & Supervision Pack
Triggered only after the user confirms all decisions are settled, using [`references/delivery-pack.md`](references/delivery-pack.md):
1. **Execution Prompt** — Copy-pasteable prompt with locked decisions, `[Default]` tags, anti-goals, and self-proof rules.
2. **Phased Task Cards** — Ordered phases with inputs, deliverables, and `STOP & WAIT` gates.
3. **Layman Gates & Red Flags** — Zero-expertise observable checks and laziness/hallucination signals.
4. **Correction Snippets** — 1-to-1 ready-to-paste pushback prompts for each red flag.

## Repository Structure

```text
.
├── SKILL.md                      # Core skill instructions (Phase 1 & Phase 2 rules)
├── references/
│   └── delivery-pack.md          # Phase 2 delivery & supervision pack template
└── README.md
```

## Usage

Install or copy `SKILL.md` and `references/delivery-pack.md` into your agent's skills directory as `grilling-fusion`, then invoke it when asking an agent to grill or stress-test a plan (e.g. *"grill me on this plan"*).
