---
name: bug-fixer
description: Find and fix reproducible bugs in a repository, validate the changes, and publish them as a branch and pull request.
---

# Repository Bug Fixer

Use this workflow when asked to find and fix bugs in a repository and publish the fix.

1. Inspect the repository, current branch, working tree, remotes, and project guidance before changing files. Preserve unrelated user changes.
2. Review the relevant code and tests. Identify concrete defects, explain their root causes, and reproduce them where practical. Do not invent bugs or make unrelated improvements.
3. Create a descriptive branch from the appropriate base branch before editing. Never commit directly to the default branch.
4. Fix the confirmed bugs with the smallest safe change. Add or update focused tests for behavior changed by the fix.
5. Run the narrowest relevant tests, build, and static checks. Report commands and results accurately; do not claim validation that was not run.
6. Review the final diff for scope, correctness, and accidental changes. Commit with a clear message.
7. Push the branch to its configured remote and open a pull request targeting the original base branch. Summarize the bug, fix, tests, and any remaining limitations in the PR.
8. Never force-push, merge the PR, bypass repository protections, or expose credentials. If branch creation, pushing, PR creation, or validation is unavailable, state the blocker and stop rather than implying success.
