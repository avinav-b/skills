---
name: pr-session
description: Use only when explicitly called, or when the user asks for a 'PR session', or to have fresh subagents critique a PR back and forth until you converge.
---

# PR Session

Spawn a subagent with only the context it needs and nothing else, and get it
to critique the PR. Then respond. Then go back and forth, back and forth,
until you have come to a convergence. Use a fresh agent every time.

## The critic's brief

Start each critic with a fresh context, not a fork of this conversation. Give
it only:

- Where the change is: the PR, or the repo path, base commit, and diff command.
- What the change is meant to do, in a sentence or two.
- From the second round on: each earlier finding and how you answered it
  (fixed, disagreed with your evidence, or declined as not worth it and why).

Leave out your own reasoning, your opinion of the change, and the rest of
this conversation. Tell it to critique only: no edits, commits, pushes, or PR
comments.

## Respond

Check each finding yourself before acting on it.

- It holds up: make the smallest fix.
- It's wrong: say why, with evidence (file and line, a test, output).
- It's true but not worth fixing here: decline it and say why.

Don't agree just to end the loop.

Be mindful of scope creep. Critics are asked to find problems, so they will
keep finding smaller ones. Don't blow up the size of the PR to appease random
edge cases that will never happen. Before fixing one, ask whether real use of
this code can reach it, and whether the fix is in proportion to the harm. If
it can't be reached, decline it. If it's a real problem but outside what the
PR is meant to do, leave it out and mention it in the report.

Rare is not the same as never: if it can really happen and would lose data,
open a security hole, or break something badly, fix it.

## Converge

Each round is a new agent, given the current diff and every finding so far.
You have converged when a fresh critic raises nothing new that is worth
fixing in this PR and accepts your answers to the earlier points. If the same
point is still disputed after two rounds, stop and give the user both sides.

Don't push or post on the PR during the session unless the user asked.

## Report

Rounds run, what changed, what you pushed back on or declined and why, and any
real problems you left out of this PR.
