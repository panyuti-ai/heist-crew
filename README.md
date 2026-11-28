# heist-crew

For Claude Code users who want more out of every task. It turns an ordinary request into a more ambitious one, asks you before running it, then has an independent judge agent grade the result.

**Install** (type these in the Claude Code chat, not a shell):

```
/plugin marketplace add panyuti-ai/heist-crew
/plugin install heist-crew@heist-crew
```

Then start a new session and type `/heist-crew:think-bigger` followed by any task. Terminal and AI-agent install steps are under [Install](#install).

The core idea: models are improving faster every year, so the tasks you hand them need to grow too. Don't just ask a model to do your old workflow faster. Raise the task along three dimensions: altitude, depth, and range.

## Skills

### 1. `think-bigger` — the orchestrator

Ties the three dimensions into one flow. Give it an ordinary request and it checks altitude, depth, and range in order, rewrites the request into a more ambitious task, shows you the result, and only starts executing once you agree.

**Use it when:** you're not sure what to ask AI for, or you suspect you're just asking it to run an old workflow faster.

### 2. `altitude` — the goal behind the goal

Keeps asking "why are we doing this?" until it finds the goal behind the goal, then decides which level to hand to the model. For example, instead of feeding it one crash report at a time, tell it to "keep the app crash-free", and list the permissions, data, and environment it needs to actually do that.

**Use it when:** you keep asking AI to do the same kind of thing over and over, such as fixing bug after bug or updating the same deck every quarter.

### 3. `depth` — expert-grade execution

Gets the task done at an expert level. It skips "you are a senior expert" role-play, which often makes output worse, and uses five techniques instead:

- Use the tools and methods top experts actually use
- Test the beliefs your team takes for granted against data
- Find new discoveries in large data sets
- Push the goal to an unreasonable level, such as asking for a 100 ms load time when the page takes 10 seconds
- Set up an outside judge to evaluate the result, because models are bad at judging their own work

**Use it when:** you want high-quality analysis or results, not something that merely gets the task off your plate.

### 4. `range` — assemble the crew

Assembles a crew like the opening of a heist movie, bringing disciplines your company doesn't have to your problem, such as a storyteller, a motion designer, or a cognitive psychologist. It also rewrites the nouns in a task as verbs, for example turning "make a deck" into "convince decision-makers who have very little time", so the model draws on knowledge from more fields on its own.

**Use it when:** a task only uses the job titles in front of you, such as engineer, PM, or data scientist, and you want other angles.

### 5. `build-for-future-models` — bet on the curve

Reviews an AI product or startup idea: is it patching something today's models can't do (and losing value as models improve), or assuming models will get dramatically better and focusing on how people work with them (and gaining value as models improve)? It asks "if models were 2x or 10x better, would this product's value grow or shrink?" and then suggests adjustments.

**Use it when:** you're planning an AI product, an AI startup, or a roadmap, or want to know whether an idea still holds up once models get stronger.

## Agents

### `outside-judge` — an independent grader

Models are bad at judging their own work in the same session. `outside-judge` is a subagent with its own context: it receives only the goal, the success criteria, and the finished output, never the reasoning that produced it. It runs whatever checks it can (tests, builds, timings, counts), judges each criterion with evidence, lists the gaps, and returns a verdict and a score. It can read files and run commands, but it never edits the work.

`think-bigger` and `depth` send their finished results to it automatically. Before they do, they ask which model the judge should run on: the same model as your conversation (the default), or a different one such as Opus, Sonnet, or Haiku for a second opinion that doesn't share the working model's blind spots.

Across rounds, the success criteria stay fixed, so scores are comparable and "done" means the agreed criteria pass. The criteria are checked for gaps before the first round, and every round the judge also lists "missing criteria" it thinks matter. Nothing important is hidden, but nothing is added without your say: anything you add is marked new and scored separately ("original criteria: 8/10, up from 6; new criteria: 4/10").

You can also call it yourself, for example: "Use the outside-judge agent to grade this against the goal: the landing page loads in under 1 second on mobile."

## Install

**Inside Claude Code** (type these in the chat):

```
/plugin marketplace add panyuti-ai/heist-crew
/plugin install heist-crew@heist-crew
```

**From a terminal, or if you're an AI agent installing this for a user**, run:

```sh
claude plugin marketplace add panyuti-ai/heist-crew
claude plugin install heist-crew@heist-crew
```

Then start a new Claude Code session; skills load at session start. To confirm the install, run `claude plugin details heist-crew@heist-crew`. It should list 5 skills (`altitude`, `build-for-future-models`, `depth`, `range`, `think-bigger`) and 1 agent (`outside-judge`).

## Usage

- After installing, just describe your task. Claude loads the matching skill when it fits.
- Or name one explicitly, for example: "Use think-bigger to rethink this task: update next quarter's QBR deck."

## Layout

```
.claude-plugin/
  plugin.json
  marketplace.json
  icon.png          # 1024x1024, rendered from assets-src/icon.svg
agents/
  outside-judge.md
assets-src/
  icon.svg
  render.html       # used to render icon.svg to PNG
skills/
  think-bigger/SKILL.md
  altitude/SKILL.md
  depth/SKILL.md
  range/SKILL.md
  build-for-future-models/SKILL.md
```

## License

MIT
