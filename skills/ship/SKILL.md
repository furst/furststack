---
name: ship
description: Finish a branch on a project that doesn't use pull requests - get it reviewed in a fresh subagent, fix the findings in another, then commit, merge to main, push and deploy. Use when the user says "ship", "ship it", "land this", or asks for review, fix, merge and deploy in one go. Takes an optional number of review rounds ("ship x3") and an optional "testflight".
---

# Ship

For projects with no pull requests, usually because one person works on them
and there is nobody else to review. This replaces the PR: an independent
review, fixes, then straight to main and out.

Asking for this is the go-ahead for every step, including the push and the
deploy. Don't check in between steps. Stop only for the cases under
"When to stop".

## Options

- A number ("ship x3") is the maximum number of review and fix rounds.
  The default is 1.
- "testflight" adds a TestFlight build at the end.
- Anything else the user says ("no deploy", "skip the review") overrides
  that step.

## 1. Review and fix

Commit anything uncommitted first, so the review covers exactly
`git diff main...HEAD`.

Then, for each round:

1. Start a fresh subagent to review. Give it the branch, the diff range, and
   one line on what the change is for. Don't give it your opinion of the code;
   it is useful because it hasn't seen this conversation. Ask for real
   problems (bugs, regressions, missed cases, security) with file and line,
   and no style nits. It must not edit anything.
2. If it finds nothing worth fixing, the rounds are done.
3. Start a second fresh subagent to fix. Give it the findings word for word.
   It fixes what is real, skips what is wrong or not worth it and says why,
   runs the project's checks, and commits.

Use new subagents every round, and stop early once a review comes back clean.

## 2. Merge and push

1. Fetch, then merge the latest main into the branch (local `main` and
   `origin/main`, if they differ). Resolve conflicts here, on the branch.
2. Run the project's checks: tests, lint, typecheck, build, whatever it has.
3. Fast-forward main and push. In a worktree, main is checked out in another
   directory (`git worktree list` shows where), so run it from there:

   ```sh
   git -C <main checkout> merge --ff-only <branch>
   git -C <main checkout> push origin main
   ```

Use the project's default branch if it isn't called `main`. Leave the
worktree and the branch in place.

## 3. Deploy

Deploy the way the project already does. Look in `CLAUDE.md`, `AGENTS.md`,
the README, and the package scripts or Makefile. If pushing to main is the
deploy, don't run anything extra. Either way, wait for it to finish and check
that it is live.

For TestFlight, only when asked, use the project's existing lane or script.

If you can't find how the project deploys, say so. Don't invent a deploy.

## When to stop

- Checks fail and the fix isn't obvious.
- A merge conflict you can't resolve with confidence.
- The main checkout has uncommitted changes that block the merge. Don't stash
  or discard them.
- The push is rejected. Never force push.

Say what is done and what isn't, and leave the rest as it is.

## Report

Keep it short: what the review found, what was fixed and what was skipped,
the commit now on main, and the deploy result.
