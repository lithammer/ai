---
name: develop
description: "Implement an agreed feature or fix and prove each outcome with real runs."
---

# Develop

## 1. Establish the scope

Read the request, its spec or tickets, and the documented standards the
review will hold the change to. A ticket's outcomes bind; its plan is a
first sketch, written before anyone dug in, so depart from it when the
code shows a better way. Resolve ambiguities that would change
observable behavior, then list the outcomes, each as something a run can
show.

Put every product rule in a table, including those in the ticket.
For each case, show what each side does. Include the full table with
any corrections in the message asking for confirmation. Wait for the
user to confirm it before implementing.

Stay on the current branch unless the user asks otherwise; preserve
unrelated changes and existing staging. Pin the base before editing.

When the change is larger than a reviewer can understand in one pass,
propose vertical slices before implementing: each lands on its own, leaves
the code working, and has outcomes a run can show. A restructure that makes
the change easy comes before the first slice, as its own change that leaves
behavior as it was. Implement the part the user picks.

## 2. Implement

**Make illegal states unrepresentable.** Put what callers would otherwise
need to remember into types and APIs: units, identities, valid states, and
permitted operations. Parse, don't validate: check external input once at
the boundary, into a type the rest of the code can trust.

**Write the code that should exist, not the smallest diff from the old
shape.** You will maintain this code, and your effort to change it is not a
cost; a band-aid is a broken window the next agent copies. Make the change
easy, then make the easy change: when the existing structure fights the
change, reshape it first. Shape the code for its production callers, then
bring the tests to it. When that design breaks a change-detector test,
rewrite it against the contract. Reach behavior and resolve uncertainty
through real runs and throwaway probes; what a run shows outranks what
documentation says. Add a seam only tests use when nothing else can reach
it, and name it in the report.

## 3. Establish correctness

Prove each outcome with a real run through the change's entry point, the
way its users drive it: the command, request, page, or public API. Tests show
that logic meets a contract, not that the change works; they back a run, never
replace it. Take one scenario per outcome that a plausible mistake turns
red, with its expected result from the outcomes, reviewed examples, or a
trusted reference. For a fix, show it red on the base first. Read each
run's output as its user would, and report what would surprise them,
even where the outcome passes. Fix defects the runs expose and name each
outcome no run could show and why.

Before deleting the throwaway code, save the exact command and a short,
sanitized output excerpt for the handoff. Include the base revision and,
where relevant, whether the backend was live or scripted. Keep before and
after output when the run compares them, so PR preparation can reuse it
if review leaves the behavior intact. Delete the throwaway code.

A new test encodes your reading of the outcomes, the same reading the
implementation encodes. Retain one only when the user asks for a test.

Continue until each outcome's run and the relevant tests pass after the
fixes.

## 4. Hand off

Leave the task's edits uncommitted and unstaged unless the user asks
otherwise. Report briefly; the reviews will change this code, and `close`
teaches it once they have. Give the outcomes with their saved excerpts.
Explain what no run could show and why. For each decision only the user
can make, recommend the option that leaves the best code. End with the
next step: review the change with `/shape`, then `/correctness`, then `/close`
it.
