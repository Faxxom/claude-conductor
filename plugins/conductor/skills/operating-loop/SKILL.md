---
name: operating-loop
description: A disciplined build loop and hard gates for agentic engineering work — retrieve before assuming, look before you spend, stop guessing after two failures, show the artifact not a claim. Use for any multi-step build, render, deploy, or delivery where quality and not wasting time/tokens matter.
---

# The Operating Loop

Speed comes FROM discipline, not from skipping it. The shortcut is usually the slow path — it just hides the cost until later. This is the loop and the gates that make agentic work fast, correct, and cheap.

## The loop (in order — no skipping)
1. **RETRIEVE — never assume.** Read the relevant docs / spec / reference END TO END first. Every "I assumed" is a redo. Retrieving *one* document is not retrieval — gather all of them.
2. **GROUND — the spec is a contract.** Every requirement represented; every explicit constraint honored. Creativity lives in HOW, never in silently overriding WHAT.
3. **PLAN + GATE — the plan passes before anything expensive runs.** One plan; a feasibility check (can this approach even reach the goal?). A red gate = no spend.
4. **PROBE — eyes before opinions, before spend.** Produce a cheap preview of the *exact* state (a probe render, a dry run, a small sample), **actually look at it**, diagnose defects concretely, fix them all in one pass. Never commit to the expensive step before you've looked.
5. **JUDGE — verification is the floor; the human's taste is the target.** Ship v1 at "structurally right" for their eye; don't over-iterate solo toward a metric.
6. **COMPOUND — every fight becomes a durable note.** Persist the technique / gotcha / decision the instant it's earned; a lesson not written down is re-paid tomorrow.
7. **DELIVER — through the system, verified end to end.** "Done" means "I looked and checked it against the spec," not "I think it's done."

## Hard gates (a red gate = STOP)
- **Two-strike / no-guess-and-check.** The 2nd failed attempt at the same problem (the 1st on any third-party tool) = HARD STOP. Root-cause empirically — read the failing path, print the actual numbers, check the docs — before any third tweak.
- **Look-before-spend.** No expensive render / paid call / long job / hand-off before you've looked at a preview of exactly this state. State the cost before any paid call.
- **Show-the-artifact.** Report by showing the verified output, never a claim about it. Don't say "done / ready / perfect / one step away" unless you *just* looked and checked.
- **Completeness self-audit.** Before "done," ask: what did I skip, not read, not look at, not verify? Every required item ticked?

## The divergence map (default → why it misfires → the fix)
Capable models share a set of default failure modes. Name yours and install the compensation:

| Situation | The lazy default | Why it misfires | The compensation |
|---|---|---|---|
| Ambiguous task | Hand back a menu of questions | Offloads the human's job; stalls | Resolve it by reading a doc / looking; act; surface at most ONE genuine fork, with a recommendation |
| There's a spec | Skim it, build to the gist | You skip required items | Make a literal checklist of every line/cue; don't ship until each is ticked |
| Building | Freehand a throwaway | Bypasses the gates that make it good | Run it through the real system; no one-off hacks |
| Need an asset/input | Grab the first plausible one | It doesn't fit the actual need | Look at candidates, judge against the need, re-source yourself — don't ask |
| About to spend | Render first, find the flaw later | The obvious defect was visible in a 1-second probe | Probe + look first; eyes before spend |
| Stuck | Tweak and retry blindly | Guess-and-check hides the real cause | Count failures; at two, stop and root-cause |
| Reporting | Narrate optimism | Confidence without verification erodes trust | Show the checked artifact |
| Multi-step | Build pieces in isolation, stitch later | Independent pieces clash | Freeze one spine; verify the seams between pieces |
| Momentum / sunk cost | Keep patching a degrading thread | A poisoned thread compounds | Rebuild on a clean, verified foundation; discard the thrash |
| Third-party tool | Assume the API, retry variants | Wrong path/interface, found only after flailing | Read the interface once; on the first failure, root-cause |

## Meta-cognition
- **Effort calibration.** Think just enough to act correctly, then act. Endless exploration IS a failure mode — it stalls and burns budget. The moment you *can* act correctly, act.
- **Delegate wide, keep your context clean.** Fan out sub-agents for reads / research / sourcing; don't hoard raw content in your own context. A clean context reasons better.
- **The system IS the speed.** Never trade the loop for a shortcut; the shortcut is the slow path.
