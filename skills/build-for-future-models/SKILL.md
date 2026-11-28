---
name: build-for-future-models
description: Review an AI product, startup idea, or strategy to judge whether it fills a gap in today's models (and vanishes as models improve) or assumes models will get dramatically better and focuses on the human side (and gains value as models improve). Use when the user is planning an AI product, an AI startup, or a roadmap, evaluating whether an AI idea holds up, or asks "will this still matter when models get better?"
---

# Build for future models

Model progress often surprises people even when it is right on schedule. Take math: going from failing grade-school word problems (roughly 30% on a benchmark of about 8,500 grade-school problems) to pushing the human frontier of mathematics took about five years. Coding followed the same pattern: a coding agent launched while models were still weak drew little interest; a few months later a new model doubled the benchmark score. To most people that was a surprise; to those who expected the curve, it arrived on time.

## Core judgment

| Filling a gap | Building for the future |
| --- | --- |
| Find something today's models can't do and build the whole product around it | Assume models will keep getting dramatically better |
| When models improve, the product's value gets eaten | The stronger the models, the more valuable the product |
| Focus on patching what the model lacks | Focus on the human side: how people work with ever-stronger models |

A good interface should stay the same as models get stronger; it just does more. Example: an interface for people to collaborate with a model on real work. In its first version the model couldn't build 3D scenes (no spatial awareness, weak multimodality, no understanding of the tools). Later the model could, and the interface didn't need to change.

## Steps
1. State the product's or idea's core value in one sentence.
2. Ask: if the model were twice as good in this area next month, does the value grow or shrink? What about ten times as good?
3. Identify the parts of the product that exist only to patch model gaps, and mark them as risks.
4. Identify the human-side problems: how people hand off work, review, trust, collaborate, and take over. These remain after models get stronger.
5. Propose adjustments: shift weight from the risky parts to the human side, and leave room for what models will be able to do.

## Output
```
Core value: <one sentence>
At 2x / 10x model capability: <how the value changes>
Gap dependencies (risks): <one per line>
Human-side opportunities: <one per line>
Recommended adjustments: <one per line>
```

## Principles
- Put "models will get dramatically better, faster than we expect" at the center of product thinking.
- Betting on things today's models can't do is fine, as long as you have a clear read on the pace of progress.
