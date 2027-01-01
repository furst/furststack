---
name: ship
description: Finish a branch on a project that doesn't use pull requests - commit it, get it reviewed in a fresh subagent, fix the findings in another, then merge to main, push and deploy. Use when the user asks to ship or land the current branch ("ship", "ship it", "land this"), or asks for review, fix, merge and deploy in one go. Takes an optional number of review rounds ("ship x3") and an optional "testflight".
---

# Ship

For projects with no pull requests, usually because one person works on them
and there is nobody else to review. This replaces the PR: an independent
review, fixes, then straight to main and out. If this project does use pull
requests, say so and do nothing else.

Asking for this is the go-ahead for every step, including the push and the
deploy. Don't check in between steps. Stop only for the cases under
"When to stop".

## Options

- A number ("ship x3") is the maximum number of review and fix rounds.
  The default is 1.
- "testflight" adds a TestFlight build at the end.
- Anything else the user says ("no deploy", "skip the review") overrides
  that step.

## 1. Prepare

Commit the uncommitted work that belongs to this change. Leave out what
doesn't: secrets, build output, unrelated files.

Then bring the latest main into the branch and resolve any conflicts there.
What ships is everything not yet on the remote's main, and the review should
see exactly that.

## 2. Review and fix

For each round:

1. Start a fresh subagent to review what ships. Give it one line on what the
   change is for, and not your opinion of the code; it is useful because it
   hasn't seen this conversation. Ask for real problems (bugs, regressions,
   missed cases, security) with file and line, and no style nits. It must not
   edit anything.
2. If it reports no problems, the rounds are done.
3. Start a second fresh subagent to fix. Give it the findings word for word.
   It fixes what is real, skips what is wrong or not worth it and says why,
   runs the project's checks, and commits. If a fix changes something the user
   sees or does, it also tries that in the running app. If it changed nothing,
   the rounds are done.

Use new subagents every round.

## 3. Test, merge and push

If main has moved since step 1, bring it into the branch again.

Then run every test and check the project has, here, on the commit that will
ship: unit, integration and browser or other end-to-end tests, lint,
typecheck, build. Look in its instructions, scripts and CI config so you don't
miss a suite, and don't leave one out because the change looks unrelated.
There is no PR to run them, so this is the last stop before main.

When they pass, fast-forward main to the branch and push it.

Before deploying, confirm that main, both locally and on the remote, is at
the commit you tested. Leave the branch and its worktree in place.

## 4. Deploy

Deploy the way the project already does; its instructions, README or scripts
will say how. If pushing to main is the deploy, don't run anything extra. Run
a local deploy from a clean checkout of the pushed commit. Either way, wait
for it to finish and check that the new commit is what is live. If you can't
check, say so.

For TestFlight, only when asked, use the project's existing lane or script.

If you can't find how the project deploys, say so. Don't invent a deploy.

## When to stop

- There is nothing to ship.
- You can't tell whether an uncommitted file belongs to the change.
- You can't start a fresh subagent for the review.
- The fixer reports a real problem it could not fix.
- Checks fail and the fix isn't obvious, or a test suite can't be run.
- A merge conflict you can't resolve with confidence.
- Uncommitted changes on main are in the way. Don't stash or discard them.
- The push is rejected, or main isn't at the tested commit afterwards. Never
  force push.
- The user said "no deploy" and pushing to main is the deploy. Stop before
  the push.
- The deploy fails. Main is already pushed: don't revert it or push a fix on
  your own.

Say what is done and what isn't, and leave the rest as it is.

## Report

Keep it short: what the review found, what was fixed and what was skipped,
whether the last fixes were reviewed again, which test suites ran and any test
that only passed on a rerun, any files left out of the commit, the commit now
on main, and the deploy result.
