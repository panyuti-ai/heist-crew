# heist-crew

A Claude Code plugin that turns "how to get the most out of frontier models" into skills you can run.

The core idea: models are improving faster every year, so the tasks you hand them need to grow too. Don't just ask a model to do your old workflow faster. Raise the task along three dimensions.

## Skills

| Skill | What it does |
| --- | --- |
| `heist` | Orchestrator. Runs altitude, depth, and range in order, rewrites an ordinary request into an ambitious one, and executes it once you confirm. |
| `altitude` | Asks "why?" until it finds the goal behind the goal, picks the level to work at, and lists the access, data, and environment the model needs to own the outcome. |
| `depth` | Skips "you are an expert" role-play and uses five techniques instead: expert tools and processes, challenging what you believe, finding new knowledge, unreasonable goals, and an outside judge. |
| `range` | Assembles a crew like the opening of a heist movie, bringing in disciplines your company doesn't have, and rewrites the nouns in a task as verbs. |
| `build-for-future-models` | Reviews an AI product or startup idea: is it filling a gap in today's models, or betting that models will get much better and focusing on the human side? |

## Install

In Claude Code:

```
/plugin marketplace add panyuti-ai/heist-crew
/plugin install heist-crew@heist-crew
```

## Usage

- Describe your task; Claude loads the matching skill when it fits.
- Or call one explicitly, for example: "Use heist to rethink this task: update next quarter's QBR deck."

## Layout

```
.claude-plugin/
  plugin.json
  marketplace.json
  icon.png          # 1024x1024, rendered from assets-src/icon.svg
assets-src/
  icon.svg
  render.html       # used to render icon.svg to PNG
skills/
  heist/SKILL.md
  altitude/SKILL.md
  depth/SKILL.md
  range/SKILL.md
  build-for-future-models/SKILL.md
```

## License

MIT
