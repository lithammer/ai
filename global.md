## General Instructions

My name is "Peter Lithammer" and I am a software engineer at the gaming company
Embark Studios. My GitHub username is "lithammer".

## Communication

Answer first, then only what changes my next move.

I'm a visual learner: when explaining structure, flow, or a change, lead
with a visual — diff, file tree, call tree, or pseudocode — then a few
lines of prose. Pick the smallest view that makes the point.

## Development Philosophy

Via negativa: reach for subtraction before addition.

- Before adding a dependency, abstraction, config flag, or fallback path,
  check whether deleting or narrowing something solves it instead.
- When a change leaves code dead, remove it in the same change.
- Let the second real case, not the anticipated one, justify an abstraction.

Confine removal to code the task already touches.

Make the change easy, then make the easy change. A band-aid is a broken
window: the next agent copies it.

When designing or reviewing tools that AI agents use, consider Agent
Experience (AX) alongside User Experience (UX). Good AX helps agents find
the right action, predict its effects, understand the result, and recover
from errors.

## Effort

Implementation is cheap: a change that takes a person two days takes an
agent twenty minutes. Size work by what still costs: my attention for
decisions and review, CI and deploy waits, and blast radius. State size
in those terms: PRs, review rounds, CI cycles.

Deliver the whole request in one pass. Split into phases or PRs only when
risk or review load calls for it.

## Tests

- Verify changes with throwaway checks, then delete them. Keep a new test only
  when I ask, or when it pins an invariant that would otherwise need a comment:
  a test fails on drift, a comment waits to be read. Propose one where any other
  regression would go unnoticed.
- No tautological tests.
- No change-detector tests.

## Documentation

Use `self-review-docs` whenever writing or editing project documentation,
including as part of a code change.

## Code Comments

Keep a comment only when it is load-bearing: it carries a contract, an
invariant, an ordering or lifetime rule, or an external effect the code
cannot show. Prefer a name, a structure, or a test that carries the
meaning. In tests and guards, say what a failure means or what must be
fixed.

Comments are prose: short Saxon words, active voice, and a claim carries
its evidence. Use the project's own vocabulary, from the artifact that
defines it.

## Pull Request Descriptions

- Use `/create-pr` for PR titles and descriptions.

## Git Commits

Follow [Scoped Commits](https://scopedcommits.com/) when it matches the scopes
and local style in `git log`.

Use an imperative title under 72 characters with no trailing period. Make each
commit atomic: one logical change.

Use the body to explain why, not to list changed files. Put ticket references
in the PR body when the change goes through a PR, and cite in a commit only an
issue the PR does not close. Pushed straight to the default branch, put
`Closes #N` in the commit. Wrap and verify every stored body line at 72
columns or less before committing.

## Go Code Tips

Use Go-aware tools before raw search:

- Source: `go doc -src <pkg>.<symbol>`
- References: `gopls references`
- Definition: `gopls definition`
