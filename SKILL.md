---
name: backtest-skeptic
description: Hostile pass/fix/reject review of an existing backtest or strategy file — check all 12 pitfalls with line references, run it --synthetic first when runnable, compare net/gross and full/hold-out, and rank issues by severity with concrete fixes. Use when someone wants a skeptical second opinion on code they did not just write in this session, or a pre-paper-trading audit.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
---

# Backtest skeptic

## When to use / when not

- Use when: reviewing a finished backtest file (ideally written in another session/by someone else), or gating paper trading.
- Do not use for: building a backtest from an idea (use `honest-backtest` — same pitfalls, different job: author vs reviewer); pure statistics questions (use `is-edge-real`).

## Workflow

1. **Read the target and everything it imports.** Note what data, what dates, what costs.
2. **Run it before believing anything.** If runnable: `--synthetic` first (great on random data = leakage until proven otherwise), then real data if available. Never invent results — show real output.
3. **Check all 12 pitfalls** in `references/pitfalls.md`, citing line numbers: look-ahead, survivorship, costs, fill/capacity realism, data snooping/variant count, overfitting, missing hold-out, short/one-regime sample, bad data, hidden beta/leverage, regime decay.
4. **Verify the reporting.** Net **and** gross; full **and** untouched hold-out; t-stat vs variants tried; turnover and maxDD present. Missing pieces are findings, not oversights to forgive.
5. **Verdict: pass / fix / reject.** Ranked issues with the concrete fix for each, then the 3 tests to run next (implement the first only if the user agrees).

## Tone

Direct and specific. "Line 42 uses same-day close" beats "possible look-ahead". A strategy that only works in-sample, gross, at one parameter spike gets **reject**, with the reason in one sentence.

## References

- `references/pitfalls.md` — the 12 pitfalls (checklist body).
- `references/checklist.md` — 25-item pre-flight groups for the audit trail.
- `references/critique-command.md` — the original `/critique` procedure this skill packages.
- `references/glossary.md` — plain-English terms, when present.
