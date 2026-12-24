# PM Workbench

Claude skills that turn everyday product management work into repeatable, reviewable workflows.

> 🚧 **2 of 5 skills shipped.** Generic versions of the skills I use day to day are added one at a time. All examples use fictional data.

## Why
Most PM writing follows the same patterns: PRDs, briefs, epics, decks. Encoding those patterns as skills gives consistent structure, built-in quality checks and much less blank-page time, while the PM keeps the judgment calls.

## Skills
| Skill | What it does | Status |
|---|---|---|
| [`prd-writer`](prd-writer/SKILL.md) | Drafts a PRD from a problem statement at three depths (Lite, Standard, AI/agent), with testable requirements, safety boundaries, an eval plan and built-in quality gates. [Example output](prd-writer/examples/example-prd.md) | ✅ Available |
| [`instructions-updater`](instructions-updater/SKILL.md) | Treats agent instructions like code: minimal diff, stable rule IDs, version bump, changelog and regression test cases | ✅ Available |
| `product-brief` | Turns rough notes into a one-page product brief for stakeholder alignment | Planned |
| `epics-from-brief` | Breaks an approved brief into epics and user stories with acceptance criteria | Planned |
| `branded-deck` | Builds a slide deck from a brief using a consistent visual template | Planned |

## How it was made

| | |
|---|---|
| **My contribution** | These are generic versions of skills I use day to day. I chose the workflows and the quality checks. |
| **Development** | AI-assisted, under my direction. |
| **AI in the product** | **Yes.** Each skill is a set of instructions that Claude follows, so results vary from run to run. |
| **Evidence and docs** | [One example PRD](prd-writer/examples/example-prd.md) written with the skill. No tests or evals yet. |

## How to use
Each available skill has its own folder with a `SKILL.md`. Copy the folder into your Claude skills directory, or upload it in Claude settings.

## Author
[Lakshmi Prasanna](https://lakshmiprasanna93.github.io) · Senior PM building enterprise admin platforms and AI agents
