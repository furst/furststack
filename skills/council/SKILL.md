---
name: council
description: Convene a council of strong models from different providers to judge the work in progress, score it by category, and optionally fix and re-judge until it clears a target score. Use when the user asks for the council, a jury, or a panel of judges, or asks for several other models to review, rank, score, or weigh in on the work.
---

# Council

Start by restating the ask in a few lines: what is being judged, in which
categories or how you will derive them, the target score, and the round limit
if fixing is part of the ask. Then begin without waiting for a reply.

If the user wants advice or a decision and has not asked for ratings, leave
out the categories, scores, target, and score table. Run one round and report
each member's answer, where they agree, where they differ, and what you
recommend.

## Who sits on it

Use one strong model from each available provider, at high reasoning effort:
at least two providers, at most three. If the user names the members, use
those. Otherwise pick each provider's latest flagship, except that among the
Gemini models you prefer Gemini Neon when it is available. If fewer than two
providers are reachable, or a named member is unavailable, say so and stop
instead of substituting.

In T3 Code, resolve the models with `orchestrator_capabilities`, then start
one `delegate_task` per member in parallel. Elsewhere, use the harness's
subagent tool for your own provider and the other providers' CLIs, run
read-only, for theirs.

## What to ask

Settle the categories before the first round and keep them for every round,
so scores can be compared. Use the categories the user names. If they name
none, or ask for everything to be covered, list the parts of the work first
and add categories until each part falls under one, keeping them few enough
to judge in one pass.

Each member starts with no context. Give it the question, the categories, the
target, where the work lives, and what the user has ruled out. List problems
you already know of as known, so members spend their pass on what you missed.
If seeing the work needs a running app, capture screens of every part
yourself, in order where a flow has steps, save them as files, and give every
member the same set.

Ask for a score out of 10 per category, and the specific problems behind every
score below the target, each marked as blocking the target or optional. Ask
members to mark anything they could not inspect as unreviewed, and to give no
score for a category they could only partly inspect.

Ask without saying which answer you favour, because a member handed your
conclusion tends to confirm it. Members only read and report. They do not edit
anything.

## Rounds

One round is every member judging the current state once. Check each response
against the actual work as it arrives, but wait for every member before
closing the round. Do not edit while a member is still judging.

- A member has failed if it errors, stalls, or returns nothing usable. Cancel
  it and start it again once. If it fails again, record `no answer` and carry
  on only while two providers are still judging. Otherwise stop and report.
- If the user marks a member as non-blocking, do not wait for it once the
  others have answered, and cancel it before you edit. Its answer is feedback
  only. Its scores never count toward the target.

Report after one round unless the user asked for the work to be fixed or
improved. If they did, repeat these steps after each round:

1. Stop if every member scored every category at or above the target, if you
   have no blocking fix left that you agree with, or if the round limit is
   reached. A missing score does not count as meeting the target.
2. Otherwise fix the blocking problems you agree are real. If the user asked
   for fixes in a separate thread, have them made there instead of making
   them yourself: hand over the agreed problems, wait for it to finish, and
   make sure its changes are in the checkout the next round will judge.
3. Make sure the fixes work: run the build and relevant checks, and capture
   any screens again.
4. Start a new round with a fresh instance of each member. Bring the brief up
   to date: remove known problems that are now fixed, and add the objections
   you have ruled out and why, so a member can challenge the reason instead
   of raising the point again. Do not show earlier scores.

Use the target and round limit the user gives. Otherwise aim for 9/10 and stop
after 5 rounds.

It is your job to keep the scope limited. Never add tests, helpers, or
features only to satisfy optional nits or chase a higher score. If a member
holds a category below target over something you disagree with, say so in the
report instead of giving in.

## Reporting back

Show one column per round with every member's score in each cell, and say
once whose score comes first, for example "Scores are Claude Opus · GPT Sol":

| Category | Round 1 | Round 2 |
| --- | --- | --- |
| Buttons | 6 · 7 | 9 · 9 |
| Article readability | 8 · 7 | 9 · 10 |

Where a score is missing, write `no score` or `no answer`. Do not invent one.

Then say what was fixed, what is still below target and why, where the
members disagreed and which side you took, what was left unreviewed, which
claims you are passing on unverified, and what you recommend doing next.
