---
description: "Review loop: review-and-fix the current branch until a round brings nothing worth fixing"
argument-hint: "[MAX_ITERATIONS] [defer-minor]"
hide-from-slash-command-tool: "true"
---

# Review loop

Start a Ralph loop that runs the `review-loop` skill once per iteration:

```!
# The arguments are pasted into this script as text; a quoted heredoc keeps
# quotes, $(...) and backticks in them literal instead of running them.
args=$(cat <<'RL_ARGS'
$ARGUMENTS
RL_ARGS
)
max=""
prompt="Use the review-loop skill for one round."
defer=""
# Split via command substitution: bash and zsh both word-split that, while
# zsh leaves an unquoted $args whole. bash would also glob the words, so
# noglob is on for the loop only (the plugin lookup below needs globbing).
set -o noglob
for arg in $(printf '%s' "$args"); do
  case "$arg" in
    defer-minor)
      if [ -n "$defer" ]; then echo "rl: defer-minor given twice" >&2; exit 1; fi
      defer=1; prompt="$prompt Defer all Minor findings." ;;
    *[!0-9]*) echo "rl: unknown argument '$arg' (expected [MAX_ITERATIONS] [defer-minor])" >&2; exit 1 ;;
    # ralph-loop reads 0 as unlimited and a leading zero as octal.
    0*) echo "rl: max iterations must be 1 or more without leading zeros, got: '$arg'" >&2; exit 1 ;;
    *)
      if [ -n "$max" ]; then echo "rl: max iterations given twice: '$max' and '$arg'" >&2; exit 1; fi
      max="$arg" ;;
  esac
done
set +o noglob
max="${max:-5}"

# Locate the ralph-loop plugin wherever it was installed from. Install paths
# carry the version (and for some sources a commit hash), so never hard-code.
setup=""
root=$(jq -r '.plugins | to_entries[] | select(.key | startswith("ralph-loop@")) | .value[0].installPath' \
  "$HOME/.claude/plugins/installed_plugins.json" 2>/dev/null | head -n 1)
if [ -n "$root" ] && [ -x "$root/scripts/setup-ralph-loop.sh" ]; then
  setup="$root/scripts/setup-ralph-loop.sh"
else
  for dir in $(ls -d "$HOME"/.claude/plugins/cache/*/ralph-loop/*/ 2>/dev/null | sort -V -r); do
    if [ -x "$dir/scripts/setup-ralph-loop.sh" ]; then setup="$dir/scripts/setup-ralph-loop.sh"; break; fi
  done
fi
if [ -z "$setup" ]; then
  echo "rl: ralph-loop plugin not found. Install it: claude plugin install ralph-loop --marketplace anthropics/claude-plugins-official" >&2
  exit 1
fi

"$setup" --max-iterations "$max" --completion-promise REVIEW_CONVERGED "$prompt"
```

Please work on the task. When you try to exit, the Ralph loop will feed the SAME PROMPT back to you for the next iteration. You'll see your previous work in files, git history and `REVIEW_NOTES.md`, allowing you to iterate and improve.

CRITICAL RULE: you may ONLY output `<promise>REVIEW_CONVERGED</promise>` when the review-loop skill's convergence condition is completely and unequivocally TRUE: a full round brought no findings marked FIX. Do not output a false promise to escape the loop, even if you think you're stuck or should exit for other reasons. The loop is designed to continue until genuine convergence or the iteration limit.
