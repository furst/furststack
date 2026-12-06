---
name: ship
description: Finish a branch on a project that doesn't use pull requests - commit it, get it reviewed in a fresh subagent, fix the findings in another, then merge to main, push and deploy. Use when the user asks to ship or land the current branch ("ship", "ship it", "land this"), or asks for review, fix, merge and deploy in one go. Takes an optional number of review rounds ("ship x3") and an optional "testflight".
---

# Ship

For projects with no pull requests, usually because one person works on them
and there is nobody else to review. This replaces the PR: an independent
review, fixes, then straight to main and out. If this project does use pull
requests (its instructions ask for them, or this branch has one open), say so
and do nothing else.

Asking for this is the go-ahead for every step, including the push and the
deploy. Don't check in between steps. Stop only for the cases under
"When to stop".

Below, `main` means the project's default branch and `origin` its remote.
With no remote, skip every fetch and push and use `main` where this says
`origin/main`.

## Options

- A number ("ship x3") is the maximum number of review and fix rounds.
  The default is 1.
- "testflight" adds a TestFlight build at the end.
- Anything else the user says ("no deploy", "skip the review") overrides
  that step. "Skip the review" skips only step 2.

## 1. Prepare

1. Commit the uncommitted work that belongs to this change. Leave out
   secrets, build output and unrelated files, and name them in the report.
2. Fetch, then merge `origin/main` into the branch, and local `main` as well
   if it has commits of its own. Resolve conflicts here, on the branch.

What ships is now exactly `git diff origin/main...HEAD`. On `main` itself the
same steps apply, and that range is its unpushed commits.

## 2. Review and fix

For each round:

1. Start a fresh subagent to review. Give it this checkout's path, the diff
   range, and one line on what the change is for. Don't give it your opinion
   of the code; it is useful because it hasn't seen this conversation. Ask
   for real problems (bugs, regressions, missed cases, security) with file
   and line, and no style nits. It must not edit anything.
2. If it reports no problems, the rounds are done.
3. Start a second fresh subagent to fix, in this checkout. Give it the
   findings word for word. It fixes what is real, skips what is wrong or not
   worth it and says why, runs the project's checks, and commits. If it
   changed nothing, the rounds are done.

Use new subagents every round.

## 3. Merge and push

1. Fetch again. If `origin/main` moved during the review, merge it into the
   branch again.
2. Run the project's checks: tests, lint, typecheck, build, whatever it has.
3. Fast-forward main and push. Run it in the checkout that has `main`
   checked out (`git worktree list` shows which, if any):

   ```sh
   git -C <main checkout> merge --ff-only <branch> &&
     git -C <main checkout> push origin main
   ```

   If no checkout has `main` checked out, move it without one:

   ```sh
   git fetch . <branch>:main && git push origin main
   ```

   For `<branch>`, use the commit SHA if HEAD is detached.
4. Check that `main` and `origin/main` are both the commit you tested.

Leave the worktree and the branch in place.

## 4. Deploy

Deploy the way the project already does. Look in `CLAUDE.md`, `AGENTS.md`,
the README, and the package scripts or Makefile. If pushing to main is the
deploy, don't run anything extra. Run a local deploy from a checkout that is
clean and at the pushed commit. Either way, wait for it to finish and check
that the pushed commit is what is live. If you can't check, say so in the
report.

For TestFlight, only when asked, use the project's existing lane or script.

If you can't find how the project deploys, say so. Don't invent a deploy.

## When to stop

- There is nothing to ship: the diff range is empty.
- You can't tell whether an uncommitted file belongs to the change.
- You can't start a fresh subagent for the review.
- The fixer reports a real problem it could not fix.
- Checks fail and the fix isn't obvious.
- A merge conflict you can't resolve with confidence.
- The main checkout has uncommitted changes that block the merge. Don't stash
  or discard them.
- The push is rejected, or main isn't at the tested commit afterwards. Never
  force push.
- The user said "no deploy" and pushing to main is the deploy. Stop before
  the push.
- The deploy fails. Main is already pushed: don't revert it or push a fix on
  your own.

Say what is done and what isn't, and leave the rest as it is.

## Report

Keep it short: what the review found, what was fixed and what was skipped,
whether the last fixes were reviewed again, any files left out of the commit,
the commit now on main, and the deploy result.
