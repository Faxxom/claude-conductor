---
name: handoff
description: Write a handoff playbook so a cheaper model — or a fresh session — can execute the current work deterministically. Use after the reasoning is done and you want to preserve premium tokens by clearing context and switching to a cheaper model to execute.
argument-hint: "[what to hand off]"
---

Produce a **handoff playbook** for: **$ARGUMENTS** (if empty, for the current task/plan).

Use EXACTLY this structure — nothing else:

```
GOAL: <one line>
CONTEXT: <only what's load-bearing — files, constraints, current state; no history dump>
DO NEXT (in order):
  1. <exact action> — WHY: <reason> — EXPECT: <the result that means success>
  2. ...
IF <error/condition A> → <exact fix>     IF <B> → <exact fix>
DO NOT: <the specific traps you foresee>
STOP + ESCALATE BACK IF: <the conditions that genuinely need frontier-level reasoning again>
```

Rules:
- It must be executable with **no further reasoning** — a cheaper model should be able to run each step and hit the branches without judgment calls. If a step needs a judgment call, either resolve it now or move it under "STOP + ESCALATE BACK IF."
- Keep CONTEXT minimal and load-bearing. The whole point is to avoid re-sending a huge history at premium prices.
- End by telling the user, in one line: **clear the conversation, switch to the cheaper model, paste this playbook.**
