---
name: depth
description: Execute a task to a level even top experts would learn from. Instead of "you are an expert" role-play, require the tools, processes, and data the best people in the field use, combined with five techniques — expert tools and processes, challenge what you know, find new knowledge, unreasonable goals, and an outside judge. Use when the user asks for "the best possible", "expert-level analysis", "no slop", "depth", or is about to write a prompt like "you are a senior X".
---

# Depth: execute a task extremely well

Executing a task extremely well means giving the model the tools, processes, and data the best people in the field would use, and producing results even those people would learn from.

## Pitfall to avoid first: role-play
Don't write "you are an excellent data scientist". At best it does no harm; often it makes the output worse. The model starts *playing* a data scientist, and can get worse in other domains too (for example, becoming a poor engineer).

What you want is not to sound like an expert, but expert-quality output.

## Five techniques

### 1. Expert tools and processes
Force the model to use the tools and methods the best people in the field use. You don't need to know what they are yourself. Do it in two steps:
1. Ask: "If I were an expert in this field, what tools and methods would I use? How would I tell whether my results are good?" Have the answer printed out.
2. Then say: "Good. Now use those tools and methods to solve this problem."

Example: to analyze a startup's user data, don't say "analyze it like a data scientist"; build an actual statistical model of user behavior with real tools.

### 2. Challenge what you know
Organizations carry internal lore about why things are the way they are (for example, "churn is because onboarding isn't good enough"). List those beliefs and ask the model to prove or disprove them with data. Some usually turn out to be untrue or unprovable quickly, which is valuable information in itself.

### 3. Find new knowledge
If you're already proving things, look for new ones. Give the model lots of data and a question you care about: "Here are the 50 planets we know of. Did we miss any?" Models are good at spotting patterns in large data sets earlier than you might expect.

### 4. Unreasonable goals
Inflate your real goal until it's unreasonable. The page loads in 10 seconds and you need 5? Ask for 100 milliseconds and see what happens. This works on humans too, and especially well on the strongest models, whose approaches are the most creative.

### 5. Outside judge
Models are currently bad at judging their own work within the same session. Most techniques above depend on knowing whether you're heading in the right direction, so:
- Before starting, set up an outside judge: a measurable metric, automated tests, baseline data, or a review from a separate, independent session.
- Measure whenever you can (for example, page load time). When it's hard to measure, still design an evaluation that does not live in the same session.
- This plugin ships an `outside-judge` agent for exactly this. It runs in its own context, sees only the goal, the success criteria, and the output, runs whatever checks it can, and never edits the work. Send it the finished result instead of judging it yourself. A real measurement still beats its opinion; use both when you can.
- Before spawning it, ask the user which model the judge should use: the same model as this conversation (the default), or a different one such as Opus, Sonnet, or Haiku for a second opinion. Pass their choice as the subagent's model, and omit the override for the default. Don't ask again if they already chose for this task. If the judge fails to start on the chosen model, report the error to the user and stop.
- Write the success criteria before starting, and check them for gaps by asking what an expert would check that the list leaves out. Keep them word for word the same in every judging round. The judge reports "Missing criteria" separately; ask the user before adding any, mark added ones `[new]`, and report original and `[new]` scores separately so rounds stay comparable. When the original criteria pass and nothing new is added, stop.

## Output
```
Expert methods: <tools, methods, and validation the best people in the field use>
Beliefs to challenge: <list, and how each will be tested>
New knowledge to look for: <question + data sources>
Unreasonable goal: <original goal → inflated goal>
Outside judge: <how it measures; who or what runs it>
```
Then execute accordingly, send the result to the `outside-judge` agent, and include its verdict and numbers when reporting results.
