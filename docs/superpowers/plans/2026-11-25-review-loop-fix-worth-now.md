# Review loop: fix Minor findings worth fixing now — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The review loop fixes Minor findings that are "worth to fix now" by default, re-reviews every fix, and `/rl ... defer-minor` restores today's behaviour.

**Architecture:** Behaviour lives in prose (`SKILL.md`); `/rl` (`rl.md`) parses its arguments in an embedded bash block and passes a fixed prompt to the ralph-loop setup script, with "Defer all Minor findings." appended when `defer-minor` is given.

**Tech Stack:** Markdown skill/command files, bash.

**Spec:** `docs/superpowers/specs/2026-11-25-review-loop-fix-worth-now-design.md`

## Global Constraints

- The phrase "worth to fix now" appears verbatim in `SKILL.md`.
- Opt-out token is exactly `defer-minor`; appended prompt sentence is exactly `Defer all Minor findings.`
- Default max iterations: 5.
- Base prompt stays exactly `Use the review-loop skill for one round.`; completion promise stays `REVIEW_CONVERGED`.

## Review Focus

1. `/rl defer-minor 8` (order swapped) → 8 iterations, opt-out on.
2. `/rl foo`, `/rl 4 8`, `/rl defer-minor defer-minor` → error, exit 1, setup not called.
3. `/rl` with no args → 5 iterations, plain prompt.
4. Convergence text in `rl.md` CRITICAL RULE and `SKILL.md` step 4 agree (round with no FIX findings).
5. Under `defer-minor`, Minor findings never become FIX.

---

### Task 1: `/rl` argument parsing and texts

**Files:**
- Modify: `files/.claude/commands/rl.md` (frontmatter, the ```` ```! ```` bash block, CRITICAL RULE)
- Test: scratch script (not committed) that extracts the ```` ```! ```` block, substitutes `$ARGUMENTS`, and runs it with `HOME` pointing to a temp dir containing `.claude/plugins/installed_plugins.json` → a fake `ralph-loop@x` install whose `scripts/setup-ralph-loop.sh` prints its arguments.

- [ ] **Step 1: Write the test script** covering:
  - `""` → `--max-iterations 5 --completion-promise REVIEW_CONVERGED Use the review-loop skill for one round.`
  - `"8"` → max 8, plain prompt
  - `"defer-minor"` → max 5, prompt `Use the review-loop skill for one round. Defer all Minor findings.`
  - `"8 defer-minor"` and `"defer-minor 8"` → max 8, opt-out prompt
  - `"foo"`, `"4 8"`, `"defer-minor defer-minor"` → exit 1, stderr starts `rl:`, fake setup not run
- [ ] **Step 2: Run it; expect failures** (default 4, `defer-minor` rejected).
- [ ] **Step 3: Implement** in the bash block: capture `$ARGUMENTS` through a quoted heredoc (keeps quotes and `$(...)` literal), split with `for arg in $(printf '%s' "$args")` under `set -o noglob` (an unquoted `$args` does not split in zsh; turn noglob off after the loop, the plugin lookup globs), accept at most one whole number ≥ 1 without leading zeros (ralph-loop reads 0 as unlimited, leading zeros as octal) and at most one `defer-minor`, else `echo "rl: ..." >&2; exit 1`; default 5; build `prompt` and pass it as the last argument to setup. Update `argument-hint` to `"[MAX_ITERATIONS] [defer-minor]"`, the `description` to "...until a round brings nothing worth fixing", and the CRITICAL RULE to: a full round brought no findings marked FIX.
- [ ] **Step 4: Run the test; expect all pass.**
- [ ] **Step 5: Commit** `feat: add defer-minor option and default 5 rounds to /rl`

### Task 2: Skill triage/convergence and README

**Files:**
- Modify: `files/.claude/skills/review-loop/SKILL.md` (line 8, steps 2–4)
- Modify: `README.md:90-118`

- [ ] **Step 1: Edit SKILL.md**
  - Line 8: repeat until a round brings nothing worth fixing.
  - Step 2: FIX = Critical, Important, and Minor findings worth to fix now — e.g. another reviewer would likely raise it, it hides an important detail, or the code is better not used without the fix, especially when the fix is small. DEFER = the other Minor findings. If the loop prompt says "Defer all Minor findings.", FIX only Critical and Important.
  - Step 3 unchanged except FIX entries include Minor ones (round + severity already recorded).
  - Step 4 first bullet: no finding marked FIX this round → verify and emit promise. Note that any fix, Minor included, means another round reviews it.
- [ ] **Step 2: Edit README** skill paragraph (fix rule, convergence) and `/rl` paragraph: arguments, default 5, examples `/rl`, `/rl 8`, `/rl defer-minor`, `/rl 8 defer-minor`.
- [ ] **Step 3: Verify** `grep -n "worth to fix now" files/.claude/skills/review-loop/SKILL.md` hits; `grep -n "Defer all Minor findings" files/.claude/skills/review-loop/SKILL.md files/.claude/commands/rl.md` hits both; read the three files once for consistency (Review Focus 4, 5).
- [ ] **Step 4: Commit** `feat: fix Minor review findings worth fixing now by default`
