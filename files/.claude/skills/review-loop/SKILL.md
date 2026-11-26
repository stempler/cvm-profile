---
name: review-loop
description: Use when the user asks for a review loop, repeated review, or iterative review-and-fix of the current branch with a bounded number of rounds.
---

# Review loop

Review the current branch, fix what matters, and repeat on the fixes until a round brings nothing worth fixing.

`REVIEW_NOTES.md` sits at the repository root and holds what earlier rounds decided. Reviewer reports go to `.claude/review-loop/round-<N>.md`. Both are working state: never commit them.

The loop is driven by a Ralph stop hook: the moment a turn ends, the hook feeds the same prompt back and counts an iteration. Subagents run in the background, so a turn that dispatches the reviewer and then ends burns the iteration before the review exists. A round therefore never ends its turn while a reviewer is out.

Each round:

1. Use superpowers:requesting-code-review on the current scope.
   - Round 1: the diff against the base branch.
   - Later rounds: only the files changed in the last fix round.
   - Pass `REVIEW_NOTES.md` and tell the reviewer not to raise a listed REJECT or DEFER item again without new evidence. FIX entries are there for context only: review those fixes afresh, including whether they are complete and correct.
   - Ask for a confidence score (0-100) per finding, and drop findings below 80.
   - Tell the reviewer to write its complete report to `.claude/review-loop/round-<N>.md` as its final action.
   - Then wait for that file in a foreground shell command, which keeps this turn open:
     `until [ -f .claude/review-loop/round-<N>.md ]; do sleep 10; done`
     Run it with the tool's maximum timeout and run it again whenever it times out. After 30 minutes without a report, cancel the loop (see step 4) and report the failure.
   - Read the findings from the file, not from the completion notification.
2. First check whether a Critical finding that was already fixed in an earlier round has come back (it has survived two rounds). If so, do not fix anything: cancel the loop and report it to the user (see step 4). Otherwise use superpowers:receiving-code-review to triage each finding:
   - FIX: Critical and Important findings, and Minor findings worth to fix now. A Minor finding is worth to fix now when another reviewer would likely raise it again, when it hides an important detail, or when the code is better not used without the fix, especially when the fix is small.
   - REJECT: give the reason.
   - DEFER: the remaining Minor findings.
   - A Minor finding in code that only an earlier Minor fix changed is FIX only when it shows that fix is incomplete or wrong; then complete the fix or revert it. Any other Minor finding there is DEFER, so small fixes cannot chase each other until the round limit.
   - If the loop prompt or the user asks to defer all Minor findings (e.g. "Defer all Minor findings."), FIX only Critical and Important findings and DEFER every Minor one.
3. Apply the fixes and run the tests. Append each REJECT and DEFER to `REVIEW_NOTES.md`. Also append each FIX with its round number, severity and the files it changed, so a finding that returns, and code changed only by a Minor fix, can be recognised.
4. Decide how the loop goes on:
   - No finding was marked FIX this round: use superpowers:verification-before-completion, then output `<promise>REVIEW_CONVERGED</promise>`. Any fix, Minor ones included, sends the changed files through another round of review; REJECTed and DEFERred findings do not block convergence.
   - A Critical finding that was already fixed in an earlier round came back (found in step 2): cancel the loop and report it to the user instead of fixing it again. Cancelling means deleting `.claude/ralph-loop.local.md` (what `/cancel-ralph` does); ending the turn without that only starts the next round.
   - Otherwise: start the next round.
