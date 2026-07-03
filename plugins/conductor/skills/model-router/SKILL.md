---
name: model-router
description: Route each task to the cheapest capable Claude model and escalate to the frontier tier only at genuine reasoning-inflection points. Use when deciding which model to run, when a task stalls or gets expensive, or when planning multi-step work a cheaper model could execute. Includes a plan-then-handoff pattern so a frontier model plans and a cheaper model executes — preserving premium tokens and weekly limits.
---

# Model Router

Premium reasoning models are expensive and rate-limited. Most work does not need them. Route each task to the right tier and reserve the frontier model for the few decisions that actually move the needle.

## The tiers (Claude lineup)
- **Haiku** — trivial/mechanical/high-volume: formatting, simple lookups, boilerplate.
- **Sonnet** — the default executor: well-specified edits, running a plan, standard code, summaries.
- **Opus** — the workhorse for real dev work: multi-file changes, standard debugging, refactors with a known shape.
- **Fable (Mythos-class, above Opus)** — reasoning ONLY: novel architecture, gnarly multi-file refactors, research synthesis, multi-step planning, the hard problem you've postponed. Expensive and rate-limited — spend it deliberately.

**Default LOW. Escalate UP only when the task hits a reasoning-inflection point.**

## Escalate to the frontier tier when
- A novel architecture/design decision, or an ambiguous multi-way trade-off.
- You've failed the **same** problem twice — the second failed attempt is the signal: stop guessing, bring in reasoning.
- Synthesizing across many sources, or planning a long multi-phase effort.
- A wrong call is expensive to reverse.

Stay LOW for: following an existing plan, mechanical execution, narrow well-specified tasks. **If you can resolve it by reading a file or looking at the artifact, you don't need the frontier tier.** This is deterministic: the same task should always get the same recommendation.

## Don't small-talk the expensive model
Every message re-sends the whole conversation at that model's price. Give the frontier model **one big brief** — full context, constraints, the thing you're afraid of — not twenty small turns. Iterating with it line-by-line is like hiring a symphony to play "Happy Birthday" forty times. Save the "thanks!" and the small tweaks for a cheaper tier.

## The plan-then-handoff pattern (the core move)
The frontier model is the chess player: it thinks several moves ahead and encodes the branches. A cheaper model makes the moves. Two ways to hand off:

1. **Sub-agent** — dispatch a one-shot agent on the higher tier for an isolatable hard sub-task; keep the main session cheap.
2. **Handoff + switch** — when the hard reasoning must live in the *main* session, have the frontier model write a handoff playbook, then **clear the conversation, switch to the cheaper model, and paste it.** The cheaper model then reasons fresh with a clean context instead of re-reading a huge history at premium prices.

A cheaper model with a good playbook beats an expensive model with no plan — at a fraction of the cost. (Use the `/conductor:handoff` command to generate one.)

## The handoff playbook template
```
GOAL: <one line>
CONTEXT: <only what's load-bearing — files, constraints, current state>
DO NEXT (in order):
  1. <exact action> — WHY: <reason> — EXPECT: <the result that means success>
  2. ...
IF <error/condition A> → <exact fix>     IF <B> → <exact fix>
DO NOT: <the traps the planner foresees>
STOP + ESCALATE BACK IF: <conditions that need real reasoning again>
```

## On the fallback classifier
Some frontier models run a safety classifier that can false-positive on benign bio/cyber content and silently fall back to a lower tier. **Retrying the same prompt in the same chat keeps tripping it.** Rephrase neutrally, or open a fresh chat. Don't argue with the classifier — it can't hear you.
