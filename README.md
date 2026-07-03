# Conductor

A Claude Code plugin for people who keep running out of premium usage.

Frontier reasoning models (Opus, Fable) are expensive and rate-limited. Most work doesn't need them — but the moment a task *does*, you want the reasoning, not a cheaper model guessing. **Conductor** routes each task to the right tier and runs the discipline that makes the expensive tokens actually pay off.

It bundles three skills:

- **`model-router`** — a deterministic rubric for which tier to use (Haiku → Sonnet → Opus → Fable), when to escalate (novel architecture, the *second* failed attempt, cross-source synthesis, expensive-to-reverse calls), and the *plan-then-handoff* move: let the frontier model plan the chess game and a cheaper model make the moves.
- **`operating-loop`** — the build loop + hard gates that make agentic work fast and correct: retrieve before assuming, look before you spend, **two-strike / no guess-and-check**, show the artifact not a claim — plus a "default → why-it-misfires → compensation" map of the failure modes capable models fall into.
- **`/conductor:handoff`** — generates a handoff playbook (`GOAL → ordered steps with WHY + EXPECT → IF-error branches → escalate-back conditions`) so you can clear the conversation, switch to a cheaper model, and have it execute deterministically.

## Install

```
/plugin marketplace add Faxxom/claude-conductor
/plugin install conductor@conductor
```

Then the skills activate automatically when relevant, and `/conductor:handoff` is available on demand.

## Why the "plan-then-handoff" pattern

Iterating with an expensive model line-by-line re-sends the whole conversation at its price every turn. A cheaper model with a *good playbook* beats an expensive model with no plan, at a fraction of the cost. So: spend the frontier model on the reasoning (one big brief, plan several moves ahead, encode the branches), write it down, then hand execution to a cheaper tier or a fresh session.

## Credit

Distilled from hard-won practice and community discussion about using expensive models without wasting them. MIT licensed — take it, fork it, adapt the rubric to your own stack.
