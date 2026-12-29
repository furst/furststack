---
name: council
description: Convene a council of strong models from different providers to judge whatever the user wants judged, such as the work in progress, a plan, or a decision. Use when the user asks for the council, a jury, or a panel of judges, asks for several models to review or weigh in on something, or wants several models to each try something and then vote.
---

# Council

Bring in a council to judge what the user asks to have judged: a review of the
work, feedback on a plan, or a decision. You coordinate. You do not sit on it
yourself.

## Who sits on it

Use one strong model from each of two or three different providers, at high
reasoning effort. If the user names the members, use those. Otherwise pick
each provider's latest flagship, preferring Claude Opus among the Claude models
and Gemini Neon among the Gemini models. If you cannot reach two providers, or
a named member is unavailable, say so and stop instead of substituting.

In T3 Code, resolve the models with `orchestrator_capabilities`, then start
one `delegate_task` per member in parallel, in the shared checkout so members
see uncommitted work. Elsewhere, use the harness's subagent tool for your own
provider and the other providers' CLIs for theirs.

## What to ask

Each member starts with no context. Give every member the same brief: the
question, where the work lives, the user's constraints, and the problems you
already know of. Tell members to read and report only, and not to edit
anything. Do not say which answer you favour, because a member handed your
conclusion tends to confirm it. If seeing the work needs a running app,
capture screens yourself and give every member the same set.

Ask what problems each member finds and what it recommends. Ask for scores
only if the user asked for them: a score out of 10, per category if the user
named categories.

## Running it

Check each answer against the actual work as it arrives. Do not edit while a
member is still judging. If a member fails, start it again once, then carry on
without it. If the user marks a member as non-blocking, do not wait for it,
and treat a late answer as feedback only.

Report after one round unless the user asked for the work to be fixed. If they
did, fix the problems you agree are real, check that the fixes work, and ask
fresh members to judge again. Stop when no member raises a problem you agree
with, when the user's target score is met, or after 5 rounds unless the user
gives another limit.

Keep the scope limited. Never add tests, helpers, or features only to satisfy
optional nits or chase a higher score. If you disagree with a member, say so
in the report instead of giving in.

## Make, then vote

When the user wants members to try something first, such as builds, designs,
or ideas, run two stages.

**Make.** Start one maker per member. Give them all the same brief, or one
track each if the user asks for separate tracks. Makers may run the app and
write files, each in its own directory or worktree with its own test data,
never against production. They do not see each other's work.

**Vote.** When all makers are done, check that each result holds up and merge
duplicates. Label the options neutrally, in shuffled order, without saying who
made them. If they are files, give voters neutrally named copies in a folder
away from the originals, whose paths can give the maker away. Give fresh
members the same options and evidence, and have each rank its top 3, or the
number the user asked for, with a reason per pick. With a top 3, picks score
3, 2 and 1. Break ties by most first places, then leave it to the user.

Report one row per option, with one column per voter, the total, and who made
it. If you disagree with the result, say so, but do not change the vote.

## Reporting back

Say what each member found, where they agree, where they differ and which side
you took, what you fixed, and what you recommend next. Name any member that
gave no answer.

If the user asked for scores, show one row per member and one column per
round. Where a score is missing, write `no score`. Do not invent one.
