---
name: prd-writer
description: Draft a product requirements document (PRD) from a problem statement, rough notes or a brief. Use when the user asks for a PRD, product spec, requirements doc, or "write up this feature", including AI/agent features that need evals, guardrails and human-in-the-loop design.
---

# PRD Writer

Turns a problem statement or rough notes into a decision-ready PRD. The PM keeps the judgment calls; the skill supplies structure, gap-checks and quality gates.

## Step 1: Gather context before drafting

Do not draft from a one-line prompt. Check what is known and ask, in a single message, only for what is missing:

| Must have | Ask if missing |
|---|---|
| Problem and who has it | "Who hits this problem, how often, and what do they do today?" |
| Evidence | "What data, tickets, calls or quotes show it's real?" |
| Primary user / persona | "Who is the primary user? Role, context, constraints" |
| Success metric | "How will we know it worked? One north-star metric" |
| Constraints | "Deadlines, tech, legal, pricing or dependency constraints?" |
| AI feature? | "Does this use an LLM or agent? If yes: what does it decide vs. what does the user decide?" |

If the user says "just draft it", proceed and list every assumption in an **Assumptions** block at the top, tagged `[ASSUMPTION]`.

## Step 2: Pick the template depth

- **Lite** (small enhancement, < 2 sprints): Problem · Users · Goals & metrics · Requirements · Non-goals · Open questions
- **Standard** (new feature): Lite + Solution · Scope · Risks · Rollout
- **AI / agent** (any LLM in the loop): Standard + Why AI · Human control & safety · Evaluation plan · Cost & latency

Say which depth you chose and why in one line.

## Step 3: Draft using this structure

```
# PRD: <Feature name>

| Owner | Status | Version | Last updated |

## Problem
- Today's workflow (as a step chain: A → B → C → breaks)
- Where it breaks (2–4 bullets)
- Evidence (numbers, sources)
- Job to be done: one sentence

## Users
- Primary persona: role, context, constraints
- Secondary users (if any)

## Goals & metrics
- North-star metric
| Metric | Baseline | Target |
- Fails regardless: conditions that block launch even if targets are met

## Scope
- v1 in scope
- Expansion criterion: what must be true before scope grows

## Non-goals
## Solution (flows, key screens, states incl. empty / error / loading)
## Requirements
| ID | Requirement | Priority (P0/P1/P2) | Acceptance criteria |

## [AI only] Why AI (not rules)
## [AI only] Human control & safety
- What the model may do, may never do, and what the user always decides
- Boundaries as IDs (B1, B2…) so they can be tested
## [AI only] Evaluation plan
| Metric | Target | How measured (golden set / human review / online) |
- Golden set: size, composition, edge cases, adversarial cases
## [AI only] Cost & latency
- Calls per task, tokens per call, model tier, cost per task at target volume

## Risks & trade-offs
| Risk | Likelihood | Impact | Mitigation |
## Rollout
| Phase | Scope | Exit criteria |
## Open questions (owner + due date)
```

## Step 4: Quality gates (check before returning)

- [ ] Every requirement has testable acceptance criteria (no "fast", "intuitive", "robust" without a number)
- [ ] Every goal has a baseline or says "baseline TBD: <how we'll get it>"
- [ ] Non-goals list at least 3 things a stakeholder might assume are in scope
- [ ] Every P0 maps to the problem; flag any requirement that doesn't
- [ ] Error, empty and permission-denied states are covered
- [ ] AI PRDs: every safety boundary has an ID and an eval metric at 100%
- [ ] AI PRDs: there is a "fails regardless" launch blocker
- [ ] No invented data: unknown numbers are marked `TBD` with an owner

Report the gate results in 1–3 lines after the PRD, listing anything that failed and why.

## Style

- Bullets and tables over prose; no preamble
- Lead with the decision, then the reasoning
- Use the user's terminology; don't rename their features
- Keep the persona consistent throughout

See `examples/example-prd.md` for a filled-in AI/agent PRD (fictional product).
