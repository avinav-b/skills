---
name: ui-deslop
description: Use only when explicitly called, or when the user asks to deslop a UI, or to audit a site or screen for AI slop like eyebrows, fake badges, purple gradients, card nesting, emoji, and marketing copy.
---

# UI Deslop

Ruthlessly audit the UI for LLM slop, cut it, then have a fresh pair of eyes
check that a visitor can still find what they came for.

Every element, flourish, and string must earn its place by telling the user
what this is, where they are, or what to do next. If it doesn't, it goes.
When you're unsure whether something is slop, it is. Don't keep things
because they took effort or because the page "looks too plain" without them.

## 1. Scope

Work out which screens are in scope: the ones the user named, or every
user-facing screen if they didn't. Run the UI for real and screenshot each
screen, full page, at desktop and phone widths. You'll audit the rendered UI
and its source, and hand the screenshots to the fresh reviewer in step 4.

## 2. Audit

Read [smells.md](smells.md) now. Go through it smell by smell against every
screen in scope, both the screenshots and the source. Read every
user-facing string, including button labels, empty states, errors,
placeholders, tooltips, and the page title. Use the search hints in
`smells.md` so nothing slips past because you didn't scroll to it.

Log each finding with the screen, the file and line, the smell, and the fix.
Don't soften findings, and don't skip one because it's small.

## 3. Fix

Fix every finding unless the user asked for an audit only. Prefer deleting
over restyling. Rewrite copy in plain words about the user's task. Keep the
change to what the audit found: don't redesign the product.

Re-screenshot every screen you changed.

## 4. Fresh eyes

Spawn a subagent with a fresh context, not a fork of this conversation. Give
it only:

- The current screenshots (or the URL, if it can open a browser).
- One sentence on what the product is.

Leave out the audit, your fixes, the smells list, and the code. Tell it to
review only: no edits. Ask it:

1. Who would come to this site, and what would they come to do? List the top
   tasks. Then, for each one: can that visitor find exactly what they need,
   where they'd expect to see it? Say where they'd look first, where it
   actually is, and how long it takes to find.
2. Is there too much crowding, too many words, or too much white space
   anywhere? Point to the exact spot on the exact screen.

## 5. Act on it

Check each point yourself against the screenshots before acting. Fix the ones
that hold up, without reintroducing anything from `smells.md`. For each one
you don't fix, say why.

If you changed anything in this step, re-screenshot and run one more fresh
reviewer the same way. Stop when a fresh reviewer raises nothing new that
holds up, or after 3 reviewers, and give the user whatever is still open.

## Report

The findings by smell with file and line, what you cut or rewrote, before and
after screenshots, what the fresh reviewers said, and what you did about each
point.
