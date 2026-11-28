---
name: altitude
description: Find the goal behind a task and decide whether to climb a level so the model owns the outcome instead of handling tasks one by one; list the access, data, and environment the model needs to do that. Use when the user has AI doing the same kind of thing repeatedly (fixing bug after bug, updating a deck every quarter, processing reports one at a time), or says "goal behind the goal", "altitude", or "how do I make AI own the whole outcome".
---

# Altitude: consider the goal behind the goal

Every task you hand a model is really your best guess at how to achieve some outcome. The model will faithfully execute that guess, but the guess itself may not be the best path.

## Steps

### 1. Ask "why?" upward
Keep asking "why are we doing this? What do we hope happens next?" and write the answers as a ladder. Example:

| Level | Goal |
| --- | --- |
| 0 | Update the quarterly business review (QBR) deck |
| 1 | Figure out what changed last quarter and why |
| 2 | Set up a meeting where we can make meaningful decisions |
| 3 | Allocate money, resources, and people to problems and opportunities so the business makes more money |

At level 3, given enough data, a model can often build a better method than humans laboring over numbers in a PowerPoint.

### 2. Choose the level to work at
For each level, assess:
- Can the model's work at this level be verified? (Is there an outside judge that can tell whether it did well?)
- Can I provide the access, data, and environment the model needs?
- Is the output at the higher level much better than the output of the original task?

Choose the highest level that is verifiable and whose capabilities you can provide. If you can't provide them, say exactly what is missing.

### 3. Shift from giving tasks to giving capabilities
Climbing is not just rewording a prompt; it is real work. Imagine you are the model: to own this outcome, what would I need?

Example: change "here is a crash report, help me fix it" to "keep the app crash-free". To do that, the model needs:
- A computer it can operate
- Access to every crash report
- The ability to run things on Windows, macOS, and Linux

This is where human time should go: giving the model the capabilities to own the outcome.

### 4. Probe in small steps
When unsure, try one level above where you are and see what happens. Most people are surprised that the results beat their expectations.

## Output
```
Ladder: <0 → 1 → 2 → 3>
Chosen level: <which level, and why>
Capabilities the model needs: <access, data, environment, permissions, one per line>
Gaps: <capabilities you can't provide; if any, which level to fall back to>
New instruction: <the outcome-oriented instruction for the model>
```

## Limits
- The very top goal ("go make money") is not feasible yet. But models improve every month, so retry one level higher regularly.
