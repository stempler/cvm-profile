# Review loop: fix Minor findings worth fixing now

## Intent

Today the review loop defers every Minor finding to `REVIEW_NOTES.md`. Some of
them are exactly what the next reviewer (or a human reviewer later) will raise
again, some hide an important detail, and some make the code something you'd
rather not use unfixed — often with a small fix. By default the loop should fix
those in the same round instead of deferring them.

## Goals

- Triage judges each Minor finding: fix it if it is **worth to fix now** (wording
  kept as-is; it has worked well), otherwise defer it as today.
  Guidance for the judgement: likely to be raised again by another reviewer,
  hides an important detail, or the code is better not used without the fix —
  especially when the fix is small.
- Minor fixes are re-reviewed like any other fix.
- Opt-out per run: `/rl [MAX_ITERATIONS] [defer-minor]` restores today's
  behaviour (all Minor findings deferred).

## Non-goals

- No change to how Critical/Important findings, REJECTs, the reviewer handoff
  file, or the "Critical survived two rounds" cancel rule work.

## Approaches

1. **`/rl` argument that appends to the loop prompt** (chosen): `defer-minor`
   adds "Defer all Minor findings." to the fixed Ralph prompt; the skill honours
   it. Cheap, visible, per run.
2. No opt-out: new behaviour only. Rejected — the user wants it as a default,
   not the only mode.

## Design

- `files/.claude/skills/review-loop/SKILL.md`
  - Step 2 triage: FIX = Critical, Important, and Minor findings worth to fix
    now; DEFER = remaining Minor findings. If the prompt says to defer all
    Minor findings, FIX stays Critical/Important only.
  - Step 3: record Minor FIXes in `REVIEW_NOTES.md` like the others (round +
    severity).
  - Step 4 convergence: converge when the round brought **no findings marked
    FIX** (so any fix, Minor included, triggers another review round of the
    changed files). Under `defer-minor` that is equivalent to today's rule.
  - Intro sentence updated to match.
- `files/.claude/commands/rl.md`
  - Parse arguments: optional whole number (max iterations) and optional
    `defer-minor`, in any order; reject anything else.
  - Default max iterations 4 → 5 (re-reviewing Minor fixes costs rounds).
  - Update the description and the CRITICAL RULE text to the new convergence
    condition.
- `README.md`: update the review-loop section (fix rule, convergence, `/rl`
  usage examples, default 5).

## Left to the builder

Exact wording in the skill, as long as "worth to fix now" appears verbatim.
