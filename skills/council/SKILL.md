---
name: council
description: Convene a council of strong models from different providers to judge whatever the user wants judged, such as the work in progress, a plan, or a decision. Use when the user asks for the council, a jury, or a panel of judges, or asks for several models to review or weigh in on something.
---

# Council

Bring in a council to judge what the user asks to have judged: a review of the
work, feedback on a plan, or a decision. You coordinate. You do not sit on it
yourself.

## Who sits on it

Use one strong model from each of two or three different providers, at high
reasoning effort. If the user names the members, use those. Otherwise pick
each provider's latest flagship, preferring Gemini Neon among the Gemini
models. If you cannot reach two providers, or a named member is unavailable,
say so and stop instead of substituting.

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

## Reporting back

Say what each member found, where they agree, where they differ and which side
you took, what you fixed, and what you recommend next. Name any member that
gave no answer.

If the user asked for scores, show one row per member and one column per
round. Where a score is missing, write `no score`. Do not invent one.
