# backtest-skeptic — Claude skill

Hostile pass/fix/reject review of a backtest or strategy file, citing pitfalls by line.

A Claude Agent Skill: `SKILL.md` instructions plus bundled references
(and, for code skills, runnable Python). Built by the skill factory from the
cleaned course repo; see `NOTICE` for source attribution and licences.

## Install

```bash
git clone https://github.com/yllvar/quant-backtest-skeptic.git ~/.claude/skills/backtest-skeptic
```

Or copy this directory into a project's `.claude/skills/backtest-skeptic/`.

## Use

Ask Claude for the task in `SKILL.md`'s description (e.g. "Hostile pass/fix/reject review of a backtest or strategy file, citing pitfalls by line."), or
invoke it directly as `/backtest-skeptic` in Claude Code.

## Layout

- `SKILL.md` — trigger description + workflow (read when the skill fires)
- `references/` — detailed material, loaded on demand
- `scripts/` — runnable code (code skills only); `--synthetic` runs offline
- `assets/` — templates (when present)
- `evals/` — trigger and task test cases

## Licence

Code: MIT. Prose: CC BY 4.0. See `LICENSE.md` and `NOTICE`.
Educational only, not financial advice.
