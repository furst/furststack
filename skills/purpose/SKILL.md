---
name: purpose
description: Write or update a project's PURPOSE.md, a short page on what the app is for, what matters most, what it isn't trying to be, and the principles that guide product and design choices. Use when the user wants to set or revise a project's purpose, goals, vision, non-goals or design principles, or when that page no longer fits the app. Not needed for just reading the page.
---

# Purpose

Write a short page that helps an agent judge an idea or a design choice the way
the user would: `PURPOSE.md` in the project's root, well under a page long.

## 1. Read what is there

Read the agent instructions, README, decision records and design guide, and
search long logs for what the user asked for, rejected or took out again.

The current code is the source of truth. Check what you take from a document
against it. Where they disagree, go by the code and tell the user, or ask if it
changes the page. If `PURPOSE.md` exists, change only what no longer fits.

## 2. Draft it

- **What it is for**: who uses it, for what, and why not something else. Two or
  three sentences.
- **What matters most**: about three goals, most important first.
- **What it isn't trying to be**: two or three directions it could drift in.
- **Principles**: three or four. Each says which way to lean when two good
  things collide. "Simple and fast" helps nobody choose; "fast over complete"
  does.

One or two plain sentences per point. Describe the direction and leave single
features, technical rules and exceptions out. Don't turn one past decision into
a general rule, or "not now" into "never". Mark what you guessed with
"(guess)".

## 3. Check it

Give a fresh subagent only the text of the page, no access to the project, and a
few ideas the user once faced, some built and some turned down. Don't say which.
Where the page leads it the wrong way, fix the line behind it. "The page doesn't
say" is a fine answer.

## 4. Ask

Show the draft and at most three questions, all at once, about the guesses that
matter most. Give your own answer to each, so that a yes is enough. Add a short
list of where the documents and the code disagree, but don't fix it.

## 5. Save it

Once the user has corrected or approved it, save it without the guess marks. Add
this near the top of `AGENTS.md` or `CLAUDE.md`, whichever agents load here:

> Before you propose or judge a feature or a design choice, read
> [PURPOSE.md](PURPOSE.md). If something goes against it, say so.

After that, only the user changes what the page says. If it no longer fits,
point that out and suggest new wording.
