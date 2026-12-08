> Before opening a PR, run `python scripts/check_all.py --tier 1` and paste the command, the last 20 lines of output and the exit code under a `## Verify` heading in the PR body. Fix the cause of any failure; never skip, weaken or delete a check to get green.

> When a review or a person corrects you, add a check (lint rule, test or type) in the same PR when a tool can decide it, and write prose only when no tool can.
