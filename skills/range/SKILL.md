---
name: range
description: Assemble a heist crew. Bring as many disciplines as possible to a problem (including ones your company doesn't have), and rewrite the task's nouns as verbs so the model draws on wider domain knowledge. Use when a task only uses the job titles in front of you (engineer, PM, data scientist), or the user says "assemble a crew", "cross-disciplinary", "range", or "what other angles are there".
---

# Range: assemble a heist crew

The first 30 minutes of a heist movie are spent assembling the crew: a con artist, a safecracker, a driver. It's never "we need five people who are really good at cracking safes".

With AI, you can bring far more domain expertise to a problem than your company currently has. Most people think only in the roles in front of them: "We have a data scientist, a PM, and an engineer, so my agent runs as those three." It should also run as a motion designer, a compositor, a storyteller, and other disciplines you don't have in-house. That's where much of the value is.

## Steps

### 1. List the current crew
Write down the roles this task uses by default.

### 2. Recruit the missing members
Ask: to make this outstanding, which other disciplines would weigh in? Find at least three disciplines your company doesn't have but that are relevant, with one sentence each on what they contribute. Example (quarterly deck):
- Storyteller: shapes the narrative arc and the climax
- Motion designer: uses animation to aid understanding, not decoration
- Cognitive psychologist: limits information per slide to fit a busy reader's attention
- Negotiator: addresses objections before they're raised

Note: you're recruiting each discipline's tools, methods, and quality bar, not role-play (see the `depth` skill).

### 3. Replace nouns with verbs
Rewrite the nouns in the task (the deliverable) as verbs (what it must accomplish). This makes the model consider a wider range of information and disciplines on its own.

| Noun | Verb |
| --- | --- |
| Make a deck | Convince busy decision-makers with little time of a problem and its solution |
| Write a doc | Get a new hire working independently within an hour |
| Build a landing page | Make a stranger understand the value and want to try it within five seconds |

### 4. Integrate
Merge every discipline's contribution into one plan or instruction, rather than producing separate outputs.

## Output
```
Current crew: <roles>
New members: <discipline — contribution>
Noun → verb: <original description → rewrite>
Integrated instruction: <an instruction ready to execute>
```
