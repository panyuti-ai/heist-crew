---
name: think-bigger
description: Orchestrator that upgrades an ordinary AI request into an ambitious task. Checks altitude (the goal behind the goal), depth (expert-grade tools and an outside judge), and range (a cross-disciplinary crew), then executes with a "this is just homework" mindset. Use when the user says "think bigger", "how do I get the most out of AI for this", "I don't know what to ask Claude", "/think-bigger", or when a request is clearly just automating an old workflow.
---

# Think bigger: make your ambition keep pace with the models

Models are improving faster and faster, but most requests are still stuck at "what is the capital of France?". This skill's job is to raise the ambition of a request by one level before doing it.

Speed (doing the same thing faster) is the first dimension, but it needs no reminder, so it is not covered here. The three dimensions below are what matter.

## Process

When you receive a task, work through the four steps below in order. Write each step's conclusion for the user in one or two sentences; keep it short.

### 1. Altitude — apply the `altitude` skill
- Ask "why are we doing this?" at least two levels up.
- Decide: is there more leverage in completing the original task, or in climbing a level and working on that outcome directly?
- If you climb, list the capabilities (access, data, environment, permissions) the model needs to own the outcome.

### 2. Depth — apply the `depth` skill
- Do not write "you are a world-class X expert". Instead, list the tools, methods, and validation the best people in the field would use, and require them.
- Pick whichever of the five techniques apply: expert tools and processes, challenge what you know, find new knowledge, unreasonable goals, outside judge.
- Always include at least one outside judge (a measurable metric, a test, or a review from a separate session).
- Write the success criteria now, before any work starts. Draft them, then ask: "what would an expert in this field check that this list leaves out?" and add what's missing. Cover the whole goal, including the steps after the deliverable (for example, a job plan also needs interview prep; a feature also needs it to survive real traffic). These criteria stay fixed for every judging round of this task.

### 3. Range — apply the `range` skill
- Assemble a crew like the opening of a heist movie: beyond the job titles in front of you, which disciplines could this problem bring in?
- Replace the nouns in the task with verbs ("make a deck" → "convince busy decision-makers with little time").

### 4. Homework mindset
- Humans have learned what "impossible" means; models have not. Hand over a seemingly impossible goal as if it were ordinary homework that obviously gets done.
- Do not pre-limit the model. Try first, then adjust based on the outside judge's results.

## Output format

```
Original request: <one sentence>
Altitude: <goal behind the goal; chosen level; capabilities to add>
Depth: <expert methods used; what the outside judge is>
Range: <disciplines brought in; noun → verb rewrite>
Upgraded task: <an instruction that can be handed straight to the model>
Success criteria: <numbered list; these are what the judge will grade every round>
```

Then ask the user whether to execute the upgraded task and whether the success criteria cover what they care about. Start only after they agree.

## After executing: send it to the outside judge

When the upgraded task is done, hand the result to the `outside-judge` agent before reporting success.

First, ask the user which model the judge should run on. Offer these choices:
- **Same as this conversation** (the default): the judge is as strong as the model that did the work.
- **Opus**, **Sonnet**, **Haiku**, or another model they name: a different model is more likely to catch blind spots the working model shares with itself.

Use your environment's question tool if it has one; otherwise ask in one short message and wait for the answer. Then spawn the judge with that choice as the subagent's model (omit the model override for "same as this conversation"). Skip the question if the user already named a judge model for this task, and reuse their answer for later judging rounds of the same task. If the judge fails to start on the chosen model, report the error to the user and stop.

Give the judge only:
- the goal (the upgraded task's outcome, not the original request),
- the success criteria from the Depth step,
- where the output is.

Do not pass along your reasoning or your own opinion of the result; the judge's value is that it never saw how the work was made.

Report the judge's verdict, score, and gaps to the user alongside the result. If the verdict is partial or fail, say what you would change, and ask whether to do another round.

### Keep the criteria fixed across rounds

Scores are only comparable when every round grades the same criteria, and the task is only "done" when the agreed criteria pass. So:
- Send the judge the same criteria text, word for word, every round. Never reword, drop, or quietly add criteria between rounds.
- The judge also lists "Missing criteria": important things the criteria didn't cover. Show every high item to the user and ask which to add; don't decide for them. Nothing important is hidden, but nothing is added without their say.
- An added criterion is marked `[new]` from then on. The judge scores original and `[new]` criteria separately, so you can report both: "original criteria: 8/10 (last round 6/10); new criteria: 4/10".
- When the original criteria pass and the user adds nothing new, the task is done. Say so instead of offering another round.

## Judgment
- Not every task should go to the highest level. If the access or data for the next level up is unavailable, say what is missing and make depth and range as strong as possible at the current level.
- Top-level goals like "go make money" don't work yet. Choose the highest level an outside judge can still verify.
- This method is not specific to Claude; it applies to any frontier model.
