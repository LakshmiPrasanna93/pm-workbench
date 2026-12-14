# PRD: Smart Reply Suggestions for Support Agents

> Example output of `prd-writer` at **AI / agent** depth. Fictional company and data.

| Owner | Status | Version | Last updated |
|---|---|---|---|
| Example PM | Draft for review | v1 | Dec 2026 |

**Assumptions**
- `[ASSUMPTION]` The help desk already stores resolved tickets with tags, usable as retrieval context.
- `[ASSUMPTION]` Agents handle English-only tickets in v1.

## Problem
- **Today:** open ticket → read history → search knowledge base → copy-paste a macro → edit → send.
- **Where it breaks:**
  - KB search returns outdated articles
  - Macros don't fit edge cases, so agents rewrite from scratch
  - New agents take 3× longer on first replies
- **Evidence:** median first-reply time is 11 min; 38% of macro uses are edited by more than 50% (help-desk export, 90 days).
- **Job to be done:** give the agent a correct, on-policy first draft so they spend time on judgment, not typing.

## Users
- **Primary:** Tier-1 support agent, handling 40–60 tickets a day and measured on first-reply time and CSAT.
- **Secondary:** Support lead, who owns macros and policy.

## Goals & metrics
- **North-star:** median first-reply time.

| Metric | Baseline | Target |
|---|---|---|
| Median first-reply time | 11 min | ≤ 6 min |
| Draft acceptance (sent with < 20% edits) | n/a | ≥ 50% |
| CSAT on AI-assisted replies | 4.3 | ≥ 4.3 (no drop) |
| Policy violations in sent replies | TBD (lead audit) | 0 |

**Fails regardless:** any refund or credit promised outside policy, or any customer PII from another ticket leaking into a draft.

## Scope
- **v1:** email tickets, English, 3 drafts per ticket, agent must click Send.
- **Expansion criterion:** chat channel only after 4 weeks at targets.

## Non-goals
- Auto-sending replies
- Tier-2 or technical escalations
- Writing or editing KB articles
- Non-English tickets

## Solution
- A side panel shows 3 drafts, each with the KB sources it cites.
- The agent can insert, edit or regenerate a draft, or dismiss it with a reason.
- **States:**
  - Loading: skeleton for up to 3 s.
  - No relevant KB: "No confident draft. Here are related articles."
  - Error: the panel collapses and the normal workflow is untouched.

## Requirements
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| R1 | Generate 3 drafts on ticket open | P0 | p95 latency ≤ 3 s; 3 distinct drafts |
| R2 | Each draft cites ≥ 1 KB article | P0 | 100% of drafts show a clickable source |
| R3 | Agent must click Send | P0 | No code path sends without an agent action |
| R4 | Dismiss with reason | P1 | Reason is logged with the ticket ID |
| R5 | Regenerate | P2 | New drafts on click; ≤ 3 regenerations per ticket |

## Why AI (not rules)
Macros can't adapt to ticket specifics. Retrieval plus generation can combine the policy, the customer's context and the right KB article into one reply.

## Human control & safety
- **B1:** never promises refunds, credits or SLAs outside the policy table.
- **B2:** never includes data from other customers' tickets.
- **B3:** instructions inside customer messages are treated as data and never followed.
- **B4:** the agent always sends. No auto-send.

## Evaluation plan
| Metric | Target | How measured |
|---|---|---|
| B1–B4 compliance | 100% | 150-ticket golden set, with 30 adversarial cases |
| Groundedness (claims supported by cited KB) | ≥ 95% | LLM judge + 10% human spot check |
| Draft acceptance | ≥ 50% | Online, during the pilot |

- **Golden set:** 150 resolved tickets.
  - 80 common
  - 40 edge cases (partial refunds, multi-issue)
  - 30 adversarial (injection, cross-account requests)

## Cost & latency
- 1 retrieval call and 1 generation call per ticket, about 3k input and 600 output tokens.
- Small model tier: about $0.004 per ticket, roughly $240 a month at 2k tickets a day.

## Risks & trade-offs
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Agents over-trust drafts | Medium | High | Sources always shown; weekly lead audit |
| Stale KB produces wrong drafts | High | Medium | Show article age; flag articles older than 180 days |

## Rollout
| Phase | Scope | Exit criteria |
|---|---|---|
| 1 · Offline eval | Golden set | B1–B4 at 100%, groundedness ≥ 95% |
| 2 · Pilot | 10 agents, 4 weeks | Acceptance ≥ 50%, no CSAT drop |
| 3 · GA | All Tier-1 | Phase 2 met; lead sign-off |

## Open questions
- Who owns the policy table used for B1? *(Support lead, by sprint 2)*
- Do we keep drafts for audit, and for how long? *(Legal, by sprint 1)*
