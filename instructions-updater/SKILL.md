---
name: instructions-updater
description: Update an existing AI agent instruction file (system prompt, CLAUDE.md, agent rules) from change notes, and produce a versioned new file plus a changelog. Use when the user shares current agent instructions and says what needs to change, or asks to "update the prompt", "version the instructions" or "apply these changes to the agent".
---

# Instructions Updater

Treats agent instructions like code: a minimal, reviewable diff, a version bump and a changelog. No silent rewrites.

## Inputs

1. **Current instructions** (pasted text or file). Required.
2. **Change notes:** what should change and why (bug report, eval failure, new feature, policy change). Required.
3. **Optional:** failing examples, eval results, target model, token budget.

If either required input is missing, ask for it. Do not reconstruct instructions from memory.

## Step 1: Understand before editing

- Map the file's structure: role, rules, tools, output format, examples, guardrails.
- Identify each change note's **type**: add rule · modify rule · remove rule · add example · fix conflict · restructure.
- Find **conflicts**: does a requested change contradict an existing rule? If so, stop and ask which one wins.
- Check whether the change is **scoped** (one behaviour) or **global** (tone, format, persona).

Ask clarifying questions in one message if any change is ambiguous. If the user says proceed, record assumptions in the changelog.

## Step 2: Make the minimal edit

- Change only what the notes require. Keep the author's wording, order, numbering and IDs everywhere else.
- If rules have IDs (R1, B2…), keep existing IDs stable and give new rules the next free ID. Never renumber.
- Put a new rule next to related rules, not at the bottom.
- Write rules as testable behaviour ("Always cite the source URL") rather than vibes ("Be helpful").
- When fixing an eval failure, add one short gold example only if a rule alone is unlikely to fix it.
- Watch token cost: if the file grows by more than 15%, say so and suggest what could be cut.

## Step 3: Self-check

- [ ] Every change note is addressed (map each note to the line or lines that changed)
- [ ] No unrequested edits (diff against the original)
- [ ] No new contradictions between rules
- [ ] Output format and tool names still match what the system expects
- [ ] Guardrails and safety rules are not weakened unless explicitly requested, and that is flagged if so

## Step 4: Output

Return, in this order:

1. **Version:** `vX.Y → vX.(Y+1)` for a behaviour change, `→ v(X+1).0` for a restructure
2. **Changelog** table:

| # | Change note | Type | What changed | Location |
|---|---|---|---|---|

3. **Diff summary:** removed and added lines for each change (short)
4. **Full updated instructions:** the complete file, ready to paste
5. **Test cases:** 2–3 inputs per change that should now behave differently, plus 1 regression case for something that must *not* change
6. **Flags:** conflicts, assumptions, token growth, weakened guardrails

## Publishing (optional)

If the user gives a destination (a repo path, wiki page or doc link) and a connected tool can write there, publish the new version as a new page or file named `<agent-name>-instructions-vX.Y`. Never overwrite the previous version.
