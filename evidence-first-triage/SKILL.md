---
name: evidence-first-triage
description: Use when you think you found something, to decide if it is a real, reportable finding before investing in a report.
---

# Evidence-First Triage

A finding is not a vibe. Triage it against evidence before writing anything.

## The five questions

1. **Reproducible?** Can you trigger it again, from a clean state, following written steps? If not, you have an anecdote.
2. **In scope?** Asset and technique both allowed by the scope contract?
3. **Boundary crossed?** What security boundary failed — auth, tenancy, privilege, data confidentiality/integrity? "It looks wrong" is not a boundary.
4. **Impact concrete?** Who is harmed, how, with what data or action? Distinguish demonstrated impact from theoretical chaining.
5. **Evidence captured?** Request/response pairs, timestamps, account IDs, screenshots or video, before/after state.

## Verdicts

- **Reportable**: all five yes. Proceed to duplicate-check, then minimal-poc.
- **Needs proof**: boundary plausible but impact not demonstrated. Design the smallest safe experiment that proves it.
- **Informational / by-design risk**: no boundary crossed. Log it, move on; do not dress it up.
- **Out of scope**: stop testing it; note in hunt log.

## Rules

- Never inflate: claim only what evidence shows. Triage teams reward precision and punish speculation.
- One finding per root cause; do not split or merge to game severity.
- If you cannot explain the boundary in one sentence, you do not have a finding yet.
