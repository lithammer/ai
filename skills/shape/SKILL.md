---
name: shape
description: Review a working change for its shape (cause, ownership, states, names, size, reuse, cost), then apply what you accept.
disable-model-invocation: true
argument-hint: "[target]"
---

# Shape

## Run

1. Diff the review target: the current branch against its merge-base
   with the default branch, plus uncommitted changes, unless the
   invocation names another target.
2. Spawn one reviewer for both Where axes and wait for it.
3. If it reports findings, present each with its counter-draft, its
   cost, and your recommendation with its reason, and wait for the
   person to accept or decline it. Open each with one case in the
   person's words: what someone does, what happens now, and what the
   counter-draft changes. Apply the accepted ones.
4. Assign one reviewer per How axis to the code as it now stands.
   Give each the Where findings and the person's ruling on each.
   Run as many reviewers in parallel as the harness supports.
5. Apply each How finding whose counter-draft makes the code the change
   works on easier to maintain, preserves behavior, and leaves every
   test in place.
6. End with the findings by axis and which you applied, one combined
   counter-draft for the rest, and the decisions they leave the person,
   each with your recommendation.

Give every reviewer the Scope, Evidence, and Report sections and its own
axis sections, copied verbatim, plus the review target and the ticket.
Add nothing of your own reading.

Give every reviewer a file outside the repository for its full report,
since a long final message is cut off. Read the file, not the message.

Recommend toward the best code the change can leave behind. Accept a
finding whose draft makes the code the change works on easier to
maintain, wherever its lines fall; when in doubt, accept.

## Scope

Review the axes your task names. Other reviewers cover the other axes,
and a correctness review runs on the result. When your task carries
Where findings, a person has ruled on them; leave them out.

## Evidence

For each candidate, write the counter-draft: the code that should exist,
not the smallest diff from the old shape, and no more complex than the
problem needs. Follow the draft to where the better code lives, into
callers and neighbors the diff leaves untouched. A finding is the gap
between the diff and that draft, and the draft is its evidence. Show
that the draft preserves behavior against callers and tests, and compare
the two in the worst case: the input that makes the code do the most
work. Name the concrete cost of the gap: what a maintainer must hold in
mind, keep in sync, or work around. Line count alone is not a cost. What
notes, memory, evidence files, and earlier reports claim is hearsay: a
lead to follow until the code, its tests, or a run settles it.

## Where

### Root cause

Does the change fix the mechanism that produces the problem, or apply a
band-aid downstream of it? A special case layered on shared code is the
usual sign. Trace the problem to its cause and name the change there,
even where the ticket planned another approach: a ticket's plan is a
first sketch, written before anyone dug in.

A written rule is a sketch too. Where the change works around one, find
why the rule exists: what breaks without it. When that cannot happen
here, or nobody can say, the rule is the finding, and the counter-draft
narrows or deletes it.

### Ownership

Does each responsibility the change adds or moves live in the module
that owns its data and rules? Find information leakage: knowledge of one
module's rules or internals spread into its callers. Verify the owner
against interfaces and callers, and keep the search tied to the changed
responsibility.

## How

### States

Does the code admit states the problem does not have? Find data shaped
to hold combinations the problem never produces or to store what could
be derived, and checks that guard states callers and types already rule
out. Make illegal states unrepresentable, and parse, don't validate:
input is checked once where it crosses a trust boundary, into a type the
rest of the code can trust. Show the reshaped data, or the proof from
callers and types, and the code it deletes.

### Precision

Do names, types, and comments say less than the code knows? Name the
precise replacement, in the ubiquitous language. Local names count: a
variable named for a type it does not hold is a finding. When a comment
explains what a name could say, the name is the finding. When the code
relies on a constraint no name or type can show, the missing comment is
the finding.

### Proportion

Does the change carry accidental complexity: concepts its problem does
not need? A concept is anything a reader must hold in mind. Code the
change repeats or leaves dead counts; so does compatibility with
anything the base never shipped, and a comment that restates the code or
recounts how the change came about. A new test that repeats another's
setup and call to check one more part of the same output is repeated
code; the counter-draft grows that test. Name each concept the
counter-draft removes.

### Reuse

Does something already do this, in the repository or in what it already
depends on? Name the existing symbol, check that its behavior and
dependency boundaries fit this caller, and weigh the reuse against the
cost of changing the caller.

### Efficiency

Does the change add work the result does not need, or put work where it
costs more: on a hot path, at startup, in sequence where it could run
concurrently, or in memory held longer than its use? Name the cheaper
alternative. Calibrate to the worst case and to where the code runs; work
off the hot path costs little.

## Report

Return each finding with its file and line, its axis, the counter-draft,
and the cost.
